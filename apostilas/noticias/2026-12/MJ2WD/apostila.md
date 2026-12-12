# Sua conta de luz paga quando a linha enche

_2026-12-12 · noticia_

A Google DeepMind apresentou dois modelos de IA, o CANOS-PST e o CANOS-Switch, que ajudam operadores de redes elétricas a aliviar o congestionamento de linhas de transmissão sem depender, em primeiro lugar, de mudar a geração das usinas. Nesta apostila você entende o que é congestionamento, por que ele custa caro e como cada modelo age: um controla os transformadores defasadores e o outro, as chaves das subestações. Também vê os números dos testes com o contexto de cada um e o que ainda separa esses modelos de uma sala de controle real. Ao final, você sabe ler o anúncio e o artigo com critério e sabe o que conferir antes de confiar nos resultados.

## O fato

Em 11 de dezembro de 2026, a Google DeepMind apresentou o CANOS-PST e o CANOS-Switch, dois modelos de aprendizado de máquina para aliviar o congestionamento em redes de transmissão de energia elétrica. Segundo a empresa, eles podem ajudar operadores a resolver gargalos em uma fração do tempo que as ferramentas tradicionais levam.

Em simulações baseadas em redes realistas, a DeepMind afirma que os modelos encontram opções de roteamento de energia em milissegundos, ordens de grandeza mais rápido que os métodos convencionais, e sem depender de mudanças custosas na geração. Os testes usaram dados sintéticos inspirados em redes de transmissão reais dos Estados Unidos e dados da competição ARPA-E Grid Optimization.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## Por que isso importa

Uma rede elétrica precisa de capacidade de transmissão para levar a energia de onde ela é gerada até onde ela é consumida. Quando a demanda cresce, a rede pode ter energia suficiente e, mesmo assim, faltar capacidade nas linhas para levá-la ao lugar certo. A DeepMind chama esse problema de congestionamento. Segundo a empresa, o congestionamento na rede dos Estados Unidos custou mais de 17 bilhões de dólares em 2025. Na Europa, a gestão de congestionamento chegou a uma estimativa de 8,9 bilhões de euros em 2024.

Quem paga essa conta, no fim, é o consumidor. Ele arca com esses custos diretamente, pela fatura, ou indiretamente, por meio de prêmios embutidos nos contratos de fornecimento de energia. Por isso, uma ferramenta que reduza o congestionamento sem custo extra tem importância para quem produz, opera e consome energia.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## O problema da linha cheia

Cada linha de transmissão aguenta só uma quantidade limitada de energia. Acima desse limite, ela começa a esquentar. Como uma única linha sobrecarregada pode ameaçar a segurança de toda a rede, o operador precisa agir rápido. Essa sobrecarga acontece quando a energia que tenta passar por um trecho é maior do que o trecho aguenta.

A saída mais comum hoje é ajustar a geração de energia. O operador reduz a produção de um lado do gargalo e aumenta a do outro, para que a energia chegue ao destino por outro caminho. Esses ajustes costumam ser feitos em cima da hora, nos cronogramas de geração do dia a dia. Na discussão aparecem termos como redespacho, que é mudar a quantidade de energia que cada usina gera, e corte de geração, que é reduzir à força a produção de uma usina.

O ponto central é que a rede muitas vezes tem folga. Algumas linhas estão sobrecarregadas enquanto as vizinhas têm espaço livre. Existem métodos para desviar a energia para essas linhas sem mexer nas usinas, mas, segundo a DeepMind, eles costumam ser lentos demais para uso prático. Os dois modelos miram exatamente esse intervalo de tempo.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## Duas formas de mudar o caminho da energia

![Duas estratégias para usar a folga da rede: controle de fluxo e topologia.](figuras/04-duas-formas-de-mudar-o-caminho-da-energi.png)

_Duas estratégias para usar a folga da rede: controle de fluxo e topologia._

Há duas estratégias para usar a folga da rede. A primeira é o controle de fluxo de potência, que define quanta energia passa por cada linha de transmissão. A segunda é a otimização de topologia, que muda a forma como a rede está conectada. Na prática, a topologia muda quando se abrem ou fecham chaves dentro das subestações.

Os dois modelos se concentram no equipamento que executa cada estratégia. O CANOS-PST trabalha com transformadores defasadores, chamados de PSTs, que controlam o fluxo de energia nas linhas. O CANOS-Switch trabalha com as chaves das subestações, que abrem ou fecham conexões. Um ajuste em um único PST ou em uma única chave afeta a rede inteira e pode produzir efeitos mais amplos.

Calcular esses efeitos é a parte difícil. Otimizadores tradicionais conseguem rastrear o que cada ajuste provoca, mas precisam resolver a física da corrente alternada junto com uma enorme combinação de configurações possíveis. Como esse processo é muito lento, o operador acaba recorrendo aos ajustes caros de geração, mesmo quando o equipamento que já existe na rede poderia resolver o gargalo.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## Como os modelos funcionam

![O modelo recebe um retrato da rede e devolve ajustes dos PSTs ou chaves abertas e fechadas](figuras/05-como-os-modelos-funcionam.png)

_O modelo recebe um retrato da rede e devolve ajustes dos PSTs ou chaves abertas e fechadas_

Os dois modelos recebem um retrato da rede em um instante. Esse retrato inclui o layout geral da rede e a demanda e a geração em pontos específicos. Com ele, os modelos preveem configurações de controle fisicamente válidas. No CANOS-PST, a saída são os ajustes dos PSTs. No CANOS-Switch, a saída é a indicação de quais chaves de subestação ficam abertas e quais ficam fechadas.

A arquitetura combina duas partes. A primeira é uma rede neural de grafos, um tipo de modelo de IA que entende bem as conexões entre elementos, como barras ligadas por linhas. Ela sugere as configurações. A segunda é um solver de fluxo de potência, que é um programa de cálculo: ele verifica como a energia se distribuiria naquela configuração. Como o solver faz parte do modelo, a sugestão respeita as leis da eletricidade, e a resposta sai em milissegundos, segundo a empresa.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## CANOS-PST: controle fino dos transformadores defasadores

O CANOS-PST cuida do controle do fluxo de potência. Ele sugere ajustes nos transformadores defasadores, que decidem quanta energia passa por cada linha. A ideia é usar um equipamento que já existe na rede, em vez de redirecionar a energia por outro caminho ou cortar a produção de uma usina.

O teste publicado foi feito em uma rede sintética com mais de mil subestações, milhares de linhas e 29 PSTs. Nessa rede, o modelo cortou 31% das sobrecargas totais das linhas. A DeepMind afirma que esse resultado se iguala ao de um otimizador tradicional, mas entre 2 e 3 ordens de grandeza mais rápido.

O ganho de velocidade muda o que se consegue fazer. Quando uma análise leva tempo demais, o operador estuda poucos cenários. Com um modelo mais rápido, é possível analisar milhares de cenários possíveis de ajuste dos PSTs e de configuração da rede, o que, segundo a empresa, os otimizadores tradicionais não conseguem fazer a tempo.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## CANOS-Switch: trocar as conexões da rede

![No teste com 15 chaves, o CANOS-Switch cortou 21% das sobrecargas, contra 10% e 20% dos ou](figuras/07-canos-switch-trocar-as-conexoes-da-rede.png)

_No teste com 15 chaves, o CANOS-Switch cortou 21% das sobrecargas, contra 10% e 20% dos ou_

O CANOS-Switch cuida da topologia. Ele indica quais chaves devem ficar abertas ou fechadas dentro das subestações. Quando uma chave fecha, duas barras da subestação passam a ter o mesmo potencial elétrico. Quando abre, ficam separadas. Essa mudança altera o caminho que a energia percorre pela rede.

No teste com 15 chaves, o CANOS-Switch cortou 21% das sobrecargas. Um solver aproximado, que é rápido, chegou a 10%. Um otimizador preciso, mas lento, chegou a 20%. Ou seja, o modelo de IA ficou mais que o dobro do solver rápido e empatou com o método preciso. Essa comparação vale para esse teste, nessa rede de 15 chaves.

Os dois modelos são apresentados como equivalentes em velocidade nesse teste: a DeepMind descreve um ganho de velocidade parecido com o do CANOS-PST. Mesmo assim, o resultado não se estende sozinho a outras redes ou a outros cenários. Para entender até onde ele vai, é preciso olhar o contexto de cada teste.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## Os números

- 17 bilhões de dólares: custo do congestionamento na rede elétrica dos Estados Unidos em 2025, segundo a DeepMind. É o total do ano, não o custo de um único evento.
- 8,9 bilhões de euros: estimativa de gastos com gestão de congestionamento na Europa em 2024. Refere-se a outra região e outro ano, por isso não se soma ao valor americano.
- 31%: corte das sobrecargas totais das linhas feito pelo CANOS-PST em uma rede sintética com mais de mil subestações e 29 PSTs. Não é a redução da sobrecarga de uma linha isolada, e sim o total da rede simulada.
- 21%: corte das sobrecargas feito pelo CANOS-Switch em uma rede com 15 chaves. A comparação é com um solver rápido (10%) e com um otimizador preciso e lento (20%), no mesmo teste.
- Milissegundos: tempo de resposta dos modelos nas simulações descritas pela empresa. Não é um tempo medido em sala de controle real.
- 2 a 3 ordens de grandeza: diferença de velocidade do CANOS-PST em relação ao otimizador tradicional.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## O que o artigo do CANOS-Switch acrescenta

O artigo Neural Switch Optimization in Power Grids foi submetido ao arXiv em 7 de dezembro de 2026, e os autores são da Google DeepMind, em Londres. Ele detalha o CANOS-Switch como uma rede neural de grafos que prevê configurações ótimas de chaves. A comparação é feita com linhas de base em redes sintéticas de 37, 617 e 2000 barras. O arXiv é uma plataforma em que pesquisadores publicam trabalhos antes ou durante a revisão formal, por isso vale ler o artigo como detalhamento da proposta.

Segundo o artigo, o CANOS-Switch supera a linha de base DC-then-AC na redução de congestionamento, no tempo de solução e nas taxas de convergência. Também fica comparável ao MINLP na redução de congestionamento, sendo mais de quatro ordens de grandeza mais rápido. MINLP é a formulação exata do problema de escolher as chaves, com variáveis inteiras e relações não lineares. Segundo o artigo, ela pode levar horas para produzir uma única solução, por isso os métodos usados até agora costumam simplificar a física da corrente alternada.

O artigo descreve duas versões. A não supervisionada aprende sem exemplos rotulados e tem redução de congestionamento comparável à linha de base DC-then-AC. A semissupervisionada aprende a partir de estados de chaves de alta qualidade, com rótulos, e supera as duas referências na redução de congestionamento, ao custo de precisar obter esses rótulos. As duas versões são mais rápidas que as referências: na média, três ordens de grandeza mais rápidas que solvers MILP tradicionais e quatro ordens mais rápidas que solvers MINLP.

Fonte: <https://arxiv.org/abs/2612.11860>

## O que muda para você

Para quem não opera a rede, a mudança aparece de forma indireta. A DeepMind diz que a ferramenta poderia ajudar operadores a resolver gargalos do dia a dia sem desperdiçar energia limpa e sem aumentar custos para o consumidor. A empresa também aponta um efeito de longo prazo: abrir mais espaço para energias renováveis, que deixariam de ser tão limitadas pelo congestionamento.

Exemplo: imagine que um projeto de parque solar ou eólico seja analisado para verificar se a rede aguenta a energia que ele vai injetar. Com ferramentas lentas, o estudo cobre poucos cenários de ajuste de PSTs e de chaves, e o projeto pode ser recusado por falta de capacidade na linha. Com uma ferramenta que analisa milhares de cenários em pouco tempo, o planejador pode descobrir que a capacidade existe, desde que os equipamentos sejam controlados com cuidado. Segundo a empresa, esse é o tipo de capacidade que os modelos ajudariam a encontrar.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## O que fazer hoje

1. Abra o post oficial da DeepMind em deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion. Resultado esperado: você vê o anúncio dos dois modelos, com o problema, a solução e os resultados dos testes.
2. Na mesma página, use o link Read the CANOS-PST paper para abrir o artigo sobre o CANOS-PST. Resultado esperado: você localiza o detalhamento do modelo que controla os transformadores defasadores.
3. Abra o artigo do CANOS-Switch em arxiv.org/abs/2612.11860. Resultado esperado: você encontra o resumo com as comparações com a linha de base DC-then-AC e com o MINLP, nas redes de 37, 617 e 2000 barras.
4. Compare os dois resultados de cada teste com o contexto dele: a rede usada, o número de equipamentos e a referência de comparação. Resultado esperado: você consegue dizer, sem misturar dados, o que cada número mede.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## O que conferir

- Os testes são simulações em redes sintéticas, inspiradas em redes reais dos Estados Unidos. Não são operação ao vivo de uma rede elétrica.
- Antes de qualquer uso em sala de controle, a DeepMind diz que especialistas do setor precisam avaliar os modelos com testes offline e compará-los com operações ao vivo.
- Os dois modelos controlam PSTs e chaves separadamente. Salas de controle reais coordenam vários tipos de equipamento ao mesmo tempo. A empresa aponta a coordenação conjunta desses controles como o próximo passo.
- Cada número tem o seu contexto. O 31% é do CANOS-PST em uma rede com 29 PSTs. O 21% é do CANOS-Switch em uma rede com 15 chaves. Não misture esses números como se viessem do mesmo teste.
- Os 17 bilhões de dólares e os 8,9 bilhões de euros são custos de regiões e anos diferentes. Não se somam nem se comparam como se fossem a mesma medida.
- O que está demonstrado nos testes publicados é a redução de sobrecargas nas simulações descritas. O efeito na conta de luz e a expansão das renováveis são expectativas da empresa, ainda não medidas.

Fonte: <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>

## Glossário

- Congestionamento de rede: situação em que a capacidade das linhas não basta para levar a energia até onde ela é necessária.
- Linha de transmissão: cabo de alta tensão que leva energia entre regiões e subestações.
- Subestação: instalação que transforma e distribui energia e onde ficam as chaves que abrem e fecham conexões.
- Chave de subestação: equipamento que abre ou fecha uma conexão dentro da subestação.
- Transformador defasador (PST): equipamento que controla quanta energia passa por uma linha de transmissão.
- Sobrecarga: quantidade de energia que passa do limite que uma linha ou equipamento aguenta.
- Fluxo de potência: cálculo de como a energia se distribui pelas linhas da rede.
- Topologia de rede: a forma como os elementos da rede estão conectados entre si.
- Barra: ponto da rede elétrica onde elementos se conectam.
- Rede neural de grafos: tipo de modelo de IA que aprende a partir de elementos ligados entre si, como barras e linhas.
- Solver: programa que resolve um problema de cálculo, aqui a física da rede.
- Otimizador: método que procura a melhor solução entre muitas opções possíveis.
- MINLP: formulação exata do problema de otimização com variáveis inteiras e relações não lineares.
- Redespacho: mudança na quantidade de energia que cada usina deve gerar.
- Corte de geração (curtailment): redução forçada da produção de uma usina.
- Ordem de grandeza: fator de 10. Duas ordens equivalem a cem vezes.

## Para onde ir depois

- Leia o post oficial da DeepMind, com a explicação dos dois modelos e os links para os artigos.
- Leia o artigo do CANOS-Switch no arXiv, em arxiv.org/abs/2612.11860, para ver as comparações com mais detalhe.
- Acompanhe o próximo passo anunciado pela empresa: coordenar conjuntamente PSTs, chaves e outros controles da rede.
- Pratique explicando, com as suas palavras, por que um ajuste em uma única chave pode afetar a rede inteira.
- Para dúvidas sobre os modelos, a empresa indica o contato canos-grid-ai@google.com.

## Além do vídeo

- O CANOS, modelo anterior do grupo, que otimiza o despacho de geradores para reduzir custos, e que é a base das ferramentas da família CANOS.
- Trabalho anterior que usa rede neural de grafos para reconfiguração de topologia por ação de barramento, com cerca de um minuto de tempo de cálculo em uma rede de 2000 barras.
- Outro trabalho que aprende o estado das chaves com uma representação DC da rede, com o objetivo de aumentar fluxos entre zonas.
- Trabalho da DeepMind em previsão do tempo para energia, citado como parte da mesma direção de ferramentas.
- Formulação matemática do artigo: minimizar a sobrecarga térmica total dos ramos, sujeita a limites de tensão, de geração e às equações de fluxo de potência em corrente alternada.
- Afirmação do artigo de que a vantagem de velocidade do CANOS-Switch cresce com o tamanho da rede.
