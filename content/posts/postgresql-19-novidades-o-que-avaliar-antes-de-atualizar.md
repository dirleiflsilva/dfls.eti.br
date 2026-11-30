---
title: "PostgreSQL 19: novidades e o que avaliar antes de atualizar"
date: 2026-11-30
draft: false
toc: true
slug: "postgresql-19-novidades-o-que-avaliar-antes-de-atualizar"
description: "Conheça REPACK, controle de planos, autovacuum e replicação no PostgreSQL 19 e saiba o que validar em compatibilidade, desempenho e recuperação antes do upgrade."
tags:
  - postgresql
  - atualização
  - manutenção
  - performance
  - replicação
topics:
  - PostgreSQL e SQL
  - DevOps e Confiabilidade
---

Uma nova versão do PostgreSQL traz duas perguntas para quem desenvolve e opera bancos de dados: o que ela permite fazer melhor e o que precisa ser validado antes de atualizar um ambiente existente?

O **PostgreSQL 19 foi lançado em 19 de novembro de 2026**. Entre os destaques estão novas opções para reorganizar tabelas, controlar decisões do planner e coordenar leituras em réplicas. O [anúncio oficial](https://www.postgresql.org/about/news/postgresql-19-released-3449/) apresenta uma versão com mudanças relevantes para a operação cotidiana.

Selecionei os recursos que mais se conectam aos estudos do blog sobre manutenção, performance e confiabilidade. As referências foram reconferidas em **30/11/2026**. Esta é uma análise da documentação oficial; ainda não executei um laboratório comparativo com a versão 19 para este artigo. Os benefícios esperados abaixo são hipóteses para avaliação em cada ambiente.

## REPACK: reorganização de tabelas com uma opção concorrente

No artigo sobre [autovacuum e crescimento de tabelas](/posts/autovacuum-crescimento-tabelas-workload-inspirado-protheus/), uma distinção foi central: disponibilizar espaço para reutilização e reduzir o arquivo físico são objetivos diferentes.

O comando nativo `REPACK` reescreve a tabela e seus índices para devolver espaço ao sistema operacional. Com `USING INDEX`, também reorganiza as linhas conforme um índice. A opção `CONCURRENTLY` permite leituras e escritas durante a maior parte do trabalho, mas exige `ACCESS EXCLUSIVE` na fase final. **Concorrente não significa ausência de bloqueios.** A [referência de REPACK](https://www.postgresql.org/docs/19/sql-repack.html) detalha essas condições.

A operação exige espaço para uma cópia da tabela e dos índices, além de possíveis arquivos temporários e alterações concorrentes. O modo concorrente requer chave primária ou identidade de réplica baseada em índice e não aceita, entre outros casos, tabelas `UNLOGGED`, tabelas particionadas ou execução dentro de bloco de transação.

Há uma ressalva de visibilidade: após o commit da reescrita concorrente, transações com snapshot anterior ao início da operação podem enxergar a tabela vazia. Aplicações com transações longas precisam avaliar esse comportamento.

Eu mediria espaço livre, duração, bloqueios, volume de escrita e atraso das réplicas, usando uma tabela com escrita ativa.

O `VACUUM` continua necessário para a manutenção rotineira e a proteção contra wraparound de identificadores de transação, como explica a [documentação de vacuum](https://www.postgresql.org/docs/19/routine-vacuuming.html).

## Mais controle sobre os planos de execução

Quem começou a acompanhar o [SQL da Semana sobre EXPLAIN](/posts/sql-da-semana-17-explain-planos-execucao/) já viu que o plano representa decisões sobre como acessar e combinar os dados.

O módulo [`pg_plan_advice`](https://www.postgresql.org/docs/19/pgplanadvice.html) permite descrever, reproduzir e influenciar decisões do planner por meio de uma linguagem de *plan advice*. Depois de carregado, ele acrescenta a opção `PLAN_ADVICE` ao `EXPLAIN`, permitindo observar orientações que representam escolhas do plano.

Isso abre espaço para investigar uma regressão: uma consulta importante mudou de plano e ficou mais lenta. Podemos comparar alternativas e avaliar se restringir uma decisão específica ajuda naquele cenário.

Há um custo nessa intervenção. Se a distribuição dos dados mudar, uma orientação antes vantajosa pode limitar a adaptação do planner e manter uma escolha ruim. Minha avaliação começaria pelas estimativas, estatísticas e índices; depois compararia o plano original com a intervenção proposta, usando diferentes parâmetros e volumes de dados.

A extensão complementar [`pg_stash_advice`](https://www.postgresql.org/docs/19/pgstashadvice.html) permite armazenar essas orientações e aplicá-las com base no identificador da consulta. Isso torna possível influenciar o planejamento sem editar cada chamada na aplicação. Sua adoção precisa incluir responsável, motivo da intervenção e critério para revisão ou remoção.

Essas orientações atuam no momento do planejamento. Alterar ou remover uma entrada do `pg_stash_advice` não muda planos já armazenados em cache; esse detalhe precisa entrar no teste de aplicação e retirada da intervenção.

## Autovacuum: paralelismo e priorização

O PostgreSQL 19 permite ao autovacuum usar workers paralelos na manutenção de índices e introduz um sistema de pontuação para priorizar tabelas. A view `pg_stat_autovacuum_scores` ajuda a observar essa prioridade, como descreve a [documentação de manutenção](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM-PRIORITIZATION).

O paralelismo é controlado por `autovacuum_max_parallel_workers`, cujo padrão é `0`, desativado. Portanto, atualizar a versão não basta para passar a usá-lo. A quantidade efetiva de workers depende dos limites configurados, dos índices elegíveis e dos recursos disponíveis.

Para o tipo de workload com atualizações frequentes que venho estudando, a pergunta prática é: a manutenção consegue acompanhar a produção de versões mortas sem prejudicar a latência da aplicação?

Mais paralelismo pode mudar a disputa por CPU e armazenamento. Eu avaliaria o tempo de manutenção junto com o comportamento das consultas durante sua execução, em vez de usar apenas a duração do vacuum como medida de sucesso.

As [configurações de vacuum](https://www.postgresql.org/docs/19/runtime-config-vacuum.html) continuam sendo parte da análise. A atualização de versão precisa vir acompanhada de observação do workload e revisão das decisões de configuração.

## Replicação: três mudanças com objetivos diferentes

### Ativação da replicação lógica com menos intervenção

Com `wal_level` configurado como `replica`, o servidor pode elevar automaticamente o nível efetivo para `logical` ao criar o primeiro slot lógico. O parâmetro `effective_wal_level` permite acompanhar o nível em uso. A [documentação de WAL](https://www.postgresql.org/docs/19/runtime-config-wal.html) explica essa transição.

Isso reduz uma necessidade de reinício para começar a usar replicação lógica nesse cenário. Ainda é necessário dimensionar slots, acompanhar retenção de WAL e validar o consumidor. Facilitar a ativação torna especialmente útil ter um procedimento para identificar e remover slots que deixaram de ser necessários.

### Sincronização de sequences

O PostgreSQL 19 acrescenta suporte à sincronização de sequences pela replicação lógica. A [documentação específica](https://www.postgresql.org/docs/19/logical-replication-sequences.html) descreve a publicação, a cópia inicial e a atualização com `ALTER SUBSCRIPTION ... REFRESH SEQUENCES`. O publicador precisa estar na versão 19 ou posterior: esse recurso não resolve, por si só, a transferência de sequences de um publicador mais antigo durante uma migração para a versão 19.

Um detalhe merece atenção em projetos de migração: os valores podem voltar a divergir conforme o publicador avança as sequences. O recurso não deve ser interpretado como garantia de sincronização contínua de cada incremento. A própria documentação também alerta para limites na detecção de divergência por LSN devido ao cache de valores.

Antes de liberar escritas no destino, eu incluiria uma verificação explícita das sequences e de sua compatibilidade com os dados transferidos.

### Esperar a réplica alcançar uma escrita

Uma aplicação grava no primário e consulta uma réplica logo depois. Se a réplica ainda não aplicou aquela alteração, a leitura pode retornar um estado anterior.

O novo comando [`WAIT`](https://www.postgresql.org/docs/19/sql-wait.html) permite esperar pelo processamento do WAL até um LSN, uma posição de referência no log de transações. No modo `standby_replay`, a espera acompanha a aplicação do WAL na réplica, oferecendo uma ferramenta para construir o comportamento de ler as próprias escritas.

A aplicação ainda precisa obter e transportar uma referência que cubra o commit da escrita, definir timeout e decidir o que fazer quando a espera não for concluída. Sem um timeout positivo, a espera pode ser indefinida. Também há restrições de execução: `WAIT` precisa ser um comando de nível superior e não pode rodar enquanto a transação mantém um snapshot.

Eu testaria esse fluxo junto ao roteamento das conexões. A decisão de esperar, consultar o primário ou devolver uma indicação de atraso faz parte do contrato da aplicação.

## O que revisar antes do upgrade

Atualizar para o PostgreSQL 19 envolve uma mudança de versão principal. A documentação de [`pg_upgrade`](https://www.postgresql.org/docs/19/pgupgrade.html) descreve uma das opções; dump/restore e replicação lógica também são caminhos previstos nas [notas de migração](https://www.postgresql.org/docs/release/19.0/#RELEASE-19-MIGRATION).

Algumas mudanças de compatibilidade merecem uma leitura direcionada:

- **JIT passa a vir desabilitado por padrão.** Cargas analíticas que dependiam dele precisam ser reavaliadas.
- **`standard_conforming_strings` passa a permanecer ligado no servidor.** Dumps gerados por ferramentas anteriores à versão 19 com essa opção desligada não carregam corretamente; as notas orientam gerar o dump com ferramentas da versão 19 ou posterior, ou com a opção ligada.
- **Autenticação MD5 passa a emitir aviso após autenticação bem-sucedida.** Vale revisar a migração de credenciais e a compatibilidade dos clientes.
- **O suporte a RADIUS foi removido.** Ambientes que usam esse método precisam definir outra forma de autenticação antes da atualização.
- **`io_workers` foi removido.** Configurações existentes precisam ser revistas conforme os novos parâmetros de I/O, sem copiar automaticamente o arquivo da versão anterior.

Essa seleção não cobre todas as incompatibilidades. Eu organizaria a preparação em quatro entregas verificáveis:

| Entrega | O que precisa ficar demonstrado |
|---|---|
| Inventário de dependências | Drivers, extensões, ferramentas de backup e componentes de HA disponíveis e compatíveis |
| Ensaio da migração | Método escolhido, duração, espaço necessário e validações de dados registrados |
| Comparação da aplicação | Fluxos críticos, consultas e concorrência avaliados com uma carga representativa |
| Recuperação e retorno | Restore exercitado e procedimento de retorno coerente com as escritas após a virada |

Antes do ensaio, eu definiria os critérios de aceite: tempo máximo de indisponibilidade, latência dos fluxos críticos, atraso tolerável das réplicas e validações dos dados. Eles ajudam a decidir se a migração pode avançar ou precisa ser interrompida.

O `pg_upgrade --check` faz parte da preparação quando esse é o método escolhido, mas não demonstra sozinho que a aplicação continuará funcionando como esperado. Também é necessário verificar os módulos externos e executar os testes do sistema.

O aprendizado dos [testes de recuperação do Reliability Lab](/posts/backup-so-existe-depois-do-restore-validar-recuperacao-postgresql/) continua útil: a capacidade de recuperar precisa ser demonstrada no ambiente preparado para isso.

## E para quem trabalha com Protheus?

É necessário separar o PostgreSQL usado como banco transacional do ERP de uma instância própria para integrações, estudos ou análise. O artigo sobre [PostgreSQL no ecossistema Protheus](/posts/postgresql-no-protheus-arquitetura-possibilidades-limitacoes/) desenvolve essa distinção.

No banco do ERP, a decisão precisa considerar a matriz de homologação vigente da TOTVS, a release do Protheus, o DBAccess e os drivers utilizados. O lançamento do PostgreSQL 19 não comprova homologação dessa combinação. Este artigo não verificou uma combinação específica para recomendação de upgrade.

Em uma base própria de integração, os critérios vêm da aplicação e de suas dependências. Esse pode ser um espaço para experimentar os novos recursos com dados sintéticos e procedimentos reproduzíveis.

## O que pretendo investigar primeiro

Os três experimentos que eu priorizaria são reorganização concorrente de uma tabela com escrita ativa, comparação de planos com `pg_plan_advice` e leitura em réplica com espera por LSN.

Cada um deve produzir uma evidência diferente: impacto da manutenção, comportamento das consultas e consistência percebida pela aplicação. O PostgreSQL 19 oferece novas ferramentas para essas investigações. A decisão de adotá-las deve se apoiar no resultado observado para o problema que queremos resolver.
