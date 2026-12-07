# Ajustar GPT-2 leva minutos numa GPU; treinar do zero, dias

_2026-12-07 · tutorial_

Esta apostila ensina a treinar um GPT de verdade do zero, em cerca de 3 minutos, no processador de um notebook, sem tocar em placa de vídeo. Você vai entender por que o texto precisa virar fluxo de números, o que cada hyperparâmetro muda na rede e como o loop de treino transforma caracteres aleatórios em falas de peça. Depois de ler, você sabe preparar o dataset Shakespeare, rodar o treino em CPU com as flags certas, localizar os checkpoints gerados e extrair amostras do modelo. Também dá para comparar a sua run de CPU com a configuração de GPU, fazer fine-tuning de um GPT-2 pré-treinado e repetir o mesmo ciclo em outro dataset. No fim, você tem como julgar se o modelo aprendeu de fato e onde estão as armadilhas de memória, de versão do PyTorch e de custo de treino.

## O que você terá no fim

No fim desta leitura, você terá um modelo de linguagem treinado por você, capaz de gerar texto em estilo shakespeariano, e saberá explicar o que aconteceu em cada etapa. O caminho completo cabe em uma máquina comum: preparar o dataset, ajustar a configuração pela linha de comando, rodar o treino, conferir os arquivos salvos e gerar amostras.

Treinar um modelo grande de IA costuma exigir GPU, e é justamente aí que o exercício vale a pena. Fazer o loop inteiro em uma CPU de notebook tira o mistério da arquitetura: você vê o dado bruto virar números, vê a loss cair e vê o texto sair. Um treino de 3 minutos na sua máquina prova o princípio, e quem domina esse loop entende por que modelos grandes pedem placas de vídeo.

O suporte é o nanoGPT, descrito no próprio repositório como o jeito mais simples e rápido de treinar ou fazer ajuste fino de GPTs de tamanho médio. O código é plano e legível: o train.py é um loop de treino de cerca de 300 linhas e o model.py é uma definição de GPT de cerca de 300 linhas, que opcionalmente carrega os pesos do GPT-2 da OpenAI.

Depois de executar os passos, você também consegue julgar o resultado com números, e não com impressão: a run de CPU deste tutorial chega a uma loss de validação de 1,88, enquanto a configuração original em GPU fecha em 1,4697. Essa diferença é a conta entre velocidade e qualidade, e é ela que mostra o tamanho do salto entre um brinquedo didático e um modelo de verdade.

Fonte: <https://github.com/karpathy/nanoGPT>

## Como isso funciona: prever o próximo caractere

Um GPT não aprende frases inteiras de uma vez. Ele aprende uma única tarefa: dado um pedaço de texto, qual é o próximo item. No tutorial o item é o caractere, porque o modelo é character-level. Cada iteração de treino ajusta os pesos da rede para que ela preveja melhor o próximo caractere, e é essa repetição, milhares de vezes, que produz texto legível no fim.

O treino não aceita texto bruto. Ele precisa de um fluxo de números, e é isso que o script de prepare faz: baixa as obras de Shakespeare como um arquivo de 1 MB e devolve dois binários na pasta do dataset, um de treino e outro de avaliação. Nessa tokenização por caractere, cada letra vira um inteiro, e assim o modelo consegue enxergar padrões estatísticos no que está sendo lido. Sem esses dois arquivos, o script de treino não tem o que processar.

Sobre esse fluxo de inteiros trabalha um Transformer. O contexto define quantos caracteres a rede enxerga por vez; dentro dele, cada token recebe um embedding, e as camadas com suas cabeças de atenção misturam informações entre posições para estimar a probabilidade do próximo token. Na geração, o mesmo mecanismo roda ao contrário e em sequência: o modelo escolhe o próximo caractere pelo mapa de probabilidades, acrescenta ao texto e recomeça. Por isso a amostragem é caractere por caractere, e não palavra por palavra.

A métrica que amarra tudo é a loss de validação, o número que mede o acerto do próximo caractere em dados que o modelo não usou para ajustar os pesos. Ela é sempre relativa: 1,88 na run de CPU deste tutorial não é pior nem melhor que 1,4697 em GPU de forma absoluta, porque as duas mudam contexto, tamanho de rede e avaliação ao mesmo tempo. O que dá para concluir é a direção — rede menor e contexto menor produzem texto pior — e não um ranking universal.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Antes de começar: ambiente e dependências

O que o tutorial exige é Python com PyTorch e mais algumas bibliotecas de apoio. O repositório lista a instalação em um comando só, e ela traz o necessário tanto para o caminho didático em CPU quanto para os caminhos que usam checkpoints do GPT-2 ou descem o OpenWebText.

Cada dependência tem um papel. O pytorch é o motor do treino. O numpy sustenta a aritmética. O transformers é usado para carregar checkpoints do GPT-2 da Hugging Face. O datasets serve quando a intenção é baixar e pré-processar o OpenWebText. O tiktoken é o código de BPE rápido da OpenAI, usado nas versões de dataset que tokenizam por subpalavra. O wandb é opcional, para registro de experimentos, e o tqdm desenha as barras de progresso.

O repositório recomenda buscar a versão nightly do PyTorch, mais recente, porque ela tende a deixar o código mais eficiente. Mesmo sem ela o tutorial funciona. Como o código usa PyTorch 2.0 por padrão, que traz o torch.compile, vale saber desde já que essa é a principal fonte de erro em CPU e em Windows — e a solução é uma flag, não uma edição de arquivo.

Rode os comandos dentro da pasta do projeto. Os caminhos do dataset são relativos, então executar fora da pasta quebra a localização dos arquivos logo no primeiro passo.

- O arquivo train.py é um loop de treino de cerca de 300 linhas; o model.py é a definição do GPT, também de cerca de 300 linhas.
- O repositório é uma reescrita do minGPT, com prioridade para desempenho em vez de didática.
- Para o caminho em CPU, o requisito é basicamente pytorch e numpy; transformers, datasets e tiktoken entram nos caminhos que usam pesos do GPT-2 ou o OpenWebText.

```
pip install torch numpy transformers datasets tiktoken wandb tqdm
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Passo a passo

Os seis primeiros itens produzem o texto. Os dois últimos são extras que valem o tempo: comparar a run de CPU com a configuração de GPU e repetir o ciclo em outro dataset. Cada comando aparece na seção seguinte, copiado do README oficial.

1. Entre na pasta do projeto e rode o prepare do dataset shakespeare_char: o script baixa as obras de Shakespeare como um arquivo de 1 MB e cria train.bin e val.bin na pasta do dataset.
2. Defina o dispositivo na linha de comando, sem editar arquivo nenhum, acrescentando --device=cpu e --compile=False: o treino passa a rodar no processador, com contexto, lote e rede menores que os da configuração de GPU.
3. Rode o comando completo do treino: a loss de validação aparece no log a cada iteração e chega a 1,88 em cerca de 3 minutos de CPU.
4. Abra a pasta out-shakespeare-char: ela contém os checkpoints gravados pelo treino, incluindo o de menor loss de validação, que é o peso carregado na etapa seguinte.
5. Rode o sample.py apontando o --out_dir para essa pasta e com --device=cpu: o console exibe falas em estilo shakespeariano, no formato de peça.
6. Leia a saída e procure rubricas de personagem e frases com ritmo: se elas aparecem, o modelo aprendeu o padrão do dataset e o loop funcionou.
7. Compare com a configuração da GPU rodando o mesmo comando de treino sem as flags de CPU: em uma A100 o treino leva cerca de 3 minutos e a melhor loss de validação é 1,4697.
8. Repita o ciclo com outro dataset, rodando o prepare correspondente, como o do OpenWebText: os mesmos train.bin e val.bin são criados e o treino e a amostragem seguem iguais.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Passo 1 — Prepare o dataset de Shakespeare

Este é o degrau que transforma literatura em dado. O script entra na internet, baixa as obras completas de Shakespeare como um arquivo único de 1 MB e converte o texto em um grande fluxo de inteiros, gravando o resultado em dois arquivos: train.bin, usado para ajustar os pesos, e val.bin, usado para medir se o modelo está aprendendo de fato ou só decorando.

A divisão em dois arquivos não é cosmética. Sem um conjunto de avaliação separado, qualquer loss baixa parece progresso, inclusive quando o modelo está apenas decorando o treino. É o val.bin que sustenta o número 1,88 do tutorial e é ele que escolhe qual checkpoint é o melhor.

Rode o comando dentro da pasta do projeto. O script baixa as obras de Shakespeare sozinho, mas espera encontrar a pasta data/shakespeare_char ao lado, e é lá que os binários aparecem. Nessa tokenização por caractere, cada letra vira um inteiro, e o alfabeto minúsculo do dataset é o que permite treinar uma rede tão pequena em tão pouco tempo.

O treino lê esses binários, nunca o texto. Se você abrir o train.bin verá bytes, não frases — e é exatamente esse fluxo numérico que a rede consome.

- Resultado esperado: train.bin e val.bin aparecem na pasta do dataset, com os caracteres já convertidos em fluxo de inteiros.
- Armadilha: rodar fora da pasta do projeto faz o caminho do dataset não existir.
- Sem esses dois arquivos, o script de treino não tem o que processar.

```
python data/shakespeare_char/prepare.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Passo 2 — Ajuste a configuração para CPU

A configuração do repositório define tamanho da rede, batch size e dispositivo, e ela foi escrita para GPU. Aqui ninguém edita arquivo: as flags vão na linha de comando e sobrescrevem o que estiver no arquivo de config. São duas obrigatórias, e entender o que cada uma faz evita a maior parte dos erros de iniciante.

A primeira, --device=cpu, coloca o processador no lugar da placa de vídeo. Sem ela, o PyTorch procura GPU e o treino falha antes de começar. A segunda, --compile=False, desliga a compilação do PyTorch 2.0, que trava na CPU. O repositório trata isso como solução oficial de compatibilidade: o código usa torch.compile por padrão, recurso novo e experimental que não está disponível em todas as plataformas, incluindo Windows.

O efeito prático é um treino mais lento e bem menor, que cabe na sua máquina. O custo é direto: menos contexto, rede menor e avaliação mais barata produzem loss pior. Em troca, o loop inteiro roda em cerca de 3 minutos.

Há uma terceira possibilidade, para quem está em notebook com Apple Silicon e PyTorch recente: acrescentar --device=mps faz o treino usar a GPU integrada ao chip, o que acelera bastante o processo e permite redes maiores.

- --device=cpu manda o cálculo para o processador; sem ela o PyTorch procura GPU.
- --compile=False desliga o torch.compile do PyTorch 2.0, que trava na CPU e é a causa comum de erro em Windows.
- --device=mps, em Apple Silicon com PyTorch recente, usa a GPU do chip e acelera o treino de forma significativa, permitindo redes maiores.
- O repositório registra que a compilação rende ganho claro onde funciona: o tempo de iteração cai de cerca de 250 ms para 135 ms.

```
--device=cpu --compile=False
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Passo 3 — Rode o treino de 3 minutos na CPU

Este é o coração do tutorial. O comando lê os binários do dataset, passa cada pedaço pela rede, calcula a perda e atualiza os pesos, repetindo isso 2000 vezes. Cada flag é uma decisão de escala, e o conjunto é o que torna possível treinar em um notebook.

O contexto encolhe para 64 caracteres, contra os 256 da configuração de GPU, e o lote leva 12 exemplos por iteração, e não 64. A rede tem 4 camadas, 4 cabeças e 128 dimensões de embedding. A avaliação usa 20 passos, o que dá uma estimativa um pouco mais ruidosa, porém mais rápida, no lugar dos 200 da configuração original. O registro sai a cada 1 iteração, então o log anda em tempo real.

São 2000 iterações, com decaimento da taxa de aprendizado nos mesmos 2000 passos, e dropout em 0. A taxa decair junto com o total de iterações é o padrão esperado: o --lr_decay_iters acompanha o --max_iters. O dropout zerado não é descuido — com uma rede tão pequena, a regularização extra só atrapalha o ajuste.

Em cerca de 3 minutos a loss de validação chega a 1,88, o número que mede o acerto do próximo caractere. Ele diz que o modelo aprendeu a distribuição de caracteres do dataset, e não que o texto está bom. Se faltar memória no meio do caminho, a resposta está nas mesmas flags: reduza o contexto e o tamanho da rede.

- --eval_iters=20 reduz a avaliação para 20 passos, mais rápida e mais ruidosa que os 200 do padrão.
- --block_size=64 limita o contexto a 64 caracteres; o padrão de GPU é 256.
- --batch_size=12 processa 12 exemplos por iteração; o padrão de GPU é 64.
- --n_layer=4 --n_head=4 --n_embd=128 definem uma rede bem menor que a de GPU.
- --max_iters=2000 e --lr_decay_iters=2000 fecham o treino em 2000 iterações, com o decaimento da taxa acompanhando o total.
- --dropout=0 desliga a regularização por causa do tamanho reduzido da rede.
- --log_interval=1 faz o log imprimir a cada iteração.

```
python train.py config/train_shakespeare_char.py --device=cpu --compile=False --eval_iters=20 --log_interval=1 --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Passo 4 — Confira os checkpoints salvos

O modelo fica guardado no disco, e essa checagem é a mais rápida de que o treino produziu algo real. Os checkpoints são gravados no diretório definido pelo --out_dir da configuração, que neste tutorial é a pasta out-shakespeare-char, nome que vem do dataset.

O treino escreve checkpoints de tempos em tempos, e entre eles está o de menor loss de validação. É esse peso que a etapa de amostragem carrega quando você aponta o sample.py para a pasta. Em outras palavras, a pasta de saída é o contrato entre o treino e a geração: o que não estiver lá não existe para a inferência.

Se a pasta estiver vazia, o treino não chegou ao fim. Antes de tentar amostrar, leia o log: um erro de dispositivo, uma exceção de memória ou um Ctrl+C no meio deixam o treino sem checkpoint utilizável, e o sintoma no passo seguinte é uma falha de carregamento, não um texto ruim.

Guarde também o hábito de anotar qual comando gerou qual pasta. Como o --out_dir vem da configuração, rodar variantes diferentes na mesma cópia do projeto faz um resultado pisar no outro.

- Resultado esperado: a pasta out-shakespeare-char existe e contém checkpoints, incluindo o de menor loss de validação.
- Se a pasta estiver vazia, o treino não terminou: confira o log antes de amostrar.
- O mesmo mecanismo vale nos outros caminhos: por padrão, os checkpoints vão sendo escritos periodicamente no --out_dir.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/config/train_shakespeare_char.py>

## Passo 5 — Gere amostras com o modelo treinado

A inferência começa pela pasta onde o treino gravou os pesos. O script de amostragem aponta para lá com o --out_dir e roda no processador com --device=cpu. Ele carrega o modelo e gera texto novo caractere por caractere, escolhendo o próximo pelo mapa de probabilidades da rede.

O console entrega a prova de que um GPT aprendeu: falas de peça, com rubricas de personagem e ritmo, vindas de uma rede minúscula treinada em minutos. O texto não é Shakespeare, e nem poderia — o que aparece é a assinatura estatística do dataset, com a estrutura visual de uma peça e palavras que às vezes não existem.

Para ver mais texto, aumente as flags de número de amostras e de tokens por amostra no mesmo script. É o ajuste certo quando a saída parece curta demais, e é diferente de treinar mais: aqui você só muda quanto texto o modelo já treinado escreve.

Esse comando é o mesmo teste qualitativo do fim do tutorial. Rodá-lo duas vezes com o mesmo checkpoint não garante a mesma saída, porque a escolha do próximo caractere é amostrada do mapa de probabilidades.

- --out_dir aponta para a pasta de saída do treino, o lugar de onde vem o melhor checkpoint.
- --device=cpu repete em inferência a mesma decisão de dispositivo do treino.
- Mais amostras e mais tokens por amostra no mesmo script geram texto maior, sem mexer no modelo.

```
python sample.py --out_dir=out-shakespeare-char --device=cpu
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Passo 6 — Compare com a configuração da GPU

![Mesma arquitetura em duas escalas: a run de CPU parou em 1,88; em uma A100, 1,4697.](figuras/10-passo-6-compare-com-a-configuracao-da-gp.png)

_Mesma arquitetura em duas escalas: a run de CPU parou em 1,88; em uma A100, 1,4697._

A comparação mais honesta que existe neste tutorial é a mesma arquitetura em duas escalas. Em GPU, o caminho é o mesmo comando, sem as flags de CPU. Se você abrir o arquivo de configuração, verá o que ela define: um GPT com contexto de até 256 caracteres, 384 canais de feature e um Transformer de 6 camadas com 6 cabeças em cada uma.

Em uma A100, esse treino leva cerca de 3 minutos e a melhor loss de validação é 1,4697. Sua run de CPU parou em 1,88, com contexto de 64 caracteres. Os dois tempos são parecidos, e é aí que mora a lição: a GPU entrega rede maior, contexto maior e avaliação mais confiável na mesma janela de 3 minutos.

A troca é velocidade contra qualidade. A rede de CPU é 4 camadas com 4 cabeças e embedding de 128; a de GPU é 6 camadas com 6 cabeças e 384 canais. A avaliação em CPU usa 20 passos contra 200, então o próprio número de 1,88 vem de uma estimativa mais ruidosa, o que é mais um motivo para não tratá-lo como medida absoluta de qualidade.

Na saída, a diferença aparece antes de qualquer número. O README mostra amostras da run em GPU com falas atribuídas a ANGELO e DUKE VINCENTIO, em versos bem formados, enquanto a run de CPU entrega um texto com aparência de peça e palavras tortas — um acerto parcial do padrão, não um erro.

- GPU: contexto de até 256 caracteres, 384 canais de feature, Transformer de 6 camadas com 6 cabeças, cerca de 3 minutos em uma A100 e melhor loss de validação de 1,4697.
- CPU deste tutorial: contexto de 64 caracteres, rede de 4 camadas, 4 cabeças e 128 dimensões de embedding, cerca de 3 minutos e loss de 1,88.
- A avaliação também muda: 20 passos na CPU, contra 200 na configuração original.

```
python train.py config/train_shakespeare_char.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/config/train_shakespeare_char.py>

## Passo 7 — Ajuste hyperparâmetros ou faça fine-tuning

Chegou a hora de mexer nos números, e o caminho é pela linha de comando. Dá para aumentar o contexto com --block_size, o tamanho da rede e a duração do treino, para quem pode esperar mais. A contrapartida é direta: mais contexto e mais camadas cobram mais memória e mais tempo.

Existe uma rota mais eficiente para ganhar qualidade, indicada pelo README: partir de um GPT-2 pré-treinado e fazer ajuste fino no mesmo dataset. Ajuste fino não é um mecanismo diferente — é o mesmo treino, inicializando de um checkpoint com init_from e treinando por menos tempo e com taxa de aprendizado menor. É um caminho rápido, que roda em poucos minutos em uma placa só.

Essa rota tem uma dependência que muita gente esquece: antes, é preciso ir até a pasta data/shakespeare e rodar o prepare correspondente, que baixa o tiny shakespeare e gera train.bin e val.bin usando o tokenizer BPE da OpenAI do GPT-2, e não o mapeamento por caractere. Diferente do OpenWebText, esse prepare roda em segundos. O melhor checkpoint, o de menor loss de validação, vai para a pasta de saída da configuração, out-shakespeare por padrão.

Se faltar memória no ajuste fino, reduza o modelo escolhido entre gpt2, gpt2-medium, gpt2-large e gpt2-xl, ou diminua o block_size. O autor registra que os hyperparâmetros daquela configuração não foram muito ajustados, então há espaço claro para experimentos seus.

- Aumente --block_size, o tamanho da rede e a duração do treino quando quiser qualidade e puder esperar.
- O ajuste fino depende do prepare do dataset dele, que tokeniza em BPE e roda em segundos.
- Sem memória no ajuste fino, reduza o modelo escolhido ou o block_size.
- O melhor checkpoint fica na pasta de saída da configuração, out-shakespeare por padrão.

```
python train.py config/finetune_shakespeare.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/config/finetune_shakespeare.py>

## Passo 8 — Repita o ciclo com outro dataset

Esse mesmo caminho serve para qualquer texto, e é o que transforma o tutorial em método. O repositório traz dois datasets de exemplo. O shakespeare, tokenizado em BPE, é o usado no ajuste fino. O OpenWebText é uma reprodução aberta do WebText, o texto privado que originou o GPT-2.

O comando abaixo baixa e tokeniza o OpenWebText e grava train.bin e val.bin com os ids do BPE do GPT-2, armazenados como uint16. Os nomes dos arquivos são os mesmos de sempre, e é por isso que o resto do ciclo não muda: depois de preparar, é treinar e amostrar como antes.

O custo muda de escala. O OpenWebText é grande e o download demora. Para um teste rápido, o dataset shakespeare roda em segundos, e essa é a escolha certa quando o objetivo é entender o loop em vez de treinar algo útil.

Com o texto do seu domínio no lugar, o ciclo se repete inteiro: prepare, treino, checkpoints, amostras. É esse loop que leva IA a um domínio próprio sem depender de modelo pronto — e é também a razão pela qual o tamanho do dataset e o tipo de tokenizer entram na conversa antes de qualquer hyperparâmetro.

- Resultado esperado: train.bin e val.bin com os ids do BPE do GPT-2, gravados como uint16.
- O download do OpenWebText demora; para teste rápido, use o dataset shakespeare.
- O prepare.py do repositório também serve para um texto próprio: depois é só treinar e amostrar.

```
python data/openwebtext/prepare.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/data/openwebtext/prepare.py>

## Exemplo completo: 3 minutos de CPU e o texto que sai

Imagine que você abriu o terminal na pasta do projeto e executou exatamente os cinco primeiros passos. Depois do prepare, o treino com todas as flags de CPU imprime a loss a cada iteração e termina em cerca de 3 minutos com loss de validação de 1,88. A pasta out-shakespeare-char guarda os checkpoints, e o comando de amostragem com --out_dir e --device=cpu devolve o texto abaixo.

O que observar nessa saída é o que ela acerta e o que ela erra. Ela acerta a forma: uma rubrica de personagem em maiúsculas, seguida de versos com quebras e pontuação plausíveis, com palavras frequentes em Shakespeare aparecendo emendadas umas nas outras. Ela erra o conteúdo, porque o modelo de 4 camadas, treinado com contexto de 64 caracteres, não guarda enredo nem sentido por mais de uma linha.

Esse é o retrato honesto de um character-level minúsculo: o modelo aprendeu a gestalt dos caracteres, não o significado. Quando o resultado é comparável em GPU, com rede maior e contexto de 256 caracteres, a loss cai para 1,4697 e a estrutura aparece com muito mais clareza. A diferença entre as duas saídas não é de inteligência, é de escala — e é ela que explica por que os modelos grandes exigem GPUs.

A mesma lógica vale para qualquer texto de domínio. O formato visual aparece cedo; a coerência depende de mais dados, mais contexto e mais tempo de treino.

```
GLEORKEN VINGHARD III:
Whell's the couse, the came light gacks,
And the for mought you in Aut fries the not high shee
bot thou the sought bechive in that to doth groan you,
No relving thee post mose the wear
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Prompt pronto para amostrar de um GPT-2 pré-treinado

O script sample.py não serve só para o modelo que você treinou: ele também amostra checkpoints pré-treinados do GPT-2 publicados pela OpenAI. Nesse caso, em vez de --out_dir, você usa --init_from para dizer qual modelo carregar, --start para dar a largada do texto, --num_samples para a quantidade de continuações e --max_new_tokens para o limite de tokens por amostra.

O exemplo abaixo parte do maior checkpoint disponível, o gpt2-xl, e pede cinco continuações de uma pergunta, com até 100 novos tokens em cada uma. É a forma mais rápida de ver a diferença entre um modelo que você treinou em minutos e um modelo de 1558M de parâmetros, sem treinar nada.

Como o ponto de partida é um tokenizer BPE, aqui o modelo gera tokens, não caracteres. Se quiser levar o seu próprio texto para dentro do modelo, o caminho é apontar o --start para um arquivo, com a sintaxe FILE:, em vez de escrever o prompt na linha de comando.

- --init_from escolhe o modelo pré-treinado; as opções listadas para ajuste fino são gpt2, gpt2-medium, gpt2-large e gpt2-xl.
- --start define o texto inicial da geração; --num_samples e --max_new_tokens controlam quantidade e tamanho das saídas.
- Para prompts longos, use o arquivo: python sample.py --start=FILE:prompt.txt

```
python sample.py \
    --init_from=gpt2-xl \
    --start="What is the answer to life, the universe, and everything?" \
    --num_samples=5 --max_new_tokens=100
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Teste de pronto: como saber que funcionou

O teste tem duas camadas, e os dois precisam passar. A primeira é numérica: a loss de validação no fim do treino de CPU deve parar perto de 1,88. A segunda é qualitativa: a geração precisa parecer texto legível, não ruído. Um número bom com texto sem sentido indica problema na amostragem, e um texto bom com loss alta costuma indicar que você está olhando o checkpoint errado.

As linhas de base ajudam a calibrar a expectativa. O repositório permite medir os checkpoints públicos do GPT-2 no OpenWebText, com os comandos abaixo, e os resultados esperados são conhecidos. Compare-os com a sua loss antes de concluir qualquer coisa sobre o seu treino.

Se o texto sair sem sentido, gere mais tokens por amostra antes de culpar o treino. Uma amostra curta demais quase sempre parece ruído porque não deu tempo de o modelo estabelecer padrão.

- [ ] O treino terminou com as 2000 iterações registradas no log e a loss de validação final por volta de 1,88.
- [ ] A pasta out-shakespeare-char contém checkpoints, e o de menor loss de validação é carregado sem erro pelo sample.py.
- [ ] A saída da amostragem contém pelo menos duas falas de personagem com estrutura reconhecível, com rubricas e frases com ritmo.
- [ ] Se as rubricas aparecem, o modelo aprendeu o padrão do dataset; esse é o indicador real de que o loop funcionou.
- [ ] Referência de comparação: a run de GPU da mesma arquitetura chega a 1,4697 em cerca de 3 minutos em uma A100.
- [ ] Linhas de base no OpenWebText, para comparar com modelos prontos: gpt2 tem 124M de parâmetros, train loss 3,11 e val loss 3,12; gpt2-medium tem 350M, 2,85 e 2,84; gpt2-large tem 774M, 2,66 e 2,67; gpt2-xl tem 1558M, 2,56 e 2,54.

```
python train.py config/eval_gpt2.py
python train.py config/eval_gpt2_medium.py
python train.py config/eval_gpt2_large.py
python train.py config/eval_gpt2_xl.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## O degrau seguinte: reproduzir o GPT-2 de 124M

O mesmo repositório reproduce o GPT-2 de 124M no OpenWebText, e os números são o argumento didático mais forte que existe aqui. São necessárias pelo menos uma máquina com 8 placas A100 de 40 GB, cerca de 4 dias de treino e a loss final em torno de 2,85, usando PyTorch Distributed Data Parallel.

Um modelo GPT-2 avaliado direto no OWT fica em torno de 3,11 de loss de validação. Se você fizer ajuste fino dele no mesmo dataset, o número desce para a casa de 2,85, por causa de um aparente domínio diferente entre os dados. É esse o ponto em que os dois modelos se igualam, e é também o motivo de o próprio 3,11 não ser a referência justa para reprodução.

A razão para isso importa: o GPT-2 original foi treinado no WebText, fechado e nunca publicado. O OpenWebText é uma reprodução aberta, feita com melhor esforço, e essa diferença de domínio é o que derruba a comparação direta. Quem lê só o número final conclui que faltou algo no treino, quando na verdade faltou o mesmo texto.

Existe também o caminho de um GPU só, que é simplesmente rodar o script de treino sem orquestração distribuída. Vale ler os argumentos do train.py: o script foi feito para ser legível, adaptável e transparente, e quase sempre é preciso ajustar alguns deles conforme a necessidade.

- Requisito declarado para a reprodução: pelo menos um nó com 8 A100 de 40 GB.
- Duração esperada: cerca de 4 dias, com PyTorch Distributed Data Parallel.
- Resultado: loss por volta de 2,85, patamar alcançado também pelo ajuste fino do checkpoint GPT-2 124M no OpenWebText.

```
torchrun --standalone --nproc_per_node=8 train.py config/train_gpt2.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Erros comuns e cuidados

O erro mais frequente é de dispositivo e versão. Sem --device=cpu, o PyTorch procura GPU e o treino não começa. Sem --compile=False, o torch.compile do PyTorch 2.0 trava na CPU — e o repositório avisa que esse recurso é novo, experimental e indisponível em várias plataformas, incluindo Windows. Os dois se resolvem na linha de comando, e não editando o arquivo de configuração.

O segundo grupo é de memória. Em CPU, o sinal típico é falha no meio do treino. A resposta é reduzir contexto e tamanho da rede nas mesmas flags; no ajuste fino, é escolher um modelo menor entre gpt2, gpt2-medium, gpt2-large e gpt2-xl ou diminuir o block_size. Mais contexto e mais camadas cobram mais memória e mais tempo, sem exceção.

Há também o erro de sequência. O prepare precisa rodar antes do treino, na pasta do projeto, e o prepare do ajuste fino é o do dataset dele — sem ele, a configuração de fine-tuning não encontra os binários tokenizados em BPE. Se a pasta de saída estiver vazia, o treino não chegou ao fim: leia o log antes de reclamar da qualidade do texto.

Sobre números, vale separar fato de hipótese. Fato é o que o repositório declara: 1,88 na run de CPU de cerca de 3 minutos, 1,4697 na A100, loss em torno de 2,85 na reprodução do GPT-2 em 4 dias com 8 A100 de 40 GB, e a tabela de linhas de base dos checkpoints. Hipótese é qualquer generalização a partir deles — loss de caractere não é comparável a loss de BPE, e um tempo medido em um notebook não se transfere para outro hardware.

Um cuidado de contexto: a página do repositório traz, em nota de novembro de 2025, que o nanoGPT ganhou um primo chamado nanochat, que provavelmente atende melhor a quem começa hoje, e que este repositório está antigo e descontinuado, mas continua publicado. Os comandos deste tutorial seguem documentados no README oficial.

- Confira se está dentro da pasta do projeto: os caminhos do dataset são relativos.
- Sem --device=cpu o treino procura GPU; sem --compile=False a compilação do PyTorch 2.0 trava na CPU.
- Em Apple Silicon com PyTorch recente, --device=mps usa a GPU do chip, acelera de forma significativa e permite redes maiores.
- Pasta de saída vazia significa treino incompleto: cheque o log antes de amostrar.
- Amostra ruim pode ser amostra curta: aumente as flags de número de amostras e de tokens por amostra.
- O OpenWebText é grande e o download demora; o dataset shakespeare roda em segundos.
- Loss de um modelo character-level não é comparável diretamente com loss de um modelo BPE.
- O GPT-2 original foi treinado no WebText, fechado; o OpenWebText é reprodução aberta, o que cria diferença de domínio nas comparações.
- O README registra que a versão atual do código usa PyTorch 2.0 por padrão, e recomenda o nightly para melhor desempenho.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Glossário

- Token: a unidade que o modelo prevê. No tutorial é o caractere; nos modelos GPT-2 é uma subpalavra.
- Tokenização por caractere: conversão de texto em números dando um inteiro a cada letra, como faz o prepare do dataset shakespeare_char.
- BPE: Byte Pair Encoding, tokenizer de subpalavras usado nos datasets shakespeare e OpenWebText, com os ids do GPT-2.
- train.bin e val.bin: os dois arquivos binários gerados pelo prepare, um para ajustar os pesos e outro para medir o aprendizado sem decorar.
- Contexto (block_size): quantos caracteres ou tokens a rede enxerga por vez em cada previsão.
- Batch size: número de exemplos processados por iteração, 12 na run de CPU deste tutorial.
- Iteração: um passo de ajuste de pesos. O comando de CPU usa 2000 iterações.
- Embedding (n_embd): a representação numérica de cada token dentro da rede; aqui são 128 dimensões.
- Camada e cabeça: blocos do Transformer que misturam informação entre posições; o tutorial usa 4 camadas com 4 cabeças, e a config de GPU usa 6 com 6.
- Loss de validação: o número que mede o acerto da previsão do próximo token nos dados de avaliação; menor é melhor dentro do mesmo setup.
- Checkpoint: o estado salvo do modelo no disco, escrito periodicamente no --out_dir; o de menor loss de validação é o usado na amostragem.
- eval_iters: quantos passos são usados para estimar a loss; 20 na CPU, contra 200 no padrão.
- lr_decay_iters: a partir de qual iteração a taxa de aprendizado começa a cair; costuma acompanhar o max_iters.
- Dropout: regularização que desliga parte das conexões durante o treino; vai a 0 na rede pequena da CPU.
- Fine-tuning: treinar a partir de um checkpoint pré-treinado, com init_from, por menos tempo e com taxa menor.
- uint16: o formato binário de 16 bits em que os ids do BPE do OpenWebText são gravados.
- torch.compile: recurso do PyTorch 2.0 que acelera o treino e que precisa ser desligado na CPU.
- DDP: Distributed Data Parallel, o mecanismo do PyTorch usado no treino distribuído entre várias GPUs.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Plano de 7 dias

Este plano não acrescenta nada ao tutorial: ele só reparte em dias os mesmos passos, deixando espaço para observar e anotar entre uma rodada e outra.

Anote em cada dia o comando exato, a loss final e o tempo. Sem esse registro, as comparações dos dias 4 e 5 não significam nada.

- Dia 1: instale as dependências e rode o prepare do dataset shakespeare_char, conferindo se train.bin e val.bin apareceram na pasta do dataset.
- Dia 2: rode o treino de CPU com todas as flags e registre a loss final, por volta de 1,88, e o tempo, cerca de 3 minutos.
- Dia 3: abra a pasta out-shakespeare-char, confirme os checkpoints e gere amostras com o sample.py, rodando o teste qualitativo de rubricas e ritmo.
- Dia 4: rode o mesmo comando de treino sem as flags de CPU, em GPU, e compare contexto, canais, camadas e a loss de 1,4697 com a sua run.
- Dia 5: aumente --block_size, o tamanho da rede e a duração do treino, uma mudança por vez, anotando loss e tempo de cada variante.
- Dia 6: rode o prepare do dataset shakespeare e o ajuste fino de um GPT-2 com a configuração de fine-tuning, conferindo o checkpoint em out-shakespeare.
- Dia 7: prepare o OpenWebText e compare a loss do seu treino com as linhas de base dos checkpoints GPT-2 no mesmo dataset.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Para onde ir depois

O loop que você rodou não depende de Shakespeare. O mesmo prepare, o mesmo train.py e o mesmo sample.py servem para qualquer texto: com o conteúdo do seu domínio no lugar, o ciclo se repete inteiro, e é assim que se chega a um modelo próprio sem depender de modelo pronto.

A partir daqui, os três caminhos naturais são trocar de dataset, trocar de escala ou trocar de ponto de partida. E vale conhecer o estado do repositório antes de investir tempo nele.

- Leve o seu próprio texto para o mesmo prepare.py do dataset e repita o ciclo de treino e amostragem.
- Suba a régua da run de CPU aumentando contexto, tamanho da rede e número de iterações, dentro da memória da sua máquina.
- Teste a rota de ajuste fino, que entrega mais qualidade com menos gasto a partir de um GPT-2 pré-treinado.
- Se o objetivo for reproduzir um modelo de verdade, prepare o OpenWebText e use o treino distribuído com torchrun.
- Em notebook com Apple Silicon, experimente --device=mps para usar a GPU do chip e treinar redes maiores.
- Para o treino em um único GPU, rode o script de treino direto e leia a lista de argumentos do train.py, feita para ser legível e adaptável.
- Saiba que o repositório está marcado como antigo e descontinuado em nota de novembro de 2025, com o nanochat indicado como versão mais recente do mesmo esforço.

Fonte: <https://github.com/karpathy/nanoGPT>

## Além do vídeo

- O treino em vários nós de GPU com torchrun, separando nó mestre e nó trabalhador por endereço IP e porta.
- A recomendação de medir a interconexão antes de treinar em cluster e de prefixar NCCL_IB_DISABLE=1 quando não há Infiniband, com a advertência de que o treino multi-nó funciona mas anda devagar.
- O script bench.py, que reproduz o miolo do loop de treino sem as outras complexidades, para benchmark e profiling.
- A lista de tarefas abertas do repositório, que menciona FSDP no lugar de DDP, perplexidade zero-shot em avaliações padrão, outros embeddings como rotary e alibi, buffer do otimizador separado dos pesos e mais logs sobre a saúde da rede.
- O registro de que o maior checkpoint disponível como ponto de partida para ajuste fino seria o GPT-2 de 1,3 bilhão de parâmetros.
- O texto de amostra da run em GPU, com falas atribuídas a ANGELO e DUKE VINCENTIO.
