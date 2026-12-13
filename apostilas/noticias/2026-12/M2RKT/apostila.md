# Semanas caçando a definição certa? O Claude fez essa busca

_2026-12-13 · noticia_

Esta apostila explica um anúncio de pesquisa em teoria dos números: dois pesquisadores usaram o Claude, da Anthropic, para achar a definição que faltava e, com ela, ligar oito resultados de uma vez. Você vai entender por que uma definição certa pode destravar um problema inteiro, o que cada um dos oito itens significa e onde estão os limites do anúncio. Também vai aprender a separar o que já está dito do que ainda depende da publicação dos textos completos.

## O fato

Em dezembro de 2026, um matemático publicou no X uma lista de oito resultados que ele e um colega obtiveram a partir de uma busca feita com o Claude, modelo de IA da Anthropic. O colega ainda não se identificou publicamente. Segundo o próprio autor, a busca encontrou o que mais importava: a definição correta de um conceito. Com essa definição em mãos, o restante do trabalho ficou pronto.

A lista foi publicada alguns dias depois de um resultado em teoria dos números que o autor chama de GRH, sigla de hipótese de Riemann generalizada. Os textos completos com as provas ainda não foram publicados. O autor diz que devem sair em breve, e até lá o que existe é uma lista de resultados anunciados, não um conjunto de provas já verificado pela comunidade.

## Por que isso importa

Teoria dos números estuda propriedades dos inteiros, como fatoração, primos e equações com soluções inteiras ou racionais. Muitos avanços nessa área dependem menos de cálculo longo e mais de encontrar o conceito certo, aquele que organiza os fatos e mostra como as peças se encaixam. Um conceito mal escolhido deixa o problema torto por meses, mesmo quando as contas estão corretas.

Por isso o anúncio chama atenção. Segundo o relato, a parte difícil não foi conferir cada passo, e sim achar a definição que faltava. Quando ela aparece, teoremas que pareciam separados passam a ser consequências de uma mesma ideia. É isso que o autor compara a enxergar os inteiros pela primeira vez.

## A conjectura abc

A conjectura abc é o primeiro item da lista. Ela trata de uma relação entre somas e produtos de inteiros. Em termos simples: se você pega três números a, b e c com a + b = c, sem fatores primos em comum, a conjectura diz que o produto dos primos que aparecem em a, b e c não pode ser pequeno demais em comparação com c. Ela é difícil porque conecta aritmética de forma muito apertada.

No anúncio, a versão citada é formulada para corpos de números, que são extensões dos racionais, e aparece com as palavras uniforme e ótima até a primeira ordem. Isso indica que se trata de uma formulação mais geral e precisa do que a versão clássica, mas o texto completo ainda não foi publicado, então vale tratar o enunciado com cautela.

## Roth e Mordell em versão efetiva

![Antes, os limites não se calculavam; a versão efetiva traz limites calculáveis.](figuras/04-roth-e-mordell-em-versao-efetiva.png)

_Antes, os limites não se calculavam; a versão efetiva traz limites calculáveis._

O teorema de Roth diz que números algébricos não podem ser aproximados por frações com boa precisão, além de um limite que depende do próprio número. Já o teorema de Mordell diz que uma curva com determinado tipo de equação tem apenas um número finito de pontos racionais. Os dois são resultados de peso, mas, como foram provados por métodos que não dão uma conta concreta, por muito tempo não permitiram calcular limites explícitos.

Uma versão efetiva é a mesma afirmação com limites que se podem calcular. O anúncio lista versões efetivas de Roth e de Mordell. A diferença não muda o teorema, mas muda o que dá para fazer com ele: com um limite calculável, é possível dizer, em um caso concreto, quantas soluções existem e onde procurá-las.

## Vojta e Zilber-Pink

A conjectura de Vojta é uma afirmação geral que relaciona aproximação de pontos racionais com a geometria das variedades. Ela é ligada à conjectura de Bombieri-Lang, e uma de suas virtudes é reunir, como casos particulares, resultados como o de Roth e o de Mordell. Por isso o item aparece na lista: se a conjectura for aceita, uma parte grande da área ganha uma explicação comum.

A conjectura de Zilber-Pink trata de quando subvariedades especiais se intersectam de forma inesperada. O item citado é a versão efetiva dela para todas as variedades de Shimura mistas, que são espaços geométricos ligados a formas modulares e a grupos algébricos. A parte efetiva é a que permite calcular limites, como nos casos anteriores.

## Shtukas absolutas: uma noção ainda candidata

Shtukas são objetos usados em geometria aritmética, primeiro no contexto de corpos de funções, em que a teoria é mais controlada. A ideia de uma shtuka absoluta é tentar levar esse conceito para os números inteiros, sem a camada de funções. Quando se fala em noção absoluta, o objetivo é uma definição que funcione como base para a teoria inteira.

O anúncio descreve esse item como uma noção candidata plausível, e não como uma teoria consolidada. Isso quer dizer que a definição parece promissora, mas ainda precisa ser testada e aceita pela área. O próprio autor diz que outros grupos, como o de Scholze, provavelmente já tinham chegado a ideias próximas. Por isso, esse é o item que pede mais cuidado na leitura.

## Nova prova de ERH, Artin e Dedekind

A hipótese de Riemann estendida (ERH) generaliza a hipótese de Riemann para outras funções, chamadas funções L, que codificam informação sobre primos em extensões de corpos de números. A conjectura de Artin e os resultados ligados à função zeta de Dedekind pertencem à mesma família de questões sobre essas funções.

O sétimo item da lista é anunciado como uma nova prova conjunta desses três temas. É um dos pontos mais ambiciosos do anúncio, porque toca problemas que a área considera centrais. Como o texto completo ainda não saiu, o alcance real da prova só poderá ser avaliado quando a comunidade puder ler e checar os argumentos.

## Corolários e a decidibilidade de Skolem

O oitavo item reúne muitos corolários, ou seja, consequências que saem dos resultados principais sem serem o foco da busca. O anúncio cita a decidibilidade de Skolem como exemplo. Em termos simples, a pergunta de Skolem é se existe um procedimento que, dada uma equação exponencial com incógnitas inteiras, consiga dizer sempre se ela tem solução.

Corolários são úteis porque mostram até onde o resultado chega. Quando um único conceito gera consequências em áreas vizinhas, isso indica que ele está ligado a muitas partes da teoria. Ainda assim, cada corolário depende da prova principal, então ele só vale tanto quanto a prova.

## Os números

O anúncio tem poucos números, mas cada um pede leitura cuidadosa. Abaixo, o que cada contagem significa.

- Oito itens na lista: são oito resultados ou noções anunciados de uma vez, e não oito provas já verificadas.
- Três itens são versões efetivas de resultados conhecidos (Roth, Mordell e Zilber-Pink): o ganho é ter limites que se podem calcular.
- Um item é uma noção candidata (shtukas absolutas): ainda não é uma teoria consolidada, e não deve ser lido como resultado fechado.
- Um item é uma nova prova de três temas juntos (ERH, Artin e Dedekind), e seu alcance depende da leitura do texto completo.
- Um item reúne muitos corolários: o número de consequências não é contado no anúncio, então não dá para saber quantas são.

## O que muda para você

![A ferramenta acha o conceito; o trabalho que sobra é verificar as provas.](figuras/10-o-que-muda-para-voce.png)

_A ferramenta acha o conceito; o trabalho que sobra é verificar as provas._

Para quem não trabalha com matemática pura, o ponto prático é este: uma ferramenta de IA pode ajudar em uma busca difícil, desde que o problema já esteja bem definido. Segundo o relato, os pesquisadores já sabiam o que procuravam. O modelo ajudou a encontrar o conceito que travava o resto, e não escolheu o problema.

Exemplo: imagine uma equipe que passa semanas tentando provar uma propriedade e percebe que o obstáculo é uma definição mal formulada. Se uma ferramenta ajuda a achar a definição certa, o trabalho que sobra é verificar e completar as provas. Isso economiza tempo, mas não dispensa a checagem humana.

## O que conferir

- Os textos completos ainda não foram publicados. Até a publicação, trate os oito itens como anúncio de resultados, e não como provas verificadas.
- Itens efetivos e itens candidatos têm status diferentes. A versão efetiva de um teorema conhecido é mais segura de ler do que uma noção candidata como as shtukas absolutas.
- O sexto item foi apontado como provavelmente já conhecido em parte por outros grupos. Por isso, a novidade real precisa ser verificada item a item.
- Recorte e formulação importam: a conjectura abc é citada para corpos de números, e não para os inteiros comuns. Não generalize o enunciado sem conferir o texto.
- Revisão humana é indispensável. Mesmo com uma ferramenta de IA, a aceitação de uma prova depende de especialistas lendo os argumentos.

## Glossário

- Teoria dos números: área da matemática que estuda propriedades dos inteiros e de seus generalizados.
- Conjectura: afirmação que se acredita verdadeira, mas ainda não foi provada.
- Efetivo: diz-se de um resultado que traz limites ou procedimentos calculáveis, e não apenas a existência de algo.
- Corpo de números: extensão finita dos números racionais, com operações de soma e produto.
- Ponto racional: ponto de uma curva ou variedade cujas coordenadas são números racionais.
- Shtuka: objeto da geometria aritmética usado para estudar corpos de funções, com definição mais controlada que a versão absoluta.
- Hipótese de Riemann estendida (ERH): generalização da hipótese de Riemann para funções L de corpos de números.
- Corolário: consequência direta de um resultado principal.

## Para onde ir depois

- Acompanhe a publicação dos textos completos dos oito itens e leia as provas antes de repetir os enunciados.
- Ao ler cada item, separe três coisas: o enunciado, o status (efetivo, candidato ou prova nova) e o recorte em que vale.
- Compare a versão efetiva de Roth e de Mordell com o teorema original, para entender o que muda quando o limite fica calculável.

## Além do vídeo

- Linha de trabalho sobre a hipótese de Riemann para motivos, ainda em andamento segundo o relato original, sem prova publicada.
- Menção ao método de Stepanov como via usada em parte da busca, com a observação de que ideias mais próximas de Weil ainda não estavam prontas.
- Comentário do autor sobre apresentar o resultado em palestras, caso caiba no tempo.
