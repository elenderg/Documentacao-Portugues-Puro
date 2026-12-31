# Operadores

## Operadores Aritméticos

A linguagem trabalha com os seguintes operadores aritméticos:

* **mais**
* **menos**
* **vezes**
* **multiplicado por**
* **dividido por**

Você pode utilizar estes operadores em bytes, words, números (inteiros, mistos ou fracionários) e ponteiros.

Exemplos:

`Atribua o byte`` `<mark style="color:blue;">`mais`</mark>` ``32 ao segundo byte.`

`Atribua 50`` `<mark style="color:blue;">`menos`</mark>` ``a word superior para a word inferior.`

`Atribua a altura`` `<mark style="color:blue;">`vezes`</mark>` ``3/4 à nova altura.`

`Atribua o comprimento`` `<mark style="color:blue;">`multiplicado por 2`</mark>` ``ao comprimento.`

`Atribua o comprimento`` `<mark style="color:blue;">`dividido por 2`</mark>` ``ao comprimento.`

`Atribua 1`` `<mark style="color:blue;">`mais`</mark>` ``o deslocamento para o ponteiro.`

Existem também rotinas auxiliares, tais como:

```
Adicione o número para o segundo número.
Subtraia o número desde o segundo número.
Multiplique o número pelo segundo número.
Divida o número pelo segundo número.
```

## Operadores de concatenação de strings

Para concatenar strings você deve utilizar algum dos seguintes operadores de concatenação:

* junto com
* seguido de
* acompanhado de

Exemplos:

`Atribua o nome`` `<mark style="color:blue;">`junto com`</mark>` ``o sobrenome para uma string.`

`Atribua "José "`` `<mark style="color:blue;">`seguido de`</mark>` ``"da Silva" para a string.`

`Atribua "José "`` `<mark style="color:blue;">`acompanhado de`</mark>` ``"da Silva" para a string.`

Todos os operadores de concatenação são completamente equivalentes entre si. O programador dee utilizar aquele que lhe for mais conveniente.

## Operador unário

Português Puro possui dois operadores unários:

* \+
* \-

Esses operadores não funcionam como os sinais de adição e subtração tradicionais. Eles servem apenas para determinar o sinal de um tipo ou variável numérica. Exemplo:

{% code overflow="wrap" lineNumbers="true" %}
```
Atribua 123 para um número denominado número positivo.
Escreva - o número positivo para StdOut. \ Escreve -123
Atribua -456 para um número denominado número negativo.
Escreva - o número negativo para StdOut. \ Escreve +456
Escreva + o número negativo para StdOut. \ Escreve +456
```
{% endcode %}

Da mesma forma, o caractere `/` não funciona como um operador de divisão tradicional, apenas como um separador de frações. Exemplo.

{% code overflow="wrap" lineNumbers="true" %}
```
Atribua 1 para um número denominado numerador.
Atribua 2 para um número denominado denominador.
Atribua o numerador / o denominador para uma fração.
Escreva a fração para StdOut. \ Saída: 1/2
```
{% endcode %}

## Outras operações lógicas

A linguagem não possui nativamente operadores lógicos de conjunção, disjunção, e negação como AND, OR, XOR, NOT, etc.

A linguagem também não possui operadores para deslocamento de bits, como SHL, SHR, etc.

A linguagem também não possui nativamente operadores de comparação para determinar igualdade, desigualdade, maior e menor.

Em vez disso, o programador deve definir manualmente as rotinas e funções para realizar tais operações.&#x20;

### Exemplos de rotinas de operações lógicas:

{% code overflow="wrap" lineNumbers="true" %}
```
Rotina para que se conjuncione logicamente um byte com um segundo byte:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o segundo byte
  Decodifique $8A00. \ mov al,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $2003. \ e [ebx],al

Rotina para que se conjuncione logicamente um byte com um número:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o número
  Decodifique $8B00. \ mov eax,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $2003. \ e [ebx],al

Rotina para que se conjuncione logicamente um número com um segundo número:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o segundo número
  Decodifique $8B00. \ mov eax,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $2103. \ e [ebx],eax

Rotina para que se disjuncione logicamente um byte com um segundo byte:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o segundo byte
  Decodifique $8A00. \ mov al,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $0803. \ ou [ebx],al

Rotina para que se disjuncione logicamente um byte com um número:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o número
  Decodifique $8B00. \ mov eax,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $0803. \ ou [ebx],al

Rotina para que se disjuncione logicamente um número com um segundo número:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o segundo número
  Decodifique $8B00. \ mov eax,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $0903. \ ou [ebx],eax

Rotina para que se disjuncione seletivamente um byte com um segundo byte:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ a segunda byte
  Decodifique $8A00. \ mov al,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $3003. \ xor [ebx],al

Rotina para que se disjuncione seletivamente um byte com um número:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o número
  Decodifique $8B00. \ mov eax,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $3003. \ ou [ebx],al

Rotina para que se disjuncione seletivamente um número com um segundo número:
  Decodifique $8B850C000000. \ mov eax,[ebp+12] \ o segundo número
  Decodifique $8B00. \ mov eax,[eax]
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $3103. \ xor [ebx],eax
```
{% endcode %}

### Exemplos de rotinas de deslocamento de bits:

{% code overflow="wrap" lineNumbers="true" %}
```

Rotina para que se efetue o deslocamento de uns bits para a esquerda em um byte:
  Desloque o byte para a esquerda os bits.

Rotina para que se desloque um byte uns bits para a esquerda;
Rotina para que se desloque um byte para a esquerda uns bits:
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] ; -> salva a quantidade de bits informada (ebp+12) no registrador ecx
  Decodifique $8B09. \ mov ecx,[ecx] ; -> ebp+12 é é o local onde o processador armazena o valor do o 2º argumento da função
  \ebp+8 é o local onde o processador armazena o valor do 1º argumento da função.
  Decodifique $8B8508000000. \ mov eax,[ebp+8] ; -> salva o byte (ebp+8) no registrador eax
  Decodifique $D220. \ shl ptr [eax],ecx ; -> efetua o deslocamento dos bits para a esquerda (comando shl)

Rotina para que se desloque para a direita uns bits em um byte;
Rotina para que se desloque uns bits em um byte para a direita:
  Desloque o byte para a direita os bits.

Rotina para que se desloque um byte para a direita uns bits;
Rotina para que se desloque um byte uns bits para a direita:
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] ; -> salva a quantidade de bits informada (ebp+12) no registrador ecx
  \ ebp+12 é é o local onde o processador armazena o valor do o 2º argumento da função.
  Decodifique $8B09. \ mov ecx,[ecx] ; -> Nessa rotina os "bits" são considerados como um argumento, por isso precisamos do valor do 2º argumento
  Decodifique $8B8508000000. \ mov eax,[ebp+8] ; -> salva o byte (ebp+8) no registrador eax
   \ebp+8 é o local onde o processador armazena o valor do 1º argumento da função.
  Decodifique $D228. \ shr ptr [eax],ecx ; -> efetua o deslocamento dos bits para a direita (comando shr)

Rotina para que se desloque um número uns bits para a esquerda;
Rotina para que se desloque um número para a esquerda uns bits:
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] ; -> salva a quantidade de bits informada (ebp+12) no registrador ecx
  Decodifique $8B09. \ mov ecx,[ecx] ; -> ebp-12 é o 2º parâmetro de uma função. ebp+8 é o 1º parâmetro
  Decodifique $8B8508000000. \ mov eax,[ebp+8] ; -> salva o número (ebp+8) no registrador eax
  Decodifique $D320. \ shl [eax],ecx ; -> efetua o deslocamento do número para a esquerda (comando shl)

Rotina para que se desloque um número  para a direita uns bits;
Rotina para que se desloque um número uns bits para a direita:
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] ; -> salva a quantidade de bits informada (ebp+12) no registrador ecx
  Decodifique $8B09. \ mov ecx,[ecx] ; -> ebp-12 é o 2º parâmetro de uma função. ebp+8 é o 1º parâmetro
  Decodifique $8B8508000000. \ mov eax,[ebp+8] ; -> salva o número (ebp+8) no registrador eax
  Decodifique $D328. \ shr [eax],ecx ; -> efetua o deslocamento do número para a direita (comando shr)

Rotina para que se desloque uma word uns bits para a esquerda;
Rotina para que se desloque uma word para a esquerda uns bits:
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] ; -> salva a quantidade de bits informada (ebp+12) no registrador ecx
  Decodifique $8B09. \ mov ecx,[ecx] ; -> ebp-12 é o 2º parâmetro de uma função. ebp+8 é o 1º parâmetro
  Decodifique $8B8508000000. \ mov eax,[ebp+8] \ salva a word (ebp+8) no registrador eax
  Decodifique $66D320. \ shl word ptr [eax],ecx \ shr word ptr [eax],ecx ; -> efetua o deslocamento dos bits para a esquerda (comando shl)

Rotina para que se desloque uma word  para a direita uns bits;
Rotina para que se desloque uma word uns bits para a direita:
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] ; -> salva a quantidade de bits informada (ebp+12) no registrador ecx
  Decodifique $8B09. \ mov ecx,[ecx] ; -> ebp-12 é o 2º parâmetro de uma função. ebp+8 é o 1º parâmetro
  Decodifique $8B8508000000. \ mov eax,[ebp+8] \ salva a word (ebp+8) no registrador eax
  Decodifique $66D328. \ shr word ptr [eax],ecx ; -> efetua o deslocamento dos bits  para a direita (comando shr)
```
{% endcode %}

### Exemplos de rotinas de comparação de valores:

{% code overflow="wrap" lineNumbers="true" %}
```

Função para que se determine se uma fração é uma segunda fração:
  Preserve a fração.
  Preserve a segunda fração.
  Normalize a fração e a segunda fração.
  Se o numerador desta fração for o numerador desta segunda fração, diga sim.
  Diga não.

Função para que se determine se uma fração é maior que uma segunda fração;
Função para que se determine se uma fração é maior do que uma segunda fração:
  Preserve a fração.
  Preserve a segunda fração.
  Normalize a fração e a segunda fração.
  Se o numerador desta fração for maior do que o numerador desta segunda fração, diga sim.
  Diga não.

Função para que se determine se uma fração é maior ou igual a uma segunda fração;
Função para que se determine se uma fração é maior do que ou igual a uma segunda fração:
  Preserve a fração.
  Preserve a segunda fração.
  Normalize a fração e a segunda fração.
  Se o numerador desta fração for maior do que ou igual ao numerador desta segunda fração, diga sim.
  Diga não.

Função para que se determine se uma fração é menor que uma segunda fração;
Função para que se determine se uma fração é menor do que uma segunda fração:
  Preserve a fração.
  Preserve a segunda fração.
  Normalize a fração e a segunda fração.
  Se o numerador desta fração for menor do que o numerador desta segunda fração, diga sim.
  Diga não.

Função para que se determine se uma fração é menor do que ou igual a uma segunda fração;
Função para que se determine se uma fração é menor que ou igual a uma segunda fração;
Função para que se determine se uma fração é igual ou menor do que uma segunda fração;
Função para que se determine se uma fração é igual ou menor que uma segunda fração;
Função para que se determine se uma fração é menor ou igual a uma segunda fração:
  Preserve a fração.
  Preserve a segunda fração.
  Normalize a fração e a segunda fração.
  Se o numerador desta fração for menor do que ou igual ao numerador desta segunda fração, diga sim.
  Diga não.

Função para que se determine se uma fração é negativa:
  Se o numerador desta fração for menor do que 0, 
    Inverta um sinalizador.
  Se o denominador desta fração for menor do que 0, 
    Inverta o sinalizador.
  \ Diga o sinalizador. \ não funciona mais, pois não agora os balores booleanos são numéricos
  Se o sinalizador estiver ativo, diga sim.
  Diga não.

Função para que se determine se uma fração é um número:
  Se a fração é o número / 1, diga sim.
  Diga não.


Função para que se determine se um byte é um segundo byte:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $8A1B. \ mov bl,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o outro byte
  Decodifique $3A19. \ cmp bl,[ecx]
  Decodifique $0F8406000000. \ je sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um byte é maior que um segundo byte;
Função para que se determine se um byte é maior do que um segundo byte:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $8A1B. \ mov bl,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ a segunda byte
  Decodifique $3A19. \ cmp bl,[ecx]
  Decodifique $0F8706000000. \ ja sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um byte é maior que um número;
Função para que se determine se um byte é maior do que um número:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $0FB61B. \ movzx ebx,byte ptr [ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8F06000000. \ jg sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um byte é maior do que ou igual a um segundo byte;
Função para que se determine se um byte é maior que ou igual a um segundo byte;
Função para que se determine se um byte é maior ou igual a um segundo byte:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $8A1B. \ mov bl,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ a segunda byte
  Decodifique $3A19. \ cmp bl,[ecx]
  Decodifique $0F8306000000. \ ja sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um byte é menor que um segundo byte;
Função para que se determine se um byte é menor do que um segundo byte:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $8A1B. \ mov bl,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ a segunda byte
  Decodifique $3A19. \ cmp bl,[ecx]
  Decodifique $0F8206000000. \ jb sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um byte é menor que um número;
Função para que se determine se um byte é menor do que um número:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $0FB61B. \ movzx ebx,byte ptr [ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8C06000000. \ jl sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um byte é menor do que ou igual a um segundo byte;
Função para que se determine se um byte é menor que ou igual a um segundo byte;
Função para que se determine se um byte é igual ou menor do que um segundo byte;
Função para que se determine se um byte é igual ou menor que um segundo byte;
Função para que se determine se um byte é menor ou igual a um segundo byte:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $8A1B. \ mov bl,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ a segunda byte
  Decodifique $3A19. \ cmp bl,[ecx]
  Decodifique $0F8606000000. \ jbe sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um byte é igual a um número;
Função para que se determine se um byte é um número:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o byte
  Decodifique $0FB61B. \ movzx ebx,byte ptr [ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8406000000. \ je sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um sinalizador é um número;
Função para que se determine se um sinalizador é um segundo sinalizador;
Função para que se determine se um ponteiro é um número;
Função para que se determine se um ponteiro é um segundo ponteiro;
Função para que se determine se um número é igual a um segundo número;
Função para que se determine se um número é um segundo número:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $8B1B. \ mov ebx,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o segundo número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8406000000. \ je sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um ponteiro é maior do que um segundo ponteiro;
Função para que se determine se um número é maior do que um segundo número:
  Decodifique $C7C001000000. \ mov eax,1 \ presume que o número seja maior logo de começo
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $8B1B. \ mov ebx,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o segundo número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8F06000000. \ jg sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um ponteiro é maior do que ou igual a um segundo ponteiro;
Função para que se determine se um ponteiro é maior que ou igual a um segundo ponteiro;
Função para que se determine se um ponteiro é igual ou maior do que um segundo ponteiro;
Função para que se determine se um ponteiro é igual ou maior que um segundo ponteiro;
Função para que se determine se um ponteiro é maior ou igual a um segundo ponteiro;
Função para que se determine se um número é um segundo número ou more;
Função para que se determine se um número é maior do que ou igual a um segundo número;
Função para que se determine se um número é maior que ou igual a um segundo número;
Função para que se determine se um número é igual ou maior do que um segundo número;
Função para que se determine se um número é igual ou maior que um segundo número;
Função para que se determine se um número é maior ou igual a um segundo número:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $8B1B. \ mov ebx,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o segundo número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8D06000000. \ jge sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um ponteiro é menor do que um segundo ponteiro;
Função para que se determine se um ponteiro é menor que um segundo ponteiro;
Função para que se determine se um número é menor que um segundo número;
Função para que se determine se um número é menor do que um segundo número:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $8B1B. \ mov ebx,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o segundo número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8C06000000. \ jl sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

Função para que se determine se um ponteiro é menor do que ou igual a um segundo ponteiro;
Função para que se determine se um ponteiro é menor que ou igual a um segundo ponteiro;
Função para que se determine se um ponteiro é menor ou igual a um segundo ponteiro;
Função para que se determine se um ponteiro é igual ou menor do que um segundo ponteiro;
Função para que se determine se um ponteiro é igual ou menor que um segundo ponteiro;
Função para que se determine se um número é um segundo número ou menos;
Função para que se determine se um número é um segundo número ou menor;
Função para que se determine se um número é menor do que ou igual a um segundo número;
Função para que se determine se um número é menor que ou igual a um segundo número;
Função para que se determine se um número é igual ou menor do que um segundo número;
Função para que se determine se um número é igual ou menor que um segundo número;
Função para que se determine se um número é menor ou igual a um segundo número:
  Decodifique $C7C001000000. \ mov eax,1 \ assume true
  Decodifique $8B9D08000000. \ mov ebx,[ebp+8] \ o número
  Decodifique $8B1B. \ mov ebx,[ebx]
  Decodifique $8B8D0C000000. \ mov ecx,[ebp+12] \ o segundo número
  Decodifique $3B19. \ cmp ebx,[ecx]
  Decodifique $0F8E06000000. \ jle sobre o próximo 1 statement
  Decodifique $C7C000000000. \ mov eax,0 \ now it is false

```
{% endcode %}

Exemplo de rotinas que usam as palavras `e` e `ou` de forma a simular o `AND` e o `OR` de forma simplificada:

{% code overflow="wrap" lineNumbers="true" %}
```
Função para que se determine se um byte está entre um segundo byte e um terceiro byte:
  Se o byte for menor do que o segundo byte, diga não.
  Se o byte for maior do que o terceiro byte, diga não.
  Diga sim.

Função para que se determine se um byte está entre um número e um segundo número:
  Se o byte for menor do que o número, diga não.
  Se o byte for maior do que o segundo número, diga não.
  Diga sim.

Função para que se determine se uma cor e uma segunda cor são transparentes:
  Se a cor não for transparente, diga não.
  Se a segunda cor não for transparente, diga não.
  Diga sim.

Função para que se determine se um número é um segundo número e uma string é uma segunda string:
  Se o número não for o segundo número, diga não.
  Se a string não for a segunda string, diga não.
  Diga sim.

Função para que se determine se um número está entre um segundo número e um terceiro número:
  Se o número for menor do que o segundo número, diga não.
  Se o número for maior do que o terceiro número, diga não.
  Diga sim.

Função para que se determine se um par de números é um número e um segundo número:
  Se o número X deste par de números não for o número, diga não.
  Se o número Y deste par de números não for o segundo número, diga não.
  Diga sim.

Função para que se determine se um byte é um segundo byte ou um terceiro byte:
  Se o byte for o segundo byte, diga sim.
  Se o byte for o terceiro byte, diga sim.
  Diga não.

Função para que se determine se um byte é um número ou um segundo número:
  Se o byte for o número, diga sim.
  Se o byte for o segundo número, diga sim.
  Diga não.

Função para que se determine se a localização atual está em cima ou em baixo de uma caixa:
  Se a localização deste contexto estiver em cima ou em baixo dessa caixa, diga sim.
  Diga não.

Função para que se determine se a localização atual está no lado esquerdo ou no lado direito de uma caixa:
  Se a localização deste contexto estiver no lado esquerdo ou no lado direito dessa caixa, diga sim.
  Diga não.

Função para que se determine se uma localização está em cima ou em baixo de uma caixa:
  Se a localização estiver acima dessa caixa, diga sim.
  Se a localização estiver debaixo dessa caixa, diga sim.
  Diga não.

Função para que se determine se uma localização está para a direita ou para a esquerda de uma caixa;
Função para que se determine se uma localização está para a esquerda ou para a direita de uma caixa;
Função para que se determine se uma localização está no lado direito ou no lado esquerdo de uma caixa;
Função para que se determine se uma localização está no lado esquerdo ou no lado direito de uma caixa:
  Se a localização estiver ao lado esquerdo dessa caixa, diga sim.
  Se a localização estiver ao lado direito dessa caixa, diga sim.
  Diga não.

Função para que se determine se uma string é uma segunda string ou uma terceira string:
  Se a string for a segunda string, diga sim.
  Se a string for a terceira string, diga sim.
  Diga não.

Função para que se determine se estamos em cima ou em baixo de uma caixa:
  Se a coordenada Y desta localização deste contexto for menor do que a coordenada Y1 desta caixa, diga sim.
  Se a coordenada Y desta localização deste contexto for maior do que a coordenada Y2 desta caixa, diga sim.
  Diga não.

Função para que se determine se estamos na esquerda ou na direita de uma caixa;
Função para que se determine se estamos no lado esquerdo ou no lado direito de uma caixa:
  Se a coordenada X desta localização deste contexto for menor do que a coordenada X1 desta caixa, diga sim.
  Se a coordenada X desta localização deste contexto for maior do que a coordenada X2 desta caixa, diga sim.
  Diga não.
```
{% endcode %}
