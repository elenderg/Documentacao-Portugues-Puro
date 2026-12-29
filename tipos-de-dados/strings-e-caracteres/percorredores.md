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

{% code overflow="wrap" %}
```
A string de exemplo é uma string igual a "The quick brown fox jumps over the lazy dog".

Rotina para que percorra o subtexto de exemplo:
  Lance um subtexto sobre a string de exemplo.
  Lance um percorredor sobre o subtexto.
  Itere.
    Se o segmento final deste percorredor estiver em branco, 
      Escreva "Terminou." junto com o texto CRLF para StdOut;
      Pare.
    Escreva o segmento inicial deste percorredor  junto com o texto CRLF para StdOut.
    Escreva o segmento final deste percorredor  junto com o texto CRLF para StdOut.
    Avance o percorredor até encontrar o próximo espaço.
  Reitere.
```
{% endcode %}

Na instrução `Lance um subtexto sobre a string de exemplo.`, o compilador irá definir o caractere inicial do subtexto como **"T"** (da palavra **The**) e o caractere final como **"g"** (da palavra **dog**).

Ao usar o comando:

`"Lance um percorredor sobre o subtexto"`

Os membros do percorredor ficarão assim:

* cópia da string original = "**The quick brown fox jumps over the lazy dog"**
* segmento inicial = ""
* segmento final = "**The quick brown fox jumps over the lazy dog"**

A partir daí podemos invocar a rotina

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

{% code overflow="wrap" %}
```
The quick brown fox jumps over the lazy dog.
The
quick brown fox jumps over the lazy dog.
The quick
brown fox jumps over the lazy dog.
The quick brown
fox jumps over the lazy dog.
The quick brown fox
jumps over the lazy dog.
The quick brown fox jumps
over the lazy dog.
The quick brown fox jumps over
the lazy dog.
The quick brown fox jumps over the
lazy dog.
The quick brown fox jumps over the lazy
dog.
Terminou.
```
{% endcode %}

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

Subtextos contém ponteiros para os caracteres então precisamos usar a seguinte sintaxe para obter o valor do dado em si:

`O`` `**`conteúdo`**` ``deste`` `**`caractere inicial`**` ``deste`` `**`segmento inicial`**` ``deste`` `**`percorredor`**`.`

É um tanto quanto prolixo, mas não há outra forma.
