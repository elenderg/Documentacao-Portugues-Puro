# Declaração e inicialização de variáveis

Variáveis globais são declaradas fora das rotinas; variáveis locais são declaradas dentro delas. Para conhecer as regras de visibilidade, ocultação e resolução de nomes, consulte [Escopo e ocultação de nomes](escopo-e-ocultacao-de-nomes.md).

O compilador também pode inferir o tipo a partir do nome da variável. Veja [Inferência automática de tipos](inferencia-automatica-de-tipos.md) e [Variáveis locais não nomeadas](variaveis-locais-nao-nomeadas.md).

## Declaração de Variáveis Globais

Variáveis globais são declaradas com os seguintes artigos definidos:

* **O**
* **Os**
* **A**
* **As**

A sintaxe para declaração de variáveis é a seguinte:

<mark style="color:blue;">**\<artigo definido>**</mark> <mark style="color:purple;">**\<nome da variável>**</mark>**&#x20;('é'|'são')&#x20;**<mark style="color:red;">**\<artigo indefinido>**</mark> <mark style="color:green;">**\<tipo da variável>**</mark><mark style="color:$info;">**'.'**</mark>

Exemplos:

```
A cor do ambiente de trabalho é uma cor.
A aba atual é uma aba.
As aspas duplas são um caractere.
```

A sintaxe para declaração de variáveis seguido da inicialização é a seguinte:

<mark style="color:blue;">**\<artigo definido>**</mark> <mark style="color:purple;">**\<variável>**</mark>**&#x20;('é'|'são')&#x20;**<mark style="color:red;">**\<artigo indefinido>**</mark> <mark style="color:green;">**\<tipo>**</mark>**'igual a'&#x20;**<mark style="background-color:orange;">**\<valor literal>**</mark><mark style="color:$info;">**'.'**</mark>

Exemplos:

```
A raiz de dois é uma fração igual a 99/70.
O número pi é uma fração igual a 355/113.
O servidor SMTP é uma string igual a "localhost".
As aspas duplas são um byte igual a 34.
```

## Inicialização de Variáveis Locais

Variáveis locais podem ser declaradas e inicializadas dentro de rotinas e funções. Para isto basta utilizar algum dos artigos indefinidos a seguir:

* **um**
* **uns**
* **uma**
* **umas**

A sintaxe para declaração de variáveis locais é a seguinte:

<mark style="color:red;">**\<artigo indefinido>**</mark> <mark style="color:green;">**\<tipo>**</mark>**(\<denominado>&#x20;**<mark style="color:$primary;">**\<nome da variável local>**</mark>**)?**<mark style="color:$info;">**'.'**</mark>

onde \<denominado> inclui suas respectivas felxões de gênero e número.

Exemplos:

```
Atribua 0 para um número denominado total.
Atribua "João" para uma string denominada nome do usuário.
Ative um sinalizador denominado status.
Atribua $DEADBEEF para uma cifra hexadecimal denominada exemplo.
```
