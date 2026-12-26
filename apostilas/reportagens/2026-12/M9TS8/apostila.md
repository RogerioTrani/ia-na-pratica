# Troque recomeçar a imagem por três correções

_2026-12-26 · reportagem_

O Google lançou o Nano Banana 3, o modelo de imagem que a empresa chama de seu melhor e mais preciso até hoje, com disponibilização global começando em 8 de dezembro de 2026. Nesta apostila você entende o que o modelo faz de novo: isolar um objeto sem mexer no resto da cena, separar a imagem em camadas, corrigir turno após turno sem perder personagem e produto, renderizar e traduzir texto dentro da imagem, usar código hexadecimal para cor e sair em vetor editável. Você também vê os números de resolução (1K e 2K nativos, upscale até 8K), onde cada público testa o modelo e o que cada acesso exige, como conferir a origem de uma imagem com SynthID e C2PA, e um teste prático de três correções para medir se a mudança encurta mesmo o seu trabalho.

## O fato

Em 8 de dezembro de 2026, o Google anunciou o Nano Banana 3, novo modelo de imagem da casa, e atualizou a publicação no dia 9 do mesmo mês. A empresa o descreve como 'our best and most precise image model yet', isto é, o melhor e mais preciso modelo de imagem que já fez. Duas coisas para segurar sobre essa frase: a comparação é com os modelos de imagem da própria Google e ela vem da própria Google; o anúncio não traz nenhum concorrente nomina.

O anúncio diz que o Nano Banana 3 está em disponibilização global começando naquele dia ('Starting today, Nano Banana 3 is rolling out globally'). Isso é começo de liberação, não um botão igual para todo mundo: a própria página avisa que disponibilidade e recursos específicos variam por produto, e o rodapé traz a restrição de ser para usuários com 18 anos ou mais em certos produtos.

A descrição do modelo, no anúncio, é de controle criativo preciso. Ele reconhece os objetos, sujeitos e detalhes individuais de uma imagem, separa o que dá para separar em partes distintas, cria fundos transparentes, mantém personagens consistentes e sustenta edições ao longo de vários turnos. Em outras palavras: a aposta é em editar, não só em gerar.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Por que isso importa

Quem já pediu uma mudança pequena numa imagem gerada por IA conhece o problema: você pede para trocar a cor da embalagem e o fundo muda, a luz muda, o produto sai de forma e a cena inteira precisa ser refeita. Isso acontece porque o pedido é tratado como uma descrição nova da imagem, e o modelo desenha de novo a partir dela. Cada rodada tem chance de perder o que já estava certo.

O Nano Banana 3 ataca justamente essa fragilidade. A Google diz que o modelo responde diretamente aos principais feedbacks de usuários do último ano, com controles mais granulares, fundos transparentes, consistência confiável de personagem e edições multi-turno de alta qualidade. Ou seja: o anúncio se concentra em permitir mexer em uma parte sem refazer tudo.

Para quem trabalha com peça recorrente, foto de produto, card de post, banner de campanha, isso muda o custo de um pedido de ajuste. Se a cena atravessa a edição inteira, cada correção vira um pequeno passo em vez de um recomeço. É por isso que a resolução alta não salva sozinha um fluxo de trabalho: 8K num arquivo que troca de cena a cada pedido continua sendo refação.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Isolar objetos e separar a imagem em camadas

![O anúncio descreve a imagem plana dividida em camadas distintas: o fundo, os objetos e o t](figuras/03-isolar-objetos-e-separar-a-imagem-em-cam.png)

_O anúncio descreve a imagem plana dividida em camadas distintas: o fundo, os objetos e o t_

A primeira novidade do modelo é o entendimento do que existe dentro da imagem. Segundo o anúncio, o Nano Banana 3 usa entendimento espacial para identificar e isolar os limites de pixels de um objeto a partir de um toque simples, de um rabisco ou de uma descrição em texto. Isso permite mirar um único objeto e editá-lo enquanto o resto da cena fica completamente intocado.

A outra metade é a separação em camadas. O anúncio descreve que você pode pedir para uma imagem plana se divida em camadas distintas, o fundo, os objetos e o texto, e que o modelo preenche o que estava escondido atrás de cada peça. Na prática, isso significa trabalhar em uma camada sem perturbar as outras, em vez de reconstruir a imagem inteira.

Imagine que você tem uma foto de produto com um fundo de estúdio e um texto de propaganda sobreposto. Separando em camadas, você troca só o fundo, mantém o produto e o texto no lugar, e depois ajusta a cor do produto sem que o fundo volte a aparecer por baixo. Exemplo: pedir 'troque o fundo por um balcão de madeira' com a intenção de que sombra, luz e rótulo sobrevivam ao pedido.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Cor, fonte e fundo transparente

O anúncio lista três controles finos que antes dependiam de outro软件 de edição. O primeiro é cor por código: você pode recolorir um objeto com um código hexadecimal específico, aquele código de seis dígitos que identifica uma cor, como se usa em guia de marca. O segundo é tipografia: é possível mudar o estilo de um texto nomeando uma fonte. O terceiro é fundo transparente, para criar adesivos, ícones e elementos gráficos com fundo limpo ou para tirar um sujeito de uma imagem já existente.

Esses controles importam porque são a diferença entre 'saiu parecido com a minha marca' e 'saiu dentro da especificação da minha marca'. Um código hexadecimal não deixa margem para o modelo interpretar 'azul da campanha' do jeito dele. E fundo transparente é o que separa uma imagem publicável de um arquivo que alguém ainda vai recortar à mão.

Exemplo: Uma campanha com a cor institucional em hexadecimal e logo em vetor pede a mesma exatidão em cada peça. Ao pedir a recoloração pelo código, você dá ao modelo a referência numérica em vez de uma descrição.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Consistência em turnos múltiplos

O segundo eixo do anúncio é a edição em turnos seguidos. Na lista de melhorias, a Google descreve consistência multi-turno, refinar a cena passo a passo, com o modelo acompanhando pedidos que vão evoluindo enquanto o resto da composição fica igual, e consistência de sujeito, para manter personagens e produtos reconhecíveis de uma cena para outra.

Esse ponto vem de um projeto de manter personagens e produtos mais reconhecíveis entre edições. A empresa cita vários pedidos recorrentes do último ano entre os controles novos; ela não afirma que a edição em turnos foi o pedido mais frequente de todos.

Na prática, o turno múltiplo é o que permite um fluxo de revisão parecido com o de um briefing: primeiro o fundo, depois a luz, depois a cor da embalagem, cada um como um pedido próprio. O valor não está em fazer muito, e sim em fazer pouco sem perder o que já foi aprovado.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Texto dentro da imagem: renderizar e traduzir

Entre as melhorias listadas está a renderização de texto: o modelo foi melhorado para escrever texto dentro da imagem e para traduzir um texto que já existe num visual. A Google descreve isso junto com qualidade visual, richer lighting, finer textures e melhor seguimento de instruções, ou seja, luz e textura mais ricas e obediência melhor ao que você escreveu.

Esse é o destaque que mais dói no trabalho em português, porque letra errada em imagem publicada não se desfaz. E aqui vale uma ressalva direta: a melhoria anunciada não é garantia de letra perfeita. O anúncio descreve texto nítido e legível e tradução de texto em visuais existentes, mas o que se deve fazer é conferir grafia, espaçamento e tradução antes de publicar.

Imagine um card de post com o título da promoção escrito na arte e uma versão em outro idioma para um mercado externo. Traduzir o texto dentro do visual economiza refazer a peça; ainda assim, a conferência final da tradução é humana, porque erro de acento e de concordância passa barato numa imagem.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Marca e estilo com várias referências

A lista de melhorias inclui controle de marca e estilo: manter um estilo consistente entre imagens usando várias imagens de referência, de modo que um conjunto de visuais siga o mesmo sistema de design. É o recurso para quem precisa de uma série de peças com a mesma cara, e não uma peça boa isolada.

Na prática, você sobe o layout e a paleta que já usa, inclusive a cor pelo código hexadecimal, em vez de descrever o estilo com palavras e torcer para sair parecido. Isso funciona como um guia de marca dentro do pedido.

O anúncio também soma os fundos transparentes a esse pacote, um dos pedidos antigos atendidos. Um ponto de atenção: o anúncio descreve o recurso de múltiplas referências, mas não demonstra taxa de acerto na primeira rodada. O ganho esperado é coerência entre peças, não eliminação de revisão.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Referências reais e proporções de tela

Outra melhoria anunciada é a base de conhecimento. O Nano Banana 3 é ancorado no conhecimento do mundo real do modelo Gemini e na busca na web, e a Google diz que isso o faz renderizar com mais precisão assuntos e conceitos reais específicos. Em termos práticos, quando o pedido envolve um objeto ou conceito do mundo real, há de onde tirar a forma em vez de o modelo só imaginar o detalhe.

A leitura correta dessa recurso é como possibilidade: a busca na web é uma base possível para a imagem, e não significa que o modelo consulta a web antes de toda geração nem que ele não inventa detalhe nenhum. O objetivo declarado é mais precisão em assuntos reais, não garantia de cada elemento.

A última melhoria da lista é adaptação a proporções de tela diferentes. Isso serve para manter a mesma peça entre formatos verticais e horizontais, story, feed e banner, sem reconstruir a cena do zero a cada proporção nova.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Resolução: 1K e 2K nativos, upscale até 8K

A questão de tamanho tem uma distinção que vale entender antes de olhar o número. As saídas nativas do modelo são 1K e 2K; 4K e 8K são opções de aumento de resolução, listadas no anúncio como 'options to upscale up to 4K and 8K'. Upscale é ampliação: o arquivo cresce, mas o detalhe não é criado do nada com garantia.

Isso muda o que esperar de um 8K. Ele importa quando a peça tem que virar banner grande, tela grande ou material impresso, porque dá margem para crescer sem o contorno derreter. Não importa como promessa de detalhe novo: se a imagem de origem tem pouco detalhe, ampliar não inventa textura.

A documentação de geração de imagem do Google AI Studio mostra que os níveis são definidos por área. No padrão 16 por 9, o nível 8K da API entrega 10.880 × 6.120 pixels. Outros formatos de proporção produzem outras medidas, já que o que se define é a área, não uma largura e altura fixas.

Fonte: <https://aistudio.google.com/docs/image-generation>

## Os números

![As dimensões 10.880 × 6.120 pixels que o nível 8K entrega no padrão 16 por 9, segundo a do](figuras/10-os-numeros.png)

_As dimensões 10.880 × 6.120 pixels que o nível 8K entrega no padrão 16 por 9, segundo a do_

- Até 8K: O teto de aumento de resolução anunciado para o modelo; é opção de upscale, não resolução nativa.
- 1K e 2K: as saídas nativas do modelo, listadas na mesma seção de melhorias em qualidade visual e upscaling.
- 4K e 8K: opções de upscale sobre a saída nativa; não é recuperação garantida de detalhe.
- 10.880 × 6.120 pixels: as dimensões que o nível 8K entrega no padrão 16 por 9, segundo a documentação da API; os níveis são definidos por área, então outros formatos dão outras medidas.
- 8 e 9 de dezembro de 2026: a data do anúncio e a data da atualização da publicação.
- 18 anos: restrição declarada no rodapé do anúncio, disponível para usuários com 18 anos ou mais em certos produtos.
- Três correções: Sugestão de teste prático deste material para medir consistência em turnos seguidos; não é um número publicado pelo Google.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Camadas vivas e saída em vetor

Além das camadas estáticas, o anúncio descreve saídas que viram arquivo de trabalho. Pedindo saídas SVG na API ou no Google Flow, camadas estáticas se transformam em texto editável vivo e efeitos cientes da cena, entregando arquivos em camadas e personalizáveis em vez de imagens planas. SVG é o formato vetorial que os editores de design abrem, formado por descrições matemáticas de formas em vez de pixels.

Dentro disso, o anúncio lista duas coisas. Texto totalmente editável: reescrever, mudar o estilo ou reposicionar o texto diretamente dentro do arquivo vetorial. E efeitos adaptativos de cena: sombras que mudam dinamicamente, rótulos que se ajustam a superfícies curvas e reflexos que reagem a elementos de fundo, como água.

Na API, não basta escrever a palavra no texto do pedido. Há um modo específico de camadas: na Interactions API v1beta, usa-se o modelo gemini-nano-banana-3 com generation_config.image_config.task igual a 'svg_layering'; no generateContent, o equivalente é imageConfig.task igual a 'SVG_LAYERING'. A saída inclui o SVG editável e uma prévia em PNG.

Na interface visual, o caminho é outro. A extração de vetor é uma das ferramentas anunciadas do Google Flow, e não deve ser confundida com a geração comum de imagem raster. O Flow também é um dos produtos onde o Nano Banana 3 está disponível, com ferramentas adicionais para assinantes de Google AI Pro e Ultra.

Fonte: <https://aistudio.google.com/docs/image-generation#svg-layering>

## Onde testar hoje

A disponibilização é organizada por público, e é assim que o anúncio a apresenta. Vale conferir onde o seu caso se encaixa antes de esperar encontrar um recurso em qualquer aplicativo.

- Todos: O modelo está disponível no Gemini app, no Google Search e no Gemini Notebook.
- Assinantes Google AI Pro, Ultra ou AI Pro for Education: no app Google Pics e dentro de Google Docs, Slides e Drive.
- Criadores e designers: No Google Flow, com acesso a ferramentas adicionais para assinantes Google AI Pro e Ultra, ou nas ferramentas criativas que já usam, como Adobe, Comfy e Figma Weave.
- Desenvolvedores: No Google Antigravity, na Gemini API no nível pago e no Google AI Studio com chave de API paga ou com assinatura Google AI Pro ou Ultra. O endereço do Nano Banana 3 no AI Studio é https://ai.studio/nanobanana3.
- Empresas: No Gemini for business via API, com liberação chegando ao agente; no Google Pics e em Google Docs, Slides e Drive para assinaturas selecionadas de Google Workspace Business e Enterprise; e no Google Ads.
- Parceiros: Integrações em implantação na Adobe, no Figma Weave, no Comfy e no Unreal Engine.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Antigravity e integrações de parceiros

O Google Antigravity tem anúncio à parte para o Nano Banana 3, que descreve a disponibilização para usuários com conta pessoal do Google por meio do agente de geração de imagens. É um caminho próprio, distinto do acesso pela API e pelo AI Studio.

Do lado das ferramentas de terceiros, o anúncio descreve integrações em implantação na Adobe, no Figma Weave, no Comfy e no Unreal Engine. A empresa confirma os nomes, não a disponibilidade por conta: trata-se de rollout, não de acesso imediato. Em cada um deles, o que aparece na sua conta depende da plataforma, e os endereços oficiais para acompanhar são https://weave.figma.com/, https://www.comfy.org/ e a documentação da Unreal Engine em https://dev.epicgames.com/documentation/en-us/unreal-engine.

A lógica que a Google declara é levar as capacidades para os produtos onde criadores já vivem e trabalham, em vez de criar um aplicativo novo para cada tarefa.

Fonte: <https://antigravity.google/blog/nano-banana-3/>

## SynthID e C2PA: como conferir a origem

Porque imagem gerada circula como se fosse real, a Google assume no mesmo anúncio um compromisso de verificação. Toda imagem criada ou editada com o Nano Banana 3 carrega a marca d'água imperceptível SynthID e as credenciais de conteúdo C2PA, o que torna possível ver a origem de um visual e seu histórico de edições.

As duas coisas não são a mesma. SynthID é a marca embutida na mídia, invisível ao olho. C2PA é a credencial de procedência, o registro que acompanha a mídia e descreve de onde ela veio e como foi editada. A empresa justifica assim: à medida que modelos de imagem ficam mais capazes, é crítico dar às pessoas ferramentas para verificar se uma imagem foi criada ou editada com IA.

Dá para conferir a origem diretamente no Gemini app, no Google Search e no Gemini dentro do Chrome, ou enviar a mídia ao SynthID Detector. Um limite importante: o detector confere a mídia. Ele não atesta veracidade do conteúdo nem autoria.

Fonte: <https://synthid.com/>

## Como funciona na prática: três correções numa peça

![As três correções seguidas do roteiro: trocar a sombra, ajustar a luz e trocar a cor da em](figuras/15-como-funciona-na-pratica-tres-correcoes-.png)

_As três correções seguidas do roteiro: trocar a sombra, ajustar a luz e trocar a cor da em_

O teste que vale levar para o trabalho é corrigir em turnos curtos, sem recomeçar do zero a cada capricho. Escolha uma peça que você refaz toda semana: uma foto de produto ou o card de um post. Faça três correções seguidas nela e confira, em cada turno, se o objeto e as áreas que não deveriam mudar ficaram iguais.

Um roteiro possível para as três rodadas: Primeiro, trocar a sombra; depois, ajustar a luz; por último, trocar a cor da embalagem pelo código hexadecimal. Em cada turno, olhe para o produto, para o fundo e para o texto antes de pedir o seguinte. O que se verifica é se a cena e o produto atravessaram inteiros.

Depois disso, meça o resultado em vez de assumir: compare quantas reedições foram necessárias e se a peça preservou o que estava aprovado. As três correções são uma sugestão de teste prático, não um número comprovado pelo Google, e o lançamento não mede economia de tempo em processos de aprovação. Se a sua contagem de reedições cair e a peça continuar aprovável, o criativo que você refaz toda semana deixa de ser refação.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## O que fazer hoje

1. Abra o Gemini app, o Google Search ou o Gemini Notebook e faça um pedido de imagem. Resultado esperado: a imagem sai, com os recursos variando de produto para produto.
2. Escolha uma peça que você refaz toda semana, uma foto de produto ou o card de um post, e gere a base dela. Resultado esperado: um ponto de partida conhecido, para medir as correções seguintes.
3. Peça uma mudança pequena por vez, isolando um objeto com um toque, um rabisco ou uma descrição. Resultado esperado: só o objeto mira a mudança, e o resto da cena fica sem alteração.
4. No turno seguinte, peça outra coisa: Ajustar a luz ou recolorar a embalagem com um código hexadecimal. Resultado esperado: o objeto e as áreas já aprovadas permanecem reconhecíveis.
5. Se a peça tem texto escrito dentro da imagem ou precisa de versão em outro idioma, confira grafia, espaçamento e tradução antes de publicar. Resultado esperado: nenhum erro de letra vai para o ar.
6. Se a peça precisa crescer para banner ou material impresso, teste a opção de upscale e confira o contorno do resultado ampliado. Resultado esperado: você sabe se o detalhe aguenta o tamanho pedido.
7. Antes de publicar, confira a origem da imagem no Gemini app, no Google Search, no Gemini dentro do Chrome ou no SynthID Detector. Resultado esperado: você sabe se a mídia leva marca de criação ou edição por IA.
8. Quem vai programar: Entre em https://ai.studio/nanobanana3 com chave de API paga ou com assinatura Google AI Pro ou Ultra, e use a Gemini API no nível pago. Resultado esperado: acesso ao modelo para integração.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Erros comuns e cuidados

- Achar que 4K e 8K são resolução nativa: As saídas nativas são 1K e 2K, e 4K e 8K são opções de upscale, sem garantia de detalhe novo.
- Tratar 'melhor modelo de imagem' como comparativo independente: a avaliação é da própria Google e feita com os modelos da casa; o anúncio não traz concorrente nomina.
- Supor que o recurso da demonstração está no app do dia a dia: a própria página avisa que disponibilidade e recursos específicos variam por produto.
- Ignorar a restrição de idade: O rodapé do anúncio declara disponibilidade para usuários com 18 anos ou mais em certos produtos.
- Confiar na letra sem checar: A melhoria de renderização e tradução de texto não é garantia de grafia, espaçamento e tradução corretos.
- Achar que o modelo pesquisa antes de todo pedido: a busca na web é uma base possível para referências reais, não uma etapa obrigatória de toda geração.
- Pedir vetor escrevendo apenas 'SVG' no texto do pedido: na API é preciso o parâmetro de camadas ('svg_layering' na Interactions API v1beta, 'SVG_LAYERING' no generateContent); na interface visual, é a ferramenta de extração de vetor do Google Flow.
- Esperar acesso imediato nas ferramentas de terceiros: Adobe, Figma Weave, Comfy e Unreal Engine são integrações em implantação, e o anúncio confirma os nomes, não a disponibilidade por conta.
- Acreditar que múltiplas referências garantem acerto na primeira rodada: o anúncio descreve o recurso de coerência de estilo, sem demonstrar essa taxa.
- Esperar que o lançamento prove economia de tempo: medir o número de reedições na sua própria peça é parte do trabalho.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>

## Glossário

- Nano Banana 3: Modelo de imagem do Google anunciado em 8 de dezembro de 2026, descrito pela empresa como seu melhor e mais preciso modelo de imagem até então.
- Modelo de imagem generativo: Sistema que produz uma imagem a partir de um pedido em texto e de referências, em vez de editar um arquivo existente como um editor faria.
- Turno (edição multi-turno): Cada pedido seguido dentro da mesma conversa, em que a cena anterior serve de base para a próxima correção.
- Consistência de sujeito: Capacidade de manter personagem ou produto reconhecível de uma cena para outra.
- Upscale: Aumento da resolução de uma imagem já gerada; amplia o arquivo, sem criar detalhe com garantia.
- 1K, 2K, 4K e 8K: faixas de resolução usadas no anúncio; 1K e 2K são saídas nativas, 4K e 8K são opções de upscale.
- SVG: Formato de arquivo vetorial, feito de descrições matemáticas de formas, que editores de design abrem e editam sem perda de qualidade.
- Camadas editáveis: Partes separadas de uma imagem, fundo, objetos, texto, que podem ser trabalhadas uma a uma.
- Código hexadecimal: Código de seis dígitos que identifica uma cor com precisão, usado em guias de marca.
- Proporção de tela: A relação entre largura e altura de uma imagem, como 16 por 9; o anúncio inclui adaptação a proporções diferentes.
- Fundo transparente: Imagem sem plano de fundo, usada em adesivos, ícones e elementos gráficos.
- SynthID: Marca d'água invisível embutida em imagens geradas ou editadas pelo modelo.
- C2PA Content Credentials: Credencial de procedência que registra a origem e o histórico de edições de uma mídia.
- SynthID Detector: Ferramenta que confere se uma mídia leva a marca; ela verifica a mídia e não atesta veracidade nem autoria.
- Google AI Studio: Produto do Google para testar e usar modelos; para o Nano Banana 3 exige chave de API paga ou assinatura Google AI Pro ou Ultra.
- Gemini API: Serviço de programação do Google, no nível pago para este modelo.
- GenerateContent: método da API do Gemini citado na documentação do modelo, em que imageConfig.task igual a 'SVG_LAYERING' pede a saída em camadas vetoriais.
- Interactions API v1beta: Versão da interface de programação citada na documentação, em que o modelo gemini-nano-banana-3 recebe generation_config.image_config.task igual a 'svg_layering'.
- Google Flow: Produto do Google onde o Nano Banana 3 está disponível, com ferramentas adicionais para assinantes AI Pro e Ultra e com extração de vetor entre as ferramentas.
- Google Antigravity: Produto do Google com anúncio próprio para o modelo, disponibilizando o agente de geração de imagens para conta pessoal do Google.
- Sistema de design: Conjunto de regras de marca, cores, tipografia, layout, que mantém um conjunto de peças coerente.

## Para onde ir depois

- Comece pelo acesso aberto: Teste o modelo no Gemini app, no Google Search ou no Gemini Notebook e faça a primeira correção em uma peça real.
- Se você vai integrar, entre em https://ai.studio/nanobanana3 e leia a documentação de geração de imagem em https://aistudio.google.com/docs/image-generation, incluindo a seção de camadas vetoriais.
- Se você trabalha com criativo, veja o Google Flow em https://flow.google.com/ e o anúncio do Nano Banana 3 nele, em https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/.
- Leia o anúncio oficial para conferir a lista completa de recursos e o mapa de disponibilidade: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/.
- Pratique o teste das três correções numa peça que você refaz toda semana e anote quantas reedições foram necessárias em cada versão.
- Antes de publicar uma peça gerada ou editada, confira a origem da mídia em https://synthid.com/.
- Se o seu fluxo é em ferramenta de terceiros, acompanhe o rollout nas plataformas oficiais: https://weave.figma.com/, https://www.comfy.org/ e https://dev.epicgames.com/documentation/en-us/unreal-engine.

Fonte: <https://ai.studio/nanobanana3>

## Além do vídeo

- A Google diz estar colaborando com criativos convidados de domínios como arquitetura, moda, design de jogos e tipografia para construir fluxos de trabalho reais com o modelo, com mais trabalhos previstos para os próximos meses.
- O posicionamento declarado do lançamento é de ampliação do ofício humano: o modelo foi apresentado como ferramenta para servir a criadores e ampliar o trabalho de quem desenha.
- A empresa descreve as capacidades chegando direto aos produtos onde criadores, builders e designers já vivem e trabalham, em vez de exigir um fluxo novo.
- A página do anúncio traz resumos do texto em áudio gerados por IA, com aviso de que o conteúdo é gerado por IA generativa e que a tecnologia é experimental.
- A documentação da Gemini API traz a ficha específica do modelo gemini-nano-banana-3, em https://aistudio.google.com/docs/models/gemini-nano-banana-3.
