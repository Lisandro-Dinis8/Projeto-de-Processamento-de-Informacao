# Relatório de Validação XML e XSD - Repositório BiblioPI

## 1. Ferramenta Utilizada
* Para proceder à validação dos ficheiros na pasta de testes, recorreu-se ao uso da extensão do VSCode "XML" do autor Red Hat, na versão 0.30.0
* Como garantia da veracidade das verificações, foi usado também um validador *Online* que permite a submissão dos ficheiros XSD, esta ferramenta recebe o ficheiro XML e verifica contra o/os XSD submetidos

## 2. Validação do Catálogo Principal (`catalogo.xml`)
* Ao validar o ficheiro `catalogo.xml` contra os ficheiros `dc_subset.xsd`, `catalogo.xsd` e `adm.xsd` obteve-se um resultado favorável onde foi determinado como válido em ambos os métodos de validação.

![Validação com sucesso do catalogo.xml através do VSCode com a extensão](../evidencias/validacao_catalogo_valido.png)
![Validação com sucesso do catalogo.xml através do Validador *Online*](../evidencias/validacao_online_catalogo_valido.png)

# 3. Testes de Bem-Formatação (`testes/nao_bem_formado.xml`)
## Mensagens de Erro Obtidas

* ```E1 - '<termo>' opened on line 23 is never closed — '</dc:description>' was found instead. The XML itself is not well-formed. not-well-formed```<br> ```E2 - '<description>' opened on line 22 is never closed — '</termo>' was found instead. The XML itself is not well-formed. not-well-formed``` <br> ```E3 - '<numPaginas>' opened on line 58 is never closed — '</numpaginas>' was found instead. The XML itself is not well-formed. not-well-formed```
\- E1- Este erro afeta o documento `DOC-001`, onde a *tag* `<termo>`, usada para permitir simultaneamente destacar semanticamente conceitos-chave de cibersegurança, para facilitar a extração de glossários e demonstrar interoperabilidade entre o *namespace* __Dublin Core__ e o esquema principal do repositório, é aberta na linha **23**, e é fechada apenas depois de fechar a tag mãe `<dc:description>`, demonstrando, assim, um erro de sintaxe de XML onde não respeita a hierarquia de tags.
\- E2- 