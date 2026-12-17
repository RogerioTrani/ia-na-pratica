# Troque a notificação por uma voz de 11,5 MB

_2026-12-17 · noticia_

Esta apostila destrava o anúncio de 15 de dezembro de 2026 em que a Gradium abriu três modelos Phonon de texto para fala que rodam no próprio aparelho, sem servidor e sem rede, com download a partir de 11,5 MB. Você vai entender por que o arquivo coube — o codec caiu de 10,3M para 2,7M de parâmetros —, o que significa cada medida de precisão, naturalidade e velocidade publicada pela empresa e onde ela vale ou não vale para o seu caso. Ao terminar, sabe escolher entre o 4.5M de nove vozes fixas e o 6.8M e o 13M, que aceitam voz desenhada ou clonada, rodar o primeiro áudio com uma linha de comando e ler a tabela de tempo real e latência comparando com o hardware que você tem na mão. Fica claro também onde a licença CC BY-NC 4.0 trava uso comercial, o que o runtime cobre em Python, navegador, Swift, Android e C, e quais ressalvas acompanhar antes de confiar nos números.

## O fato

Em 15 de dezembro de 2026 a Gradium publicou no blog do Hugging Face a abertura de três modelos Phonon de texto para fala (TTS) bem menores que o Phonon de 31M parâmetros lançado em 20 de outubro: o Phonon 4.5M com nove vozes embutidas, o Phonon 6.8M e o Phonon 13M, todos em inglês, todos com pesos abertos no Hugging Face Hub. O anúncio afirma que os três rodam sem servidor e sem rede e que o menor deles chega a um download de 11,5 MB, mais de 5 vezes menor que o modelo original.

O ponto que torna a notícia relevante para quem constrói produto é a combinação de tamanho e qualidade. A Gradium mediu em dezembro de 2026 e informa que o Phonon 13M comete menos erros que o Phonon 31M de outubro nas frases difíceis da empresa (1,83% contra 2,08% de word error rate) e foi preferido a ele no teste cego de naturalidade em 89 das 152 comparações diretas. Ou seja, o modelo menor não é apresentado como uma versão degradada: é apresentado como melhor resultado em dois eixos, ocupando uma fração do espaço.

- Abril de 2026 — a Gradium anuncia o Phonon e passa seis meses construindo com parceiros e usuários antecipados.
- 20 de outubro de 2026 — abertura do Phonon 31M, que já rodava em celular, laptop, computador de placa única e aba de navegador.
- 5 de novembro de 2026 — post de contexto do lançamento informa que o Phonon foi baixado mais de 200.000 vezes nas duas primeiras semanas.
- 10 de dezembro de 2026 — o blog da Gradium traz o anúncio de que o Phonon TTS fala 15 idiomas.
- 15 de dezembro de 2026 — chegada dos três modelos pequenos: 4.5M, 6.8M e 13M.

Fonte: <https://huggingface.co/blog/phonon-small>

## Por que isso importa

Quase toda voz de inteligência artificial mora na nuvem: cada frase escrita faz uma ida e volta até um servidor para voltar como áudio. Isso obriga o produto a ter conexão, a pagar infraestrutura por chamada e a mandar para fora um texto que pode ser privado. Rodar o modelo no aparelho remove as três coisas ao mesmo tempo — e é por isso que o tamanho do arquivo é o gargalo histórico. Um modelo de fala grande demais não entra num relógio, num brinquedo, numa placa de desenvolvimento nem num celular antigo.

O muro clássico tinha duas saídas ruins: encolher o modelo e perder qualidade, ou manter a qualidade e perder o aparelho. A Gradium diz ter atacado o problema pelo lado do componente que converte o código interno em som, o codec, em vez de cortar a parte que entende o texto. O argumento do anúncio é que, uma vez resolvido o tamanho, o hardware disponível vira o servidor: o microcontrolador que já está dentro de um wearable, o carro, a aba do navegador.

Para quem trabalha com produto de IA, a consequência prática é de arquitetura e de custo. Sem servidor no meio, não há indisponibilidade de API nem conta mensal proporcional ao volume de fala gerada; a conta comercial, quando existe, é cobrada pelo número de usuários. E a resposta ao usuário deixa de depender de sinal: o anúncio cita explicitamente uso em túnel, estacionamento subterrâneo e estrada rural sem cobertura, no trabalho da empresa com a FORVIA dentro do carro.

Fonte: <https://huggingface.co/blog/phonon-small>

## Os três modelos e o que vem em cada repositório

Os números nos nomes — 4.5M, 6.8M e 13M — contam apenas a rede principal, o modelo que lê o texto e produz o código de áudio. Eles não incluem o descodificador que transforma esse código em som, e essa distinção muda a conta de espaço: o Phonon 4.5M completo, com codec, fecha em 7,2M de parâmetros. A página do modelo na Hub lista 7,17M de parâmetros para o repositório do 4.5M, exatamente o valor com codec incluído.

Cada repositório traz quatro arquivos: config.json (a configuração), model.safetensors (os pesos em precisão cheia), model.q8.gguf (a versão comprimida em 8 bits, que é a que reduz o download) e tokenizer.json (a tabela que converte texto em números). O Phonon 6.8M e o 13M carregam ainda a voz nativa em default-voice.safetensors, usada quando nenhum nome de voz é informado. Todos rodam no mesmo runtime e têm o mesmo layout de arquivo, então trocar de modelo é trocar o identificador do repositório.

O peso que o usuário realmente baixa depende da escolha de precisão. Em q8, os três ocupam 11,5 MB, 14,6 MB e 22,1 MB; em precisão cheia, 21,9 MB, 26,2 MB e 39,3 MB. A saída é mono, em 24 kHz, e o áudio começa a ser entregue enquanto ainda está sendo gerado.

- Phonon 4.5M com nove vozes embutidas nos pesos — repositório gradium/phonon-4.5m-en-9voices, 11,5 MB em q8 e 21,9 MB em precisão cheia, inglês, licença CC BY-NC 4.0.
- Phonon 6.8M — repositório gradium/phonon-6.8m-en, 14,6 MB em q8 e 26,2 MB em precisão cheia, inglês, voz nativa mais vozes desenhadas ou clonadas no Gradium Studio, CC BY-NC 4.0.
- Phonon 13M — repositório gradium/phonon-13m-en, 22,1 MB em q8 e 39,3 MB em precisão cheia, inglês, mesma regra de voz do 6.8M, CC BY-NC 4.0.
- A família Phonon listada nas páginas do modelo tem ainda o phonon-31m-en, com 64,5 MB em q8 e licença Apache 2.0, e o phonon-40m em 15 idiomas, com 74,6 MB em q8, cada um sob CC BY-NC 4.0.
- Todo runtime nomeia o modelo com o prefixo hf://, e o identificador vai junto na linha de comando.

```
uvx ptts --model hf://gradium/phonon-4.5m-en-9voices --lang en --quant q8 \
"Hello from Phonon." -o speech.wav
```

Fonte: <https://huggingface.co/gradium/phonon-4.5m-en-9voices>

## Como o texto vira voz — e por que o arquivo encolheu

O Phonon usa um transformer causal como espinha. Ele lê texto bruto por um tokenizador SentencePiece, gera um vetor latente para cada quadro de 80 ms de áudio e entrega esses latentes a uma cabeça de flow matching, que produz o código de fala; um descodificador do codec Mimi transforma esse código no som que você ouve. Latente é o nome que se dá ao valor interno que resume um pedaço de áudio: aqui ele funciona como os tokens funcionam num modelo de linguagem, entrando, saindo e servindo de alvo no treino.

Flow matching é o detalhe que a própria empresa marca como diferente das técnicas usadas por outros sistemas de fala: em vez de prever o áudio pronto, o modelo parte de ruído e vai esculpindo a voz até a forma final. Essa linha vem do Pocket TTS e da pesquisa em modelos contínuos de linguagem de áudio, com trabalho recente de miniaturização citado no anúncio.

O corte de tamanho veio de dois lugares. Primeiro, menos camadas e camadas mais estreitas na espinha, destiladas a partir de um Phonon maior que serve de professor — o modelo pequeno aprende a imitar o grande, o que economiza parâmetros sem recomeçar o treino do zero. Segundo, e principal, o codec: ele caiu de 10,3M parâmetros no lançamento de outubro para 2,7M, quase 4 vezes menor, e os três modelos novos carregam um descodificador desse tamanho, sendo que o 6.8M e o 13M compartilham o mesmo. É por isso que um modelo com nome de 4,5 milhões de parâmetros fecha o pacote completo em 7,2 milhões.

Um dado que ajuda a entender o resultado: a voz não é uma gravação dentro do arquivo, é um tensor de latentes do falante, carregado à parte. Isso significa que trocar de voz não exige trocar de modelo, e que o mesmo pacote pequeno pode atender muitas vozes. A Gradium conta também que o treino foi inicialmente instável do ponto de vista numérico e exigiu vários ajustes para chegar à qualidade nos cinco idiomas da linha principal.

Fonte: <https://huggingface.co/blog/phonon-small>

## As vozes: nove fixas, desenho por texto e clonagem

Os três modelos divergem justamente na parte que mais afeta o produto: a voz. O Phonon 4.5M é o único com vozes fixas, nove embutidas dentro dos pesos — o arquivo já traz o treino pronto e não aceita arquivo de voz nem clonagem. As nove são Tilly (padrão), Reuben, Sterling, Russell, Toby, Harper, Marlowe, Brooklyn e Freya, e a escolha é feita pelo nome: --voice Harper na linha de comando ou voice="Harper" em Python, recurso que exige o runtime ptts 0.9.0 ou mais recente.

O Phonon 6.8M e o 13M funcionam ao contrário: vêm com uma voz nativa para sair funcionando e aceitam qualquer outra. A Gradium Studio permite desenhar uma voz a partir de uma descrição escrita em texto (por exemplo, um locutor de rádio) ou clonar uma voz a partir de uma gravação curta. Depois, a voz é baixada como arquivo e continua rodando no aparelho, sem depender do serviço que a criou. As páginas do modelo informam ainda um catálogo com cerca de 100 vozes em gradium/phonon-voices para uso no runtime.

A comparação com o 4.5M é uma escolha de projeto: quem precisa de vozes fixas, previsíveis e com zero dependência externa fica no menor; quem precisa da identidade vocal do produto fica no 6.8M ou no 13M. A empresa afirma, com ressalva explícita, que nenhum outro modelo tão pequeno permite escolher a própria voz com tanta flexibilidade — a formulação dela é “as far as we know”.

Há uma regra que a empresa deixa escrita e que vale para qualquer implementação: clonar voz pede consentimento da pessoa falante. O material de uso responsável orienta a não usar o Phonon para imitar alguém real, nem para enganar o ouvinte sobre quem está falando, e a avisar quando a fala for sintética nos contextos em que isso importa.

- Phonon 4.5M: só as nove vozes embutidas, sem arquivo de voz e sem clonagem.
- Phonon 6.8M e 13M: voz nativa inclusa, mais vozes desenhadas ou clonadas no Gradium Studio e o catálogo de cerca de 100 vozes da Gradium.
- Desenho de voz nasce de uma descrição em texto; clonagem nasce de uma gravação curta, com consentimento do falante.
- A voz baixada roda no aparelho: ela não volta a depender da nuvem depois de descarregada.

Fonte: <https://huggingface.co/blog/phonon-small>

## Precisão: o menor errou menos nas frases difíceis

A Gradium montou um conjunto próprio de frases difíceis — números, datas, moedas, abreviações e nomes próprios, o tipo de texto que derruba fala sintética em atendimento e notificação — e mediu ali o word error rate em dezembro de 2026. Word error rate é a taxa de palavra errada: a parcela do que saiu em áudio que não bate com o texto de entrada. Número menor é melhor, porque significa menos palavra errada.

No recorte publicado, o Phonon 13M ficou em 1,83% e o Phonon 31M de outubro, maior, ficou em 2,08%. A leitura correta é estreita: dois modelos da mesma empresa, no mesmo conjunto de frases, na mesma medição de dezembro de 2026. Não é uma comparação entre fabricantes nem uma prova de que menor seja sempre mais preciso.

A medição foi feita em dois conjuntos: as frases difíceis publicadas pela própria Gradium e o conjunto em inglês do Seed-TTS, com cada modelo lendo na sua voz padrão. As 20 frases do teste de naturalidade e o conjunto de frases difíceis estão públicos — o de frases difíceis está no Hugging Face como gradium/tts-hard-sentences-202610 —, o que permite repetir a medição em vez de aceitar o número de confiança.

O detalhe mais importante para usar bem esse dado: quem julgou a transcrição foi um modelo de linguagem, não uma transcrição humana. Um juiz automático tende a ser consistente e barato, mas carrega o viés dele, e a própria empresa apresenta o resultado na primeira pessoa, como medição interna.

Fonte: <https://huggingface.co/gradium/tts-hard-sentences-202610>

## Naturalidade: o teste cego e a mesa de comparação

Naturalidade não se mede por erro de palavra, e a Gradium usou o método mais direto: teste cego pareado, em que a pessoa ouve duas vozes lendo o mesmo conteúdo e escolhe qual soa mais humana. Cada modelo enfrentou todos os outros — os três novos, o Phonon 31M já lançado, o Kokoro de 82M e o Magpie de 357M — em 20 frases em inglês, com 2.851 votos no total, entre 60 e 160 votos por par. Os Phonon falaram nas suas nove vozes; Kokoro e Magpie responderam nas vozes próprias, pareadas por gênero.

O resultado foi consolidado em Elo, o mesmo tipo de pontuação de confronto direto usada em ranking de jogos, com 1500 como média e ajuste por Bradley-Terry. O Phonon 13M fechou em 1563 contra 1512 do Phonon 31M, vencendo 89 das 152 comparações diretas. Diferença pequena em Elo pode parecer ruído, mas aqui ela vem de uma maioria de vitórias no confronto direto, com tamanho de amostra informado.

Três cuidados com esse número: ele mede preferência de ouvinte, não acerto de leitura; os pares de voz do Kokoro foram escolhidos por semelhança de gênero, o que é uma decisão da empresa; e o resultado não é comparável com a tabela de velocidade nem com o word error rate, porque cada teste tem seu próprio conjunto de frases e sua própria métrica.

Nos trechos de áudio divulgados contra o Kokoro, o Phonon 4.5M falou pela voz Russell (“Could you tell me where the nearest pharmacy is, please?”), o 6.8M pela voz Toby (“You're right to be annoyed, that's the third window we've missed. No vague estimate this time.”) e o 13M pela voz Reuben (“I'm sorry, the claim was denied. Let me take a look at it myself before you do anything.”). As três frases são casos de atendimento, com números, prazos e recusa — exatamente o terreno das frases difíceis.

Fonte: <https://huggingface.co/blog/phonon-small>

## Velocidade: tempo real e primeiro som, aparelho por aparelho

A régua aqui tem duas pontas. A primeira é o fator de tempo real (RTF), quantas vezes mais rápido que o tempo real o modelo gera áudio: 1x leva o mesmo tempo do arquivo, e 175x significa que um segundo de cálculo produz 175 segundos de fala — quanto maior, mais folga sobra. A segunda é o TTFA, time to first audio, o intervalo em milissegundos até o primeiro pedaço de som poder tocar; é o número que faz uma conversa parecer ao vivo.

Um RTF alto não serve de nada se o ouvinte esperar 2 segundos para ouvir a primeira sílaba, e um TTFA baixo não salva um modelo que não acompanha a fala contínua. Por isso as duas medidas vêm juntas, sempre em par. E elas mudam com o backend: a mesma placa pode ser testada em CPU, em GPU e no chip de rede neural.

Todos os valores abaixo vêm da tabela do anúncio e são medições da própria Gradium, em dezembro de 2026. A coluna mais lenta é o chão da lista: um Raspberry Pi 5 com um único núcleo chegou a 8,5x e 24 ms com o Phonon 13M — ainda acima do tempo real, mas é o piso de uma placa pequena, e o comportamento no seu hardware pode cair para baixo desse nível.

- Mac M5 Pro, CPU 1 núcleo com KleidiAI: 93,5x / 1 ms no 4.5M, 88,5x / 1 ms no 6.8M, 82,0x / 2 ms no 13M.
- Mac M5 Pro, WebGPU: 288x / 2 ms no 4.5M, 267x / 2 ms no 6.8M, 238x / 2 ms no 13M.
- iPhone 16 Pro, Core ML na ANE: 86,2x / 4 ms no 4.5M, 81,5x / 4 ms no 6.8M, 77,3x / 6 ms no 13M.
- Placa L4, CUDA: 127x / 4 ms no 4.5M, 120x / 4 ms no 6.8M, 114x / 4 ms no 13M.
- Placa VENTUNO Q, NPU: 35,6x / 6 ms no 4.5M, 34,8x / 6 ms no 6.8M, 30,5x / 7 ms no 13M.
- Pi 5, CPU 1 núcleo: 9,6x / 12 ms no 4.5M, 9,2x / 16 ms no 6.8M, 8,5x / 24 ms no 13M.
- Em todos os aparelhos da tabela o 4.5M é o mais rápido: os três modelos novos ficam atrás dele em velocidade, o que torna o 4.5M a escolha quando folga de tempo importa mais que a voz.

Fonte: <https://huggingface.co/blog/phonon-small>

## Idiomas e o lugar no Open TTS Leaderboard

O Open TTS Leaderboard do Hugging Face reúne e compara modelos de fala abertos num só lugar: numa Hub com mais de 9.000 modelos de TTS, ele avalia inteligibilidade (o word error rate do que saiu), velocidade (o inverso do fator de tempo real e o tempo até o primeiro áudio) e naturalidade, com UTMOS em inglês e KOMOS em coreano. São 23 idiomas cobertos, com vozes fixas e clonagem de voz avaliadas separadamente e uma métrica extra de semelhança de falante na clonagem.

No post de lançamento do Phonon, a Gradium informa que o modelo ficou em primeiro em inteligibilidade no alemão e no espanhol e no top três em todo idioma avaliado, ao lado de modelos até 100 vezes maiores, e que lidera o teste de streaming em CPU no tempo até o primeiro áudio. No post de dezembro, ela afirma que os três modelos novos entram entre os 10 primeiros do ranking, sobretudo em clonagem de voz, sendo uma fração do tamanho dos modelos em volta.

Segure o recorte: o resultado de alemão e espanhol é do Phonon lançado em outubro, que fala inglês, francês, alemão, espanhol e português, e não dos três modelos novos, que são só de inglês. Já a colocação entre os 10 primeiros do Open TTS Leaderboard é o que a empresa diz sobre os pequenos. É uma diferença que muda a decisão de quem precisa de idioma fora do inglês.

O ranking tem ainda uma aba de escuta, em que a pessoa compara saídas lado a lado e vota nas que preferir. Para conferir a colocação de um modelo, ouvir é mais útil do que ler número: as métricas automáticas e a percepção humana nem sempre andam juntas.

Fonte: <https://huggingface.co/blog/phonon-tts>

## Licença e custo: o contrato de uso

Os três modelos novos estão no Hugging Face Hub sob CC BY-NC 4.0, que libera uso gratuito para pesquisa e para o que não é comercial e não permite uso comercial. Isso vale para pesos, tokenizador e vozes do repositório; o runtime é um projeto separado, licenciado MIT OR Apache-2.0. Na linha Phonon, o único com uso comercial aberto é o phonon-31m-en, em Apache 2.0.

Quando a venda entra, o modelo de cobrança muda de eixo: a conta é pelo número de usuários do produto, não pelo volume de fala gerada. Para dimensionar custo, isso significa que uma aplicação que fala muito com poucos usuários tem outra curva de despesa de uma aplicação que fala pouco com muita gente — e é o cadastro de usuários que precisa estar correto, não a contagem de caracteres.

A empresa trata os pesos abertos como ponto de partida e mantém modelos pagos treinados sob medida, o que inclui vozes próprias embutidas, qualidade ajustada no vocabulário do cliente, idiomas de entrega e tamanho e velocidade casados com o hardware, do microcontrolador ao computador de bordo. É assim que ela trabalha com a FORVIA, parceira de design do Phonon no carro, em assistentes de cabine, avisos de navegação e vozes de marca, com a voz rodando inteiramente dentro do veículo e as conversas da cabine ficando no carro.

Antes de assinar qualquer coisa, separe as três camadas que têm licenças diferentes: o peso do modelo, o tokenizador e as vozes (CC BY-NC 4.0 nos três novos), o runtime (MIT OR Apache-2.0) e o arquivo de voz baixado do estúdio. Confundir as três é o erro mais comum em projeto de voz no aparelho.

- Phonon 4.5M, 6.8M e 13M: CC BY-NC 4.0, gratuito para pesquisa e uso não comercial.
- Phonon 31M: Apache 2.0, permite uso comercial.
- Runtime ptts: projeto separado, MIT OR Apache-2.0.
- Uso comercial dos modelos não comerciais: cobrança por número de usuários, não por volume de fala gerada.
- Modelos sob medida para produto: treino pago com a Gradium, como no trabalho com a FORVIA.

Fonte: <https://huggingface.co/blog/phonon-small>

## Onde o runtime roda: Python, navegador, Swift, Android e C

O motor por trás dos três modelos é o ptts, framework de inferência criado para rodar bem em muitos aparelhos. Ele cobre mais de 10 backends: CPU em Intel, Arm e WebAssembly; GPU em CUDA, Vulkan, Metal e WebGPU; e NPU em Apple Core ML e Snapdragon. As integrações publicadas cobrem Python, navegador, iPhone, iPad e Mac por Core ML, Android (com prévia de NPU Snapdragon), Rust e C/C++, além de servidor com API compatível com OpenAI em Docker, streaming por WebSocket e voz para Home Assistant.

Existe uma divisão de papéis que vale entender antes de escolher a porta de entrada. O ptts roda um único fluxo de fala no dispositivo — é o caminho para o produto que fala com o usuário na hora. O 🤗 Transformers, que recebe o Phonon a partir da versão 5.21 como implementação de referência em PyTorch, mira throughput em GPU, com geração em lote e torch.compile de grafo inteiro, o caso de quem precisa sintetizardatasets de fala em escala.

No aparelho, o motor toca uma fala por vez. Volume grande de geração fica com a GPU do servidor, em lote. Planejar os dois cenários separadamente evita a armadilha comum de testar latência interativa num servidor de lote, ou montar um lote pesado dentro de um celular.

A integração em Transformers foi construída pela equipe do Hugging Face e estava disponível desde o primeiro dia do lançamento de outubro. A comunidade já mexeu em cima do modelo: há uma conversão ExecuTorch rodando o Phonon na GPU do visitante direto no navegador, o Micdrop leva o modelo para aplicações Node.js e há páginas de demonstração construídas sobre ele, como o smallest-s2s.

```
pip install ptts
import ptts
tts = ptts.TTS("hf://gradium/phonon-4.5m-en-9voices", lang="en", quant="q8")
tts.save("speech.wav", "Hello from Phonon.")
```

Fonte: <https://github.com/gradium-ai/xn-ptts>

## Os números que resumem o anúncio

![Downloads em MB: 11,5 no 4.5M q8, 22,1 no 13M q8 e 39,3 em precisão cheia.](figuras/12-os-numeros-que-resumem-o-anuncio.png)

_Downloads em MB: 11,5 no 4.5M q8, 22,1 no 13M q8 e 39,3 em precisão cheia._

- 11,5 MB é o download do Phonon 4.5M comprimido em q8: é o menor pacote da família e o número que cabe em microcontrolador.
- 22,1 MB é o download do Phonon 13M em q8; em precisão cheia o pacote vai a 39,3 MB, quase o dobro.
- Mais de 5 vezes é o quanto o menor download é mais leve que o do Phonon 31M original, aberto em 20 de outubro.
- 2,7M contra 10,3M de parâmetros é o codec novo contra o de outubro, quase 4 vezes menor; os três modelos usam descodificador desse tamanho.
- 7,2M é o total de parâmetros do Phonon 4.5M contando o codec — mais que o nome do modelo sugere, porque o nome só conta a rede principal.
- 1,83% é o word error rate do Phonon 13M nas frases difíceis da Gradium, medido em dezembro de 2026; 2,08% é o do Phonon 31M no mesmo teste.
- 89 de 152 é o placar do confronto direto em naturalidade entre o 13M e o 31M; Elo 1563 contra 1512, com 1500 como média do ranking.
- 2.851 votos, 60 a 160 por par de áudio, 20 frases em inglês formam a amostra do teste cego de naturalidade.
- 288x / 2 ms é o pico da lista, no navegador com WebGPU, e é o argumento para quem quer voz sem instalar nada.
- 8,5x / 24 ms é o pior resultado da tabela, no Pi 5 com um núcleo usando o Phonon 13M: ainda acima do tempo real, mas o piso da lista.
- 82M e 357M são os parâmetros de Kokoro e Magpie, os rivais na mesa de comparação: o 13M enfrenta modelos até dezenas de vezes maiores.
- 24 kHz em áudio mono é a taxa de saída, e 80 ms é a duração de cada quadro de latente gerado pelo modelo.
- 15 idiomas é o que a tabela da família mostra para o phonon-40m, cada versão com 74,6 MB em q8; os três modelos novos são só de inglês.

Fonte: <https://huggingface.co/blog/phonon-small>

## Prompt pronto para o agente de código

O anúncio publica um prompt para colar no seu agente de programação. Ele é útil porque já contém as três coisas que um agente costuma errar sozinho: o endereço do runtime, os três identificadores de modelo com o que cada um oferece e a primeira linha de comando de validação, com a instrução de verificar o áudio e reportar tamanho, fator de tempo real e tempo até o primeiro áudio no seu aparelho.

Depois de colar, acompanhe dois pontos. O primeiro é o idioma: os três modelos novos falam inglês, e o parâmetro lang é o que seleciona como números, símbolos e datas são normalizados antes da síntese. O segundo é o resultado da medição que o agente devolve: compare com a tabela do anúncio e anote o backend usado, porque CPU, GPU e NPU dão números diferentes no mesmo hardware.

```
Set up Phonon from https://github.com/gradium-ai/xn-ptts (latest release). Use gradium/phonon-4.5m-en-9voices (9 built-in voices), gradium/phonon-6.8m-en or gradium/phonon-13m-en (custom voices). First run: uvx ptts --lang en --model hf://gradium/phonon-13m-en "This is Phonon, Gradium's on-device text-to-speech model." -o out.wav Verify the audio file and tell me how to play it. Then follow the README to integrate Phonon into my stack and report the model size, real-time factor and time to first audio on my device.
```

Fonte: <https://huggingface.co/blog/phonon-small>

## O que muda para você

Imagine que você tem um aparelho que hoje só apita ou empilha notificação: um alerta de sistema, uma peça do estoque que acabou, uma cobrança atrasada. A barreira para transformar esse bipe em fala nunca foi a ideia, foi o peso do arquivo e a dependência de rede. Com um pacote de 11,5 MB, a voz passa a caber no hardware que já está instalado, e o aviso falado funciona no mesmo aparelho, sem chamar servidor.

Imagine um segundo caso: um atendente que precisa dizer número de protocolo, data e valor. É o terreno das frases difíceis, números, datas, moedas, abreviações e nomes, onde a fala sintética costuma tropeçar. O dado que sustenta a aposta aqui é o 1,83% de word error rate do Phonon 13M no conjunto da Gradium, mas ele só vale depois de repetir a medição com o seu vocabulário. Protocolo interno, nome de produto e sigla de sistema não estavam no teste publicado.

Os lançamentos que a Gradium mostra do Phonon original dão o mapa do que o padrão on-device permite demonstrar: num Apple Watch com o Wi-Fi desligado, a voz guia passo a passo o preparo de um café; num iPhone sem sinal, ela conta repetições durante o treino; num jogo de ficção científica, a fala sai da máquina do próprio jogador. Em todos, o que se testa é a ausência de rede, não a qualidade da conexão.

Para quem só queria ouvir antes de decidir, o caminho mais curto é o teste de uma linha: o comando baixa o modelo, escreve um arquivo de áudio e devolve a frase que você digitou. A partir daí a decisão vira medida, não opinião, e você escolhe o tamanho de modelo pelo que sobra no seu aparelho.

Fonte: <https://huggingface.co/blog/phonon-tts>

## O que fazer hoje

Os passos abaixo partem de um aparelho com Python disponível, porque o ponto de entrada é o uv, o instalador de pacotes Python que baixa e executa o pacote sem que você monte ambiente. A primeira linha já resolve o teste principal: baixar o modelo e produzir áudio.

1. Rode a linha de comando abaixo no terminal. Resultado esperado: o utilitário baixa o Phonon 13M do Hugging Face, gera o arquivo out.wav e termina sem erro.
2. Abra o out.wav em qualquer tocador de áudio. Resultado esperado: uma fala em inglês, mono, a 24 kHz, dizendo a frase que estava no comando.
3. Troque apenas o identificador do modelo para comparar os três tamanhos: use hf://gradium/phonon-6.8m-en ou hf://gradium/phonon-4.5m-en-9voices no lugar do 13M. Resultado esperado: o mesmo formato de saída, com download de 14,6 MB ou 11,5 MB em q8.
4. No 4.5M, escolha uma voz pelo nome, acrescentando --voice Harper. Resultado esperado: a mesma frase dita por outra das nove vozes embutidas; se o nome for ignorado, atualize o runtime ptts para a 0.9.0 ou mais recente.
5. Meça as duas variáveis no seu hardware: o fator de tempo real (quantas vezes mais rápido que o áudio) e o tempo até o primeiro áudio em milissegundos. Resultado esperado: dois números comparáveis com a tabela do anúncio, que traz 93,5x / 1 ms no Mac M5 Pro de um núcleo, 288x / 2 ms no navegador com WebGPU, 86,2x / 4 ms no iPhone 16 Pro e 8,5x / 24 ms no Pi 5 de um núcleo.
6. Escolha a porta de integração pelo tipo de uso: uma fala por vez no aparelho, com o ptts, ou geração em lote na GPU, com o 🤗 Transformers a partir da versão 5.21. Resultado esperado: o caminho certo para latência interativa e para volume, sem trocar de modelo.
7. Se o projeto precisa da voz da marca, desenhe uma voz por descrição em texto ou clone de uma gravação curta no Gradium Studio e baixe o arquivo para o modelo, com consentimento de quem fala. Resultado esperado: a voz passa a rodar no aparelho junto com o modelo.
8. Feche o teste com um caso real e chato: um alerta que hoje só apita. Resultado esperado: você sabe o tamanho final do pacote no seu alvo e o tempo que sobra antes de o som começar.

```
uvx ptts --lang en --model hf://gradium/phonon-13m-en "This is Phonon, Gradium's on-device text-to-speech model." -o out.wav
```

Fonte: <https://huggingface.co/blog/phonon-small>

## O que conferir

O primeiro filtro é de procedência: os números de precisão, naturalidade e a colocação no ranking vêm de testes da própria Gradium, apresentados na primeira pessoa no anúncio — “on our hard sentences” e “in our blind listening test”. Isso não anula o resultado, mas significa que não há laboratório independente por trás dele, e que a comparação de que nenhum outro modelo tão pequeno dá tanta flexibilidade de voz vem com a ressalva da própria empresa, “as far as we know”.

O segundo filtro é de idioma. Os três modelos novos são só de inglês. Texto em outra língua é lido com pronúncia errada, e a normalização de números, moeda, datas e e-mails depende de acertar o parâmetro lang no idioma do texto. Fora do inglês, o caminho listado na família é o phonon-40m em cada idioma ou o phonon-31m-en, que também é apenas inglês.

O terceiro filtro é de licença e de arquitetura de custo. CC BY-NC 4.0 não permite uso comercial, e a saída comercial se desenha por número de usuários, não por volume de fala. Projete o cadastro de usuários desde o início, porque é ele que vira a fatura.

O quarto filtro é de comportamento do texto longo: entradas muito grandes são divididas em frases e faladas uma após outra, e a prosódia não atravessa o texto inteiro. Se a sua aplicação lê páginas, a naturalidade percebida cai em relação ao trecho curto do teste.

Há ainda uma armadilha de versão no caminho do 🤗 Transformers: o descodificador de áudio dos modelos pequenos depende de uma mudança no repositório do Transformers que ainda pode não estar em versão publicada. Nesse caso, a instrução oficial é instalar o Transformers direto do código-fonte. E, no uso, valem as regras de responsabilidade da empresa: nada de imitar pessoa real, nada de enganar o ouvinte sobre quem fala, clonagem só com consentimento e aviso quando a fala sintética importar para quem ouve.

- Confira se o número que você vai citar é de teste da Gradium em dezembro de 2026, não de avaliação independente.
- Confira se o resultado que você está usando é do Phonon 13M ou do 4.5M: a tabela de velocidade e o teste de frases difíceis não medem a mesma coisa no mesmo modelo.
- Confira o identificador de repositório: o anúncio chama o maior de gradium/phonon-13m-en, e a página do modelo usa o nome phonon-13.3m, com hf://gradium/phonon-13.3m-en; teste qual dos dois resolve na sua versão do runtime.
- Confira o idioma do texto contra o valor de lang antes de avaliar pronúncia de números, moeda e data.
- Confira se o pacote que você mede é o q8 (11,5 MB, 14,6 MB, 22,1 MB) ou o de precisão cheia (21,9 MB, 26,2 MB, 39,3 MB): os dois são chamados de mesmo modelo.
- Confira se o ptts é 0.9.0 ou mais recente antes de chamar voz pelo nome.
- Confira o orçamento de memória do seu alvo contra o pior caso da tabela, 8,5x e 24 ms no Pi 5 de um núcleo, e não contra o melhor.
- Reproduza a medição: o conjunto de frases difíceis está publicado como gradium/tts-hard-sentences-202610.

```
pip install -U git+https://github.com/huggingface/transformers
```

Fonte: <https://huggingface.co/blog/phonon-small>

## Glossário

- Texto para fala (TTS): sistema que recebe uma frase escrita e devolve áudio.
- Parâmetro: valor numérico treinado do modelo; é o que os nomes 4.5M, 6.8M e 13M contam, e o que define o espaço ocupado.
- q8 (quantização em 8 bits): compressão que reduz o tamanho do arquivo de pesos, ao custo da precisão numérica original.
- Codec de áudio: componente que compacta o áudio em código pequeno e, na saída, devolve som; aqui é a parte que encolheu de 10,3M para 2,7M de parâmetros.
- Mimi: codec cuja variante de descodificador é usada para transformar os latentes do Phonon em áudio.
- Latente: vetor interno que resume um trecho de áudio; no Phonon ele é gerado a cada quadro de 80 ms.
- Flow matching: técnica de geração que parte de ruído e vai esculpindo o sinal de áudio até o resultado final.
- Transformer causal: rede que gera o resultado passo a passo, usando o que já produziu como entrada do próximo passo.
- SentencePiece: tokenizador que converte texto bruto em unidades numéricas para o modelo.
- Word error rate (WER): taxa de palavra errada, a parcela da saída que não bate com o texto de entrada; menor é melhor.
- Frases difíceis: conjunto de teste da Gradium com números, datas, moedas, abreviações e nomes próprios.
- Inteligibilidade: quanto o ouvinte entende do que foi dito.
- Elo: pontuação de confronto direto, como num ranking de jogo, com 1500 como média e ajuste por Bradley-Terry.
- Teste cego pareado: método em que a pessoa ouve duas saídas sem saber qual é qual e escolhe a preferida.
- RTF (fator de tempo real): quantas vezes mais rápido que o tempo real o modelo gera áudio; 1x leva o mesmo tempo do arquivo.
- TTFA (tempo até o primeiro áudio): intervalo, em milissegundos, até o primeiro som poder tocar.
- Streaming de áudio: entregar e tocar o áudio enquanto ele ainda está sendo gerado.
- CPU, GPU, NPU: processador geral, processador gráfico e o setor do chip feito para rede neural (ANE é a rede neural do Apple).
- KleidiAI, Core ML, CUDA, WebGPU, Vulkan, Metal: backends de execução otimizados para CPU em Arm, para o ecossistema Apple e para GPU em diferentes plataformas.
- uv e uvx: o uv é o instalador de pacotes Python; uvx executa o comando do pacote sem instalação prévia.
- ptts: o runtime de inferência da Gradium para o Phonon, com mais de 10 backends.
- Voice design e voice cloning: criar uma voz por descrição em texto ou replicar uma voz a partir de gravação curta.
- CC BY-NC 4.0: licença que autoriza uso gratuito com atribuição apenas para fins não comerciais.
- Apache 2.0: licença aberta que permite uso comercial.
- Microcontrolador: chip embutido em relógio, brinquedo e equipamento, com pouca memória.
- Computador de placa única: placa de desenvolvimento como o Raspberry Pi.

## Para onde ir depois

Depois de rodar o primeiro áudio, o próximo passo é sair do exemplo e entrar no seu caso: escolher um alerta ou uma mensagem recorrente do seu produto, colocar o modelo dentro dele e medir tamanho final, fator de tempo real e tempo até o primeiro áudio no aparelho alvo. A decisão entre 4.5M, 6.8M e 13M se resolve com esses três números, não com o tamanho do arquivo.

Para ler direto na origem, o post do anúncio traz a tabela de desempenho, o método dos testes cegos e o prompt de agente; as páginas de cada modelo trazem a lista de arquivos, o catálogo de vozes e as limitações; e o README do runtime é o caminho das integrações por plataforma.

- Leia o anúncio dos três modelos pequenos em https://huggingface.co/blog/phonon-small.
- Leia o post de contexto do lançamento do Phonon em https://huggingface.co/blog/phonon-tts.
- Abra as páginas dos modelos: https://huggingface.co/gradium/phonon-4.5m-en-9voices, https://huggingface.co/gradium/phonon-6.8m-en e https://huggingface.co/gradium/phonon-13m-en.
- Siga as integrações de Python, navegador, Swift, Android e C no README em https://github.com/gradium-ai/xn-ptts.
- Reproduza a medição de precisão com o conjunto publicado em https://huggingface.co/gradium/tts-hard-sentences-202610.
- Consulte o catálogo de vozes da Gradium em gradium/phonon-voices e teste trocar voz pelo nome com o runtime 0.9.0 ou mais recente.
- Compare as saídas no Open TTS Leaderboard do Hugging Face e use a aba de escuta para ouvir lado a lado antes de confiar nas métricas.
- Pratique o conjunto de frases difíceis com números, datas, moedas, abreviações e nomes do seu domínio e anote onde a pronúncia quebra.
- Olhe o que a comunidade construiu sobre o modelo: a conversão ExecuTorch rodando no navegador, o Micdrop para Node.js e páginas de demonstração como o smallest-s2s.
- Se o alvo é fora do inglês, estude a família phonon-40m nos 15 idiomas listados e o phonon-31m-en, este último em Apache 2.0.

## Além do vídeo

- Downloads do último mês registrados nas páginas dos modelos: 1.304 no 4.5M, 458 no 6.8M e 1.122 no 13M.
- As páginas do modelo listam 7,17M de parâmetros no 4.5M, 9,51M no 6.8M e 16M no 13M, com tipos de tensor F32 e BF16.
- Cada voz fixa do 4.5M tem um código interno de voz (voice_name), como 4rdlkbxRv4m3UQTW.ba7a5a45@300 para Tilly, usável também com --condition voice_name=VALUE e no pacote de navegador via conditions: { voice_name: VALUE }.
- As nove vozes do 4.5M têm gênero informado: Tilly, Harper, Marlowe, Brooklyn e Freya como femininas; Reuben, Sterling, Russell e Toby como masculinas.
- O catálogo de amostras de áudio do 4.5M traz uma frase por voz, escolhida como a vitória mais clara de cada uma no teste cego.
- O phonon-40m aparece em versões separadas por idioma: inglês, francês, alemão, espanhol, português, árabe, holandês, finlandês, hindi, italiano, japonês, coreano, norueguês, polonês e sueco, além de uma variante multilíngue, todas com 74,6 MB em q8 sob CC BY-NC 4.0.
- O Phonon original foi aberto em dois tamanhos, cerca de 65 MB e 75 MB, com mais de 100 vozes embutidas e suporte a cinco idiomas.
- O runtime expõe servidor com API compatível com OpenAI em Docker, streaming sobre WebSocket, engine de voz do sistema no Android para TalkBack e o pacote ptts no PyPI, no npm como phonon-tts e no crates.io.
- As demos do lançamento de outubro incluem o robô Lamp, da Autonomous, falando caracterizado, um jogo de dinossauro offline que vira programa de rádio e a leitura de Proust página por página.
- A linhagem de pesquisa citada no anúncio passa pelos Continuous Audio Language Models do Kyutai e pelo trabalho de miniaturização citado como Orsini, 2026.
- O Open TTS Leaderboard mede naturalidade com UTMOS em inglês e KOMOS em coreano, além de semelhança de falante no teste de clonagem de voz.
- A integração em Transformers trata o Phonon como modelo modular, com cerca de 200 linhas descrevendo apenas o que difere do Pocket TTS, e o pacote de voz viaja como um chat template junto do checkpoint.
