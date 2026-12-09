Para esta parte do enunciado, foi proposto realizar esta cadeia de sequências, de acordo com a compressão de Huffman: A_BIBLIOTECA_DIGITAL_DO_ISPGAYA (31 caracteres, 14 símbolos distintos). O símbolo _ representa o separador (espaço) entre as palabras.

### 1. Tabela de frequências, entropia e códigos

|Símbolo|Freq.|p(s)|I(s) = −log₂ p|Freq. × I(s)|Código|Comp.|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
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
Deixarei em anexo separado a árvore de Huffman construída à mão, em que pelo qual este mesmo deve ser consultado para o tal.

### 2. Cadeia codificada
1100100011111001110001111001101010111101101100100110111011111110101101000010011010010101110001000001111100010110 

Comprimento: 112 bits

### 3. Métricas
Foram considerados dois casos de compração para o tamanho original:
- **Caso 1 - ASCII:** 8 bits por caracter -> 31 x 8 = 248 bits
- Caso 2 - Código de Comprimento Fixo: (log<sub>2</sub> 14) = 4 bits por símbolo -> 31 x 4 = 124 bits
Tamanho comprimido (Huffman, sem tabela): 112 bits.

|Métrica|Caso 1 (ASCII, 248 b)|Caso 2 (fixo 4 b, 124 b)|
|---|:-:|:-:|
|Tamanho original (bits)|248|124|
|Tamanho comprimido (bits)|112|112|
|Eficiência H/L|98,54 %|98,54 %|
|Razão de compressão (orig ÷ comp)|2,2143|1,1071|
|Taxa de compressão (comp ÷ orig × 100)|45,16 %|90,32 %|
|Ganho percentual (1 − comp ÷ orig) × 100|54,84 %|9,68 %|
A eficiência H/L = 3.5600 / 3.6129 = 0.9854. A redundância é L - H é aprox. 0.053 bit/símbolo.

#### 3.1. Ganho incluindo o custo da tabela de códigos
O descodificador precisa de conhecer a tabela, por isso ela tem de ser guardada junto da mensagem.
**Hipótese A (principal):** por cada símbolo guardam-se o símbolo em ASCII (8 bits) e o seu código (tantos bits quantos o comprimento do código). Custo = Σ (8 + len) = 14 × 8 + 55 = **167 bits**. Os 55 bits de códigos são a soma dos comprimentos da tabela da secção 1: 3 códigos de 3 bits (9) + 9 códigos de 4 bits (36) + 2 códigos de 5 bits (10).
**Hipótese B (variante canónica):** guarda-se só o símbolo (8 bits) e o comprimento do código (3 bits, pois o máximo é 5); os códigos reconstroem-se de forma canónica. Custo = 14 × 11 = **154 bits**.

|Cenário|Comprimido + tabela|Ganho vs 248 b|Ganho vs 124 b|
|---|:-:|:-:|:-:|
|Sem tabela|112|+54,84 %|+9,68 %|
|Hipótese A (167 b)|279|−12,50 %|−125,00 %|
|Hipótese B (154 b)|266|−7,26 %|−114,52 %|
### 4. Interpretação dos resultados
- **O código é quase ótimo.** L = 3,61 está muito perto do limite teórico H = 3,56 (eficiência de 98,5 %). Isto confirma o teorema de Shannon: nenhum código de prefixo pode ficar abaixo da entropia, e Huffman garante H ≤ L < H + 1.
- **O ganho depende do ponto de comparação.** Contra ASCII (8 b) poupamos 54,8 %, mas contra um código fixo de 4 bits só 9,7 %. Isto acontece porque a distribuição é pouco desigual: 14 símbolos com frequências entre 1 e 5. Huffman rende mais quando há símbolos muito dominantes.
- **Para mensagens curtas a tabela anula o ganho.** Com apenas 31 caracteres, guardar a tabela (154 a 167 bits) custa mais do que a própria mensagem comprimida (112 bits), e o ficheiro final fica maior que o original. Este custo fixo só se dilui em textos longos, onde a tabela é pequena face aos dados. Alternativas são usar uma tabela partilhada (previamente conhecida pelo emissor e recetor) ou codificação adaptativa.
- **Huffman é compressão sem perdas.** A descodificação devolve exatamente a cadeia original, sem ambiguidade, graças à propriedade do prefixo.
- **Limitação:** Huffman usa um número inteiro de bits por símbolo. Quando as probabilidades não são potências de ½ (como aqui), perde-se um pouco face à entropia; a codificação aritmética aproxima-se mais do limite.


### 5. Compressão com perdas em recursos multimédia do BiblioPI
Na biblioteca digital, o texto dos catálogos e metadados exige compressão sem perdas (como Huffman, que está presente em formatos como ZIP/DEFLATE e PNG). Já os recursos multimédia toleram perdas, porque a perceção humana não distingue parte da informação descartada. Os valores abaixo são ordens de grandeza típicas e variam com o conteúdo e as definições.

|Formato|Recurso no BiblioPI (exemplos)|O que é descartado|Redução típica|
|---|---|---|---|
|**JPEG**|Capas de livros, fotografias de exemplares, páginas digitalizadas de obras raras|Detalhe de alta frequência espacial e cor (DCT + quantização)|cerca de 5× a 20× face a imagem bruta|
|**MP3**|Audiolivros, gravações de conferências e palestras na biblioteca|Sons inaudíveis ou mascarados (modelo psicoacústico)|cerca de 10× face a áudio PCM (CD, 1411 kbit/s → 128 a 192 kbit/s)|
|**MP4 (H.264/H.265)**|Vídeos de apresentações de livros, tutoriais de utilização, sessões gravadas|Redundância temporal entre fotogramas e detalhe visual fino|cerca de 50× a 200× face a vídeo bruto|


**Pontos a considerar:**
- **Documentos de arquivo e preservação:** digitalizações de obras raras devem ser guardadas num formato sem perdas (por exemplo, PNG ou TIFF) como cópia-mestre, gerando JPEG apenas para consulta online.
- **Compromisso qualidade/espaço:** débitos mais baixos poupam armazenamento e largura de banda para os utilizadores, à custa de artefactos (blocos em JPEG, som "metálico" em MP3, esbatimento em MP4).
- **Perdas não são reversíveis:** recomprimir um ficheiro já comprimido degrada-o ainda mais, por isso convém converter sempre a partir da cópia original.
- **Huffman continua presente:** mesmo nos formatos com perdas, a última fase usa codificação entrópica (Huffman em JPEG e MP3), ou seja, as perdas ocorrem antes e Huffman comprime sem perdas o que resta.
