# Por que 60 CPUs perderam para 60 GPUs Rubin em plasma

_2026-12-01 · noticia_

Esta apostila explica o anúncio da NVIDIA sobre o cuPlasma, uma biblioteca nova da família CUDA-X para simular como o plasma responde a campos magnéticos e radiação. Você vai entender por que simular plasma é um gargalo na pesquisa de fusão e por que o tipo de processador pesa mais que o número de máquinas. Também vai ver o que os números do anúncio medem, em qual caso valem e o que não dá para concluir deles. Ao final, saberá ler um resultado de velocidade com cuidado: em qual teste, comparado a quê e para quem vale.

## O fato

A NVIDIA anunciou o cuPlasma, uma biblioteca nova da família CUDA-X voltada à simulação de plasma. Ela foi feita para calcular como o plasma responde a campos magnéticos e à radiação, dois fatores que influenciam diretamente o comportamento do plasma em experimentos de fusão.

O desenvolvimento acontece com a Pacific Fusion, a Inertia Enterprises, o Lawrence Livermore National Laboratory, o Savannah River National Laboratory e o Princeton Plasma Physics Laboratory. O trabalho faz parte da contribuição da NVIDIA ao Genesis Mission, iniciativa do Departamento de Energia dos Estados Unidos, e se apoia no compromisso de 1 bilhão de dólares da empresa com a ciência americana ao longo de cinco anos.

Ian Buck, vice-presidente de hyperscale e computação de alto desempenho da NVIDIA, afirmou que, com o cuPlasma, a empresa leva a computação acelerada ao trabalho de fusão, com o objetivo de acelerar a ciência e a chegada da energia de fusão. Essa frase é uma declaração da empresa sobre o objetivo do trabalho, não um resultado medido.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Por que isso importa

A fusão libera energia ao transformar hidrogênio em hélio, o mesmo processo que alimenta o Sol. Reproduzir isso na Terra exige calor e pressão extremos e, muitas vezes, campos magnéticos que confinam o plasma quente. Plasma é o estado da matéria em que o gás fica tão quente que os elétrons se separam dos átomos. Para entender e controlar esse estado, os cientistas precisam conhecer a física com precisão.

Antes de testar um equipamento, os pesquisadores simulam o comportamento do plasma no computador. Uma simulação divide o espaço em muitas células, pequenos volumes onde o cálculo é feito. Quanto mais células e mais detalhe, mais cálculo é necessário. Em simulações 3D com bilhões de células, o tempo de cálculo pode virar o principal limite do trabalho. Por isso, reduzir esse tempo tem efeito direto no ritmo da pesquisa, porque permite testar mais hipóteses antes de cada experimento.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que é o cuPlasma

O cuPlasma é uma biblioteca, ou seja, um conjunto de funções prontas que outros programas podem chamar para fazer um tipo específico de cálculo. Ele foi criado para simular plasma em interação com campos magnéticos e com radiação. Em vez de cada equipe escrever esse cálculo do zero, a biblioteca oferece a parte pesada já preparada para rodar em hardware acelerado.

O nome CUDA-X indica a família de bibliotecas da NVIDIA voltadas à computação acelerada, isto é, ao uso de GPUs para executar cálculos que antes ficavam quase todos com a CPU. Na prática, o cuPlasma entra como uma peça nessa família, para um problema específico da física de plasma.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Por que a GPU acelera esse cálculo

A CPU tem poucos núcleos, cada um rápido e preparado para tarefas variadas. A GPU tem muito mais núcleos, mais simples, que executam muitas operações parecidas ao mesmo tempo. Simulações de plasma repetem o mesmo tipo de cálculo sobre um número enorme de células, e é por isso que esse trabalho se encaixa bem na GPU.

Isso não significa que toda conta fica mais rápida na GPU. O ganho depende de o problema poder ser dividido em muitas partes parecidas. Quando isso acontece, o paralelismo faz a diferença, e o anúncio atribui o ganho à computação acelerada.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O ganho de até 60 vezes em simulações 2D

![Ganho de até 60 vezes em simulações 2D, em uma única GPU.](figuras/05-o-ganho-de-ate-60-vezes-em-simulacoes-2d.png)

_Ganho de até 60 vezes em simulações 2D, em uma única GPU._

O anúncio diz que o cuPlasma acelera os cálculos de interação do plasma com campos magnéticos e radiação em até 60 vezes nas simulações 2D, em uma única GPU. A palavra "até" indica o melhor caso citado, não a média de todas as simulações.

Esse número tem um recorte claro: é 2D e é uma GPU contra a forma de execução usada como base de comparação no anúncio. Ele não vale para uma simulação 3D nem para várias máquinas. Para o leitor, a lição é olhar a dimensão do problema junto com o número, porque simulações 2D são mais simples e tendem a ter ganhos diferentes.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O caso 3D: de quatro meses para pouco mais de quatro dias

![Caso 3D: o tempo de cálculo caiu de quatro meses para pouco mais de quatro dias.](figuras/06-o-caso-3d-de-quatro-meses-para-pouco-mai.png)

_Caso 3D: o tempo de cálculo caiu de quatro meses para pouco mais de quatro dias._

O caso mais forte do anúncio é uma simulação 3D de plasma com mais de 2,2 bilhões de células. Segundo a NVIDIA, o tempo de cálculo caiu de quatro meses para pouco mais de quatro dias. O ganho de 30 vezes foi obtido com 60 GPUs NVIDIA Rubin, comparadas a 60 sistemas com CPU.

O ponto que muda a leitura é a comparação. Não é uma GPU contra uma CPU, e sim 60 contra 60. Isso mostra que o ganho vem do tipo de processador empregado em cada máquina, e não apenas de ter mais máquinas. O número é do caso 3D descrito no anúncio e não se transfere, sozinho, para outras simulações de plasma.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Escala entre GPUs e nós

Além de acelerar o cálculo numa máquina, o cuPlasma se distribui entre várias GPUs e vários nós de computação. Um nó é uma máquina dentro de um conjunto maior de computadores que trabalham juntos. Dividir a simulação entre eles permite usar mais capacidade de cálculo ao mesmo tempo.

Segundo o anúncio, essa distribuição pode chegar a 95% de eficiência. Eficiência de escala mede quanto da capacidade extra vira cálculo útil. Se a eficiência é alta, adicionar máquinas traz ganho quase proporcional. Se é baixa, parte do tempo se perde em coordenação entre as máquinas. Por isso, o número "até 95%" descreve o melhor caso do crescimento, e não uma garantia para todo cenário.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Pacific Fusion: software para simular alvos

A Pacific Fusion desenvolve um sistema de fusão acionado por pulsos. Nesse projeto, a empresa trabalha com a NVIDIA em software acelerado para simular alvos de fusão, que são as estruturas em que a reação acontece. Simular o alvo antes do experimento ajuda a prever o que vai acontecer quando o sistema for acionado.

Já há um resultado descrito no anúncio: dados de simulação da Pacific Fusion foram transformados em visualizações 3D detalhadas, com bibliotecas da NVIDIA, incluindo o Omniverse. Visualizar os dados em 3D ajuda a equipe a ler o que a simulação mostra, mesmo sem ser especialista em cada cálculo.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Lawrence Livermore e o National Ignition Facility

O Lawrence Livermore National Laboratory trabalha com a NVIDIA em cálculos de propagação de laser para o National Ignition Facility (NIF). Propagação de laser é o estudo de como o feixe se move e se transforma ao atravessar o meio, e esse cálculo define a forma do pulso que atinge o alvo.

O anúncio diz que um ganho significativo de velocidade permitiria simulações com maior resolução e mais física incluída, além de formas de pulso a laser mais precisas no NIF e mais capacidade para chegar a novos projetos de acionadores de laser. Esses são usos esperados, descritos no condicional. O anúncio não apresenta, nesse ponto, um resultado medido para o NIF.

Kim Budil, diretora do Lawrence Livermore National Laboratory, disse que a fusão por ignição abriu um novo capítulo na ciência e que ainda há perguntas em aberto sobre como a energia do laser interage com a matéria e como o plasma se comporta em condições extremas.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Princeton Plasma Physics Laboratory: instabilidades

O Princeton Plasma Physics Laboratory trabalha com a NVIDIA para entender instabilidades que podem interromper reações de fusão. Uma instabilidade é uma mudança brusca e não controlada no comportamento do plasma. Prever essas mudanças é importante porque uma reação interrompida perde o controle da condição que a mantinha.

O anúncio também diz que a equipe usa o cuPhoton para acelerar previsões de instabilidades do plasma e para ligar simulações a pesquisas experimentais. Segundo o texto, pesquisadores já concluíram as primeiras simulações com o simulador de plasma de código aberto M3D-C1 no STELLAR-SI, um cluster de computação que combina IA, computação de alto desempenho e dados experimentais.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Savannah River: o ciclo do combustível

O Savannah River National Laboratory trabalha com a NVIDIA para modelar a física que interage ao longo do ciclo do combustível da fusão, por meio do esforço Fuel Cycle FIRE. O ciclo do combustível é o conjunto de etapas que prepara, usa e trata o combustível que alimentará uma usina de fusão. Não se trata apenas de gerar energia no reator, mas também de manter o combustível funcionando de forma contínua.

Roderick Jackson, diretor associado de ciência, energia e inovação do laboratório, afirmou que transformar a pesquisa de fusão em fonte prática de energia exige uma compreensão mais profunda da física em todo o ciclo do combustível. Segundo ele, o trabalho com a NVIDIA deve ajudar pesquisadores a conectar simulações complexas e avaliar os sistemas necessários para abastecer futuras usinas.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Genesis Mission além do cuPlasma

O cuPlasma é uma parte do trabalho da NVIDIA para aproximar a energia de fusão. Pelo Genesis Mission, a empresa também ajuda pesquisadores a estudar o comportamento do plasma e a construir gêmeos digitais de máquinas de fusão. Um gêmeo digital é uma réplica virtual de um equipamento real, usada para simular o que acontece antes de mexer no equipamento de verdade.

Na Fase I do Genesis, mais de 160 projetos usam tecnologia da NVIDIA, e 120 receberam apoio da empresa em áreas como fusão, materiais, minerais críticos e física fundamental. No MIT Plasma Science and Fusion Center, a NVIDIA apoia o projeto CATALYST, que busca acelerar o simulador de plasma M3D-C1, de código aberto, mantendo sua alta fidelidade.

Na Fase II, a NVIDIA participa de uma colaboração liderada pela Commonwealth Fusion Systems (CFS) para desenvolver um gêmeo digital do SPARC, máquina de demonstração de fusão da empresa. O projeto reúne quatro laboratórios nacionais e parceiros da indústria. A CFS já usa simulação de sala de controle baseada em Omniverse e treinamento de operadores para operações de ensaio. A colaboração vai combinar dados, modelos e pipelines de visualização para ajudar a planejar experimentos e acelerar decisões entre um pulso de plasma e outro.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Os números

Cada número do anúncio mede algo específico. Leia cada um com a unidade, o caso e a comparação que o acompanham.

- Até 60 vezes: ganho de velocidade em simulações 2D, em uma única GPU. Mede o melhor caso 2D; não vale para 3D nem para várias máquinas.
- Mais de 2,2 bilhões de células: tamanho da simulação 3D do caso citado. Mede a complexidade do problema, não a velocidade do cálculo.
- De quatro meses para pouco mais de quatro dias: tempo de cálculo do caso 3D com cuPlasma. Mostra a redução de tempo naquele caso específico.
- 30 vezes: ganho do caso 3D com 60 GPUs NVIDIA Rubin, comparadas a 60 sistemas com CPU. Mede a diferença entre os dois tipos de processador com a mesma quantidade de máquinas.
- Até 95%: eficiência de escala ao distribuir o cálculo entre várias GPUs e nós. Mostra quanta capacidade extra vira cálculo útil no melhor caso.
- 160 projetos e 120 com apoio da NVIDIA: números da Fase I do Genesis Mission. Medem o alcance do programa, não o desempenho de uma simulação.
- 1 bilhão de dólares em cinco anos: compromisso da NVIDIA com a ciência dos Estados Unidos. Mede o investimento anunciado, não o retorno dele.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que muda para você

Se você não trabalha com simulação, o efeito direto é indireto: a pesquisa de fusão pode avançar mais rápido se os cálculos ficarem menores em tempo. O anúncio conecta essa velocidade ao objetivo de testar menos no escuro e refinar experimentos antes de executá-los.

Se você trabalha com cálculo pesado, a lição é prática. Exemplo: Imagine uma equipe com uma simulação 3D grande, rodando em 60 máquinas. Pelo caso do anúncio, trocar os processadores dessas máquinas por GPUs NVIDIA Rubin reduziu o tempo de cálculo de quatro meses para pouco mais de quatro dias, em comparação com 60 sistemas de CPU. Seu caso pode dar outro resultado, por isso o que você leva é a pergunta certa: quanto do tempo vem do processador e quanto vem do número de máquinas.

Exemplo: Imagine que alguém compara uma simulação 2D numa GPU com uma simulação 3D em 60 máquinas e conclui que a GPU dá 60 vezes de ganho em tudo. Essa conclusão mistura dois casos diferentes. O número de 60 vezes é do 2D; o de 30 vezes é do 3D.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que conferir

Antes de repetir qualquer número deste anúncio, confira a qual caso ele pertence. Os ganhos são de casos específicos, descritos pela própria NVIDIA.

- Os números são da NVIDIA, no próprio anúncio. Trate-os como a informação da empresa sobre os próprios testes, não como medição independente.
- Não misture os casos: 60 vezes é 2D em uma GPU; 30 vezes é o caso 3D de 2,2 bilhões de células com 60 GPUs Rubin contra 60 sistemas com CPU.
- As palavras "até" marcam o melhor caso: até 60 vezes e até 95% de eficiência não são médias.
- O ganho previsto para o NIF é descrito no condicional, como possibilidade. Não o trate como resultado já obtido.
- Os projetos com Princeton, Savannah River e Pacific Fusion são descritos como trabalhos em andamento. Espere mais resultados antes de tirar conclusões sobre eles.
- A frase sobre a chegada da energia de fusão é uma declaração de objetivo. Ela não prova que a fusão será viável comercialmente.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Glossário

- Plasma: gás tão quente que os elétrons se separam dos átomos, formando um estado da matéria com comportamento próprio.
- Fusão: reação em que núcleos leves se unem e liberam energia, como acontece no Sol.
- CUDA-X: família de bibliotecas da NVIDIA para computação acelerada por GPU.
- Biblioteca: conjunto de funções prontas que outros programas usam para executar um tipo de cálculo.
- GPU: processador com muitos núcleos simples, bom para executar muitas operações parecidas ao mesmo tempo.
- CPU: processador com poucos núcleos rápidos, preparado para tarefas variadas.
- Simulação 2D e 3D: simulação com duas ou três dimensões espaciais. A 3D costuma ter muito mais cálculo.
- Célula computacional: pequeno volume do espaço em que a simulação calcula as grandezas do plasma.
- Nó de computação: uma máquina dentro de um conjunto que trabalha junto com outras no mesmo cálculo.
- Eficiência de escala: quanto da capacidade extra de mais máquinas vira cálculo útil.
- Gargalo: a etapa que limita o ritmo do trabalho inteiro.
- Gêmeo digital: réplica virtual de um equipamento real, usada para simular antes de agir no equipamento.
- Instabilidade (de plasma): mudança brusca e não controlada no comportamento do plasma.
- Ciclo do combustível: conjunto de etapas que prepara, usa e trata o combustível de uma usina de fusão.
- National Ignition Facility (NIF): instalação de laser usada em pesquisa de fusão, citada no anúncio.

## Para onde ir depois

![Os três dados a separar ao comparar um resultado de velocidade.](figuras/17-para-onde-ir-depois.png)

_Os três dados a separar ao comparar um resultado de velocidade._

- Leia o anúncio oficial da NVIDIA no NVIDIA Blog para ver os textos completos, as citações e a lista de parceiros.
- Ao comparar qualquer resultado de velocidade, separe o tempo de cálculo, o tipo de processador e o número de máquinas, como o caso 3D do anúncio faz.
- Acompanhe os projetos citados no Genesis Mission, nas Fases I e II, para ver quais resultados forem publicados.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Além do vídeo

- Página com outras notícias da NVIDIA sem relação com fusão, como redes sem fio, geointeligência, saúde e robótica.
- Chamadas para as sessões ao vivo e para o conteúdo sobre a GTC Washington, D.C.
- Aviso sobre informações de produtos de software incluído no final do anúncio.
