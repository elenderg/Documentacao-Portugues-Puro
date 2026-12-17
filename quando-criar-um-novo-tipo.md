# Quando criar um novo tipo

Tipos derivados podem ser utilizados para tornar o código mais legível e para especializar comportamentos.

Considere a declaração:

Um caractere é um byte.

O tipo "caractere" possui a mesma representação interna de um byte.

Isso significa que qualquer rotina capaz de receber um byte também será capaz de receber um caractere.

Exemplo:

Rotina para que se dobre o valor de um byte:\
Multiplique o byte por 2.

A rotina acima pode ser utilizada tanto com bytes quanto com caracteres.

#### Especialização de comportamento

Embora tipos derivados sejam compatíveis com seus tipos base, o compilador preserva a identidade de cada tipo durante a resolução das rotinas.

Considere:

Rotina para que se dobre o valor de um byte:\
Multiplique o byte por 2.

Rotina para que se dobre o valor de um caractere:\
\[implementação específica]

Ao receber um caractere, o compilador utilizará a segunda rotina.

Ao receber um byte, utilizará a primeira.

Em outras palavras, o compilador sempre procura a rotina mais específica possível para o tipo fornecido.

#### Redução de tipos

Caso não exista uma rotina específica para o tipo informado, o compilador tentará reduzir o tipo para seus ancestrais até encontrar uma implementação compatível.

Por exemplo:

Um caractere é um byte.

Rotina para que se dobre o valor de um byte:\
Multiplique o byte por 2.

Mesmo não existindo uma rotina específica para caracteres, a chamada continuará válida porque um caractere pode ser reduzido ao tipo byte.

#### Clareza semântica

Mesmo quando não existem rotinas especializadas, tipos derivados ajudam a documentar a intenção do código.

Considere:

Um identificador é um inteiro.\
Uma idade é um inteiro.\
Uma temperatura é um inteiro.

Embora os três tipos possuam a mesma representação interna, eles representam conceitos diferentes.

Uma rotina que recebe uma idade torna-se mais fácil de compreender do que uma rotina que recebe simplesmente um inteiro.

#### Recomendações

Crie um novo tipo quando:

* o valor representar um conceito específico do domínio do problema;
* o significado for mais importante que a representação interna;
* houver possibilidade de comportamentos especializados no futuro;
* diferentes rotinas puderem ser aplicadas ao mesmo tipo base.

Reutilize um tipo existente quando:

* o novo nome não acrescentar significado;
* não houver diferença conceitual relevante;
* o valor for utilizado apenas como dado genérico.

Em geral, recomenda-se modelar os conceitos do problema através de tipos derivados, mesmo quando sua representação interna é idêntica à de um tipo já existente.

### Hierarquia de tipos e resolução de rotinas

Todo tipo derivado possui um tipo ancestral.

Exemplo:

Um byte é um número.\
Um caractere é um byte.\
Um símbolo é um caractere.

Nesse caso, a hierarquia formada é:

número\
&#x20; └─ byte\
&#x20;     └─ caractere\
&#x20;             └─ símbolo

#### Escolha da rotina mais específica

Quando uma rotina é invocada, o compilador procura inicialmente uma implementação que receba exatamente o tipo informado.

Exemplo:

Rotina para que se processe um byte.\
Rotina para que se processe um caractere.\
Rotina para que se processe um símbolo.

Ao processar um símbolo, a terceira rotina será utilizada.

#### Busca por ancestrais

Caso não exista uma rotina compatível com o tipo informado, o compilador passa a procurar implementações para seus ancestrais.

Considere:

Rotina para que se processe um byte.\
Rotina para que se processe um caractere.

Ao processar um símbolo, o compilador não encontra uma rotina específica para símbolos.

Nesse caso ele tenta utilizar uma rotina para caractere.

Como essa rotina existe, ela será utilizada.

#### Continuação da busca

Se não existir uma rotina para caractere, a busca continua:

símbolo → caractere → byte → número

A primeira implementação compatível encontrada será utilizada.

#### Exemplo completo

Um byte é um número.\
Um caractere é um byte.\
Um símbolo é um caractere.

Rotina para que se identifique um número:\
Exiba "Número".

Rotina para que se identifique um byte:\
Exiba "Byte".

Rotina para que se identifique um caractere:\
Exiba "Caractere".

Ao identificar um símbolo, o resultado será:

Caractere

A rotina para “caractere” é a implementação mais específica disponível.

#### Finalidade

Esse mecanismo permite:

* criar tipos mais expressivos;
* reutilizar implementações genéricas;
* especializar comportamentos quando necessário;
* modelar conceitos do domínio sem alterar a representação interna dos dados.

Por esse motivo, tipos derivados não devem ser vistos apenas como nomes alternativos para tipos existentes. Eles também participam da seleção automática das rotinas mais apropriadas.

<br>
