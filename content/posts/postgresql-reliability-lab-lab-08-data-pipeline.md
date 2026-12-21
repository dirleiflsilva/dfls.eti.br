---
title: "Pipeline de dados confiável com PostgreSQL e Python"
date: 2026-12-21
draft: false
toc: true
slug: "postgresql-reliability-lab-lab-08-data-pipeline"
description: "No Lab 08, um ETL incremental com PostgreSQL e Python trata eventos inválidos, mantém um checkpoint transacional e retoma a carga após falhas."
tags:
  - postgresql
  - python
  - etl
  - pipeline-de-dados
  - confiabilidade
  - dbre
topics:
  - PostgreSQL e SQL
  - DevOps e Confiabilidade
series:
  - PostgreSQL Reliability Lab
series_order: 8
---

Um pipeline termina de gravar um lote no banco de destino, mas falha antes de informar que concluiu. Ao executar novamente, como saber se precisa repetir a carga ou continuar do próximo evento?

Essa é uma das perguntas do **Lab 08 — Data Pipeline**, último laboratório da sequência original do [PostgreSQL Reliability Lab](/projects/postgresql-reliability-lab/). Depois de investigar consultas e índices no [Lab 07](/posts/postgresql-reliability-lab-lab-07-performance/), o foco passa para a confiabilidade do caminho entre a alteração de um pedido e sua publicação em um relatório.

A [implementação está disponível no GitHub](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/81b7037/labs/08-data-pipeline). Ela combina PostgreSQL 16, Python e psycopg para extrair eventos incrementais, tratar dados inválidos e manter dados, relatório e posição de leitura na mesma transação do destino.

Na validação registrada em **20/12/2026**, o teste de integração verificou rollback antes do commit, retomada após commit sem confirmação, reexecução sem eventos novos e dois consumidores concorrentes. O cenário terminou com **106 eventos brutos, 101 pedidos publicados e receita de 40095.00**.

## Dois bancos e um processo de execução única

O ambiente tem uma origem operacional, chamada `source`, e um destino analítico, chamado `warehouse`. Cada banco possui seu próprio container e volume. O serviço `pipeline` executa um comando Python e termina; não existe um agendador ou processo permanente consumindo eventos.

```mermaid
flowchart LR
    A[Pedidos na origem] -->|Trigger na mesma transação| B[Outbox de eventos]
    B -->|Lotes incrementais| C[Python e psycopg]
    subgraph W[Destino: uma transação por lote]
    direction TB
    D[Eventos brutos]
    E[Quarentena]
    F[Pedidos analíticos] --> G[Vendas diárias]
    H[Checkpoint e auditoria]
    end
    C --> D[Eventos brutos]
    C --> E[Quarentena]
    C --> F[Pedidos analíticos]
    C --> H[Checkpoint e auditoria]
```

O lab funciona de forma independente: não é necessário subir os ambientes anteriores. A topologia com Patroni, HAProxy, Prometheus e Grafana dos labs 05–07 fica fora deste recorte. Aqui, o experimento concentra-se nas decisões de captura, processamento e recuperação do ETL — extração, transformação e carga.

## Capturar a alteração junto com o pedido

Na origem, um trigger acompanha inclusões, atualizações e exclusões em `app.orders`. Ele grava em `app.events` uma imagem do pedido e o tipo da operação: `UPSERT` ou `DELETE`.

Essa tabela funciona como uma **outbox transacional**: o pedido e seu evento são confirmados pela mesma transação. Se a alteração sofrer rollback, o evento também será desfeito. A exclusão deixa um evento com os dados anteriores, permitindo que o destino remova o pedido mesmo depois de ele desaparecer da tabela operacional.

Isso resolve uma dificuldade de consultar apenas a tabela atual: uma linha excluída deixa de estar disponível para a próxima extração. Também preserva a sequência de alterações, em vez de depender exclusivamente de uma coluna de última atualização.

O contrato do exercício exige preservar os eventos. Editar a outbox manualmente ou executar `TRUNCATE` na origem quebra as premissas usadas pelo consumidor.

### Um ID crescente exige cuidado com commits concorrentes

O consumidor busca eventos com ID maior que o checkpoint, em ordem crescente. Porém, a alocação de números por uma sequence não estabelece a ordem dos commits.

Imagine uma transação que recebe o evento 10 e permanece aberta. Outra recebe o 11 e confirma primeiro. Se o consumidor enxergar o 11 e avançar seu checkpoint, poderá deixar o 10 para trás quando a primeira transação confirmar.

No lab, o trigger adquire o advisory lock transacional `8008` **antes de alocar o ID do evento**. A extração adquire o mesmo lock na origem. Assim, produtores e extrator cooperam para que a leitura não ultrapasse eventos ainda não confirmados.

Esse controle tem custo: serializa produtores e limita throughput. Transações concorrentes também podem sofrer deadlock, exigindo repetição pelo produtor. A validação publicada não exercitou escritores externos concorrentes; o desenho serve ao volume didático do laboratório.

Os [advisory locks do PostgreSQL](https://www.postgresql.org/docs/16/explicit-locking.html#ADVISORY-LOCKS) dependem dessa cooperação da aplicação. Já as [sequences podem ter lacunas após rollback](https://www.postgresql.org/docs/16/functions-sequence.html). Por isso, checkpoint é uma posição no fluxo, e não uma contagem que obrigatoriamente precisa ser igual ao número de eventos.

## O checkpoint faz parte da transação do destino

Cada lote começa bloqueando a linha de `etl.checkpoint` com `SELECT ... FOR UPDATE`. Enquanto um consumidor mantém esse bloqueio, outro precisa aguardar antes de ler e processar a próxima posição.

Após a extração, a transação do destino reúne:

1. A gravação dos eventos em `etl.raw_events`.
2. O registro das rejeições em `etl.quarantine`.
3. A inclusão, atualização ou exclusão em `analytics.orders`.
4. O recálculo de `analytics.daily_sales`.
5. O avanço do checkpoint e a auditoria do lote em `etl.runs`.

Se o lote falhar antes do commit, todas essas alterações são revertidas juntas. Lotes anteriores já confirmados permanecem no banco.

Se o commit ocorrer e o processo falhar depois, o checkpoint já estará persistido com os dados. A próxima execução começa a partir dele, evitando reaplicar os eventos daquele lote.

O efeito de cada evento é aplicado uma vez **enquanto o estado do destino for preservado e as premissas da origem forem mantidas**. Não existe transação distribuída entre os dois bancos, nem uma garantia geral de entrega exatamente uma vez para qualquer falha ou restauração.

## Dados inválidos precisam de um destino

A origem aceita valores propositalmente inadequados para o relatório. O ETL rejeita status fora de `pending`, `paid` e `cancelled`, além de valores monetários negativos.

O evento rejeitado permanece na camada bruta e recebe um motivo na quarentena. O checkpoint avança mesmo assim, permitindo processar os eventos seguintes.

Isso estabelece uma escolha de negócio: uma atualização inválida preserva a última versão válida do pedido no relatório. Portanto, o relatório pode estar atualizado em relação aos eventos processados e ainda carregar uma versão anterior de um pedido rejeitado. A quarentena precisa entrar na avaliação da qualidade dos dados.

A correção acontece por uma nova alteração na origem, que gera outro evento. O histórico da rejeição permanece disponível. Este lab não implementa replay seletivo de eventos.

## Reproduzindo a carga e as alterações

Os comandos exigem Git, Docker com Compose e Bash. Para reproduzir a versão descrita no post em uma nova cópia do repositório:

```bash
git clone https://github.com/dirleiflsilva/postgresql-reliability-lab.git
cd postgresql-reliability-lab
git checkout 81b7037
cd labs/08-data-pipeline
```

Na pasta `labs/08-data-pipeline`, prepare o ambiente:

```bash
if [ ! -f .env ]; then cp .env.example .env; fi
# Edite o .env e ajuste as senhas de exemplo antes de continuar.
mkdir -p evidence/runs
docker compose config --quiet
docker compose build
docker compose up -d --wait source warehouse
```

O build inicial precisa de acesso à internet para baixar imagens e dependências. Os bancos são publicados em loopback, nas portas padrão `5442` e `5443`, configuráveis no `.env`.

Em **bancos vazios**, o caminho manual começa com:

```bash
docker compose run --rm pipeline seed
docker compose run --rm pipeline run --batch-size 25
bash scripts/check.sh
```

O seed cria 100 pedidos válidos, um com status inválido e outro com valor negativo, distribuídos por três dias UTC. O tamanho 25 limita cada lote; o comando continua processando até não encontrar novos eventos. Em uma origem com escrita contínua, ele pode continuar executando.

Depois, o cenário altera os dados e executa outra carga:

```bash
docker compose run --rm pipeline mutate
docker compose run --rm pipeline run --batch-size 2
docker compose run --rm pipeline status
bash scripts/check.sh
```

As mudanças pagam o pedido 5 por 55.00, excluem o pedido 1 e corrigem os dois pedidos rejeitados para 25.00 cada. Os estados esperados são:

| Indicador | Após a carga inicial | Após as alterações |
|---|---:|---:|
| Checkpoint | 102 | 106 |
| Eventos brutos | 102 | 106 |
| Pedidos publicados | 100 | 101 |
| Pedidos pagos | 80 | 82 |
| Receita | 40000.00 | 40095.00 |
| Eventos em quarentena | 2 | 2 |

A receita usa `numeric` e considera apenas pedidos com status `paid`, agrupados pelo dia UTC de `ordered_at`, a data do pedido. O modelo não registra a data do pagamento. O relatório inteiro é recalculado em cada lote, dentro da transação. Essa escolha simplifica a verificação no volume do exercício; bases maiores exigiriam avaliar uma estratégia de atualização incremental do agregado.

## Falhar antes e depois do commit

O teste automatizado é uma **alternativa ao roteiro manual** e também exige bancos vazios. Não deve ser executado sobre os volumes já populados pelos comandos anteriores:

```bash
bash scripts/test_integration.sh
```

Ele cria a massa, injeta as falhas e confere resultados conhecidos. O [registro de validação publicado](https://github.com/dirleiflsilva/postgresql-reliability-lab/blob/81b7037/labs/08-data-pipeline/evidence/validation.md) documenta:

| Cenário | Resultado observado |
|---|---|
| Falha antes do primeiro commit | Código 1, zero eventos no destino e checkpoint 0 |
| Falha após o primeiro commit | Código 1, 25 eventos persistidos e checkpoint 25 |
| Retomada | 102 eventos, 100 pedidos, duas rejeições e receita 40000.00 |
| Reexecução sem novos eventos | Nenhum lote adicional em `etl.runs` |
| Dois consumidores com lotes de 1 e 2 | Checkpoint final 106, sem duplicação de eventos |
| Alterações, exclusão e correções | 101 pedidos, 82 pagos e receita 40095.00 |

As falhas são injetadas pelo código antes e depois do commit. Elas verificam essas fronteiras do processamento, sem representar perda de disco, queda abrupta do host ou failover de PostgreSQL. A concorrência exercitada foi entre dois consumidores, sem escritores externos.

Também foi registrada uma indisponibilidade da origem: o processo retornou `OperationalError` e, após o serviço voltar, preservou o estado final. Como não havia novos eventos pendentes, esse teste demonstra falha de conexão e reexecução sem backlog; não mede recuperação de uma fila acumulada durante a parada.

## Evidências para saber de onde continuar

Cada comando Python produz um JSON em `evidence/runs/`, com início, fim, resultado e informações dos lotes ou o tipo da falha. Os arquivos completos são locais e ignorados pelo Git; DSNs e senhas não entram nesses registros.

A tabela `etl.runs` guarda apenas lotes confirmados. Uma tentativa revertida aparece nos artefatos de falha, sem criar uma linha de sucesso no banco. Se a gravação do JSON falhar depois do commit, a decisão de retomada deve consultar o checkpoint persistido.

O `check.sh` verifica a relação entre eventos brutos, contadores da auditoria, checkpoint e agregado diário. Ele não compara todo o destino à origem. O teste de integração complementa essa checagem com os totais conhecidos do cenário.

Essa distinção ajuda a interpretar um resultado aprovado: consistência interna do destino e reconciliação completa com a origem são verificações diferentes.

## O que este lab encerra e o que ainda exige trabalho

O Lab 08 fecha a sequência original com um fluxo reproduzível de captura, transformação, publicação e retomada. A posição de leitura acompanha os dados confirmados; eventos inválidos deixam evidência; repetir o comando sem novidades não acrescenta lotes.

Ainda há decisões necessárias antes de levar esse desenho para outra carga. A origem usa serialização de produtores, o histórico cresce sem retenção automática e o relatório é recalculado por inteiro. O ambiente utiliza credenciais administrativas, sem TLS nem roles de privilégio mínimo. Não há Kafka, CDC por WAL, orquestrador ou retry automático infinito: após indisponibilidade, o operador repete o comando.

Restaurar a origem para um ponto anterior, reiniciar sequences ou substituir o banco exige reconciliação e reconstrução coordenada do destino. Continuar pelo checkpoint antigo pode deixar dados para trás.

A principal entrega é poder responder, com estado persistido e verificações concretas: **o que foi recebido, o que foi rejeitado, o que foi publicado e de onde o processamento deve continuar?**

## Referências

- [Lab 08: implementação e roteiro no commit 81b7037](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/81b7037/labs/08-data-pipeline)
- [Lab 08: validação local de 20/12/2026](https://github.com/dirleiflsilva/postgresql-reliability-lab/blob/81b7037/labs/08-data-pipeline/evidence/validation.md)
- [PostgreSQL 16: bloqueios de linha e advisory locks](https://www.postgresql.org/docs/16/explicit-locking.html)
- [PostgreSQL 16: funções de sequences](https://www.postgresql.org/docs/16/functions-sequence.html)
