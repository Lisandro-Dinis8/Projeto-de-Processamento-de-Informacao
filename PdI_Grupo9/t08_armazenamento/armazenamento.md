Para esta parte do trabalho irei separar a minha proposta em cinco blocos essenciais:

#### Arquitetura de armazenamento segundo a hierarquia de memória e os 6 critérios
Para a realização desta parte, deve-se construir uma arquitetura que é híbrida em camadas, visto que nenhuma tecnologia isolada resolve tudo devido ao compromisso entre a velocidade, capacidade e custo por gigabyte. 
A nível de metadados e bases de dados operacionais proponho que usemos a memória NVMe ou SSD, visto que o acesso é aleatório, rápido e de baixa latência).
Para os ficheiros ativos do repositório (como por exemplo, acessar PDFs ou respetivas multimédias) recomendo o SSD para os os ativos mais acedidos ou o HDD/ Cloud Object Storage para grandes volumes estáticos a menor custo por GB.
Por fim, para arquivos de longo prazo recomendo o uso da Fita Magnética LTO ou clouds glaciares, uma vez que possuem elevada capacidade, um custo financeiro mais rápido e uma leitura rara.
