# Laços e desvios condicionais

## Condicionais

Uma declaração condicional começa com `Se` e uma vírgula separa a condição do bloco de instruções. Separe as instruções do bloco com ponto e vírgula; a última termina com ponto.

```text
Rotina para que se execute o programa:
  Atribua 10 para um número.
  Se o número for maior do que 1,
    Escreva "oi" no console;
    Retorne.
```

O Português Puro não permite condicionais aninhadas. Para tratar vários casos, escreva condições sucessivas e encerre a rotina quando um caso impedir o processamento:

```text
Rotina para que se processe um cliente:
  Se o cliente for inexistente, retorne.
  Se o cliente estiver bloqueado, retorne.
  Processe o cliente.
```

## Laços e iterações

A linguagem possui um tipo de laço, semelhante a `while (true)`. `Itere` inicia o laço e `Reitere` volta ao início:

```text
Rotina para que se conte:
  Atribua 0 para uma contagem.
  Itere.
    Adicione 1 para a contagem.
    Escreva a contagem no console.
    Se a contagem for maior do que 10, pare.
  Reitere.
```

Quando o laço começa na primeira instrução do corpo da rotina, `Itere` pode ser omitido.

* `Pare` encerra o laço atual.
* `Reitere` volta ao início do laço atual.
* `Retorne` encerra a rotina atual, não apenas o laço.

Laços aninhados também não são permitidos. Para repetir etapas independentes, extraia uma delas para outra rotina.

## Escopo de variáveis em laços

Uma variável local declarada dentro de um laço permanece acessível no restante da rotina:

```text
Rotina para que se execute o programa:
  Itere.
    Atribua "João" para uma string denominada nome.
    Se o nome for "João", pare.
  Reitere.
  Escreva o nome para StdOut.
```

Também é possível declarar uma variável local diretamente na condição:

```text
Itere.
  Se um número for maior do que 10, pare.
  Adicione 1 ao número.
Reitere.
```

Como `Retorne` encerra a rotina, uma saída antecipada pode impedir a liberação de recursos que viria depois do laço. Veja [Lidando com vazamentos de memória em laços](lidando-com-vazamentos-de-memoria-em-lacos.md).
