---
description: >-
  O Português Puro foi projetado para permitir que o código seja escrito de
  forma natural, respeitando as regras da língua portuguesa.
---

# Usando o singular e o plural corretamente

## Concordância gramatical

Na maioria dos casos, diferenças entre singular e plural existem apenas para permitir que o código seja escrito de forma mais natural.

Os exemplos abaixo possuem exatamente o mesmo significado para o compilador:

{% code overflow="wrap" %}
```
Uma estrutura de exemplo é uma estrutura com
  4 bytes denominado alinhamento.
```
{% endcode %}

{% code overflow="wrap" %}
```
Uma estrutura de exemplo é uma estrutura com
  4 bytes denominados alinhamento.
```
{% endcode %}

A segunda forma apenas respeita a concordância gramatical da frase.

Da mesma forma, o compilador não diferencia:

* “um” de “uns”, “uma” ou “umas”;
* “o” de “os”, “a” ou “as”
* “denominado” de “denominados”, “denominada” ou “denominadas”

Sempre que possível, recomenda-se utilizar a forma gramaticalmente correta para facilitar a leitura do código.

### Plural dos tipos

Durante a catalogação dos tipos definidos pelo programa, o compilador gera automaticamente a forma plural de cada tipo.

Por exemplo, a declaração de tipo a seguir:

{% code overflow="wrap" %}
```
Um contato é uma estrutura com
  Uma string denominada nome.
```
{% endcode %}

gera automaticamente o plural:

`contatos`

Da mesma forma:

* aba → abas
* página → páginas
* mão → mãos
* pão → pães

O programador não precisa informar o plural manualmente.

### Listas também utilizam o plural do tipo

Quando um tipo é definido como uma lista, seu plural passa a ter significado semântico dentro da linguagem.

Exemplo:

{% code overflow="wrap" %}
```
Um contato é uma lista com
  Uma string denominada nome e
  Uma string denominada número de telefone.
```
{% endcode %}

{% code overflow="wrap" %}
```
A agenda telefônica é uns contatos.
```
{% endcode %}

Neste exemplo, a palavra "contatos" não é apenas uma concordância gramatical de número. Ela identifica que o tipo contém um conjunto de elementos da lista.

Por esse motivo, o plural correto do tipo deve ser utilizado.

### Variáveis com o mesmo nome do plural

Nada impede que uma variável receba exatamente o mesmo nome que o plural do tipo.

Exemplo:

{% code overflow="wrap" %}
```
Uma aba é uma lista com
  Uma caixa,
  Um nome,
  Um modo do programa,
  Uma listagem.
```
{% endcode %}

`As abas são umas abas.`

Embora a frase pareça redundante, ela está apenas declarando uma variável global chamada "abas", cujo tipo base também é "abas".

### Campos implícitos das listas

Toda lista duplamente encadeada possui alguns membros implícitos disponibilizados automaticamente pelo compilador.

Entre eles:

* **primeira ;**
* **última ;**
* **próxima ;**
* **anterior;.**

Exemplo:

{% code overflow="wrap" %}
```
Alterne para a primeira aba destas abas.
Se a aba não for a primeira aba destas abas,
  Atribua a coordenada X2 desta aba anterior desta aba à coordenada X1 desta aba.
Se a aba não for a última aba destas abas,
  Atribua a coordenada X1 desta aba mais a largura à coordenada X2 desta aba.
```
{% endcode %}

Esses membros são gerados automaticamente e não precisam ser declarados pelo programador.

### Navegação entre elementos

Os campos implícitos também permitem percorrer a lista em ambas as direções.

Exemplo:

`Atribua a próxima aba desta aba para uma segunda aba.`

`Atribua a aba anterior desta aba para uma segunda aba.`

Quando o elemento atual não possuir sucessor ou predecessor, os respectivos campos conterão um valor inexistente.

### Elementos e coleções

Quando um tipo é definido como uma lista, o compilador passa a reconhecer dois conceitos relacionados:

* o elemento individual da lista;
* a coleção que contém os elementos.

Considere a definição:

{% code overflow="wrap" %}
```
Uma aba é uma lista com
  Um nome.
```
{% endcode %}

As abas são umas abas.

Neste caso:

* "aba" representa um elemento individual;
* "abas" representa a coleção de elementos do tipo aba.

No exemplo:

{% code overflow="wrap" %}
```
As abas são umas abas.
```
{% endcode %}

A variável "abas" não armazena uma única aba. Ela armazena a coleção inteira.

Da mesma forma:

`Uma aba denominada aba.`

declara uma variável capaz de referenciar apenas um elemento da lista.

#### Elemento versus coleção

O elemento individual possui acesso aos seus vizinhos:

`A próxima aba desta aba.`

`A aba anterior desta aba.`

Já a coleção possui acesso às informações globais da lista:

`A primeira aba destas abas.`

`A última aba destas abas.`

Observe que a palavra "abas" representa a coleção, enquanto a palavra "aba" representa um único elemento pertencente a ela.

#### Analogia

Pode ser útil imaginar a seguinte correspondência:

* aba → um livro;
* abas → uma estante contendo vários livros.

Uma operação como:

`A próxima aba desta aba.`

faz sentido para um livro específico dentro da estante.

Já uma operação como:

`A primeira aba destas abas.`

faz sentido para a estante como um todo.

#### Implementação

Internamente existem dois tipos definidos pelo programador.

Ao declarar:

`Uma aba é uma lista com elementos.`

o compilador cria automaticamente a infraestrutura necessária para representar a coleção e para navegar entre os elementos.

Por esse motivo, expressões como:

`A primeira aba destas abas.`

`A última aba destas abas.`

funcionam muito embora esses membros não tenham sido declarados explicitamente pelo programador.

<br>
