# Listas duplamente vinculadas

Uma lista encadeada ou lista ligada é uma [estrutura de dados](https://pt.wikipedia.org/wiki/Estrutura_de_dados) linear e dinâmica. Ela é composta por vários elementos que estão interligados através de [ponteiros](https://pt.wikipedia.org/wiki/Ponteiro_\(programa%C3%A7%C3%A3o\)), ou seja, cada elemento da lista possui um ponteiro que aponta para o [endereço de memória](https://pt.wikipedia.org/wiki/Endere%C3%A7o_\(mem%C3%B3ria\)) da próxima célula. Desse modo, os elementos da lista não precisam estar em posições contíguas da memória. Isso faz com que a estrutura se torne dinâmica, pois a qualquer momento, é possível incluir uma novo elemento na lista, bastando ajustar os ponteiros das células já existentes, de modo que a nova célula seja inserida na estrutura com êxito, na posição desejada pelo programador.

Você pode declarar listas usando a seguinte sintaxe:

```
A Bíblia é uma lista com uns versos.
Um verso é uma lista com uma string.
```

O compilador irá, internamente, converter as declarações acima, no código abaixo:

```
Uns versos são uma lista com
  Um verso denominado primeiro verso e
  Um verso denominado último verso.
  
Um verso é um ponteiro para uma estrutura de versos.

Uma estrutura de versos é uma estrutura com
  Um verso denominado próximo verso,
  Um verso denominado verso anterior e 
  Uma string.
```

Na Biblioteca padrão existem rotinas diversas para trabalhar com listas.

Exemplos:

```
ACRESCENTE uma lista para umas listas. 
ACRESCENTE umas listas para umas outras listas. 
INSIRA uma lista em umas listas APÓS uma outra lista. 
INSIRA umas listas em umas outras listas APÓS uma lista.
INSIRA uma lista em umas listas ANTES DE uma outra lista. 
INSIRA umas listas em umas outras listas ANTES DE uma lista. 
MOVA uma lista de umas listas para outras listas. 
MOVA umas listas para umas outras listas. 
ANTEPONHA uma lista para umas listas. 
ANTEPONHA umas listas para umas outras listas. 
REVERTA umas listas.
REMOVA uma lista desde umas listas. 
```

Exemplo de utilização:

<mark style="color:blue;">`Acrescente o verso para os versos.`</mark>

<mark style="color:blue;">`Insira o verso após os outros versos.`</mark>

<mark style="color:blue;">`Remova o verso desde os versos.`</mark>

A Biblioteca padrão também aceita o comando

<mark style="color:blue;">`"Atribua a`</mark><mark style="color:green;">`quantidade de elementos`</mark><mark style="color:blue;">`de uma lista para uma contagem."`</mark>

{% hint style="info" %}
_<mark style="color:red;">**Listas são alocadas dinamicamente então é necessário efetuar a alocação e desalocação de memória das listas manualmente, de forma explícita.**</mark>_
{% endhint %}

Exemplo de alocação:

<mark style="color:blue;">`Aloque memória para a Bíblia.`</mark>

Exemplo de desalocação:

<mark style="color:red;">`Desaloque memória para a Bíblia.`</mark>

{% hint style="info" %}
<mark style="color:purple;">**Perceba que ao destruir uma lista, todos os seus elementos (excluindo ponteiros) são destruídos juntamente com ela.**</mark>
{% endhint %}

Caso algum campo da lista também seja um tipo de alocação manual e este tipo não deva ser desalocado de forma conjunta com a liberação da lista, é possível utilizar a palavra-chave "**(referência)"** após o nome do elemento. Isto indicará ao compilador que o campo trata-se de um ponteiro para o tipo.

Exemplos:

```
Um campo de estrutura é uma estrutura com
  Um sinalizador de redirecionamento,
  Um campo (referência),
  Uma rotina de função (referência),
  Um sinalizador de empilhamento.

Uma unidade semântica é uma lista com
  Uma string,
  Um tipo (referência),
  Uma variável (referência),
  Um tipo atual (referência),
  Um subtexto atual.
```

Exemplo de alocação e desalocação de listas efetuada de forma manual:

{% code overflow="wrap" lineNumbers="true" %}
```
Rotina para que se execute o programa:
  Defina "console" como o tipo da aplicação.
  Aloque memória para a lista de nomes.
  Aloque memória para a lista de strings desta lista de nomes.
  Atribua "João" para o nome desta lista de strings desta lista de nomes.
  Escreva "Nome: " junto com o nome desta lista de strings desta lista de nomes para Stdout.
  Destrua a lista de nomes.
  Feche o programa.

Uma lista aninhada é uma lista com
  Uma lista de strings.

Uma lista de strings é uma lista com uma string denominada nome.

A lista de nomes é uma lista aninhada.
```
{% endcode %}

Perceba no exemplo acima que:&#x20;

* O programador é completamente responsável pela alocação dos elementos. Nos casos de listas dentro de listas, elas também precisam ter sua alocação feita manualmente. Portanto a alocação da lista não aloca automaticamente seus elementos. Já a desalocação libera não só a memória alocada para a lista, mas para seus elementos, incluindo sub-listas.
* O que acontece com tipos apontados por campos do tipo referência? Esses campos não são desalocadas automaticamente, o programador precisa liberar a memória que foi alocada para eles assim que julgar oportuno.
* É possível transferir um elemento entre listas sem destruir seu conteúdo? Sim, usando os statements listados acima.
*   O que acontece ao remover um elemento?&#x20;

    1. **O elemento é desvinculado da lista:** os ponteiros dos elementos vizinhos são atualizados para que apontem diretamente um para o outro.
    2. **A memória do elemento removido é liberada:** caso tenha sido alocada dinamicamente, deve-se chamar a rotina de desalocação correspondente.

    Suponha que um elemente B tenha sido alocado no endereço `0019FF50`. depois do elemento a e antes do elemento C. Ao removê-lo:

    * Os ponteiros de A e C são atualizados.
    * A região de memória ocupada por B é devolvida ao gerenciador de memória.
    * O conteúdo antigo de B pode continuar fisicamente presente nos mesmos endereços por algum tempo, mas essa memória não pertence mais ao elemento.
    * O alocador poderá reutilizar aquele espaço em futuras alocações.

    **Importante:** liberar a memória não significa necessariamente zerar os bytes ou devolver imediatamente a região ao sistema operacional.
* O que acontece ao destruir uma lista que já está vazia? Embora nenhum erro seja exbibido diretamente, o programador é responsável por acompanahr o ciclo de vida das alocações que efetuou, para evitar intruções repetidas;
* É permitido desalocar uma lista mais de uma vez? Sim, mas é desnecessário.

## Usando a palavra-chave "(referência)"

Observe o código de exemplo abaixo:

{% code overflow="wrap" lineNumbers="true" %}
```
Uma pessoa é uma lista com
  Um nome,
  Um endereço,
  Um byte denominado gênero e 
  Um cônjuge (referência).

Um cônjuge é uma pessoa.
```
{% endcode %}

A palavra-chave `(referência)` serve para informar que o termo `cônjuge` não faz "parte" da pessoa e não deve ser destruído automaticamente quando a memória para uma lista do tipo pessoa for desalocada.

Observe que a instrução `Desaloque memória para` não desaloca memória apenas da lista em si, mas também de quaisquer outros elementos pertencentes à lista, (seus campos, inclusive se forem listas). A menos que, que você defina esses campos como "(referência)
