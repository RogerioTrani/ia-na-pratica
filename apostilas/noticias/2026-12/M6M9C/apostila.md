# Entrada a US$ 0,10 por milhão num modelo de raciocínio de 512 mil

_2026-12-09 · noticia_

Este material explica o Solar Mini 4.5, modelo de raciocínio da Upstage lançado em 9 de dezembro de 2026, com base nas medições da Artificial Analysis. Você vai entender o que é um modelo de raciocínio e por que o preço por token engana na hora de calcular a fatura. Vai ver o que o modelo faz bem, como em automação de fluxos, e onde ele exige cuidado, como na taxa de alucinação e no volume de tokens de saída. No fim, terá um passo a passo para comparar o custo por tarefa do Solar Mini 4.5 com o do modelo que você usa hoje, antes do fim do desconto de 90%.

## O fato

A Upstage lançou o Solar Mini 4.5 em 9 de dezembro de 2026. É um modelo proprietário, ou seja, não é de código aberto, e trabalha só com texto, tanto na entrada quanto na saída. Ele tem janela de contexto de 512 mil tokens e é um modelo de raciocínio, que pensa em etapas antes de responder.

Segundo a Artificial Analysis, empresa independente que mede modelos de IA, o Solar Mini 4.5 marcou 24 pontos no Artificial Analysis Intelligence Index, índice que reúne nove avaliações. Com isso, ele ficou à frente do Solar Pro 4, da própria Upstage, que tem 14 pontos, e a um ponto do Qwen4 35B A3B (xhigh), que tem 25. A mesma fonte afirma que é o modelo mais bem colocado entre os laboratórios coreanos nesse índice.

A API é vendida a US$ 0,10 por milhão de tokens de entrada e US$ 0,40 por milhão de tokens de saída, e o modelo está disponível pelo Upstage Console e pelo OpenRouter. Segundo a Upstage, há 90% de desconto até 15 de dezembro.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Por que isso importa

![O prompt entra, o modelo de raciocínio gera tokens extras e só depois vem a resposta.](figuras/02-por-que-isso-importa.png)

_O prompt entra, o modelo de raciocínio gera tokens extras e só depois vem a resposta._

Um modelo de linguagem não lê nem escreve palavras inteiras. Ele trabalha com tokens, pedaços de texto que podem ser uma palavra, parte de uma palavra ou um sinal de pontuação. Toda vez que você envia uma instrução, o modelo consome tokens de entrada. Quando responde, gera tokens de saída. A conta da API é feita em cima dessas contagens, multiplicadas pelo preço de cada tipo.

Um modelo de raciocínio gera tokens extras antes da resposta final, para organizar o problema por etapas. Esses tokens de raciocínio são cobrados como saída, mesmo que você nunca os veja. Por isso, um modelo pode ter preço por token baixo e ainda assim custar caro se precisar de muitos tokens para terminar uma tarefa.

Por isso, o número que pesa na fatura é o custo por tarefa, que mostra quanto o modelo gasta para completar um teste inteiro. Exemplo: imagine dois modelos, um mais barato por token e outro mais caro, mas que gasta muito menos tokens para resolver o mesmo problema. O mais barato por token pode sair mais caro no fim do mês. Compare sempre a tarefa completa.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Contexto de 512 mil tokens

A janela de contexto é a quantidade de texto que o modelo consegue considerar de uma vez: suas instruções, o histórico da conversa e os documentos que você colou. O Solar Mini 4.5 tem janela de 512 mil tokens, segundo a Artificial Analysis.

Na prática, isso quer dizer que você pode enviar muito material numa única chamada, em vez de dividir o trabalho em vários pedaços. Exemplo: você cola de uma vez um conjunto grande de documentos de um projeto e pede uma lista de contradições entre eles. Com janela menor, você precisaria fazer a análise em partes e juntar os resultados depois.

Cabe mais texto não significa que todo o texto será tratado com a mesma atenção. Antes de confiar numa análise longa, confira trechos específicos da resposta contra o documento original.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Automação: 64% contra 14%

![No AutomationBench-AA, o Solar Mini 4.5 acertou 64% e o Solar Pro 4 acertou 14%.](figuras/04-automacao-64-contra-14.png)

_No AutomationBench-AA, o Solar Mini 4.5 acertou 64% e o Solar Pro 4 acertou 14%._

O AutomationBench-AA mede agentes de IA em fluxos de trabalho de software como SaaS, ou seja, sequências de ações em sistemas online, em vez de perguntas e respostas isoladas. É um teste de execução, e não de conhecimento.

Nesse teste, o Solar Mini 4.5 acertou 64%. O Solar Pro 4 acertou 14% e o Qwen4 35B A3B (xhigh) acertou 58%. A diferença de 50 pontos percentuais sobre o Solar Pro 4 é o maior salto do lançamento, e é o ponto em que o modelo barato passa a ser candidato a tarefas de fluxo de trabalho.

Esse resultado vale para o tipo de tarefa que o teste mede. Se o seu fluxo for diferente, como escrever código longo ou analisar um documento jurídico, o resultado pode não se repetir. Teste com o seu caso.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Alucinação: quase igual ao Solar Pro 4

Alucinação é quando o modelo produz uma resposta errada ou inventada com a mesma confiança de uma resposta certa, em vez de admitir que não sabe. Medir isso é importante porque o erro aparece no texto como se fosse verdade.

No AA-Omniscience v1.1, teste de conhecimento factual, o Solar Mini 4.5 teve taxa de alucinação de 20%, contra 21% do Solar Pro 4. A acurácia foi de 21%, contra 18% do Solar Pro 4, e a abstenção, quando o modelo prefere não responder, ficou em 61%, contra 62%. Ou seja, o modelo respondeu a pouco mais de um terço das perguntas e errou pouco nas respostas que deu, mas a melhora sobre o modelo anterior é pequena.

Para perguntas factuais, confira a saída antes de usar. O ganho em automação não significa mais segurança em conhecimento.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Preço, cache e prazo do desconto

![O lançamento foi em 9 de dezembro de 2026 e o desconto de 90% vale até 15 de dezembro.](figuras/06-preco-cache-e-prazo-do-desconto.png)

_O lançamento foi em 9 de dezembro de 2026 e o desconto de 90% vale até 15 de dezembro._

O preço por token do Solar Mini 4.5 é de US$ 0,10 por milhão de tokens de entrada e US$ 0,40 por milhão de tokens de saída. O cache, que reaproveita contexto já processado, custa US$ 0,01 por milhão de tokens. Esse preço é cobrado separadamente, e a saída custa quatro vezes mais que a entrada.

Segundo a Artificial Analysis, o preço de entrada está abaixo da mediana de modelos parecidos, de US$ 0,21 por milhão, e o de saída também, frente à mediana de US$ 0,78 por milhão.

O desconto de 90% anunciado pela Upstage vale até 15 de dezembro. Depois disso, a conta muda, e a comparação precisa ser refeita com o preço cheio.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Os números

- Intelligence Index, 24 pontos: pontuação das nove avaliações combinadas. Está acima da média dos modelos na faixa de US$ 0,15 a US$ 1 por milhão de tokens, cuja mediana é 23. Não mede um teste específico, e sim o conjunto.
- Custo médio por tarefa do índice, US$ 1,02: quanto custa, em média, completar o conjunto de avaliações. Só compare esse número com o de outros modelos medidos pela mesma metodologia.
- Tokens de saída por tarefa, 195 mil: inclui o raciocínio. É menos que os 311 mil do Solar Pro 4, cerca de 38% a menos, e perto dos 205 mil do Qwen4 35B A3B (xhigh). Mesmo assim, a mediana de modelos comparáveis é de 81,4 mil, então o modelo é considerado muito verboso.
- Tokens de entrada por tarefa, 31,8 milhões: a entrada é grande, mas é barata. A saída equivale a menos de 1% desse volume, e mesmo assim responde por boa parte do custo quando o modelo raciocina.
- Tempo por tarefa do índice, 12,0 minutos: contra mediana de 6,0 minutos de modelos comparáveis. Quanto menor, melhor, e aqui o modelo é mais lento que a média.
- Velocidade de saída, 271 tokens por segundo, e tempo até a primeira resposta, 16,24 segundos: o tempo inicial inclui o raciocínio do modelo antes de começar a responder.
- Taxa de alucinação, 20%, contra 21% do Solar Pro 4: é a parcela de erros inventados no teste AA-Omniscience. Ela quase não mudou entre as duas versões.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## O que muda para você

Se você usa um modelo para tarefas de várias etapas em sistemas, como preencher formulários, mover dados entre ferramentas ou seguir um roteiro de ações, o Solar Mini 4.5 merece um teste. Os números de automação são o principal argumento do lançamento.

Exemplo: você tem um fluxo que hoje consome muitos tokens com o seu modelo atual. Rode o mesmo fluxo no Solar Mini 4.5 e compare a fatura total. Se a tarefa levar mais tempo, isso também conta, porque o seu processo espera pela resposta.

Se você usa o modelo para responder perguntas factuais ou escrever textos que precisam estar exatos, a melhora é pequena. Nesses casos, a checagem continua obrigatória.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## O que fazer hoje

1. Escolha um fluxo real que você já roda com outro modelo, de preferência de várias etapas. Resultado esperado: você tem um caso fixo para medir, com entradas e saídas conhecidas.
2. Abra o Upstage Console ou o OpenRouter e selecione o Solar Mini 4.5. Resultado esperado: o modelo fica disponível para rodar o seu caso. Faça isso antes de 15 de dezembro, quando o desconto termina.
3. Rode o mesmo caso no seu modelo atual e no Solar Mini 4.5, com as mesmas instruções. Resultado esperado: duas saídas lado a lado para comparar.
4. Anote os tokens de entrada, de saída e de raciocínio de cada execução e calcule o custo da tarefa inteira com os preços de cada modelo. Resultado esperado: um custo por tarefa, e não por token.
5. Confira cada resposta factual contra a fonte antes de usar. Resultado esperado: uma lista dos erros encontrados, para decidir em quais tarefas o modelo pode atuar sem supervisão.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## O que conferir

- Fato: preço, janela de contexto, pontuações e tokens por tarefa, medidos ou anunciados pela Upstage e pela Artificial Analysis. Hipótese: que o resultado se repita no seu caso. Só o seu teste confirma isso.
- Alucinação: 20% no teste de conhecimento factual. Revisão humana é obrigatória em respostas factuais e em qualquer ação que altere dados.
- Volume de saída: o modelo gera muitos tokens por tarefa, o que aumenta o custo e o tempo mesmo com preço baixo.
- Tempo: 12,0 minutos por tarefa do índice, contra 6,0 de mediana. Em processos com prazo, isso pesa mais que o preço.
- Desconto: 90% vale até 15 de dezembro. Depois dessa data, o custo precisa ser recalculado.
- Medição: a Artificial Analysis compara modelos com a mesma metodologia. Os números servem como referência, não como garantia para o seu uso.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Glossário

- Token: pedaço de texto, que pode ser uma palavra, parte de uma palavra ou um sinal de pontuação. O modelo lê e escreve em tokens, e a cobrança é feita por eles.
- Modelo de raciocínio: modelo que gera etapas internas antes da resposta final, o que aumenta o número de tokens usados.
- Janela de contexto: quantidade de texto que o modelo considera de uma vez, incluindo instruções, histórico e documentos.
- Alucinação: resposta errada ou inventada apresentada como se fosse correta.
- Custo por tarefa: quanto custa, em média, completar um teste ou um fluxo inteiro, somando todos os tipos de token.
- Tokens de saída: tokens que o modelo gera na resposta, incluindo os de raciocínio. Costumam ser os mais caros.
- Cache: reaproveitamento de contexto já processado, cobrado a um preço menor que a entrada comum.
- API: interface que permite que um programa envie instruções a um modelo e receba a resposta.
- Benchmark: teste padronizado usado para comparar modelos na mesma tarefa.

## Para onde ir depois

- Abra a página do Solar Mini 4.5 na Artificial Analysis e veja os gráficos de custo, velocidade e inteligência lado a lado com outros modelos.
- Continue o teste com o fluxo que você escolheu e repita a medição com outra entrada, para ver se o custo se mantém.
- Guarde a comparação de custo por tarefa para revisar depois de 15 de dezembro, quando o desconto acaba.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Além do vídeo

- Limite de 128 mil tokens de saída por resposta, informado pela Artificial Analysis.
- A Artificial Analysis compara o Solar Mini 4.5 com modelos da mesma faixa de preço, usando relação de 3 para 1 entre tokens de entrada e de saída para calcular o preço combinado.
- Solar Mini 4.5 tem 24 pontos, enquanto a mediana de modelos da mesma faixa é 23, o que mostra que a diferença para a média é pequena.
