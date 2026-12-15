# DeepSeek V4.1 Flash: US$ 0,02 por milhão de tokens

_2026-12-15 · reportagem_

Esta apostila explica o que o relatório State of AI 2026 da OpenRouter mostra sobre o DeepSeek V4.1 Flash 1017: preço baixo, posição modesta no índice de qualidade e grande fatia do tráfego real. Você vai entender por que, em agentes que chamam o modelo muitas vezes, o preço por token e o cache pesam mais que a tabela de preço sugere. Também vai saber onde o modelo barato não basta, por que o roteador da OpenRouter muda a conta e como medir o custo real de uma tarefa antes de trocar de modelo.

## O fato

A OpenRouter publicou o relatório State of AI 2026, que cobre de dezembro de 2025 a novembro de 2026 e cerca de 3,13 quadrilhões de tokens. Um dos achados é sobre o DeepSeek V4.1 Flash 1017. Ele custa, em média, US$ 0,02 por milhão de tokens e ficou em 19º no Artificial Analysis Intelligence Index, índice que mede a qualidade dos modelos em várias tarefas.

Mesmo nessa posição, o V4.1 Flash 1017 e a versão original do V4.1 Flash, somados, responderam por mais de um terço de todos os tokens da plataforma no período analisado, que inclui novembro. Os dados vêm do tráfego real da OpenRouter, que atende muitos clientes ao mesmo tempo, e não de um teste de laboratório.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Por que isso importa

Modelos de linguagem cobram por token. Um token é um pedaço de texto, e a cobrança vale para o que entra no modelo (entrada) e para o que ele devolve (saída). Em uma conversa simples, a diferença de preço entre dois modelos aparece pouco. Em um sistema que roda o tempo todo, ela se multiplica.

Qualidade e custo também não andam juntos de forma automática. Um índice de qualidade mede desempenho em tarefas de teste. Já o volume de tokens mostra o que as pessoas de fato usam, e as duas medidas podem contar histórias diferentes. Por isso o dado que mais importa aqui é o que os clientes escolheram, não só a nota no ranking.

## Agentes releem o contexto a cada passo

![Requisição média de agente em outubro: 86.200 tokens, contra 3.500 de uso humano.](figuras/03-agentes-releem-o-contexto-a-cada-passo.png)

_Requisição média de agente em outubro: 86.200 tokens, contra 3.500 de uso humano._

Um agente é um programa que chama o modelo várias vezes para terminar uma única tarefa, usando ferramentas no caminho. A cada chamada, ele reenvia instruções, arquivos e resultados anteriores. Assim, o mesmo contexto é lido de novo dezenas, às vezes centenas de vezes.

Os dados mostram o tamanho desse efeito. Em outubro, a requisição média de um agente carregou 86.200 tokens, contra cerca de 3.500 de uma requisição de uso humano, uma diferença de cerca de 24 vezes. Em dezembro de 2025, as chaves agentes respondiam por cerca de 19% dos tokens. Em novembro de 2026, chegaram a 79%.

## Cache: o contexto relido que sai mais barato

![Tokens de entrada dos agentes lidos do cache: 55% em dez/2025 e 91% em nov/2026.](figuras/04-cache-o-contexto-relido-que-sai-mais-bar.png)

_Tokens de entrada dos agentes lidos do cache: 55% em dez/2025 e 91% em nov/2026._

Cache é a memória do provedor para um contexto que já foi processado. Quando o contexto repetido está no cache, o token é lido com um preço bem menor. Na média de toda a plataforma, um token de entrada sem cache custa quase 8 vezes mais que um lido do cache, e um token de saída custa 28 vezes mais que um lido do cache.

Como o agente relê quase o mesmo contexto muitas vezes, o cache muda o custo final. Na semana de 1º de dezembro de 2025, 55% dos tokens de entrada dos agentes foram lidos do cache. Na semana de 9 de novembro de 2026, foram 91%. Para o uso humano, a mesma medida foi de 20% para 27%.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Preço por milhão de tokens: US$ 0,02 contra US$ 0,59

![Preço efetivo médio por milhão de tokens: US$ 0,02 contra US$ 0,59 do Claude Opus 5.5.](figuras/05-preco-por-milhao-de-tokens-us-0-02-contr.png)

_Preço efetivo médio por milhão de tokens: US$ 0,02 contra US$ 0,59 do Claude Opus 5.5._

O V4.1 Flash 1017 aparece com preço efetivo médio de US$ 0,02 por milhão de tokens. O Claude Opus 5.5, da Anthropic, líder de gastos da plataforma em novembro com 14% do total, aparece com US$ 0,59 no mesmo critério. A diferença é de cerca de 30 vezes.

Preço efetivo médio (blended effective rate) é uma média que considera o que o cliente de fato paga, e não só o preço de entrada da tabela. Ele inclui o cache e a saída. Por isso um preço de entrada baixo nem sempre significa custo baixo no fim, e a comparação só faz sentido entre modelos medidos do mesmo jeito.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Ranking de qualidade: 19º, com cerca de metade da nota

No Artificial Analysis Intelligence Index, o V4.1 Flash 1017 ficou em 19º. A nota dele é cerca de metade da nota do modelo líder, o Claude Fable 5.2. Pelo ranking, ele fica bem atrás dos primeiros colocados.

O ranking, porém, não mostra o que as pessoas usam. Dos dez modelos com maior pontuação no índice, só o Claude Opus 5.5 e o Claude Sonnet 5.5 ficaram com mais de 1% dos tokens da OpenRouter em novembro. Seis dos dez foram lançados durante o próprio mês de novembro, então a fatia deles cobre só parte do período.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Uso real: mais de um terço dos tokens

Em novembro, o V4.1 Flash 1017 e a versão original do V4.1 Flash, somados, ficaram com mais de um terço de todos os tokens da OpenRouter. O resultado mostra que um modelo capaz o bastante, por uma fração do preço, pode conquistar uma fatia grande do tráfego, mesmo sem estar no topo da qualidade.

Esse número mede volume, não utilidade. Token é uma medida imperfeita de valor. Mesmo assim, como indicador de escolha, a distância entre o ranking e o tráfego é grande.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Limite: raciocínio difícil ainda pede modelo caro

Nem toda tarefa cabe no modelo barato. Em matemática e lógica, o preço médio sobe para US$ 1,01 por milhão de tokens. Isso é mais de 6 vezes o preço médio de implementação de software, que ficou em US$ 0,15 no mesmo critério.

Esse tipo de tarefa pede raciocínio longo, e o modelo de ponta ainda faz diferença nele. A economia, portanto, depende do tipo de trabalho. Um modelo barato pode carregar o volume de uma parte do sistema enquanto a parte difícil fica com um modelo mais caro.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Como o roteador escolhe o provedor

Quando você usa a OpenRouter, a plataforma escolhe o provedor que atende cada requisição. Até outubro de 2026, o roteador padrão ordenava os provedores sobretudo pelo preço de entrada. Isso fazia provedores baratos ganharem tráfego mesmo quando ficavam lentos ou pouco confiáveis, e um preço de entrada baixo nem sempre virava custo baixo, porque o cache e a saída também contam.

No fim de outubro, a OpenRouter refez o roteador. Agora ele calcula um custo de rota em tempo real, que considera o preço efetivo (com a taxa de acerto do cache), a velocidade (tempo até o primeiro token e vazão), a confiabilidade, os limites de uso e a qualidade da saída, como chamadas de ferramenta bem formadas. Os provedores dentro de 1,3 vez do melhor custo total esperado recebem a maior parte das requisições. Assim, um provedor rápido e confiável pode cobrar um pouco mais e ainda ganhar volume.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Os números

- US$ 0,02 por milhão de tokens: preço efetivo médio do DeepSeek V4.1 Flash 1017. Significa que, nesse critério, ele é o modelo barato do volume, mas não diz quanto custa cada tarefa do seu agente.
- US$ 0,59 por milhão de tokens: preço efetivo médio do Claude Opus 5.5. Significa que ele custa cerca de 30 vezes mais que o V4.1 Flash 1017 no mesmo critério, e é o líder de gastos da plataforma em novembro, com 14% do total.
- 19º lugar: posição do V4.1 Flash 1017 no Artificial Analysis Intelligence Index. Significa que a nota dele, mesmo sendo cerca de metade da do líder, não impediu o uso massivo. Não diz que ele serve para toda tarefa.
- Mais de um terço dos tokens: soma das duas versões do V4.1 Flash em novembro. Mede volume de tráfego na OpenRouter, não qualidade nem satisfação.
- 79% dos tokens: parcela das chaves agentes em novembro, contra 19% em dezembro de 2025. Mostra o crescimento do uso de agentes, não o custo de cada um.
- 86.200 e 3.500 tokens: média de uma requisição agente e de uma requisição de uso humano em outubro. Significa que o agente carrega cerca de 24 vezes mais contexto por requisição.
- US$ 1,01 e US$ 0,15 por milhão de tokens: preços médios de matemática e lógica e de implementação de software. Mostram que o tipo de tarefa muda o custo em mais de 6 vezes.
- 84%: queda do preço médio por milhão de tokens pagos, de janeiro a novembro de 2026. É uma média da plataforma inteira e não se aplica a um modelo ou a um agente específico.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## O que muda para você

Se você usa um agente, a escolha do modelo não depende só da tabela de preço. O que pesa é quantas vezes o modelo é chamado, quanto contexto repetido ele recebe e quanto dessa repetição sai do cache. Um modelo com preço de entrada baixo pode sair caro se o agente gera muita saída, e um modelo mais caro por token pode sair mais barato no conjunto se o cache for bem aproveitado.

Exemplo: imagine um agente que chama o modelo muitas vezes para terminar uma tarefa, reenviando a cada chamada as instruções e os resultados anteriores. Se a maior parte desse contexto está no cache, cada token relido sai muito mais barato do que um token novo, e a conta da tarefa muda. Por isso, a pergunta útil não é qual modelo tem o menor preço, e sim quanto custa uma tarefa completa com o modelo que você pretende usar.

## O que fazer hoje

1. escolha uma tarefa completa que o seu agente executa, do começo ao fim. Resultado esperado: você tem uma tarefa definida para medir, e não um teste solto.
2. conte quantas vezes o modelo é chamado para concluir essa tarefa, incluindo as chamadas repetidas. Resultado esperado: você sabe quantas chamadas uma tarefa custa.
3. some o custo dessas chamadas com o cache contando, e não só o preço de tabela. Resultado esperado: um custo por tarefa, que é a medida que compara modelos de verdade.
4. refaça a mesma conta com um modelo barato, na mesma tarefa. Resultado esperado: uma comparação lado a lado, com o mesmo trabalho feito por dois modelos.
5. use o modelo barato no volume e reserve o modelo caro para a parte que exige raciocínio longo. Resultado esperado: um custo por tarefa menor, mantendo o modelo caro onde a tarefa é difícil.

## O que conferir

Os dados são de um período específico, de dezembro de 2025 a novembro de 2026, e de um tráfego específico, o da OpenRouter. O relatório diz que a plataforma não é o mercado inteiro. Não generalize os números para outro serviço ou outro provedor sem medir.

O preço efetivo de US$ 0,02 e a diferença de cerca de 30 vezes são médias. Cada tarefa, cada cache e cada padrão de saída muda o resultado. Um número de média não diz quanto a sua tarefa vai custar.

O ranking de qualidade mede tarefas do índice, não o seu caso. Um modelo 19º pode ser suficiente para parte do trabalho e insuficiente para outra. Em matemática e lógica, o custo médio sobe bastante, e o modelo de ponta ainda faz diferença.

Os números de cada modelo valem só para o modelo nomeado. Não atribua a um modelo, versão ou plano o recurso, o preço ou o resultado de outro.

Antes de trocar o modelo de um agente em produção, teste a troca nas suas tarefas reais e confira a qualidade da saída, especialmente nas chamadas de ferramenta.

## Glossário

- Token: pedaço de texto que o modelo lê na entrada e produz na saída. A cobrança é feita por token.
- Agente: programa que chama o modelo várias vezes para concluir uma tarefa, usando ferramentas no caminho.
- Cache: memória do provedor para um contexto já processado, lido com preço menor nas chamadas seguintes.
- Token de entrada e de saída: o que o modelo lê e o que ele devolve. A saída costuma custar bem mais.
- Preço efetivo médio (blended effective rate): média do que o cliente paga por milhão de tokens, considerando cache e saída.
- Artificial Analysis Intelligence Index: índice que mede a qualidade dos modelos em várias tarefas.
- Modelo de pesos abertos: modelo cujos pesos são publicados, de modo que provedores diferentes podem servi-lo.
- Roteador: parte da OpenRouter que escolhe o provedor que atende cada requisição.

## Para onde ir depois

- Leia o relatório State of AI 2026 da OpenRouter na íntegra, em openrouter.ai/state-of-ai/2026, para ver os dados por tarefa e por modelo.
- Faça a medição do passo a passo em uma tarefa real do seu agente, com o cache contando.
- Compare os modelos pelo custo por tarefa, e não só pelo preço por milhão de tokens.

Fonte: <https://openrouter.ai/state-of-ai/2026>

## Além do vídeo

- Kimi K3, da Moonshot AI, teve preço médio de US$ 0,66 por milhão de tokens em outubro, acima do GPT-6.1 Sol, com US$ 0,53.
- Os provedores que atendem o tráfego na OpenRouter passaram de 65, em dezembro de 2025, para 108, em novembro de 2026.
- Modelos de pesos abertos tiveram 73% dos tokens na semana de 9 de novembro e 78% na semana de 23 de novembro.
- Entre janeiro e novembro de 2026, os tokens pagos cresceram 52 vezes e o gasto pago cresceu 8,4 vezes.
- Contas com retenção zero de dados (ZDR) responderam por 22% do gasto total no período do relatório, contra 9% um ano antes.
- Em outubro, contas com gasto de pelo menos US$ 10.000 por mês usaram em média 44 modelos, contra 23 em junho.
