# Modelo de 1B supera o DiffusionGemma-26B em tokens por segundo

_2026-12-10 · noticia_

Esta apostila explica o Basil-1B, um modelo de linguagem de difusão com 1 bilhão de parâmetros, feito para matemática e código e treinado do zero pela Rhine AI Lab, da Universidade de Basel. Você vai entender a diferença entre gerar texto palavra por palavra e gerar em blocos por difusão, e por que isso dá velocidade. Vai ler os números de velocidade e de acerto com o recorte certo, incluindo onde o modelo perde para outros. Ao final, sabe rodar o modelo numa GPU compatível, conferir se a execução funcionou e reconhecer os limites antes de confiar nele.

## O fato

A Rhine AI Lab, da Universidade de Basel, publicou o Basil-1B, um modelo de linguagem de difusão com 1 bilhão de parâmetros voltado para matemática e código. Segundo a página oficial do modelo no Hugging Face, ele gera 1.185 tokens por segundo em uma única GPU H200, na configuração recomendada pelos autores, com média de 49,71% de acerto nos testes de matemática e código.

O modelo foi treinado do zero, com cerca de 89 bilhões de tokens e cerca de 1.900 horas de GPU, sem partir de pesos de outro modelo pré-treinado. Os autores dizem que ele não gera palavra por palavra como a maioria dos modelos de linguagem que as pessoas usam, e essa diferença explica boa parte da velocidade.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Por que isso importa

Quem programa com ajuda de um assistente de IA conhece a espera. Você pede uma função, fica olhando o cursor preencher a resposta e perde o fio do raciocínio. Modelos grandes costumam entregar respostas de melhor qualidade cobrando esse tempo. Um modelo pequeno que responde rápido, rodando numa única GPU, muda o uso do dia a dia, porque você consegue testar mais ideias no mesmo intervalo.

Para entender a velocidade do Basil-1B, ajuda saber como a maioria dos modelos gera texto. Os modelos autorregressivos escrevem um token por vez, e cada token depende dos anteriores. Um token, na prática, é um pedaço de palavra, número ou símbolo. Já os modelos de difusão de linguagem partem de uma sequência de posições ainda sem conteúdo definido e vão refinando várias posições ao mesmo tempo. Quando esse refino rende vários tokens por passada, a geração fica mais rápida. O preço é que a qualidade depende de como o refino é feito, e é isso que os autores tentam controlar.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Como a difusão em blocos gera texto

![Cada bloco começa aleatório, é refinado em paralelo e depois guardado em cache.](figuras/03-como-a-difusao-em-blocos-gera-texto.png)

_Cada bloco começa aleatório, é refinado em paralelo e depois guardado em cache._

O Basil-1B usa uma forma chamada difusão em blocos, com blocos de 32 posições. Em vez de gerar a resposta inteira de uma vez ou um token por vez, o modelo trabalha bloco por bloco. Para cada bloco, ele começa com tokens aleatórios e refina todas as 32 posições em paralelo, em vários passos. Quando o bloco fica pronto, ele é guardado em cache e não muda mais. O bloco seguinte começa a ser refinado a partir daí.

Esse arranjo é o que permite rendimento de vários tokens por passada. Como as posições de um bloco são refinadas juntas, o modelo pode fechar mais de uma posição de uma vez quando o resultado está estável. Como os blocos anteriores ficam fixos, o trabalho já feito não se repete. A consequência para você é que a velocidade vem do paralelismo dentro de cada bloco, e não de um atalho que pule etapas de raciocínio.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Profundidade em loop: o mesmo bloco reaproveitado

![Três partes: prelúdio de 2 blocos, núcleo de 5 reaproveitado e coda de 7 blocos.](figuras/04-profundidade-em-loop-o-mesmo-bloco-reapr.png)

_Três partes: prelúdio de 2 blocos, núcleo de 5 reaproveitado e coda de 7 blocos._

Em vez de empilhar camadas diferentes do começo ao fim, o Basil-1B organiza o modelo em três partes: um prelúdio de 2 blocos, um núcleo de 5 blocos e uma coda de 7 blocos. O núcleo é reaproveitado várias vezes. Na fase de treino ele roda de 1 a 4 vezes, e na execução roda 4 vezes. Assim, cada passada do modelo percorre 29 blocos, mas o modelo tem apenas 14 blocos físicos de pesos.

Isso ajuda a entender por que um modelo de 1 bilhão de parâmetros consegue fazer um trabalho que, em outro desenho, exigiria mais pesos. A profundidade vem do reaproveitamento, e não do tamanho do arquivo. Para você, o efeito prático é que o tamanho do modelo na memória não reflete todo o cálculo feito a cada passada.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Velocidade sem perder muito acerto

Rápido só serve se o resultado continua certo. No ponto de configuração que os autores recomendam, o Basil-1B tem média de 49,71% nos testes de matemática e código, com 1.185 tokens por segundo em FP8 numa H200. Esse ponto usa a chamada decodificação gated_of com a opção de passos livres, e é ele que o comando de inicialização usa por padrão na documentação.

A versão sem perda, chamada lossless, roda a 749 tokens por segundo e tem média de 49,97%. Ou seja, quem prioriza velocidade troca um pouco de acerto por tempo, e quem prioriza a média mais alta pode escolher a versão sem perda. Vale notar que o recorte é esse: média nos quatro testes, com FP8 e bs=1.

Fonte: <https://github.com/Rhine-AI-Lab/basil>

## Comparação com outros modelos de difusão

![Velocidade medida pelos autores entre modelos de difusão; o Basil-1B lidera.](figuras/06-comparacao-com-outros-modelos-de-difusao.png)

_Velocidade medida pelos autores entre modelos de difusão; o Basil-1B lidera._

Na comparação de velocidade, a página do modelo afirma que o Basil-1B é mais rápido que todos os outros modelos de difusão medidos pelos autores. O mais próximo é o DiffusionGemma-26B, com 1.171 tokens por segundo. Ele tem 26 bilhões de parâmetros, cerca de vinte e seis vezes mais que o Basil-1B. Os demais modelos de difusão listados ficam abaixo, como LLaDA-2.1-mini com 840 tokens por segundo, Uno-0.9B com 519 e Dream-7B com 96.

Esse dado vale como velocidade medida pelos autores, com o mesmo arcabouço de teste. Ele não diz que o Basil-1B é o mais preciso de todos. Na própria página, os modelos Qwen3-1.7B, DeepSeek-R1-1.5B, MobileLLM-R1.5-950M, Uno-0.9B e os modelos de difusão de 4 a 26 bilhões de parâmetros aparecem como mais precisos, e esses foram treinados com pelo menos 110 vezes mais dados.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Quando um rascunho auxiliar ganha em velocidade

Nem sempre o Basil-1B é o mais rápido. O Llama-3.2-1B, um modelo autorregressivo, combinado com o EAGLE-3 chegou a 1.924 tokens por segundo. O EAGLE-3 é um modelo de rascunho auxiliar: ele chuta, com antecedência, os próximos tokens, e o modelo principal confere esses chutes em lote. Quando os chutes estão certos, o modelo principal avança mais rápido.

O preço apareceu no acerto. Nessa combinação, a média do Llama-3.2-1B com EAGLE-3 foi de 36,5%. Ou seja, mais velocidade, nesse caso, custou bem mais acerto do que a diferença que o Basil-1B tem para outros modelos. Por isso, velocidade isolada não diz qual modelo é melhor para o seu uso. Compare sempre velocidade e acerto juntos.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Onde o modelo rende pouco

O acerto do Basil-1B vale para matemática e código. Fora desses domínios, ele sabe pouco. No teste GPQA-Diamond, de perguntas difíceis de ciência, o modelo marcou entre 26% e 31%, um pouco acima do acaso, que seria 25%. Então, não use o modelo como referência para perguntas gerais de ciência, direito, medicina ou escrita.

Além do domínio, há três limites práticos. O modelo foi treinado só com texto em inglês. A página diz que ainda não houve avaliação de segurança. E a decodificação não é determinística entre layouts de lote, porque o ruído inicial de cada bloco depende da ordem do lote. Por isso, os autores recomendam relatar resultados em várias sementes.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Como foi treinado

O treino começou com um pré-treino de uma passagem por 43 bilhões de tokens de textos sintéticos de matemática, texto da web e código, a partir de fontes NVIDIA Nemotron. Depois veio um ajuste supervisionado com uma mistura de 26 fontes de raciocínio, incluindo exemplos com modo de pensamento e sem pensamento. Em seguida, foram treinados adaptadores LoRA-128 sobre 40.400 soluções verificadas, e esses adaptadores foram médios em um único modelo.

A etapa de aprendizado por reforço usou especialistas por domínio em paralelo, para matemática, código e ciência, com 280 passos de RL e cerca de 410 horas de GPU. Os especialistas foram unidos num modelo só pela técnica TSVM, de fusão ortogonal. Os autores informam ainda que o modelo tem 1.000.251.648 parâmetros e contexto de 4.096 tokens no pré-treino e de 16.384 no ajuste fino.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Os números

- 1.185 tokens por segundo: velocidade do ponto recomendado (gated_of, FP8, uma H200, um pedido por vez). Mede quantos tokens o modelo entrega por segundo nessa configuração, e não a velocidade de outro hardware.
- 49,71%: média de acerto nos quatro testes (GSM8K, MATH-500, MBPP e HumanEval, 2.483 perguntas no total) no ponto recomendado. É uma média simples dos quatro testes, então um teste específico pode ficar acima ou abaixo dela.
- 749 tokens por segundo com 49,97%: versão sem perda (lossless, FP8). Mais precisa que a recomendada por uma margem pequena e mais lenta.
- 1.459 tokens por segundo com 47,10%: variante Basil-1B-TSD no modo self_of. É a mais rápida das listadas, com acerto menor. Os números de cada variante valem só para a combinação de modelo, modo e precisão indicada.
- 1.171 tokens por segundo: DiffusionGemma-26B, o modelo de difusão mais próximo em velocidade. Serve de referência de velocidade, não de acerto.
- 1.924 tokens por segundo com 36,5%: Llama-3.2-1B com EAGLE-3. Mostra que velocidade alta pode vir com acerto baixo.
- 48,2%: acerto do Gemma-3-1B, com o qual o Basil-1B fica no mesmo nível segundo a página, após treino com pelo menos 22 vezes menos tokens.
- 26% a 31% no GPQA-Diamond: acerto em ciência difícil, perto do acaso (25%). Mostra o limite fora de matemática e código.
- Contexto de 4.096 tokens no pré-treino e 16.384 no ajuste fino: quantidade de texto que o modelo considera de uma vez.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Os dois checkpoints

Há dois checkpoints publicados. O Rhine-AI/basil-1b é o modelo base pós-treinado e a escolha padrão para uso geral. Ele tem a melhor precisão em FP8 sem perda, de 49,97% a 749 tokens por segundo, e o ponto equilibrado de 49,71% a 1.185 tokens por segundo.

O Rhine-AI/basil-1b-tsd é voltado para velocidade e para o pico de acerto em BF16. Ele foi treinado sobre o basil-1b com a técnica Temporal Self-Distillation, que faz o modelo ficar mais confiante já nas primeiras etapas de refino de cada bloco. A página informa um ganho de aceitação paralela de 11% a 17% nessa variante. Em FP8, ela chega a 1.318 a 1.459 tokens por segundo, com cerca de 1 ponto percentual de acerto a menos que o basil-1b. Em BF16, no modo prefix_eb, alcança 50,93% a 903 tokens por segundo, o maior acerto medido.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b-tsd>

## Modos de decodificação

O modo define como o modelo refina e aceita os blocos. Cada modo troca velocidade por acerto de um jeito diferente. Escolha o modo pelo que você precisa, e não só pelo tok/s. Os valores abaixo são os medidos pelos autores, com bs=1 numa H200 e os quatro testes completos.

- lossless (basil-1b, FP8): 49,97% a 749 tokens por segundo. Versão sem perda, mais precisa e mais lenta que o modo recomendado.
- gated_of (basil-1b, FP8): 49,71% a 1.185 tokens por segundo. É o ponto recomendado e o padrão da documentação.
- gated_of_nofree (basil-1b, FP8): 49,78% a 1.111 tokens por segundo. Variante sem passos livres do ponto recomendado.
- prefix_eb (basil-1b-tsd, BF16): 50,93% a 903 tokens por segundo. Maior acerto medido entre os pontos listados.
- gated_of (basil-1b-tsd, FP8): 48,68% a 1.318 tokens por segundo.
- self_of (basil-1b-tsd, FP8): 47,10% a 1.459 tokens por segundo. Mais rápido dos pontos listados, com acerto menor.
- dag_order: a documentação diz ser o modo mais rápido com garantia de saída idêntica à da decodificação de referência, em cerca de 807 tokens por segundo em FP8 e 691 em BF16.

Fonte: <https://github.com/Rhine-AI-Lab/basil>

## Processando vários pedidos ao mesmo tempo

Quando há vários pedidos, o modelo pode processá-los juntos em lote, chamado de processamento contínuo. O ganho total de tokens por segundo sobe com o tamanho do lote, mas cada pedido individual fica mais lento. Por isso, a conta certa depende de você atender uma pessoa de cada vez ou muitas ao mesmo tempo. Os números abaixo são de uma H200, com FP8 e BF16 do lm_head.

- bs = 1: 1.292 tokens por segundo no sistema, 1.292 por pedido, em FP8. Em BF16, 1.073.
- bs = 8: 7.261 tokens por segundo no sistema, 908 por pedido, em FP8. Em BF16, 6.457 e 807.
- bs = 32: 11.880 tokens por segundo no sistema, 371 por pedido, em FP8. Em BF16, 10.275 e 321.
- bs = 64: 13.460 tokens por segundo no sistema, 210 por pedido, em FP8. Em BF16, 11.283 e 176.

```
uv run basil-infer --ckpt Rhine-AI/basil-1b --batch-size 8 --batched-mode eb_t030 --precision fp8
```

Fonte: <https://github.com/Rhine-AI-Lab/basil>

## Usando pelo Python

Além da linha de comando, o pacote basil_infer pode ser chamado direto de um script Python. A função de carregamento baixa o checkpoint do Hugging Face sozinha na primeira vez. Depois, você cria o motor de geração com a precisão desejada e chama a função generate com o modo escolhido. O resultado traz o texto gerado e as estatísticas, incluindo a velocidade em tok/s.

```
from basil_infer import SigmaFastBlockEngine, generate, load_basil_checkpoint
inf = load_basil_checkpoint("Rhine-AI/basil-1b", device="cuda")
engine = SigmaFastBlockEngine(inf, max_seq=4864, buckets=(1, 4, 8, 12), precision="fp8")
text, stats = generate(engine, "Solve 3x^2 - 7x + 2 = 0.", mode="gated_of")
print(f"{stats.tps:.1f} tok/s\n{text}")
```

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## O que muda para você

Se você programa com ajuda de IA, o ganho do Basil-1B aparece em tarefas de matemática e código, onde ele foi treinado e medido. Em vez de esperar uma resposta longa para avaliar uma ideia, você tende a testar mais ideias no mesmo tempo. Mas a economia de tempo só vale quando a resposta está certa, então a checagem continua sendo sua.

Exemplo: imagine que você quer comparar três abordagens para resolver um problema de código. Com um modelo que responde rápido, você pede as três, lê as respostas e roda os testes de cada uma antes de escolher. A velocidade ajuda na comparação, mas o teste que decide é o seu. Para perguntas fora de matemática e código, o mesmo modelo não é a escolha indicada.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## O que fazer hoje

1. clone o repositório Basil do GitHub. Onde: no terminal, na pasta onde você guarda seus projetos. Resultado esperado: uma pasta chamada basil aparece no diretório atual.
2. entre na pasta e sincronize as dependências com uv. Onde: dentro da pasta basil. Resultado esperado: as dependências do projeto são instaladas, sem erro de instalação no terminal.
3. rode a inferência no ponto recomendado. Onde: dentro da pasta basil, com uma GPU H200 ou outra GPU Hopper ou Blackwell para FP8. Resultado esperado: o checkpoint Rhine-AI/basil-1b é baixado do Hugging Face na primeira execução e o modelo começa a responder.
4. confira se a execução está correta. Onde: na saída do terminal ou no print do script Python. Resultado esperado: aparece a velocidade em tok/s, junto do texto gerado. Se a velocidade estiver muito abaixo dos números de referência, verifique a GPU e a precisão antes de confiar nos resultados.
5. se a sua GPU não for Hopper ou Blackwell, troque a precisão para BF16. Onde: no mesmo comando, trocando a opção de precisão. Resultado esperado: a execução roda em qualquer GPU CUDA moderna, com a opção bf16, que é mais pesada e pode ser mais lenta.

```
git clone https://github.com/Rhine-AI-Lab/basil.git
cd basil
uv sync
uv run basil-infer --ckpt Rhine-AI/basil-1b --mode gated_of --precision fp8
```

Fonte: <https://github.com/Rhine-AI-Lab/basil>

## Outros modos de execução

Depois do ponto recomendado, você pode testar os outros modos com os mesmos comandos de base. Para a versão sem perda, troque o modo por lossless. Para o Basil-1B-TSD, troque o checkpoint e escolha o modo indicado na tabela de pontos de operação. Mantenha o registro de qual modo e qual precisão cada resultado usou, porque os números mudam com a combinação.

```
uv run basil-infer --ckpt Rhine-AI/basil-1b --mode lossless --precision fp8
uv run basil-infer --ckpt Rhine-AI/basil-1b-tsd --mode prefix_eb --precision bf16
uv run basil-infer --ckpt Rhine-AI/basil-1b-tsd --mode gated_of --precision fp8
uv run basil-infer --ckpt Rhine-AI/basil-1b-tsd --mode self_of --precision fp8
```

Fonte: <https://github.com/Rhine-AI-Lab/basil>

## O que conferir

- O acerto de 49,71% é uma média de quatro testes. Antes de usar o modelo em um caso seu, meça no seu problema, porque o domínio é estreito e a média pode não refletir o que você precisa.
- A velocidade depende de hardware, precisão, modo e tamanho do lote. Compare sempre com a mesma configuração, e não com a de outra pessoa.
- Os resultados variam entre execuções em lote. Como a decodificação não é determinística entre layouts de lote, rode os testes com várias sementes e compare as médias.
- Fora de matemática e código, o Basil-1B tem acerto perto do acaso em ciência difícil. Não o use como fonte para perguntas gerais.
- O modelo foi treinado só em inglês. Teste também no idioma que você vai usar, antes de confiar.
- A página informa que ainda não houve avaliação de segurança. Se for usar o modelo em produto ou com outras pessoas, trate a saída com revisão humana.
- Para FP8, a GPU precisa ser Hopper ou Blackwell (SM90+). Em outra GPU CUDA moderna, use BF16.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Glossário

- Parâmetro: cada peso numérico ajustado no treino. Um modelo de 1 bilhão de parâmetros tem 1 bilhão desses pesos.
- Token: pedaço de palavra, número ou símbolo que o modelo lê e escreve.
- Modelo autorregressivo: modelo que gera um token por vez, cada um dependendo dos anteriores.
- Modelo de difusão de linguagem: modelo que parte de posições sem conteúdo e as refina juntas, em passos.
- Bloco: grupo de posições refinadas em conjunto. No Basil-1B, cada bloco tem 32 posições.
- Cache: memória onde o modelo guarda blocos já fechados, para não recalculá-los.
- tok/s (tokens por segundo): quantos tokens o modelo entrega a cada segundo. Quanto maior, mais rápido, mas sempre leia junto com o acerto.
- BF16 e FP8: formas de guardar os números do modelo com mais ou menos precisão. FP8 é mais compacta e rápida, mas exige GPU Hopper ou Blackwell.
- GPU: placa de vídeo usada para cálculo pesado. A H200 é um modelo dessa linha.
- Lote (batch): conjunto de pedidos processados juntos para ganhar velocidade total.
- Decodificação especulativa: técnica em que um rascunho prevê tokens e o modelo principal confere. Quando o rascunho acerta, o processo avança mais rápido.
- Aprendizado por reforço (RL): treino em que o modelo ajusta seu comportamento pelo resultado de suas respostas.
- Checkpoint: arquivo com os pesos treinados de um modelo, pronto para uso.

## Para onde ir depois

- Rode o comando do ponto recomendado e anote seu tok/s e o texto gerado para um problema de matemática seu.
- Repita o mesmo teste pelo menos com algumas sementes e compare a média com a que você obteve.
- Compare o modo gated_of com o lossless no seu caso e veja se a troca de acerto por velocidade vale para o seu uso.
- Leia a página do modelo no Hugging Face para os detalhes dos checkpoints e da arquitetura: https://huggingface.co/Rhine-AI/basil-1b.
- Leia o repositório no GitHub para as opções completas de linha de comando: https://github.com/Rhine-AI-Lab/basil.
- Confira o checkpoint da variante TSD: https://huggingface.co/Rhine-AI/basil-1b-tsd.
- Leia os artigos dos métodos usados no treino: GDSD em https://arxiv.org/abs/2605.29398 e Temporal Self-Distillation em https://arxiv.org/abs/2609.15177.

Fonte: <https://huggingface.co/Rhine-AI/basil-1b>

## Além do vídeo

- Modo ancestral e Rolling Entropy Sampling (res), com seus comandos de linha de comando, do repositório oficial.
- Estrutura de pastas do repositório, com a função de cada arquivo de inferência.
- Detalhes do tokenizador: BPE em nível de byte, com 65.536 entradas e números de um dígito.
- Agradecimento: o trabalho teve apoio parcial de um financiamento de pesquisa da Macroscopic Ventures.
- Os números de pico de tok/s do Basil-1B-TSD em FP8 e a comparação completa de variantes, além dos pontos de operação listados.
