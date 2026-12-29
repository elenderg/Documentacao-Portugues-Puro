---
description: >-
  Este capítulo apresenta o Português Puro e discute alguns de seus conceitos
  fundamentais.
---

# Bem-vindo

### O que você já deveria saber antes de seguir em frente? <a href="#o_que_voce_realmente_ja_deveria_saber" id="o_que_voce_realmente_ja_deveria_saber"></a>

Embora o público alvo da linguagem sejam programadores inciantes, este guia recomenda que você possua alguma experiência prévia em linguagens como C ou Pascal, especialmente se você deseja contribuir com o desenvolvimetno da linguagem ou do compilador. Nesse sentido, você poderá utilizar a linguagem de forma mais plena se tiver algum grau de conhecimento dos seguintes tópicos:

1. **Estruturas de Dados:** Conhecimento de estruturas de dados comuns, como arrays, listas, pilhas, filas, árvores, grafos, etc.
2. **Complexidade de Algoritmos:** Compreensão e análise de complexidade (tempo e espaço) dos algoritmos.
3. **Gerenciamento de Memória:** Existirão situações em que o programador será responsável pelo gerenciamento de memória. Compreender alocação e liberação de memória é crucial para evitar vazamentos de memória e problemas de corrupção.
4. **Depuração e Testes:** Habilidades para depurar código, identificar erros e realizar testes para garantir a funcionalidade e a robustez do programa.
5. **Bibliotecas e APIs:** Familiaridade com o conceito de bibliotecas e APIs para realizar tarefas comuns, como entrada/saída, manipulação de arquivos, redes, etc.
6. **Segurança:** Conhecimento sobre práticas de segurança, por exemplo, vulnerabilidades relacionadas à estouro de buffer.
7. **Controle de Versão:** Familiaridade com sistemas de controle de versão e de comparação de arquivos (_diff_), como Git, para rastrear e gerenciar alterações no código-fonte.
8. **Compreensão de Arquitetura de Computadores:** Ter um entendimento básico da arquitetura x86 irá ajudar na compreensão de certos aspectos de implementação da linguagem.

## O que é Português Puro?

Português Puro é uma linguagem de programação de alto nível, que permite criar programas com maior nível de abstração.

Embora a linguagem possua apenas 2 tipos primitivos, o [conjunto de tipos](tipos-de-dados/) da [biblioteca padrão](biblioteca-padrao.md) inclui tipos numéricos, boolianos, textuais, tipos estruturados e listas duplamente encadeadas. A [biblioteca padrão](biblioteca-padrao.md) oferece rotinas para trabalhar com esses tipos e com recursos do sistema.

O núcleo da linguagem também inclui operadores aritméticos, unários e de concatenação, estruturas de controle e declarações. O compilador e a biblioteca padrão podem ser livremente expandidos para diferentes finalidades.

## Começando a programar com Português Puro

Para começar a aprender Português Puro, você precisará de um ambiente de desenvolvimento adequado.

Aqui está uma breve introdução sobre como dar seus primeiros passos com o Português Puro:

1. Escolha um ambiente de desenvolvimento integrado (IDE) ou editor de texto que suporte o Português Puro, como o [Visual Studio Code](https://code.visualstudio.com/), [Notepad++](https://notepad-plus-plus.org/downloads/) ou o [_PAL-1000_](https://github.com/elenderg/PAL-1000).
2. Abra o IDE e crie um novo arquivo de texto.
3. Escreva o seu código no editor de texto da IDE.
4. Compile e execute o programa para ver os resultados.

O ambiente de desenvolvimento integrado pode variar dependendo da escolha do IDE, mas todos eles oferecem recursos semelhantes para escrever, compilar e executar o código.

{% hint style="info" %}
Uma ferramenta interessante para explorar as capacidades do Português Puro é o [Ambiente de Desenvolvimento Integrado](https://pt.wikipedia.org/wiki/Ambiente_de_desenvolvimento_integrado) (ADI) [PAL-1000](https://github.com/elenderg/PAL-1000), que permite escrever, compilar e executar programas na linguagem. Seu código-fonte foi escrito inteiramente em Português Puro para demonstrar as capacidades da linguagem como uma [_prova de conceito_](https://pt.wikipedia.org/wiki/Prova_de_conceito). Embora tenha recursos limitados comparados com IDEs modernas, sua abordagem minimalista e iconoclasta mostra que nem tudo precisa ser tão complicado quanto parece.
{% endhint %}

## Compilando seu primeiro programa

Para compilar um programa escrito em Português Puro, basta invocar o compilador através da linha de comando, informando o PATH do projeto a ser compilado.

\
Exemplo:

`C:\compilador.exe D:\caminho do projeto\`

{% hint style="warning" %}
Observação: todos os arquivos a serem compilados devem estar no mesmo diretório e usar a extensão `.pop`. O caminho do projeto pode conter espaços, porém por questões de compatibilidade o nome do executável do compilador não deve conter espaços.

O executável resultante da compilação do projeto será criado diretamente na pasta raiz do projeto. O nome do executável gerado é o mesmo do nome da pasta. O compilador não aceita caminhos relativos como argumento. Para executar o programa gerado, basta abrí-lo diretamente pela linha de comando (caso o tipo do programa seja "console" ou clciando duas vezes, no caso de programas com inteface gráfica visual)
{% endhint %}

## Como obter o compilador?

O compilador pode ser obtido no repositório oficial da linguagem: [https://github.com/elenderg/Portugues-Puro/](https://github.com/elenderg/Portugues-Puro/)

Certifique-se de efetuar o download também do arquivo "Biblioteca Padrão.pop", necessário para a correta execução dos programas escritos na linguagem.

Embora não seja necessário configurar alguma variável de ambiente, recomenda-se mover o compilador para algum PATH do usuário ou do sistema, para invocação imediata a partir da linha de comando.&#x20;
