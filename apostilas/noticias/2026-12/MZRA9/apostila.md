# Muse Ember 1.1 programa por 7 centavos e passa o DeepSeek

_2026-12-11 · noticia_

O Ben, fundador da Stet, testou o Muse Ember 1.1, o modelo mais barato da Meta, em 24 mudanças reais do repositório da empresa e comparou com o DeepSeek V4.1 Flash, o Claude Haiku 5.5, o GPT-6 Luna e modelos de ponta. Esta apostila explica como o teste foi feito, como ler a nota e o custo por tarefa, o que a Artificial Analysis mediu e qual é o ponto cego do Ember. Depois de ler, você sabe quando vale usar o Ember como subagente de código e o que revisar no que ele entrega.

## O fato

Em 10 de dezembro de 2026, o Ben, fundador da Stet, publicou um teste do Muse Ember 1.1, o menor e mais barato modelo multimodal da Meta. Ele rodou o Ember nos cinco níveis de esforço e comparou com outros modelos em 24 mudanças reais do repositório da Stet.

No esforço máximo, o Ember fez 54 pontos, gastando cerca de 7 centavos de dólar por tarefa. O DeepSeek V4.1 Flash fez 49, gastando 28 centavos. Na Artificial Analysis, o placar vai no mesmo sentido: 41 contra 32.

## Como o teste foi feito

As 24 tarefas são mudanças que já tinham sido aceitas no repositório da Stet: 10 correções curtas e 14 funcionalidades. Cada modelo rodou uma vez cada tarefa em cada configuração.

A nota Stet é a chance de o código de uma configuração vencer o de outra na mesma tarefa, julgando correção e qualidade. Quem julgou foi o GPT-6.2 Sol. A nota 50 é a média do quadro. Além disso, a Stet contou quantas tarefas passaram em testes ocultos, que os modelos não viam.

## O placar completo

A tabela abaixo traz a nota e o custo por tarefa de cada configuração. O sinal 'a partir de' aparece onde faltou o custo de algumas tarefas.

- Claude Opus 5, esforço médio: 60, US$ 6,78.
- GPT-6.2 Sol, esforço médio: 57, a partir de US$ 1,53.
- Muse Ember 1.1, máximo: 54, US$ 0,07.
- Muse Ember 1.1, mínimo: 52, US$ 0,03.
- GPT-6 Luna, máximo: 50, US$ 0,37.
- DeepSeek V4.1 Flash: 49, US$ 0,28.
- Claude Haiku 5.5, mínimo: 48, US$ 0,07.
- Claude Haiku 5.5, máximo: 47, US$ 0,80.
- Muse Spark 1.3: 46, US$ 0,10.
- GPT-6 Luna, mínimo: 38, US$ 0,05.

## Tempo e testes ocultos

O Ember no máximo levou 12 minutos por tarefa e passou nos testes ocultos em 11 de 24, o mesmo número do GPT-6.2 Sol e um a menos que o Claude Opus 5. No mínimo, também levou 12 minutos e passou em 12.

O Claude Haiku 5.5 no máximo levou 58 minutos e o GPT-6 Luna no máximo, 60, e os dois passaram em 7 de 24. A Stet não traz essa linha para o DeepSeek V4.1 Flash.

## Esforço: máximo ou mínimo

Esforço é quanto o modelo pensa antes de responder. Mais esforço costuma custar mais e demorar mais. No Ember, o máximo deu 54 e o mínimo deu 52, por menos da metade do custo. Os níveis do meio ficaram entre 49 e 50.

O Ben não viu ganho nos níveis do meio e recomenda escolher entre o máximo, pela nota, e o mínimo, pelo custo.

## O que a Artificial Analysis mediu

A Artificial Analysis é uma empresa que testa modelos sempre com o mesmo conjunto de tarefas e publica um índice. No esforço máximo, o Ember tem 41 e o DeepSeek V4.1 Flash tem 32. Cada tarefa do índice custou US$ 0,0773 com o Ember e US$ 0,60 com o DeepSeek.

No esforço alto, o DeepSeek fica em 29. Ao comparar notas, confira se as duas são do mesmo esforço. Nos números que a própria Meta publica, o Ember 1.1 tem 41, o Ember 1.0 tinha 36, o Claude Haiku 5.5 tem 37 e o GPT-6 Luna tem 28.

## Preço e acesso

Token é o pedaço de texto que o modelo lê ou escreve; a API cobra por milhão deles. Na página da Meta, o Ember custa US$ 0,07 de entrada, US$ 0,35 de saída e US$ 0,002 no cache, que é o trecho repetido do pedido que a API cobra mais barato. O contexto chega a 1 milhão de tokens e o ID na API é muse-ember-1.1.

Na comparação da Artificial Analysis, o DeepSeek V4.1 Flash custa US$ 0,30 de entrada e US$ 1,20 de saída.

## O ponto cego: provas que ninguém lê

O Ember lê bastante antes de mexer no código: de 56 chamadas de ferramenta por tarefa no mínimo a 93 no máximo, com a primeira edição entre a chamada 23 e a 39. Depois da última edição, rodou os testes de novo em 118 de 119 execuções.

O problema está nas provas. O Ember grava recibos, logs e resumos para mostrar que conferiu o trabalho, mas em geral não lê nem valida esses arquivos, em todos os níveis de esforço. Uma instrução no AGENTS.md reduziu as conferências perdidas de 8 em 8 para 6 em 8. O resumo do Ben é que o Ember é um investigador barato e minucioso, que sempre mostra os recibos e nunca os lê.

Ele também quase não usa o que o repositório oferece: leu uma skill em 1 de 120 execuções e abriu subagentes em 2 de 120.

## Os números que você precisa entender

Cada número mede uma coisa diferente. Leia junto com o que ele não permite concluir.

- 54: nota no teste da Stet, em 24 tarefas de um único repositório. O seu código pode dar outro resultado.
- US$ 0,07: custo médio por tarefa no esforço máximo, nesse repositório.
- 41 contra 32: índice da Artificial Analysis, no esforço máximo dos dois modelos.
- 118 de 119: execuções em que o Ember rodou os testes de novo no fim.
- 11 de 24: testes ocultos que o Ember no máximo passou.

## O que fazer hoje

Se você usa um modelo barato como subagente de código, siga estes passos.

1. Separe algumas mudanças já aceitas no seu repositório. Resultado esperado: tarefas com resposta conhecida para comparar.
2. Rode o Ember no esforço máximo e no mínimo, e o modelo que você usa hoje. Resultado esperado: nota, custo e tempo lado a lado.
3. Leia os logs e recibos que o Ember gravar. Resultado esperado: você confere o que ele não conferiu.
4. Mantenha revisão humana no código de verificação que ele escrever. Resultado esperado: teste falso não passa como prova.

## O que conferir antes de confiar

O teste da Stet usa um único repositório e uma execução por tarefa. É um bom sinal, não uma regra.

- Confira o esforço de cada nota antes de comparar modelos.
- Espere mais retrabalho que com modelos de ponta, como o próprio Ben avisa.
- Para código que vai sem revisão, o Ben indica o Claude Opus 5 em correções curtas e o GPT-6.2 Sol em funcionalidades.
- Números que circulam em prints de redes sociais podem vir de outros testes: confira a fonte antes de repetir.

## Glossário

- Subagente: agente auxiliar que o agente principal chama para uma parte da tarefa.
- Esforço: quanto o modelo pensa antes de responder.
- Nota Stet: chance de um código vencer outro na mesma tarefa; 50 é a média.
- Teste oculto: teste que o modelo não vê enquanto trabalha.
- Token: pedaço de texto que o modelo lê ou escreve; unidade de cobrança da API.
- AGENTS.md: arquivo de instruções que agentes de código leem no repositório.

## Para onde ir depois

- Leia o teste completo em stet.sh/blog/muse-ember-1-1-vs-haiku-luna-deepseek.
- Veja a página do modelo em dev.meta.ai/models/muse-ember.
- Compare os dois modelos em artificialanalysis.ai.

## Além do vídeo

- No esforço máximo, o Ember passou nos testes ocultos em 11 de 24 tarefas, o mesmo que o GPT-6.2 Sol.
- O Ember leu uma skill do repositório em 1 de 120 execuções e abriu subagentes em 2 de 120.
- Uma instrução no AGENTS.md reduziu as conferências perdidas de 8 em 8 para 6 em 8.
- Nos números da Meta, o Ember 1.1 tem 54,0 no Terminal-Bench 4.1-AA, contra 33,3 do Claude Haiku 5.5.
