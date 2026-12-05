# DeepSeek V4.1 Flash custa US$ 1,06 e pontua mais que o MiniMax M4

_2026-12-05 · noticia_

Esta apostila explica o Bug Hunt Bench, um teste de revisão de código em que modelos de IA procuram bugs plantados em dois repositórios reais, e o que os resultados do MiniMax M4 e do DeepSeek V4.1 Flash mostram sobre custo e pontuação. Você vai entender o que cada número significa e por que o modo de esforço muda o preço da revisão. Também vai ver como o teste conta os acertos e quais limites ele tem. No fim, você sabe como começar a escolher o modo para a sua revisão e como conferir isso no seu próprio código antes de gastar.

## O fato

![Custo na mesma prova: DeepSeek V4.1 Flash low, US$ 1,06; MiniMax M4 max, US$ 8,19.](figuras/01-o-fato.png)

_Custo na mesma prova: DeepSeek V4.1 Flash low, US$ 1,06; MiniMax M4 max, US$ 8,19._

O MiniMax M4 é um modelo de IA de pesos abertos, lançado recentemente. Num teste de revisão de código chamado Bug Hunt Bench, o DeepSeek V4.1 Flash no modo low cobrou US$ 1,06 e pontuou 34,8. O MiniMax M4 no modo máximo gastou US$ 8,19 e fez 31,3 na mesma prova.

O ponto que chama a atenção é a ordem: dois modelos abertos, e o mais barato ficou na frente. O MiniMax M4 no modo máximo rendeu menos do que o DeepSeek no modo low, e custou cerca de oito vezes mais.

Fonte: <https://bughunt.productcompass.pm>

## Por que isso importa

Um modelo de pesos abertos é um modelo cujos pesos, os números que definem seu comportamento, são publicados para quem quiser usar. Isso permite rodar o modelo por conta própria ou contratá-lo por meio de uma API, que cobra pelo uso.

Na API, a conta é feita em tokens, pedaços de texto que entram e saem do modelo. Quanto mais o modelo processa, mais tokens são cobrados. Por isso, em tarefas grandes como revisar um repositório inteiro, a diferença de preço entre um modelo e outro, ou entre dois modos do mesmo modelo, aparece rápido na fatura. Escolher bem o modelo e o modo passa a ser uma decisão de custo, além de qualidade.

## Como o Bug Hunt Bench funciona

O Bug Hunt Bench plantou 105 bugs em dois repositórios de produção. Um bug plantado é um defeito inserido de propósito no código, para que se saiba exatamente o que deveria ser encontrado. Cada modelo recebe a tarefa de achar e corrigir o que conseguir.

A regra de pontuação é rígida. Só conta bug corrigido de verdade. Um bug encontrado e quase corrigido vale zero. Bugs que não foram plantados não contam. Quem avalia são juízes cegos, sempre de uma família de modelo diferente da do modelo testado, para reduzir o viés. Os custos são os preços de lista de cada modelo.

Fonte: <https://bughunt.productcompass.pm>

## Os modos de esforço: low, high e max

![Pontuação do DeepSeek V4.1 Flash subindo de 34,8 (low) para 39,2 (high) e 42,7 (max).](figuras/04-os-modos-de-esforco-low-high-e-max.png)

_Pontuação do DeepSeek V4.1 Flash subindo de 34,8 (low) para 39,2 (high) e 42,7 (max)._

Muitos modelos oferecem modos de esforço, como low, high e max. O modo define quanto o modelo pensa antes de responder. Mais esforço costuma significar mais tokens gastos e, em tese, mais chance de acerto.

No teste, o DeepSeek V4.1 Flash mostrou essa relação. No modo low, fez 34,8 por US$ 1,06. No modo high, fez 39,2 por US$ 1,27. No modo max, fez 42,7 por US$ 1,84. O custo subiu de US$ 1,06 para US$ 1,84, e a pontuação subiu de 34,8 para 42,7. O ganho existe, mas é menor que o aumento do preço em termos proporcionais.

Fonte: <https://bughunt.productcompass.pm>

## Os números

- DeepSeek V4.1 Flash 1017 (max): 42,7 por US$ 1,84. É a maior pontuação da tabela e o modo com mais esforço desse modelo. Pontuação e custo andam juntos: pontuar mais aqui custou mais.
- Amazon Ergo 1.0 (default): 41 por US$ 9,63. É o modelo de pesos abertos dos Estados Unidos citado no teste. Ficou em segundo lugar com custo bem acima do DeepSeek.
- DeepSeek V4.1 Flash 1017 (high): 39,2 por US$ 1,27. Fica entre o low e o max, em custo e em pontuação.
- Kimi K3.1 Pro (max): 36 por US$ 13,76. É o custo mais alto da tabela e fica abaixo de dois modelos mais baratos. Preço alto, nesse teste, não garantiu liderança.
- DeepSeek V4.1 Flash 1017 (low): 34,8 por US$ 1,06. É o custo mais baixo da tabela e supera o MiniMax M4 no modo máximo.
- MiniMax M4 (max): 31,3 por US$ 8,19. Tem o modo de maior esforço e o menor resultado entre os modelos com custo acima de US$ 8. Essa pontuação vale para esse teste de 105 bugs e não diz como o modelo vai se sair em outras tarefas.

Fonte: <https://bughunt.productcompass.pm>

## O que muda para você

Exemplo: imagine que você paga por API e precisa revisar código em lote, com muitos arquivos por vez. Pelo teste, rodar a tarefa com o DeepSeek V4.1 Flash no modo low custou US$ 1,06, e no modo max custou US$ 1,84. Os dois custos são baixos, mas a diferença se multiplica quando você roda a revisão toda semana.

Agora compare com o MiniMax M4 no modo máximo: US$ 8,19 pela mesma prova, com pontuação menor. Se a sua conta é por token, a escolha do modelo e do modo muda o valor da fatura mais do que a maioria dos ajustes do seu fluxo de trabalho.

## O que fazer hoje

1. Escolha o DeepSeek V4.1 Flash para a revisão em lote, porque foi o modelo com a melhor relação entre pontuação e custo no teste. Resultado esperado: você tem um modelo de referência com números conhecidos para comparar.
2. Comece no modo low. Resultado esperado: a revisão de cada lote custa o mínimo do teste, em torno de US$ 1,06 para a mesma prova, com pontuação de 34,8.
3. Suba para high ou max só nos casos difíceis, em que o modo low deixou bugs passar. Resultado esperado: você paga mais de US$ 1,27 ou US$ 1,84 apenas onde o ganho de pontuação, de 39,2 ou 42,7, compensa o custo.
4. Teste com o seu código antes de confiar. Rode uma revisão real, conte quantos bugs foram corrigidos de fato e compare o custo com o do teste. Resultado esperado: você sabe se o resultado do Bug Hunt Bench vale para o seu repositório.

## O que conferir

- O teste tem 105 bugs em dois repositórios. Ele não mede todo tipo de trabalho de programação. Use o resultado como indício para o seu caso, não como verdade geral.
- Só bug corrigido conta. Um bug encontrado, mas não corrigido por completo, vale zero. Ao avaliar um modelo no seu código, use o mesmo critério.
- Bugs que não foram plantados não entram na pontuação. Um modelo que acha problemas reais fora da lista não ganha ponto por isso.
- Os custos são preços de lista, não a fatura real da sua conta. Desconto, cache e forma de cobrança podem mudar o valor que você paga.
- Mais esforço não é garantia de acerto. No teste, o modo max do MiniMax M4 ficou abaixo do modo low do DeepSeek V4.1 Flash, e o max do DeepSeek ficou acima do low dele mesmo. A relação depende do modelo.
- Pontuação de um teste vale para aquele teste. Antes de trocar de modelo em produção, faça a sua própria comparação.

## Glossário

- Bug Hunt Bench: teste que mede modelos de IA na busca e correção de bugs plantados em repositórios reais.
- Bug plantado: defeito inserido de propósito no código, para que se saiba o que deveria ser encontrado.
- Modelo de pesos abertos: modelo cujos pesos são publicados, o que permite usar, rodar e avaliar o modelo por conta própria.
- Modo de esforço (low, high, max): configuração que define quanto o modelo pensa antes de responder, com mais tokens gastos em modos mais altos.
- Token: pedaço de texto que o modelo processa. Na API, o custo é calculado pela quantidade de tokens.
- API: interface que permite usar um modelo de IA dentro de um programa, pagando pelo uso.
- Juiz cego: avaliador que não sabe qual modelo gerou a resposta e que pertence a outra família de modelos.

## Para onde ir depois

- Leia a descrição completa do Bug Hunt Bench em bughunt.productcompass.pm, para entender como cada bug é contado.
- Veja os dados-fonte do teste em github.com/phuryn/bug-hunt-bench.
- Pratique: escolha uma revisão real do seu código, rode no modo low e anote o custo e os bugs corrigidos. Depois repita no modo high e compare.

## Além do vídeo

- Nos testes com assinatura, uma assinatura de US$ 22 rendeu cerca de US$ 44 em tokens de API, o que a fonte compara a 5 a 25 vezes menos que a maioria dos laboratórios oferece.
