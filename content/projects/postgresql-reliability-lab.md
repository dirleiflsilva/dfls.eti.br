---
title: "PostgreSQL Reliability Lab"
date: 2026-04-26
weight: 10
lastmod: 2026-12-27
draft: false
description: "Laboratório prático de confiabilidade em PostgreSQL, com Docker, recuperação, alta disponibilidade, observabilidade, performance e pipeline de dados."
summary: "Projeto autoral de DBRE com PostgreSQL: oito labs com ambiente reproduzível, recuperação, alta disponibilidade, observabilidade, performance e ETL incremental com retomada após falhas."
project_status: "active"
repo_url: "https://github.com/dirleiflsilva/postgresql-reliability-lab"
post_links:
  - label: "Post técnico (Lab 01)"
    url: "/posts/postgresql-reliability-lab-lab-01-ambiente-confiavel-com-docker/"
  - label: "Post técnico (Lab 02)"
    url: "/posts/postgresql-reliability-lab-lab-02-inicializacao-de-banco-de-dados/"
  - label: "Post técnico (Lab 03)"
    url: "/posts/postgresql-reliability-lab-lab-03-backup-restore-pitr/"
  - label: "Post técnico (Lab 04)"
    url: "/posts/postgresql-reliability-lab-lab-04-streaming-replication/"
  - label: "Post técnico (Lab 05)"
    url: "/posts/postgresql-reliability-lab-lab-05-failover-automatico/"
  - label: "Post técnico (Lab 06)"
    url: "/posts/postgresql-reliability-lab-lab-06-observabilidade/"
  - label: "Post técnico (Lab 07)"
    url: "/posts/postgresql-reliability-lab-lab-07-performance/"
  - label: "Post técnico (Lab 08)"
    url: "/posts/postgresql-reliability-lab-lab-08-data-pipeline/"
stack:
  - PostgreSQL
  - Docker
  - Docker Compose
  - Bash
  - SQL
  - Python
  - psycopg
  - pgbench
  - Patroni
  - etcd
  - HAProxy
  - Prometheus
  - Grafana
  - Loki
highlights:
  - "Base reproduzível com Docker Compose, persistência e healthcheck"
  - "Roles, schemas e privilégios separados por responsabilidade"
  - "Backups lógico e físico restaurados em ambientes isolados"
  - "WAL archiving e PITR validados com simulação de incidente"
  - "Replicação assíncrona com leitura em standby e teste de reconexão"
  - "Failover automático com Patroni, etcd e HAProxy"
  - "Métricas, logs estruturados, dashboard e regras de alerta validados ponta a ponta"
  - "Consultas e índices comparados com EXPLAIN, pg_stat_statements e pgbench"
  - "ETL incremental entre dois bancos com outbox, quarentena e checkpoint transacional"
  - "Retomada após falhas antes e depois do commit e dois consumidores concorrentes verificados"
  - "Experimento complementar de autovacuum com exclusão lógica e investigação de reutilização de espaço"
tags: ["postgresql", "dbre", "reliability", "labs", "devops"]
categories: ["Projetos & Labs"]
---

## Objetivo

Criar e evoluir um laboratório prático de confiabilidade para PostgreSQL, com foco em operação, padronização e testes de cenários reais.

Os posts vinculados apresentam o **Lab 01 (Foundation)**, o **Lab 02 (Database Initialization)**, o **Lab 03 (Backup & Restore)**, o **Lab 04 (Streaming Replication)**, o **Lab 05 (Automatic Failover)**, o **Lab 06 (Observability)** e o **Lab 07 (Performance)**. O projeto cobre a criação do ambiente, recuperação point-in-time, replicação física, failover automático, observabilidade com métricas e logs estruturados e investigação de consultas com evidências de antes e depois.

O **Lab 08 (Data Pipeline)** encerra a sequência original com ingestão incremental e publicação de vendas diárias usando PostgreSQL e Python/psycopg. A implementação usa dois bancos independentes, outbox transacional na origem e confirmação conjunta de dados, relatório, checkpoint e auditoria no destino. O ambiente é autônomo e não exige executar os labs anteriores.

Um experimento complementar reutiliza a stack do Lab 07 para observar atualizações, exclusão lógica e manutenção automática em 100 mil movimentos sintéticos inspirados em ERP. O recorte investiga crescimento e reutilização de espaço, sem constituir benchmark do Protheus ou medição de capacidade sustentada.

## Links

- Repositório: [postgresql-reliability-lab](https://github.com/dirleiflsilva/postgresql-reliability-lab)
- Deep dive técnico (Lab 01): [PostgreSQL Reliability Lab - Lab 01: Ambiente confiável com Docker](/posts/postgresql-reliability-lab-lab-01-ambiente-confiavel-com-docker/)
- Deep dive técnico (Lab 02): [PostgreSQL Reliability Lab - Lab 02: Inicialização de banco de dados](/posts/postgresql-reliability-lab-lab-02-inicializacao-de-banco-de-dados/)
- Deep dive técnico (Lab 03): [Backup não basta — restore, WAL archiving e PITR](/posts/postgresql-reliability-lab-lab-03-backup-restore-pitr/)
- Implementação (Lab 03): [Backup lógico, backup físico, WAL archiving e PITR](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/main/labs/03-backup-restore)
- Deep dive técnico (Lab 04): [Streaming Replication no PostgreSQL](/posts/postgresql-reliability-lab-lab-04-streaming-replication/)
- Implementação (Lab 04): [Replicação física assíncrona e teste de reconexão](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/main/labs/04-replication)
- Deep dive técnico (Lab 05): [Failover automático com Patroni, etcd e HAProxy](/posts/postgresql-reliability-lab-lab-05-failover-automatico/)
- Implementação (Lab 05): [Failover automático e reintegração do antigo líder](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/488cc77/labs/05-failover)
- Deep dive técnico (Lab 06): [Observabilidade com Prometheus, Grafana e Loki](/posts/postgresql-reliability-lab-lab-06-observabilidade/)
- Implementação (Lab 06): [Métricas, logs, dashboards e regras de alerta](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/594ed7b/labs/06-observability)
- Deep dive técnico (Lab 07): [Investigando performance no PostgreSQL](/posts/postgresql-reliability-lab-lab-07-performance/)
- Implementação (Lab 07): [Consultas, índices e otimização com evidências de antes e depois](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/375db8a/labs/07-performance)
- Deep dive técnico (Lab 08): [Pipeline de dados confiável com PostgreSQL e Python](/posts/postgresql-reliability-lab-lab-08-data-pipeline/)
- Implementação (Lab 08): [Pipeline incremental com PostgreSQL e Python](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/81b7037/labs/08-data-pipeline)
- Validação (Lab 08): [Carga, quarentena, falhas e retomada em 20/12/2026](https://github.com/dirleiflsilva/postgresql-reliability-lab/blob/81b7037/labs/08-data-pipeline/evidence/validation.md)
- Experimento complementar: [Autovacuum e crescimento de tabelas](https://github.com/dirleiflsilva/postgresql-reliability-lab/tree/19f7908/experiments/autovacuum-protheus-like)
- Artigo complementar: [Autovacuum e crescimento de tabelas em um workload inspirado no Protheus](/posts/autovacuum-crescimento-tabelas-workload-inspirado-protheus/)

## Estado atual

- Foundation pronta com Docker
- Inicialização ordenada de roles, extensões, schemas e tabelas
- Modelo de e-commerce com massa de dados reproduzível
- Validação automatizada do estado operacional e dos dados
- Backup lógico restaurado em banco separado
- Backup físico restaurado em container isolado
- WAL archiving validado com publicação atômica dos segmentos
- PITR validado por timestamp anterior a um incidente simulado
- Teste destrutivo de repetição com rejeição de backups parciais
- Réplica física por streaming com slot de replicação e leitura em hot standby
- Propagação de escritas e rejeição de escrita na réplica verificadas
- Retomada da replicação após interrupção validada, com acompanhamento de WAL
- Failover automático com retomada da escrita pelo mesmo endpoint
- Reintegração do antigo líder como réplica por meio de `pg_rewind`
- Métricas dos dois nós PostgreSQL e do Patroni coletadas pelo Prometheus
- Logs JSON do PostgreSQL ingeridos e consultados no Loki
- Dashboard do Grafana e regras de alerta provisionados automaticamente
- Caminho de telemetria validado ponta a ponta com evidência identificável
- Lab de performance validado com 10.000 clientes e 100.000 pedidos reproduzíveis
- Equivalência dos resultados verificada entre consultas e fases do benchmark
- Filtro diário e índice parcial com redução do trabalho observado; índice de histórico sem ganho relevante na carga testada
- Custos de escrita, armazenamento e WAL registrados em comparação exploratória
- Pipeline incremental com captura de inclusões, atualizações e exclusões por outbox transacional
- Eventos inválidos preservados em quarentena, com correção por novos eventos da origem
- Rollback antes do commit, retomada após commit sem confirmação e reexecução sem novos lotes verificados
- Dois consumidores concorrentes serializados pelo checkpoint; cenário final com 106 eventos, 101 pedidos, 82 pagos e receita de 40095.00
- Experimento de autovacuum com contagens conciliadas e manutenção automática observada em duas execuções; na rodada de reutilização, o heap permaneceu estável na primeira e voltou a crescer na segunda, enquanto os índices cresceram em ambas

## Sequência original concluída

Os oito labs da sequência original possuem implementação e validação registradas. No Lab 08, as falhas foram injetadas pelo ETL antes e depois do commit; a concorrência testada foi entre dois consumidores, sem escritores externos. Esses resultados não representam testes de perda de disco, queda do host ou failover do pipeline.

O recorte permanece didático: produtores são serializados, o agregado é recalculado por inteiro e não há retenção automática de eventos. A retomada depende da preservação do estado; restaurar ou substituir a origem exige reconciliação e reconstrução coordenada do destino. As evoluções seguem a partir das evidências e dos limites de cada experimento.
