# Mesmo modelo, 3,6 min contra 23,8 min por tarefa

_2026-12-15 · reportagem_

Esta apostila explica por que o mesmo modelo, o GLM-5.4 (Max), pode levar 3,6 minutos ou 23,8 minutos para resolver a mesma tarefa, conforme o provedor de API que o hospeda. Você vai entender o que é um provedor, como são medidos o tempo e o custo por tarefa e por que preço por token não é o mesmo que custo por tarefa. Também verá o tempo até o primeiro token, a taxa de erro e os recursos da API de cada provedor. No fim, você sabe ler a tabela da Artificial Analysis e tem um roteiro para comparar provedores com o seu próprio uso.

## O contexto

O GLM-5.4 (Max), da Z AI, é um modelo proprietário lançado em dezembro de 2026. Ele não está disponível em um único lugar: é oferecido por API em 12 provedores, entre eles Mistral, GMI, Crusoe, Baseten, Nebius, Modal, Zai, FriendliAI, Verda, Amazon Bedrock, Databricks e Multiverse Computing.

Um provedor de API é a empresa que hospeda o modelo e vende acesso a ele. Você não recebe o modelo em um arquivo: envia uma requisição ao endereço do provedor e recebe a resposta. Por isso, o mesmo modelo pode se comportar de forma diferente conforme a infraestrutura, a carga, o balanceamento e a cobrança de cada empresa.

A Artificial Analysis, empresa independente que avalia modelos de IA, mediu cada um dos 12 provedores com o mesmo conjunto de tarefas e publicou tempo, custo, latência, taxa de erro e recursos de cada um. Todos os números desta apostila vêm dessa comparação.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## O teste: o que é uma tarefa do Intelligence Index

O Intelligence Index é um conjunto de avaliações que a Artificial Analysis usa para comparar modelos. Na versão v5.0.2, ele reúne nove avaliações: AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2 (Hard Subset) e Terminal-Bench-Science 0.1. Cada uma tem um peso próprio no índice.

A medida de tempo da comparação é o tempo por tarefa do Intelligence Index: quantos minutos o modelo leva para resolver a tarefa inteira. Quanto menor, melhor. É um tempo de ponta a ponta, da requisição até a resposta final, e não o tempo de uma única frase.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## De onde vem o tempo por tarefa

![Tokens gerados divididos pela velocidade do provedor dão o tempo por tarefa.](figuras/03-de-onde-vem-o-tempo-por-tarefa.png)

_Tokens gerados divididos pela velocidade do provedor dão o tempo por tarefa._

A conta é simples. Primeiro, o modelo gera certa quantidade de tokens para resolver a tarefa. Token é um pedaço de texto que o modelo lê ou escreve. Os tokens de saída incluem também os tokens de raciocínio, ou seja, o que o modelo gera antes de responder.

Depois, esse volume é dividido pela velocidade de saída de ponta a ponta do provedor. Essa velocidade é medida em tokens por segundo, desde o envio da requisição até o recebimento do último token. Um provedor que entrega mais tokens por segundo termina a mesma tarefa mais cedo.

O modelo é o mesmo nos 12 provedores. A diferença de tempo vem de como cada um entrega a resposta, e não do modelo em si. Por isso, trocar de provedor muda o tempo sem mudar a inteligência que você usa.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Quem é mais rápido por tarefa

![Tempo por tarefa de seis provedores: a Modal leva 3,6 min e a Nebius, 23,8 min.](figuras/04-quem-e-mais-rapido-por-tarefa.png)

_Tempo por tarefa de seis provedores: a Modal leva 3,6 min e a Nebius, 23,8 min._

A Modal lidera com 3,6 minutos por tarefa. Logo atrás vêm a FriendliAI, com 8,5 minutos, e a Baseten, com 9,6. A Verda leva 11,7 minutos e a Crusoe, 13,8.

Os demais provedores ficam mais atrás: Zai com 14,1 minutos, Amazon Bedrock com 14,5, Databricks com 15,0, GMI com 17,9 e Mistral com 18,8. Multiverse Computing leva 23,4 minutos e a Nebius, 23,8, a mais lenta dos 12.

A diferença entre a primeira e a última colocação é grande. A Modal é 6,6 vezes mais rápida que a Nebius nessa conta (23,8 dividido por 3,6). Em um fluxo que encadeia várias chamadas, essa diferença se acumula.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Tempo até o primeiro token

O tempo por tarefa não mostra tudo. Em aplicações interativas, também importa quanto a pessoa espera até ver a primeira parte da resposta. Essa medida é o tempo até o primeiro token de resposta: os segundos entre o envio da requisição e a chegada do primeiro token. Quando o modelo raciocina antes de responder, esse tempo inclui o período de raciocínio.

A Modal também é a mais rápida nessa medida, com 9,50 segundos. Depois vêm Amazon Bedrock, com 17,94 s, e FriendliAI, com 23,38 s. Na sequência aparecem Baseten (23,97 s), Crusoe (34,98 s), Verda (38,54 s), Zai (39,65 s), Mistral (40,66 s), GMI (42,92 s) e Databricks (44,04 s). Multiverse Computing marca 58,31 s, e a Nebius, 75,78 s, o maior tempo da tabela.

Uma resposta que demora quase um minuto e meio para começar pesa a cada passo de um agente. Se a aplicação faz várias chamadas em sequência, essa espera se repete em cada uma.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Custo por tarefa

![Custo por tarefa de cinco provedores: de US$ 2,97 na Mistral a US$ 18,53 na Nebius.](figuras/06-custo-por-tarefa.png)

_Custo por tarefa de cinco provedores: de US$ 2,97 na Mistral a US$ 18,53 na Nebius._

O custo por tarefa é o custo médio, em dólares, para rodar uma tarefa do Intelligence Index. Ele é calculado a partir dos preços de entrada, de cache hit, de escrita em cache, de raciocínio e de resposta, dividido pelo número de tarefas e ponderado pelo peso de cada avaliação.

Mistral tem o menor custo, US$ 2,97. Depois vêm Baseten (US$ 3,73), Modal (US$ 4,99), FriendliAI e Databricks (US$ 5,00 cada), Multiverse Computing (US$ 5,01), Crusoe (US$ 5,02), GMI (US$ 5,06), Zai (US$ 5,08) e Amazon Bedrock (US$ 5,27). A Verda sobe para US$ 7,39, e a Nebius chega a US$ 18,53.

Segundo a própria página, o custo varia até 6,2 vezes entre os provedores. Quem roda muitas tarefas sente essa diferença logo no orçamento.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Preço por token não é custo por tarefa

Preço por token é o valor cobrado por milhão de tokens. Um número muito usado é o preço blended, que mistura cache hit, entrada e saída na proporção de 7 para 2 para 1. A Verda tem o menor preço blended, US$ 0,63 por 1 milhão de tokens, seguida de Mistral (US$ 0,82) e Multiverse Computing (US$ 0,83). A GMI cobra US$ 0,90. A página indica que o preço blended varia até 1,4 vez entre os provedores.

No preço de entrada, a Verda também lidera, com US$ 0,98 por 1 milhão de tokens, seguida de Multiverse Computing (US$ 1,30) e Mistral (US$ 1,40). No preço de saída, a ordem se repete: Verda com US$ 3,08, Multiverse Computing com US$ 4,00 e Mistral com US$ 4,40.

Mesmo assim, a Verda custa US$ 7,39 por tarefa e leva 11,7 minutos. Preço por token e custo por tarefa medem coisas diferentes. O primeiro mostra a tarifa; o segundo mostra quanto custa resolver a tarefa, com a quantidade de tokens que ela consome e a velocidade em que o provedor entrega.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Confiabilidade: a taxa de erro

Além de velocidade e custo, a taxa de erro mostra quantas requisições falham. Na definição da Artificial Analysis, falha é a requisição que termina com erro, com limite de uso (rate limit) ou com estouro de tempo (timeout).

A Crusoe tem a maior taxa de erro entre os 12 provedores, 14,5%. As demais ficam abaixo desse valor.

Erro afeta a aplicação de um jeito diferente da lentidão. Uma requisição que falha não volta com resposta, e o sistema precisa tratar essa falha. Quem roda agentes deve contar com esse risco desde o projeto.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Recursos da API: contexto, ferramentas e JSON

Além do desempenho, cada provedor oferece recursos de API. Os 12 têm janela de contexto de 1 milhão de tokens. Janela de contexto é o volume de texto que o modelo consegue considerar em uma única chamada.

Os 12 provedores suportam function calling, o uso de ferramentas: o modelo pede que o seu sistema execute uma função e usa o resultado na resposta. O JSON mode, que faz o modelo responder em JSON, é suportado por 11 dos 12. A Amazon Bedrock fica de fora dessa lista.

Se a sua aplicação lê a resposta com um programa, o JSON mode pode pesar tanto quanto o preço. Confira esses recursos antes de trocar de provedor.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Onde o modelo está no ranking

Antes de escolher o provedor, vale saber a posição do modelo. Na página inicial da Artificial Analysis, o GLM-5.4 (Max) fica sempre entre a 14ª e a 15ª posição nas colunas de capacidade, entre os modelos listados na tabela de índices por capacidade. No mesmo quadro, o Claude Fable 5.2 (Max) aparece em primeiro ou segundo lugar nas mesmas colunas.

Essa posição não diz nada sobre a sua tarefa específica, mas mostra que, na comparação de capacidade, o modelo não está no topo. Por isso, a escolha do provedor serve para quem já decidiu usar este modelo. Quem ainda está escolhendo entre modelos deve comparar capacidade antes de comparar provedores.

Fonte: <https://artificialanalysis.ai/>

## Como a Artificial Analysis mede e por que os números mudam

Os números são médias. A velocidade e a latência são médias das execuções de cada endpoint nos últimos 5 dias, e o benchmark roda a cada 6 horas. A taxa de erro junta essas execuções antes de dividir. Falhas do lado da própria Artificial Analysis ficam de fora da conta dos provedores.

O desempenho de cada provedor pode mudar ao longo do tempo por causa de infraestrutura, balanceamento de carga e atualizações. Por isso, a tabela mostra uma fotografia do período medido, e não uma garantia para o futuro.

Vale notar também o cache. Os preços de cache hit mostrados não incluem a escrita e o armazenamento em cache, que são cobrados à parte e variam por provedor.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Como funciona na prática

Imagine que você mantém um agente que resolve uma tarefa por vez e precisa responder rápido ao usuário. Na Modal, a tarefa termina em 3,6 minutos e o primeiro token chega em 9,50 segundos, mas o custo é de US$ 4,99.

Se o tempo pesa mais para você, a Modal tem o argumento. Se o custo pesa mais e a espera é tolerável, a Mistral tem o argumento. A decisão depende do que a sua aplicação mais precisa.

Agora imagine que o caso seja o da Verda. Ela tem o menor preço por token, mas custa US$ 7,39 por tarefa e leva 11,7 minutos. Antes de decidir pelo preço do token, faça a conta da tarefa inteira.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Quem ganha e quem perde

- Modal: ganha no tempo por tarefa (3,6 min) e no tempo até o primeiro token (9,50 s). Seu custo é de US$ 4,99, acima do de Mistral e do de Baseten.
- Mistral: ganha no custo por tarefa (US$ 2,97), mas leva 18,8 minutos e é mais lenta que outros nove provedores da tabela.
- Baseten: fica no meio, com US$ 3,73 por tarefa, o segundo menor custo, e 9,6 minutos, o terceiro menor tempo. Para quem quer gastar pouco sem esperar muito, é a candidata natural. Vale testar com a sua carga antes de decidir.
- Verda: tem o menor preço blended, de entrada e de saída, mas seu custo por tarefa é de US$ 7,39 e seu tempo por tarefa é de 11,7 minutos.
- Nebius: é a pior nos dois lados. Leva 23,8 minutos por tarefa, custa US$ 18,53 e demora 75,78 segundos até o primeiro token.
- Crusoe: tem a maior taxa de erro da tabela, 14,5%, além de 13,8 minutos por tarefa.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## O que ainda não se sabe

- Os números são médias de 5 dias, com teste a cada 6 horas. Um provedor pode estar mais rápido ou mais lento no dia em que você lê.
- A Artificial Analysis diz que o desempenho pode mudar com infraestrutura, balanceamento de carga e atualizações. Confira a página de novo antes de decidir.
- O preço blended usa a proporção 7:2:1 entre cache hit, entrada e saída. Se o seu uso tem outra proporção entre esses tokens, a conta muda.
- Os preços de cache hit não incluem a escrita e o armazenamento em cache, cobrados à parte e variáveis por provedor.
- Os tempos e custos são de um conjunto padrão de tarefas do Intelligence Index. A sua tarefa pode ter outro perfil de tokens e de tempo.
- Falhas do lado da própria Artificial Analysis ficam de fora da taxa de erro dos provedores.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## O que você pode fazer

1. Defina o que pesa mais na sua aplicação: tempo, custo ou estabilidade. Resultado esperado: uma prioridade clara para comparar os provedores.
2. Escolha uma tarefa real do seu uso, e não um exemplo genérico. Resultado esperado: um caso que representa o trabalho de verdade da sua aplicação.
3. Rode essa tarefa em dois provedores da tabela. Resultado esperado: o tempo de cada execução e o custo por tarefa medidos por você.
4. Compare os números com os seus critérios, e não só com a tabela da Artificial Analysis. Resultado esperado: uma decisão baseada no seu caso.
5. Confira a taxa de erro e os recursos de que você precisa, como function calling e JSON mode, antes de trocar de provedor. Resultado esperado: uma lista de requisitos atendidos pelo provedor escolhido.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Glossário

- Provedor de API: empresa que hospeda um modelo de IA e vende acesso a ele por meio de requisições.
- Intelligence Index: conjunto de avaliações, cada uma com peso próprio, que a Artificial Analysis usa para comparar modelos.
- Tempo por tarefa: minutos que o modelo leva para resolver uma tarefa do Intelligence Index, da requisição até a resposta final. Quanto menor, melhor.
- Token: pedaço de texto que o modelo lê ou escreve. Preços e velocidades são medidos em tokens.
- Tempo até o primeiro token: segundos até chegar o primeiro token da resposta. Inclui o tempo de raciocínio, quando o modelo raciocina antes de responder.
- Custo por tarefa: custo médio, em dólares, para rodar uma tarefa do Intelligence Index.
- Preço blended: preço médio que mistura cache hit, entrada e saída em uma proporção fixa.
- Cache hit: tokens de entrada já processados antes e servidos pelo cache do provedor, com preço menor.
- Taxa de erro: parcela das requisições que falham com erro, limite de uso ou estouro de tempo.
- Function calling: recurso em que o modelo pede que o seu sistema execute uma ferramenta ou função.
- JSON mode: recurso que faz o modelo responder em formato JSON, facilitando a leitura por programas.
- Janela de contexto: volume de texto que o modelo consegue considerar em uma única chamada.
- Endpoint: endereço do provedor que recebe as requisições de um modelo.

## Para onde ir depois

- Abra a página de provedores do GLM-5.4 (Max) na Artificial Analysis e confira os números atuais: https://artificialanalysis.ai/models/glm-5-4/providers
- Veja a posição do modelo nas colunas de capacidade na página inicial: https://artificialanalysis.ai/
- Próximo passo: rode uma tarefa real sua em dois provedores e registre tempo, custo e erros, para decidir com base no seu caso.

Fonte: <https://artificialanalysis.ai/models/glm-5-4/providers>

## Além do vídeo

- Taxa de cache hit por provedor, medida em sessões agênticas com vários turnos (mediana das últimas quatro semanas, atualizada em 26 de novembro de 2026).
- Preços de entrada e de saída dos demais provedores, além dos três primeiros de cada lista.
- Função de cada provedor na tabela de latência e custo de todos os 12, em formato de tabela completa.
