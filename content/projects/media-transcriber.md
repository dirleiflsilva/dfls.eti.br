---
title: "Media Transcriber"
date: 2026-07-20
lastmod: 2026-12-23
weight: 20
draft: false
description: "Aplicação Python para transcrição local com FFmpeg e faster-whisper, CLI e API HTTP com núcleo compartilhado, jobs em memória e execução em Docker."
summary: "Laboratório de Engenharia de Software com Python: CLI e API HTTP com FastAPI reutilizando o mesmo núcleo de transcrição, com jobs síncronos em memória, Docker e testes automatizados."
project_status: "active"
repo_url: "https://gitlab.com/dirleiflsilva/media-transcriber"
post_links:
  - label: "Post de apresentação"
    url: "/posts/media-transcriber-laboratorio-engenharia-software-python/"
  - label: "Fundação do projeto Python"
    url: "/posts/fundacao-projeto-python-qualidade-ci/"
  - label: "Primeira CLI com testes"
    url: "/posts/cli-python-testes-media-transcriber/"
  - label: "Integração testável com FFmpeg"
    url: "/posts/integrando-ffmpeg-forma-testavel-media-transcriber/"
  - label: "Speech-to-Text e arquitetura modular"
    url: "/posts/speech-to-text-desacoplado-arquitetura-modular-media-transcriber/"
  - label: "Da arquitetura modular à execução reproduzível com Docker"
    url: "/posts/arquitetura-modular-container-docker-media-transcriber/"
  - label: "Da CLI à API HTTP: duas interfaces para o mesmo núcleo"
    url: "/posts/cli-api-http-mesmo-nucleo-media-transcriber/"
stack:
  - Python
  - pytest
  - Ruff
  - GitLab CI/CD
  - FFmpeg
  - faster-whisper
  - Docker
  - FastAPI
  - Uvicorn
highlights:
  - "Evolução incremental guiada por problemas reais"
  - "Conversão com FFmpeg e testes unitários e de integração"
  - "Transcrição local com seleção de idioma e modelo e saída em texto"
  - "Caso de uso independente da CLI, com contratos e adaptadores"
  - "CLI e API HTTP com composição compartilhada e testes de equivalência do texto"
  - "API com upload, consulta de jobs e texto, validação e documentação OpenAPI"
  - "CLI e API em Docker com FFmpeg, cache de modelos e testes da imagem"
  - "Roadmap de CLI a uma aplicação self-hosted"
tags: ["python", "engenharia de software", "testes", "ci-cd", "labs"]
categories: ["Projetos & Labs"]
---

## Objetivo

Construir uma aplicação para processar e transcrever arquivos de áudio e vídeo enquanto exploro, de forma prática, o ciclo de desenvolvimento de software com Python.

O projeto deverá evoluir em etapas. Tecnologias, padrões e abstrações serão introduzidos quando ajudarem a resolver problemas concretos, sem antecipar uma arquitetura mais complexa do que a aplicação exige.

## Links

- Repositório: [media-transcriber](https://gitlab.com/dirleiflsilva/media-transcriber)
- Série de artigos: [Media Transcriber](/series/media-transcriber/)
- Post de apresentação: [De uma ideia abandonada a um laboratório de Engenharia de Software com Python](/posts/media-transcriber-laboratorio-engenharia-software-python/)
- Fundação do projeto: [Como estruturei um projeto Python com qualidade e CI](/posts/fundacao-projeto-python-qualidade-ci/)
- Primeira CLI: [CLI em Python com testes: a primeira funcionalidade do Media Transcriber](/posts/cli-python-testes-media-transcriber/)
- Integração com FFmpeg: [Integrando FFmpeg de forma testável no Media Transcriber](/posts/integrando-ffmpeg-forma-testavel-media-transcriber/)
- Speech-to-Text e arquitetura: [Speech-to-Text desacoplado e arquitetura modular — Media Transcriber](/posts/speech-to-text-desacoplado-arquitetura-modular-media-transcriber/)
- Arquitetura e Docker: [Da arquitetura modular à execução reproduzível com Docker](/posts/arquitetura-modular-container-docker-media-transcriber/)
- CLI e API HTTP: [Da CLI à API HTTP: duas interfaces para o mesmo núcleo](/posts/cli-api-http-mesmo-nucleo-media-transcriber/)
- API HTTP publicada: [tag v0.7.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.7.0) e [documentação de uso](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.7.0/docs/api.md)

## Estado atual

- Fundação do projeto concluída e registrada na versão `v0.1.0`
- Primeira CLI de entrada e validação de arquivos disponível na versão `v0.2.0`
- Conversão de áudio e vídeo para WAV PCM de 16 bits, mono e 16 kHz disponível na versão `v0.3.0`, com proteção do destino e testes de integração com FFmpeg
- Fluxo completo de mídia para texto disponível na versão `v0.4.0`, com transcrição local via faster-whisper, seleção de idioma e modelo e saída em `.txt` UTF-8
- Arquitetura modular disponível na versão `v0.5.0`, com o caso de uso `TranscribeMedia` independente da CLI e contratos para extração, transcrição, escrita e progresso
- API HTTP disponível na versão `v0.7.0`, com FastAPI e Uvicorn, reutilizando o mesmo núcleo da CLI por uma composição compartilhada
- Upload em `POST /jobs`, consulta em `GET /jobs/{id}` e texto em `GET /jobs/{id}/transcript`, com validação de requisições, limite de tamanho e documentação interativa e OpenAPI versionada
- Processamento HTTP síncrono, com uma transcrição por vez por instância; jobs em memória e textos temporários, disponíveis somente enquanto o servidor estiver em execução
- Adaptadores para FFmpeg, faster-whisper e saída em texto, com testes que verificam a direção das dependências
- Execução em Docker disponível na versão `v0.6.0`, com build em três estágios, dependências Python fixadas, FFmpeg e tini; a imagem é construída a partir da tag, sem publicação em registry
- Container sem privilégios de root, cache de modelos em volume e suporte a UID/GID do host para a saída; os modelos são obtidos separadamente da imagem
- Validação do destino antes do processamento, escrita em arquivo parcial com substituição atômica do destino e remoção do áudio intermediário ao final da execução
- Testes, cobertura, linting, formatação e análise estática integrados ao fluxo de desenvolvimento
- Pipeline de integração contínua configurada no GitLab
- Validação do Dockerfile com hadolint e construção/teste da imagem na pipeline; na `v0.7.0`, o script da imagem reúne 12 verificações, incluindo execução HTTP e encerramento durante transcrição

A série publicada cobre a apresentação, a fundação do projeto, a primeira CLI, a integração com FFmpeg, a transcrição local, a separação do núcleo com execução em Docker e a API HTTP. O [sexto artigo](/posts/arquitetura-modular-container-docker-media-transcriber/) acompanha as tags [`v0.5.0`](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.5.0) e [`v0.6.0`](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.6.0). O [sétimo artigo, “Da CLI à API HTTP: duas interfaces para o mesmo núcleo”](/posts/cli-api-http-mesmo-nucleo-media-transcriber/), publicado em 23/12/2026, acompanha a `v0.7.0`.

A implementação da API já está publicada na [`v0.7.0`](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.7.0), com [pipeline aprovada](https://gitlab.com/dirleiflsilva/media-transcriber/-/pipelines/3192908777). A API não tem autenticação e escuta em `127.0.0.1` por padrão. Um reinício perde os jobs e não recupera transcrições interrompidas. A próxima etapa prevista é a persistência com PostgreSQL na `v0.8.0`, seguida de workers e processamento assíncrono na `v0.9.0`.

Na `v0.6.0`, o ambiente de execução está documentado e empacotado, mas novos builds podem incorporar atualizações da imagem base e dos pacotes Debian. A reprodução não garante imagens idênticas byte a byte.

## Primeira etapa

A versão `v0.1.0` estabeleceu a fundação do projeto:

- estrutura moderna de projeto Python
- gerenciamento de dependências
- testes automatizados
- linting, formatação e análise estática de tipos
- cobertura de testes
- automação de validações locais
- pipeline inicial no GitLab CI
- documentação do ambiente de desenvolvimento

## Evolução planejada

- persistência com PostgreSQL
- processamento assíncrono
- observabilidade
- primeira versão self-hosted
