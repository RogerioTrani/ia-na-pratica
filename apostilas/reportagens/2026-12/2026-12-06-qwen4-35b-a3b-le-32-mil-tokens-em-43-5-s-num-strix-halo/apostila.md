# Qwen4-35B-A3B lê 32 mil tokens em 43,5 s num Strix Halo

_2026-12-06 · reportagem_

Esta apostila explica como o Qwen4-35B-A3B, um modelo open-weight de 35 bilhões de parâmetros com 3 bilhões ativos por token, leu 32 mil tokens em 43,5 segundos no AMD Strix Halo, contra 125,4 segundos do Qwen3.8 Flash-Next IQ3_S. Você vai entender por que um modelo menor pode ser mais rápido, o que são MoE, Engram e MTP, e por que o motor de inferência pesa tanto no resultado. Também vai ver os comandos para subir o servidor com llama.cpp na RTX 5090 e compilar para ROCm no Strix Halo. No fim, sabe medir o tempo de leitura a frio na sua própria máquina antes de trocar de motor ou de modelo.

## O fato

O Qwen4-35B-A3B saiu sob licença Apache 2.0, com quantizações dinâmicas de dia zero da Unsloth e guia completo de uso. No benchmark de Fabio Akita, rodado em duas máquinas caseiras, uma RTX 5090 e um AMD Strix Halo, o modelo ficou à frente dos anteriores em velocidade e em qualidade de código.

O ponto mais chamativo está no Strix Halo, a APU da AMD com 64 GB de VRAM e 31 GB de GTT. Ali, ler um prompt de 32 mil tokens a frio levou 43,5 segundos com o Qwen4-35B-A3B UD-IQ4_NL rodando no llama.cpp compilado com ROCm. O Qwen3.8 Flash-Next IQ3_S, rodando no Strata, levou 125,4 segundos para o mesmo tamanho de prompt. O Inkling 2 Mini, também no Strata, levou 51,1 segundos.

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## Por que isso importa

Quem roda modelo local num computador de consumo conhece um dilema. O modelo precisa caber na memória da placa de vídeo para ser rápido, e modelos grandes não cabem. Até agora, quem usava o Qwen3.8 Flash-Next, que tem cerca de 125 bilhões de parâmetros totais, dependia de motores especializados para manter parte dos pesos na memória do sistema sem perder muita velocidade. Isso aumenta a complexidade da instalação e o uso de RAM.

O tempo de leitura a frio, ou TTFT (time to first token) em prompts longos, é a medida que mais pesa para agentes de código. Antes do primeiro token da resposta, o modelo precisa processar todo o prompt. Em uma sessão com contexto de dezenas de milhares de tokens, uma espera de dois minutos quebra o fluxo de trabalho. Por isso o autor mede a leitura a frio separadamente da velocidade de geração.

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## Como o modelo é organizado

O nome Qwen4-35B-A3B diz a regra principal. O modelo tem 35 bilhões de parâmetros no total, mas só 3 bilhões são usados em cada token gerado. Essa arquitetura se chama MoE (mistura de especialistas). Em cada camada, uma parte da rede escolhe poucos especialistas para processar cada token. No Qwen4, são 256 especialistas, e 8 deles mais 1 compartilhado ficam ativos por token. Isso reduz o trabalho por token sem reduzir o tamanho total do conhecimento guardado nos pesos.

O modelo também tem uma tabela separada de 20 bilhões de parâmetros, chamada Engram ou tabela de N-gram Embedding, com 10 milhões de bigramas e trigramas na camada 2. Ela funciona como uma busca direta: para cada token de entrada, o modelo consulta a linha correspondente. Como é só uma consulta, essa tabela pode ficar mapeada na memória da CPU, ou até no SSD, sem ocupar a VRAM. Segundo a descrição do autor, isso libera a placa de vídeo para o resto do modelo.

A cabeça MTP (Multi-Token Prediction) tem cerca de 2 bilhões de parâmetros e já vem embutida no arquivo GGUF principal. Ela serve para a geração especulativa: propõe alguns tokens de uma vez, e o modelo valida. Quando a proposta é aceita, o servidor entrega mais de um token por passo. Na prática, o usuário não precisa baixar um arquivo de rascunho separado.

Fonte: <https://github.com/ggml-org/llama.cpp>

## Por que o llama.cpp dá conta sozinho

![Divisão do UD-IQ4_NL em dois shards: o primeiro vai para a VRAM e o segundo é mapeado pela](figuras/04-por-que-o-llama-cpp-da-conta-sozinho.png)

_Divisão do UD-IQ4_NL em dois shards: o primeiro vai para a VRAM e o segundo é mapeado pela_

Com a quantização UD-IQ4_NL, o arquivo tem 33,1 GB no total e fica dividido em dois shards. O primeiro, de 21,58 GB, carrega todos os pesos do MoE principal junto com a cabeça MTP direto na VRAM da RTX 5090, que tem 32 GB. O segundo, de 11,52 GB, guarda justamente o Engram, que é mapeado pela CPU com mmap. Segundo o autor, na RTX 5090 não houve offload de camadas do MoE para a RAM.

O cache KV também é pequeno. Das 40 camadas, 30 usam atenção linear Gated DeltaNet, que tem estado recorrente de tamanho fixo, e só 10 usam Sparse Attention com 2 cabeças KV. Por isso, com 131.072 tokens de contexto em q8_0, o cache consome menos de 1 GiB. Durante a bateria de testes, a memória de pico na placa ficou em 27.190 MiB, deixando 4,98 GiB livres para o desktop.

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## Strix Halo: a leitura de 32 mil tokens

![Tempo para ler um prompt de 32 mil tokens no Strix Halo, em segundos, por modelo.](figuras/05-strix-halo-a-leitura-de-32-mil-tokens.png)

_Tempo para ler um prompt de 32 mil tokens no Strix Halo, em segundos, por modelo._

No Strix Halo, a memória é unificada: a GPU integrada usa 64 GB de VRAM dedicada e mais 31 GB de GTT. Antes, cada opção tinha um defeito. O Inkling 2 Mini lia prompts de 32 mil tokens em 51,1 segundos, mas caía para 13,8 a 24,8 tokens por segundo na geração. O Qwen3.8 Flash-Next IQ3_S gerava entre 47 e 51 tokens por segundo, mas levava 125,4 segundos para ler o mesmo prompt. O Qwen3.8 UD-Q4_K_XL não coube na memória e travou a máquina.

O Qwen4-35B-A3B UD-IQ4_NL, no llama.cpp compilado com ROCm, ocupou 26,7 GiB dos 64 GiB de VRAM, deixando 37,6 GiB livres na GPU. Ele leu o prompt de 32 mil tokens em 43,5 segundos, com 974 tokens por segundo de prefill. Em turnos com cache, o primeiro token saiu em 0,25 segundo.

Atenção ao recorte: a comparação mistura modelo e motor. Os 125,4 segundos vêm do Qwen3.8 Flash-Next IQ3_S no Strata, e os 43,5 segundos vêm do Qwen4 no llama.cpp. O ganho é do conjunto modelo mais motor, e não só de um dos dois.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark/blob/main/docs/results.md>

## Os números

Os números abaixo vêm das tabelas do benchmark. Cada um vale só para a máquina, o motor e o teste indicados.

- Geração na RTX 5090, llama.cpp: 198 a 239 tokens por segundo. Mede a velocidade com que o modelo escreve a resposta, em tokens por segundo. Quanto maior, mais rápido aparece o texto na tela.
- Prefill de 32k na RTX 5090, llama.cpp: 8.300 tokens por segundo. Mede a velocidade de leitura do prompt. É ela que define a espera antes do primeiro token.
- TTFT de 32k a frio na RTX 5090, llama.cpp: 5,1 segundos. Com cache, o mesmo tipo de turno cai para 0,13 segundo. A diferença mostra o quanto o cache reaproveitado economiza em uma sessão de agente.
- Geração no Strix Halo, llama.cpp ROCm: 44,9 a 65,2 tokens por segundo, com cerca de 34 tokens por segundo com 101 mil tokens de contexto. Isso mostra que a velocidade cai com contexto longo, e não fica constante.
- TTFT de 32k a frio no Strix Halo: 43,5 segundos, contra 125,4 segundos do Qwen3.8 Flash-Next IQ3_S no Strata.
- Ganho da cabeça MTP no Strix Halo: 40,5% a mais na geração, com 62,9 tokens por segundo contra 44,8 sem o rascunho. O número mede só o efeito do MTP, com o resto igual.
- Qualidade no benchmark-v3 na RTX 5090: 99,9 de 100 em 18 tarefas de código multi-linguagem, com 16 de 18 tarefas em 100. O tempo total foi de 63,0 minutos e não houve timeout. O número mede o código entregue contra suítes de testes ocultas, e não a velocidade.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark/blob/main/docs/results.md>

## O que muda para você

Exemplo: você cola no agente um arquivo de 32 mil tokens com o código do projeto e pede uma análise. Com o Qwen3.8 Flash-Next IQ3_S no Strata, você espera mais de dois minutos antes de ver a primeira palavra. Com o Qwen4-35B-A3B no llama.cpp, no mesmo Strix Halo, a espera cai para 43,5 segundos. A diferença de quase 82 segundos se repete em cada prompt longo da sessão.

Se você usa uma RTX 5090, o caso é outro. Ali o modelo cabe inteiro na VRAM, e o ganho vem mais da velocidade de leitura e do cache do llama.cpp. O autor mediu 5,1 segundos de TTFT a frio e 0,13 segundo com cache, em turnos de 32 mil tokens.

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## Como subir o servidor na RTX 5090

O comando abaixo sobe o llama-server com o Qwen4-35B-A3B UD-IQ4_NL na RTX 5090. Antes de rodar, troque o caminho do arquivo pelo seu. O arquivo é o primeiro dos dois shards, e o segundo é carregado junto automaticamente.

1. Baixe os dois shards do quant UD-IQ4_NL no repositório da Unsloth no Hugging Face. Resultado esperado: os arquivos aparecem na pasta de modelos com os nomes -00001-of-00002 e -00002-of-00002.
2. Ajuste o caminho do parâmetro -m para o arquivo -00001-of-00002. Resultado esperado: o comando encontra o arquivo sem erro de caminho.
3. Confirme que o llama.cpp está compilado com CUDA. Resultado esperado: o servidor sobe e reporta a GPU na inicialização.
4. Rode o comando. Resultado esperado: o servidor passa a escutar em 127.0.0.1 na porta 18082.
5. Passe -np 1 explicitamente. Resultado esperado: os 131 mil tokens de contexto vão para uma única sessão, sem fatiar o contexto em slots paralelos.
6. Não envie reasoning_effort com o valor off sozinho no JSON, sem ajustar os parâmetros de amostragem do modo sem raciocínio. Resultado esperado: o servidor responde normalmente, sem o erro HTTP 500 do template Jinja.

```
llama-server \
-m /caminho/para/Qwen4-35B-A3B-UD-IQ4_NL-00001-of-00002.gguf \
--spec-type draft-mtp --spec-draft-n-max 2 \
-ngl 999 -fa on --jinja -np 1 \
-c 131072 -ctk q8_0 -ctv q8_0 \
--load-mode mmap --lazy-mode on -ot per_layer_token_embd = CPU \
--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 \
--host 127.0.0.1 --port 18082
```

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## Como compilar o llama.cpp para ROCm no Strix Halo

O ganho no Strix Halo depende de compilar o llama.cpp com ROCm, que faz a GPU integrada da AMD trabalhar no modelo. O alvo é gfx1151. O autor usou ROCm 7.2.1 e o llama.cpp mainline.

1. Instale o ROCm 7.2.1 na máquina. Resultado esperado: o sistema reconhece a GPU integrada da AMD.
2. Clone o repositório oficial do llama.cpp: https://github.com/ggml-org/llama.cpp. Resultado esperado: a pasta do projeto fica pronta para a compilação.
3. Configure a compilação com as opções abaixo. Resultado esperado: a configuração termina sem erro e aponta o alvo gfx1151.
4. Compile o projeto. Resultado esperado: o llama-server é gerado com suporte a HIP e roda na GPU da APU.

```
-DGGML_HIP=ON -DAMDGPU_TARGETS="gfx1151"
```

Fonte: <https://github.com/ggml-org/llama.cpp>

## Ajustes para rodar no Strix Halo

O autor recomenda algumas variáveis e opções específicas para a APU da AMD. Elas evitam travamentos de mapeamento GTT na memória unificada. Segundo ele, a troca do mmap por I/O direto é a parte que mais evita travamentos.

Defina as variáveis de ambiente antes de subir o servidor. Use -ctkd e -ctvd com q8_0 para o cache KV, e troque o mmap pela opção -lm dio. Esses ajustes valem para o gfx1151 e não substituem a compilação com ROCm.

```
HSA_OVERRIDE_GFX_VERSION=11.5.1
GGML_HIP_NO_VMM=1
-ctkd q8_0 -ctvd q8_0
-lm dio
```

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## llama.cpp ou Strata: o duelo de motores

O autor testou o Qwen4-35B-A3B em dois motores: o llama.cpp e o Strata v0.2.26, com o pacote Balanced.strata. Nas duas máquinas, o llama.cpp foi mais rápido em praticamente todas as medidas. Na RTX 5090, a leitura de 32 mil tokens ficou 2,9 vezes mais rápida, a geração 1,5 vez mais rápida e o teste de qualidade 2,6 vezes mais rápido. Na mesma placa, o resultado do Strata no benchmark de código foi de 98,7 em média.

Segundo a análise do autor, quatro fatores explicam a diferença. O primeiro é o cache de prefixo com rollback LCP. Quando o OpenCode dispara uma chamada paralela para gerar título ou compactar histórico, o Strata zera o cache e relê o contexto do zero. O llama.cpp reaproveita o cache sem reprocessamento completo. O segundo é a velocidade de leitura do prompt, com kernels mais rápidos no llama.cpp. O terceiro é o MTP funcionando no ROCm: o llama.cpp validou lotes especulativos, e o Strata emitiu um token por vez.

A conclusão do autor é específica para o caso medido. Em placas de 12 a 16 GB, o Strata tem papel próprio porque mantém especialistas frios na RAM, algo que o llama.cpp não faz da mesma forma com a divisão estática de camadas. Para sessões longas de agentes em GPUs de 24 GB ou mais, o llama.cpp foi o motor testado mais rápido.

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## Desempenho em código: o benchmark-v3

O benchmark-v3 roda 18 tarefas multi-linguagem, em Ruby, Go, Rust e Python, isoladas em bubblewrap sem rede. Cada tarefa tem um teto de 900 segundos e é corrigida por suítes adversariais ocultas. O Qwen4-35B-A3B fez 99,9 de 100, com 16 tarefas em 100. Nas tarefas em que outros modelos tropeçaram, ele acertou: em 07-security-safebox, fechou as brechas de sandbox que outros deixaram; em 08-perf-rangesum, terminou em 31 segundos.

O número também mostra o limite. Em 16-repo-order-service, o modelo passou 58 de 59 testes ocultos. Em 17-marketplace-app, passou 144 de 145. Os outros modelos do mesmo benchmark ficaram em 98,4 (Qwen3.8 Flash-Next IQ3_S no Basalt), 99,3 (Qwen3.8 em modo looped no Strata) e 94,3 (Inkling 2 Mini no Basalt). Os testes cobrem projetos pequenos com até cerca de 85 mil tokens de contexto. Contextos muito maiores e bases de código grandes não foram testados.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark/blob/main/docs/results.md>

## O que fazer hoje

![Três passos para medir a leitura a frio e com cache no seu próprio hardware.](figuras/13-o-que-fazer-hoje.png)

_Três passos para medir a leitura a frio e com cache no seu próprio hardware._

Antes de trocar de modelo ou de motor, meça o que importa para o seu uso. O autor recomenda começar pela leitura a frio, porque é ela que mais pesa numa sessão de agente.

1. Escolha um prompt de cerca de 32 mil tokens que você usa de verdade. Resultado esperado: você tem um teste repetível.
2. Rode o prompt a frio, sem cache, e cronometre o tempo até o primeiro token. Resultado esperado: você tem o TTFT a frio do seu hardware.
3. Rode o mesmo prompt de novo, com o contexto já em cache. Resultado esperado: o TTFT com cache aparece bem menor, se o motor reaproveita o cache.
4. Compare o resultado com os números da apostila antes de trocar de engine. Resultado esperado: você decide com base no seu hardware, e não só no benchmark.

Fonte: <https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/>

## O que conferir

Os números vêm de testes do autor em duas máquinas próprias, com os motores e versões indicados em cada tabela. Eles não valem como promessa para outro hardware, outro driver ou outro motor. A velocidade depende também do contexto: a geração no Strix Halo caiu para cerca de 34 tokens por segundo com 101 mil tokens.

A comparação de 125,4 segundos contra 43,5 segundos mistura modelo e motor, como explicado acima. Se a sua pergunta for só sobre o modelo, meça com o mesmo motor nos dois lados.

As explicações sobre a causa dos ganhos (cache LCP, kernels, MTP) são a análise do autor, feita a partir dos logs que ele inspecionou. Trate como hipótese até medir na sua máquina.

Qualidade de código medida em tarefas pequenas e com suítes ocultas não garante o mesmo resultado em projetos grandes. Confira o código gerado antes de aceitar a mudança.

Use a licença Apache 2.0 do Qwen4-35B-A3B como ponto de partida, mas confira os termos da fonte de cada arquivo que baixar.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark/blob/main/docs/results.md>

## Glossário

- MoE (mistura de especialistas): arquitetura em que cada token usa só uma parte dos parâmetros do modelo.
- Parâmetros ativos: os parâmetros usados em cada token. No Qwen4-35B-A3B, são cerca de 3 bilhões.
- Quantização: forma de guardar os pesos com menos bits para ocupar menos memória. O UD-IQ4_NL usa cerca de 4,5 bits por peso.
- GGUF: formato de arquivo de modelo usado pelo llama.cpp.
- llama.cpp: motor de inferência em C/C++ que roda modelos localmente.
- Strata: motor de inferência usado no benchmark como comparação com o llama.cpp.
- Engram: tabela de embeddings de N-gramas, de 20 bilhões de parâmetros no Qwen4, consultada token a token.
- MTP (Multi-Token Prediction): cabeça que propõe vários tokens de uma vez para acelerar a geração.
- TTFT (time to first token): tempo até o primeiro token da resposta aparecer.
- Prefill: processamento do prompt antes da geração. Define a espera pelo primeiro token.
- Tokens por segundo (tok/s): velocidade de geração ou de leitura, conforme o contexto.
- KV cache: memória que guarda o contexto já processado para não recalcular.
- VRAM e GTT: memória da placa de vídeo e memória unificada que a GPU integrada da AMD pode usar.
- mmap: mapeamento de arquivo na memória, que deixa o sistema carregar partes do arquivo sob demanda.
- ROCm e HIP: plataforma e interface da AMD para rodar cargas de GPU.

## Para onde ir depois

O próximo passo é medir a leitura a frio com o seu próprio prompt, como indicado acima. Depois, leia a documentação de resultados e o artigo completo para conferir cada número no contexto em que foi medido.

- Artigo completo com os números e a discussão: https://akitaonrails.com/2026/04/18/llm-opensource-benchmark-qwen-4-35b-o-novo-campeao/
- Resultados detalhados no repositório: https://github.com/akitaonrails/llm-opensource-benchmark/blob/main/docs/results.md
- Repositório oficial do benchmark: https://github.com/akitaonrails/llm-opensource-benchmark
- Repositório oficial do llama.cpp, com a documentação de compilação: https://github.com/ggml-org/llama.cpp
- Quant UD-IQ4_NL do Qwen4-35B-A3B (Unsloth): https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF

## Além do vídeo

- Os resultados do Qwen4-35B-A3B no Strata v0.2.26 com o pacote Balanced.strata, incluindo o detalhe de 100 / 96,1 / 100 no hard canary
- Os 36 testes ocultos do hard canary e o resultado de 36 de 36 nas três rodadas, com tempos de 14,5, 19,3 e 22,2 minutos
- O tamanho da janela nativa de 1 milhão de tokens e a faixa de 1.048.576 tokens
- A configuração de 256K de contexto com cerca de 204 tokens por segundo na RTX 5090
- Os tokens de saída gerados por cada modelo no benchmark-v3 (747,1k, 277,0k, 679,7k e 771,5k)
- O tempo total do benchmark-v3 de cada modelo, com Looped Qwen3.8 em 56,1 minutos e Inkling 2 Mini em 34,1 minutos
- Os pacotes Strata para placas de 12 a 24 GB (Ultra de 28 GB e Compact de 11,49 GB) e a concordância de 97,6% com o BF16
- O suporte a visão via mmproj no llama.cpp e a visão desativada no binário .strata da v0.2.26
- Os resultados do Looped Qwen3.8 IQ3_S com T=2, que reduziu em 59% os tokens de saída
- Os dados do Inkling 2 Mini no Basalt, com 250 a 346 tokens por segundo e 2,1 segundos de TTFT na RTX 5090
- A comparação de qualidade com modelos de nuvem no llm-coding-benchmark, incluindo a faixa estimada para o v4
- As tabelas de ambientes para GPUs de 24 GB, 12 a 16 GB e Macs Apple Silicon
