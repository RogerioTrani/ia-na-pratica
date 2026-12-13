# O objeto além de Netuno que dois times acharam

_2026-12-13 · noticia_

Esta apostila explica como um candidato brilhante a planeta anão, além de Netuno, apareceu em arquivos públicos de telescópios. Você vai entender o que é um planeta anão e por que cada novo candidato mexe na contagem do Sistema Solar. Também vai ver como a técnica shift and stack, a subtração das estrelas e a checagem por repetição transformaram um sinal em candidato. Por fim, saberá o que ainda falta para confirmar o objeto e por que o caso serve de método para qualquer trabalho com grandes volumes de dados.

## O fato

Um candidato a planeta anão, brilhante e localizado além de Netuno, foi encontrado em dados públicos de telescópios. A busca foi conduzida pelo estudante de doutorado Nolan Koblischke, da Universidade de Toronto, que dirigiu o Claude sobre arquivos abertos de observações. O relato completo está no site da Anthropic.

Ao mesmo tempo, uma equipe do MIT, liderada por Te Han, chegou ao mesmo objeto por outro caminho, sem que um grupo soubesse da busca do outro. Segundo a estimativa, o candidato tem entre 700 e 900 quilômetros de diâmetro, dependendo de quão reflexiva é a superfície dele. Ele fica na faixa brilhante da Via Láctea, região onde as estrelas são muito densas.

O resultado é um candidato, e não um objeto confirmado. Confirmar exige novas observações e análise cuidadosa. O objeto também não é o Planeta 9, que era o alvo original da busca.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Por que isso importa

Os astrônomos já confirmaram mais de 6.000 planetas, mas todos são exoplanetas, ou seja, orbitam outras estrelas. Como há bilhões de estrelas para pesquisar, esse número cresce com facilidade. No Sistema Solar, a história é outra: ele foi estudado por séculos, e encontrar um corpo grande e novo que orbita o Sol é raro.

No século XIX, achar um novo planeta era a maior conquista da astronomia. Netuno, até hoje o planeta mais distante do Sol, foi encontrado em 1846, depois que Urbain Le Verrier supôs que um planeta novo explicava um pequeno desvio na órbita de Urano e indicou onde procurar. Oitenta e quatro anos depois veio Plutão, que se revelou menor que a nossa Lua. Em 2005, foi anunciada Éris, de tamanho parecido ao de Plutão. Desde então, a busca por planetas distantes virou, na prática, a busca por planetas anões.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O que é um planeta anão

Um planeta anão é um corpo que orbita o Sol, tem massa suficiente para ter formato quase redondo e não limpou a vizinhança da própria órbita. Limpar a órbita significa dominar a região em volta, empurrando ou absorvendo outros corpos. Um planeta anão não faz isso.

Essa regra separa os planetas anões dos planetas de verdade, e é por isso que cada novo candidato muda a contagem. Hoje, apenas cinco são oficialmente reconhecidos: Ceres, Plutão, Éris, Haumea e Makemake. Outros quatro são amplamente aceitos como planetas anões, mas não têm reconhecimento formal: Gonggong, Quaoar, Sedna e Orcus.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Onde a busca ficou mais difícil

As descobertas de objetos muito brilhantes além de Netuno desaceleraram. Foram pelo menos 18 nos anos 2000, oito nos anos 2010 e um entre 2020 e 2025. Parte da explicação pode estar no lugar onde os astrônomos procuram, porque alguns trechos do céu são bem mais difíceis de pesquisar do que outros.

Esses objetos são detectados quando se movem em relação às estrelas distantes, que parecem paradas. Na faixa da Via Láctea, as estrelas são tão concentradas que escondem objetos fracos. Por isso, as grandes buscas costumam se concentrar em regiões mais vazias do céu. Por sorte, outros telescópios fotografaram essa faixa por mais de uma década e tornaram essas imagens públicas, e é nelas que a busca encontrou o candidato.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Shift and stack: somar imagens para achar o que se move

![Shift and stack: as imagens são deslocadas, somadas, e o objeto ganha brilho na soma.](figuras/05-shift-and-stack-somar-imagens-para-achar.png)

_Shift and stack: as imagens são deslocadas, somadas, e o objeto ganha brilho na soma._

Um objeto distante e fraco não aparece com clareza em uma única imagem. A técnica shift and stack resolve isso. Cada imagem é deslocada para acompanhar o movimento do objeto, de modo que a luz dele caia sempre nos mesmos pixels. Depois, as imagens são somadas. O objeto ganha brilho na soma, enquanto o ruído aleatório do detector e do céu tende a se apagar.

O TESS, um pequeno telescópio espacial da NASA feito para buscar exoplanetas, tira mais de mil imagens de cada trecho do céu ao longo de 27 dias. Somar essas imagens sem alinhá-las não ajudaria, porque a luz do objeto se espalharia por muitos pixels. Por isso o alinhamento vem antes.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Subtrair as estrelas antes de empilhar

Depois do pedido inicial, o Claude começou escrevendo o próprio software de shift and stack. Num campo tão cheio de estrelas, a etapa mais difícil é tirar a luz delas. Qualquer resto de luz estelar pode se alinhar por acaso quando as imagens são empilhadas e imitar um objeto em movimento.

Por isso, o Claude dedicou mais esforço a essa parte do que a qualquer outra do método. Ele testou várias abordagens, colocando objetos falsos em imagens reais para verificar se o método os recuperava. Só depois de medir o que cada abordagem fazia com esses objetos ele passou a confiar nos resultados.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Caminhos demais e a exigência de repetição

Como um objeto desconhecido tem velocidade e direção desconhecidas, a busca precisa testar muitos caminhos possíveis. Para cada trecho do céu, o Claude tentou até 25.000 caminhos. Segundo o relato, testar tantos foi decisivo: Rice e Laughlin (2020) podem ter achado o mesmo objeto nas mesmas imagens se tivessem testado mais caminhos.

Só que testar muitos caminhos também produz falsos positivos, que são sinais convincentes mas falsos. Por isso uma detecção não basta. Um objeto real precisa aparecer de novo em posições diferentes, compatíveis com o movimento gravitacional. Esse é o critério que separa um objeto real de um acidente estatístico.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Confirmação por repetição e observação independente

O primeiro sinal apareceu em um campo do TESS de dezembro de 2019. O Claude o encontrou de novo em imagens do TESS de 2022 e 2023 e depois no levantamento do Zwicky Transient Facility. Em quatro anos, o candidato se deslocou pelo céu cerca de sete vezes a largura da Lua. Em seguida, o Claude achou o objeto nas posições previstas em imagens do Pan-STARRS de 2010 a 2014.

Com essas repetições, o pesquisador consultou dois especialistas, Matt Holman e Mario Jurić. Mario sugeriu checar arquivos além dos levantamentos que o Claude havia usado. Na imagem do telescópio japonês Subaru, no Havaí, o objeto estava exatamente onde a previsão indicava. Essa foi a evidência mais forte, porque a imagem não tinha sido usada para calcular a órbita. O Subaru também confirmou a posição prevista com muito mais precisão do que o TESS. As medições foram enviadas ao Minor Planet Center, a central da UAI que recebe descobertas desse tipo.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Duas buscas, o mesmo objeto

Em 16 de novembro, sete dias depois do pedido inicial, o pesquisador viu que a equipe do MIT tinha publicado um artigo no arXiv. Eles haviam buscado oito anos de imagens do TESS e achado onze novos objetos além de Netuno. Um deles, chamado TESS TNO-2, era o mesmo objeto do Claude. A busca do MIT foi bem mais ampla, e a do Claude partiu de um artigo anterior da própria equipe. Os dois grupos chegaram ao mesmo ponto de luz sem saber da busca um do outro.

Cada lado trouxe uma peça. O pesquisador tinha cinco observações do Subaru e do Isaac Newton Telescope que o MIT não tinha. Juntando todas as medições, a órbita ficou com cerca de quatro vezes a precisão do primeiro ajuste da equipe do MIT. Por isso a equipe do MIT convidou o pesquisador a entrar no artigo como coautor. O MIT também usou IA, com modelos do Claude e o Codex para análise de código e gráficos, mas não deixou a IA conduzir a busca.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Os números

Cada número abaixo precisa ser lido com o que ele mede. Eles não valem sozinhos.

- Diâmetro estimado do candidato: 700 a 900 quilômetros. É uma faixa, porque depende de quão reflexiva é a superfície do objeto. Cerca de um terço do diâmetro de Plutão.
- Distância no ponto mais afastado do Sol: quase o dobro da distância de Plutão. Mostra que o objeto está muito além da órbita dos planetas conhecidos.
- Posição no ranking: por tamanho estimado, o candidato fica por volta do 20º lugar entre os planetas anões conhecidos e candidatos. É uma posição aproximada, não uma medida exata.
- Caminhos testados: até 25.000 para cada trecho do céu. O número mostra o custo da busca, e não quantos objetos existem.
- Imagens do TESS: mais de mil por trecho do céu em 27 dias. É o volume de dados que a técnica soma.
- Movimento em quatro anos: cerca de sete vezes a largura da Lua. Esse deslocamento é o que permite reconhecer o objeto entre imagens de épocas diferentes.
- Observações independentes: o Subaru trouxe cinco observações que a equipe do MIT não tinha. Junto com as outras medições, a órbita ficou cerca de quatro vezes mais precisa que o primeiro ajuste do MIT.
- Busca do MIT: oito anos de imagens do TESS e onze novos objetos além de Netuno. Mostra o alcance de uma busca mais ampla.
- Exoplanetas confirmados: mais de 6.000 nas últimas três décadas, todos fora do Sistema Solar. Não entram na contagem de planetas anões.
- Estimativa de objetos ainda não achados: cerca de três tão brilhantes quanto este fora da faixa da Via Láctea, e provavelmente mais dentro dela. É uma extrapolação a partir dos objetos conhecidos, não uma contagem.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O que muda para você

O pedido usado nessa busca era simples o bastante para que alguém de fora da astronomia pudesse tê-lo escrito, segundo o próprio relato. O que faz a diferença não é a sofisticação do pedido, e sim o método: a máquina lê um volume enorme de dados e aponta o que merece atenção, e uma pessoa com conhecimento decide o que é real.

Exemplo: imagine uma planilha enorme de medições, com milhares de linhas. Um programa pode marcar as poucas linhas que se comportam de forma estranha. Mas só quem entende o instrumento e a teoria consegue dizer se a anomalia é um erro de medição ou algo real. No caso do Claude, a mesma lógica se repete: a IA encurta o caminho até a pergunta certa, e a resposta continua dependendo de checagem independente. Amadores também usaram modelos do Claude e da OpenAI para encontrar candidatos a exoplanetas e um candidato a planeta anão de cerca de 600 quilômetros.

Fonte: <https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O que conferir

- Candidato não é objeto confirmado. Transformar um sinal em objeto confirmado pede mais observações e análise cuidadosa.
- O tamanho de 700 a 900 quilômetros é uma estimativa e depende da refletividade da superfície. Não trate o número como medida exata.
- A posição no ranking, por volta do 20º lugar, também é aproximada.
- Uma detecção isolada não basta. Muitos caminhos geram falsos positivos, por isso a exigência de repetição em posições compatíveis com o movimento gravitacional é essencial.
- Restos de luz estelar podem se alinhar ao empilhar imagens e imitar um objeto em movimento. Por isso a subtração das estrelas é a etapa mais delicada.
- A estimativa de cerca de três objetos tão brilhantes ainda não descobertos é uma extrapolação, não uma contagem.
- A IA foi usada para encontrar o candidato na busca do Claude. No MIT, ela foi usada na análise de código e de gráficos, e não para conduzir a busca. Não confunda os dois usos.
- Em todos os casos, a análise final de cada candidato é feita por astrônomos.

## Glossário

- Planeta anão: corpo que orbita o Sol, tem formato quase redondo e não limpou a vizinhança da própria órbita.
- Exoplaneta: planeta que orbita outra estrela, e não o Sol.
- Candidato: objeto sinalizado nos dados, mas ainda não confirmado.
- Shift and stack: técnica que desloca e soma imagens para realçar um objeto que se move.
- TESS: pequeno telescópio espacial da NASA, feito para buscar exoplanetas.
- Pan-STARRS: levantamento de imagens do céu feito com telescópios em solo, usado aqui para imagens de 2010 a 2014.
- Subaru: telescópio japonês localizado no Havaí.
- Minor Planet Center: central da UAI que recebe descobertas de pequenos corpos do Sistema Solar.
- Órbita: caminho que um corpo percorre em torno do Sol.
- Falso positivo: sinal que parece um objeto real, mas não é.
- Faixa da Via Láctea: região do céu onde as estrelas são muito densas e concentradas.
- Órbita de Netuno: região além da órbita do planeta mais distante do Sol, onde estão os objetos que a busca procura.

## Para onde ir depois

- Leia o relato original da Anthropic sobre o novo planeta anão escondido em dados públicos: https://anthropic.com/research/new-dwarf-planet-hidden-in-public-data
- Consulte a lista de candidatos a planeta anão, com a tabela de candidatos mais brilhantes ainda não medidos: https://en.wikipedia.org/wiki/List_of_possible_dwarf_planets#Brightest_unmeasured_candidates
- Veja um trabalho que inspirou técnicas de empilhamento com dados públicos de arquivo: https://arxiv.org/abs/2610.40106

## Além do vídeo

- O pedido original da busca era encontrar o Planeta 9, um planeta de tamanho real além de Netuno, proposto mas nunca observado, com limite de 100 GB de armazenamento e servidor compartilhado com outras pessoas.
- Holman e Jurić haviam descoberto recentemente um candidato a planeta anão conhecido como 2026 ED138.
- O Vera C. Rubin Observatory anunciou em outubro a descoberta do objeto mais brilhante além de Netuno em mais de dez anos.
- As imagens do TESS estão disponíveis no Mikulski Archive for Space Telescopes, que guarda grandes volumes de dados públicos de telescópios espaciais.
- Alguns objetos desse tipo provavelmente já foram fotografados sem que ninguém percebesse, como este foi mais de uma década atrás.
- Urbain Le Verrier ficou conhecido por ter achado Netuno com a ponta da caneta, feito que o relato compara à busca atual feita em algumas horas.
- O relato também cita um exemplo anterior de capacidade de resolver problemas difíceis do Claude, em https://www.anthropic.com/research/yes-claude-can-do-nine-loops
