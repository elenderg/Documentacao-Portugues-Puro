---
description: >-
  A precedência é a prioridade em que diferentes tipos de operadores com seus
  operandos são agrupados. A ordem de avaliação diz em que momento cada
  subexpressão é calculada.
---

# Precedência e ordem de avaliação de operadores

Em Português Puro, todos os operadores têm precedência igual; ou seja, eles são avaliados na ordem na qual aparecem, isto é, da esquerda para a direita . A regra permanece mesmo para operações envolvendo multiplicação ou divisão.

Exemplo:

`Atribua 10`` `` `<mark style="color:blue;">**`mais`**</mark>` ``15`` `<mark style="color:blue;">**`menos`**</mark>` ``20`` `<mark style="color:blue;">**`vezes`**</mark>` ``4`` `<mark style="color:blue;">**`dividido por`**</mark>` ``5 para um número.`

O resultado da avaliação será **4**, devido a expressão ter sido avaliada como **((10 + 15 - 20) \* 4)) / 5.**&#x20;

Perceba que **a maioria das linguagens** avaliaria o resultado a expressão como sendo **9**, _já que a expressão teria sido avaliada como_ **(10 + 15 - \[20 \* ⅘]).**

**Eis uma** tabela comparando a avaliação convencional com a avaliação do Português Puro.

| **Expressão** | **Avaliação convencional** | **Português Puro** |
| ------------- | -------------------------- | ------------------ |
| 10 + 5 × 2    | 20                         | 30                 |
| 20 / 5 × 2    | 8                          | 8                  |
| 10 - 5 × 2    | 0                          | 10                 |
| 2 + 3 × 4 - 5 | 9                          | 15                 |

Observações: Não há como agrupar expressões quando o programador deseja deliberadamente alterar a ordem de avaliação. O programador é orientado a refletir sobre a ordem em que ele deseja que as operações ocorram e estruturar as isntruções de seu programa deliberadamente para atingir tal resuldado.

Exemplo:

{% code overflow="wrap" lineNumbers="true" %}
```
Rotina para que se execute o programa:
  Defina "console" como o tipo da aplicação.
  Atribua 9 para um número denominado primeiro termo.
  Atribua 5 para um número denominado segundo termo.
  Efetue o cálculo de produtos notáveis (soma de dois termos) usando o primeiro termo e o segundo termo retornando um número denominado resultado final.Apresente o resultado final.
  Feche o programa.

Rotina para que se efetue o cálculo de produtos notáveis (soma de dois termos) 
  usando 
    um número denominado primeiro termo e 
    um número denominado segundo termo
  retornando
    um número denominado resultado final:
  Escreva "(" junto com o primeiro termo junto com " + " junto com o segundo termo junto com ")² = " junto com a quebra de linha para StdOut.
  Escreva o primeiro termo junto com "² + 2×(" junto com o primeiro termo junto com "×" junto com o segundo termo junto com ") + " junto com o segundo termo junto com "² = " junto com a quebra de linha para StdOut.
  Calcule o quadrado desse primeiro termo e armazene o resultado em um número denominado quadrado do primeiro.
  Calcule o dobro desse primeiro termo e armazene o resultado em um número denominado dobro do primeiro.
  Multiplique o dobro do primeiro pelo segundo termo e armazene o resultado em um número denominado dobro dos dois termos.
  Calcule o quadrado desse segundo termo e armazene o resultado em um número denominado quadrado do segundo.
  Some o quadrado do primeiro com o dobro dos dois termos e armazene o resultado em um número denominado soma dos primeiros termos.
  Some a soma dos primeiros termos com o quadrado do segundo e armazene o resultado no resultado final.
  Escreva o quadrado do primeiro junto com " + " junto com o dobro dos dois termos junto com " + " junto com o quadrado do segundo junto com " = " junto com a quebra de linha para StdOut.

Rotina para que se calcule o quadrado de um número e armazene o resultado em um segundo número:
  Preserve o número.
  Multiplique o número pelo número.
  Atribua o número ao segundo número.

Rotina para que se calcule o dobro de um número e armazene o resultado em um segundo número:
  Preserve o número.
  Adicione o número ao número.
  Atribua o número ao segundo número.

Rotina para que se multiplique um número por um segundo número e armazene o resultado em um terceiro número:
  Preserve o número.
  Preserve o segundo número.
  Multiplique o número pelo segundo número.
  Atribua o número ao terceiro número.

Rotina para que se some um número com um segundo número e armazene o resultado em um terceiro número:
  Preserve o número.
  Preserve o segundo número.
  Adicione o número para o segundo número.
  Atribua o segundo número ao terceiro número.

Rotina para que se apresente um número denominado resultado final:
  Escreva o resultado final para STDOUT.
```
{% endcode %}

E o output é:

{% code overflow="wrap" lineNumbers="true" %}
```
(9 + 5)² =
9² + 2×(9×5) + 5² =
81 + 90 + 25 =
196
```
{% endcode %}

Embora a linguagem possua parênteses, eles são utilizados apenas para diferenciar nomes de rotinas, não podem ser utilizados para agrupar expressões matemáticas. para mais informações sobre esse assunto, consulte o tópico [Qualificadores](../rotinas-parametros-e-funcoes/qualificadores.md).

