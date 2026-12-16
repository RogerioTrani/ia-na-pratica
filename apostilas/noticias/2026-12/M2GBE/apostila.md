# Esse braço de robô nunca viu demonstração real

_2026-12-16 · noticia_

A Multiverse Computing mostrou o Ash-Droid, um modelo de robô, controlando um braço SO-101 de código aberto em duas tarefas reais: pegar uma caneta e colocá-la numa caneca, e entregar uma barra de lanche a uma pessoa. Nenhuma demonstração dessas tarefas foi gravada no braço; os dados de treino vieram de simulação. Nesta apostila você entende o que é uma política de robô, por que o modelo cabe numa placa de 8 GB e de onde vieram os dados. Também aprende o que significam os números de velocidade, memória e benchmark, e o que não dá para concluir deles. No fim, sabe o que conferir antes de confiar no resultado e como começar a testar o modelo-base.

## O fato

Em 15 de dezembro de 2026, a Multiverse Computing publicou um teste do Ash-Droid, um modelo de robô, controlando um braço real. O braço é o SO-101, de código aberto e baixo custo. A empresa ajustou o Ash-Droid para esse braço e o fez executar duas tarefas: pegar uma caneta e colocá-la numa caneca, e entregar uma barra de lanche a uma pessoa.

Foram duas execuções reais, cada uma controlada de ponta a ponta pelo modelo. Ninguém guiou o braço com controle remoto, e nenhuma demonstração dessas tarefas foi gravada nele. Os dados de treino vieram de uma simulação, de um especialista programado e de um modelo de vídeo.

Tudo rodou numa placa Jetson Orin Nano Super, de 8 GB, instalada ao lado do braço. Essa placa também cuida das câmeras e dos motores. Não há nuvem nem servidor com GPU no processo.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Por que isso importa

O cérebro de um robô, que decide cada movimento do braço, é chamado de política de robô. Na forma usada aqui, ele é um modelo visão-linguagem-ação (VLA): recebe imagens das câmeras e uma instrução escrita, e devolve movimentos. O Ash-Droid recebe só duas imagens, uma câmera frontal e uma câmera no pulso do braço, mais a instrução em texto, como «Pick up the pen and put it in the mug.».

Treinar robô depende de dados, e a demonstração feita à mão, em que alguém guia o braço para ensinar a tarefa, costuma ser a parte mais cara. A aposta mostrada aqui é que um simulador, um especialista programado e um modelo de vídeo podem gerar esses dados. Quando o modelo é pequeno o bastante, ele pode rodar no próprio robô.

Essa escolha evita a nuvem. Segundo a própria Multiverse, um modelo na nuvem prende cada decisão a uma conexão de rede, que adiciona atraso e pode cair. Latência é justamente o tempo entre receber a imagem e devolver a decisão, e é esse tempo que a empresa tenta reduzir.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Dois testes reais: a caneta e a barra

![Tarefa da barra: achar a mão, pôr a barra na palma, soltar, sair e voltar ao repouso.](figuras/03-dois-testes-reais-a-caneta-e-a-barra.png)

_Tarefa da barra: achar a mão, pôr a barra na palma, soltar, sair e voltar ao repouso._

A tarefa da caneta é a mais direta: o braço localiza a caneta, pega e a coloca na caneca. A tarefa da barra é mais difícil, porque o alvo é uma mão humana em movimento. O braço precisa achar a mão aberta, colocar a barra na palma, soltar no momento certo e sair da frente, voltando à posição de repouso.

Nos vídeos, a imagem da esquerda é da câmera frontal, uma Logitech C920 olhando para a mesa de cima. A imagem da direita é da câmera do pulso. São essas duas imagens e a instrução em texto que o modelo recebe.

Duas execuções mostram que o fluxo funciona de ponta a ponta: câmera, modelo e motores. Elas não mostram com que frequência o braço acerta. Para isso é preciso repetir a tarefa muitas vezes, e a Multiverse ainda vai medir essa taxa de sucesso no braço real.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## A placa que roda o modelo: Jetson Orin Nano Super

O Jetson Orin Nano Super é um computador pequeno, com 8 GB de memória, do tipo que fica dentro do robô. Nesse teste, o Ash-Droid rodou com TensorRT, um otimizador que acelera a execução do modelo na GPU da placa.

A placa inteira consome cerca de 21 W durante a execução. Watt mede potência, a rapidez com que a energia é gasta. Joule mede a energia total.

Segundo a Multiverse, o Ash-Droid ocupa cerca de 2,9 GB de memória nessa placa. A empresa diz que o modelo roda no computador do próprio braço, sem depender de conexão com nada.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Por que o modelo cabe na placa

![Parâmetros e tamanho do arquivo de pesos: π0.5 original contra Ash-Droid.](figuras/05-por-que-o-modelo-cabe-na-placa.png)

_Parâmetros e tamanho do arquivo de pesos: π0.5 original contra Ash-Droid._

Parâmetro é cada peso numérico que o modelo aprendeu durante o treino. Quanto mais parâmetros, mais memória o modelo ocupa e mais tempo leva para decidir. O π0.5 original tem 3,62 bilhões de parâmetros. Ele não cabe na memória do Jetson de 8 GB, nem com PyTorch comum nem com TensorRT, quando rodado em precisão total.

O Ash-Droid tem 1,51 bilhão de parâmetros, 58% a menos, e roda nessa placa. O arquivo de pesos passa de 7,47 GB para 3,02 GB. A redução foi feita com a tecnologia de compressão CompactifAI, da própria Multiverse, aplicada ao π0.5 pela primeira vez em um modelo de robô, segundo a empresa.

Esse resultado de «não cabe» vale para a configuração testada, com JetPack 6.2.1, PyTorch e TensorRT padrão, em precisão total. Não deve ser lido como limite de todo o hardware.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## De onde vieram os dados: simulação

O Ash-Droid tinha aprendido suas habilidades num braço Franka. O SO-101 é outro corpo: menor, com uma garra de uma só mandíbula móvel. O SO-101 é a versão de nova geração do SO-100, projetada pela RobotStudio em colaboração com a Hugging Face, e funciona com a biblioteca LeRobot. Por isso a equipe precisou de um novo corpo e de uma nova mesa, e a simulação forneceu os dados das tarefas.

A simulação é um gêmeo digital feito no MuJoCo, um motor de física de código aberto. Ela reproduz o braço, o tapete, os objetos e a câmera frontal. A câmera simulada foi calibrada contra imagens reais, para que as duas visões batam. Gêmeo digital é uma cópia simulada do ambiente em que o robô vai atuar.

Dentro dessa simulação, um especialista programado executa as tarefas. Ele é um programa que conhece a posição exata de cada objeto. O mesmo programa também faz as partes bagunçadas: recolocar a caneta depois de uma pegada ruim, repetir uma pinça que falhou e esperar quando não há nada a fazer. Imagine que a caneta escorregue da pinça. Esses episódios de recuperação mostram ao modelo como reagir, em vez de ensinar só o caminho que deu certo.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## O simulador ganha cara de mesa real

Imagem de simulador ainda parece imagem de simulador. Por isso, os episódios simulados foram refeitos como vídeo fotorrealista com o NVIDIA Cosmos, um modelo de vídeo. Cerca de 60% foram estilizados para parecer a mesa real da equipe. Os outros 40% receberam iluminação, texturas e fundos aleatórios, para o modelo não depender de um cenário único.

O ajuste fino, que é o treino adicional sobre o modelo já pronto, usou o objetivo de treino habitual do Ash-Droid mais uma penalização para movimento brusco. O checkpoint final, que é a versão do modelo salva ao fim do treino, viu 160 episódios simulados por tarefa e 240 episódios renderizados com o Cosmos, algumas centenas no total.

Antes dessa etapa, houve um ajuste geral para o SO-101 com dados públicos da comunidade SO-100 e SO-101. Ele deu ao modelo a geometria básica do braço. O que é específico da caneta e da barra veio só da simulação.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Velocidade: 1,7 vez mais rápido na RTX 5080

![Mediana por decisão na RTX 5080: Ash-Droid 78 ms contra 131 ms do π0.5 original.](figuras/08-velocidade-1-7-vez-mais-rapido-na-rtx-50.png)

_Mediana por decisão na RTX 5080: Ash-Droid 78 ms contra 131 ms do π0.5 original._

Para comparar velocidade, a Multiverse usou uma RTX 5080 de 16 GB, uma placa de jogo comum. O π0.5 original também foi ajustado para o SO-101, do mesmo jeito que o Ash-Droid. Os dois rodaram com o mesmo código de servidor e as mesmas entradas, em três rodadas alternadas, com 340 decisões cronometradas em cada uma.

A medição usa mediana e percentil 99. A mediana é o tempo típico: metade das decisões foi mais rápida que esse valor. O percentil 99 mostra a cauda lenta: 99% das decisões ficaram abaixo dele. Nos dois casos, o Ash-Droid foi cerca de 1,7 vez mais rápido. A memória de GPU, que é a memória da placa de vídeo, caiu de 7,6 GB para 3,3 GB.

Por que isso importa para um robô: o sistema funciona num ciclo de foto, decisão e movimento, repetido sem parar. Um modelo mais rápido faz o braço esperar menos e agir sobre uma imagem mais recente. A diferença se manteve nas três rodadas, o que indica que não é um acaso de uma medição.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## Os números

- 230 ms por decisão: tempo do Ash-Droid no Jetson Orin Nano Super (8 GB), com TensorRT. Uma decisão é uma rodada do modelo, que gera uma sequência curta de movimentos do braço.
- 21 W e cerca de 5 joules por decisão: consumo da placa inteira durante a execução. Watt é potência; joule é a energia gasta.
- 1,51 bilhão contra 3,62 bilhões de parâmetros: 58% a menos. Mostra o tamanho do modelo. Sozinho, não diz se ele move melhor ou pior.
- 131 ms contra 78 ms, mediana por decisão na RTX 5080 (PyTorch bf16): 1,7 vez mais rápido. Metade das decisões do Ash-Droid ficou abaixo de 78 ms.
- 135 ms contra 80 ms no percentil 99 na mesma placa: 99% das decisões do Ash-Droid ficaram abaixo de 80 ms.
- 7,6 GB contra 3,3 GB de memória de GPU: 2,3 vezes menos.
- 77,3 a 78,0 ms para o Ash-Droid e 130,8 a 131,4 ms para o original, nas três rodadas: a diferença se repete de uma rodada para outra.
- 53,6 ms contra 25,7 ms, versões DROID com TensorRT na RTX 5080: 2,1 vezes mais rápido. É outra configuração, com TensorRT em vez de PyTorch, por isso não se soma nem se confunde com os 1,7 vez.
- Cerca de 2,9 GB de memória do Ash-Droid na Jetson, com TensorRT. Mostra que o modelo cabe na placa de 8 GB com folga.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Em simulação, o menor também pontua mais

Benchmark é uma bancada padronizada de tarefas, que permite comparar modelos no mesmo teste. Além do braço real, a Multiverse mediu o Ash-Droid em benchmarks públicos de simulação, com execuções próprias e o código oficial de cada teste. Todos os números de sucesso desta seção vêm de simulação.

No RoboLab, com 120 tarefas de manipulação em mesa, o Ash-Droid marcou 41,8% contra 30,6% do π0.5 DROID original. A diferença foi de 11,2 pontos, com intervalo de 95% entre +7,6 e +15,1 pontos. A vantagem aparece nas tarefas simples (43,6% contra 33,6%), moderadas (43,1% contra 30,8%) e complexas (32,4% contra 18,9%).

No MolmoSpaces, que coloca o braço em casas simuladas com objetos e câmeras que o modelo não foi feito para ver, a média de nove tarefas foi 30,8% para o Ash-Droid contra 20,5% do original. O Ash-Droid venceu nas nove tarefas. O modelo nunca viu dados do MolmoSpaces, e o modelo de tamanho completo pi05_droid_jointpos_polaris marca 29,9% na mesma bancada, com 42% do tamanho do Ash-Droid marcando 30,8%.

Na versão especialista, o Ash-Libero foi testado no LIBERO-PRO, que muda objetos, posições, instruções ou ambiente. A média de 20 suítes foi 58,1% contra 53,7% do original, diferença de 4,4 pontos, com intervalo de +3,4 a +5,4. O ganho aparece na mudança de objetos (39,0% contra 26,9%) e na mudança de ambiente (66,9% contra 56,5%). Nos outros três tipos de mudança, os dois modelos ficam no mesmo nível.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## O que muda para você

Se você constrói ou programa robôs, a mudança prática é que o cérebro do robô pode morar no próprio computador do braço, sem conexão com nuvem. O modelo-base do Ash-Droid é indicado para manipulação geral com um braço Franka no setup DROID, e como ponto de partida para ajustar outros braços. Antes de usar em qualquer situação real, o próprio modelo pede ajuste fino e validação no robô e nas tarefas-alvo.

Se você acompanha IA sem construir robôs, o padrão a observar tem duas partes: a simulação como fonte de dados de treino e o modelo pequeno o bastante para rodar no robô. Juntas, elas reduzem a dependência de demonstrações feitas à mão e de servidores.

Exemplo: imagine uma bancada com um braço SO-101 e a mesma câmera frontal dos vídeos. Com o modelo rodando na placa ao lado do braço, a decisão não depende de uma rede externa. Os números deste teste dizem quanto tempo cada decisão leva e quanta memória ocupa; eles não dizem com que frequência a tarefa dá certo.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>

## O que fazer hoje

1. Abra a página do Ash-Droid no Hugging Face, em https://huggingface.co/MultiverseComputingCAI/Ash-DROID. Resultado esperado: você vê um aviso de que é preciso aceitar as condições para acessar os arquivos.
2. Entre com a sua conta do Hugging Face e aceite as condições, que pedem o compartilhamento das suas informações. Resultado esperado: os arquivos do modelo ficam liberados para você.
3. Leia o arquivo LICENSE do repositório antes de usar. Resultado esperado: você sabe em qual faixa de receita anual o seu caso se enquadra e se o uso é gratuito ou comercial.
4. Para rodar o modelo, siga o Quick Start do repositório, que usa o openpi. Dentro da pasta do openpi, baixe o modelo com o comando indicado. Resultado esperado: os arquivos do Ash-Droid ficam na pasta ../Ash-Droid.

```
uv run huggingface-cli download MultiverseComputingCAI/Ash-DROID --local-dir ../Ash-Droid
```

Fonte: <https://huggingface.co/MultiverseComputingCAI/Ash-DROID>

## O que conferir

- As duas tarefas reais são duas execuções, uma por tarefa, em uma bancada e um braço. A taxa de sucesso em muitas tentativas no braço real ainda será medida.
- Os checkpoints ajustados para o SO-101, os que aparecem nos vídeos, ainda não foram liberados. O que está no Hugging Face são os modelos-base: Ash-Droid, o generalista, e Ash-Libero, o especialista ajustado para 40 tarefas numa mesa simulada.
- Todos os números de sucesso vêm de benchmarks em simulação. A comparação controlada com o original em robô físico ainda é um próximo passo.
- As medições de velocidade, memória e pontuação foram feitas pela própria Multiverse, com o mesmo código e as mesmas configurações para os dois modelos. A empresa não apresenta um teste independente desses números.
- Os checkpoints finais foram escolhidos com avaliações nos próprios benchmarks, sem um conjunto separado de validação.
- Velocidade e memória na GPU e na Jetson foram medidas sem quantização, que é a compressão numérica do modelo. Só os resultados do Raspberry Pi usam INT8.
- A latência e o consumo da Jetson vêm do benchmark do primeiro post da Multiverse.
- No MolmoSpaces, o original rodado pela Multiverse marca 20,5%, enquanto a entrada pública do mesmo modelo marca 17,8%, usando o wrapper da AI2. A comparação vale dentro da bancada da empresa.
- Taxa de sucesso em cenas nunca vistas ainda é baixa em termos absolutos. Como o original, o Ash-Droid não está pronto para uso sem supervisão, e nenhum dos dois modelos é um sistema de segurança.
- Ash-Libero é especialista e não deve funcionar em outros robôs, cenas ou tarefas sem ajuste fino.
- Para rodar o Ash-Droid é suficiente uma GPU CUDA com 8 GB de memória livre, segundo o Quick Start do repositório.
- Licença: o uso é gratuito para qualquer fim, inclusive comercial, para organizações com receita anual abaixo de USD 20 milhões. Acima disso, o uso gratuito é só não comercial, que inclui pesquisa, ensino, avaliação e benchmark, com avaliação interna de até 90 dias. Uso comercial acima desse limite precisa de licença própria, pelo e-mail business@multiversecomputing.com. Os termos completos estão no arquivo LICENSE de cada repositório.

Fonte: <https://huggingface.co/MultiverseComputingCAI/Ash-DROID>

## Glossário

- Política de robô: o modelo que decide cada movimento do braço a partir das imagens e de uma instrução.
- VLA (visão-linguagem-ação): modelo que recebe imagens e texto e devolve movimentos do robô.
- Decisão: uma rodada do modelo, que gera uma sequência curta de movimentos.
- Latência: o tempo entre receber a entrada e devolver a decisão.
- Parâmetro: cada peso numérico aprendido pelo modelo. Mais parâmetros costumam pedir mais memória e tempo.
- Jetson Orin Nano Super: computador pequeno, com 8 GB de memória, usado dentro de robôs.
- TensorRT: otimizador que acelera a execução do modelo em GPU.
- Gêmeo digital: cópia simulada do ambiente real, usada para gerar dados de treino.
- Especialista programado: programa que conhece a posição exata dos objetos na simulação e executa as tarefas para gerar dados.
- Ajuste fino (fine-tuning): treino adicional sobre um modelo já pronto, para uma tarefa ou um robô específico.
- Checkpoint: versão do modelo salva em um ponto do treino.
- Quantização: compressão numérica do modelo, com menos bits por peso.
- Mediana e percentil 99: a mediana é o tempo típico; o percentil 99 mostra o tempo que quase todas as decisões ficaram abaixo.
- Benchmark: bancada padronizada de tarefas usada para comparar modelos.
- Intervalo de 95%: faixa em que o valor verdadeiro provavelmente está, dado o tamanho da medição.
- Watt e joule: watt é potência; joule é energia gasta.

## Para onde ir depois

- Leia o post da Multiverse sobre o Ash-Droid em braço real: https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm
- Leia o post que apresenta o Ash como modelo para a borda: https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model
- Acompanhe a medição da taxa de sucesso em muitas tentativas no braço real, que ainda será feita.
- Conheça o braço SO-101 e seus guias de montagem: https://github.com/TheRobotStudio/SO-ARM100
- Estude o MuJoCo, o motor de física usado na simulação: https://mujoco.org/
- Veja o NVIDIA Cosmos, usado para o render fotorrealista: https://www.nvidia.com/en-us/ai/cosmos/
- Leia o artigo do π0.5, base dos dois modelos: https://arxiv.org/abs/2504.16054
- Teste o Ash-Libero no Hugging Face: https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO
- Pratique: baixe o Ash-Droid, leia o Quick Start e rode o servidor de política na sua própria GPU, conferindo a memória livre antes.

## Além do vídeo

- No NVIDIA H200, o π0.5 original marcou 30,2 ms (DROID) e 26,1 ms (LIBERO) com TensorRT; o Ash-Droid marcou 17,1 ms e o Ash-Libero, 15,6 ms.
- No Raspberry Pi 5 de 8 GB, com INT8 aplicado aos dois modelos, o Ash-Droid levou 7,1 s por decisão contra 16,9 s do original, 2,4 vezes mais rápido.
- O Ash-Libero tem 1,46 bilhão de parâmetros e arquivo de pesos de 2,92 GB. Na Jetson, levou 221 ms por decisão, com cerca de 2,9 GB de memória.
- No ranking público do RoboLab, o π0.5 original aparece com 28,0% (25,5% a 30,6%). A própria Multiverse estima que o Ash-Droid, medido do mesmo jeito, ficaria em oitavo lugar entre 21 entradas, com 41,8% (39,0% a 44,7%). A posição é uma estimativa, não uma entrada oficial do ranking.
- No RoboLab, entre os modelos visão-linguagem-ação, só o BiMind v0.5 (8B, 49,2%) pontua mais que o Ash-Droid. O Ash-Droid supera HiDream-O1-Embodied (6B, 39,9%) e BiMind v0.1 (7B, 33,3%), com cerca de um quarto do tamanho deles.
- No MolmoSpaces, entre os modelos que não treinaram com dados desse benchmark e informam o tamanho, nenhum com menos de 4 bilhões de parâmetros pontua mais que o Ash-Droid. Ele também supera três modelos de cerca de 5 bilhões de parâmetros.
- Os dados de treino do Ash-Droid incluem o DROID, de dados reais de robô, sob CC BY 4.0, e o PolaRiS, de simulação, sob MIT. O Ash-Libero usa demonstrações do LIBERO, sob CC BY 4.0, e o LIBERO-Plus, sob MIT, além de demonstrações geradas pela Multiverse.
- Segundo a tabela de peças do repositório do SO-101, o conjunto de peças para o par de braços, seguidor e líder, soma US$ 229,88 pelos preços listados nos Estados Unidos. Há também kits prontos de vários fornecedores.
