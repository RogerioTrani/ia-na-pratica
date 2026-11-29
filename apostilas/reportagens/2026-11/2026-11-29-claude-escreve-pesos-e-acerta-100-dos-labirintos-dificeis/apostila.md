# Claude escreve pesos e acerta 100% dos labirintos difíceis

_2026-11-29 · reportagem_

Claude Opus 5.5 acerta só 26% dos labirintos difíceis do Maze-Hard quando recebe a pergunta direta. Quando os pesquisadores pediram a ele que escrevesse os pesos de um pequeno transformer em loop, o resultado resolveu 100% dos labirintos de teste, sem treino por gradiente. Esta apostila explica a ideia chamada programação looped no espaço de pesos, os números do experimento, os outros testes e os limites do que foi medido. Ao final, você saberá rodar os pesos publicados no seu computador, com Python 3 e numpy, e saberá avaliar o que o resultado mostra e o que ele não mostra.

## O contexto

Modelos de linguagem costumam falhar em raciocínios longos e exatos, em que um erro no meio estraga o resultado inteiro. O Maze-Hard é um benchmark de labirintos de 30×30 cujos caminhos mais curtos passam de 110 passos. Quando se pergunta a Claude Opus 5.5 qual é o caminho, ele acerta apenas 26% dos labirintos de teste.

Uma equipe da MBZUAI (Mohamed bin Zayed University of Artificial Intelligence) tentou outra pergunta. Em vez de pedir a resposta, pediu ao modelo uma máquina que resolve labirintos: um pequeno transformer com todos os pesos definidos à mão pelo próprio Claude. O trabalho se apoia na ideia de programação no espaço de pesos (Weight-Space Programming), em que os pesos de uma rede neural são escritos como se fossem um programa, e não aprendidos por treino.

O experimento foi publicado em novembro de 2026 como um post de blog, com repositório aberto no GitHub, demos no navegador e um Space no Hugging Face.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Resposta direta contra construção

![Resposta direta acerta 26%; o transformer construído por Claude acerta 100% dos labirintos](figuras/02-resposta-direta-contra-construcao.png)

_Resposta direta acerta 26%; o transformer construído por Claude acerta 100% dos labirintos_

Na primeira abordagem, Claude recebe o labirinto e devolve o caminho. É o uso comum de um modelo de linguagem: ele raciocina em texto e responde. Nos labirintos difíceis, essa cadeia de raciocínio fica longa demais e o modelo trava no meio, o que explica os 26% de acerto.

Na segunda abordagem, a tarefa muda de natureza. O modelo não resolve cada labirinto. Ele constrói uma vez só um mecanismo que resolve qualquer labirinto. O trabalho de raciocinar passa a ser de engenharia: escolher o que cada peso faz para que o circuito execute um algoritmo de busca.

Essa troca é o centro da reportagem. O raciocínio longo continua necessário, mas deixa de ser feito em texto pelo modelo e passa a ser executado pelo transformer que ele escreveu.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Como o transformer em loop resolve o labirinto

O transformer que Claude escreveu é um único bloco que roda repetidamente. Cada passada avança em um passo uma busca pelo caminho mais curto. Como o mesmo bloco se repete, um labirinto maior não exige mais pesos, só mais passadas.

A animação publicada pelos autores mostra isso com o primeiro labirinto de teste do Maze-Hard. A cada passada, uma onda de distâncias se espalha uma célula a partir do objetivo (G), sombreada do claro ao escuro. Quando a onda chega à célula de partida (S), depois de 111 passadas, um caminho cresce de S de volta a G, uma célula por passada. O labirinto fica resolvido após 222 passadas.

Esse desenho vem do estado real do transformer após cada passada. Você pode ver o mesmo processo rodando na demo do labirinto, no navegador.

Fonte: <https://mbzuai-oryx.github.io/LoopedWSP/demo/maze.html>

## Os números

![Claude acerta 26% dos labirintos respondendo direto e 100% com o transformer que escreveu.](figuras/04-os-numeros.png)

_Claude acerta 26% dos labirintos respondendo direto e 100% com o transformer que escreveu._

Os valores abaixo vêm do experimento publicado. Cada um vale para o recorte indicado e não deve ser estendido a outras tarefas.

- 26%: fatia dos labirintos de teste do Maze-Hard que Claude Opus 5.5 acerta quando responde direto. Os labirintos têm 30×30 e caminhos ótimos de mais de 110 passos.
- 100%: fatia dos labirintos de teste resolvida pelo transformer que Claude escreveu. Os mesmos pesos também resolveram 100% dos labirintos gerados em 60×60 e 100×100, com mais passadas no loop, embora Claude tenha verificado o transformer só em labirintos de até 45×45.
- 19.936: quantidade de pesos que Claude definiu à mão, sem treino, numa única sessão do Claude Code.
- 39 minutos e cerca de US$ 19: tempo e custo em tokens até o transformer ficar pronto, contados a partir do recebimento da tarefa.
- 928 pesos: tamanho de um transformer de labirinto escrito por uma sessão nova do Claude Code com limite de 1.000 pesos. Ou seja, os 19.936 não são um mínimo. Modelos treinados como LDT e EBR usam cerca de 1.900 vezes mais pesos e o transformer ainda resolve 100%.
- 0%: resultado quando o transformer de Claude foi reiniciado com pesos aleatórios e treinado nos mesmos 1.000 labirintos de treino. Todas as execuções resolveram 0% dos labirintos de teste. Isso mostra que, nessas execuções, o gradiente descendente não encontrou os pesos que Claude escreveu.
- 93,5%: melhor resultado entre os modelos treinados por gradiente descendente em uma GPU H200 no gráfico de tempo de treino, obtido pelo EBR. Os demais ficam abaixo: FPRM 92,6%, Looped Flows 92,2%, TRM 91,6%, HRM 81,7% e um transformer padrão 45,8%.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Programação looped no espaço de pesos

Os autores chamam a abordagem de looped weight-space programming. A receita tem duas peças: um LLM escreve os pesos de um transformer como quem escreve um programa, e esse transformer roda em loop, de modo que o comprimento do raciocínio vem do número de passadas.

Claude usou a técnica em mais oito tarefas de benchmarks conhecidos, escrevendo um transformer para cada uma. Segundo os autores, cada transformer resolveu todos os problemas de teste que receberam. Três exemplos:

Sudoku-Extreme: o transformer chuta e volta atrás quando trava, e resolveu todos os 141.040 quebra-cabeças de teste executados. Torre de Hanói: um bloco de 3.686 pesos roda mais de 2 milhões de vezes para jogar os 1.048.575 movimentos do quebra-cabeça de 20 discos sem nenhum erro. Já Claude 3.7 Sonnet (thinking) e DeepSeek-R1 caem a 0% com 11 discos. GraphWalks: o transformer lê prompts de até 1 milhão de tokens e marca 100%, contra 66,8% do próprio Claude Opus 5.5.

Fonte: <https://mbzuai-oryx.github.io/LoopedWSP/>

## Como funciona na prática

Imagine que você tem um labirinto de 30×30 com entrada S e saída G.

Com o transformer em loop, o labirinto entra como estado inicial. Nas primeiras passadas, a onda de distâncias nasce em G e avança uma célula por vez. Na passada 111, ela alcança S. Daí em diante, o caminho cresce a partir de S, uma célula por passada, até fechar em G na passada 222. Cada passada é uma operação simples e fixa, por isso o resultado não depende de o modelo manter um raciocínio longo em texto.

Se o labirinto for maior, o mesmo conjunto de pesos serve. A única mudança é deixar o loop rodar por mais passadas, e foi assim que os pesos resolveram labirintos de 60×60 e 100×100.

Fonte: <https://mbzuai-oryx.github.io/LoopedWSP/demo/maze.html>

## Linha do tempo

![Do estudo de 2025 aos pesos finais entregues 39 minutos depois da tarefa.](figuras/07-linha-do-tempo.png)

_Do estudo de 2025 aos pesos finais entregues 39 minutos depois da tarefa._

- 2025: o estudo The Illusion of Thinking define os quebra-cabeças Torre de Hanói e Checker Jumping que o experimento usa como referência.
- 2026: o trabalho Weight-Space Programming, do MIT CSAIL, apresenta a ideia de escrever pesos como programa, base do experimento.
- Novembro de 2026: a MBZUAI publica o post, o repositório com pesos e prompts, as demos e o Space no Hugging Face.
- Dia da tarefa: Claude recebe a tarefa do labirinto e tem os pesos finais 39 minutos depois, a um custo de cerca de US$ 19 em tokens.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Quem ganha e quem perde

Quem trabalha com problemas algorítmicos longos, como busca em grafos, quebra-cabeças e raciocínio passo a passo, ganha uma alternativa à resposta direta: pedir ao modelo uma ferramenta verificável em vez de uma resposta. Os pesos e os prompts estão abertos, o que permite reproduzir e inspecionar tudo.

Perde força, nesses testes, a ideia de que treinar por gradiente é sempre o caminho. Os modelos treinados chegam perto, com EBR em 93,5%, mas ficam abaixo dos 100%, e o mesmo desenho treinado a partir de pesos aleatórios resolveu 0%. A leitura correta é restrita: nessas execuções, o treino não encontrou a solução que a escrita à mão encontrou.

Também perde a resposta direta como método para raciocínio longo: 26% no Maze-Hard e 66,8% no GraphWalks, contra 100% dos transformers escritos.

Fonte: <https://mbzuai-oryx.github.io/LoopedWSP/>

## O que ainda não se sabe

Os resultados vêm dos próprios autores, em tarefas de benchmarks específicos. O que eles mostram vale para essas tarefas.

- Claude conferiu o transformer de labirinto só em mazes de até 45×45. O resultado de 100% em 60×60 e 100×100 vem dos labirintos gerados pelos autores, com mais passadas no loop.
- Cada transformer resolve a sua tarefa. Os dados publicados não mostram um único transformer resolvendo tarefas diferentes.
- O custo de US$ 19 e os 39 minutos referem-se à sessão do labirinto. Não valem automaticamente para as outras oito tarefas.
- O 0% do treino por gradiente refere-se às execuções feitas com os mesmos 1.000 labirintos de treino. Não prova que nenhum treino poderia achar esses pesos.

Fonte: <https://mbzuai-oryx.github.io/LoopedWSP/>

## O que você pode fazer

1. Abra a demo do labirinto no navegador e acompanhe a onda de distâncias. Resultado esperado: você vê a onda sair de G, alcançar S e o caminho crescer de volta.
2. Instale Python 3 e numpy. Resultado esperado: os dois ficam disponíveis no seu terminal.
3. Clone o repositório oficial no GitHub e entre na pasta weights. Resultado esperado: você vê o script run.py e os pesos dos transformers.
4. Rode os dois comandos do bloco de código abaixo. Resultado esperado: cada comando imprime a resposta e a confere, segundo o repositório.
5. Leia weights/README.md para ver como rodar os dez transformers incluídos e a pasta prompts para ver a primeira mensagem que Claude recebeu em cada experimento.

```
cd weights
python run.py maze --random 30
python run.py hanoi 10
```

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Licença e requisitos

- Requisitos para rodar os pesos: apenas Python 3 e numpy.
- Tudo no repositório e no blog, incluindo código, pesos, texto, figuras e animações, é liberado sob licença MIT.
- A pasta weights tem dez dos transformers. Os pesos de todos os transformers e os prompts estão no repositório, segundo os autores.
- Confira sempre os endereços oficiais: repositório github.com/mbzuai-oryx/LoopedWSP e blog mbzuai-oryx.github.io/LoopedWSP.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Glossário

- Transformer: tipo de rede neural usado nos modelos de linguagem, formado por blocos que processam sequências.
- Pesos: números dentro da rede neural que definem o que ela calcula.
- Gradiente descendente: método comum de treino que ajusta os pesos aos poucos, a partir de exemplos.
- Transformer em loop: transformer com um único bloco que roda várias vezes, e cada passada refina o estado.
- Programação no espaço de pesos: escrever os pesos de uma rede como se fossem um programa, em vez de treiná-los.
- Maze-Hard: benchmark de labirintos 30×30 cujos caminhos mais curtos passam de 110 passos.
- Claude Code: ferramenta em que Claude trabalha em sessões de programação, usada para escrever os pesos.
- Benchmark: conjunto padronizado de problemas para comparar modelos.

## Para onde ir depois

- Leia o post completo do experimento em mbzuai-oryx.github.io/LoopedWSP.
- Teste também a demo da Torre de Hanói e o Space no Hugging Face.
- Rode os dez transformers da pasta weights seguindo o weights/README.md.
- Leia os prompts da pasta prompts, que trazem, palavra por palavra, a primeira mensagem que Claude recebeu em cada experimento.
- Pratique a ideia em pequeno: quando um raciocínio longo falhar, tente reformular o problema como uma tarefa de construção de ferramenta.

Fonte: <https://mbzuai-oryx.github.io/LoopedWSP/>

## Além do vídeo

- Sudoku-Extreme: o transformer resolveu todos os 141.040 quebra-cabeças de teste executados.
- GraphWalks: o transformer lê prompts de até 1 milhão de tokens e marca 100%, contra 66,8% de Claude Opus 5.5.
- Torre de Hanói: bloco de 3.686 pesos em loop por mais de 2 milhões de vezes, com 1.048.575 movimentos no puzzle de 20 discos.
- Checker Jumping: o transformer irmão encontra o menor número possível de movimentos em todos os tamanhos até 40 por lado.
- Transformer de labirinto com apenas 928 pesos, escrito sob limite de 1.000 pesos.
- O gráfico de resultados compara com melhores modelos treinados, como LDT em 99,8% no Maze-Hard e Sotaku v2 em 98,96% no Sudoku-Extreme.
- Referências do trabalho: Weight-Space Programming, HRM, BIG-Bench Hard, BIG-Bench Extra Hard e The Illusion of Thinking.
