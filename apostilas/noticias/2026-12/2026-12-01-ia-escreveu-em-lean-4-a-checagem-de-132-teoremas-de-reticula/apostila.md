# IA escreveu em Lean 4 a checagem de 132 teoremas de reticulados

_2026-12-01 · noticia_

Esta apostila explica o que a Anthropic publicou em 30 de novembro de 2026: quatro artigos sobre reticulados e criptografia baseada em reticulados, com uma formalização em Lean 4 escrita com ajuda de IA. Você vai entender o que são algoritmos galácticos e por que eles não quebram, na prática, os padrões ML-KEM e ML-DSA. Também vai saber o que a verificação por máquina prova e o que ela não prova. No fim, você terá um roteiro de conferência para checar a formalização por conta própria.

## O fato

Em 30 de novembro de 2026, a Anthropic publicou quatro artigos sobre problemas de reticulados e criptografia baseada em reticulados. Junto com eles veio uma formalização em Lean 4, escrita por modelos de IA, que verifica por máquina as demonstrações principais. Segundo o próprio repositório, um modelo Claude interno de pesquisa descobriu os resultados, e modelos de IA escreveram a formalização. O commit associado tem o registro de data e hora 20:54:18 UTC.

Os artigos apresentam algoritmos quânticos novos e reduções de dificuldade. Os autores afirmam que esses algoritmos não são práticos para os conjuntos de parâmetros dos padrões ML-KEM e ML-DSA. Ou seja, o avanço é teórico: ele muda o que se sabe sobre a dificuldade desses problemas, mas não aponta um ataque que funcione contra os padrões em uso.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## Por que isso importa

Reticulados são estruturas matemáticas feitas de pontos regularmente espalhados em um espaço com muitas dimensões. Pense num tabuleiro infinito, mas em muitas dimensões ao mesmo tempo. Problemas como encontrar o vetor mais curto ou o vetor mais próximo nesse espaço são considerados difíceis, e é essa dificuldade que sustenta a criptografia baseada em reticulados.

Os padrões ML-KEM e ML-DSA usam essa base. Quando alguém propõe um algoritmo novo contra esses problemas, a pergunta que importa é se ele funciona nos tamanhos reais usados pelos padrões, e não só se é mais rápido quando o problema cresce sem limite. É essa distinção que separa um resultado teórico de um ataque real.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## Algoritmos quânticos galácticos

O primeiro artigo apresenta algoritmos quânticos de tempo quase polinomial para vários problemas de reticulados. Ele trata de reticulados modulares, que são reticulados estruturados sobre anéis ciclotômicos de potência de dois e com posto polilogarítmico. Para esses casos, aborda os problemas do vetor mais curto aproximado, dos vetores independentes mais curtos e do vetor mais próximo, com um fator linear na dimensão. O artigo também encontra o submódulo de posto um mais denso de determinados reticulados NTRU, que contém a chave. O cálculo da chave a partir desse submódulo não é abordado.

O artigo chama esses algoritmos de “galácticos”. Isso quer dizer que eles são rápidos em termos assintóticos, ou seja, quando o tamanho do problema cresce sem limite, mas lentos demais para tamanhos de entrada realistas. Assintótico é a forma de medir como o custo cresce conforme a entrada aumenta. Um algoritmo pode ganhar dessa forma e, mesmo assim, ser inutilizável com os números que existem na vida real.

Exemplo: imagine dois métodos para contar uma pilha de papéis. Um cresce mais devagar conforme a pilha aumenta, mas exige uma preparação que leva anos. Na prática, o método mais lento no papel acaba sendo o único viável. Os algoritmos galácticos estão nessa situação.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## Reduções de dificuldade

![Se quebrar o sistema A exige resolver o problema B, a segurança de A depende da dificuldad](figuras/04-reducoes-de-dificuldade.png)

_Se quebrar o sistema A exige resolver o problema B, a segurança de A depende da dificuldad_

Uma redução de dificuldade liga a dificuldade de um problema à de outro. Se você prova que quebrar o sistema A exigiria resolver o problema B, então a segurança de A passa a depender da dificuldade de B. Esse tipo de resultado não cria um ataque. Ele diz o que precisa ser verdade para que um sistema seja seguro.

O segundo artigo estende as reduções de pior caso para caso médio de Ajtai e Regev para além do parâmetro de suavização, um limiar de largura gaussiana nessas reduções. Suas reduções clássicas partem da busca aproximada pelo vetor mais curto e pelo vetor mais próximo e chegam ao problema da solução inteira curta. Suas reduções quânticas partem da busca aproximada pelo vetor mais curto e chegam ao aprendizado com erros (LWE) e ao GapSVP, a versão de decisão desse problema. Os tempos de execução polinomiais relatados são, em geral, de grau elevado e não oferecem limites significativos para parâmetros concretos.

O quarto artigo apresenta reduções clássicas de GapSVP para LWE de decisão na dimensão kn, com um módulo exponencial, e deriva consequências para a criptografia de chave pública. Seu tema é a relação entre hipóteses de dificuldade computacional. Ele não apresenta um ataque prático a um sistema existente em uso.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## Recíproca do ataque dual

O terceiro artigo trata do ataque dual, uma técnica que usa um vetor curto da rede dual para distinguir amostras LWE de amostras uniformes. Distinguir aqui significa dizer, com um teste, se uma sequência veio de LWE ou se foi escolhida ao acaso.

O artigo demonstra a recíproca desse ataque. Dado um circuito que distingue ruído gaussiano módulo um reticulado fixo de uma distribuição uniforme, um algoritmo quântico pode encontrar um vetor dual curto e não nulo. O artigo relaciona esse resultado ao criptossistema de Regev baseado em LWE. Ele fundamenta a segurança desse criptossistema contra textos escolhidos diante de circuitos sem aconselhamento quântico, na dificuldade quântica de pior caso da busca aproximada pelo vetor mais próximo. Também desenvolve uma equivalência entre LWE e vetores independentes mais curtos aproximados em regimes de baixo nível de ruído.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## O que a formalização em Lean verifica

![O Lean recebe um enunciado e uma demonstração, e o kernel confere cada passo.](figuras/06-o-que-a-formalizacao-em-lean-verifica.png)

_O Lean recebe um enunciado e uma demonstração, e o kernel confere cada passo._

Lean 4 é um assistente de provas. Ele permite escrever um enunciado matemático e uma demonstração que o computador confere passo a passo. O núcleo que faz essa conferência se chama kernel. O kernel só aceita uma prova se cada passo segue de regras explícitas a partir dos anteriores.

O repositório lista 132 teoremas principais e 190 teoremas intermediários, observações e formas detalhadas, todos verificados pelo Comparator. Os teoremas principais não pressupõem conjecturas nem teoremas publicados: os resultados citados e usados nas demonstrações são formalizados com suas próprias provas. Por isso a cadeia de provas foi conferida por máquina, da base até o resultado.

Os algoritmos são representados como programas de uma RAM quântica de palavras, definida em cerca de 1.000 linhas, e o tempo de execução é medido pelas etapas dessa máquina. A verificação mais completa compara as soluções com os enunciados dos desafios usando três axiomas: propext, Classical.choice e Quot.sound. As provas são reproduzidas no kernel do Lean e também no nanoda, um kernel independente. O projeto é identificado como um artefato de pesquisa sem manutenção e não está aceitando contribuições.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## Os números

![Comparação entre 132 teoremas principais e 190 teoremas intermediários verificados pelo Co](figuras/07-os-numeros.png)

_Comparação entre 132 teoremas principais e 190 teoremas intermediários verificados pelo Co_

Cada número abaixo precisa ser lido com o que ele mede. Nenhum deles, sozinho, diz se o algoritmo serve para um sistema real.

- 132 teoremas principais: os enunciados centrais do projeto, verificados pelo Comparator. Dizem o que foi provado, não se o enunciado corresponde ao artigo.
- 190 teoremas intermediários, observações e formas detalhadas: verificados pelo Comparator e usados para sustentar os principais.
- Posto 1.024: o tamanho do caso usado na estimativa do primeiro artigo. Números maiores de posto deixam a conta mais pesada.
- Cerca de 2 elevado a 840 cópias de um estado de classe: a estimativa do artigo para uma execução do circuito decodificador da Parte 1. Mostra por que a versão com posto 1.024 é inviável.
- Mais de 2 elevado a 1000 passos quânticos: o custo que o texto aponta até nos parâmetros menores. Ele sozinho já impede o uso prático.
- Cerca de 1.000 linhas: o tamanho da definição da RAM quântica de palavras. Indica a complexidade do modelo de máquina, não um desempenho.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## O que muda para você

Para quem usa criptografia, a notícia não muda hoje a confiança nos padrões ML-KEM e ML-DSA. Os algoritmos exigem operações astronômicas e não representam quebra prática para esses padrões. Os resultados valem para instâncias aleatórias, com segredos e erros curtos.

Exemplo: uma empresa usa um sistema com ML-KEM para proteger comunicações. Ao ler a notícia, a equipe não precisa trocar o sistema por causa dos algoritmos galácticos. Ela precisa, sim, acompanhar se alguma técnica assintótica ganha força e se torna relevante para parâmetros concretos. Essa é a pergunta que os autores deixam aberta para revisores independentes.

A consequência para a pesquisa é mais ampla. A Anthropic combinou matemática descoberta por IA com provas verificáveis por máquina e um relato detalhado das hipóteses de confiança que sobram.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## O que fazer hoje

1. Abra o repositório oficial da formalização em https://github.com/anthropics/formal-math/tree/main/lattices. Resultado esperado: você vê a pasta lattices com os quatro artigos e as provas verificadas por máquina.
2. Abra o arquivo de configuração em https://github.com/anthropics/formal-math/blob/main/lattices/comparator.json. Resultado esperado: você vê como o verificador é configurado para comparar os enunciados com as soluções.
3. Acesse https://lean-lang.org/eval/ para conhecer o Comparator, a ferramenta de validação do Lean usada no projeto. Resultado esperado: você entende o que a ferramenta confere e o que ela deixa de fora.
4. Escolha um teorema principal e localize o artigo correspondente na pasta lattices. Compare o enunciado formal com o texto do artigo. Resultado esperado: você consegue dizer se o enunciado diz a mesma coisa que o artigo, ou se há diferença de hipótese.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## O que conferir

Verificar uma prova não é o mesmo que verificar o enunciado. O kernel do Lean confere as demonstrações, mas não confere se a formalização representa a matemática publicada. Essa comparação foi feita por revisores de IA, segundo o próprio repositório, e não pelo kernel. Quem depende desses resultados deve tratar a correspondência entre enunciados e artigos como uma hipótese a checar.

No próprio repositório, a Anthropic registra que duas observações secundárias dos artigos ficaram de fora da formalização em Lean. Uma delas segue condicionada a uma questão em aberto, a Observação 7.17 do quarto artigo. Alguns limites de tempo de execução também diferem das versões publicadas por fatores logarítmicos.

Quando um artigo cita uma sub-rotina sem fornecê-la, os programas usam uma implementada para este projeto. Isso é uma escolha de implementação, e não o algoritmo publicado. Além disso, o repositório pede que os leitores confiem nos enunciados, nas definições, nos arquivos de configuração e nos verificadores, e que avaliem se eles correspondem aos artigos.

Ao avaliar um resultado desse tipo, separe o que foi verificado por máquina do que ficou como hipótese. Pergunte o que foi checado, por quem, e o que depende de conferência humana ou de IA.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## Glossário

- Reticulado: estrutura matemática formada por pontos regularmente espalhados em muitas dimensões, base de vários sistemas de criptografia.
- ML-KEM e ML-DSA: padrões de criptografia baseados em reticulados, citados pelos artigos como os sistemas que não são quebrados na prática.
- Criptografia baseada em reticulados: criptografia cuja segurança depende da dificuldade de problemas em reticulados.
- LWE (aprendizado com erros): problema em que se tenta recuperar um segredo a partir de equações com um pequeno erro acrescentado.
- Algoritmo quântico: algoritmo que roda em computadores quânticos e pode resolver certos problemas de forma diferente da computação clássica.
- Assintótico: forma de medir o custo de um algoritmo conforme o tamanho da entrada cresce sem limite.
- Algoritmo galáctico: algoritmo rápido em termos assintóticos, mas lento demais para tamanhos reais.
- Redução de dificuldade: prova que liga a dificuldade de um problema à de outro.
- Lean 4: assistente de provas que confere demonstrações matemáticas passo a passo.
- Kernel: núcleo do Lean que aceita ou recusa cada prova, conferindo as regras de cada passo.
- Comparator: ferramenta de validação do Lean que compara as soluções com os enunciados dos desafios.
- Axioma: afirmação aceita sem prova, usada como base em uma formalização.

## Para onde ir depois

- Leia os quatro artigos na pasta lattices do repositório oficial, começando pelo primeiro, sobre os algoritmos quânticos.
- Pratique a conferência de um teorema: escolha um enunciado do repositório, encontre o trecho correspondente do artigo e anote se as hipóteses batem.
- Acompanhe as diferenças de tempo de execução que o próprio repositório aponta e compare com as versões publicadas dos artigos.

Fonte: <https://github.com/anthropics/formal-math/tree/main/lattices>

## Além do vídeo

- Horário do commit associado ao projeto: 20:54:18 UTC.
- Definição da RAM quântica de palavras em cerca de 1.000 linhas, com medição do tempo pelas etapas da máquina.
- Verificação das provas também no nanoda, um kernel independente.
- Projeto identificado como artefato de pesquisa sem manutenção, sem aceitar contribuições.
- Submódulo de posto um mais denso de reticulados NTRU, que contém a chave, sem o cálculo da chave a partir dele.
- Reduções clássicas do segundo artigo chegando ao problema da solução inteira curta.
- Equivalência entre LWE e vetores independentes mais curtos aproximados em regimes de baixo nível de ruído, no terceiro artigo.
- Reduções de GapSVP para LWE de decisão na dimensão kn, com módulo exponencial, no quarto artigo.
