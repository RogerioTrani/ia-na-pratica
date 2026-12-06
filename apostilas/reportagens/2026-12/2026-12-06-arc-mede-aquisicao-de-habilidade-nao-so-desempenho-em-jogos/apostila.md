# ARC mede aquisição de habilidade, não só desempenho em jogos

_2026-12-06 · reportagem_

Esta apostila explica o artigo "On the Measure of Intelligence", de François Chollet, publicado no arXiv em novembro de 2019. Você vai entender por que a nota de um sistema em jogos pode medir mais o treino recebido do que a inteligência dele, e como o autor propõe definir inteligência como eficiência de aquisição de habilidade. A apostila detalha os quatro conceitos da definição (escopo, dificuldade de generalização, priors e experiência) e o benchmark ARC. Ao final, você saberá resolver uma tarefa do ARC na interface de testes e ler uma nota de benchmark com as perguntas certas.

## O contexto

A promessa da IA sempre foi criar máquinas com inteligência comparável à humana. Chollet observa que os sistemas atuais se saem muito bem em tarefas específicas, mas continuam frágeis, dependem de muitos dados e têm dificuldade com situações que fogem um pouco do treino.

O problema também é de medida. Para avançar, a área precisa de uma definição de inteligência que permita comparar dois sistemas entre si e com humanos. Em 2007, Legg e Hutter reuniram mais de 70 definições da literatura em uma única frase: inteligência é a capacidade de um agente atingir objetivos em uma ampla gama de ambientes.

Segundo o artigo, a comunidade de IA ainda costuma medir inteligência pela comparação de habilidades de IAs e humanos em tarefas como jogos de tabuleiro e videogames. Para o autor, isso embute pressupostos que quase nunca são explicitados. O artigo aponta esses pressupostos, corrige alguns vieses e propõe uma definição acionável junto com um benchmark.

Fonte: <https://arxiv.org/abs/1911.01547>

## Duas visões de inteligência

O artigo separa as definições de inteligência em duas visões que aparecem juntas, mas costumam ser tratadas separadamente. A primeira enxerga inteligência como habilidade em tarefas específicas, ou seja, a capacidade de atingir objetivos. A segunda enfatiza generalidade e adaptação, isto é, lidar com ambientes amplos e com tarefas que não eram conhecidas de antemão. Nessa visão, o agente precisa aprender a lidar com problemas novos.

Segundo o autor, essas duas linhas correspondem à teoria de inteligência fluida e cristalizada de 1971, que separa a capacidade de raciocinar diante do novo (fluida) do conhecimento acumulado ao longo da experiência (cristalizada). Elas também se ligam a duas ideias sobre a mente: uma que a vê como um conjunto de mecanismos especializados, e outra que a vê como uma folha em branco, capaz de transformar qualquer experiência em conhecimento e habilidade.

Na IA, a primeira visão ganhou força com Marvin Minsky, que em 1968 definiu a área como a ciência de fazer máquinas executarem tarefas que exigiriam inteligência se fossem feitas por humanos. Por muito tempo, a aposta foi codificar habilidades humanas em regras e conhecimento em bancos de dados. Alan Turing, em 1950, comparou a mente infantil a um caderno recém-comprado, com poucos mecanismos e muitas folhas em branco. É nessa segunda ideia que o artigo se apoia para construir sua definição.

Chollet também cita um paradoxo apontado por Hernández-Orallo em 2017: a IA desenvolveu com sucesso sistemas que executam tarefas humanas sem apresentar inteligência, e essa tendência continua.

Fonte: <https://arxiv.org/abs/1911.01547>

## Por que a nota em jogo engana

O desempenho em uma tarefa depende de três coisas: a capacidade de aprender, o conhecimento prévio (os priors) e a experiência de treino. O argumento central do artigo é que, se o experimentador der ao sistema priors ilimitados ou dados de treino ilimitados, ele consegue comprar o nível de habilidade que quiser. A nota sobe, mas ela deixa de dizer quanto o sistema generaliza.

Um jogo tem regras fixas. Um sistema treinado com muitas partidas desse jogo tende a ir bem nele, e isso não diz se ele conseguiria aprender um jogo novo a partir de poucas explicações. O placar mistura duas coisas que deveriam ser separadas: o que foi treinado e o que o sistema consegue fazer diante do inédito.

Imagine que dois sistemas tiram a mesma nota no mesmo jogo. O primeiro teve treino quase ilimitado naquele jogo. O segundo aprendeu as regras com pouquíssimos exemplos. No placar, os dois empatam. Pela eficiência de aquisição, porém, o segundo mostra bem mais generalização.

Fonte: <https://arxiv.org/abs/1911.01547>

## A definição: inteligência como eficiência de aquisição

Com base na Teoria da Informação Algorítmica, Chollet propõe descrever inteligência como eficiência de aquisição de habilidade. A pergunta muda. Em vez de perguntar quanto o sistema sabe, interessa saber quanta experiência ele precisa para aprender uma habilidade nova. Um sistema que aprende a mesma coisa com menos experiência é, nessa definição, mais inteligente.

A definição destaca quatro conceitos. O escopo é o conjunto de tarefas a que a habilidade se aplica. A dificuldade de generalização mede quão distante uma tarefa nova está do que já foi visto. Os priors são o conhecimento embutido antes do aprendizado, e a experiência é o treino recebido. Para comparar sistemas de forma justa, esses quatro pontos precisam entrar na conta.

Fonte: <https://arxiv.org/abs/1911.01547>

## O ARC: um benchmark com priors próximos aos humanos

O ARC, sigla de Abstraction and Reasoning Corpus, é o benchmark que o artigo apresenta seguindo as diretrizes da definição. Ele é construído sobre um conjunto explícito de priors, desenhados para ficar o mais perto possível dos priors inatos dos humanos. Como humanos e máquinas partem de um ponto parecido, a comparação entre os dois fica mais justa.

O repositório oficial descreve o ARC de três maneiras ao mesmo tempo: como benchmark de IA geral, como benchmark de síntese de programas e como teste psicométrico de inteligência. Ele se destina a humanos e a sistemas de IA que buscam emular uma forma humana de inteligência fluida geral.

O autor argumenta que o ARC pode medir essa forma de inteligência fluida e permitir comparações justas entre sistemas de IA e humanos. Essa é a tese do artigo, e o leitor deve conferi-la na argumentação dele.

Fonte: <https://github.com/fchollet/ARC-AGI>

## Como o ARC é organizado

Cada tarefa do ARC é um arquivo JSON com dois campos: train, com os pares de demonstração, e test, com os pares de teste. Cada par tem um campo input e um campo output, e cada um deles é uma grade. Veja a organização do repositório:

- Pasta data/training: 400 tarefas para treinar e prototipar o algoritmo. O README sugere usá-las para que o algoritmo adquira priors relevantes para o ARC.
- Pasta data/evaluation: 400 tarefas para a avaliação final. O README pede que nenhuma informação dessas tarefas vaze para o algoritmo, seja olhando as tarefas durante o desenvolvimento, seja ajustando o algoritmo repetidamente com base na nota.
- Grade: matriz de inteiros de 0 a 9. Cada número é visto como uma cor na interface. A menor grade possível é 1x1 e a maior é 30x30.
- Formato típico: cada tarefa tem tipicamente cerca de 3 pares de treino e 1 par de teste.
- Critério de solução: uma tarefa está resolvida quando, ao vê-la pela primeira vez, quem resolve produz a grade de saída correta para todas as entradas de teste, incluindo as dimensões da grade.
- Tentativas: cada entrada de teste dá 3 tentativas, valendo tanto para humanos quanto para IAs.

Fonte: <https://github.com/fchollet/ARC-AGI>

## Como funciona na prática

Imagine uma tarefa em que os pares de demonstração mostram uma grade colorida transformada de certa maneira. Você vê as entradas e as saídas dos exemplos, além da entrada do teste, e precisa construir a saída correspondente. Para isso, escolhe a altura e a largura da grade de saída e preenche cada célula com um símbolo de 0 a 9, que a interface exibe como cor.

Só vale a resposta exata: todas as células precisam bater com o esperado. Uma saída quase certa, com uma célula errada, conta como errada. Isso torna a avaliação exigente e mostra por que a tarefa pede compreender a regra demonstrada, e não apenas produzir algo parecido.

Fonte: <https://github.com/fchollet/ARC-AGI>

## Passo a passo: resolver uma tarefa na interface de testes

![Três passos para abrir uma tarefa de treino na interface de testes do ARC.](figuras/08-passo-a-passo-resolver-uma-tarefa-na-int.png)

_Três passos para abrir uma tarefa de treino na interface de testes do ARC._

Os passos abaixo seguem o README do repositório oficial. Faça-os em um navegador, de preferência o Chrome, como o próprio README recomenda.

1. Abra o repositório oficial fchollet/ARC-AGI no GitHub e localize a pasta data, com as subpastas training e evaluation. Resultado esperado: você vê as 400 tarefas de treino e as 400 de avaliação. Comece pelo treino.
2. Abra o arquivo apps/testing_interface.html em um navegador. Resultado esperado: a interface pede que você selecione um arquivo JSON de tarefa.
3. Selecione um arquivo JSON da pasta training. Resultado esperado: à esquerda aparecem os pares de demonstração, no meio a entrada do teste e à direita os controles para montar a saída.
4. Monte a grade de saída. Use Resize para definir o tamanho, por exemplo 10x20 ou 4x4, Copy from input para copiar a entrada, Reset grid para zerar a grade, Edit para pintar células com a cor escolhida e Floodfill para preencher células contíguas da mesma cor. Em Select, pressione C para copiar e V para colar a partir do canto superior esquerdo da área. Resultado esperado: a grade de saída tem o conteúdo que você definiu.
5. Clique no botão verde Submit! para validar a resposta. Resultado esperado: a interface confere se a saída bate exatamente com a resposta esperada.
6. Se a tarefa tiver outra entrada de teste e você tiver acertado a atual, clique em Next test input. Resultado esperado: a próxima entrada aparece na tela.
7. Para abrir outra tarefa, use o botão load task. Resultado esperado: a interface volta à seleção de arquivo JSON.

Fonte: <https://github.com/fchollet/ARC-AGI>

## Teste de pronto

- [ ] Você consegue explicar por que um placar em jogo pode medir o tamanho do treino em vez da generalização.
- [ ] Você consegue nomear os quatro conceitos da definição de Chollet e dizer o que cada um mede.
- [ ] Você consegue explicar por que uma saída com uma única célula errada não resolve uma tarefa do ARC.
- [ ] Você consegue descrever as partes de um arquivo de tarefa: os campos train e test, e os campos input e output de cada par.
- [ ] Você consegue abrir a interface e tentar uma tarefa da pasta training sem usar as tarefas da pasta evaluation.

## Para comparar modelos, leia além da nota

![Três perguntas para ler a nota: quanto treino, quais priors e quais tarefas no ajuste.](figuras/10-para-comparar-modelos-leia-alem-da-nota.png)

_Três perguntas para ler a nota: quanto treino, quais priors e quais tarefas no ajuste._

A nota de um benchmark responde o que o sistema fez naquele conjunto de tarefas. Ela não responde o que o sistema faria diante de um problema inédito, que é justamente a pergunta que a definição de Chollet quer alcançar.

Antes de confiar em um número, pergunte quanto treino entrou, quais priors estão embutidos e se as tarefas usadas no ajuste são as mesmas da avaliação. Essas três perguntas seguem direto do artigo: priors e experiência são as variáveis que podem mascarar a generalização, e o uso das tarefas de avaliação é uma regra do próprio repositório.

## Linha do tempo

![Marcos de 1950 a 2007 sobre a definição de inteligência, de Turing a Legg e Hutter.](figuras/11-linha-do-tempo.png)

_Marcos de 1950 a 2007 sobre a definição de inteligência, de Turing a Legg e Hutter._

Os marcos abaixo aparecem no artigo e na história das ideias que ele resume.

- 1950: Alan Turing compara a mente infantil a um caderno com muitas folhas em branco.
- 1968: Marvin Minsky define a IA como a ciência de fazer máquinas executarem tarefas que exigiriam inteligência se feitas por humanos.
- 1971: a teoria de inteligência fluida e cristalizada (Gf-Gc) é proposta.
- 1986: Sternberg e Detterman relatam que duas dezenas de psicólogos proeminentes, convidados a definir inteligência, deram respostas divergentes.
- 2007: Legg e Hutter resumem mais de 70 definições de inteligência em uma frase e publicam um levantamento de definições e testes.
- 2017: Hernández-Orallo publica um levantamento extenso de métodos de avaliação e um livro sobre avaliação de IA.
- 5 de novembro de 2019: primeira versão do artigo de Chollet no arXiv.
- 25 de novembro de 2019: segunda versão do artigo, revisada.

Fonte: <https://arxiv.org/abs/1911.01547>

## O que ainda não se sabe

Os pontos abaixo pedem atenção antes de tirar conclusões do artigo e do ARC.

- A tese de que o ARC mede uma forma de inteligência fluida parecida com a humana é um argumento do autor. Antes de tratá-la como consolidada, leia a argumentação dele.
- A definição é conceitual. Ela indica o que precisa entrar na conta (escopo, dificuldade de generalização, priors e experiência), e não oferece um número único que resuma a inteligência de um sistema.
- A interface não aplica a regra das 3 tentativas, como informa o README. Quem usar a ferramenta para medir o próprio desempenho precisa contar as tentativas por conta própria.
- As tarefas da pasta evaluation não devem orientar o desenvolvimento. Ajustar um sistema com base na nota nelas compromete a validade da medida, segundo o próprio README.
- Revisão humana: antes de aceitar uma nota como evidência de generalização, confira as condições do teste, isto é, quanto treino foi usado, quais priors estavam embutidos e qual conjunto de tarefas foi empregado.

## Glossário

- Priors: conhecimento embutido antes do aprendizado, isto é, as suposições iniciais de um sistema ou de uma pessoa.
- Experiência: quantidade de treino ou de dados que um sistema recebeu para aprender uma habilidade.
- Generalização: capacidade de aplicar o que foi aprendido a situações novas, diferentes do treino.
- Escopo: conjunto de tarefas a que uma habilidade se aplica, segundo a definição do artigo.
- Dificuldade de generalização: quão distante uma tarefa nova está do que o sistema já viu.
- Eficiência de aquisição de habilidade: quanta experiência um sistema precisa para aprender uma habilidade nova.
- Inteligência fluida: capacidade de resolver problemas novos sem depender apenas do conhecimento acumulado.
- Inteligência cristalizada: conhecimento e habilidades acumulados ao longo da experiência.
- Teoria da Informação Algorítmica: área que mede a complexidade de algo pelo tamanho do menor programa capaz de descrevê-lo.
- Benchmark: conjunto padronizado de tarefas usado para comparar sistemas.
- Grade: matriz de inteiros de 0 a 9 que representa uma tarefa do ARC, com cada número visto como uma cor.
- Síntese de programas: gerar um programa que resolve uma tarefa a partir de exemplos.

## Para onde ir depois

- Leia o artigo On the Measure of Intelligence em https://arxiv.org/abs/1911.01547, começando pelo contexto e pela definição.
- Abra o repositório oficial https://github.com/fchollet/ARC-AGI e resolva algumas tarefas da pasta data/training com a interface de testes.
- Depois, conheça o repositório do ARC-AGI-2, citado no README: https://github.com/arcprize/ARC-AGI-2.
- Pratique a leitura de notas de benchmark com as três perguntas da seção sobre comparação de modelos: quanto treino, quais priors e quais tarefas foram usadas no ajuste.

## Além do vídeo

- Robert J. Sternberg (2000) observou que inteligência parece algo conhecido por todos e, ao mesmo tempo, desconhecido por ninguém, dependendo do ângulo de análise.
- Charles Darwin (1859) previu uma psicologia baseada na aquisição gradual de cada capacidade mental.
- O artigo critica o teste de Turing e suas variantes, porque transferem a medida a juízes humanos sem definições claras de inteligência.
- O artigo nota que o aprendizado foi tratado como mera memorização e ficou quase ausente dos livros de IA até meados dos anos 1980.
- John McCarthy, defensor raro da generalidade em IA, acreditava que a chave para alcançá-la eram bases de conhecimento melhores.
