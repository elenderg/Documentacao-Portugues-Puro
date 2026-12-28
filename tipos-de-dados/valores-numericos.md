# Valores numéricos

A linguagem trabalha com os seguintes valores numéricos:

* [Bytes](strings-e-caracteres/#caracteres)
* [Números inteiros;](valores-numericos.md#numeros-inteiros)
* [Números fracionários;](valores-numericos.md#numeros-fracionarios)
* [Números mistos;](valores-numericos.md#numeros-mistos)
* [Valores hexadecimais;](valores-numericos.md#valores-hexadecimais)
* [Ponteiros;](valores-numericos.md#ponteiros)
* [Valores booleanos.](valores-numericos.md#valores-booleanos)

## [Bytes](https://en.wikipedia.org/wiki/Byte)

Bytes são valores numéricos que ocupam 8 [bits ](https://en.wikipedia.org/wiki/Bit)de memória. Bytes e [estruturas](estruturas-e-unioes-de-dados/) são um [tipo de dado primitivo](https://en.wikipedia.org/wiki/Primitive_data_type) a partir do qual são construídos todos os outros tipos da linguagem.

Seu intervalo de valores vai de 0 a 255.

A Biblioteca padrão possui rotinas para efetuar operações aritméticas comuns em bytes (e nos demais tipos numéricos abaixo), tais como soma, subtração, multiplicação e divisões inteiras.

## [Words](https://pt.wikipedia.org/wiki/Palavra_\(ci%C3%AAncia_da_computa%C3%A7%C3%A3o\)) (Palavras)

As words são compostas por 2 bytes e, consequentemente, ocupam 16 bits de espaço em memória.

Words possuem o funcionamento similar ao dos números inteiros, porém seu intervalo de valores vai de -32768 a +32767.

Devido às particularidades da arquitetura Windows/Intel x86, os bits em cada um dos bytes da word são armazenados na forma "[little-endian](https://pt.wikipedia.org/wiki/Extremidade_\(ordena%C3%A7%C3%A3o\))" (da esquerda para a direita), porém os bytes em si são armazenados de forma inversa (ou seja, na forma "[big endian](https://pt.wikipedia.org/wiki/Extremidade_\(ordena%C3%A7%C3%A3o\))").

<figure><img src="../.gitbook/assets/32bit-Endianess.svg.png" alt=""><figcaption><p>Demonstração do armazenamento Little-endian vs Big-endian</p></figcaption></figure>

## Números inteiros

Um "número" consiste em dígitos, que podem estar precedidos de um sinal positivo ou negativo. Exemplos:

<mark style="color:blue;">`0`</mark>

<mark style="color:blue;">`123`</mark>

<mark style="color:blue;">`-2147483648`</mark>

<mark style="color:blue;">`+2147483647`</mark>

A implementação de um número de 32 bits é a seguinte:

```
Um número é uma estrutura com 
  Um primeiro byte,
  Um segundo byte,
  Um terceiro byte,
  Um quarto byte, \ 4 bytes = 32 bits 
  Uma word de ordem inferior sob o primeiro byte, 
  Uma word de ordem superior sob o terceiro byte.
```

Os números são armazenados de trás para frente (de acordo com o formato "[big-endian](https://pt.wikipedia.org/wiki/Extremidade_\(ordena%C3%A7%C3%A3o\))") devido à [extremidade (ordenação)](https://pt.wikipedia.org/wiki/Extremidade_\(ordena%C3%A7%C3%A3o\)) dos processadores x86.

O intervalo de valores do tipo número começa no número -2147483648 chegando até ao número +2147483647.

## Números fracionários

Uma fração é um número inteiro (com ou sem sinal) seguido de uma barra e um número inteiro sem sinal.

Exemplos:

<mark style="color:blue;">`335/113`</mark>

<mark style="color:blue;">`25946/9545`</mark>

<mark style="color:blue;">`-19601/13860`</mark>

A implementação de uma fração é a seguinte:

```
Uma fração é uma estrutura com
  Um numerador e
  Um denominador.
```

## Números mistos

Um número misto é composto de um número inteiro (com ou sem sinal) acompanhado de uma fração. Exemplos:

`1+1/2`

`-2-2/3`

`3+3/4`

Abaixo temos a implementação de números mistos:

```
Um numeral misto é uma estrutura com 
  Um número inteiro e 
  Uma proporção e 
  Uma fração sob a proporção.
```

{% hint style="info" %}
O separador da parte inteira e da parte decial é, geralmente, o caractere de adição '+'.

O hífen '-' também pode ser utilizado em seu lugar quando for apropriado.&#x20;

é importante notar que esses caracteres não representam operações de adição ou subtração, servindo apenas para separar a parte inteira da parte fracionária. Assim os números mistos:

**1-2/3** e **1+2/3** são considerados iguais pelo compilador.

O mesmo vale para números mistos negativos, ou seja os números mistos:

**-1-2/3** e -**1+2/3** são considerados iguais pelo compilador.
{% endhint %}

## Valores Hexadecimais

Os valores hexadecimais são prefixados com o caractere <mark style="color:blue;">`$`</mark>.

Exemplos:

<mark style="color:blue;">`$DEADBEEF`</mark>

<mark style="color:blue;">`$B0DEFE10`</mark>

<mark style="color:blue;">`$AD0BE`</mark>

<mark style="color:blue;">`$0CAF0F0`</mark>

## Ponteiros

Um ponteiro é uma variável cujo valor representa um endereço de memória.

Um ponteiro é uma estrutura com 4 bytes, funcionando de forma similar a um número, no sentido que é possível efetuar operações aritméticas comuns (soma, subtração, etc).

O intervalo de endereços que pode ser representado por um ponteiro depende da arquitetura e da implementação utilizadas. Portanto, não se deve confundir o intervalo de valores representáveis com o conjunto de endereços efetivamente disponíveis ou válidos para acesso.

Os endereços de memória são atualmente armazenados em ponteiros de 32 bits, de trás para frente (formato "[big-endian](https://pt.wikipedia.org/wiki/Extremidade_\(ordena%C3%A7%C3%A3o\))").&#x20;

{% hint style="warning" %}
Um ponteiro pode representar um endereço de memória, mas isso não significa que o endereço corresponda necessariamente a uma região acessível ou que contenha dados válidos. O programador deve garantir que os ponteiros utilizados apontem para regiões de memória apropriadas e que essas regiões permaneçam válidas durante sua utilização. Embora os ponteiros teoricamente possuam o mesmo intervalo dos números, os valores negativos não estão disponíveis para manipulação direta.&#x20;
{% endhint %}

{% hint style="info" %}
_O endereço_ 0 _é inválido e é denominado <mark style="color:blue;">nulo</mark> ou <mark style="color:blue;">inexistente</mark>_.&#x20;
{% endhint %}

Você pode usar a instrução "Anule" para tornar uma variável do tipo ponteiro nula.

Exemplo:

{% code overflow="wrap" %}
```
O ponteiro de exemplo é um ponteiro para um byte.

Para que se exemplifique:
  Anule o ponteiro de exemplo.
```
{% endcode %}

## Valores booleanos

Existem 2 valores booleanos:

<mark style="color:blue;">`sim`</mark> (valor 1) e <mark style="color:blue;">`não`</mark> (valor 0).

Eles têm 32 bits, mas apenas o bit mais à direita é usado. Na verdade, é o oitavo bit a partir da esquerda, mas você pode pensar nele como o mais à direita. O compilador interpreta 0 como “não” e 1 como “sim”. Você pode desativar um sinalizador para indicar "não" ou ativar um sinalizador para indicar "sim".

## Valores escalares

Em certas situações, pode ser necessário criar um tipo cujo valor corresponde a um múltiplo de um tipo base. Por exemplo, sabemos que:

`Um milissegundo é um número.`

Na linha acima criamos um novo tipo, denominado `milissegundo`, este sendo um derivado do tipo `número`.

A partir daí, poderíamos criar todos os tipos derivados do tipo `milissegundo`, como sendo derivados do mesmo. Exemplo:

<pre><code><strong>Um segundo são 1000 milissegundos.
</strong>Um minuto são 60 segundos.
Uma hora são 60 minutos.
Um dia são 24 horas.
</code></pre>

Já que definimos um segundo como sendo igual a 1000 milissegundos, cada vez que criarmos uma variável do tipo `segundo`, o compilador automaticamente multiplicará o valor desta variável por 1000 quando tentarmos atribuíla com o tipo `milissegundos`.

Imagine que você queira fazer uma caixa com 100 pixels de largura e 200 pixels de altura.

Você provavelmente invocaria a rotina usando uma sintaxe similar à abaixo:

`Faça uma caixa com 100 pixels por 200 pixels.`

Embora sintaticamente o código esteja correto, para podermos utilizar o termo pixels como unidade de medida (isto é, usar um termo logo após um valor numérico), primeiramente precisamos informar ao compilador que o termo “pixels” se refere a uma unidade de medida. Para fazer isso, precisamos criar um tipo escalar.

A sintaxe para declaração de tipos escalares é a seguinte:

`<Artigo indefinido><tipo escalar><é|são><escala numérica><tipo base>.`

Exemplo:

`Um pixel são 15 twips.`

Onde twip corresponde ao `<tipo base>` numérico definido anteriormente e \<escala numérica> corresponde a proporção de escala desejada.

Em certas situações, pode ser necessário criar um tipo cujo valor corresponde a um múltiplo de um tipo base. Quando não existir uma unidade de medida correspondente, você pode criar uma variável com tipo numérico, por exemplo:

`Um milissegundo é um número.`

Na linha acima criamos um novo tipo (denominado milissegundo) este sendo um tipo derivado a partir do tipo base número.

A partir daí, podemos criar os tipos escalares derivados do tipo milissegundo, por Exemplo:

`Um segundo são 1000 milissegundos. \ Este é um tipo escalar`

`Um minuto são 60 segundos.`

`Uma hora são 60 minutos.`

`Um dia são 24 horas.`

Já que definimos um segundo como sendo igual a 1000 milissegundos, cada vez que criarmos uma variável do tipo segundo, o compilador automaticamente multiplicará o valor desta variável por 1000 ao realizar cálculos envolvendo milissegundos,e  assim por diante.

Para criar uma rotina que suporte tipos escalares (como o **pixel**, no exemplo inicial), basta usar o tipo ou seu respectivo tipo base no cabeçalho da rotina, usando a forma pluralizada do nome do tipo em questão. Exemplo:

`Rotina para que se faça uma caixa`` `**`uns twips`**` ``por`` `**`uns outros twips`**`:`

Neste caso, como o tipo **pixel** é um tipo derivado do tipo base **twip**, o compilador irá efetuar a identificação dos tipos de forma automática.

Também poderíamos utilizar o nome do tipo diretamente, caso queiramos uma rotina mais específica:

`Rotina para que se faça uma caixa`` `**`uns pixels`**` ``por`` `**`uns outros pixels`**`:`

<br>
