# Equivalência XML/XSD (T6) ↔ JSON/JSON Schema e Relatório de Validação

## 1. Mapeamento Estrutural: XML/XSD para JSON/JSON Schema

A migração do catálogo digital **BiblioPI** de XML (`catalogo.xml` + `catalogo.xsd`, `adm.xsd`, `dc_subset.xsd`) para JSON (`catalogo.json` + `catalogo.schema.json`) manteve os 20 registos originais (`DOC-0001` a `DOC-0020`), adaptando os construtores sintáticos e de validação entre as duas tecnologias:

| Conceito em XML / XSD (T6) | Equivalente em JSON / JSON Schema (Draft 2020-12) | Notas de Implementação |
| :--- | :--- | :--- |
| Múltiplos ficheiros XSD com `xs:import` e *namespaces* (`bio:`, `dc:`, `adm:`) | Esquema único `catalogo.schema.json` modularizado via `$defs` e `$ref` | Substituição de *namespaces* por hierarquia de objetos e chaves consistentes em `snake_case`. |
| Atributos XML (`id`, `tipo`, `lingua` em `dc:title`) | Propriedades normais dentro de objetos JSON | JSON não distingue atributos de elementos; `titulo` foi estruturado como `{ "texto", "lingua" }` (com `lingua` opcional, tal como em `dc_subset.xsd`). |
| Elementos repetidos (`dc:creator`, `dc:subject`, `relacaoRef`) | Arrays homogéneos (`autores`, `assuntos`, `relacoes`) | Validados com `"type": "array"`, `"minItems": 1` e `"uniqueItems": true`. |
| Conteúdo misto (`dc:description` com `mixed="true"` e `<bio:termo>`) | Texto simples (`string`) | Remoção das tags `<termo>` internas para manter strings limpas. |
| Tipos primitivos XSD (`xs:positiveInteger`, `xs:decimal`, `xs:date`, `xs:anyURI`, `xs:language`) | Tipos JSON (`integer`, `number`, `string`) + `format` / `pattern` | Conversão de números (`num_paginas`, `volume`, `tamanho_mb`) para tipos numéricos; `xs:date` → `"format": "date"`; `xs:anyURI` → `"format": "uri"`; `xs:language` → `$defs/CodigoIdioma`. |
| `<xs:simpleType>` e `<xs:complexType>` nomeados | Secção `$defs` referenciada por `$ref` | 10 definições reutilizáveis (`IdDocumento`, `CodigoIdioma`, `BlocoMetainformacao`, `BlocoGestao`, `RelacaoDocumento`, `DetalhesLivro`, `DetalhesArtigo`, `DetalhesTese`, `DetalhesMultimedia`, `DocumentoBase`). |
| `<xs:enumeration>` (`tipoDocEnum`, `grauType`, `estadoConservacaoType`, `nivelAcessoType`, `tipoRelacaoType`) | `"enum"` | Listas fechadas idênticas às dos XSDs (`excelente`/`bom`/`razoavel`/`mau` e `publico`/`restrito`/`confidencial` de `adm.xsd`). |
| `<xs:pattern>` (`documentoIdType`, `isbnType`, `doiType`, `cduType`, `hashSHA256Type`) | `"pattern"` | Expressões regulares idênticas às da T6 (incluindo `[a-fA-F0-9]{64}` para o hash SHA-256 de `adm.xsd`). |
| `<xs:minInclusive>` / `<xs:maxInclusive>` / `<xs:minLength>` / `<xs:maxLength>` | `minimum` / `maximum` / `minLength` / `maxLength` | `num_paginas` limitado entre `1` e `5000`; `editora` entre `2` e `100` caracteres. |
| `<xs:choice>` (bloco específico por tipo de documento) | `"oneOf"` + `"const"` | Associação exclusiva entre o valor de `tipo` (`livro`, `artigo`, `tese`, `multimedia`) e o respetivo esquema em `detalhes_especificos`. |
| Modelo de conteúdo fechado (XSD estrito por omissão) | `"additionalProperties": false` / `"unevaluatedProperties": false` | Impede a inserção de campos não declarados no esquema. |

### 1.1. Limitações de Equivalência Direta (XSD → JSON Schema Draft 2020-12)

Alguns mecanismos nativos dos esquemas XSD da T6 não têm correspondência declarativa direta no JSON Schema Draft 2020-12:
* **Integridade referencial (`xs:key` / `xs:keyref`):** O `catalogo.xsd` valida automaticamente se o valor de `<relacaoRef>` corresponde a um `@id` existente em `<documento>`. O JSON Schema não suporta referências cruzadas dinâmicas entre elementos de um array, exigindo validação programática na camada aplicacional.
* **Normalização de espaços (`xs:whiteSpace value="collapse"`):** Aplicada no `isbnType` do `catalogo.xsd`, não existe em JSON Schema (o JSON trata strings literalmente).
* **Atributos com valor fixo/omisso (`default="disponivel"`, `fixed="Geral"`, `default="publico"`, `default="pt"`):** O JSON Schema não injeta valores por omissão automaticamente durante a validação (embora `"const"` permita validar valores fixos).
* **Precisão decimal (`xs:totalDigits="7"` e `xs:fractionDigits="2"`):** No `tamanhoMBType`, foi aproximada em JSON Schema através de limites numéricos (`"exclusiveMinimum": 0` e `"maximum": 99999.99`).

---

## 2. Documentação dos Testes Negativos

Para verificar a eficácia da validação, foram criados dois ficheiros na pasta `testes/`:

1. **`testes/catalogo_invalido.json`**: Ficheiro sintaticamente bem formado, contendo **6 documentos** com **1 erro distinto em cada documento**, além da violação do número mínimo de documentos (`minItems: 20`).
2. **`testes/catalogo_erro_sintaxe.json`**: Ficheiro com erro léxico/sintático de JSON para testar a rejeição ao nível do *parser*.

### 2.1. Erros de Schema (`testes/catalogo_invalido.json`)

Ao submeter o ficheiro `testes/catalogo_invalido.json` ao validador **JSON Schema Draft 2020-12** (`jsonschema.Draft202012Validator` com `FormatChecker`), foram reportados os seguintes erros:

| # | Localização (JSON Path) | Regra Violada | Descrição do Erro Introduzido | Mensagem Real do Validador |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `documentos` | `minItems` | O array `documentos` contém apenas 6 registos em vez do mínimo obrigatório de 20. | `[...] is too short` (`validator=minItems`) |
| **2** | `documentos[0].id` | `pattern` | O identificador `"DOC-01"` não tem 4 dígitos numéricos (`^DOC-[0-9]{4}$`). | `'DOC-01' does not match '^DOC-[0-9]{4}$'` (`validator=pattern`) |
| **3** | `documentos[1].autores` | `uniqueItems` | O autor `"André Zúquete"` aparece duplicado no mesmo array. | `['André Zúquete', 'André Zúquete'] has non-unique elements` (`validator=uniqueItems`) |
| **4** | `documentos[2].data_publicacao` | `format` (`date`) | A data `"2021-13-45"` contém mês e dia inválidos. | `'2021-13-45' is not a 'date'` (`validator=format`) |
| **5** | `documentos[3].detalhes_especificos.num_paginas` | `type` (`integer`) | O número de páginas foi escrito como texto (`"trezentas e cinquenta"`) em vez de inteiro. | `'trezentas e cinquenta' is not of type 'integer'` (`validator=type`) |
| **6** | `documentos[4].tipo` | `enum` | O valor `"revista"` não pertence à lista enumerada (`livro`, `artigo`, `tese`, `multimedia`). | `'revista' is not one of ['livro', 'artigo', 'tese', 'multimedia']` (`validator=enum`) |
| **7** | `documentos[5]` | `oneOf` | Documento declarado com `"tipo": "livro"`, mas com os campos específicos de uma tese (`grau`, `instituicao`, `orientador`). | `{...} is not valid under any of the given schemas` (`validator=oneOf`) |

---

### 2.2. Erro de Sintaxe JSON (`testes/catalogo_erro_sintaxe.json`)

Neste ficheiro foram introduzidos propositadamente dois erros de sintaxe JSON no objeto `metainformacao`:
* **Linha 3:** Ausência de vírgula (`,`) a separar `"schema_version": "1.0.0"` da propriedade seguinte `"gerado_em"`.
* **Linha 6:** Presença de uma vírgula final (*trailing comma*) após `"confidencialidade": "publico",` antes do fecho de chaveta `}`.

#### Mensagem do Parser JSON:
Como a sintaxe está inválida, o *parser* interrompe a leitura imediatamente no primeiro erro léxico, antes sequer de iniciar a validação contra o `catalogo.schema.json`:

```text
json.decoder.JSONDecodeError: Expecting ',' delimiter: line 4 column 5 (char 58)