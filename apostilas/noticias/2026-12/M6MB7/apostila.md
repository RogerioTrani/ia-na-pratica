# Astra testou dezenas de formatos do nariz de um Mazda em um dia

_2026-12-10 · noticia_

Esta apostila explica como a OpenAI e a Mazda usaram o agente Astra para testar formas de peças de carro em simulação. Você vai entender o que é simulação de fluidos, como o Astra achou um nariz com menos perda de energia no ar e por que um ganho na frente pode virar perda no carro inteiro. Também vê como times de agentes exploraram um Mazda CX-5 e o papel dos modelos substitutos, que aceleram a busca mas exigem conferência. Ao final, você saberá avaliar o sistema inteiro antes de comemorar um ganho local e checar as aproximações na simulação precisa.

## O fato

Em 9 de dezembro de 2026, a OpenAI publicou o relato do trabalho com a Mazda sobre o uso do Astra, um agente de IA, no projeto de peças de carro. O Astra trabalhou ao lado das equipes de aerodinâmica e de segurança em colisão da Mazda, usando ferramentas que a empresa já tinha, como Siemens NX, HyperMesh e OpenFOAM.

O caso mais citado é o do nariz do carro. Em cerca de 24 horas, o Astra testou dezenas de formatos de um painel da frente e achou um com déficit de pressão local 12,8% menor que o da peça de série. Mas a Mazda também viu um problema: na simulação do carro inteiro, o arrasto total subiu. Esse resultado levou a OpenAI a testar times de agentes otimizando o carro todo, em um Mazda CX-5.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## Por que isso importa

![O modelo digital é dividido em elementos pequenos (malha) antes da simulação de fluidos.](figuras/02-por-que-isso-importa.png)

_O modelo digital é dividido em elementos pequenos (malha) antes da simulação de fluidos._

Projetar uma peça é relativamente rápido. Testar cada nova forma é que demora. Cada versão precisa de simulação do ar que passa por ela, e uma simulação de alta fidelidade pode levar dias ou semanas por projeto. Por isso, muitas equipes escolhem poucas ideias e torcem para acertar.

A simulação de fluidos, conhecida como CFD, calcula como o ar se move ao redor de um objeto. Antes de calcular, o modelo digital é dividido em elementos pequenos. Esse processo se chama malha, ou meshing. Quanto mais fiel a simulação, mais tempo ela consome.

Quando gerar novas versões fica rápido e barato, o gargalo muda de lugar. Ele passa a ser avaliar cada versão. Esse é o ponto central do caso: um agente que propõe, simula, analisa e propõe de novo consegue testar dezenas de versões no tempo em que um time testaria algumas.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## O nariz do carro: a face upper

A face upper é o painel que liga a grade ao capô. Quando o ar sobe pelo nariz do carro, ele pode descolar da superfície. Esse descolamento forma turbulência, que faz o ar perder energia e aumenta o arrasto, a força que o ar exerce contra o carro em movimento.

Para comparar as versões, a equipe usou o déficit de pressão total local como indicador. Ele mede quanta energia o ar perde ao passar sobre o nariz. Quanto menor o valor, menos energia é perdida, e o ar fica mais colado à superfície.

O ciclo do Astra foi este: remodelar o painel, rodar o OpenFOAM na frente do carro, analisar onde o ar perde energia e decidir a próxima mudança. Em cerca de 24 horas, ele testou dezenas de formatos e achou um com déficit 12,8% menor que o do painel de série. Ao longo do processo, também gerou visualizações e relatórios para que engenheiros e designers entendam por que certos formatos rendem mais.

Os designers da Mazda costumam perguntar se uma forma precisa ser daquele jeito. Com dezenas de variações simuladas, a equipe passa a ver quais características importam para a aerodinâmica e onde ainda há espaço para o design.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## O crash can: absorver energia numa colisão

Além do nariz, a OpenAI descreve um caso da equipe de segurança em colisão. O crash can é uma peça atrás do para-choque que se amassa para absorver energia numa batida. O objetivo é absorver o máximo de energia sem transmitir ao resto do veículo uma força de pico acima de um limite definido.

O trabalho começou com um bloco retangular simples. A Mazda incorporou suas diretrizes de projeto e de simulação em Codex skills, que são instruções reutilizáveis para o agente. Com elas, o Astra explorou formas diferentes no Siemens NX, preparou os modelos para simulação no HyperMesh, dividindo-os em elementos menores, e rodou simulações complexas de impacto.

Depois de analisar como a peça dobrou na simulação, o Astra decidiu onde e como mudar a forma tridimensional para a rodada seguinte. Após dezenas de iterações, chegou a um design que, em simulação, absorveu quase o dobro de energia do bloco retangular, com menos peso e a mesma força de pico transmitida.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## A reviravolta: ganho na frente não bastou

![O ar que sai do nariz é desviado, contorna a traseira e bagunça a esteira atrás do carro.](figuras/05-a-reviravolta-ganho-na-frente-nao-bastou.png)

_O ar que sai do nariz é desviado, contorna a traseira e bagunça a esteira atrás do carro._

Com o nariz melhorado, a Mazda rodou o STAR-CCM+, um simulador de maior fidelidade que calcula como o ar flui ao redor do carro inteiro ao longo do tempo. A melhora na frente se manteve. Mas o arrasto total do veículo subiu, o que não era esperado.

A análise dos engenheiros da Mazda explicou o motivo. O ar que saía do nariz tinha mais energia. Ele era desviado para as laterais, contornava a traseira e bagunçava a esteira, a região turbulenta atrás do carro. O arrasto extra na traseira superou o ganho na frente.

A lição é que um componente não existe sozinho. Ele pode melhorar isoladamente e piorar o conjunto, porque as partes interagem. Por isso a OpenAI passou a otimizar o carro inteiro, e não apenas cada peça.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## Times de agentes no Mazda CX-5

Para otimizar a aerodinâmica de um Mazda CX-5 de 2017, a OpenAI montou quatro times com quatro agentes cada um, todos com um modelo interno da OpenAI. Cada time tem um agente líder, que coordena outros três agentes explorando regiões diferentes do carro. Os times trabalham em paralelo.

Os agentes podem explorar novos projetos, alterando a geometria e partindo de ideias de outros times. Podem avaliar desempenho, rodando simulações para estimar o arrasto total e checar restrições de projeto. E podem compartilhar achados num quadro de mensagens comum, para que um time construa sobre a descoberta do outro.

Um time estendeu o aerofólio traseiro e reformulou os cantos traseiros. Outro time reproduziu essas mudanças e as combinou com suas próprias modificações no nariz e nas rodas. Os agentes testaram um formato alternativo de aerofólio, compararam os resultados e escolheram o mais promissor para uma simulação mais longa no OpenFOAM. Essa simulação estimou 9,3% menos arrasto que o CX-5 original.

Conforme os agentes exploravam mais projetos em paralelo, o tempo de simulação virou o gargalo. Isso levou à pergunta seguinte: como avaliar mais candidatos sem abrir mão da física precisa.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## Modelo substituto: acelerar a busca

![O modelo substituto aprende com simulações antigas e estima um projeto novo sem simulação](figuras/07-modelo-substituto-acelerar-a-busca.png)

_O modelo substituto aprende com simulações antigas e estima um projeto novo sem simulação_

Um modelo substituto, ou surrogate, aprende com simulações antigas e estima o resultado de um projeto novo sem rodar a simulação completa. Ele troca precisão por velocidade. A estimativa é rápida, mas continua sendo uma aproximação.

A OpenAI usou o conjunto de dados aberto DrivAerML, com simulações CFD de alta fidelidade de 500 versões geometricamente variadas do carro de referência DrivAer. Avaliou o Astra em dois modos. No modo zero-shot, ele previu a pressão e a tensão de cisalhamento na parede, ou seja, o atrito do ar na superfície, de um carro de teste sem ver exemplos de treino. No outro modo, construiu um modelo preditivo a partir de simulações de carros de treino.

O erro médio na previsão do arrasto caiu de 5,7% no modo zero-shot para 1,14% com um substituto treinado em 67 carros, e para 0,95% com 400 carros. Segundo a OpenAI, esse resultado superou um modelo substituto dedicado da NVIDIA, o Domino, treinado no mesmo conjunto.

Com esse modelo, o Astra explorou mais de 1.200 projetos em quatro horas de busca ativa e achou um design com redução prevista de 8% no arrasto do carro inteiro em relação à base. É uma previsão, não uma medida. A OpenAI aponta como próximo desafio ensinar agentes a saber quando confiar na previsão e quando investir em simulação de alta fidelidade.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## Além da Mazda: treino com tarefas de simulação

A OpenAI quis saber se modelos podem usar simulações para melhorar projetos em outras áreas. Para isso, criou tarefas de otimização com simulação em dinâmica dos fluidos, mecânica estrutural e robótica, e as usou como tarefas de treino para um modelo interno.

Ela avaliou o desempenho em tarefas que o modelo não viu no treino, como reduzir o arrasto de um carro, projetar um quadro de bicicleta que aguente diferentes cargas e construir uma mão robótica que manipula objetos. As saídas foram avaliadas com ferramentas de simulação, conforme o atendimento aos objetivos funcionais de cada tarefa.

Quando teve mais tempo para raciocinar, a média do modelo interno subiu de 0,26 para 0,52, enquanto a do Astra ficou entre 0,21 e 0,25. Esses números são de sistemas diferentes: o 0,52 é do modelo interno, não do Astra.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## Os números

- 24 horas: tempo em que o Astra testou dezenas de formatos do painel do nariz. É tempo de busca, não de validação física.
- 12,8% menor: déficit de pressão total local do novo formato em relação ao painel de série. Mede energia perdida na frente do carro, não o arrasto total.
- Quase o dobro: energia absorvida pelo crash can em simulação, comparada ao bloco retangular, com menos peso e a mesma força de pico.
- 9,3% menos arrasto: estimativa de uma simulação longa em OpenFOAM para o design escolhido pelos times, comparado ao CX-5 original. É uma estimativa, para um design e um carro.
- 1.200 projetos em 4 horas: volume de buscas feitas com o modelo substituto. Mede quantidade de testes, não a qualidade final do projeto.
- 8% previsto: redução de arrasto do carro inteiro estimada pelo modelo substituto. Precisa de confirmação em simulação precisa.
- 5,7%, 1,14% e 0,95%: erro médio na previsão do arrasto sem exemplos, com 67 carros e com 400 carros. O erro cai com mais dados, mas não desaparece.
- 0,26 e 0,52: média de desempenho do modelo interno da OpenAI em tarefas de simulação, sem e com mais tempo de raciocínio. Não é o desempenho do Astra.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## O que muda para você

Você talvez não projete carros, mas o padrão serve a qualquer sistema em que uma parte melhora e o conjunto piora. A lição é avaliar o sistema inteiro antes de comemorar um ganho local.

Imagine que você melhora a primeira etapa de um processo com três etapas, e ela fica mais rápida. Se a etapa seguinte passa a receber um material pior e demora mais para processar, o tempo total pode aumentar. Só a medição do fluxo completo mostra isso. O mesmo aconteceu com a Mazda: a frente melhorou, mas a traseira piorou o resultado final.

Se você usa IA para otimizar algo, defina antes o que deve melhorar e o que não pode mudar. No caso do nariz, os pontos de fixação ficaram fixos e o painel teve limite de extensão. Essas restrições fazem parte do problema, não são detalhes.

## O que fazer hoje

1. escreva o objetivo e as restrições antes de testar qualquer versão. Onde fazer: no documento do projeto, em duas listas, uma com o que deve melhorar e outra com o que não pode mudar. Resultado esperado: você tem critérios que consegue conferir depois, como os pontos de fixação fixos e o limite de extensão do painel do nariz.
2. escolha um indicador de comparação e use-o em todas as versões. Onde fazer: na planilha de testes, com uma coluna para cada versão. Resultado esperado: as versões podem ser comparadas com o mesmo critério, como o déficit de pressão total local usado no caso do nariz.
3. avalie o conjunto depois de cada melhoria local. Onde fazer: na simulação ou medição do sistema inteiro, não só da peça alterada. Resultado esperado: você descobre se o ganho local virou perda no conjunto, como aconteceu com o arrasto da traseira.
4. antes de confiar em uma estimativa rápida, confira os candidatos mais promissores em simulação completa. Onde fazer: na ferramenta de simulação precisa que você já usa. Resultado esperado: a previsão do modelo substituto é confirmada ou corrigida antes de virar decisão.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## O que conferir

- Simulação não é teste físico. Os resultados do caso são estimativas, como mostra o próprio uso de 'estimou' no caso do CX-5.
- O déficit de 12,8% mede a energia perdida no ar sobre o nariz. Ele não é o arrasto total do carro, e na simulação do carro inteiro o arrasto subiu.
- Os 9,3% de redução vêm de uma simulação longa em OpenFOAM de um design escolhido pelos times, comparado ao CX-5 original. Não vale para outros carros nem para outras peças.
- O modelo substituto pode ser enganado pelos próprios erros. Agentes podem achar um design que explora a falha da previsão em vez de melhorar a aerodinâmica real. Por isso as melhores candidatas precisam de simulação completa.
- A previsão de 8% é do modelo substituto, portanto é hipótese até ser confirmada em simulação precisa.
- O erro médio de previsão do arrasto cai com mais dados de treino, mas não zera: ficou em 0,95% no melhor caso citado.
- As comparações com o Domino da NVIDIA e com o modelo interno são afirmações da OpenAI. Elas não foram verificadas de forma independente nesta apostila.
- Revisão humana continua necessária. Os engenheiros conferem o resultado na simulação precisa e os designers decidem o que cabe na estética do carro.
- OpenFOAM é marca registrada da OpenCFD Limited. Segundo a OpenAI, o uso do software no caso não é aprovado nem endossado pela OpenCFD.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## Glossário

- Agente de IA: sistema que executa tarefas em sequência, decidindo o próximo passo a partir do resultado do anterior.
- Arrasto: força que o ar exerce contra um carro em movimento. Quanto maior, mais energia o carro gasta para manter a velocidade.
- Crash can: peça atrás do para-choque que se deforma para absorver energia numa colisão.
- Déficit de pressão total local: medida de quanta energia o ar perde ao passar por um ponto. Quanto menor, menos energia perdida.
- Descolamento do escoamento: momento em que o ar se afasta da superfície e forma turbulência.
- Esteira: região de ar turbulento atrás do carro.
- Face upper: painel que liga a grade ao capô.
- Malha (meshing): divisão do modelo digital em elementos pequenos, para que a simulação possa ser calculada.
- Modelo substituto (surrogate): modelo que aprende com simulações anteriores e estima resultados sem rodar a simulação completa.
- OpenFOAM: simulador de fluidos de código aberto, usado nas simulações de ar do caso.
- Simulação de alta fidelidade: simulação mais detalhada e precisa, geralmente mais demorada.
- Zero-shot: previsão feita sem nenhum exemplo de treino para o caso.

## Para onde ir depois

- Leia o artigo original da OpenAI, que traz o relato completo dos casos do crash can, do nariz e dos times de agentes no CX-5.
- Conheça o site oficial do OpenFOAM em https://www.openfoam.com se quiser entender o simulador usado nos casos do nariz e do CX-5.
- Pratique com um problema seu: defina objetivo, restrições e um indicador antes de comparar versões, como nos passos desta apostila.
- Quando usar um modelo substituto, reserve uma rodada de conferência em simulação completa para os candidatos mais promissores.

Fonte: <https://openai.com/index/mazda-openai-automotive-design-astra>

## Além do vídeo

- Depoimento de Akihiro Nakata, engenheiro principal da Mazda: o valor do Astra vai além de automatizar tarefas e encurtar ciclos de desenvolvimento, porque reúne o design distintivo da Mazda e o desempenho aerodinâmico sem tratar um como concessão ao outro.
- Depoimento de Tsuyoshi Nishihara, líder técnico da Mazda: com agentes de IA, a empresa pode explorar uma gama muito maior de projetos, já que há mais combinações de componentes do que seria possível testar.
- Aviso sobre o OpenFOAM: a OpenAI informa que o uso do software não é aprovado nem endossado pela OpenCFD Limited, que produz e distribui o OpenFOAM e é dona das marcas OPENFOAM e OpenCFD.
