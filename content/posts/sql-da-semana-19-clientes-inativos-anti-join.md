---
title: "SQL da Semana #19 — Desafio SQL: encontrar clientes inativos com anti-join"
date: 2026-12-03
draft: false
toc: true
slug: "sql-da-semana-19-clientes-inativos-anti-join"
description: "Desafio SQL no PostgreSQL: encontre clientes inativos com NOT EXISTS e LEFT JOIN, defina a janela de compras e entenda a armadilha de NULL em NOT IN."
tags:
  - postgresql
  - sql
  - anti-join
  - not-exists
  - joins
  - sql-da-semana
topics:
  - PostgreSQL e SQL
series:
  - SQL da Semana
series_order: 19
---

Uma equipe comercial quer encontrar clientes que deixaram de comprar. O pedido parece direto: listar quem não fez nenhum pedido nos últimos meses.

Antes de escrever o SQL, porém, precisamos definir o que conta como compra. Um pedido cancelado mantém o cliente ativo? Um cliente cadastrado ontem já deveria aparecer na lista? E uma compra exatamente na data de corte?

Neste desafio, vamos trabalhar com uma regra explícita e procurar a ausência de um relacionamento que a satisfaça. Esse padrão é conhecido como **anti-join**: retornar linhas de um conjunto para as quais não existe correspondência qualificada no outro.

> O [laboratório do episódio 19](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/d2064f02fd8aada02f5cb137ea281424a502d573/episodios/19-clientes-inativos-anti-join) reúne os cinco scripts completos e o [registro de validação de 03/12/2026](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/d2064f02fd8aada02f5cb137ea281424a502d573/episodios/19-clientes-inativos-anti-join/validacao-observada.txt), no PostgreSQL **16.14**. Tente resolver o desafio antes de consultar os gabaritos.

## O desafio e suas regras

A referência do relatório é **01/12/2026 às 00:00**. A janela de compras vai de **01/09/2026 às 00:00, inclusive, até 01/12/2026 às 00:00, exclusive**.

Queremos listar os clientes que atendem simultaneamente a estas condições:

1. Foram cadastrados antes do início da janela, em 01/09.
2. Não possuem nenhum pedido com situação `concluido` dentro da janela.

Pedidos `pendente` e `cancelado` não contam como compra. Clientes sem nenhum pedido podem entrar no resultado, desde que atendam ao critério de cadastro. Pedidos realizados a partir da referência do relatório também não contam nessa análise histórica.

Aqui, **inativo significa sem compra concluída na janela**, mesmo que o cliente nunca tenha comprado. Se a equipe quer apenas clientes que já compraram e depois pararam, precisamos de uma condição adicional; vamos explorá-la na última variação do desafio.

A janela foi fixada para que o exercício produza o mesmo resultado em qualquer dia. Ela representa três meses definidos por datas de calendário; não deve ser confundida com uma duração fixa de noventa dias.

O desafio é escrever uma consulta que retorne **uma linha por cliente**, com identificador e nome, ordenada pelo identificador. Tente resolver antes de avançar para o gabarito.

## Preparando a massa sintética

Execute os blocos SQL na ordem apresentada, na mesma conexão com um banco PostgreSQL de estudos. O schema `sql_semana_19` precisa estar livre. O roteiro começa com `BEGIN` e termina com `ROLLBACK`, desfazendo os objetos e os dados criados no exercício.

Os nomes e pedidos são sintéticos e pertencem a uma aplicação própria, sem acesso a tabelas de ERP. As colunas temporais usam `timestamp without time zone`: os horários representam o mesmo relógio de negócio do laboratório. Uma aplicação que trabalha com fusos precisa definir o fuso do relatório e usar tipos e limites coerentes com ele.

```sql
BEGIN;

CREATE SCHEMA sql_semana_19;

CREATE TABLE sql_semana_19.clientes (
    cliente_id    integer PRIMARY KEY,
    nome          text NOT NULL,
    cadastrado_em timestamp without time zone NOT NULL
);

CREATE TABLE sql_semana_19.pedidos (
    pedido_id    integer PRIMARY KEY,
    cliente_id   integer REFERENCES sql_semana_19.clientes (cliente_id),
    realizado_em timestamp without time zone NOT NULL,
    situacao     text NOT NULL
        CHECK (situacao IN ('concluido', 'pendente', 'cancelado'))
);

INSERT INTO sql_semana_19.clientes VALUES
    (1, 'Aurora',    '2026-02-10 09:00:00'),
    (2, 'Brisa',     '2026-01-15 10:00:00'),
    (3, 'Cedro',     '2026-07-20 08:00:00'),
    (4, 'Delta',     '2026-02-01 11:00:00'),
    (5, 'Estrela',   '2026-11-15 12:00:00'),
    (6, 'Farol',     '2026-05-05 09:00:00'),
    (7, 'Girassol',  '2026-03-03 14:00:00'),
    (8, 'Horizonte', '2026-04-10 15:00:00'),
    (9, 'Ipê',       '2026-11-01 10:00:00');

INSERT INTO sql_semana_19.pedidos VALUES
    (101, 1,    '2026-08-31 23:59:59',        'concluido'),
    (102, 2,    '2026-09-01 00:00:00',        'concluido'),
    (103, 3,    '2026-10-10 10:00:00',        'cancelado'),
    (104, 5,    '2026-11-20 14:00:00',        'concluido'),
    (105, 6,    '2026-11-30 23:59:59.999999', 'concluido'),
    (106, 7,    '2026-12-01 00:00:00',        'concluido'),
    (107, 8,    '2026-07-01 10:00:00',        'concluido'),
    (108, 8,    '2026-10-20 11:00:00',        'concluido'),
    (109, 8,    '2026-11-10 16:00:00',        'concluido'),
    (110, NULL, '2026-10-15 12:00:00',        'concluido'),
    (111, 1,    '2026-10-17 09:00:00',        'pendente');
```

A coluna `pedidos.cliente_id` aceita `NULL` para representar um pedido ainda não vinculado a um cadastro. A foreign key verifica os identificadores preenchidos; ela não torna a coluna obrigatória. Essa decisão será importante ao comparar as soluções.

Antes de continuar, confira mentalmente os casos: Brisa comprou exatamente no início; Farol, no último instante representado antes do limite; Girassol, exatamente no limite superior. Horizonte tem uma compra antiga e duas recentes. Delta nunca fez pedido, enquanto Ipê é um cadastro novo sem pedidos.

## Solução com NOT EXISTS

A pergunta pode ser escrita diretamente: para cada cliente elegível, existe algum pedido concluído dentro da janela? Se a resposta for não, o cliente entra na lista.

```sql
SELECT c.cliente_id, c.nome
FROM sql_semana_19.clientes AS c
WHERE c.cadastrado_em < TIMESTAMP '2026-09-01 00:00:00'
  AND NOT EXISTS (
      SELECT 1
      FROM sql_semana_19.pedidos AS p
      WHERE p.cliente_id = c.cliente_id
        AND p.situacao = 'concluido'
        AND p.realizado_em >= TIMESTAMP '2026-09-01 00:00:00'
        AND p.realizado_em <  TIMESTAMP '2026-12-01 00:00:00'
  )
ORDER BY c.cliente_id;
```

O predicado `p.cliente_id = c.cliente_id` correlaciona a subconsulta com o cliente examinado. Todos os demais filtros definem o pedido que o desqualifica.

`EXISTS` verifica a existência de linhas; o valor do `SELECT 1` não é usado como contagem. Se a subconsulta encontrar uma ou mais compras qualificadas, `NOT EXISTS` será falso para aquele cliente. A [documentação de EXISTS](https://www.postgresql.org/docs/16/functions-subquery.html#FUNCTIONS-SUBQUERY-EXISTS) descreve essa semântica.

O resultado do cenário é:

| cliente_id | nome |
|---:|---|
| 1 | Aurora |
| 3 | Cedro |
| 4 | Delta |
| 7 | Girassol |

Aurora tem uma compra anterior à janela e um pedido pendente dentro dela. Cedro tem somente um cancelamento. Delta não tem pedidos. A compra de Girassol ocorreu exatamente na referência do relatório e está fora da janela analisada.

Brisa e Farol têm compras válidas nos limites corretos. Horizonte também comprou no período; sua compra antiga não muda esse fato. Estrela e Ipê foram cadastrados depois do início da janela e não pertencem à população elegível.

### Por que usar limite superior exclusivo

O filtro `>= início AND < limite` permite encadear períodos sem repetir o instante de fronteira. Uma compra em 01/12 às 00:00 fica para o período seguinte.

Usar `BETWEEN` com esses mesmos limites incluiria as duas pontas. Tentar terminar o período em `30/11 23:59:59` excluiria o pedido de Farol, que tem fração de segundo. O limite exclusivo evita depender da precisão usada para representar o último instante do dia.

## Outra forma: LEFT JOIN seguido de IS NULL

Também podemos procurar os pedidos qualificados com um `LEFT JOIN` e conservar somente clientes sem correspondência:

```sql
SELECT c.cliente_id, c.nome
FROM sql_semana_19.clientes AS c
LEFT JOIN sql_semana_19.pedidos AS p
  ON p.cliente_id = c.cliente_id
 AND p.situacao = 'concluido'
 AND p.realizado_em >= TIMESTAMP '2026-09-01 00:00:00'
 AND p.realizado_em <  TIMESTAMP '2026-12-01 00:00:00'
WHERE c.cadastrado_em < TIMESTAMP '2026-09-01 00:00:00'
  AND p.pedido_id IS NULL
ORDER BY c.cliente_id;
```

Os filtros de situação e período ficam no `ON`, definindo quais pedidos contam como correspondência. O `WHERE` aplica o critério de cadastro e seleciona os clientes para os quais o join não encontrou pedido.

`pedido_id` é uma chave primária e não pode ser nulo em uma linha real de `pedidos`. Seu `NULL` na saída desse join identifica a ausência de correspondência. Usar uma coluna opcional qualquer como marcador poderia confundir ausência de pedido com um pedido existente cujo campo está vazio.

Mover `p.situacao = 'concluido'` para o `WHERE` mudaria o comportamento: a linha sem correspondência teria `p.situacao` nulo e seria eliminada. A [documentação de outer joins](https://www.postgresql.org/docs/16/queries-table-expressions.html#QUERIES-JOIN) mostra por que filtrar na condição do join e filtrar depois dele produz resultados diferentes.

Neste cenário, as duas soluções retornam os mesmos quatro clientes. `NOT EXISTS` expressa de forma direta a ausência procurada; o padrão com `LEFT JOIN` exige preservar o significado do `ON` e escolher um marcador adequado.

## A armadilha de NOT IN quando há NULL

A próxima consulta é uma tentativa incorreta para esta massa:

```sql
SELECT c.cliente_id, c.nome
FROM sql_semana_19.clientes AS c
WHERE c.cadastrado_em < TIMESTAMP '2026-09-01 00:00:00'
  AND c.cliente_id NOT IN (
      SELECT p.cliente_id
      FROM sql_semana_19.pedidos AS p
      WHERE p.situacao = 'concluido'
        AND p.realizado_em >= TIMESTAMP '2026-09-01 00:00:00'
        AND p.realizado_em <  TIMESTAMP '2026-12-01 00:00:00'
  )
ORDER BY c.cliente_id;
```

Ela retorna **zero linhas**. O pedido `110` participa da subconsulta e devolve um `cliente_id` nulo. Para um cliente sem igualdade com os outros identificadores, a comparação com esse valor desconhecido impede que `NOT IN` resulte em verdadeiro. O `WHERE` conserva somente resultados verdadeiros.

Esse comportamento faz parte da [semântica documentada de NOT IN](https://www.postgresql.org/docs/16/functions-subquery.html#FUNCTIONS-SUBQUERY-NOT-IN). Não significa que toda consulta com `NOT IN` esteja errada: é necessário considerar os nulos dos dois lados.

Nesta massa, a chave do cliente externo é obrigatória. Acrescentar `p.cliente_id IS NOT NULL` à subconsulta corrige essa versão. Em `NOT EXISTS`, o pedido sem cliente simplesmente não satisfaz a igualdade correlacionada e não desqualifica nenhum cadastro.

## Uma compra antiga não comprova inatividade

Outro erro seria fazer um join e selecionar clientes com algum pedido anterior a 01/09. Horizonte passaria nesse filtro porque possui o pedido `107`, mesmo tendo duas compras concluídas dentro da janela.

A diferença está no quantificador da pergunta: **existir uma compra antiga** não garante **não existir uma compra recente**. Filtrar o histórico antigo também deixaria de fora clientes sem pedidos, como Delta.

O anti-join examina a ausência das compras que desqualificam o cliente. Ele não precisa agrupar pedidos antigos, contar todo o histórico ou usar `DISTINCT` para corrigir multiplicações causadas por um join.

## Índices e planos dependem do cenário

Para essa igualdade por cliente e situação, seguida de intervalo temporal, um índice candidato é:

```sql
CREATE INDEX pedidos_cliente_situacao_data_idx
    ON sql_semana_19.pedidos (cliente_id, situacao, realizado_em);

ANALYZE sql_semana_19.clientes;
ANALYZE sql_semana_19.pedidos;
```

O índice oferece um caminho de acesso; não obriga o PostgreSQL a escolhê-lo. Com nove clientes e onze pedidos, uma leitura sequencial pode ser uma escolha adequada. A ordem das colunas e a distribuição da carga precisam ser avaliadas no caso real.

Para investigar, anteponha `EXPLAIN (ANALYZE, BUFFERS)` às consultas completas e compare os planos, como no [episódio sobre EXPLAIN](/posts/sql-da-semana-17-explain-planos-execucao/). A forma física de executar o anti-join pode variar; a sintaxe usada não estabelece uma garantia de desempenho.

O objetivo desta massa é conferir a regra e seus casos de fronteira. Ela não sustenta um benchmark entre `NOT EXISTS`, `LEFT JOIN` e `NOT IN`.

## Variações para conferir seu entendimento

Experimente estas mudanças separadamente, sempre partindo da massa original:

1. Inclua clientes cadastrados durante a janela, substituindo o corte de cadastro por `c.cadastrado_em < TIMESTAMP '2026-12-01 00:00:00'`. Ipê passa a entrar no resultado, mas Estrela continua de fora porque comprou no período. Cadastros exatamente na referência ou posteriores permanecem excluídos.
2. Conte qualquer situação de pedido como atividade. Aurora e Cedro saem da lista; Delta e Girassol permanecem.
3. Inclua o limite superior na janela. A compra de Girassol passa a contar, deixando Aurora, Cedro e Delta.
4. Restrinja a lista a quem já teve alguma compra concluída antes do início da janela. Acrescente essa exigência com `EXISTS`, mantendo o `NOT EXISTS` original: somente Aurora deve permanecer.

A última variação distingue um cliente que parou de comprar de um cadastro que nunca comprou. Ambas as regras podem ser úteis; o relatório precisa informar qual delas aplica.

Ao terminar, na mesma conexão:

```sql
ROLLBACK;
```

Se algum comando falhar e a transação ficar abortada, execute `ROLLBACK` antes de recomeçar pelo `BEGIN`. Execute cada variação antes do rollback final, sem alterar a massa original.

## Validação e alcance do exercício

O roteiro dos blocos acima foi executado em **29/11/2026**, no **PostgreSQL 16.14**, com `ON_ERROR_STOP=1`. As duas soluções retornaram os mesmos quatro clientes, e a consulta com `NOT IN` retornou zero linhas diante do pedido sem cliente. A validação complementar passou por **13 verificações**, incluindo critérios de cadastro, situações dos pedidos, limites temporais, valores nulos, ausência de duplicidades e descarte do schema após `ROLLBACK`.

O [registro publicado em 03/12/2026](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/d2064f02fd8aada02f5cb137ea281424a502d573/episodios/19-clientes-inativos-anti-join/validacao-observada.txt) documenta a execução do laboratório completo no PostgreSQL **16.14**, com **14 verificações** aprovadas. Além da massa completa e dos resultados com nomes e multiplicidade, o conjunto confere o índice candidato, o efeito de retirar o pedido nulo, os limites de cadastro e a limpeza do schema, das oito views e da função temporária após `ROLLBACK`. O [README](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/d2064f02fd8aada02f5cb137ea281424a502d573/episodios/19-clientes-inativos-anti-join/README.md) registra saída **0** na execução completa e saída **3** no teste que altera deliberadamente o nome de Aurora, seguido da confirmação de ausência do schema em outra conexão.

Esses resultados são os registros publicados do laboratório. Nesta revisão, os sete arquivos do episódio foram conferidos com o commit `d2064f0`; não houve nova execução SQL.

## Reproduzindo o laboratório

Os [cinco scripts](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/d2064f02fd8aada02f5cb137ea281424a502d573/episodios/19-clientes-inativos-anti-join) complementam os blocos do artigo com as soluções das variações e as verificações automáticas:

| Arquivo | Finalidade |
|---|---|
| `01-tabelas.sql` | Abre a transação e cria schema e tabelas |
| `02-dados.sql` | Carrega a massa sintética e coleta estatísticas |
| `03-consultas.sql` | Compara as soluções, demonstra `NOT IN` e apresenta índice e planos |
| `04-exercicio.sql` | Resolve as quatro variações sem alterar a massa original |
| `05-validacao.sql` | Executa as 14 verificações e encerra com `ROLLBACK` |

Prepare o Compose conforme o [README do episódio](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/d2064f02fd8aada02f5cb137ea281424a502d573/episodios/19-clientes-inativos-anti-join/README.md). Na raiz do repositório do laboratório, abra o `psql`:

```bash
docker compose exec postgres \
  psql -X -v ON_ERROR_STOP=1 -P pager=off -U postgres -d sql_da_semana
```

Ajuste usuário e banco se personalizou o `.env`. Dentro do `psql`:

```psql
\i /sql-da-semana/19-clientes-inativos-anti-join/01-tabelas.sql
\i /sql-da-semana/19-clientes-inativos-anti-join/02-dados.sql
\i /sql-da-semana/19-clientes-inativos-anti-join/03-consultas.sql
\i /sql-da-semana/19-clientes-inativos-anti-join/04-exercicio.sql
\i /sql-da-semana/19-clientes-inativos-anti-join/05-validacao.sql
```

**Execute os cinco arquivos em ordem, na mesma conexão, sem `COMMIT` entre etapas.** Não use `--single-transaction` nem uma transação externa: os scripts controlam esse ciclo. Se executou os exemplos do artigo, conclua o `ROLLBACK` antes de começar os arquivos completos. O schema precisa estar livre; o roteiro falha se ele já existir e não remove objetos preexistentes.

## Limites da análise

O relatório usa `realizado_em` para posicionar pedidos cuja situação armazenada é `concluido`. Ele não reconstrói a situação que cada pedido tinha em 01/12: se a aplicação precisa desse histórico, é necessário armazenar eventos ou vigências e definir a regra de corte correspondente.

Encontrar uma ausência exige definir primeiro o que seria uma correspondência válida. Com população elegível, situação e janela temporal explícitas, o anti-join expressa essa regra e permite conferir seus casos de fronteira.

## Referências

- [PostgreSQL 16 — EXISTS](https://www.postgresql.org/docs/16/functions-subquery.html#FUNCTIONS-SUBQUERY-EXISTS)
- [PostgreSQL 16 — NOT IN e valores nulos](https://www.postgresql.org/docs/16/functions-subquery.html#FUNCTIONS-SUBQUERY-NOT-IN)
- [PostgreSQL 16 — Joined Tables e filtros em outer joins](https://www.postgresql.org/docs/16/queries-table-expressions.html#QUERIES-JOIN)
