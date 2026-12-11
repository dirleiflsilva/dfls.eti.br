---
title: "SQL da Semana #20 — Dica SQL: índices parciais e filtros seletivos"
date: 2026-12-10
draft: false
toc: true
slug: "sql-da-semana-20-indices-parciais-filtros-seletivos"
description: "Use índices parciais no PostgreSQL para consultar uma fila de tarefas pendentes. Compare planos, entenda filtros seletivos e teste consultas parametrizadas."
tags:
  - postgresql
  - sql
  - indices
  - indices-parciais
  - explain
  - performance
  - sql-da-semana
topics:
  - PostgreSQL e SQL
series:
  - SQL da Semana
series_order: 20
---

Uma fila de integração guarda cem mil tarefas, mas apenas mil continuam pendentes. A consulta operacional procura as próximas tarefas de uma empresa. Faz sentido manter um índice dessa consulta sobre todo o histórico concluído?

Um **índice parcial** permite indexar somente as linhas que satisfazem um predicado. Nesta dica, vamos construir um índice para tarefas pendentes, comparar o plano antes e depois e observar uma diferença importante entre parâmetros de busca e parâmetros que determinam o próprio subconjunto indexado.

O cenário é uma aplicação própria, com dados sintéticos. Não envolve alterações em tabelas de ERP nem implementa um worker concorrente: selecionar tarefas e reservá-las com segurança são problemas diferentes.

> O [laboratório do episódio 20](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/8e2bd257d387431c421ba234f1ada1d01a5fb412/episodios/20-indices-parciais-filtros-seletivos) reúne os cinco scripts completos, os gabaritos dos exercícios e o [registro dos planos e validações](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/8e2bd257d387431c421ba234f1ada1d01a5fb412/episodios/20-indices-parciais-filtros-seletivos/planos-observados.txt), executado em **10/12/2026** no **PostgreSQL 16.14**. Tente resolver os exercícios antes de consultar os gabaritos.

## Uma fila pequena dentro de uma tabela maior

Execute os blocos SQL em ordem, na mesma conexão `psql`, em um banco PostgreSQL de estudos. O schema `sql_semana_20` deve estar livre. O roteiro usa `BEGIN` e termina com `ROLLBACK`, descartando os objetos criados.

```sql
BEGIN;

CREATE SCHEMA sql_semana_20;

CREATE TABLE sql_semana_20.tarefas (
    tarefa_id integer PRIMARY KEY,
    empresa_id integer NOT NULL,
    situacao text NOT NULL
        CHECK (situacao IN ('pendente', 'concluida')),
    criada_em timestamp without time zone NOT NULL,
    descricao text NOT NULL
);

INSERT INTO sql_semana_20.tarefas
    (tarefa_id, empresa_id, situacao, criada_em, descricao)
SELECT
    n,
    1 + ((n - 1) % 10),
    CASE WHEN n <= 1000 THEN 'pendente' ELSE 'concluida' END,
    TIMESTAMP '2026-12-01 00:00:00' + n * INTERVAL '1 minute',
    'Tarefa sintética ' || n
FROM generate_series(1, 100000) AS g(n);

ANALYZE sql_semana_20.tarefas;

SELECT situacao, count(*) AS quantidade
FROM sql_semana_20.tarefas
GROUP BY situacao
ORDER BY situacao;
```

São **99.000 concluídas e 1.000 pendentes**. Cada uma das dez empresas tem cem pendências. O filtro `situacao = 'pendente'` conserva 1% da tabela; combinado com `empresa_id = 3`, conserva 0,1%, antes do `LIMIT`.

Aqui, chamar o filtro de seletivo significa que ele deixa passar poucas linhas. Isso não basta para escolher um índice: também precisamos considerar quais consultas são frequentes, sua ordenação e o custo de manter a estrutura nas escritas.

## Observe a consulta antes do índice

A operação precisa das dez pendências mais antigas da empresa 3. O identificador desempata tarefas com o mesmo horário:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT tarefa_id, empresa_id, criada_em, descricao
FROM sql_semana_20.tarefas
WHERE situacao = 'pendente'
  AND empresa_id = 3
ORDER BY criada_em, tarefa_id
LIMIT 10;
```

Os IDs esperados são **3, 13, 23, 33, 43, 53, 63, 73, 83 e 93**. Para visualizar as linhas, execute a consulta sem o prefixo `EXPLAIN (ANALYZE, BUFFERS)`.

Registre o plano inicial. `ANALYZE` dentro de `EXPLAIN` executa a consulta; `BUFFERS` acrescenta informações sobre os acessos a buffers. A [documentação de EXPLAIN](https://www.postgresql.org/docs/16/using-explain.html) explica como ler essas medidas. O [episódio 17](/posts/sql-da-semana-17-explain-planos-execucao/) também trabalha essa leitura com exemplos.

## Separe o predicado das chaves de busca

Crie o índice e repita exatamente a consulta:

```sql
CREATE INDEX tarefas_pendentes_empresa_criacao_idx
    ON sql_semana_20.tarefas (empresa_id, criada_em, tarefa_id)
    WHERE situacao = 'pendente';

ANALYZE sql_semana_20.tarefas;

EXPLAIN (ANALYZE, BUFFERS)
SELECT tarefa_id, empresa_id, criada_em, descricao
FROM sql_semana_20.tarefas
WHERE situacao = 'pendente'
  AND empresa_id = 3
ORDER BY criada_em, tarefa_id
LIMIT 10;
```

O `WHERE` do índice define **quais linhas entram**. As colunas entre parênteses definem **como essas entradas são organizadas**. `situacao` participa do predicado sem precisar ser uma chave do índice.

A igualdade por empresa vem primeiro. Dentro dessa empresa, as entradas seguem `criada_em` e `tarefa_id`, a ordem solicitada pela consulta. Essa escolha combina busca e ordenação no B-tree, conforme as regras de [índices multicoluna](https://www.postgresql.org/docs/16/indexes-multicolumn.html).

Confira se o plano passou a mencionar `tarefas_pendentes_empresa_criacao_idx` e se a ordenação deixou de precisar de um nó `Sort`. A consulta também pede `descricao`, ausente do índice, portanto o exemplo não procura demonstrar um acesso coberto por index-only scan.

O resultado deve continuar igual. Criar um índice oferece outro caminho de acesso; não altera a regra de seleção nem obriga o planejador a escolhê-lo.

## O filtro da consulta precisa justificar o subconjunto

Compare duas consultas com filtros mais amplos:

```sql
EXPLAIN
SELECT tarefa_id, empresa_id, criada_em, descricao
FROM sql_semana_20.tarefas
WHERE empresa_id = 3
ORDER BY criada_em, tarefa_id
LIMIT 10;

EXPLAIN
SELECT tarefa_id, empresa_id, criada_em, descricao
FROM sql_semana_20.tarefas
WHERE situacao IN ('pendente', 'concluida')
  AND empresa_id = 3
ORDER BY criada_em, tarefa_id
LIMIT 10;
```

Nenhuma delas pode depender apenas do índice parcial para encontrar todas as linhas elegíveis: ambas admitem tarefas concluídas, ausentes dessa estrutura.

O planejador precisa reconhecer, ao planejar, que as condições da consulta implicam o predicado do índice. Não convém depender de reescritas arbitrárias de expressões equivalentes. Manter `situacao = 'pendente'` explícito facilita essa correspondência. A [documentação de índices parciais](https://www.postgresql.org/docs/16/indexes-partial.html) detalha essa exigência.

## Parâmetros: o que muda com um plano genérico

Uma aplicação pode parametrizar somente a empresa ou também a situação. Vamos isolar o efeito usando um plano genérico, que precisa servir para os possíveis valores dos parâmetros:

```sql
SET LOCAL plan_cache_mode = force_generic_plan;

PREPARE fila_pendente_por_empresa(integer) AS
SELECT tarefa_id, empresa_id, criada_em, descricao
FROM sql_semana_20.tarefas
WHERE situacao = 'pendente'
  AND empresa_id = $1
ORDER BY criada_em, tarefa_id
LIMIT 10;

PREPARE fila_por_situacao(text, integer) AS
SELECT tarefa_id, empresa_id, criada_em, descricao
FROM sql_semana_20.tarefas
WHERE situacao = $1
  AND empresa_id = $2
ORDER BY criada_em, tarefa_id
LIMIT 10;

EXPLAIN EXECUTE fila_pendente_por_empresa(3);
EXPLAIN EXECUTE fila_por_situacao('pendente', 3);
```

Na primeira consulta, o literal fixa o subconjunto de pendências; parametrizar a empresa preserva essa condição. Na segunda, o plano genérico precisa admitir, por exemplo, `$1 = 'concluida'`. Receber `'pendente'` nessa execução não torna o índice parcial suficiente para esse plano.

Agora observe um plano customizado para os valores fornecidos:

```sql
SET LOCAL plan_cache_mode = force_custom_plan;

EXPLAIN EXECUTE fila_por_situacao('pendente', 3);

DEALLOCATE fila_pendente_por_empresa;
DEALLOCATE fila_por_situacao;
```

Um plano customizado pode considerar o valor conhecido e usar o índice parcial. No modo padrão `auto`, o PostgreSQL avalia planos genéricos e customizados segundo sua política de custos; não é correto concluir que toda consulta parametrizada perde o índice. A [documentação de PREPARE](https://www.postgresql.org/docs/16/sql-prepare.html) explica essa escolha.

As configurações locais acima servem ao experimento e serão desfeitas pelo rollback. Para investigar uma aplicação, observe o SQL e os planos que ela realmente utiliza.

## A tarefa mudou de situação: confira o resultado

Marque a tarefa 3 como concluída e consulte novamente:

```sql
UPDATE sql_semana_20.tarefas
SET situacao = 'concluida'
WHERE tarefa_id = 3;

SELECT tarefa_id
FROM sql_semana_20.tarefas
WHERE situacao = 'pendente'
  AND empresa_id = 3
ORDER BY criada_em, tarefa_id
LIMIT 10;
```

Agora os IDs devem ser **13, 23, 33, 43, 53, 63, 73, 83, 93 e 103**. A aplicação não precisa reconstruir o índice a cada mudança de situação. A manutenção acompanha as escritas; versões antigas e espaço físico continuam sujeitos às regras de MVCC e vacuum.

Ter menos entradas é uma vantagem potencial, mas uma fila com mudanças frequentes também gera manutenção. Se a quantidade de pendências crescer muito, o custo e a utilidade do índice podem mudar. Reavalie a distribuição e os planos com uma carga representativa.

## Exercícios para adaptar a dica

1. Antes do rollback, troque a empresa por 7. Após a atualização acima, o resultado deve continuar começando em 7, 17 e 27: nenhuma tarefa dessa empresa foi alterada.
2. Compare a consulta original com uma que ordena por `tarefa_id` apenas. Verifique no plano se o mesmo índice entrega a nova ordem sem uma etapa adicional.
3. Pense em uma consulta frequente sobre tarefas concluídas. O índice parcial atual não cobre essa necessidade; desenhe um candidato a partir dos filtros e da ordenação dessa outra consulta.

Ao terminar, na mesma conexão:

```sql
ROLLBACK;
```

Se algum comando falhar e a transação ficar abortada, execute `ROLLBACK` antes de recomeçar pelo primeiro bloco. A desconexão também descarta os prepared statements da sessão.

## O que foi observado na validação

O [registro publicado em 10/12/2026](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/8e2bd257d387431c421ba234f1ada1d01a5fb412/episodios/20-indices-parciais-filtros-seletivos/planos-observados.txt) documenta a execução do laboratório no **PostgreSQL 16.14** do Compose, com `ON_ERROR_STOP=1`. Nenhum método de acesso foi forçado; a política de planos preparados foi alterada localmente para comparar planos genéricos e customizados. Os planos observados foram:

| Consulta | Caminho observado |
|---|---|
| Pendências da empresa 3, antes do índice | `Seq Scan` seguido de `Sort` |
| Mesma consulta, após criar o índice | `Index Scan` no índice parcial, sem `Sort` |
| Empresa 3 sem restringir a pendências, nas duas versões | `Seq Scan` seguido de `Sort` |
| Plano genérico com situação literal e empresa parametrizada | `Index Scan` no índice parcial |
| Plano genérico com situação e empresa parametrizadas | `Seq Scan` seguido de `Sort` |
| Plano customizado com situação pendente | `Index Scan` no índice parcial |
| Pendências da empresa 7 | `Index Scan` no índice parcial, sem `Sort` |
| Pendências da empresa 3 ordenadas apenas por ID | `Bitmap Heap Scan`, `Bitmap Index Scan` e `Sort` |
| Concluídas, antes do índice candidato do terceiro exercício | `Seq Scan` seguido de `Sort` |
| Concluídas, após o índice candidato | `Index Scan` no índice das concluídas, sem `Sort` |

A validação confere os IDs e sua ordem antes e depois do índice, nas consultas preparadas e após concluir a tarefa 3. Também compara todas as colunas e a multiplicidade das 100.000 tarefas com a massa esperada, usando `EXCEPT ALL` nas duas direções, e verifica os exercícios, as chaves e predicados dos dois índices, a desalocação dos prepared statements e a limpeza após `ROLLBACK`.

O [README do laboratório](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/8e2bd257d387431c421ba234f1ada1d01a5fb412/episodios/20-indices-parciais-filtros-seletivos/README.md#validação) registra duas execuções completas com saída **0**. No teste de falha, alterar somente a descrição da tarefa 100000 fez a validação encerrar com saída **3** e `ERROR: Massa divergente: tarefas`. Como essa alteração preserva os IDs consultados, o teste verifica a conferência da linha completa.

Os sete arquivos publicados foram conferidos nesta revisão com o commit `8e2bd257`. Os resultados acima são os registros publicados do laboratório; não houve nova execução SQL nesta revisão.

## Reproduzindo o laboratório

Os [cinco scripts](https://github.com/dirleiflsilva/sql-da-semana-postgresql/tree/8e2bd257d387431c421ba234f1ada1d01a5fb412/episodios/20-indices-parciais-filtros-seletivos) complementam os exemplos do artigo:

| Arquivo | Finalidade |
|---|---|
| `01-tabelas.sql` | Abre a transação e cria schema e tabela |
| `02-dados.sql` | Carrega a massa, coleta estatísticas e prepara a validação |
| `03-consultas.sql` | Compara planos, testa parâmetros e conclui a tarefa 3 |
| `04-exercicio.sql` | Apresenta os gabaritos e um índice candidato para concluídas |
| `05-validacao.sql` | Confere massa, resultados, índices e limpeza após `ROLLBACK` |

Prepare o Compose conforme o [README do episódio](https://github.com/dirleiflsilva/sql-da-semana-postgresql/blob/8e2bd257d387431c421ba234f1ada1d01a5fb412/episodios/20-indices-parciais-filtros-seletivos/README.md#preparação-e-execução). Na raiz do repositório do laboratório, abra o `psql`:

```bash
docker compose exec postgres \
  psql -X -v ON_ERROR_STOP=1 -P pager=off -U postgres -d sql_da_semana
```

Ajuste usuário e banco se personalizou o `.env`. Dentro do `psql`:

```psql
\i /sql-da-semana/20-indices-parciais-filtros-seletivos/01-tabelas.sql
\i /sql-da-semana/20-indices-parciais-filtros-seletivos/02-dados.sql
\i /sql-da-semana/20-indices-parciais-filtros-seletivos/03-consultas.sql
\i /sql-da-semana/20-indices-parciais-filtros-seletivos/04-exercicio.sql
\i /sql-da-semana/20-indices-parciais-filtros-seletivos/05-validacao.sql
```

**Execute os cinco arquivos em ordem, na mesma conexão, sem `COMMIT` entre etapas.** Não use `--single-transaction` nem uma transação externa: os scripts controlam esse ciclo. Se executou os exemplos do artigo, conclua o `ROLLBACK` antes de começar os arquivos completos. O schema precisa estar livre; o roteiro falha se ele já existir, sem remover objetos preexistentes.

A execução bem-sucedida termina com `NOTICE: Validação do episódio 20 concluída com sucesso.` Os prepared statements são desalocados em `03-consultas.sql`; `ROLLBACK` não os remove. Em caso de erro, execute `ROLLBACK` na mesma conexão. Se a falha ocorreu antes dos comandos `DEALLOCATE`, encerre a conexão e abra outra antes de reiniciar o roteiro.

## Limites e uso na prática

O experimento verifica resultados e caminhos de acesso em uma distribuição controlada. Não mede throughput, concorrência, bloat ou custo de escrita, nem estabelece um percentual universal para adotar índices parciais. Tempos e buffers variam entre execuções e ambientes.

Em uma tabela já utilizada por outras sessões, planeje a criação do índice separadamente. O `CREATE INDEX` comum pode bloquear escritas; `CREATE INDEX CONCURRENTLY` tem regras próprias e não pode ser executado dentro do `BEGIN` deste roteiro. A [referência de CREATE INDEX](https://www.postgresql.org/docs/16/sql-createindex.html) descreve esses cuidados e as restrições do predicado, incluindo a exigência de funções imutáveis. Um filtro com uma janela móvel baseada em `now()` não atende a essa exigência.

O ponto de partida é uma consulta concreta: qual subconjunto ela acessa, como localiza e ordena as linhas e se o plano consegue reconhecer esse recorte. É essa combinação que torna o índice parcial um candidato útil para a fila.
