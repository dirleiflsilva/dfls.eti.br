---
title: "SQL da Semana #21 — Desafio SQL: identificar transações suspeitas com Window Functions"
date: 2026-12-17
draft: false
toc: true
slug: "sql-da-semana-21-transacoes-suspeitas-window-functions"
description: "Desafio SQL no PostgreSQL: use LAG, COUNT e SUM com Window Functions para sinalizar repetições e concentração de transações em uma janela temporal."
tags:
  - postgresql
  - sql
  - window-functions
  - lag
  - window-frames
  - sql-da-semana
topics:
  - PostgreSQL e SQL
series:
  - SQL da Semana
series_order: 21
---

Uma equipe precisa revisar transações aprovadas que aconteceram em sequência. Algumas repetem o mesmo valor em poucos segundos; outras concentram um montante elevado em um intervalo curto.

Somar tudo por conta esconde a transação que motivou o alerta. Precisamos preservar cada linha e compará-la com seu contexto: a operação anterior e os eventos próximos no tempo.

Neste desafio, vamos combinar `lag()`, `count()` e `sum()` como funções de janela no PostgreSQL. O cenário e os dados são sintéticos, com regras criadas para o exercício. Um alerta significa **candidato à revisão**; essas condições, isoladamente, não comprovam fraude.

## O desafio e suas regras

O relatório cobre **17/12/2026**, das 00:00 inclusive até as 00:00 de 18/12 exclusive, no deslocamento fixo **UTC−03:00**. Todas as transações são débitos positivos em reais, sem conversão de moedas.

Considere somente transações com situação `aprovada`. Para cada conta, sinalize a transação quando pelo menos uma regra for verdadeira:

1. **Repetição rápida:** o valor é igual ao da transação aprovada imediatamente anterior, e a diferença de tempo é de até **60 segundos**, inclusive. A sequência é definida por `(ocorrida_em, transacao_id)`.
2. **Concentração em cinco minutos:** no intervalo fechado de cinco minutos que termina no instante da transação, existem pelo menos **três aprovações**, somando **R$ 3.000,00 ou mais**. Inclua a própria transação e todas as aprovações com o mesmo timestamp.

As regras são independentes. Retorne uma linha por transação sinalizada, com ID, conta, valor, quantidade e soma da janela, além de dois indicadores booleanos que expliquem o alerta. Ordene por conta, instante e ID.

A análise é retrospectiva por instante: eventos com o mesmo timestamp já estão disponíveis como um conjunto. Para a primeira regra, o ID define a sequência de desempate do exercício. Para a segunda, todos os eventos simultâneos participam, qualquer que seja seu ID.

Tente escrever a consulta antes de avançar para a solução. Dois pontos merecem atenção: uma transação anterior à meia-noite pode explicar um alerta do dia seguinte, e cinco minutos não equivalem às últimas cinco linhas.

## Preparando os dados

Execute os blocos SQL na ordem apresentada, na mesma conexão de um banco de estudos. O schema `sql_semana_21` precisa estar livre. O roteiro começa com `BEGIN` e termina com `ROLLBACK`, desfazendo os objetos criados.

```sql
BEGIN;
SET LOCAL TIME ZONE INTERVAL '-03:00' HOUR TO MINUTE;

CREATE SCHEMA sql_semana_21;

CREATE TABLE sql_semana_21.transacoes (
    transacao_id integer PRIMARY KEY,
    conta_id     integer NOT NULL,
    ocorrida_em  timestamptz NOT NULL,
    valor        numeric(12, 2) NOT NULL CHECK (valor > 0),
    situacao     text NOT NULL
        CHECK (situacao IN ('aprovada', 'cancelada'))
);

INSERT INTO sql_semana_21.transacoes VALUES
    (101, 1, '2026-12-16 23:59:30-03',        100.00, 'aprovada'),
    (102, 1, '2026-12-17 00:00:00-03',        100.00, 'aprovada'),
    (103, 1, '2026-12-17 00:01:01-03',        100.00, 'aprovada'),
    (201, 2, '2026-12-17 10:00:00-03',        900.00, 'aprovada'),
    (202, 2, '2026-12-17 10:02:00-03',       1000.00, 'aprovada'),
    (203, 2, '2026-12-17 10:05:00-03',       1100.00, 'aprovada'),
    (204, 2, '2026-12-17 10:05:00.000001-03',  50.00, 'aprovada'),
    (301, 3, '2026-12-17 11:00:00-03',       1000.00, 'aprovada'),
    (302, 3, '2026-12-17 11:04:00-03',       1000.00, 'aprovada'),
    (303, 3, '2026-12-17 11:04:00-03',       1000.00, 'aprovada'),
    (401, 4, '2026-12-17 12:00:00-03',        100.00, 'aprovada'),
    (402, 4, '2026-12-17 12:00:30-03',        100.00, 'cancelada'),
    (403, 4, '2026-12-17 12:01:00-03',        100.00, 'aprovada'),
    (404, 4, '2026-12-17 12:02:01-03',        100.00, 'aprovada'),
    (501, 5, '2026-12-17 12:00:00-03',       1000.00, 'aprovada'),
    (601, 6, '2026-12-17 13:00:00-03',        900.00, 'aprovada'),
    (602, 6, '2026-12-17 13:02:00-03',        900.00, 'aprovada'),
    (603, 6, '2026-12-17 13:04:00-03',        900.00, 'aprovada'),
    (701, 7, '2026-12-17 23:59:30-03',         50.00, 'aprovada'),
    (702, 7, '2026-12-18 00:00:00-03',         50.00, 'aprovada');
```

Os timestamps têm deslocamento explícito, e `SET LOCAL` padroniza sua exibição durante a transação. A conta é a unidade de análise; se o identificador fosse único somente dentro de uma empresa, a chave da partição também precisaria incluir a empresa.

## Solução comentada

Vamos separar três etapas: selecionar aprovações com contexto suficiente, calcular os indicadores e filtrar os alertas do dia.

A view abaixo mantém os cálculos acessíveis para inspecionar também as linhas que não geraram alerta. Ela é uma view comum, sem materialização dos resultados.

```sql
CREATE VIEW sql_semana_21.indicadores AS
WITH contexto AS (
    SELECT transacao_id, conta_id, ocorrida_em, valor
    FROM sql_semana_21.transacoes
    WHERE situacao = 'aprovada'
      AND ocorrida_em >= TIMESTAMPTZ '2026-12-16 23:55:00-03'
      AND ocorrida_em <  TIMESTAMPTZ '2026-12-18 00:00:00-03'
), janelas AS (
    SELECT *,
        lag(ocorrida_em) OVER sequencia AS instante_anterior,
        lag(valor) OVER sequencia AS valor_anterior,
        count(*) OVER ultimos_cinco_minutos AS quantidade_5min,
        sum(valor) OVER ultimos_cinco_minutos AS total_5min
    FROM contexto
    WINDOW
        sequencia AS (
            PARTITION BY conta_id
            ORDER BY ocorrida_em, transacao_id
        ),
        ultimos_cinco_minutos AS (
            PARTITION BY conta_id
            ORDER BY ocorrida_em
            RANGE BETWEEN INTERVAL '5 minutes' PRECEDING AND CURRENT ROW
        )
)
SELECT *,
    coalesce(
        valor = valor_anterior
        AND ocorrida_em - instante_anterior <= INTERVAL '60 seconds',
        false
    ) AS repeticao_rapida,
    quantidade_5min >= 3 AND total_5min >= 3000.00 AS concentracao_5min
FROM janelas;

SELECT
    transacao_id,
    conta_id,
    ocorrida_em,
    valor,
    quantidade_5min,
    total_5min,
    repeticao_rapida,
    concentracao_5min
FROM sql_semana_21.indicadores
WHERE ocorrida_em >= TIMESTAMPTZ '2026-12-17 00:00:00-03'
  AND ocorrida_em <  TIMESTAMPTZ '2026-12-18 00:00:00-03'
  AND (repeticao_rapida OR concentracao_5min)
ORDER BY conta_id, ocorrida_em, transacao_id;
```

### Comparar com a aprovação anterior

`lag()` recupera o instante e o valor da linha anterior na conta, segundo a ordem declarada. Quando ela não existe no contexto, devolve `NULL`; `coalesce` transforma a condição desconhecida em `false`. Veja a [documentação de LAG](https://www.postgresql.org/docs/16/functions-window.html).

Como a ordenação começa pelo instante, a diferença temporal é não negativa. Nos empates, o ID define qual linha vem antes. Essa é uma convenção do exercício: um identificador de produção só deve exercer esse papel se a sequência tiver significado para o negócio.

O filtro de situação vem antes das janelas. Assim, a transação cancelada `402` não interrompe a sequência de aprovações nem entra no total.

### Contar eventos dentro de cinco minutos

`count(*)` e `sum(valor)` usam a mesma janela temporal. `PARTITION BY conta_id` isola as contas, enquanto `RANGE` delimita o intervalo pelos valores de `ocorrida_em`.

Para uma linha das 10:05, a moldura inclui eventos das 10:00 até as 10:05, com ambos os limites inclusivos. Se houver vários eventos às 10:05, todos entram. Ao usar `RANGE` com deslocamento, o PostgreSQL exige uma única expressão na ordenação; por isso essa janela não acrescenta o ID. A [sintaxe de funções de janela](https://www.postgresql.org/docs/16/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS) detalha os limites e o tratamento dos pares.

As duas janelas têm propósitos diferentes: uma define a sequência individual e outra analisa o conjunto do intervalo. `ROWS BETWEEN 4 PRECEDING AND CURRENT ROW` responderia sobre as últimas cinco linhas, mesmo que elas estivessem separadas por horas.

### Preservar o contexto antes de filtrar o dia

A leitura começa cinco minutos antes da meia-noite. Isso preserva o contexto necessário às duas regras para o primeiro instante do relatório.

O recuo é suficiente porque a regra de repetição só aceita diferenças de até um minuto, e a concentração exige cinco minutos. Um predecessor mais antigo que o contexto não poderia disparar a primeira regra. Se o relatório precisasse exibir a última transação anterior independentemente da distância, esse recorte não bastaria.

O filtro final mantém somente o dia solicitado. Calcular as janelas após remover todas as linhas de 16/12 faria a transação `102` perder sua referência anterior. A [ordem de processamento das funções de janela](https://www.postgresql.org/docs/16/tutorial-window.html) explica por que filtros que dependem do resultado devem ficar em uma consulta externa.

## Resultado esperado

O resultado tem **cinco transações**. A tabela resume os campos de diagnóstico, omitindo instante e valor para facilitar a comparação:

| ID | Conta | Quantidade em 5 min | Total em 5 min | Repetição rápida | Concentração |
|---:|---:|---:|---:|:---:|:---:|
| 102 | 1 | 2 | 200.00 | true | false |
| 203 | 2 | 3 | 3000.00 | false | true |
| 302 | 3 | 3 | 3000.00 | false | true |
| 303 | 3 | 3 | 3000.00 | true | true |
| 403 | 4 | 2 | 200.00 | true | false |

Alguns casos ajudam a revisar o significado das regras:

- `102` repete o valor de `101` após 30 segundos, atravessando a meia-noite.
- `203` alcança exatamente três aprovações e R$ 3.000,00. O evento das 10:00 está exatamente no limite inferior.
- `204`, um microssegundo depois, perde o evento das 10:00. Sua soma cai para R$ 2.150,00 e não dispara alerta.
- `302` e `303` compartilham a contagem e a soma porque ocorreram no mesmo instante. Somente `303` repete a aprovação imediatamente anterior em até um minuto.
- `403` repete `401` após exatamente 60 segundos; `404` está a 61 segundos da aprovação anterior.
- A conta 6 tem três aprovações na janela, mas soma R$ 2.700,00. A quantidade sozinha não basta.
- `501` é a primeira aprovação da conta 5. Ela não herda contexto de outra conta.
- `702` está exatamente no limite superior do relatório e permanece de fora.

## Investigação retrospectiva e alerta em tempo real

A soma de `302` já inclui `303`, pois a regra trata o timestamp como um conjunto. Isso é coerente com a análise retrospectiva proposta, mas não descreve necessariamente o que o sistema sabia quando recebeu `302`.

Para decidir na chegada de cada evento, defina uma ordem de processamento e quais eventos já estavam disponíveis. Uma consulta correlacionada pode combinar intervalo temporal com um desempate por sequência, mas isso muda a regra de inclusão dos pares. Acrescentar o ID à janela `RANGE` com deslocamento não é uma solução válida.

Eventos atrasados também podem alterar alertas calculados anteriormente. `ocorrida_em` representa o instante do evento; uma investigação sobre o conhecimento disponível em determinado momento exigiria registrar também o recebimento ou a vigência dos dados. A situação armazenada neste exemplo tampouco reconstrói mudanças históricas de aprovação e cancelamento.

## Variações do desafio

Faça cada variação separadamente, partindo dos dados originais:

1. Troque `OR` por `AND` no filtro dos indicadores. Somente `303` deve permanecer.
2. Exija menos de 60 segundos na repetição. `403` deixa de ser alerta; os outros quatro permanecem.
3. Aumente o limite da concentração para R$ 3.000,01. Permanecem somente `102`, `303` e `403`, pela regra de repetição.
4. Retire o contexto de 16/12 antes de calcular as janelas. `102` desaparece. Explique por que essa mudança perde um alerta válido da regra original.

Inspecione `sql_semana_21.indicadores` sem o filtro de alertas para conferir quantidade, soma e predecessor de cada linha. Essa visão intermediária ajuda a distinguir uma regra que não disparou de um evento eliminado antes do cálculo.

## Volume e custo da consulta

Uma tabela com vinte linhas permite conferir a lógica, mas não medir o custo de uma carga real. As janelas podem exigir ordenação, e contas com muitos eventos concentram trabalho na mesma partição.

Um índice por conta, instante e ID é um candidato quando a consulta restringe contas. Para relatórios diários sobre todas as contas, um caminho de acesso iniciado pelo instante pode merecer avaliação. As ordens diferentes das janelas também podem aparecer no plano. Use `EXPLAIN (ANALYZE, BUFFERS)` com volume e distribuição representativos, como no [episódio #17](/posts/sql-da-semana-17-explain-planos-execucao/), antes de escolher índices.

Os limites de 60 segundos, cinco minutos e R$ 3.000,00 são parâmetros didáticos. Um uso operacional exige calibrar regras com o histórico e acompanhar falsos positivos. Duas compras legítimas de mesmo valor também podem ocorrer em sequência.

Ao terminar os exercícios, na mesma conexão:

```sql
ROLLBACK;
```

Se algum comando falhar e a transação ficar abortada, execute `ROLLBACK` antes de começar novamente pelo `BEGIN`.

## Validação do roteiro

Os três blocos SQL deste artigo foram executados em **12/12/2026**, no **PostgreSQL 16.14**, com `ON_ERROR_STOP=1`. O resultado trouxe as cinco transações da tabela, com os mesmos totais e indicadores.

A validação complementar passou por **14 verificações**, incluindo comparação dos indicadores de todas as aprovações do dia com uma consulta correlacionada sem funções de janela, limites temporais, isolamento de contas, cancelamento, quatro variações e ausência do schema após `ROLLBACK`.

Na revisão de publicação, em **17/12/2026**, os três blocos foram executados novamente no PostgreSQL 16.14, assim como os cinco scripts do [laboratório publicado no commit `1f973ab`](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/1f973ab83266614e81d105c83440ea7927eaffa9/episodios/21-transacoes-suspeitas-window-functions). O roteiro completo passou pelas **16 verificações** do laboratório: além dos casos acima, confere a massa completa e os pares simultâneos. As comparações da massa, dos alertas e dos indicadores com a consulta de referência usam `EXCEPT ALL` nas duas direções, preservando multiplicidade.

O [registro publicado](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/1f973ab83266614e81d105c83440ea7927eaffa9/episodios/21-transacoes-suspeitas-window-functions/validacao-observada.txt) também documenta a execução no ambiente do laboratório. Essa validação confirma a lógica sobre a massa sintética; não é uma medição de desempenho em produção.

## Reproduzindo o laboratório

O [README do episódio](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/1f973ab83266614e81d105c83440ea7927eaffa9/episodios/21-transacoes-suspeitas-window-functions/README.md#preparação-e-execução) descreve a preparação do Compose. Os cinco arquivos complementam os exemplos deste artigo:

| Arquivo | Finalidade |
|---|---|
| `01-tabelas.sql` | Abre a transação, configura o fuso e cria schema e tabela |
| `02-dados.sql` | Carrega as vinte transações e coleta estatísticas |
| `03-consultas.sql` | Executa a solução, mostra os indicadores e apresenta um plano |
| `04-exercicio.sql` | Resolve as quatro variações independentes |
| `05-validacao.sql` | Confere os resultados e a limpeza após `ROLLBACK` |

Após preparar o Compose, abra o `psql` na raiz do repositório do laboratório:

```bash
docker compose exec postgres \
  psql -X -v ON_ERROR_STOP=1 -P pager=off -U postgres -d sql_da_semana
```

Ajuste usuário e banco se personalizou o `.env`. Dentro do `psql`:

```psql
\i /sql-da-semana/21-transacoes-suspeitas-window-functions/01-tabelas.sql
\i /sql-da-semana/21-transacoes-suspeitas-window-functions/02-dados.sql
\i /sql-da-semana/21-transacoes-suspeitas-window-functions/03-consultas.sql
\i /sql-da-semana/21-transacoes-suspeitas-window-functions/04-exercicio.sql
\i /sql-da-semana/21-transacoes-suspeitas-window-functions/05-validacao.sql
```

**Execute os cinco arquivos em ordem, na mesma conexão, sem `COMMIT` entre etapas.** Os scripts controlam `BEGIN` e `ROLLBACK`; não use `--single-transaction` nem uma transação externa. Se executou os exemplos do artigo, conclua o `ROLLBACK` antes de iniciar o roteiro completo. O schema precisa estar livre.

A execução bem-sucedida termina com `NOTICE: Validação do episódio 21 concluída com sucesso (16 verificações).` Em caso de erro, execute `ROLLBACK` na mesma conexão antes de recomeçar.

## Para continuar

O [episódio #06](/posts/sql-da-semana-06-window-functions-postgresql/) introduz rankings e acumulados. O [episódio #14](/posts/sql-da-semana-14-window-frames-saldos-movimentacoes-acumuladas/) aprofunda as molduras `ROWS`, `RANGE` e `GROUPS`.

Aqui, o desafio é transformar uma suspeita em critérios verificáveis: qual conta está sendo analisada, qual aprovação vem antes, quais instantes entram no intervalo e quais motivos justificam cada alerta. Preservar esses indicadores torna o resultado mais fácil de revisar.

## Referências

- [PostgreSQL 16 — funções de janela e LAG](https://www.postgresql.org/docs/16/functions-window.html)
- [PostgreSQL 16 — sintaxe, molduras e limites de RANGE](https://www.postgresql.org/docs/16/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
- [PostgreSQL 16 — tutorial e filtros em consultas com funções de janela](https://www.postgresql.org/docs/16/tutorial-window.html)
