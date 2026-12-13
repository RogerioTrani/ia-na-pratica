# Muse Ember 1.1: mais nota, menos custo por tarefa

_2026-12-13 · noticia_

A Meta lançou o Muse Ember 1.1, sucessor do Muse Ember 1.0, com nota maior em agentes, programação e trabalho com imagens e documentos, e com custo menor por tarefa. Nesta apostila você aprende o que é custo por tarefa, por que ele pesa em agentes de IA e como ler a nota do índice da Artificial Analysis. Também vê os preços, o período gratuito e as armadilhas da comparação com o Claude Haiku 5.5. Ao final, você sabe calcular o custo do seu próprio agente antes de trocar de modelo.

## O fato

A Meta lançou o Muse Ember 1.1, versão seguinte do Muse Ember 1.0. Segundo a empresa, o modelo ficou mais forte em agentes, em programação e em trabalho com imagens e documentos, e custa menos por tarefa. Ele já está disponível no Muse Code e na Meta Model API, com o identificador muse-ember-1.1.

Os números de nota e custo desta apostila vêm do Artificial Analysis Intelligence Index v5.0.2, publicado em 8 de dezembro de 2026. Nesse índice, o custo por tarefa é calculado com o preço de lista de cada modelo. Os resultados de avaliações internas são da própria Meta, e a apostila sempre diz de onde vem cada número.

O Muse Ember 1.1 também está disponível pelo Google Cloud, Cloudflare, Oracle, OpenCode, OpenRouter, Vercel e Box.

## Por que isso importa

Um agente de IA é um programa que executa vários passos seguidos, sem que uma pessoa digite cada um. Para cumprir uma tarefa, ele chama o modelo de linguagem muitas vezes: para ler um pedido, planejar, escrever código, conferir um resultado e seguir adiante. Cada uma dessas chamadas é cobrada pelo volume de tokens que entra e que sai.

Por isso o preço por tarefa importa mais do que o preço por token isolado. Um modelo pode ter preço de entrada baixo e ainda assim sair caro se resolve a tarefa em muitas voltas ou se precisa de muito raciocínio para chegar ao resultado. O custo por tarefa junta as duas coisas: quanto se paga para o agente terminar o trabalho inteiro.

## Fronteira de eficiência: nota por dólar gasto

A fronteira de eficiência é o conjunto de modelos que entregam a maior nota para cada dólar gasto. Um modelo que está nessa linha não tem outro que faça mais por menos. Se um modelo fica abaixo dela, algum concorrente entrega nota igual ou maior pelo mesmo custo, ou nota maior pelo mesmo custo.

Segundo a Meta, o Muse Ember 1.0 já estava nessa linha no lançamento: nenhum outro modelo tinha nota maior por tarefa. A empresa afirma que o Muse Ember 1.1 avança essa linha em agentes, programação e trabalho multimodal. Na prática, quem roda agentes deveria ganhar nota e pagar menos por tarefa. Essa afirmação só vale para o seu caso se você medir o custo do seu próprio fluxo, como mostra a última seção.

## Nota no índice Artificial Analysis

![Índice: Muse Ember 1.1 com 40,8 pontos; Haiku 5.5 com 24,6 na configuração mais barata.](figuras/04-nota-no-indice-artificial-analysis.png)

_Índice: Muse Ember 1.1 com 40,8 pontos; Haiku 5.5 com 24,6 na configuração mais barata._

O índice da Artificial Analysis reúne várias provas de IA em uma só pontuação. Ele serve para comparar modelos de forma geral, sem olhar uma prova isolada. A nota não diz tudo sobre o seu caso, mas mostra o quanto o modelo rende em um conjunto amplo de tarefas.

No índice, o Muse Ember 1.1 chegou a 40,8 pontos com o raciocínio no nível máximo, ao custo de US$ 0,077 por tarefa. O Claude Haiku 5.5 apareceu com 24,6 pontos na configuração mais barata da tabela, a US$ 0,092 por tarefa. Essa comparação usa a configuração mais barata do Haiku, e por isso não é a comparação de nível máximo. No nível máximo, o Haiku 5.5 chega a 36,5 pontos, a US$ 0,411 por tarefa, e aí o Muse Ember 1.1 tem nota maior e custo menor.

## Custo por tarefa: onde a diferença se multiplica

![Custo por tarefa a preço de lista: US$ 0,077 do Muse Ember 1.1 e US$ 0,092 do Haiku 5.5.](figuras/05-custo-por-tarefa-onde-a-diferenca-se-mul.png)

_Custo por tarefa a preço de lista: US$ 0,077 do Muse Ember 1.1 e US$ 0,092 do Haiku 5.5._

Custo por tarefa é o valor que o índice cobra para o modelo completar uma tarefa do teste, somando todas as chamadas feitas nela. Ele é calculado com o preço de lista, ou seja, o preço de tabela publicado pelo fornecedor. Não é um valor negociado com desconto, e não considera contratos de volume.

Em valores de tabela, o Muse Ember 1.1 sai por US$ 0,077 por tarefa e o Claude Haiku 5.5, na configuração mais barata, sai por US$ 0,092. Ela cresce na mesma proporção que o número de tarefas: se um agente faz mil tarefas, a diferença já é de US$ 15 nessa conta. Se faz um milhão, é de US$ 15 mil.

## Subagentes: quem planeja e quem executa

Um agente de programação costuma quebrar o trabalho em subtarefas, como ler um arquivo, editar uma função ou rodar um teste, e enviar cada uma delas para um modelo. Essas subtarefas acontecem centenas de vezes numa sessão. A Meta diz que o Muse Ember 1.1 foi feito para esse volume de trabalho.

Um subagente é o modelo que executa a parte repetitiva de um trabalho maior. O modelo maior planeja o trabalho e decide o que precisa ser feito. Segundo a Meta, o Muse Wonder faz esse papel de planejamento e o Muse Ember cuida do volume. Para quem monta o agente, isso significa usar um modelo maior para o planejamento e o Muse Ember para as chamadas repetidas, pagando menos por ciclo de execução.

## Terminal-Bench: tarefas de terminal

![Terminal-Bench: Muse Ember 1.1 faz 54,0 pontos; os outros modelos, de 41,9 a 12,6.](figuras/07-terminal-bench-tarefas-de-terminal.png)

_Terminal-Bench: Muse Ember 1.1 faz 54,0 pontos; os outros modelos, de 41,9 a 12,6._

O Terminal-Bench 4.1 mede se o agente consegue executar passos num terminal e resolver problemas sozinho, sem uma pessoa digitando cada comando. É uma prova de execução, e não só de conversa. Por isso é útil para quem pensa em usar agentes em tarefas reais.

Nessa prova, o Muse Ember 1.1 fez 54,0 pontos, a versão 1.0 fez 41,9, o Claude Haiku 5.5 fez 33,3 e o GPT-6 Luna fez 12,6. A melhora de uma geração para a outra aparece também aqui. Todos os agentes dessa prova usaram o mesmo arcabouço, o mini-swe-agent, o que torna a comparação entre eles mais justa.

## Outras provas da Meta

A Meta publicou uma tabela com várias provas, todas com os modelos em nível máximo de raciocínio. Os valores abaixo são os da tabela, na ordem Muse Ember 1.1, Muse Ember 1.0, Claude Haiku 5.5 e GPT-6 Luna. Eles vêm das avaliações da própria Meta e não de um terceiro. Cada prova mede uma coisa diferente, então nenhuma delas resume o modelo sozinha.

- AutomationBench-AA (automação de processos de negócio): 42,2; 37,8; 13,9; 20,2.
- Agents' Last Exam: 66,4; 61,6; 57,0; 57,1.
- Personal Superintelligence Index, índice que a Meta compõe com várias provas de agentes e trabalho de escritório: 50,6; 46,7; 36,1; 37,8.
- Coding Agent Index-AA (programação em agentes): 46; 40; 30; 26. Os harnesses usados foram Muse Code, Claude Code e Codex.
- GDP.pdf-AA (leitura de documentos): 27,4; 22,8; 20,8; 22,8.
- OSWorld 2.1 (tarefas em interface de computador), com crédito parcial: 75,7; 69,5; 68,9; 50,5. Com sucesso binário, que vale só quando a tarefa termina por completo: 39,1; 33,8; 27,8; 17,0.
- General Artificial Analysis Index: 41; 36; 37; 28.
- Vals Index: 61,7; 58,1; 57,0; 50,3.

## Contexto longo e cache: onde o custo cai

O contexto é tudo o que o modelo lê numa chamada: instruções, histórico, documentos. Com contextos longos, o custo de cada token novo tende a crescer, porque o modelo precisa processar mais informação. A Meta afirma que o Muse Ember 1.1 tem uma arquitetura mais eficiente, e que contextos longos agora pesam bem menos no custo por token novo. Segundo a empresa, com 256 mil tokens de contexto, o Muse Ember 1.1 custa por token gerado aproximadamente o mesmo que o Muse Ember 1.0 custava com 48 mil.

A segunda parte é o cache. Quando o mesmo contexto é reutilizado em vários pedidos, ele pode ser lido já guardado, e não processado de novo. A Meta corta em 50% o preço dessa leitura. Para um agente que repete as mesmas instruções em toda chamada, isso barateia o ciclo inteiro.

## Preços e disponibilidade

Nas primeiras semanas, o uso é gratuito até 15 de dezembro. Depois de uma semana de lançamento, a entrada passa a custar US$ 0,07 por milhão de tokens, e a saída, US$ 0,35 por milhão. Segundo a Meta, esse preço fica 30% abaixo do Muse Ember 1.0. A empresa também removeu o adicional para prompts longos: o preço é o mesmo em qualquer tamanho de prompt.

O modelo tem janela de contexto de 1 milhão de tokens e pode gerar até 512 mil tokens de saída. O identificador para usar na Meta Model API é muse-ember-1.1.

## Segurança antes do lançamento

Antes do lançamento, a Meta avaliou o Muse Ember 1.1 com o Meta Superintelligence Scaling Framework, o mesmo arcabouço usado nos modelos maiores da empresa. As áreas avaliadas foram riscos químicos e biológicos, segurança cibernética e perda de controle. Em todas as três, o modelo ficou abaixo dos limiares de alto risco do arcabouço, depois da mitigação aplicada.

Limiar, aqui, é o ponto a partir do qual o risco é considerado alto. Ficar abaixo dele significa que, após as medidas de mitigação, a avaliação não encontrou risco alto nessas áreas. Segundo a Meta, o modelo recebeu o mesmo treinamento e os mesmos testes de segurança centrais dos modelos maiores, e roda com o mesmo nível de barreiras de sistema na Meta Model API.

## Os números

Cada número abaixo tem uma unidade e uma comparação. Leia sempre com o que ele mede e com o que ele não mede.

- 40,8 pontos: nota do Muse Ember 1.1 no Artificial Analysis Intelligence Index v5.0.2, com raciocínio no nível máximo. Mede um conjunto amplo de provas, não uma tarefa específica.
- US$ 0,077 por tarefa: custo do Muse Ember 1.1 no índice, a preço de lista. Vale para a tarefa do teste, não para a sua.
- US$ 0,092 por tarefa: custo do Claude Haiku 5.5 na configuração mais barata da tabela, com nota de 24,6. Não é o nível máximo do Haiku.
- US$ 0,411 por tarefa: custo do Claude Haiku 5.5 no nível máximo, com nota de 36,5. Aí o Muse Ember 1.1 tem nota maior e custo menor.
- 54,0 pontos no Terminal-Bench 4.1: nota do Muse Ember 1.1 em tarefas de terminal, contra 41,9 da versão 1.0 e 33,3 do Claude Haiku 5.5.
- US$ 0,07 por milhão de tokens de entrada e US$ 0,35 por milhão de saída: preço após o período gratuito, válido a partir de uma semana depois do lançamento.
- 30%: redução do preço do Muse Ember 1.1 em relação ao Muse Ember 1.0, segundo a Meta.
- 50%: corte no preço da leitura de contexto guardado em cache, segundo a Meta. Vale para reaproveitar o mesmo contexto em vários pedidos.

## O que muda para você

Se você usa um agente que faz muitas chamadas por tarefa, o preço por token vira um custo total. Exemplo: imagine que seu agente faz N tarefas por dia e cada tarefa gera X chamadas ao modelo. O custo diário é N vezes o custo de uma tarefa. Multiplique esse valor pelo seu N para ver se ele compensa.

Se o seu agente repete as mesmas instruções em todas as chamadas, o corte de 50% no cache também entra na conta. E se ele trabalha com documentos longos, a parte de contexto longo do custo ganha peso. Em todo caso, o número que decide é o do seu fluxo, medido com a sua carga de trabalho.

## O que fazer hoje

1. Use o identificador muse-ember-1.1 na Meta Model API ou no Muse Code. Resultado esperado: as chamadas do seu agente passam a usar o Muse Ember 1.1, sem cobrança até 15 de dezembro.
2. Conte quantas chamadas o seu agente faz em uma tarefa típica. Resultado esperado: um número de chamadas por tarefa, medido no seu uso real e não em estimativa.
3. Some os tokens de entrada e de saída dessas chamadas e multiplique pelo preço: US$ 0,07 por milhão de tokens de entrada e US$ 0,35 por milhão de saída. Resultado esperado: o custo estimado de uma tarefa no seu caso.
4. Compare esse valor com o custo que você paga hoje pelo seu modelo atual. Resultado esperado: a decisão de trocar, manter ou testar mais, com base no seu caso e não no índice.

## O que conferir

- O custo por tarefa do índice usa preço de lista. Se você tem contrato, desconto ou volume, o seu custo real pode ser outro.
- A comparação com o Claude Haiku 5.5 depende da configuração. Na configuração mais barata, o Haiku tem nota de 24,6; no nível máximo, tem 36,5, com custo de US$ 0,411 por tarefa. Compare sempre no mesmo nível de raciocínio.
- Os resultados de Terminal-Bench 4.1 usaram o arcabouço mini-swe-agent. Os de Coding Agent Index usaram Muse Code, Claude Code e Codex. Resultados com outro arcabouço podem mudar.
- No OSWorld 2.1, há dois números: crédito parcial e sucesso binário. O parcial conta progresso, e o binário conta só a tarefa terminada. Não compare um com o outro.
- As avaliações internas, como a tabela da Meta com várias provas, são da própria empresa. Elas indicam direção, mas não substituem um teste no seu caso.
- A eficiência com contextos longos é uma estimativa da Meta, feita a partir do throughput medido por GPU. Não é o custo que você verá na sua fatura.
- O preço de US$ 0,07 e US$ 0,35 vale depois de uma semana de lançamento. Até 15 de dezembro, o uso é gratuito. Não some os dois períodos.
- Antes de colocar o modelo em produção, teste com tarefas reais do seu agente: nota, custo e falhas. Um número de índice não mostra as falhas do seu fluxo.

## Glossário

- Agente: programa que executa vários passos seguidos, chamando um modelo de IA em cada um deles.
- Subagente: modelo que executa a parte repetitiva de um trabalho maior, enquanto outro modelo planeja.
- Token: pedaço de texto que o modelo lê ou escreve. A cobrança é feita por milhão de tokens.
- Custo por tarefa: valor pago para o modelo completar uma tarefa inteira, somando todas as chamadas feitas nela.
- Preço de lista: preço de tabela publicado pelo fornecedor, sem desconto negociado.
- Fronteira de eficiência: conjunto de modelos que entregam a maior nota para cada dólar gasto.
- Índice de inteligência: pontuação única que reúne várias provas de IA, como o Artificial Analysis Intelligence Index.
- Esforço de raciocínio: nível de tempo e cálculo que o modelo usa antes de responder. No máximo, ele usa mais recursos e costuma render mais nota.
- Cache: guarda do contexto já processado, para que ele não precise ser lido de novo em pedidos seguidos.
- Contexto: tudo o que o modelo lê em uma chamada, como instruções, histórico e documentos.
- Janela de contexto: quantidade máxima de tokens de contexto que o modelo aceita em uma chamada.
- Prefill: processamento dos tokens de entrada, antes de o modelo começar a responder.
- Decode: geração dos tokens de saída, uma resposta depois da outra.
- Limiar de alto risco: ponto a partir do qual a avaliação de segurança considera o risco alto em uma área.

## Para onde ir depois

- Teste o muse-ember-1.1 com tarefas reais do seu agente enquanto o uso é gratuito, até 15 de dezembro.
- Anote o número de chamadas por tarefa e o custo medido. Esses dados valem mais do que qualquer tabela de índice.
- Refaça a conta com o preço cobrado depois de uma semana de lançamento, quando o uso deixar de ser gratuito.
- Compare os resultados do seu teste com as provas citadas nesta apostila. Se a sua tarefa for de terminal, programação ou documentos, dê atenção às provas dessas áreas.

## Além do vídeo

- Agent Arena Index e Arena 3D (medidas Elo): Muse Ember 1.1 com 1.125 e 1.690; Claude Haiku 5.5 com 1.103 e 1.630, ambos em alto esforço de raciocínio, e não em nível máximo.
- Resultados de Personal Superintelligence Index e Vals Index, listados com as outras provas da Meta.
- Janela de contexto de 1 milhão de tokens e saída de até 512 mil tokens, citadas na seção de preços.
