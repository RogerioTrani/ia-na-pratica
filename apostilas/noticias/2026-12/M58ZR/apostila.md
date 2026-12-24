# O defeito aparece a partir da segunda cena

_2026-12-21 · noticia_

O Google DeepMind colocou o Nano Banana 2.1 no centro da sua família de modelos de imagem com uma promessa bem específica: segurar o mesmo sujeito de uma cena para outra, editar por máscara e não perder velocidade no caminho. Esta apostila desdobra cada uma dessas três palavras, explica como a linha está organizada entre Nano Banana 3, Nano Banana 2.1 e Nano Banana 2 Lite e mostra de onde vêm as afirmações de desempenho. Você vai entender o que é consistência de sujeito, por que ela destrava catálogo e sequência, como a máscara muda a unidade de trabalho e qual é o papel de cada porta de acesso: Gemini, Google AI Studio, Google Pics, Gemini API e plataforma Gemini. No fim, sai sabendo copiar um prompt oficial para treino de máscara, escrever prompt com o nível de detalhe que a própria Google usa e rodar um teste de dez cenas que produz um número seu, a sua taxa de aprovação, antes de prometer entrega em escala para cliente.

## O fato

O Google DeepMind apresentou o Nano Banana 2.1 como novidade da sua linha de modelos de gerar e editar imagem, a família Nano Banana, descrita na página oficial como "precise and intelligent image generation and editing models, built on Gemini". A página que trata do modelo abre com "Introducing Nano Banana 2.1" e resume a promessa em uma linha só: o modelo supera os Nano Banana anteriores, no texto original "outperforming previous Nano Banana models", para entregar melhor design visual, edição por máscara, consistência de sujeito e imagens com aparência mais natural.

A novidade não chega sozinha: Ela é uma peça de uma família de três modelos, Nano Banana 3, Nano Banana 2.1 e Nano Banana 2 Lite, cada um com um papel declarado pela empresa, o mais preciso, o de consistência com velocidade e o de maior velocidade ao menor custo. Os três têm entrada direta na página oficial, com a opção "Build with" para quem vai construir software em cima do modelo, e o Nano Banana 3 tem ainda um botão para testar no Gemini.

O que a página do Google DeepMind sustenta é a descrição do produto feita pela própria empresa: recursos, portas de acesso e os exemplos que ela escolheu mostrar. A comparação de desempenho entre versões também vem desse mesmo lugar, e isso importa na hora de decidir se você compromete prazo de entrega com base nela.

Fonte: <https://deepmind.google/models/nano-banana>

## Por que isso importa: a trava da consistência de sujeito

Gerar uma imagem bonita deixou de ser o problema. O problema aparece na segunda imagem: você pede a mesma pessoa dez vezes e recebe dez caras diferentes. Essa trava tem nome, consistência de sujeito, e significa o modelo repetir o mesmo rosto, a mesma roupa e o mesmo produto de uma cena para outra, sem virar outra pessoa a cada clique.

Por que isso desanda com facilidade: Um modelo de imagem trabalha a partir de uma descrição, e cada chamada é uma decisão nova sobre cada detalhe da cena. Sem um mecanismo que amarre o sujeito, o modelo reinventa o rosto, o tecido, o corte da luz e o aspecto do objeto a cada rodada. Uma imagem individual pode sair ótima e o conjunto continuar inútil, porque o que foi encomendado era unidade, não acerto pontual.

É nos trabalhos em série que isso cobra caro: catálogo, embalagem e sequência de imagens. Nesses formatos, a coerência visual é a entrega em si. Quando o sujeito muda a cada geração, o que parecia serviço de criação vira retrabalho de retoque, imagem por imagem, e o tempo economizado na volta volta como hora de edição.

É nesse ponto que o Google DeepMind encaixa a melhora do 2.1. A frase de lançamento da página lista a consistência de sujeito entre os itens em que o modelo supera os Nano Banana anteriores, e a linha é resumida como "powerful visual design, enhanced mask editing, and seamless subject consistency, with speed". A promessa, portanto, é dupla: segurar o sujeito sem pagar o preço em lentidão.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## Edição por máscara: mexer só na área, não na peça inteira

Edição por máscara é marcar a região que muda. Você indica a área da imagem que quer trocar, e a proposta é preservar o resto. A alternativa, que é o modo padrão de muita ferramenta de imagem, é regenerar a cena inteira e torcer por um resultado parecido com o anterior.

A diferença está no fluxo de trabalho, não na aparência. Em trabalho real, quase nunca se quer uma imagem nova: se quer a mesma imagem com outra parede, outra luz, outra cor de embalagem. Cada regeneração completa é um sorteio novo sobre tudo o que já estava aprovado, inclusive sobre o sujeito que você não pediu para mudar. A máscara reduz o sorteio ao pedaço que você de fato quer trocar.

As duas novidades se encaixam, mas cada uma protege uma coisa diferente. A consistência de sujeito protege a identidade do personagem entre chamadas diferentes. A máscara busca proteger o restante do enquadramento dentro de uma mesma chamada. Usadas juntas, elas atacam as duas fontes de retrabalho de uma sequência: o sujeito que muda de uma imagem para a outra e o fundo que muda junto quando só o sujeito deveria ficar.

A própria vitrine do produto ilustra o uso com um prompt que pede para mascarar o objeto dentro do esboço e colocá-lo num ambiente completamente diferente, sem alterar o tamanho nem a posição do objeto. É um caso extremo e útil de entender: quando a máscara funciona, a geometria do produto fica travada e só o cenário se move.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## A família em três peças: Nano Banana 3, 2.1 e 2 Lite

![Do modelo mais preciso no topo ao de menor custo na base: Nano Banana 3, 2.1 e 2 Lite](figuras/04-a-familia-em-tres-pecas-nano-banana-3-2-.png)

_Do modelo mais preciso no topo ao de menor custo na base: Nano Banana 3, 2.1 e 2 Lite_

A página oficial organiza a linha em três modelos com papéis distintos, e a escolha entre eles é uma escolha entre precisão, velocidade e gasto. Vale ler as três descrições na ordem em que aparecem, porque elas formam uma escala: no topo está o modelo mais preciso, ao lado o que busca consistência sem abrir mão do ritmo, e na base o de menor custo.

Há ainda uma quarta descrição, a do Nano Banana 2, que aparece na página do modelo Flash e ajuda a calibrar o vocabulário usado pela empresa para falar de velocidade na família.

- Nano Banana 3: Descrito como "our best and most precise image model yet", com o convite "Bring an idea to life, then edit and transform any piece of it". É o topo de precisão da linha, e o "yet" restringe a afirmação à própria família, não ao mercado. A página traz tanto o botão de testar no Gemini quanto a opção de construir com ele.
- Nano Banana 2.1: Resumido como "Powerful visual design, enhanced mask editing, and seamless subject consistency, with speed". É a peça que junta os três pontos de trabalho, design, máscara e consistência, com velocidade como condição, não como favor. Para construir com ele, a entrada citada é "Build with Nano Banana 2.1".
- Nano Banana 2 Lite: Chamado de "our fastest, most efficient Gemini Image model", feito para geração e edição em alta velocidade "at our lowest cost yet", e apresentado também como capaz de gerar e editar imagens "faster and more efficiently than ever before". É a rota de volume: o modelo indicado quando o trabalho exige muitas iterações e o critério dominante é custo e tempo, com a entrada "Build with Nano Banana 2 Lite".
- Nano Banana 2, na página do modelo Flash: O cabeçalho descreve "Pro-level image generation and editing. Flash-level speed." A frase é útil como régua interna da família, porque mostra que a promessa de velocidade é um eixo de posicionamento que atravessa mais de um modelo, e não um atributo isolado do 2.1.

Fonte: <https://deepmind.google/models/nano-banana>

## As capacidades que a página da família descreve

Fora das novidades pontuais, a página da família lista o conjunto de capacidades que sustenta o comportamento dos modelos. São três entradas que explicam por que o resultado reage bem a referência visual e a conversa, em vez de só a descrição longa.

O ponto comum das três é que a imagem deixou de ser saída de um comando único e passou a ser saída de um diálogo que aceita material de partida, linguagem natural e correção progressiva. Isso muda a maneira como se conduz uma tarefa de vários passos, porque a conversa carrega estado.

- Compreensão multimodal: Enviar imagens junto com instruções em texto para o Gemini e obter imagens complexas e detalhadas. Na prática, a referência visual entra como entrada, em vez de virar parágrafo de descrição tentativa.
- Entradas conversacionais: Criar imagem usando linguagem do dia a dia e continuar a conversa para refinar o que foi gerado, sem reescrever tudo do zero a cada tentativa.
- Conhecimento de mundo: Gerar imagens que seguem a lógica do mundo real,thanks às capacidades de raciocínio avançado do Gemini. É o item que sustenta representar um objeto específico sem desenhá-lo do nada.
- Base natively multimodal: A página afirma que os Gemini Image models são "natively multimodal" e respondem de forma eficaz e eficiente até aos prompts mais detalhados, o que explica por que instrução longa e refinada é o caminho esperado, não exceção.

Fonte: <https://deepmind.google/models/nano-banana>

## Texto legível e conhecimento de mundo: o que a página do modelo Flash destaca

A página do modelo Flash traz dois blocos que interessam diretamente a quem produz material de venda e material explicativo. O primeiro é o texto dentro da imagem, historicamente o calcanhar de aquiles dos geradores.

O segundo é o uso de conhecimento de mundo com informação em tempo real. Aqui vale atenção fina de attributedição: no texto da página, esse bloco está descrito para o Nano Banana 2, não para o 2.1, e ele muda o tipo de conferência que você precisa fazer antes de publicar.

O motivo pelo qual essa distinção importa é prático. Quando o modelo busca informação e imagens na web para montar um infográfico ou transformar anotações em diagrama, o resultado pode estar visualmente correto e factualmente torto. A máscara e a consistência resolvem estética; conteúdo representado continua sendo responsabilidade de quem revisa.

- "Generate precise text": renderizar texto legível diretamente na imagem, brincando com fontes, estilos e tamanhos, para criar cartões de cumprimento, mockups de marketing e pôsteres com palavras. É o recurso que mais reduz retrabalho em peça de campanha, porque texto torto obriga a refazer a arte inteira.
- "Apply real-world knowledge", descrito para o Nano Banana 2: o modelo usa a base de conhecimento do Gemini junto com informações e imagens em tempo real da busca web para gerar representações mais precisas de assuntos específicos, criar infográficos ou transformar anotações em diagramas.
- Organização da vitrine: A mesma página traz um bloco "Improved visual quality" repetido ao longo dos exemplos, o que mostra como a demonstração está fatiada por tipo de melhoria, e não por tipo de cliente ou de tarefa.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## Como escrever um prompt que segura o resultado

A orientação oficial é direta: "Use detailed prompts to take more control over the images you generate." A página sugere pensar no que você quer ver, os personagens, o cenário e a sensação geral, e afirma que quanto mais detalhe você acrescentar, mais perto da imagem imaginada o resultado vai chegar. Ou seja, controle é proporcional à especificidade, e o modelo não adivinha o que ficou de fora.

Os prompts publicados como exemplo deixam visível o nível de detalhe que a empresa considera produtivo. Eles nomeiam o estilo ("Neo-Swiss brutalist", "Cinematic 1970s travel poster"), a paleta com cores específicas, o comportamento tipográfico, o que aparece em cada bloco da composição, a proporção final e até o tipo de textura desejada, como granulado de filme. Os pedidos são briefings completos em parágrafo único, e não pedidos curtos.

Um padrão que aparece nos exemplos e vale copiar como método são as restrições explícitas. Instruções do tipo "no device frame", "no meta-labels" e "no placeholder text" servem para impedir que o modelo preencha lacuna com um recurso de layout que você não quer. Negativa bem escrita economiza mais rodadas do que adjetivo positivo.

Exemplo: Imagine que você precisa de uma sequência de capa para um produto só. Em vez de pedir "foto do produto em estilo editorial", descreva o suporte onde ele apoia, o tipo de luz, a paleta de fundo, o ângulo da câmera, o que deve continuar idêntico entre as cenas e o que é proibido aparecer, moldura, sombra falsa, texto de placeholder. É o mesmo esqueleto dos exemplos oficiais, aplicado ao seu material.

A armadilha é tratar prompt longo como garantia. Os exemplos da vitrine foram produzidos pela empresa, com os assets e o recorte que ela escolheu, e servem para mostrar o comportamento possível, não o resultado médio do seu arquivo de fotos.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## Prompt pronto copiado da página oficial

O bloco abaixo é um dos prompts de exemplo que a página do produto publica, copiado exatamente como aparece, sem tradução e sem ajuste. Ele é interessante como treino porque pede quatro coisas de uma vez: isolar o objeto por máscara, mudar só o ambiente, preservar tamanho e posição do objeto e gerar cinco variações em proporção 16:9, cada uma em chamada separada, uma de cada vez.

Use-o com um esboço ou imagem que tenha um objeto bem delimitado. O resultado esperado é ver o mesmo objeto, no mesmo lugar do quadro e com as mesmas dimensões, aparecendo em ambientes distintos, o que é a assinatura de uma edição por máscara que respeitou a região não marcada.

Se as cinco variações vierem com o objeto deformado ou reposicionado, revise primeiro o recorte da máscara: feche melhor a região marcada e repita antes de trocar de prompt. A falha também pode ser do modelo, porque edição por máscara às vezes deixa artefatos.

```
mask the object inside the sketch and place in a completely different environment but don't change the size and position of the object itself, create 5 of these each 16:9, each it's own server call, one at a time
```

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## Por onde acessar e por onde construir

A página oficial separa explicitamente o caminho de teste do caminho de construção. Para experimentar, o Nano Banana 2.1 pode ser testado no Gemini e no Google AI Studio, e a mesma lógica de entrada aparece nos demais modelos da linha. Para encaixar o modelo num sistema que já existe, a porta citada é a Gemini API.

Essa separação é a primeira decisão de quem vai usar a família em trabalho: o navegador serve para validar resultado, a API serve para escalar resultado. São fases diferentes, com critérios diferentes, e pular da primeira para a segunda sem medir é o erro mais comum de quem compra promessa de vitrine.

- Gemini: Entrada de teste com o botão "Try in Gemini", descrito na página da família como o caminho para "supercharge your creativity and productivity". É onde se faz o teste rápido de sujeito e de máscara.
- Google AI Studio: Indicado na página oficial como "the fastest path from prompt to production", com entrada de teste própria. É o endereço citado para sair do primeiro prompt e ir em direção à produção.
- Google Pics: Listado na página da família como produto para "create and refine images using Google's most advanced AI", com foco em criar e refinar imagem.
- Gemini API: Apontada como o caminho para "get started building with cutting-edge AI models". É a porta para integrar geração e edição de imagem dentro de um sistema existente, em vez de trabalhar mão a mão.
- Gemini platform: Descrita como o ambiente para "build, deploy, and govern enterprise-ready AI agents and apps", ou seja, o nível de implantação e governança quando o uso é corporativo.
- Opções de construção por modelo: A página traz "Build with Nano Banana", "Build with Nano Banana 3", "Build with Nano Banana 2.1" e "Build with Nano Banana 2 Lite", o que confirma que a escolha do modelo é feita no momento de construir, não depois.

Fonte: <https://deepmind.google/models/nano-banana>

## O que muda para quem entrega imagem em escala

Imagine que você produz as cenas de um único produto para um catálogo: o mesmo objeto, fundos diferentes, luz coerente, proporção padronizada. No fluxo antigo, cada variação nova era uma regeneração completa, e você aceitava que o produto mudasse um pouco em cada uma, depois corrigia no editor, uma a uma.

Com consistência de sujeito, manter o mesmo produto de uma cena para outra deixa de depender só da sorte e vira proposta do modelo. Com edição por máscara, a variação de fundo vira operação localizada: você marca a área de cenário e pede que o objeto fique como está, incluindo tamanho e posição, como faz o exemplo publicado na vitrine. A unidade de trabalho muda de imagem inteira para região.

A escolha de modelo passa a ser decisão de projeto, não de humor. O Nano Banana 3 entra quando a exigência é precisão visual, o 2.1 quando o trabalho é série com sujeito recorrente e prazo, e o 2 Lite quando o volume de tentativas manda e o critério é o de menor custo da linha, na descrição da própria Google.

Para quem vende serviço de imagem, a mudança é de compromisso contratual: sequência deixa de ser lote com alto descarte e passa a ser ajuste fino sobre poucas aprovações. É exatamente aí que a máscara economiza relógio, porque o que se refaz é pedaço, não peça. Antes de prometer isso a um cliente, no entanto, é preciso converter a promessa em número seu, e é o que o teste da próxima seção faz.

O recorte importa: Essa mudança vale para trabalho de série com sujeito repetido, que é o caso de catálogo, embalagem e sequência. Quem faz imagem isolada e autoral não recebe benefício relevante da consistência de sujeito, porque não tem segunda cena para comparar.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## Os números e o que cada um significa

Os números que circulam neste assunto são poucos e quase todos relativos, o que exige leitura cuidadosa. Custo e velocidade, na página oficial, são afirmados como comparação interna da própria linha, não como medida absoluta, e os exemplos de imagem vêm da vitrine do fabricante.

- Dez cenas: É o tamanho da amostra do teste proposto abaixo, não um número do produto. Serve para calcular uma taxa de aprovação própria; não autoriza concluir nada sobre o desempenho médio do modelo em outro tipo de material.
- Cinco imagens em 16:9: é o que o prompt de exemplo publicado na página pede, cinco variações, cada uma em chamada própria, uma de cada vez. Não é limite do modelo nem configuração obrigatória para o seu trabalho.
- Três modelos na família: Nano Banana 3, Nano Banana 2.1 e Nano Banana 2 Lite. São três papéis declarados, precisão, consistência com velocidade e menor custo, não três versões do mesmo produto em sequência.
- Cinco seções na página do produto: "What's new", "Capabilities", "Showcase", "Performance" e "Safety". A existência de Performance e Safety como seções próprias indica onde procurar a afirmação de desempenho e a de segurança em vez de inferi-las pela galeria.
- Proporção 16:9 e 9:16: são os enquadramentos que aparecem nos prompts de exemplo da vitrine. Definem recorte da imagem, não qualidade, e não significam que outro formato esteja indisponível.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## O que fazer hoje

O objetivo do dia é sair com um número seu, a taxa de aprovação das suas imagens, e não com a impressão de que a vitrine é bonita. Os passos abaixo usam só o que a página oficial descreve como disponível.

Anote o resultado do teste em algum lugar. Sem registro, a impressão substitui a medição, e é a impressão que costuma virar prazo prometido a cliente.

1. Escolha uma foto sua ou do seu produto e abra o Nano Banana 2.1 no Gemini ou no Google AI Studio, pelas entradas "Try in Gemini" e "Try in Google AI Studio" da página do produto. Resultado esperado: você está diante de um campo de prompt com a sua imagem carregada como referência.
2. Peça dez cenas com o mesmo sujeito, variando cenário, luz e ângulo, sem variar a identidade do personagem ou do produto. Resultado esperado: dez imagens em que o sujeito deveria ser reconhecível como o mesmo.
3. Conte quantas dessas dez você usaria sem retocar nada e registre como taxa. Resultado esperado: um número seu, que é o limite real antes de prometer entrega de imagem em escala para um cliente.
4. Se a taxa vier alta, reposicione o catálogo: ele deixa de ser lote e vira ajuste fino, o cenário em que editar por máscara economiza tempo, porque o pedido de mudança vale só para a área marcada. Resultado esperado: retrabalho concentrado em regiões, não em peças.
5. Se a taxa vier baixa, repita o teste com prompt mais detalhado antes de trocar de modelo, seguindo a orientação oficial de que mais detalhe aproxima o resultado do que foi imaginado, e adicionando restrições explícitas ao que não deve aparecer. Resultado esperado: distinguir falha de descrição de falha do modelo.
6. Para levar o resultado para dentro de um sistema, use a Gemini API, com a entrada "Build with Nano Banana 2.1" na página da família. Resultado esperado: um caminho de integração separado do teste manual, com o Google AI Studio como rota descrita da prompt à produção.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## O que conferir antes de confiar no que a vitrine mostra

Há três pontos em que leitura apressada da página leva a uma conclusão que ela não sustenta: a origem da comparação, o alcance das frases de custo e velocidade e a natureza dos exemplos publicados.

Revisão humana continua obrigatória no conteúdo, não no acabamento. Onde o modelo usa conhecimento de mundo e informação em tempo real da busca para montar infográfico ou diagrama, a conferência é de fato representado, e nenhuma melhoria de design substitui essa checagem.

- Origem da comparação: Quem afirma que o 2.1 supera os Nano Banana anteriores é a própria página do Google DeepMind, que também é a fonte dos exemplos de imagem. É declaração do fabricante sobre o próprio produto, então o teste decisivo é com as suas imagens, não com a vitrine.
- Alcance do superlativo: "our best and most precise image model yet" se refere à família Nano Banana até aqui. Não autoriza concluir nada sobre modelos de outras empresas.
- Custo relativo: "at our lowest cost yet" descreve o menor custo da própria linha até agora. Não é preço por imagem e não permite montar planilha de custo sem consultar as condições de uso da API.
- Velocidade como perfil: "Flash-level speed" e "with speed" descrevem o posicionamento do modelo, não uma medição. Confira o tempo real do seu fluxo de chamadas antes de prometer prazo.
- Seções separadas: A página mantém "Performance" e "Safety" como seções próprias, ao lado de "What's new", "Capabilities" e "Showcase". Leia a afirmação de desempenho na seção de performance em vez de deduzir desempenho pela galeria de exemplos.
- Requisito de teste: A consistência de sujeito só é demonstrável em série. Uma imagem isolada não prova nada sobre o comportamento entre cenas, então teste com dez cenas do mesmo sujeito, não com uma cena difícil.
- Revisão de conteúdo: Nos casos de infográfico e diagrama, em que o modelo combina a base de conhecimento do Gemini com informação e imagens em tempo real da busca, confira dados, rótulos e texto gerado dentro da imagem antes de publicar.

Fonte: <https://deepmind.google/models/nano-banana/flash/>

## Glossário

- Nano Banana: Nome da família de modelos de gerar e editar imagem do Google DeepMind, construída sobre o Gemini.
- Consistência de sujeito: Capacidade de o modelo repetir o mesmo rosto, a mesma roupa e o mesmo produto de uma cena para outra, sem mudar a identidade a cada geração.
- Edição por máscara (mask-based editing): Marcar só a região que se quer trocar, com a proposta de manter o restante da imagem, em vez de regenerar a cena inteira.
- Ajuste fino: Trabalhar refinando poucos resultados já aprovados, em contraposição a gerar um lote grande e aceitar descarte.
- Prompt: O texto que descreve a imagem desejada e as restrições do resultado; é a instrução que o modelo recebe.
- Multimodal: Que aceita e combina mais de um tipo de entrada, como imagem e texto. A página afirma que os Gemini Image models são "natively multimodal".
- API (Gemini API): Interface de programação para chamar o modelo dentro de um sistema seu; é a porta citada para começar a construir.
- Google AI Studio: Ambiente citado na página oficial como "the fastest path from prompt to production".
- Showcase: Vitrine de exemplos de imagem e de prompts publicada na própria página do produto.
- Performance e Safety: Seções próprias da página do produto, onde a empresa separa a discussão de desempenho da discussão de segurança.
- Proporção 16:9 e 9:16: relação entre largura e altura da imagem; 16:9 é orientação horizontal e 9:16 é vertical.
- Infográfico: Imagem que organiza informação em blocos visuais, citado como um dos usos do conhecimento de mundo com busca na web.
- Taxa de aprovação: Quantidade de imagens geradas que você usaria sem retocar, medida sobre um teste seu, usada como limite real para prometer entrega.

Fonte: <https://deepmind.google/models/nano-banana>

## Para onde ir depois

Depois do primeiro teste, o caminho natural é sair da comparação intuitiva e entrar em decisões documentadas: qual modelo serve a qual tarefa, como descrever a cena com o nível de detalhe que a linha espera e onde estão as informações de desempenho e segurança do produto.

A sequência abaixo parte do que já está publicado na página oficial e no guia de prompts citado nela, sem exigir nada além do que os próprios modelos oferecem.

- Abra deepmind.google/models/nano-banana e leia os três cartões da família lado a lado, escrevendo em uma linha qual papel, precisão, consistência com velocidade ou menor custo, domina o seu próximo trabalho.
- Consulte o guia de prompts citado nas páginas, pelos botões "View prompt guide" e "Learn how to prompt", e reescreva o seu prompt de catálogo no nível de detalhe dos exemplos publicados.
- Rode o teste das dez cenas com uma segunda foto, de tipo diferente, por exemplo uma pessoa e um produto, e compare as duas taxas de aprovação em vez de generalizar a partir de uma só.
- Abra as seções "Performance" e "Safety" da página do produto e anote o que interessa ao seu caso de uso antes de definir padrão de entrega.
- Compare os dois destinos de construção: O Google AI Studio, indicado como caminho mais curto do prompt à produção, e a Gemini API, para encaixar num sistema que já existe.
- Treine a máscara: Pegue uma imagem que passou no seu teste e troque apenas o fundo, preservando tamanho e posição do objeto, para sentir o limite entre o que o modelo mantém e o que ele reinterpreta.
- Para uso com governança corporativa, avalie a Gemini platform, descrita como ambiente para construir, implantar e governar agentes e apps empresariais.

Fonte: <https://deepmind.google/models/nano-banana>

## Além do vídeo

- Bloco "Explore the latest" da página do modelo Flash: "Powerful image generation, advanced intelligence, and enhanced creative precision, with the speed you expect from Flash."
- Frase de apresentação da família: "The Nano Banana model uses deep language understanding to capture the nuance of your prompts, bridging the gap between what you say and what you imagine."
- Prompt de exemplo publicado sob o rótulo "Subject consistency": "i want a high-end editorial fashion shot with all these models posing together in abstract colorful set, dramatic composition, some models are far and some are close. Choose a theme".
- Os dois prompts de lançamento exibidos sob "Introducing Nano Banana 2.1", o pôster esportivo "Neo-Swiss brutalist technical outdoor sports poster" e o "Cinematic 1970s travel poster", ambos com especificação completa de tipografia, paleta e proporção.
- Nano Banana 3 listado com entrada própria de teste, "Try in Gemini", e de construção, "Build with Nano Banana 3", na página da família.
- A vitrine do modelo Flash repete o rótulo "Improved visual quality" sobre uma série de exemplos de naturezas muito diferentes, de macro de inseto a retrato cinematográfico e cena alpina.
