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

Qualificadorespermitem especializar rotinas sem alterar sua estrutura principal.

Elas tornam possível criar famílias de operações relacionadas, mantendo uma nomenclatura consistente e próxima da linguagem natural.

Em vez de criar nomes artificiais como:

`CentralizeHorizontalmente`

`CentralizeVerticalmente`

o programador pode utilizar:

`Centralize a caixa na segunda caixa (horizontalmente).`

`Centralize a caixa na segunda caixa (verticalmente).`

preservando a legibilidade e a fluidez da linguagem.

Resumo:

### Qualificadores e resolução de rotinas

Qualificadores não são comentários.

Qualificadores não são parâmetros.

Qualificadores participam diretamente do processo de resolução de rotinas realizado pelo compilador.

Considere:

`Rotina para que se centralize uma caixa em uma segunda caixa:`

`Rotina para que se centralize uma caixa em uma segunda caixa (horizontalmente):`

`Rotina para que se centralize uma caixa em uma segunda caixa (verticalmente):`

Para o compilador, essas três declarações representam três rotinas distintas.

O qualificador faz parte da assinatura textual da rotina.

Consequentemente, as seguintes chamadas também são consideradas diferentes:

`Centralize a caixa na segunda caixa.`

`Centralize a caixa na segunda caixa (horizontalmente).`

`Centralize a caixa na segunda caixa (verticalmente).`

Ao encontrar uma chamada, o compilador procura uma rotina cuja assinatura textual corresponda exatamente à frase utilizada, incluindo eventuais observações.

### Observações e sobrecarga semântica

Observações permitem criar múltiplas variantes de uma mesma operação sem a necessidade de inventar novos nomes artificiais.

Por exemplo, em vez de:

`CentralizeHorizontalmente.`

`CentralizeVerticalmente.`

é possível utilizar:

`Centralize a caixa na segunda caixa (horizontalmente).`

`Centralize a caixa na segunda caixa (verticalmente).`

A frase principal permanece a mesma e a observação fornece apenas a informação adicional necessária para distinguir a variante desejada.

Se uma rotina for declarada com um qualificador, esse qualificador deve estar presente durante a chamada.

Exemplo:

`Rotina para que se centralize uma caixa em uma segunda caixa (horizontalmente):`\
`[...]`

A chamada:

`Centralize a caixa na segunda caixa.`

não localizará essa rotina.

Da mesma forma:

`Centralize a caixa na segunda caixa (verticalmente).`

também não localizará essa rotina.

A observação deve corresponder exatamente à utilizada na declaração.

### Filosofia

As observações permitem especializar comportamentos sem abandonar a estrutura natural da frase.

Em vez de aumentar o número de verbos ou criar convenções artificiais de nomenclatura, o Português Puro permite que informações complementares façam parte da própria assinatura textual da rotina.

<br>
