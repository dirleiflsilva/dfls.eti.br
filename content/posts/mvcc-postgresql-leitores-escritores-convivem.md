---
title: "MVCC no PostgreSQL: por que leitores e escritores conseguem conviver"
date: 2026-12-07
draft: false
toc: true
slug: "mvcc-postgresql-leitores-escritores-convivem"
description: "Entenda o MVCC no PostgreSQL com duas sessões: visibilidade de versões, Read Committed, Repeatable Read e o bloqueio entre escritores."
tags:
  - postgresql
  - mvcc
  - transacoes
  - concorrencia
  - isolamento
  - locks
topics:
  - PostgreSQL e SQL
---

Uma transação atualiza o estoque de um produto e demora para confirmar. Enquanto isso, outra sessão consulta a mesma linha. Ela precisa esperar? Enxerga o saldo antigo ou o novo?

No PostgreSQL, uma consulta comum pode continuar lendo a versão visível para ela enquanto a atualização está em andamento. Essa convivência é uma das consequências do **MVCC — Multiversion Concurrency Control**, o controle de concorrência baseado em múltiplas versões.

O ponto central é separar **a versão que uma consulta pode enxergar** de **quem pode modificar uma linha naquele momento**. MVCC resolve a visibilidade; os locks continuam participando da coordenação das operações concorrentes.

Neste artigo, vamos observar essa diferença em um laboratório com uma tabela de estoque e duas sessões: ler durante uma escrita, manter uma visão estável e disputar a mesma linha entre escritores. É um exemplo independente, com dados sintéticos, alinhado à frente de concorrência do [PostgreSQL Engineering Lab](/posts/postgresql-engineering-lab-do-reliability-a-uma-trilha-completa-de-engenharia/).

> Roteiro validado localmente em 06/12/2026 no PostgreSQL **16.14**, em duas conexões a uma instância descartável. Os 15 blocos SQL foram executados na ordem apresentada; os saldos, o timeout deliberado e a limpeza foram conferidos. Essa execução verifica o comportamento do exemplo, sem medir desempenho.

## Uma linha lógica pode ter várias versões

Um `UPDATE` cria uma nova versão da linha. A versão anterior pode continuar necessária para consultas cujo snapshot ainda a considera visível. O banco decide qual versão apresentar usando informações das transações e as regras de isolamento.

Um snapshot representa uma visão de visibilidade, sem copiar o banco inteiro para cada sessão. Também não significa que toda transação verá os mesmos dados do começo ao fim: isso depende do nível de isolamento.

As colunas de sistema ajudam a entender a implementação. `xmin` identifica a transação que criou uma versão; `ctid` indica sua localização física e pode mudar após atualizações. Nenhuma delas substitui a chave de negócio ou constitui histórico de auditoria. A [documentação das colunas de sistema](https://www.postgresql.org/docs/16/ddl-system-columns.html) descreve esses campos.

```mermaid
flowchart LR
    A["Linha lógica: produto 1"] --> B["Versão anterior: saldo 100"]
    A --> C["Nova versão: saldo 90"]
    D["Leitor com snapshot anterior ao commit"] --> B
    E["Leitor com novo snapshot após o commit"] --> C
```

O diagrama considera leitores em outras transações. A própria transação escritora consegue consultar suas alterações antes do commit. A [introdução oficial ao MVCC](https://www.postgresql.org/docs/16/mvcc-intro.html) apresenta o modelo de versões e snapshots.

## Laboratório: prepare duas sessões no mesmo banco

Use um banco de estudos e abra dois terminais `psql` conectados **ao mesmo banco**, chamados A e B. Os comandos a seguir usam sintaxe do PostgreSQL 16. Execute cada bloco na sessão indicada, respeitando a ordem do artigo; não cole todos de uma vez.

Conecte as duas sessões com o mesmo usuário, com permissão para criar um schema nesse banco. Comece sem transações abertas e mantenha o autocommit padrão do `psql`: fora dos blocos explícitos de `BEGIN` e `COMMIT`, cada comando deve confirmar automaticamente. Use sessões dedicadas ao exercício, pois o roteiro altera o `lock_timeout` de B e o restaura ao padrão no final.

Na **sessão A**, crie o cenário, fora de uma transação explícita:

```sql
CREATE SCHEMA mvcc_demo;

CREATE TABLE mvcc_demo.estoque (
    produto_id integer PRIMARY KEY,
    saldo integer NOT NULL CHECK (saldo >= 0)
);

INSERT INTO mvcc_demo.estoque (produto_id, saldo)
VALUES (1, 100);

SELECT version();
```

O schema deve estar livre. Se já existir de uma tentativa anterior, confira seu conteúdo antes de decidir pela limpeza ao final do roteiro.

Na **sessão B**, limite a espera por locks para que a última experiência termine com um erro controlado:

```sql
SET lock_timeout = '2s';
```

Esse limite vale para a sessão B e não altera configurações globais.

## Experimento 1: ler durante uma escrita

Na **sessão A**, abra uma transação e retire dez unidades. Deixe a transação aberta:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE mvcc_demo.estoque
SET saldo = saldo - 10
WHERE produto_id = 1;

SELECT produto_id, saldo FROM mvcc_demo.estoque;
```

A própria A vê saldo **90**. Agora, na **sessão B**:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT produto_id, saldo FROM mvcc_demo.estoque;
```

B retorna saldo **100**, mesmo com a atualização de A ainda sem confirmação. O `SELECT` comum não precisa esperar o lock da linha mantido pelo `UPDATE`; ele lê a versão anterior visível ao seu snapshot.

Confirme na **sessão A**:

```sql
COMMIT;
```

Volte à **sessão B**, ainda na mesma transação:

```sql
SELECT produto_id, saldo FROM mvcc_demo.estoque;

COMMIT;
```

Agora B retorna **90**. Em **Read Committed**, cada `SELECT` comum obtém um snapshot no início do comando. O segundo `SELECT` começou depois do commit de A e já pode enxergar a alteração. Esse é o nível de isolamento padrão do PostgreSQL; aqui, ele foi declarado explicitamente para tornar o experimento independente da configuração da conexão.

Isso explica por que colocar duas consultas entre `BEGIN` e `COMMIT` não garante, por si só, uma visão estável entre elas.

## Experimento 2: preservar a visão em Repeatable Read

Continue com saldo 90, deixado pelo primeiro experimento. Na **sessão B**, inicie outra transação e faça a primeira leitura:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;

SELECT produto_id, saldo FROM mvcc_demo.estoque;
```

B vê **90**. No PostgreSQL, esse nível mantém o snapshot estabelecido pelo primeiro comando que consulta ou modifica dados, e não simplesmente pelo `BEGIN`.

Na **sessão A**, retire mais dez unidades e confirme:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE mvcc_demo.estoque
SET saldo = saldo - 10
WHERE produto_id = 1;

COMMIT;
```

Na **sessão B**, consulte antes e depois de encerrar sua transação:

```sql
SELECT produto_id, saldo FROM mvcc_demo.estoque;

COMMIT;

SELECT produto_id, saldo FROM mvcc_demo.estoque;
```

A leitura dentro da transação continua retornando **90**. A leitura após o `COMMIT`, executada em autocommit, retorna **80**. A confirmou a escrita enquanto B mantinha a visão anterior.

| Momento da consulta em B | Saldo visível |
|---|---:|
| Read Committed, antes do commit de A | 100 |
| Read Committed, novo comando após o commit de A | 90 |
| Repeatable Read, primeira leitura | 90 |
| Repeatable Read, após A confirmar outra atualização | 90 |
| Nova consulta após encerrar Repeatable Read | 80 |

Essas diferenças seguem as regras de [isolamento de transações do PostgreSQL](https://www.postgresql.org/docs/16/transaction-iso.html). Repeatable Read preserva a visão para leituras, mas ainda permite anomalias de serialização. Transações que também escrevem podem precisar ser repetidas após conflitos; escolher o isolamento exige considerar a operação inteira.

## Experimento 3: dois escritores ainda disputam a mesma linha

Na **sessão A**, atualize novamente e mantenha a transação aberta:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE mvcc_demo.estoque
SET saldo = saldo - 10
WHERE produto_id = 1;
```

Na **sessão B**, tente atualizar a mesma linha:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE mvcc_demo.estoque
SET saldo = saldo - 5
WHERE produto_id = 1;
```

B espera e, com o limite configurado, recebe um erro de `lock timeout`. Neste cenário, A ainda mantém o lock que impede a segunda atualização. MVCC não autoriza as duas escritas conflitantes a avançarem livremente.

O timeout é o resultado esperado desta etapa, não um deadlock: B espera por A, mas A não espera por B. O limite de dois segundos apenas interrompe essa espera para permitir que o roteiro prossiga.

Como o erro deixa a transação B abortada, execute na **sessão B**:

```sql
ROLLBACK;
```

Desfaça também a alteração da **sessão A**:

```sql
ROLLBACK;

SELECT produto_id, saldo FROM mvcc_demo.estoque;
```

O saldo permanece **80**. As duas tentativas deste experimento foram desfeitas.

Esse é também o limite da frase “leitores não bloqueiam escritores”. Um `SELECT ... FOR UPDATE` solicita locks de linha e pode esperar ou bloquear escritas. Consultas comuns adquirem locks de tabela que entram em conflito com `ACCESS EXCLUSIVE`, usado por operações como `TRUNCATE`. Os modos e conflitos estão na [documentação de locks](https://www.postgresql.org/docs/16/explicit-locking.html).

## O custo de manter versões antigas

Para preservar a visão de B no segundo experimento, o PostgreSQL precisa manter a versão que B ainda pode enxergar. Um snapshot antigo pode atrasar a remoção de versões, mesmo depois que a escrita foi confirmada.

O `VACUUM`, normalmente acionado pelo autovacuum, recupera espaço de versões que já podem ser removidas. Ele não pode descartar uma versão ainda necessária. Transações longas e sessões esquecidas com transação aberta merecem atenção; o efeito depende, entre outras coisas, do snapshot retido e da atividade concorrente.

Essa é a ponte com [autovacuum e crescimento de tabelas](/posts/autovacuum-crescimento-tabelas-workload-inspirado-protheus/): liberar espaço para reutilização também não garante reduzir o arquivo em disco. A [documentação de manutenção](https://www.postgresql.org/docs/16/routine-vacuuming.html) detalha essas responsabilidades.

O roteiro aqui verifica visibilidade e conflito de escrita. Ele não mede bloat, latência, throughput ou eficácia do autovacuum.

## Limpeza do exemplo

Depois de encerrar as transações nas duas sessões, execute na **sessão A**:

```sql
DROP TABLE mvcc_demo.estoque;
DROP SCHEMA mvcc_demo;
```

Na **sessão B**, restaure a configuração local:

```sql
RESET lock_timeout;
```

## O que observar na aplicação

Ao investigar concorrência, comece perguntando qual snapshot a consulta usa, quando ele foi estabelecido e se a operação pede algum lock explícito.

Para relatórios com várias consultas, avalie a necessidade de uma visão consistente entre comandos. Para alterações de estoque, saldo ou reservas, examine também como a regra de negócio é protegida contra concorrência. Ler um valor e depois gravar um número calculado pela aplicação pode sobrescrever uma mudança concorrente; o MVCC não valida essa regra automaticamente.

Os dois leitores do exemplo obtiveram respostas coerentes com seus snapshots. Os escritores que tentaram mudar a mesma linha precisaram coordenar o acesso. Entender essas duas partes ajuda a explicar tanto a convivência entre consultas e atualizações quanto os bloqueios que continuam aparecendo no dia a dia.
