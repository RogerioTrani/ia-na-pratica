# GroovaMusic: frase de estilo e letra viram canção

_2027-01-01 · noticia_

Esta apostila explica o Producer, a parte publicada do GroovaMusic, sistema de geração de música do grupo inclusionAI. Você vai entender como ele recebe um estilo em uma frase e uma letra com seções e devolve uma música completa em áudio estéreo de 48 kHz. Depois, aprende a baixar os pesos, rodar o exemplo oficial e localizar o arquivo song.wav. A apostila também cobre o planejamento opcional em ABC e os limites da licença de pesquisa, que proíbe uso comercial e implantação em produção.

## O fato

O GroovaMusic é um sistema de geração de música do grupo inclusionAI, que reúne projetos open source da Ant Group. Ele transforma pedidos do usuário, em texto, imagem ou ambos, em canções completas e coerentes.

O sistema tem dois componentes, o Composer e o Producer. O Composer traduz a intenção do usuário em condições musicais estruturadas, e o Producer sintetiza o áudio de alta fidelidade a partir dessas condições.

O que está publicado agora é o Producer. Os pesos e o código de inferência dele estão disponíveis, e os componentes de planejamento e orquestração de agentes, incluindo o Composer, não fazem parte desta liberação.

O Producer é um modelo autorregressivo que trabalha com representações musicais contínuas. Ele gera canções completas em áudio estéreo de 48 kHz a partir de um prompt de estilo e de uma letra estruturada.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Por que isso importa

Em geração de música, o pedido costuma ser uma frase só. Aqui ele tem duas partes separadas: a descrição do som e a letra com marcações de estrutura. O estilo descreve como a música soa, e a letra diz o que é cantado e em que trecho cada parte entra.

O conceito central é o modelo autorregressivo. Ele cria o som em sequência, um pedaço depois do outro, e cada passo usa o que já foi gerado como base. A página do modelo chama esses pedaços de representações acústicas contínuas, que são o som descrito em valores numéricos.

Para quem trabalha com áudio, a diferença prática está na saída: o resultado é uma canção completa, e não apenas um trecho isolado.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Como o Producer transforma texto em som

![As três etapas de inferência do Producer, do prompt de estilo e letra ao áudio final.](figuras/03-como-o-producer-transforma-texto-em-som.png)

_As três etapas de inferência do Producer, do prompt de estilo e letra ao áudio final._

O Producer tem três etapas de inferência. Primeiro, um modelo de linguagem lê o prompt de estilo e a letra e condiciona a geração por eles. Em seguida, um modelo autorregressivo gera as representações acústicas contínuas. Por fim, o decodificador Msvae converte essas representações em forma de onda estéreo de 48 kHz, que é o áudio que você ouve.

Saber essas três etapas ajuda a ligar cada parte do pedido ao lugar onde ela age. O estilo e a letra entram no primeiro bloco, e o som final sai do último.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O pedido: estilo e letra

![O pedido tem dois campos: a frase de estilo e a letra com marcações de estrutura.](figuras/04-o-pedido-estilo-e-letra.png)

_O pedido tem dois campos: a frase de estilo e a letra com marcações de estrutura._

O pedido tem dois campos. O campo style_prompt recebe a frase de estilo, e o campo lyrics recebe a letra. Na letra, marcações entre colchetes descrevem a estrutura da canção, como [intro], [verse], [chorus], [bridge] e [outro].

O exemplo oficial usa a frase de estilo Mandarin acoustic folk ballad with fingerpicked guitar and warm male vocals, que descreve uma balada folk acústica em mandarim, com violão dedilhado e voz masculina calorosa. A letra do exemplo traz as marcações de verso e de refrão.

A linha abaixo mostra o formato completo do pedido com o exemplo oficial. Troque o texto da letra pelo seu, mantendo as marcações.

```
{ "style_prompt" : "Mandarin acoustic folk ballad with fingerpicked guitar and warm male vocals" , "lyrics" : "[verse]\\nYour lyrics here\\n[chorus]\\nYour chorus here" }
```

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O resultado: um arquivo de áudio

A saída é uma forma de onda estéreo de 48 kHz. O comando de inferência grava o resultado completo em um arquivo chamado song.wav.

Com o comando de demonstração, o arquivo fica em outputs/demo/song.wav, dentro da pasta de saída que você indicar. Ele sai como uma música inteira, do começo ao fim.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Planejamento opcional em ABC

Existe um modo opcional com planejamento intermediário. Com a opção --cot, o Producer escreve primeiro uma partitura em notação ABC, e essa partitura orienta a geração junto com o estilo e a letra. ABC é um formato de texto para partituras, que descreve melodia e acordes.

A documentação descreve esse planejamento como um plano musical para a canção inteira. Ele fica antes do som final, então a saída passa por essa etapa a mais.

Para ligar o modo, use o comando abaixo. O resultado vai para a pasta outputs/cot.

```
python infer.py --model-dir "$MODEL_DIR" --cot --output-dir outputs/cot
```

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Licença e limites de uso

Os pesos do Producer seguem a GroovaMusic Academic Research License. Ela destina o checkpoint a pesquisa acadêmica não comercial e proíbe uso comercial e implantação em produção.

Componentes de terceiros mantêm as licenças de origem. Para qualquer uso além da pesquisa, a licença é o primeiro ponto a conferir. Em entregas comerciais, a licença de pesquisa não cobre o uso.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Onde ficam os arquivos

Os pesos e o checkpoint ficam no Hugging Face, sob o nome inclusionAI/GroovaMusic. O código de inferência fica no repositório GroovaMusic, no GitHub.

A variável MODEL_DIR aponta para a pasta que contém as subpastas groova/ e msvae/. O download completo inclui o config.json da raiz do repositório.

- Groova/: checkpoint autorregressivo do Producer e arquivos do tokenizador, como config.json, model.safetensors, tokenizer.json e tokenizer_config.json.
- Msvae/: decodificador de forma de onda, com os arquivos bigvgan_v2_48khz_25hz_base_vae64.json e model.safetensors.
- Raiz: Config.json, que também entra no download completo feito com a Hugging Face CLI.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Opções do comando infer.py

O script infer.py aceita opções que controlam entrada, saída, motor de execução e os modos opcionais. Estas são as principais, com o valor padrão de cada uma.

- --model-dir: obrigatório; caminho da pasta do checkpoint.
- --input: padrão examples/example.json; arquivo JSON com as strings style_prompt e lyrics.
- --output-dir: padrão outputs; pasta onde o comando grava o song.wav.
- --backend: padrão native, que usa PyTorch nativo; com sglang, a inferência usa o SGLang.
- --cot: desligado por padrão; gera uma partitura ABC interna antes de sintetizar o áudio.
- --streaming: desligado por padrão; decodifica o áudio em blocos e acrescenta cada bloco ao mesmo arquivo WAV.

Fonte: <https://github.com/inclusionAI/GroovaMusic>

## Artigos por trás do modelo

O relatório técnico do GroovaMusic está no arXiv, com o número 2612.48515. Se o seu trabalho usa o GroovaMusic ou o Producer em pesquisa, a página pede que se cite esse relatório.

Se o trabalho também se apoia no GroovaScore, um benchmark de avaliação estética de música humana e gerada por IA (arXiv 2612.11348), ou no MSVAE, sobre semântica musical em espaços latentes contínuos (arXiv 2610.17187), a página pede que se citem os artigos correspondentes.

Na página do modelo, o artigo MSVAE aparece com data de publicação de 12 de outubro de 2026.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Os números

![O áudio de saída do Producer tem taxa de amostragem de 48 kHz.](figuras/11-os-numeros.png)

_O áudio de saída do Producer tem taxa de amostragem de 48 kHz._

- 48 kHz: taxa de amostragem do áudio de saída, ou seja, quantas amostras o arquivo guarda por segundo. O valor indica 48 mil amostras por segundo.
- Estéreo: O arquivo tem dois canais, um para cada lado. Ele não é mono.
- Três etapas de inferência: Modelo de linguagem, modelo autorregressivo e decodificador Msvae. Cada uma cuida de uma parte da passagem do texto ao som.
- 12 de outubro de 2026: data de publicação do artigo MSVAE indicada na página do modelo. Ela se refere ao artigo, e não ao Producer.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O que muda para você

Quem escreve briefings musicais passa a pensar o pedido em duas partes: a descrição do som e a letra organizada em trechos. A saída é uma canção completa, e não uma coleção de pedaços.

Dá para usar o modelo para treinar a escrita de briefings musicais. Entregas comerciais ficam fora da licença de pesquisa.

- Exemplo: Você quer testar uma balada folk acústica. Escreve um estilo em uma frase, no formato do exemplo oficial, e monta uma letra com [verse] e [chorus]. Roda o comando de demonstração e compara o arquivo song.wav com a descrição que você escreveu.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O que fazer hoje (passo 1 de 6): baixar o código

1. Ação: Clone o repositório em um terminal, na pasta onde quer trabalhar. Resultado esperado: uma pasta chamada GroovaMusic aparece no disco.

```
git clone https://github.com/inclusionAI/GroovaMusic.git
```

Fonte: <https://github.com/inclusionAI/GroovaMusic>

## O que fazer hoje (passo 2 de 6): entrar na pasta

1. Ação: Entre na pasta do repositório clonado. Resultado esperado: o terminal passa a estar dentro de GroovaMusic, e os comandos seguintes rodam nessa pasta.

```
cd GroovaMusic
```

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O que fazer hoje (passo 3 de 6): instalar as dependências

1. Ação: Instale as dependências listadas no repositório. Resultado esperado: o pip instala os pacotes de requirements.txt. Antes, confira os requisitos da seção O que conferir.

```
python -m pip install -r requirements.txt
```

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O que fazer hoje (passo 4 de 6): definir a pasta do modelo

1. Ação: Defina a variável MODEL_DIR na mesma sessão do terminal, dentro da pasta GroovaMusic. Resultado esperado: a variável aponta para a pasta GroovaMusic-checkpoint, ao lado do repositório.

```
export MODEL_DIR="$PWD/../GroovaMusic-checkpoint"
```

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O que fazer hoje (passo 5 de 6): baixar os pesos

1. Ação: Rode o download com a Hugging Face CLI. Resultado esperado: os arquivos do repositório inclusionAI/GroovaMusic, incluindo o config.json da raiz, ficam na pasta indicada em MODEL_DIR.

```
hf download inclusionAI/GroovaMusic --local-dir "$MODEL_DIR"
```

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O que fazer hoje (passo 6 de 6): rodar a demonstração

1. Ação: Rode o exemplo oficial. Resultado esperado: o arquivo outputs/demo/song.wav aparece na pasta de onde o comando foi rodado, com uma música completa em 48 kHz estéreo.

```
python infer.py --model-dir "$MODEL_DIR" --output-dir outputs/demo
```

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## O que conferir

- Requisitos: O repositório indica uma GPU NVIDIA com suporte a CUDA, PyTorch 2.9.1 e uma build correspondente do FlashAttention 2.
- Variação: O conteúdo gerado pode variar conforme hardware, versões de dependências, kernels de atenção e backends de inferência.
- Correção: O modelo não garante correção factual, estilística, de letra ou de direitos autorais.
- Responsabilidade: Quem usa ou distribui o áudio responde pelos prompts, letras, referências e áudios gerados.
- Revisão humana: Letra, estilo e direitos precisam de conferência por uma pessoa antes de qualquer uso público.
- Implantação: A página do modelo mostra o aviso This model isn't deployed na seção de provedores de inferência, com a opção de pedir suporte de provedor.
- Licença: Uso comercial e implantação em produção são proibidos pela GroovaMusic Academic Research License.

Fonte: <https://huggingface.co/inclusionAI/GroovaMusic>

## Glossário

- Autorregressivo: Modelo que gera uma parte depois da outra, usando as partes já geradas como base para a próxima.
- Checkpoint: Conjunto de arquivos de pesos e configuração de um modelo treinado, pronto para uso.
- Decodificador: Parte do sistema que converte uma representação interna no formato final, aqui a forma de onda do áudio.
- Forma de onda: O áudio representado como sequência de valores ao longo do tempo.
- Estéreo: Áudio com dois canais, um para cada lado.
- Taxa de amostragem: Quantas amostras de áudio são guardadas por segundo. 48 kHz equivalem a 48 mil amostras por segundo.
- Prompt de estilo: Descrição em texto do som desejado, com gênero, instrumentos e tipo de voz.
- Representação acústica contínua: O som descrito em valores numéricos.
- ABC: Formato de texto para partituras.
- Inferência: Uso de um modelo já treinado para gerar uma saída a partir de uma entrada.
- Hugging Face: Plataforma onde modelos e pesos são publicados e baixados.
- Tokenizador: Ferramenta que converte texto em unidades numéricas que o modelo consegue ler.
- CUDA: Plataforma de computação da NVIDIA que roda em GPU.

## Para onde ir depois

- Antes de qualquer uso além da pesquisa, leia a GroovaMusic Academic Research License no arquivo LICENSE.txt do repositório.
- Rode o comando com --cot e compare o arquivo de outputs/cot com o de outputs/demo, mantendo a mesma letra e o mesmo estilo.
- Experimente outros estilos e letras no formato do exemplo, mudando uma coisa de cada vez.
- Escute os exemplos na demonstração web do GroovaMusic, linkada no repositório oficial.
- Para a documentação do comando hf download, consulte a página oficial da Hugging Face CLI em https://huggingface.co/docs/huggingface_hub/package_reference/cli.

## Além do vídeo

- Agradecimentos do repositório às equipes do VoxCPM, do Qwen2.5 e do Transformers, e à equipe do MSVAE pelo trabalho com representações musicais contínuas.
