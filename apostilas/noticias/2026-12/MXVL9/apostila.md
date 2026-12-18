# Pare de pedir o vídeo inteiro de uma vez

_2026-12-18 · noticia_

A Meta lançou o Muse Video 2 e o Muse Image 2, dois modelos de IA anunciados em 16 de dezembro por Mark Zuckerberg, no X: o primeiro cria vídeos por comando de texto em clipes de até 30 segundos com áudio sincronizado e os reúne automaticamente em uma peça maior; o segundo promete mais realismo nas imagens. Nesta apostila você entende o que cada modelo faz, por que o limite de 30 segundos mede a cena e não o vídeo final, e como referência entre cenas, extensão de clipe, edição por comando e publicação funcionam na prática. Você também sai daqui sabendo montar um pedido em cenas, testar os modelos nos apps e mensageiros da Meta e conferir o que ainda é promessa, como as ferramentas publicitárias.

## O que a Meta lançou e quando

Em 16 de dezembro, Mark Zuckerberg, CEO da Meta, anunciou no X o lançamento de dois modelos de inteligência artificial: o Muse Video 2 e o Muse Image 2. O Muse Video 2 é um modelo voltado à criação de vídeos a partir de comandos em linguagem natural, ou seja, você descreve em texto o que quer ver e ele produz o vídeo. Cada clipe gerado tem no máximo 30 segundos e já sai com áudio sincronizado.

O anúncio descreve os dois modelos como avanços em geração e edição mais longas e em vários turnos — edições sucessivas sobre o mesmo material — e diz que a distribuição começa no app Muse e na API da Meta no dia do anúncio. Na prática, os dois começam a aparecer no Muse (muse.ai), nos outros produtos da Meta e na API.

Além de criar, o Muse Video 2 edita e estende conteúdos já criados. Do outro lado está o Muse Image 2, a nova geração do modelo de criação e edição de imagens da empresa, com promessa de mais realismo em retratos, produtos, ilustrações e paisagens.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Por que isso importa: o limite mede a cena, não o vídeo

Um gerador de vídeo por comando de texto funciona assim: você escreve a descrição e o modelo produz o vídeo. A limitação histórica dessas ferramentas é a duração de cada geração. No caso do Muse Video 2, o teto é de 30 segundos por clipe — e é esse número que costuma provocar a leitura errada do lançamento.

Os 30 segundos valem por clipe, não pelo vídeo inteiro. Segundo a Meta, o Muse pode produzir cenas diferentes e reuni-las automaticamente em um único vídeo, o que permite criações com mais consistência visual. O seu pedido pode ser longo; o que é curto é cada parte que o modelo resolve de uma vez.

Isso muda a unidade de trabalho. Em vez de pensar "um take de 30 segundos", você passa a pensar "uma cena". Quem pede em cenas aproveita a costura automática do modelo. Quem espera um take corrido esbarra no mesmo teto de 30 segundos.

Por isso o que vale aqui não é a duração do take e sim a forma como os takes são costurados. Consistência entre cortes é o que separa uma peça que parece gravada de uma que parece colagem de clipes diferentes.

Fonte: <https://tecnoblog.net/noticias/meta-muse-agora-cria-videos-com-multiplas-cenas/>

## Os números do anúncio

![30 segundos é o teto de cada clipe gerado, não o limite do vídeo final.](figuras/03-os-numeros-do-anuncio.png)

_30 segundos é o teto de cada clipe gerado, não o limite do vídeo final._

- 30 segundos: o teto de cada clipe gerado pelo Muse Video 2, já com áudio sincronizado. Não é o limite do vídeo final, e sim de cada parte que o modelo resolve de uma vez.
- Várias cenas por pedido: a Meta descreve que o Muse gera cenas separadas e as reúne sozinho num vídeo só, permitindo peça mais longa do que qualquer clipe isolado.
- 2 modelos no mesmo anúncio: o Muse Video 2, para vídeo, e o Muse Image 2, para criação e edição de imagens.
- 16 de dezembro: a data em que o anúncio foi feito, por Mark Zuckerberg, numa publicação no X.
- 3 mensageiros: as conversas com a Meta AI no WhatsApp, no Messenger e no Direct do Instagram ganham o reforço do Muse Image 2 na criação e edição de imagens.
- 2 ferramentas publicitárias citadas: o Meta Advantage+ creative recebe a geração de imagem e o Ads Creative Studio recebe a geração de vídeo — nos dois casos como o que vem por aí, não como algo já liberado.
- 1 marca invisível: o Content Seal é aplicado em imagens e vídeos gerados pelo Muse ou pela Meta AI, para ajudar a rotular conteúdo como gerado por IA dentro dos aplicativos da Meta.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Como as cenas são costuradas em um vídeo só

O fluxo que a Meta descreve é geração em partes seguida de junção automática: o modelo cria cada cena separadamente e depois reúne tudo num vídeo só. O resultado é uma peça maior do que qualquer clipe isolado, mantendo a mesma aparência entre os cortes — a empresa apresenta isso como mais consistência visual nas criações.

Essa costura é o que tira o peso do limite de 30 segundos. Imagine uma peça em três cenas: cada uma com até 30 segundos, reunidas automaticamente num vídeo único. Nenhum take tem esse tamanho, mas a peça que você entrega pode ser muito maior do que 30 segundos.

O ponto de atenção é que a continuidade não acontece sozinha. Ela depende do que você entrega ao modelo a cada pedido, principalmente das imagens de referência, explicadas na seção seguinte.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Imagens de referência: o que segura o estilo entre as cenas

Ao solicitar uma nova cena, você pode fornecer imagens ou vídeos de referência para preservar características e o estilo visual das cenas anteriores. São esses materiais anexados que seguram a aparência dos elementos já gerados — é por isso que a cena seguinte não parece saída de outra produção.

O motivo é simples: cada clipe é gerado como uma unidade. Se você pedir a próxima cena só com texto, o modelo tem a descrição, mas não tem uma amostra visual do que já existe. A referência entra como essa amostra. Sem ela, a chance de o visual derrapar é sua; com ela, você dá ao modelo um alvo concreto para seguir.

Exemplo: imagine que a primeira cena mostra uma pessoa de jaqueta verde entrando numa cafeteria. Para a cena seguinte, em que essa mesma pessoa sai da cafeteria, você anexe um quadro ou um trecho da primeira cena como referência e descreva a nova ação. A descrição continua guiando o movimento; a referência guia o visual.

Fonte: <https://tecnoblog.net/noticias/meta-muse-agora-cria-videos-com-multiplas-cenas/>

## Prolongar o clipe em vez de recomeçar

O modelo também consegue prolongar os clipes: gera trechos novos que dão continuidade ao clipe original, em vez de recomeçar a cena do zero. Isso muda a lógica de trabalho, porque você passa a construir por acréscimo — cena depois de cena, trecho depois de trecho.

Na prática, o estender serve para quando a cena boa já existe e o que falta é continuação. Em vez de descrever tudo outra vez e arriscar perder o que funcionou, você pede a continuidade a partir do clipe que já foi gerado.

Esse é também o caminho para peças maiores: cada acréscimo respeita o teto de 30 segundos por clipe, e a soma dos trechos forma a peça mais longa.

Fonte: <https://tecnoblog.net/noticias/meta-muse-agora-cria-videos-com-multiplas-cenas/>

## Edição por comandos sucessivos e por quadro

Depois de gerar, corrigir não exige recomeçar. A edição, segundo a Meta, pode ser feita por comandos sucessivos: você diz o que quer mudar e o modelo aplica, um ajuste depois do outro, sobre o que já existe.

Dá para ir além do comando geral. É possível selecionar um quadro do vídeo para indicar em que momento deseja realizar determinada alteração, como modificar a iluminação ou mudar o enquadramento da câmera. Isso resolve um problema comum em ferramentas de correção: o pedido vale para a cena inteira, e nem sempre o problema está na cena inteira.

Exemplo: imagine um clipe em que tudo funciona, mas o final ficou escuro demais. Em vez de regenerar o vídeo todo, você marca o quadro do final e pede o ajuste de iluminação ali. Vira uma conversa com a cena, e não um recomeço.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Publicar sem sair do ecossistema

Após a edição, o conteúdo pode ser compartilhado diretamente nas redes sociais e nos aplicativos de mensagens da Meta. Isso fecha o ciclo sem exportação manual: roteiro, geração, ajuste e publicação giram na mesma roda.

Para quem produz sozinho, o efeito é no tempo do trabalho. O conteúdo não precisa sair do ambiente para chegar ao destino, e cada volta do ciclo começa com o mesmo conteúdo já corrigido.

Esse é um dos motivos pelos quais o lançamento alcança outros produtos além do app Muse: os efeitos e a criação chegam aos lugares onde você já edita e já publica, em vez de exigir um fluxo novo.

Fonte: <https://tecnoblog.net/noticias/meta-muse-agora-cria-videos-com-multiplas-cenas/>

## Muse Image 2: mais realismo e imagens dentro das conversas

O Muse Image 2 é a nova geração do modelo de criação e edição de imagens da Meta. A promessa é maior realismo na geração de imagens, incluindo retratos, produtos, ilustrações e paisagens — justamente os tipos de imagem em que erro de aparência mais denuncia um conteúdo gerado.

Ele não fica isolado no app Muse. O modelo aprimora os recursos de criação e edição de imagens disponíveis nas conversas com a Meta AI no WhatsApp, no Messenger e no Direct do Instagram. Ou seja, a melhoria chega dentro da conversa que você já usa, e não só num aplicativo dedicado.

Não precisa instalar nada à parte: a assistente já está ali, pelo ícone ou pelo contato da Meta AI em cada app. O endereço oficial do assistente é meta.ai. Criar e editar imagem melhora dentro da conversa que você já usa.

Fonte: <https://meta.ai>

## Onde os novos modelos aparecem

- Muse (muse.ai): o app onde os dois modelos começam a aparecer, com criação de cenas, edição por comando e extensão de clipes.
- Instagram Stories: os efeitos de vídeo do Instagram estão sendo atualizados agora com o Muse Video 2. Um deles é o dos Stories, que transforma foto em pequeno vídeo animado — função que a primeira versão dos modelos já cumpria, por isso a troca é natural. A empresa diz que mais lugares vêm em breve.
- Edits (edits.instagram.com): app de edição da Meta, disponível nas lojas de aplicativos, que também recebe efeitos novos nesse pacote.
- Meta AI no WhatsApp, no Messenger e no Direct do Instagram (meta.ai): criação e edição de imagens com o reforço do Muse Image 2, acessada pelo ícone ou pelo contato da Meta AI em cada app.
- Meta Model API e Muse Code (dev.meta.ai): as portas de entrada para quem desenvolve, para embutir a geração em produtos próprios em vez de depender só do app.
- Ferramentas publicitárias: o Meta Advantage+ creative recebe a geração de imagem e o Ads Creative Studio recebe a geração de vídeo — anunciado como o que vem por aí.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Publicidade: o caminho prático dentro do Ads Manager

Quem trabalha com mídia tem um atalho a mais, e ele ainda está a caminho. A Meta diz que os dois modelos vão alimentar ferramentas diferentes: a imagem entra no Meta Advantage+ creative e o vídeo entra no Ads Creative Studio. Nos dois casos é o que vem por aí, não o que já está liberado.

As duas páginas oficiais pedem login e a liberação varia de conta para conta, então o endereço isolado não basta. O caminho prático passa pelo Ads Manager.

Exemplo do caminho: abra o Ads Manager, entre em All tools e procure o Ads Creative Studio, em facebook.com/business/tools/ads-creative-studio. Os aprimoramentos de criativo do Advantage+ aparecem dentro de cada anúncio, na página facebook.com/business/ads/meta-advantage-plus/creative. É o mesmo motor que costura as cenas entrando na produção de peças pagas.

Fonte: <https://facebook.com/business/tools/ads-creative-studio>

## Content Seal: a marca-d'água invisível

Segundo a companhia, as imagens e os vídeos gerados pelo Muse ou pela Meta AI carregam o Content Seal, uma tecnologia de marca-d'água invisível que auxilia na identificação e sinalização de conteúdo. Ninguém precisa ver o símbolo para a marca estar presente no arquivo.

A função, como a Meta descreve, é ajudar a rotular esse conteúdo como gerado por IA quando ele é compartilhado nos aplicativos da empresa. Por enquanto, o que o anúncio descreve é o rastreamento dentro dos próprios aplicativos da Meta.

Isso é importante de ler com precisão: trata-se de uma marca aplicada ao conteúdo para fins de identificação e sinalização dentro do ecossistema da Meta, não de um selo visível para o público nem de uma certificação que valha fora desses aplicativos.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## O que muda para você: o roteiro vira lista de cenas

A mudança que vale hoje está no jeito de pedir. Dá para lançar um único pedido e deixar o Muse abrir as cenas e costurar sozinho — mas, para ter controle sobre o resultado, o método mais seguro é escrever o roteiro como uma lista de cenas antes de gerar qualquer coisa.

Imagine um clipe de produto: a lista de cenas diz, linha por linha, o que aparece na imagem, qual é o movimento da câmera e qual é a frase de áudio de cada cena, sempre dentro dos 30 segundos daquele clipe. Cada linha vira um pedido, e a peça inteira é a soma das linhas.

O detalhe que segura o visual é guardar o último quadro de cada cena gerada e usar esse quadro como referência na cena seguinte. Assim, quando a junção automática derrapar, o ajuste é no roteiro — na descrição da cena que faltou — e não na ferramenta.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## O que fazer hoje

1. Abra o Muse no endereço muse.ai e comece um pedido novo de vídeo. Resultado esperado: um campo em que você descreve, em texto, o que quer ver.
2. Escreva o roteiro como uma lista de cenas, cada linha com o que aparece, o movimento e a frase de áudio. Resultado esperado: um pedido que o modelo consegue abrir em cenas, cada uma dentro dos 30 segundos.
3. Gere a primeira cena. Resultado esperado: um clipe de até 30 segundos com áudio sincronizado, com a imagem e o som alinhados.
4. Guarde o último quadro dessa cena. Resultado esperado: você tem a imagem pronta para usar como referência na cena seguinte.
5. Peça a cena nova anexando esse quadro ou vídeo como referência. Resultado esperado: a nova cena mantém as características e o estilo visual do que já foi gerado.
6. Se faltar continuação de um trecho bom, peça a extensão do clipe em vez de refazer a cena. Resultado esperado: trechos novos que continuam o clipe original.
7. Corrija por comando sucessivo e, quando o ajuste valer só para um momento, marque o quadro e diga o que mudar, como iluminação ou enquadramento da câmera. Resultado esperado: a alteração aplicada no ponto indicado, sem recomeçar o vídeo.
8. Publique o vídeo editado direto nas redes sociais e nos aplicativos de mensagens da Meta. Resultado esperado: o conteúdo sai do ambiente de criação sem exportação manual.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## O que conferir

- O limite de 30 segundos é por clipe, não por vídeo final. Quem espera um take corrido de 30 segundos e mais esbarra no mesmo teto; quem pede em cenas aproveita a reunião automática.
- A consistência visual não vem sozinha. Ela depende de você anexar imagens ou vídeos de referência ao pedir a cena nova, que é o que preserva características e estilo das cenas anteriores.
- Ferramentas publicitárias são promessa, não liberação. O Meta Advantage+ creative e o Ads Creative Studio foram apontados como destinos dos modelos, e as páginas pedem login com disponibilidade variando de conta para conta. O caminho prático é dentro do Ads Manager: All tools para o Ads Creative Studio e os aprimoramentos de criativo dentro de cada anúncio no Advantage+.
- Nos Instagram Stories e no Edits, o que está descrito é a atualização dos efeitos com o Muse Video 2, e a empresa diz que mais lugares vêm em breve — sem prazo.
- O acesso de desenvolvedores pelo Meta Model API e pelo Muse Code é descrito como começo de distribuição, não como catálogo completo.
- Sobre o Content Seal, o que a Meta descreve é a ajuda a rotular conteúdo como gerado por IA quando compartilhado nos aplicativos da empresa. Não espere que ele resolva identificação fora desse ecossistema.
- Se a junção automática derrapar entre cenas, o ajuste é no roteiro: descreva melhor a cena e repita o pedido com a referência do último quadro da cena anterior.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Glossário

- Modelo de IA: sistema treinado que gera conteúdo — neste caso, vídeo e imagem — a partir de um comando escrito.
- Comando em linguagem natural: a descrição em texto que você escreve para dizer ao modelo o que quer criar.
- Clipe: o pedaço de vídeo que o modelo gera de uma vez; no Muse Video 2, no máximo 30 segundos.
- Cena: a parte da história que o modelo resolve dentro de um clipe, com imagem, movimento e áudio.
- Áudio sincronizado: o som gerado junto com a imagem, alinhado ao que aparece no clipe.
- Estender (prolongar um clipe): gerar trechos novos que dão continuidade ao clipe original, em vez de recomeçar.
- Quadro (frame): uma imagem única do vídeo; marcar um quadro é indicar em que momento aplicar a alteração.
- Enquadramento da câmera: como a cena está emoldurada — proximidade do sujeito e ângulo da câmera.
- Iluminação: como a luz está na cena; é um dos ajustes que dá para pedir marcando um quadro.
- Consistência visual: manter a mesma aparência e o mesmo estilo dos elementos entre cenas diferentes.
- Imagem de referência: foto ou vídeo que você anexa ao pedido para preservar características e estilo do que já foi gerado.
- Marca-d'água invisível (Content Seal): marca aplicada ao arquivo de imagem ou vídeo que não aparece para quem assiste, usada para identificar e sinalizar conteúdo.
- API: a porta técnica que permite a outros programas usarem um modelo de IA sem passar pelo aplicativo.
- Meta Model API e Muse Code: as portas da Meta para desenvolvedores usarem os modelos em produtos próprios.
- Muse Code: ferramenta da Meta voltada a desenvolvedores, citada junto com o Meta Model API como porta de entrada dos modelos.

## Para onde ir depois

- Pratique o fluxo completo no muse.ai: um pedido, várias cenas, referência do último quadro em cada cena seguinte e junção automática.
- Teste o Muse Image 2 numa conversa com a Meta AI no WhatsApp, no Messenger ou no Direct do Instagram, pelo ícone ou pelo contato da Meta AI em cada app.
- Se você edita vídeo, abra o Edits em edits.instagram.com e confira os efeitos novos que o app recebeu.
- Se você desenvolve, comece em dev.meta.ai para ver o Meta Model API e o Muse Code.
- Se você trabalha com mídia, entre no Ads Manager, abra All tools e procure o Ads Creative Studio; confira também os aprimoramentos de criativo do Advantage+ dentro de cada anúncio.
- Leia a descrição oficial dos dois modelos para acompanhar a distribuição nos produtos da Meta e na API.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Além do vídeo

- O texto do anúncio no X fala em "major advances in longer and multi-turn generation and editing" — geração e edição mais longas e em vários turnos — e em distribuição começando no Muse e na API da Meta no dia do anúncio.
- O Edits está disponível nas lojas de aplicativos, incluindo a Google Play (play.google.com/store/apps/details/Edits_um_app_do_Instagram?id=com.instagram.basel&hl=pt_BR), o que confirma a instalação pelo celular a partir de edits.instagram.com.
- A primeira versão dos modelos da Meta já cumpria o papel de transformar fotos em pequenos vídeos animados nos Stories do Instagram, o que torna a troca pelo Muse Video 2 uma continuidade e não uma mudança de função.
