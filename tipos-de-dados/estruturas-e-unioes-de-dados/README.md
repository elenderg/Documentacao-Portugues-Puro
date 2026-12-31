# Estruturas e uniões de dados

Uma estrutura (também chamada de registro) é um [tipo](https://wiki.freepascal.org/Type) de dados altamente estruturado. Eles são amplamente usados para agrupar itens relacionados.

Em português Puro, [estruturas](https://en.wikipedia.org/wiki/Record_\(computer_science\)) são [estruturas de dados](https://pt.wikipedia.org/wiki/Estrutura_de_dados) que permitem que você defina um novo [tipo de dados](https://pt.wikipedia.org/wiki/Tipo_de_dado) personalizado que contém um conjunto de campos (ou membros), onde cada campo pode ter um tipo de dado diferente. Essa é uma parte fundamental da linguagem, pois permite criar estruturas de dados complexas para representar informações de maneira organizada. Aqui estão alguns detalhes adicionais.

Enquanto estruturas de dados simples como [vetores](https://wiki.freepascal.org/Array) or conjuntos consistem de elementos do mesmo tipo, uma estrutura pode consistir de elementos de diferentes tipos e pode ser muito complexo. Cada parte separada de uma estrutrua é chamada de _campo_.

**Declaração de Estruturas:** A sintaxe para declarar uma estrutura em Português Puro é a seguinte:

<mark style="color:blue;">**`<artigo indefinido>`**</mark><mark style="color:purple;">**`<nome do tipo>`**</mark>_<mark style="color:orange;">**`<é uma estrutura com>`**</mark>_<mark style="color:red;">**`<lista de campos>`**</mark><mark style="color:$info;">**<**</mark><mark style="color:$info;">ponto final></mark>

Exemplo:

```
Uma string é uma estrutura com 
  Um caractere inicial e 
  Um caractere final.
```

Uma estrutura vazia ocupa **0 bits** na memória (Uma declaração de tipo vazia pode não consumir memória enquanto definição, mas uma instância de tamanho zero pode apresentar particularidades dependendo da implementação). O programador pode definir estruturas de qualquer comprimento adicionando "campos" ou "membros" ao protótipo da estrutura. Esses campos podem ser de qualquer tipo.

O tamanho da estrutura é, em via de regra, igual à soma do tamanho de seus campos.

A estrutura do exemplo acima contém 02 membros do tipo ponteiro: o **caractere inicial** e o **caractere final**. Perceba que os campos não foram explicitamente nomeados. O compilador irá atribuir o mesmo nome do tipo ao nome do campo. Porém este tipo de declaração de campo só funcionará se estes tipos já estiverem declarados previamente em algum lugar do código-fonte do projeto (caso contrário o compilador emitiria uma mensagem de erro informando que o tipo de dado declarado não foi reconhecido).

Portanto é recomendado nomear os campos sempre que possível.

A sintaxe geral é para declaração de campos nomeados é:

<mark style="color:red;">**`<artigo indefinido>`**</mark> <mark style="color:purple;">**`<tipo>`**</mark> <mark style="color:blue;">**`<denominado>`**</mark> <mark style="color:green;">**`<nome>`**</mark>**`<separador de campo>`**

Onde \<separador de campo> pode corresponder a um "e", "," ou um ponto final no caso do último campo da estrutura.

Exemplos:

```
Uma string é uma estrutura com 
  Um ponteiro denominado caractere inicial e 
  Um ponteiro denominado caractere final.
```

```
Um DEVMODE é uma estrutura com
\ Contém informações sobre a inicialização de uma impressora ou monitor de vídeo.
  32 bytes denominados dmDeviceName,
  Uma word denominada dmSpecVersion,
  Uma word denominada dmDriverVersion,
  Uma word denominada dmSize,
  Uma word denominada dmDriverExtra,
  Um número denominado dmFields,
  Uma word denominada dmOrientation,
  Uma word denominada dmPaperSize,
  Uma word denominada dmPaperLength,
  Uma word denominada dmPaperWidth,
  Uma word denominada dmScale,
  Uma word denominada dmCopies,
  Uma word denominada dmDefaultSource,
  Uma word denominada dmPrintQuality,
  Uma word denominada dmColor,
  Uma word denominada dmDuplex,
  Uma word denominada dmYResolution,
  Uma word denominada dmTTOption,
  Uma word denominada dmCollate,
  32 bytes denominados dmFormName,
  Uma word denominada dmLogPixels,
  Um número denominado dmBitsPerPel,
  Um número denominado dmPelsWidth,
  Um número denominado dmPelsHeight,
  Um número denominado dmDisplayFlags,
  Um número denominado dmDisplayFrequency,
  Um número denominado dmICMMethod,
  Um número denominado dmICMIntent,
  Um número denominado dmMediaType,
  Um número denominado dmDitherType,
  Um número denominado dmReserved1,
  Um número denominado dmReserved2.
```

## Uniões de dados

Uma união é um valor que pode ter várias representações ou formatos dentro da mesma posição na memória.

**É possível criar uma "**[**união**](https://en.wikipedia.org/wiki/Union_type)[ **de dados**](https://en.wikipedia.org/wiki/Union_type)**" utilizando a palavra-chave&#x20;**<mark style="color:red;">**sob**</mark>**.**

Exemplo:

```
Um número é uma estrutura com
  Um primeiro byte,
  Um segundo byte,
  Um terceiro byte,
  Um quarto byte,
  Uma word de ordem inferior sob o primeiro byte,
  Uma word de ordem superior sob o terceiro byte.
  
Uma word é uma estrutura com
  Um byte inicial e 
  Um byte final.
```

A estrutura <mark style="color:blue;">`número`</mark>, será armazenada da seguinte forma:<br>

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

Sendo que cada <mark style="color:blue;">`word`</mark> será armazenada da seguinte forma:

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

Observações:

* Um campo pode sobrepor mais de um campo ao mesmo tempo.&#x20;
* Os campos sobrepostos não precisam possuir tamanhos compatíveis.
* É possível utilizar mais de uma sobreposição na mesma estrutura.
* A ordem de declaração dos campos de uma estrutura influencia a sua respectiva disposição na memória. O compilador tenta alinhar os campos em valores múltiplos de 4 bytes.
* Como a região de memória é compartilhada pelos membros, ambos os campos ficam "ativos" quando são inicializados. Escrever em um campo pertencente a uma união altera o valor dos campos unidos e vice-versa. Ao ler o valor de um campo pertecente a uma união o que irá mudar será apenas como o tipo do dado é interpretado, não seu valor na memória.
* Não há diferenças entre estruturas declaradas pelo programador e estruturas utilizadas para interoperabilidade com APIs externas.

Exemplo:

{% code overflow="wrap" lineNumbers="true" %}
```
[TIPOS]
Um número é uma estrutura com
  Um byte denominado primeiro byte,
  Um byte denominado segundo byte,
  Um byte denominado terceiro byte,
  Um byte denominado quarto byte, \ 4 bytes = 32 bits
  Uma word denominada word de ordem inferior sob o primeiro byte,
  Uma word denominada word de ordem superior sob o terceiro byte. \ A word de ordem superior vem depois devido à extremidade (ordenação) dos processadores x86

[VARIÁVEIS GLOBAIS]

O teste é um número.

[ROTINAS]

Rotina para que se execute o programa:
  Demonstre o uso de união de dados usando o teste.

Rotina para que se demonstre o uso de união de dados usando um número:
  Atribua 01 [$01] para o primeiro byte deste teste.
  Atribua 02 [$02] para o segundo byte deste teste.
  Atribua 03 [$03] para o terceiro byte deste teste.
  Atribua 04 [$04] para o quarto byte deste teste.
  Converta o teste para uma cifra hexadecimal denominada cifra de teste.
  Converta o primeiro byte deste teste para uma cifra hexadecimal denominada primeira cifra.
  Converta o segundo byte deste teste para uma cifra hexadecimal denominada segunda cifra.
  Converta o terceiro byte deste teste para uma cifra hexadecimal denominada terceira cifra.
  Converta o quarto byte deste teste para uma cifra hexadecimal denominada quarta cifra.
  Escreva "O valor hexadecimal do número de teste é: " junto com a cifra de teste junto com o texto CRLF para STDOUT.
  Escreva "O valor hexadecimal do primeiro byte do número de teste é: " junto com a primeira cifra junto com o texto CRLF para STDOUT.
  Escreva "O valor hexadecimal do segundo byte do número de teste é: " junto com a segunda cifra junto com o texto CRLF para STDOUT.
  Escreva "O valor hexadecimal do terceiro byte do número de teste é: " junto com a terceira cifra junto com o texto CRLF para STDOUT.
  Escreva "O valor hexadecimal do quarto byte do número de teste é: " junto com a quarta cifra junto com o texto CRLF para STDOUT.
  Escreva "O valor da word de ordem inferior do número de teste é: " junto com a word de ordem inferior deste teste junto com o texto CRLF para STDOUT.
  Escreva "O valor da word de ordem superior do número de teste é: " junto com a word de ordem superior deste teste junto com o texto CRLF para STDOUT.
```
{% endcode %}

A saída será:

{% code overflow="wrap" lineNumbers="true" %}
```
 O valor hexadecimal do número de teste é: 04030201
 O valor hexadecimal do primeiro byte do número de teste é: 01
 O valor hexadecimal do segundo byte do número de teste é: 02
 O valor hexadecimal do terceiro byte do número de teste é: 03
 O valor hexadecimal do quarto byte do número de teste é: 04
 O valor da word de ordem inferior do número de teste é: 0201
 O valor da word de ordem superior do número de teste é: 0403
```
{% endcode %}

Perceba que a união de dados da `word de ordem inferior` englobou tanto o `primeiro byte` quanto o `segundo byte` da estrutura `número`.

Alterar o valor dos bytes diretamente alterou o valor das words, e consequentemente o valor final da variável `teste`.

