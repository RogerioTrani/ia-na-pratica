# Claude escreve pesos e acerta 100% dos labirintos difíceis

_2026-11-28 · reportagem_

Um modelo de linguagem acerta só 26% dos labirintos difíceis quando responde direto, mas chega a 100% quando escreve, peso a peso, um pequeno transformer que roda em loop. Esta apostila explica o experimento Looped Weight-Space Programming, feito com Claude Opus 5.5 e publicado pela MBZUAI. Você vai entender por que o loop permite resolver labirintos maiores com os mesmos pesos, como os números se comparam a modelos treinados e como rodar os pesos na sua máquina com Python 3 e numpy.

## O contexto

Modelos de linguagem costumam falhar em raciocínios longos e sequenciais. O experimento Looped Weight-Space Programming, publicado por pesquisadores da MBZUAI (Mohamed bin Zayed University of Artificial Intelligence) com Claude Opus 5.5 como coautor, parte dessa dificuldade e testa uma saída diferente: em vez de pedir ao modelo a resposta, pedir que ele construa a máquina que calcula a resposta.

O teste usa o Maze-Hard, um benchmark de labirintos de 30×30 cujos caminhos mais curtos passam de 110 passos. Quando Claude Opus 5.5 recebeu a pergunta direta, resolveu apenas 26% dos labirintos de teste.

A abordagem se apoia no Weight-Space Programming (Takehi, Teoh, Zhang e Khattab, MIT CSAIL, 2026). O Maze-Hard e o Sudoku-Extreme vêm do artigo do HRM (Wang et al.), e os quebra-cabeças Torre de Hanói e Checker Jumping seguem o artigo The Illusion of Thinking (Shojaee et al., 2025).

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## A virada: de responder a construir

Em vez de pedir o caminho do labirinto, a equipe pediu a Claude um transformer que resolva labirintos. Numa única sessão do Claude Code, Claude definiu à mão todos os 19.936 pesos de um pequeno transformer, sem nenhum treino por gradiente. Os pesos ficaram prontos 39 minutos depois de receber a tarefa, a um custo de cerca de US$ 19 em tokens.

O resultado é um transformer que resolve 100% dos labirintos de teste. Os autores chamam a técnica de looped weight-space programming: o modelo trabalha como engenheiro, escrevendo o circuito valor a valor, e não como alguém que tenta adivinhar a saída.

Exemplo: pense na diferença entre pedir a alguém que atravesse um labirinto de cabeça e pedir que essa pessoa monte uma máquina que atravesse qualquer labirinto. A segunda tarefa é de construção, e é nela que o modelo se saiu bem.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## O truque do loop

![Um único bloco roda várias vezes e a busca avança um passo a cada passada.](figuras/03-o-truque-do-loop.png)

_Um único bloco roda várias vezes e a busca avança um passo a cada passada._

O transformer escrito por Claude é um único bloco que roda várias vezes seguidas. A cada passada, uma busca pelo caminho mais curto avança um passo. Por isso, um labirinto maior não exige mais pesos, e sim mais passadas.

Isso foi comprovado na prática: os mesmos pesos resolvem 100% dos labirintos gerados em 60×60 e em 100×100, embora Claude tenha verificado o transformer apenas em labirintos de até 45×45.

Na animação do repositório, desenhada a partir do estado real do transformer após cada passada, uma onda de distâncias se espalha uma célula por loop a partir do objetivo G. Ao alcançar a célula inicial S, depois de 111 loops, um caminho cresce de S de volta a G, uma célula por loop, e o labirinto fica resolvido após 222 loops.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Pesos escritos x pesos treinados

![O treino por gradiente resolveu 0% dos labirintos de teste, e os pesos escritos resolveram](figuras/04-pesos-escritos-x-pesos-treinados.png)

_O treino por gradiente resolveu 0% dos labirintos de teste, e os pesos escritos resolveram_

Os 19.936 pesos não são um mínimo. Com um limite de 1.000 pesos, uma nova sessão do Claude Code escreveu um transformer de labirinto com apenas 928. Modelos treinados como LDT e EBR usam cerca de 1.900 vezes mais pesos, e ainda assim o transformer escrito resolve 100%.

Nas execuções dos autores, o treino por gradiente não encontrou esses pesos. Quando o transformer de Claude foi reiniciado com pesos aleatórios e treinado nos mesmos 1.000 labirintos de treino, toda execução resolveu 0% dos labirintos de teste.

Os modelos treinados por gradiente descendente numa GPU H200 chegam perto, mas ficam abaixo: o melhor deles, o EBR, atinge 93,5%. O transformer de Claude ficou pronto em 39 minutos.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Além dos labirintos: outras tarefas

Claude usou a mesma abordagem em mais oito tarefas de benchmarks conhecidos, escrevendo um transformer para cada uma, e cada um resolveu todos os problemas de teste propostos. Três exemplos ilustram o alcance.

No Sudoku-Extreme, o transformer chuta e volta atrás (backtracking) quando trava, e resolveu todos os 141.040 quebra-cabeças de teste executados. Na Torre de Hanói, um bloco de 3.686 pesos roda em loop mais de 2 milhões de vezes para jogar os 1.048.575 movimentos do quebra-cabeça de 20 discos sem nenhum erro. Já Claude 3.7 Sonnet (thinking) e DeepSeek-R1 caem a 0% a partir de 11 discos.

No GraphWalks, o transformer lê prompts de até 1 milhão de tokens e marca 100%, contra 66,8% do próprio Claude Opus 5.5. O irmão da Torre de Hanói, o Checker Jumping, encontra o menor número possível de movimentos em todos os tamanhos até 40 por lado.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Como funciona na prática

Imagine um labirinto de 30×30. Na resposta direta, o modelo precisa produzir um caminho de mais de 110 passos de uma vez, e acerta 26% dos casos de teste. Com o transformer em loop, o trabalho é dividido em passos minúsculos: em cada passada, a busca avança uma célula. No primeiro labirinto de teste do Maze-Hard, a onda de distâncias leva 111 loops para chegar ao ponto de partida e mais 111 para traçar o caminho de volta, num total de 222 loops.

Você pode ver isso acontecendo na demonstração no navegador, em que o transformer roda diante dos seus olhos.

Fonte: <https://mbzuai-oryx.github.io/LoopedWSP/demo/maze.html>

## Os números

![Claude Opus 5.5 resolveu 26% dos labirintos com a pergunta direta e 100% com o transformer](figuras/07-os-numeros.png)

_Claude Opus 5.5 resolveu 26% dos labirintos com a pergunta direta e 100% com o transformer_

- 26%: fatia dos labirintos de teste do Maze-Hard (30×30, caminhos acima de 110 passos) que Claude Opus 5.5 resolveu quando a pergunta era direta.
- 100%: fatia dos labirintos de teste resolvida pelo transformer cujos pesos Claude escreveu. O mesmo vale para os labirintos gerados em 60×60 e 100×100.
- 19.936: quantidade de pesos que Claude definiu à mão, sem treino por gradiente, numa sessão do Claude Code.
- 39 minutos e cerca de US$ 19 em tokens: tempo e custo até os pesos do labirinto ficarem prontos.
- 928: pesos do transformer de labirinto escrito numa sessão com limite de 1.000 pesos.
- 0%: resultado de todas as execuções quando a arquitetura de Claude foi treinada por gradiente a partir de pesos aleatórios nos mesmos 1.000 labirintos de treino.
- 93,5%: melhor resultado entre os modelos treinados por gradiente na comparação de labirintos (EBR).
- 1.048.575 movimentos: o que o transformer da Torre de Hanói joga, sem erro, no quebra-cabeça de 20 discos.
- 100% contra 66,8%: transformer escrito x Claude Opus 5.5 no GraphWalks, com prompts de até 1 milhão de tokens.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## O que muda para você

A lição prática é reformular o problema. Quando o raciocínio longo trava, pedir ao modelo uma construção, como um programa ou um circuito que resolva a classe inteira de problemas, pode render mais do que pedir a resposta pronta.

Exemplo: em vez de pedir a um modelo a solução de um quebra-cabeça específico, você pode descrever a tarefa como a construção de algo que resolva qualquer instância dele. Foi essa a mudança de enquadramento que levou o resultado de 26% a 100% neste experimento.

## Rode você mesmo

O repositório oficial reúne dez dos transformers na pasta weights/, com o script run.py, que roda qualquer um deles. São necessários apenas Python 3 e numpy.

1. Instale Python 3 e numpy na sua máquina. Resultado esperado: os dois ficam disponíveis no terminal.
2. Baixe o repositório github.com/mbzuai-oryx/LoopedWSP e abra um terminal nele.
3. Entre na pasta weights e rode o labirinto aleatório de 30×30 e a Torre de Hanói com 10 discos, usando os comandos abaixo. Resultado esperado: cada comando imprime a resposta e a confere.
4. Para rodar os dez transformers, siga o weights/README.md do repositório.

```
cd weights
python run.py maze --random 30
python run.py hanoi 10
```

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## O que conferir

Os resultados vêm dos próprios autores do experimento, nas execuções descritas por eles. Os 26% se referem a Claude Opus 5.5 respondendo direto nos labirintos de teste do Maze-Hard, e o 100% se refere ao transformer escrito, nos labirintos de teste dados a ele.

A comparação com o treino por gradiente vale para as execuções dos autores, com os mesmos 1.000 labirintos de treino. Ela não prova que nenhum treino jamais encontrará esses pesos.

- Distinga o recorte de cada número: o 66,8% é do GraphWalks e o 26% é do Maze-Hard.
- Os 19.936 pesos não são um mínimo: uma sessão com limite de 1.000 pesos chegou a 928.
- O transformer só foi verificado por Claude em labirintos de até 45×45. Os resultados em 60×60 e 100×100 vêm dos labirintos gerados pelos autores.
- Tudo no repositório, incluindo código, pesos, texto, figuras e animações, é liberado sob a licença MIT.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Glossário

- Transformer: arquitetura de rede neural usada pelos modelos de linguagem atuais.
- Pesos: os números dentro de uma rede neural que determinam o que ela calcula.
- Treino por gradiente (gradient descent): método comum de ajustar pesos aos poucos, a partir de exemplos, até o modelo acertar mais.
- Looped transformer: transformer com um único bloco que é executado repetidas vezes, cada passada refinando o estado da anterior.
- Looped weight-space programming: abordagem em que um modelo de linguagem escreve diretamente os pesos de um transformer em loop para resolver uma tarefa.
- Maze-Hard: benchmark de labirintos 30×30 cujos caminhos mais curtos passam de 110 passos.
- Backtracking: voltar atrás e tentar outra opção quando uma tentativa não leva à solução.
- Claude Code: ferramenta de programação do Claude, na qual a sessão do experimento foi feita.

## Para onde ir depois

- Abra a demonstração do labirinto no navegador e acompanhe a onda de distâncias: https://mbzuai-oryx.github.io/LoopedWSP/demo/maze.html
- Leia o blog post do projeto: https://mbzuai-oryx.github.io/LoopedWSP/
- Experimente o Hugging Face Space do projeto: https://huggingface.co/spaces/ahmedheakl/LoopedWSP
- Explore a pasta prompts/ do repositório, que guarda, palavra por palavra, a primeira mensagem que Claude recebeu em cada experimento.
- Rode outros dos dez transformers da pasta weights/ seguindo o weights/README.md.

Fonte: <https://github.com/mbzuai-oryx/LoopedWSP>

## Além do vídeo

- Sudoku-Extreme: o transformer chuta e volta atrás e resolveu os 141.040 quebra-cabeças de teste executados.
- GraphWalks: o transformer lê prompts de até 1 milhão de tokens e marca 100%, contra 66,8% de Claude Opus 5.5.
- Checker Jumping: encontra o menor número possível de movimentos em todos os tamanhos até 40 por lado.
- Com limite de 1.000 pesos, uma nova sessão do Claude Code escreveu um transformer de labirinto com 928 pesos.
- Treinado por gradiente a partir de pesos aleatórios nos mesmos 1.000 labirintos de treino, o transformer de Claude resolveu 0% em todas as execuções.
- Oito outras tarefas de benchmarks conhecidos receberam um transformer escrito por Claude que resolveu todos os problemas de teste.
- A pasta prompts/ traz a primeira mensagem de cada experimento, palavra por palavra.
- Tudo no repositório está sob a licença MIT.
