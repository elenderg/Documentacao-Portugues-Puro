# Rotinas, Parâmetros e Funções

A sintaxe básica para declaração de uma rotina é a seguinte:

<mark style="color:blue;">`Rotina para que se`</mark><mark style="color:green;">`<nome da rotina>`</mark><mark style="color:red;">`:`</mark>

O nome da rotina começa após o **"se"**.

Parâmetros são indicados pelos artigos indefinidos:

* **um**
* **uns**
* **uma**
* **umas**

Exemplos:

<mark style="color:blue;">`Rotina para que se`</mark> <mark style="color:green;">`adicione`</mark> <mark style="color:purple;">`uma`</mark>` ``cor`` `<mark style="color:red;">`e`</mark> <mark style="color:purple;">`um`</mark>` ``rótulo`` `<mark style="color:red;">`para`</mark> <mark style="color:purple;">`um`</mark>` `` ``menu: `

**Nome da rotina:** adicione

**Parâmetros:** cor, rótulo, menu

**Preposições e conjunções:** e, para.

<mark style="color:blue;">`Rotina para que se`</mark> <mark style="color:green;">`crie`</mark> <mark style="color:purple;">`uma`</mark>` ``imagem`` `<mark style="color:red;">`usando`</mark> <mark style="color:purple;">`uma`</mark>` `` ``URL: `

**Nome da rotina:** crie

**Parâmetros:** imagem, URL

**Preposições e conjunções:** usando

{% hint style="info" %}
As preposições e conjunções embora não façam parte do nome da rotina, devem ser invocadas dâ forma declarado no cabeçalho da rotina, ou usando seus respectivos sinônimos.
{% endhint %}

A 1ª rotina acima pode ser chamada de forma similar ao exemplo abaixo:

```
Adicione a cor preta e "Abrir" para o menu.
Adicione a cor vermelha e "Fechar" ao menu.
```

A 2ª rotina, por exemplo poderia ser chamada das seguintes formas:

```
Crie a imagem usando a URL.
Crie a imagem dada a URL.
Crie a imagem com a URL.
Crie a imagem desde a URL.
```

{% hint style="info" %}
Perceba que a linguagem suporta:

**Contrações em geral\***

* à -> para a
* ao -> para o
* deste -> de este
* destes -> de estes
* desta -> de estas
* destas -> de estas
* desta -> de esta
* na -> em a
* nas -> em as
* no -> em o
* nos -> em os
* num -> em um
* nuns -> em uns
* numa -> em uma
* numas -> em umas
* pelo -> por o
* pelos -> por os
* pela -> por a
* pelas -> por as

**Sinônimos** (para as preposições).

* com / contendo / dado / desde / usando
* em / para / por
{% endhint %}

Para um melhor entendimento da linguagem iremos converter a função Javascript abaixo para Português Puro:

{% code lineNumbers="true" %}
```javascript
function FazAlgumaCoisa(numero) {
  if(number < 0){
    return;
    }
  let contador = numero * 2;
  while (true) {
    contador ++;
    if (contador >= 10) {
      break;
    }
  }
}
```
{% endcode %}

**Dados da função**

**Nome:** FazAlgumaCoisa.

**Parâmetros:** numero.

**Variáveis locais:** contador.

**Número de linhas:** **12\***

_\*sendo que destas 12 linhas, 4 são inteiramente desperdiçadas com colchetes e espaços em branco_

_<mark style="color:blue;">A rotina acima ficaria assim:</mark>_

> **Para que se** _faça alguma coisa_ com <mark style="color:purple;">**um**</mark> número:
>
> Se <mark style="color:purple;">**o**</mark> número for menor do que 0, _<mark style="color:blue;">**retorne**</mark>_.
>
> Atribua <mark style="color:purple;">**o**</mark> número vezes 2 para <mark style="color:red;">**um**</mark> contador.
>
> _<mark style="color:blue;">**Itere**</mark>_.
>
> Adicione 1 para <mark style="color:red;">**o**</mark> contador.
>
> Se <mark style="color:red;">**o**</mark> contador for maior do que 10, _<mark style="color:blue;">**pare**</mark>_.
>
> _<mark style="color:blue;">**Reitere**</mark>_.

**Dados da rotina**

**Nome:** Faça alguma coisa

**Parâmetros:** número

**Variáveis locais:** contador.

**Número de linhas: 7**

{% hint style="info" %}
Ao invés da keyword _**function**_ nós utilizamos _**para que se** (o termo "Rotina" é opcional)._
{% endhint %}

Note que o parâmetro <mark style="color:purple;">**"número"**</mark> bem como a variável local <mark style="color:red;">**"contador"**</mark> foram referenciados com um artigo definido após serem introduzidas no código pela 1ª vez com um artigo indefinido.

## Funções de retorno booleano

A linguagem trabalha com o conceito de "funções deliberativas".

A sintaxe básica para declaração de uma função booleana é a seguinte:

<mark style="color:blue;">`Função para que se determine se`</mark><mark style="color:green;">`<expressão a ser avaliada>`</mark><mark style="color:red;">`:`</mark>

O nome da função começa após o **"Função para que se determine se"**.

Exemplo:

> **Função para que se determine se** <mark style="color:purple;">**um**</mark> número _<mark style="color:red;">**é**</mark>_ negativo:
>
> Se <mark style="color:purple;">**o**</mark> número for menor do que 0, <mark style="color:green;">**diga sim.**</mark>
>
> <mark style="color:blue;">\ Caso contrário</mark>
>
> <mark style="color:red;">**Diga não.**</mark>

<mark style="color:green;">**"Diga sim"**</mark> equivale a um _<mark style="color:green;">"return true"</mark>_ e <mark style="color:red;">**"Diga não"**</mark> é o equivalente de _<mark style="color:red;">"return false"</mark>_.

Toda função booleana precisa terminar com um "Diga sim" ou "Diga não".

{% hint style="success" %}
O cabeçalho de funções booleanas devem ser iniciado da seguinte forma "**Função para que se determine se"**
{% endhint %}

{% hint style="warning" %}
As funções deliberativas devem, obrigatoriamente ser invocadas a partir de expressões condicionais.
{% endhint %}

{% hint style="danger" %}
As expressões condicionais somente podem ser incluídas dentro do escopo do corpo de uma rotina.
{% endhint %}

Para utilizar uma função de retorno booleano em uma rotina, basta usar o restante do cabeçalho da função (ou seja, o nome da função sem o trecho "**Função para que se determine").**

Exemplo:

**`Rotina para que se escreva o fatorial de um número:`**

_**`Se o número`\*\*\*\***_ _<mark style="color:red;">**`for`**</mark>_ _**\*\*\*\*****`negativo, retorne.`**_

_**`Se o número for 1, atribua 1 ao número.`**_

_**`[...]`**_

{% hint style="warning" %}
Os verbos ser/estar (e suas respectivas conjugações) são tratados como sinônimos pelo compilador.
{% endhint %}

## Regras gerais para nomes de rotinas e funções

* O nome da rotina começa após o _"para que se"_ (ou após o _"para que se determine se"_ no caso de funções booleanas).
* Artigos indefinidos indicam um novo parâmetro. Exemplos:
  * _um número,_
  * _uns vértices,_
  * _uma string,_
  * _umas formas_
* Parênteses podem ser utilizados para difrenciar rotinas de um mesmo grupo.  Exemplo:
  * _Rotina para que se execute um evento (clique - botão direito):_
  * _Rotina para que se execute um evento (clique - botão esquerdo):_
  * _Rotina para que se execute um evento (clique duplo):_
  * _Rotina para que se execute um evento (atualização de tela):_

Todo o texto dentro de parênteses não será considerado como parâmetro.&#x20;

* Preposições e artigos definidos são permitidos nos nomes das rotinas (porém não exercem nenhuma função especial além de tornar o nome da função mais inteligível). Exemplos:
  * _Rotina para que se execute **o** programa:_
  * _Rotina para que se ajuste **a** caixa de diálogo:_
  * _Rotina para que se adicione um botão **para a** caixa de diálogo **usando** uma string:_

{% hint style="info" %}
Perceba que nos cabeçalhos das rotinas, os artigos definidos **não** iniciam um parâmetro, nem fazem referência a uma variável existente.
{% endhint %}

## Palavras reservadas

Em cabeçalhos de rotinas, algumas palavras não podem aparecer\*. São elas:

* **Operadores aritméticos:** _mais, menos, vezes¹, dividido_
* **Operadores de concatenação:** _junto com, seguido de_

_\* com exceção de texto entre qualificadores_

_¹ O operador 'vezes' é permitido quando usado como substantivo. Por exemplo:_ `Umas vezes são um número.`&#x20;



## Passagem de parâmetros

| **Assunto**                                      | **Informação**                                                                                                                                                          |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Parâmetros de rotinas internas                   | Todos são passados por referência, inclusive números, bytes e estruturas.                                                                                               |
| Modificação de parâmetros                        | Uma rotina pode modificar diretamente os parâmetros recebidos.                                                                                                          |
| Funções booleanas                                | Seguem a mesma regra de passagem de parâmetros das demais rotinas.                                                                                                      |
| Passagem de argumentos para bibliotecas externas | Tipos simples são passados por valor; tipos complexos, por referência.                                                                                                  |
| Expressões como argumentos                       | São calculadas e armazenadas em variáveis temporárias, sem modificar as variáveis originais, salvo quando o próprio statement determinar explicitamente uma atribuição. |
| Palavras reservadas                              | Incluem keywords, verbos, preposições, artigos, conjunções e outros termos.                                                                                             |
