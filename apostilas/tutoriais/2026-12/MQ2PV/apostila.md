# Dá para treinar um GPT sem placa de vídeo?

_2026-12-19 · tutorial_

Esta apostila leva você do zero a um GPT treinado na sua própria máquina: no fim, ele escreve versos de Shakespeare no seu terminal, e você sabe explicar cada número que aparece na tela. O caminho é o do nanoGPT, descrito no README oficial como o jeito mais simples e mais rápido de treinar ou ajustar GPTs de tamanho médio, e ele não depende de nuvem, de conta em serviço de treino nem de placa cara. Você vai aprender a preparar o texto em duas unidades diferentes (caractere e token), rodar o treino com GPU e a versão reduzida para CPU, gerar amostras e fazer ajuste fino de um GPT-2 pronto sobre o seu texto. Cada comando está escrito exatamente como na documentação, pronto para copiar e colar, com o resultado esperado depois de cada um. Fica também o roteiro de socorro para os dois tropeços que mais param a corrida: a compilação do PyTorch no Windows e a memória que estoura no ajuste fino.

## O que você terá no fim

No fim você tem um modelo de linguagem treinado por você mesmo, gerando texto no terminal, e entende o que ele fez para chegar ali. O projeto usado é o nanoGPT, que o README oficial descreve como o repositório mais simples e mais rápido para treinar ou ajustar GPTs de tamanho médio. Todo o percurso cabe em sete comandos: trazer o repositório, converter o texto em números, treinar, amostrar, trocar a unidade do texto para tokens e ajustar um GPT-2 pronto.

Nada disso depende de nuvem. O código é Python puro, sem instalador e sem ambiente especial para montar, e a mesma receita roda em duas rotas: com placa de vídeo, em que o treino é rápido, e só com processador, em que a rede é encolhida para caber na máquina. A diferença entre as duas rotas está no tamanho do modelo e na perda final, não no procedimento que você segue.

Depois de ler, você consegue: preparar o corpus de caracteres do Shakespeare, rodar o treino na GPU e na CPU, ler a perda de validação que cai a cada bloco de iterações, recuperar o melhor checkpoint das pastas de saída e comparar as amostras das duas corridas com as do ajuste fino. Consegue também destravar os erros conhecidos, escolher a rota certa para o seu hardware e decidir o que aumentar quando a curva de validação parar de cair.

Uma nota de contexto logo no começo: em novembro de 2025 o nanoGPT foi marcado como antigo no próprio repositório e ganhou um sucessor, o nanochat. O nanoGPT continua no ar, aberto e simples, e segue sendo o lugar mais direto para ver o mecanismo interno de um GPT funcionando na sua máquina.

Fonte: <https://github.com/karpathy/nanoGPT>

## Como um GPT aprende texto

Um GPT faz uma coisa só: dado um pedaço de texto, ele calcula qual é o símbolo seguinte. Treinar é mostrar milhares de trechos, acertar e errar o próximo símbolo milhões de vezes e ajustar os pesos na direção do acerto. O texto inteiro vira uma sequência longa de números, e o modelo recebe janelas dessa sequência. Nada de gramática programada, nada de dicionário: só estatística de continuação.

O número que você acompanha no terminal é a perda, o erro médio da previsão. Perda de treino é o erro nas amostras que o modelo está vendo; perda de validação é o erro num conjunto separado, guardado para testar. É a curva de validação que importa, porque um modelo pode decorar o treino e continuar ruim no texto novo. O checkpoint é o arquivo com os pesos salvos: o nanoGPT grava checkpoints em disco durante a corrida e mantém o melhor segundo a perda de validação, na pasta apontada por `--out_dir`.

A arquitetura que essas configurações usam é um Transformer descrito por quatro números: quantas camadas ele tem, quantas cabeças de atenção em cada camada, qual o tamanho do contexto que ele enxerga de uma vez e quantos canais internos cada posição carrega. Mais camadas e mais contexto significam modelo mais pesado, mais lento e com mais fome de memória. A arquitetura completa cabe em cerca de 300 linhas em `model.py`, e o laço de treino em cerca de 300 linhas em `train.py` — é um repositório reescrito a partir do minGPT, com a parte prática na frente da parte didática.

Ajuste fino é o segundo modo de entrar nesse processo. Em vez de começar com pesos aleatórios, o treino parte de um checkpoint pré-treinado, carregado pelo parâmetro `init_from`, e segue por poucas iterações com taxa de aprendizado baixa. Você não ensina o idioma do zero: entorta um modelo que já conhece o idioma para o formato do seu texto. É por isso que o ajuste fino costuma render muito mais com muito menos tempo de máquina.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Caractere ou token: a unidade do texto

A primeira decisão de qualquer treino é em que unidade o texto é cortado, e o nanoGPT oferece as duas pontas do espectro para você sentir a diferença na prática. No treino de caracteres, cada letra vira um inteiro. O vocabulário é só o conjunto de caracteres do texto: o modelo aprende a grafia, a pontuação e o espaçamento direto do fluxo de letras. O arquivo inteiro da obra de Shakespeare tem 1 megabyte, e é isso que o modelo lê.

No treino com tokens, o texto é cortado pelas unidades do tokenizer BPE do GPT-2, a mesma que o modelo pré-treinado usa. O vocabulário é muito maior que o alfabeto, então cada posição da sequência carrega pedaços de palavra prontos. Consequência prática: para a mesma quantidade de texto, o modelo vê muito mais sentido por linha, e é essa troca que abre espaço para o ajuste fino, porque só faz sentido continuar o treino de um GPT-2 na linguagem que ele já fala.

Nos dois casos o resultado é o mesmo par de arquivos: `train.bin` e `val.bin`, a sequência de treino e a de validação. No caminho de tokens, os ids BPE são guardados como bytes uint16 crus, dois bytes por posição. Como o script de preparação faz a conversão uma vez e grava em disco, o treino fica repetível: você pode reiniciar a corrida quantas vezes quiser sem baixar e converter o texto de novo.

Imagine que o texto é uma fita métrica. No modo caractere, a fita tem marca a cada centímetro: o modelo aprende a emendar letras. No modo token, a fita tem marca a cada palavra ou pedaço de palavra: o modelo já acorda sabendo o que é palavra e gasta a capacidade com frase, ritmo e ideia. A escolha não é cosmética, ela define o tamanho mínimo da rede que faz sentido e o ponto de partida que você pode usar.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Antes de começar

Você precisa de um terminal e de um Python que consiga instalar bibliotecas. Não há instalador do nanoGPT nem ambiente especial para montar: o projeto é código Python puro, e as dependências entram com um único comando. Ele instala o torch (PyTorch, a biblioteca de treino), numpy, transformers (para carregar os checkpoints do GPT-2), datasets (para baixar e pré-processar o OpenWebText, se você chegar até lá), tiktoken (o código BPE rápido da OpenAI), wandb (registro opcional de métricas) e tqdm (as barras de progresso).

O README recomenda, para quem vai treinar em máquina modesta, usar a versão mais recente do PyTorch, a nightly, disponível na página oficial de instalação, porque ela tende a deixar o código mais rápido. Isso é recomendação, não requisito: os treinos abaixo rodam também sem ela.

Faça tudo de dentro da pasta onde você guarda seus projetos. Depois do clone, entre na pasta criada: todos os comandos das próximas seções partem da raiz do repositório, inclusive os que citam caminhos como `data/shakespeare_char/` e `config/`. Rodar de fora da pasta é a causa mais comum de erro de arquivo não encontrado.

```
git clone https://github.com/karpathy/nanoGPT
cd nanoGPT
pip install torch numpy transformers datasets tiktoken wandb tqdm
```

Fonte: <https://github.com/karpathy/nanoGPT>

## Passo a passo até o texto no terminal

A sequência abaixo pressupõe o ambiente pronto, com o repositório clonado e as bibliotecas instaladas. Cada item diz o que fazer, onde e o que você deve ver na tela para saber que deu certo. Os comandos completos estão nas seções seguintes, um por etapa.

1. Clonar o repositório nanoGPT, entrar na pasta criada e instalar as dependências: o resultado é uma pasta `nanoGPT` contendo `train.py`, `sample.py`, `model.py` e as pastas `config` e `data`, com as bibliotecas Python disponíveis no seu ambiente.
2. Rodar o script de preparação dos caracteres dentro de `data/shakespeare_char`: o script baixa a obra de Shakespeare num arquivo de 1 megabyte e converte cada letra num inteiro; o resultado esperado são os arquivos `train.bin` e `val.bin` criados na pasta de dados.
3. Treinar com a configuração pronta de caracteres, de dentro da raiz do repositório: o terminal mostra perda de treino e perda de validação caindo a cada bloco de iterações, e o resultado final é a pasta `out-shakespeare-char`, onde os checkpoints do modelo são gravados.
4. Se não houver placa de vídeo, repetir o mesmo treino somando a flag de dispositivo CPU, desligando a compilação e encolhendo a rede: o resultado é a mesma corrida rodando no processador, com avaliação mais barata e perda final pior.
5. Amostrar o modelo apontando o script de amostragem para a pasta de saída: o resultado são blocos de texto em verso, com nomes de personagens e fala encenada, com grafia torta.
6. Preparar o texto em tokens: entrar na pasta `data/shakespeare` e rodar o `prepare.py` que está nela. A descida leva segundos e o resultado é o mesmo par de arquivos, `train.bin` e `val.bin`, agora com ids de token BPE do GPT-2, prontos para o ajuste fino.
7. Rodar o ajuste fino com a configuração pronta: o treino carrega os pesos pré-treinados de um GPT-2 e segue por poucas iterações com taxa de aprendizado baixa; o resultado é a perda de validação caindo e o melhor checkpoint gravado em `out-shakespeare`.
8. Conferir o resultado amostrando da pasta do ajuste fino e, para continuar um texto seu, gravar o trecho num arquivo e apontar o argumento de início para ele: o resultado é texto saindo do modelo ajustado, com frases bem mais limpas que as do treino de letras.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Transformar o texto em sequência de números

Este é o passo que quase todo mundo pula sem pensar, e é o que explica o resto. O comando abaixo baixa a obra de Shakespeare como um arquivo único de 1 megabyte e transforma o texto bruto numa grande sequência de inteiros, um por caractere, gravando o resultado em dois arquivos binários: `train.bin`, com o texto que o modelo vai aprender, e `val.bin`, com o texto usado para medir se ele realmente aprendeu.

Rode de dentro da raiz do repositório, com o caminho relativo que está no comando. A descida é rápida e o caminho do arquivo já vem escrito no script, então não há o que configurar aqui.

Confira o resultado listando a pasta `data/shakespeare_char`: os dois arquivos `.bin` existem e têm tamanho considerável em relação ao texto original, porque cada caractere virou um número de dois bytes. Se você rodar o script de novo, ele apenas refaz os arquivos; o objetivo de gravá-los em disco é justamente não baixar e reconverter o texto a cada treino.

```
python data/shakespeare_char/prepare.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Treinar com placa de vídeo

Com uma GPU disponível, a rota curta é chamar o script de treino com a configuração pronta do Shakespeare em caracteres. Esse arquivo de configuração já traz todas as decisões de arquitetura, e o comando não precisa de nenhuma flag extra.

O que existe dentro da configuração: um Transformer de 6 camadas, com 6 cabeças de atenção em cada camada, contexto de até 256 caracteres e 384 canais de característica. É um modelo desenhado para caber numa GPU só. Numa A100, a corrida fecha em cerca de 3 minutos e a melhor perda de validação chega a 1,4697.

Enquanto roda, o terminal imprime perda de treino e perda de validação em blocos de iterações, e os checkpoints vão sendo escritos na pasta `out-shakespeare-char`. O sinal de que tudo está saudável é a curva de validação caindo junto com a de treino. Perda de treino caindo com a de validação parada ou subindo é memorização, não aprendizado, e o checkpoint salvo como melhor já reflete essa escolha.

Para reproduzir esse resultado exatamente, não mexa nos hiperparâmetros: os números de contexto, camadas e canais são os da configuração e o tempo de 3 minutos vale para a A100, não para qualquer placa. Em hardware menor, a corrida existe, só demora mais.

```
python train.py config/train_shakespeare_char.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Treinar na CPU, sem placa dedicada

Sem placa de vídeo não há drama, o que muda é a expectativa sobre o hardware. O comando abaixo faz três coisas de uma vez: declara que quem trabalha é o processador, desliga o compilador do PyTorch e encolhe a rede para um tamanho que o processador consegue mover em tempo útil.

Cada parte do comando tem um propósito. `--device=cpu` troca o dispositivo e `--compile=False` desliga a compilação do PyTorch 2.0, que ainda não chegou a toda plataforma. `--eval_iters=20` corta de 200 para 20 o número de avaliações por etapa, o que dá uma estimativa mais rápida e mais barulhenta da perda. `--block_size=64` reduz o contexto para 64 caracteres em vez de 256, `--batch_size=12` usa 12 exemplos por iteração em vez de 64, e `--n_layer=4 --n_head=4 --n_embd=128` define um Transformer menor, com 4 camadas, 4 cabeças e 128 dimensões de incorporação. `--max_iters=2000` reduz o total de iterações, com o decaimento da taxa acompanando em `--lr_decay_iters=2000`, e `--dropout=0.0` alivia a regularização porque a rede já é minúscula.

O resultado documentado: a corrida ainda leva cerca de 3 minutos e fecha com perda de 1,88, contra 1,4697 da rota com GPU. Menor perda significa previsão melhor, então as amostras dessa rota saem piores, e o README é explícito sobre isso. Não conclua daí que o treino falhou: o objetivo da rota de CPU é você ver o mecanismo girando na sua máquina.

Em Mac com chip da Apple, some `--device=mps` (Metal Performance Shaders) ao comando. Com uma versão recente do PyTorch, o processador passa a usar a GPU integrada do chip, o que acelera o treino de 2 a 3 vezes e permite usar redes maiores.

- Contexto: 64 caracteres na rota de CPU contra 256 na configuração de GPU.
- Lote por iteração: 12 exemplos na CPU contra 64 na GPU.
- Rede: 4 camadas, 4 cabeças e 128 dimensões de incorporação na CPU, contra 6 camadas, 6 cabeças e 384 canais na configuração de GPU.
- Avaliações por etapa: 20 na CPU, contra 200 no padrão, com estimativa mais rápida e mais barulhenta.
- Iterações totais: 2000, com decaimento de taxa alinhado ao total.
- Perda final: 1,88 na CPU contra 1,4697 na GPU, ambas do mesmo treino de caracteres.

```
python train.py config/train_shakespeare_char.py --device=cpu --compile=False --eval_iters=20 --log_interval=1 --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Fazer o modelo escrever

O script de amostragem lê o melhor checkpoint guardado na pasta de saída e devolve alguns trechos de texto gerado. O comando abaixo aponta para `out-shakespeare-char`, a pasta em que a configuração de caracteres grava os checkpoints, e é exatamente essa pasta que a corrida de treino acabou de preencher.

Se o treino foi feito no processador, repita o comando somindo a marca de dispositivo CPU, como no exemplo da documentação. Sem essa flag, o script tenta usar a GPU e a amostragem não sai.

O que você deve ver: blocos em verso, com nome de personagem em caixa alta e fala encenada logo abaixo, no formato de peça teatral. A grafia sai torta, porque a rede aprendeu letra por letra, sem dicionário algum. Não espere gramática correta: o que aparece é o gesto do idioma, o ritmo, a pontuação e a repetição de estruturas. E se o texto não parecer nada com o seu treino, a causa quase sempre é a pasta errada em `--out_dir`.

Um detalhe de leitura: o texto gerado não é recuperação de memória. O modelo nunca guardou um verso para depois repetir; ele montou aquele sequência de símbolos a partir das regularidades que absorveu. É essa a sensação que o treino de caracteres dá melhor do que qualquer explicação.

```
python sample.py --out_dir=out-shakespeare-char
python sample.py --out_dir=out-shakespeare-char --device=cpu
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Ajuste fino do GPT-2 no Shakespeare

Aqui a decisão muda de escala. Primeiro, a unidade do texto: entre na pasta `data/shakespeare` e rode o `prepare.py` que está nela. Esse script baixa o tiny shakespeare e monta os mesmos `train.bin` e `val.bin` do passo dos caracteres, mas com os ids de token do tokenizer BPE do GPT-2. Ao contrário do caminho do OpenWebText, essa preparação leva segundos, e como o par de arquivos resultante tem o mesmo formato, o resto do fluxo não muda nada.

Depois vem o treino de ajuste fino, o passo que mais mexe no resultado com o menor esforço. A configuração carrega os pesos pré-treinados de um checkpoint do GPT-2 pelo parâmetro `init_from` e segue treinando por poucas iterações com taxa de aprendizado baixa. Em uma placa só, bastam alguns minutos. Você não está ensinando idioma a uma máquina vazia: está entortando um modelo que já conhece o idioma para o seu texto.

Se a memória estourar no meio da corrida, o caminho não é desistir. Reduza o modelo inicial: os quatro disponíveis são `{'gpt2', 'gpt2-medium', 'gpt2-large', 'gpt2-xl'}`. Ajuste fino é justamente o uso desses checkpoints prontos como ponto de partida, e o README cita o GPT-2 de 1,3 bilhão de parâmetros como o maior ponto de partida mencionado para ajustar modelos. Se ainda assim faltar memória, corte o comprimento de contexto em `block_size`.

O melhor checkpoint, o de menor perda de validação, vai para `out-shakespeare`, pasta definida no arquivo de configuração. A conferência usa exatamente essa pasta, então anote o nome: errar o `--out_dir` na amostragem é o jeito mais comum de olhar o modelo errado e achar que o treino não funcionou.

```
python train.py config/finetune_shakespeare.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Exemplo completo: as duas saídas lado a lado

Exemplo: no treino de caracteres com GPU, a documentação mostra uma amostra que começa com o nome de personagem em caixa alta e um verso de quatro linhas em que a grafia está errada em vários pontos, com palavras como "strawn" no lugar de uma forma conhecida. O formato de cena está perfeito, a ortografia não. É o retrato exato do que um modelo de caracteres aprende em 3 minutos: estrutura de peça teatral, sem dicionário.

Exemplo: na corrida de CPU, a amostra citada começa com um nome de personagem inventado, "GLEORKEN VINGHARD III", seguido de versos em que as palavras se desfazem. Com perda final de 1,88 em vez de 1,4697, o gesto do idioma aparece, mas a palavra escrita quase não existe. Ainda assim, o README trata isso como resultado válido para cerca de 3 minutos de processador.

Exemplo: no ajuste fino, a saída mostrada na documentação tem personagens com nome correto e frases gramaticais que se encadeiam, como um "THEODORE" anunciando que vai vender algo ao maior lance e um "JULIET" respondendo no mesmo registro. Aqui a rede não precisou aprender a escrever: ela já sabia, e o texto de Shakespeare só puxou o estilo para perto.

O exercício que fecha o ciclo é colocar lado a lado os textos das duas corridas e ler, não medir. O ajuste fino costuma render frases bem mais limpas que o treino de letras, e essa é a comparação que a documentação faz. A perda é uma métrica interna da sua corrida; o que decide se o modelo aprendeu é o texto.

E o passo natural depois é trazer o seu material. Imagine que você salva um trecho seu em `prompt.txt` e aponta a amostragem para a pasta do ajuste fino: as linhas que saem continuam o seu texto no tom de Shakespeare, e é aí que o exercício deixa de ser demo e vira ferramenta.

```
python sample.py --out_dir=out-shakespeare
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Prompt pronto: continuar um texto seu

O mesmo script de amostragem serve para duas coisas: amostrar do modelo que você treinou, com `--out_dir`, ou amostrar direto de um GPT-2 publicado pela OpenAI, com `--init_from`. No segundo caso, o texto entre aspas em `--start` é o ponto de partida que o modelo continua, e `--num_samples` e `--max_new_tokens` controlam quantos trechos saem e o tamanho de cada um. O exemplo da documentação puxa o maior modelo disponível, o `gpt2-xl`.

Para continuar um texto seu, sem colar nada na linha de comando, grave o trecho num arquivo e aponte o argumento para ele, no formato `FILE:` seguido do nome do arquivo. É o caminho confortável quando o prompt tem quebras de linha ou várias frases.

Ajuste fino e amostragem com prompt são a mesma máquina em dois momentos: o ajuste fino muda os pesos antes, o prompt muda só o começo da sequência depois. Se o modelo ajustado ainda não entrega o tom que você quer, o prompt é o teste mais barato que existe antes de mexer em hiperparâmetro.

```
python sample.py \
    --init_from=gpt2-xl \
    --start="What is the answer to life, the universe, and everything?" \
    --num_samples=5 --max_new_tokens=100
python sample.py --start=FILE:prompt.txt
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Os números que o projeto deixa conferir

Os números abaixo são os que a documentação oficial entrega para você comparar a sua corrida com um resultado de referência. Eles não são promessas para a sua máquina: cada um vale no hardware e no conjunto de dados em que foi medido, e boa parte do aprendizado está justamente em entender o recorte de cada valor.

As linhas de base são a avaliação dos checkpoints públicos do GPT-2 no OpenWebText, um conjunto aberto que tenta reproduzir o WebText privado em que o GPT-2 foi treinado original. Os comandos abaixo rodam cada uma dessas avaliações a partir das configurações do repositório.

- 124M, 350M, 774M e 1558M: os tamanhos, em parâmetros, de gpt2, gpt2-medium, gpt2-large e gpt2-xl, os quatro checkpoints públicos usados como ponto de partida e como linha de base.
- Linhas de base no OpenWebText, em perda de treino e de validação: gpt2 com 3,11 e 3,12; gpt2-medium com 2,85 e 2,84; gpt2-large com 2,66 e 2,67; gpt2-xl com 2,56 e 2,54.
- 3,11 contra cerca de 2,85: o GPT-2 de 124M avaliado direto no OpenWebText fica em 3,11; ajustado no mesmo conjunto ele cai para perto de 2,85. A diferença não é o modelo melhorando sozinho, é o descompasso de domínio entre o WebText fechado em que ele foi treinado e a reprodução aberta.
- Cerca de 4 dias em um nó de 8 GPUs A100 de 40 GB: o tempo declarado para o `train.py` reproduzir o GPT-2 de 124M no OpenWebText, usando PyTorch Distributed Data Parallel, até perda de cerca de 2,85. É o número que separa o treino de brincadeira do treino sério.
- Cerca de 3 minutos e perda 1,4697: o treino de caracteres com GPU numa A100, com rede de 6 camadas, 6 cabeças, contexto de 256 caracteres e 384 canais.
- Cerca de 3 minutos e perda 1,88: a mesma corrida de caracteres na CPU, com contexto de 64 caracteres, lote de 12 e rede de 4 camadas e 4 cabeças. Tempo parecido e perda pior, porque a rede e o contexto encolheram.
- 2 a 3 vezes: o ganho de velocidade em Mac com chip da Apple ao somar `--device=mps`, que usa a GPU integrada ao chip e ainda permite redes maiores.
- 250 ms/iter para 135 ms/iter: o efeito de uma linha de compilação no tempo de iteração, anotado no README na data de 29 de dezembro de 2022, quando o `torch.compile` estava na versão nightly do PyTorch. É o preço real de desligar a compilação para o treino rodar.
- Cerca de 300 linhas em `train.py` e cerca de 300 em `model.py`: o tamanho total do laço de treino e da definição do modelo, com carregamento opcional dos pesos do GPT-2.
- Cerca de 3 minutos na GPU e alguns minutos em uma placa só: o custo de tempo das duas corridas de caracteres e do ajuste fino, respectivamente.

```
$ python train.py config/eval_gpt2.py
$ python train.py config/eval_gpt2_medium.py
$ python train.py config/eval_gpt2_large.py
$ python train.py config/eval_gpt2_xl.py
```

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Teste de pronto

Antes de assumir que o modelo é seu e funciona, confirme cada item abaixo na ordem. Todos são verificáveis na tela ou no disco, sem precisar de ferramenta extra.

- [ ] A pasta `nanoGPT` existe na sua máquina e contém `train.py`, `sample.py`, `model.py` e as pastas `config` e `data`.
- [ ] A pasta de dados do Shakespeare em caracteres contém `train.bin` e `val.bin` depois da preparação, e os dois são reutilizados sem nova descida quando você roda o treino de novo.
- [ ] Durante o treino, o terminal mostra perda de treino e perda de validação caindo a cada bloco de iterações, sem valores infinitos e sem travar em um número só.
- [ ] Ao fim do treino de caracteres, existe a pasta `out-shakespeare-char` com checkpoints gravados, e o melhor deles corresponde à menor perda de validação da corrida.
- [ ] A amostragem devolve texto em verso, com nome de personagem em caixa alta e fala logo abaixo. No GPU, a referência de perda é 1,4697; no CPU, 1,88, e as amostras do CPU são visivelmente piores.
- [ ] Quem treinou no processador consegue amostrar somando a flag de dispositivo CPU no comando de amostragem; sem ela, a amostragem não sai como esperado.
- [ ] Depois do ajuste fino, existe a pasta `out-shakespeare` com o melhor checkpoint, e a amostragem apontando para ela devolve frases notavelmente mais limpas que as do treino de caracteres.
- [ ] Um trecho seu salvo em `prompt.txt` é continuado pelo modelo ajustado no tom de Shakespeare quando a amostragem usa o argumento de início por arquivo.
- [ ] No Windows, a corrida começa sem erro de compilação depois de somar `--compile=False` ao comando de treino, ainda que mais devagar.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Erros comuns e cuidados

O tropeço que derruba o treino em Windows tem nome: o repositório usa a compilação do PyTorch 2.0 por padrão, um recurso novo e experimental que ainda não chegou a toda plataforma. O erro aparece logo no começo da corrida. A solução documentada é somar `--compile=False` ao comando, o que faz o treino voltar a rodar, mais devagar, mas inteiro.

A segunda fonte de susto é a memória estourar no ajuste fino. Existe saída antes de desistir: escolher um modelo inicial menor entre os quatro checkpoints disponíveis ou cortar o comprimento de contexto. Não confunda as duas rotas de correção com o problema de compilação: são causas diferentes e flags diferentes.

A terceira é o arquivo de saída errado. Cada corrida grava na sua pasta: `out-shakespeare-char` para o treino de caracteres e `out-shakespeare` para o ajuste fino. Amostrar da pasta errada gera texto coerente que não tem nada a ver com o seu treino, e a leitura equivocada mais comum é culpar o modelo.

- Fato conferido na documentação: os tempos de cerca de 3 minutos valem para uma A100 (GPU) e para o conjunto reduzido de flags de CPU. O seu hardware muda o tempo, não o procedimento.
- Hipótese, não garantia: a perda de 1,4697 e a de 1,88 são as corridas de referência do README, não o resultado esperado na sua máquina em qualquer versão de biblioteca.
- Cuidado com a leitura da perda: `--eval_iters=20` dá estimativa mais rápida e mais barulhenta, então a curva sobe e desce entre blocos. Compare o melhor checkpoint, não a última linha impressa.
- Cuidado com o comparativo entre corridas: o critério documentado para o melhor checkpoint é a menor perda de validação; colocar os textos gerados lado a lado é um complemento, e não a perda isolada de um treino de caracteres contra um treino de tokens.
- Requisito de hardware em Mac: `--device=mps` exige uma versão recente do PyTorch para funcionar. Sem ela, o ganho de 2 a 3 vezes não aparece.
- Limite do projeto: ele é uma reescrita do minGPT que coloca a parte prática na frente da didática, então o código é direto, mas não foi feito para ensinar passo a passo quem nunca viu um laço de treino.
- Idade do repositório: em novembro de 2025 o nanoGPT foi marcado como antigo e ganhou um sucessor, o nanochat. O nanoGPT continua publicado como referência de simplicidade, e é nesse papel que ele é usado aqui.
- Estado de desenvolvimento: a documentação lista itens em aberto no projeto, inclusive ressalva de que os hiperparâmetros do script de ajuste fino não foram muito trabalhados, o que significa que o resultado do ajuste fino pode melhorar com a sua regulagem.
- Licença: o repositório é distribuído sob licença MIT, que autoriza uso, modificação e redistribuição.
- Custo real: os valores de hardware documentados para o treino sério são um nó de 8 GPUs A100 de 40 GB por cerca de 4 dias para reproduzir o GPT-2 de 124M, o que é outro mundo em relação aos 3 minutos do treino de caracteres.
- O que o treino rápido de caracteres do exemplo não entrega: ortografia correta e gramática. A rede vê letras soltas, e isso aparece na saída.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Glossário

- GPT: modelo de linguagem que prevê o próximo pedaço de texto a partir do que veio antes.
- Modelo de linguagem: programa que calcula probabilidade de continuação de texto; é a base de todo gerador de texto.
- Token: unidade de texto usada pelo modelo no caminho do GPT-2, maior que uma letra e menor que uma palavra.
- BPE: algoritmo de divisão de texto em tokens; o nanoGPT usa o tokenizer BPE do GPT-2 pelo pacote tiktoken.
- Tokenizer: o componente que converte texto em ids numéricos e devolve ids em texto.
- Nível de caractere: modo de treino em que cada letra vira um número, sem vocabulário.
- Contexto: quantidade de texto que o modelo enxerga de uma vez ao prever o próximo símbolo; no nanoGPT é controlado por `block_size`.
- Camada: bloco de transformação do Transformer; mais camadas, modelo mais pesado.
- Cabeça de atenção: uma das rotas paralelas de comparação entre posições do texto dentro de uma camada.
- Lote (batch): quantidade de exemplos processados por iteração.
- Perda (loss): medida de erro da previsão; quanto menor, melhor o ajuste ao texto.
- Validação: parte do corpus separada para medir erro sem treinar em cima dela; é a curva que manda no resultado.
- Checkpoint: os pesos salvos em disco durante e depois do treino, prontos para amostrar.
- Ajuste fino (finetuning): continuar o treino de um modelo pré-treinado com taxa de aprendizado baixa e poucas iterações, adaptando-o a um texto específico.
- Pré-treinado: modelo que já passou por treino anterior e serve de ponto de partida, carregado pelo parâmetro `init_from`.
- Taxa de aprendizado: o tamanho do passo de ajuste dos pesos a cada iteração.
- Dropout: regularização que desliga parte das unidades durante o treino; em redes muito pequenas ela é reduzida.
- GPU e CPU: processador gráfico e processador central; a GPU acelera o treino porque faz muitas contas em paralelo.
- MPS: Metal Performance Shaders, o caminho que faz Mac com chip da Apple usar a GPU integrada no treino.
- torch.compile: recurso de compilação do PyTorch 2.0 que acelera a iteração e ainda não está disponível em todas as plataformas.
- DDP: PyTorch Distributed Data Parallel, o modo de distribuir o treino por várias GPUs.
- OpenWebText: conjunto aberto que tenta reproduzir o WebText privado usado no treino original do GPT-2.
- Checkpoint público do GPT-2: os modelos gpt2, gpt2-medium, gpt2-large e gpt2-xl publicados pela OpenAI e carregáveis pelo projeto.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Plano de 7 dias

Essa sequência não acrescenta nada ao que já foi explicado: ela só reparte em dias os passos já dados, com tempo para você ler os números em vez de só rodar comandos.

- Dia 1: clonar o repositório, entrar na pasta, instalar as dependências e rodar a preparação dos caracteres. Ao fim, a pasta de dados tem `train.bin` e `val.bin`.
- Dia 2: rodar o treino de caracteres na sua rota, com GPU ou com o comando reduzido de CPU, e acompanhar a perda de validação caindo. Ao fim, existe a pasta `out-shakespeare-char` com checkpoints.
- Dia 3: amostrar do modelo treinado, com a flag de CPU se for o seu caso, e anotar o que aparece: formato de cena correto, grafia torta. É a lição do nível de caractere.
- Dia 4: rodar a outra rota do mesmo treino de caracteres e colocar as amostras das duas corridas lado a lado, comparando os textos e lendo as perdas 1,4697 e 1,88 com o recorte de cada uma.
- Dia 5: preparar o texto em tokens entrando na pasta `data/shakespeare` e rodando o `prepare.py` dela, e conferir que saem os mesmos dois arquivos binários, agora com ids BPE do GPT-2.
- Dia 6: rodar o ajuste fino com a configuração pronta e, se a memória estourar, repetir com um dos modelos iniciais menores ou com contexto mais curto. O melhor checkpoint vai para `out-shakespeare`.
- Dia 7: amostrar do ajuste fino e depois continuar um trecho seu salvo em `prompt.txt`, usando o argumento de início por arquivo, para ver o modelo ajustado trabalhando no seu texto.

Fonte: <https://github.com/karpathy/nanoGPT/blob/master/README.md?plain=1>

## Para onde ir depois

Você tem o mecanismo entendido e rodando. O passo seguinte é escolher um texto seu, pequeno, e repetir o mesmo procedimento com ele, mantendo a rede minúscula e aumentando o contexto só quando a curva de validação parar de cair.

- Substituir o corpus: a preparação de dados do projeto é um script por conjunto, então o caminho natural é apontar o seu texto para o mesmo formato de `train.bin` e `val.bin`, escolhendo entre a unidade de caractere e a de token.
- Ler o código antes de hackear: `train.py` e `model.py` têm cerca de 300 linhas cada e foram escritos para serem lidos e modificados; é ali que estão as alavancas de tamanho de rede, contexto e otimização.
- Explorar os arquivos auxiliares: `bench.py` mede o núcleo do laço de treino sem o resto da complexidade, e o `train.py` sozinho treina um modelo em GPU única com todos os argumentos expostos.
- Subir de escala quando fizer sentido: a documentação traz a preparação do OpenWebText e o treino distribuído em 8 GPUs de um nó para reproduzir o GPT-2 de 124M, com as ressalvas de rede e de custo do caminho multinode.
- Conhecer o sucessor: o repositório aponta o nanochat como o projeto que veio depois do nanoGPT, e o README oficial do nanoGPT continua sendo a referência para os passos desta apostila.
- Acompanhar a biblioteca de base: o projeto usa PyTorch, e a página oficial de instalação é onde está a versão mais recente recomendada para máquina modesta.

```
python data/openwebtext/prepare.py
torchrun --standalone --nproc_per_node=8 train.py config/train_gpt2.py
```

Fonte: <https://github.com/karpathy/nanoGPT>

## Além do vídeo

- O repositório é uma reescrita do minGPT, com a parte prática colocada antes da parte didática.
- Os arquivos `train.py` e `model.py` têm cerca de 300 linhas cada, e o `model.py` pode carregar os pesos do GPT-2 publicados pela OpenAI.
- A preparação do OpenWebText grava os ids de token BPE numa sequência guardada como bytes uint16 crus.
- Para reproduzir o GPT-2 de 124M o caminho é um nó de 8 GPUs A100 de 40 GB, com treino distribuído por cerca de 4 dias até perda de cerca de 2,85.
- Existe variante de execução em dois nós de cluster, que depende do endereço do nó mestre e, sem Infiniband, da variável que desliga o uso dele; nesse cenário o desempenho cai muito.
- A documentação recomenda medir a interconexão do cluster antes de tentar o treino em vários nós.
- O `bench.py` serve para perfilamento simples: repete o miolo do laço de treino do `train.py` sem o resto das complexidades.
- A lista de tarefas abertas do projeto inclui trocar o esquema distribuído, avaliar perplexidade zero-shot em benchmarks padrão, rever os hiperparâmetros do script de ajuste fino e adicionar incorporações como rotary e alibi.
- Por padrão os checkpoints são gravados periodicamente na pasta apontada por `--out_dir`, inclusive no treino distribuído.
- O repositório tem 210 commits no branch principal, 65,3 mil estrelas, 555 acompanhamentos e 11,2 mil derivações.
- O README cita um canal dedicado ao nanoGPT no Discord para dúvidas e discussões.
- A nota de desempenho do `torch.compile` foi escrita em 29 de dezembro de 2022, quando o recurso dependia da versão nightly do PyTorch.
