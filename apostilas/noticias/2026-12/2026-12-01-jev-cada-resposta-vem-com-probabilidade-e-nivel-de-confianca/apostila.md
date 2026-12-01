# Jev: cada resposta vem com probabilidade e nível de confiança

_2026-12-01 · noticia_

Esta apostila explica o Jev, o primeiro System One Model da TypeSafe AI, startup fundada por Diogo Almeida, ex-pesquisador da OpenAI. Você vai entender por que a resposta de uma IA pode vir dentro de um formato definido e acompanhada de probabilidade e nível de confiança. Vai aprender a escolher um limite de confiança para cada decisão automática, a partir do custo do erro. Ao final, você sabe comparar o número de confiança com o limite e decidir se a ação segue sozinha ou passa para uma pessoa.

## O fato

A TypeSafe AI apresentou o Jev, que é o primeiro System One Model da empresa. A TypeSafe é uma startup fundada por Diogo Almeida, ex-pesquisador da OpenAI. A proposta do Jev é entregar respostas de IA dentro de uma forma que o desenvolvedor define antes, acompanhadas de probabilidade e nível de confiança.

O anúncio oficial de lançamento, intitulado Introducing System One Models & Jev, está no blog da própria empresa. É a fonte que detalha o produto e o contexto em que ele foi apresentado.

Fonte: <https://typesafe.ai/blog/introducing-system-one-models-and-jev>

## Por que isso importa

![Antes, o LLM devolvia texto livre; com o Jev, a resposta vem como decisão estruturada.](figuras/02-por-que-isso-importa.png)

_Antes, o LLM devolvia texto livre; com o Jev, a resposta vem como decisão estruturada._

Um LLM tradicional gera texto livre, palavra por palavra. Quando um sistema precisa usar essa resposta, o código tem de interpretar o texto para extrair o que interessa. Nesse caminho, a resposta pode sair com formato errado ou conter um erro que o código não percebe. Isso vale mesmo quando o texto parece convincente.

O Jev muda o ponto de partida. Em vez de texto livre, o sistema envia o estado da aplicação e perguntas com tipo definido, e recebe decisões estruturadas, com probabilidades e um score de confiança. Para quem automatiza um processo, isso significa um dado que o programa lê direto e pode comparar com uma regra.

A ideia central é a calibração. Uma probabilidade calibrada tenta refletir a chance real de a resposta estar certa. Segundo a TypeSafe, a confiança do Jev é treinada com Reinforcement Learning for Calibrated Decisions (RLCD), o que busca tornar esse número útil para decidir.

Fonte: <https://typesafe.ai/blog/introducing-system-one-models-and-jev>

## Novidade 1: a resposta segue um formato definido

Você descreve a interface que espera receber. O Jev responde dentro dela, e o modelo não responde fora desse formato. Na prática, o desenvolvedor fixa de antemão o molde da saída.

Isso reduz a chance de a resposta fugir do que o sistema consegue ler. A diferença para o sistema é grande: a resposta chega pronta para entrar no fluxo, sem uma etapa de interpretação de texto livre.

Atenção: o formato garante a forma da resposta, não se ela está certa. Um dado pode chegar no formato correto e, mesmo assim, estar errado. Por isso a segunda novidade é necessária.

Fonte: <https://docs.typesafe.ai/introduction>

## Novidade 2: cada resposta vem com probabilidade e confiança

Além da forma, cada resposta chega com uma probabilidade e um nível de confiança. É esse número que serve de régua para a automação.

Você define um limite para cada decisão, e o limite não precisa ser igual em todo lugar. A regra é direta: quanto maior o custo de um erro, mais alto deve ser o limite. Um reembolso pede mais certeza do que o encaminhamento de um chamado. Quem define esse corte é quem opera o sistema, não o modelo.

Sem o corte, a probabilidade fica solta e não decide nada. Com o corte, a confiança vira uma condição objetiva: acima do limite, a ação segue; abaixo, ela para.

Fonte: <https://typesafe.ai/blog/introducing-system-one-models-and-jev>

## Novidade 3: perguntas tipadas e avaliação em uma passagem

![Os quatro tipos de pergunta citados pela TypeSafe: Choice, Score, Noul e Box.](figuras/05-novidade-3-perguntas-tipadas-e-avaliacao.png)

_Os quatro tipos de pergunta citados pela TypeSafe: Choice, Score, Noul e Box._

Segundo a TypeSafe, o Jev não gera texto. Ele recebe o estado da aplicação e perguntas de tipos definidos, e avalia todas as opções em uma única passagem paralela. O retorno são decisões estruturadas e tipadas, acompanhadas de probabilidades calibradas e de um score de confiança.

Os tipos de pergunta citados pela TypeSafe são Choice, Score, Noul e Box. Eles ajudam a entender que cada pergunta tem uma forma prevista, e a resposta volta nessa forma.

Fonte: <https://typesafe.ai/blog/introducing-system-one-models-and-jev>

## Os números

Os números dessa apostila são poucos e têm sentido apenas dentro da regra de decisão. Veja o que cada um significa.

- Quatro tipos de pergunta: Choice, Score, Noul e Box. Significam que cada pergunta tem uma forma prevista, e a resposta volta no tipo escolhido.
- Uma passagem paralela: todas as opções são avaliadas de uma vez, e não em sequência. Isso muda a forma como o sistema processa as opções, mas não diz nada sobre quanto tempo leva.
- Probabilidade e score de confiança: números que acompanham cada decisão. Sozinhos não dizem qual ação tomar, porque a ação depende do limite escolhido para aquela decisão.
- Dois casos de limite: o reembolso pede limite mais alto que o encaminhamento de chamado. O valor exato do limite é escolhido por quem opera o fluxo; o que muda entre os casos é a ordem entre eles.

## O que muda para você

![A confiança é comparada ao limite: acima, a ação segue; abaixo, uma pessoa decide.](figuras/07-o-que-muda-para-voce.png)

_A confiança é comparada ao limite: acima, a ação segue; abaixo, uma pessoa decide._

Se você opera uma automação com IA, a decisão deixa de depender só de como a resposta soa. Uma resposta bem escrita pode ter confiança baixa, e isso muda a ação.

Exemplo: um sistema recebe um pedido de reembolso e outro de encaminhamento de chamado. Para o reembolso, o limite de confiança é mais alto, porque errar pesa no caixa e na confiança do cliente. Para o encaminhamento, o limite pode ser mais baixo, porque o erro costuma custar só um desvio e mais tempo de fila. Se a confiança do reembolso ficar abaixo do limite, a decisão passa para uma pessoa. Se ficar acima, a ação segue.

O ganho prático é uma regra visível: o número ao lado da resposta mostra se a ação segue sozinha ou para em uma pessoa. A equipe de operação decide isso com base no número, não só no texto.

## O que fazer hoje

1. Defina a interface que você espera receber. Resultado esperado: a resposta do modelo sai nesse formato e em nenhum outro.
2. Escolha o limite de cada decisão pelo custo do erro, e não por intuição ou hábito. Resultado esperado: a decisão com erro mais caro tem limite mais alto do que a decisão com erro barato.
3. Compare a confiança de cada resposta com o limite da sua decisão. Resultado esperado: a ação segue sozinha quando a confiança alcança o limite, e para quando não alcança.
4. Defina quem recebe a decisão quando a confiança fica abaixo do limite. Resultado esperado: a equipe de operação sabe quando passar o caso para uma pessoa.

## O que conferir

- O formato garante a forma da resposta, não se ela está certa. Continue verificando o conteúdo da decisão.
- Uma resposta bem escrita pode ter confiança baixa. Não use o texto como prova de acerto.
- Sem limite definido, a probabilidade não decide nada. Defina o limite antes de liberar a automação.
- O limite é decisão de quem opera o sistema e deve refletir o custo do erro em cada processo.
- Antes de liberar a automação, observe o número de confiança de cada decisão, e não só a resposta que aparece na tela.
- Quando o erro é caro e a confiança não alcança o limite, a decisão deve passar para uma pessoa.

## Glossário

- Jev: primeiro System One Model da TypeSafe AI, startup fundada por Diogo Almeida, ex-pesquisador da OpenAI.
- System One Model: categoria de modelo da TypeSafe AI à qual pertence o Jev, que devolve decisões estruturadas em vez de texto livre.
- LLM: modelo de linguagem que gera texto livre, palavra por palavra.
- Formato da resposta: molde que o desenvolvedor define e que a resposta precisa seguir.
- Tipado: com tipo definido, de modo que cada campo da resposta tem um formato que o programa reconhece.
- Probabilidade calibrada: número que tenta refletir a chance real de a resposta estar certa.
- Score de confiança: nível de confiança que acompanha cada decisão.
- Limite de decisão: corte de confiança acima do qual a ação segue sozinha.
- Choice, Score, Noul e Box: tipos de pergunta citados pela TypeSafe AI.
- RLCD (Reinforcement Learning for Calibrated Decisions): método citado para treinar a confiança do Jev.

## Para onde ir depois

- Leia o anúncio oficial de lançamento, Introducing System One Models & Jev: https://typesafe.ai/blog/introducing-system-one-models-and-jev
- Leia a documentação oficial do Jev: https://docs.typesafe.ai/introduction
- Conheça o site oficial da TypeSafe AI: https://typesafe.ai/
- Para um guia técnico complementar, veja: https://www.langchain.com/blog/building-a-harness-with-jev
- Pratique: escolha uma decisão da sua operação e defina o formato da resposta, o limite de confiança e o que acontece quando a confiança fica abaixo dele.
