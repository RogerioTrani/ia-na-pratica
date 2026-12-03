# ViT: a imagem vira sequência de vetores, como as palavras

_2026-12-03 · reportagem_

Esta apostila explica como um LLM multimodal recebe e interpreta uma imagem, do momento em que a foto é enviada até a resposta em texto. Você vai entender por que a imagem é transformada em patches e vetores, por que esses vetores não são legendas legíveis e qual é o papel do vision encoder (ViT) e do conector. Também vai ver como a pergunta e a imagem se encontram na mesma sequência do transformer. Ao final, saberá reconhecer os limites desse processo, como resolução, custo de processamento e erros de contagem e posição, e por que um erro numa foto não significa que o modelo leu uma descrição pronta da cena.

## O contexto

Modelos de linguagem ficaram úteis aprendendo a trabalhar com texto. Eles respondem perguntas, explicam ideias e geram respostas a partir de instruções escritas. Só que muita informação que as pessoas querem entender é visual: documentos com layout, gráficos, fotos, capturas de tela. Além disso, há detalhes numa imagem que são difíceis de descrever com palavras.

Os modelos multimodais estendem a capacidade do LLM para além do texto. Modalidade é, de forma simples, um tipo de informação: texto, imagem ou áudio. Um modelo que trabalha com mais de uma modalidade pode pegar dados de uma imagem e combiná-los com uma pergunta escrita para gerar uma resposta.

Isso não se resolve apenas acrescentando um botão de upload de imagem na interface do chat. O sistema precisa extrair informação útil da imagem e disponibilizá-la para os componentes que processam linguagem. Além disso, o modelo precisa aprender a ligar os dados visuais ao sentido do que foi pedido.

## Como um modelo baseado em transformer processa texto

Um transformer trabalha com representações numéricas. Antes de entender como uma imagem entra no modelo, vale lembrar o que acontece com o texto. Quando você envia um texto, o sistema o divide em pedaços menores chamados tokens. Cada token é convertido em um embedding, que é uma lista de números aprendida pelo modelo.

O transformer recebe essas representações numéricas e processa as relações entre elas. Conforme as representações atravessam a rede, elas mudam de acordo com o contexto. É assim que o modelo constrói uma compreensão contextual da entrada e, no fim, prevê os tokens que formam a resposta.

## Por que o transformer não se limita a palavras

A arquitetura transformer é um tipo de rede neural, e suas operações matemáticas não estão presas a palavras. Se outra informação puder ser representada numa forma numérica adequada, o transformer pode ser treinado para processá-la também. É essa ideia que sustenta os modelos multimodais.

Ter números que representam uma imagem, porém, não dá ao modelo compreensão visual automaticamente. O sistema precisa descobrir quais informações visuais são úteis, conectar essas informações à linguagem e aprender a usar as duas ao responder uma pergunta. Esses são os problemas centrais que a arquitetura e o treino multimodal precisam resolver.

## Da grade de pixels aos patches

Uma imagem digital é uma grade bidimensional de pixels. Cada pixel é formado por valores numéricos que representam sua cor. Esses valores já são números, mas os valores brutos de pixel não são, por si só, representações úteis de objetos, formas ou relações entre elementos da cena.

Por isso, a abordagem comum é dividir a imagem em quadrados pequenos chamados patches. Em vez de tratar cada pixel como uma posição separada, o modelo processa grupos de pixels. Isso reduz o tamanho da sequência e preserva a informação visual local dentro de cada grupo. Os valores de pixel de cada patch passam por uma transformação aprendida, que produz um patch embedding. O resultado é uma sequência de vetores, cada um representando uma região diferente da imagem. Essa é a construção básica de entrada usada por um Vision Transformer (ViT).

## Patch não é objeto nem posição fixa

É fácil confundir um patch com um objeto, mas ele não é. Como as fronteiras dos patches seguem uma grade, um único patch pode conter apenas parte de um objeto ou pedaços de vários objetos. Entender a imagem exige relacionar os patches entre si, porque o sentido de uma região pequena costuma depender do que está ao redor.

O número de patches depende das dimensões da imagem e do tamanho do patch. Patch menor gera mais peças para a mesma imagem. Imagens maiores também geram mais peças quando o tamanho do patch não muda. Exemplo: se você dobra a largura e a altura de uma imagem mantendo o mesmo tamanho de patch, a quantidade de patches fica quatro vezes maior. Antes de fatiar, o sistema pode redimensionar, recortar ou preencher a imagem para atender aos requisitos de processamento. Por isso, as dimensões do arquivo original nem sempre determinam a sequência que o modelo recebe.

## O vision encoder: o papel do ViT

Depois que a imagem está organizada em patches, a próxima etapa é do vision encoder. É uma rede neural que transforma patches em características visuais úteis. Um encoder comum é o Vision Transformer (ViT), que processa os patch embeddings por várias camadas de transformer.

Dentro dessas camadas, o mecanismo de atenção permite que informações de regiões diferentes da imagem se influenciem. Isso importa porque o significado de uma região pequena muitas vezes depende do entorno. Cor e textura locais dão algumas pistas, mas reconhecer estruturas maiores exige combinar evidências de várias regiões.

O encoder também precisa de informação sobre localização. Uma imagem não é apenas um conjunto de fragmentos visuais: a forma como eles estão dispostos também importa. Por isso, o desenho original do ViT combina os patch embeddings com embeddings posicionais antes de passá-los pelas camadas do transformer. Com o avanço do processamento, cada vetor passa a carregar contexto de outras partes da imagem. Ele deixa de representar apenas os pixels que ocupavam aquele patch.

## Por que as features visuais não são legendas

As representações resultantes são chamadas de features visuais. Elas podem carregar informação sobre formas, texturas, identidade de objetos, texto escrito e disposição espacial. Mas essas features não são, em geral, rótulos legíveis. Não existe a exigência de que um vetor signifique "objeto", outro signifique "cor" e outro signifique "posição". A informação fica distribuída por muitos números e muitos vetores.

Por isso, a saída do encoder não pode ser lida como uma descrição escrita da imagem. Ela é uma representação numérica aprendida, da qual o resto do sistema consegue extrair o que for útil para a pergunta.

## O conector: a ponte entre o ViT e o LLM

![Vision encoder, conector e LLM, em pilha, mostrando a ponte entre visão e linguagem.](figuras/08-o-conector-a-ponte-entre-o-vit-e-o-llm.png)

_Vision encoder, conector e LLM, em pilha, mostrando a ponte entre visão e linguagem._

O encoder entrega representações adequadas ao seu próprio processamento, e o LLM espera representações no formato de suas camadas de entrada. Essas representações podem diferir tanto nas dimensões quanto na forma como os valores numéricos estão organizados. O conector é o componente que aprende a fazer essa ponte.

Um conector comum é uma camada de projeção, que transforma cada vetor visual num vetor com as dimensões esperadas pelo LLM. O conector também pode ser uma pequena rede neural, o que permite uma transformação mais flexível. Igualar as dimensões, porém, é só parte do trabalho. A transformação também precisa produzir informação que o LLM consiga usar. O treino ajusta o conector para que suas saídas sejam úteis para gerar a linguagem adequada.

Isso é o que normalmente se quer dizer quando se afirma que a informação visual é mapeada para o espaço de embeddings do modelo de linguagem. Não significa que cada vetor da imagem vira uma palavra, nem que o conector produz uma frase escondida descrevendo a imagem. Alguns conectores preservam o número de vetores visuais; outros combinam ou resumem esses vetores, reduzindo a quantidade de informação que entra no modelo. Assim, o conector afeta tanto a capacidade quanto a eficiência: ele define como a informação visual chega ao modelo de linguagem e quanto dela chega.

## Pergunta e imagem na mesma sequência

Depois que a informação visual está preparada, ela é usada junto com o texto. Numa configuração comum, os embeddings visuais já projetados e os embeddings de texto entram numa mesma sequência do transformer. O modelo analisa as relações entre eles e gera uma resposta baseada nas duas entradas. O texto indica o que você quer saber, e as representações visuais oferecem evidências que ajudam a atender a esse pedido.

Essa é uma visão simplificada de um dos arranjos possíveis. Outras arquiteturas dão acesso à informação visual por meio de mecanismos de atenção adicionais dentro do próprio modelo de linguagem. O princípio útil é que a evidência visual pode participar dos cálculos que produzem a resposta. O modelo não precisa comprimir tudo numa legenda comum antes de responder.

Perguntas diferentes levam o sistema a usar aspectos diferentes da mesma representação visual. Mesmo assim, a resposta ainda é gerada, em geral, um token de texto por vez. O que muda é a informação disponível na hora de prever cada token. Vale notar também o termo "token visual": em muitas configurações, ele se refere a um vetor visual que ocupa uma posição na entrada do modelo. Ele não corresponde a um token do vocabulário de texto. Imagens e frases podem compartilhar partes da mesma maquinaria de cálculo, mas continuam tendo formas de representação diferentes.

## Como o treino liga imagem e linguagem

O treino ensina o sistema a conectar informação visual com linguagem. A arquitetura cria o caminho por onde a informação flui, e o treino define o que o sistema faz com ela. Há vários jeitos de treinar, mas eles atendem a algumas necessidades recorrentes.

A primeira é desenvolver representações visuais úteis. O vision encoder pode aprender com tarefas como reconhecer o conteúdo de uma imagem, reconstruir informação visual faltante ou associar imagens ao texto relevante. A associação entre imagem e texto ensina as representações visuais a capturar informações ligadas a conceitos expressos em linguagem. A segunda é tornar a informação visual útil para os componentes de linguagem. Dados pareados de imagem e texto ajudam nisso: o sistema recebe a informação visual e aprende a produzi-la ou associá-la à linguagem adequada. Quando uma legenda é usada como alvo de treino, os erros do modelo dizem se ele está usando bem a entrada visual. Mas isso não quer dizer que o modelo final precise gerar uma legenda sempre que receber uma imagem. O alvo de treino é uma forma de ensinar comportamento, não necessariamente uma etapa intermediária no uso normal.

A terceira necessidade é ensinar o sistema a seguir pedidos que envolvem imagens. Os dados de treino podem combinar entradas visuais, instruções, perguntas e respostas desejadas. Assim, o modelo aprende a usar a evidência visual para tarefas diferentes, em vez de produzir sempre uma descrição geral.

Receitas de treino diferentes atualizam componentes diferentes. Alguns mantêm componentes pré-treinados congelados, ou seja, seus parâmetros não mudam enquanto outras partes aprendem. Outros atualizam o encoder, o conector e o modelo de linguagem juntos. Um componente congelado continua processando informação; congelar só controla se o treino altera seus parâmetros. Também não existe uma regra universal de que todo sistema multimodal precise treinar primeiro apenas o projetor e depois ajustar tudo. Pré-treino separado, alinhamento em etapas, treino por instruções e treino conjunto são escolhas de projeto que podem ser combinadas de formas diferentes.

## Resolução, detalhe e custo de processamento

Preservar mais detalhe visual normalmente exige mais processamento. A resolução da imagem limita o detalhe que o sistema consegue acessar. Quando você reduz o tamanho da imagem, distinções visuais finas podem desaparecer. Texto pequeno, contornos estreitos e objetos muito próximos ficam mais difíceis de distinguir.

Mais resolução dá ao modelo mais informação, mas também aumenta o volume de cálculo. Se o tamanho do patch permanece fixo e a imagem tem largura e altura dobradas, o número de patches sobe para quatro vezes. O encoder precisa processar uma sequência maior. Se essas representações também entrarem no modelo de linguagem, ele terá mais posições de entrada para processar. Em arquiteturas que colocam os embeddings visuais diretamente na sequência compartilhada, esses embeddings também ocupam espaço na janela de contexto. Isso ajuda a explicar por que conversas com muitas imagens podem exigir mais processamento do que o texto visível sugere.

Não existe uma contagem universal de tokens de imagem. Modelos podem redimensionar imagens, processar vários recortes, combinar características vizinhas ou resumir muitas representações visuais em menos vetores. Tamanho de arquivo também é diferente de custo de processamento visual: comprimir um arquivo de imagem reduz os bytes transferidos, sem reduzir proporcionalmente o número de posições visuais que o modelo processa.

Resolução maior ajuda a preservar evidências, mas não garante interpretação correta. O sistema ainda pode errar em reconhecimento, contagem, relações espaciais ou raciocínio. A qualidade da imagem e as capacidades aprendidas pelo modelo importam juntas.

## Arquiteturas diferentes combinam visão e linguagem em pontos diferentes

A combinação de encoder e conector é comum, mas nem todos os modelos multimodais têm a mesma estrutura. Algumas configurações fazem um processamento visual substancial num encoder dedicado e só depois enviam as características resultantes para a rede de linguagem. Outras permitem que o modelo de linguagem consulte características visuais por meio de cross-attention. Nesse mecanismo, o fluxo de linguagem busca informação num fluxo visual separado. É uma alternativa forte a colocar todos os vetores visuais diretamente na sequência de entrada comum.

Há ainda uma abordagem que representa imagens e texto como tokens e treina um transformer compartilhado para processar sequências mistas desde uma etapa inicial. Essas diferenças costumam ser descritas com os termos early fusion e late fusion. Fusão significa apenas combinar informação de modalidades diferentes. De forma geral, early fusion enfatiza o processamento compartilhado mais cedo no sistema, enquanto late fusion combina as informações depois de um processamento mais separado. Early fusion também não significa que pixels brutos e palavras entrem na mesma rede sem preparo: um tokenizador de imagem ou outra transformação visual ainda pode ser necessário. Há projetos publicados de early fusion que convertem imagens em tokens discretos antes do processamento compartilhado.

Cada uma dessas configurações faz trocas diferentes. Componentes separados facilitam retomar capacidades pré-treinadas. Mais processamento compartilhado pode aproximar mais as modalidades, mas traz desafios para equilibrar dados de treino, objetivos e demanda computacional. Nenhuma das duas garante compreensão superior. Ambas dependem de preservar informação visual útil e de treinar o sistema para usá-la bem.

## Como funciona na prática

![Caminho de uma foto de gráfico: patches, ViT, conector, LLM e resposta à pergunta.](figuras/13-como-funciona-na-pratica.png)

_Caminho de uma foto de gráfico: patches, ViT, conector, LLM e resposta à pergunta._

Exemplo: você envia uma foto de um gráfico de barras e pergunta qual mês teve a maior venda. O sistema não recebe a foto como um arquivo inteiro com sentido pronto. Primeiro, a imagem é organizada em patches, pequenos quadrados que seguem uma grade. Cada patch vira um patch embedding, e a sequência de vetores passa pelo ViT, onde as regiões trocam informação pela atenção e recebem a posição de onde estão.

Em seguida, o conector ajusta esses vetores para o formato que o LLM espera. A pergunta sobre o mês de maior venda é convertida em embeddings de texto. Os dois conjuntos entram na mesma sequência do transformer. A pergunta direciona a atenção do modelo para as partes da imagem que interessam, como as barras e os rótulos. A resposta sai, então, um token de texto por vez.

Se você fizer outra pergunta sobre a mesma foto, por exemplo sobre a legenda do eixo, o mesmo conjunto de vetores visuais será usado, mas com outro aspecto ativado. Isso mostra que a imagem não vira uma legenda fixa. Ela continua disponível como evidência para cada pergunta.

## O que ainda não se sabe e o que conferir

- Patch não é objeto: um mesmo patch pode conter parte de um objeto ou pedaços de vários. Um erro de leitura pode vir desse corte, e não de falta de inteligência do modelo.
- Mais resolução preserva evidências, mas aumenta o custo de processamento. Antes de confiar numa leitura de texto pequeno ou de detalhes finos, confira se a informação aparece com clareza na imagem original.
- O tamanho do arquivo não indica o custo visual: uma imagem leve pode ter o mesmo número de posições processadas que uma pesada, se as dimensões e o tamanho do patch forem os mesmos.
- Não há contagem universal de tokens de imagem. Modelos diferentes podem redimensionar, recortar ou resumir a imagem de formas distintas.
- Erros em contagem, relações espaciais e raciocínio podem acontecer mesmo com boa resolução. Para decisões importantes, a conferência humana da imagem e da resposta continua necessária.
- Não há regra universal de treino para sistemas multimodais. Arquiteturas e receitas de treino diferem, e nenhuma garante compreensão superior.

## Glossário

- Modalidade: um tipo de informação, como texto, imagem ou áudio.
- Modelo multimodal: modelo que trabalha com mais de uma modalidade ao mesmo tempo.
- Token: pedaço de um texto que o modelo processa, geralmente uma palavra ou parte dela.
- Embedding: lista de números que representa um token, um patch ou outra informação no espaço que o modelo usa para calcular.
- Transformer: arquitetura de rede neural que processa sequências e as relações entre seus elementos por meio de atenção.
- Patch: quadrado pequeno de pixels que a imagem é dividida para ser processada.
- Patch embedding: vetor obtido ao transformar os valores de pixel de um patch.
- Vision encoder: rede neural que transforma patches em características visuais.
- ViT (Vision Transformer): vision encoder baseado em transformer, que processa patch embeddings por várias camadas.
- Atenção: mecanismo que permite que cada elemento da sequência use informação dos outros.
- Embedding posicional: informação de localização somada aos vetores, para que o modelo saiba onde cada região está.
- Feature visual: representação numérica aprendida, que carrega informação sobre a imagem sem ser um rótulo legível.
- Conector: componente que adapta as representações visuais ao formato que o modelo de linguagem espera.
- Camada de projeção: transformação que ajusta cada vetor visual para as dimensões esperadas pelo modelo de linguagem.
- Token visual: vetor visual que ocupa uma posição na entrada do modelo, sem ser um token do vocabulário de texto.
- Cross-attention: mecanismo em que um fluxo de processamento busca informação em outro fluxo separado.
- Early fusion e late fusion: formas de combinar modalidades mais cedo ou mais tarde no processamento.
- Congelado: componente cujos parâmetros não mudam durante o treino, embora continue processando informação.

## Para onde ir depois

- Leia sobre a arquitetura transformer no artigo "Attention is All you Need", para entender a atenção que aparece em todo o processo.
- Leia sobre o Vision Transformer no trabalho "Transformers for Image Recognition at Scale", para ver como os patches entram no modelo.
- Leia sobre treino de instruções visuais em "Visual Instruction Training", para entender como o modelo aprende a seguir pedidos que envolvem imagens.
- Pesquise "What is Visual Transformer" para revisar a ideia de transformer aplicada à visão.
- Teste você mesmo: envie uma mesma imagem com perguntas diferentes e observe como a resposta muda conforme o foco da pergunta.

## Além do vídeo

- Como preservar mais detalhe visual, incluindo a relação entre resolução, número de patches e janela de contexto.
- Comparação entre early fusion e late fusion e o papel de tokenizadores de imagem em arquiteturas de fusão precoce.
- Receitas de treino que congelam ou atualizam componentes, e a observação de que não há regra universal de treino em etapas.
- Trechos patrocinados sobre outros produtos e serviços, sem relação com o tema da apostila.
- Comentários de leitores e chamadas para interação ao final da página.
