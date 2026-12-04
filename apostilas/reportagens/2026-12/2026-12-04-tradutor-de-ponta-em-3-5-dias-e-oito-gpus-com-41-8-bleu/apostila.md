# Tradutor de ponta em 3,5 dias e oito GPUs, com 41,8 BLEU

_2026-12-04 · reportagem_

Esta apostila explica o artigo Attention Is All You Need, de 2017, que apresentou o Transformer, uma rede para tradução automática construída só com mecanismos de atenção. Você vai entender por que as redes usadas antes eram lentas de treinar e como a atenção muda esse problema. Também vai saber ler os números do artigo, como 41,8 BLEU no inglês para francês, 28,4 BLEU no inglês para alemão e 3,5 dias de treino em oito GPUs, sem confundir pontuação de tradução com custo. Ao final, você saberá quais limites conferir antes de tirar conclusões.

## O contexto

![O encoder lê a frase de entrada, a representação passa ao decoder, que gera a frase de saí](figuras/01-o-contexto.png)

_O encoder lê a frase de entrada, a representação passa ao decoder, que gera a frase de saí_

Tradução automática é um caso de transdução de sequências: a máquina recebe uma sequência de palavras em um idioma e devolve outra sequência, em outro idioma. Até 2017, os modelos de melhor qualidade para essa tarefa eram construídos sobre redes recorrentes ou convolucionais, organizadas no formato encoder-decoder. O encoder lê a frase de entrada e a transforma em uma representação interna. O decoder usa essa representação para gerar a frase de saída.

A limitação estava no modo de leitura. Uma rede recorrente processa a sequência um elemento por vez, e cada passo depende do anterior. Uma rede convolucional aplica filtros sobre janelas da sequência. Nos dois casos, o processamento não pode ser feito todo de uma vez, e o treino demora. Por isso o artigo destaca que esses modelos exigiam muito tempo de treino.

Os autores também observam que os melhores modelos da época já conectavam encoder e decoder por meio de um mecanismo de atenção. A atenção, portanto, não era a novidade. A novidade foi usar só ela.

Fonte: <https://arxiv.org/abs/1706.03762>

## A ideia central: só atenção

![A palavra «banco» pesa mais as palavras ao redor que indicam dinheiro ou assento.](figuras/02-a-ideia-central-so-atencao.png)

_A palavra «banco» pesa mais as palavras ao redor que indicam dinheiro ou assento._

O Transformer, nome dado pelos autores à rede proposta, é descrito como baseado somente em mecanismos de atenção, sem recorrência e sem convoluções. Atenção é o cálculo que permite a cada elemento da sequência pesar os demais ao construir a sua própria representação.

Exemplo: em uma frase com a palavra «banco», a representação dessa palavra pode dar mais peso às palavras ao redor que indicam se o texto fala de dinheiro ou de assento. Cada posição olha a frase inteira e decide quanto cada outra palavra importa para ela.

Como a frase inteira é processada de uma vez, as posições não precisam esperar umas pelas outras. Isso abre espaço para paralelizar o treino, ganho que os autores destacam ao lado da qualidade. A informação passa de uma palavra a outra por um caminho direto, e não por uma cadeia de passos sucessivos.

Fonte: <https://arxiv.org/abs/1706.03762>

## Resultado no inglês para alemão: 28,4 BLEU

![O Transformer alcança 28,4 BLEU na tradução do inglês para o alemão, na WMT 2014.](figuras/03-resultado-no-ingles-para-alemao-28-4-ble.png)

_O Transformer alcança 28,4 BLEU na tradução do inglês para o alemão, na WMT 2014._

No teste de tradução do inglês para o alemão, na tarefa WMT 2014, o Transformer alcançou 28,4 BLEU. Segundo o artigo, esse resultado superou os melhores resultados anteriores, incluindo ensembles, por mais de 2 BLEU.

Ensemble é um conjunto de vários modelos cujas respostas são combinadas. Em geral, ele é mais forte que um modelo isolado. Por isso, superar ensembles com uma única arquitetura é o ponto que mais chama atenção no artigo.

Leia a diferença de 2 BLEU com cuidado. Ela é a distância em pontuação em relação aos resultados anteriores na mesma tarefa. Ela não mede diretamente o quanto uma tradução soa melhor para quem lê.

Fonte: <https://arxiv.org/abs/1706.03762>

## 41,8 BLEU no inglês para francês

No teste do inglês para o francês, também na WMT 2014, o artigo reporta 41,8 BLEU para um modelo único. Segundo o texto, esse é um novo estado da arte para modelo único naquele momento, ou seja, o melhor resultado conhecido para um modelo sozinho.

BLEU é uma métrica que compara a tradução gerada com uma ou mais traduções de referência feitas por pessoas. Quanto mais a tradução se aproxima da referência, maior a pontuação. Ela serve para comparar sistemas na mesma tarefa, mas não é a qualidade do texto em si.

O detalhe que o artigo destaca é o treino: 3,5 dias em oito GPUs. GPU é o tipo de processador usado para treinar redes neurais. Segundo o texto, esse custo é uma fração pequena do custo de treino dos melhores modelos da literatura.

Fonte: <https://arxiv.org/abs/1706.03762>

## Treino paralelo e tempo de treino

O artigo afirma que os modelos baseados em atenção são mais paralelizáveis e exigem bem menos tempo para treinar. Paralelizar é fazer partes do cálculo ao mesmo tempo, em vez de uma depois da outra. Quando a arquitetura permite isso, uma mesma máquina consegue avançar mais por hora.

Esse ponto importa para quem aplica IA porque o tempo de treino define quantas experiências cabem em um projeto. Se cada teste leva semanas, poucas ideias são testadas. Se leva dias, é possível repetir o ciclo mais vezes.

O artigo não reduz esse ganho a uma única conta. Ele junta tempo de treino, número de GPUs e qualidade medida por BLEU. Para entender o resultado, é preciso olhar as três coisas juntas.

Fonte: <https://arxiv.org/abs/1706.03762>

## Além da tradução: análise sintática

O artigo também testa o Transformer em English constituency parsing, a análise sintática que organiza a frase em constituintes, como sujeito e predicado, e os agrupa em uma estrutura em árvore.

Segundo o texto, a arquitetura funciona bem nessa tarefa tanto com muitos dados de treino quanto com poucos. Isso sugere que a ideia não serve só para tradução, embora o artigo use a tradução como teste principal.

Cada resultado vale para a tarefa em que foi medido. Não se deve transferir a conclusão da tradução para a análise sintática sem olhar o teste correspondente.

Fonte: <https://arxiv.org/abs/1706.03762>

## Como funciona na prática

Imagine que você quer testar uma nova ideia de tradução para um par de idiomas. Se a arquitetura exige semanas de treino, cada ajuste custa semanas de espera, e você testa poucas hipóteses. Com o tipo de treino paralelo descrito no artigo, o mesmo ciclo pode caber em poucos dias, como mostra o caso de 3,5 dias em oito GPUs.

Na prática, o ganho aparece na velocidade de iteração. Você compara versões, descarta as que não funcionam e volta a testar. O custo de cada erro cai, porque a espera entre uma tentativa e outra é menor.

Esse raciocínio vale também ao ler o artigo: a arquitetura mais rápida de treinar nem sempre é a que tem a maior pontuação, e os dois critérios precisam ser avaliados lado a lado.

Fonte: <https://arxiv.org/abs/1706.03762>

## Linha do tempo

O histórico de versões do artigo no arXiv mostra as datas de cada revisão. A versão 1 foi publicada em junho de 2017, e a versão 7 é a que está disponível na página consultada para esta apostila.

- 12 de junho de 2017: versão 1 enviada ao arXiv.
- 19 de junho de 2017: versão 2.
- 20 de junho de 2017: versão 3.
- 30 de junho de 2017: versão 4.
- 6 de dezembro de 2017: versão 5.
- 24 de julho de 2023: versão 6.
- 2 de agosto de 2023: versão 7, a versão atual consultada.

Fonte: <https://arxiv.org/abs/1706.03762>

## O que ainda não se sabe

- O resultado de 41,8 BLEU vale para o modelo único no inglês para francês da WMT 2014. Não é uma pontuação geral para qualquer tradução.
- O resultado de 28,4 BLEU vale para o inglês para alemão. É outro teste, com outra pontuação, e não deve ser somado ao de francês.
- O comparativo de mais de 2 BLEU é contra os resultados anteriores da mesma tarefa, incluindo ensembles.
- O artigo informa tempo de treino e número de GPUs. Não traz um valor em dinheiro para esse treino.
- A análise sintática foi testada com dados grandes e limitados. Os resultados valem para essa tarefa, não para qualquer outra.
- BLEU mede a proximidade com a referência humana. Uma pontuação alta não garante, sozinha, que a tradução seja a melhor para um uso específico.

Fonte: <https://arxiv.org/abs/1706.03762>

## O que você pode fazer

Ao ler qualquer número de tradução automática, anote primeiro a tarefa, o par de idiomas, a métrica e o hardware usado. Sem essas informações, a comparação com outro modelo perde sentido.

Antes de escalar hardware para uma ideia nova, meça quantos dias de treino ela consome em um experimento menor. O artigo mostra que o tempo de treino é um critério de escolha tão importante quanto a pontuação.

Fonte: <https://arxiv.org/abs/1706.03762>

## Glossário

- Transformer: arquitetura de rede proposta no artigo, baseada apenas em atenção.
- Atenção: cálculo que permite a cada elemento de uma sequência pesar os outros ao formar sua representação.
- Recorrência: processamento de uma sequência um elemento por vez, em ordem.
- Convolução: aplicação de filtros sobre janelas de uma sequência.
- Encoder-decoder: estrutura em que uma parte lê a entrada e outra gera a saída.
- Transdução de sequências: transformar uma sequência em outra, como uma frase em outro idioma.
- BLEU: métrica que compara a tradução gerada com traduções de referência feitas por pessoas.
- Ensemble: conjunto de vários modelos cujas respostas são combinadas.
- GPU: processador usado para treinar redes neurais.
- Paralelização: fazer partes de um cálculo ao mesmo tempo.
- WMT 2014: conjunto de testes de tradução usado para comparar modelos no artigo.
- Análise sintática (constituency parsing): organização da frase em constituintes, como sujeito e predicado.

## Para onde ir depois

- Leia o artigo original em https://arxiv.org/abs/1706.03762, que traz o resumo, a versão em PDF e a versão em HTML (experimental).
- Refaça a leitura da seção de resultados e anote, para cada número, a tarefa, a métrica e o hardware.
- Compare o custo de treino com a pontuação antes de decidir qual arquitetura testar.

Fonte: <https://arxiv.org/abs/1706.03762>

## Além do vídeo

- Ordem completa dos autores: Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser e Illia Polosukhin.
- Identificador DOI do artigo: 10.48550/arXiv.1706.03762.
- Categorias do artigo no arXiv: Computation and Language (cs.CL) e Machine Learning (cs.LG).
- Tamanho do artigo: 15 páginas e 5 figuras.
- Opções de acesso ao texto completo, como PDF, HTML (experimental) e código fonte TeX.
- Ferramentas de citação disponíveis na página, como BibTeX, DBLP e Semantic Scholar.
- Recursos de visualização de citações e artigos relacionados, como Connected Papers, Litmaps e scite.ai.
