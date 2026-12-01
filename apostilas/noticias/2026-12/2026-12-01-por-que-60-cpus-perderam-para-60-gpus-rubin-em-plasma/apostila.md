# Por que 60 CPUs perderam para 60 GPUs Rubin em plasma

_2026-12-01 · noticia_

Esta apostila explica o cuPlasma, a nova biblioteca CUDA-X da NVIDIA para simular como o plasma responde a campos magnéticos e radiação, e por que isso importa para a pesquisa de fusão nuclear. Você vai entender por que simular plasma era um gargalo, o que significam os números do anúncio (até 60x, 30x, 95%) e em que caso cada um vale. Também vai ver quem participa do desenvolvimento e o que cada parceiro faz. Ao final, você saberá ler um anúncio de desempenho sem confundir o ganho de um caso com o de qualquer simulação.

## O fato

A NVIDIA apresentou o cuPlasma, uma nova biblioteca da família CUDA-X. Ela serve para simular como o plasma responde a campos magnéticos e radiação. O objetivo é acelerar os cálculos usados na pesquisa de fusão. O anúncio foi publicado no blog oficial da NVIDIA, e os números desta apostila são da própria empresa, no anúncio oficial.

Quem participa: a NVIDIA desenvolve o cuPlasma com a Pacific Fusion, a Inertia Enterprises, o Lawrence Livermore National Laboratory, o Savannah River National Laboratory e o Princeton Plasma Physics Laboratory. O trabalho faz parte da contribuição da NVIDIA ao Genesis Mission, iniciativa do Departamento de Energia dos Estados Unidos que leva tecnologia de computação e engenharia a universidades, laboratórios nacionais e indústria. Ele se apoia no compromisso de 1 bilhão de dólares da NVIDIA com a ciência dos EUA ao longo de cinco anos.

Na fala de Ian Buck, vice-presidente de hyperscale e computação de alto desempenho da NVIDIA, a ideia é direta: a fusão exige que cientistas entendam e controlem a matéria em algumas das temperaturas e pressões mais extremas da Terra, e o cuPlasma leva computação acelerada a esse trabalho.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Por que isso importa: a fusão e o Sol

A fusão nuclear é o processo que transforma hidrogênio em hélio, e é ele que alimenta o Sol. Reproduzir isso na Terra exige calor e pressão extraordinários. Muitas vezes também são necessários campos magnéticos para confinar o plasma quente, ou seja, para mantê-lo no lugar enquanto ele reage.

Por isso a fusão é tão difícil. Não basta ter a ideia. É preciso prever como a matéria se comporta em condições que nenhum material comum suporta. Essa previsão é o trabalho das simulações: elas ajudam cientistas a entender as condições de fusão e a refinar os projetos dos experimentos antes de testá-los de fato.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que é plasma e por que ele é o gargalo

![O espaço é dividido em uma malha, e o cálculo é feito em cada célula, rodada após rodada.](figuras/03-o-que-e-plasma-e-por-que-ele-e-o-gargalo.png)

_O espaço é dividido em uma malha, e o cálculo é feito em cada célula, rodada após rodada._

Plasma é a matéria aquecida a ponto de os elétrons se separarem dos átomos. Ele se comporta de forma diferente de um gás comum, porque reage a campos magnéticos e à radiação ao mesmo tempo. Para simular esse comportamento, o computador precisa dividir o espaço em uma malha de células e calcular, em cada uma, como o plasma se move e reage.

Quando a simulação é 3D e usa bilhões de células, o volume de cálculo cresce muito. O gargalo, então, não é a ideia de simular, e sim o tempo que a simulação leva. Se cada rodada dura meses, cientistas testam menos hipóteses. Por isso a aceleração do cálculo pesa tanto na pesquisa.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que o cuPlasma calcula

![O cuPlasma roda dentro da família CUDA-X, sobre as GPUs da NVIDIA.](figuras/04-o-que-o-cuplasma-calcula.png)

_O cuPlasma roda dentro da família CUDA-X, sobre as GPUs da NVIDIA._

O cuPlasma acelera um tipo específico de cálculo: como o plasma interage com campos magnéticos e com a radiação. Ele não é um experimento de fusão e não gera energia. É uma ferramenta de cálculo que roda sobre GPUs da NVIDIA, dentro da família CUDA-X, que reúne bibliotecas para acelerar tarefas científicas e de engenharia.

Na prática, o ganho vem da computação acelerada aplicada a cálculos que a pesquisa já faz. Os pesquisadores continuam usando os mesmos tipos de simulação, mas conseguem executá-las em menos tempo. Isso muda quantas hipóteses cabem no cronograma de um laboratório.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Os números do anúncio

Os números abaixo são todos da NVIDIA. Cada um vale para um caso específico, e é isso que muda a leitura. Não os use como média de todas as simulações de plasma.

- Até 60x em simulações 2D numa única GPU: o anúncio fala em ganho de até 60 vezes, ou seja, um teto para esse tipo de simulação, em uma única GPU. Não é um ganho médio e não vale para simulações 3D.
- 30x em uma simulação 3D: com mais de 2,2 bilhões de células computacionais, o cálculo usou 60 GPUs Rubin da NVIDIA e foi comparado a 60 sistemas baseados em CPU. O ganho é de 30 vezes. Em termos de tempo, a simulação caiu de quatro meses para pouco mais de quatro dias.
- Mais de 2,2 bilhões de células: células computacionais são as pequenas divisões do espaço da simulação. Quanto mais células, mais detalhada a simulação e mais cálculo ela exige. Esse número mostra o tamanho do problema, não a velocidade.
- Até 95% de eficiência: indica quanto do ganho se mantém quando o cálculo é distribuído entre várias GPUs e vários nós. Quanto mais perto de 95%, mais da capacidade extra vira cálculo útil. Ele é o valor máximo citado pela NVIDIA, não uma garantia para qualquer configuração.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Escala: de uma GPU a vários nós

Uma simulação grande não cabe bem em uma única máquina, nem em uma única GPU. O cuPlasma distribui o cálculo entre várias GPUs e vários nós de computação, que são computadores ligados em conjunto para dividir o mesmo trabalho.

A eficiência é o que decide se essa divisão compensa. Segundo a NVIDIA, a eficiência pode chegar a 95% nesse crescimento. Se você soma máquinas e a eficiência cai muito, a conta deixa de ser vantajosa. Por isso o número de máquinas, sozinho, diz pouco.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Parceiros e frentes de trabalho

Cada parceiro entra em um ponto diferente da cadeia da fusão. Isso ajuda a entender por que o cuPlasma não serve para um único tipo de problema.

- Pacific Fusion: desenvolve um sistema de fusão acionado por pulsos e trabalha com a NVIDIA em software acelerado para simulações de alvos de fusão.
- Lawrence Livermore National Laboratory: estuda cálculos de propagação de laser para o National Ignition Facility (NIF). Segundo o anúncio, um ganho de velocidade permitiria simulações com mais resolução e mais física, para formas de pulso de laser mais precisas e para explorar novos projetos de drivers de laser.
- Princeton Plasma Physics Laboratory: investiga instabilidades que podem interromper reações de fusão. Esse trabalho usa cuPhoton para acelerar previsões de instabilidade de plasma e para ligar a simulação à pesquisa experimental.
- Savannah River National Laboratory: modela a física que interage no ciclo do combustível da fusão, pelo esforço chamado Fuel Cycle FIRE. Segundo Roderick Jackson, diretor associado do laboratório, a ideia é conectar simulações complexas e avaliar os sistemas necessários para abastecer futuras usinas de fusão.
- Inertia Enterprises: uma das empresas que desenvolvem o cuPlasma junto com a NVIDIA.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O restante do trabalho da NVIDIA na Genesis Mission

O cuPlasma é uma parte de um trabalho maior. Pela Genesis Mission, a NVIDIA também ajuda pesquisadores a estudar o comportamento do plasma e a construir gêmeos digitais de máquinas de fusão. Um gêmeo digital é uma réplica virtual de um equipamento real, usada para testar situações antes de levá-las ao equipamento.

Na Genesis Phase I, mais de 160 projetos usam tecnologia da NVIDIA, e 120 receberam apoio da empresa em áreas como fusão, materiais, minerais críticos e física fundamental. No MIT Plasma Science and Fusion Center, a NVIDIA apoia o projeto CATALYST, que busca acelerar o simulador de plasma M3D-C1, de código aberto, sem perder fidelidade. Pesquisadores já concluíram as primeiras simulações com o M3D-C1 no STELLAR-SI, um cluster de computação que combina IA, computação de alto desempenho e dados experimentais.

Na Genesis Phase II, a NVIDIA participa de uma colaboração liderada pela Commonwealth Fusion Systems (CFS) para desenvolver um gêmeo digital do SPARC, a máquina de demonstração de fusão da empresa. O projeto reúne quatro laboratórios nacionais e parceiros da indústria. A CFS já usa simulação de sala de controle baseada em Omniverse para operações de ensaio. A colaboração vai combinar dados, modelos e pipelines de visualização para ajudar a planejar experimentos e acelerar decisões entre os pulsos de plasma.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que muda para você

![Simulação 3D com mais de 2,2 bilhões de células: de quatro meses para pouco mais de quatro](figuras/09-o-que-muda-para-voce.png)

_Simulação 3D com mais de 2,2 bilhões de células: de quatro meses para pouco mais de quatro_

Exemplo: imagine um laboratório que precisa testar uma configuração de plasma em 3D com mais de 2,2 bilhões de células. Antes, a simulação levava quatro meses. Com o caso descrito pela NVIDIA, ela passa a levar pouco mais de quatro dias, usando 60 GPUs Rubin em vez de 60 sistemas com CPU. Nesse caso, a equipe pode testar muito mais hipóteses no mesmo período.

Esse exemplo vale para esse caso, com esses números. Se a sua simulação for 2D, ou se usar outra configuração de máquinas, o ganho pode ser outro, e o anúncio não o garante. O que muda para você é a forma de ler o resultado: antes de concluir que um ganho vale para tudo, confira em qual caso ele foi medido.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que fazer hoje

1. Leia o anúncio oficial no blog da NVIDIA, em blogs.nvidia.com/blog/genesis-mission-fusion-research. Resultado esperado: você localiza o trecho de cada número e identifica o caso a que ele se refere.
2. Separe os números em dois grupos: os que medem uma única GPU ou um caso 2D (até 60x) e os que medem um caso 3D com GPUs contra CPUs (30x). Resultado esperado: você consegue explicar, sem ajuda, por que os dois não se comparam.
3. Ao citar o anúncio, escreva a comparação completa, com o caso, o hardware e o que foi comparado a quê. Resultado esperado: quem lê o seu texto não confunde o ganho de um teste com o ganho de qualquer simulação.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## O que conferir

- Fato ou hipótese: os números de velocidade (60x, 30x) e de eficiência (95%) são afirmações da NVIDIA sobre os próprios testes. Trate-os como dados do fabricante até ver a metodologia completa.
- Recorte do caso: o 30x vale para uma simulação 3D com mais de 2,2 bilhões de células, com 60 GPUs Rubin contra 60 sistemas com CPU. Não transfira esse número para outras simulações ou outras máquinas.
- Ganho máximo, não médio: a expressão 'até 60x' indica o teto em simulações 2D numa única GPU. Não a use como expectativa para o seu caso.
- Estado do trabalho: vários projetos citados no anúncio, como o de instabilidades e o do NIF, são descritos como trabalhos em andamento. Não os apresente como resultados prontos.
- Revisão humana: se você for publicar uma comparação de desempenho, confira os números no anúncio oficial e preserve o caso em que cada um foi medido.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Glossário

- Plasma: gás tão aquecido que os elétrons se separam dos átomos, e que reage a campos magnéticos.
- Fusão nuclear: processo que une núcleos leves, como o hidrogênio, para formar núcleos mais pesados, como o hélio. É a energia do Sol.
- CUDA-X: família de bibliotecas da NVIDIA para acelerar tarefas científicas e de engenharia em GPUs.
- GPU: processador que executa muitos cálculos ao mesmo tempo. É o tipo de chip que a NVIDIA fabrica.
- CPU: processador de uso geral, usado como base de comparação nos testes do anúncio.
- Simulação 2D e 3D: simulação em um plano ou em um volume. A versão 3D é mais detalhada e exige muito mais cálculo.
- Célula computacional: uma pequena divisão do espaço da simulação. Mais células significam mais detalhe e mais cálculo.
- Nó de computação: um computador dentro de um conjunto que divide o mesmo trabalho com outros.
- Eficiência de escala: fração do ganho que se mantém quando o cálculo é distribuído entre mais máquinas.
- Gêmeo digital: réplica virtual de um equipamento real, usada para testar situações antes de levá-las ao equipamento.
- Genesis Mission: iniciativa do Departamento de Energia dos Estados Unidos que reúne universidades, laboratórios nacionais e indústria em torno de pesquisa com computação e IA.

## Para onde ir depois

- Leia o anúncio completo no blog oficial da NVIDIA, em blogs.nvidia.com/blog/genesis-mission-fusion-research, e compare cada número com o caso em que ele aparece.
- Pratique a leitura de anúncios de desempenho: para cada número, anote o caso, o hardware, o que foi comparado a quê e o que não dá para concluir dele.
- Acompanhe os parceiros citados no anúncio nas frentes de trabalho que eles descrevem, como a propagação de laser no NIF e o ciclo do combustível.

Fonte: <https://blogs.nvidia.com/blog/genesis-mission-fusion-research/>

## Além do vídeo

- Citação de Kim Budil, diretor do Lawrence Livermore National Laboratory: a fusão por ignição abriu um novo capítulo na ciência, com perguntas ainda abertas sobre como a energia do laser interage com a matéria.
- Citação de Roderick Jackson, diretor associado do Savannah River National Laboratory, sobre a necessidade de entender melhor a física do ciclo do combustível.
- Lista de notícias relacionadas e links de sessões ao vivo do GTC Washington, D.C., que aparecem na página do anúncio e não tratam do cuPlasma.
