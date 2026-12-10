Para esta parte do trabalho irei separar a minha proposta em cinco blocos essenciais:

#### Arquitetura de armazenamento segundo a hierarquia de memória e os 6 critérios
Uma vez que iremos trabalhar com várias exigências neste repositório, proponho que exista uma arquitetura híbrida em camadas, alinhada com a hierarquia da memória e o compromisso entre a velocidade, capacidade e o custo por gigabyte.

Para a camada volátil, uma vez que estamos a trabalhar com memórias para processamentos de pedidos, caches de consultas, entre outras, com foco em oferecer um acesso imediato, mas com custo elevado de GB proponho o uso da memória RAM.

Para os metadados e Base de Dados Operacional, proponho o uso de duas memórias: o NVMe ou o SSD, visto que ambas as tecnologias são boas para isso. O NVMe possui uma interface PCIe otimizada para flash com baixa latência e o SSD garante respostas rápidas em operações transacionais de leitura e escrita.

Para os ficheiros ativos do repositório recomendo o uso destes dois tipos de memórias: o SSD e o Cloud Object Storage. O SSD ficaria com os documentos mais acedidos, já a Cloud poderia ser util para as grandes quantidades de volumes estáticos (Ex: ficheiros multimédia).

E por fim, para os arquivos de longo prazo recomendaria uma combinação entre a Fita LTO e Glaciares Cloud, porque os documentos históricos ou raramente acedidos transitam para um armazenamento terciário, neste caso a fita LTO, uma vez que esta possui uma densidade elevada, baixo custo energético em repouso e a possibilidade de cópia offline) complementada por classes frias na cloud.

**Comparação dos modelos de Cloud Storage:**
- **Object Storage:** Endereça objetos por chave em buckets com metadados asssociados; é a melhor escolha na cloud para os ficheiros do BiblioPi e arquivo frio.
- **Block Storage:** Liga volumes por blocos diretamente a máquinas virtuais; adequado se a base de dados correr na cloud.
- **File Storage:** Oferece sistemas de ficheiros partilhados em rede.

**Fundamentação pelos 6 critérios:**
- Segurança: Encriptação em repouso e em trânsito, controlo rigoroso de acessos e classificação de sensibilidade (publico, interno, restrito, confidencial) alinhada com o catálogo.
- Custo: Otimizado ao reservar NVMe/SSD


#### Nível de RAID e porque não substitui o backup