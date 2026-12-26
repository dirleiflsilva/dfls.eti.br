---
title: "SQL da Semana #22 — Dica SQL: agregações com GROUPING SETS"
date: 2026-12-26
draft: false
toc: true
slug: "sql-da-semana-22-agregacoes-grouping-sets"
description: "Calcule faturamento por filial e canal, subtotais e total geral com GROUPING SETS no PostgreSQL, distinguindo NULL dos dados com GROUPING()."
tags:
  - postgresql
  - sql
  - grouping-sets
  - agregacoes
  - sql-da-semana
topics:
  - PostgreSQL e SQL
series:
  - SQL da Semana
series_order: 22
---

Um relatório de faturamento precisa mostrar o valor vendido por filial e canal, o subtotal de cada filial e o total geral. São três níveis de agregação sobre o mesmo conjunto de vendas.

Uma solução possível é escrever três consultas e reuni-las com `UNION ALL`. Com `GROUPING SETS`, podemos declarar esses agrupamentos no mesmo `GROUP BY` e manter o filtro do relatório em um único lugar.

Nesta dica, vamos montar um exemplo original com dados sintéticos, incluindo uma venda cujo canal não foi informado. Esse detalhe ajuda a entender por que um `NULL` no resultado nem sempre significa subtotal.

## Preparando as vendas

Execute os blocos SQL na ordem apresentada, na mesma conexão de um banco de estudos. O schema `sql_semana_22` precisa estar livre. O roteiro usa `BEGIN` e termina com `ROLLBACK`, desfazendo os objetos e dados criados.

Cada linha representa uma venda, com valor positivo em reais e uma única filial. O período é dezembro de 2026; vendas canceladas ficam fora do faturamento.

```sql
BEGIN;

CREATE SCHEMA sql_semana_22;

CREATE TABLE sql_semana_22.vendas (
    venda_id integer PRIMARY KEY,
    emitida_em date NOT NULL,
    filial text NOT NULL,
    canal text,
    valor numeric(12, 2) NOT NULL CHECK (valor > 0),
    situacao text NOT NULL
        CHECK (situacao IN ('faturada', 'cancelada'))
);

INSERT INTO sql_semana_22.vendas VALUES
    (1, '2026-12-01', '01', 'loja',   100.00, 'faturada'),
    (2, '2026-12-05', '01', 'loja',   150.00, 'faturada'),
    (3, '2026-12-10', '01', 'online', 200.00, 'faturada'),
    (4, '2026-12-12', '01', NULL,      50.00, 'faturada'),
    (5, '2026-12-15', '02', 'loja',   300.00, 'faturada'),
    (6, '2026-12-20', '02', 'online', 400.00, 'faturada'),
    (7, '2026-12-24', '02', 'online', 100.00, 'cancelada'),
    (8, '2026-11-30', '01', 'loja',   900.00, 'faturada'),
    (9, '2027-01-01', '02', 'loja',   800.00, 'faturada');

CREATE VIEW sql_semana_22.base AS
SELECT venda_id, filial, canal, valor
FROM sql_semana_22.vendas
WHERE situacao = 'faturada'
  AND emitida_em >= DATE '2026-12-01'
  AND emitida_em <  DATE '2027-01-01';
```

A view comum apenas dá nome ao recorte; ela não armazena o resultado. As vendas 7, 8 e 9 permitem conferir o cancelamento e os dois limites do período.

## Declarando os três agrupamentos

```sql
CREATE VIEW sql_semana_22.resumo AS
SELECT
    filial,
    canal,
    GROUPING(filial, canal) AS nivel,
    count(*) AS quantidade,
    sum(valor) AS faturamento
FROM sql_semana_22.base
GROUP BY GROUPING SETS (
    (filial, canal),
    (filial),
    ()
);

SELECT filial, canal, nivel, quantidade, faturamento
FROM sql_semana_22.resumo
ORDER BY filial NULLS LAST, nivel, canal NULLS LAST;
```

Cada item define as chaves de uma agregação: `(filial, canal)` detalha a combinação, `(filial)` reúne os canais da filial e `()` calcula o total geral. A [documentação de GROUPING SETS](https://www.postgresql.org/docs/16/queries-table-expressions.html#QUERIES-GROUPING-SETS) descreve essa composição.

O resultado tem oito linhas. Na tabela abaixo, `NULL` representa um valor nulo SQL, e os valores monetários usam ponto decimal, como na saída do `psql`:

| Filial | Canal | Nível | Quantidade | Faturamento |
|---|---|---:|---:|---:|
| 01 | loja | 0 | 2 | 250.00 |
| 01 | online | 0 | 1 | 200.00 |
| 01 | NULL | 0 | 1 | 50.00 |
| 01 | NULL | 1 | 4 | 500.00 |
| 02 | loja | 0 | 1 | 300.00 |
| 02 | online | 0 | 1 | 400.00 |
| 02 | NULL | 1 | 2 | 700.00 |
| NULL | NULL | 3 | 6 | 1200.00 |

O `ORDER BY` deixa o detalhe de cada filial antes do respectivo subtotal, com o total geral ao final. O agrupamento, sozinho, não garante essa ordem.

## NULL do dado ou NULL do subtotal?

Na filial 01, duas linhas exibem canal nulo. Uma representa a venda de R$ 50,00 sem canal informado. A outra soma todos os canais da filial, chegando a R$ 500,00.

`GROUPING()` identifica quais expressões foram omitidas pelo agrupamento daquela linha. Em `GROUPING(filial, canal)`, o argumento à direita ocupa o bit menos significativo:

| Nível | Filial omitida? | Canal omitido? | Significado neste relatório |
|---:|---|---|---|
| 0 | Não | Não | Detalhe por filial e canal |
| 1 | Não | Sim | Subtotal por filial |
| 3 | Sim | Sim | Total geral |

O nível 0 continua sendo detalhe mesmo quando o canal armazenado é `NULL`. O valor 2 apareceria se acrescentássemos o agrupamento `(canal)`: filial omitida, canal presente. A [referência de operações de agrupamento](https://www.postgresql.org/docs/16/functions-aggregate.html#FUNCTIONS-GROUPING-TABLE) explica essa máscara.

Podemos usar o nível para produzir rótulos de apresentação:

```sql
SELECT
    CASE WHEN nivel = 3 THEN 'Todas as filiais'
         ELSE filial END AS filial,
    CASE WHEN nivel IN (1, 3) THEN 'Todos os canais'
         ELSE coalesce(canal, 'Canal não informado') END AS canal,
    CASE nivel
        WHEN 0 THEN 'Detalhe'
        WHEN 1 THEN 'Subtotal da filial'
        WHEN 3 THEN 'Total geral'
    END AS tipo,
    quantidade,
    faturamento
FROM sql_semana_22.resumo
ORDER BY resumo.filial NULLS LAST, nivel, resumo.canal NULLS LAST;
```

A ordenação usa as colunas originais da view, preservando a posição dos totais. Os rótulos servem à exibição; em uma exportação, mantenha também o nível e as chaves originais para identificar as linhas sem depender de textos.

Aplicar apenas `coalesce(canal, 'Todos os canais')` daria o mesmo rótulo ao subtotal e ao canal desconhecido. A decisão sobre o tipo da linha precisa vir de `GROUPING()`, antes de tratar o nulo do dado.

## Totais em níveis diferentes não devem ser somados

As mesmas seis vendas participam do detalhe, dos subtotais e do total geral. Somar toda a coluna `faturamento` do resumo produziria **3600.00**, contando cada venda três vezes.

Para obter somente o total geral da view, filtre o nível:

```sql
SELECT quantidade, faturamento
FROM sql_semana_22.resumo
WHERE nivel = 3;
```

O resultado é **6 vendas e 1200.00**. Esse cuidado também vale para ferramentas de BI que recebem detalhes e totais na mesma fonte.

Aqui, quantidade e faturamento são aditivos entre grupos de um mesmo nível. Se o relatório ganhar um ticket médio, calcule `sum(valor) / count(*)` em cada agrupamento. A média simples das médias dos canais não considera que cada canal pode ter uma quantidade diferente de vendas.

## Quando usar ROLLUP ou CUBE?

Para estas duas dimensões, `ROLLUP(filial, canal)` gera os mesmos agrupamentos escolhidos: `(filial, canal)`, `(filial)` e `()`. Já `CUBE(filial, canal)` acrescenta `(canal)`, oferecendo também o total de cada canal entre filiais.

`GROUPING SETS` permite listar exatamente os recortes exigidos pelo relatório. Para incluir totais por canal, acrescente `(canal)` à lista e trate o nível 2 na apresentação. Quando houver várias dimensões, essa escolha explícita ajuda a limitar a saída às combinações úteis.

A consulta concentra a definição do relatório, mas isso não estabelece um ganho universal de desempenho sobre `UNION ALL`. Compare planos com `EXPLAIN (ANALYZE, BUFFERS)` em uma carga representativa, incluindo os filtros e os agrupamentos necessários. O exemplo pequeno verifica a semântica; não é um benchmark.

## Exercícios para conferir o entendimento

1. Inclua `(canal)` nos agrupamentos. Devem surgir três linhas de nível 2: loja com **550.00**, online com **600.00** e canal nulo com **50.00**. O resultado completo terá onze linhas.
2. No filtro da consulta agregada, selecione somente a filial 01. O total geral desse recorte deve ser **500.00**, com quantidade **4**. O total sempre respeita o conjunto filtrado antes da agregação.
3. Use um período sem vendas. Com `()` entre os agrupamentos, haverá uma linha de total geral com `count(*) = 0` e `sum(valor) = NULL`. Se o contrato do relatório exigir zero, aplique `coalesce(sum(valor), 0)`; documente essa escolha.

O terceiro caso também mostra por que ausência de vendas merece uma regra explícita de apresentação. A [referência das agregações](https://www.postgresql.org/docs/16/functions-aggregate.html) descreve o comportamento de `count` e `sum` sem linhas de entrada.

Ao terminar, na mesma conexão:

```sql
ROLLBACK;
```

Se ocorrer um erro e a transação ficar abortada, execute `ROLLBACK` antes de recomeçar pelo primeiro bloco.

## Validação do exemplo

Os cinco blocos SQL deste artigo foram executados em sequência no **PostgreSQL 16.14**, com `ON_ERROR_STOP=1`, incluindo os rótulos e o rollback. Uma execução separada aprovou oito verificações: resultado completo com multiplicidade, equivalência com `UNION ALL`, soma indevida entre níveis, exercício por canal, filtro por filial, entrada vazia, equivalência com `ROLLUP` e ausência do schema após rollback. A validação usa dados sintéticos e não mede desempenho.

O [laboratório publicado no commit `395c1a3`](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/395c1a3df80581636259ec20be0148a3ffcad846/episodios/22-agregacoes-grouping-sets) amplia essa conferência para **12 verificações**, incluindo a massa completa, os IDs do recorte, os rótulos e a equivalência com `CUBE`. As comparações de conjuntos usam `EXCEPT ALL` nas duas direções, preservando multiplicidade. O [registro de validação observado em 20/12/2026](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/395c1a3df80581636259ec20be0148a3ffcad846/episodios/22-agregacoes-grouping-sets/validacao-observada.txt) documenta a execução no PostgreSQL 16.14 e o encerramento com sucesso.

## Reproduzindo o laboratório

O [README do episódio](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/395c1a3df80581636259ec20be0148a3ffcad846/episodios/22-agregacoes-grouping-sets/README.md#preparação-e-execução) descreve a preparação do Compose. Os cinco arquivos complementam os exemplos deste artigo:

| Arquivo | Finalidade |
|---|---|
| `01-tabelas.sql` | Abre a transação e cria schema e tabela |
| `02-dados.sql` | Carrega as nove vendas e coleta estatísticas |
| `03-consultas.sql` | Mostra o resumo, rótulos, alternativas e plano |
| `04-exercicio.sql` | Resolve as três variações sem alterar os dados |
| `05-validacao.sql` | Executa 12 verificações, incluindo a limpeza após `ROLLBACK` |

Após preparar o Compose, abra o `psql` na raiz do repositório do laboratório:

```bash
docker compose exec postgres \
  psql -X -v ON_ERROR_STOP=1 -P pager=off -P null=NULL -U postgres -d sql_da_semana
```

A opção `-P null=NULL` torna os nulos visíveis na saída. Ajuste usuário e banco se personalizou o `.env`. Dentro do `psql`:

```psql
\i /sql-da-semana/22-agregacoes-grouping-sets/01-tabelas.sql
\i /sql-da-semana/22-agregacoes-grouping-sets/02-dados.sql
\i /sql-da-semana/22-agregacoes-grouping-sets/03-consultas.sql
\i /sql-da-semana/22-agregacoes-grouping-sets/04-exercicio.sql
\i /sql-da-semana/22-agregacoes-grouping-sets/05-validacao.sql
```

**Execute os cinco arquivos em ordem, na mesma conexão, sem `COMMIT` entre etapas.** Não use `--single-transaction` nem uma transação externa. Se executou os exemplos do artigo, conclua o `ROLLBACK` antes de iniciar o roteiro completo. O schema precisa estar livre; em caso de erro, execute `ROLLBACK` na mesma conexão antes de recomeçar.

A execução bem-sucedida termina com `NOTICE: Validação do episódio 22 concluída com sucesso (12 verificações).`

Para relatórios com vários níveis, comece pelas perguntas: quais combinações devem aparecer, como distinguir cada nível e o que um campo ausente significa. Com essas decisões explícitas, `GROUPING SETS` reúne detalhe e totais em uma consulta que pode ser conferida linha a linha.
