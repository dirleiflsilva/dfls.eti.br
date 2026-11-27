---
title: "SQL da Semana #18 — Índices GIN: quando fazem sentido em JSONB"
date: 2026-11-27
draft: false
toc: true
slug: "sql-da-semana-18-indices-gin-jsonb"
description: "Quando usar GIN em JSONB no PostgreSQL: compare filtros de contenção, jsonb_ops, jsonb_path_ops e B-tree por expressão com EXPLAIN."
tags:
  - postgresql
  - sql
  - jsonb
  - indices
  - gin
  - performance
  - sql-da-semana
topics:
  - PostgreSQL e SQL
series:
  - SQL da Semana
series_order: 18
---

Uma integração guarda metadados em JSONB. No começo, consultar documentos com determinado evento parece simples: aplicar um filtro e devolver os identificadores. Com o crescimento da tabela, surge a pergunta: criar um índice GIN resolve?

A resposta depende do filtro, da quantidade de documentos encontrados e do custo de manter o índice. Ter uma coluna JSONB, por si só, não basta para justificar essa escolha.

No [episódio sobre JSONB](/posts/sql-da-semana-09-jsonb-postgresql/), usamos cinco documentos para entender extração, contenção e eventos. No [episódio sobre EXPLAIN](/posts/sql-da-semana-17-explain-planos-execucao/), começamos a comparar planos. Agora vamos juntar essas duas ideias em um roteiro com 100 mil documentos sintéticos.

> O [laboratório do episódio 18](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/f5aef49f8bfecd571922e8379ae2fef59605d001/episodios/18-indices-gin-jsonb) contém os scripts e os [planos observados](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/f5aef49f8bfecd571922e8379ae2fef59605d001/episodios/18-indices-gin-jsonb/planos-observados.txt) apresentados neste artigo. O registro publicado é de **21/11/2026**, no PostgreSQL **16.14**. Os números descrevem aquela execução e podem variar no seu ambiente.

## O que o GIN procura dentro do documento

GIN significa *Generalized Inverted Index*. Em vez de tratar cada documento apenas como um valor completo, ele associa elementos extraídos aos registros em que aparecem. Isso permite procurar componentes dentro de valores compostos. A [introdução ao GIN na documentação do PostgreSQL](https://www.postgresql.org/docs/16/gin-intro.html) apresenta esse modelo.

Para nosso exemplo, queremos localizar documentos que contenham um evento de cancelamento, mesmo que esse evento esteja acompanhado de outros campos ou eventos:

```sql
WHERE metadados @> '{"eventos":[{"tipo":"cancelamento"}]}'::jsonb
```

A consulta expressa uma busca por conteúdo. Já extrair um texto e compará-lo por igualdade apresenta outro formato de acesso:

```sql
WHERE metadados ->> 'situacao' = 'cancelado'
```

Vamos investigar ambos, sem assumir que o mesmo índice atende às duas expressões.

## Preparando uma distribuição conhecida

Os blocos abaixo explicam as etapas principais do laboratório; os arquivos completos incluem repetições e validações adicionais. Para executar estes blocos, use a ordem apresentada e a mesma conexão com uma base de estudos PostgreSQL 16. O schema `sql_semana_18` precisa estar livre. A transação será desfeita com `ROLLBACK` no final.

```sql
BEGIN;

CREATE SCHEMA sql_semana_18;

CREATE TABLE sql_semana_18.documentos (
    documento_id integer PRIMARY KEY,
    metadados    jsonb NOT NULL,
    CHECK (jsonb_typeof(metadados) = 'object')
);

INSERT INTO sql_semana_18.documentos (documento_id, metadados)
SELECT
    n,
    jsonb_build_object(
        'referencia', 'DOC-' || n::text,
        'origem', CASE WHEN n % 10 = 0 THEN 'arquivo' ELSE 'api' END,
        'situacao', CASE
            WHEN n % 1000 = 0 THEN 'cancelado'
            ELSE 'autorizado'
        END,
        'emitente', jsonb_build_object(
            'uf', CASE WHEN n % 2 = 0 THEN 'SP' ELSE 'MG' END
        ),
        'eventos', CASE
            WHEN n % 1000 = 0 THEN
                '[{"tipo":"autorizacao"},{"tipo":"cancelamento"}]'::jsonb
            ELSE '[{"tipo":"autorizacao"}]'::jsonb
        END
    )
FROM generate_series(1, 100000) AS g(n);

ANALYZE sql_semana_18.documentos;

SELECT
    count(*) AS total,
    count(*) FILTER (
        WHERE metadados @> '{"eventos":[{"tipo":"cancelamento"}]}'::jsonb
    ) AS com_cancelamento,
    count(*) FILTER (
        WHERE metadados @> '{"situacao":"autorizado"}'::jsonb
    ) AS autorizados
FROM sql_semana_18.documentos;
```

A distribuição foi conferida no laboratório:

| Total | Com evento de cancelamento | Autorizados |
|---:|---:|---:|
| 100000 | 100 | 99900 |

O evento de cancelamento aparece em 0,1% dos documentos. A situação `autorizado` aparece em 99,9%. Essa diferença permite investigar dois filtros com seletividades muito distintas sobre a mesma tabela.

Os dados representam uma base própria de integração. Não reproduzem um leiaute fiscal oficial nem acessam tabelas do Protheus. A correlação entre situação e evento foi criada para o exercício; não deve ser tomada como regra de uma integração real.

## Registrar o plano antes do índice

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT documento_id
FROM sql_semana_18.documentos
WHERE metadados @> '{"eventos":[{"tipo":"cancelamento"}]}'::jsonb;

EXPLAIN (ANALYZE, BUFFERS)
SELECT documento_id
FROM sql_semana_18.documentos
WHERE metadados @> '{"situacao":"autorizado"}'::jsonb;
```

`EXPLAIN ANALYZE` executa a consulta. Aqui, são dois `SELECT`s sobre a massa sintética. Salve as saídas para compará-las com as próximas etapas.

Observe o acesso à tabela, as linhas estimadas e reais, os buffers e o tempo total. O campo `cost` representa unidades do modelo do otimizador; não é tempo em milissegundos. Essas distinções estão na [documentação de EXPLAIN](https://www.postgresql.org/docs/16/using-explain.html).

Não precisamos forçar um plano. O objetivo é observar a escolha do PostgreSQL com as estatísticas e configurações do ambiente.

## Criar o GIN e repetir as consultas

```sql
CREATE INDEX documentos_metadados_gin_idx
    ON sql_semana_18.documentos USING gin (metadados);

EXPLAIN (ANALYZE, BUFFERS)
SELECT documento_id
FROM sql_semana_18.documentos
WHERE metadados @> '{"eventos":[{"tipo":"cancelamento"}]}'::jsonb;

EXPLAIN (ANALYZE, BUFFERS)
SELECT documento_id
FROM sql_semana_18.documentos
WHERE metadados @> '{"situacao":"autorizado"}'::jsonb;

SELECT pg_size_pretty(
    pg_relation_size('sql_semana_18.documentos_metadados_gin_idx'::regclass)
) AS tamanho_gin;
```

No filtro raro, o laboratório passou de `Seq Scan` para `Bitmap Index Scan` seguido de `Bitmap Heap Scan`. O primeiro consulta o índice; o segundo visita as páginas da tabela indicadas pelo bitmap. Quando houver `Recheck Cond`, observe também `Rows Removed by Index Recheck` e blocos `exact` ou `lossy`, se forem exibidos. A presença de `Recheck Cond`, por si só, não demonstra falsos positivos nem um bitmap com perda de precisão. A [documentação de EXPLAIN](https://www.postgresql.org/docs/16/using-explain.html) descreve esse acesso.

No filtro que retorna quase toda a tabela, o otimizador manteve uma leitura sequencial. Buscar no índice e visitar muitas páginas pode não compensar. A presença do índice oferece uma alternativa; não obriga seu uso. Não há uma porcentagem universal a partir da qual um índice deixa de compensar.

O trecho dos [planos publicados](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/f5aef49f8bfecd571922e8379ae2fef59605d001/episodios/18-indices-gin-jsonb/planos-observados.txt) corresponde à primeira consulta após criar o GIN `jsonb_ops`; omite apenas as informações de planejamento:

```text
Bitmap Heap Scan on documentos  (cost=43.06..81.27 rows=10 width=4) (actual time=0.604..0.707 rows=100 loops=1)
  Recheck Cond: (metadados @> '{"eventos": [{"tipo": "cancelamento"}]}'::jsonb)
  Heap Blocks: exact=100
  Buffers: shared hit=166
  ->  Bitmap Index Scan on documentos_metadados_gin_idx  (cost=0.00..43.06 rows=10 width=0) (actual time=0.593..0.593 rows=100 loops=1)
        Index Cond: (metadados @> '{"eventos": [{"tipo": "cancelamento"}]}'::jsonb)
        Buffers: shared hit=66
Execution Time: 0.742 ms
```

Nas duas medições do registro publicado, o filtro raro acessou 2440 buffers por leitura sequencial e 166 com o GIN. Ambos entregaram os mesmos 100 IDs. Os planos completos também permitem conferir estimativas: nesse filtro, o otimizador estimou 10 linhas e encontrou 100, mesmo após o `ANALYZE`.

## Escolher a classe de operadores

Sem classe explícita, o GIN de JSONB usa `jsonb_ops`. As duas opções nativas têm esta diferença de cobertura:

| Classe | Operadores indexáveis |
|---|---|
| `jsonb_ops` | `@>`, `?`, `?\|`, `?&`, `@?`, `@@` |
| `jsonb_path_ops` | `@>`, `@?`, `@@` |

A lista vem da [documentação das classes de operadores GIN](https://www.postgresql.org/docs/16/gin-builtin-opclasses.html). Para JSONPath, o suporte ao operador não significa que toda condição do caminho produza uma busca seletiva pelo índice.

`jsonb_path_ops` combina caminho e valor em suas entradas e costuma gerar índices menores. Não atende à existência de chave com `?` e não gera entradas para estruturas sem valores, como `{"a":{}}`; se o índice for usado para buscar esse conteúdo, será necessário varrê-lo inteiro. Os detalhes estão na [documentação de indexação de JSONB](https://www.postgresql.org/docs/16/datatype-json.html#JSON-INDEXING).

Com `jsonb_ops`, `metadados ? 'situacao'` pode usar o GIN para verificar a existência dessa chave no nível superior. Isso não procura uma chave em qualquer profundidade nem substitui o filtro pelo seu valor.

Para comparar as duas classes isoladamente, registre o tamanho e os planos anteriores e substitua o índice:

```sql
DROP INDEX sql_semana_18.documentos_metadados_gin_idx;

CREATE INDEX documentos_metadados_path_gin_idx
    ON sql_semana_18.documentos USING gin (metadados jsonb_path_ops);

EXPLAIN (ANALYZE, BUFFERS)
SELECT documento_id
FROM sql_semana_18.documentos
WHERE metadados @> '{"eventos":[{"tipo":"cancelamento"}]}'::jsonb;

SELECT pg_size_pretty(
    pg_relation_size('sql_semana_18.documentos_metadados_path_gin_idx'::regclass)
) AS tamanho_gin_path;
```

O `DROP INDEX` remove apenas o índice criado neste roteiro. Manter os dois ao mesmo tempo dificultaria atribuir a cada classe o plano escolhido e acrescentaria manutenção duplicada.

Nesta massa, `jsonb_path_ops` ocupou 5976 kB, contra 8408 kB de `jsonb_ops`. O filtro raro continuou usando bitmap, agora com 104 acessos a buffers. Esse resultado favorece a classe para a consulta testada, mas a escolha também depende dos operadores usados pelas demais consultas.

## Quando um B-tree por expressão é candidato

Considere uma rotina que consulta sempre a situação como texto. Primeiro observe essa consulta enquanto só existe o GIN sobre o documento:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT documento_id
FROM sql_semana_18.documentos
WHERE metadados ->> 'situacao' = 'cancelado';
```

O GIN sobre `metadados` não atende automaticamente à igualdade sobre `metadados ->> 'situacao'`. Um B-tree sobre essa expressão é um candidato direto para esse filtro. A expressão consultada precisa corresponder à indexada. Veja a [documentação de índices por expressão](https://www.postgresql.org/docs/16/indexes-expressional.html).

```sql
DROP INDEX sql_semana_18.documentos_metadados_path_gin_idx;

CREATE INDEX documentos_situacao_btree_idx
    ON sql_semana_18.documentos ((metadados ->> 'situacao'));

ANALYZE sql_semana_18.documentos;

EXPLAIN (ANALYZE, BUFFERS)
SELECT documento_id
FROM sql_semana_18.documentos
WHERE metadados ->> 'situacao' = 'cancelado';

SELECT pg_size_pretty(
    pg_relation_size('sql_semana_18.documentos_situacao_btree_idx'::regclass)
) AS tamanho_btree;
```

Compare essa consulta com sua própria execução anterior. O filtro por situação e o filtro por evento encontram os mesmos IDs nesta massa por construção, mas representam perguntas diferentes. Em dados reais, um evento histórico não determina necessariamente a situação atual.

No laboratório, a igualdade textual usou `Seq Scan` enquanto apenas o GIN estava disponível e passou a `Index Scan` com o B-tree por expressão. A comparação inclui também o novo `ANALYZE`, que coleta estatísticas para a expressão indexada: a estimativa passou de 500 para 97 linhas, frente às 100 reais. O índice ocupou 704 kB. Seu tamanho menor corresponde a um escopo menor: indexar somente o texto de `situacao`.

Se o atributo participa de regras estáveis, restrições ou relacionamentos, vale avaliar uma coluna relacional. A escolha do índice também pode revelar uma decisão de modelagem que precisa ser revista.

## O custo que a leitura não mostra

Um documento pode gerar várias entradas no GIN. Inserções e atualizações precisam manter essas entradas. Com `fastupdate`, parte do trabalho pode passar por uma lista de entradas pendentes; sua limpeza também pode afetar latência. A [documentação de implementação do GIN](https://www.postgresql.org/docs/16/gin-implementation.html#GIN-FAST-UPDATE) explica esse mecanismo e a participação do autovacuum.

Por isso, medir somente um `SELECT` não encerra a decisão. Este roteiro ainda não mede escrita. Uma avaliação da carga da aplicação deve incluir inserções, atualizações, tamanho dos índices e comportamento ao longo do tempo.

Para a comparação de leitura, registre pelo menos:

| Informação | Por que registrar |
|---|---|
| Versão, configurações relevantes e recursos do ambiente | Permitir interpretar e reproduzir a execução |
| Volume, distribuição e quantidade retornada | Explicar a seletividade dos filtros |
| Plano, estimativas e linhas reais | Identificar o acesso escolhido e erros de estimativa |
| Buffers e tempos de execuções repetidas | Distinguir trabalho observado e variação entre rodadas |
| Tamanho e duração da criação de cada índice | Documentar armazenamento e custo de construção |

No `psql`, `\timing on` permite registrar a duração dos comandos, incluindo `CREATE INDEX`. Guarde a primeira execução separadamente das repetições: a construção do índice e as consultas anteriores já podem ter colocado páginas em cache. Um `shared read` também não prova, sozinho, leitura física no dispositivo, pois há cache do sistema operacional.

Para medir escrita, prepare rodadas independentes com a mesma carga inicial: sem índice secundário, com `jsonb_ops`, com `jsonb_path_ops` e com B-tree por expressão. Aplique os mesmos lotes de inserção e atualização, mantendo as condições de execução documentadas. Esse experimento não foi realizado aqui.

## Encerrando o exercício

```sql
ROLLBACK;
```

O rollback desfaz os objetos e dados criados nesta transação. Para repetir, execute o roteiro desde `BEGIN`, na mesma conexão. Se algum comando falhar e a transação ficar abortada, execute `ROLLBACK` antes de recomeçar.

## Reproduzindo o laboratório

Os [cinco arquivos publicados](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/f5aef49f8bfecd571922e8379ae2fef59605d001/episodios/18-indices-gin-jsonb) incluem a carga, as consultas repetidas e a validação final:

| Arquivo | Finalidade |
|---|---|
| `01-tabelas.sql` | Abre a transação e cria schema e tabela |
| `02-dados.sql` | Carrega documentos, coleta estatísticas e confere os filtros |
| `03-consultas.sql` | Compara os filtros raro e comum antes e depois do GIN padrão |
| `04-exercicio.sql` | Substitui os índices e compara `jsonb_path_ops` e B-tree por expressão |
| `05-validacao.sql` | Valida a massa e os resultados, executa `ROLLBACK` e confere a remoção do schema |

Prepare o Compose conforme o [README do episódio](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/f5aef49f8bfecd571922e8379ae2fef59605d001/episodios/18-indices-gin-jsonb/README.md). Na raiz do repositório do laboratório, abra o `psql`:

```bash
docker compose exec postgres \
  psql -X -v ON_ERROR_STOP=1 -P pager=off -U postgres -d sql_da_semana
```

Ajuste usuário e banco se personalizou o `.env`. Dentro do `psql`:

```psql
\timing on
\i /sql-da-semana/18-indices-gin-jsonb/01-tabelas.sql
\i /sql-da-semana/18-indices-gin-jsonb/02-dados.sql
\i /sql-da-semana/18-indices-gin-jsonb/03-consultas.sql
\i /sql-da-semana/18-indices-gin-jsonb/04-exercicio.sql
\i /sql-da-semana/18-indices-gin-jsonb/05-validacao.sql
```

**Execute os cinco arquivos em ordem, na mesma conexão, sem `COMMIT` entre eles.** Não use `--single-transaction` nem uma transação externa: os scripts controlam esse ciclo. Se executou os exemplos anteriores, conclua o `ROLLBACK` antes de começar os arquivos completos. O schema deve estar livre; o roteiro falha se ele já existir e não remove objetos preexistentes.

## Resultados e limites da validação

O [registro de 21/11/2026](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/f5aef49f8bfecd571922e8379ae2fef59605d001/episodios/18-indices-gin-jsonb/planos-observados.txt) usa PostgreSQL **16.14 (Debian 16.14-1.pgdg13+1)**. Inclui versão, parâmetros selecionados, duas medições por consulta, duração dos comandos e mensagens de validação. Entre os parâmetros estão `shared_buffers = 128MB`, `work_mem = 4MB`, `random_page_cost = 4`, `seq_page_cost = 1`, `default_statistics_target = 100`, `max_parallel_workers_per_gather = 2` e `gin_pending_list_limit = 4MB`.

A tabela resume esse registro. Os buffers são os do nó raiz da primeira medição, sem somar os filhos; os tempos mostram a primeira medição e a repetição, nessa ordem.

| Consulta e índice disponível | Acesso observado | Linhas | Buffers da primeira medição | `Execution Time` (ms), 1ª / 2ª |
|---|---|---:|---|---:|
| Evento raro, sem índice secundário | `Seq Scan` | 100 | `shared hit=2440` | 29.015 / 29.136 |
| Evento raro, GIN `jsonb_ops` | `Bitmap Heap Scan → Bitmap Index Scan` | 100 | `shared hit=166` | 0.742 / 0.760 |
| Autorizados, GIN `jsonb_ops` disponível | `Seq Scan` | 99900 | `shared hit=2440` | 23.758 / 22.935 |
| Evento raro, GIN `jsonb_path_ops` | `Bitmap Heap Scan → Bitmap Index Scan` | 100 | `shared hit=104` | 0.163 / 0.144 |
| Situação textual, só GIN `jsonb_path_ops` | `Seq Scan` | 100 | `shared hit=2440` | 11.801 / 12.649 |
| Situação textual, B-tree por expressão | `Index Scan` | 100 | `shared hit=100 read=2` | 0.109 / 0.076 |

Na execução publicada, os índices tiveram estes custos de construção e armazenamento:

| Índice | Tamanho | Duração do `CREATE INDEX` |
|---|---:|---:|
| GIN `jsonb_ops` | 8408 kB | 600,573 ms |
| GIN `jsonb_path_ops` | 5976 kB | 208,674 ms |
| B-tree por expressão | 704 kB | 48,207 ms |

Os planos mostram menos trabalho de leitura para o evento raro com GIN e o uso do B-tree para a expressão textual. O B-tree atende a outra pergunta e indexa somente uma expressão; tamanho e tempo não constituem uma comparação equivalente com os índices do documento inteiro.

A carga, as validações, o `ANALYZE` e a criação dos índices já haviam visitado os dados. As medições não representam cache frio nem demonstram ganho estável, latência da aplicação ou capacidade sustentada. Não foi medido o impacto dos índices na escrita.

O [README publicado](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/f5aef49f8bfecd571922e8379ae2fef59605d001/episodios/18-indices-gin-jsonb/README.md) registra duas execuções completas com código de saída **0**. A validação compara os documentos e IDs com a massa esperada por `EXCEPT ALL` nas duas direções, confere os IDs dos três filtros, os índices restantes e `Actual Rows` e `Actual Loops` do plano JSON. Depois do `ROLLBACK`, confirma a ausência do schema. Não exige um tipo de nó nem um limite de tempo.

O README documenta também um teste de falha: alterar apenas `origem` no documento 1000 fez a validação terminar com código **3** e erro de massa divergente. Esse campo não altera os filtros analisados; o teste verifica a conferência do documento completo. Uma nova conexão confirmou a ausência do schema após o encerramento da conexão que falhou.

Na revisão de **27/11/2026**, os cinco scripts desse commit foram reproduzidos sem alterações, em duas execuções completas no PostgreSQL 16.14, ambas com código **0**. O teste de falha também foi reproduzido, com código **3**, seguido da confirmação de ausência do schema em nova conexão. A reprodução usou um contêiner isolado sem rede, limitado a 1 CPU e 512 MiB, com dados em `tmpfs`. Planos e tamanhos coincidiram com o registro publicado; estimativas e tempos variaram. Os números transcritos neste artigo continuam sendo os de **21/11**.

## Quando faz sentido considerar GIN

GIN é um candidato quando as consultas procuram conteúdo dentro dos documentos e usam operadores atendidos pela classe escolhida. Para nossa pauta, a investigação principal é se localizar um evento raro reduz o trabalho de leitura o suficiente para justificar armazenamento e manutenção.

Um filtro que devolve quase todos os documentos, uma igualdade recorrente sobre um único texto e uma carga com muitas atualizações trazem outras exigências. A decisão precisa considerar essas consultas e escritas junto com a busca seletiva.

Comece pelo predicado: para contenção com `@>`, compare as duas classes GIN; se precisa de existência de chave com `?`, considere `jsonb_ops`; para igualdade recorrente sobre `->>`, avalie B-tree por expressão. Confirme o resultado com os planos e com uma carga representativa da aplicação.

## Referências

- [PostgreSQL 16: introdução aos índices GIN](https://www.postgresql.org/docs/16/gin-intro.html)
- [PostgreSQL 16: classes de operadores GIN](https://www.postgresql.org/docs/16/gin-builtin-opclasses.html)
- [PostgreSQL 16: indexação de JSONB](https://www.postgresql.org/docs/16/datatype-json.html#JSON-INDEXING)
- [PostgreSQL 16: índices por expressão](https://www.postgresql.org/docs/16/indexes-expressional.html)
- [PostgreSQL 16: leitura de EXPLAIN](https://www.postgresql.org/docs/16/using-explain.html)
- [PostgreSQL 16: manutenção e fastupdate do GIN](https://www.postgresql.org/docs/16/gin-implementation.html#GIN-FAST-UPDATE)
