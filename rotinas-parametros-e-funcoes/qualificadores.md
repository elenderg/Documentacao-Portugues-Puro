---
description: >-
  No Português Puro, parênteses não são utilizados para agrupamento de
  expressões. Em vez disso, eles são utilizados para fornecer informações
  complementares a uma rotina, permitindo distinguir construç
---

# Qualificadores

Essas informações complementares são chamadas de qualificadores.

### Motivação

Considere as seguintes rotinas:

`Rotina para que se centralize uma caixa em uma segunda caixa:`\
`Centralize a caixa na segunda caixa (horizontalmente).`\
`Centralize a caixa na segunda caixa (verticalmente).`

`Rotina para que se centralize uma caixa em uma segunda caixa (horizontalmente):`\
`[...]`

`Rotina para que se centralize uma caixa em uma segunda caixa (verticalmente):`\
`[...]`

À primeira vista, as três rotinas parecem possuir o mesmo nome:

`Centralize uma caixa em uma segunda caixa`

Entretanto, as duas últimas acrescentam observações que especificam exatamente qual comportamento deve ser executado.

### Como funcionam

Um qualificador é um texto adicional colocado entre parênteses.

Exemplo:

`(horizontalmente)`

ou:

`(verticalmente)`

Esse texto passa a fazer parte da identificação da rotina.

Assim, as seguintes rotinas são consideradas distintas:

`Rotina para que se centralize uma caixa em uma segunda caixa (horizontalmente):`

`Rotina para que se centralize uma caixa em uma segunda caixa (verticalmente):`

Embora compartilhem a mesma frase principal, elas representam operações diferentes.

### Chamada de rotinas com observações

Uma rotina definida com observações deve ser chamada utilizando a mesma observação.

Exemplo:

`Centralize a caixa na segunda caixa (horizontalmente).`

O compilador utilizará a observação para localizar a implementação correta.

### Qualificadores não são parâmetros

Considere:

`Centralize a caixa na segunda caixa (horizontalmente).`

A palavra horizontalmente não é um parâmetro.

Ela também não representa uma variável.

O qualificador faz parte do nome da rotina.

Por esse motivo, as seguintes construções representam rotinas diferentes:

`Centralize a caixa na segunda caixa.`

`Centralize a caixa na segunda caixa (horizontalmente).`

`Centralize a caixa na segunda caixa (verticalmente).`

### Redução de ambiguidades

Qualificadores são particularmente úteis quando uma mesma ação pode ser realizada de maneiras diferentes.

Exemplos:

`Converta o valor para uma string (hexadecimal).`

`Converta o valor para uma string (decimal).`

`Converta o valor para uma string (binária).`

Ou:

`Ordene a lista (crescentemente).`

`Ordene a lista (decrescentemente).`

Em todos os casos, o qualificador permite especificar claramente a variante desejada da operação.

### Relação com os parênteses

Os caracteres:

`(`\
`)`

não possuem a função tradicional encontrada em muitas linguagens de programação.

Eles não alteram precedência de operadores.

Eles não agrupam expressões.

Eles são utilizados para delimitar os qualificadores.

### Filosofia

Qualificadores mantêm nomes relacionados consistentes, acrescentando apenas o detalhe que distingue cada comportamento. Eles fazem parte da assinatura textual da rotina, não são comentários nem parâmetros. Para mais detalhes sobre assinaturas, consulte [Assinaturas de rotinas](assinaturas-de-rotinas.md).

<br>
