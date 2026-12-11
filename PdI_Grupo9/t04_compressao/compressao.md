Nesta parte do enunciado foi pedido que se aplicasse a compressão de Huffman à seguinte cadeia de caracteres: A_BIBLIOTECA_DIGITAL_DO_ISPGAYA (31 caracteres, 14 símbolos distintos). O símbolo _ representa o separador (espaço) entre as palavras.

### 1. Tabela de frequências, entropia e códigos

|Símbolo|Freq.|p(s)|I(s) = −log₂ p|Freq. × I(s)|Código|Comp.|
|---|---|---|---|---|---|---|
|A|5|0,1613|2,6323|13,1613|110|3|
|I|5|0,1613|2,6323|13,1613|111|3|
|_|4|0,1290|2,9542|11,8168|010|3|
|B|2|0,0645|3,9542|7,9084|0011|4|
|D|2|0,0645|3,9542|7,9084|0110|4|
|G|2|0,0645|3,9542|7,9084|0111|4|
|L|2|0,0645|3,9542|7,9084|1000|4|
|O|2|0,0645|3,9542|7,9084|1001|4|
|T|2|0,0645|3,9542|7,9084|1010|4|
|C|1|0,0323|4,9542|4,9542|10110|5|
|E|1|0,0323|4,9542|4,9542|10111|5|
|P|1|0,0323|4,9542|4,9542|0000|4|
|S|1|0,0323|4,9542|4,9542|0001|4|
|Y|1|0,0323|4,9542|4,9542|0010|4|
|**Total**|**31**|**1**||**110,3608**|||

- **Entropia por símbolo:** H = Σ p·log₂(1/p) ≈ **3,5600 bit/símbolo**
- **Entropia total:** H × 31 ≈ **110,36 bit**
- **Comprimento médio do código:** L = 112 / 31 ≈ **3,6129 bit/símbolo**

Os códigos formam um código de prefixo: nenhum código é prefixo de outro, porque todos correspondem a folhas da árvore de Huffman.

#### Árvore de Huffman

**Passo 1**

|A|B|C|D|E|G|I|L|O|P|S|T|Y|_|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|5|2|1|2|1|2|5|2|2|1|1|2|1|4|

**Passo 2**

|C|E|P|S|Y|B|D|G|L|O|T|_|A|I|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|1|1|1|1|2|2|2|2|2|2|4|5|5|

**Passo 3**

|P|S|Y|B|D|G|L|O|T|CE|_|A|I|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|1|1|2|2|2|2|2|2|2|4|5|5|

**Passo 4**

|Y|B|D|G|L|O|T|CE|PS|_|A|I|
|---|---|---|---|---|---|---|---|---|---|---|---|
|1|2|2|2|2|2|2|2|2|4|5|5|

**Passo 5**

|D|G|L|O|T|CE|PS|YB|_|A|I|
|---|---|---|---|---|---|---|---|---|---|---|
|2|2|2|2|2|2|2|3|4|5|5|

**Passo 6**

|L|O|T|CE|PS|YB|_|DG|A|I|
|---|---|---|---|---|---|---|---|---|---|
|2|2|2|2|2|3|4|4|5|5|

**Passo 7**

|T|CE|PS|YB|_|DG|LO|A|I|
|---|---|---|---|---|---|---|---|---|
|2|2|2|3|4|4|4|5|5|

**Passo 8**

|PS|YB|_|DG|LO|TCE|A|I|
|---|---|---|---|---|---|---|---|
|2|3|4|4|4|4|5|5|

**Passo 9**

|_|DG|LO|TCE|A|I|PSYB|
|---|---|---|---|---|---|---|
|4|4|4|4|5|5|5|

**Passo 10**

|LO|TCE|A|I|PSYB|_DG|
|---|---|---|---|---|---|
|4|4|5|5|5|8|

**Passo 11**

|A|I|PSYB|_DG|LOTCE|
|---|---|---|---|---|
|5|5|5|8|8|

**Passo 12**

|PSYB|_DG|LOTCE|AI|
|---|---|---|---|
|5|8|8|10|

**Passo 13**

|LOTCE|AI|PSYB_DG|
|---|---|---|
|8|10|13|

**Passo 14**

|PSYB_DG|LOTCEAI|
|---|---|
|13|18|

**Passo 15**

|PSYB_DGLOTCEAI|
|---|
|31|
Árvore De Huffman Finalizada:

![Arvore](../evidencias/arvore_huffman.png)
### 2. Cadeia codificada

1100100011111001110001111001101010111101101100100110111011111110101101000010011010010101110001000001111100010110

Comprimento: 112 bits

### 3. Métricas

Para o tamanho original foram considerados dois casos de comparação:

- **Caso 1 – ASCII:** 8 bits por carácter → 31 × 8 = 248 bits
- **Caso 2 – Código de comprimento fixo:** ⌈log₂ 14⌉ = 4 bits por símbolo → 31 × 4 = 124 bits

O tamanho comprimido (Huffman, sem tabela) é de 112 bits.

|Métrica|Caso 1 (ASCII, 248 b)|Caso 2 (fixo 4 b, 124 b)|
|---|---|---|
|Tamanho original (bits)|248|124|
|Tamanho comprimido (bits)|112|112|
|Eficiência H/L|98,54 %|98,54 %|
|Razão de compressão (orig ÷ comp)|2,2143|1,1071|
|Taxa de compressão (comp ÷ orig × 100)|45,16 %|90,32 %|
|Ganho percentual (1 − comp ÷ orig) × 100|54,84 %|9,68 %|

A eficiência é H/L = 3,5600 / 3,6129 = 0,9854. A redundância, L − H, é de aproximadamente 0,053 bit/símbolo.

#### 3.1. Ganho incluindo o custo da tabela de códigos

O descodificador precisa de conhecer a tabela, por isso esta tem de ser guardada junto da mensagem.

**Hipótese A (principal):** por cada símbolo guardam-se o próprio símbolo em ASCII (8 bits) e o respetivo código (tantos bits quantos o seu comprimento). Custo = Σ (8 + len) = 14 × 8 + 55 = **167 bits**. Os 55 bits de códigos são a soma dos comprimentos da tabela da secção 1: 3 códigos de 3 bits (9) + 9 códigos de 4 bits (36) + 2 códigos de 5 bits (10).

**Hipótese B (variante canónica):** guarda-se apenas o símbolo (8 bits) e o comprimento do código (3 bits, já que o máximo é 5), e os códigos são reconstruídos de forma canónica. Custo = 14 × 11 = **154 bits**.

|Cenário|Comprimido + tabela|Ganho vs 248 b|Ganho vs 124 b|
|---|---|---|---|
|Sem tabela|112|+54,84 %|+9,68 %|
|Hipótese A (167 b)|279|−12,50 %|−125,00 %|
|Hipótese B (154 b)|266|−7,26 %|−114,52 %|

### 4. Interpretação dos resultados

- **O código é quase ótimo.** L = 3,61 está muito perto do limite teórico H = 3,56 (eficiência de 98,5 %). Isto confirma o teorema de Shannon: nenhum código de prefixo consegue ficar abaixo da entropia, e Huffman garante H ≤ L < H + 1.
- **O ganho depende do ponto de comparação.** Face ao ASCII (8 bits) poupamos 54,8 %, mas face a um código fixo de 4 bits só poupamos 9,7 %. Isto acontece porque a distribuição é pouco desigual: são 14 símbolos com frequências entre 1 e 5. O Huffman rende mais quando há símbolos muito dominantes.
- **Em mensagens curtas, a tabela anula o ganho.** Com apenas 31 caracteres, guardar a tabela (154 a 167 bits) custa mais do que a própria mensagem comprimida (112 bits), e o ficheiro final fica maior do que o original. Este custo fixo só se dilui em textos longos, onde a tabela é pequena face aos dados. Como alternativas, podemos usar uma tabela partilhada (previamente conhecida pelo emissor e pelo recetor) ou uma codificação adaptativa.
- **O Huffman é uma compressão sem perdas.** A descodificação devolve exatamente a cadeia original e sem ambiguidade, graças à propriedade do prefixo.
- **Limitação:** o Huffman usa um número inteiro de bits por símbolo. Quando as probabilidades não são potências de ½ (como acontece aqui), perde-se um pouco face à entropia, e a codificação aritmética aproxima-se mais desse limite.

### 5. Compressão com perdas em recursos multimédia do BiblioPI

Na biblioteca digital, o texto dos catálogos e dos metadados exige compressão sem perdas (como o Huffman, que está presente em formatos como ZIP/DEFLATE e PNG). Já os recursos multimédia toleram perdas, porque a perceção humana não distingue parte da informação descartada. Os valores abaixo são ordens de grandeza típicas e variam com o conteúdo e com as definições usadas.

|Formato|Recurso no BiblioPI (exemplos)|O que é descartado|Redução típica|
|---|---|---|---|
|**JPEG**|Capas de livros, fotografias de exemplares, páginas digitalizadas de obras raras|Detalhe de alta frequência espacial e de cor (DCT + quantização)|cerca de 5× a 20× face à imagem bruta|
|**MP3**|Audiolivros, gravações de conferências e palestras na biblioteca|Sons inaudíveis ou mascarados (modelo psicoacústico)|cerca de 10× face ao áudio PCM (CD, 1411 kbit/s → 128 a 192 kbit/s)|
|**MP4 (H.264/H.265)**|Vídeos de apresentações de livros, tutoriais de utilização, sessões gravadas|Redundância temporal entre fotogramas e detalhe visual fino|cerca de 50× a 200× face ao vídeo bruto|

**Pontos a considerar:**

- **Documentos de arquivo e preservação:** as digitalizações de obras raras devem ser guardadas num formato sem perdas (por exemplo, PNG ou TIFF) como cópia-mestre, gerando-se o JPEG apenas para consulta online.
- **Compromisso entre qualidade e espaço:** débitos mais baixos poupam armazenamento e largura de banda aos utilizadores, à custa de artefactos (blocos no JPEG, som "metálico" no MP3, esbatimento no MP4).
- **As perdas não são reversíveis:** recomprimir um ficheiro já comprimido degrada-o ainda mais, por isso convém converter sempre a partir da cópia original.
- **O Huffman continua presente:** mesmo nos formatos com perdas, a última fase usa codificação entrópica (Huffman no JPEG e no MP3). Ou seja, as perdas ocorrem antes, e o Huffman comprime sem perdas o que sobra.