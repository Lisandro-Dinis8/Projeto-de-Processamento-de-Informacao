##### Respostas ao enunciado

**P1 -** Os dados são elementos que ainda não foram interpretados. A informação é o resultado desse processamento, ou seja, os dados já contextualizados. No BiblioPI, «978-972-0-12345-6» é um dado, mas saber que se trata do ISBN de um livro do repositório já é informação. O conhecimento surge quando integramos modelos, regras e experiência e conseguimos generalizar a partir da informação que já acumulámos.
Quanto ao percurso do documento, comecemos pelo registo. Imaginemos um artigo guardado com o título errado: quem o procurar pelo título correto não o vai encontrar. Para evitar o erro logo à entrada, o registo deve ser validado pelo esquema (por exemplo, com campos obrigatórios e listas de escolha). Se falhar, corrige-se o título o mais depressa possível.
Na codificação, o ficheiro usaria UTF-8, uma norma que converte bytes em letras. Se um texto for escrito numa codificação e lido noutra, acontece o mojibake e os caracteres aparecem trocados, tornando o texto ilegível. Para evitar isto, devemos declarar o UTF-8 em todo o XML e HTML.
No armazenamento, o documento ficaria num SSD. Se este avariasse, perdíamos o ficheiro. Por isso, convém guardar também uma cópia noutro meio, como uma cloud.
Na recuperação, o risco é, ao pesquisar esse artigo, aparecerem demasiados resultados irrelevantes, de outros tipos de documentos. A consequência é a pessoa demorar muito a encontrar o que procura. Ajudaria filtrar a pesquisa pelo tipo de documento.
Em resumo, um título errado logo no registo acaba por afetar a forma como o ficheiro é recuperado.

**P2 -** A linguagem natural é a forma que todos os seres humanos utilizam para se comunicarem, enquanto que a linguagem estruturada é uma linguagem que segue regras sintáticas e semânticas rigorosas, permitindo uma representação mais precisa e uma interpretação fácil para as máquinas, como para os humanos de forma adequada.
Estas diferem destes 5 formas: regras, ambiguidade, expressividade, interpretabilidade por máquina e validação. 
A nível de regras a linguagem natural trata-se de ser implícita, variável e com evolução, enquanto que a estruturada é estável, formal e explícita. A nível da BiblioPI usaria a linguagem estruturada, por esta ser formal, para este caso.
A nível de ambiguidade a linguagem natural é elevada e produtiva ao comunicar com humanas, enquanto que a estruturada é minimizada ou eliminada por desenho. A nível da BiblioPI usaria a linguagem estruturada para a máquina conseguir tomar as decisões automaticamente.
Quanto à expressividade a linguagem natural é alta, enquanto que a formal é apenas alta no domínio formal e baixa fora dele, em que neste caso usaria a linguagem formal para o caso da BiblioPi, para o caso das diversas 
Quanto à interpretabilidade por máquina, a natural está com probabilidade de falha, enquanto que a estruturada faria uma análise automática de um documento, segundo diversas regras, o que faria com que usasse este na Bibliopi.
Por fim, a validação, a natural é dificil e subjetiva enquanto que a estruturada usa diversas formas para conseguir validar, o que faria com que usasse esta para o caso.
(FALTA CENAS)
**P3 -** 



**P4 -** O mapa mental foca em conseguir organizar as nossas ideias, ajudando a memorizar e sintetizar visualmente os temas complexos, sendo uma estrutura livre, tendo partida de uma ideia central com diversas variações hierárquicas, recorrendo a palavras-chave em vez de textos longos, recorrendo a diversas cores, entre outros. Tem um rigor baixo-médio, tendo como foco estudantes e equipas.
O mapa conceptual foca em compreender relações complexas entre conceitos e avaliar a aprendizagem. Tem uma estrutura proposicional com ligações explícitas e rotuladas por verbos ligantes para formar proposições claras. Com rigor médio e tem como foco para ensino e análise.
A ontologia tem como ideia representar conhecimento de forma formal para maquinas, garantindo que os agentes de software usem um vocabulário inequívoco e consigam realizar relações lógicas. É composta por classes, indivíduos, propriedades, axiomas e restrições lógicas, tendo um rigor alto. O respetivo público seria para IA, Web Semântica e cenários de interoperabilidade entre os sistemas.
O RDF é a base da Web Semântica, representando a informação através de uma forma específica para formato sujeito-predicado-objeto. O OWL é uma linguagem construída sobre o RDF para criar ricas ontologias, dando diferentes perfis de expressividade e decidibilidade, permitindo especificar restrições lógicas avançadas. O Dublin Core é um conjunto organizado e adotado de metadados descritivos, sendo útil para repositórios e bibliotecas digitais. O Schema.org é um vocabulário colaborativo usado para anotar páginas web com significado semântico através de tipos fixos. É consumido pelos motores de pesquisa para apresentar resultados ricos, melhorando a interpretação das páginas pelos crawlers.

**P5 -** Os metadados são definidos como sobredados que permitem descrever, identificar, gerir e recuperar documentos e objetos. Dividem-se em três categorias principais: os metadados descritivos, sendo que estes descreve o conteúdo para análises de pesquisa. Incluem elementos como título, autor, resumo, palavras-chave e datas; os metadados estruturais explicam o funcionamento interno do documento e as suas relações com outros elementos. Os metadados administrativos servem para a gestão do ficheiro, abrangendo aspetos como direitos de autor, licenças, formatos, tamanho, software de criação, entre outros. 
Quanto às funções das marcas, a estrutura define a organização lógica do documento, como títulos e capítulos, a forma ou apresentação define a forma de como controlamos o aspeto visual do texto, exemplo: negrito ou itálico, e a semântica acrescenta significado ao conteúdo marcado, identificando elementos específicos como autor, data ou local.
Ao nível da diferença entre a marcação estruturada e não estruturada, a estruturada linguagens como por exemplo SGML, XML e HTML tem de seguir regras formais, permitindo verificar a validade dos documentos e asseguram a segurança no tratamento automático por sistemas. Já a marcação não estruturada é mais focada para documentação .md ou RTF, mais focada para a escrita humana, não garantindo uma interpretação uniforme por parte das máquinas.

**P6 -** O ASCII trata-se de ser um padrão que utiliza 7 bits apenas para o alfabeto inglês, dígitos e pontuação, não suportando acentos. O ISO-8859-1 trata-se de ser uma extensão com suporte até 8 bits que consegue adicionar acentos europeus ocidentais, mas exclui alfabetos como grego, cirílico, árabe ou CJK. O Unicode trata-se ser um padrão universal que identifica cada símbolo do mundo através de um code point único. O UTF-8 é outro padrão que permite armazenar Unicode em 1 a 4 bytes, sendo com+atível com ASCII no primeiro byte, sendo eficiente para texto latino e sendo o padrão atual da Web e em APIs.
O mojibake acontece quando um texto é gravado numa codificação e lido noutra, sendo tipicamente gravado em UTF-8 e interpretado como ISO-8859-1, trocando os caracteres especiais.
Para prevenir-se do Mojibake, deve-se garantir UTF-8 em toda a cadeia, sendo que para o HTML devemos declarar o seguinte: `<meta charset="UTF-8">`, já no XML incluir o <encoding="UTF-8"> na primeira linha `(<?xml version="1.0" encoding="UTF-8">)`. O JSON suporta unicode e utiliza UTF-8 por norma, exigindo consistência no servidor e na base de dados.

**P7 -** Um XML bem formado cumpre apenas as regras sintáticas básicas (um único elemento raiz, tags bem fechadas e aninhadas, atributos entre aspas e caracteres especiais escapados). O XML válido, além de bem formado, obedece às regras de um esquema (DTD ou XSD) quanto a elementos, tipos de dados, ordem e cardinalidade.
O XML foi criado para conseguir superar as limitações do DTD pelas seguintes razões:
Tipificação de dados: o XSD permite definir tipos de dados rigorosos (como por exemplo, inteiros, booleanos, etc.); Integração com namespaces: O DTD possui suporte limitado a namespaces, já o XSD integra-se inteiramente com os mesmos; a nível da sintaxe em XML, o XSD é propriamente um documento XML, permitindo utilizar as mesmas ferramentas XML para o processar e validar; e o XSD possui maior controlo estrutural, oferecendo um controlo mais detalhado sobre a estrutura, cardinalidade, ordem dos elementos e restrições de conteúdo.
A nível dos namespaces, os mesmos servem para evitar conflitos de nomes quando se combinam com documentos XML ou misturando vocabulários provenientes de diferentes fontes, associando elementos a URL únicos.
A nível dos critérios para escolher entre o XML e JSON são: verbosidade e leveza, uma vez que o XML possui alta verbosidade enquanto JSON é o oposto; em relação aos tipos de dados nativos, no XML os dados são tratados como texto, enquanto que o JSON suporta os diferentes tipos propostos, e, quanto a funcionalidades e contexto de uso, o XML oferece namespaces, atributos e marcação mista, enquanto que o JSON não oferece nada disto.

**P8 -** A compressão sem perdas remove as redundâncias e permite a reconstrução do ficheiro exato até ao bit original (usada em texto, código e dados), já a compreesão com perdas elimina detalhes impercetíveis aos sentidos humanos, gerando uma reconstrução aproximada.
Quanto à entropia, esta define o limite teórico mínimo de bits por símbolo. O comprimento médio do código de Huffman cumpre sempre a relação H <= L <= H +1, nunca ficando abaixo da entropia, ficando a menos de 1 bit acima dela, ou seja, quanto mais próximo a entropia estiver do comprimento médio, maior é a eficiência.
A nível da codificação Run-Length Encoding, esta aumenta o tamanho dos dados sempre que a sequência apresenta poucas ou nenhumas repetições consecutivas, porque cada símbolo isolado passa a ser guardado como um par podendo chegar a duplicar o ficheiro no pior caso. Por isso é que acaba por ser muito eficaz em imagens simples com grandes áreas uniformes, mas tende a expandir fotografias de tom contínuo ou de texto comum. Para evitar este tipo de problema, recorre-se a variantes como a RLE seletiva ou outros símbolos, que aplicam a compressão apenas onde existem repetições vantajosas.



**P9 -**



**P10 -**



**P11 -**


