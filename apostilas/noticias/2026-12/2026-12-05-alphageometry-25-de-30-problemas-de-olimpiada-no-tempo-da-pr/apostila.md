# AlphaGeometry: 25 de 30 problemas de olimpíada no tempo da prova

_2026-12-05 · noticia_

Esta apostila explica o AlphaGeometry, sistema de IA da Google DeepMind que resolveu 25 de 30 problemas de geometria de olimpíada dentro do tempo oficial da prova. Você vai entender por que a geometria de olimpíada é difícil, como o sistema combina um modelo de linguagem com um motor de dedução que confere cada passo e por que o treino usou 100 milhões de exemplos gerados por computador, sem demonstrações humanas. Também vai ver os números com o recorte certo, os limites do resultado e como rodar os testes do repositório oficial antes de tentar reproduzir os números. Ao final, você saberá separar o que a IA sugere do que é verificado.

## O fato

![Os problemas vêm de olimpíadas entre 2000 e 2022; o anúncio saiu em 17 de janeiro de 2024.](figuras/01-o-fato.png)

_Os problemas vêm de olimpíadas entre 2000 e 2022; o anúncio saiu em 17 de janeiro de 2024._

A Google DeepMind apresentou o AlphaGeometry, um sistema de IA que resolve problemas de geometria de olimpíada em um nível que se aproxima do de um medalhista de ouro humano. No teste de referência, com 30 problemas de geometria de olimpíada, o sistema resolveu 25 dentro do tempo limite padrão da prova. O anúncio foi feito em 17 de janeiro de 2024, junto com a publicação do artigo na revista Nature.

Os problemas do teste, chamado IMO-AG-30, foram retirados das olimpíadas realizadas entre 2000 e 2022. O método anterior mais forte nesse mesmo conjunto era o chamado método de Wu, que resolveu 10 problemas. A média dos medalhistas de ouro humanos nesses mesmos problemas foi de 25,9.

Fonte: <https://deepmind.google/blog/alphageometry-an-olympiad-level-ai-system-for-geometry>

## Por que isso importa

A Olimpíada Internacional de Matemática (IMO) é uma competição para estudantes do ensino médio considerada um termo de comparação para o raciocínio matemático avançado. Em geometria, a dificuldade quase nunca está em ler o desenho. Ela está em perceber o que acrescentar à figura. Muitas vezes a solução exige uma construção auxiliar: um ponto, uma reta ou um círculo que não estava no desenho original. Escolher a construção certa, entre infinitas possibilidades, é o que separa quem resolve de quem trava.

Por isso os sistemas de IA costumam ir mal nesse tipo de problema. Segundo a DeepMind, a dificuldade vem de duas limitações: falta de habilidade de raciocínio e falta de dados de treino. Um modelo de linguagem treinado em texto sabe reconhecer padrões e sugerir bem, mas costuma não conseguir justificar a decisão de forma rigorosa. Já um motor de dedução baseado em lógica formal consegue explicar cada passo, mas fica lento e pouco flexível quando o problema é grande e complexo sozinho.

O AlphaGeometry junta os dois. A ideia é a mesma de dois modos de pensar: um rápido e intuitivo, que propõe caminhos, e outro lento e racional, que verifica. Essa divisão é o conceito central do sistema e é o que explica o resultado.

Fonte: <https://deepmind.google/blog/alphageometry-an-olympiad-level-ai-system-for-geometry>

## Como funciona: a IA sugere, o motor confere

![O modelo de linguagem sugere construções e o motor de dedução tenta fechar a prova.](figuras/03-como-funciona-a-ia-sugere-o-motor-confer.png)

_O modelo de linguagem sugere construções e o motor de dedução tenta fechar a prova._

O sistema tem duas partes. A primeira é um modelo de linguagem neural. Ela aponta quais construções provavelmente vão ajudar a resolver o problema. Ela não prova nada: só indica o caminho mais promissor entre as infinitas construções possíveis. A segunda é um motor de dedução simbólica, que aplica regras de lógica formal e tenta fechar a prova.

O funcionamento é um ciclo. Primeiro, o motor deduz novas afirmações sobre o desenho até encontrar a solução ou até esgotar as deduções possíveis. Se não encontrar a solução, o modelo de linguagem acrescenta uma construção útil, que abre novos caminhos de dedução para o motor. O ciclo se repete até a prova ser encontrada. Em um dos exemplos da DeepMind, basta uma única construção para resolver um problema simples.

A consequência prática é que a sugestão da IA, sozinha, não tem valor de prova. Quem valida o resultado é o motor de dedução, passo a passo. Por isso, a saída do sistema vem com cada passo lógico verificado por computador, e não apenas com uma resposta.

Fonte: <https://deepmind.google/blog/alphageometry-an-olympiad-level-ai-system-for-geometry>

## O teste: 30 problemas de olimpíada

O conjunto IMO-AG-30 reúne 30 problemas de geometria de olimpíada, compilados das olimpíadas de 2000 a 2022. O sistema foi avaliado sob os limites de tempo da competição. Cada solução gerada foi conferida por computador, e os resultados foram comparados com os de métodos anteriores de IA e com o desempenho humano na olimpíada.

Além da verificação por computador, a DeepMind pediu a Evan Chen, treinador de matemática e ex-medalhista de ouro de olimpíada, que avaliasse uma seleção das soluções. Segundo ele, a saída do sistema é verificável e limpa, e usa regras clássicas de geometria, com ângulos e triângulos semelhantes, como um estudante faria. Ele contrasta isso com abordagens de força bruta, que resolvem a geometria por sistemas de coordenadas e longas contas algébricas.

O teste mostra desempenho em um recorte específico. Não é uma medida de inteligência geral nem de matemática em geral. O que o número mede é quantos desses 30 problemas o sistema resolveu no tempo da prova.

Fonte: <https://deepmind.google/blog/alphageometry-an-olympiad-level-ai-system-for-geometry>

## Como o treino foi feito sem demonstrações humanas

Um dos problemas de treinar IA em matemática é a falta de dados. O AlphaGeometry contornou isso gerando os próprios dados. O processo começa com um bilhão de diagramas aleatórios de objetos geométricos. Em cada diagrama, o sistema deduziu de forma exaustiva todas as relações entre os pontos e as retas.

Depois, o sistema encontrou todas as provas contidas em cada diagrama e voltou para descobrir quais construções adicionais eram necessárias para chegar a elas. A DeepMind chama esse processo de dedução e rastreamento simbólico. O resultado é um conjunto de exemplos de como certas construções levam a provas.

Esse grande volume foi filtrado para retirar exemplos parecidos, e restaram 100 milhões de exemplos únicos, com dificuldades variadas. Desses, 9 milhões tinham construções adicionadas. Com esses exemplos, o modelo de linguagem aprendeu a sugerir construções úteis para problemas de olimpíada, sem nunca ter visto uma demonstração escrita por uma pessoa.

Fonte: <https://deepmind.google/blog/alphageometry-an-olympiad-level-ai-system-for-geometry>

## Código e modelo abertos

A DeepMind publicou o código e o modelo do AlphaGeometry. O repositório oficial no GitHub contém o código necessário para reproduzir o DDAR e o AlphaGeometry. O DDAR é um dos dois provadores de teoremas de geometria apresentados no artigo da Nature. Ele é o solucionador que usa apenas o motor de dedução, sem o modelo de linguagem.

Ter o código aberto permite conferir os resultados, em vez de apenas aceitá-los. Quem quer entender o sistema pode rodar os exemplos do próprio repositório e ver a saída passo a passo, com as premissas, as construções auxiliares e as etapas da prova numeradas.

O repositório também indica o que é preciso para reproduzir os números do artigo, como versão do Python, dependências listadas em requirements.txt e recursos de hardware. Isso será detalhado em outra seção, porque é onde a maioria das expectativas se perde.

Fonte: <https://github.com/google-deepmind/alphageometry>

## Os números

Os números abaixo vêm do anúncio e do repositório oficial. Cada um tem um recorte, e o recorte faz parte do resultado.

- 25 de 30: problemas de geometria do conjunto IMO-AG-30 que o AlphaGeometry resolveu dentro do tempo limite da competição. Mede desempenho em 30 problemas, todos de geometria, não em matemática em geral.
- 10: problemas resolvidos pelo método de Wu, o método anterior mais forte citado pela DeepMind no mesmo conjunto. Serve como comparação direta, no mesmo teste.
- 25,9: média de problemas resolvidos por medalhistas de ouro humanos nesses mesmos 30 problemas. Não é uma medida de um único atleta; é uma média. Mostra que o resultado se aproxima dessa média.
- 14: problemas do conjunto IMO-AG-30 resolvidos só pelo DDAR, sem o modelo de linguagem, segundo a tabela do repositório. Mostra o papel da sugestão da IA: sozinho, o motor resolve bem menos.
- 198 e 228: problemas resolvidos no conjunto jgex_ag_231, com 231 problemas, pelo DDAR e pelo AlphaGeometry, respectivamente. Não se trata do mesmo conjunto do teste de 30 problemas.
- 100 milhões: exemplos sintéticos únicos usados no treino. Não são problemas de olimpíada; são exemplos de construções e provas gerados por computador.
- 109: passos lógicos da solução de um problema de olimpíada de 2015 que o artigo apresenta como exemplo. Mostra o tamanho das provas que o sistema consegue verificar.

Fonte: <https://github.com/google-deepmind/alphageometry>

## O que muda para você

Se você estuda ou ensina geometria, a mudança prática está no tipo de resposta que pode receber. Em vez de uma resposta solta, o sistema devolve uma prova com cada passo justificado por uma regra. Isso permite acompanhar o raciocínio, achar onde ele falha e aprender com a sequência de construções.

Se você trabalha com IA, a lição é outra: separar o que a IA sugere do que é verificado. Quando a resposta precisa ser provada, a sugestão de um modelo de linguagem não basta. No AlphaGeometry, a verificação fica com o motor de dedução.

Exemplo: o problema orthocenter, do próprio repositório. Imagine um triângulo ABC com um ponto D tal que BD é perpendicular a AC e CD é perpendicular a AB. Quer-se provar que AD é perpendicular a BC. O motor de dedução, sozinho, não consegue. A IA propõe o ponto E, na interseção de AC com BD. Com essa construção, o motor encontra a prova em poucos passos. A sugestão veio da IA; a prova veio da verificação.

Fonte: <https://github.com/google-deepmind/alphageometry>

## O que fazer hoje

1. Abra o repositório oficial em github.com/google-deepmind/alphageometry e leia a seção Dependencies. Resultado esperado: você vê que o projeto usa Python 3.10.9 e as versões exatas de requirements.txt.
2. Leia a seção Results e confira a tabela de problemas resolvidos. Resultado esperado: você identifica a diferença entre DDAR e AlphaGeometry nos dois conjuntos de problemas.
3. Antes de tentar reproduzir os números do artigo, rode os testes da suíte preparada com o comando abaixo, a partir da pasta do repositório. Resultado esperado: todos os testes passam. Se algum falhar, não compare os seus números com os publicados.
4. Depois que os testes passarem, rode o exemplo mais simples, o problema orthocenter, com o modo alphageometry. Resultado esperado: a saída mostra a construção proposta pelo modelo de linguagem e a prova com as etapas numeradas até a linha de solução.

```
bash run_tests.sh
```

Fonte: <https://github.com/google-deepmind/alphageometry>

## O que conferir

O resultado de 25 de 30 é forte, mas tem limites claros. O conjunto tem 30 problemas, todos de geometria. Em cada olimpíada há seis problemas, e tipicamente dois são de geometria. Por isso, o sistema alcança apenas cerca de um terço dos problemas de uma olimpíada. Não confunda o resultado com desempenho em matemática como um todo.

A comparação com a média de 25,9 de medalhistas de ouro também precisa de cuidado. É uma média de desempenho humano no mesmo conjunto de problemas, e não um teste de um competidor específico em condições idênticas às do sistema.

Para reproduzir os números do artigo, o repositório indica outros parâmetros: BATCH_SIZE=32, BEAM_SIZE=512 e DEPTH=16, com 4 GPUs V100 e 250 workers de CPU para ficar dentro dos limites de tempo da IMO. Os exemplos rápidos do README usam valores leves, BATCH_SIZE=2, BEAM_SIZE=2 e DEPTH=2. Resultados com valores leves não são os do artigo. O repositório também registra que, segundo a issue 14, o modelo de linguagem pode dar pontuações diferentes para usuários diferentes, embora os principais decodes do topo do feixe sejam os mesmos.

Por fim, o repositório informa que o AlphaGeometry2 foi publicado em janeiro de 2026 e que o código do DDAR desse sistema está em outro repositório oficial, github.com/google-deepmind/alphageometry2. Se o seu interesse é a versão mais recente, use esse repositório.

- Confira se você está usando o repositório oficial, em github.com/google-deepmind/alphageometry.
- Confira se os testes passam antes de comparar resultados.
- Confira se os parâmetros usados são os do artigo ou os leves dos exemplos.
- Confira o recorte de cada número: conjunto, modo (DDAR ou AlphaGeometry) e tempo limite.

Fonte: <https://github.com/google-deepmind/alphageometry>

## Glossário

- Construção auxiliar: ponto, reta ou círculo acrescentado ao desenho para tornar a prova possível.
- Dedução simbólica: aplicação de regras de lógica formal para chegar a novas afirmações sobre uma figura.
- Modelo de linguagem: sistema de IA treinado em grandes volumes de dados que aprende padrões e faz sugestões.
- Sistema neuro-simbólico: sistema que combina uma parte neural, que sugere, com uma parte simbólica, que deduz e verifica.
- DDAR: um dos dois provadores de teoremas de geometria do repositório, baseado em dedução simbólica.
- Método de Wu: método anterior de resolução de problemas de geometria, usado como comparação no teste.
- Dados sintéticos: exemplos gerados por computador, em vez de escritos por pessoas.
- IMO: Olimpíada Internacional de Matemática, competição para estudantes do ensino médio.
- Dedução e rastreamento simbólico: processo de encontrar provas em diagramas gerados e voltar para descobrir quais construções foram necessárias.

## Para onde ir depois

- Leia o artigo publicado na Nature, “Solving Olympiad Geometry without Human Demonstrations”, em https://www.nature.com/articles/s41586-023-06747-5.
- Leia o anúncio oficial da DeepMind em https://deepmind.google/blog/alphageometry-an-olympiad-level-ai-system-for-geometry para ver a explicação do sistema neuro-simbólico com suas próprias palavras.
- Rode os testes do repositório oficial e depois o exemplo orthocenter, comparando a saída com a prova descrita nesta apostila.
- Pratique: pegue um problema simples de geometria, desenhe a figura e tente identificar qual construção auxiliar você acrescentaria. Depois, compare com a sugestão do modelo do repositório.

Fonte: <https://github.com/google-deepmind/alphageometry>

## Além do vídeo

- O número de problemas de olimpíada por edição: seis, dos quais tipicamente dois são de geometria.
- O exemplo de um problema de olimpíada de 2015 com solução de 109 passos lógicos, usado pela DeepMind para mostrar o tamanho das provas.
- Os um bilhão de diagramas aleatórios gerados no início do treino e os 9 milhões de exemplos com construções adicionadas.
- A avaliação de Evan Chen, treinador e ex-medalhista de ouro, sobre a clareza e a verificabilidade das soluções.
- A comparação com a abordagem de força bruta por sistemas de coordenadas, que a DeepMind diz não ser o caso do AlphaGeometry.
- Os parâmetros do artigo: BATCH_SIZE=32, BEAM_SIZE=512 e DEPTH=16, com 4 GPUs V100 e 250 workers de CPU.
- A issue 14 do repositório, sobre pontuações diferentes do modelo de linguagem entre usuários.
- A colaboração entre a equipe do Google DeepMind e o Departamento de Ciência da Computação da Universidade de Nova York.
- A menção ao FunSearch, de dezembro de 2023, como outro trabalho da DeepMind em descobertas matemáticas com modelos de linguagem.
- A lista de problemas resolvidos pelo DDAR no conjunto jgex_ag_231 e no conjunto imo_ag_30 do repositório, por modo de execução.
