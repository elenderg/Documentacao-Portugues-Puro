# Assinaturas de Rotinas

No Português Puro, uma rotina é identificada por uma assinatura textual.

Essa assinatura é formada pela combinação de:

* palavras literais;
* tipos de parâmetros;
* observações;
* cabeçalhos alternativos.

O compilador utiliza essas informações para localizar a rotina apropriada durante a compilação.

### Nome da rotina

O nome de uma rotina começa imediatamente após a expressão:

para que se

Exemplo:

Rotina para que se acrescente zeros para uma string até chegar em um número:

Neste caso, a assinatura textual pode ser representada como:

acrescente zeros para \[string] até chegar em \[número]

onde:

* string representa um parâmetro;
* número representa um parâmetro;
* todas as demais palavras fazem parte da assinatura textual.

### Cabeçalhos alternativos

Uma rotina pode possuir múltiplos cabeçalhos.

Exemplo:

Rotina para que se adicione zeros no final de uma string até chegar em um número;

Rotina para que se insira zeros no final de uma string até chegar em um número;

Rotina para que se posponha zeros para uma string até alcançar um número;

Rotina para que se acrescente zeros para uma string até atingir um número;

Rotina para que se acrescente zeros para uma string até chegar em um número:\
\[...]

Todos os cabeçalhos acima referem-se à mesma implementação.

Isso permite que diferentes formulações da mesma ideia sejam utilizadas pelo programador.

#### Regras

Todos os cabeçalhos alternativos devem possuir:

* a mesma quantidade de parâmetros;
* tipos compatíveis para cada parâmetro.

Caso contrário, o compilador emitirá um erro.

### Identificação de parâmetros

Durante a leitura do cabeçalho, o compilador procura artigos indefinidos.

Exemplos:

* um;
* uma;
* uns;
* umas.

Ao encontrar um artigo indefinido, o compilador assume que um parâmetro está sendo declarado.

Exemplo:

Rotina para que se acrescente zeros para uma string até chegar em um número:

Neste caso são identificados dois parâmetros:

* string;
* número.

### Fim do nome do parâmetro

Após identificar o início de um parâmetro, o compilador continua lendo palavras até encontrar um delimitador.

Esse delimitador determina o fim do nome do parâmetro.

#### Verbos

Exemplo:

Rotina para que se determine se um número é positivo:

O verbo:

é

encerra a identificação do parâmetro.

O parâmetro reconhecido é:

número

e não:

número é positivo

#### Preposições

Exemplo:

Rotina para que se acrescente zeros para uma string até chegar em um número:

A preposição:

até

encerra o parâmetro anterior.

#### Conjunções

Conjunções também encerram a identificação do parâmetro atual.

#### Advérbios especiais

Alguns advérbios podem desempenhar a mesma função.

A lista exata depende da configuração do compilador.

#### Artigos indefinidos

Um novo artigo indefinido encerra automaticamente o parâmetro anterior e inicia outro.

Exemplo:

Rotina para que se mova uma caixa usando um número e um segundo número:

O compilador identifica:

* caixa;
* número;
* segundo número.

### Delimitadores sintáticos

Alguns caracteres especiais também encerram a leitura do parâmetro atual.

#### Ponto e vírgula

Indica o fim de um cabeçalho alternativo.

Exemplo:

Rotina para que se faça algo usando um número;

#### Dois pontos

Indica o fim do cabeçalho principal e o início da implementação.

Exemplo:

Rotina para que se faça algo usando um número:\
\[...]

Cada rotina deve possuir exatamente um cabeçalho terminado em dois pontos.

#### Parênteses

Observações delimitadas por parênteses fazem parte da assinatura textual.

Exemplo:

Rotina para que se centralize uma caixa em uma segunda caixa (horizontalmente):

Neste caso:

(horizontalmente)

integra a assinatura da rotina e participa do processo de resolução.

### Representação conceitual

Considere:

Rotina para que se acrescente zeros para uma string até chegar em um número:

Internamente, o compilador interpreta algo próximo de:

acrescente zeros para \[string] até chegar em \[número]

A frase é composta por:

* palavras literais;
* marcadores de parâmetros.

É essa estrutura que será utilizada posteriormente para localizar chamadas compatíveis.

### Ordem dos parâmetros

A ordem textual dos parâmetros não é o fator determinante para sua identificação.

Cada parâmetro possui identidade própria dentro da assinatura.

O processo de resolução utiliza essas informações para determinar qual valor corresponde a cada parâmetro.

Os detalhes desse mecanismo são descritos na seção "Resolução de Parâmetros".

### Filosofia

O Português Puro trata a assinatura de uma rotina como uma frase estruturada da língua portuguesa.

Em vez de separar rigidamente nome, parâmetros e modificadores, a linguagem interpreta toda a construção textual e utiliza essa estrutura para localizar a implementação apropriada.

<br>
