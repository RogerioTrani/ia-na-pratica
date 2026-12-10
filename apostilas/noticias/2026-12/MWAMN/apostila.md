# Pare de pagar US$ 20 por milhão de caracteres de narração em inglês

_2026-12-10 · noticia_

Esta apostila ensina o que é o Spero-1, um modelo de voz (text-to-speech) em inglês com pesos abertos sob Apache-2.0, e por que ele muda a conta de quem paga por caractere de narração. Você vai entender o que são os pesos, como subir um servidor local compatível com o SDK da OpenAI e como instalar o pacote Python. Também vai ver a diferença entre o modo padrão e o modo rápido, o que os números publicados significam e o que conferir antes de confiar neles. Ao final, você terá gerado um primeiro arquivo de áudio na sua máquina e saberá decidir se vale rodar local ou seguir na API.

## O fato

O Spero-1 é um modelo de síntese de voz, ou text-to-speech (TTS): você entrega um texto e ele devolve um arquivo de áudio falado. A versão publicada é só em inglês. Ela foi feita pela PatientDesk AI, pela equipe Spero Voice Lab, e tem pesos abertos sob a licença Apache-2.0. Segundo o projeto, o modelo está em primeiro lugar no ranking Design Arena.

Os pesos são os valores que o modelo aprendeu no treinamento, guardados em arquivos. Eles somam cerca de 462 MB no formato FP32 e são baixados automaticamente na primeira execução. Além deles, o repositório traz o motor de inferência completo, que é o código que usa os pesos para gerar o áudio. Os pesos estão no Hugging Face, o código está no GitHub, e a API hospedada fica em spero.audio.

Quem só quer ouvir o resultado pode usar a API, cobrada por caractere. Quem quer rodar na própria máquina instala o pacote Python e usa a placa de vídeo. Nos dois casos, a voz é em inglês.

Fonte: <https://huggingface.co/cloud0day3/spero-1>

## Por que isso importa

![Na API, a cobrança cresce por caractere; rodando local, o custo vai para a placa.](figuras/02-por-que-isso-importa.png)

_Na API, a cobrança cresce por caractere; rodando local, o custo vai para a placa._

Em muitos serviços de voz, a narração é cobrada por caractere gerado. Isso quer dizer que a conta cresce junto com o uso: cada texto narrado soma ao total. Num aplicativo de suporte, que responde muita gente por voz, o volume sobe rápido e a fatura acompanha.

Existe outro caminho: rodar o modelo localmente, na sua própria placa de vídeo. Nesse caso, a cobrança por caractere deixa de existir, mas o custo passa para o hardware e para a configuração. Rodar local tende a compensar quando o volume é alto e a máquina já está disponível.

Para quem já programa, há um ponto a mais. A API do Spero é compatível com o SDK da OpenAI, a biblioteca oficial da OpenAI para Python. Por isso, dá para apontar o código que já existe para um servidor local, trocando o endereço da chamada, em vez de reescrever a parte de áudio.

## Pesos abertos: o que você baixa

Pesos abertos quer dizer que os arquivos treinados são publicados para você usar na sua máquina, e não ficam só atrás de uma API. O Spero-1 tem duas vozes. A spero-f1 é feminina e foi ajustada com DPO. A spero-m1 é masculina e foi ajustada com GRPO. DPO e GRPO são métodos de ajuste fino do modelo; para usar, o que importa é que são duas vozes diferentes.

Os pesos são adaptadores LoRA. LoRA é uma forma de ajustar um modelo grande mudando só uma parte pequena dele, o que deixa o arquivo menor. Esses adaptadores são aplicados sobre o modelo base Qwen3-TTS-12Hz-1.7B-Base, que tem 1,7 bilhão de parâmetros e também está sob Apache-2.0.

Cada voz tem ainda uma tag de falante de 2048 dimensões, um vetor que identifica o timbre. Os arquivos são verificados por SHA-256 no carregamento, uma soma que confirma que o arquivo não foi alterado.

Fonte: <https://huggingface.co/cloud0day3/spero-1>

## Servidor local compatível com a OpenAI

O repositório traz um servidor local que responde no endereço /v1/audio/speech, o mesmo caminho que a API da OpenAI usa para gerar áudio. Com ele no ar, aplicativos e ferramentas que já falam esse formato podem usar o Spero. O projeto cita LiveKit, Pipecat, Open WebUI e o SDK oficial da OpenAI como exemplos.

Primeiro, instale o pacote com o extra de servidor. Depois, suba o servidor na porta 8000. A opção --quality best escolhe o modo padrão, que pede 24 GB ou mais de VRAM. Os exemplos do servidor ficam na pasta examples do repositório.

```
pip install "spero-tts[server] @ git+https://github.com/0daycloud/spero-1.git"
python examples/openai_server.py --host 0.0.0.0 --port 8000 --quality best
```

Fonte: <https://github.com/0daycloud/spero-1>

## Chamada pelo SDK da OpenAI

![O cliente aponta para o servidor local, que grava o áudio em out.wav.](figuras/05-chamada-pelo-sdk-da-openai.png)

_O cliente aponta para o servidor local, que grava o áudio em out.wav._

Com o servidor no ar, o cliente da OpenAI só precisa apontar para http://localhost:8000/v1. O exemplo usa api_key com o valor local. No campo model entra spero-1, e no campo voice entra spero-f1 ou spero-m1, conforme a voz que você quer.

O parâmetro response_format com o valor wav pede arquivo WAV, e stream_to_file grava a resposta em out.wav. A resposta chega aos poucos, então o arquivo é gravado enquanto o áudio é gerado.

```
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="local")
with client.audio.speech.with_streaming_response.create(
    model="spero-1",
    voice="spero-f1",
    input="Your total is $142.50, scheduled for Nov. 12th at 3:15 PM.",
    response_format="wav",
) as resp:
    resp.stream_to_file("out.wav")
```

Fonte: <https://github.com/0daycloud/spero-1>

## Latência de primeiro áudio

![Cerca de 152 ms até o primeiro áudio em streaming, com GPU de ponta.](figuras/06-latencia-de-primeiro-audio.png)

_Cerca de 152 ms até o primeiro áudio em streaming, com GPU de ponta._

Modelos locais costumam ter fama de lentos, mas o projeto mede outra coisa: o tempo até o primeiro áudio, que a documentação chama de TTFA, sigla de time to first audio. No modo de streaming, o áudio começa a sair antes de a frase inteira ser processada. O TTFA mede quanto tempo leva até o primeiro pedaço chegar a quem ouve.

O número publicado é de cerca de 152 milissegundos em streaming causal, com GPU de ponta. Na tabela de produção, o projeto anota 152 a 157 ms de TTFA numa RTX PRO 6000 Blackwell. Num atendimento por voz, a diferença entre esperar muito e ouvir a resposta começar quase na hora está justamente nesse tempo.

Esse valor vale para a placa e a configuração em que foi medido. Em outra GPU, o número muda, então vale medir na sua máquina antes de decidir.

Fonte: <https://huggingface.co/cloud0day3/spero-1>

## Dois modos, duas exigências de placa

O modo padrão, quality best, é o pipeline completo que o projeto chama de #1 no Design Arena. Ele gera seis versões de cada frase, usa os juízes Whisper large-v3 e wav2vec2 para descartar versões com defeito e ranqueia as que sobram por sinais acústicos e de alinhamento, sem depender de uma nota de qualidade dada por modelo. Esse modo pede 24 GB de VRAM ou mais, a memória da placa de vídeo.

O modo rápido, quality fast, faz uma tomada só, sem os juízes de reconhecimento de fala, e cabe em 8 a 12 GB de VRAM. A escolha fica entre qualidade máxima e a máquina que você já tem. Os números de defeitos e de WER do projeto valem para o modo padrão, não para o rápido.

```
from spero_tts import SperoTTS

with SperoTTS(quality="fast") as tts:
    speech = tts.say("Single-take synthesis on one GPU.", voice="spero-m1", normalize=True)
    speech.save("fast.wav")
```

Fonte: <https://github.com/0daycloud/spero-1>

## Instalação em uma linha

A instalação cabe em uma linha. Você precisa de Python 3.10 ou mais novo, e a documentação recomenda uma GPU com CUDA. O comando puxa o pacote direto do repositório no GitHub.

Se preferir, o pacote pré-compilado, chamado wheel, também está no Hugging Face e pode ser instalado pela URL.

```
pip install git+https://github.com/0daycloud/spero-1.git
pip install https://huggingface.co/cloud0day3/spero-1/resolve/main/spero_tts-1.0.0-py3-none-any.whl
```

Fonte: <https://github.com/0daycloud/spero-1>

## Primeiro áudio em Python

O uso começa com SperoTTS, usado dentro de um bloco with, que cuida de abrir e fechar o motor. Dentro dele, tts.say gera o áudio da frase. O parâmetro voice escolhe a voz, e path grava o arquivo direto no disco. Para trocar de voz, basta chamar say de novo com outra voz, e save grava o resultado.

Para streaming, tts.stream devolve o áudio em pedaços. Cada pedaço é um array float32 a 24000 Hz, ou seja, 24 mil amostras por segundo. A função play, no exemplo, representa o seu reprodutor de áudio, que recebe cada pedaço assim que ele fica pronto.

```
from spero_tts import SperoTTS

# Default quality="best": exact #1 Design Arena pipeline
# (6-stream BF16 Triton decode + in-batch Slot-5 normaliser + D-sel + zero-MOS prosody rerank)
with SperoTTS() as tts:
    speech = tts.say(
        "Your total is $142.50, scheduled for Nov. 12th at 3:15 PM in Apt. 4B.",
        voice="spero-f1",
        path="appointment.wav",
    )

    # Instant CUDA-graph-safe voice switch (0.00 GB extra VRAM)
    male = tts.say("No problem at all. We can move your delivery to Thursday morning.", voice="spero-m1")
    male.save("delivery.wav")

    # Low-latency causal streaming (~152 ms TTFA on GPU)
    for chunk in tts.stream("Let me pull up your reservation right now.", voice="spero-f1"):
        play(chunk)  # float32 numpy array @ 24000 Hz
```

Fonte: <https://github.com/0daycloud/spero-1>

## Licença Apache-2.0

A licença Apache-2.0 cobre os pesos e o código de inferência. Na prática, isso quer dizer que você pode usar e adaptar o que foi publicado, dentro das regras dessa licença.

A licença não cobre o treinamento por completo. Os dados de treino e o código de treino não foram liberados, então reproduzir o treinamento do zero não é possível com o que está publicado. O modelo base Qwen3-TTS também está sob Apache-2.0.

Fonte: <https://huggingface.co/cloud0day3/spero-1>

## Os números

- US$ 20 por 1 milhão de caracteres: preço da API hospedada em spero.audio, compatível com o SDK da OpenAI. A cobrança é por caractere gerado e diz respeito só ao preço, não à qualidade da voz.
- 462 MB: tamanho dos pesos em FP32, que são os adaptadores LoRA e as tags de voz. Não é o tamanho do modelo base, que é um componente separado.
- 152 ms: tempo até o primeiro áudio em streaming, medido em GPU de ponta. Não é o tempo para gerar a frase inteira.
- 2,85 a 3,74×: velocidade em relação ao tempo real (RT), na configuração completa de seis versões em placa Blackwell. Quanto maior, mais áudio sai por segundo de processamento. Não mede a latência de uma frase curta.
- 9,8% para a spero-f1 e 7,1% para a spero-m1: taxa de defeitos graves numa saída única, antes de escolher a melhor entre seis. Na mesma medição, a versão anterior (v0) teve 15,2% e 13,4%, ou seja, queda de 35% e 47%. O teste usou 112 prompts reservados e foi publicado pelo próprio projeto.
- 0,54% para a spero-f1 e 0,96% para a spero-m1: WER, a taxa de palavras erradas quando o áudio é transcrito de volta com o Whisper. A v0 teve 0,80% e 1,51%. Esse número mede se o áudio diz o texto pedido, não se a voz soa natural.
- 6,33 dB para a spero-f1 e 5,20 dB para a spero-m1: queda de volume em textos longos (fall_db). Menor é melhor. A v0 teve 10,35 e 6,83 dB.
- +2,23 st para a spero-f1 e +4,37 st para a spero-m1: subida da entonação em perguntas de sim ou não, em semitons. Maior é melhor. A v0 teve +0,58 st na medição da voz f1.

Fonte: <https://huggingface.co/cloud0day3/spero-1>

## O que muda para você

Se você paga por caractere de narração, a conta fica simples de prever: cada milhão de caracteres custa US$ 20 na API. O que pesa é o volume. Rodar local troca essa cobrança por uma placa de vídeo que você precisa ter ou comprar, além da energia que ela consome.

Imagine um aplicativo de suporte que responde clientes por voz o dia todo. Cada resposta é um texto curto, e o total de caracteres cresce com o número de atendimentos. Antes de migrar, some quantos caracteres o aplicativo gera por mês e compare com o custo da placa. Com volume alto e placa já disponível, a comparação pode virar a favor do local.

Escolha o modo pela sua máquina. Com 24 GB de VRAM ou mais, use o modo padrão. Com 8 a 12 GB, use o modo rápido. E se o seu conteúdo não for em inglês, o Spero-1 não serve, porque só fala inglês.

## O que fazer hoje

1. Confira a sua máquina: Python 3.10 ou mais novo e uma GPU com CUDA. Resultado esperado: você sabe se atende ao requisito recomendado.
2. No terminal, rode pip install git+https://github.com/0daycloud/spero-1.git. Resultado esperado: o pip termina a instalação sem erro.
3. Crie um arquivo Python com o trecho de primeiro áudio e rode o script. Resultado esperado: o arquivo appointment.wav aparece na pasta onde o script está rodando.
4. Ouça o appointment.wav e confira se o valor, a data e a hora saem como você espera. Resultado esperado: você sabe como a voz lê números e datas em inglês.
5. Se a sua placa tiver de 8 a 12 GB, rode o trecho do modo rápido. Resultado esperado: o arquivo fast.wav é gravado.

Fonte: <https://github.com/0daycloud/spero-1>

## O que conferir

- O modelo só fala inglês. Para outro idioma, ele não serve.
- O modo padrão e o modo rápido são configurações diferentes. O título de #1 no Design Arena e os números de defeitos são do projeto para o modo padrão.
- Os números de desempenho foram medidos pelo projeto em placa de topo de linha, a RTX PRO 6000 Blackwell. Na sua máquina, o resultado pode ser outro.
- A GPU com CUDA é recomendada, não obrigatória. Sem ela, os tempos publicados não servem de referência para você.
- A licença cobre os pesos e o código de inferência. Dados e código de treino não foram liberados.
- O preço da API está em spero.audio. Confira lá antes de estimar o custo do seu projeto.
- Qualidade de voz se avalia de ouvido. Antes de usar o áudio com clientes, ouça amostras e faça uma revisão humana.
- Os testes de defeitos e de WER são do próprio projeto. Se a decisão depende deles, faça o seu teste com os seus textos.

## Glossário

- TTS (text-to-speech): síntese de voz, a transformação de texto em fala.
- Pesos: os valores numéricos que o modelo aprendeu no treinamento, guardados em arquivos.
- Safetensors: formato de arquivo usado para guardar pesos.
- LoRA: forma de ajuste que altera só uma parte pequena do modelo, com poucos parâmetros novos.
- FP32: formato de número com 32 bits de precisão, usado nos pesos publicados.
- VRAM: memória da placa de vídeo, onde o modelo roda.
- GPU com CUDA: placa de vídeo com suporte à plataforma CUDA, usada para acelerar o modelo.
- TTFA (time to first audio): tempo até o primeiro áudio sair.
- Streaming: envio do áudio em pedaços enquanto ele ainda está sendo gerado.
- API: interface pela qual um programa pede um serviço a outro, aqui pela internet.
- SDK: conjunto de bibliotecas e ferramentas de um serviço, neste caso o da OpenAI.
- WER (taxa de erro de palavras): proporção de palavras erradas ao transcrever o áudio de volta.
- Hz e kHz: amostras por segundo. 24 kHz são 24 mil amostras por segundo.
- Apache-2.0: licença de software livre que permite uso e adaptação, com regras de atribuição.
- Takes: versões geradas da mesma frase, entre as quais o modelo escolhe a melhor.

## Para onde ir depois

- Ouça a voz na API em spero.audio antes de instalar, para decidir se ela serve ao seu caso.
- Leia o README do repositório 0daycloud/spero-1 no GitHub, com os exemplos e o restante do motor.
- Suba o servidor local com examples/openai_server.py e chame-o com o SDK da OpenAI, como mostrado acima.
- Some o volume mensal de caracteres do seu projeto e compare com o custo da sua placa.
- Pratique com um texto seu em inglês, com números e datas, e ouça o resultado.

Fonte: <https://github.com/0daycloud/spero-1>

## Além do vídeo

- Linha de comando spero-tts, com escolha de voz, de qualidade e normalização de texto, além da listagem de vozes.
- Normalizador de texto escrito para falado, que converte valores, datas e horas antes da síntese.
- Saída para telefonia em 16 kHz, 8 kHz, PCM16 e G.711 μ-law.
- Troca de voz sem custo extra de VRAM, segundo o projeto, pela cópia dos pesos BF16 na memória da CPU.
- Variáveis SPERO_FAST_TRITON e SPERO_DSEL_BATCH_WHISPER, que desligam partes do motor para depuração.
- Oito amostras WAV de 24 kHz publicadas no Hugging Face, com vozes e tipos de texto variados.
- Modelos relacionados da mesma equipe: antalia-mini, um TTS turco de 7,6 milhões de parâmetros, e kuroko, um modelo de turnos de conversa.
