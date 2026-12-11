# Oito DGX Spark na mesa rodam um modelo de 753B

_2026-12-11 · noticia_

Esta apostila explica o anúncio da NVIDIA sobre clusters de oito nós de DGX Spark, com 1 TB de memória unificada, e o que ele permite fazer: rodar modelos grandes localmente, acelerar a geração de respostas, treinar modelos pequenos do zero e rotear pedidos entre modelos. Você vai entender por que a memória é o primeiro limite, como o número de nós e a topologia (anel ou switch) mudam a velocidade e o que cada tipo de trabalho pede. Ao final, saberá ler os números publicados com o recorte certo e escolher a topologia pelo que o cluster vai executar.

## O fato

No GTC Berlin, a NVIDIA anunciou suporte oficial a clusters de oito nós de DGX Spark. Com oito máquinas ligadas, a memória unificada do conjunto chega a 1 TB. O anúncio foi publicado no blog técnico da NVIDIA em 22 de outubro de 2026, com dados de benchmark para inferência, orquestração de vários modelos e treino.

A DGX Spark é o computador compacto de mesa da NVIDIA, feito para desenvolvimento de IA local. Cada unidade tem 128 GB de memória unificada. Ligadas em grupo, as máquinas passam a trabalhar como um cluster, e a memória de todas fica disponível para o modelo que roda sobre elas.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Por que isso importa

Um modelo de linguagem é, em grande parte, um conjunto enorme de números chamados parâmetros. Para responder, ele precisa ter esses números carregados na memória. Modelos de centenas de bilhões de parâmetros exigem centenas de gigabytes, bem mais do que um computador comum oferece. Por isso, o primeiro gargalo para rodar um modelo grande localmente é a memória, antes mesmo da velocidade.

Quando um modelo não cabe em uma máquina, a saída é dividi-lo entre várias. Cada máquina guarda uma parte, e elas precisam trocar dados durante a execução. Essa troca é o que torna um cluster diferente de uma máquina só: ganha-se memória, mas surge um custo de comunicação. Quase todo o restante da apostila gira em torno desse equilíbrio entre memória, comunicação e velocidade.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Memória: de 128 GB a 1 TB

Uma DGX Spark tem 128 GB de memória unificada. Com quatro nós, o total é de 512 GB. Com oito nós, chega a 1 TB. Essa capacidade abriu a porta para uma classe de modelos que antes não iniciava em um sistema de quatro nós. O exemplo citado pela NVIDIA é o GLM 5.3 completo, de 753 bilhões de parâmetros, do Z.ai.

Segundo a NVIDIA, o checkpoint completo do GLM 5.3 roda sobre o cluster de 8 x 128 GB. A NVIDIA também indica que o modelo tem cerca de 470 GB em NVFP4, formato que guarda os números com menos bits e, por isso, ocupa menos memória. Na prática, o ganho do cluster de oito nós é de capacidade: ele deixa de ser um limite para o tamanho do modelo que você consegue carregar.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## GLM 5.3 Flash: cerca de 80 tokens por segundo

Um token é um pedaço de texto, como uma palavra ou parte dela, que o modelo gera a cada passo. A velocidade de geração se mede em tokens por segundo (TPS). Com cerca de 80 TPS, a resposta aparece em ritmo que permite usar o modelo de forma interativa, em desenvolvimento local.

Esse número veio de um teste com o GLM 5.3 Flash, uma versão mais leve do GLM 5.3, rodando em um cluster de oito nós. A NVIDIA descreve o teste como um exemplo inicial, e não como medição do modelo completo. O número serve para entender o que o cluster consegue entregar, mas não deve ser transferido para outro modelo ou outra configuração.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Prefill e decode: as duas fases da resposta

Gerar uma resposta tem duas fases. No prefill, o modelo lê o texto de entrada inteiro. No decode, ele escreve a resposta token por token. Os benchmarks da NVIDIA medem as duas, e elas respondem a perguntas diferentes: o prefill mostra a rapidez para processar o que você envia; o decode mostra a fluidez com que a resposta aparece.

O decode é a fase que mais sofre com a comunicação entre máquinas, porque cada token novo depende de dados trocados entre os nós. Por isso, a NVIDIA acompanha o decode com atenção ao aumentar o número de nós.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Decode sobe com o número de nós

O teste de escala usou o Qwen3.8-27B no formato NVFP4, sem decodificação especulativa, do nó único até oito nós. Em um nó, o decode entregou cerca de 12 tokens por segundo. Em oito nós, com a topologia de switch e o backend RoCEnante, chegou a 52,58. Mais máquinas, portanto, significam mais velocidade de resposta, além de mais memória.

A mesma tabela mostra que a topologia importa. Com oito nós em anel físico, o decode foi de 40,11. A escolha da topologia muda o resultado, e o número de 52 só vale para a configuração de switch com o backend.

- 1 nó: prefill 2.635 TPS, decode 11,86 TPS (escala 1,00x no decode).
- 2 nós, conexão direta: prefill 3.285 TPS, decode 21,71 TPS (escala 1,838x).
- 4 nós, anel físico: prefill 4.446 TPS, decode 32,82 TPS (escala 2,77x).
- 4 nós, switch com RoCEnante: prefill 4.556 TPS, decode 36,34 TPS (escala 3,06x).
- 8 nós, anel físico: prefill 4.962 TPS, decode 40,11 TPS (escala 3,38x).
- 8 nós, switch com RoCEnante: prefill 5.105 TPS, decode 52,58 TPS (escala 4,43x).

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## O backend RoCEnante: menos etapas de comunicação

Na inferência em paralelismo de tensores, parte relevante do tempo é gasta em operações coletivas, como o all-reduce, em que as máquinas combinam resultados parciais. A forma usual de fazer isso é o anel, em que os dados passam de vizinho em vizinho em várias rodadas. O RoCEnante, backend otimizado para DGX Spark, faz o caminho inverso: cada nó envia sua entrada para todos os outros em uma troca direta (all-to-all) e soma os valores localmente, com um único kernel de GPU coordenando a troca.

O ganho vem de menos etapas de comunicação, o que ajuda com mensagens pequenas, baixa concorrência e poucas máquinas. O custo é mais tráfego: cada nó envia a entrada completa a todos os pares. Com muitas máquinas ou muita concorrência, esse tráfego pesa mais, e a NVIDIA indica que o NCCL tende a ser melhor nesses casos. O backend só se aplica a topologias com switch e, se o teste de inicialização falhar, volta para o NCCL de forma transparente.

- Escala de decode com oito nós: 4,43x com RoCEnante, contra 3,05x sem ele, segundo a NVIDIA, o que representa melhora de 45% na eficiência de escala.
- Com quatro nós, em NVFP4, a NVIDIA informa cerca de 5% a mais em prefill e 21% a mais em decode.
- Com oito nós, no modelo não quantizado, a NVIDIA informa cerca de 18% a mais em decode.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Topologia: anel ou switch

Topologia é a forma como as máquinas estão ligadas. No anel direto, cada DGX Spark se liga à vizinha, sem switch. Esse arranjo reduz o custo e simplifica a montagem, e a NVIDIA o aponta como opção atraente para entusiastas e pequenas implantações. Em quatro nós, o NCCL usa algoritmos baseados em anel por padrão para a comunicação de paralelismo de tensores, o que combina com o fluxo de tráfego desse arranjo.

Com oito nós, o anel também atende um modelo só espalhado por todas as máquinas, com bom desempenho de decode. Mas o anel não consegue representar a divisão do cluster em grupos independentes, como dois grupos de quatro. Para isso, e para padrões em que todas as máquinas precisam conversar entre si, como os baseados em MPI, o switch é necessário. O backend RoCEnante também exige switch.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Orquestração com NeMo Switchyard

![Um classificador leve envia cada pedido ao grupo de modelo adequado.](figuras/09-orquestracao-com-nemo-switchyard.png)

_Um classificador leve envia cada pedido ao grupo de modelo adequado._

Nem todo pedido precisa do modelo maior. O NeMo Switchyard, da NVIDIA, usa um classificador leve que examina cada pedido (ou sessão) e o envia ao grupo de modelos adequado, com um balanceador de carga distribuindo o tráfego entre as réplicas. A ideia é reservar o modelo grande para os casos difíceis e atender os simples com um modelo pequeno e rápido.

No protótipo da NVIDIA, o MiniCPM5 2B, da OpenBMB, fez a classificação e atendeu as tarefas simples, enquanto o Qwen3.8 Flash Next atendeu as complexas. Como esse arranjo divide os oito nós em grupos independentes, o Switchyard roda sobre um cluster com switch, que dá a conectividade de qualquer máquina para qualquer outra. A política de roteamento é um arquivo YAML simples, e a NVIDIA oferece uma política de exemplo como ponto de partida.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Qualidade e vazão no roteamento

No benchmark de uso de ferramentas com 92 casos, incluindo os difíceis, a configuração roteada fez 91 de 100 pontos, o mesmo resultado da configuração só com o Qwen. Ou seja, a qualidade se manteve enquanto parte do tráfego foi para o modelo menor.

A vazão é o número de pedidos que o cluster atende ao mesmo tempo. Como o MiniCPM atende, por réplica, uma ordem de grandeza mais pedidos por segundo que o Qwen, desviar parte do tráfego para ele eleva o teto de vazão do cluster. Os ganhos dependem da divisão do tráfego: com metade dos pedidos indo ao Qwen, a NVIDIA mede cerca de 1,5x sobre a linha de base só com Qwen; com um quarto indo ao Qwen e o restante ao MiniCPM, cerca de 3,0x.

- Alocação do teste: três réplicas do Qwen com dois nós cada e duas réplicas do MiniCPM com um nó cada, nos oito nós.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Treino do zero escala quase linear

Treinar é diferente de inferir. No treino, cada nó guarda uma cópia completa do modelo. Assim, a única comunicação entre máquinas é a sincronização dos gradientes, que são os ajustes calculados a cada passo, feita uma vez por passo. Como a troca é pequena em relação ao trabalho de cada nó, o treino escala quase na mesma proporção do número de máquinas.

A NVIDIA testou um modelo nanochat, de cerca de 896,5 milhões de parâmetros, com 20 camadas de transformador e dimensão oculta de 1.280. Com oito nós, o treino ficou 7,79 vezes mais rápido que em um nó, com eficiência de escala de 97,4%.

- 1 nó: 8.741 TPS de treino (1,00x; 100,0%).
- 2 nós: 17.202 TPS (1,97x; 98,4%).
- 4 nós: 33.640 TPS (3,85x; 96,2%).
- 8 nós: 68.079 TPS (7,79x; 97,4%).
- Configuração do teste: lote global de 524.288 tokens por passo, com 32 sequências por microlote em cada GPU.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Os números

Cada número abaixo vale para a configuração em que foi medido. Leia sempre a unidade, o que ele é comparado e o modelo usado.

- 1 TB: memória unificada somada com oito nós de 128 GB. Significa capacidade para carregar modelos grandes, não velocidade.
- 80 TPS: geração do GLM 5.3 Flash em oito nós. É um exemplo inicial do modelo menor da família, não do GLM 5.3 completo.
- 12 para 52,58 TPS: decode do Qwen3.8-27B (NVFP4) de um nó para oito nós, com switch e RoCEnante. Com oito nós em anel físico, o decode foi de 40,11 TPS.
- 4,43x contra 3,05x: escala de decode em oito nós com e sem RoCEnante, medida em relação a um nó.
- 91 de 100: resultado do roteamento no benchmark de uso de ferramentas de 92 casos, igual ao do Qwen sozinho.
- 1,5x e 3,0x: ganhos de vazão do roteamento, cada um para uma divisão específica de tráfego.
- 7,79x com 97,4%: aceleração e eficiência do treino do nanochat em oito nós, em relação a um nó.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## O que muda para você

Exemplo: imagine que você tem quatro DGX Spark e quer rodar um único modelo espalhado por elas. Pelo que a NVIDIA mostra, o anel direto é uma escolha de menor custo e simples de montar, e atende esse uso. Agora imagine que você quer dividir as quatro em dois grupos de duas, cada um com um modelo diferente. Nesse caso, o anel não expressa essa divisão e o switch passa a ser necessário.

Exemplo: imagine uma aplicação que recebe perguntas simples e complexas. Em vez de mandar tudo ao modelo grande, um classificador envia as simples a um modelo pequeno, como no teste do Switchyard. A escolha da topologia e da divisão de tráfego define quanto você ganha em vazão e se a qualidade se mantém.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## O que fazer hoje

1. monte um cluster de dois nós seguindo o guia de rede da NVIDIA, que parte de uma configuração de dois nós e cresce a partir dela. Resultado esperado: as duas DGX Spark passam a trabalhar como um conjunto para cargas distribuídas.
2. depois do cluster de dois nós, amplie para mais máquinas conforme o guia de conexão de várias DGX Spark para cargas distribuídas. Resultado esperado: o cluster cresce em número de nós, com mais memória disponível para o modelo.
3. sirva um LLM com vLLM sobre as DGX Spark do cluster, usando a documentação de inferência distribuída indicada pela NVIDIA. Resultado esperado: o modelo responde a pedidos a partir do cluster, e não de uma máquina só.
4. revise o guia de compatibilidade de modelos e os recursos de orquestração do Switchyard antes de escolher o modelo e o roteamento. Resultado esperado: você sabe quais modelos o cluster suporta e como dividir os pedidos entre eles.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## O que conferir

Antes de confiar em um número, confira a configuração dele: modelo, formato (NVFP4 ou não quantizado), topologia, número de nós e concorrência. Os resultados de decode citados aqui são do Qwen3.8-27B sem decodificação especulativa; o teste do GLM 5.3 completo usa MTP3. Não transfira um número de uma configuração para outra.

Confira também a topologia. O backend RoCEnante só existe em clusters com switch e só traz o ganho medido nessa condição. Em anel direto, o decode de oito nós foi menor. O switch é obrigatório para dividir o cluster e para padrões em que todas as máquinas precisam conversar entre si.

O roteamento do Switchyard foi testado em um protótipo, com uma divisão de tráfego específica. O ganho de 3,0x vale quando um quarto das requisições vai ao Qwen. Com metade indo ao Qwen, o ganho medido foi de cerca de 1,5x.

Por fim, a escala de decode é relativa a um único nó no mesmo formato, e não a outra máquina ou a outro modelo. A escala de treino é medida no nanochat, e não se generaliza automaticamente para modelos grandes.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Glossário

- Token: pedaço de texto, como uma palavra ou parte dela, que o modelo lê ou gera.
- TPS (tokens por segundo): quantos tokens o sistema processa ou gera em um segundo.
- Parâmetro: número interno do modelo, ajustado no treino e usado para responder.
- Memória unificada: memória compartilhada entre processador e placa de vídeo na mesma máquina.
- Nó: cada máquina dentro de um cluster.
- Cluster: conjunto de máquinas ligadas para trabalhar como um sistema.
- Prefill: fase em que o modelo lê a entrada inteira antes de responder.
- Decode: fase em que o modelo escreve a resposta, token por token.
- Paralelismo de tensores: divisão de um modelo entre máquinas, em que cada uma guarda parte dele.
- All-reduce: operação em que as máquinas combinam resultados parciais e distribuem o total.
- NCCL: biblioteca de comunicação coletiva da NVIDIA, padrão para as operações entre GPUs.
- Switch: equipamento que conecta as máquinas diretamente entre si.
- Anel: ligação direta em que cada máquina se conecta à vizinha, sem switch.
- NVFP4: formato numérico que guarda os valores com menos bits, reduzindo o uso de memória.
- Gradiente: ajuste calculado a cada passo do treino para melhorar o modelo.
- Roteamento: envio de cada pedido ao modelo mais adequado para ele.
- Vazão: quantidade de pedidos atendidos pelo sistema ao mesmo tempo ou por unidade de tempo.
- MoE (mistura de especialistas): arquitetura em que só parte dos parâmetros é usada em cada token.

## Para onde ir depois

- Leia o artigo completo da NVIDIA, que traz as tabelas e a descrição de cada teste.
- Estude o guia de rede para cluster de DGX Spark antes de montar o primeiro cluster.
- Explore a documentação de vLLM sobre inferência distribuída em DGX Spark.
- Consulte o guia de compatibilidade de modelos antes de escolher o modelo do seu cluster.
- Pratique com dois nós, meça o decode e compare com a topologia de anel e de switch.

Fonte: <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>

## Além do vídeo

- Tabela de desempenho do GLM 5.3 completo em cluster de oito nós: prefill de 1.600 TPS total e decode de 31, 51 e 67 TPS total em concorrência 1, 4 e 8.
- Suporte a clusters de oito nós no NVIDIA Sync, com o Cluster Assistant, previsto para o fim do ano.
- Ganho de decode de 2 nós com conexão direta: 21,71 TPS, escala de 1,838x.
- Número de cerca de 470 GB do GLM 5.3 em NVFP4 já citado, mas sem a comparação direta com a capacidade de quatro nós.
- Código de treino do nanochat disponível no GitHub da NVIDIA, para reproduzir o experimento.
- Política de roteamento de exemplo em YAML fornecida pela NVIDIA, sem o conteúdo do arquivo.
- Observação de que o NCCL permanece o padrão suportado e a melhor escolha conforme o cluster cresce em tamanho e concorrência.
