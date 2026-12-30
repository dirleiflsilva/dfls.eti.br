---
title: "Descoberta de endpoints TL++ com annotations e reflection"
date: 2026-12-30
draft: false
toc: true
slug: "descoberta-endpoints-tlpp-annotations-reflection"
description: "Como o adaptador TL++ lê annotations por reflection, converte paths e monta operações OpenAPI com metadados explícitos e diagnósticos de pendências."
tags:
  - protheus
  - tlpp
  - openapi
  - rest
  - reflection
topics:
  - Protheus e AdvPL
  - Engenharia de Software
series:
  - Protheus OpenAPI
series_order: 9
---

No [artigo anterior](/posts/contratos-completos-parametros-schemas-respostas-seguranca/), o contrato ganhou parâmetros, schemas, bodies e respostas mais expressivas. A montagem manual, porém, continuava repetindo informações que já estavam nas annotations dos endpoints.

Essa repetição já havia causado um erro no laboratório: o GET recebia `name` no path, mas sua documentação fora registrada sob `/api/v1/hello`, sem `{name}`. A operação funcionava; o documento descrevia o caminho errado.

O adaptador TL++ parte dessa falha concreta. Ele lê a annotation da função compilada, transforma o endpoint em um template OpenAPI e alimenta o mesmo núcleo apresentado nas partes anteriores.

Este artigo cobre a Fase 3 do roadmap: descoberta e montagem das operações TL++, incluindo os diagnósticos acrescentados na Fase 5.1. A execução e distribuição do gerador, incluindo a avaliação de um endpoint REST para publicar seu resultado, pertencem à Fase 6.

Os fontes consultados estão fixados no [commit `93a2010` do Protheus OpenAPI](https://github.com/dirleiflsilva/protheus-openapi/tree/93a2010819ff209804bb1bd1326ac8588189180e). As evidências de runtime vêm dos diários do laboratório; as conferências de 27/12 e 30/12/2026 não executaram um AppServer.

O código e os diários estão no [repositório do laboratório](https://github.com/dirleiflsilva/protheus-openapi). A [página do projeto](/projects/protheus-openapi/) reúne o estado atual e as partes publicadas.

## A descoberta começa no RPO

O primeiro passo foi confirmar qual API de reflection realmente funcionava no ambiente. O [spike de 25/09/2026](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/docs/experiments/openapi-tlpp-adapter.md) registra o teste de enumeração:

```tlpp
Reflection.getFunctionsByAnnotation("Get")
```

Cada resultado era um array com duas posições: nome do fonte e nome interno da função. Para o GET de demonstração, o par observado foi:

```text
CUSTOM.OPENAPI.HELLO.GET.TLPP
U_HELOGET
```

Esses valores alimentam a leitura da annotation, com três argumentos:

```tlpp
Reflection.getFunctionAnnotation("CUSTOM.OPENAPI.HELLO.GET.TLPP", "U_HELOGET", "Get")
```

O retorno expõe `endpoint`, `title`, `description`, `responses`, `params` e `requestBody`, entre outros atributos. Os três últimos são textos; a interpretação do JSON contido neles pertence ao adaptador.

A enumeração alcança o RPO inteiro. No spike, a quantidade de funções com `@Get` cresceu conforme novos fontes de investigação eram compilados. Por isso, o adaptador recebe uma lista explícita de fontes-alvo e filtra os pares encontrados antes de ler seus metadados.

Esse filtro delimita o contrato a gerar. Ele não restringe a enumeração inicial nem encontra arquivos que ainda não foram compilados no RPO consultado.

## Quatro classes ligam a annotation ao modelo

O fluxo principal está dividido em quatro responsabilidades no namespace `custom.openapi.adapter.tlpp`:

| Classe | Responsabilidade |
|---|---|
| `OApiAdpDsc` | Enumerar funções e obter suas annotations |
| `OApiAdpPath` | Converter paths e criar parâmetros de path |
| `OApiAdpMeta` | Interpretar parâmetros adicionais, body e respostas |
| `OApiAdpBuild` | Montar operações, agrupar paths e alimentar `OApiDoc` |

```mermaid
flowchart LR
    A[Funções anotadas no RPO] --> D[Descoberta e filtro por fonte]
    D --> C[Conversão de paths e metadados]
    C --> M[Modelo OApiDoc]
    S[Schemas registrados pelo chamador] --> M
    M --> V[Validação e serialização JSON]
```

O núcleo continua sem precisar conhecer reflection. Ele recebe instâncias das classes `OApi*`, aplica suas regras e produz JSON por `OApiJson`.

## O path deixa de ser redigitado

Para a rota do GET, a transformação é:

```text
Annotation: /api/v1/hello/:name
OpenAPI:    /api/v1/hello/{name}
Parâmetro:  name, in=path, required=true, schema=string
```

`OApiAdpPath` usa o próprio `endpoint` descoberto para produzir o template e o parâmetro. Isso remove a duplicação manual que originou o bug anterior. O tipo `string` é a convenção deste incremento; não foi inferido do código que trata a requisição.

O montador também agrupa operações pelo template antes de chamar `oDoc:addPath()`. Assim, duas operações de verbos diferentes podem compartilhar um objeto de path. Conflitos continuam sujeitos às regras do núcleo: o teste histórico registra que uma segunda montagem dos mesmos alvos no mesmo documento foi rejeitada por path duplicado.

## Metadados explícitos completam o que a rota não informa

O segmento `:name` revela um parâmetro de path. Ele não descreve a query `language`, o JSON aceito pelo POST ou o corpo das respostas.

O projeto definiu uma convenção para preencher os atributos textuais da annotation. Este é o formato de `params` para uma query opcional:

```json
{
  "items": [
    {
      "name": "language",
      "in": "query",
      "required": false,
      "type": "string",
      "description": "Idioma da saudação."
    }
  ]
}
```

Para o body, a annotation referencia um componente previamente registrado:

```json
{
  "required": true,
  "description": "Dados para gerar a saudação.",
  "ref": "HelloRequest"
}
```

São convenções do adaptador experimental, não uma afirmação de que qualquer consumidor do REST-DOC interprete esses textos da mesma forma. `params` e `responses` usam um objeto com a chave `items`; `requestBody` usa um objeto direto.

Os schemas continuam sendo responsabilidade de quem cria o documento. O adaptador não descobre `HelloRequest`, `HelloResponse` e `ErrorResponse` a partir do payload nem de uma classe DTO. Ele usa as referências declaradas, e a validação do núcleo procura componentes ausentes.

## Pendências precisam chegar a quem publica

O diário de setembro descreve uma versão que ignorava determinados metadados inválidos. O incremento de dezembro mudou esse comportamento para `requestBody` e `responses`: erros de JSON e de estrutura passam a gerar pendências com fonte, função, verbo e atributo. A evolução está registrada no [diário de bodies e respostas](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/docs/experiments/openapi-bodies-responses.md).

`OApiAdpBuild:getPending()` disponibiliza essas pendências após a montagem. Elas precisam ser conferidas separadamente de `oDoc:validate()`: um body descartado por metadados inválidos pode deixar uma operação estruturalmente aceitável, mas incompleta para o consumidor.

Esse avanço não cobre todos os atributos de maneira uniforme. No código consultado, `toQueryParams()` ainda devolve uma coleção vazia para JSON inválido sem o mesmo diagnóstico. Também não há validação de exemplos contra schemas. Revisar as annotations continua necessário.

## Da montagem à distribuição

O adaptador recebe um `OApiDoc` com informações e schemas já registrados e acrescenta as operações descobertas. O resultado pode seguir para validação e serialização pelo núcleo. Isso fecha o recorte da descoberta sem exigir um novo mecanismo de execução.

No snapshot consultado, o exemplo `GET /api/v1/openapi/core` ainda monta seus paths e operações manualmente. Os testes PROBAT são a evidência da montagem pelo adaptador. A ligação desse montador a uma interface de execução e a avaliação da publicação do documento por REST ficam para a Fase 6 — Distribuição e experiência de uso.

As fases 5.2, 5.3 e 5.4 também permanecem pendentes: segurança documental; headers de resposta, paginação e extensões `x-totvs`; e investigação de schemas com apoio do SX3. Nenhum desses recursos é necessário para explicar a descoberta já demonstrada nesta etapa.

## O que foi conferido para esta publicação

Os contratos estáticos podem ser executados sem AppServer, na raiz do repositório:

```bash
python3 tests/openapi-tlpp-adapter/validate-sources.py
python3 tests/openapi-core/validate-sources.py
python3 tests/openapi-bodies-responses/validate-sources.py
python3 scripts/validate-openapi-structure.py --path tests/openapi-core/fixtures/hello-params.json
python3 scripts/validate-openapi-structure.py --path tests/openapi-core/fixtures/hello-examples.json
```

Esses cinco comandos passaram em 27/12 e foram repetidos com sucesso em 30/12/2026. Eles conferem convenções dos fontes e estruturas das fixtures, sem executar reflection, compilar TL++ ou substituir o PROBAT. O validador estrutural cobre o subconjunto usado pelo projeto; não equivale à validação completa da especificação OpenAPI.

O diário de setembro registra compilação e PROBAT para descoberta, conversão e montagem. O de dezembro registra nova execução das fixtures e os diagnósticos adicionados. As contagens de asserções desses registros não foram convertidas em uma contagem de testes executados nesta preparação.

O escopo permanece restrito a `User Function` anotadas e aos dois fontes-alvo exercitados. Métodos de classe anotados, rotas registradas dinamicamente e descoberta em escala ficam fora da evidência atual. O adaptador também não usa tipos formais ou comentários `Protheus.doc` para deduzir contratos.

A descoberta reduz a repetição entre implementação e documentação ao derivar os paths das annotations compiladas. No próximo artigo, o foco passa ao adaptador AdvPL: como representar serviços `WSRESTFUL` no mesmo modelo quando a coleta depende da leitura do fonte, em vez da reflection usada aqui.
