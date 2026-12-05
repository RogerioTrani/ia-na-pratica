# Amazon Ergo 1.0 empata com Qwen e custa 6,5x menos por correção

_2026-12-05 · noticia_

Esta apostila explica o teste do VentureBeat que comparou nove modelos de IA na correção de bugs reais de software. Você vai entender o ranking de acertos, por que o custo por acerto e a taxa de cache pesam tanto quanto o desempenho bruto, e como os modelos falham quando não resolvem a tarefa. Também verá a armadilha que todos os nove modelos caíram, um caso em que dois bugs se anularam e a contagem total pareceu correta. No fim, você sabe como medir o custo real de correção no seu próprio repositório antes de trocar de modelo.

## O fato

O VentureBeat publicou um teste interno de engenharia de software que avaliou nove modelos de IA de fronteira na correção de falhas reais de software. Cada modelo teve quinze tentativas. O Gemini 4 Neon, do Google, liderou com 10 acertos. O Claude Opus 5.5, da Anthropic, fez 8, e o Claude Sonnet 5.5, também da Anthropic, fez 7.

O destaque da reportagem foi a Amazon Ergo 1.0, um modelo de pesos abertos recém-lançado pela Amazon. Ele fez 6 acertos, o mesmo número do Qwen 3.8 Max Prime, da Alibaba. A diferença está no custo: cada acerto do Ergo saiu por cerca de US$ 1,17, contra US$ 7,59 do Qwen. O teste foi divulgado no artigo original, publicado em 4 de dezembro de 2026.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## Por que isso importa

![Cada tentativa de correção passa por etapas que consomem recursos, cobrados por token.](figuras/02-por-que-isso-importa.png)

_Cada tentativa de correção passa por etapas que consomem recursos, cobrados por token._

Depuração é o trabalho de encontrar e corrigir o erro que faz um programa se comportar de forma errada. Quando um modelo de IA faz essa tarefa, cada tentativa consome recursos: o modelo lê trechos do código, roda ferramentas, testa hipóteses e gera a correção. Essas etapas são cobradas, geralmente por token, a unidade com que os modelos medem texto de entrada e de saída.

Um benchmark é um teste padronizado que roda vários modelos sobre as mesmas tarefas, para permitir comparação. O ranking de acertos mostra quem resolve mais, mas não mostra quanto custou resolver. Por isso o teste do VentureBeat mediu dois lados: a taxa de acerto e o custo por acerto. Para quem usa IA para corrigir código todo dia, o segundo número pode mudar a escolha mais do que o primeiro.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## O ranking dos modelos

Em quinze tentativas, o Gemini 4 Neon acertou 10 vezes e ficou em primeiro. O Claude Opus 5.5 acertou 8 e o Claude Sonnet 5.5 acertou 7. Esses três formaram o topo da lista.

No meio da tabela ficaram a Amazon Ergo 1.0 e o Qwen 3.8 Max Prime, com 6 acertos cada. Logo abaixo vieram o GPT-6.2 Sol e o GPT-6.1 Terra, da OpenAI, com 5 acertos cada. O DeepSeek V4.1 Flash fechou a lista com 4 acertos.

Um empate em número de acertos não significa empate em utilidade. Dois modelos com a mesma nota podem ter custos muito diferentes, e é isso que a próxima seção explica.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## Custo por acerto: Amazon Ergo contra Qwen

![Custo por acerto: Amazon Ergo 1.0 saiu por US$ 1,17 e Qwen 3.8 Max Prime por US$ 7,59.](figuras/04-custo-por-acerto-amazon-ergo-contra-qwen.png)

_Custo por acerto: Amazon Ergo 1.0 saiu por US$ 1,17 e Qwen 3.8 Max Prime por US$ 7,59._

Custo por acerto é o gasto total dividido pelo número de correções bem-sucedidas. Ele responde a uma pergunta prática: quanto custa cada bug resolvido. O preço de tabela de um token diz quanto custa cada unidade, mas não diz quantas unidades o modelo gastou até acertar.

O Ergo e o Qwen empataram com 6 acertos. Como o custo por acerto do Ergo foi de cerca de US$ 1,17 e o do Qwen de US$ 7,59, a diferença é de 6,5 vezes. Se o custo por acerto fosse o do Qwen, o gasto mensal seria mais de seis vezes o do Ergo, mantido o mesmo volume e a mesma taxa de acerto do teste.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## O custo escondido do cache

Agentes de código reenviam o contexto do repositório ao modelo a cada passo. Esse contexto pode ter dezenas de milhões de tokens no total. Para não pagar o preço cheio em todo envio, muitos provedores oferecem cache de prompt: quando um trecho já foi processado antes, ele é reaproveitado por um preço menor. A taxa de acerto do cache é a parcela desses tokens que foi reaproveitada.

O Gemini 4 Neon teve a menor taxa de acerto do grupo, 85%. Os 15% de tokens sem cache representaram 55% dos US$ 49,06 gastos pelo modelo. Ou seja, uma parcela pequena do volume respondeu pela maior parte da conta.

Segundo o relatório, se o Neon tivesse atingido 95% de acerto no cache, o custo total cairia para cerca de US$ 31,80, o que o tornaria mais econômico que o Claude Opus 5.5. Esse é um cálculo do relatório, não uma medição do teste. Já o Qwen 3.8 Max Prime manteve 96% de acerto no cache e ainda assim gastou US$ 45,54, porque o preço do token em cache dele era bem maior que o dos concorrentes. Cache alto não garante custo baixo: o preço de cada tipo de token também conta.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## Dois jeitos de falhar

Quando não conseguem resolver uma tarefa, os modelos falham de dois jeitos diferentes. O teste os classificou em dois grupos, e saber em qual grupo um modelo cai ajuda a prever o que ele faz no pior caso.

O primeiro grupo são os que esgotam o orçamento. Eles usam todas as chamadas de ferramenta permitidas antes de chegar a uma solução. Nesse grupo estão o Gemini 4 Neon, o Gemini 4 Argon, o Qwen 3.8 Max Prime, a Amazon Ergo 1.0 e o DeepSeek V4.1 Flash. Segundo o relatório, aumentar o limite de chamadas poderia melhorar o desempenho desses modelos. Isso é uma hipótese levantada pelo teste, e não um resultado medido.

O segundo grupo são os que param cedo. Eles acham que resolveram o problema e entregam uma correção quebrada. Nesse grupo estão o Claude Sonnet 5.5, o GPT-6.2 Sol, o GPT-6.1 Terra e o Claude Opus 5.5. O Claude Sonnet 5.5 se destacou na eficiência: completou as tentativas em uma mediana de 13 turnos e teve custo de US$ 0,62 por acerto. O problema mais caro, segundo o teste, é justamente o que parece pronto.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## A armadilha que pegou todos os modelos

Na tarefa final, chamada de R5, todos os nove modelos erraram. A tarefa tinha dois bugs que se mascaravam. Um deles, na camada de ingestão de dados, descartava respondentes válidos. O outro deixava passar respondentes inválidos.

Como o número de linhas perdidas foi igual ao número de linhas incluídas indevidamente, o total de respondentes pareceu correto. Os modelos usaram esse total como prova de que a base estava íntegra e não olharam a composição da amostra. O erro estava na população, e não no número total.

O total continua em mil, e um relatório que só confere o total passa sem alarme. Só a checagem da composição revela o problema. O teste também relacionou esse achado a uma observação do benchmark de análise de dados da Plotly, que notou que até modelos bem colocados, como o Ergo, podem ter dificuldade para encontrar padrões ocultos de dados que se anulam.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## Os números

Cada número abaixo precisa do que ele mede para ser lido corretamente.

- 10 de 15: Acertos do Gemini 4 Neon em quinze tentativas. Mede a taxa de acerto no teste, não a taxa em qualquer outro projeto.
- 8 de 15 e 7 de 15: Acertos do Claude Opus 5.5 e do Claude Sonnet 5.5, na mesma base de quinze tentativas.
- 6 de 15: Acertos da Amazon Ergo 1.0 e do Qwen 3.8 Max Prime, que empataram.
- US$ 1,17 e US$ 7,59: Custo por acerto do Ergo e do Qwen. É gasto dividido por acertos, não preço de tabela de um token.
- 6,5 vezes: Razão entre US$ 7,59 e US$ 1,17. Vale para este teste, com estes modelos e estas tarefas.
- 85%: Taxa de acerto do cache do Gemini 4 Neon, a menor do grupo. Mede a parcela de tokens reaproveitados, não a qualidade da resposta.
- US$ 49,06: Gasto total do Gemini 4 Neon no teste. Os 15% sem cache responderam por 55% desse valor.
- 96% e US$ 45,54: Taxa de acerto do cache e gasto total do Qwen 3.8 Max Prime. Mostram que cache alto não garante custo baixo.
- US$ 0,62 e 13 turnos: Custo por acerto e mediana de turnos do Claude Sonnet 5.5. Mostram eficiência, não capacidade de resolver mais tarefas.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## O que muda para você

Se você usa IA para depurar código, a lição do teste é trocar a pergunta. Em vez de perguntar qual modelo acerta mais, pergunte quanto custa cada correção que ele entrega de fato. Um modelo com menos acertos pode sair mais barato no fim do mês, e um modelo com mais acertos pode ficar caro se o cache for ruim.

Exemplo: imagine que você usa um agente de código no seu projeto. Se a conta sobe sem que as correções aumentem, o problema pode estar na taxa de cache, e não no modelo. Olhar só o preço de tabela esconde esse efeito.

Também vale desconfiar de correções que parecem prontas. O teste mostrou que modelos podem encerrar cedo e entregar algo quebrado, e que todos eles podem aceitar um total correto como prova de que os dados estão certos.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## O que fazer hoje

1. Escolha uma tarefa de correção que você já resolveu no seu repositório. Resultado esperado: você tem um caso real, e não um exemplo genérico, para medir.
2. Anote quanto cada tentativa custou, somando o gasto de todas as tentativas. Resultado esperado: você tem o gasto total da correção.
3. Divida o gasto total pelo número de correções que deram certo. Resultado esperado: você tem o seu custo por acerto, que é o número para comparar modelos.
4. Confira a taxa de acerto do cache do seu uso junto com o custo. Resultado esperado: você sabe se a conta é alta por causa do volume de contexto repetido ou do preço dos tokens.
5. Antes de trocar de modelo, repita o mesmo teste com o modelo candidato. Resultado esperado: a decisão se baseia nos seus números, e não só no ranking.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## O que conferir

- O ranking vem de um teste interno do VentureBeat, com nove modelos e quinze tentativas por modelo. Uma amostra pequena pode variar bastante entre execuções.
- O preço de tabela de um token não é o custo real de uma correção. O que importa é o gasto total dividido pelos acertos.
- A taxa de cache alta não basta: o preço do tipo de token em cache também pesa na conta, como mostrou o caso do Qwen.
- O cenário de 95% de cache para o Gemini 4 Neon é uma estimativa do relatório, e não um resultado medido.
- O efeito de aumentar o limite de chamadas de ferramenta é uma hipótese para os modelos que esgotam o orçamento, não um resultado do teste.
- Todos os nove modelos erraram a tarefa R5. Não confie em um total correto como prova de que a base de dados está íntegra: confira a composição dos registros.
- Correções que parecem prontas precisam de revisão humana antes de ir para produção.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## Glossário

- Benchmark: teste padronizado que roda vários modelos sobre as mesmas tarefas para permitir comparação.
- Token: unidade em que o modelo mede texto de entrada e de saída. É a base da cobrança.
- Cache de prompt: reaproveitamento de trechos já processados, cobrados por um preço menor que o token novo.
- Taxa de acerto do cache: parcela dos tokens de entrada que foi reaproveitada do cache.
- Custo por acerto: gasto total dividido pelo número de correções bem-sucedidas.
- Chamada de ferramenta: ação que o modelo executa fora de si, como rodar um comando ou consultar um arquivo, durante a tarefa.
- Pesos abertos: modelo cujos parâmetros são publicados, permitindo uso e análise por terceiros.
- Bug que se mascara: dois erros que se compensam, de modo que um indicador comum parece correto.

## Para onde ir depois

- Leia o artigo original do VentureBeat para ver a tabela completa de custos e as definições do teste.
- Refaça a conta de custo por acerto com um caso real do seu projeto, usando o passo a passo acima.
- Ao comparar modelos, sempre meça o custo por acerto e a taxa de cache, além do número de acertos.
- Aplique a checagem de composição a qualquer base de dados antes de tirar conclusões de um total.

Fonte: <https://venturebeat.com/technology/we-tested-9-frontier-ai-models-on-real-world-debugging-gemini-4-neon-leads-amazon-ergo-undercuts-qwen-by-6-5x-and-every-model-missed-the-same-trap>

## Além do vídeo

- Afirmação de que o Gemini 4 Neon se destacou em tarefas com dois bugs não relacionados, sem detalhes do teste que a sustentem.
- Menção ao Gemini 4 Argon como integrante do grupo que esgota o orçamento de chamadas, sem dados próprios de acerto ou custo.
