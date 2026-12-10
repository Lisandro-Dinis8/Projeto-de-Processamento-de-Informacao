# BiblioPI — Processamento de Informação

Este README descreve os ficheiros entregues no projeto BiblioPI e explica como podem ser consultados e validados.

## 1. Identificação

| Informação         |                                                       |
| ------------------ | ----------------------------------------------------- |
| Unidade curricular | Processamento de Informação                           |
| Curso              | Licenciatura em Engenharia Informática                |
| Instituição        | ISPGAYA                                               |
| Ano letivo         | 2026/2027                                             |
| Grupo              | 9                                                     |
| Elementos          | Carlos Azevedo<br>Catarina Santos<br>Lisandro Moreira |
| Subtema            | Cibersegurança                                        |

## 2. Estrutura do projeto

Cada pasta corresponde a uma parte do trabalho:

```text
PdI_Grupo9/
├── README.md
├── Inquéritos.md
├── declaracao_honra.md
├── declaracao_honra_assinada.pdf
├── registo_horas.csv
├── evidencias/
├── teoria/
│   └── respostas.md
├── t01_registo/
│   ├── inquerito_dados.csv
│   ├── inquerito_codebook.md
│   └── analise_inquerito.xlsx
├── t02_linguagem/
│   ├── ambiguidade.md
│   ├── regras.json
│   └── regras.xml
├── t03_conceitos/
│   ├── mapa_mental.jpg
│   ├── mapa_conceptual.jpg
│   └── Mapas de Conceitos Inacabado/
│       └── Mapas de Conceitos.drawio
├── t04_compressao/
│   ├── compressao.md
│   ├── arvore_grupo.json
│   ├── arvore_comum.xml
│   └── Desenvolvimento manual da árvore de Huffman/
│       └── arvore_huffman.png
├── t05_xml/
│   ├── catalogo.xml
│   ├── catalogo.xsd
│   ├── dc_subset.xsd
│   ├── adm.xsd
│   ├── validacao.md
│   └── testes/
│       ├── catalogo_invalido.xml
│       └── nao_bem_formado.xml
├── t06_json/
│   ├── catalogo.json
│   ├── catalogo.schema.json
│   ├── equivalencia_xml_json.md
│   └── testes/
│       ├── catalogo_invalido.json
│       └── sintaxe_invalida.json
├── t07_portal/
│   ├── index.html
│   ├── catalogo.html
│   ├── requisicao.html
│   └── documentos/
│       └── doc-0001.html até doc-0020.html
└── t08_armazenamento/
    ├── armazenamento.md
    └── plano_backup.json
```

## 3. Como conferir o trabalho

As indicações abaixo ajudam a encontrar os principais ficheiros e perceber o resultado esperado em cada validação. Os comandos devem ser usados dentro da pasta `PdI_Grupo9`.

### T0 — Documentação e organização

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `Inquéritos.md` | VS Code ou outro editor de Markdown | Abrir a pré-visualização e conferir o texto do inquérito, o consentimento e as perguntas P1–P9. |
| `declaracao_honra.md` e `declaracao_honra_assinada.pdf` | VS Code e um leitor de PDF | Confirmar nomes, números de aluno, data e assinatura nas duas versões. |
| `registo_horas.csv` | LibreOffice Calc ou Microsoft Excel | Abrir como CSV separado por vírgulas e comparar as horas e tarefas com o trabalho de cada elemento. |

### T1 — Inquérito e dados

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t01_registo/inquerito_dados.csv` | LibreOffice Calc ou Microsoft Excel | Abrir como separado por `;` e confirmar os campos de resposta e os identificadores R01–R31. |
| `t01_registo/inquerito_codebook.md` | VS Code | Rever o dicionário de dados, a codificação das opções e o tratamento dado aos valores problemáticos. |
| `t01_registo/analise_inquerito.xlsx` | LibreOffice Calc ou Microsoft Excel | Abrir sem ativar macros e confirmar gráficos, tabelas e filtros em relação ao CSV. |

### T2 — Linguagem

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t02_linguagem/ambiguidade.md` | VS Code | Conferir os exemplos de ambiguidade e as respetivas reformulações. |
| `t02_linguagem/regras.xml` | VS Code com a extensão XML da Red Hat ou xmllint | Procurar erros no editor ou executar `xmllint --noout t02_linguagem/regras.xml`. |
| `t02_linguagem/regras.json` | VS Code ou Node.js | Confirmar que o ficheiro é JSON válido: `node -e "JSON.parse(require('fs').readFileSync('t02_linguagem/regras.json','utf8'))"`. |

### T3 — Mapas de conceitos

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t03_conceitos/mapa_mental.jpg` e `mapa_conceptual.jpg` | Visualizador de imagens ou browser | Confirmar que as imagens têm boa legibilidade e que os conceitos e ligações estão completos. |
| `t03_conceitos/Mapas de Conceitos Inacabado/Mapas de Conceitos.drawio` | draw.io/diagrams.net ou VS Code com extensão Draw.io | Abrir o ficheiro editável e confirmar a hierarquia e todas as ligações. |

### T4 — Compressão de Huffman

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t04_compressao/compressao.md` | VS Code | Ler o relatório e confirmar frequências, entropia, cadeia codificada e métricas. |
| `t04_compressao/arvore_grupo.json` | VS Code ou Node.js | Confirmar que o JSON é válido e que o peso da raiz é `31`: `node -e "JSON.parse(require('fs').readFileSync('t04_compressao/arvore_grupo.json','utf8'))"`. |
| `t04_compressao/arvore_comum.xml` | Red Hat XML ou xmllint | Confirmar que está bem formado e que o peso da raiz é `31`: `xmllint --noout t04_compressao/arvore_comum.xml`. |
| `t04_compressao/Desenvolvimento manual da árvore de Huffman/arvore_huffman.png` | Visualizador de imagens | Comparar a árvore desenhada com os nós e pesos dos ficheiros JSON e XML. |

### T5 — XML e XSD

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t05_xml/catalogo.xml` | VS Code com XML da Red Hat | Abrir o catálogo e confirmar que não existem erros contra `catalogo.xsd`, `dc_subset.xsd` e `adm.xsd`. Também pode ser usado `xmllint --noout t05_xml/catalogo.xml`. |
| `t05_xml/catalogo.xsd`, `dc_subset.xsd` e `adm.xsd` | VS Code com XML da Red Hat | Confirmar que os esquemas não apresentam erros de namespaces, tipos ou referências. |
| `t05_xml/testes/catalogo_invalido.xml` | Validador XML/XSD ou xml-validator.com | Validar contra os três esquemas. Este ficheiro deve ser considerado **inválido**. |
| `t05_xml/testes/nao_bem_formado.xml` | Validador XML/XSD ou xml-validator.com | Validar o ficheiro. Este ficheiro deve ser considerado **não bem formado**. |
| `t05_xml/validacao.md` e `evidencias/*.png` | VS Code e visualizador de imagens | Conferir se o relatório corresponde às capturas guardadas. |

### T6 — JSON e JSON Schema

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t06_json/catalogo.json` | VS Code ou Node.js | Confirmar que existem 20 documentos e que a sintaxe é válida: `node -e "const d=JSON.parse(require('fs').readFileSync('t06_json/catalogo.json','utf8')); console.log(d.documentos.length)"`. |
| `t06_json/catalogo.schema.json` | AJV CLI ou um validador JSON Schema | Validar o catálogo com `ajv validate -s t06_json/catalogo.schema.json -d t06_json/catalogo.json`. |
| `t06_json/testes/catalogo_invalido.json` | AJV CLI ou validador JSON Schema | Validar o ficheiro. O resultado esperado é **inválido**. |
| `t06_json/testes/sintaxe_invalida.json` | VS Code ou Node.js | Confirmar que o ficheiro gera um erro de sintaxe. |
| `t06_json/equivalencia_xml_json.md` | VS Code | Rever a comparação entre os dois formatos. |

### T7 — Portal

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t07_portal/index.html`, `catalogo.html` e `requisicao.html` | Browser e W3C Validator | Colocar o portal a servir com `python -m http.server 8080 -d t07_portal` e abrir `http://localhost:8080/index.html`. |
| Navegação | Browser | Passar pelas páginas iniciais, confirmar os 20 documentos no catálogo e abrir alguns links para as páginas individuais. |
| `t07_portal/documentos/*.html` | Browser e W3C Validator | Abrir pelo menos uma página de livro, artigo, tese e recurso multimédia e conferir o link de regresso ao catálogo. |

### T8 — Armazenamento

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `t08_armazenamento/armazenamento.md` | VS Code | Conferir os temas relativos à hierarquia de memória, RAID, backup e modelos de armazenamento. |
| `t08_armazenamento/plano_backup.json` | VS Code ou Node.js | Confirmar que o JSON é válido: `node -e "JSON.parse(require('fs').readFileSync('t08_armazenamento/plano_backup.json','utf8'))"`. |

### Teoria

| Ficheiro | Ferramenta | O que verificar |
|---|---|---|
| `teoria/respostas.md` | VS Code | Abrir a pré-visualização e conferir as respostas P1–P11. |

## 4. Distribuição do trabalho

| TAREFA                                                                                                                          | Nº de aluno | ELEMENTO         | Estado    |
| ------------------------------------------------------------------------------------------------------------------------------- | ----------- | ---------------- | --------- |
| Responder à parte teórica                                                                                                       | 2024103312  | Carlos Azevedo   | CONCLUÍDO |
| Realização da T01 - Elaboração do Questionário para Google Forms                                                                | 2024103312  | Carlos Azevedo   | CONCLUÍDO |
| Realização da T01 - inquerito_codebook.md                                                                                       |             | Lisandro Moreira | CONCLUÍDO |
| Realização da T01 - inquerito_dados.csv                                                                                         |             | Lisandro Moreira |           |
| Realização da T01 - analise_inquerito.xlsx                                                                                      |             | Lisandro Moreira |           |
| Realização da T01 - Identificação e tratamento documentado de pelo menos 3 registos problemáticos                               |             | Lisandro Moreira |           |
| Realização da T02 - Elaboração do ficheiro ambiguidade.md e respetivos tópicos de elaboração para resposta                      |             | Catarina Santos  |           |
| Realização da T02 - Elaboração dos ficheiros regras.xml e regras.json, com respetivas estruturas e normas pedidas               |             | Catarina Santos  |           |
| Realização da T03 - Elaboração dos ficheiros mapa_mental.jpg e mapa_concetual.jpg, respeitando as regras propostas no enunciado |             | Carlos Azevedo   |           |
| Realização da T04 - Compressão sem perdas. Elaboração do ficheiro compressao.md e arvore_comum.xml e arvore_grupo.json          |             | Carlos Azevedo   |           |
| Realização da T05 - Requisitos do XML                                                                                           |             |                  |           |
| Realização da T05 - Requisitos do XSD                                                                                           |             |                  |           |
| Realização da T05 - Testes e evidências                                                                                         |             |                  |           |
| Realização da T06 - catalogo.json                                                                                               |             |                  |           |
| Realização da T06 - catalogo.schema.json                                                                                        |             |                  |           |
| Realização da T06 - testes                                                                                                      |             |                  |           |
| Realização da T06 - equivalencia_xml_json.md                                                                                    |             |                  |           |
| Realização da T06 - Catálogo.json                                                                                               |             |                  |           |
| Realização da T06 - Catálogo.json                                                                                               |             |                  |           |
| Realização da T06 - Catálogo.json                                                                                               |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |
|                                                                                                                                 |             |                  |           |

As horas por tarefa e elemento estão em `registo_horas.csv`.

## 5. Limitações conhecidas

- Dificuldades de preenchimento em certas partes do trabalho e respetivo entendimento do enunciado à primeira vista
- Algumas dificuldades às limitações propostas, como por exemplo, a limitação do uso para as linguagens de uso com código XML.
- Dificuldades de preenchimento para a parte teórica, principal em tentar responder às questões propostas com limite até 250 palavras. Quando queremos colocar mais informação, mas temos de ter cuidado ao uso da limitação das palavras.
