# Strings e caracteres

## Caracteres

O compilador trabalha com os caracteres constantes na [code page](https://en.wikipedia.org/wiki/Code_page) [Windows 1252](https://en.wikipedia.org/wiki/Windows-1252) ([ISO-8859-1](https://pt.wikipedia.org/wiki/ISO/IEC_8859-1)).

A lista é composta de 256 caracteres, incluindo [caracteres de controle](https://pt.wikipedia.org/wiki/Caractere_de_controle).

``␀ ␁ ␂ ␃ ␄ ␅ ␆ ␇ ␈ ␉ ␊ ␋ ␌ ␍ ␎ ␏ ␐ ␑ ␒ ␓ ␔ ␕ ␖ ␗ ␘ ␙ ␚ ␛ ␜ ␝ ␞ ␟ ! " # $ % & ' ( ) * + , - . / 0 1 2 3 4 5 6 7 8 9 : ; < = > ? @ A B C D E F G H I J K L M N O P Q R S T U V W X Y Z [ \ ] ^ _ ` a b c d e f g h i j k l m n o p q r s t u v w x y z { | } ~ ? € ‚ ƒ „ … † ‡ ˆ ‰ Š ‹ Œ Ž ‘ ’ “ ” • – — ˜ ™ š › œ ž Ÿ ¡ ¢ £ ¤ ¥ ¦ § ¨ © ª « ¬ ® ¯ ° ± ² ³ ´ µ ¶ · ¸ ¹ º » ¼ ½ ¾ ¿ À Á Â Ã Ä Å Æ Ç È É Ê Ë Ì Í Î Ï Ð Ñ Ò Ó Ô Õ Ö × Ø Ù Ú Û Ü Ý Þ ß à á â ã ä å æ ç è é ê ë ì í î ï ð ñ ò ó ô õ ö ÷ ø ù ú û ü ý þ ÿ``

Abaixo temos a implementação do tipo caractere:

`Um caractere é um byte.` <mark style="color:blue;">\ 1 byte = 8 bits</mark>

Um byte são 8 bits sequenciais de dados binários. São números sem sinal, com valores variando de 0 a 255.

Como os caracteres nada mais são do que um tipo derivado do tipo byte, é possível utilizar as mesmas operações aritméticas comuns (soma, subtração, etc).

## Strings

Strings são delimitadas com aspas duplas.

_Exemplo:_

`O servidor SMTP padrão é uma string igual a`<mark style="color:blue;">`"localhost"`</mark>`.`

`Atribua`<mark style="color:blue;">`"José"`</mark>`ao nome desta pessoa.`

`Se o nome desta pessoa for`<mark style="color:blue;">`"João"`</mark>`, retorne.`

Utilizamos aspas duplas como [caractere de escape](https://pt.wikipedia.org/wiki/Caractere_de_escape).

_Exemplo:_

` Atribua`` `` `<mark style="color:blue;">`"Erro. A palavra chave ""`</mark><mark style="color:green;">`Itere`</mark><mark style="color:blue;">`"" não foi localizada."`</mark>` `` ``à mensagem de erro. `

No código abaixo temos a implementação do tipo string:

> Uma string é uma <mark style="color:blue;">estrutura</mark> com
>
> Um caractere inicial e
>
> Um caractere final.

_Sendo que_

> Um caractere inicial é um ponteiro <mark style="color:blue;">\[que aponta]</mark> para um byte.
>
> Um caractere final é um ponteiro <mark style="color:blue;">\[que aponta]</mark> para um byte.

Perceba que o compilador armazena "strings" em duas partes:

1. Uma <mark style="color:blue;">`estrutura`</mark> com um par de _ponteiros de bytes_ denominados<mark style="color:blue;">`caractere inicial`</mark> e <mark style="color:blue;">`caractere final`</mark>, e
2. Um array dinâmico que contém os bytes reais da string, de forma similar à imagem abaixo:

<figure><img src="../../.gitbook/assets/image (6).png" alt="Figura 1 - Representação de um array com os dados da string, contendo o caractere o endereço na memória."><figcaption><p>Figura 1 - Representação de um array com os dados da string, contendo o caractere o endereço na memória.</p></figcaption></figure>

Observação: os números no diagrama acima, são endereços fictícios.

Uma string é considerada <mark style="color:blue;">`em branco`</mark> se o caractere inicial for inexistente (ou seja, nenhuma memória foi alocada ainda) ou se o endereço do <mark style="color:blue;">`caractere final`</mark> for menor do que o endereço do <mark style="color:blue;">`caractere inicial`</mark> (o que permite ao compilador realizar pré-alocação de memória).

As strings são alocadas dinamicamente e podem ter qualquer comprimento - mas a memória de strings é gerenciada inteiramente (e de forma muito eficiente) pelo compilador, quase como se fossem alocadas estaticamente. Em outras palavras, você não precisa se preocupar com elas, pois o compilador gerencia a alocação e desalocação de forma automática.

{% hint style="info" %}
Diferentemente da linguagem C, as strings em Português Puro não são finalizadas com o caractere nulo. Isto é, após o caractere final da string pode haver qualquer outro valor. O que determina o final da string é o endereço do caractere final.&#x20;
{% endhint %}

Caso seja necessário é possível acrescentar o caractere null para o final de uma string. Veja o exemplo abaixo:

{% code overflow="wrap" lineNumbers="true" %}
```
Rotina para que se envie uma string para alguma bliblioteca externa:
  Acrescente o caractere null após a string.
  Chame a função "Nome_da_Funcao" da biblioteca "Nome_da_Biblioteca.dll" com o caractere inicial desta string solicitando um número denominado status de erro.
```
{% endcode %}

## Manipulando strings

Na Biblioteca padrão existem diversas rotinas para manipulação de strings.

Exemplos de statements:

`ATRIBUA "valor literal" PARA uma string.`

`ATRIBUA a variável de exemplo PARA a string.`

`ACRESCENTE "texto de exemplo" PARA a string.`

`INSIRA "foo" nesta STRING antes desse caractere de espaço.`

`REMOVA O CARACTERE INICIAL DESSA string.`

`REMOVA O CARACTERE FINAL DESSA STRING.`

`PREENCHA a string COM o caractere USANDO a quantidade.`

`REMOVA OS CARACTERES INICIAIS DESSA string USANDO a quantidade.`

`REMOVA OS CARACTERES FINAIS DESSA string COM a quantidade.`

`REMOVE OS CARACTERES DESSA string usando a substring.`

Você também pode alterar uma string para deixar o texto em **LETRAS MAIÚSCULAS** ou em **letras minúsculas**. (Ou alterar apenas a primeira letra para letras maiúsculas).

E você pode, é claro, obter o comprimento de uma string, em bytes.

Exemplo:

`Atribua "João" para uma string.`

`Atribua o comprimento desta string para um número.`

Além disso, você pode concatenar strings com strings — e outros tipos de dados — usando o operador <mark style="color:blue;">`junto com`</mark> ou <mark style="color:blue;">`seguido de`</mark>.

Exemplo:

`Atribua o nome`` `<mark style="color:blue;">`junto com`</mark>` ``o sobrenome para uma string.`

`Escreva "Erro #"`` `<mark style="color:blue;">`junto com`</mark>` ``o número do erro`` `<mark style="color:blue;">`seguido de`</mark>` ``"." no console.`

Para percorrer ou analisar trechos de uma string, consulte [Subtextos](subtextos.md) e [Percorredores](percorredores.md).

{% hint style="info" %}
As strings não seguem a representação tradicional das strings em C: elas não precisam terminar com um caractere nulo.

Uma string possui ponteiros para seu primeiro e último caracteres, ambos considerados inclusivamente. No caso de uma string vazia, os dois ponteiros apontam endereços cuja diferença equivale a 4 bytes..

Atribuir uma string a outra duplica os dados, em vez de compartilhar a mesma região de memória.

Na concatenação de valores de tipos diferentes, ocorre uma conversão interna para string. O resultado dessa conversão é armazenado em uma variável temporária, sem modificar o valor original.
{% endhint %}

O comprimento de uma string é medido em bytes.&#x20;

A implementação atual utiliza a codificação Windows-1252.

Nessa codificação, cada caractere representável ocupa exatamente um byte. Assim, por exemplo:

```
"João"
```

Possui quatro caracteres e quatro bytes. Os caracteres acentuados, como `ã`, também ocupam apenas um byte nessa codificação.

Caracteres acentuados são tratados como caracteres distintos de seus pares não acentuados.

