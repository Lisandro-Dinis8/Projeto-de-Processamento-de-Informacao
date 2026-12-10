Para esta parte do trabalho irei separar a minha proposta em cinco blocos essenciais:

#### Arquitetura de armazenamento segundo a hierarquia de memória e os 6 critérios
Para a realização desta parte, deve-se construir uma arquitetura que é híbrida em camadas, visto que nenhuma tecnologia isolada resolve tudo devido ao compromisso entre a velocidade, capacidade e custo por gigabyte. 
Para a volatilidade, o que é mais recomendado é a memória RAM, visto que esta é adequada para o processamento de diversos pedidos, consultas de caches, sessões ativas, etc, tendo como vantagem um oferecimento de acesso ultrarrápido, mas com custo elevado por GB.
A nível de metadados e bases de dados operacionais proponho o uso de dois. Para a BDD e índices de pesquisa, estes devem de residir em NVMe
Para os ficheiros ativos do repositório (como por exemplo, acessar PDFs ou respetivas multimédias) recomendo o SSD para os os ativos mais acedidos ou o HDD/ Cloud Object Storage para grandes volumes estáticos a menor custo por GB.
Por fim, para arquivos de longo prazo recomendo o uso da Fita Magnética LTO ou clouds glaciares, uma vez que possuem elevada capacidade, um custo financeiro mais rápido e uma leitura rara.

notas:
Ao longo desta escolha, fundamenta cada camada face aos **6 critérios**: **segurança, custo, acessibilidade, durabilidade, conformidade (ex.: RGPD) e soberania dos dados**[8]. Nos tipos de _cloud_, distingue: **object storage** (objetos por chave em _buckets_, ideal para ficheiros do BiblioPI e arquivo), **block storage** (volumes ligados a máquinas virtuais, para bases de dados) e **file storage** (sistemas de ficheiros partilhados), sem esquecer os riscos da _cloud_ (_lock-in_, custos de _restore_/rehidratação, latência e soberania)[9].

#### Nível de RAID e porque não substitui o backup