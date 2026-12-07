# Uma chamada de API para imagem, voz e lip sync na ElevenLabs

_2026-12-07 · noticia_

A ElevenLabs anunciou que a API de imagem e vídeo roda pipelines completos de criação numa chamada só, encadeando imagem, vídeo, voz, música, efeitos sonoros e lip sync. Esses pipelines são montados no Flows, com um canvas visual. Depois de ler esta apostila, você vai entender como o fluxo é montado, como ele roda pela API e pelo MCP e quais requisitos conferir antes de depender dele. Você também vai saber por onde começar a testar.

## O fato

A ElevenLabs anunciou uma API de imagem e vídeo que executa pipelines criativos completos com uma única chamada. Um pipeline encadeia imagem, vídeo, voz, música, efeitos sonoros e lip sync, e devolve um ativo final pronto. Os pipelines são construídos no ElevenCreative Flows, a ferramenta de fluxos da empresa.

A proposta é que o desenvolvedor desenhe o pipeline visualmente e depois o dispare pelo próprio app, com entradas novas a cada execução. Por exemplo, uma imagem de produto nova e um roteiro novo geram um vídeo novo sem mudar a estrutura do fluxo.

## Por que isso importa

Um vídeo finalizado normalmente exige mais de uma geração. Um clipe de lançamento de produto precisa de planos, narração, trilha, efeitos e a boca do apresentador sincronizada com a fala. Esse sincronismo labial é o lip sync: o movimento da boca acompanha o áudio.

Quando cada parte vem de um provedor diferente, quem desenvolve escreve e mantém várias integrações. Cada integração é um ponto que pode falhar. A proposta da ElevenLabs é reduzir essa costura: um fluxo define a ordem das etapas, e a API executa essa ordem de uma vez. Para quem constrói produto com IA, a questão central é quantas integrações deixam de existir.

## Um fluxo que encadeia as etapas

![Fluxo que une imagem, narração, música e lip sync, em etapas ligadas no canvas.](figuras/03-um-fluxo-que-encadeia-as-etapas.png)

_Fluxo que une imagem, narração, música e lip sync, em etapas ligadas no canvas._

Os pipelines são montados no canvas do Flows, onde cada etapa é um nó, ou seja, um bloco. Você liga um nó ao outro com a mão. Se preferir, descreve o que quer e o Flows Agent monta o pipeline para você.

Um exemplo de fluxo completo: transformar uma imagem de produto em um clipe de vídeo, escrever uma narração com Text to Speech, adicionar música e fazer um apresentador ter a boca sincronizada com a fala. Esse fluxo fica pronto no canvas e depois é chamado pela API. Assim, a equipe de marketing monta o modelo uma vez, e a engenharia o executa para cada produto novo.

## A voz no mesmo fluxo

![Voice Design cria uma voz a partir de texto ou imagem, e ela narra todos os roteiros.](figuras/04-a-voz-no-mesmo-fluxo.png)

_Voice Design cria uma voz a partir de texto ou imagem, e ela narra todos os roteiros._

As vozes da ElevenLabs, a música e os efeitos sonoros ficam no mesmo pipeline dos elementos visuais. Não é preciso conectar outro provedor de áudio para isso.

O nó Voice Design cria uma voz nova a partir de um texto descritivo ou de uma imagem de personagem. Essa voz narra todos os roteiros do fluxo. Por isso, o personagem soa igual em cada execução, o que pesa na consistência de uma série de vídeos.

## Edição no mesmo canvas

O editor de vídeo do Studio agora roda dentro do Flows, como o nó Studio. Você conecta nós de vídeo, imagem, áudio e texto a ele. Esses conteúdos caem numa linha do tempo com várias trilhas, em que cada faixa de som ou de imagem fica alinhada às outras.

O Flows Agent também pode montar essa linha do tempo a partir de uma descrição do vídeo que você quer. Além disso, qualquer saída pode voltar ao canvas para edição, para outra tentativa ou para ganhar novas etapas no pipeline.

## Modelos novos e ajustes de saída

Novos modelos de imagem e vídeo chegam ao Flows logo após o lançamento. Entre os citados estão Seedance 2.5 4K, Kling 4, GPT Image 2.6 e FLUX 3 Max.

Também há controles de upscaling Topaz, para ajustar resolução e detalhe antes da exportação. As Preferences definem uma vez o modelo padrão, a proporção e a resolução. Esses padrões são sincronizados entre colaboradores e com o Flows Agent, o que evita configurar cada execução de novo.

## API para o seu app e MCP para assistentes

Depois que o fluxo funciona no canvas, ele está pronto para rodar pela API. O seu app dispara a execução com uma imagem e um roteiro novos, e a chamada devolve o ativo final. Os webhooks avisam o app quando cada resultado fica pronto, sem que ele precise ficar consultando.

O MCP é um protocolo que conecta assistentes de IA a ferramentas. Pelo MCP da ElevenLabs, os mesmos modelos de imagem e vídeo funcionam a partir do Claude, do ChatGPT ou do Cursor, com todos os nós disponíveis no Flows. A autorização é feita com uma instalação OAuth, e não é preciso gerenciar chaves de API.

## Os números

O número que decide quem pode usar a API é o plano. A API de imagem e vídeo está disponível nos planos Pro e acima. Quem está em um plano menor fica de fora, então confira o plano antes de planejar a integração.

Os números de resolução dos modelos também pedem leitura cuidadosa. Seedance 2.5 4K indica saída em resolução 4K para esse modelo específico. Ela não se aplica automaticamente aos outros modelos citados.

- Pro e acima: requisito de plano para usar a API de imagem e vídeo. Não cobre planos menores.
- 4K em Seedance 2.5 4K: resolução de saída desse modelo. Não vale como garantia para os outros modelos da lista.

## O que muda para você

![Antes, uma ferramenta por etapa. Depois, um fluxo único que roda a cada produto.](figuras/09-o-que-muda-para-voce.png)

_Antes, uma ferramenta por etapa. Depois, um fluxo único que roda a cada produto._

Exemplo: imagine uma equipe que lança um produto novo a cada semana. Hoje, cada clipe pede uma ferramenta para as imagens, outra para a narração, outra para a trilha e outra para a sincronização labial. No novo modelo, a equipe monta um fluxo com essas etapas uma vez. A cada produto, troca a imagem e o roteiro, e a execução devolve o vídeo final.

Para quem desenvolve, o ganho está em tratar o vídeo como um fluxo que roda sozinho, e não como ferramentas coladas no código. Se você mantém integrações com vários provedores, comece por um fluxo pequeno, só com imagem e voz. Assim você vê quantas integrações consegue tirar do caminho antes de montar o pipeline completo.

## O que fazer hoje

1. Monte o pipeline no canvas do Flows, ligando um nó ao outro. Resultado esperado: as etapas aparecem conectadas na tela de montagem, na ordem em que devem rodar.
2. Se preferir, descreva o que você quer para o Flows Agent. Resultado esperado: ele monta o pipeline a partir da sua descrição, e você pode ajustar os nós no canvas.
3. Rode o fluxo no canvas antes de qualquer integração. Resultado esperado: a execução termina e gera a saída final, como o vídeo montado.
4. Siga o guia da API de imagem e vídeo para rodar o primeiro fluxo pelo seu app. Resultado esperado: a chamada com uma imagem e um roteiro novos devolve o ativo finalizado.
5. Configure os webhooks para receber o aviso de cada resultado pronto. Resultado esperado: o seu app recebe a notificação quando a execução termina, sem consultar o status manualmente.

## O que conferir

- Plano: a API de imagem e vídeo está disponível em Pro e acima. Confira o seu plano antes de contar com a integração.
- Ordem de trabalho: o fluxo precisa funcionar no canvas antes de virar chamada na API. Se a execução falha no canvas, a chamada pela API também vai falhar.
- Modelos: os modelos novos chegam ao Flows logo após o lançamento, mas não aparecem todos no mesmo dia. Confira na lista do Flows os modelos que você pretende usar.
- Recorte do MCP: ele dá acesso aos mesmos modelos e nós do Flows a partir de Claude, ChatGPT ou Cursor. Isso não significa que os mesmos fluxos sejam executados automaticamente pelo seu app. A integração pela API é outro caminho.
- Revisão antes de publicar: um pipeline com várias etapas pode gerar um resultado inesperado em alguma delas. Assista ao vídeo final antes de publicá-lo, principalmente a sincronia labial e a voz.

## Glossário

- Pipeline: sequência de etapas de criação que roda como um conjunto, do início ao fim.
- Flows: ferramenta de fluxos da ElevenLabs, onde o pipeline é montado num canvas visual.
- Canvas: tela de montagem visual em que os blocos são ligados uns aos outros.
- Nó (node): bloco que representa uma etapa dentro do canvas.
- Lip sync: sincronia labial, em que o movimento da boca acompanha a fala.
- Voice Design: nó que cria uma voz nova a partir de um texto descritivo ou de uma imagem de personagem.
- Text to Speech: conversão de texto escrito em fala.
- Studio: editor de vídeo que roda dentro do Flows, com linha do tempo de várias trilhas.
- Timeline multitrack: linha do tempo com várias trilhas, em que sons e imagens ficam alinhados.
- Upscaling: aumento de resolução e de detalhe de uma imagem ou vídeo.
- Webhook: aviso automático enviado ao seu app quando um resultado fica pronto.
- MCP: protocolo que conecta assistentes de IA a ferramentas externas.
- OAuth: forma de autorizar um app a acessar uma conta sem usar chave de API.

## Para onde ir depois

- Siga o guia da API de imagem e vídeo para rodar o seu primeiro fluxo pelo app.
- Consulte a Docs quickstart, a página de Templates e a API reference para os detalhes de cada chamada.
- Monte um fluxo pequeno, só com imagem e voz, e depois acrescente vídeo, música e lip sync.
- Se a sua equipe usa Claude, ChatGPT ou Cursor, teste o MCP com os mesmos modelos antes de decidir a integração.

## Além do vídeo

- Página de Templates, citada junto à documentação, com fluxos prontos para começar.
- Contato com vendas, indicado na página para quem precisa de condições específicas de uso.
