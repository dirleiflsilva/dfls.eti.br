---
title: "Modelo OpenAPI e serialização segura com JsonObject"
date: 2026-12-02
draft: false
toc: true
slug: "modelo-openapi-serializacao-segura-jsonobject"
description: "Como compor um modelo OpenAPI em TL++, recusar duplicidades, validar pendências e gerar JSON com JsonObject preservando paths, operações e respostas."
tags:
  - protheus
  - tlpp
  - advpl
  - openapi
  - json
  - arquitetura
topics:
  - Protheus e AdvPL
  - Engenharia de Software
series:
  - Protheus OpenAPI
series_order: 7
---

No [artigo anterior](/posts/tdd-probat-aprendizados-tlpp/), apresentei o processo de testes que sustentou o primeiro núcleo do Protheus OpenAPI. Agora, o foco é o contrato que essas classes oferecem a quem precisa construir um documento: como incluir uma operação, preservar as definições existentes e decidir quando o modelo está pronto para virar JSON.

O exemplo continua sendo o Hello World. A saída é pequena, mas já exige algumas escolhas: um path pode receber vários verbos, cada operação pode ter várias respostas e uma inclusão repetida precisa ser diagnosticada antes de substituir uma definição.

Aqui, **serialização segura** significa preservar as definições incluídas e recusar as inconsistências conhecidas pelo núcleo antes de gerar a saída. Essa garantia tem o alcance das regras implementadas no modelo.

Neste artigo, percorro a montagem desse documento e sua transformação em objetos `JsonObject`. A referência dos fontes é o [marco do núcleo mínimo, no commit `1e616ac`](https://github.com/dirleiflsilva/protheus-openapi/tree/1e616ac16bf7701a739117538214334f78e05101), que já inclui o endpoint de demonstração. Parâmetros, schemas e descoberta automática pertencem aos incrementos seguintes e ficam fora deste recorte.

## Uma árvore de objetos antes de um texto JSON

O núcleo organiza o documento em seis classes no namespace `custom.openapi.core`:

| Classe | Responsabilidade neste recorte |
|---|---|
| `OApiInfo` | Preservar título, descrição e versão da API |
| `OApiResp` | Representar o código e a descrição de uma resposta |
| `OApiOper` | Manter verbo, resumo, descrição e respostas |
| `OApiPath` | Manter o caminho e suas operações |
| `OApiDoc` | Reunir informações, paths e pendências de validação |
| `OApiJson` | Validar o documento e transformar sua estrutura em JSON |

As cinco primeiras classes representam o modelo. `OApiJson` percorre esse modelo para construir o formato de saída.

```mermaid
flowchart TD
    subgraph M[Composição do modelo]
        D[OApiDoc] --> I[OApiInfo]
        D --> P[OApiPath]
        P --> O[OApiOper]
        O --> R[OApiResp]
    end
    subgraph S[Fluxo de serialização]
        A[OApiJson.toJson recebe OApiDoc] --> V[OApiDoc.validate]
        V --> C{Há pendências?}
        C -->|Sim| E[UserException]
        C -->|Não| J[Árvore de JsonObject]
        J --> T[Texto JSON]
    end
    D -.-> A
```

No JSON, `paths`, operações e respostas são objetos cujas propriedades identificam o elemento: o caminho, o verbo ou o código HTTP. No modelo, as coleções são arrays de objetos acessados por métodos públicos. Essa diferença permite aplicar as regras de inclusão antes de escrever as propriedades da saída.

Há também duas versões com significados diferentes: `OApiDoc` fixa `openapi` em `3.0.3`, enquanto `OApiInfo` recebe a versão da API documentada, como `1.0.0`. A [especificação OpenAPI 3.0.3](https://spec.openapis.org/oas/v3.0.3.html#openapi-object) distingue esses campos; atualizar um deles não implica atualizar o outro.

## Montando o Hello World de dentro para fora

O [endpoint do experimento](https://github.com/dirleiflsilva/protheus-openapi/blob/1e616ac16bf7701a739117538214334f78e05101/examples/openapi-core/custom.openapi.core.api.tlpp) monta o documento usando apenas a API pública das classes. O trecho abaixo vem do corpo desse exemplo; os includes, o `using namespace`, as declarações locais e o tratamento HTTP permanecem no fonte completo:

```tlpp
oInfo := OApiInfo():new(;
    "Hello World API",;
    "API de demonstração do núcleo OpenAPI.",;
    "1.0.0";
)
oResp := OApiResp():new("200", "Hello World retornado com sucesso.")
oOper := OApiOper():new(;
    "GET",;
    "Hello World",;
    "Retorna uma mensagem Hello World gerada por um endpoint TL++.";
)
oOper:addResp(oResp)
oPath := OApiPath():new("/api/v1/hello")
oPath:addOper(oOper)
oDoc := OApiDoc():new(oInfo)
oDoc:addPath(oPath)
oJson := OApiJson():new()
cResp := oJson:toJson(oDoc)
```

Os fontes TL++ desse marco usam Windows-1252 sem BOM. Ao copiar o exemplo para um fonte do projeto, preserve essa codificação; o Markdown do artigo usa UTF-8.

A composição avança da resposta para a operação, da operação para o path e do path para o documento. O serializador recebe a raiz e consegue percorrer tudo o que foi incluído.

`OApiOper():new("GET", ...)` normaliza o verbo para `get`. Esse valor será a propriedade da operação no JSON. Já `"200"` é recebido como texto e será usado como chave dentro de `responses`.

A resposta tem uma descrição, mas ainda não tem schema de payload. O documento informa que a operação possui uma resposta `200`; esse núcleo mínimo não descreve o formato do corpo retornado.

## Conflitos precisam ser recusados antes da inclusão

Imagine dois adaptadores tentando registrar `GET /api/v1/hello`. Se cada um escrevesse diretamente na propriedade `get` de um objeto JSON, seria possível substituir o conteúdo anterior sem perceber.

O modelo impede essa situação na inclusão. Em [`OApiPath:addOper()`](https://github.com/dirleiflsilva/protheus-openapi/blob/1e616ac16bf7701a739117538214334f78e05101/src/core/custom.openapi.path.tlpp), a busca pelo verbo existente acontece antes de `AAdd()`:

```tlpp
method addOper(oOper as object) as object class OApiPath

    Local cMethod := oOper:getMethod() as Character
    Local nOper   := 0 as Numeric

    For nOper := 1 To Len(::aOpers)
        If ::aOpers[nOper]:getMethod() == cMethod
            UserException("Operação duplicada no path " + ::cPath + ": " + cMethod + ".")
        EndIf
    Next nOper

    AAdd(::aOpers, oOper)

return self
```

Se o verbo já pertence ao path, `UserException()` interrompe a inclusão. A primeira operação permanece na coleção. Incluir `POST` nesse mesmo path é permitido, porque o conflito é a repetição do verbo dentro daquele caminho.

O documento aplica a mesma política para paths repetidos, e a operação a aplica para códigos de resposta repetidos. Dois objetos `OApiPath` com o mesmo caminho não são mesclados automaticamente: para acrescentar outro verbo, é necessário usar o path já criado.

Essa regra simplifica o contrato. O cliente da biblioteca precisa decidir como reunir informações da origem; o núcleo recusa uma composição ambígua em vez de escolher silenciosamente qual definição prevalece.

## Um objeto incompleto ainda pode estar em construção

Nem toda pendência precisa impedir a criação do objeto. Uma operação pode existir antes de receber suas respostas. Um documento pode ser criado antes da inclusão de paths.

O núcleo separa essas situações dos conflitos estruturais:

| Momento | Exemplos | Comportamento |
|---|---|---|
| Construção ou inclusão | Path sem `/` inicial, verbo não suportado, path/verbo/resposta duplicados | Lança exceção antes de aceitar o estado inválido |
| `validate()` | Título ou versão vazios, documento sem paths, operação sem respostas, resposta sem código ou descrição | Retorna as pendências conhecidas |
| `toJson()` | Documento com pendências de validação | Lança exceção antes de montar a saída JSON |

As mensagens sobem pela composição. `OApiResp` verifica seus campos; `OApiOper` acrescenta o verbo e o código da resposta; `OApiPath` acrescenta o caminho; `OApiDoc` reúne as pendências.

No fixture histórico, uma operação `POST` sem respostas produz este diagnóstico na raiz:

```text
Path /api/v1/pending: Operação post sem respostas.
```

Quando o código e a descrição de uma resposta estão vazios, a validação retorna duas mensagens, preservando o contexto:

```text
Path /api/v1/invalid: Operação get, resposta <vazio>: Código da resposta é obrigatório.
Path /api/v1/invalid: Operação get, resposta <vazio>: Descrição da resposta é obrigatória.
```

Assim, quem está montando o documento consegue localizar o objeto incompleto sem depender de uma falha genérica na etapa final.

Essa validação cobre as regras implementadas no experimento. Por exemplo, `OApiResp:validate()` verifica se o código está vazio, mas não valida todo o formato de um código de resposta OpenAPI. Um array de pendências vazio não equivale à aprovação por um validador completo da especificação.

## O limite das cópias devolvidas pelos getters

Os métodos `getPaths()`, `getOpers()` e `getResps()` devolvem uma cópia da coleção com `AClone()`. Em `OApiDoc`, a implementação é curta:

```tlpp
method getPaths() as array class OApiDoc
return AClone(::aPaths)
```

Acrescentar ou remover um elemento do array devolvido não altera a composição do array interno. Para incluir um path no documento, o cliente precisa passar por `addPath()` e sua verificação de duplicidade.

Os objetos contidos continuam compartilhados. Um path obtido pela coleção ainda é o mesmo objeto de domínio e pode receber operações pelos seus métodos públicos. Portanto, essa proteção não torna a árvore imutável nem cria uma cópia independente de cada entidade.

Esse detalhe explica por que o serializador chama `validate()` no momento da saída: uma verificação feita anteriormente não representa necessariamente o estado atual dos objetos compartilhados.

## Validar antes de criar a saída

Em [`OApiJson:toJson()`](https://github.com/dirleiflsilva/protheus-openapi/blob/1e616ac16bf7701a739117538214334f78e05101/src/core/custom.openapi.json.tlpp), a primeira decisão é conferir as pendências. O trecho abaixo começa depois das declarações locais:

```tlpp
aPend := oDoc:validate()

If !Empty(aPend)
    cError := "Documento OpenAPI inválido: "

    For nPend := 1 To Len(aPend)
        If nPend > 1
            cError += " | "
        EndIf

        cError += aPend[nPend]
    Next nPend

    UserException(cError)
EndIf

jRoot  := JsonObject():New()
```

O serializador reúne as mensagens em um único diagnóstico e interrompe o fluxo antes de criar `jRoot`. O fixture verifica que, diante de um documento incompleto, a chamada falha e a variável de destino, inicialmente vazia, permanece vazia.

Isso evita devolver um documento parcialmente construído. A string JSON só é retornada no final do método, por `jRoot:ToJson()`.

## Cada elemento recebe seu próprio JsonObject

Depois da validação, o serializador cria os objetos da raiz, de `info` e de `paths`. Em seguida, percorre os arrays do modelo.

O ponto central está nos objetos criados dentro de cada laço. Cada path recebe um `jPath`; cada operação, um `jOper` e um `jResps`; cada resposta, um `jResp`. Este trecho do método mostra a construção das respostas e sua associação à operação:

```tlpp
For nResp := 1 To Len(aResps)
    cCode := aResps[nResp]:getCode()
    jResp := JsonObject():New()
    jResp["description"] := aResps[nResp]:getDesc()
    jResps[cCode] := jResp
Next nResp

jOper["responses"] := jResps
jPath[cMethod] := jOper
```

Criar `jResp` a cada iteração mantém cada descrição em seu próprio objeto. A mesma regra vale para paths e operações: reutilizar um objeto mutável entre elementos poderia fazer definições distintas compartilhar conteúdo indevidamente. Recusar chaves duplicadas no modelo e criar objetos separados na saída protege os dois lados dessa composição.

`cCode` define a chave da resposta, `cMethod` define a chave da operação e `cPath` define a chave do caminho. Os dados são atribuídos aos objetos; o código não precisa concatenar manualmente aspas, vírgulas e chaves para compor o documento.

Ao final, `jRoot["paths"]` recebe o objeto com os caminhos e `jRoot:ToJson()` produz a string. O retorno desse método é `character`; os `JsonObject` são a estrutura intermediária usada na montagem.

O [arquivo JSON de referência](https://github.com/dirleiflsilva/protheus-openapi/blob/1e616ac16bf7701a739117538214334f78e05101/tests/openapi-core/fixtures/hello-core.json) apresenta o seguinte conteúdo. A indentação facilita a leitura; a saída do serializador nesse marco é compacta:

```json
{
  "openapi": "3.0.3",
  "info": {
    "title": "Hello World API",
    "description": "API de demonstração do núcleo OpenAPI.",
    "version": "1.0.0"
  },
  "paths": {
    "/api/v1/hello": {
      "get": {
        "summary": "Hello World",
        "description": "Retorna uma mensagem Hello World gerada por um endpoint TL++.",
        "responses": {
          "200": {
            "description": "Hello World retornado com sucesso."
          }
        }
      }
    }
  }
}
```

O exemplo deixa clara uma separação: o modelo controla o que pode ser incluído; o serializador escolhe onde cada informação aparece na estrutura JSON.

## Conferir a estrutura com mais de um elemento

Um exemplo com apenas um path, uma operação e uma resposta não exercita a progressão de todos os laços. O [fixture TL++ histórico](https://github.com/dirleiflsilva/protheus-openapi/blob/c7739f0cc0829fc1b877d91f5936f1a929cd0543/tests/openapi-core/custom.openapi.core.test.tlpp) também monta:

- dois paths: `/api/v1/hello` e `/api/v1/status`;
- duas operações no primeiro path: `get` e `post`;
- duas respostas em `get`: `200` e `400`;
- uma resposta `201` no `post`.

Depois de serializar, o teste interpreta a string com `JsonObject:FromJson()` e consulta os campos. Dessa forma, uma operação ou resposta perdida durante o percurso pode ser detectada sem comparar a ordem textual das propriedades.

As propriedades de um objeto JSON não precisam aparecer na mesma sequência para representar esse contrato. O que importa nesse teste é encontrar as informações nos caminhos esperados e preservar seus valores.

Os resultados de compilação e execução pertencem ao experimento registrado em agosto de 2026: Protheus `12.1.2510`, AppServer `24.3.1.5` e TLPPCore `01.06.01`. O [diário técnico](https://github.com/dirleiflsilva/protheus-openapi/blob/ca2260262f2be39401589139de29f6acf3a066de/docs/experiments/openapi-core-model.md) registra o teste de serialização no RPO e a validação HTTP do endpoint. Esta preparação do artigo não inclui nova compilação ou execução de PROBAT no AppServer.

O endpoint publica a documentação; ele é um cliente da biblioteca. A autenticação e a resposta HTTP pertencem à camada REST e não são responsabilidades dessas seis classes.

## O contrato que fica para os próximos incrementos

O núcleo mínimo estabelece um caminho completo: compor os objetos pelas APIs públicas, recusar duplicidades antes da inclusão, reunir pendências com contexto e construir o JSON apenas depois da validação.

Essa base oferece aos adaptadores um contrato concreto. Eles poderão descobrir metadados de origens diferentes e usar as mesmas regras para preencher o modelo. Também permite ampliar a representação de uma operação sem misturar parsing de fontes, regras de domínio e transporte HTTP.

O limite deste marco continua explícito: montagem manual, respostas descritas sem schema e saída somente JSON. Parâmetros, request bodies, schemas reutilizáveis, mecanismos de segurança e geração YAML não foram entregues junto com esse núcleo inicial.

Na próxima parte, vou abordar a ampliação dos contratos: parâmetros, schemas e respostas mais completas, distinguindo os recursos implementados das possibilidades previstas para a biblioteca.

## Referências

- [Fontes do núcleo mínimo e endpoint no commit 1e616ac](https://github.com/dirleiflsilva/protheus-openapi/tree/1e616ac16bf7701a739117538214334f78e05101)
- [Serializador OApiJson no marco usado neste artigo](https://github.com/dirleiflsilva/protheus-openapi/blob/1e616ac16bf7701a739117538214334f78e05101/src/core/custom.openapi.json.tlpp)
- [Fixture PROBAT com validação transitiva e cenários de múltiplos elementos](https://github.com/dirleiflsilva/protheus-openapi/blob/c7739f0cc0829fc1b877d91f5936f1a929cd0543/tests/openapi-core/custom.openapi.core.test.tlpp)
- [Diário técnico e evidências históricas do experimento](https://github.com/dirleiflsilva/protheus-openapi/blob/ca2260262f2be39401589139de29f6acf3a066de/docs/experiments/openapi-core-model.md)
- [OpenAPI Specification 3.0.3 — objeto raiz](https://spec.openapis.org/oas/v3.0.3.html#openapi-object)
