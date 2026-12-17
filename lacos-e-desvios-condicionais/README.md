# Laços e Desvios condicionais

As declarações condicionais são iniciadas com a palavra-chave <mark style="color:blue;">`Se`</mark> e seguem um padrão de sintaxe similar à abaixo:

<mark style="color:blue;">**`Se`**</mark>_<mark style="color:red;">**`<expressão condicional>`**</mark>_<mark style="color:red;">**`,`**</mark>

<mark style="color:blue;">`Faça uma coisa`</mark><mark style="color:red;">**`;`**</mark>

<mark style="color:blue;">`Faça outra coisa`</mark><mark style="color:red;">**`.`**</mark>

O bloco de declarações é iniciado após a 1ª vírgula.

**As demais declarações devem ser separadas por ponto e vírgula,&#x20;**<mark style="color:red;">**com exceção da última**</mark>**,&#x20;**_**que deve terminar com um ponto**_**.**

Exemplo:

```
Átribua 10 para um número.
Se o número for maior do que 1,
  Escreva "oi" no console;
  Retorne.
```

{% hint style="warning" %}
<mark style="color:orange;">**O aninhamento de declarações condicionais não é permitido.**</mark>
{% endhint %}

## Laços e iterações

A linguagem possui apenas um tipo de laço, o qual funciona de forma similar a um laço do tipo <mark style="color:orange;">**`while(true)`**</mark> presente em outras linguagens:

Exemplo:

<mark style="color:blue;">**`Itere.`**</mark>

`Adicione 1 para uma contagem.`

`Escreva a contagem no console.`

`Se a contagem for maior do que 10,`` `<mark style="color:red;">**`pare.`**</mark>

<mark style="color:blue;">**`Reitere.`**</mark>

A palavra-chave <mark style="color:blue;">**`Itere`**</mark> indica o ínicio do laço de repetição. Quando o loop começa a partir da primeira linha do corpo da rotina, a keyword "Itere" pode ser omitida.

A palavra-chave <mark style="color:blue;">**`Reitere`**</mark>direciona o fluxo de execução de volta ao início do loop atual.

A palavra chave <mark style="color:red;">**`Pare`**</mark> abandona o laço de repetição, interrompendo a execução do loop e saltando para a linha de código que estiver logo depois do bloco de repetição.

A palavra chave <mark style="color:red;">**`Retorne`**</mark> abandona a rotina atual e devolve o controle de execução à linha seguinte da rotina que chamou a atual.

{% hint style="warning" %}
<mark style="color:orange;">**O aninhamento de laços de iteração não é permitido.**</mark>
{% endhint %}

## Escopo de variáveis em loops

Variáveis locais que forem definidas dentro de um loop continuarão existindo dentro do escopo da rotina atual . Exemplo:

```
Rotina para que se execute o programa:
  Inicialize os componentes.
  Itere.
    Atribua "João" para uma string denominada nome. 
    \ "nome" é a variável local inicializada dentro do escopo do loop
    Se o nome for "João", pare.
  Reitere.
  Escreva o nome para StdOut. 
  \ ^ A variável nome permanece acessível mesmo após o fim do loop
  Feche o programa.
```

## Inicialização de variáveis locais em expressões condicionais

É possível declarar variáveis locais diretamente na expressão condicional. Observe o exemplo abaixo:

```
 Itere.
    Se um número for maior que 10, pare.
    Adicione 1 ao número.    
 Reitere.  
```

## Por que o Português Puro proíbe condicionais aninhadas?

Uma das características mais incomuns do Português Puro é a proibição de condicionais aninhadas.

Exemplo inválido:

{% code overflow="wrap" %}
```
Se o usuário existir,
  Se o usuário estiver ativo,
  Faça algo.
```
{% endcode %}

O compilador emitirá um erro.

Essa restrição não existe por limitações técnicas da linguagem.

Ela foi introduzida deliberadamente para incentivar estruturas de código mais simples e mais fáceis de manter.

### O problema do aninhamento

Em muitas linguagens é comum encontrar código semelhante ao seguinte:

{% code overflow="wrap" %}
```javascript
function processPayment(user, paymentDetails) {
    if (user) {
        if (user.isActive) {
            if (paymentDetails) {
                return executePayment(user, paymentDetails);
            } else {
                throw new Error("Missing payment details");
            }
        } else {
            throw new Error("User account is inactive");
        }
    } else {
        throw new Error("User not found");
    }

```
{% endcode %}

&#x20;&#x20;

À medida que novas verificações são adicionadas, o código se desloca progressivamente para a direita.

Esse padrão é frequentemente chamado de:

* Código Hadouken;
* Arrow Code;
* Pyramid of Doom.

Quanto maior o nível de aninhamento, maior a dificuldade para compreender o fluxo de execução.

### O caminho feliz escondido

Observe que o objetivo principal da função acima é executar:

executePayment(user, paymentDetails);

Porém essa linha encontra-se enterrada sob diversas camadas de validação.

O leitor precisa analisar várias condições simultaneamente para compreender o que está acontecendo.

### A abordagem adotada pelo Português Puro

Em vez de permitir o aninhamento, a linguagem incentiva a utilização de retornos antecipados.

O mesmo algoritmo pode ser escrito da seguinte forma:

{% code overflow="wrap" %}
```javascript
function processPayment(user, paymentDetails) {
    if (!user) throw new Error("User not found");
    if (!user.isActive) throw new Error("User account is inactive");
    if (!paymentDetails) throw new Error("Missing payment details");
    return executePayment(user, paymentDetails);
}
```
{% endcode %}

A lógica principal permanece em um único nível de indentação.

As condições excepcionais são tratadas imediatamente.

O fluxo principal torna-se mais fácil de identificar.

### Guard Clauses

Esse estilo de programação é conhecido por diversos nomes:

* Early Return Pattern;
* Guard Clause Pattern;
* Bouncer Pattern.

A ideia é simples:

1. verificar condições inválidas primeiro;
2. interromper a execução imediatamente quando necessário;
3. manter o fluxo principal livre de aninhamentos.

Exemplo:

{% code overflow="wrap" %}
```
Rotina para que se processe um cliente:
  Se o cliente for inexistente,
    Retorne.
  Se o cliente estiver bloqueado,
    Retorne.
  Se o cliente estiver inativo,
    Retorne.
  [processamento principal]  
```
{% endcode %}

### Benefícios

A restrição produz diversos efeitos positivos.

#### Menor carga cognitiva

O leitor não precisa acompanhar mentalmente múltiplas condições simultaneamente.

#### Código mais linear

A execução é descrita de cima para baixo sem formar estruturas piramidais.

#### Falha rápida

Condições inválidas são detectadas imediatamente.

#### Facilidade de manutenção

Novas validações podem ser adicionadas sem alterar a estrutura existente da rotina.

### Filosofia

O Português Puro privilegia rotinas compostas por uma sequência de verificações simples seguidas pelo fluxo principal de execução.

Em vez de permitir estruturas profundamente aninhadas, a linguagem incentiva a decomposição do problema em rotinas menores e a utilização de retornos antecipados para tratar condições excepcionais.

## Por que o Português Puro proíbe laços aninhados?

Assim como ocorre com condicionais, o Português Puro não permite o aninhamento de laços de repetição.

Essa restrição foi introduzida deliberadamente para incentivar a decomposição de algoritmos em etapas menores e mais bem definidas.

### O problema dos laços aninhados

Considere o código abaixo:



{% code overflow="wrap" %}
```javascript
// O loop externo lida com as linhas.
for (let linha = 1; linha <= 3; linha++) {
  let textoDaLinha = "";  
  // O loop interno processa as colunas dessa linha.
  for (let coluna = 1; coluna <= 4; coluna++) {
    textoDaLinha += `(${linha},${coluna}) `;
  }
  console.log(textoDaLinha);
}
```
{% endcode %}

Embora seja um padrão comum, ele introduz uma série de questões sobre o fluxo de execução.

Por exemplo:

* O que acontece quando o laço interno termina?
* O que acontece quando ocorre um encerramento antecipado?
* Como abandonar apenas um dos níveis?
* Como abandonar todos os níveis?
* Como retornar para um nível intermediário?

Cada linguagem responde a essas perguntas de forma diferente.

Algumas introduzem:

* break;
* continue;
* break rotulado;
* continue rotulado;
* goto;
* exceções.

À medida que os níveis de aninhamento aumentam, o fluxo de execução torna-se progressivamente mais difícil de acompanhar.

### A multiplicação de fluxos de controle

Considere um algoritmo com cinco níveis de repetição.

Em algum momento pode surgir a necessidade de:

* abandonar apenas o quinto nível;
* abandonar o quarto e o quinto;
* retornar ao terceiro;
* interromper todos os níveis.

Na prática isso equivale à criação de saltos cada vez mais complexos.

Muitas vezes o programador passa mais tempo raciocinando sobre o fluxo de execução do que sobre o problema que está tentando resolver.

### A abordagem do Português Puro

Em vez de permitir múltiplos níveis de repetição dentro da mesma rotina, a linguagem incentiva a decomposição do algoritmo.

Considere:

{% code overflow="wrap" %}
```
Rotina para que se preencha as linhas e colunas:
  Atribua 1 para um número denominado linha.
  Atribua 1 para um número denominado coluna.
  Itere.
    Se a linha for maior ou igual a 3, pare.
    Atribua "" para uma string denominada texto da linha.
    Preencha a coluna usando a linha e o texto da linha.
    Adicione 1 para a linha.
    Escreva o texto da linha no console.
  Reitere.


Rotina para que se preencha uma coluna usando uma linha e uma string denominada texto da linha:
  Itere.
    Se a coluna for maior ou igual a 4, pare.
    Acrescente a linha junto com a coluna para o texto da linha.
    Adicione 1 para a coluna.
  Reitere.

```
{% endcode %}

&#x20;Cada rotina passa a possuir uma responsabilidade específica.

O algoritmo deixa de ser descrito através de níveis de indentação e passa a ser descrito através de nomes.

### Fluxo de controle simplificado

Quando existe apenas um laço por rotina, as palavras-chave possuem significados inequívocos.

#### `Pare`

Abandona o laço atual.

#### `Reitere`

Retorna para o início do laço atual.

#### `Retorne`

Abandona a rotina atual.

Não existe dúvida sobre qual laço será afetado.

Não existem níveis intermediários.

Não existem saltos ambíguos.

### Separação de responsabilidades

Considere novamente o exemplo:

`Preencha as linhas e colunas.`

e

`Preencha a coluna usando a linha e o texto da linha.`

Os nomes das rotinas descrevem explicitamente o propósito de cada etapa.

Isso frequentemente produz código mais legível do que uma sequência de laços aninhados.

### Passagem por referência

Como os parâmetros são passados por referência por padrão, uma rotina pode modificar diretamente os dados recebidos.

Por esse motivo, a decomposição de um algoritmo em múltiplas rotinas normalmente não exige a criação de estruturas de retorno intermediárias.

As alterações realizadas por cada etapa tornam-se imediatamente visíveis para a rotina chamadora.

### Filosofia

O Português Puro parte do princípio de que laços profundamente aninhados geralmente indicam que múltiplas responsabilidades foram agrupadas dentro da mesma rotina.

Em vez de aumentar a complexidade do fluxo de execução através de novos mecanismos de controle, a linguagem incentiva a extração dessas responsabilidades para rotinas independentes e explicitamente nomeadas.

O resultado é um código mais linear, com menos ambiguidades e mais próximo da descrição natural do problema que está sendo resolvido.

<br>
