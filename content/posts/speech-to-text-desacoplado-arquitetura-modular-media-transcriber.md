---
title: "Speech-to-Text desacoplado e arquitetura modular — Media Transcriber"
date: 2026-11-25
draft: false
toc: true
slug: "speech-to-text-desacoplado-arquitetura-modular-media-transcriber"
description: "Como o Media Transcriber integra faster-whisper com contratos tipados, testes sem inferência e módulos separados — e onde o desacoplamento ainda precisa evoluir."
tags:
  - python
  - speech-to-text
  - faster-whisper
  - arquitetura
  - testes
  - engenharia-de-software
topics:
  - Engenharia de Software
series:
  - Media Transcriber
series_order: 5
---

No [artigo anterior](/posts/integrando-ffmpeg-forma-testavel-media-transcriber/), o Media Transcriber passou a converter áudio e vídeo para um WAV padronizado com FFmpeg. A aplicação já preparava a entrada, mas ainda não entregava o resultado que motivou o projeto: texto.

A `v0.4.0` completa esse primeiro fluxo:

```text
arquivo de mídia → áudio temporário → transcrição → arquivo de texto
```

Integrar um motor de Speech-to-Text acrescenta mais do que uma chamada de biblioteca. É preciso decidir quando carregar o modelo, como consumir o resultado, onde tratar falhas e como testar a aplicação sem executar inferência em cada cenário.

Este artigo acompanha a [tag `v0.4.0`](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.4.0), correspondente ao commit `cebffad3170770e71114186f056fc4301d629bb6`. O recorte é a primeira integração de transcrição e a organização em módulos que a sustenta. A revisão da arquitetura da `v0.5.0` fica para o próximo artigo.

## O que muda para quem usa a CLI

Na versão anterior, a saída principal era um arquivo `.wav`. Agora, o comando gera um `.txt` ao lado da mídia original:

```bash
media-transcriber entrevista.mp4 --language pt
```

O resultado fica em `entrevista.txt`. Também é possível escolher o modelo e o destino:

```bash
mkdir -p transcricoes
media-transcriber entrevista.mp4 --language pt --model small \
  --output transcricoes/entrevista.txt
```

O diretório de saída precisa existir. Para substituir um arquivo de texto anterior, é necessário acrescentar `--overwrite`.

Essa mudança exige atenção de quem usava a `v0.3.0`: `--output` e `--overwrite` passam a controlar o **texto final**. O WAV é criado em um diretório temporário e removido quando a etapa de transcrição termina, com sucesso ou falha.

Sem `--language`, a aplicação solicita detecção automática. Quando informado, o código é normalizado e validado antes do processamento. `pt` é aceito; `pt-BR` não pertence à lista de códigos usada nesta versão.

## A escolha do primeiro motor

A implementação usa [faster-whisper](https://github.com/SYSTRAN/faster-whisper), que executa modelos Whisper com CTranslate2. A configuração do projeto usa CPU, quantização `int8` e modelo `small` por padrão.

A inferência ocorre localmente. O primeiro uso de um modelo identificado por nome pode exigir download pelo Hugging Face; nas execuções seguintes, os arquivos são reaproveitados do cache. Também é possível informar um diretório local com um modelo compatível.

Isso cria duas dependências de ambiente distintas: FFmpeg para preparar a mídia e os arquivos do modelo para executar a transcrição. Instalar o pacote Python não elimina essa preparação.

O projeto habilita `vad_filter=True` para filtrar trechos sem fala. O filtro ajuda a reduzir transcrições espúrias em silêncio, mas não garante a correção do texto reconhecido. Áudio ruidoso, falas sobrepostas e vocabulário específico continuam exigindo avaliação do resultado.

## Separar responsabilidades em módulos

A estrutura permanece pequena:

```text
src/media_transcriber/
├── cli.py             # argumentos, coordenação, progresso e códigos de saída
├── media.py           # validação inicial do arquivo
├── audio.py           # integração com FFmpeg
├── transcription.py   # modelo, transcrição e formatação do texto
└── output.py          # validação do destino e escrita por arquivo parcial
```

`output.py` concentra uma necessidade compartilhada: proteger a saída. A conversão de áudio e a gravação de texto passam a reutilizar a validação de caminhos e o mecanismo de arquivo parcial.

O módulo de transcrição reúne funções com tarefas distintas: `load_model()` carrega a dependência, `transcribe_audio()` consome o reconhecimento e `write_transcription()` salva o texto. Essa separação permite testar processamento e escrita de forma independente.

A CLI ainda coordena o fluxo. Sua função `transcribe_media()` cria o diretório temporário, chama FFmpeg, carrega o modelo e solicita a transcrição. Ela também imprime progresso em `stderr`.

Portanto, já existem limites úteis entre os módulos, mas a coordenação ainda está ligada à interface de terminal. Extrair um caso de uso reutilizável por uma futura API é uma evolução posterior a este recorte.

## Receber o modelo como dependência

O ponto de separação mais importante está na assinatura de `transcribe_audio()`:

```python
def transcribe_audio(
    audio_path: Path, model: SpeechToTextModel, language: str | None = None
) -> Transcription:
```

A função recebe um modelo pronto. Ela não decide qual modelo baixar nem instancia `WhisperModel` internamente. Quem coordena a execução faz essa escolha.

O contrato usa `Protocol`, com os imports e tipos abaixo definidos em `transcription.py`:

```python
from collections.abc import Iterable
from typing import Protocol


class TranscribedSegment(Protocol):
    text: str


class TranscriptionDetails(Protocol):
    language: str


class SpeechToTextModel(Protocol):
    def transcribe(
        self, audio: str, language: str | None = None, vad_filter: bool = False
    ) -> tuple[Iterable[TranscribedSegment], TranscriptionDetails]: ...
```

O [protocolo do Python](https://docs.python.org/3/library/typing.html#typing.Protocol) permite descrever uma estrutura esperada para a verificação estática. Um dublê pode atender ao contrato sem herdar de uma classe do faster-whisper. Isso não adiciona validação automática dos objetos em tempo de execução.

O benefício imediato é testar a função passando um objeto simples com `transcribe()`. Nenhum contêiner de injeção de dependências é necessário: a dependência entra como argumento.

Há um limite importante. A assinatura ainda acompanha a API do motor, inclusive `vad_filter` e a dupla de segmentos e metadados. Outro provedor pode exigir um adaptador. O protocolo melhora a testabilidade, mas ainda não representa uma abstração independente de qualquer tecnologia de transcrição.

## Importar o módulo sem carregar o motor

O import de faster-whisper fica dentro de `load_model()`:

```python
def load_model(model_name: str = DEFAULT_MODEL) -> SpeechToTextModel:
    from faster_whisper import WhisperModel, available_models
```

O trecho mostra apenas o início da função. A implementação completa instancia o modelo e traduz falhas de carregamento para `TranscriptionError`.

Essa decisão evita carregar o motor ao importar a CLI. Consultar `--help` não precisa inicializar a inferência nem baixar um modelo.

O projeto testa esse comportamento em um subprocesso: importa a CLI e verifica que `faster_whisper` não entrou em `sys.modules`. O import adiado reduz o trabalho inicial, mas a biblioteca continua sendo uma dependência obrigatória declarada no pacote.

## O reconhecimento só termina depois de consumir os segmentos

Uma particularidade da integração é que os segmentos são produzidos sob demanda. A [documentação do faster-whisper](https://github.com/SYSTRAN/faster-whisper#usage) explica que o processamento avança durante a iteração.

Por isso, proteger somente a chamada inicial deixaria parte das falhas fora do tratamento. O trecho central de `transcribe_audio()` inclui a materialização dos segmentos no mesmo `try`:

```python
try:
    segments, details = model.transcribe(
        str(audio_path), language=language, vad_filter=VOICE_ACTIVITY_FILTER
    )
    texts = tuple(text for segment in segments if (text := segment.text.strip()))
except Exception as error:
    raise TranscriptionError(
        f"O motor de transcrição falhou ao processar o áudio: {error}"
    ) from error
```

O `except Exception` está restrito à fronteira de execução do motor, que reúne decodificação, detecção de voz e inferência. A causa original é preservada com `from error`.

Os testes simulam duas situações: falha imediata em `transcribe()` e falha depois de produzir um primeiro segmento. Ambas devem resultar em `TranscriptionError`, sem entregar uma transcrição parcial como sucesso.

O retorno usa um tipo próprio da aplicação:

```python
@dataclass(frozen=True)
class Transcription:
    language: str
    segments: tuple[str, ...]
```

A escrita recebe strings e idioma, sem precisar conhecer os objetos de segmento do faster-whisper. Os textos são aparados e segmentos vazios são descartados.

O custo dessa escolha é materializar todo o texto em memória. Este incremento não implementa streaming, timestamps, identificação de locutores ou legendas.

## Gerenciar o ciclo de vida dos arquivos

O áudio intermediário usa `TemporaryDirectory`. Ele precisa existir enquanto os segmentos são consumidos, pois a inferência pode acessar o WAV durante a iteração. Como `transcribe_audio()` materializa o resultado antes de retornar, o diretório pode ser removido ao sair desse bloco.

Já a saída final precisa sobreviver ao processo. O destino é validado antes da extração e do carregamento do modelo, evitando gastar processamento quando o caminho já pode ser recusado.

A gravação usa `output.partial_output()`: cria um arquivo parcial no diretório de destino, escreve o texto em UTF-8 e só então substitui o destino com `Path.replace()`. Se a escrita falha, o parcial é removido e uma saída anterior é preservada.

Esse mecanismo evita publicar um arquivo pela metade durante a escrita. Ele não implementa controle de concorrência entre processos: a checagem de existência e a substituição são operações separadas. A opção `--overwrite` não deve ser interpretada como uma trava contra escritores concorrentes.

O texto final contém um segmento por linha. Quando não há fala reconhecida, a CLI informa um aviso e gera um arquivo vazio, com código de sucesso.

## Um contrato observável para sucesso e falha

Mensagens de progresso, avisos e erros vão para `stderr`. A confirmação com o caminho do arquivo gerado vai para `stdout`.

Os códigos de saída distinguem as etapas:

| Código | Significado na v0.4.0 |
|---|---|
| `0` | Texto gerado, inclusive quando não há fala reconhecida |
| `1` | Falha na extração de áudio |
| `2` | Argumento, entrada ou destino inválido |
| `3` | Falha ao carregar o modelo, transcrever ou gravar o texto |

Falhas de destino passam a usar `2`; na versão anterior, usavam `1`. Essa alteração também faz parte do contrato da CLI e precisa ser considerada por scripts que chamam a aplicação.

## Testar decisões sem executar inferência em cada cenário

Os testes unitários usam modelos falsos que devolvem segmentos previsíveis. Um dos cenários passa textos com espaços e um segmento vazio e verifica o retorno:

```python
def test_transcribe_audio_returns_stripped_segments() -> None:
    model = FakeModel([" Olá, mundo. ", "  ", "Segunda frase."], language="pt")

    result = transcription.transcribe_audio(Path("/tmp/audio.wav"), model)

    assert result == transcription.Transcription(
        language="pt", segments=("Olá, mundo.", "Segunda frase.")
    )
    assert model.calls == [("/tmp/audio.wav", None)]
    assert model.vad_filters == [True]
```

O trecho vem de `tests/test_transcription.py`, onde `FakeModel` também é definido. O caminho não precisa apontar para áudio real porque o dublê não abre o arquivo. Esse teste verifica transformação do resultado e parâmetros encaminhados; a capacidade de reconhecer fala pertence aos testes de integração.

Outros cenários cobrem idioma inválido, erro de download, falha durante a iteração, preservação de uma saída anterior e limpeza dos temporários.

Os testes de integração usam FFmpeg e faster-whisper reais. O filtro `flite` sintetiza uma frase em inglês e o modelo `tiny` reconhece a fala. A comparação normaliza maiúsculas e pontuação e confere as palavras esperadas. Há também testes de silêncio, detecção de idioma e vídeo até o `.txt` final.

Esse conjunto valida uma integração pequena e controlada. Ele não mede precisão em português, qualidade em gravações longas ou desempenho em hardware diferente.

## Reproduzir a versão usada no artigo

Com Python 3.11 ou superior e FFmpeg no `PATH`, a preparação pode ser feita em um ambiente isolado:

```bash
git clone https://gitlab.com/dirleiflsilva/media-transcriber.git
cd media-transcriber
git checkout v0.4.0
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"

ruff check .
ruff format --check .
mypy
pytest -m "not integration" -rs
pytest -m integration -rs
```

Os testes de transcrição real precisam do filtro `flite` e dos arquivos do modelo `tiny`. Sem FFmpeg ou sem o filtro, os cenários correspondentes são ignorados; o resumo de `pytest -rs` precisa ser conferido. O primeiro uso do modelo pode acessar a rede.

Na preparação inicial deste artigo, em 21/11/2026, a tag foi extraída em um diretório temporário e verificada com Python 3.12.3 e as ferramentas já instaladas no ambiente do projeto. Isso verifica o código versionado com um ambiente existente; não reproduz uma instalação limpa.

Os 98 testes unitários passaram, assim como Ruff, formatação e mypy. A cobertura da execução unitária foi de 100%, incluindo as ramificações medidas pela configuração do projeto.

Os 15 testes de integração também passaram, sem cenários ignorados, com FFmpeg 6.1.1 e o modelo `tiny` já disponível no cache. Essa execução usou `HF_HUB_OFFLINE=1`, verificando o fluxo sem acesso à rede. O download inicial do modelo não foi exercitado nessa reprodução.

Essa cobertura mostra que os caminhos instrumentados foram exercitados. A validação do motor real e a avaliação da qualidade do reconhecimento continuam sendo verificações complementares.

## Até onde vai o desacoplamento deste incremento

A `v0.4.0` entrega transcrição funcional com limites que já ajudam a evoluir o projeto: modelo recebido como argumento, resultado próprio da aplicação, import adiado do motor e escrita compartilhada entre os módulos.

Ainda há decisões a revisar neste recorte. A coordenação está em `cli.py`, o protocolo conserva detalhes do Whisper e `transcription.py` reúne integração, formatação e escrita. Uma futura API precisará reutilizar o fluxo sem depender de mensagens de terminal.

A próxima etapa da série acompanha a revisão da arquitetura na `v0.5.0`. O fluxo concreto e os testes da `v0.4.0` dão a base para discutir essa evolução no próximo artigo.

## Referências

- [Media Transcriber — tag v0.4.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.4.0)
- [Transcrição e contratos tipados](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.4.0/src/media_transcriber/transcription.py)
- [Coordenação na CLI](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.4.0/src/media_transcriber/cli.py)
- [Proteção dos arquivos de saída](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.4.0/src/media_transcriber/output.py)
- [Testes unitários de transcrição](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.4.0/tests/test_transcription.py)
- [Testes de integração de transcrição](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.4.0/tests/test_transcription_integration.py)
- [Roadmap do projeto](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.4.0/ROADMAP.md)
- [Documentação do faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [Documentação de Protocol](https://docs.python.org/3/library/typing.html#typing.Protocol)
