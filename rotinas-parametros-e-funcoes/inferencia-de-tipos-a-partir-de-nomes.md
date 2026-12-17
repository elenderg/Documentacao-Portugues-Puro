# Inferência de Tipos a Partir de Nomes

Em Português Puro, o compilador é capaz de inferir automaticamente o tipo de muitas variáveis e parâmetros a partir de seus nomes.

Isso reduz a necessidade de declarações explícitas e permite utilizar identificadores mais naturais e descritivos.

### Variáveis locais

Considere o exemplo:

Atribua "João" para uma nova string.

Ao processar essa instrução, o compilador:

1. identifica o tipo string;
2. cria uma variável local denominada nova string;
3. inicializa a variável com o valor "João".

O nome completo da variável passa a ser:

nova string

Porém seu tipo é apenas:

string

### O valor atribuído não participa da inferência

A inferência não depende necessariamente do valor atribuído.

Considere:

Um par de números fracionários é uma estrutura com\
Uma fração e\
Uma segunda fração.

Embora o tipo:

segunda fração

não exista em nenhum lugar do código, o compilador reconhece automaticamente que:

* segunda é apenas um modificador do nome;
* o tipo real é fração.

Portanto ambos os membros possuem o mesmo tipo.

### Modificadores reconhecidos

Durante a análise, o compilador pode identificar determinados qualificadores linguísticos e removê-los para descobrir o tipo base.

Exemplos comuns:

* segundo;
* segunda;
* terceiro;
* terceira;
* quarto;
* quarta;

e outros qualificadores semelhantes.

Assim:

segunda fração

é interpretado como:

tipo: fração

nome: segunda fração

### Inferência em parâmetros

O mesmo mecanismo é utilizado durante a análise dos cabeçalhos de rotina.

Considere:

Rotina para que se adicione um número para um segundo número:

O compilador identifica dois parâmetros.

Primeiro parâmetro:

tipo: número

nome: número

Segundo parâmetro:

tipo: número

nome: segundo número

Embora o texto completo seja diferente, ambos possuem o mesmo tipo.

### Cabeçalhos alternativos

A inferência também é aplicada aos cabeçalhos alternativos.

Considere:

Rotina para que se adicione um número para um ponteiro;

Rotina para que se adicione um número para um segundo número:

Neste caso existem duas assinaturas alternativas para a mesma implementação.

Dependendo do cabeçalho utilizado durante a resolução da rotina, o segundo parâmetro poderá ser interpretado como:

* um ponteiro;
* um segundo número.

### Nome implícito dos parâmetros

Quando nenhum nome explícito é fornecido, o próprio texto utilizado na assinatura passa a ser utilizado como identificador do parâmetro.

Exemplo:

Rotina para que se adicione um número para um segundo número:

Parâmetros gerados:

* número;
* segundo número.

Esses nomes podem ser utilizados normalmente dentro da implementação da rotina.

### Nomeação explícita

Se desejado, o programador pode informar explicitamente o nome de cada parâmetro.

Exemplo:

Rotina para que se adicione um número denominado primeiro número para um segundo número denominado segundo número:

Neste caso:

* o primeiro parâmetro possui tipo número e nome primeiro número;
* o segundo parâmetro possui tipo número e nome segundo número.

### Quando utilizar nomes explícitos

A nomeação explícita é útil quando:

* os parâmetros possuem funções muito diferentes;
* o significado dos argumentos não é óbvio;
* a clareza é mais importante que a concisão.

Entretanto, na maioria dos casos, a inferência automática produz resultados suficientemente claros.

Por esse motivo, parâmetros explicitamente nomeados são relativamente incomuns em código escrito em Português Puro.

### Filosofia

O Português Puro procura reduzir a quantidade de informação redundante presente nos cabeçalhos das rotinas.

Sempre que possível, o compilador utiliza o próprio texto escrito pelo programador para inferir tipos e nomes automaticamente.

Isso permite criar assinaturas mais próximas da linguagem natural sem exigir declarações excessivamente verbosas.

<br>

## Resolução de Rotinas

Uma das características mais importantes do Português Puro é o mecanismo utilizado para localizar a rotina correspondente a uma chamada.

Diferentemente da maioria das linguagens de programação, o compilador não procura apenas uma correspondência textual exata entre o nome da rotina chamada e o nome da rotina declarada.

Em vez disso, ele realiza um processo gradual de resolução, levando em consideração:

* a assinatura textual da rotina;
* os tipos dos parâmetros;
* a hierarquia de tipos;
* equivalências entre determinadas palavras da língua portuguesa;
* cabeçalhos alternativos.

O objetivo é permitir que o código seja escrito de forma mais natural, sem exigir que o programador memorize exatamente a redação utilizada na declaração original da rotina.

### Assinaturas textuais

Toda rotina possui uma ou mais assinaturas textuais.

Considere:

Rotina para que se adicione um número para uma contagem;\
Rotina para que se incremente um número por uma contagem:\
\[...]

Esses dois cabeçalhos descrevem a mesma rotina.

Internamente, cada cabeçalho é transformado em uma estrutura composta por:

* palavras literais;
* parâmetros identificados pelo compilador.

Por exemplo:

adicione \[número] para \[contagem]

e

incremente \[número] por \[contagem]

representam duas assinaturas alternativas da mesma implementação.

### Processo de resolução

Quando o compilador encontra uma chamada de rotina, ele tenta localizar a assinatura mais compatível possível.

Esse processo ocorre em múltiplas etapas.

#### Etapa 1: busca por correspondência exata

O compilador inicialmente procura uma assinatura idêntica à frase utilizada.

Exemplo:

Escreva uma string com uma cor.

Caso exista uma rotina com exatamente essa assinatura, ela será utilizada.

### Redução de tipos

Se uma correspondência exata não for encontrada, o compilador inicia um processo de redução de tipos.

Considere os seguintes tipos:

Uma string é um texto.\
Um nome é uma string.

Ao encontrar:

Escreva o primeiro nome usando a caneta azul.

o compilador pode efetuar reduções sucessivas:

primeiro nome → nome → string

até encontrar uma assinatura compatível.

### Equivalência de palavras

Algumas palavras são consideradas equivalentes durante o processo de resolução.

Por exemplo:

* com
* usando
* desde

podem ser interpretadas como equivalentes caso estejam configuradas como tal pelo compilador.

Assim:

Escreva uma string usando uma cor.

pode corresponder à assinatura:

Escreva uma string com uma cor.

mesmo que as preposições não sejam idênticas.

### Resolução progressiva

As reduções são realizadas gradualmente.

O compilador tenta preservar a maior quantidade possível de informação específica.

Por exemplo:

primeiro nome

é considerado mais específico do que:

nome

que por sua vez é mais específico do que:

string

Da mesma forma:

caneta azul

é mais específico do que:

caneta

que é mais específico do que:

cor

O compilador sempre procura a correspondência mais específica disponível.

### Exemplo

Considere as rotinas:

Rotina para que se escreva uma string com uma cor:

Rotina para que se escreva um nome usando uma caneta:

Ao encontrar:

Escreva o primeiro nome usando a caneta azul.

o compilador poderá efetuar as seguintes reduções:

primeiro nome → nome

caneta azul → caneta

A segunda rotina será selecionada porque exige menos reduções e representa uma correspondência mais específica.

### Ordem das reduções

As reduções são realizadas recursivamente da esquerda para a direita.

O compilador tenta todas as combinações necessárias até encontrar uma correspondência válida.

Caso múltiplas correspondências sejam possíveis, a mais específica será escolhida.

### Falha de resolução

Se todas as possibilidades forem esgotadas e nenhuma assinatura compatível for encontrada, o compilador emitirá um erro.

Exemplo:

ALERTA: Não foi possível localizar uma rotina compatível com a chamada especificada.

### Inferência de tipos em parâmetros

Durante a análise dos cabeçalhos, o compilador identifica automaticamente o tipo de cada parâmetro.

Considere:

Rotina para que se adicione um número para um segundo número:

O compilador identifica:

Primeiro parâmetro:

nome: número\
tipo: número

Segundo parâmetro:

nome: segundo número\
tipo: número

Embora os nomes sejam diferentes, ambos possuem o mesmo tipo.

### Nomes descritivos

Qualquer palavra adicional pode ser utilizada para tornar um parâmetro mais descritivo.

Exemplos:

uma string\
uma nova string\
uma string temporária\
uma string de saída

um número\
um segundo número\
um número máximo\
um número de tentativas

O compilador procura identificar qual parte da expressão corresponde a um tipo conhecido.

Assim:

uma string temporária

gera:

nome: string temporária\
tipo: string

e

um número máximo

gera:

nome: número máximo\
tipo: número

### Cabeçalhos alternativos

Uma rotina pode possuir múltiplas formas de invocação.

Exemplo:

Rotina para que se adicione um número para uma contagem;

Rotina para que se incremente um número por uma contagem;

Rotina para que se acrescente um número em uma contagem:\
\[...]

Todas as assinaturas acima apontam para a mesma implementação.

Durante a resolução, todas são consideradas candidatas válidas.

### Filosofia

O Português Puro não trata chamadas de rotina como simples comparações de texto.

Em vez disso, o compilador interpreta a frase escrita pelo programador, reduz progressivamente os tipos quando necessário e procura a correspondência mais específica disponível.

Essa abordagem permite que o código seja escrito de forma mais natural, aproximando a linguagem de uma descrição textual do problema sem sacrificar a verificação estática realizada durante a compilação.

<br>
