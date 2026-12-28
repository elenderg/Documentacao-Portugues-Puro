---
description: >-
  Ao lidar com entrada e saída de dados, muitas vezes precisamos formatá-los
  para que sua exibição seja efetuada corretamente.
---

# Conversão de tipos

A linguagem permite trabalhar com valores de tipos diferentes por meio de conversões e reinterpretações. Em Português Puro, a conversão de dados é feita de forma explícita. Exemplo:

```
Converta o número para uma string denominada valor.
Converta a string para um número denominado quantidade.
```

#### **Conversões, reinterpretações e acesso à representação interna**

Uma conversão transforma um valor de determinado tipo em um valor de outro tipo. As conversões são realizadas explicitamente pelo programador, geralmente por meio de rotinas da biblioteca padrão.

O programador também pode implementar suas próprias rotinas de conversão. Não há uma lista fechada de conversões permitidas pela linguagem.

O comportamento de cada conversão depende de sua implementação. Quando o valor de origem não pode ser representado integralmente no tipo de destino, pode ocorrer overflow. Em geral, o resultado é obtido por truncamento, mas esse comportamento depende da rotina utilizada. Como a biblioteca padrão pode ser modificada pelo programador, também é possível alterar ou substituir essas implementações.

#### **Reinterpretações**

A reinterpretação permite considerar o valor armazenado em uma variável como pertencente a outro tipo, sem realizar uma conversão propriamente dita.

As operações `tal como` e `tal qual` permitem realizar essa reinterpretação. Elas são inteiramente equivalentes entre si.

**Exemplos:**

{% code overflow="wrap" %}
```
Atribua o byte à cifra binária tal como [se a cifra binária fosse] um byte.
Converta a string tal qual uma cifra hexadecimal para um texto hexadecimal.
Converta o ponteiro para uma string tal qual uma cifra hexadecimal.
Converta o trecho tal como  uma cifra hexadecimal para um texto hexadecimal.
Destrinche a variável global tal como [se ela fosse] uma variável.
Destrinche o campo tal como [se ele fosse] uma variável.
Disjuncione logicamente o ponteiro tal como [se ele fosse] um número com o número.
Inicie a folha tal como [se ela fosse] uma folha no modo retrato.
Redimensione a caixa arredondada tal como [se ela fosse] uma caixa usando a fração.
```
{% endcode %}

Diferentemente de uma conversão, a reinterpretação não modifica o valor original, não produz uma cópia e não cria uma referência. O compilador simplesmente ignora a verificação de compatibilidade entre os tipos e passa a interpretar o conteúdo armazenado na variável como se fosse do tipo especificado.

Em princípio, qualquer combinação de tipos pode ser utilizada. Entretanto, reinterpretar um valor como um tipo cuja representação interna seja incompatível com os dados armazenados pode produzir resultados incongruentes com o esperado.

{% hint style="warning" %}
**Atenção:** a reinterpretação não garante que os dados resultantes tenham significado válido para o tipo especificado. Cabe ao programador assegurar que a representação interna seja apropriada para a operação pretendida.
{% endhint %}

