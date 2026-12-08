# O que custava US$ 30 mil em matemático agora roda por US$ 100

_2026-12-08 · reportagem_

Esta apostila explica o que aconteceu com os problemas abertos da matemática nos últimos meses, quando modelos de IA passaram a resolver perguntas que matemáticos não conseguiam responder havia décadas. Mostra como se mede a importância de um problema, o que significam os números do levantamento (32 dos 100 problemas mais citados foram resolvidos em seis meses) e como se comparam o custo de computação e o trabalho de um matemático. Também mostra os limites: os custos são estimativas, as provas da IA são difíceis de interpretar e os casos extremos distorcem as médias. Ao terminar, você sabe ler esses números sem confundir velocidade, custo e qualidade.

## O contexto

Um problema aberto é uma pergunta matemática para a qual ninguém conhece uma resposta comprovada. Alguns desses problemas ocupam matemáticos há gerações e motivaram subcampos inteiros da área. Em meados do ano passado, modelos da OpenAI e do Google DeepMind ganharam medalha de ouro na Olimpíada Internacional de Matemática, no mesmo nível dos melhores estudantes do ensino médio. Foi uma competição, com problemas que têm solução conhecida de antemão. O que mudou depois foi outra coisa: a IA começou a resolver problemas de pesquisa, que nunca tinham sido resolvidos.

Em 20 de novembro, a hipótese de Riemann caiu. Ela é, para muitos, o problema mais famoso da matemática. A solução foi obra de um funcionário da Anthropic trabalhando com modelos internos do Claude. Para a comunidade matemática, o episódio foi um choque. Uma análise independente sobre o tema chama o que está acontecendo de «mathocalypse», um jogo com a palavra apocalipse. A maioria dos matemáticos disse ter ficado chocada e desorientada, e o caso não tem precedente conhecido na história da ciência.

A comparação mais próxima é com os jogadores profissionais de Go depois do AlphaGo. Mas o Go é uma disputa entre pessoas, e os jogadores continuam competindo entre si, por mais forte que a máquina fique. A matemática é cumulativa: o objetivo é ampliar a compreensão de estruturas formais, e um teorema provado continua provado. Quando um subcampo esgota seus problemas interessantes, ele pode perder atividade, como aconteceu com a teoria dos invariantes depois de Hilbert. A pergunta da análise é se algo parecido pode acontecer com a matemática inteira, e com o matemático, que seguiria o caminho do computador humano, a profissão que existia antes das máquinas fazerem as contas.

## Como medir a importância de um problema

Não existe uma medida direta de importância. A análise usa uma aproximação: conta quantas vezes matemáticos citam cada problema aberto em títulos e resumos de artigos. A fonte dessa contagem é o zbMATH Open, o principal índice da literatura matemática. Quanto mais um problema aparece na literatura, mais ele pesa no ranking.

A medida separa problemas muito diferentes. A hipótese de Riemann e o problema P versus NP motivaram subcampos inteiros e resistiram a inúmeras tentativas. Já os dez problemas de Erdős que a OpenAI anunciou resolvidos em outubro passado eram tão obscuros que poucos perceberam que já estavam resolvidos na literatura. Em 1975, a hipótese de Riemann já estava em primeiro lugar no ranking, e continuava lá em 2026.

O ranking mede quanto se escreve sobre um problema, e isso não é o mesmo que dificuldade ou importância. Problemas com nome próprio são fáceis de contar, então campos que se organizam em torno de conjecturas nomeadas aparecem com peso maior. Teoria dos números, geometria algébrica e combinatória ocupam de três a quatro vezes mais posições do que a fatia que têm na literatura. Análise, equações diferenciais, física matemática e probabilidade ficam com menos da metade do que deveriam pela fatia que têm.

## Quantos problemas caíram

Entre os 100 problemas mais citados, 32 foram resolvidos desde maio de 2026, em seis meses. É um número inédito: ele é maior que o total de problemas do topo 100 resolvidos de 1992 a 2025, somados. O recorde anterior para um ano inteiro era de quatro problemas, em 1984 e de novo em 2008.

A análise pondera que alguns dos resultados podem ter falhas. Mesmo assim, a diferença é grande demais para ser explicada só por isso. Olhando por faixas de posição, o salto aparece em todas elas. Nos dez primeiros, cinco foram resolvidos desde maio, com um ritmo de 95% ao ano, contra 1,0% ao ano no histórico. Entre as posições 11 a 30, foram quatro, com ritmo de 38% ao ano, contra 1,0%. Entre as posições 31 a 100, foram 23, com 62% ao ano, contra 1,1%. Entre as posições 101 a 300, foram 63, com 60% ao ano, contra 1,3%.

## Ritmo: de 1% ao ano a quase um terço em seis meses

O ritmo histórico dos 300 problemas mais citados é de cerca de 1% ao ano: em média, 1% desses problemas era resolvido por ano. Nos últimos seis meses, quase um terço dos 300 foi resolvido. A análise diz que isso equivale a mais de 25 anos de progresso normal, comprimidos em meio ano.

Dos 95 problemas do topo 300 resolvidos em 2026, 88 foram resolvidos pela IA ou por pessoas trabalhando com ela. Os outros sete foram resolvidos só por pessoas. Os 95 problemas vieram de cerca de 85 resultados separados, porque um mesmo resultado às vezes resolve vários problemas ao mesmo tempo. Cada problema é contado separadamente no levantamento.

## Que tipo de problema caiu

Um contraexemplo é um caso que mostra que uma afirmação é falsa. Refutação é o termo geral para provar que uma afirmação é falsa. Antes, havia a suspeita de que modelos de linguagem seriam especialmente bons em achar contraexemplos. Com mais problemas resolvidos, essa suspeita deixou de se confirmar.

Contraexemplos explícitos são cerca de um quinto dos resultados da IA no topo 300. Entre os problemas resolvidos por pessoas na última década, a fatia foi de um quarto. Já as refutações em geral foram um terço dos problemas resolvidos, nos dois grupos. Ou seja, o tipo de problema resolvido pela IA se parece bastante com o resolvido por pessoas. Dos dez problemas mais citados, a IA levou cinco. A análise diz que isso pode ser sorte ou pode refletir mais esforço concentrado nos problemas mais famosos.

## Quanto custa em computação

Os laboratórios não divulgam quanto gastam para resolver um problema. A análise estima a partir do que publicam: quantidade de tokens de saída, tempo de execução e tamanho das provas em Lean. Um token de saída é um pedaço de texto que o modelo gera. O cálculo foi convertido em FLOP, uma medida de quanto cálculo foi feito, e depois em dólar, usando o aluguel de uma GPU H100 a US$ 3 por hora.

Nos nove problemas com dados suficientes, resolver um problema custou em média US$ 110 em computação. A conta assume 10% de utilização do chip, ou seja, que só uma parte da capacidade da máquina é realmente aproveitada. Pelos preços de API, o custo ficaria cerca de cinco vezes maior. Para formalizar a prova em Lean, a média de 49 problemas com dados foi de US$ 940. A análise arredonda o custo de resolver para cerca de US$ 100 por problema típico.

## Como funciona na prática

Exemplo: para um problema típico, a análise compara o que a IA gastou em computação com o que um matemático gastaria para chegar ao mesmo resultado. O lado humano é medido em artigos. Um artigo, dividido entre seus autores e pelo tempo de pesquisa de cada um, equivale a cerca de 0,37 ano de pesquisa em tempo integral. Com o salário de US$ 80 mil por ano, que a análise usa nas contas de custo total, 0,37 ano dá cerca de US$ 30 mil.

Agora a comparação: cerca de US$ 100 de computação substituíram cerca de US$ 30 mil de tempo de matemático. A diferença é de centenas de vezes. Para o leitor, o ponto é que o número só faz sentido quando você sabe de onde vem cada lado da conta: o custo da máquina é estimado, e o custo humano depende de quanto tempo um artigo realmente exige.

## O lado humano: o que se compara

A análise usa um artigo como medida mínima de esforço para resolver um problema. É um piso, e a própria análise o chama de otimista. Muitos problemas famosos levaram muito mais tempo. Andrew Wiles passou sete anos no último teorema de Fermat, e Perelman gastou tempo parecido na conjectura de Poincaré. Por outro lado, um contraexemplo pode aparecer rápido quando surge a inspiração certa.

Medindo em FLOP por segundo de tempo humano, a IA usou cerca de 10^13 FLOP por segundo de tempo de matemático nos problemas típicos. É cerca de três vezes o valor da mediana de tarefas que a análise já tinha medido em outro texto. Se a conta incluir também as tentativas que não deram certo, a diferença fica ainda maior.

## Casos extremos: Navier–Stokes e Euler

Os casos extremos mostram como a média pode enganar. O maior deles é Navier–Stokes, um problema famoso da lista de problemas do Prêmio do Milênio. A OpenAI gastou cerca de 130 bilhões de tokens de saída nele, o que dá cerca de US$ 2,7 milhões. A análise lê esse gasto como ineficiência. A empresa correu para chegar primeiro depois de rumores de que outro grupo tinha resolvido dois desses problemas. Soltou cerca de 10 mil agentes em paralelo durante uma semana.

Um enxame de agentes rende bem menos que um único agente pensando por mais tempo, segundo a estimativa de Toby Ord citada na análise. O resultado de 3D Euler saiu do mesmo esforço, e a análise supõe que também foi ineficiente, a cerca de US$ 16 mil. A leitura correta é que esses números medem a forma como a corrida foi feita, não a dificuldade do problema.

## Verificar em Lean pesa no custo

Lean é uma linguagem de programação em que a prova é escrita e checada passo a passo por um computador. Quando uma prova está em Lean, a máquina confirma que cada passo é válido. As IAs costumam entregar as provas nesse formato, algo que matemáticos raramente fazem. Isso dá uma vantagem de verificação, mas também tem custo.

A análise acha que o custo foi alto porque a formalização exigiu construir ramos inteiros da matemática que ainda não estavam formalizados. Já o custo de encontrar a prova em si não é conhecido, porque não há dado público suficiente para separar as duas partes do trabalho.

## Custo total: o que custaria aos humanos

Para comparar o trabalho humano como um todo, a análise estima o tempo de pesquisadores em todos os problemas do topo 300 resolvidos em 2026, incluindo tentativas fracassadas. Por uma extrapolação em linha reta, seriam cerca de 12 mil pesquisadores-ano, um pouco mais que o esforço acumulado nesses problemas nos últimos 40 anos. Por um ajuste logarítmico, em que cada problema novo custa mais que o anterior, seriam cerca de 35 mil pesquisadores-ano. Com salário de US$ 80 mil por ano, o custo total fica entre US$ 1 bilhão e US$ 3 bilhões.

Do lado da IA, a análise supõe que os 300 problemas foram tentados, e que cada tentativa custou como uma formalização típica em Lean. O total fica em cerca de US$ 300 mil. Isso é vários milhares de vezes menos que o tempo humano. Incluindo os casos extremos, como a formalização de Riemann e a semana da OpenAI nos problemas do Milênio, o gasto da IA fica perto de US$ 7 milhões, menos de 1% do custo humano.

## Além dos problemas: o que a IA não produziu

Resolver problemas abertos não é o único objetivo da matemática. Ao longo dessas buscas, matemáticos escreveriam dezenas de milhares de artigos, muitos com resultados novos e interessantes. A IA produziu bem menos disso. A análise conta 46 resultados parciais em 38 problemas do topo 300 que continuam abertos. Entre eles está a prova da conjectura de Hodge para variedades abelianas CM, feita pela OpenAI, que a análise considera um trabalho muito impressionante.

A análise acredita que muitos desses resultados poderiam ser gerados pela IA se os laboratórios quisessem, e que não são gerados porque há pouca demanda. Mesmo se a resolução de problemas fosse só 1% do valor do trabalho matemático, a IA teria feito isso pelo menos 30 vezes mais barato.

## Quem ganha e quem perde

Para quem financia pesquisa, o recado da análise é concreto: achar uma prova ficou muito mais barato. Os laboratórios gastam bilhões em treinamento, mas a análise lembra que quase todo esse gasto se justifica pela utilidade em programação e outros trabalhos economicamente valiosos. A habilidade em matemática é, em grande parte, um efeito colateral.

Para os matemáticos, a conta é outra. O artigo humano não serve só para anunciar uma prova: ele explica por que o resultado vale, de um jeito que outros conseguem construir em cima. A análise diz que as provas da IA são, pelo que se sabe, difíceis de interpretar. Por isso o gargalo, segundo a análise, passa a ser entender e verificar o que a máquina entrega, e não mais achar a prova.

## O que ainda não se sabe

- Os custos são estimativas. Os laboratórios não divulgam o gasto, então os números vêm de tokens, tempo de execução e tamanho das provas, convertidos com premissas.
- Os números dependem das premissas. Com preço de API, o custo médio sobe cerca de cinco vezes. A utilização de 10% do chip também é uma suposição.
- Nem todo resultado tem o mesmo peso. A análise conta juntos resultados aceitos por especialistas, resultados verificados por máquina em Lean e resultados apenas afirmados, sem verificação. Vale checar em qual desses status cada resolução está.
- Algumas provas podem ter falhas. A própria análise diz que a onda de resoluções ficaria impressionante mesmo se algumas provas se revelassem erradas.
- O ranking mede quanto se escreve, não quão difícil ou importante é um problema. Campos com problemas nomeados ficam com peso acima do seu tamanho real.
- A comparação entre máquina e matemático não é de maçã com maçã. Artigos humanos explicam por que o resultado vale, e as provas da IA são, em geral, difíceis de interpretar.
- Não se sabe quanto custou encontrar a prova da hipótese de Riemann. Só se conhece o custo da formalização em Lean.
- Índices recentes ainda não estão completos, o que reduz um pouco a pontuação de problemas com literatura muito nova.

## Linha do tempo

![Marcos citados: a série de 1975, o recorde de 1984 e 2008 e a medalha de ouro na Olimpíada](figuras/15-linha-do-tempo.png)

_Marcos citados: a série de 1975, o recorde de 1984 e 2008 e a medalha de ouro na Olimpíada_

- 1975: início da série de ranking usada na análise. A hipótese de Riemann já lidera a lista de problemas abertos.
- 1984 e 2008: recorde anterior de problemas resolvidos em um ano, com quatro em cada um desses anos.
- 1985: ano de referência usado na análise para o esforço humano por artigo, de 0,23 ano de pesquisa.
- 1992 a 2025: total de problemas do topo 100 resolvidos, somados, é menor que os 32 resolvidos em seis meses.
- Meio do ano passado: modelos da OpenAI e do Google DeepMind ganham medalha de ouro na Olimpíada Internacional de Matemática.
- Outubro passado: a OpenAI anuncia dez problemas de Erdős resolvidos, muitos já conhecidos na literatura.
- Desde maio de 2026: início da janela de seis meses da contagem, com 32 dos 100 problemas mais citados resolvidos.
- 20 de novembro: a hipótese de Riemann é resolvida com ajuda de modelos internos do Claude, da Anthropic.

## Glossário

- Problema aberto: pergunta matemática sem resposta comprovada até ser resolvida.
- Conjectura: afirmação que os matemáticos acreditam ser verdadeira, mas que ainda não foi provada.
- Hipótese de Riemann: conjectura sobre os zeros da função zeta de Riemann, considerada por muitos o problema mais famoso da matemática.
- Contraexemplo: caso que mostra que uma afirmação é falsa.
- Refutação: prova de que uma afirmação é falsa.
- zbMATH Open: principal índice da literatura matemática, usado para contar citações dos problemas.
- Lean: linguagem em que a prova é escrita e checada passo a passo por computador.
- Formalização: escrever uma prova inteira em Lean.
- FLOP: unidade que mede quanto cálculo foi feito por um computador.
- GPU H100: placa de processamento usada para treinar e rodar modelos de IA.
- Token de saída: pedaço de texto que um modelo de IA gera como resposta.
- Agente: programa de IA que executa tarefas em sequência ou em paralelo.
- Utilização: fração da capacidade de um chip que é realmente aproveitada.
- Pesquisador-ano: um ano de trabalho de pesquisa em tempo integral.
- Mathocalypse: termo, com jogo na palavra apocalipse, para o choque causado na matemática pelas resoluções feitas com IA.
- Resultado parcial: avanço que resolve um caso especial ou uma parte do problema, sem resolvê-lo por completo.

## Para onde ir depois

- Explore a versão interativa do ranking, que mostra os nomes dos 300 problemas mais citados e como as posições mudaram ao longo do tempo.
- Ao ler um anúncio de resolução, confira o status da prova: aceita por especialistas, verificada por máquina em Lean ou apenas afirmada.
- Refaça a conta da comparação: divida o custo de computação pelo custo humano equivalente e veja como o resultado muda se o preço de API for cinco vezes maior.

## Além do vídeo

- O ranking de 1975, 2000 e 2026 com os dez primeiros problemas de cada ano, incluindo P versus NP, Birch e Swinnerton-Dyer e a conjectura de Goldbach.
- A distinção entre resoluções aceitas, verificadas por máquina e apenas afirmadas, e o fato de que todas as três são contadas.
- O exemplo de que a hipótese de Riemann também resolve a hipótese de Lindelöf e a hipótese da densidade, e a explicação de que resultados que resolvem vários problemas são contados separadamente.
- A estimativa de 46 resultados parciais e a lista de subcampos que o ranking sobrerrepresenta, com teoria dos números, geometria algébrica e combinatória em destaque.
- O custo de US$ 940 médio na formalização em Lean de 49 problemas, com a faixa de valores mínimo e máximo.
- A tabela de desempenho por faixa de posição (1 a 10, 11 a 30, 31 a 100, 101 a 300) com o fator de aceleração de cada faixa.
- O custo de US$ 16 mil do resultado de 3D Euler e o tempo de 5.000 horas-agente que ele consumiu.
- A extrapolação de que os 300 problemas, se atacados em conjunto, somariam a faixa de 1 a 3 bilhões de dólares em tempo de pesquisadores, com a premissa de salário de US$ 80 mil.
- O relato de que os modelos de linguagem achavam contraexemplos com facilidade, hipótese que a análise já não confirma.
- A nota de que, antes de 1983, o ranking tinha menos de 300 problemas, e que nesses anos o topo 300 significa todos os problemas ranqueados.
- A relação de pesquisa do próprio levantamento: a análise usou uma amostra de 100 autores em cada um de sete anos para estimar a fatia de tempo dedicada à pesquisa.
