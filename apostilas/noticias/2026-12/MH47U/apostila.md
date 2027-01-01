# GPT-Ada: você mexe na câmera sem desfazer o cenário

_2026-12-31 · noticia_

O GPT-Ada, modelo da OpenAI que escreve código e opera ferramentas profissionais de 3D, está em preview limitado; a pesquisa Animating worlds, publicada pela empresa, traz um filme de abertura e cinco estudos de animação. Esta apostila explica o que cada cena simula, o que significam os números divulgados, 9 milhões de células de grade, mais de 12 milhões de trajetórias de luz, resolução de 0,14 milímetro, e como o mundo 3D de um dos filmes virou um jogo jogável. Você vai entender por que cenário, materiais e filme aparecem separados, com arquivos distintos para físico, câmera e material, e como a OpenAI descreve o fluxo de trabalho por conversa e ajuste manual. Depois de ler, você sabe ler um anúncio desses em termos de produção: onde está o cálculo, onde está o material, onde está a câmera, e como aplicar essa organização ao seu próprio projeto de vídeo.

## O fato

Em 21 de dezembro de 2026 a OpenAI registrou na sua lista de publicações o documento Addendum to GPT-6.3 Astra System Card: GPT-Ada, com a informação de que oferece o modelo pela OpenAI e pelos parceiros de nuvem em um preview limitado, somente por convite, para um grupo seleto de empresas de confiança. No mesmo dia saiu The next generation of game development, página em que a empresa afirma ter usado o GPT-Ada para construir dois jogos em duas semanas. O estudo de animação apareceu em 23 de dezembro, listado como Research sob o título Animating worlds, com o subtítulo "A deeper preview of how artists can use AI to create and refine fully editable animations".

O conteúdo divulgado é um filme de abertura e cinco estudos de animação, cada um com um pedido em texto, trechos de código por elemento da cena e a imagem final apresentada ao lado da malha 3D. A OpenAI publica números de simulação para três dessas cenas e descreve o modelo como um dos primeiros do programa OpenAI Voyager, que dá acesso antecipado às capacidades mais avançadas a empresas e organizações de pesquisa selecionadas.

A página abre com o aviso de que o que se vê foi criado por humanos usando um dos modelos Voyager, e o texto atribui a animação a artistas trabalhando com o modelo. A prévia é apresentada como pesquisa em continuidade, parte de um trabalho com parceiros do Voyager, e a empresa declara querer entender como essas capacidades ajudam artistas individuais e equipes pequenas.

Fonte: <https://openai.com/index/animating-worlds>

## Por que isso importa: cada parte da cena tem seu arquivo

A parte do anúncio que atravessa o assunto é a organização do trabalho. A OpenAI descreve o GPT-Ada como um modelo que escreve código e usa ferramentas profissionais de 3D para criar personagens, ambientes e movimentos de câmera, e afirma que, como o artista edita cada um desses elementos de forma independente, ele pode revisar decisões criativas ao longo da produção, experimentar direções diferentes e preservar o detalhe de cena que quer manter.

Na página, essa separação aparece escrita nos rótulos: Scene, Materials e Film se repetem sob cada estudo, e cada elemento tem arquivo próprio. A cena do corrimão gelado expõe o handrail em rail.cpp, a plataforma em station.cpp, a parede de gelo em ice.cpp e a câmera em camera.py. O mesmo padrão se repete nas outras cenas, com costume.py para o tecido, macro.py e skin.py para a folha e a gota, collar.py para a mecânica, production.py para a atmosfera.

A razão técnica está no parágrafo "From code to screen": construir um mundo animado exige raciocinar sobre como os objetos se movem, como a luz interage com materiais diferentes e como uma mudança em uma parte da cena afeta tudo em volta, e a empresa afirma que seus modelos usam código para simular essas interações. Código intermediário é o que torna a cena reeditável: o resultado visual é consequência de um programa, e programa tem endereços.

O modo de ver isso na página está instruído no próprio texto: "Use the arrow keys to choose a film, then press Enter to compare the render and mesh". Render é a imagem final, malha é a geometria que sustenta a cena. Colocar os dois lado a lado mostra onde o visual depende de cálculo e onde depende apenas de material e luz.

O trecho de câmera de uma das cenas publicadas ilustra o nível de detalhe exposto, com lente, abertura e foco calculados por tempo:

```
196 lens = zoom_at ( t) * breathing
200 return Camera ( track ( t) , rotation ,
201 lens=lens , aperture = lens/5. , inv_focus=focus)
```

Fonte: <https://openai.com/index/animating-worlds>

## O GPT-Ada e o programa OpenAI Voyager

O Voyager é o canal de acesso antecipado da OpenAI: pela página da empresa, select companies and research organizations recebem antes as capacidades mais avançadas. O GPT-Ada é um dos primeiros modelos do programa, descrito como capaz de escrever código e usar ferramentas profissionais de 3D para montar os personagens, os ambientes e os movimentos de câmera de um filme de animação.

A página de jogos acrescenta um detalhe de posicionamento: o GPT-Ada é apresentado como o primeiro modelo disponibilizado pelo Voyager, capaz de criar mundos 3D cada vez mais realistas e totalmente editáveis, cuidando de boa parte do trabalho técnico enquanto o artista mantém controle preciso sobre itens como o jeito que um personagem se move e a forma como a luz cai num ambiente.

A condição comercial está no registro de 21 de dezembro: preview limitado, somente por convite, para um grupo seleto de empresas de confiança, com o modelo saindo pela OpenAI e pelos parceiros de nuvem. Para quem trabalha com animação e cinema, a página de pesquisa mantém um convite de contato aberto a artistas e estúdios interessados em explorar como os modelos mais recentes podem apoiar esse trabalho.

O programa também aparece como via de mão dupla. A empresa diz continuar o trabalho com parceiros interessados em explorar e moldar essas capacidades, o que coloca os estúdios dentro do desenho da ferramenta, e não apenas na fila de espera dela.

Fonte: <https://openai.com/index/animating-worlds>

## As cinco cenas e os pedidos que as geraram

A OpenAI publicou um filme de abertura e cinco estudos, e afirma que cada estudo explora um aspecto diferente do processo criativo: construção de ambientes detalhados, animação de personagens, experimentação de composição, luz e movimento de câmera. Cada estudo começa com uma frase de direção, o que torna o pacote uma boa demonstração de até onde vai um pedido curto.

As direções publicadas, copiadas como aparecem, são o ponto de partida para entender o que cada cena testa.

- Cachecol, "Carry a red scarf from a market stall to a mountain goat's horns.": física de tecido em travessia contínua, com o instante em que o cachecol prende nos chifres resolvido dentro da mesma simulação.
- Cidade sob o gelo, "Follow a handrail down to a city beneath the ice.": ambiente, corrimão, plataforma, material do gelo e câmera, além da simulação de correntes submarinas em torno do elevador.
- Gota de orvalho, "Start with a drop of dew and pull back to reveal a city in the clouds.": escala extrema no começo e abertura para um cenário inteiro, com foco tratado em arquivo próprio.
- Ninho na máquina, "Give two birds a place to nest inside a rusting machine.": materiais simulados, com quatro tipos de fibra e carcaça metálica detalhada.
- Estação em Júpiter, "Send a space station falling through Jupiter's clouds.": luz de relâmpago sobre nuvens, queda e rotação de um componente solto.

Fonte: <https://openai.com/index/animating-worlds>

## O cachecol: um cálculo contínuo

A OpenAI descreve a cena assim: "GPT-Ada choreographed the forces acting on the scarf, and the physics simulation worked out how the fabric would respond throughout its journey", e acrescenta que até o momento em que o tecido prende nos chifres da cabra acontece dentro dessa mesma simulação contínua. O resultado relevante aqui é temporal: o clímax da cena é consequência do cálculo, e não um quadro colado depois.

Para produção, a diferença aparece no custo de uma mudança. Quando o instante dramático emerge de uma simulação que já cobre o caminho inteiro, mexer na câmera ou no material não obriga a refazer o trajeto do tecido, e refazer o trajeto não apaga as escolhas de cenário.

O trecho publicado mostra a função de desenho recebendo as posições do tecido ao longo do tempo, calculando normais e entregando a malha com material e coordenadas de textura. Repare que a geometria é resolvida em função de times, o instante da animação, e que a superfície recebe UV, ou seja, o padrão do tecido é tratado como camada separada da forma:

Na mesma cena há arquivo de padrão e arquivo de câmera: o padrão do cachecol aparece num trecho que chama ikat.swatch(), e o enquadramento em shot.py, com funções de boom, cabeça e zoom.

```
26 def draw ( s , times):
27 p , q = map ( cloth , times)
28 n , m = normals ( p) , normals ( q)
29 s .mesh ( p , TRI , mat , end=q , normal=n , normal_end=m , uv=UV)
```

Fonte: <https://openai.com/index/animating-worlds>

## A cidade sob o gelo: 9 milhões de células de grade

![A OpenAI afirma que o modelo simulou correntes submarinas em 9 milhões de células de grade](figuras/06-a-cidade-sob-o-gelo-9-milhoes-de-celulas.png)

_A OpenAI afirma que o modelo simulou correntes submarinas em 9 milhões de células de grade_

Para calcular como as bolhas se movem no rastro do elevador, o GPT-Ada simulou correntes submarinas em 9 milhões de células de grade, segundo a OpenAI. Célula de grade é o pedaço de volume em que a água é cortada para o cálculo: quanto mais fina a divisão, mais detalhe o solver consegue resolver, e mais trabalho de máquina a conta exige.

Esse número mede a resolução da malha usada na simulação de fluido. Ele não informa tempo de cálculo, hardware, custo nem a qualidade final da imagem, e comparar 9 milhões de células entre duas cenas diferentes só faz sentido se os solvers forem comparáveis.

A mesma cena traz dois trabalhos adicionais. O modelo perseguiu como a luz se curva e reflete nas duas superfícies de um vidro de janela, o que é o tipo de detalhe que separa um vidro plausível de um retângulo transparente. E o material do gelo entra como definição explícita no arquivo da cena, com meio interno e shader de parede:

Na cena do gelo, a OpenAI mostra o gelo como material, o corrimão como obstáculo em barreira de entrada e saída, e a estação como montagem de kit com posição e rotação definidas por tradução e rotateZ.

```
15 return scene .add ( Material{
16 .inside = Medium::ice , .shader = Shader::wall
17 });
```

Fonte: <https://openai.com/index/animating-worlds>

## A gota a 0,14 milímetro e o ninho em quatro fibras

Para captar o instante em que a gota se solta, o modelo simulou gravidade e tensão superficial com resolução de 0,14 milímetro, e a OpenAI afirma que o cálculo levou em conta também como o vento afeta a curvatura da folha. Tensão superficial é o efeito que faz a líquida se contrair em bolha em vez de se espalhar, e resolver 0,14 milímetro é a escala em que o pescoço da gota aparece.

Comparado à cena do gelo, o número mostra outro eixo de controle: ali a grandeza é o tamanho do mundo dividido em células; aqui é o menor detalhe que o solver distingue. Nenhum dos dois informa quanto custou rodar a cena.

O ninho vai pelo caminho do material. A OpenAI diz que o modelo visualizou o material de nidificação em quatro tipos de fibra simulada, cada uma com rigidez e resistência ao ar próprias. Nesse desenho, trocar o material muda o comportamento da cena, o que é exatamente a vantagem de manter Materials separado de Scene e de Film.

Os arquivos dessa cena separam carcaça, fixador e gota: a placa da carcaça recebe espessura, arredondamento e passo; o pé recebe torno com arredondamento e 38 segmentos e parafusos de zinco; a gota é posicionada a partir de um vetor e de um passo de 0,001. O trecho abaixo é o do menisco, a superfície curva da gota, montada por tomada de câmera:

Para quem produz, a leitura prática é esta: se o detalhe que você quer está na escala de milímetros, a resolução da simulação é o parâmetro a discutir; se o detalhe está na aparência do material, é a biblioteca de fibras e rigidez que precisa ser separada.

```
202 M = poise .matrix ( poise .times)
203 for i , s in enumerate ( take):
204 s .place ( B , f'meniscus{i}' , M , poise .times)
```

Fonte: <https://openai.com/index/animating-worlds>

## Júpiter: mais de 12 milhões de trajetórias de luz

Para o relâmpago iluminar as nuvens, a OpenAI afirma que o GPT-Ada calculou mais de 12 milhões de trajetórias de luz simuladas. Uma trajetória de luz é um caminho que o renderizador persegue, da fonte até o olho da câmera, com ricochetes pelo meio; o volume de trajetórias é o que reduz o ruído da imagem, especialmente em cena escura com fonte pontual como um raio.

O valor vem escrito como mínimo, "more than 12 million", e não como contagem fechada. Ele descreve o esforço de cálculo de luz daquela cena, não o custo em dinheiro nem o tempo de render, e não é comparável diretamente às 9 milhões de células da cena do gelo, que são outra grandeza: volume de fluido, não caminhos de luz.

A queda da vela da estação vem do mesmo tipo de raciocínio. A OpenAI diz que o modelo calculou a velocidade e o giro da vela no instante em que ela se soltou e simulou como ela tombaria, de modo que velocidade, giro e queda resultam de uma conta só. O trecho publicado monta a estação por partes, com anel da roda, rotor do cubo, raios curvados e três velas posicionadas por intervalo de tempo:

A atmosfera é tratada como outro módulo: a página mostra a criação do planeta a partir de dispositivo, qualidade de bake e paletas de ar e pigmentos, separando o céu da mecânica da estação.

```
35 b = Builder ( stock)
36 b .install ( wheel .ring)
37 self .hoop = b .group ( )
```

Fonte: <https://openai.com/index/animating-worlds>

## Som que segue a física do movimento

A OpenAI estende o mesmo raciocínio ao áudio: a capacidade de raciocinar sobre o que acontece na cena chega ao som, ajudando a casar efeitos com a ação da tela, até o tempo e a física de cada movimento. O artista testa sons por instrução em texto e depois ajusta detalhe por detalhe à mão.

A página apresenta uma linha do tempo de áudio com trilhas separadas e nomeadas, cobrindo a cena inteira: vão do zumbido do trilho e da mola do bonde à risada da menina, passando por bolhas de mergulhador, vidro rangendo, latão molhado e chamadas de reef. Cada nome é selecionável, com solo para acompanhar uma faixa.

O ponto didático é a granularidade. Quando o áudio chega em trilhas nomeadas, o ajuste fino continua manual e localizado: você sabe qual camada está ouvindo e qual está mexendo, em vez de lidar com um mix único já fechado.

Fonte: <https://openai.com/index/animating-worlds>

## Ajuste por conversa: os 11 refinamentos da cena do dinossauro

A OpenAI descreve o fluxo como ida e volta: o artista entra com seus designs visuais, descreve o que tem em mente, revisa os resultados e refina detalhes individuais por instruções de seguimiento, podendo continuar refinando a mesma cena pela conversa ou assumir a edição à mão.

O exemplo publicado pede que o modelo imagine o mundo do ponto de vista de um dinossauro e segue com mudanças de luz, clima, ângulo de câmera e aparência do bicho. A página apresenta a sequência numerada, o que funciona como roteiro de iteração: cada passo é uma frase curta, aplicada sobre o resultado anterior.

As onze variações listadas, na ordem, mostram o tipo de coisa que dá para ajustar sem refazer a cena:

- 01: Sunset, luz do vale ao pôr do sol.
- 02: Trees, preenchimento do vale com árvores.
- 03: Rain, entrada de tempestade.
- 04: Red dust, poeira vermelha atravessando as dunas.
- 05: Snow and feathers, neve e crista emplumada.
- 06: Copper spines, espinhos de cobre na crista.
- 07: Three horns, três chifres.
- 08: Horn and frill, um chifre curvo e gola.
- 09: Blue markings, marcações azuis.
- 10: Eye close-up, aproximação no olho.
- 11: Metal armor, dinossauro mecânico, com armadura.

Fonte: <https://openai.com/index/animating-worlds>

## Dois jogos em duas semanas

Na página de 21 de dezembro sobre desenvolvimento de jogos, a OpenAI afirma que usou o GPT-Ada para construir dois jogos em duas semanas. O primeiro é CRITTERZ, adaptação do mundo do curta de animação homônimo, feita com os cineastas da Native Foreign e da Amersia, a partir de material filmado e concept art da produção; o segundo, Bite Size Town, foi criado do zero em Unreal Engine 5,9 por uma equipe pequena da OpenAI, com apoio de especialistas da Epic Games.

No CRITTERZ, a empresa descreve o processo de levar a personagem Skye para um mundo explorável: a partir de clipes e concept art 2D, o modelo teria identificado o tempo dos movimentos e as sutilezas dos gestos e gerado geometria, texturas, materiais e animações da personagem jogável, incluindo situações que não existem no filme. A equipe também usou Codex para montar uma ferramenta própria, o Character Studio, que permite ajustar sobrancelhas, pálpebras e boca separadamente, além de outra ferramenta para plotar a aventura num mapa 3D, posicionar personagens, escrever diálogos e traçar a rota entre desafios. A OpenAI afirma que, uma hora depois de fornecer o mapa e os detalhes, já estava jogando a missão.

Bite Size Town é o caso de escala de produção. A primeira semana foi tratada como game jam, com ideias e concept art inicial feitas com ChatGPT Images 2.6, e a equipe afirma ter testado dezenas de protótipos no tempo de uma tarde. Num exemplo detalhado, o modelo criou um pato de madeira a partir de referências, com 16 fragmentos maiores e 37 menores, mapeou o veio da madeira de um caco ao outro, montou tudo em Geometry Collection para o sistema Chaos Physics do Unreal Engine e animou a mordida, a OpenAI compara esse resultado a um trabalho que ordinarily levaria dias a um artista, e diz que levou quatro horas. A mesma técnica foi aplicada a cerca de 600 objetos adicionais no jogo.

Os dois títulos estão para download em Mac e Windows como prévia de pesquisa. O arquivo de CRITTERZ tem cerca de 1,8 GB, e Bite Size Town é esperado funcionar em Windows 11 e macOS 14 ou posterior.

Fonte: <https://openai.com/index/next-generation-game-development/>

## Os números

Cada valor publicado mede uma coisa diferente, e nenhum deles mede custo ou tempo de produção. Eles servem para dimensionar o tipo de controle que a OpenAI está mostrando, não para comparar com outra ferramenta.

- 9 milhões de células de grade: quantidade de divisões do volume de água na simulação de correntes submarinas da cena do gelo, usada para calcular como as bolhas se movem no rastro do elevador. É resolução de malha, não custo nem tempo.
- Mais de 12 milhões de trajetórias de luz simuladas: caminhos de luz calculados para renderizar o relâmpago iluminando as nuvens de Júpiter. O texto da fonte traz o valor como mínimo, então a contagem real não está fechada.
- 0,14 milímetro: resolução da simulação de gravidade e tensão superficial no instante em que a gota se solta da folha, com o vento entrando na mesma conta. É o menor detalhe resolvido, medido em milímetros.
- Quatro tipos de fibra simulada: variedades de material usadas no ninho da cena da máquina enferrujada, cada uma com rigidez e resistência ao ar próprias.
- Onze variações numeradas: Passos de refinamento da cena do dinossauro, de "01: Sunset" a "11: Metal armor", mostrando a iteração por conversa.
- Dois jogos em duas semanas: quantidade de protótipos de jogo construídos pela OpenAI com o GPT-Ada, um adaptado de filme e outro original, conforme a página de 21 de dezembro.
- Cerca de 1,8 GB: tamanho aproximado do arquivo de download de CRITTERZ, prévia de pesquisa com desempenho variável.
- Quatro horas e 600 objetos: tempo que a OpenAI atribui à criação e animação de um objeto quebradiço detalhado, com 16 fragmentos maiores e 37 menores, e quantidade aproximada de outros objetos no jogo de Bite Size Town com o mesmo tratamento de fratura.

Fonte: <https://openai.com/index/animating-worlds>

## A fila de lançamentos até o GPT-Ada

A lista de publicações da OpenAI mostra o GPT-Ada entrando numa sequência curta de anúncios de capacidades específicas, e o documento que o apresenta é um adendo a uma ficha técnica já publicada. A ordem ajuda a entender o ritmo da linha Astra.

Leia a sequência como trilha de posicionamento: modelos apresentados por domínio de trabalho, silício, biologia estrutural, depois animação e jogos, e publicados no intervalo de pouco mais de um mês.

- 18 de novembro de 2026, Advancing chip design with OpenAI models: a empresa descreve otimização de circuitos e progresso no desenho assistido de chips com o GPT-6 Astra.
- 10 de dezembro de 2026, Reconstructing molecular structures with AI: a OpenAI e a Ligo Biosciences construíram o CryoAnalysisBench para testar IA em 100 tarefas de microscopia crioeletrônica, e a empresa afirma que o GPT-6.2 Astra igualou resultados de especialistas em algumas estruturas moleculares mais simples.
- 11 de dezembro de 2026, GPT-6.3 Astra System Card, a ficha pública do modelo, publicada no Deployment Safety Hub da empresa.
- 21 de dezembro de 2026, Addendum to GPT-6.3 Astra System Card: GPT-Ada, dez dias depois da ficha, com a condição de preview limitado por convite.
- 21 de dezembro de 2026, The next generation of game development, com os dois jogos.
- 23 de dezembro de 2026, Animating worlds, listado como Research.

Fonte: <https://openai.com/research/index/publication/>

## O que muda para você

![Um número no meio do vídeo reabre a trilha inteira; em arquivos separados, não.](figuras/14-o-que-muda-para-voce.png)

_Um número no meio do vídeo reabre a trilha inteira; em arquivos separados, não._

A lição transferível está na arquitetura, não no filme. Suponha que você mantém um vídeo de explicação técnica em que a narração, as imagens e os dados aparecem na mesma camada do projeto, um sobre o outro na mesma linha do tempo. Nesse arranjo, trocar um número citado no meio do vídeo obriga a reabrir a trilha inteira, e mudar a música pode arrastar cortes que não deviam mudar.

Imagine agora o formato em Scene, Materials e Film aplicado ao seu trabalho: um arquivo com o roteiro e os textos na tela, um com os cortes e o ritmo, um com as imagens e capturas, um com os dados e gráficos. A cena do ninho mostra a lógica de material separado: quatro fibras, cada uma com rigidez e resistência ao ar próprias, e a OpenAI descreve o comportamento mudando junto com o material, sem tocar no cenário.

Exemplo: O seu vídeo tem uma cena de demonstração de terminal. Com o texto em arquivo próprio, você corrige um comando sem regravar a trilha; com a captação em outro, troca a resolução da imagem sem refazer o roteiro; com os dados num terceiro, atualiza um gráfico sem tocar no corte. É o mesmo princípio que permite à página comparar render e malha: o que você vê e o que sustenta o que você vê ficam separados.

Fonte: <https://openai.com/index/animating-worlds>

## O que fazer hoje

1. Abra o projeto do seu próximo vídeo e marque onde estão as decisões de câmera e onde estão as de texto. Resultado esperado: você consegue apontar os dois conjuntos e dizer se ocupam o mesmo arquivo ou a mesma trilha.
2. Se eles estão juntos, separe em arquivos distintos: roteiro e texto de tela de um lado, cortes do outro, imagens e dados em arquivos próprios. Resultado esperado: você troca um detalhe no fim sem desmontar a produção inteira.
3. Escreva cada cena como uma frase de direção, no formato publicado pela OpenAI, indicando objeto, trajetória e ponto final, como em "Follow a handrail down to a city beneath the ice.". Resultado esperado: um pedido que outra pessoa ou outra ferramenta consegue executar sem explicar de novo.
4. Num software 3D ou de composição que você já use, isole um material e teste trocar apenas ele, mantendo cenário e filme. Resultado esperado: o comportamento da cena muda com o material, e nada fora dele se move.
5. Registre por escrito onde o resultado ficou aquém do pedido. A OpenAI afirma que os animadores que participam da pesquisa mostram onde os modelos são úteis e onde ficam aquém, e esse registro é o que vira critério na próxima tomada.
6. Se você trabalha com animação ou cinema, use o contato aberto na página oficial da OpenAI para artistas e estúdios. Resultado esperado: seu nome entra no radar do programa, o que não é o mesmo que o convite para o preview limitado.

Fonte: <https://openai.com/index/animating-worlds>

## O que conferir

Antes de tratar esses anúncios como produto disponível, vale separar o que está escrito na fonte do que se costuma inferir dela. Três pontos sustentam a maior parte dos erros de leitura nesse assunto: quem pode acessar hoje, o que cada número mede e o que a própria OpenAI ainda descreve como aberto.

- Acesso: O GPT-Ada é oferecido em preview limitado, somente por convite, para um grupo seleto de empresas de confiança, pela OpenAI e pelos parceiros de nuvem. O convite de contato para artistas e estúdios fica na página de pesquisa, e as duas coisas têm públicos diferentes.
- Datas: O anúncio de acesso é de 21 de dezembro e a página Animating worlds aparece listada como pesquisa em 23 de dezembro. Citar uma data como se fosse a outra embaralha produto e pesquisa.
- Números: 9 milhões de células, mais de 12 milhões de trajetórias e 0,14 milímetro são valores publicados pela OpenAI e medem resolução de simulação e volume de cálculo, não tempo de render, custo ou qualidade em relação a outra ferramenta.
- Vídeos: Os estudos aparecem na página com o aviso "The film couldn't load. Loading…", então os detalhes técnicos citados vêm do texto publicado e dos trechos de código, e a comparação visual depende de abrir o arquivo no seu ambiente.
- Jogos: CRITTERZ e Bite Size Town são prévia de pesquisa, com desempenho variável e possibilidade de não rodar em todos os dispositivos; Bite Size Town é esperado funcionar em Windows 11 e macOS 14 ou posterior, dado que vale conferir na sua máquina antes de baixar.
- Escopo: O GPT-Ada é um dos primeiros modelos do Voyager, e a lista de publicações traz outros modelos Astra antes dele, com domínios diferentes. Passar um resultado de uma variante para outra é o erro mais comum nesse assunto.
- Enquadramento: A empresa descreve a prévia como "a deeper preview", uma prévia mais profunda de um trabalho em continuidade, e afirma que os animadores parceiros apontam onde os modelos ajudam e onde ficam aquém.
- Autoria: A página registra que o conteúdo foi criado por humanos usando um dos modelos Voyager, e que o artista revisa e ajusta detalhe por detalhe à mão, o que muda a leitura sobre o que é automatizado e o que é direção.

Fonte: <https://openai.com/research/index/publication/>

## Glossário

- Render: A imagem final gerada a partir da cena, apresentada na página ao lado da malha.
- Malha 3D (mesh): A geometria que sustenta os objetos da cena; na página ela aparece como o outro lado da comparação com o render.
- Célula de grade: O pedaço de volume em que um fluido é dividido para o cálculo da simulação.
- Tensão superficial: O efeito que faz a superfície de um líquido se contrair, mantendo a gota unida até se soltar.
- Trajetória de luz (light path): o caminho perseguido pelo renderizador da fonte de luz até a câmera, com os ricochetes pelo meio.
- Shader: O programa que define como uma superfície reage à luz; a parede de gelo aparece com Shader::wall no trecho publicado.
- Material: O conjunto de propriedades de um objeto, como rigidez e resistência ao ar no caso das fibras simuladas.
- Prompt e follow-up prompt: A instrução em texto dada ao modelo e as instruções de seguimiento usadas para refinar detalhe.
- UV: Coordenada que diz como uma textura se espalha sobre a superfície de uma malha.
- Geometry Collection e Chaos Physics: no Unreal Engine, o agrupamento de fragmentos em blocos maiores e o sistema de física que simula a quebra do objeto.
- Voyager: Programa da OpenAI que dá a empresas e organizações de pesquisa selecionadas acesso antecipado às capacidades mais avançadas.
- Cloud partners: Parceiros de nuvem pelos quais a OpenAI também oferece o modelo.
- System card: A ficha pública de um modelo; o GPT-Ada entra como adendo à do GPT-6.3 Astra.
- Microscopia crioeletrônica: Técnica de imageamento de amostras congeladas, usada na publicação de 10 de dezembro.
- Research preview: Versão de teste de um produto, divulgada como parte de pesquisa, com desempenho variável.

Fonte: <https://openai.com/index/animating-worlds>

## Para onde ir depois

- Leia a página Animating worlds com o teclado indicado no texto, usando as setas para escolher um filme e Enter para comparar render e malha, e anote qual parte da cena muda quando você olha a malha.
- Abra The next generation of game development e compare os dois projetos: o que veio de adaptação de um filme com material de produção existente e o que foi criado do zero em Unreal Engine.
- Consulte a lista de publicações da OpenAI para ver em que ordem saíram GPT-6 Astra, GPT-6.2 Astra, o System Card do GPT-6.3 Astra e o adendo do GPT-Ada.
- Reorganize seu projeto de vídeo em arquivos separados para roteiro, cortes, imagens e dados, e refaça uma cena antiga nesse formato para medir o que muda no tempo de ajuste.
- Se você atua com animação ou cinema, envie contato pela página oficial e prepare um exemplo de cena com direção em uma frase, no formato usado nos estudos publicados.

Fonte: <https://openai.com/index/animating-worlds>

## Além do vídeo

- Os depoimentos assinados na página de jogos, com o executivo da Unity descrevendo a representação de cenas 3D como código intermediário e o da Epic Games falando de escalar experimentos de gameplay em paralelo.
- A pesquisa Staying in the loop, de 18 de dezembro de 2026, que mede a supervisão humana sobre pesquisa de IA mediada por agentes e acompanha as decisões que o Codex toma ao desenhar experimentos.
- O estudo Research acceleration: The jagged frontier, de 18 de novembro de 2026, sobre o ritmo desigual dos agentes de código na pesquisa de IA.
- A publicação de 24 de novembro de 2026 sobre modelos GPT-6 projetando estruturas e sequências de proteínas, com evidência de ligação em cinco alvos em testes de laboratório.
- Os nomes do silício e dos núcleos citados no anúncio de desenho de chips: circuitos usados no Jalapeño silicon e melhorias em projetos de núcleo RISC-V.
- A ferramenta Character Studio, construída com Codex para que artistas ajustem sobrancelhas, pálpebras e boca da personagem Skye de forma independente.
- A lista de trilhas de áudio nomeadas na linha do tempo da página, com seleção individual e solo, como Rail hum, Tram springs, Girl's giggle e Adult diver's bubbles.
- A origem do nome CRITTERZ: o curta da Native Foreign, agora em desenvolvimento como longa-metragem com a Amersia.
- Os primeiros dias de Bite Size Town como game jam, com concept art inicial gerada em ChatGPT Images 2.6 e o conceito de começar pequeno como um grampeador e crescer até a casa caber entre as mandíbulas.
