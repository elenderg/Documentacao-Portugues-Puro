# Percorredores

Um "percorredor" é uma estrutura usada para analisar strings (fazer o parsing) . Para entendê-lo, você deve estar familiarizado com o conceito "[strings](./#strings)" e "[subtextos](subtextos.md)".

Parsing é o ato de percorrer um bloco de texto, um pedaço de cada vez, onde um pedaço pode ser tão pequeno quanto uma letra ou tão grande quanto o bloco inteiro.

Vamos usar a string abaixo como nosso bloco de texto de exemplo:

**"The quick brown fox jumps over the lazy dog"**

Digamos que queremos avançar o percorredor cada uma das palavras individuais da string acima.

As ferramentas que usaremos serão

1. o subtexto, e
2. o percorredor

**Um percorredor é definido da seguinte forma:**

```
Um percorredor é uma estrutura com 
  Um subtexto denominado a cópia da string original,
  Um subtexto denominado segmento final e
  Um subtexto denominado segmento inicial.

```

Vamos tomar o código abaixo como exemplo:

{% code overflow="wrap" lineNumbers="true" %}
```
A string de exemplo é uma string igual a "The quick brown fox jumps over the lazy dog".

Rotina para que percorra o subtexto de exemplo:
  Lance um subtexto sobre a string de exemplo.
  Lance um percorredor sobre o subtexto.
  Adicione 1 para um contador.
  Itere.
    Se o segmento final deste percorredor estiver em branco, 
      Escreva "Fim do laço." junto com o texto CRLF para StdOut;
      Pare.
    Escreva "Iteração nº " junto com o contador junto com ":" junto com o texto CRLF para StdOut.
    Incremente o contador.
    Escreva "Segmento inicial: " junto com o segmento inicial deste percorredor junto com o texto CRLF para StdOut.
    Escreva "Segmento final: " junto com o segmento final deste percorredor junto com o texto CRLF para StdOut.
    Avance o percorredor até encontrar o próximo espaço.
  Reitere.
```
{% endcode %}

Na instrução `Lance um subtexto sobre a string de exemplo.`, na linha 4 o compilador irá definir o caractere inicial do subtexto como **"T"** (da palavra **The**) e o caractere final como **"g"** (da palavra **dog**).

Ao usar o comando: `"Lance um percorredor sobre o subtexto"` na linha 5,

Os membros do percorredor ficarão assim:

* cópia da string original = "**The quick brown fox jumps over the lazy dog"**
* segmento inicial = ""
* segmento final = "**The quick brown fox jumps over the lazy dog"**

A partir daí podemos invocar a rotina da linha 15:

```
Avance o percorredor até encontrar o próximo espaço.
```

Neste momento, os membros do percorredor ficarão assim:

* cópia da string original = "**The quick brown fox jumps over the lazy dog"**
* segmento inicial = "**The**"
* segmento final = "**quick brown fox jumps over the lazy dog"**

Se repetirmos o comando, os membros do percorredor ficarão assim:

* cópia da string original = "**The quick brown fox jumps over the lazy dog"**
* segmento inicial = "**quick**"
* segmento final = "**brown fox jumps over the lazy dog"**

Perceba que o "**The"** foi "removido" do segmento inicial.

O Output do código será este:

<pre data-overflow="wrap"><code><strong>Iteração nº 1:
</strong>Segmento inicial:
Segmento final: The quick brown fox jumps over the lazy dog.
Iteração nº 2:
Segmento inicial: The
Segmento final: quick brown fox jumps over the lazy dog.
Iteração nº 3:
Segmento inicial: The quick
Segmento final: brown fox jumps over the lazy dog.
Iteração nº 4:
Segmento inicial: The quick brown
Segmento final: fox jumps over the lazy dog.
Iteração nº 5:
Segmento inicial: The quick brown fox
Segmento final: jumps over the lazy dog.
Iteração nº 6:
Segmento inicial: The quick brown fox jumps
Segmento final: over the lazy dog.
Iteração nº 7:
Segmento inicial: The quick brown fox jumps over
Segmento final: the lazy dog.
Iteração nº 8:
Segmento inicial: The quick brown fox jumps over the
Segmento final: lazy dog.
Iteração nº 9:
Segmento inicial: The quick brown fox jumps over the lazy
Segmento final: dog.
Fim do laço.
</code></pre>

Outra rotina útil que serve para percorrer uma string caractere a caractere é:

`Avance o percorredor.`

Digamos que o nosso percorredor esteja de volta no estado inicial, assim:

* cópia da string original = "**The quick brown fox jumps over the lazy dog"**
* segmento inicial = ""
* segmento final = "**The quick brown fox jumps over the lazy dog"**

Ao usar a rotina "avance um percorredor", nosso percorredor ficará assim:

* cópia da string original = "**The quick brown fox jumps over the lazy dog"**
* segmento inicial = **"T"**
* segmento final = "**he quick brown fox jumps over the lazy dog"**

Importante:

Subtextos contém ponteiros para os caracteres então precisamos usar a seguinte sintaxe para obter o conteúdo textual do caractere em si:

`O`` `**`conteúdo`**` ``deste`` `**`caractere inicial`**` ``deste`` `**`segmento inicial`**` ``deste`` `**`percorredor`**`.`

É um tanto quanto prolixo, mas não há outra forma.

## Algumas considerações adicionais

Como visto no exemplo acima, existem várias formas de incrementar aos poucos o conteúdo do segmento inicial do percorredor. Embora a biblioteca padrão já possua algumas rotinas simples para movimentação de percorredores, muito provavelmente o programador desejará criar suas próprias rotinas.&#x20;

Dependendo da necessidade do programdor ele mesmo terá que lidar

* Espaços consecutivos.
* Tabulações.
* Quebras de linha.
* Pontuação.
* Strings vazias.
* Caracteres acentuados.
* Eliminar bytes a partir do começo do segmento inicial do percorredor.
