# CoRe: gerador de imagem com 383M de parâmetros, treinado do zero

_2026-12-05 · noticia_

Esta apostila explica o CoRe, um gerador de imagens que a Apple testa e que aprende a entender e a gerar numa mesma representação, treinado do zero. Você vai entender por que empilhar modelos já treinados tem custo, como o CoRe junta entendimento e geração e o que significam os números 383 milhões de parâmetros, CC12M e FID 10,10. Também vai ver cada resultado com o seu recorte: em qual teste, comparado a quê e para quem vale. Ao final, você separa o que foi medido do que é interpretação dos autores.

## O fato

Em 23 de novembro de 2026, o artigo CoRe: Jointly Learning Contextual Representations for Understanding and Generation foi submetido ao arXiv. Os autores são Hangke Sui, Chang Li, Yuyan Li, Mohammad Haris Baig e Daniel Ulbricht. Hangke Sui tem afiliação à University of Illinois Urbana-Champaign e fez o trabalho enquanto estava na Apple. O trabalho também aparece na página de pesquisa em aprendizado de máquina da Apple.

A proposta é um modelo que aprende, ao mesmo tempo, a entender imagens e textos e a gerar imagens. Ele tem 383 milhões de parâmetros, foi treinado no conjunto de dados CC12M e, na hora de gerar, não usa modelo de linguagem pré-treinado, codificador de texto nem VAE. Segundo o artigo, ele iguala um baseline apenas contrastivo, com os mesmos dados, na compreensão global, e alcança FID 10,10 no COCO-30K.

Fonte: <https://arxiv.org/abs/2611.31397>

## Por que isso importa

Quem gera imagem com IA costuma montar uma cadeia de peças. Há um modelo de linguagem que processa o texto, um codificador de texto que transforma as palavras em números, um VAE que comprime e descomprime a imagem para o gerador trabalhar num espaço menor, e o próprio gerador. O VAE e os codificadores costumam vir treinados de outros projetos; o gerador é treinado por quem monta o sistema.

Esse modelo de montagem tem um custo. Cada peça extra pesa na hora de gerar e na hora de ajustar o sistema para uma tarefa nova, que é o ajuste fino. Como o ajuste fica preso ao que as peças aprenderam antes, trocar uma delas mexe no resto da cadeia. O CoRe tenta cortar essa dependência ao treinar a compreensão e a geração juntas, do zero.

A pergunta que o artigo faz é se entender e gerar precisam de representações separadas. Segundo os autores, nos experimentos descritos, uma representação compartilhada basta.

Fonte: <https://arxiv.org/abs/2611.31397>

## Uma representação para entender e gerar

![Duas representações, uma de imagem e outra de texto, moldadas em conjunto pelo treino.](figuras/03-uma-representacao-para-entender-e-gerar.png)

_Duas representações, uma de imagem e outra de texto, moldadas em conjunto pelo treino._

Uma representação é a forma interna com que a rede guarda o que percebe: um conjunto de números que descreve uma imagem ou um texto. No CoRe, há uma representação para imagem e outra para texto, e as duas são moldadas em conjunto pelo treino.

O artigo descreve três papéis para essas representações. Primeiro, cada uma é lida para o entendimento. Segundo, cada uma condiciona a outra modalidade: o que a rede entende de um texto guia o que ela gera numa imagem, e o contrário. Terceiro, cada uma é o espaço onde a sua modalidade é gerada.

A geração parte de ruído gaussiano, uma imagem feita só de aleatoriedade com distribuição normal, e chega ao resultado por um fluxo contínuo, uma transformação suave que leva do ruído à imagem em pequenos passos. Esse fluxo acontece dentro da mesma representação que a rede usa para entender. Por isso o artigo diz que o que a rede entendeu vira o espaço onde ela cria.

Fonte: <https://arxiv.org/abs/2611.31397>

## Treinado do zero, sem peças prontas

Treinar do zero significa começar com os pesos aleatórios e aprender tudo a partir dos dados, sem reaproveitar um modelo treinado antes. No CoRe, o conjunto de dados de treino é o CC12M. O artigo afirma que, na inferência, não há modelo de linguagem pré-treinado, codificador de texto nem VAE.

Inferência é o uso do modelo já treinado, quando ele gera ou responde. A afirmação vale para esse uso. Ela diz que o modelo final não depende dessas peças para gerar, e não fala do que aconteceu durante o treino.

Os 383 milhões de parâmetros são a contagem dos valores que o treino ajusta. Eles dão o tamanho do modelo, mas não dizem sozinhos quão bom ele é. Para isso, o artigo usa as métricas e as comparações descritas nas seções seguintes.

Fonte: <https://arxiv.org/abs/2611.31397>

## Os números

- 383 milhões de parâmetros: o tamanho do modelo, ou seja, quantos valores o treino ajusta. Um número maior não garante qualidade maior; ele diz apenas o tamanho.
- CC12M: o conjunto de dados de treino do CoRe. O artigo compara o CoRe a um baseline treinado com os mesmos dados, o que torna a comparação mais justa.
- FID 10,10 no COCO-30K: o FID compara a distribuição das imagens geradas com a das imagens reais. Quanto menor, mais parecidas. COCO-30K é o subconjunto do COCO usado na avaliação. Segundo o artigo, esse valor é comparável ao de geradores bem maiores, montados sobre componentes pré-treinados. Não quer dizer que o CoRe vence esses geradores em tudo.
- Empate na compreensão global: o CoRe iguala o baseline apenas contrastivo, com os mesmos dados. Isso é empate, não vitória nessa medida.

Fonte: <https://arxiv.org/abs/2611.31397>

## Geração que melhora o entendimento

Para medir o entendimento, o artigo usa sondas. Uma sonda é um pequeno modelo treinado sobre uma representação congelada, isto é, uma representação que não muda mais, para extrair uma informação específica e medir o que ela contém.

Com uma sonda de segmentação atenta, que separa regiões e objetos da imagem, o CoRe supera o baseline contrastivo. No teste de profundidade monocular, que estima a distância dos pontos da cena a partir de uma única imagem, ele também fica à frente. Quando a representação é lida por um modelo de linguagem congelado, a vantagem se mantém.

O recorte importa: esse resultado vale para essas três leituras, e não para toda tarefa de entendimento. Ainda assim, ele mostra que a geração acrescenta informação que leituras mais fortes conseguem alcançar.

Fonte: <https://arxiv.org/abs/2611.31397>

## Sondas congeladas e amostras que se ordenam

Como a geração acontece dentro da representação de entendimento, sondas congeladas treinadas com imagens reais conseguem ler os estados intermediários do processo, isto é, as versões parciais da imagem enquanto ela se forma. Segundo o artigo, essas mesmas sondas também conseguem guiar esses estados.

Outro ponto é que o próprio modelo ordena as suas amostras, sem treino extra. Ou seja, ele consegue avaliar as imagens que gerou e escolher entre elas sem precisar de um treino adicional para isso.

Por fim, como os dois lados, imagem e texto, usam fluxo contínuo, ambos podem ser destilados para poucos passos. Destilar é ensinar um modelo a imitar outro com menos passos, mantendo um resultado parecido.

Fonte: <https://arxiv.org/abs/2611.31397>

## Igual em dados e arquitetura: onde o CoRe ganha e onde só empata

Nas comparações controladas, todos os lados têm os mesmos dados e a mesma arquitetura. Assim, a diferença vem do método, e não do tamanho do treino.

Nesse cenário, o CoRe gera melhor nas duas direções, de texto para imagem e de imagem para texto, do que uma representação moldada só pelo entendimento e depois congelada. Ele também segue prompts melhor do que gerar num espaço que o entendimento não molda.

Na compreensão global, o resultado é empate com o baseline. A explicação dos autores é de papéis complementares: o entendimento organiza a representação de forma semântica, e a geração faz a representação reter mais informação. Essa explicação é a interpretação deles, apoiada nos controles do artigo.

Fonte: <https://arxiv.org/abs/2611.31397>

## O que muda para você

A mudança de fundo é de arquitetura. Um modelo que aprende a entender e a gerar na mesma representação tem menos peças para manter e menos pontos onde uma troca quebra o resto. O artigo descreve uma pesquisa, então isso não significa que a ferramenta esteja pronta para uso no seu dia a dia.

Imagine que uma equipe ajusta um gerador de imagens para um produto novo. Num pipeline empilhado, ela mexe no modelo de linguagem, no codificador de texto e no VAE, e cada troca pode alterar o resultado de ponta a ponta. Num modelo que treina entendimento e geração juntos, a mesma equipe trabalharia com uma representação só. O artigo mede qualidade de geração e de entendimento, não o custo de manutenção dessa equipe.

## O que conferir

- O artigo foi submetido ao arXiv. O arXiv hospeda preprints, textos que podem não ter passado por revisão por pares. Trate os resultados como afirmações dos autores, sujeitas a verificação pela comunidade.
- A frase sem nenhum modelo pré-treinado vale para a inferência. Não a leia como se o treino também tivesse sido feito sem nenhum componente prévio.
- Quando o artigo diz que o FID é comparável ao de geradores bem maiores, o sentido é de resultado próximo nessa métrica. Não significa que o CoRe vence esses modelos em todas as medidas.
- Os ganhos com sondas valem para as leituras citadas: segmentação atenta, profundidade monocular e modelo de linguagem congelado. Não valem automaticamente para toda tarefa de entendimento.
- Na compreensão global, o CoRe apenas empata com o baseline. Não tire dessa medida a conclusão de que ele é superior.
- Os controles valem para a configuração testada, com dados e arquitetura iguais. Antes de generalizar, separe o que foi medido (FID, sondas, comparações controladas) do que é interpretação dos autores, como a ideia de que uma representação compartilhada basta.

Fonte: <https://arxiv.org/abs/2611.31397>

## Glossário

- Parâmetro: valor numérico que o treino ajusta. A contagem de parâmetros dá o tamanho do modelo.
- Representação: forma interna, em números, com que o modelo descreve uma imagem ou um texto.
- Modelo de linguagem: modelo treinado para processar e gerar texto.
- Codificador de texto: componente que transforma o texto em números que o gerador consegue usar.
- VAE: componente que comprime a imagem numa representação menor e a reconstrói depois.
- Ruído gaussiano: aleatoriedade com distribuição normal, usada como ponto de partida da geração.
- Fluxo contínuo: transformação suave que leva do ruído à imagem em pequenos passos.
- Baseline: modelo de referência com o qual o método novo é comparado.
- Aprendizado contrastivo: treino que aproxima pares compatíveis, como uma imagem e a sua descrição, e afasta os incompatíveis.
- Sonda: pequeno modelo treinado sobre uma representação congelada para medir o que ela contém.
- Congelado: que não muda mais durante o uso ou o treino seguinte.
- Ajuste fino: treino adicional de um modelo já treinado, para uma tarefa específica.
- Destilação: técnica que ensina um modelo a imitar outro, com menos passos ou menos custo.
- FID: métrica que compara a distribuição das imagens geradas com a das imagens reais. Quanto menor, mais parecidas.
- CC12M: conjunto de dados de pares de imagem e texto, usado no treino do CoRe.
- COCO-30K: subconjunto do COCO, conjunto de imagens com descrições, usado na avaliação.
- Inferência: uso do modelo já treinado para gerar ou responder.
- Pipeline: sequência de etapas ligadas, em que a saída de uma vira a entrada da seguinte.
- Preprint: artigo publicado antes da revisão formal por pares.

## Para onde ir depois

- Leia o artigo completo no arXiv: https://arxiv.org/abs/2611.31397
- Veja a versão no OpenReview: https://openreview.net/forum?id=PcY9mhQZT2
- Compare o CoRe com o STARFlow2, outro trabalho sobre modelos multimodais unificados citado na página de pesquisa da Apple.
- Pratique separando, em cada notícia de IA, o que foi medido, em que condições e o que é interpretação de quem escreveu.

Fonte: <https://arxiv.org/abs/2611.31397>

## Além do vídeo

- Autores e afiliação: Hangke Sui, da University of Illinois Urbana-Champaign, com trabalho feito na Apple, além de Chang Li, Yuyan Li, Mohammad Haris Baig e Daniel Ulbricht.
- Categorias do arXiv: visão computacional (cs.CV), computação e linguagem (cs.CL) e aprendizado de máquina (cs.LG).
- Versão v1 do arXiv, com 20.510 KB.
- Artigo relacionado STARFlow2: pontes entre modelos de linguagem e fluxos normalizantes para geração multimodal unificada, com indicação para a NeurIPS, em agosto de 2026.
- Atualizações dos modelos de fundação da Apple, de 9 de junho de 2025: os modelos de linguagem on-device e de servidor do Apple Intelligence e o framework Foundation Models para desenvolvedores.
