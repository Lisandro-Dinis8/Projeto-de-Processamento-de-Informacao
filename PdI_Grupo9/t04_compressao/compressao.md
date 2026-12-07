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

