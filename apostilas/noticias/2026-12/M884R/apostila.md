# Só trocar o executor no NeMo transcreve até 3,3 vezes mais rápido

_2026-12-11 · noticia_

Esta apostila explica o TranscribePsy2, modelo de reconhecimento de fala lançado pela equipe QVAC, da Tether, em 10 de dezembro de 2026, e a troca de executor que pode acelerar a transcrição com NeMo na GPU. Você vai entender cada peça desse caminho: o modelo, o NeMo, o fast-gpu-asr e o TensorRT. Também vai saber ler os números de velocidade e de erro com o recorte certo, incluindo onde o ganho aparece e onde ele para. No fim, terá a sequência de comandos para exportar o modelo na sua própria GPU e o teste para medir o ganho antes de adotar a troca.

## O fato

Em 10 de dezembro de 2026, a Tether AI Research, pela equipe QVAC, lançou o TranscribePsy2, a segunda geração da família de modelos de reconhecimento de fala da equipe. Reconhecimento de fala é a tarefa de transformar um áudio em texto. O anúncio foi publicado no blog da QVAC no Hugging Face.

O lançamento vem em dois tamanhos. O TranscribePsy2-0.6B cobre 25 idiomas europeus, entre eles o português. O TranscribePsy2-250M-EU-sub cobre 8 idiomas e tem 254 milhões de parâmetros. Os dois têm pesos abertos, com licença Apache 2.0 para pesquisa e educação, e são publicados como checkpoints do NeMo, como build de exemplo para TensorRT e como versões GGUF de 16 bits a 4 bits.

Para quem já transcreve com GPU, o ponto mais prático do anúncio não é um modelo novo. É a troca do executor: com o fast-gpu-asr, o TranscribePsy2-0.6B roda de 2,5 a 3,3 vezes mais rápido que no NeMo, na mesma GPU, com o mesmo modelo.

Fonte: <https://huggingface.co/blog/qvac/transcribepsy2>

## Por que isso importa

Quem trabalha com muitas horas de gravação, como reuniões, entrevistas e mídia, sente o custo do tempo de transcrição. Se a transcrição demora mais, a fila inteira atrasa. Por isso a velocidade é o primeiro número que o anúncio mostra.

Um modelo de fala tem duas coisas a equilibrar: quão certo é o texto e quão rápido ele sai. O anúncio mede as duas em separado. Uma melhora de velocidade só vale a pena se o texto não piorar, então a leitura correta dos números depende de olhar as duas medidas juntas.

Há ainda uma distinção que explica todo o resto. O modelo são os pesos aprendidos no treino. O executor é o programa que roda esses pesos na placa de vídeo. Quando o executor muda e o modelo fica igual, a diferença de velocidade vem só da forma como a placa é usada, e não de uma mudança no que o modelo sabe.

Fonte: <https://huggingface.co/blog/qvac/transcribepsy2>

## Os dois modelos

O TranscribePsy2-0.6B tem 627 milhões de parâmetros e cobre os mesmos 25 idiomas europeus do Parakeet-TDT-0.6B-v3, modelo da NVIDIA do qual ele foi ajustado. Por padrão, transcreve palavra por palavra, em modo literal. Tem também um modo clean opcional, que edita o texto.

O TranscribePsy2-250M-EU-sub tem 254 milhões de parâmetros e cobre os oito idiomas do Multilingual LibriSpeech: holandês, inglês, francês, alemão, italiano, polonês, português e espanhol. É a segunda geração do TranscribePsy-250M-EU-sub, no mesmo tamanho, e o anúncio diz que ele comete um quarto a menos de erros que a geração anterior.

Na escolha, a regra do anúncio é direta. Use o 0.6B quando precisar dos 25 idiomas e da maior precisão. Use o 250M-EU-sub quando os oito idiomas bastarem e você quiser um modelo menor e mais rápido. Os dois rodam em GPU pelo NeMo ou pelo TensorRT com fast-gpu-asr; as versões GGUF rodam em CPU e em celulares.

Fonte: <https://huggingface.co/blog/qvac/transcribepsy2>

## NeMo e fast-gpu-asr: quem põe o modelo para rodar

O NeMo é a biblioteca da NVIDIA para modelos de fala, documentada em docs.nvidia.com/nemo/speech/latest/index.html. É nele que o TranscribePsy2 roda na GPU no caminho padrão. Os checkpoints do NeMo carregam com o pacote nemo_toolkit[asr], testado na versão 2.7.2, e o áudio precisa estar em 16 kHz mono.

O fast-gpu-asr, do SoundsGood AI, é um executor para GPU NVIDIA. Ele faz a inferência com motores TensorRT, plugins CUDA nativos e busca em feixe (beam search) na própria GPU. Segundo a documentação do projeto, para transcrever não é preciso instalar NeMo nem k2.

O TensorRT é uma biblioteca da NVIDIA que otimiza o modelo para uma placa específica e gera um motor (engine) para rodá-lo. Esse motor é a peça que o fast-gpu-asr usa. Em resumo: o modelo é o mesmo nos dois caminhos; o que muda é quem executa e como a placa é aproveitada.

Fonte: <https://github.com/SoundsGoodAI/fast-gpu-asr>

## A velocidade na medição

A medida usada é o RTFx: a duração total do áudio dividida pelo tempo total de inferência. É uma medida de vazão, ou seja, quanto áudio sai processado por unidade de tempo, e não o tempo de resposta de uma única requisição. Quanto maior o RTFx, mais rápido o sistema. Um RTFx de 4.216 quer dizer que o modelo processa 4.216 segundos de áudio a cada segundo do relógio.

Na medição com o TranscribePsy2-0.6B, feita em uma NVIDIA H100 com busca em feixe de 4 caminhos e transcrição literal, o NeMo chega a 4.216 em inglês e o fast-gpu-asr a 13.750. Nos testes multilíngues, os valores são 4.132 no NeMo e 10.376 no fast-gpu-asr. Dividindo um pelo outro, o ganho é de cerca de 3,3 vezes em inglês e de cerca de 2,5 vezes no conjunto multilíngue. Por isso a faixa do anúncio vai de 2,5 a 3,3 vezes.

O ganho depende de como você usa a placa. O tamanho do lote, ou seja, quantos áudios são processados juntos, muda o resultado, assim como a GPU e as versões do software. O anúncio alerta que os números valem para a medição descrita, e a sua máquina pode dar outro valor.

Fonte: <https://github.com/SoundsGoodAI/fast-gpu-asr>

## Os números de velocidade e de erro

![RTFx em inglês do TranscribePsy2-0.6B: 4.216 no NeMo e 13.750 no fast-gpu-asr, na mesma H1](figuras/06-os-numeros-de-velocidade-e-de-erro.png)

_RTFx em inglês do TranscribePsy2-0.6B: 4.216 no NeMo e 13.750 no fast-gpu-asr, na mesma H1_

- TranscribePsy2-0.6B em inglês, NeMo: RTFx de 4.216. Significa 4.216 segundos de áudio processados a cada segundo de relógio, na H100, com busca em feixe de 4 caminhos.
- TranscribePsy2-0.6B em inglês, fast-gpu-asr: RTFx de 13.750, na mesma placa e com o mesmo modelo. A comparação com o NeMo dá cerca de 3,3 vezes.
- TranscribePsy2-0.6B em multilíngue, NeMo: RTFx de 4.132. Com fast-gpu-asr, o RTFx é de 10.376, cerca de 2,5 vezes mais.
- TranscribePsy2-0.6B, taxa de erro de palavras (WER) em inglês: 5,46% no NeMo e 5,48% no fast-gpu-asr. A diferença é de 0,02 ponto percentual, ou seja, praticamente nenhuma piora.
- TranscribePsy2-0.6B, WER multilíngue: 4,39% nos dois executores. Os dois empatam.
- TranscribePsy2-250M-EU-sub em inglês: RTFx de 4.817 no NeMo e de 17.068 no fast-gpu-asr, com WER de 7,26% nos dois.
- TranscribePsy2-250M-EU-sub em multilíngue: RTFx de 4.483 no NeMo e de 12.845 no fast-gpu-asr. WER de 4,89% no NeMo e de 4,90% no fast-gpu-asr.
- Em inglês, o 250M-EU-sub passa de 17.000 vezes o tempo real no fast-gpu-asr, em uma NVIDIA H100. Esse é o valor de vazão nessa medição, e não uma promessa para qualquer máquina.

Fonte: <https://huggingface.co/blog/qvac/transcribepsy2>

## Qualidade frente ao Parakeet e à geração anterior

O TranscribePsy2-0.6B é melhor que o Parakeet-TDT-0.6B-v3 nos 25 conjuntos de teste do Open ASR Leaderboard. Ele comete 19% menos erros em inglês e 17% menos na faixa multilíngue. No Common Voice 25.0, com 24 idiomas, o anúncio diz que o modelo comete, em média, 20% menos erros, com os maiores ganhos em esloveno, letão, búlgaro e sueco. A ficha do modelo acrescenta que ele vence em 21 dos 24 idiomas desse teste.

O TranscribePsy2-250M-EU-sub é comparado à geração anterior, no mesmo tamanho. Nos 25 conjuntos de teste do Open ASR Leaderboard, ele é melhor em todos, com 27% menos erros em inglês e 25% menos na faixa multilíngue.

Leia o percentual com cuidado. Quando o texto diz 19% menos erros, a comparação é relativa ao erro do outro modelo, e não uma diferença em pontos percentuais de WER. A comparação também vale para o protocolo do leaderboard, com o normalizador de texto dele. Seu áudio pode se comportar de outro jeito.

Fonte: <https://huggingface.co/blog/qvac/transcribepsy2>

## Versões GGUF para celular e notebook

As versões GGUF rodam no motor qvac-fabric-speech.cpp, em CPU e em GPU, sem o NeMo. São a opção para celulares e notebooks. As versões de 8 bits ficam próximas dos checkpoints do NeMo. Nas de 5 e 4 bits, as partes mais sensíveis do modelo ficam em precisão mais alta, para preservar a qualidade.

A tabela do anúncio mostra o tamanho de cada arquivo e a mudança no erro médio em relação ao checkpoint do NeMo, com decodificação gulosa. Os valores estão abaixo, na ordem do anúncio.

- transcribepsy2-0.6b-q8_0.gguf: 715 MiB; mudança do WER em inglês de +0,03 e multilíngue de +0,01.
- transcribepsy2-0.6b-q5_0-imat.gguf: 492 MiB; mudança do WER em inglês de +0,06 e multilíngue de +0,03.
- transcribepsy2-0.6b-q4_0-imat.gguf: 411 MiB; mudança do WER em inglês de +0,17 e multilíngue de +0,14.
- transcribepsy2-250m-eu-sub-q8_0.gguf: 291 MiB; mudança do WER em inglês de +0,02 e multilíngue de +0,00.
- transcribepsy2-250m-eu-sub-q5_0-imat.gguf: 211 MiB; mudança do WER em inglês de +0,06 e multilíngue de −0,02.
- transcribepsy2-250m-eu-sub-q4_0-imat.gguf: 180 MiB; mudança do WER em inglês de +0,21 e multilíngue de +0,11.

Fonte: <https://huggingface.co/blog/qvac/transcribepsy2>

## Antes de instalar: ambiente e pacotes

O fast-gpu-asr pede Linux x86-64, Python entre 3.12 e 3.14 e uma placa NVIDIA Turing (SM75) ou mais nova, com driver NVIDIA 580 ou mais novo. O pacote usa CUDA 13 e TensorRT. A roda do pacote já inclui as nove bibliotecas de plugins do TensorRT, então não é preciso compilar nada nem ter os cabeçalhos de desenvolvimento do TensorRT.

Crie um ambiente novo antes de instalar. A documentação pede que o PyTorch seja instalado primeiro, na versão só para CPU. O TensorRT e o CuPy é que fazem a inferência na GPU; o PyTorch não precisa de suporte a CUDA. Como o pip não escolhe sozinho o índice de CPU do PyTorch, o comando de índice precisa ser dado explicitamente.

```
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install fast-gpu-asr
```

Fonte: <https://github.com/SoundsGoodAI/fast-gpu-asr>

## Como exportar o modelo na sua própria GPU

O anúncio recomenda exportar o checkpoint do NeMo na sua própria GPU, em vez de usar o build de exemplo. O motor TensorRT só roda na GPU onde foi criado e com as mesmas versões de fast-gpu-asr e TensorRT. Por isso o exemplo pronto serve para conhecer o resultado, mas não substitui a sua exportação.

O bloco abaixo baixa o checkpoint do modelo, entra na pasta e gera o motor. Os comandos rodam nessa ordem. A exportação usa lote de 256, comprimento de áudio de 0,1 a 40 segundos e beam 4. A documentação avisa que o exportador apaga e recria o diretório de saída, então guarde os checkpoints e os arquivos que não são do motor em outro lugar. Gerar o motor leva tempo e usa memória extra da máquina.

O exportador lê apenas os pesos padrão do modelo e deixa de fora os pesos do modo clean. Por isso o motor gerado transcreve sempre no modo literal.

```
hf download qvac/TranscribePsy2-0.6B --local-dir TranscribePsy2-0.6B
cd TranscribePsy2-0.6B
fast-gpu-asr-export-parakeet \
  --model-path TranscribePsy2-0.6B.nemo --output-dir exported/transcribepsy2 \
  --batch-size 256 --decoder-type transducer_modified_beam_search --beam 4 \
  --encoder-precision fp16 --decoder-precision fp16 \
  --min-audio-seconds 0.1 --opt-audio-seconds 10 --max-audio-seconds 40 --optimization-level 5
```

Fonte: <https://huggingface.co/qvac/TranscribePsy2-0.6B>

## Como transcrever com o executor

Depois de exportado, o motor carrega com a classe ASR do fast-gpu-asr, apontando para a pasta de saída da exportação. Ele recebe uma lista de áudios. Cada áudio é um vetor NumPy de tipo float32, em uma dimensão, com valores entre -1 e 1, na taxa de amostragem do modelo, que é 16 kHz em mono.

A chamada devolve dois resultados: os textos e os timestamps. Os timestamps trazem, para cada palavra, o início e o fim em segundos, arredondados para milissegundos. Eles são estimativas com base nos quadros do encoder, e não um alinhamento forçado. Lotes parciais funcionam, e os trechos curtos são completados internamente. Respeite o limite do lote e de duração definido na exportação.

```
from fast_gpu_asr import ASR
asr = ASR( "exported/transcribepsy2" )
texts, timestamps = asr(audios)
```

Fonte: <https://github.com/SoundsGoodAI/fast-gpu-asr>

## O que muda para você

![Mudança prática: troca só o executor, mantendo o mesmo modelo e a mesma fila de gravações.](figuras/12-o-que-muda-para-voce.png)

_Mudança prática: troca só o executor, mantendo o mesmo modelo e a mesma fila de gravações._

Para quem transcreve com NeMo na GPU, a mudança prática é uma troca no executor, sem trocar o modelo. Se o ganho aparecer na sua placa, a mesma fila de gravações termina antes, e a taxa de erro medida no anúncio quase não muda.

Exemplo: imagine uma fila de reuniões gravadas que você transcreve toda noite, com várias horas de áudio. Você mede o tempo da fila com o NeMo, troca só o executor pelo fast-gpu-asr e mede de novo com o mesmo lote. Se a segunda medida for menor, a troca se paga, e você mantém o modelo que já conhece. Se o tempo não cair, o ganho não se confirmou na sua máquina, e a causa costuma estar no lote ou nas versões do software.

O que não muda: o modelo continua sendo transcrição em blocos completos, não em tempo real. Para legenda ao vivo, este caminho não serve.

Fonte: <https://huggingface.co/blog/qvac/transcribepsy2>

## O que fazer hoje

1. Confira o ambiente: Linux x86-64, Python de 3.12 a 3.14, GPU NVIDIA Turing (SM75) ou mais nova e driver 580 ou mais novo. Onde: na máquina que vai rodar a transcrição. Resultado esperado: você sabe se a máquina atende aos requisitos antes de instalar.
2. Crie um ambiente Python novo, instale o PyTorch só com CPU e depois o fast-gpu-asr, com os dois comandos da seção de instalação. Onde: no terminal, dentro do ambiente novo. Resultado esperado: os dois pacotes instalam sem erro.
3. Baixe o checkpoint TranscribePsy2-0.6B e entre na pasta, com o bloco da seção de exportação. Onde: no terminal, em um diretório que não seja a saída da exportação. Resultado esperado: a pasta TranscribePsy2-0.6B existe e contém o arquivo .nemo.
4. Gere o motor na sua GPU com o comando de exportação da seção correspondente. Onde: na mesma pasta do checkpoint. Resultado esperado: a pasta exported/transcribepsy2 é criada com o motor, e não há outros arquivos seus nela.
5. Carregue o motor com o ASR e transcreva um lote de teste de até 40 segundos por áudio, como na seção de transcrição. Onde: em um script Python. Resultado esperado: os textos voltam, e cada palavra tem início e fim em segundos.
6. Meça o tempo do mesmo lote com o NeMo e com o fast-gpu-asr, trocando só o executor e mantendo o modelo. Onde: na sua própria placa. Resultado esperado: dois tempos comparáveis para o mesmo lote.
7. Decida pelo resultado. Se o ganho aparecer, a troca se paga. Se não aparecer, revise o tamanho do lote e as versões de software antes de descartar a troca. Onde: na sua fila de transcrição. Resultado esperado: uma decisão baseada na sua medição.

Fonte: <https://github.com/SoundsGoodAI/fast-gpu-asr>

## O que conferir

- A velocidade depende da GPU, do tamanho do lote e das versões de software. Os números de RTFx são de uma NVIDIA H100. As posições do Pareto, no leaderboard, usam RTFx de uma NVIDIA H200 e são projetadas a partir dos dados oficiais; a submissão ainda está em andamento.
- Os dados de comparação foram preparados com o Open ASR Leaderboard em 2 de dezembro de 2026 e não refletem modelos nem mudanças posteriores.
- O motor TensorRT só roda na GPU onde foi criado e com as mesmas versões de fast-gpu-asr e TensorRT. Se você trocar a placa ou o software, gere o motor de novo.
- O build de exemplo foi feito em uma H100 com fast-gpu-asr 0.2.0 e TensorRT 11.5. Ele serve para testar, mas o anúncio recomenda exportar na sua GPU.
- O exportador apaga e recria o diretório de saída. Não guarde checkpoints nem arquivos seus dentro dele.
- O motor transcreve só no modo literal. O modo clean, que tira repetições e vícios de fala, fica desligado por padrão, porque edita o texto. Não o ative onde você precisa de registro exato.
- O modelo é para transcrição de trechos completos, não de áudio em tempo real.
- Não use o modelo em sistemas críticos, médicos ou jurídicos sem supervisão humana.
- A licença Apache 2.0 vale para pesquisa e educação. A ficha do modelo informa que ele é uma versão do Parakeet-TDT-0.6B-v3, que tem licença CC-BY 4.0. Antes de usar em produto, confira as licenças envolvidas.
- Os números de outros testes do repositório do fast-gpu-asr se referem a outros modelos, como Zipformer e Parakeet V3 TDT. Não os aplique ao TranscribePsy2.
- A taxa de erro medida no anúncio é de um conjunto de testes. O seu áudio pode ter outro erro. Teste com um trecho seu antes de confiar na troca.

Fonte: <https://huggingface.co/qvac/TranscribePsy2-0.6B>

## Glossário

- ASR (reconhecimento automático de fala): tecnologia que transforma áudio em texto.
- Checkpoint: arquivo com os pesos treinados de um modelo, pronto para ser carregado.
- Executor: programa que roda um modelo na máquina e decide como os cálculos são feitos.
- FP16: formato de número de 16 bits usado nos cálculos, que economiza memória e tempo.
- GGUF: formato de arquivo que permite rodar o modelo em CPU e em celulares, muitas vezes em versões comprimidas.
- GPU: placa de vídeo usada para acelerar cálculos, como os de modelos de IA.
- Lote (batch): conjunto de áudios processados juntos em uma mesma execução.
- Modo clean: opção que edita o texto, retirando repetições e vícios de fala.
- NeMo: biblioteca da NVIDIA para modelos de fala.
- Parâmetros: números que o modelo aprende no treino. Mais parâmetros costumam indicar um modelo maior.
- Pareto (fronteira de Pareto): conjunto de modelos em que nenhum outro é melhor, ao mesmo tempo, em precisão e em velocidade.
- RTFx: segundos de áudio processados a cada segundo de relógio. Quanto maior, mais rápido.
- TensorRT: biblioteca da NVIDIA que otimiza um modelo para uma placa específica e gera um motor para rodá-lo.
- WER (taxa de erro de palavras): porcentagem de palavras erradas em relação ao texto de referência. Quanto menor, melhor.

## Para onde ir depois

- Rode o teste de velocidade com um lote real da sua fila e guarde os tempos do NeMo e do fast-gpu-asr para comparar depois.
- Leia a documentação do fast-gpu-asr no repositório github.com/SoundsGoodAI/fast-gpu-asr para entender a exportação e o uso da classe ASR.
- Leia a documentação do TensorRT em docs.nvidia.com/tensorrt/index.html para entender o motor que você gerou e as versões que precisam bater.
- Leia a ficha do TranscribePsy2-0.6B em huggingface.co/qvac/TranscribePsy2-0.6B antes de usar o modelo em produção, com atenção à licença e aos usos indicados.
- Teste a versão GGUF no seu celular ou notebook, se a sua aplicação não tiver GPU, e compare o texto com o resultado do checkpoint.

## Além do vídeo

- Tabelas de benchmark do fast-gpu-asr com Zipformer CR-CTC Transducer e Parakeet V3 TDT em A100, H200 e B300, com até 25.000 RTFx no B300. São de outros modelos.
- Scripts de avaliação do Open ASR Leaderboard na pasta open_asr_leaderboard/transcribepsy2/, com execução em Hugging Face Jobs e os buckets de resultados.
- Carregamento do 0.6B e do 250M-EU-sub no NeMo pelo arquivo transcribepsy2.py e a opção de busca em feixe com malsd_batch.
- Origem do modo clean: ele é construído sobre o módulo de limpeza do Fluid Speech Pro, da FluidVoice, ajustado pela equipe QVAC.
- Lista de dados de treino, como Common Voice 25.0, Multilingual LibriSpeech, LibriSpeech, AMI, VoxPopuli e People's Speech, além dos modelos usados para rotular os dados.
- Relatório técnico completo, prometido para depois do anúncio, e as referências de artigos sobre o TranscribePsy-250M e o CAFE no arXiv.
