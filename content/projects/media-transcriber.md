---
title: "Media Transcriber"
date: 2026-07-20
lastmod: 2026-11-25
weight: 20
draft: false
description: "Aplicação Python com CLI, processamento de áudio com FFmpeg e transcrição local com faster-whisper, com arquitetura modular, contratos tipados, testes e CI."
summary: "Laboratório de Engenharia de Software com Python: CLI, FFmpeg e transcrição local com faster-whisper, com caso de uso independente da CLI e adaptadores testáveis."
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
stack:
  - Python
  - pytest
  - Ruff
  - GitLab CI/CD
  - FFmpeg
  - faster-whisper
highlights:
  - "Evolução incremental guiada por problemas reais"
  - "Conversão com FFmpeg e testes unitários e de integração"
  - "Transcrição local com seleção de idioma e modelo e saída em texto"
  - "Caso de uso independente da CLI, com contratos e adaptadores"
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

## Estado atual

- Fundação do projeto concluída e registrada na versão `v0.1.0`
- Primeira CLI de entrada e validação de arquivos disponível na versão `v0.2.0`
- Conversão de áudio e vídeo para WAV PCM de 16 bits, mono e 16 kHz disponível na versão `v0.3.0`, com proteção do destino e testes de integração com FFmpeg
- Fluxo completo de mídia para texto disponível na versão `v0.4.0`, com transcrição local via faster-whisper, seleção de idioma e modelo e saída em `.txt` UTF-8
- Arquitetura modular disponível na versão `v0.5.0`, com o caso de uso `TranscribeMedia` independente da CLI e contratos para extração, transcrição, escrita e progresso
- Adaptadores para FFmpeg, faster-whisper e saída em texto, com testes que verificam a direção das dependências
- Validação do destino antes do processamento, escrita em arquivo parcial com substituição atômica do destino e remoção do áudio intermediário ao final da execução
- Testes, cobertura, linting, formatação e análise estática integrados ao fluxo de desenvolvimento
- Pipeline de integração contínua configurada no GitLab

A série cobre a apresentação, a fundação do projeto, a primeira CLI, a integração com FFmpeg e a transcrição local. O [quinto artigo](/posts/speech-to-text-desacoplado-arquitetura-modular-media-transcriber/) acompanha a tag [`v0.4.0`](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.4.0). O repositório já avançou para a `v0.5.0`; a revisão da arquitetura será abordada no próximo artigo.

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

- containerização
- API HTTP
- persistência com PostgreSQL
- processamento assíncrono
- observabilidade
- primeira versão self-hosted
