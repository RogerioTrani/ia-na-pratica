# Google Maps: por que a sua rota escolhe minutos, não quilômetros

_2027-01-01 · reportagem_

Esta apostila desmonta, um por um, os mecanismos que fazem o Google Maps saber que uma via ficou lenta sem câmera na pista e sem aviso de ninguém. Você vai acompanhar a cadeia completa: a posição que o GPS entrega, a queda de velocidade que aparece quando centenas de aparelhos caem juntos, o Map Matching que decide em qual rua cada celular está, o histórico que dá sentido ao número, o modelo da DeepMind que prevê o tempo de cada trecho e a conta de rota que pesa minutos em vez de quilômetros. Depois da leitura, você consegue explicar por que o caminho mais curto pode ser mais lento, avaliar com prudência uma via vermelha no mapa e montar estimativas por etapa no seu próximo plano, em lugar de um prazo único para o projeto inteiro.

## O contexto

O Google Maps mostra um engarrafamento quilômetros à frente sem câmera na pista, sem sensor no asfalto e sem ninguém avisar. A informação vem dos aparelhos que estão dentro dos carros: cada celular estima a própria posição a partir do sinal de satélite, e o mapa aproveita a mudança dessa posição ao longo do tempo para calcular velocidade.

A sequência tem seis movimentos. O GPS entrega posição e velocidade de cada celular. Muitos aparelhos juntos mostram a queda brusca. O Map Matching escolhe em qual rua cada aparelho está. O histórico dá sentido à leitura, porque 30 km/h não tem o mesmo significado às seis da tarde e à meia-noite. O modelo da DeepMind calcula o tempo de cada trecho. A rota escolhe minutos em vez de quilômetros.

Conhecer essa cadeia serve a duas coisas. A primeira é calibrar confiança: a cor da via sai de um cálculo sobre uma multidão de leituras, e a força dela depende de quantas leituras existem naquele pedaço de estrada. A segunda é o método de trabalho: a previsão que melhorou a navegação opera trecho por trecho, e estimar por etapa produz o mesmo efeito num plano de entrega.

## O sinal que o seu celular entrega

Tudo começa num detalhe que passa despercebido: o seu celular sabe onde você está. Ele faz isso pelo sinal de satélite, o GPS. Essa posição é uma fotografia, um ponto num instante determinado, e sozinha ela diz pouco sobre o trânsito.

Enquanto você anda, o Maps olha algo mais útil que a posição: a velocidade com que ela muda. Posições sucessivas, tomadas em horários diferentes, produzem uma medida de deslocamento. Não é preciso ler o painel do carro para chegar a essa velocidade, porque o próprio aparelho entrega o quanto ele andou em cada intervalo.

Um aparelho devagar sozinho não prova nada. Centenas devagar no mesmo lugar já viram um padrão, e é nesse padrão que a leitura do trânsito se apoia.

## Um celular devagar não significa trânsito preso

Pensa num celular andando devagar numa estrada. Talvez a pessoa tenha parado no acostamento. Talvez esteja num estacionamento. Talvez o GPS esteja só um pouco errado. Cada um desses casos explica, sozinho, uma velocidade baixa.

Sozinho, cada um desses casos é ruído. Uma leitura isolada tem explicações demais, e nenhuma delas exige que a estrada esteja travada. É o conjunto que começa a virar informação, porque motivos banais costumam não acontecer ao mesmo tempo em centenas de aparelhos.

Quando a via fica vermelha, o que mudou foi a distribuição das velocidades ali, e não a opinião de um motorista sobre o trânsito. Essa diferença importa na hora de decidir quanto confiar no mapa.

## A queda coletada: de 100 km/h para 20 km/h

![A velocidade cai de 100 km/h para 20 km/h em muitos aparelhos ao mesmo tempo.](figuras/04-a-queda-coletada-de-100-km-h-para-20-km-.png)

_A velocidade cai de 100 km/h para 20 km/h em muitos aparelhos ao mesmo tempo._

Imagine uma estrada em que os carros costumam passar a 100 km/h. De repente, um conjunto grande de celulares aparece ali a 20 km/h. Essa queda, repetida em muitos aparelhos ao mesmo tempo, é um sinal forte de que o trânsito parou.

Nenhum sensor precisou saber o motivo de cada carro. A velocidade da turma caiu, e isso basta para o mapa marcar a via como lenta. O sistema trabalha com o comportamento do conjunto, o que o torna independente de entender caso por caso.

- 100 km/h: a velocidade normal daquela via, o número que serve de referência para a comparação.
- 20 km/h: a leitura agregada dos aparelhos no mesmo trecho, o número que faz o mapa marcar a via como lenta.
- O que esse par de valores não informa: a causa da queda, quanto tempo ela vai durar e qual o tamanho da fila. O sinal diz que o trecho está lento.

## Um caso de escala: 302 mil veículos no Natal

Quem pegou a estrada entre 23 e 25 de dezembro viu isso na prática. A Ecovias previa cerca de 302 mil veículos descendo para a Baixada Santista pela Anchieta e pela Imigrantes.

Muitos dos celulares dentro desses carros viraram pontos no mapa. Muita gente na mesma via, velocidade caindo junto, e o Google Maps desenhando o congestionamento a partir desses pontos.

Os dois números têm naturezas diferentes e se encontram num ponto. A projeção de 302 mil veículos é uma estimativa de fluxo feita pela operadora da rodovia para o período. O mapa não consome essa projeção: ele lê o movimento dos aparelhos que essa projeção descreve. A densidade de veículos é o que dá força à leitura, porque a queda de velocidade só vira sinal quando aparece repetida em muitos celulares na mesma estrada.

## Map Matching: descobrir a rua de verdade

![Map Matching cruza posição, direção, velocidade e desenho das ruas para decidir a rua.](figuras/06-map-matching-descobrir-a-rua-de-verdade.png)

_Map Matching cruza posição, direção, velocidade e desenho das ruas para decidir a rua._

O Google não confia no GPS cru. O ponto escorrega perto de prédios, túneis e trevos, justamente nos lugares onde saber a rua certa é mais importante para calcular o trânsito.

A etapa que resolve isso tem nome: Map Matching. É o processo que decide em qual rua o seu celular está. O Maps cruza quatro dados: posição, direção, velocidade e desenho das ruas. Na prática, é um filtro que corrige a leitura antes de qualquer cálculo.

Imagine que o ponto marcado cai entre duas vias paralelas, uma avenida no alto e uma via expressa embaixo. A posição sozinha não resolve a dúvida. A direção diz se o movimento acompanha o eixo de uma delas, a velocidade separa trânsito de estacionamento, e o traçado da rua confirma se a sequência inteira de pontos faz sentido percorrendo aquela via. Quatro informações fracas produzem uma resposta que serve de base para o resto da conta.

Sem essa correção, a velocidade de um trecho misturaria aparelhos que estão em vias diferentes, cada uma com comportamento próprio, e a cor do mapa sairia torta.

## A velocidade do trecho, não a do carro

Com a rua certa, o Maps junta as leituras de muitos celulares, de forma anônima. Daí ele estima a velocidade de cada trecho, e não a do seu carro.

Essa troca de unidade é o que faz o sistema funcionar. O dado de entrada é individual e o dado de saída descreve o pedaço da estrada. Uma velocidade de aparelho diz pouco sobre a via; uma velocidade de trecho diz exatamente o que quem vai passar por ali precisa saber. É por isso que a informação chega antes de você chegar.

O Google descreve essa juntada como anônima: o que alimenta o cálculo é o movimento do conjunto, e a velocidade publicada no mapa pertence ao trecho, e não a um condutor identificado.

## A mesma via, outra hora: 30 km/h pode ser normal

Comparar velocidade não basta, porque a mesma leitura muda de significado conforme a hora. Andar a 30 km/h numa marginal à meia-noite é um sinal péssimo. Às seis da tarde, no meio do fluxo, pode ser normal.

Então o Maps compara a leitura com o histórico daquela via, e isso é só uma parte da previsão. O histórico funciona como régua: guarda o comportamento esperado de cada rua ao longo do dia e mede o agora contra ele.

Boa parte do valor da informação está nessa etapa, porque ela separa congestionamento de rotina. Sem referência, toda via cujo limite produz 30 km/h apareceria como problema permanente.

## A entrada da IA: o tempo de cada trecho

![Previsão de chegada até 50% mais precisa com o modelo da DeepMind, segundo o laboratório.](figuras/09-a-entrada-da-ia-o-tempo-de-cada-trecho.png)

_Previsão de chegada até 50% mais precisa com o modelo da DeepMind, segundo o laboratório._

Com a comparação no lugar, a conta ganhou reforço. Em 2020, o Google passou a usar um modelo da DeepMind para prever o tempo de cada trecho. A DeepMind é o laboratório de inteligência artificial do próprio Google. O modelo trabalha o tempo de cada trecho, um por um.

Segundo o laboratório, a previsão de chegada ficou até 50% mais precisa em cidades como Berlim, Tóquio e São Paulo. O número descreve ganho de precisão na estimativa do horário de chegada, medido em cidades grandes com malha viária densa. Não é viagem 50% mais rápida e não vale como garantia para qualquer rua de qualquer cidade.

A documentação técnica do Google sobre o assunto descreve o modelo como uma rede neural de grafo para estimar o tempo de chegada, em uso em produção no Maps. A escolha faz sentido quando você olha as etapas anteriores: a cidade entra na conta como rede de cruzamentos e trechos, e o modelo aprende padrões nessa estrutura em vez de tratar cada rua isoladamente.

## A conta da rota: o peso é o tempo

Com o tempo de cada trecho na mão, a sua rota vira uma conta simples. Os cruzamentos são pontos, os trechos são ligações, e cada ligação carrega um peso: o tempo, não a distância.

Somar o peso ao longo de um caminho e comparar o total dos caminhos possíveis é o que produz a rota sugerida. Duas estradas com o mesmo comprimento recebem totais diferentes quando uma delas tem trechos mais lentos, e a soma menor vence.

Por isso o caminho mais curto nem sempre é o mais rápido, e o Maps escolhe o outro sem você pedir. Quem ganha é o cálculo, que compara minutos em vez de quilômetros: a unidade escolhida é a que importa para quem quer chegar.

## Quando o fluxo vira, a rota se refaz

Essa conta não fica parada. Se o trânsito muda, o peso das ligações muda junto. Aí o Maps te tira de onde você está e te coloca em outra via.

Nada disso depende de alguém apontar o problema: a rota se refaz porque os números ao redor dela se refizeram. Um trecho lento vira tempo alto e derruba a escolha anterior.

Uma rota recalculada costuma ser uma troca: você aceita atravessar mais rua para gastar menos minutos. Os celulares presos no engarrafamento são, de certa forma, os sensores dessa medição, e é por isso que a recalculação aparece quase antes de você notar o problema.

## Como funciona na prática

Imagine que você sai de São Paulo para a Baixada Santista num feriado de Natal, o mesmo cenário da projeção da Ecovias, de cerca de 302 mil veículos pela Anchieta e pela Imigrantes entre 23 e 25 de dezembro.

No seu trecho, os carros costumam passar a 100 km/h. O Map Matching pega o ponto do seu aparelho, que escorrega perto de um túnel, e confirma em qual via você realmente está, antes de qualquer cálculo. Sua contribuição para o sistema é uma leitura de velocidade naquele trecho, somada de forma anônima às outras.

Quando um conjunto grande de aparelhos aparece ali a 20 km/h, o mapa compara essa leitura com o histórico da via para o horário. A comparação confirma que a queda fugiu do normal, e o trecho ganha cor. A rota que estava calculada tem o peso daquele trecho aumentado, e o caminho recomendado muda: você é desviado sem ter pedido.

Na tela, aparece o horário previsto para a chegada, resultado de um cálculo trecho por trecho feito pelo modelo da DeepMind. Cada trecho contribui com seu tempo, e o total é o que você vê como estimativa. Se o fluxo voltar ao normal, os pesos baixam e a rota pode voltar a ser a original.

- Entrada: Posição e velocidade de cada aparelho, vindas do sinal de satélite.
- Filtro: Map Matching decide a rua de cada ponto.
- Sentido: Comparação da velocidade atual com o histórico daquela via.
- Previsão: O tempo estimado de cada trecho, um por um.
- Saída: Rota escolhida pela soma de minutos, recalculada quando um peso muda.

## Linha do tempo

- 2020: o Google passou a usar um modelo da DeepMind para prever o tempo de cada trecho no Maps, e segundo o laboratório a previsão de chegada ficou até 50% mais precisa em cidades como Berlim, Tóquio e São Paulo.
- Entre 23 e 25 de dezembro: a Ecovias previa cerca de 302 mil veículos descendo para a Baixada Santista pela Anchieta e pela Imigrantes, fluxo que se transformou em pontos e leituras de velocidade no mapa.

## Quem ganha e quem perde com a conta por trecho

Ganha quem circula em via movimentada. A queda de velocidade aparece no mapa enquanto o trânsito se forma, porque a leitura vem de aparelhos que já estão ali, e não de alguém que foi verificar a estrada.

Ganha também o motorista que aceita quilômetros extras para economizar minutos. A rota recomendada é a de menor tempo acumulado, e ela muda de forma automática quando os pesos ao redor mudam.

Perde o caminho mais curto em distância, que fica em segundo plano sempre que os trechos dele estão lentos. Perde também a via com poucos aparelhos: a leitura aparece quando muitos celulares estão na mesma estrada, então uma estrada vazia de sinal é uma estrada sobre a qual o mapa tem pouco a dizer. Quem depende de rota pouco trafegada trabalha com uma estimativa mais frágil do que quem pega corredor cheio.

## O que você pode fazer

1. Troque o prazo único por estimativas por etapa: no seu próximo plano, liste os trechos da entrega e dê um tempo a cada um. Você passa a corrigir um pedaço da entrega em vez de refazer o projeto inteiro quando algo atrasa.
2. Some pesos em minutos, não em tamanho de tarefa: ao comparar dois caminhos de trabalho, some o tempo de cada etapa e escolha o menor total. O caminho mais curto em esforço deixa de ser escolhido quando ele atravessa etapas lentas.
3. Compare a leitura com o histórico antes de reagir: quando algo parecer lento, verifique como aquele trecho se comporta no mesmo horário de outros dias. Você evita tratar rotina como incidente, o erro de ler 30 km/h às seis da tarde como se fossem 30 km/h à meia-noite.
4. Exija padrão antes de concluir: trate um caso isolado como ruído e procure a mesma queda em várias leituras. Sua conclusão passa a depender do conjunto, que é onde a informação aparece.
5. Anote previsto e observado trecho por trecho: registre o tempo estimado e o tempo real de cada etapa da rota ou da entrega. Em poucos trajetos você sabe em quais trechos a estimativa é confiável.
6. Antes de pegar a estrada, confira as condições do tráfego no canal oficial da rodovia, onde a Ecovias Imigrantes mostra a situação de cada trecho e o tempo de viagem previsto para o destino.

## O que ainda não se sabe

A regra é tratar a cor da via como resultado de um cálculo. Quando a estrada passa de verde para laranja e depois vermelho, o Google Maps não está vendo o trânsito: ele está estimando o movimento de milhares de celulares, com o filtro de ruas e a comparação com o histórico. Ele não vê a via, calcula.

Os cinco pontos abaixo são o que você precisa ter em mente antes de confiar numa leitura, num número ou numa rota recalculada.

- Até 50% é o melhor caso anunciado e mede a precisão da previsão de chegada, segundo a DeepMind, em cidades como Berlim, Tóquio e São Paulo. Não equivale a viagem 50% mais curta e não vale como garantia fora dessas condições.
- A leitura depende de densidade: ela aparece quando muitos aparelhos estão na mesma estrada. Poucos celulares no trecho produzem sinal fraco, e nesse caso a ausência de vermelho significa, primeiro, que a conta teve pouco dado para trabalhar.
- Velocidade baixa de um aparelho só é ruído: acostamento, estacionamento ou GPS um pouco errado explicam a leitura isolada.
- O valor da via não é absoluto: 30 km/h é problema em um horário e rotina em outro. Antes de confiar na cor, confirme que a leitura foi comparada com o histórico daquela via.
- 302 mil veículos é projeção de fluxo da Ecovias para o período entre 23 e 25 de dezembro, e não contagem feita pelo mapa. A projeção descreve quantos aparelhos entram na estrada; a cor vem dos aparelhos que já estão nela.

## Glossário

- GPS: Sistema de posicionamento que o celular usa para estimar onde está, a partir do sinal de satélite.
- Velocidade estimada por posição: Cálculo que usa posições sucessivas do aparelho para dizer o quanto ele se moveu em cada intervalo, sem precisar do painel do carro.
- Map Matching: Processo que decide em qual rua o aparelho está, cruzando posição, direção, velocidade e o desenho das ruas.
- Trecho: Pedaço de via tratado como unidade na conta de trânsito, o nível em que velocidade e tempo são estimados.
- Histórico da via: Comportamento esperado de cada trecho ao longo do dia, usado como referência para decidir se uma leitura atual é normal ou problema.
- Rede neural de grafo: Modelo que aprende padrões sobre uma estrutura de pontos e ligações, no caso cruzamentos e trechos de rua.
- Previsão de tempo de chegada: estimativa do horário em que o trajeto termina, calculada somando o tempo previsto de cada trecho.
- Peso de uma ligação: Valor atribuído a um trecho na conta de rota, aqui o tempo, que é o que o mapa compara entre caminhos possíveis.
- DeepMind: Laboratório de pesquisa em inteligência artificial do Google, parte da Alphabet, autor do modelo usado na previsão de tempo de trecho.
- Ecovias: Operadora rodoviária que fez a projeção de fluxo para a Anchieta e a Imigrantes no período de Natal.
- Baixada Santista: Região do litoral paulista servida pela Anchieta e pela Imigrantes, destino do fluxo projetado.

## Para onde ir depois

Refaça a sequência de seis movimentos de memória, nesta ordem: posição e velocidade, queda no conjunto, Map Matching, histórico, tempo por trecho, rota por minutos. Se um elo falhar nessa reconstrução, releia a seção correspondente.

Aplique a regra da unidade de medida no seu trabalho: escolha uma entrega que hoje tem prazo único, divida em trechos e estime cada trecho separadamente. Compare o resultado com o prazo único que você daria.

Num próximo trajeto, anote o horário previsto e o horário observado trecho por trecho. Depois de alguns percursos você sabe quais trechos da sua cidade têm estimativa firme e quais dependem de poucos aparelhos para funcionar.

Para viajar, confira condições de tráfego e tempo de viagem previsto no site da Ecovias Imigrantes e a forma de pagamento do pedágio eletrônico por pórticos nas rodovias do sistema.
