---
description: >-
  Campos computados permitem associar informações derivadas a uma estrutura sem
  que seja necessário adicionar novos membros à sua definição.
---

# Campos Computados

{% hint style="info" %}
Diferentemente dos campos normais, um campo computado não ocupa espaço em memória. Seu valor é calculado sob demanda através de uma rotina especialmente reconhecida pelo compilador.
{% endhint %}

### Motivação

Considere a seguinte estrutura:

```
Um retângulo é uma estrutura com
Uma posição denominada posição X1,
Uma posição denominada posição Y1,
Uma posição denominada posição X2,
Uma posição denominada posição Y2.
```

Os membros acima armazenam diretamente os limites do retângulo.

Entretanto, diversas informações podem ser derivadas desses valores.

Por exemplo:

* centro do retângulo;
* largura;
* altura;
* área;
* perímetro.

Essas informações não precisam necessariamente ser armazenadas. Em muitos casos é mais conveniente calculá-las quando necessário.

### Declarando um campo computado

Campos computados são definidos através de uma rotina especial.

Exemplo:

{% code overflow="wrap" %}
```
Rotina para que se atribua o centro dum retângulo para uma localização:
Atribua a posição X1 deste retângulo mais a posição X2 deste retângulo à posição X desta localização.
Atribua a posição Y1 deste retângulo mais a posição Y2 deste retângulo à posição Y desta localização.
Divida a localização por 2.
```
{% endcode %}

Embora a estrutura retângulo não possua um membro denominado centro, a rotina acima permite que ele seja utilizado como se existisse.

### Utilização

Após a declaração da rotina, o campo computado pode ser utilizado normalmente.

Exemplos:

Atribua o centro deste retângulo para uma localização.

Calcule a distância entre a localização e o centro deste retângulo.

O compilador detecta automaticamente que o membro solicitado não existe fisicamente na estrutura e utilizará a rotina correspondente para obter seu valor.

### Regras de declaração

Para que uma rotina seja reconhecida como responsável por um campo computado, ela deve obedecer à estrutura abaixo:

Rotina para que se atribua o CAMPO duma ESTRUTURA para um TIPO DE RETORNO:

#### Regra 1: iniciar com "atribua"

A rotina obrigatoriamente deve iniciar com:

para que se atribua

Outros verbos não são reconhecidos para a criação de campos computados.

Exemplo válido:

Rotina para que se atribua o centro dum retângulo para uma localização:

Exemplo inválido:

Rotina para que se calcule o centro dum retângulo:

#### Regra 2: nome do campo computado

O nome do campo computado deve aparecer imediatamente após:

atribua o\
atribua a\
atribua os\
atribua as

Exemplo:

Rotina para que se atribua o centro dum retângulo para uma localização:

Neste caso: centro é o nome do campo computado.

#### Regra 3: posição do nome do campo

O nome do campo deve aparecer antes da palavra:

* dum;
* duma;
* duns;
* dumas.

Exemplo:

Rotina para que se atribua a área dum retângulo para um número:

Neste caso: área é o campo computado.

#### Regra 4: identificação da estrutura

O nome da estrutura deve aparecer imediatamente após:

* dum;
* duma;
* duns;
* dumas.

Exemplo:

Rotina para que se atribua o centro dum retângulo para uma localização:

Neste caso: retângulo é a estrutura associada ao campo computado.

O nome informado deve corresponder a uma estrutura previamente definida.

Caso contrário, o compilador emitirá um erro informando que o tipo não foi encontrado.

O Exemplo abaixo:

Rotina para que se atribua o centro dum polígono para uma localização:

Ocasionará um erro se o tipo polígono não estiver definido no projeto.

#### Regra 5: posição da estrutura

A estrutura associada ao campo computado deve aparecer imediatamente antes da palavra:

para

Exemplo:

Rotina para que se atribua o centro dum retângulo para uma localização:

Neste caso: retângulo é a estrutura utilizada para o cálculo.

#### Regra 6: tipo de retorno

Após a palavra:

para

deve ser informado o tipo que receberá o resultado calculado.

Exemplo:

Rotina para que se atribua o centro dum retângulo para uma localização:

Neste caso: localização é o tipo do valor produzido pela rotina.

Embora a rotina não utilize uma instrução explícita de retorno, esse parâmetro funciona conceitualmente como o tipo de retorno da operação.

O compilador utilizará essa informação para determinar onde o valor calculado poderá ser armazenado.

### Campos computados não são membros reais

Considere a estrutura:

Um retângulo é uma estrutura com\
Uma posição denominada posição X1,\
Uma posição denominada posição Y1,\
Uma posição denominada posição X2,\
Uma posição denominada posição Y2.

Nenhum membro chamado centro existe nessa estrutura.

O campo computado é apenas uma interpretação especial realizada pelo compilador quando encontra expressões compatíveis.

Por esse motivo, programadores que consultarem apenas a definição da estrutura não encontrarão esses membros adicionais.

### Funcionamento interno

Ao encontrar uma expressão como:

o centro deste retângulo

o compilador procura uma rotina compatível com o padrão:

Rotina para que se atribua o centro dum retângulo para ...

Se uma rotina apropriada for encontrada, ela será utilizada para produzir o valor solicitado.

Caso contrário, o compilador tratará a expressão como uma tentativa de acesso a um membro inexistente e emitirá um erro.

### Filosofia

Campos computados permitem expandir o comportamento de estruturas já existentes sem modificar sua definição original.

Essa abordagem torna possível disponibilizar informações derivadas utilizando a mesma sintaxe empregada para membros reais, mantendo o código mais próximo da linguagem natural e reduzindo a necessidade de armazenar valores redundantes.

<br>
