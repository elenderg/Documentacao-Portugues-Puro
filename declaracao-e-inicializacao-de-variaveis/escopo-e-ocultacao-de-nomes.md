---
description: >-
  O Português Puro permite que variáveis locais possuam o mesmo nome de
  variáveis globais. Quando isso acontece, a variável local tem prioridade
  durante toda a execução da rotina.
---

# Escopo e ocultação de nomes

#### Exemplo

{% code overflow="wrap" lineNumbers="true" %}
```
O número variável é um número igual a 3.

Rotina para que se faça algo:
  Atribua 2 para um número denominado número variável.
  Escreva o número variável para StdOut.
```
{% endcode %}

O valor exibido será:

`2`

Dentro da rotina, a variável local oculta a variável global.

#### Parâmetros e variáveis locais

Parâmetros e variáveis locais compartilham o mesmo espaço de nomes.

Por esse motivo, não é permitido declarar uma variável local utilizando o mesmo identificador de um parâmetro.

Exemplo:

{% code overflow="wrap" lineNumbers="true" %}
```
Rotina para que se faça algo com um número denominado valor:
  Atribua 2 para um número denominado valor.
```
{% endcode %}

O código acima produz um erro de compilação.

#### Resolução de identificadores

Ao encontrar um identificador, o compilador procura por uma definição na seguinte ordem:

1. Parâmetros da rotina atual.
2. Variáveis locais da rotina atual.
3. Variáveis globais.
4. Tipos.
5. Rotinas.

A primeira correspondência encontrada será utilizada.

A resolução ocorre depois da inferência automática de tipos.

Como parâmetros e variáveis locais compartilham o mesmo espaço de nomes, nunca existirão simultaneamente dois identificadores com o mesmo nome nesses dois níveis.

Devido as particularidades da sintaxe da linguagem, um identificador jamais pode representar tanto um tipo quanto uma rotina, por exemplo.

{% hint style="info" %}
Os nomes de tipos, variáveis e rotinas não são sensíveis a maiúsculas e minúsculas.
{% endhint %}

#### Recomendações

Embora seja permitido ocultar variáveis globais através de variáveis locais, recomenda-se utilizar nomes distintos sempre que possível.

Isso reduz ambiguidades e facilita a leitura do código.

<br>
