---
title: "Protheus OpenAPI"
date: 2026-08-26
weight: 40
lastmod: 2026-12-30
draft: false
description: "Biblioteca experimental em TL++ para documentar APIs REST do Protheus em OpenAPI 3.0.3, com descoberta por annotations e reflection, parâmetros, schemas e exemplos."
summary: "Descoberta de endpoints TL++ por annotations e reflection, com contratos OpenAPI, schemas, exemplos e diagnósticos de metadados."
project_status: "active"
repo_url: "https://github.com/dirleiflsilva/protheus-openapi"
post_links:
  - label: "Post técnico (Parte 1)"
    url: "/posts/protheus-openapi-jornada-tlpp-documentar-apis-rest/"
  - label: "Post técnico (Parte 2)"
    url: "/posts/hello-world-rest-tlpp-annotations-rest-doc/"
  - label: "Post técnico (Parte 3)"
    url: "/posts/tlpp-versus-wsrestful-descoberta-openapi/"
  - label: "Post técnico (Parte 4)"
    url: "/posts/yaml-invalido-encoding-normalizacao-protheus-openapi/"
  - label: "Post técnico (Parte 5)"
    url: "/posts/por-que-criar-modelo-openapi-independente/"
  - label: "Post técnico (Parte 6)"
    url: "/posts/tdd-probat-aprendizados-tlpp/"
  - label: "Post técnico (Parte 7)"
    url: "/posts/modelo-openapi-serializacao-segura-jsonobject/"
  - label: "Post técnico (Parte 8)"
    url: "/posts/contratos-completos-parametros-schemas-respostas-seguranca/"
  - label: "Post técnico (Parte 9)"
    url: "/posts/descoberta-endpoints-tlpp-annotations-reflection/"
stack:
  - Protheus
  - TL++
  - AdvPL
  - OpenAPI 3.0.3
  - REST
highlights:
  - "Descoberta TL++ por annotations e reflection, com conversão de paths e diagnósticos"
  - "Parâmetros path/query/header, schemas reutilizáveis e referências validadas"
  - "Bodies e respostas com exemplos JSON e modelo de erro baseado em captura HTTP"
tags: ["protheus", "tlpp", "advpl", "openapi", "rest", "labs"]
categories: ["Projetos & Labs"]
---

## Objetivo

Estudar e desenvolver uma biblioteca, escrita prioritariamente em TL++, capaz de produzir especificações OpenAPI para APIs REST do Protheus.

O projeto combina uma necessidade real de documentação com uma jornada pública de aprendizado. A proposta é entender os recursos nativos disponíveis, registrar seus limites e investigar uma representação uniforme para endpoints modernos em TL++ e implementações baseadas em `WSRESTFUL` no AdvPL.

## Links

- Repositório: [protheus-openapi](https://github.com/dirleiflsilva/protheus-openapi)
- Parte 1: [Protheus OpenAPI: uma jornada de TL++ para documentar APIs REST](/posts/protheus-openapi-jornada-tlpp-documentar-apis-rest/)
- Parte 2: [Hello World REST em TL++: annotations e geração nativa com REST-DOC](/posts/hello-world-rest-tlpp-annotations-rest-doc/)
- Parte 3: [TL++ versus WSRESTFUL: o que o gerador OpenAPI consegue descobrir](/posts/tlpp-versus-wsrestful-descoberta-openapi/)
- Parte 4: [YAML inválido, encoding e normalização segura no Protheus OpenAPI](/posts/yaml-invalido-encoding-normalizacao-protheus-openapi/)
- Parte 5: [Por que criar um modelo OpenAPI independente](/posts/por-que-criar-modelo-openapi-independente/)
- Parte 6: [TDD com PROBAT e aprendizados de TL++](/posts/tdd-probat-aprendizados-tlpp/)
- Parte 7: [Modelo OpenAPI e serialização segura com JsonObject](/posts/modelo-openapi-serializacao-segura-jsonobject/)
- Parte 8: [Contratos completos: parâmetros, schemas, respostas e segurança](/posts/contratos-completos-parametros-schemas-respostas-seguranca/)
- Parte 9: [Descoberta de endpoints TL++ com annotations e reflection](/posts/descoberta-endpoints-tlpp-annotations-reflection/)
- Série: [Protheus OpenAPI](/series/protheus-openapi/)

**Próximo artigo previsto:** adaptador AdvPL baseado em `WSRESTFUL` no mesmo modelo OpenAPI (parte 10).

## Estado atual

- Endpoints equivalentes em TL++ e AdvPL compilados e validados no ambiente de laboratório
- Geração nativa investigada com `tlpp.doc.generate()`, incluindo limites de descoberta, encoding e paths duplicados
- Normalizador conservador do YAML nativo coberto por 15 testes automatizados
- Descoberta, modelo intermediário e serialização definidos como responsabilidades separadas
- Adaptador TL++ com descoberta de User Functions anotadas, filtro por fonte e conversão de paths `:name` para `{name}`
- Montagem de operações no núcleo com metadados explícitos e pendências de body/respostas disponíveis por `getPending()`
- Núcleo ampliado com parâmetros `path`/`query`/`header`, schemas primitivos, objetos, arrays e referências locais
- Request bodies, respostas com schema e componentes reutilizáveis em `components/schemas`, com validação de referências aninhadas
- Exemplos em bodies e respostas, preservados em `content.application/json.example`
- Modelo de erro `RestFault` de registro opcional, baseado no corpo capturado com `SetRestFault()` no ambiente `P12_2510`
- Serialização JSON com JsonObject após validação, sem depender de `tlpp.doc.generate()`
- Contratos estáticos e quatro fixtures aprovados nas verificações locais; validador estrutural confere parâmetros contra templates, respostas, schemas e referências

Este resumo acompanha as partes 1 a 9 publicadas. As conferências de 12/12, 17/12 e 30/12/2026 usaram o [commit `93a2010` do laboratório](https://github.com/dirleiflsilva/protheus-openapi/tree/93a2010819ff209804bb1bd1326ac8588189180e). As evidências de compilação, PROBAT e HTTP citadas são os registros históricos dos diários, incluindo parâmetros e schemas em setembro e exemplos e erros em dezembro; esta revisão não inclui nova execução no AppServer. A conferência de 30/12 repetiu os três contratos estáticos do artigo e a validação estrutural das duas fixtures citadas. O adaptador AdvPL já possui incrementos no repositório, cuja apresentação fica para a próxima parte.

## Próximas etapas

- Fase 5.2: declarar Basic/Bearer em `securitySchemes` e os requisitos de segurança no documento
- Fase 5.3: avaliar headers de resposta, paginação e extensões `x-totvs`; `servers` também permanece uma lacuna do núcleo a tratar antes da distribuição
- Fase 5.4: investigar geração opcional de schemas com apoio do SX3 e documentar a decisão e seus limites
- Apresentar o adaptador AdvPL baseado em `WSRESTFUL` (Fase 4) na próxima parte da série
- Fase 6: configurar e executar o gerador, avaliar publicação do documento por REST, acrescentar YAML, demonstrar Swagger UI e preparar instalação, compatibilidade e pipeline

## Limites

O projeto é experimental, independente e não oficial. Ele não pretende substituir componentes da TOTVS, extrair fontes de RPOs compilados nem inferir com precisão absoluta payloads construídos dinamicamente.

O `401` observado no AppServer não equivale a suporte documental a Basic/Bearer. O validador estrutural cobre o subconjunto usado pelo projeto e não valida exemplos contra schemas. O modelo `RestFault` descreve o corpo observado no ambiente testado, sem garantir o mesmo formato em todas as versões e configurações.

A descoberta TL++ foi exercitada com dois fontes-alvo de `User Function`. `params` ainda não possui os mesmos diagnósticos de body/respostas. O endpoint de exemplo do núcleo monta o documento manualmente; integrar o adaptador a uma interface de execução e avaliar publicação REST pertence à Fase 6.
