# Relatório de Validação XML e XSD - Repositório BiblioPI

## 1. Ferramenta Utilizada
* Para proceder à validação dos ficheiros na pasta de testes, recorreu-se ao uso da extensão do VSCode "XML" do autor Red Hat, na versão 0.30.0
* Como garantia da veracidade das verificações, foi usado também um validador *Online* (https://xml-validator.com/), que permite a submissão dos ficheiros XSD, esta ferramenta recebe o ficheiro XML e verifica contra o/os XSD submetidos

## 2. Validação do Catálogo Principal (`catalogo.xml`)
* Ao validar o ficheiro `catalogo.xml` contra os ficheiros `dc_subset.xsd`, `catalogo.xsd` e `adm.xsd` obteve-se um resultado favorável onde foi determinado como válido em ambos os métodos de validação.

![Validação com sucesso do catalogo.xml através do VSCode com a extensão](../evidencias/validacao_catalogo_valido.png)
![Validação com sucesso do catalogo.xml através do Validador Online](../evidencias/validacao_online_catalogo_valido.png)

# 3. Testes de Bem-Formatação (`testes/nao_bem_formado.xml`)
* Ao validar o ficheiro `nao_bem_formado.xml` contra os ficheiros `dc_subset.xsd`, `catalogo.xsd` e `adm.xsd` obteve-se um resultado não favorável onde foi determinado como inválido na validação *online* com uma totalidade de 4 erros.

![Validação falhada do nao_bem_formado.xml através do Validador Online](../evidencias/validacao_online_nao_bem_formado.png)

## Mensagens de Erro Obtidas

* ```E1 - '<termo>' opened on line 23 is never closed — '</dc:description>' was found instead. The XML itself is not well-formed. not-well-formed```
* ```E2 - '<description>' opened on line 22 is never closed — '</termo>' was found instead. The XML itself is not well-formed. not-well-formed```
* ```E3 - '<numPaginas>' opened on line 58 is never closed — '</numpaginas>' was found instead. The XML itself is not well-formed. not-well-formed```
* ```E4 - xmlParseEntityRef: no name```

\- **E1 -** No primeiro livro do catálogo, a tag ``<termo>`` (utilizada para destacar conceitos-chave de cibersegurança no meio da descrição e ligar os namespaces **Dublin Core** e principal) é aberta dentro de ``<dc:description>``, mas não é encerrada antes do fecho da *tag* mãe (``</dc:description>``). Como a sintaxe XML exige que as etiquetas fechem pela ordem inversa à da sua abertura, este cruzamento quebra a hierarquia do ficheiro. A correção passa por fechar ``</termo>`` antes de ``</dc:description>``.<br>

\- **E2 -** Este segundo alerta resulta diretamente do problema anterior. Ao encontrar um ``</termo>`` solto depois de ``<dc:description>`` já ter sido encerrada, o *parser* interpreta que a descrição ficou mal fechada. Assim que a ordem de fecho em E1 é corrigida, este aviso desaparece automaticamente.<br>

\- **E3 -** No registo do segundo livro, a etiqueta ``<numPaginas>`` é aberta com "P" maiúsculo, mas é fechada como ``</numpaginas>``, totalmente em minúsculas. Ao contrário do HTML, o XML distingue maiúsculas de minúsculas (case-sensitive), pelo que não reconhece as duas tags como pertencendo ao mesmo elemento. Basta uniformizar a etiqueta de fecho para ``</numPaginas>``.<br>

\- **E4 -** No artigo sobre ransomware, o nome da revista ``IEEE Security & Privacy`` inclui o símbolo ``&`` diretamente no texto. Em XML, o caracter ``&`` é reservado para iniciar referências de entidades (como ``&amp;`` ou ``&lt;``), deixando o *parser* à procura de um nome de entidade inexistente (``xmlParseEntityRef: no name``). Para resolver a falha, substitui-se o ``&`` pela entidade ``&amp;``.

# 4. Testes de Validade XSD (`testes/catalogo_invalido.xml`)
* Ao validar o ficheiro `catalogo_invalido.xml` contra os ficheiros `dc_subset.xsd`, `catalogo.xsd` e `adm.xsd` obteve-se um resultado não favorável onde foi determinado como inválido na validação *online* com uma totalidade de 8 erros.

![Validação falhada do catalogo_invalido.xml através do Validador Online](../evidencias/validacao_online_catalogo_invalido.png)

## Mensagens de Erro Obtidas

* ```E1 - Element '{http://ispgaya.pt/pi/bibliopi}documento', attribute 'colecao': The value 'ArquivoHistorico' does not match the fixed value constraint 'Geral'.```
* ```E2 - Element '{http://ispgaya.pt/pi/bibliopi}numPaginas': [facet 'maxInclusive'] The value '8500' is greater than the maximum value allowed ('5000').```
* ```E3 - Element '{http://ispgaya.pt/pi/bibliopi}editora': [facet 'minLength'] The value has a length of '1'; this underruns the allowed minimum length of '2'.```
* ```E4 - The value 'DOI-INVALIDO-2020' in element 'doi' doesn't satisfy the required pattern: 10\.\d{4,9}/[-._;()/:A-Za-z0-9]+. facet-violation```
* ```E5 - The value 'Pós-Doutoramento' in element 'grau' isn't one of the allowed values: Licenciatura, Mestrado, Doutoramento. facet-violation```
* ```E6 - The value 'abc12345' in element 'hashSHA256' doesn't satisfy the required pattern: [a-fA-F0-9]{64}. facet-violation```
* ```E7 - Element '{http://ispgaya.pt/pi/bibliopi}tamanhoMB': [facet 'totalDigits'] The value '5120.1234' has more digits than are allowed ('7').```
* ```E8 - Element '{http://ispgaya.pt/pi/bibliopi}tamanhoMB': [facet 'fractionDigits'] The value '5120.1234' has more fractional digits than are allowed ('2').```

\- **E1 —** Neste registo, a sintaxe XML está bem-formada, mas foi atribuído o valor ``colecao="ArquivoHistorico"`` ao documento. Contudo, o esquema ``catalogo.xsd`` define que o atributo ``colecao`` possui o valor fixo ``Geral`` (``fixed="Geral"``), não admitindo alterações. Para tornar o elemento válido, o valor deve ser alterado para ``Geral`` ou o atributo deve ser omitido, uma vez que é opcional.<br>

\- **E2 —** O livro *Segurança em Redes Informáticas* apresenta **8500** páginas, mas o esquema restringe as obras a um máximo de **5000** páginas (``xs:maxInclusive="5000"``). Reduzindo o valor para um número dentro desse limite (como as **420** páginas reais), o erro fica resolvido.<br>

\- **E3 —** Na tag ``<editora>``, surge apenas a letra ``"A"``. Como o tipo ``editoraType`` no XSD exige um comprimento mínimo de **2** carateres (``xs:minLength="2"``) para evitar siglas incompletas, o validador rejeita o registo. A correção consiste em preencher o nome completo da editora (``Almedina``).<br>

\- **E4 —** No campo ``<doi>`` deste artigo, encontra-se o texto genérico ``"DOI-INVALIDO-2020"``. O esquema obriga a que qualquer DOI siga o formato internacional oficial através de uma expressão regular (``10\.\d{4,9}/...``), pelo que a solução passa por inserir um identificador válido iniciado por **10**. (por exemplo, **10.14195/2182-9853_20_5**).<br>

\- **E5 —** Esta tese encontra-se classificada com o grau ``"Pós-Doutoramento"``, mas o ``catalogo.xsd`` restringe o elemento ``<grau>`` a uma lista fechada (``xs:enumeration``) que apenas aceita **Licenciatura, Mestrado ou Doutoramento**. Ao alterar o valor para **Mestrado**, o documento passa na validação.<br>

\- **E6 —** Na secção administrativa (``adm:gestao``) deste *dataset*, consta uma assinatura ``<adm:hashSHA256>`` demasiado curta (``"abc12345"``). Como o esquema ``adm.xsd`` exige que o *hash* contenha exatamente **64 carateres hexadecimais** (``[a-fA-F0-9]{64}``), é necessário fornecer uma assinatura **SHA-256** completa.<br>

\- **E7 —** No tamanho do *dataset* CIC-IDS2017, está registado o valor ``5120.1234`` MB, o que diz respeito a **8 dígitos** no total. Como o tipo ``tamanhoMBType`` permite no máximo **7 algarismos significativos** (``xs:totalDigits="7"``), o validador assinala o excesso de dígitos. Arredondando o valor para ``5120.00``, o limite imposto é cumprido.<br>

\- **E8 —** Este último aviso é provocado pelo mesmo valor ``5120.1234`` do erro anterior, mas devido a uma segunda restrição: o esquema limita igualmente o número de casas decimais a apenas **2** (``xs:fractionDigits="2"``), enquanto o valor inserido possui **4**. Ao ajustar o número para ``5120.00``, ambos os erros ficam resolvidos em simultâneo.