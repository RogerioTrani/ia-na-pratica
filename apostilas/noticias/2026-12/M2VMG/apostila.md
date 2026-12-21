# Sem digitar nada, a IA acertou 71% das letras

_2026-12-21 · noticia_

A Meta FAIR apresentou o Universal Brain Model, um único modelo de fundação que lê gravações de cérebro de cinco aparelhos, EEG, MEG, iEEG, fMRI e fNIRS —, treinado com 113 mil horas de sinal vindas de 526 estudos e de mais de 35 mil pessoas, e aberto com código, pesos e benchmark. Esta apostila explica o que cada aparelho mede, como o treino de esconder três quartos do sinal transforma cinco sinais incompatíveis num padrão só, e o que os números do NeuralBench significam de verdade: primeiro lugar em cada aparelho, 24 das 35 combinações de aparelho e domínio, 71% de letras certas na digitação lida só pelo MEG e a imagem correta em primeiro lugar 15,9% das vezes. Depois de ler, você sabe instalar o pacote, rodar um dos tutoriais que funcionam em CPU, extrair vetores de uma gravação sua, entender o formato de entrada que cada aparelho exige e escolher, com critério, onde essa régua compartilhada serve ao seu trabalho, e onde ela ainda não serve.

## O fato

A Meta FAIR apresentou o Universal Brain Model, descrito como um único modelo de fundação para EEG, MEG, iEEG, fMRI e fNIRS. O anúncio veio com o modelo, o código e o banco de testes abertos, no repositório público facebookresearch/universal-brain, que exibe a data de 9 de dezembro de 2026.

O pré-treino somou 113 mil horas de gravação cerebral, reunidas de 526 estudos e de mais de 35 mil pessoas, o equivalente a treze anos de atividade cerebral acumulada num sistema só. Para medir o que o modelo aprendeu, a equipe criou o NeuralBench, um banco de 74 tarefas sobre gravações novas, e comparou o Universal Brain Model com 60 modelos que já existiam: ele ficou em primeiro nos cinco aparelhos.

No teste mais direto, lendo só o MEG, o modelo acertou 71% das letras que a pessoa estava digitando, contra 63% do Brain2Qwerty, um sistema criado exatamente para essa tarefa. Em visão, com uma resposta cerebral por imagem escolhida entre 100, ele colocou a imagem certa em primeiro lugar 15,9% das vezes.

O trabalho foi feito em colaboração com a Hospital Foundation Adolphe de Rothschild, a École Normale Supérieure, PSL, o CNRS, o Inria, a Université Paris Cité, a Université Paris-Saclay, a Université de Montpellier, o Donders Institute da Radboud University, a UC San Diego, a Yneuro e a Emotiv.

Fonte: <https://github.com/facebookresearch/universal-brain/>

## Por que isso importa

O cérebro é um só, mas as formas de medi-lo não conversam entre si. Cada aparelho enxerga uma grandeza física diferente, numa velocidade diferente e com uma resolução espacial diferente, e isso deixou a neurociência fragmentada em conjuntos de dados, modelos e métodos distintos. Um laboratório de EEG e um laboratório de fMRI publicam resultados que não se comparam diretamente, e quem trabalha com esses sinais acaba reconstruindo a mesma ponte a cada projeto.

Modelo de fundação é a resposta que a área de linguagem consagrou: uma rede treinada uma vez, em muito dados, para servir de base a várias tarefas, em vez de ser treinada do zero para cada tarefa. Aqui a aposta é a mesma, só que com sinal cerebral. O encoder é compartilhado; cada aparelho entra com sua própria camada de entrada, e cada tarefa adapta o encoder a partir dessa base comum.

Duas coisas mudam com isso. A primeira é prática: dados de cérebro que hoje vivem em caixas separadas ganham um idioma comum, o que permite acumular, comparar e reusar gravações. A segunda é metodológica, e talvez valha mais que o modelo: o NeuralBench é uma régua pública, com 74 tarefas, sobre gravações que ficam fora do treino. Qualquer laboratório pode rodar a mesma medição e discutir números comparáveis.

Vale dizer o que o anúncio não é. Os resultados são prova de conceito em tarefas de pesquisa e clínicas, medidas em condições específicas, e não um produto de leitura de pensamento. O próprio conjunto de números mostra isso: a vantagem existe, mas é estreita em visão, e o maior tamanho da rede tem 308 milhões de parâmetros, pouco perto dos modelos de linguagem usados no dia a dia.

Fonte: <https://aidemos.atmeta.com/universal-brain/blog>

## Um modelo, cinco aparelhos — e 113 mil horas de gravação

O Universal Brain Model é adaptado às 74 tarefas do NeuralBench a partir de um único encoder, que lê cada aparelho por sua própria camada de entrada. As gravações dos cinco dispositivos são cortadas em tokens, pedaços curtos de sinal, e um único modelo os lê em sequência, é assim que sinais elétricos, magnéticos e hemodinâmicos entram pela mesma porta.

O volume de dados é o que separa o projeto de um experimento pontual. Um acervo desse tamanho não se compra em lugar nenhum: ele só existe porque o pré-treino foi montado sobre conjuntos públicos, e a composição desse acervo explica muito do comportamento do modelo. O iEEG, por exemplo, traz a maior parte das horas e o maior volume em disco, mas vem de poucas pessoas, porque são eletrodos internos; o EEG é o oposto, muitas pessoas e pouco tempo de gravação por pessoa.

- EEG: Campos elétricos na superfície do couro cabeludo. No pré-treino, 42 mil horas, 22 mil pessoas e 17 TB.
- MEG: Campos magnéticos em volta da cabeça. No pré-treino, 1,6 mil horas, 1,9 mil pessoas e 5,4 TB.
- IEEG: campos elétricos dentro do cérebro, com eletrodos intracranianos. No pré-treino, 61 mil horas, 4,1 mil pessoas e 92 TB, o aparelho mais pesado em dados.
- FMRI: oxigênio no sangue medido por ressonância magnética. No pré-treino, 6,5 mil horas, 7,7 mil pessoas e 82 TB.
- FNIRS: oxigênio no sangue medido por luz. No pré-treino, 1,5 mil horas, 2,4 mil pessoas e 0,6 TB, o aparelho mais leve em dados.
- No NeuralBench, o número de tarefas por aparelho é diferente do peso em horas: EEG tem 35 tarefas, iEEG 27, fMRI 26, MEG 24 e fNIRS 20.
- As sete áreas de uso testadas são visão, audição e linguagem, sistema motor, função executiva, estados (como sono), clínico e traços.

Fonte: <https://aidemos.atmeta.com/universal-brain/blog>

## Como o modelo aprende: esconder três quartos

O mecanismo que junta tudo é mais simples do que parece. Cada gravação é fatiada em tokens, pedaços curtos de sinal, tratados como peças de uma frase. No treino, o modelo recebe um quarto da gravação e precisa prever os três quartos tapados, ao mesmo tempo em que prevê o estímulo que a pessoa via ou ouvia naquele momento: texto, fala, imagem ou vídeo. O decoder existe só para esse pré-treino; depois, cada tarefa adapta o encoder.

Por que isso ensina alguma coisa? Porque prever o trecho escondido obriga o modelo a aprender como a atividade cerebral se organiza no tempo e no espaço. Se ele sabe como o sinal deveria continuar, ele aprendeu estrutura, não só memorizou um rótulo. E é por isso que a mesma base serve depois para reconhecer imagem, marcar fase de sono ou detectar crise.

O estímulo entra como sinal de 20 Hz, com a mesma janela da janela cerebral e um token a cada 50 ms, descrito por 5.120 features extraídas de três extratores: Llama-3.2-3B (3.072 dimensões), w2v-BERT 2.0 (1.024) e DINOv2-large (1.024). Em palavras simples: o que a pessoa via ou ouvia é traduzido para o mesmo alfabeto vetorial do sinal cerebral, e o modelo aprende os dois juntos.

O tamanho importa, e a curva é limpa: Em todos os cinco aparelhos, versões maiores preenchem melhor a atividade escondida, continuam melhorando ao longo do treino, e quanto melhor jogam o jogo do trecho tapado, melhor marcam pontos no NeuralBench. A escala foi medida do menor tamanho, 1,6 milhão de parâmetros, ao maior, 308 milhões.

- Universal-brain-xtiny: encoder de 6 camadas, largura 128, 1,6M de parâmetros (46M somando a projeção de entrada).
- Universal-brain-tiny: 12 camadas, largura 192, 5,3M (50M com a projeção de entrada).
- Universal-brain-small: 12 camadas, largura 384, 21M (66M com a projeção).
- Universal-brain-base: 12 camadas, largura 768, 85M (130M com a projeção).
- Universal-brain-large: 24 camadas, largura 1024, 308M (354M com a projeção), anunciado como coming soon, ainda sem download.
- Parâmetro é cada número ajustável que o modelo aprende no treino. Note que a projeção de entrada pesa muito mais que o encoder: no xtiny, são 1,6M de encoder contra 46M no total, porque cada aparelho traz um bloco de adaptação próprio.

Fonte: <https://github.com/facebookresearch/universal-brain/>

## O NeuralBench: 74 tarefas e 60 concorrentes

Adivinhar bem dentro de casa não prova nada, então a prova veio de fora e é pública. O NeuralBench é um banco de 74 tarefas sobre gravações novas, que vai de reconhecer imagens e palavras até marcar fase de sono e detectar doença. Contra 60 modelos já existentes, modelos de fundação e o melhor modelo específico de cada aparelho e área —, o Universal Brain Model ficou em primeiro nos cinco aparelhos.

O critério do ranking merece atenção, porque é ele que dá o sentido de "primeiro". A métrica do benchmark é a média, sobre as tarefas de cada aparelho, do escore de cada modelo relativo ao melhor modelo daquela tarefa, e o resultado é apresentado também como posição. É uma régua feita para comparar modelos muito diferentes na mesma amostra, e não um placar de acerto bruto.

No detalhe por área, o modelo liderou 24 das 35 combinações de aparelho e área de uso. As exceções são informativas: em clínico, ficou em 3º de 17 no EEG, 4º de 9 no MEG, 4º de 10 no iEEG e 6º de 14 no fMRI; em visão no fNIRS foi 3º de 5; em motor no fMRI, 2º de 14; em função executiva no fNIRS, 2º de 5; em estados no iEEG, 3º de 10; e em traços ficou em 2º no MEG e 3º no fMRI.

Outro ponto que sustenta a comparação: Os dados de teste do NeuralBench ficam fora do pré-treino, e o artigo é apresentado como um modelo único adaptado às 74 tarefas. Um único modelo, e não 74 modelos treinados um por tarefa.

- 74 tarefas e 60 modelos comparados, é esse o tamanho da régua.
- 1º lugar nos cinco aparelhos: EEG, MEG, iEEG, fMRI e fNIRS.
- 24 de 35 células aparelho × domínio em que ficou à frente de todos os modelos avaliados.
- Pontos onde não foi 1º: Clínico (3º EEG, 4º MEG, 4º iEEG, 6º fMRI), visão no fNIRS (3º de 5), motor no fMRI (2º de 14), função executiva no fNIRS (2º de 5), estados no iEEG (3º de 10), traços (2º MEG, 3º fMRI).

Fonte: <https://github.com/facebookresearch/neuroai/tree/main/neuralbench-repo>

## O que a pessoa digitava e o que ela via

![71% dos caracteres acertados lendo só o MEG, contra 63% do Brain2Qwerty.](figuras/06-o-que-a-pessoa-digitava-e-o-que-ela-via.png)

_71% dos caracteres acertados lendo só o MEG, contra 63% do Brain2Qwerty._

O teste de decodificação é direto: A partir só da gravação, recovered o que a pessoa digitava ou a imagem que ela via. Na digitação, lendo apenas o MEG, o Universal Brain Model acertou 71% dos caracteres digitados, na mediana das frases, o resultado típico do grupo. O Brain2Qwerty, sistema criado exatamente para essa tarefa, chegou a 63%. Os dois números são comparáveis porque vêm do mesmo conjunto: frases digitadas em espanhol durante o MEG, 1.009 frases de teste de 23 participantes, com os dois decodificadores passando pelo mesmo modelo de linguagem, o sistema que prevê a palavra seguinte do texto.

É um ganho de 8 pontos percentuais sobre um concorrente feito sob medida, o que conta a favor do modelo de fundação: uma base geral superou um especialista. E conta contra qualquer leitura apressada, porque 71% é acerto letra a letra na mediana, numa língua só, num aparelho só, as frases de exibição publicados são exemplos entre os melhores, e é o MEG que sustenta o resultado, não o EEG nem o fNIRS.

Em visão o desafio aperta: Uma resposta cerebral por imagem, escolhida entre 100, medidas em EEG, MEG e fMRI. O modelo colocou a imagem certa em primeiro lugar 15,9% das vezes, contra 13,8% do melhor outro modelo e 1% do puro acaso. O porcentual é calculado sobre todos os participantes de teste, e os exemplos mostrados são, de novo, os melhores casos.

O que isso significa na prática: A vantagem é real e consistente em relação ao acaso, mas pequena em relação ao melhor concorrente, 2,1 pontos percentuais em visão. Um leitor de pensamento ainda está longe. O que esses testes provam é que a representação aprendida pelo modelo guarda informação sobre o estímulo, o que é o requisito mínimo para qualquer interface ou ferramenta clínica que venha depois.

- 71% das letras certas, lendo só o MEG, na mediana das frases; Brain2Qwerty: 63%.
- 1.009 frases de teste de 23 participantes, todas em espanhol, com o mesmo modelo de linguagem depois dos dois decodificadores.
- Visão entre 100 imagens, uma resposta cerebral por imagem: 15,9% em primeiro lugar, 13,8% do melhor concorrente, 1% do acaso.

Fonte: <https://aidemos.atmeta.com/universal-brain/blog>

## Um efeito colateral útil: a gravação fica mais legível

Existe um resultado que importa muito para quem pesquisa ou vende para essa área, e ele mede clareza, não acerto. Uma gravação cerebral sozinha é barulhenta: a resposta a um estímulo fica enterrada na atividade contínua do cérebro, então a saída de sempre foi juntar muitas repetições e muitas pessoas até algum sinal aparecer. Passando as mesmas gravações pelo Universal Brain Model, elas passaram a distinguir uma tarefa da outra melhor do que o sinal bruto em 10 das 12 tarefas testadas.

O ganho é de leitura, não só de pontuação. Com o modelo fica mais nítido onde, quais sensores, eletrodos ou áreas cerebrais, e quando, medido em quanto tempo depois do estímulo, o cérebro processa imagem, fala e movimento. Os mapas em trêsDimensão mostram quanto cada sensor, eletrodo ou área informa sobre a tarefa, pela correlação de Pearson (quanto mais brilhante, mais; cinza marca r ≤ 0), e as curvas mostram a decodificação ao longo do tempo em janelas de 0,5 s, de 2 s no caso da fMRI, com intervalo de 95% sobre as execuções de teste e uma faixa mais clara marcando a janela da tarefa no benchmark.

As avaliações desse capítulo usam dados mantidos de fora: participantes novos para a maioria das tarefas e, quando isso não era possível, sessões novas, estímulos novos ou janelas de gravação novas.

Por que isso muda o seu trabalho se você lida com neuroimagem? Porque encurta o caminho até um sinal detectável. Se a representação do modelo separa tarefas com menos repetições, estudos podem exigir menos amostras para mostrar o mesmo efeito, e dados já coletados podem ser reaproveitados em vez de regravados. É hipótese de trabalho sustentada pelo resultado de 10 entre 12, não promessa: o efeito foi medido nas tarefas testadas, e em duas delas o sinal não melhorou.

Fonte: <https://aidemos.atmeta.com/universal-brain/blog>

## Na clínica: do sono à epilepsia

O mesmo modelo foi testado em duas perguntas clínicas concretas, e os números mostram a direção. No sono, ele recebeu uma noite de EEG dividida em blocos de 30 segundos e devolveu as fases do sono. A concordância com o especialista chegou a 79% de acerto balanceado ao longo de 31 noites, usando o banco HMC de marcação de sono. Para comparação, a mesma leitura feita sobre potências de banda entregou 69%. Nenhuma dessas pessoas apareceu no treino do modelo.

Na epilepsia, o resultado é em crises: 82% das crises de cada paciente foram detectadas com um alarme falso por hora, ao longo de 9 pacientes, numa gravação real de EEG de couro cabeludo. Um detector feito só para essa tarefa ficou em 63%. A página apresenta esse caso como um exemplo em que o modelo acerta e remete ao artigo para os resultados médios do conjunto de 34 pacientes; nenhuma gravação desses pacientes foi usada no treino.

Leia os dois com a lente certa. Em sono, o número relevante é a diferença de 10 pontos sobre a leitura tradicional por potências de banda, com a marcação em blocos de 30 segundos igual à rotina de um laboratório de sono. Em epilepsia, o que torna o número comparável é a condição de trabalho: sensibilidade medida a uma taxa fixa de um alarme falso por hora. Um detector com taxa de alarme diferente entrega outro número, e comparar 82% com 63% sem essa condição não significa nada.

Nada aqui é produto liberado para uso em paciente: são medições em conjuntos específicos, com o modelo nunca tendo visto aquelas pessoas. O sinal clínico relevante é outro, um modelo geral, treinado para várias tarefas, ficou à frente de um detector desenhado para uma só, e isso muda a discussão sobre quanto esforço vale gastar em especialista dedicado.

Fonte: <https://aidemos.atmeta.com/universal-brain/blog>

## Instalar o pacote na sua máquina

O pacote é Python e tem um requisito de versão que não é negociável. A instalação normal traz junto os pacotes do neuroai na versão 0.5.0, e os pesos descem do Hugging Face Hub no primeiro uso, sem precisar de login, o que torna o caminho até o primeiro vetor bastante curto.

1. Confira a versão do interpretador: Rode python --version e confirme 3.12 ou mais novo, que é o mínimo declarado pelo pacote. Se a versão for antiga, crie um ambiente novo antes de instalar; instalar em versão menor não é suportado.
2. Instale o pacote no ambiente. Resultado esperado: o pip resolve e instala universal-brain junto dos pacotes neuroai 0.5.0.
3. Faça a primeira chamada de carregamento de modelo. Resultado esperado: os pesos do tamanho escolhido baixam do Hugging Face Hub automaticamente, sem pedir login.
4. Se você vai mexer no código, clone o repositório e instale a variante de desenvolvimento. Resultado esperado: a suíte de testes do pacote roda e confirma que o ambiente está íntegro antes de qualquer alteração.

```
pip install universal-brain
pip install -e ".[dev]"
pytest universal_brain
```

Fonte: <https://github.com/facebookresearch/universal-brain/>

## Os cinco tutoriais que rodam em CPU

O repositório publica notebooks que rodan em CPU em poucos minutos, usando o Universal Brain Model Tiny, o tamanho de 5,3 milhões de parâmetros, pequeno o suficiente para um notebook sem placa. Cada notebook abre uma porta diferente do modelo: dois sinais elétricos e magnéticos (MEG e EEG), o sinal intracraniano, o sinal óptico e o sinal volumétrico de ressonância.

Eles servem como teste de ambiente e como material didático. Cada um traz a tarefa, o conjunto de dados e o tamanho do download, o que permite escolher pelo peso dos dados antes de perder a tarde baixando 1,6 GB. Todos têm botão de abrir no Colab, então dá para executar sem instalar nada localmente.

Exemplo: Imagine que você trabalha com EEG de superfície e quer ver o modelo funcionando antes de levar seus dados. Comece pelo primeiro notebook da lista: ele usa o conjunto de amostra do MNE, responde a pergunta "qual dos quatro estímulos a pessoa recebeu" e, no mesmo arquivo, compara o resultado obtido a partir de 1 s de MEG com o obtido a partir de 1 s de EEG, uma demonstração direta da mesma tarefa atravessando dois aparelhos.

- Eeg_meg_decoding.ipynb: dizer qual de quatro estímulos (tons, tabuleiros; esquerda, direita) foi apresentado, a partir de 1 s de MEG e depois de 1 s de EEG. Dados: amostra do MNE, 1,6 GB.
- Ieeg_decoding.ipynb: prever a força de preensão da mão esquerda a partir de cada segundo de ECoG. Dados: Merk et al., 2022, um paciente, 33 MB.
- Fnirs_decoding.ipynb: classificar cada participante como adulto jovem (18-35) ou idoso (69+), a partir de 30 s de fNIRS, com um modelo treinado em outras duplas. Dados: InterGenSynchrony, 31 duplas, 170 MB.
- Fmri_decoding.ipynb: dizer se cada imagem mostra um animal, a partir de 4 s de fMRI. Dados: NOD, 6 execuções de um participante, 560 MB.
- Fmri_volumetric.ipynb: dizer se é criança ou adulto, a partir dos primeiros segundos de volumes de fMRI em espaço MNI, projetados em fs_LR com o Connectome Workbench. Dados: conjunto de desenvolvimento do nilearn, 66 participantes, 400 MB.

Fonte: <https://github.com/facebookresearch/universal-brain/>

## Ler uma gravação em código

O caminho mínimo tem três peças: Um processor, um encoder e a chamada. O processor cuida de ler o arquivo, cortar nas janelas pedidas e aplicar o pré-processamento do aparelho; o encoder devolve os tokens. O bloco abaixo vem da documentação do repositório e roda com o MNE sample, então você pode copiá-lo sem preparar nada.

O detalhe que faz diferença é o formato da saída: tokens com dimensões janelas × (60 canais × 16 patches) × 768. Tirar a média nessa dimensão de tokens produz um vetor por janela, que é o que se usa em seguida, por exemplo, num probe linear.

O argumento device aceita "eeg", "meg", "ieeg", "fnirs" e "fmri", e o argumento de tamanho aceita os publicados, "xtiny", "tiny", "small" e "base"; é possível fixar uma revisão do Hub ou apontar para o caminho de um checkpoint local, baixado ou produzido pelo seu próprio pré-treino. As mesmas instruções aceitam tensores direto, sem processor: x com dimensões janelas, canais e amostras e, para tudo menos fMRI, channel_positions; em iEEG e fNIRS, região e tipo de canal entram em channel_regions e channel_types quando conhecidos.

- EEG: Amostragem 200 Hz, banda passante 0,1–75 Hz com notch em 50 e 60 Hz, escala por canal cortada em ±20, janela de 8 s, um token para cada 0,5 s de um canal, canais descritos por posição 3D em MNI305, em metros.
- MEG (magnetômetros e gradiômetros): 200 Hz, filtros e escala como no EEG, janela de 8 s, um token por 0,5 s de sensor; a descrição do canal reúne posição MNI305 (3 valores), direção (3) e um-hot magnetômetro/gradiômetro (2).
- IEEG (sEEG, ECoG, DBS): amostragem 500 Hz, banda passante 0,1–200 Hz com notch em 50 e 60 Hz, mesma escala, janela de 8 s, um token por 0,5 s de contato, posição 3D no referencial da cabeça em metros × 4,348, com região e tipo opcionais.
- FMRI: amostragem 1 Hz, sinal com tendência removida, z-score por grayordinate, janela de 16 s começando 5 s depois da janela do estímulo, um token a cada 2 s de um parcel de Glasser ou de uma estrutura subcortical, canais nos 91 mil grayordinates fs_LR CIFTI, em ordem padrão.
- FNIRS (HbO e HbR de cada par como canais consecutivos): amostragem 5 Hz, banda passante 0,01–0,5 Hz, escala resistente a valores atípicos, cortada em ±5, janela de 16 s a partir de 5 s depois da janela do estímulo, um token a cada 2 s de um par fonte-detector, posição MNI305 do ponto médio do par, em metros, com região e tipo opcionais; pares mais próximos que 15 mm são descartados.
- Estímulo: 20 Hz, janela igual à janela cerebral, um token a cada 50 ms, 5.120 features vindas de Llama-3.2-3B (3.072), w2v-BERT 2.0 (1.024) e DINOv2-large (1.024).

```
import mne
import torch

from universal_brain import load_encoder, load_processor

path = mne.datasets.sample.data_path() / "MEG" / "sample" / "sample_audvis_raw.fif"
processor = load_processor("base", device="eeg")
encoder = load_encoder("base", device="eeg")

inputs = processor(path, starts=[0, 8, 16], duration=8)  # three 8-s windows
with torch.no_grad():
    tokens = encoder(**inputs)  # (3 windows, 60 channels x 16 patches, 768)
embedding = tokens.mean(dim=1)  # one vector per window, e.g. for a linear probe
```

Fonte: <https://github.com/facebookresearch/universal-brain/>

## Rodar o NeuralBench e o pré-treino no terminal

O benchmark é instalável à parte e roda por linha de comando. O primeiro par de linhas instala o neuralbench e roda a configuração lite de EEG com o adaptador do Universal Brain Model, testando duas formas de usar o encoder congelado: atenção sem agregação, ajustada ou não por fine-tuning linear. É o caminho para checar números na sua máquina antes de confiar em qualquer tabela.

A documentação do repositório mostra que a avaliação aceita outro tamanho publicado no lugar do padrão, apontando para o checkpoint correspondente no Hub, troque apenas o argumento de checkpoint e mantenha o resto do comando igual para comparar sem mover outras variáveis.

Os dois últimos comandos são o pré-treino. Os configs em universal_brain/configs listan os conjuntos usados pelos checkpoints publicados, e universal_brain/launch.py os executa em Slurm. A primeira linha apenas imprime a configuração escolhida, o que serve para conferir datasets e aparelhos sem subir nenhum job; a segunda roda a grade de tamanhos publicados, de xtiny a base. Um conjunto cuja classe de estudo não estiver instalada é simplesmente pulado, os públicos vêm com o NeuralFetch, e os dados de teste do NeuralBench ficam fora do pré-treino.

- Pastas e posicionamento em Slurm vêm de variáveis de ambiente, e os padrões são: NEURALSET_STUDY_FOLDER em ~/studies, um diretório por estudo; UNIVERSAL_BRAIN_DIR em ~/universal-brain, com cache em cache/ e execuções em results/; NEURALSET_PRESETS_CACHE_FOLDER com as features dos extratores pré-configurados.
- As variáveis de fila são SLURM_PARTITION, SLURM_QOS, SLURM_ACCOUNT e SLURM_CONSTRAINT para os jobs de treino; EXTRACTOR_PARTITION e EXTRACTOR_QOS para a extração de features de estímulo em GPU; CPU_PARTITION e CPU_QOS para os jobs de CPU; WANDB_HOST e WANDB_ENTITY para registro de experimentos.

```
pip install neuralbench
neuralbench eeg lite -m universal_brain_eeg -w frozen_no-agg_attentive lpft_no-agg_attentive
python -m universal_brain.launch --devices eeg meg --size base --print  # show the config
python -m universal_brain.launch --grid scaling  # the released sizes
```

Fonte: <https://github.com/facebookresearch/universal-brain/>

## Os números

- 113 mil horas: volume de gravação do pré-treino, equivalente a treze anos de atividade cerebral, reunidos de 526 estudos e de mais de 35 mil pessoas. É o tamanho da base, não uma medida de desempenho.
- 5 aparelhos e 1 único encoder: EEG, MEG, iEEG, fMRI e fNIRS, cada um com sua camada de entrada. O resultado "primeiro em cada aparelho" só tem sentido lido junto com essa arquitetura.
- 74 tarefas e 60 modelos comparados: o escopo do NeuralBench. É uma comparação entre modelos nas mesmas tarefas, e não um total de acertos em 74 provas.
- 71% contra 63%: letras certas lendo só o MEG, na mediana das frases, contra o Brain2Qwerty, feito para essa tarefa. Vem de 1.009 frases de teste de 23 participantes, todas em espanhol, com o mesmo modelo de linguagem nos dois lados. É acerto letra a letra, não frase reconstruída, não português, não EEG.
- 15,9% contra 13,8% contra 1%: imagem certa em primeiro lugar entre 100, com uma resposta cerebral por imagem, medida sobre todos os participantes de teste. Vantagem real sobre o acaso, pequena sobre o melhor concorrente.
- 10 de 12 tarefas: em quantas as mesmas gravações, lidas pelo modelo, separaram melhor uma tarefa da outra em relação ao sinal bruto. É ganho de legibilidade do sinal, não de pontuação.
- 79% de concordância balanceada com o especialista, em blocos de 30 segundos ao longo de 31 noites, contra 69% da mesma leitura feita com potências de banda. Nenhuma dessas pessoas esteve no treino.
- 82% das crises detectadas a um alarme falso por hora, em 9 pacientes, contra 63% de um detector especializado. A taxa de alarme é parte do número: mudando a taxa, muda a sensibilidade.
- 308 milhões de parâmetros no maior tamanho (large, ainda por lançar) e 1,6 milhão no menor (xtiny): a rede é pequena perto dos modelos de linguagem de uso diário, e a melhoria do acerto do trecho escondido do menor ao maior foi observada nos cinco aparelhos.
- 9 de dezembro de 2026: data exibida pela página do repositório público, onde estão o artigo técnico, o código e os pesos.

Fonte: <https://aidemos.atmeta.com/universal-brain/blog>

## O que muda para você

O resultado que atravessa a fronteira da neurociência é o desenho, não o eletrodo. O que foi aberto é uma receita: sinais heterogêneos viram tokens num formato único, o treino esconde boa parte da entrada e pede a reconstrução junto do que acompanhava aquele momento, e a avaliação é publicada como banco de tarefas que qualquer laboratório roda.

Imagine que você mantém um acervo de séries temporais de sensores, máquinas, redes, vestíveis, o que for, em caixas que ninguém consegue comparar entre si, cada projeto com sua window, sua taxa de amostragem e sua métrica própria. O movimento que o Universal Brain Model faz, nessa situação, tem três gestos: definir um token canônico por aparelho, com amostragem, filtros, escala e janela escritos explicitamente; treinar uma base reconstruindo a entrada mascarada junto do sinal que a acompanhava; e abrir um conjunto de tarefas de teste, com os dados de teste mantidos fora do treino.

Exemplo: Um time que tem três fontes de sinal com granularidades diferentes pode parar de treinar um modelo por fonte e adotar um encoder compartilhado com uma camada de entrada por fonte, exatamente a escolha de arquitetura que permitiu ao Universal Brain Model ser avaliado como um único modelo em cinco aparelhos. O custo visível nessa escolha aparece na tabela de tamanhos: a projeção de entrada pesa muito mais que o encoder, 46M contra 1,6M no xtiny.

Para quem trabalha com IA aplicada, o recorte honesto é este: a digitação pelo pensamento pode demorar, e a régua compartilhada já serve hoje. Antes de qualquer interface nova, o ganho imediato está em medir métodos diferentes sobre as mesmas tarefas e em reaproveitar gravações que antes exigiam repetição para revelar sinal.

Fonte: <https://github.com/facebookresearch/universal-brain/>

## O que fazer hoje

Dá para sair do zero ao primeiro vetor de gravação numa tarde, sem hardware e sem placa de vídeo. Os passos abaixo seguem a ordem que a própria documentação organiza: instalar, rodar um notebook que funciona em CPU, extrair embeddings de uma gravação e, só depois, rodar a avaliação.

1. Instale o pacote num ambiente Python 3.12 ou mais novo, com o comando do bloco abaixo. Resultado esperado: o neuroai 0.5.0 entra junto e o import de universal_brain funciona.
2. Abra o tutorial eeg_meg_decoding.ipynb no Colab e execute de ponta a ponta. Resultado esperado: o download de 1,6 GB do conjunto de amostra do MNE termina e o notebook devolve a decisão entre os quatro estímulos primeiro para 1 s de MEG e depois para 1 s de EEG.
3. Rode o bloco de código da seção "Ler uma gravação em código" para produzir embeddings próprios. Resultado esperado: três janelas de 8 s viram tokens de shape 60 canais × 16 patches × 768, e a média nessa dimensão entrega um vetor por janela.
4. Escolha uma das suas tarefas e escreva-a no formato do NeuralBench, com o aparelho, a área de uso e a métrica explícitos. Resultado esperado: você tem uma linha comparável à tabela de 74 tarefas, em vez de um número isolado.
5. Leia o artigo técnico em PDF dentro do repositório antes de citar qualquer resultado em decisão ou apresentação. Resultado esperado: você cita o número com o recorte certo, aparelho, conjunto e condição da medição.

```
pip install universal-brain
```

Fonte: <https://github.com/facebookresearch/universal-brain/>

## O que conferir antes de confiar

Há quatro pontos que mudam a leitura de tudo acima, e eles estão na documentação, não em nota de rodapé: licença, versão publicada, recorte dos números e origem do benchmark.

O projeto está aberto, mas as partes têm licenças diferentes. O código é MIT; os pesos são CC BY-NC 4.0, ou seja, uso não comercial. Antes de planejar um produto com esses checkpoints, trate isso como restrição de projeto, não como detalhe jurídico.

Os checkpoints publicados são a versão v0.1 e foram treinados num subconjunto dos estudos de pré-treino; a atualização dos pesos e o modelo large, de 308 milhões de parâmetros, estão anunciados como coming soon. Qualquer número que você reproduzir hoje vem de uma base menor que a descrita no anúncio, e isso explica por que repetir um resultado do artigo pode dar diferente.

- Confira se o número que você está citando é do modelo de fundação ou do melhor modelo específico da tarefa: os dois convivem na mesma tabela, e passar o resultado de um para o outro é o erro mais comum nesta história.
- Respeite o recorte de cada teste: 71% é letra a letra na mediana das frases, só no MEG, em frases de teste digitadas em espanhol; 15,9% é primeira escolha entre 100 imagens, com uma resposta cerebral por imagem, sobre todos os participantes de teste; 82% de crises vale à condição de um alarme falso por hora.
- Em sono e epilepsia, a página apresenta exemplos em que o modelo acerta e remete ao artigo para as médias; o conjunto completo da testagem de crises tem 34 pacientes, contra os 9 mostrados.
- Verifique a separação treino e teste antes de tratar qualquer resultado como geral: os dados de teste do NeuralBench ficam fora do pré-treino, as avaliações de legibilidade usam participantes novos para a maioria das tarefas, e, quando não, sessões, estímulos ou janelas de gravação novas, e nenhum paciente das testagens clínicas apareceu no treino.
- O NeuralBench foi construído pela mesma equipe que publicou o modelo, e o ranking usa a média do escore relativo ao melhor modelo de cada tarefa. Antes de comparar seu método com esses números, baixe o benchmark e rode a mesma configuração, em vez de copiar a posição da tabela.
- Confira a exigência de pré-processamento do seu aparelho antes de culpar o modelo: taxa de amostragem, banda passante, notch, tipo de escala e tamanho de janela são fixos por dispositivo, e entrada fora desse padrão não produz o resultado publicado.
- Requisitos de ambiente: Python 3.12 ou mais novo, PyTorch, e os pacotes neuroai 0.5.0 instalados pelo pacote. Para pré-treino, os configs correm em Slurm, e um estudo cuja classe não esteja instalada é pulado silenciosamente, confira a lista de conjuntos carregados no print da configuração.

Fonte: <https://github.com/facebookresearch/universal-brain/>

## Glossário

- Modelo de fundação: Modelo treinado uma vez em grande volume de dados para servir de base a muitas tarefas, em vez de ser treinado para uma só.
- Token: Pedaço curto de sinal tratado como peça de uma frase; no EEG e no MEG, são 0,5 s de um canal.
- EEG: Registro dos campos elétricos na superfície do couro cabeludo.
- MEG: Registro dos campos magnéticos em volta da cabeça.
- IEEG: registro elétrico dentro do cérebro, com eletrodos implantados; inclui sEEG, ECoG e DBS.
- ECoG: Eletrocorticografia, registro elétrico direto sobre a superfície do cérebro.
- FMRI: medida de oxigênio no sangue por ressonância magnética.
- FNIRS: medida de oxigênio no sangue por luz; HbO é oxihemoglobina e HbR é desoxihemoglobina.
- Pré-treino mascarado: Treino em que parte do sinal é escondida e o modelo prevê o que foi tapado.
- Estímulo: O que a pessoa via ou ouvia durante a gravação, representado como sinal de 20 Hz no treino.
- Grayordinate: Ponto do córtex em espaço padronizado; na fMRI do modelo, são os 91 mil grayordinates fs_LR CIFTI.
- Parcel de Glasser: Região cerebral do atlas padronizado usado para descrever canais de fMRI.
- MNI305: Referencial cerebral padronizado em que as posições de eletrodos e sensores são descritas, em metros.
- Banda passante e notch: Filtro que deixa passar uma faixa de frequências e filtro que remove faixas estreitas, como 50 e 60 Hz da rede elétrica.
- Escala robusta: Normalização do sinal calculada de forma pouco sensível a valores extremos, cortada em ±20 no EEG e ±5 no fNIRS.
- Probe linear: Classificador simples treinado sobre os vetores produzidos pelo modelo, sem ajustar o modelo inteiro.
- Parâmetro: Número ajustável que o modelo aprende durante o treino.
- NeuralBench: Banco de 74 tarefas sobre gravações novas, criado pela equipe para avaliar o modelo.
- Mediana das frases: Resultado típico do conjunto, o valor central, e não a média.
- Acerto balanceado: Métrica de acerto que pondera as classes, usada na marcação de fases do sono.
- Alarme falso por hora: Taxa de falsos positivos normalizada pelo tempo de gravação; define a condição em que a sensibilidade foi medida.
- Checkpoint: Versão salva dos pesos do modelo, distribuída pelo Hugging Face Hub.
- Slurm: Gerenciador de fila de cluster usado para rodar os jobs de pré-treino.
- CC BY-NC 4.0: Licença de uso que exclui finalidade comercial.

Fonte: <https://github.com/facebookresearch/universal-brain/>

## Para onde ir depois

- Leia o artigo técnico em PDF dentro do repositório, no caminho main/paper/universal_brain_model.pdf, para encontrar as médias completas dos testes clínicos em vez dos exemplos destacados.
- Abra a demonstração em aidemos.atmeta.com/universal-brain/ para percorrer os gráficos de escala, o mapa de tarefas do NeuralBench e os casos de decodificação.
- Baixe os pesos em huggingface.co/facebook/universal-brain-base e teste os tamanhos xtiny, tiny, small e base na sua própria gravação.
- Clone o NeuralBench e o NeuralFetch, nos repositórios da pasta neuroai, para rodar a régua aberta e trazer os conjuntos públicos que compõem o pré-treino.
- Acompanhe a segunda parte do anúncio da Meta FAIR, o Brain Perception Decoder, na página do Universal Brain Model, e as novas versões de checkpoints e do modelo large no repositório.
- Se você usar o modelo, o código ou os pesos em trabalho publicado, cite o artigo técnico com o bloco de citação que está no repositório.
- Pratique: Leve uma gravação sua pelo tutorial de CPU, extraia os vetores por janela e treine um probe linear sobre ela; depois escreva sua tarefa no formato do NeuralBench e rode a mesma avaliação no tamanho xtiny e no base para sentir a curva de escala na sua própria tarefa.

Fonte: <https://github.com/facebookresearch/universal-brain/>
