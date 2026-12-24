# Troque o chute do primeiro olhar por um conferidor

_2026-12-24 · reportagem_

Esta apostila explica, do zero, o que a segunda turma do Google AI Residency entregou e por que uma das descobertas delas atravessa o seu dia de trabalho: a mesma imagem armada que derruba a leitura de um modelo de visão computacional também engana uma pessoa com poucos segundos de olhar. Você vai entender o que é exemplo adversarial, por que a olhada rápida é um regime próprio de visão humana e o que o experimento demonstra e não demonstra. Vai aprender também os três resultados de treino e de robótica anunciados pelo Google Research em 9 de outubro de 2018: a inicialização Delta-Orthogonal, que permitiu treinar CNNs comuns com 10.000 camadas; o batch maior do SGD, que corta o número de atualizações em uma ordem de magnitude; e o algoritmo Leave no Trace, que treina o robô a não entrar em estado do qual não consegue voltar. No fim, você sai com um método simples para decisões que hoje saem em segundos e com a lista exata do que conferir antes de confiar em um resultado de primeira olhada, inclusive em resposta de IA.

## O contexto

Em 2016, o Google recebeu a turma inaugural do Google Brain Residency: um grupo seleto de 27 pessoas num programa de 12 meses desenhado para dar o pontapé inicial em uma carreira de pesquisa em aprendizado de máquina e aprendizado profundo. O formato era o de imersão longa em pesquisa, não o de curso: a pessoa entra aprendendo a fazer pesquisa, dentro de um time de pesquisa.

O programa cresceu rápido e mudou de lógica. De Brain Residency ele passou a Google AI Residency, e a mudança de nome acompanhou a mudança de desenho: em vez de um grupo isolado, o residente se embute nos vários times do Google que trabalham com aprendizado de máquina e suas aplicações. O morador do programa deixa de observar pesquisa de fora e passa a produzir dentro de um time real.

Em 9 de outubro de 2018, o blog oficial do Google Research publicou um balanço da segunda turma. O post reúne quatro frentes de trabalho: um estudo sobre o efeito de exemplos adversariais na percepção visual humana; um algoritmo que permite a robôs aprender mais com segurança, evitando estados dos quais não conseguem se reconfigurar; métodos de inicialização que viabilizam o treino de redes com profundidades que a própria fonte chama de inéditas, de mais de 10 mil camadas; e um método que torna o treino mais escalável com mini-batches maiores, aplicado ao ResNet-50 em ImageNet.

Isso importa fora do laboratório por dois motivos. Primeiro, porque as quatro frentes tratam das mesmas três perguntas de quem trabalha com IA no dia a dia: onde a leitura de um modelo é frágil, quanto tempo e quanto dinheiro custam treinar e ajustar um modelo, e o que acontece quando um sistema autônomo age num mundo que ele não consegue desfazer. Segundo, porque uma dessas descobertas não fica do lado da máquina: ela atravessa para o lado humano e descreve um golpe que pega quem olha rápido, que é exatamente como a maioria das decisões de trabalho acontece.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## A imagem que engana a máquina

Um exemplo adversarial é uma imagem sobre a qual foi calculado e somado um ruído por cima. O ruído não é aleatório: ele é montado com um objetivo, que é fazer o modelo errar a leitura. Para o olho, o arquivo continua sendo a mesma imagem; para o modelo, a conta que ele faz sobre os pixels passa a levar a outra lugar. A pesquisa descreve isso como uma imagem armada para induzir o erro.

O ponto que costuma escapar na primeira compreensão é onde o ataque acerta. O alvo é a leitura que a IA faz do arquivo de imagem, e não o próprio arquivo, o armazenamento ou a transmissão. Isso muda completamente a conversa sobre segurança em visão computacional, porque um sistema que só verifica a integridade do arquivo, que confere se a imagem chegou inteira, continua passando no teste enquanto a decisão que ele toma a partir daquela imagem já está errada.

É essa a lógica por trás do trabalho "Adversarial Examples that Fool both Computer Vision and Time-Limited Humans", aceito no NIPS 2018. A demonstração começa pela máquina e não para nela.

Imagine que um sistema lê o rótulo de um produto para catalogar itens. Uma versão adversarial da mesma foto pode manter o rótulo legível para você e ainda assim fazer o classificador entregar outra categoria. O caso serve para fixar o conceito: o que foi atacado foi a leitura, não o arquivo.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## A virada humana: a olhada rápida cai no mesmo golpe

A parte que torna o estudo diferente de um resultado de segurança de modelos é que o mesmo experimento foi levado a pessoas. O Google descreve, pela primeira vez, a suscetibilidade da visão humana com tempo limitado a exemplos adversariais. A palavra-chave aqui é tempo limitado: o regime testado é o da olhada curta, não o da leitura demorada.

Isso derruba uma intuição bastante comum, que é a de que a olhada rápida é só a olhada demorada em versão reduzida. Não é. A percepção em poucos segundos é um processo diferente, com outra economia de informação, e é justamente esse processo que o estudo mostra ser vulnerável ao mesmo tipo de imagem que engana a máquina. A conferida longa continua sendo outra coisa, e o achado não afirma nada sobre ela.

O motivo pelo qual isso importa para quem não faz pesquisa é o volume de decisões que hoje vivem nesse regime de segundos: conferir um print enviado pelo cliente, bater o olho num relatório antes de uma reunião, aprovar a foto de um produto para publicação. Nessas três situações a pessoa está no regime em que o efeito foi demonstrado, e não no regime da leitura cuidadosa.

Há um desdobramento que vale separar com clareza: a mesma pressa é usada depois, para corrigir ou validar a resposta de uma IA. Nesse caso, o erro deixa de ser um acidente de percepção e passa a ser um método de trabalho, a pessoa confia na primeira olhada para julgar tanto a imagem quanto a saída do modelo.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## Redes de 10.000 camadas sem truque especial

Treinar uma rede neural muito funda costuma exigir uma série de ajustes finos: cuidados com a escala dos pesos, com a propagação do sinal, com o que a rede lembra depois de muitas transformações. A inicialização é o momento em que os pesos da rede nascem, antes de o treino começar, e é dela que depende se uma rede funda vai conseguir aprender desde o primeiro passo ou vai colapsar antes de exibir comportamento útil.

O resultado anunciado é que extremamente CNNs profundas podem ser treinadas sem o uso de nenhum truque especial, simplesmente usando uma inicialização desenhada para isso, chamada Delta-Orthogonal. Com ela, a equipe treinou CNNs comuns, redes convolucionais na sua forma padrão, chamadas no texto original de vanilla, em profundidades que a fonte caracteriza como inéditas, de mais de 10 mil camadas. O trabalho foi aceito no ICML 2018, com o título "Dynamical Isometry and a Mean Field Theory of CNNs: How to Train 10,000-Layer Vanilla Convolutional Neural Networks".

Para ler esse resultado corretamente, separe duas coisas que nele estão juntas. Uma é a profundidade alcançada, que a fonte apresenta como inédita para CNNs comuns. A outra é o método, que é uma inicialização: o ganho vem de como a rede nasce, não de um novo tipo de camada ou de um artificio de arquitetura.

As curvas apresentadas no anúncio mostram teste em linha contínua e treino em linha tracejada, nos conjuntos MNIST, em cima, e CIFAR10, embaixo. Elas são a evidência de que o treino de fato convergiu nesses dois conjuntos, e não de que a rede funcione em qualquer tarefa, o que muda na prática é que a profundidade deixou de ser um obstáculo intransponível quando a inicialização é a adequada.

O leitor que treina modelo deve ler isso como uma mudança no ponto de partida: antes de procurar arquitetura nova, a pergunta útil é se a inicialização usada sustenta a profundidade que você quer.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## Batch maior em vez de baixar a taxa de aprendizado

No treino com SGD, o batch size é o lote de exemplos que entra junto em cada atualização dos parâmetros. A prática clássica para fazer o treino convergir bem é ir diminuindo a taxa de aprendizado ao longo do caminho, o chamado decaimento. O trabalho da turma inverte essa prioridade: em vez de decair a taxa de aprendizado, aumentar o batch.

O método descrito é uma sequência de regras simples de escalonamento que aumenta o batch size do SGD e reduz em uma ordem de magnitude o número de atualizações de parâmetro necessárias para treinar o modelo, sem sacrificar a acurácia no conjunto de teste. Menos atualizações significam menos voltas pelo mesmo dado e, por consequência, menos tempo de máquina até o modelo pronto. A redução do número de atualizações por uma ordem de magnitude é aproximadamente dez vezes menos atualizações.

O efeito prático anunciado é a redução do tempo de treino. Isso foi demonstrado aplicando o método ao ResNet-50 treinado em ImageNet, em comparação com o treino padrão: o treino ficou mais curto mantendo a acurácia de teste. Para quem paga por horas de GPU, tempo de treino é custo, então esse é o resultado que fala diretamente com orçamento de treinamento.

A condição de uso está embutida na própria formulação: a promessa de custo menor só vale acompanhada da cláusula "sem sacrificar a acurácia no conjunto de teste". Trocar batch, taxa e calendário de escalonamento por conta própria, sem medir acurácia de teste, é um caminho para reduzir atualizações e ganhar um modelo pior.

O trabalho se chama "Don't Decay the Learning Rate, Increase the Batch Size" e foi aceito no ICLR 2018.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## Robôs que aprendem a não entrar em estado sem volta

Em aprendizado por reforço, o agente aprende por tentativa recebendo recompensa pelo resultado. O problema de segurança que a equipe atacou é que um robô pode tomar ações que ele mesmo não consegue desfazer: uma manobra que derruba, que trava, que deixa o sistema numa configuração da qual não há rotina de reset disponível.

O algoritmo apresentado treina o robô a evitar estados dos quais não é possível se resetar, o que torna o aprendizado mais seguro. O trabalho se chama "Leave no Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning" e foi aceito no ICLR 2018. A lógica é transformar a reversibilidade em parte do objetivo que o agente aprende, em vez de tratar o reset como algo que só existe no ambiente de simulação.

Para quem opera um agente autônomo mexendo em sistema real, o princípio se traduz em algo operacional e não teórico: planejar o caminho de volta antes de agir. Se não existe rota para voltar ao estado anterior, a ação não deveria estar no repertório que o agente considera.

Esse é o item do pacote que mais diretamente conversa com agentes de software que executam ações em produção, e a leitura correta é de princípio de projeto, não de resultado disponível para uso no seu ambiente: o que o anúncio descreve é o algoritmo aceito na conferência, aplicado a robôs.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## Como funciona na prática

Imagine que você precisa aprovar um print que o cliente mandou com um número de pedido e um valor. Você abre, lê o número com o olho treinado, vê que o valor "parece certo" e aprova. Toda essa sequência acontece em segundos, que é exatamente o regime de tempo limitado no qual o estudo demonstra a suscetibilidade da visão humana a exemplos adversariais.

O que a descoberta permite concluir sobre essa cena é específico: a sua primeira olhada, nesse regime, é aposta, não prova. Ela não funciona como uma conferida demorada encurtada, é outro processo perceptivo, e é ele que o trabalho mostra vulnerável ao mesmo tipo de imagem que engana o modelo.

Agora acrescente a segunda camada, que é onde a maioria das pessoas trabalha hoje: depois de aprovar o print, você cola uma pergunta numa IA, recebe a resposta e usa o mesmo reflexo rápido para validar ou corrigir a saída. Aí o padrão deixa de ser um acidente de percepção e vira método de trabalho, com a mesma fragilidade nos dois lados, a imagem de entrada e a resposta que você confere.

O que esse exemplo não autoriza é concluir que toda conferida rápida está errada ou que qualquer print adulterado vai te enganar. O recorte do achado é o da olhada com tempo limitado, demonstrado para imagens adversariais construídas para esse fim, num experimento conduzido pelo Google Research.

O movimento útil que o exemplo ensina é de projeto de processo, não de desconfiança geral: identificar quais decisões do seu dia nascem em segundos e tratar essas como classe própria, com regra própria, separada das decisões que você tem tempo de ler.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## Linha do tempo

- 2016, o Google recebe a turma inaugural do Google Brain Residency: 27 pessoas, programa de 12 meses, em Mountain View, Califórnia, com foco em dar início a carreira de pesquisa em aprendizado de máquina e aprendizado profundo.
- 2017, a turma de 2017 de Google AI residents aparece no anúncio participando da Neural Information Processing Systems Conference, realizada em Long Beach, Califórnia.
- 9 de outubro de 2018, o blog do Google Research publica o balanço da segunda turma, com os trabalhos aceitos em NIPS 2018, ICLR 2018 e ICML 2018.
- Junho de 2018, as mesas deixadas pela turma de 2017, que se formou e seguiu carreira, são ocupadas pela turma de 2018.
- Turma de 2018, primeira turma embutida em times espalhados pelos escritórios globais do Google, em áreas como percepção, algoritmos e otimização, linguagem e saúde.
- 7 de novembro de 2019, o post da terceira turma informa que o programa saiu de 27 pessoas em 2016 para quase 100 residentes em nove localidades ao redor do mundo.

Fonte: <https://research.google/blog/highlights-from-the-3rd-cohort-of-the-google-ai-residency-program/>

## Os números

Os números que sustentam a história vêm todos dos anúncios oficiais do Google Research, um sobre a segunda turma e outro sobre a terceira. Cada um vale só para o recorte em que foi anunciado, o que diferencia um dado útil de um número decorativo.

- 27 pessoas na turma inaugural, em 2016, é o tamanho do grupo inicial do programa em Mountain View; diz o ponto de partida, não o rendimento individual.
- 12 meses, a duração do programa de residência, o que situa o resultado como produto de um ano de trabalho contínuo de pesquisa e não de um projeto curto.
- Mais de 10 mil camadas (10K+), a profundidade de CNNs comuns treinadas com a inicialização Delta-Orthogonal sem truques especiais; a fonte qualifica essa profundidade como inédita e as curvas apresentadas são de MNIST e CIFAR10.
- Uma ordem de magnitude, a redução do número de atualizações de parâmetro ao escalar o batch do SGD, aproximadamente dez vezes menos atualizações, obtida sem sacrificar a acurácia no conjunto de teste.
- ResNet-50 em ImageNet, o caso em que o método de batch maior foi aplicado para reduzir o tempo de treino em relação ao treino padrão; o resultado anunciado vale para essa configuração.
- Quatro frentes de trabalho anunciadas para a segunda turma, percepção visual humana com exemplos adversariais, aprendizado por reforço seguro, inicialização para redes muito fundas e treino escalável com mini-batches maiores.
- NIPS 2018, ICLR 2018 e ICML 2018, as conferências que aceitaram os trabalhos divulgados; o ICLR 2018 recebe dois dos quatro.
- Nove localidades, a quantidade de lugares onde o programa tinha residentes no anúncio da terceira turma.
- Quase 100 residentes, o tamanho do programa no post de 7 de novembro de 2019, contra 27 na largada em 2016, no mesmo programa de 12 meses.
- Três destinos profissionais listados para os participantes, além da indústria, programas de doutorado, academia e organizações sem fins lucrativos.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## Quem ganha e quem perde

Ganha quem treina modelo e cuida de orçamento de GPU. A combinação de inicialização adequada com batch maior ataca os dois gargalos que mais custam dinheiro: a profundidade que antes exigia artificio e o número de atualizações até a convergência. Menos atualizações por uma ordem de magnitude, mantendo a acurácia de teste, é exatamente o tipo de ganho que vira linha menor numa planilha de custo de treino.

Ganha quem projeta agentes autônomos, porque o trabalho sobre estados sem volta formula como requisito de aprendizado algo que costuma ser tratado como sorte de ambiente: a reversibilidade da ação. Quem opera agente mexendo em sistema real ganha um critério de projeto claro, planejar o caminho de volta antes de agir.

Ganha, em termos de conhecimento, qualquer pessoa que depende de olhar rápido para decidir. Saber que a olhada curta é um regime próprio e demonstradamente vulnerável permite redesenhar o processo, em vez de depender de cuidado genérico.

Perde o fluxo de trabalho que não tem etapa de dupla checagem. Se a aprovação de um print, de uma fatura ou de uma foto depende de um único olhar em segundos, essa etapa está no regime em que o efeito se manifesta, e o processo continua igual enquanto o entendimento mudou.

Perde, ainda, a validação rápida de resposta de IA. Usar a mesma pressa para conferir a saída de um modelo transforma um viés perceptivo em rotina: o erro deixa de acontecer por acidente e passa a ser reproduzido de propósito, porque o método depende dele.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## O que ainda não se sabe e o que conferir antes de confiar

Recorte do achado é o primeiro ponto. A demonstração de suscetibilidade vale para a visão humana com tempo limitado, a olhada rápida, e não para toda conferida que uma pessoa faz. Ler o resultado como "olhos humanos são inúteis" é extrapolar além do que foi mostrado, assim como ler como "todo print pode estar adulterado" também é.

Origem e natureza da publicação são o segundo ponto. Os resultados saem do blog oficial do Google Research, descrevem trabalhos de um programa do próprio Google e a produção da segunda turma é apresentada como múltiplos trabalhos publicados em conferências de aprendizado de máquina, robótica e saúde, o anúncio traz os temas em destaque, não uma contagem exaustiva. Compare o que está escrito com o que cada trabalho, lido na fonte, sustenta.

Depth sem comparação é o terceiro ponto. A profundidade de 10 mil camadas é qualificada pela fonte como inédita para CNNs comuns treinadas sem truque especial; a caracterização vem de quem fez o anúncio. As curvas apresentadas são de MNIST e CIFAR10, que são conjuntos pequenos e bem conhecidos, então o resultado fala de viabilidade de treino nessas condições.

Custo e tempo são o quarto ponto. O anúncio afirma redução do número de atualizações em uma ordem de magnitude e redução do tempo de treino ao aplicar o método ao ResNet-50 em ImageNet, sem sacrificar a acurácia de teste. Isso é comparação com o treino padrão na configuração descrita, e não um número de velocidade garantido para outro modelo, outro conjunto ou outro hardware.

O que continua sendo hipótese, e não fato anunciado, é a transposição direta dos quatro resultados para o seu ambiente de produção. O princípio de evitar estados sem volta foi demonstrado com robôs; a fragilidade da olhada rápida foi demonstrada em experimento. Aplicar qualquer um dos dois a outro contexto é decisão sua, que precisa de teste próprio.

Onde entra revisão humana: Nas decisões que saem em segundos, exatamente o regime demonstradamente vulnerável. É ali que uma segunda conferida ou um tempo mínimo de leitura custa pouco e cobre a fragilidade que o estudo descreve.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## O que você pode fazer

As ações abaixo não dependem de infraestrutura nem de conhecimento de pesquisa. Elas atacam o único ponto do estudo que você controla diretamente: o regime de tempo em que a sua decisão acontece.

1. Anote as decisões do seu dia que saem em segundos, conferir um print do cliente, bater o olho num relatório, aprovar a foto de um produto. Resultado esperado: uma lista concreta dos pontos onde a sua primeira olhada hoje funciona como prova, quando o estudo mostra que ela é aposta.
2. Defina um tempo mínimo de leitura para cada item dessa lista antes de dar o ok. Resultado esperado: a decisão sai do regime de olhada curta, que é justamente onde o efeito adversarial foi demonstrado na visão humana.
3. Peça uma segunda conferida antes do ok nos itens de maior impacto. Resultado esperado: outra pessoa, com outro olhar e outro tempo, cobre o ponto que a sua primeira olhada não cobre sozinho.
4. Quando a resposta vier de uma IA, não use o reflexo rápido para validar nem para corrigir. Resultado esperado: você para de usar a mesma pressa que gera o erro na entrada para julgar a saída, e a conferida passa a ter conteúdo em vez de sensação de certo.
5. Em trabalho com agentes que mexem em sistema real, planeje o caminho de volta antes de agir. Resultado esperado: nenhuma ação entra no repertório sem uma rota conhecida para voltar ao estado anterior, seguindo o princípio do algoritmo que treina o robô a evitar estados dos quais não dá para resetar.
6. Leia o anúncio e os trabalhos citados pelos nomes antes de repetir um número em reunião. Resultado esperado: você cita o valor com o recorte dele anexado, em vez de citar o número solto.

Fonte: <https://research.google/blog/highlights-from-the-google-ai-residency-program>

## Glossário

- Exemplo adversarial: Imagem sobre a qual se calcula e se soma um ruído para fazer um modelo errar a leitura.
- Visão computacional: Área da IA que faz o computador extrair informação de imagens e vídeos.
- CNN (rede convolucional): Tipo de rede neural usada para processar imagem, empilhando camadas de transformação.
- CNN vanilla: A rede convolucional na sua forma padrão, sem os artifícios de arquitetura que costumam ser necessários em redes muito fundas.
- Camada: Uma etapa de transformação que os dados atravessam dentro da rede; mais camadas significa rede mais funda.
- Inicialização de pesos: A maneira como os valores internos da rede nascem, antes de o treino começar.
- Delta-Orthogonal: A inicialização usada no trabalho, que permitiu treinar CNNs comuns com mais de 10 mil camadas sem truque especial.
- SGD: O método de treino que atualiza os parâmetros do modelo a partir de um lote de exemplos por vez.
- Batch size (mini-batch): A quantidade de exemplos que entra junto em cada atualização do parâmetro.
- Taxa de aprendizado (learning rate): O tamanho do passo que o modelo dá em cada atualização.
- Decaimento da taxa: A prática clássica de ir reduzindo a taxa de aprendizado ao longo do treino, que o trabalho substitui pelo batch maior.
- Atualização de parâmetro: Um passo de ajuste do modelo; "uma ordem de magnitude" menos atualizações significa cerca de dez vezes menos passos.
- Acurácia de teste: O desempenho medido na parte dos dados que o modelo não usou para aprender.
- Conjunto de teste: A porção de dados reservada só para medir, sem treino.
- MNIST: Conjunto clássico de imagens manuscritas de dígitos, usado para medir treino de redes de imagem.
- CIFAR10: Conjunto clássico de imagens coloridas em dez classes, também usado para medir treino.
- ImageNet: Base grande de imagens rotuladas usada como referência para treinar e avaliar modelos de visão.
- ResNet-50: Arquitetura de rede convolucional com 50 camadas, usada no anúncio como o caso em que o treino ficou mais curto.
- Aprendizado por reforço: Forma de treino em que o agente age, recebe recompensa pelo resultado e ajusta a conduta.
- Reset: Voltar a um estado anterior conhecido; no trabalho, o robô aprende a evitar estados dos quais não é possível resetar.
- Google Brain Residency: Nome do programa criado em 2016, que depois evoluiu para Google AI Residency.
- NIPS 2018, ICLR 2018 e ICML 2018: Conferências de pesquisa em aprendizado de máquina que aceitaram os trabalhos divulgados; a NIPS é a Neural Information Processing Systems Conference.

Fonte: <https://research.google/blog/highlights-from-the-3rd-cohort-of-the-google-ai-residency-program/>

## Para onde ir depois

- Leia o anúncio do Google Research sobre a segunda turma, de 9 de outubro de 2018, que traz os quatro resultados em destaque com os trabalhos de origem.
- Compare com o post da terceira turma, de 7 de novembro de 2019, para ver a escala do programa: de 27 residentes em 2016 para quase 100 em nove localidades.
- Leia os quatro trabalhos pelos nomes: "Adversarial Examples that Fool both Computer Vision and Time-Limited Humans" (NIPS 2018), "Leave no Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning" (ICLR 2018), "Don't Decay the Learning Rate, Increase the Batch Size" (ICLR 2018) e "Dynamical Isometry and a Mean Field Theory of CNNs: How to Train 10,000-Layer Vanilla Convolutional Neural Networks" (ICML 2018).
- Pratique em uma semana: Escolha uma das decisões de segundos que você anotou e aplique o tempo mínimo de leitura nela, toda vez.
- Teste o princípio de reversibilidade em um agente seu: liste as ações que ele pode executar e marque quais não têm caminho de volta.
- Para acompanhar esse tipo de resultado na fonte, siga as conferências citadas, NeurIPS, ICLR e ICML, e os balanços de programa de pesquisa publicados em blogs oficiais.
- Aprofunde os conceitos que aparecem aqui como base: inicialização de pesos, batch size no SGD e avaliação por acurácia de teste.

Fonte: <https://research.google/blog/highlights-from-the-3rd-cohort-of-the-google-ai-residency-program>

## Além do vídeo

- As curvas exibidas no anúncio usam linha contínua para teste e linha tracejada para treino, nos conjuntos MNIST, em cima, e CIFAR10, embaixo.
- O título completo do trabalho de profundidade: "Dynamical Isometry and a Mean Field Theory of CNNs: How to Train 10,000-Layer Vanilla Convolutional Neural Networks".
- A foto dos residentes de 2017 na Neural Information Processing Systems Conference de 2017, em Long Beach, Califórnia.
- As mesas da turma de 2017, formada e seguida para a próxima etapa da carreira, foram ocupadas pela turma de 2018 em junho.
- As áreas dos times da turma de 2018 listadas nominalmente: percepção, algoritmos e otimização, linguagem e saúde.
- O anúncio qualifica a profundidade alcançada com a inicialização Delta-Orthogonal como inédita, usando a expressão "unprecedented depths of 10K+ layers".
- O post descreve o objetivo original do programa em 2016 como dar início a carreira em aprendizado de máquina e aprendizado profundo, e não como formar engenheiros de aplicação.
