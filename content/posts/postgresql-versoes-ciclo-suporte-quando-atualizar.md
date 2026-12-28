---
title: "PostgreSQL: entenda as versões, o ciclo de suporte e quando atualizar"
date: 2026-12-28
draft: false
toc: true
slug: "postgresql-versoes-ciclo-suporte-quando-atualizar"
description: "Entenda major e minor no PostgreSQL, consulte o ciclo de suporte e saiba como planejar atualizações considerando aplicação, extensões e homologação."
tags:
  - postgresql
  - atualização
  - manutenção
  - suporte
topics:
  - PostgreSQL e SQL
  - DevOps e Confiabilidade
---

Quem acompanha os exemplos do blog encontra com frequência o **PostgreSQL 16**. Ao visitar o site do projeto, porém, verá versões mais recentes. Isso costuma trazer uma dúvida: preciso atualizar imediatamente ou posso continuar estudando e trabalhando com a versão que já uso?

Para responder, precisamos entender como o PostgreSQL identifica suas versões, por quanto tempo elas recebem manutenção e o que muda entre corrigir a instalação atual e migrar para outra versão principal.

Este artigo é uma introdução documental, com referências consultadas em **27/12/2026**. O PostgreSQL 16 será nosso ponto de partida. Um procedimento executável de migração exige um ensaio específico para o ambiente.

## Como ler o número de uma versão

Considere estes dois exemplos de atualização:

| Exemplo | Tipo de atualização | Como interpretar |
|---|---|---|
| 16.15 → 16.16 | Minor | Continua na versão principal 16 |
| 16 → 17 | Major | Muda da versão principal 16 para a 17 |

Desde o PostgreSQL 10, o primeiro número identifica a **major**, ou versão principal. O número depois do ponto identifica a **minor**, uma atualização de manutenção daquela major. Assim, `16.16` significa major 16, minor 16; não significa uma sequência de dezesseis versões principais.

Em materiais antigos, você pode encontrar números como `9.6.24`. Antes da versão 10, os dois primeiros componentes identificavam a major: nesse exemplo, `9.6` é a versão principal e `24` é a minor.

A [documentação sobre atualização de clusters](https://www.postgresql.org/docs/19/upgrading.html) explica essa numeração e a compatibilidade entre versões.

## O que o ciclo de suporte representa

O projeto PostgreSQL costuma lançar uma major por ano e oferece **cinco anos de suporte comunitário para cada major**, contados a partir do lançamento inicial. Nesse período, publica correções de bugs e, quando necessário, de segurança.

O fim desse ciclo é chamado de **end-of-life**, ou EOL. O software continua podendo funcionar, mas aquela major deixa de receber manutenção da comunidade.

Instalar uma minor recente não reinicia a contagem dos cinco anos. O prazo acompanha a major.

### Situação consultada em 27/12/2026

| Major | Suporte comunitário | Fim de suporte indicado pelo projeto |
|---|---|---|
| 19 | Ativo | 19/11/2031 |
| 18 | Ativo | 14/11/2030 |
| 17 | Ativo | 08/11/2029 |
| 16 | Ativo | 09/11/2028 |
| 15 | Ativo | 11/11/2027 |
| 14 | Encerrado | 12/11/2026 |
| 13 e anteriores | Encerrado | Datas anteriores ao encerramento da 14 |

Fonte: [política oficial de versionamento e suporte](https://www.postgresql.org/support/versioning/). A tabela é um retrato da consulta; reconfira a página ao planejar uma instalação ou atualização.

O PostgreSQL 16, portanto, ainda está dentro do ciclo de suporte nessa data. Já um ambiente na versão 14 precisa entrar no planejamento de migração.

## Atualizar a minor faz parte da manutenção

Uma instalação na major 16 também precisa acompanhar as correções publicadas para essa linha. Na consulta de 27/12/2026, a minor corrente era a **16.16**. A comunidade recomenda manter a minor atual da major utilizada, como registra a [política de versionamento](https://www.postgresql.org/support/versioning/).

Entre minors da mesma major, o formato de armazenamento permanece compatível. Em geral, a atualização envolve parar o servidor, substituir os binários e reiniciar, sem dump e restore. As notas de versão podem exigir ações adicionais; confira também as instruções dos pacotes ou do serviço gerenciado.

Para organizar essa manutenção, eu registraria a versão em uso, leria as correções e definiria uma janela com verificação da aplicação após o reinício. Backups recuperáveis e um responsável pela execução fazem parte dessa preparação.

## Mudar de major exige um plano de migração

Uma nova major pode trazer incompatibilidades para aplicações e ferramentas. Não basta apontar os novos executáveis para o diretório de dados antigo. A [documentação de atualização](https://www.postgresql.org/docs/19/upgrading.html) apresenta caminhos como dump e restore, `pg_upgrade` e replicação lógica.

**É possível pular majors?** Sim: é possível migrar diretamente do PostgreSQL 14 para o 19, sem instalar as versões 15, 16, 17 e 18 no caminho, usando dump e restore ou o `pg_upgrade` da versão 19, desde que os requisitos do método escolhido sejam atendidos. A [documentação oficial](https://www.postgresql.org/docs/19/upgrading.html) orienta ler as notas de migração de todas as versões intermediárias, pois as mudanças se acumulam. O planejamento precisa incluir a compatibilidade das extensões, os testes da aplicação e das integrações e, no caso do Protheus, a confirmação da homologação da TOTVS para o destino.

| Caminho | O que considerar no planejamento |
|---|---|
| Dump e restore | Medir o tempo de exportação, restauração e validação |
| `pg_upgrade` | Conferir requisitos dos clusters, extensões e modo de transferência dos arquivos |
| Replicação lógica | Planejar sincronização, objetos não replicados e troca da aplicação para o destino |

A escolha depende do volume de dados, da indisponibilidade aceitável e das dependências do sistema. Para uma base pequena, um processo mais simples de operar pode ser preferível a uma migração com mais componentes.

O [`pg_upgrade --check`](https://www.postgresql.org/docs/19/pgupgrade.html) executa verificações de compatibilidade sem realizar a migração dos dados. Use o utilitário da versão de destino e consulte seus requisitos. Essa checagem não substitui os testes da aplicação nem comprova a compatibilidade de todos os módulos externos.

O modo escolhido também afeta o retorno. Por exemplo, com `--link`, iniciar o novo cluster depois da migração impede reutilizar com segurança o cluster antigo. O plano precisa prever como recuperar o serviço e como tratar escritas recebidas após a troca.

## Suporte comunitário, homologação e teste local

Para quem trabalha com Protheus, há três perguntas diferentes:

| Pergunta | Onde buscar a resposta |
|---|---|
| A major recebe correções da comunidade? | Política de suporte do PostgreSQL |
| A combinação é homologada para o produto? | Matriz e requisitos oficiais da TOTVS para Protheus/DBAccess |
| A aplicação funciona nesse ambiente? | Ensaios com as versões, configurações e operações utilizadas |

A referência para a segunda pergunta é a página de [bancos de dados homologados do Protheus](https://tdn.totvs.com/display/public/PROT/Banco+de+dados+homologados). Antes de decidir a atualização do ERP, confira a documentação vigente e os requisitos aplicáveis ao seu conjunto de componentes.

Inclua nesse inventário Protheus, AppServer, DBAccess, driver ODBC, PostgreSQL e sistema operacional. A versão do driver ODBC pertence ao componente de conexão; ela não informa, sozinha, a versão do servidor PostgreSQL.

Um teste local bem-sucedido é uma evidência sobre o cenário executado. Ele não concede homologação ao produto. Da mesma forma, uma combinação homologada ainda precisa passar pelos testes das customizações, integrações e rotinas usadas pela organização.

Essa distinção também aparece no artigo sobre [arquitetura, possibilidades e limitações do PostgreSQL no Protheus](/posts/postgresql-no-protheus-arquitetura-possibilidades-limitacoes/).

## Quando atualizar?

Minha proposta é separar a rotina de correções da decisão de migrar:

- **Major com suporte e minor atrasada:** avaliar as correções pendentes e programar a manutenção.
- **Major próxima do fim de suporte:** escolher o destino e começar o ensaio com antecedência suficiente para corrigir problemas.
- **Major fora de suporte:** priorizar um plano de migração, com responsáveis e prazo.
- **Recurso novo necessário:** verificar se resolve uma necessidade concreta e testar compatibilidade e comportamento.
- **Novo projeto:** avaliar uma major suportada com horizonte adequado à vida esperada do sistema e às suas dependências.

Para uma aplicação própria hoje na versão 16, eu começaria mantendo a minor e inventariando extensões, drivers, ferramentas de backup e consultas importantes. Depois escolheria uma versão de destino e faria o ensaio com dados representativos. No caso do Protheus, acrescentaria a confirmação da matriz TOTVS antes de definir o destino.

Antes da troca, o ensaio deveria responder: a aplicação funciona? Os dados e permissões foram preservados? Quanto tempo a operação leva? O desempenho atende à necessidade? Como recuperamos o serviço se a validação falhar?

O artigo sobre [validação de recuperação no PostgreSQL](/posts/backup-so-existe-depois-do-restore-validar-recuperacao-postgresql/) ajuda a preparar essa parte. Para conhecer recursos recentes que podem motivar uma avaliação, veja o [panorama do PostgreSQL 19](/posts/postgresql-19-novidades-o-que-avaliar-antes-de-atualizar/).

O PostgreSQL 16 continua sendo um ponto de partida para os estudos do blog. Manter essa referência exige acompanhar suas correções e planejar a evolução antes que o suporte termine. A decisão de migrar ganha qualidade quando combina prazo, necessidade e evidência de que o ambiente está preparado.
