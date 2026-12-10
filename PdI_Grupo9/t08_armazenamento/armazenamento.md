Para esta parte do trabalho irei separar a minha proposta em cinco blocos essenciais:

#### Arquitetura de armazenamento segundo a hierarquia de memória e os 6 critérios
Uma vez que iremos trabalhar com várias exigências neste repositório, proponho que exista uma arquitetura híbrida em camadas, alinhada com a hierarquia da memória e o compromisso entre a velocidade, capacidade e o custo por gigabyte.

Para a camada volátil, uma vez que estamos a trabalhar com memórias para processamentos de pedidos, caches de consultas, entre outras, com foco em oferecer um acesso imediato, mas com custo elevado de GB proponho o uso da memória RAM.

Para os metadados e Base de Dados Operacional, proponho o uso de duas memórias: o NVMe ou o SSD, visto que ambas as tecnologias são boas para isso. O NVMe possui uma interface PCIe otimizada para flash com baixa latência e o SSD garante respostas rápidas em operações transacionais de leitura e escrita.

Para os ficheiros ativos do repositório recomendo o uso destes dois tipos de memórias: o SSD e o Cloud Object Storage. O SSD ficaria com os documentos mais acedidos, já a Cloud poderia ser util para as grandes quantidades de volumes estáticos (Ex: ficheiros multimédia).

E por fim, para os arquivos de longo prazo recomendaria uma combinação entre a Fita LTO e Glaciares Cloud, porque os documentos históricos ou raramente acedidos transitam para um armazenamento terciário, neste caso a fita LTO, uma vez que esta possui uma densidade elevada, baixo custo energético em repouso e a possibilidade de cópia offline) complementada por classes frias na cloud.

**Comparação dos modelos de** **Cloud Storage** **:**

- **Object Storage** **:** Endereça objetos por chave em _buckets_ com metadados associados; é a melhor escolha na _cloud_ para os ficheiros do BiblioPI e arquivo frio.
- **Block Storage** **:** Liga volumes por blocos diretamente a máquinas virtuais; adequado se a base de dados correr na _cloud_.
- **File Storage** **:** Oferece sistemas de ficheiros partilhados em rede.

**Fundamentação pelos 6 critérios**:

1. **Segurança:** Encriptação em repouso e em trânsito, controlo rigoroso de acessos e classificação de sensibilidade (`publico`, `interno`, `restrito`, `confidencial`) alinhada com o catálogo.
2. **Custo:** Otimizado ao reservar NVMe/SSD apenas para metadados/índices e mover grandes volumes e arquivo frio para HDD, fita LTO e políticas de ciclo de vida (_lifetimes_) na _cloud_, acautelando custos de _restore_ e rehidratação.
3. **Acessibilidade:** Disponibilidade 24/7 para utilizadores autorizados localizarem e descarregarem documentos com baixa latência nos conteúdos ativos.
4. **Durabilidade:** Fita LTO para retenção prolongada e _object storage_ com elevada durabilidade e verificação de integridade por _hash_ SHA-256.
5. **Conformidade:** Cumprimento do RGPD para dados pessoais de utilizadores e respeito pelos prazos legais de arquivo e retenção.
6. **Soberania:** Seleção de regiões _cloud_ dentro da União Europeia e manutenção de cópias locais em território nacional para evitar dependência total (_lock-in_) e garantir controlo jurisdicional.


#### Nível de RAID e porque não substitui o backup
- **Nível de RAID escolhido:** **RAID 1** (espelhamento, 50% de capacidade útil) para o sistema operativo, **RAID 10** (espelhamento + divisão) para a base de dados operacional de metadados pelo máximo desempenho e alta fiabilidade, e **RAID 5** (paridade distribuída, mínimo 3 discos) para o servidor de ficheiros pelo equilíbrio entre capacidade e redundância.
- **Porque não substitui o backup:** O RAID garante **disponibilidade física** contra a avaria de um disco, mas não protege contra erros humanos nem ciberataques. Se um utilizador apagar uma pasta acidentalmente, se houver corrupção lógica ou se o servidor for infetado por _ransomware_, a eliminação ou encriptação é **replicada instantaneamente** para todos os discos do RAID, não permitindo restaurar um estado anterior.

#### Sistema de Ficheiros e Metadados

- **Escolha:** **ext4** para o servidor principal em Linux (padrão robusto em servidores, com suporte a _journal_ e bom desempenho para bases de dados mediante alinhamento de blocos), destacando que o **NTFS** seria a alternativa em ambiente Windows por oferecer MFT (_Master File Table_), ACL granulares, encriptação EFS, compressão e _snapshots_ via _Volume Shadow Copy_.
- **Metadados oferecidos pelo sistema de ficheiros:** O sistema gere a mediação entre ficheiros/pastas e blocos físicos através de estruturas como _inodes_ (em `ext4`) ou MFT (em `NTFS`), mantendo um _journal_ (diário) para recuperação após _crash_, permissões de acesso, atributos alargados, tamanho, datas e formato. Estes complementam os metadados do catálogo do BiblioPI (descritivos, estruturais e administrativos).

#### Tabela Comparativa de Modelos de Bases de Dados:

| Modelo          | Características Principais                                                                     | Exemplos              | Parte do BiblioPI onde se aplica melhor                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Relacional**  | Tabelas, linhas, colunas, chaves primárias/estrangeiras, integridade referencial (ACID) e SQL. | PostgreSQL, MySQL     | **Utilizadores, requisições/empréstimos e governação de acessos**, onde a estrutura rígida e a consistência transacional são obrigatórias. |
| **Documental**  | Documentos JSON/BSON em coleções com flexibilidade de esquema.                                 | MongoDB, CouchDB      | **Catálogo de documentos** (`catalogo.json`), pois os campos específicos variam por tipo (`livro`, `artigo`, `tese`, `multimedia`).        |
| **Chave-Valor** | Pares `key → value` em memória de acesso ultrarrápido.                                         | Redis, DynamoDB       | **Sessões temporárias de utilizadores**, _tokens_ e _cache_ de pesquisas frequentes.                                                       |
| **Grafo**       | Nós e arestas com propriedades para modelar relações complexas.                                | Neo4j, Amazon Neptune | **Rede de relações semânticas** (`relacoes`: _complementa_, _suporta_, _fundamenta_, _cita_) entre documentos, autores e assuntos.         |

## Esquema Relacional (Tabelas Markdown) e Consultas sem SQL

#### 1. UTILIZADOR

| Coluna | Tipo | Chave / Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_utilizador` | Texto (`USR-XXXX`) | PK, Não Nulo | Identificador único do utilizador |
| `nome` | Texto | Não Nulo | Nome completo |
| `email` | Texto | Único, Não Nulo | Email institucional |
| `perfil` | Texto | Não Nulo | `estudante`, `docente` ou `investigador` |

#### 2. DOCUMENTO

| Coluna | Tipo | Chave / Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_documento` | Texto (`DOC-XXXX`) | PK, Não Nulo | Identificador único (igual ao catálogo XML/JSON) |
| `titulo` | Texto | Não Nulo | Título principal |
| `tipo` | Texto | Não Nulo | `livro`, `artigo`, `tese` ou `multimedia` |
| `nivel_acesso` | Texto | Não Nulo | `publico`, `reservado` ou `restrito` |
| `hash_sha256` | Texto (64 chars) | Único, Não Nulo | Assinatura de integridade do ficheiro |

#### 3. AUTOR

| Coluna | Tipo | Chave / Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_autor` | Inteiro | PK, Não Nulo | Identificador único do autor |
| `nome_autor` | Texto | Não Nulo | Nome do autor ou entidade |

#### 4. DOCUMENTO_AUTOR (associação N:N)

| Coluna | Tipo | Chave / Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_documento` | Texto (`DOC-XXXX`) | PK, FK → `DOCUMENTO` | Referência ao documento |
| `id_autor` | Inteiro | PK, FK → `AUTOR` | Referência ao autor |

#### 5. REQUISICAO

| Coluna | Tipo | Chave / Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id_requisicao` | Inteiro | PK, Não Nulo | Identificador da requisição |
| `id_utilizador` | Texto (`USR-XXXX`) | FK → `UTILIZADOR` | Utilizador que efetuou o pedido |
| `id_documento` | Texto (`DOC-XXXX`) | FK → `DOCUMENTO` | Documento requisitado |
| `data_pedido` | Data | Não Nulo | Data da submissão |
| `estado` | Texto | Não Nulo | `pendente`, `aprovada` ou `devolvida` |

#### Consultas em Linguagem Natural Estruturada:
- **Listar os documentos de um autor específico:** Localizar o registo pretendido na tabela `AUTOR` pelo campo `nome_autor`, cruzar com `DOCUMENTO_AUTOR` através da chave `id_autor` e obter em `DOCUMENTO` o `id_documento`, `titulo`, `tipo` e `nivel_acesso` correspondentes.
- **Consultar o histórico de requisições de um utilizador:** Filtrar a tabela `UTILIZADOR` pelo `email`, associar os registos correspondentes em `REQUISICAO` através de `id_utilizador` e cruzar com `DOCUMENTO` via `id_documento` para apresentar o `titulo`, a `data_pedido` e o `estado`.
- **Identificar documentos restritos com requisição ativa:** Filtrar na tabela `REQUISICAO` os registos cujo `estado` seja `aprovada`, cruzar com `DOCUMENTO` por `id_documento` filtrando `nivel_acesso` igual a `restrito`, e associar os dados do requisitante em `UTILIZADOR` através de `id_utilizador`.