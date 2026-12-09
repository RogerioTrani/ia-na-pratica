# Nano Banana 3: troca o título do pôster sem refazer a arte

_2026-12-09 · noticia_

Esta apostila explica o Nano Banana 3, o modelo de imagem do Google DeepMind anunciado em dezembro de 2026, que edita um objeto da imagem sem mexer no resto da cena. Você vai entender o que é isolar um objeto, dividir uma imagem em camadas e ajustar cor e fonte por comando. Também vai ver quando o formato SVG faz diferença e quais limites conferir antes de confiar no resultado. No fim, saberá testar a edição de um pôster, trocando o título sem refazer a arte.

## O fato

Em 8 de dezembro de 2026, o Google DeepMind apresentou o Nano Banana 3, descrito pela própria empresa como o melhor modelo de imagem até agora em precisão e controle. A novidade central é a edição de um objeto específico: você escolhe uma peça da imagem e altera só ela, enquanto o restante da cena permanece intacto.

O anúncio também cita fundos transparentes, personagens mais consistentes ao longo da conversa e edições que se sustentam em várias rodadas. Segundo a empresa, a versão começou a ser liberada globalmente no mesmo dia e está disponível no Gemini app, no Google AI Studio e no Gemini API, além do Google Flow e de ferramentas criativas de terceiros.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Por que isso importa

![Antes, o pedido refazia a imagem inteira; depois, você aponta a peça e só ela muda.](figuras/02-por-que-isso-importa.png)

_Antes, o pedido refazia a imagem inteira; depois, você aponta a peça e só ela muda._

Uma imagem gerada por IA costuma ser tratada como um bloco só. Quando você pede uma mudança, o modelo refaz a imagem inteira, e é aí que o resto muda sem você ter pedido: o rosto de uma pessoa, a luz, o layout de um cartaz. Esse é o problema de quem precisa de ajustes pequenos e precisos.

O conceito por trás do Nano Banana 3 é a compreensão espacial. Em vez de ver só pixels, o modelo reconhece objetos e detalhes e entende onde cada um começa e termina. Com isso, a edição passa a ter alvo: você aponta a peça e ela muda, em vez de pedir a mudança e torcer para o resto ficar igual. Na prática, muda o jeito de trabalhar: em vez de começar do zero a cada ajuste, você faz uma sequência de pequenas correções.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Isolar qualquer objeto com um toque, um rabisco ou um texto

O modelo usa compreensão espacial para identificar e isolar os limites em pixel de um objeto a partir de um toque, de um rabisco ou de uma descrição em texto. Esse isolamento é o que permite trabalhar numa peça só. Segundo o anúncio, a edição de um objeto deixa o restante da cena completamente intacto.

Exemplo: numa foto de um sapo e de cogumelos, você poderia pedir a troca da textura do sapo com um clique e mover um trio de cogumelos de um ponto para outro. Os exemplos citados pelo anúncio são esses dois: a troca de material de um objeto e o deslocamento de um grupo de cogumelos dentro da imagem.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Dividir a imagem em camadas

![Uma imagem separada em camadas independentes: texto, objetos e fundo, editáveis cada uma.](figuras/04-dividir-a-imagem-em-camadas.png)

_Uma imagem separada em camadas independentes: texto, objetos e fundo, editáveis cada uma._

Uma imagem plana pode ser separada em camadas independentes: o fundo, os objetos e o texto. Cada camada pode ser trabalhada sem mexer nas outras. Para preencher o que ficaria escondido atrás de cada peça quando ela é separada, o modelo completa essas áreas, e isso é o que deixa a edição de uma camada segura para as demais.

Essa lógica é a de quem usa um editor com camadas, só que sem o trabalho manual de recortar e completar cada parte. O anúncio cita um exemplo com uma cena de paisagem: chapéu de vaqueiro, flores silvestres, figura humana, pedras, sela, primeiro plano com musgo, colinas, cadeia de montanhas e céu. Um clique expande a imagem nessas camadas e outro clique as recolhe numa imagem única.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Cor exata por código hexadecimal e fonte pelo nome

Você pode recolorir um objeto informando um código hexadecimal de cor. Esse código é uma forma de escrever uma cor com exatidão, e é usado por designers para manter o tom de uma marca. Assim, a cor do produto ou do logotipo sai como você definiu, e não como a IA interpretou.

No texto, basta citar o nome de uma fonte para mudar o estilo da escrita. O anúncio apresenta esse recurso ao lado da troca de cor de uma capa de disco, em que a fonte e a cor mudam sem refazer a arte.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Fundo transparente para adesivos, ícones e recortes

O modelo pode gerar um ativo com fundo transparente ou tirar um sujeito de uma imagem já existente. Isso serve para adesivos, ícones e logotipos que precisam ser colocados sobre outras imagens sem uma caixa de fundo aparecendo.

A transparência também aparece em depoimentos de parceiros. A Clippy, por exemplo, afirma que gerar figurinhas com transparência nativa reduz a necessidade de pós-processamento, porque as bordas saem limpas. Esse é um ganho de fluxo de trabalho, e não uma promessa de qualidade universal.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Texto editável e efeitos que reagem à cena em SVG

Na API ou no Google Flow, você pode pedir a saída em SVG, um formato vetorial. Em vez de uma imagem chapada, o resultado vem como arquivo em camadas, em que o texto continua editável. Você pode reescrever, mudar o estilo ou reposicionar o texto dentro do próprio arquivo vetorial.

O SVG também permite efeitos que acompanham a cena. Segundo o anúncio, as sombras mudam de forma dinâmica, os rótulos se adaptam a superfícies curvas e os reflexos reagem a elementos do fundo, como a água. Isso importa para embalagens e peças de produto, em que um rótulo precisa parecer parte do objeto, e não um adesivo por cima.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Consistência de personagens e edições em várias rodadas

O anúncio destaca que o modelo segue pedidos que evoluem ao longo da conversa e mantém o restante da composição igual. Assim, você refina uma cena aos poucos, sem que cada nova instrução reescreva o que já estava certo.

Também é citada a consistência de personagens e produtos, que devem continuar reconhecíveis de uma imagem para outra. Para quem produz uma série de peças, isso reduz o retrabalho de recriar a identidade visual a cada imagem.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Os números

O anúncio traz poucos números e cada um deve ser lido com seu recorte.

- 30%: redução no tempo de render em 4K, informada pela PixelCut, plataforma de imagens para vendedores, em depoimento sobre o próprio uso. Significa tempo de geração, e não qualidade; o anúncio não detalha a comparação de base.
- 4K e 8K: resoluções de upscaling disponíveis. O anúncio distingue as saídas nativas de 1K e 2K das versões ampliadas até 4K e 8K. Ampliar não é o mesmo que gerar nativamente em alta resolução.
- 1K e 2K: resoluções nativas citadas para as saídas do modelo.
- 8 de dezembro de 2026: data de publicação do anúncio. A página foi atualizada em 9 de dezembro de 2026.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## O que muda para você

Imagine que você tem um pôster pronto, com título, foto de produto e fundo. O título tem um erro de digitação. Antes, a correção podia exigir reabrir o arquivo, refazer a composição ou gerar uma nova imagem e torcer para o layout se manter.

Com o Nano Banana 3, você aponta o título, descreve a troca de palavra e o modelo muda só essa parte. O fundo e a foto do produto ficam como estavam. Se ainda faltar ajustar a cor do logotipo, você faz outro pedido só para ele, com o código hexadecimal da cor da marca. Cada pedido mexe só no objeto apontado, então você corrige uma peça depois da outra sem perder o resto da cena.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## O que fazer hoje

![Passos para testar: abrir o Gemini, enviar uma imagem, fazer uma mudança e depois outra.](figuras/11-o-que-fazer-hoje.png)

_Passos para testar: abrir o Gemini, enviar uma imagem, fazer uma mudança e depois outra._

1. Abra o Gemini app. Resultado esperado: o Nano Banana 3 está disponível para uso nele, segundo o anúncio, que o indica para todos os usuários nesse produto.
2. Envie uma imagem com um objeto que você quer alterar. Resultado esperado: o modelo deve permitir apontar esse objeto para editá-lo, conforme o recurso de isolamento descrito pelo anúncio.
3. Faça uma única mudança, como trocar uma palavra de um pôster ou a cor de um objeto com código hexadecimal. Resultado esperado: a mudança aparece só na peça escolhida, e o restante da cena continua igual.
4. Peça outra mudança em seguida, no mesmo arquivo. Resultado esperado: a segunda edição preserva a primeira, que é o que o anúncio chama de edições que se sustentam em várias rodadas.
5. Se você usa a API ou o Google Flow e precisa de texto editável, peça a saída em SVG. Resultado esperado: o arquivo vem em camadas, com o texto ainda editável.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## O que conferir

Disponibilidade e recursos variam por produto. O anúncio diz que o Nano Banana 3 chega a várias plataformas, mas que os recursos específicos mudam conforme cada uma. Antes de planejar um trabalho, confirme no produto que você vai usar se o recurso que precisa está presente.

Alguns recursos são de planos específicos. O anúncio cita o Google Flow com ferramentas adicionais para assinantes Google AI Pro e Ultra, e a API com o Gemini API paid tier. Não assuma que o plano gratuito tem tudo o que aparece no anúncio.

O número de 30% de redução no tempo de render é um depoimento de uma parceira, não um teste publicado no anúncio. Trate-o como relato do uso dela, e meça no seu próprio fluxo se o tempo for decisivo.

Por fim, o anúncio informa que alguns recursos estão disponíveis apenas para usuários maiores de 18 anos, em certos produtos. Veja a regra do produto que você usa antes de contar com ele.

- Confirme a disponibilidade do recurso no produto que você usa.
- Verifique se o seu plano inclui as ferramentas que você precisa.
- Não trate o tempo de render de um parceiro como medição geral do modelo.
- Confira o resultado final antes de publicar, principalmente textos e cores de marca.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Glossário

- Isolamento de objeto: separar uma peça da imagem para editá-la sem alterar o restante da cena.
- Camada: parte de uma imagem que pode ser editada de forma independente das outras.
- Código hexadecimal: forma de escrever uma cor com exatidão, usada para manter o tom de uma marca.
- SVG: formato vetorial, que guarda formas e textos como elementos editáveis, em vez de pixels fixos.
- Fundo transparente: área sem cor ou imagem, que deixa aparecer o que estiver por baixo quando o arquivo é colocado sobre outra imagem.
- Upscaling: ampliação de uma imagem para uma resolução maior.
- Render: processo de geração final da imagem, em que o modelo calcula o resultado.
- Multi-turn: edição feita em várias rodadas de pedidos, em que cada pedido se apoia no anterior.

## Para onde ir depois

- Pratique a edição de um único objeto em uma imagem sua, com uma mudança pequena, como a cor de um item.
- Depois, faça uma segunda mudança no mesmo arquivo e confira se a primeira continua intacta.
- Compare o resultado de uma edição de texto feita por imagem com o mesmo texto em SVG, quando tiver acesso à API ou ao Google Flow.
- Leia o anúncio oficial para conferir os exemplos de cada recurso e a lista de produtos em que ele está disponível.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Além do vídeo

- Integrações com Adobe, Figma Weave, Comfy e Unreal Engine, citadas como plataformas que recebem o modelo.
- Verificação de origem com a marca d'água SynthID e as credenciais C2PA, visíveis no Gemini app, na Busca Google, no Gemini no Chrome e no SynthID Detector.
- Disponibilidade no Google Pics, Google Docs, Slides e Drive para assinantes de planos específicos, e no Google Ads e no Gemini for business.
- Google Antigravity como ambiente para construtores, e o uso da API com chave paga no Google AI Studio.
- Recurso de referências de estilo com várias imagens, para manter uma identidade visual em um conjunto de peças.
- Adaptação de imagens para diferentes proporções de tela, com o exemplo de um vaso em formatos variados.
- Conhecimento do mundo real, com base no conhecimento do modelo Gemini e na busca na web, para renderizar assuntos específicos com mais precisão.
- Depoimentos de Adobe Firefly, Artlist, Comfy, Figma Weave, Flora, Magnific, PixArt e Clippy sobre seus usos do modelo.
- Melhorias em iluminação, texturas e seguimento de instruções nas saídas nativas de 1K e 2K.
- Renderização de texto em outros idiomas e localização de textos dentro de imagens existentes.
- Exemplos de reflexo e refração em peça de xadrez, e de embalagem de lata de refrigerante com texto editável.
- Parcerias criativas com estúdios e artistas citados pelo anúncio, com trabalhos previstos para os próximos meses.
