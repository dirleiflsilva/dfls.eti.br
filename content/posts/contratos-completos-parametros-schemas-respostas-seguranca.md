---
title: "Contratos completos: parâmetros, schemas, respostas e segurança"
date: 2026-12-16
draft: false
toc: true
slug: "contratos-completos-parametros-schemas-respostas-seguranca"
description: "A evolução do Protheus OpenAPI com parâmetros, schemas, bodies, exemplos e erros reais, além dos limites atuais da documentação de segurança."
tags:
  - protheus
  - tlpp
  - advpl
  - openapi
  - rest
  - contratos
topics:
  - Protheus e AdvPL
  - Engenharia de Software
series:
  - Protheus OpenAPI
series_order: 8
---

No [artigo anterior](/posts/modelo-openapi-serializacao-segura-jsonobject/), mostrei como compor um documento OpenAPI em TL++, recusar duplicidades e serializar a árvore com `JsonObject`. O núcleo já representava uma operação com sua resposta, mas isso ainda deixava perguntas importantes para quem fosse consumir a API: quais dados enviar, onde informá-los e como interpretar o retorno?

O próximo passo do laboratório foi ampliar esse contrato com parâmetros, schemas reutilizáveis, corpos de requisição e respostas com conteúdo descrito. Em dezembro, o modelo também ganhou exemplos e um componente de erro baseado em uma captura HTTP do Protheus.

“Contratos completos” é a direção dessa evolução. O recorte demonstrado aqui ainda tem lacunas: a autenticação foi observada no AppServer, mas a biblioteca não gera `securitySchemes`. O artigo apresenta os recursos implementados e as pendências desse contrato.

Os fontes e as evidências deste artigo estão fixados no [commit `93a2010` do Protheus OpenAPI](https://github.com/dirleiflsilva/protheus-openapi/tree/93a2010819ff209804bb1bd1326ac8588189180e). A descoberta dos endpoints pelos adaptadores fica para os próximos artigos; aqui, o foco é a informação que o contrato precisa carregar.

## Uma rota precisa dizer quais dados recebe

O Hello World passou a ter duas operações de demonstração:

| Operação | Entrada | Resultado registrado no laboratório |
|---|---|---|
| `GET /api/v1/hello/{name}` | Nome no path e `language` opcional na query | `200` com a saudação |
| `POST /api/v1/hello` | JSON com `name` e `language` opcional | `200` com a saudação ou `400` para payload inválido |

Esses caminhos representam o contrato OpenAPI. A URL usada nas chamadas do laboratório acrescenta o prefixo `/rest` do ambiente. No fonte REST TL++, o parâmetro aparece como `:name`; no documento OpenAPI, como `{name}`.

Três classes ampliam o núcleo: `OApiSchema` descreve os dados, `OApiParam` representa parâmetros e `OApiBody` representa o corpo da requisição. As classes de operação, resposta, documento e serialização foram estendidas para trabalhar com elas.

O [endpoint de documentação montado manualmente](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/examples/openapi-core/custom.openapi.core.api.tlpp) declara os parâmetros assim:

```tlpp
oParamName := OApiParam():new("name", "path", .T., OApiSchema():new("string"), "Nome usado na saudação.")
oParamLang := OApiParam():new("language", "query", .F., OApiSchema():new("string"), "Idioma da saudação.")
```

São recortes do corpo do exemplo, com variáveis previamente declaradas e `using namespace custom.openapi.core`. Os fontes TL++ desse snapshot usam Windows-1252 sem BOM; o Markdown usa UTF-8.

O núcleo aceita `path`, `query` e `header`. Um parâmetro de path precisa ser obrigatório; caso contrário, `validate()` acumula uma pendência. A operação recusa parâmetros repetidos pela combinação de localização e nome, tratando nomes de headers sem diferenciar maiúsculas de minúsculas.

Headers de entrada já podem ser descritos por `OApiParam`. Isso não significa suporte a headers de resposta, que pertencem a outro incremento.

## O bug estava na documentação

Na primeira montagem, o exemplo reaproveitava `OApiPath("/api/v1/hello")` para GET e POST. Porém, o GET declarava `name` como parâmetro de path, e sua rota real terminava em `/:name`. Faltava `{name}` na chave do documento.

O endpoint respondia corretamente. A divergência estava no contrato publicado.

A correção criou dois objetos: `/api/v1/hello/{name}` para GET e `/api/v1/hello` para POST. O [diário de parâmetros e schemas](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/docs/experiments/openapi-parameters-schemas.md) registra que o problema apareceu na verificação HTTP de 24/09/2026, depois da implementação e dos primeiros testes.

Esse caso mudou a pergunta da validação: além de conferir se existe um parâmetro, é necessário conferir se ele corresponde ao template da rota. O validador estrutural atual do projeto faz essa comparação. A validação restrita ao Hello World usada naquela etapa não oferecia essa garantia para qualquer endpoint.

## Schemas reutilizáveis dão forma ao payload

Um schema de requisição evita que o consumidor dependa apenas de uma descrição textual. No exemplo, `HelloRequest` é um objeto com `name` obrigatório e `language` opcional:

```tlpp
oSchHelloReq := OApiSchema():new("object")
oSchHelloReq:addProp("name", OApiSchema():new("string"), .T.)
oSchHelloReq:addProp("language", OApiSchema():new("string"), .F.)
oDoc:addSchema("HelloRequest", oSchHelloReq)
```

O documento registra o componente uma vez em `components/schemas`. Quem precisar dele usa uma referência:

```tlpp
oSchRefBody := OApiSchema():new("ref")
oSchRefBody:setRef("HelloRequest")
oPost:setBody(OApiBody():new(.T., oSchRefBody, "Dados para gerar a saudação."))
```

A referência resulta em `#/components/schemas/HelloRequest`. `OApiDoc` procura referências inexistentes em parâmetros, bodies, respostas e schemas aninhados, incluindo propriedades e itens de arrays.

O modelo suporta `string`, `integer`, `number`, `boolean`, `object`, `array` e referências locais. Um array precisa de `items`; um schema de referência precisa de um nome. Recursos como `enum`, `nullable` e composições `allOf`/`oneOf`/`anyOf` ainda ficam fora desse recorte.

Há duas obrigatoriedades diferentes: `requestBody.required` informa que a requisição precisa de corpo; `required` dentro do schema informa quais propriedades esse corpo precisa conter. Nenhuma delas substitui a validação do payload pelo endpoint.

No [POST de demonstração](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/examples/openapi-parameters-schemas/custom.openapi.hello.post.tlpp), o código interpreta o JSON e verifica os campos. O schema documenta o contrato, mas não instala automaticamente essas verificações na execução da API.

## Respostas precisam descrever sucesso e erro

`OApiResp` passou a aceitar schema. O endpoint manual registra `HelloResponse` para o sucesso e `ErrorResponse` para o payload inválido, com conteúdo em `application/json`.

O erro desse Hello TL++ é deliberadamente pequeno:

```json
{"message":"Payload inválido.","status":"error"}
```

Já o erro observado com `SetRestFault()` no serviço AdvPL tem outro formato:

```json
{"errorCode":400,"errorMessage":"Mensagem A"}
```

Não seria correto aplicar o mesmo schema aos dois apenas porque ambos representam falhas.

O [experimento de bodies, respostas e erros](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/docs/experiments/openapi-bodies-responses.md) registra as capturas HTTP de 09/12/2026. Em uma delas, `SetRestFault(1, "Mensagem C", .T., 422, ...)` produziu status HTTP `422`, enquanto `errorCode` permaneceu `1` no corpo. Código de erro da aplicação e status HTTP têm funções diferentes.

Com base nessa captura, a classe `OApiRestFault`, em `custom.openapi.totvs`, oferece um schema com `errorCode` inteiro e `errorMessage` textual, ambos obrigatórios. Seu registro é opcional: o componente só entra no documento quando solicitado. A regra específica do Protheus fica fora do núcleo genérico.

Essa evidência vale para o ambiente testado. Não foram acrescentados campos por suposição: `cDetailMsg` e `cHelpUrl` não apareceram no corpo capturado, e `aDetails` não foi testado.

O adaptador AdvPL também passou a inferir certas respostas de chamadas literais a `SetRestFault`. Essa inferência tem limites: não acompanha funções auxiliares nem avalia o fluxo de retorno do método. No spike, retornar `.T.` descartou o erro e resultou em `204`. Por isso, ler o fonte ajuda a construir o contrato, mas ainda exige comparação com o comportamento HTTP.

## Exemplos tornam o contrato mais fácil de consumir

O incremento de dezembro acrescentou `setExample()` a `OApiBody` e `OApiResp`. O serializador preserva objetos, arrays e valores primitivos em `content.application/json.example`.

Este é um recorte do body na [fixture `hello-examples.json`](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/tests/openapi-core/fixtures/hello-examples.json):

```json
{
  "schema": { "$ref": "#/components/schemas/HelloRequest" },
  "example": { "name": "Mundo", "language": "pt-BR" }
}
```

Ele mostra um payload concreto ao lado do schema. A fixture é um cenário de teste: seu POST usa resposta `201`, enquanto o endpoint manual e a captura HTTP de setembro usam `200`. Não se trata de uma nova captura daquele endpoint.

A biblioteca recusa uma segunda associação de exemplo e aponta exemplo de resposta sem schema. Entretanto, **não valida o exemplo contra o schema**. Um exemplo serializado corretamente ainda pode estar semanticamente errado. Essa revisão continua necessária.

## Segurança: o que foi observado e o que falta declarar

O laboratório registrou `401` ao chamar o GET sem credenciais e sucesso em chamadas autenticadas, com a segurança do AppServer habilitada. Esse resultado comprova a proteção observada naquela configuração.

O documento gerado, porém, ainda não descreve como o cliente deve se autenticar. No snapshot consultado, `securitySchemes` para Basic/Bearer está previsto para a Fase 5.2, conforme a [especificação do incremento](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/.specs/features/openapi-bodies-responses/spec.md#fora-do-escopo). Não há evidência, neste recorte, de teste de Bearer.

Na OpenAPI, o esquema de autenticação é definido em `components.securitySchemes`, e o requisito que o aplica aparece em `security`, na raiz ou na operação. Declarar uma resposta `401` não faz essa associação. Um parâmetro `Authorization` em `header` também não substitui o mecanismo próprio da especificação. [Referência: OpenAPI 3.0.3](https://spec.openapis.org/oas/v3.0.3.html#security-scheme-object).

Essa lacuna importa para o consumidor: ele pode conhecer os payloads e ainda precisar de uma orientação externa para autenticar a chamada. O próximo incremento de segurança precisa representar essa exigência e ser comparado com a configuração real do serviço.

## O que ainda fica fora deste contrato

O levantamento do repositório permite delimitar as demais frentes:

| Recurso | Situação no snapshot consultado |
|---|---|
| `components/schemas` e referências locais | Implementados |
| Bodies, respostas com schema e `example` | Implementados, com saída `application/json` |
| `servers` | Sem representação na API pública atual do núcleo |
| Basic/Bearer em `securitySchemes` | Previstos para a Fase 5.2 |
| Headers de resposta, paginação e extensões `x-totvs` | Previstos para a Fase 5.3 |
| Geração apoiada no SX3 | Prevista para a Fase 5.4; adiada neste artigo |

É possível representar manualmente parâmetros inteiros e schemas de objetos, mas isso não entrega, por si só, uma convenção de paginação com comportamento validado. O mesmo cuidado vale para SX3: metadados de uma tabela não bastam para estabelecer quais campos uma API expõe, aceita ou transforma. Neste artigo, mantenho os schemas explícitos e deixo a geração pelo dicionário para uma investigação própria.

## Como conferir o recorte sem AppServer

Na raiz do repositório, o contrato estático e as fixtures podem ser verificados com Python:

```bash
python3 tests/openapi-core/validate-sources.py
python3 tests/openapi-bodies-responses/validate-sources.py
python3 scripts/validate-openapi-structure.py --path tests/openapi-core/fixtures/hello-params.json
python3 scripts/validate-openapi-structure.py --path tests/openapi-core/fixtures/hello-examples.json
python3 scripts/validate-openapi-structure.py --path tests/openapi-bodies-responses/fixtures/hello-advpl-bodies.json
```

Essas verificações passaram na preparação deste artigo, em 12/12/2026, e foram repetidas com sucesso na revisão de publicação, em 17/12/2026, sobre o mesmo commit. A fixture `hello-core.json` também passou. O [validador estrutural](https://github.com/dirleiflsilva/protheus-openapi/blob/93a2010819ff209804bb1bd1326ac8588189180e/scripts/validate-openapi-structure.py) confere o subconjunto usado pelo projeto, incluindo parâmetros contra templates, respostas, schemas e referências. Ele não substitui um validador completo da especificação e não valida exemplos contra schemas.

Não houve nova execução de TL++ ou PROBAT durante essa preparação. Os resultados de runtime citados são os registros dos diários: parâmetros e schemas em setembro, exemplos e modelos de erro em dezembro. O ambiente de referência é Protheus 12.1.2510, AppServer 24.3.1.5 e TLPPCore 01.06.01.

O contrato agora descreve entradas e saídas com mais precisão, e os erros observados já influenciam o modelo. A comparação com o runtime continua sendo parte do trabalho: foi ela que revelou tanto o path incorreto quanto a diferença entre status HTTP e código de erro. No próximo artigo, o foco passa à descoberta dos endpoints TL++ e à informação que pode ser obtida das annotations.
