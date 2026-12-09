---
title: "Da arquitetura modular à execução reproduzível com Docker"
date: 2026-12-09
draft: false
toc: true
slug: "arquitetura-modular-container-docker-media-transcriber"
description: "Como o Media Transcriber separa caso de uso, contratos e adaptadores e empacota a CLI com FFmpeg em Docker, com cache de modelos e testes de execução."
tags:
  - python
  - arquitetura
  - docker
  - testes
  - engenharia-de-software
topics:
  - Engenharia de Software
series:
  - Media Transcriber
series_order: 6
---

No [artigo anterior](/posts/speech-to-text-desacoplado-arquitetura-modular-media-transcriber/), o Media Transcriber completou o caminho do arquivo de mídia ao texto com FFmpeg e faster-whisper. O fluxo funcionava, mas a CLI ainda coordenava extração, carregamento do modelo, transcrição e escrita. Além disso, executar a aplicação em outra máquina exigia preparar Python, bibliotecas e FFmpeg.

As duas versões deste capítulo tratam dessas fronteiras: a `v0.5.0` extrai o núcleo da aplicação; a `v0.6.0` empacota sua execução em Docker. A primeira permite reutilizar o fluxo por outra interface. A segunda oferece um ambiente documentado para executar a mesma CLI.

A evolução e os artigos da série estão reunidos na [página do projeto Media Transcriber](/projects/media-transcriber/).

O recorte acompanha as tags [v0.5.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.5.0) e [v0.6.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.6.0). Os exemplos de execução usam a `v0.6.0`, no commit `00875cfb69360c7e2e4127d38b00d7a4ec71b50f`. A API HTTP permanece como próxima etapa do projeto.

## A CLI deixa de coordenar o processamento

Na `v0.4.0`, separar funções em módulos já ajudava a testar as integrações. Ainda assim, outra interface precisaria aproveitar uma coordenação que também conhecia o terminal.

A `v0.5.0` organiza o código em três partes:

```text
cli.py        → argumentos, composição, mensagens e códigos de saída
application/  → caso de uso, contratos, modelos e erros
adapters/     → FFmpeg, faster-whisper e escrita de arquivos
```

O núcleo define as operações necessárias para transcrever. Os adaptadores implementam essas operações com as tecnologias escolhidas. A CLI monta as dependências e chama o caso de uso.

Essa direção é verificada por testes de arquitetura. O pacote `application` pode importar seus próprios módulos e a biblioteca padrão, com restrições explícitas a `subprocess` e `shutil`. Ele não importa adaptadores, CLI ou bibliotecas externas. Os adaptadores também não importam a CLI nem o caso de uso.

A verificação analisa imports com `ast`, inclusive dentro de funções. Isso transforma uma decisão de organização em uma regra que a suíte consegue fiscalizar. O teste protege essa fronteira de imports; outros tipos de acoplamento ainda dependem da revisão do código.

## Contratos orientados pelo fluxo

Os contratos usam `typing.Protocol`. Uma implementação precisa oferecer os métodos esperados; não precisa herdar de uma classe do projeto.

Este é o contrato de extração, em `application/ports.py`:

```python
class AudioExtractor(Protocol):
    """Converts media files to the intermediate audio used for transcription.

    extract writes the audio to the destination and returns its path, raising
    AudioExtractionError when the conversion fails.
    """

    def extract(self, media_path: Path, destination: Path) -> Path: ...
```

O núcleo pede um áudio intermediário no destino indicado. Argumentos do processo FFmpeg e tratamento de suas falhas ficam em `FFmpegAudioExtractor`.

Os demais contratos seguem a mesma ideia:

| Contrato | Responsabilidade |
| --- | --- |
| `SpeechToTextEngine` | Normalizar o idioma e carregar o modelo escolhido. |
| `SpeechToTextModel` | Transcrever o áudio e devolver os dados reconhecidos. |
| `TranscriptWriter` | Validar o destino e gravar a transcrição. |
| `ProgressListener` | Receber eventos de progresso. |

Separar o motor do modelo carregado preserva uma decisão útil: validar o idioma antes de carregar uma dependência cara. Os contratos usam tipos da aplicação, como `Transcription` e `ProgressEvent`, sem expor os segmentos internos do faster-whisper.

O mypy verifica a compatibilidade das implementações nos pontos de composição. Os testes usam dublês que implementam esses mesmos contratos e registram a sequência das chamadas.

## Um caso de uso para o fluxo inteiro

`TranscribeMedia.execute()` recebe uma `TranscriptionRequest` e devolve uma `TranscriptionResult`. Sua sequência é:

1. Validar a mídia, normalizar o idioma e resolver o destino do texto.
2. Criar o diretório temporário e extrair o áudio.
3. Carregar o modelo e transcrever.
4. Remover o áudio temporário, inclusive quando o processamento falha.
5. Informar o resultado do reconhecimento e gravar o texto.

Validar o destino antes da extração evita descobrir um caminho inválido somente depois da inferência. O diretório temporário pertence ao caso de uso porque seu ciclo de vida acompanha o processamento completo.

O progresso também atravessa uma fronteira: o núcleo emite eventos, e a CLI decide como convertê-los em mensagens. Sem listener, os eventos são descartados. Uma futura interface poderá apresentar esse progresso de outra maneira.

A composição concreta fica em `cli.create_use_case()`:

```python
TranscribeMedia(
    audio_extractor=FFmpegAudioExtractor(),
    speech_to_text=FasterWhisperEngine(),
    transcript_writer=TextFileWriter(),
    progress=report_progress,
)
```

É uma composição manual, suficiente para o tamanho atual do projeto. A CLI continua responsável pelos argumentos e pela tradução das categorias de erro em códigos de saída: entrada inválida retorna `2`, extração retorna `1` e transcrição ou escrita retorna `3`.

## Empacotar a mesma aplicação

Com o núcleo separado, a `v0.6.0` acrescenta um ambiente de execução. O container chama a mesma CLI e utiliza os mesmos adaptadores.

O [Dockerfile da versão](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.6.0/Dockerfile) tem três estágios:

| Estágio | Resultado |
| --- | --- |
| `dependencies` | Ambiente virtual com as dependências de execução fixadas em `requirements/container.txt`. |
| `wheel` | Pacote da aplicação construído a partir de `src/`. |
| `runtime` | Python, FFmpeg, tini, dependências e aplicação instalada. |

Separar as dependências do código permite reaproveitar camadas quando apenas a aplicação muda. O wheel é montado durante a instalação e não permanece na imagem final. O contexto de build também é limitado por `.dockerignore`.

A base é `python:3.11-slim-trixie`. As versões Python de execução estão fixadas no arquivo de requisitos, e o build executa `pip check` para conferir sua compatibilidade com o pacote.

Há um limite nessa reprodução: a imagem base usa uma tag mutável, sem digest, e os pacotes do Debian não têm versões exatas fixadas. Novos builds podem incorporar atualizações. Portanto, o projeto documenta e controla o ambiente, mas não garante uma imagem idêntica byte a byte a cada reconstrução.

A imagem construída na validação de 06/12/2026 ocupou aproximadamente **1,00 GB**, sem os modelos. FFmpeg e as bibliotecas nativas de inferência representam boa parte desse tamanho. O build em estágios reduz resíduos e melhora o reaproveitamento das camadas, mas não elimina o custo dessas dependências.

## Construir e executar a versão do artigo

Em um diretório de trabalho novo, com Git e Docker disponíveis:

```bash
git clone --branch v0.6.0 --depth 1 \
  https://gitlab.com/dirleiflsilva/media-transcriber.git \
  media-transcriber-v0.6.0
cd media-transcriber-v0.6.0
docker build -t media-transcriber:v0.6.0 .
docker run --rm media-transcriber:v0.6.0 --version
```

O último comando deve retornar `media-transcriber 0.6.0`. O clone posiciona o build na tag usada neste capítulo. A versão não publica uma imagem em registry; ela é construída a partir do repositório.

Para transcrever, execute o comando abaixo no diretório que contém `entrevista.mp4`. O exemplo usa um shell Linux e monta esse diretório em `/data`:

```bash
docker run --rm \
  --user "$(id -u):$(id -g)" \
  --volume "$PWD:/data" \
  --volume media-transcriber-models:/models \
  media-transcriber:v0.6.0 entrevista.mp4 --language pt --model small
```

A saída será `entrevista.txt` no diretório montado. O container informa o caminho interno, `/data/entrevista.txt`. As opções `--output` e `--overwrite` continuam disponíveis, e o diretório de saída precisa existir e permitir escrita.

O bind mount disponibiliza a mídia e recebe o texto. O volume nomeado preserva o cache de modelos entre execuções. `--user` usa o UID e o GID do usuário do host para evitar arquivos de saída pertencentes a outro usuário. Sem essa opção, a imagem utiliza `1000:1000`, também sem privilégios de root.

## Cache, permissões e encerramento

`HF_HOME=/models` direciona os downloads para o volume. O modelo continua sendo escolhido em tempo de execução e não faz parte da imagem. O primeiro uso pode exigir internet; a execução offline depende de o modelo já estar disponível no cache ou em um diretório local acessível.

O diretório `/models` permite escrita por diferentes UIDs, mas isso não muda automaticamente a propriedade dos arquivos já baixados. A documentação recomenda usar o mesmo usuário com o mesmo volume para evitar conflitos de atualização do cache.

A `v0.6.0` também ajusta a criação do arquivo parcial de saída para respeitar o `umask`. A gravação continua usando um arquivo temporário ao lado do destino e substituição ao final. Com `umask 022`, por exemplo, um novo arquivo pode receber permissão `0644`, em vez do `0600` imposto anteriormente.

O ponto de entrada usa `tini -- media-transcriber`. O tini ocupa o PID 1, encaminha sinais e recolhe processos filhos. Esse detalhe importa porque a aplicação executa FFmpeg como subprocesso e precisa encerrar o processamento quando recebe um pedido de parada.

## Validar arquitetura e execução

Na validação de 06/12/2026 da tag `v0.6.0`, passaram **161 testes**, incluindo **15 de integração**, sem testes ignorados. A cobertura medida foi de **100% de linhas e branches**. Ruff, conferência de formatação e mypy também passaram. A suíte local utilizou Python 3.12.3 e os modelos já em cache; a imagem utiliza Python 3.11.

Esses números descrevem os cenários exercitados. Eles não medem a precisão da transcrição em diferentes idiomas, ruídos ou vozes.

A [pipeline pública da tag](https://gitlab.com/dirleiflsilva/media-transcriber/-/pipelines/3161641572) concluiu com sucesso os seis jobs: lint, formatação, tipos, testes, hadolint e construção/teste da imagem. Na mesma validação local de 06/12, o Dockerfile passou pelo hadolint, a imagem foi construída a partir do snapshot da tag e as oito verificações do script de container passaram.

O projeto oferece um teste reproduzível da imagem:

```bash
scripts/test-container.sh media-transcriber:v0.6.0
```

Ele verifica versão, ajuda, usuário sem privilégios, FFmpeg, códigos de erro para entrada inexistente e vídeo sem áudio, transcrição de fala sintética com o modelo `tiny` e propriedade do arquivo gerado por um UID diferente do padrão. O script usa volumes temporários e pode baixar o modelo quando não há cache disponível.

## O próximo limite: HTTP

As duas versões permitem executar o fluxo por um caso de uso independente e distribuir seu ambiente de terminal em um container. Isso prepara a próxima etapa: uma API HTTP que reutilize `TranscribeMedia`.

A `v0.7.0` está prevista para introduzir a API, com suas próprias decisões de entrada, validação, resposta e testes de integração. Persistência, workers e recuperação de jobs continuam nas etapas posteriores do roadmap.

## Referências

- [Arquitetura na v0.5.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.5.0/docs/architecture.md).
- [Contratos e caso de uso na v0.6.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/tree/v0.6.0/src/media_transcriber/application).
- [Construção, decisões e limites do container](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.6.0/docs/container.md).
- [Script de validação da imagem](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.6.0/scripts/test-container.sh).
