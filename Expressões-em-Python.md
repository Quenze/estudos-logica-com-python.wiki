Expressões são combinações válidas de variáveis, constantes e operadores que retornam um resultado após a sua avaliação. Existem três tipos principais de expressões em Python: aritméticas, lógicas e relacionais.

**Expressões Aritméticas:**
<br> Operam sobre valores inteiros ou reais.
<br> Os operadores aritméticos são: + (adição), - (subtração), * (multiplicação), / (divisão), // (parte inteira da divisão), % (resto da divisão) e ** (exponenciação).
<br>A precedência dos operadores é: primeiro **, depois *, /, // e %, e por último + e -.
<br>Parênteses podem ser usados para forçar a avaliação de operadores com menor precedência.
<br> Exemplos:

<br>5 + 3 → Resultado: 8
<br>10 * 2 / 5 → Resultado: 4.0
<br>2 ** 3 + 4 → Resultado: 12
<br>(5 + 3) * 2 → Resultado: 16
<br><Exemplos em código - ex002>

.....................................................................................................................................................................
<br>**Expressões Lógicas:**
<br>São formadas por operadores lógicos: 'or' (ou), 'and' (e) e 'not' (não).
<br>O resultado da avaliação é sempre True (verdadeiro) ou False (falso).
<br>A precedência é: primeiro 'not', depois 'and', e por último 'or'.
<br>Exemplos:

<br><br>True and False → Resultado: False
<br>not (5 == 3) → Resultado: True
<br>(2 > 1) or (3 < 1) → Resultado: True
<br><Exemplos em código - ex003>

.....................................................................................................................................................................
<br>**Expressões Relacionais:**
<br>São usadas para fazer comparações entre expressões.
<br>Os operadores relacionais são: == (igual a), > (maior que), < (menor que), >= (maior ou igual a), <= (menor ou igual a) e != (diferente de).
<br>O resultado da comparação é True se a condição for satisfeita, ou False caso contrário.
<br>Exemplos:

<br><br>5 == 5 → Resultado: True
<br>10 > 5 → Resultado: True
<br>7 <= 6 → Resultado: False
<br>É importante entender a ordem de precedência dos operadores para avaliar corretamente as expressões. Se necessário, é possível usar parênteses para controlar a ordem de avaliação.

<br><br>Lembre-se de que as expressões são fundamentais para realizar cálculos, comparações e testes em Python, tornando-se uma parte essencial na programação com essa linguagem.

<br><br><Exemplos em código - ex001, ex002, ex003>