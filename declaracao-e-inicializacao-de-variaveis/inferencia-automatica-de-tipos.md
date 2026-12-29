# Inferência automática de tipos

O compilador é capaz de identificar automaticamente o tipo de uma variável, com base no nome dela.

Exemplo:

```
Atribua "João" para uma nova string.
```

Ao se deparar com a linha acima, o compilador executa as seguintes ações:

1. Cria uma variável local denominada "nova string".
2. A partir do nome da variável, infere seu tipo (string, neste caso).
3. Inicializa a variável "nova string" com o valor "João".

À primeira vista pode parecer que a string literal "João" foi o que ajudou o compilador a detectar o tipo da variável. Porém não é este o caso. Veja o exemplo abaixo:

```
Um par de números fracionários é uma estrutura com
  Uma fração e
  Uma segunda fração.
```

Embora o tipo "segunda fração" não esteja definido em lugar algum, o compilador irá, a partir do nome da variável inferir seu tipo corretamente como "fração". Isto ocorre da seguinte forma. Imagine a estrutura de strings a seguir:

{% code overflow="wrap" %}
```
Uma estrutura de strings é uma estrutura com
  Uma primeira string,
  Uma segunda string,
  [...]
  Uma décima string,
  Uma décima primeira string.
```
{% endcode %}

Ao se deparar com o campo "décima primeira string", o compilador irá primeiramente tentar encontrar um tipo com este nome exato. Caso o compilador não o encontre, o nome do tipo sofrerá uma redução recursiva, eliminando o termo mais à esquerda, assim: "décima primeira string" -> "primeira string". Caso o  não o encontre o nome "primeira string", uma nova redução será efetuada. Portanto a cadeia de redução de nomes será "décima primeira string" -> "primeira string" -> "string". Perceba que a redução é sempre feita por palavras completas.

tabela com exemplos de redução:

| **Nome utilizado**     | **Tipo inferido** |
| ---------------------- | ----------------- |
| primeira string        | string            |
| segunda string         | string            |
| décima primeira string | string            |
| primeiro byte          | byte              |
| último caractere       | caractere         |

Observações: A busca também funciona com termos pluralizados. Exemplo:

{% code overflow="wrap" lineNumbers="true" %}
```
Um vértice é uma lista com
  Uma coordenada denominada ordenada X,
  Uma coordenada denominada ordenada Y,
  Uma localização sob a ordenada X.

Rotina para que se copie uns vértices para uns segundo vértices:
  Destrua os segundo vértices.
  Itere.
    Obtenha um vértice desde o vértices.
    Se o vértice for inexistente, retorne.
    Copie o vértice para um segundo vértice.
    Acrescente o segundo vértice para o segundo vértices.
  Reitere.
```
{% endcode %}

Observação: O compilador faz distinção de gênero de tipos. Então "casa" é diferente de "caso", portanto não serão reconhecidos como sendo parte do mesmo tipo.
