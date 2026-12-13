# Treinou o modelo? Ele já pode atender clientes

_2026-12-13 · noticia_

A Thinking Machines Lab abriu, em 9 de dezembro de 2026, o beta público do Tinker Serving, que leva um modelo treinado direto para uma API de produção, sem exportar os pesos nem montar o deploy à parte. Esta apostila explica o que é colocar um modelo em produção, por que essa etapa costuma ser trabalhosa e o que muda com o serviço. Você vai ver quais modelos estão no beta, o que significam a meta de 99,9% de disponibilidade, o preço, a política de dados e os limites de uso. No fim, há um passo a passo para testar se o serviço serve ao seu caso antes de colocar clientes nele.

## O fato

Em 9 de dezembro de 2026, a Thinking Machines Lab abriu o beta público do Tinker Serving. A proposta é fechar o ciclo entre treinar um modelo e colocá-lo para atender pessoas: o modelo treinado no Tinker passa a funcionar como API de produção dentro da própria plataforma.

Quem usa o Tinker não precisa mais exportar os pesos do modelo nem gerenciar o deploy por conta própria. O serviço não tem lista de espera e funciona com a chave de API que o usuário já possui.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Por que isso importa

Um modelo treinado é, na prática, um conjunto de pesos, que são os números que guardam o que ele aprendeu durante o treino. Para usá-lo fora do ambiente de treino, tradicionalmente era preciso exportar esses pesos, preparar os servidores e colocar o modelo no ar. Esse caminho é o deploy, e cada etapa pode falhar de um jeito diferente.

Produção é o uso real, em que clientes ou colegas mandam pedidos e recebem respostas. O meio dessa conversa é uma API, uma interface pela qual um programa envia pedidos a um serviço e recebe as respostas. Quando o treino e o atendimento ficam em lugares diferentes, cada troca de ambiente vira um ponto a mais de atrito e de erro.

A proposta do Tinker Serving é juntar as duas pontas. Com isso, o que muda para quem treina é o caminho até o atendimento, que deixa de passar por uma montagem separada.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Endpoints dedicados e capacidade reservada

Um endpoint é o endereço em que o serviço recebe os pedidos. Segundo a empresa, o Tinker Serving roda em endpoints dedicados, com capacidade já provisionada e com prioridade. Dedicado quer dizer que esse atendimento não divide os mesmos recursos com outros usos; provisionado quer dizer que a capacidade está preparada antes de o tráfego chegar.

O ponto central é o isolamento. Treinos pesados costumam gerar rajadas de tráfego, picos de uso que chegam de repente. A empresa diz que o atendimento foi separado dessas rajadas, para que um treino intenso não tire capacidade do serviço que responde aos usuários. Exemplo: imagine que a sua equipe roda um treino grande ao mesmo tempo em que o modelo atende clientes. Pela proposta, o atendimento não deveria sentir esse treino.

Também há um sistema novo de monitoramento contínuo da saúde do serviço, que acompanha o funcionamento ao vivo. Um indicador importante aqui é o time to first token, que é o tempo até a primeira palavra da resposta aparecer. A empresa diz que otimizou a produção de inferência para esse indicador. Isso tende a deixar a resposta mais rápida no início, mesmo quando o treino está pesado.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Meta de 99,9% de disponibilidade

Disponibilidade, ou uptime, é a fração do tempo em que o serviço fica no ar e responde. A empresa mira em pelo menos 99,9% de uptime durante o período do beta. Quanto mais noves, menos tempo fora do ar, e é por isso que esse número serve para avaliar se um serviço pode atender clientes.

Para acompanhar esse indicador, existe uma página de status dedicada ao Tinker Serving. Vale entender que se trata de uma meta do beta e não de uma promessa de que o serviço nunca vai cair. Se você for colocar o modelo na frente de clientes, use a página de status como termômetro antes de levar algo importante ao ar.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Compatibilidade com as APIs que você já usa

O Tinker Serving funciona com a API compatível com o padrão OpenAI e com a Messages API compatível com o padrão Anthropic. Ser compatível significa aceitar o mesmo formato de pedido e devolver respostas no mesmo formato. Por isso, um código que já conversa com essas interfaces tende a aproveitar o que existe, sem reescrita grande.

Essa compatibilidade é uma indicação, não um teste. Antes de decidir, vale rodar o seu próprio código contra o serviço e verificar se a resposta chega como você espera. Todas as APIs de inferência do serviço permitem streaming de saída, em que a resposta chega aos poucos, à medida que é gerada.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## SDK de inferência especializado

Além das duas interfaces compatíveis, a equipe lançou um SDK de inferência especializado. SDK é um kit de desenvolvimento, um conjunto de ferramentas para programar contra um serviço. Este é de baixo nível: fica mais perto do funcionamento interno da geração de respostas, o que dá mais controle e exige mais trabalho do desenvolvedor.

A API desse SDK é de streaming e foi otimizada para latência, ou seja, para o tempo de resposta. Ela devolve os tokens crus, que são os pedaços de texto que o modelo processa, com as logprobs de cada um. Logprob é o logaritmo da probabilidade que o modelo atribui a cada token. Exemplo: quem precisa saber quais palavras o modelo considerou prováveis em cada ponto da resposta tem, nesse SDK, a informação bruta para isso. Para quem não precisa desse nível de controle, as interfaces compatíveis costumam bastar.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Os modelos do beta

No beta, sete modelos de quatro famílias já estão disponíveis para o Tinker Serving. A lista deve crescer, porque a empresa diz que outros modelos serão adicionados no futuro. Um modelo entrou no catálogo um dia antes do anúncio, o que mostra que as inclusões acontecem com frequência.

Se o modelo que você usa ainda não está na lista, a melhor decisão é acompanhar as novidades e não planejar a migração com base em um modelo que ainda não está disponível.

- Inkling 2 Small: modelo da família Inkling, disponível no beta.
- Inkling 2 Mini: modelo da família Inkling, disponível no beta.
- GLM-5.3: modelo da família GLM, disponível no beta.
- GLM-5.3-Flash: modelo da família GLM, disponível no beta.
- DeepSeek-V4.1-Flash-1017: modelo da família DeepSeek, disponível no beta.
- Qwen3.8-27B: modelo da família Qwen, disponível no beta.
- Qwen4-35B-A3B: modelo da família Qwen, adicionado ao catálogo do Tinker um dia antes do anúncio.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Preço e política de dados

No beta, o serving tem o mesmo preço da amostragem comum do Tinker, que é a geração de respostas do modelo na plataforma. Não há, portanto, uma tarifa separada para colocar o modelo no ar nesse período.

A empresa afirma que não treina com os prompts nem com as saídas dos modelos. Essa é uma declaração da própria empresa, e é o ponto de partida para avaliar o uso com dados sensíveis. Para clientes que trazem dados desse tipo, a decisão deve passar por uma revisão humana da sua equipe, que confere os termos e a própria declaração antes de colocar o fluxo em produção.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Acesso e limites de uso

O acesso é aberto: não há lista de espera, e a chave de API que você já tem funciona com o Tinker Serving. Em contrapartida, o beta tem um conjunto de recursos mais enxuto e limites padrão de concorrência. Concorrência é a quantidade de pedidos atendidos ao mesmo tempo, e esses limites existem para proteger a estabilidade do serviço.

Se o seu volume for maior, peça limites mais altos diretamente à equipe, que recebe esses pedidos. Exemplo: uma equipe que espera um pico de clientes no lançament de um produto deve fazer esse pedido antes do pico, e não durante a primeira onda de tráfego.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Os números

Os números do anúncio são poucos, e cada um tem um sentido específico. Leia cada um com o que ele mede, para não tirar conclusões que ele não sustenta.

- 9 de dezembro de 2026: data de abertura do beta público do Tinker Serving.
- 7 modelos de 4 famílias: quantidade disponível no beta. Mede o catálogo naquele momento, não a qualidade de cada modelo.
- 99,9%: meta mínima de disponibilidade durante o beta. Mede o tempo no ar, não a velocidade das respostas.
- Mesmo preço da amostragem comum: no beta, o serving não tem tarifa separada. Não diz quanto custa cada resposta, só que a base de preço é a mesma.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## O que muda para você

![Antes, era preciso exportar pesos e montar servidores; agora o Tinker serve o modelo por A](figuras/11-o-que-muda-para-voce.png)

_Antes, era preciso exportar pesos e montar servidores; agora o Tinker serve o modelo por A_

Para quem treina modelos próprios, a mudança está em tirar do caminho a etapa de exportar pesos e montar a infraestrutura. O treino e o atendimento passam a acontecer no mesmo lugar, com a mesma chave de API.

Exemplo: uma equipe treinou um modelo para responder dúvidas de clientes. Antes, precisava exportar os pesos, configurar os servidores e torcer para tudo subir certo. Agora, o próprio Tinker serve o modelo por uma API. A equipe testa com o volume que espera, acompanha a página de status e só então coloca os clientes no fluxo.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## O que fazer hoje

![Quatro passos para começar hoje: checar o modelo, usar a chave, testar o código e o volume](figuras/12-o-que-fazer-hoje.png)

_Quatro passos para começar hoje: checar o modelo, usar a chave, testar o código e o volume_

1. Confira se o modelo que você usa está na lista do beta. Resultado esperado: você sabe se pode seguir com ele agora ou se precisa de outro modelo.
2. Use a chave de API que já tem, sem lista de espera. Resultado esperado: a chave permite acessar o Tinker Serving.
3. Teste o seu código com a API compatível com o padrão OpenAI ou com a Messages API compatível com o padrão Anthropic. Resultado esperado: você vê se o código aproveita a interface atual ou se precisa de ajuste.
4. Teste com o volume de uso que você espera. Resultado esperado: você descobre se os limites padrão de concorrência atendem ao seu caso.
5. Se o volume for maior, peça limites mais altos à equipe. Resultado esperado: o pedido chega direto à equipe, que recebe esses pedidos.
6. Acompanhe a página de status dedicada antes de levar o modelo a clientes. Resultado esperado: você vê o estado do serviço durante o beta.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## O que conferir

O Tinker Serving está em beta. O conjunto de recursos é mais enxuto e os limites padrão de concorrência protegem a estabilidade, então o que funciona hoje pode ter restrições que não aparecem em um teste pequeno.

Os 99,9% de disponibilidade são uma meta da empresa para o beta, não uma garantia. A lista de modelos também é aberta a novidades, e o que está disponível hoje pode mudar.

Compatibilidade declarada não dispensa teste. O código precisa ser rodado contra o serviço com o seu caso real. A política de dados é a declaração da empresa, e decisões com dados sensíveis passam por revisão humana da sua equipe.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Glossário

- API: interface pela qual um programa envia pedidos a um serviço e recebe respostas.
- Amostragem (sampling): geração de respostas do modelo dentro do Tinker, base do preço do serving no beta.
- Concorrência: quantidade de pedidos atendidos ao mesmo tempo.
- Deploy: colocar o modelo no ar para receber pedidos reais.
- Endpoint: endereço em que o serviço recebe os pedidos.
- Inferência: uso do modelo já treinado para gerar respostas.
- Logprob: logaritmo da probabilidade que o modelo atribui a cada token.
- Pesos: números que guardam o que o modelo aprendeu no treino.
- Produção: uso real, com clientes e colegas mandando pedidos.
- Streaming: envio da resposta aos poucos, à medida que é gerada.
- Time to first token: tempo até a primeira palavra da resposta aparecer.
- Token: pedaço de texto, como uma palavra ou parte dela, processado pelo modelo.
- Tinker: plataforma da Thinking Machines Lab para adaptar modelos e ser dono deles.
- Uptime: fração do tempo em que o serviço fica disponível.

## Para onde ir depois

Depois do teste com o seu volume, o próximo passo é levar o fluxo para clientes aos poucos, observando o comportamento do serviço em cada etapa. Enquanto o beta estiver aberto, mantenha a página de status por perto e acompanhe a entrada de novos modelos, que a empresa diz que vão chegar.

Pratique com um modelo da lista, usando a chave de API que você já tem, e compare o resultado com o que já roda hoje. Os detalhes do anúncio estão no endereço oficial da Thinking Machines Lab.

Fonte: <https://thinkingmachines.ai/news/tinker-serving/>

## Além do vídeo

- Documentação de primeiros passos com o Tinker Serving, indicada no anúncio oficial da Thinking Machines Lab.
- Missão declarada pela Thinking Machines Lab: permitir que todos adaptem e sejam donos dos próprios modelos, e os sirvam a colegas e clientes em velocidade de produção.
