---
title: "Da CLI à API HTTP: duas interfaces para o mesmo núcleo"
date: 2026-12-23
draft: false
toc: true
slug: "cli-api-http-mesmo-nucleo-media-transcriber"
description: "Como o Media Transcriber ganhou uma API HTTP com FastAPI, reutilizando o núcleo da CLI, com jobs em memória, validação de uploads e testes de integração."
tags:
  - python
  - fastapi
  - api
  - arquitetura
  - testes
topics:
  - Engenharia de Software
series:
  - Media Transcriber
series_order: 7
---

No [artigo anterior](/posts/arquitetura-modular-container-docker-media-transcriber/), o Media Transcriber separou o caso de uso da CLI e ganhou um ambiente de execução em Docker. A transcrição já podia ser chamada sem depender de argumentos de terminal. Faltava colocar essa separação à prova com outra interface.

A `v0.7.0` acrescenta uma API HTTP com FastAPI: enviar uma mídia, consultar o job criado e obter o texto. O fluxo de extração com FFmpeg, reconhecimento com faster-whisper e gravação continua no mesmo núcleo utilizado pela CLI.

Este capítulo acompanha a [tag v0.7.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/tags/v0.7.0), no commit `46fe9673cea3bcf5765c9bad3aad703889c15dfb`. A evolução completa está na [página do projeto](/projects/media-transcriber/).

Há duas decisões que definem o alcance desta versão: **o processamento é síncrono e os jobs ficam em memória**. O `POST` aguarda o fim da transcrição. Persistência e workers continuam nas etapas seguintes.

## A composição passa a atender duas interfaces

Na versão anterior, a CLI montava os adaptadores concretos. Com a chegada do HTTP, essa montagem passa para `composition.py`.

```text
CLI ────────────────────────────────→ TranscribeMedia
API HTTP → SubmitTranscriptionJob ──→ TranscribeMedia
         → GetTranscriptionJob ─────→ JobRepository
```

A CLI chama `TranscribeMedia` diretamente e apresenta os eventos de progresso no terminal. A API usa `SubmitTranscriptionJob`, que chama esse mesmo caso de uso e registra seu resultado. `GetTranscriptionJob` consulta o registro pelo identificador.

Os adaptadores de extração, reconhecimento e escrita continuam compartilhados. A composição acrescenta um `InMemoryJobRepository`, utilizado pelos dois casos de uso de jobs.

Essa organização deixa uma divisão concreta:

| Parte | Responsabilidade |
| --- | --- |
| `application/` | Transcrever, representar jobs, registrar resultados e definir contratos. |
| `adapters/` | Integrar FFmpeg, faster-whisper, arquivos de texto e armazenamento em memória. |
| `composition.py` | Instanciar os adaptadores e conectar os casos de uso. |
| `cli.py` | Interpretar argumentos e apresentar mensagens e códigos de saída. |
| `api/` | Receber uploads, validar requisições e representar resultados em HTTP. |

O núcleo continua sem importar FastAPI. CLI e API também não importam uma à outra. Os testes de arquitetura verificam essas regras analisando os imports, inclusive aqueles dentro de funções.

## Um job representa o resultado do processamento

`SubmitTranscriptionJob` recebe uma `JobSubmission`, com caminho da mídia, nome original, modelo e idioma. Ele cria o identificador, registra os horários em UTC, executa `TranscribeMedia` e guarda o resultado pelo contrato `JobRepository`.

Nesta versão, `JobStatus` tem apenas dois valores: `succeeded` e `failed`. O registro é acrescentado ao repositório depois da execução. Ainda não existem estados de fila ou processamento que o cliente possa acompanhar.

Uma entrada inválida é rejeitada sem criar job. Já uma mídia aceita que falha na extração ou na transcrição gera um job `failed`, com a causa em `error`.

Isso aparece no contrato HTTP: **`201 Created` informa que o job foi criado, inclusive quando a transcrição falhou**. O cliente precisa ler `status`, em vez de interpretar todo `201` como texto disponível.

## O contrato HTTP

A API oferece três operações:

| Operação | Resultado |
| --- | --- |
| `POST /jobs` | Recebe a mídia, aguarda o processamento e devolve o job com `201` e cabeçalho `Location`. |
| `GET /jobs/{id}` | Consulta o job com `200`; identificador desconhecido retorna `404`. |
| `GET /jobs/{id}/transcript` | Devolve o texto em UTF-8 com `200`; job com falha retorna `409`. |

O envio usa `multipart/form-data`, com `file` obrigatório e dois campos opcionais: `model`, cujo padrão é `small`, e `language`. Sem idioma, o motor tenta detectá-lo.

Arquivo ausente, extensão não suportada, idioma inválido ou formato de nome de modelo inválido retornam `422`. Um identificador que não seja UUID também retorna `422` nas consultas. Requisições acima do limite retornam `413`.

Uma distinção útil: um nome de modelo malformado pode ser rejeitado com `422`; um nome sintaticamente válido que não possa ser carregado gera um job `failed` durante o processamento.

Os erros HTTP usam um formato comum, com mensagem em português:

```json
{"detail": "Campo obrigatório ausente: file"}
```

## Executar a versão do artigo

Com Git, Python 3.11 ou superior e FFmpeg disponíveis, em um diretório novo:

```bash
git clone --branch v0.7.0 --depth 1 \
  https://gitlab.com/dirleiflsilva/media-transcriber.git \
  media-transcriber-v0.7.0
cd media-transcriber-v0.7.0
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
media-transcriber-api --max-upload-size 500M
```

O servidor escuta em `http://127.0.0.1:8000`. A API não tem autenticação; o endereço local é o padrão para seu uso nesta etapa. O limite padrão é 1 GiB, reduzido no exemplo para 500 MiB.

Em outro terminal, no diretório que contém `reuniao.mp4`:

```bash
curl -i \
  -F "file=@reuniao.mp4" \
  -F "language=pt" \
  -F "model=small" \
  http://127.0.0.1:8000/jobs
```

A chamada permanece aberta enquanto a mídia é processada. No primeiro uso, o modelo pode precisar ser baixado do Hugging Face; depois, o download fica no cache local. O modelo é carregado a cada job.

A resposta informa o identificador e o caminho do texto. O exemplo abaixo é ilustrativo; identificador, horários e idioma dependem da execução:

```json
{
  "id": "3f2a1b4c-5d6e-4f70-8a9b-0c1d2e3f4a5b",
  "status": "succeeded",
  "media_name": "reuniao.mp4",
  "model": "small",
  "requested_language": "pt",
  "language": "pt",
  "error": null,
  "transcript_url": "/jobs/3f2a1b4c-5d6e-4f70-8a9b-0c1d2e3f4a5b/transcript",
  "created_at": "2026-12-23T10:00:00Z",
  "finished_at": "2026-12-23T10:01:30Z"
}
```

Substitua o valor de `job_id` pelo identificador recebido:

```bash
job_id=3f2a1b4c-5d6e-4f70-8a9b-0c1d2e3f4a5b
curl "http://127.0.0.1:8000/jobs/$job_id"
curl --fail --output reuniao.txt \
  "http://127.0.0.1:8000/jobs/$job_id/transcript"
```

O texto usa `text/plain; charset=utf-8`, com um trecho de fala por linha, como o arquivo produzido pela CLI. Uma transcrição bem-sucedida sem fala reconhecida devolve texto vazio.

## O upload introduz responsabilidades próprias

Na CLI, a aplicação recebe um caminho do ambiente local. No HTTP, ela precisa administrar arquivos enviados por outro processo.

O servidor cria um diretório temporário de trabalho e um subdiretório por upload. O arquivo é salvo como `media` mais a extensão original; o nome fornecido pelo cliente fica nos metadados e não é utilizado como caminho de armazenamento.

Extensão, idioma e formato do nome do modelo são validados antes da cópia do upload para esse diretório, sem carregar o modelo. Essa validação acontece depois do parsing multipart: ela não significa que o corpo inteiro deixou de ser recebido pelo framework. A extensão também não comprova que o conteúdo é uma mídia válida; o processamento pode falhar depois.

Um middleware ASGI limita o **corpo completo da requisição**, incluindo o envelope multipart. Um `Content-Length` acima do limite permite rejeição antecipada. Sem esse tamanho declarado, a leitura é interrompida ao ultrapassar o limite.

Ao final do processamento, a mídia enviada é removida. Em caso de sucesso, o texto permanece em disco temporário e o job fica na memória até o encerramento do servidor. A finalização normal remove o diretório de trabalho; uma interrupção abrupta não oferece essa mesma garantia de limpeza.

## HTTP síncrono também precisa de controle de execução

As rotas síncronas do FastAPI podem executar em threads diferentes. A API usa um `threading.Lock` para permitir uma transcrição por vez, pois o reconhecimento pode utilizar toda a CPU disponível.

Outras submissões aguardam sua vez e mantêm a conexão aberta. O timeout do cliente precisa considerar tanto a espera quanto a duração do processamento. Esse lock pertence à instância da aplicação; ele não implementa coordenação entre processos ou servidores.

Também há um limite no encerramento: o servidor aguarda requisições em andamento por até cinco segundos. Uma transcrição longa pode ser abandonada, sem resposta ao cliente. Sem persistência, não há recuperação do job após reiniciar.

Essas escolhas permitem validar o contrato HTTP antes de introduzir fila, workers e recuperação.

## A mesma imagem pode iniciar a API

O entrypoint padrão da imagem continua sendo a CLI. Para iniciar o servidor, construa a tag e substitua esse entrypoint:

```bash
docker build -t media-transcriber:v0.7.0 .
docker run --rm --init \
  -p 127.0.0.1:8000:8000 \
  -v media-transcriber-models:/models \
  --entrypoint media-transcriber-api \
  media-transcriber:v0.7.0 --host 0.0.0.0
```

O comando de build deve ser executado no repositório clonado anteriormente. A imagem é construída localmente; esta versão não publica uma imagem em registry.

Dentro do container, `--host 0.0.0.0` permite receber conexões pela porta publicada. No host, o exemplo restringe essa porta a `127.0.0.1`. O volume preserva o cache de modelos; a mídia chega por upload e dispensa montar `/data`.

`--init` fornece o processo de inicialização ao substituir o entrypoint original, que continha tini. Isso participa do tratamento dos sinais e do encerramento do servidor.

## Documentação e testes acompanham a interface

Com a API iniciada, `/docs` oferece a documentação interativa e `/openapi.json` expõe o contrato. A versão também inclui [`docs/openapi.yaml`](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.7.0/docs/openapi.yaml), gerado pelo código, em OpenAPI 3.1.

Um teste compara o documento exportado com a aplicação. Outros verificam os campos de upload, os schemas de resposta, o cabeçalho `Location`, os exemplos de erro e os tipos de conteúdo. Isso torna a atualização do contrato parte do fluxo de desenvolvimento.

Os testes HTTP com dublês exercitam validação, limites, arquivos temporários e respostas sem executar inferência. A integração usa FFmpeg e o modelo `tiny` com mídias sintéticas.

Um cenário verifica diretamente a promessa desta etapa: o mesmo áudio passa pela CLI e pela API, e os bytes do texto HTTP são comparados com os do arquivo gerado no terminal. Outros cenários cobrem vídeo, silêncio, mídia sem áudio e submissões concorrentes.

A [pipeline pública da tag v0.7.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/pipelines/3192908777), executada em 13/12/2026, terminou com sucesso. Essa é uma evidência da versão publicada, distinta de uma nova execução dos testes pelo leitor.

Para executar as verificações da versão, com as dependências de desenvolvimento instaladas:

```bash
python -m pip install ".[dev]"
ruff check .
ruff format --check .
mypy
pytest -rs
python scripts/export-openapi.py --check
```

Os testes de integração precisam de FFmpeg com o filtro `flite` e acesso ao modelo `tiny`, previamente em cache ou disponível para download. Eles verificam o funcionamento dos cenários exercitados, sem medir a precisão do reconhecimento em gravações reais.

## O próximo passo é preservar os jobs

A `v0.7.0` entrega duas interfaces para o fluxo de transcrição e um contrato HTTP testável. A separação do núcleo passou a atender uma necessidade concreta: reutilizar a aplicação sem reproduzir sua lógica nas rotas.

Os limites continuam visíveis: jobs em memória, texto temporário, execução serial, ausência de autenticação, listagem, remoção e cancelamento. Mensagens do motor ainda podem incluir detalhes internos; a normalização do caminho da mídia não equivale a sanitizar toda mensagem de uma dependência.

A próxima etapa prevista é a persistência com PostgreSQL na `v0.8.0`. Processamento assíncrono, concorrência entre workers e recuperação ficam para a `v0.9.0`. O contrato `JobRepository` já cria um ponto para substituir o armazenamento, mas a durabilidade ainda precisa ser implementada e validada.

## Referências

- [Documentação da API na v0.7.0](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.7.0/docs/api.md).
- [Arquitetura e composição das interfaces](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.7.0/docs/architecture.md).
- [Execução da API em container](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.7.0/docs/container.md).
- [Testes de integração da API](https://gitlab.com/dirleiflsilva/media-transcriber/-/blob/v0.7.0/tests/api/test_api_integration.py).
