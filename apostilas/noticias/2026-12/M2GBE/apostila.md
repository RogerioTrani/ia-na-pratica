# O cérebro do robô cabia em 8 GB — e o braço agiu sozinho

_2026-12-18 · noticia_

A Multiverse Computing ajustou o Ash-Droid, um modelo de visão-linguagem-ação de 1,51B de parâmetros, para um braço robótico de baixo custo, o SO-101, e o colocou para agir de ponta a ponta a partir de uma placa Jetson Orin Nano Super de 8 GB, sem teleoperação e sem nuvem. Esta apostila explica o que o modelo recebe, por que o tamanho importa em hardware embarcado, e como as duas tarefas que ele executa foram aprendidas sem que nenhum episódio fosse gravado no braço real — com MuJoCo, um especialista programado e o Cosmos-Transfer 2.5. Você vai conseguir ler os números de latência, memória e consumo com o recorte certo (em qual GPU, em qual configuração de software, medido por quem), entender a diferença entre velocidade e taxa de sucesso, e saber onde baixar os modelos e quais licenças se aplicam. No fim há um caminho de passos para quem tem um braço SO-101 e quer reproduzir o mesmo fluxo de dados em simulação.

## O fato

Em 15 de dezembro de 2026, a Multiverse Computing publicou um teste em que o Ash-Droid, um modelo de IA que decide o movimento de braço robótico, comandou um braço SO-101 de verdade, de ponta a ponta, sem ninguém pilotando. O modelo rodava a bordo, numa Jetson Orin Nano Super de 8 GB instalada ao lado do braço, que também cuidava das câmeras e dos motores. Não houve nuvem, não houve servidor de GPU e não houve teleoperação.

As duas tarefas foram aprendidas em simulação. Nenhuma demonstração de nenhuma das duas tarefas foi gravada no braço real: os dados vieram de uma simulação feita em MuJoCo, de um programa especialista escrito à mão e de um modelo de vídeo que re-renderizou os episódios em imagem fotorrealista.

O Ash-Droid é uma versão compacta do π0.5, modelo aberto da Physical Intelligence, obtida com a tecnologia de compressão da casa, a CompactifAI. Ele tem 1,51B de parâmetros, 58% a menos que os 3,62B do π0.5 original — e é essa diferença de tamanho que permitiu que ele coubesse na memória da placa, coisa que o modelo original não conseguiu fazer.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## As duas tarefas e o que o modelo recebe

Na primeira tarefa, a ordem escrita é pegar a caneta e colocá-la na caneca: a garra fecha, sobe e solta a caneta dentro da caneca. Na segunda, o braço levanta a barra de lanche, procura uma mão aberta, encaixa a barra na palma e volta a descansar. Nesse segundo caso o alvo é uma mão humana em movimento, o que obriga o braço a parar, abrir a garra no momento certo e sair do caminho.

O que o modelo recebe é pouco e vale registrar: nenhuma informação de sensor de força, nenhum mapa 3D do ambiente. São duas imagens e uma frase. A imagem da webcam Logitech C920 apontada de cima para a mesa, a imagem da câmera no pulso e a instrução em texto. É esse conjunto mínimo de entradas que sustenta as duas execuções.

Exemplo: imagine que você descreva para um colleague a mesma tarefa sem poder dizer onde os objetos estão em coordenadas, nem quanta força a garra está fazendo — só o que as duas câmeras veem e a frase. É exatamente esse o regime em que o Ash-Droid operou na bancada.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Por que isso importa: o cérebro do robô fora da nuvem

Modelos de visão-linguagem-ação — VLA, na sigla em inglês — são o padrão atual para esse tipo de controle: eles leem imagens de câmera e uma instrução escrita e devolvem movimentos do robô. A diferença em relação a um modelo de linguagem é que o robô não pode esperar. Ele precisa responder várias vezes por segundo, no computador que está dentro dele mesmo, ao lado das câmeras e dos motores.

A contornar isso, a saída usual é mandar as decisões para a nuvem. O problema é que a nuvem prende cada decisão a um enlace de rede, que adiciona atraso e pode cair. No braço, a placa já está ocupada com a pilha de controle — movimento, percepção, gestão de energia — e é nela que os modelos competem por computação e memória. Ou seja: quanto maior o modelo, mais ele briga com o próprio controle do robô.

O Ash nasceu dessa conta. Em vez de um modelo grande na nuvem, um modelo pequeno o suficiente para morar no computador do braço, sem conexão com mais nada. É isso que a execução com o SO-101 mostra na prática.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Como o Ash ficou 58% menor

A redução de tamanho não é um simples corte. O processo tem quatro etapas. Primeiro, uma análise de rede tensorial mostra quais partes da rede carregam o comportamento do modelo original e o quanto cada parte pode ser reduzida. Depois, o modelo é comprimido com a CompactifAI, combinando técnicas escolhidas componente por componente.

A terceira etapa é sarar o modelo: o modelo comprimido é retreinado tendo o modelo de tamanho completo como professor, até reproduzir o comportamento do professor. A quarta etapa é o ajuste fino, e é ela que faz do Ash algo mais que uma cópia menor: como treinar um modelo compacto é barato, dá para ajustá-lo nos dados escolhidos a partir das fraquezas que o original mostra.

O trabalho partiu de duas versões do π0.5 publicadas pela Physical Intelligence, e deu dois modelos com papéis diferentes. O Ash-Droid é o generalista, treinado com dados de robô real de muitos laboratórios, cenas e objetos. O Ash-Libero é o especialista, ajustado em 40 tarefas montadas numa mesa simulada, e tem 1,46B de parâmetros contra os 1,51B do Ash-Droid.

Em disco, a economia aparece direto: o arquivo de pesos do π0.5 original tem 7,47 GB, o do Ash-Droid 3,02 GB e o do Ash-Libero 2,92 GB.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Por que a placa importa: o modelo grande não coube aí

O par de comparação é o π0.5, da Physical Intelligence: um modelo visão-linguagem-ação que lê imagem e texto e devolve movimento. Ele tem 3,62B de parâmetros. Nos 8 GB da Jetson Orin Nano Super ele não coube em precisão cheia: nem com PyTorch padrão, nem com TensorRT, na configuração da Multiverse — no JetPack 6.2.1, o modelo original esgotou a memória da placa nas duas rotas de software.

O Ash-Droid, com 1,51B, 58% a menos, coube e roda ali. A diferença de tamanho deixa de ser um detalhe de ficha técnica e passa a decidir se o experimento existe ou não: no hardware de bordo, memória é requisito de entrada.

Vale dizer o contrário, para não vender a história como impossível: com um pipeline customizado, a equipe do PyTorch já rodou o π0.5 nessa mesma placa, dividindo o modelo em programas construídos separadamente que compartilham memória de GPU, e reportando cerca de 450 ms e 5,4 GB para um bloco de 50 ações. O software e as configurações dessa medição são diferentes dos usados nos testes da Multiverse, então os números não são intercambiáveis.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Na Jetson: 230 ms por decisão e 21 W

![Na Jetson Orin Nano Super com TensorRT, o Ash-Droid leva 230 ms por decisão.](figuras/06-na-jetson-230-ms-por-decisao-e-21-w.png)

_Na Jetson Orin Nano Super com TensorRT, o Ash-Droid leva 230 ms por decisão._

Uma decisão é uma passada do modelo, que devolve uma sequência curta de movimentos do braço. Não é um movimento por chamada: o modelo entrega um bloco de ações de uma vez, e o braço vai executando enquanto a próxima decisão é calculada. Por isso o tempo por decisão é a grandeza que interessa — ela diz quanto o braço espera antes de agir sobre uma imagem nova.

Nessa placa, com TensorRT, o Ash-Droid leva 230 ms por decisão e o Ash-Libero, 221 ms, usando cerca de 2,9 GB de memória. A placa inteira, que também cuida das câmeras e dos motores, consome cerca de 21 W durante a execução, o que dá aproximadamente 5 joules por decisão. É o cérebro do robô no computador do próprio braço, sem nuvem.

Um número só não prova nada sozinho. 230 ms significa que o modelo responde cerca de quatro vezes por segundo; o que essa cifra não diz é qual foi a taxa de sucesso do braço com essa cadência — e é justamente essa medição que ainda vai ser feita.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Corpo novo, mesa nova: o problema dos dados

Antes de falar de velocidade, há um problema de corpo. O Ash-Droid aprendeu suas habilidades num braço Franka. O SO-101 é outro bicho: um braço pequeno, de código aberto e de baixo custo, com uma garra de mandíbula única que se move. Cinemática diferente, garra diferente, mesa diferente — ou seja, os dados que deram ao modelo as habilidades originais não descrevem o corpo novo.

Corpo novo e mesa nova pediam dados novos, e os dados vieram da simulação. Antes da etapa de simulação, o modelo passou por um ajuste geral ao SO-101 que incluiu datasets públicos da comunidade SO-100/101; esse ajuste deu a ele a geometria básica do braço. Tudo o que é específico da caneta e da barra de lanche veio da simulação.

Esse é o ponto central do trabalho: o item caro na robótica é o dado coletado à mão — gravar um braço repetindo uma tarefa centenas de vezes. Aqui, um motor de física, um especialista programado e um modelo de vídeo supply essa coleta.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Passo 1: o gêmeo digital no MuJoCo

O primeiro passo é construir uma cópia simulada da bancada. A Multiverse fez isso no MuJoCo, um motor de física de código aberto, reproduzindo o braço, o tapete, os objetos e a câmera frontal. Essa cópia é o gêmeo digital: o lugar onde os episódios de treino são gerados sem que o braço real se mova.

O detalhe que dá credibilidade ao passo é a calibração: a câmera simulada foi ajustada contra frames reais, para que as duas visões batessem. Sem isso, o modelo treinaria numa perspectiva que não corresponde ao que a webcam de verdade entrega, e o que ele aprendesse não transferiria para a bancada.

Imagine que o objetivo seja reproduzir a mesma mesa: mesmo braço, mesmo tapete, mesmos objetos e a câmera com o mesmo enquadramento da webcam. É esse alinhamento entre as duas visões que a calibração entrega.

Fonte: <https://mujoco.org>

## Passo 2: o especialista programado

Um simulador por si só não gera tarefas resolvidas. O segundo passo é escrever um programa que sabe a posição exata de cada objeto e executa cada tarefa dentro da simulação. Esse especialista é quem produz os episódios que viram dado de treino — e é o substituto direto da coleta manual com o braço real.

A parte mais interessante é que o especialista também executa as partes feias: recolocar a caneta depois de um mau agarre, refazer um belisco que falhou, esperar quando não há nada a fazer. Esses episódios de recuperação mostram ao modelo o que fazer quando dá errado, em vez de só ver o caminho perfeito.

Por que isso importa para quem treina política própria: um dataset feito só de execuções bem-sucedidas ensina o modelo a agir num mundo que não tem erro. Quando o agarre falha de verdade, o comportamento treinado só naquele caminho feliz não sabe o que fazer em seguida. Os episódios de recuperação existem para cobrir esse caso.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Passo 3: re-render fotorrealista com o Cosmos-Transfer 2.5

Imagem de simulador tem cara de simulador. Se o modelo treina só com esse aspecto, ele aprende a reconhecer renderização, não a mesa. O terceiro passo resolve isso: a Multiverse re-renderizou os episódios do simulador em vídeo fotorrealista com o Cosmos-Transfer 2.5, da NVIDIA.

A distribuição foi deliberada. Cerca de 60% dos episódios renderizados saiu com a aparência da mesa de verdade; os 40% restantes foram randomizados em iluminação, texturas e fundos. Ou seja, uma parte amarra o treino ao ambiente real e a outra força o modelo a não depender daquela iluminação, daquela textura ou daquele fundo.

Os pesos do Cosmos-Transfer2.5-2B estão liberados no Hugging Face, sob a NVIDIA Open Model License, e o código fica no repositório oficial do projeto. Antes de usar, vale ler a licença do modelo de vídeo e a dos modelos Ash separadamente: são documentos diferentes, com obrigações diferentes.

Fonte: <https://github.com/nvidia-cosmos/cosmos-transfer2.5>

## O ajuste fino: centenas de episódios e uma penalidade

O ajuste fino final do Ash-Droid viu 160 episódios simulados por tarefa e mais 240 episódios renderizados com o Cosmos — algumas centenas no total. E nenhum episódio dessas duas tarefas foi gravado no braço real. É essa a proporção que faz do experimento um teste de pipeline sintético, não de demonstração humana.

O objetivo de treino foi o habitual do modelo, com uma diferença: uma penalidade por movimento brusco. Penalidade é um termo somado ao objetivo que torna determinada resposta cara durante o treino; aqui, o que fica caro é o movimento com tranco. O efeito esperado é justamente o que o próprio trabalho declara como próximo passo de aperfeiçoamento: movimento mais suave.

Ordem das etapas, para quem for reproduzir: primeiro o ajuste geral ao corpo novo, com dados públicos da comunidade, para obter a geometria básica do braço; depois a etapa de simulação, com gêmeo digital, especialista programado e re-render, para obter o específico da tarefa. Inverter essa ordem faria o modelo aprender detalhes da caneta antes de saber onde fica a própria garra.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Os números: velocidade e memória na RTX 5080

Uma política de robô roda em laço: imagem, decisão, movimento, repete. Um modelo mais rápido faz o braço esperar menos e agir sobre uma imagem mais fresca. Para medir isso, os dois modelos foram colocados na mesma NVIDIA RTX 5080 de 16 GB — uma GPU de consumo — em PyTorch em bf16, com entradas idênticas, através do mesmo código de servidor que pilota o braço, em três rodadas alternadas de 340 decisões cronometradas cada.

Duas coisas tornam a comparação justa e é bom saber que foram garantidas: o Ash-Droid medido é exatamente o checkpoint usado nos dois vídeos, e o π0.5 original passou pelo mesmo ajuste para o SO-101 que o Ash-Droid passou. Sem isso, a diferença poderia vir do ajuste, não do tamanho.

Mediana é o valor central da distribuição: metade das decisões foi mais rápida, metade mais lenta. Percentil 99 é o corte que só 1% das decisões ultrapassou — ele importa porque é ele que produz trancos de controle, e não a média.

- Tempo por decisão, mediana: 131 ms para o π0.5 original contra 78 ms para o Ash-Droid — 1,7 vez mais rápido.
- Tempo por decisão, percentil 99: 135 ms para o original contra 80 ms para o Ash-Droid — a mesma relação de 1,7 vez, o que indica que a vantagem não depende de casos rápidos isolados.
- Memória de GPU: 7,6 GB para o original contra 3,3 GB para o Ash-Droid — 2,3 vez menos memória.
- Estabilidade entre rodadas: as três medianas ficaram entre 77,3 e 78,0 ms no Ash-Droid e entre 130,8 e 131,4 ms no original. A distância é consistente de rodada para rodada, não sorte de uma medição.
- Recorte: esses números são de uma RTX 5080 de 16 GB, em PyTorch bf16, sem quantização, e não valem para a Jetson nem para TensorRT — cada configuração de software tem seus próprios números.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Com TensorRT, a distância cresce

![Com TensorRT, o π0.5 original leva 53,6 ms por decisão contra 25,7 ms do Ash-Droid.](figuras/13-com-tensorrt-a-distancia-cresce.png)

_Com TensorRT, o π0.5 original leva 53,6 ms por decisão contra 25,7 ms do Ash-Droid._

TensorRT é o toolkit de inferência da NVIDIA: ele otimiza o grafo do modelo para rodar no hardware da empresa. Mudando de PyTorch para TensorRT, ambos os modelos mudam de número, e a vantagem do menor aumenta. No teste com as versões DROID dos dois modelos, a mediana foi de 53,6 ms para o π0.5 original contra 25,7 ms para o Ash-Droid: 2,1 vez mais rápido.

É outra configuração de software, e por isso os números diferem dos da RTX 5080 em PyTorch. Um mesmo modelo pode ter 131 ms de mediana num ambiente e 53,6 ms em outro; o que se compara é sempre o modelo contra o modelo dentro da mesma configuração, nunca uma configuração contra outra.

Truque de leitura: quando você vir dois números de latência para o mesmo modelo em tabelas diferentes, a primeira pergunta não é qual é melhor, é em qual software e em qual hardware cada um foi medido.

Fonte: <https://developer.nvidia.com/tensorrt>

## Taxa de sucesso: o que os benchmarks dizem

Velocidade sem acerto não serve, e é aí que entram as bancadas de avaliação em simulação. Todos os números de taxa de sucesso desta seção são medição da própria Multiverse, rodando o código oficial de cada bancada, com os dois modelos nas mesmas condições. Taxa de sucesso é a participação das tentativas em que o robô completa a tarefa.

No RoboLab, benchmark público da NVIDIA construído em Isaac Sim com 120 tarefas de manipulação em mesa, o Ash-Droid marcou 41,8% contra 30,6% do π0.5 DROID original — 11,2 pontos acima, com 42% do tamanho, e intervalo de 95% de +7,6 a +15,1 pontos. A vantagem aparece em todos os níveis de dificuldade.

No MolmoSpaces, benchmark público do Allen Institute for AI que coloca um braço em casas simuladas com objetos e pontos de vista para os quais o modelo não foi construído, a média de nove tarefas foi de 30,8% para o Ash-Droid contra 20,5% para o π0.5 original: 10 pontos acima, intervalo de 95% de +9,1 a +11,4, e vitória nas nove tarefas.

Um dado que mostra de onde vem o ganho: a maior parte da vantagem sobre o original vem dos dados de treino, não da compressão. E há um termo de referência útil — o π0.5 de tamanho completo, continuado com dados simulados PolaRiS, marca 29,9% nessa mesma bancada; o Ash-Droid o alcança com 42% do tamanho.

- RoboLab, 120 tarefas, taxa de sucesso: Ash-Droid 41,8%, π0.5 DROID original 30,6%.
- RoboLab por nível de dificuldade, Ash-Droid contra original: tarefas simples 43,6% contra 33,6%; moderadas 43,1% contra 30,8%; complexas 32,4% contra 18,9%.
- MolmoSpaces, média de nove tarefas: Ash-Droid 30,8%, π0.5 DROID original 20,5%, com vitória do menor nas nove tarefas.
- Referência no MolmoSpaces: o π0.5 de tamanho completo continuado com dados PolaRiS marca 29,9% na mesma bancada, contra 30,8% do Ash-Droid com 42% do tamanho.
- Recorte obrigatório: todos os números acima são de benchmarks públicos em simulação, medidos pela própria equipe que fez o modelo. Não são taxa de sucesso em braço físico.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## O teto da comparação

A vantagem tem um teto. No ranking público do RoboLab, entre modelos visão-linguagem-ação, só o BiMind v0.5 pontua mais que o Ash-Droid: 8B de parâmetros e 49,2%. Abaixo dele, o Ash-Droid passa o HiDream-O1-Embodied, de 6B e 39,9%, e o BiMind v0.1, de 7B e 33,3%, usando um quarto do tamanho.

Essa colocação é projeção da Multiverse a partir da própria medição: o Ash-Droid ainda não é uma entrada listada no ranking. O que a fonte diz é que, no ranking público, o π0.5 original aparece com 28,0% (intervalo de 25,5% a 30,6%), e que a medição própria do Ash-Droid, de 41,8% (39,0% a 44,7%), ficaria em oitavo lugar entre 21 entradas se estivesse lá.

Ler isso corretamente: a claim verificável é a da medição própria, feita com o código oficial da bancada. A posição no ranking é uma estimativa derivada dela, e deve ser tratada como tal até que o modelo seja submetido ao ranking oficial.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## O que muda para você

O recado prático é este: o caro na robótica é o dado coletado à mão. Se um motor de física, um especialista programado e um modelo de vídeo conseguem fornecer os dados de treino para um braço novo e uma tarefa nova, e o modelo é pequeno o suficiente para morar no braço, mais equipes podem colocar uma política capaz no próprio hardware que já têm — sem depender de rede para cada decisão.

Imagine que você tenha um SO-101 numa bancada e uma Jetson Orin Nano Super ao lado. Antes deste trabalho, o caminho natural era gravar centenas de demonstrações com teleoperação para aquele braço e aquela mesa. O fluxo demonstrado aqui troca a gravação por simulação: gêmeo digital calibrado contra frames reais, especialista programado executando a tarefa e os tropeços, e re-render fotorrealista para disfarçar a cara de simulador.

Imagine também o efeito da latência no controle. Com 78 ms por decisão, o braço espera menos entre ver e agir do que com 131 ms; numa tarefa cujo alvo é uma mão humana em movimento, essa folga é o que permite parar, abrir a garra no momento certo e sair do caminho.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## O que fazer hoje

1. Baixe os modelos base Ash-Droid e Ash-Libero na organização MultiverseComputingCAI no Hugging Face. Resultado esperado: você tem em mãos o generalista e o especialista, e sabe qual dos dois papéis combina com a sua bancada.
2. Monte o gêmeo digital da sua bancada no MuJoCo, reproduzindo braço, tapete, objetos e câmera frontal. Resultado esperado: uma cena simulada que corresponde fisicamente à sua mesa, que é onde os episódios serão gerados.
3. Calibre a câmera simulada contra imagens reais da sua bancada. Resultado esperado: as duas visões batem — simulação e webcam mostrando a cena no mesmo enquadramento — condição sem a qual o que for treinado não transfere para o braço.
4. Escreva um especialista programado que conhece a posição exata de cada objeto e executa a tarefa dentro do simulador, incluindo os episódios de recuperação: recolocar o objeto depois de um mau agarre, refazer um belisco que falhou, esperar quando não há nada a fazer. Resultado esperado: episódios de treino que cobrem o caminho bom e o caminho com erro, sem gravar nada no braço real.
5. Re-renderize esses episódios em vídeo fotorrealista com o Cosmos-Transfer 2.5, cujos pesos estão em huggingface.co/nvidia/Cosmos-Transfer2.5-2B. Siga a proporção usada no trabalho: cerca de 60% com a aparência da mesa real e 40% randomizados em iluminação, texturas e fundos. Resultado esperado: um dataset com a geometria vinda da simulação e a aparência vinda de vídeo realista.
6. Faça o ajuste fino com o objetivo de treino habitual somado a uma penalidade por movimento brusco, partindo de um modelo que já tenha pasado pelo ajuste geral ao corpo novo com datasets públicos da comunidade. Resultado esperado: um modelo que executa a tarefa específica e com movimento suave.
7. Acompanhe a liberação dos checkpoints ajustados para o SO-101: eles ainda não foram liberados. Resultado esperado: quando saírem, você carregue o checkpoint no lugar dos base e rode o braço sem precisar refazer a etapa de dados.

Fonte: <https://huggingface.co/MultiverseComputingCAI>

## O que conferir

- Escala do teste real: são duas execuções, uma tarefa cada, num braço só e numa bancada só. Isso mostra que o pipeline funciona, não quantas vezes ele funciona.
- A taxa de sucesso em muitas tentativas no braço real ainda vai ser medida — é o próximo passo declarado, junto com trabalho em movimento mais suave e agarre mais robusto. Todos os percentuais disponíveis são de benchmarks em simulação.
- Quem mediu: velocidade, memória e pontuações de benchmark vêm de execuções da própria Multiverse, com o mesmo código e as mesmas configurações para os dois modelos. Não há aqui medição de terceiros.
- Seleção de modelo: os checkpoints finais e as configurações de treino foram escolhidos com avaliações nos próprios benchmarks, e não em um benchmark separado de validação. Isso é um viés conhecido de seleção e deve pesar na leitura das notas.
- Discrepância de harness: no MolmoSpaces, o π0.5 original rodado pela Multiverse marca 20,5%, enquanto a entrada pública do mesmo modelo marca 17,8% usando o wrapper da AI2. O mesmo modelo rende números diferentes conforme quem roda — mais um motivo para comparar modelos dentro do mesmo harness.
- Precisão: velocidade e memória na GPU e na Jetson foram medidas sem quantização; só os resultados do Raspberry Pi 5 usam INT8. Números obtidos com quantização não são comparáveis a esses.
- Projeção de ranking: a colocação do Ash-Droid no RoboLab é estimativa da Multiverse a partir da medição própria; o modelo ainda não é uma entrada listada no ranking público.
- Origem dos números da Jetson: os 230 ms e os 21 W vêm do benchmark do post anterior, não da bancada das duas tarefas. São medidas de placa, sob demanda cronometrada, e não consumo medido durante a execução das tarefas.
- Licença: o uso é gratuito para qualquer fim, inclusive comercial, em organizações com receita anual abaixo de 20 milhões de dólares. Acima de 20 milhões de dólares de receita anual, o uso gratuito é só não comercial, e há licença comercial disponível. Os termos completos estão no arquivo LICENSE de cada repositório — e os modelos de vídeo usados na pipeline têm licença própria.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Glossário

- VLA (vision-language-action): modelo que recebe imagens de câmera e uma instrução escrita e devolve movimentos de robô.
- Decisão: uma passada do modelo, que produz uma sequência curta de movimentos do braço, e não um único movimento.
- Parâmetros: os números internos do modelo que são ajustados no treino; em robótica, cada parâmetro custa memória e tempo dentro do laço de controle.
- Latência: quanto tempo cada decisão leva. Aqui é medida por passada do modelo, em milissegundos.
- Mediana: o valor do meio de uma distribuição; metade das medições fica abaixo dele e metade acima.
- Percentil 99: o valor abaixo do qual caem 99% das medições; mostra o quão ruim pode ser o pior caso.
- bf16 (bfloat16): formato de número de ponto flutuante de menor precisão que o padrão, usado para caber mais na memória de GPU e rodar mais rápido.
- TensorRT: toolkit de inferência da NVIDIA que otimiza o modelo para executar no hardware da empresa.
- Jetson Orin Nano Super: computador de bordo compacto de 8 GB do tipo que entra dentro de um robô.
- Gêmeo digital: cópia simulada da bancada real — braço, tapete, objetos e câmera — usada para gerar dados de treino.
- Especialista programado: programa escrito à mão, dentro do simulador, que conhece a posição exata de cada objeto e executa a tarefa.
- Episódio: uma execução completa de uma tarefa no simulador; é a unidade de dado de treino usada aqui.
- Episódio de recuperação: episódio em que o especialista refaz uma ação que deu errado, como um mau agarre ou um belisco perdido.
- Checkpoint: o arquivo com os pesos do modelo em um determinado ponto do treino; o checkpoint medido é o mesmo dos vídeos.
- Ajuste fino (fine-tune): treino adicional de um modelo já pronto, com dados escolhidos para um corpo, uma tarefa ou uma fraqueza específica.
- MuJoCo: motor de física de código aberto usado para montar a simulação.
- Cosmos-Transfer 2.5: modelo de vídeo da NVIDIA usado para re-renderizar imagens de simulador em vídeo fotorrealista.
- RoboLab: benchmark público da NVIDIA, em Isaac Sim, de 120 tarefas de manipulação em mesa no braço DROID, sem treino em RoboLab.
- MolmoSpaces: benchmark público do Allen Institute for AI que coloca um braço em casas simuladas pedindo pegar, colocar, abrir e fechar; a nota principal é a média de nove tarefas.
- Joule: unidade de energia; 5 joules por decisão vêm dos cerca de 21 W consumidos pela placa durante a execução.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Para onde ir depois

Comece pelo que sustenta os números: os dois posts da Multiverse Computing no Hugging Face, o de 15 de dezembro de 2026 com as duas tarefas no braço real e o de 4 de dezembro de 2026 com o modelo compacto, os benchmarks e as tabelas de latência e memória. É ali que estão as medições com a configuração de cada teste.

- Post oficial: Ash num braço real, com as duas tarefas e a descrição do pipeline de simulação — https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm
- Post oficial: Ash, o modelo compacto, com as tabelas de latência, memória e benchmarks — https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model
- Modelos Ash-Droid e Ash-Libero para baixar — https://huggingface.co/MultiverseComputingCAI
- MuJoCo, o motor de física de código aberto onde o gêmeo digital é montado — https://mujoco.org
- Repositório oficial do SO-ARM100 / SO-101, o braço de código aberto usado no teste — https://github.com/TheRobotStudio/SO-ARM100
- Repositório oficial do Cosmos-Transfer 2.5, usado no re-render fotorrealista — https://github.com/nvidia-cosmos/cosmos-transfer2.5
- Pesos do Cosmos-Transfer2.5-2B no Hugging Face — https://huggingface.co/nvidia/Cosmos-Transfer2.5-2B
- TensorRT, o toolkit de inferência usado nas medições de menor latência — https://developer.nvidia.com/tensorrt
- π0.5, o artigo de origem do modelo compactado (arXiv:2504.16054) — https://arxiv.org/abs/2504.16054
- Repositório oficial do openpi, com os modelos da Physical Intelligence — https://github.com/Physical-Intelligence/openpi
- Pratique em ordem: monte o gêmeo digital da sua bancada no MuJoCo, calibre a câmera simulada contra imagens reais, escreva o especialista programado e só depois pense em re-render com o Cosmos. Os checkpoints ajustados para o SO-101 ainda não foram liberados, e essa é a etapa que destrava o braço real.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Além do vídeo

- LIBERO-PRO, a bancada que muda os objetos, os lugares, a instrução, o que é pedido ou o ambiente: média de 20 suítes com Ash-Libero em 58,1% e o original em 53,7%, diferença de 4,4 pontos com intervalo de 95% de +3,4 a +5,4, sobre 10.000 episódios de cada modelo.
- No LIBERO-PRO, a maior parte do ganho vem de dois tipos de mudança: com objetos movidos, a taxa vai de 26,9% para 39,0%; com o ambiente mudado, de 56,5% para 66,9%. Nos outros três tipos de mudança, os dois modelos ficam no mesmo nível.
- Compressão e healing, sem o ajuste fino final, igualaram o original no LIBERO-PRO (53,9% contra 53,7%); foi o ajuste fino nas variações de tarefa que levou a 58,1%.
- Em NVIDIA H200, com TensorRT, a latência foi de 30,2 ms e 26,1 ms para o π0.5 (versões DROID e LIBERO), 17,1 ms para o Ash-Droid e 15,6 ms para o Ash-Libero.
- Em Raspberry Pi 5 de 8 GB com INT8, o tempo foi de 16,9 s para o original contra 7,1 s para o Ash-Droid, 2,4 vez mais rápido.
- Memória de pico medida: 7,3 GB para o π0.5 e 3,6 GB para o Ash-Droid na H200; 7,0 GB e 3,3 GB na RTX 5080.
- O RoboLab usa 10 episódios por tarefa, 1.200 episódios no total, cobrindo mais de 300 objetos.
- No RoboLab, o Ash-Droid também supera políticas maiores com modelo de mundo: Cosmos3-Nano-Policy (16B, 36,8%) e DreamZero (14B, 25,7%).
- Entre os modelos que não treinaram com dados do MolmoSpaces, nenhum com menos de 4 bilhões de parâmetros pontua mais que o Ash-Droid; ele também supera três modelos de cerca de 5 bilhões de parâmetros.
- No MolmoSpaces, três entradas que combinam um planejador Gemini com uma política não informam tamanho e ficam fora dos gráficos de tamanho contra pontuação.
- O contato indicado para quem quer saber mais é business@multiversecomputing.com.
- No openpi, o checkpoint π0.5-DROID é obtido em gs://openpi-assets/checkpoints/pi05_droid e o repositório pede GPU de ao menos 8 GB para inferência.
