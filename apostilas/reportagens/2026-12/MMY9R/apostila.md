# Realita: avatar que responde em menos de um segundo

_2026-12-29 · reportagem_

O SenseNova-Realita V1.0 é o modelo de humano digital que a SenseNova abriu ao público: ele gera vídeo e voz do mesmo personagem num fluxo contínuo, bloco por bloco. Esta apostila explica como isso acontece, o que medem exatamente os números publicados e onde eles param. Depois, vai saber montar o ambiente, baixar o checkpoint do jeito certo e rodar a inferência. Por fim, fica o roteiro de teste que você usa para cobrar de qualquer ferramenta parecida o que decide a adoção: vídeo e voz juntos, sem quebra de fluxo.

## O contexto: o que a SenseNova lançou e por que a métrica é outra

Avatar interativo quase sempre foi julgado por quadro: o quanto o rosto é convincente, se os lábios batem com a fala, se a pele segura a câmera. O SenseNova-Realita V1.0, modelo de geração de humano digital lançado pela SenseNova, muda o ponto de partida da conversa porque foi desenhado para outra coisa: gerar vídeo e áudio juntos, como um fluxo contínuo, num ritmo que permite dirigir o personagem enquanto ele já está em cena. A descrição oficial do repositório diz que o objetivo é alimentar avatares interativos e performances longas de personagem.

O modelo foi construído sobre o MiniMax-H3, listado como modelo base na árvore do Hugging Face, e gera vídeo e voz do mesmo personagem num fluxo contínuo, bloco após bloco. É esse formato de streaming que aparece na demonstração da SenseNova.

Importante para quem avalia ferramenta: o projeto tem página oficial e repositório público, e é essa abertura que permite conferir de perto a promessa de avatar em tempo real.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## Um bloco de cada vez: prompt global e prompts de movimento

Pense na geração como uma esteira que entrega pedaços curtos, e não como um forno que só abre no fim. O SenseNova-Realita produz áudio e vídeo um bloco de cada vez (a documentação chama isso de chunk). Cada bloco é condicionado por duas coisas que ficam vivas durante toda a esteira: o prompt global, que fixa quem é o personagem e em que cena ele está, e os prompts de movimento, que descrevem o que o corpo faz naquele trecho. O prompt global é persistente, ele ancora assunto e cenário do começo ao fim do stream, e é por isso que dá para设定 o personagem uma vez no início e seguir gerando.

Uma imagem de referência entra junto, e é ela que dá a identidade visual do personagem. Os prompts de movimento podem ser trocados a cada 17 quadros, o que corresponde a cerca de 0,71 segundo a 24 quadros por segundo. Isso define a granularidade do controle: você não manda em cada pixel de cada quadro, você manda por bloco. Quem escreve coreografia de avatar precisa pensar em frases de ação com essa duração, porque o modelo só reavalia o movimento na virada de bloco.

A consequência prática é que o personagem deixa de ser um clipe assistido e passa a ser uma cena dirigida. Na demonstração de troca de prompts, 31 instruções consecutivas de movimento couberam em 22,2 segundos de geração, com uma barra na tela mostrando qual prompt estava ativo, o que permite conferir, clipe por clipe, se o movimento mudou na hora da troca. É aí que a proposta se separa da geração de vídeo tradicional, que só mostra resultado depois de fechar o arquivo.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Por que cabe em tempo real: quatro passos de denoising por bloco

![Cada bloco passa por quatro passos de denoising e sai como áudio e vídeo.](figuras/03-por-que-cabe-em-tempo-real-quatro-passos.png)

_Cada bloco passa por quatro passos de denoising e sai como áudio e vídeo._

Denoising é o passo em que o modelo limpa ruído até sobrar imagem. Num gerador de vídeo comum, cada quadro passa por várias dessas rodadas, e o custo se acumula: é por isso que um clipe curto pode levar minutos para sair. No SenseNova-Realita, cada bloco passa por quatro passos de denoising, a documentação do repositório chama isso de destilação de quatro passos, e são exatamente esses quatro passos que viabilizam a inferência em streaming.

A lógica é de orçamento. Reduzindo o trabalho por pedaço, o tempo de synthesis de um bloco cai para perto do tempo em que esse bloco é exibido, e o vídeo passa a sair enquanto ainda está sendo gerado. O ganho não vem de uma GPU mais rápida nem de uma resolução menor: vem de calcular menos por unidade de saída.

Vale registrar o que essa escolha não diz. Quatro passos por bloco é o que libera o streaming, não o que torna a execução barata: o próprio projeto publica as medidas com várias GPUs por trás. Menos cálculo por bloco convive com um requisito pesado de infraestrutura, e as duas coisas precisam ser lidas juntas quando alguém prometer 'tempo real' no seu hardware.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## Ref2VA, RefA2V e RefA2VA: o que controla a voz em cada modo

Os três modos de entrada começam igual: Uma imagem de referência, um prompt global que define personagem e cena, e prompts de movimento para os trechos individuais. O que muda é o que manda na fala, e essa é a distinção que decide qual modo usar num projeto real.

No modo com áudio de condução, a gravação que você fornece define as palavras e o tempo; o modelo anima o personagem para acompanhar. Nos modos guiados por texto, é o texto que escreve as falas novas, e a diferença entre eles está na origem do timbre: sem áudio de entrada, o próprio prompt descreve a voz; com áudio de referência, a gravação fornece as características vocais e o texto fornece o conteúdo. O LightX2V usa os nomes refa2v (áudio de entrada) e refa2av (texto e voz de referência), escrita diferente para os mesmos modos descritos como RefA2V e RefA2VA na página do modelo.

Uma observação útil ao comparar exemplos: A documentação sugere reproduzir as demonstrações com som, justamente para avaliar fala gerada, consistência de voz e sincronia labial. Ouvir é parte do teste, não detalhe de apresentação.

- Ref2VA — sem entrada de áudio: O modelo gera fala e vídeo a partir do texto, e é o prompt que descreve a voz. Use quando você quer inventar a voz junto com a cena.
- RefA2V, áudio de condução no campo audio_path: a gravação fornecida define palavras e ritmo, e o modelo anima o personagem para casar com ela. Use quando a fala já existe, gravada ou sintetizada por outro sistema.
- RefA2VA, voz de referência no campo ref_audio_path: o texto define as falas novas e a gravação de referência fornece as características vocais. Use quando você quer conteúdo novo com uma voz conhecida.
- Nos três modos a imagem de referência é obrigatória, junto do prompt global e dos prompts de movimento por trecho.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## Os números da demonstração e o que cada um prova

Os números divulgados vêm da demonstração pública do projeto, e cada um responde a uma pergunta diferente. Lê-los juntos evita o erro mais comum em notícia de modelo novo: transformar um resultado medido numa promessa universal.

O ponto de atenção é o recorte. Todos esses valores foram obtidos no setup do próprio projeto, numa demonstração específica. Eles não são garantia de latência no seu servidor, nem medida comparável entre resoluções, nem resultado de avaliação independente.

- 0,71 segundo entre prompts: é o intervalo de troca de prompt na demonstração, que corresponde a um bloco de 17 quadros a 24 quadros por segundo. Significa a granularidade com que o movimento pode ser redirecionado, e não uma latência de rede ou de serviço.
- 24 horas de geração com um único personagem: a demonstração é uma execução contínua de RefA2V com o personagem definido no começo. A comparação publicada são quatro trechos de seis segundos, amostrados às horas 0, 8, 16 e 24, ou seja, consistência mostrada por amostragem, não quadro a quadro das 24 horas.
- São 31 instruções seguidas em 22,2 segundos na demonstração de troca de prompts, uma instrução a cada 17 quadros. Mostra que o modelo aceita comando novo sem parar a esteira.
- 17 quadros por bloco a 24 quadros por segundo: o cálculo que dá 0,71 segundo. Em outra taxa de quadros, o mesmo bloco de 17 quadros dura outro tempo.
- Maioria das ações responde dentro de um bloco: a própria documentação limita o resultado, não são todas. Se o seu caso depende de que 100% dos comandos entrem na hora, isso ainda é uma pendência a testar.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## Quadros por segundo no LightX2V: onde está o custo

Além da demonstração, o projeto publica medições de rendimento com o LightX2V, o runtime de inferência que suporta os modos refa2v e refa2av. São números de geração em regime estável, medidos offline em GPUs NVIDIA GeForce RTX 5090 de 32 GB cada, com pesos FP8. Os dois modos ultrapassaram 24 quadros por segundo nas configurações testadas.

Leia as duas linhas juntas com cuidado, porque elas mudam duas variáveis ao mesmo tempo: a 768p o projeto usou oito GPUs, e a 544p, quatro. A queda de cerca de 2,6 quadros por segundo ao subir a resolução aparece apesar de haver o dobro de GPUs na configuração maior, então não dá para atribuir a diferença só à resolução nem ler o resultado como 'escala linear com mais hardware'.

O dado que importa para decisão é outro: Com quatro RTX 5090 de 32 GB, a 544p, o Render de vídeo e áudio juntos passa dos 24 quadros por segundo nas duas variantes medidas. Isso é faixa de tempo real de exibição, medida pelo próprio projeto, não por um laboratório externo, e não num único notebook.

- 544p com 4 GPUs (RTX 5090, 32 GB cada, FP8): RefA2V a 27,35 quadros por segundo e RefA2VA a 27,77 quadros por segundo.
- 768p com 8 GPUs (RTX 5090, 32 GB cada, FP8): RefA2V a 24,78 quadros por segundo e RefA2VA a 25,34 quadros por segundo.
- Tanto em 544p quanto em 768p os dois modos ficaram acima de 24 quadros por segundo, que é a taxa de referência das demonstrações.
- A página do repositório descreve o mesmo resultado como geração em tempo real a 24 quadros por segundo, com quatro GPUs para 544p e oito para 768p.
- Desde 11 de dezembro de 2026, o README informa que RefA2V e RefA2VA podem rodar em uma única RTX 5090 de 32 GB usando os predefinidos FP8 do LightX2V, configuração distinta das duas linhas medidas acima.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## O que a máquina exige e como montar o ambiente

A configuração padrão de inferência pede quatro GPUs NVIDIA Hopper no mesmo nó, e o ambiente nativo é Linux com Python 3.11.13, toolkit CUDA 12.6, PyTorch 2.13.0 e FlashAttention-3 instalado por padrão. É infraestrutura de laboratório, não um clique: quem avalia o modelo precisa primeiro saber se tem esse chão.

A instalação é feita do diretório raiz do repositório e usa uv para fixar a versão do Python e as dependências. O uv sync instala os pacotes do PyTorch para CUDA 12.6 e compila o FlashAttention-3 a partir da revisão do código Hopper fixada no projeto, o que exige apontar as variáveis de ambiente para o toolkit CUDA instalado na máquina. Depois de ativado, o ambiente virtual precisa ser reativado toda vez que você abrir um shell novo.

1. Clone o repositório de inferência e entre na pasta criada. Resultado esperado: uma pasta SenseNova-Realita no seu diretório atual, com o código do projeto dentro dela.
2. Verifique se o uv está disponível rodando uv --version. Resultado esperado: um número de versão impresso; o projeto pede uv 0.8.12 ou mais novo.
3. Se o uv não existir, instale a versão estável mais recente com o instalador oficial em pé. Resultado esperado: o executável uv disponível no PATH.
4. Se você instalou o uv pelo instalador em pé e precisa subir de versão, atualize com uv self update. Resultado esperado: a versão reportada por uv --version igual ou superior a 0.8.12.
5. Exporte CUDA_HOME, PATH e LD_LIBRARY_PATH apontando para o CUDA 12.6 realmente instalado no nó, no lugar do caminho de exemplo. Resultado esperado: as três variáveis apontando para o toolkit instalado, e não para um caminho inexistente.
6. Instale o Python do projeto e sincronize as dependências com uv python install 3.11.13 e uv sync, de dentro da raiz do repositório. Resultado esperado: um ambiente virtual .venv criado, com os pacotes de CUDA 12.6 instalados e o FlashAttention-3 compilado.
7. Ative o ambiente com source .venv/bin/activate antes de qualquer outro comando. Resultado esperado: o prompt mostrando o ambiente ativo; mantenha-o ativo nos passos seguintes e reative em cada shell novo.

```
git clone https://github.com/OpenSenseNova/SenseNova-Realita.git
cd SenseNova-Realita
uv --version
curl -LsSf https://astral.sh/uv/install.sh | sh
uv self update
# Point extension builds at the CUDA 12.6 toolkit installed on this node.
export CUDA_HOME="/actual/path/to/cuda-12.6"
export PATH="$CUDA_HOME/bin:$PATH"
export LD_LIBRARY_PATH="$CUDA_HOME/lib64:${LD_LIBRARY_PATH:-}"
uv python install 3.11.13
uv sync
source .venv/bin/activate
```

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Verificar o ambiente antes do primeiro vídeo

Compilar atenção de GPU e baixar dezenas de gigabytes é caro, e a falha mais chata é descobrir o problema depois dos dois. Os comandos abaixo fazem checagem de importação dos três pontos que o runtime depende: as APIs do Transformers usadas pelo codificador de prompt, as classes do MiniMax-H3 vindas do Diffusers e o FlashAttention-3 com sua extensão CUDA compilada.

As três linhas precisam terminar com sucesso. O próprio projeto avisa o limite dessa verificação: são testes de importação. Eles não validam comunicação entre GPUs, memória disponível nem uma execução completa de inferência. Passar aqui significa que o software está inteiro, não que o trabalho terminou.

- [ ] Rode a checagem do Transformers e do Diffusers a partir da raiz do repositório, com o ambiente virtual ativo. Resultado esperado: as versões impressas e a mensagem de API OK em cada linha.
- [ ] Rode a checagem do FlashAttention-3. Resultado esperado: a mensagem de importação OK, o que indica que a extensão CUDA compilada carrega.
- [ ] Confira se o comando de verificação terminou com código de saída zero em todos os três casos. Resultado esperado: nenhuma exceção de importação na tela.
- [ ] Depois de tudo OK, valide a parte que o teste não cobre por fora: número de GPUs visíveis, comunicação entre elas e memória livre. Resultado esperado: um ambiente com os quatro aceleradores Hopper visíveis no nó, que é o que a configuração padrão pede.

```
python -c 'import transformers; from transformers import Qwen2TokenizerFast, Qwen3VLForConditionalGeneration, Qwen3VLProcessor; print("transformers:", transformers.__version__); print("Transformers API: OK")'
python -c 'import diffusers; from diffusers import AutoencoderKLMiniMaxH3, AutoencoderKLMiniMaxH3Audio, MiniMaxH3Transformer3DModel; print("diffusers:", diffusers.__version__); print("MiniMax-H3 Diffusers API: OK")'
python -c 'import flash_attn_interface; print("FlashAttention-3 import: OK")'
```

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Baixar o checkpoint: a pegadinha da primeira hora

Quem vai testar o Realita esbarra nisso logo no começo: o checkpoint base do MiniMax-H3 sozinho não basta para rodar o Realita. Falta o transformer específico, que fica em transformer_realita/, a pasta que guarda a configuração do Diffusers e os pesos safetensors do Realita, ao lado dos componentes compartilhados do checkpoint.

O download é feito da raiz do repositório de inferência e precisa cair exatamente no caminho que a configuração padrão espera, porque esse diretório corresponde ao campo model.repo_path de configs/inference.yaml. Se o repositório pedir autenticação, o comando hf auth login resolve o acesso, mas com uma conta que já tenha direito ao modelo, sem acesso concedido, o download não sai.

A estrutura esperada de um checkpoint particionado tem cinco pastas compartilhadas do MiniMax-H3, audio_vae/, processor/, text_encoder/, tokenizer/ e vae/, ao lado de transformer_realita/, que por dentro traz config.json, os arquivos diffusion_pytorch_model-*.safetensors e o índice diffusion_pytorch_model.safetensors.index.json. Se alguma dessas pastas estiver vazia ou ausente, a inferência não vai rodar, mesmo com o download aparentemente concluído.

1. Entre na raiz do repositório de inferência, com o ambiente virtual ativo. Resultado esperado: os comandos seguintes executados de dentro da pasta SenseNova-Realita.
2. Se aparecer pedido de autenticação, faça login com hf auth login usando uma conta que tenha acesso ao modelo. Resultado esperado: credenciais aceitas, sem erro de permissão ao consultar o repositório.
3. Baixe o checkpoint para ./checkpoints/SenseNova-Realita-V1.0. Resultado esperado: a pasta criada com as cinco subpastas compartilhadas do MiniMax-H3 mais transformer_realita/.
4. Confira dentro de transformer_realita/ se existem config.json, os pesos diffusion_pytorch_model-*.safetensors e o arquivo de índice. Resultado esperado: os três elementos presentes; sem eles, o download veio incompleto.
5. Não substitua por um checkpoint só do MiniMax-H3. Resultado esperado: o caminho do comando de download deve ser sensenova/SenseNova-Realita-V1.0, que é o que traz o transformer do Realita.

```
hf auth login
hf download sensenova/SenseNova-Realita-V1.0 \
  --local-dir ./checkpoints/SenseNova-Realita-V1.0
```

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## Rodar a inferência e ler o resultado

O ponto de partida é a configuração padrão, que roda o manifesto de exemplos e grava um arquivo .mp4 com áudio e vídeo por amostra dentro de results/. São nove amostras lidas de examples/examples.json, o que dá para ver de uma vez as variantes de tarefa e de resolução que o projeto empacotou.

Depois que o exemplo passa, o manifesto vira modelo: é nele que você troca a imagem de referência, os prompts e os arquivos de áudio seus. Aqui mora a armadilha de caminho, e ela é dupla. Dentro do manifesto, caminhos de mídia e de arquivo de texto são resolvidos em relação ao próprio arquivo do manifesto; já os caminhos do YAML são resolvidos a partir do diretório de trabalho. Por isso os comandos precisam rodar da raiz do repositório, rodar de outro lugar quebra a resolução sem mudar nada no seu arquivo.

1. Rode o comando de inferência da raiz do repositório, com o ambiente ativo e o checkpoint no caminho esperado. Resultado esperado: o processo distribuído sobe com os quatro processos indicados por nproc_per_node.
2. Aguarde o ciclo padrão, que executa o manifesto de exemplos. Resultado esperado: um arquivo .mp4 com áudio e vídeo por amostra gravado em results/.
3. Abra os arquivos gerados com o som ligado. Resultado esperado: dá para avaliar fala gerada, consistência de voz e sincronia labial, que é como a própria documentação sugere comparar os exemplos.
4. Use examples/examples.json como molde para criar seu manifesto, trocando imagem de referência, prompt global, prompts de segmento e áudio. Resultado esperado: uma entrada nova com sample_id próprio, apontando para mídia sua.
5. Confirme que os caminhos relativos dentro do manifesto existem em relação ao arquivo do manifesto. Resultado esperado: nenhuma amostra falhando por arquivo não encontrado.
6. Para testar sua imagem e seu áudio, aponte configs/inference.yaml para o seu manifesto, mantendo o checkpoint em ./checkpoints/SenseNova-Realita-V1.0. Resultado esperado: a execução gera o .mp4 da sua amostra em results/.

```
torchrun --standalone --nproc_per_node=4 \
  -m sensenova_realita.infer --config configs/inference.yaml
```

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Como funciona na prática: lendo um manifesto de exemplo

Imagine que você quer um personagem apresentando, com a voz de uma pessoa conhecida e duas coreografias diferentes. O manifesto abaixo é exatamente o formato que a configuração padrão lê: uma amostra com identificação, resolução, taxa de quadros, tarefa, imagem de referência, áudio de referência, o texto global e uma lista de segmentos.

O campo task vale RefA2VA, então o texto de cada segmento é a fala nova e o áudio em ref_audio_path é o que empresta o timbre. A altura 768 e a largura 1344 definem o quadro, e fps 24 é a taxa que faz de cada bloco de 17 quadros um salto de cerca de 0,71 segundo. Os segmentos usam end_frame como marco final: o primeiro termina no quadro 84 e o segundo no quadro 174, ou seja, a segunda instrução passa a valer dali em diante.

Repare no que separa global_text de motion_text. O primeiro descreve quem é a pessoa e onde ela está, e se mantém ativo a vida toda, inclusive para a voz, quando o prompt a descreve. O segundo só manda no comportamento daquele trecho: falar calmo, depois ficar mais expressivo. Escrever manifesto bom é decidir em qual dessas duas camadas cada frase pertence: uma característica permanente no global, uma ação passageira no segmento. Repetir no segmento o que já está no global só gasta o espaço de comando que deveria mudar o movimento.

- Sample_id é um identificador de saída opcional, não vazio; quando você omite, o projeto usa o nome do arquivo da imagem de referência. Resultado esperado: cada amostra gera um arquivo reconhecível em results/.
- Reference_image aceita a imagem que ancora o personagem; nos exemplos, uma lista com um arquivo reference.jpg. Resultado esperado: o personagem gerado com aquela aparência.
- Segments é a lista de trechos, cada um com end_frame e motion_text. Resultado esperado: o movimento muda na borda do bloco em que o novo prompt entra.

```
[
  {
    "sample_id": "01_refa2va",
    "height": 768,
    "width": 1344,
    "fps": 24,
    "task": "RefA2VA",
    "reference_image": ["01_refa2va/reference.jpg"],
    "ref_audio_path": "01_refa2va/audio.wav",
    "global_text": "A single person speaks to the camera ...",
    "segments": [
      {
        "end_frame": 84,
        "motion_text": "The person speaks calmly."
      },
      {
        "end_frame": 174,
        "motion_text": "The person becomes more expressive."
      }
    ]
  }
]
```

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Licença e pesos: duas camadas sobre o mesmo modelo

![Licença em camadas: código sob Apache 2.0, pesos sob licença do MiniMax-H3.](figuras/12-licenca-e-pesos-duas-camadas-sobre-o-mes.png)

_Licença em camadas: código sob Apache 2.0, pesos sob licença do MiniMax-H3._

A liberação vem em camadas, e tratá-la como uma coisa só é o erro que mais custa em projeto comercial. O código de inferência do SenseNova-Realita é publicado pela OpenSenseNova sob a licença Apache 2.0. Isso vale para o software de execução, que ficou público na atualização de 10 de dezembro de 2026.

Os pesos são outra história. O SenseNova-Realita V1.0 se baseia no MiniMax-H3, e o uso e a redistribuição dos componentes do MiniMax-H3 e dos derivados do modelo estão sujeitos à MiniMax H3 Community License Agreement. Somando a isso, as dependências de terceiros mantêm cada uma a sua própria licença. Na prática, quem libera código Apache 2.0 continua precisando respeitar a licença comunitária para distribuir pesos e derivados.

Para rodar, há duas famílias de pesos publicadas: FP8, indicada como recomendada, e GGUF, ambas disponibilizadas pelo projeto. E há uma camada que não é de software: reutilizar imagens de referência, gravações de áudio e as próprias demos exige as permissões aplicáveis, inclusive quando estão em jogo a semelhança e a voz de uma pessoa. Um avatar que imita alguém não está liberado só porque o modelo está.

- Código de inferência: Apache 2.0, publicado pela OpenSenseNova.
- Componentes e derivados do MiniMax-H3: Sujeitos à MiniMax H3 Community License Agreement.
- Dependências de terceiros: Cada uma conserva a sua licença.
- Pesos: FP8 (recomendado) e GGUF disponíveis.
- Materiais de entrada: Reuso de imagem de referência, áudio e demos condicionado às permissões aplicáveis, incluindo semelhança e voz de pessoa.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## Linha do tempo do lançamento

![Datas da liberação: código público em 10/12 e uso em uma RTX 5090 em 11/12.](figuras/13-linha-do-tempo-do-lancamento.png)

_Datas da liberação: código público em 10/12 e uso em uma RTX 5090 em 11/12._

As datas importam porque a disponibilidade mudou em poucos dias, e muito do que se diz sobre o modelo depende de quando foi escrito.

- 2026-12-10: o código de inferência do SenseNova-Realita V1.0 se torna público, junto dos pesos FP8, recomendados, e dos pesos GGUF.
- 2026-12-11: o repositório passa a informar que os modos RefA2V e RefA2VA podem rodar em uma única RTX 5090 de 32 GB, usando os predefinidos FP8 do LightX2V.
- Depois da liberação: A página do modelo continua registrando que nenhum provedor de inferência implantou o SenseNova-Realita, e o uso dos pesos segue atrelado à licença comunitária do MiniMax-H3, a base da qual o modelo deriva.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Quem ganha e quem perde com isso

Ganha quem constrói experiência interativa: o modelo é descrito como feito para avatar interativo e performance longa de personagem, e as duas coisas que esses times mais precisavam aparecem medidas, o intervalo curto de troca de comando e a execução de 24 horas com o personagem definido uma vez só. Ganha também quem trabalha com apresentador virtual, atendimento e aula, porque a esteira aceita redirecionar a ação sem cortar e remontar o clipe.

Ganha quem tem hardware e time de plataforma. Com o código Apache 2.0 na mão, o caminho é autenticar, baixar checkpoint, compilar ambiente e rodar a inferência local. Isso é trabalho de laboratório: a configuração padrão pede quatro GPUs NVIDIA Hopper no mesmo nó, em Linux com CUDA 12.6 e PyTorch 2.13.0.

Perde, por enquanto, quem só pode consumir serviço pronto. A página do modelo indica que nenhum provedor de inferência o implantou, então não há para onde migrar num final de tarde, e o preço real continua sendo GPU, engenharia de ambiente e as licenças que acompanham os componentes do MiniMax-H3. Perde também quem apostou em avatar de estúdio vendido como tempo real sem número publicado: a barra sobe para uma medição específica, o intervalo de troca de prompt e a resposta dentro do bloco, e passa a ser razoável exigir isso de qualquer fornecedor.

Fica numa zona desconfortável quem depende de imagem e voz de pessoas reais. A liberação não libera rosto nem voz de ninguém: reuso de imagem de referência e gravação exige as permissões aplicáveis, o que inclui semelhança e voz de pessoa.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## O que ainda não se sabe e onde o teste precisa entrar

Antes de confiar nos números, confira de onde eles vêm. As medições de quadro por segundo são benchmarks offline de regime estável feitos pelo próprio projeto, com FP8 em RTX 5090 de 32 GB. Nenhum dado divulgado no lançamento traz uma avaliação independente desses valores, o que é diferente de dizer que estão errados, e é exatamente por isso que o teste é seu.

Também não se confunda com o nome dos modos. A página do modelo escreve RefA2VA e o LightX2V escreve refa2av para o mesmo comportamento, e os requisitos de áudio mudam de uma variante para outra: audio_path no RefA2V, ref_audio_path no RefA2VA. Copiar o manifesto de um modo para outro sem trocar o campo é falha garantida.

- Nem toda ação entra no bloco: Na demonstração de troca de prompts, a maioria das ações começa a responder dentro de um bloco, mas não todas. Se o seu produto exige que cada comando tenha efeito imediato, trate isso como hipótese a validar e não como comportamento garantido.
- Faixa de hardware importa mais que rótulo de tempo real: os valores acima de 24 quadros por segundo foram medidos com quatro GPUs para 544p e oito GPUs para 768p, em RTX 5090 de 32 GB. A variante de uma única RTX 5090 existe desde 11 de dezembro de 2026, pelos predefinidos FP8 do LightX2V, e é outra configuração, com outra medição.
- As duas linhas da tabela de desempenho diferem em resolução e em número de GPUs ao mesmo tempo, então a diferença de quadro por segundo entre 544p e 768p não é atribuível só à subida de resolução.
- O teste de ambiente é de importação: As três checagens confirmam bibliotecas e a extensão CUDA, mas não validam comunicação multi-GPU, memória disponível nem uma inferência completa. Ambiente 'OK' não significa execução concluída.
- Consistência de 24 horas é mostrada por amostragem: quatro trechos de seis segundos, extraídos das horas 0, 8, 16 e 24 de uma execução contínua de RefA2V. Deriva de aparência fora desses recortes não está coberta pela demonstração.
- Sem serviço pronto: A página do modelo registra que nenhum provedor de inferência o implantou. Qualquer oferta de API vendendo Realita hoje é outra coisa, e vale pedir qual checkpoint está por trás.
- Licença tem duas camadas: Apache 2.0 cobre o código de inferência, e a MiniMax H3 Community License Agreement cobre componentes do MiniMax-H3 e derivados do modelo. Avalie as duas antes de distribuir pesos.
- Direito de imagem e voz não vem no pacote: Reutilizar imagem de referência, gravação de áudio e as demos exige as permissões aplicáveis, inclusive para semelhança e voz de pessoa. Isso é revisão humana, e ela é obrigatória antes de publicar.
- Os casos de falha conhecidos ficam documentados nas notas de troca de prompts do repositório. Ler esse arquivo é parte do teste, não leitura opcional.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## O que você pode fazer hoje

A sacada prática desta notícia é que a promessa de avatar em tempo real agora tem uma medida pronta, e o código de inferência está público. Com isso, dá para sair do rótulo e entrar no número, tanto para testar o modelo quanto para cobrar de qualquer ferramenta parecida.

1. Escreva um teste curto antes de olhar qualquer demo. Meça o tempo entre o seu comando e a resposta do personagem e anote quantas ações começam a responder dentro de um único bloco. Resultado esperado: duas linhas de número, tempo e taxa de ação que entra no bloco, que você pode repetir em qualquer ferramenta.
2. Abra a página oficial do modelo e o repositório e anote o que está declarado: os modos com seus campos de áudio, a configuração padrão de quatro GPUs Hopper no mesmo nó e os pesos FP8 e GGUF. Resultado esperado: uma lista do que é requisito oficial, e não pressuposto seu.
3. Se você tem Linux com os GPUs exigidos, rode a instalação do ambiente e as checagens de importação. Resultado esperado: as três verificações terminando com sucesso, o que autoriza o passo seguinte.
4. Baixe o checkpoint com o comando oficial para ./checkpoints/SenseNova-Realita-V1.0, autenticando com hf auth login se for pedido por uma conta com acesso. Resultado esperado: as cinco pastas compartilhadas do MiniMax-H3 mais transformer_realita/ preenchidas.
5. Rode a inferência com a configuração padrão e abra os arquivos .mp4 de results/ com som. Resultado esperado: você consegue dizer, ouvindo, se a voz e a sincronia labial prestam no seu caso de uso.
6. Troque uma só coisa por execução no seu manifesto, imagem, prompt global, áudio ou um segmento, e repita a medição de tempo de resposta. Resultado esperado: um registro de qual variável mexeu no resultado, em vez de um lote de mudanças sem leitura.
7. Se você não tem o hardware, teste primeiro o caminho descrito pelo projeto para uma única RTX 5090 de 32 GB com os predefinidos FP8 do LightX2V, e depois compare o número obtido com o publicado. Resultado esperado: uma diferença documentada entre a sua medição e o benchmark oficial.
8. Ao comparar concorrentes, cobre o mesmo par de medidas: tempo entre comando e resposta, e se todas as ações caem num bloco. Resultado esperado: uma tabela com número por ferramenta, no seu teste, e não no anúncio delas.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Glossário

- Chunk (bloco): Unidade de geração do modelo. Cada bloco se apoia no áudio e no vídeo já gerados e obedece ao prompt de movimento daquela faixa.
- Inferência em streaming: Saída produzida enquanto a geração ainda está em andamento, em vez de um arquivo entregue só no fim.
- Denoising: Etapa que remove ruído até sobrar imagem nítida. O Realita usa quatro desses passos por bloco, o que viabiliza o streaming.
- Prompt global: Instrução persistente que fixa o personagem e a cena durante todo o stream.
- Prompt de movimento: Instrução de trecho, que descreve a ação do personagem naquele segmento e pode trocar a cada 17 quadros.
- Ref2VA, RefA2V, RefA2VA: Os três modos de entrada. Ref2VA gera fala e vídeo a partir de texto, com a voz descrita no prompt; RefA2V é dirigido por áudio, que define palavras e ritmo; RefA2VA recebe texto novo e usa uma voz de referência para o timbre.
- Checkpoint: O conjunto de pesos e componentes que a inferência carrega. No Realita são cinco pastas compartilhadas do MiniMax-H3 mais a pasta transformer_realita/.
- FP8: Formato de pesos em ponto flutuante de 8 bits, indicado pelo projeto como recomendado.
- GGUF: Outro formato de pesos publicado para o modelo.
- Manifesto: Arquivo JSON que descreve cada amostra a gerar: resolução, taxa de quadros, tarefa, imagem de referência, áudio e os segmentos com seus prompts.
- Nó: Uma máquina física com seus aceleradores. A configuração padrão pede quatro GPUs NVIDIA Hopper no mesmo nó.
- Hopper: Arquitetura de GPU da NVIDIA a que a configuração padrão do projeto se refere.
- RTX 5090: GPU da NVIDIA de 32 GB usada nas medições offline de desempenho do LightX2V.
- LightX2V: Runtime de inferência que suporta os modos refa2v e refa2av e onde foram medidas as taxas de quadro por segundo.
- FlashAttention-3: Implementação de atenção instalada por padrão no ambiente nativo do projeto.
- Uv: gerenciador de ambiente Python usado na instalação; o projeto pede a versão 0.8.12 ou mais nova.
- Fps (quadros por segundo): taxa de exibição do vídeo. A 24 fps, 17 quadros duram cerca de 0,71 segundo.
- Regime estável (benchmark offline): Medição feita fora do ar, em condição de execução estabilizada, pelo próprio projeto.
- Licença comunitária: Tipo de licença que libera uso com condições específicas; é o caso da MiniMax H3 Community License Agreement, que alcança os componentes do MiniMax-H3.

Fonte: <https://huggingface.co/sensenova/SenseNova-Realita-V1.0>

## Para onde ir depois

Se a ideia é sair da leitura e chegar à execução, existe uma ordem curta que aproveita o que já foi publicado pelo projeto: entender o método, ler os requisitos, rodar o exemplo e só então escrever o seu próprio teste.

- Leia o guia de inferência e a seção de preparação do checkpoint no repositório oficial, com a estrutura de pastas esperada e os caminhos relativos ao arquivo de configuração.
- Abra as notas de troca de prompts do repositório, que tratam dos casos de falha comuns no intervalo de um bloco.
- Consulte o guia do SenseNova-Realita no repositório do LightX2V, na pasta scripts/minimax_h3_causal, para o caminho de desempenho com FP8.
- Compare as duas famílias de pesos publicadas, em huggingface.co/lightx2v/SenseNova-Realita-V1.0-FP8 e huggingface.co/lightx2v/SenseNova-Realita-V1.0-GGUF.
- Releia a página oficial do modelo, em huggingface.co/sensenova/SenseNova-Realita-V1.0, onde as demonstrações de 0,71 segundo, 24 horas e 31 instruções em 22,2 segundos estão apresentadas.
- Antes de decidir qualquer adoção, rode o teste de tempo de resposta descrito acima em dois cenários: um com áudio de condução e outro com texto e voz de referência. É o par que mais perto chega de um uso real de avatar interativo.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Realita>

## Além do vídeo

- A demonstração Ref2VA publicada no repositório tem 21 segundos na resolução 1344 × 768.
- O modelo está publicado no Hugging Face, na página da SenseNova.
- A árvore do modelo mostra o MiniMaxAI/MiniMax-H3 como base do SenseNova-Realita V1.0.
- O README inclui um diagrama do método, mostrando como cada bloco se apoia no áudio e no vídeo já gerados e como a destilação de quatro passos mantém a síntese rápida.
- As notas de troca de prompts trazem intervalos de segmento, exemplos em JSON e critérios de acerto, além dos casos de falha.
- O repositório tem versão em chinês do README e links para a página do produto da SenseNova e para um canal de Discord do projeto.
- A página do modelo registra um pedido de citação da liberação de software para uso em pesquisa e a marcação de suporte pedido por usuários para implantação em provedor de inferência.
- A SenseNova mantém uma coleção oficial do SenseNova-Realita.
