---
title: "SQL da Semana #23 — Desafio SQL: investigar inconsistência em pagamentos"
date: 2026-12-31
draft: false
toc: true
slug: "sql-da-semana-23-investigar-inconsistencia-pagamentos"
description: "Investigue divergências entre títulos e pagamentos no PostgreSQL com agregação, FULL JOIN e CASE, preservando ausências e explicando cada alerta."
tags:
  - postgresql
  - sql
  - joins
  - agregacoes
  - conciliacao
  - sql-da-semana
topics:
  - PostgreSQL e SQL
series:
  - SQL da Semana
series_order: 23
---

O fechamento trouxe uma diferença entre os títulos e os pagamentos de uma integração. Conferir apenas o total geral não explica o problema: um pagamento a maior pode compensar outro a menor, e um pagamento sem título pode desaparecer em um `INNER JOIN`.

Neste desafio, vamos montar uma consulta que entregue uma linha por referência investigada, com valor do título, total pago e motivo da divergência. O cenário e os dados são originais e sintéticos, em uma base própria de integração, sem depender de tabelas de um ERP.

## O desafio e suas regras

A base de títulos representa a posição de fechamento de **31/12/2026**. Todos os títulos carregados pertencem a essa posição. Nos pagamentos, considere somente a situação `confirmado` e instantes **anteriores a 01/01/2027 às 00:00, UTC−03:00**. Não há limite inferior: um pagamento de novembro também pode quitar um título dessa posição.

Cada título tem um identificador global neste exercício e pode receber vários pagamentos. Todos os valores são positivos, em reais, com duas casas decimais. Não há juros, descontos, estornos ou conversão de moeda.

Retorne uma linha por referência que se enquadre em uma destas condições:

1. **Pagamento sem título:** há pagamento elegível, mas a referência não existe na base de títulos.
2. **Título cancelado com pagamento:** o título está cancelado e recebeu pagamento elegível.
3. **Título ativo sem pagamento:** nenhum pagamento elegível foi encontrado.
4. **Pagamento parcial:** o total pago é menor que o valor de um título ativo.
5. **Pagamento a maior:** o total pago é maior que o valor de um título ativo.

Título ativo quitado e título cancelado sem pagamento ficam fora dos alertas. A classificação segue a ordem acima: um título cancelado com pagamento recebe esse motivo mesmo quando os valores coincidem.

Mostre também a quantidade de pagamentos elegíveis e o saldo `valor do título − total pago`. Para uma referência sem título, mantenha valor e saldo como `NULL`: falta a obrigação de referência para calcular esse saldo.

Um alerta pede investigação. Pagamento parcial pode ser legítimo; o exercício aponta a diferença em relação à quitação integral, sem concluir que houve erro operacional ou fraude.

## Preparando os dados

Execute os blocos em ordem, na mesma conexão de um banco de estudos. O schema `sql_semana_23` precisa estar livre. O roteiro abre uma transação e termina com `ROLLBACK`, desfazendo os objetos criados.

```sql
BEGIN;
SET LOCAL TIME ZONE INTERVAL '-03:00' HOUR TO MINUTE;

CREATE SCHEMA sql_semana_23;

CREATE TABLE sql_semana_23.titulos (
    titulo_id integer PRIMARY KEY,
    valor numeric(12, 2) NOT NULL CHECK (valor > 0),
    situacao text NOT NULL CHECK (situacao IN ('ativo', 'cancelado'))
);

CREATE TABLE sql_semana_23.pagamentos (
    pagamento_id integer PRIMARY KEY,
    titulo_id integer NOT NULL,
    ocorrido_em timestamptz NOT NULL,
    valor numeric(12, 2) NOT NULL CHECK (valor > 0),
    situacao text NOT NULL CHECK (situacao IN ('confirmado', 'cancelado'))
);

INSERT INTO sql_semana_23.titulos VALUES
    (1,  100.00, 'ativo'),
    (2,  200.00, 'ativo'),
    (3,  300.00, 'ativo'),
    (4,  150.00, 'ativo'),
    (5,  100.00, 'ativo'),
    (6,  120.00, 'cancelado'),
    (7,   80.00, 'ativo'),
    (8,   50.00, 'ativo'),
    (9,   75.00, 'ativo'),
    (10, 120.00, 'cancelado');

INSERT INTO sql_semana_23.pagamentos VALUES
    (101,   1, '2026-12-01 10:00:00-03', 100.00, 'confirmado'),
    (102,   3, '2026-12-02 10:00:00-03', 100.00, 'confirmado'),
    (103,   4, '2026-12-03 10:00:00-03', 200.00, 'confirmado'),
    (104,   5, '2026-12-04 10:00:00-03',  40.00, 'confirmado'),
    (105,   5, '2026-12-05 10:00:00-03',  60.00, 'confirmado'),
    (106,   5, '2026-12-06 10:00:00-03',  50.00, 'cancelado'),
    (107,   6, '2026-12-07 10:00:00-03', 120.00, 'confirmado'),
    (108,   7, '2026-12-08 10:00:00-03',  80.00, 'cancelado'),
    (109,   8, '2027-01-01 00:00:00-03',  50.00, 'confirmado'),
    (110,   9, '2026-11-30 23:59:59-03',  75.00, 'confirmado'),
    (111, 999, '2026-12-31 23:59:59-03',  40.00, 'confirmado'),
    (112, 998, '2026-12-10 10:00:00-03',  30.00, 'cancelado'),
    (113,   1, '2026-12-11 10:00:00-03',  20.00, 'cancelado'),
    (114,   2, '2027-01-01 00:00:00-03', 200.00, 'confirmado');
```

A ausência de chave estrangeira em `pagamentos.titulo_id` é intencional: esta tabela simula uma entrada de integração ainda não conciliada, na qual referências ausentes precisam ser diagnosticadas. Não é uma recomendação para retirar integridade referencial de um modelo transacional.

Antes de continuar, tente resolver o desafio. Qual lado do relacionamento precisa ser preservado? Em que momento você deve somar os pagamentos?

## Solução comentada

Primeiro, filtre e agregue os pagamentos por título. Depois, una esse resultado aos títulos e classifique cada referência.

```sql
CREATE VIEW sql_semana_23.conciliacao AS
WITH pagos AS (
    SELECT
        titulo_id,
        count(*) AS quantidade_pagamentos,
        sum(valor) AS total_pago
    FROM sql_semana_23.pagamentos
    WHERE situacao = 'confirmado'
      AND ocorrido_em < TIMESTAMPTZ '2027-01-01 00:00:00-03'
    GROUP BY titulo_id
), base AS (
    SELECT
        coalesce(t.titulo_id, p.titulo_id) AS titulo_id,
        t.titulo_id IS NOT NULL AS titulo_encontrado,
        t.situacao,
        t.valor AS valor_titulo,
        coalesce(p.quantidade_pagamentos, 0) AS quantidade_pagamentos,
        coalesce(p.total_pago, 0.00) AS total_pago
    FROM sql_semana_23.titulos AS t
    FULL JOIN pagos AS p ON p.titulo_id = t.titulo_id
)
SELECT *,
    valor_titulo - total_pago AS saldo,
    CASE
        WHEN NOT titulo_encontrado
            THEN 'pagamento_sem_titulo'
        WHEN situacao = 'cancelado' AND quantidade_pagamentos > 0
            THEN 'titulo_cancelado_com_pagamento'
        WHEN situacao = 'cancelado'
            THEN 'sem_divergencia'
        WHEN quantidade_pagamentos = 0
            THEN 'titulo_sem_pagamento'
        WHEN total_pago < valor_titulo
            THEN 'pagamento_parcial'
        WHEN total_pago > valor_titulo
            THEN 'pagamento_a_maior'
        ELSE 'sem_divergencia'
    END AS motivo
FROM base;

SELECT
    titulo_id,
    valor_titulo,
    quantidade_pagamentos,
    total_pago,
    saldo,
    motivo
FROM sql_semana_23.conciliacao
WHERE motivo <> 'sem_divergencia'
ORDER BY titulo_id;
```

A view comum mantém disponíveis também os casos sem divergência. Ela dá nome à consulta e não armazena seus resultados.

### Agregar antes de juntar

O título 5 tem dois pagamentos confirmados, de R$ 40,00 e R$ 60,00. A CTE `pagos` os transforma em uma única linha: quantidade 2 e total R$ 100,00.

Isso estabelece a granularidade do relatório: uma linha por referência. Se juntássemos títulos aos pagamentos e somássemos `t.valor`, o valor do título 5 seria repetido a cada pagamento. Com itens ou eventos adicionais no mesmo join, a multiplicação poderia atingir também o total pago.

Agregue cada relação de detalhe na granularidade desejada antes de combiná-las. `SUM(DISTINCT valor)` não corrige esse problema: dois pagamentos legítimos podem ter o mesmo valor.

### Preservar ausências dos dois lados

O `FULL JOIN` preserva os títulos sem pagamento e os pagamentos agregados sem título. O indicador `titulo_encontrado` usa a chave primária de `titulos`, que não admite nulos, para reconhecer a ausência.

Um `INNER JOIN` perderia os dois tipos de ausência. Um `LEFT JOIN` partindo dos títulos preservaria títulos sem pagamento, mas perderia a referência 999. A [documentação de joins do PostgreSQL](https://www.postgresql.org/docs/16/queries-table-expressions.html#QUERIES-JOIN) descreve essas diferenças.

O filtro dos pagamentos fica dentro da CTE, antes do join. Aplicar um filtro de situação do lado dos pagamentos em um `WHERE` após um outer join pode eliminar justamente as linhas sem correspondência que queremos investigar.

### Usar zero onde a regra permite

Sem pagamentos elegíveis, a linha de `pagos` não existe. Nesse caso, `coalesce` apresenta quantidade e total como zero. A documentação de [funções de agregação](https://www.postgresql.org/docs/16/functions-aggregate.html) também distingue a contagem da soma quando não há entradas.

Para a referência 999, o valor do título continua nulo. Transformá-lo em zero produziria um saldo de −R$ 40,00 e confundiria uma obrigação desconhecida com uma obrigação de valor zero.

O saldo é uma diferença aritmética para diagnóstico. Em um título cancelado, não representa uma cobrança ainda devida; o motivo informa como interpretar a linha.

## Resultado esperado

A consulta retorna **sete alertas**, ordenados pela referência. `NULL` indica nulo SQL; os valores usam ponto decimal, como na saída do `psql`.

| Título | Valor do título | Quantidade | Total pago | Saldo | Motivo |
|---:|---:|---:|---:|---:|---|
| 2 | 200.00 | 0 | 0.00 | 200.00 | titulo_sem_pagamento |
| 3 | 300.00 | 1 | 100.00 | 200.00 | pagamento_parcial |
| 4 | 150.00 | 1 | 200.00 | -50.00 | pagamento_a_maior |
| 6 | 120.00 | 1 | 120.00 | 0.00 | titulo_cancelado_com_pagamento |
| 7 | 80.00 | 0 | 0.00 | 80.00 | titulo_sem_pagamento |
| 8 | 50.00 | 0 | 0.00 | 50.00 | titulo_sem_pagamento |
| 999 | NULL | 1 | 40.00 | NULL | pagamento_sem_titulo |

O título 6 mostra por que comparar apenas valores não basta: o saldo é zero, mas o título está cancelado. O título 7 possui um pagamento na tabela, porém ele foi cancelado e não participa da conciliação.

Os títulos 2 e 8 têm pagamentos exatamente no limite superior, já em janeiro. Ambos ficam sem pagamento na posição de dezembro. Em sentido oposto, o pagamento de novembro quita o título 9: restringir a consulta aos movimentos de dezembro criaria um alerta indevido.

Os títulos 1, 5 e 9 estão quitados. O título 10 está cancelado sem pagamento. A referência 998 aparece apenas em um pagamento cancelado e nem entra na base conciliada. São **onze referências conciliadas**: dez títulos e uma referência ausente com pagamento elegível.

## Variações do desafio

Parta dos dados originais para cada variação e inspecione a view novamente:

1. Substitua o `FULL JOIN` por `LEFT JOIN`. O alerta 999 desaparece e restam seis. Explique qual pergunta deixa de ser respondida.
2. Inclua o limite superior, trocando `<` por `<=`. Os títulos 2 e 8 passam a quitados; restam cinco alertas. Essa variação muda a posição temporal do relatório.
3. Na mesma transação, altere o pagamento 105 de R$ 60,00 para R$ 40,00. O título 5 passa a parcial, com dois pagamentos, total R$ 80,00 e saldo R$ 20,00. Restam oito alertas. Uma soma com `DISTINCT` contaria apenas R$ 40,00.

Ao terminar, na mesma conexão:

```sql
ROLLBACK;
```

Se algum comando falhar e a transação ficar abortada, execute `ROLLBACK` antes de recomeçar pelo `BEGIN`.

## Validação do roteiro

Os três blocos SQL deste artigo foram executados em **27/12/2026**, no **PostgreSQL 16.14**, com `ON_ERROR_STOP=1`. A consulta retornou os sete alertas apresentados, com os mesmos valores, quantidades, saldos e motivos.

A validação complementar passou por **dez verificações**: comparação das onze referências e de todos os indicadores com um resultado literal usando `EXCEPT ALL` nas duas direções; conjunto de alertas; conservação da quantidade e do valor dos pagamentos elegíveis; três variações; ausência de pagamentos; ambas as tabelas vazias; ausência de títulos; e remoção do schema após `ROLLBACK`.

Essa execução confirma o comportamento sobre a massa sintética e não mede desempenho em produção.

O [laboratório publicado no commit `7ce54b3`](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/7ce54b3209b2cbb54c99440fed2de3eea76592be/episodios/23-investigar-inconsistencia-pagamentos) amplia essa conferência para **12 verificações**, incluindo as massas completas de títulos e pagamentos, mesmo os registros excluídos da conciliação. O [registro de validação observado em 31/12/2026](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/7ce54b3209b2cbb54c99440fed2de3eea76592be/episodios/23-investigar-inconsistencia-pagamentos/validacao-observada.txt) documenta a execução no PostgreSQL 16.14 e o encerramento com sucesso. As comparações de conjuntos usam `EXCEPT ALL` nas duas direções, preservando multiplicidade.

## Reproduzindo o laboratório

O [README do episódio](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/7ce54b3209b2cbb54c99440fed2de3eea76592be/episodios/23-investigar-inconsistencia-pagamentos/README.md#preparação-e-execução) descreve a preparação do Compose. Os cinco arquivos complementam os exemplos deste artigo:

| Arquivo | Finalidade |
|---|---|
| `01-tabelas.sql` | Abre a transação, define UTC−03:00 e cria schema e tabelas |
| `02-dados.sql` | Carrega os dez títulos e quatorze pagamentos e coleta estatísticas |
| `03-consultas.sql` | Cria a view e mostra alertas e posição completa |
| `04-exercicio.sql` | Resolve as três variações e restaura os dados |
| `05-validacao.sql` | Executa 12 verificações e confere a limpeza após `ROLLBACK` |

Após preparar o Compose, abra o `psql` na raiz do repositório do laboratório:

```bash
docker compose exec postgres \
  psql -X -v ON_ERROR_STOP=1 -P pager=off -P null=NULL -U postgres -d sql_da_semana
```

A opção `-P null=NULL` torna os nulos visíveis na saída. Ajuste usuário e banco se personalizou o `.env`. Dentro do `psql`:

```psql
\i /sql-da-semana/23-investigar-inconsistencia-pagamentos/01-tabelas.sql
\i /sql-da-semana/23-investigar-inconsistencia-pagamentos/02-dados.sql
\i /sql-da-semana/23-investigar-inconsistencia-pagamentos/03-consultas.sql
\i /sql-da-semana/23-investigar-inconsistencia-pagamentos/04-exercicio.sql
\i /sql-da-semana/23-investigar-inconsistencia-pagamentos/05-validacao.sql
```

**Execute os cinco arquivos em ordem, na mesma conexão, sem `COMMIT` entre etapas.** Não use `--single-transaction` nem uma transação externa. Se executou os exemplos do artigo, conclua o `ROLLBACK` antes de iniciar o roteiro completo. O schema precisa estar livre; em caso de erro, execute `ROLLBACK` na mesma conexão antes de recomeçar.

A execução bem-sucedida termina com `NOTICE: Validação do episódio 23 concluída com sucesso (12 verificações).`

## Da divergência à investigação

Antes de aplicar esse padrão a uma integração, defina a chave completa de conciliação. Empresa, filial, parcela e moeda podem fazer parte dela. Agrupar apenas pelo número visível de um documento pode misturar obrigações distintas.

Também é preciso distinguir o instante do pagamento do instante de recebimento pela integração. Este exercício usa uma posição de títulos fornecida para o fechamento e as situações de pagamentos carregadas na base; ele não reconstrói mudanças históricas de situação nem o que o sistema sabia em cada momento. Uma auditoria histórica exigiria eventos ou versões com vigência e recebimento registrados.

Duplicidade de importação exige uma chave de idempotência ou uma identidade de origem confiável. Mesmo valor e mesmo título, sozinhos, não provam duplicidade. Estornos, abatimentos e tolerâncias monetárias também precisam de regras próprias antes de entrar no cálculo.

Para volumes reais, avalie o plano e a distribuição dos dados com `EXPLAIN (ANALYZE, BUFFERS)`, como no [episódio #17](/posts/sql-da-semana-17-explain-planos-execucao/). Esta massa pequena serve para conferir a lógica, sem sustentar conclusões de desempenho.

O [episódio #19](/posts/sql-da-semana-19-clientes-inativos-anti-join/) explora ausências com anti-join, e o [episódio #22](/posts/sql-da-semana-22-agregacoes-grouping-sets/) trata de níveis de agregação. Aqui, a investigação combina as duas preocupações: preservar o que está faltando e somar cada pagamento uma única vez.
