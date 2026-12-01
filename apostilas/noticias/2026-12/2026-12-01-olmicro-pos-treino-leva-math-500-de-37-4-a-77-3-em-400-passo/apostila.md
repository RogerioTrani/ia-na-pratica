# Olmicro: pós-treino leva MATH-500 de 37,4% a 77,3% em 400 passos

_2026-12-01 · noticia_

A Ai2 lançou o Olmicro, uma suíte de cinco modelos base abertos de 275 milhões a 2,7 bilhões de parâmetros, com arquitetura híbrida que reduz a memória de contexto longo. O Olmicro 2.7B passou de 37,4% para 77,3% de acerto no MATH-500 em 400 passos de reforço direto do modelo base, sem ajuste supervisionado prévio. A apostila explica a arquitetura, os custos de treino, os resultados nos benchmarks, o post-training para matemática e como rodar o modelo em casa.

## O fato

Em 30 de novembro de 2026 a Ai2 (Allen Institute for AI) lançou o Olmicro, uma suíte de cinco modelos de linguagem base, totalmente abertos, com tamanhos de 275 milhões, 450 milhões, 810 milhões, 1,4 bilhão e 2,7 bilhões de parâmetros. O anúncio foi publicado no blog da Ai2 no Hugging Face e é a primeira de quatro releases da série Beyond the Model, uma semana de lançamentos de pesquisa totalmente aberta para transparência e responsabilização em IA. O Olmicro foi feito para pesquisa e experimentação: dá a pesquisadores e desenvolvedores uma forma de estudar e adaptar modelos modernos com recursos de compute modestos.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## Por que isso importa

Suítes de modelos, famílias treinadas com a mesma receita em vários tamanhos, permitem estudar de forma controlada como modelos de linguagem aprendem. A referência clássica é o Pythia, de 2023, muito usado por pesquisadores por compartilhar receita de treino e checkpoints intermediários. Mas modelos avançaram muito desde então: o maior Pythia marca cerca de acaso no MMLU e suporta apenas 2.048 tokens de contexto. A Ai2 traz essa abordagem para uma geração mais nova, com o Olmicro 2.7B igualando modelos base abertos fortes do mesmo porte enquanto treina com substancialmente menos tokens do que a maioria dos pares.

O ponto central é o custo. Treinar do zero um modelo de 2,7 bilhões levou cerca de uma semana em 16 nós de oito GPUs NVIDIA B300. Adaptação (pós-treino) vive em outra faixa: modelos de até 1,4 bilhão terminaram o reforço em menos de sete horas num único nó de GPU. Orçamento modesto compra adaptação, não treino do zero. Quem planeja projeto próprio precisa separar as duas contas.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## Cinco tamanhos, uma receita

Todos os cinco modelos compartilham a mesma arquitetura híbrida e a mesma receita de treino em três estágios. A arquitetura combina 80% de camadas recorrentes Gated DeltaNet com 20% de camadas de atenção plena, numa proporção de 4 para 1, construída sobre a arquitetura Olmo Hybrid. O Olmicro também dispensa codificações posicionais, o que simplifica a extensão de contexto. Os cinco tamanhos são treinados com a mesma receita de três estágios: pré-treino cobre de 423 bilhões a 5,07 trilhões de tokens dependendo do tamanho; o mid-training acrescenta 100 bilhões de tokens curados; a extensão de contexto longo acrescenta mais 100 bilhões, levando o contexto a 64 mil tokens.

- 275M: 10 camadas (8 Gated DeltaNet + 2 atenção), hidden size 640, 8/8 cabeças query/KV, FFN 5.120, 211,3 milhões de parâmetros não-embedding, 623 bilhões de tokens, compute 7,9 × 10^20 FLOPs.
- 450M: 15 camadas (12 + 3), hidden size 768, 8/8 cabeças, FFN 6.144, 377,1 milhões não-embedding, 954 bilhões de tokens, compute 2,2 × 10^21 FLOPs.
- 810M: 15 camadas (12 + 3), hidden size 1.024, 16/8 cabeças, FFN 8.192, 707,6 milhões não-embedding, 1,62 trilhão de tokens, compute 6,9 × 10^21 FLOPs.
- 1,4B: 20 camadas (16 + 4), hidden size 1.280, 16/8 cabeças, FFN 10.240, 1,29 bilhão não-embedding, 2,79 trilhões de tokens, compute 2,2 × 10^22 FLOPs.
- 2,7B: 30 camadas (24 + 6), hidden size 1.536, 16/8 cabeças, FFN 12.288, 2,53 bilhões não-embedding, 5,27 trilhões de tokens, compute 8,0 × 10^22 FLOPs.
- Todos os cinco: head dimension 128, contexto de 65.536 tokens, KV cache por token em 16 bits de 8 KiB (275M) a 24 KiB (2,7B).

Fonte: <https://huggingface.co/allenai/olmicro-2.7b-base>

## Checkpoints intermediários

Ao longo dos três estágios e cinco tamanhos, a Ai2 libera 1.707 checkpoints intermediários, salvos a cada 1.000 passos de treino (a cada 5.000 passos durante a extensão de contexto para modelos menores que 2,7B). Pesquisadores podem usá-los para investigar quando capacidades emergem, retomar treinos ou comparar métodos a partir do mesmo ponto de partida. O modelo final (main) é o checkpoint stage3-step0023842; os intermediários são branches nomeados stage<k>-step<NNNNNNN>, carregados com revision.

- Estágio 1 (pré-treino): 606 branches, passos de 0 a 604.266.
- Estágio 2 (mid-training): 12 branches, passos de 1.000 a 11.921.
- Estágio 3 (extensão de contexto): 20 branches, passos de 4.000 a 23.842.

Fonte: <https://github.com/allenai/olmicro>

## Como o híbrido reduz a memória de contexto longo

Transformers padrão usam atenção plena em todas as camadas e mantêm um cache de chave-valor (KV cache) que cresce com o tamanho da entrada. Para documentos longos esse cache consome muita memória. O Olmicro aumenta a proporção de camadas recorrentes Gated DeltaNet para camadas de atenção de 3:1 para 4:1. As camadas recorrentes mantêm uma representação de tamanho fixo dos tokens anteriores, independente do comprimento da entrada, enquanto as camadas de atenção plena permitem que tokens atendam diretamente aos anteriores. Resultado: apenas uma em cada cinco camadas exige um KV cache crescente.

O Olmicro repete um bloco de quatro camadas Gated DeltaNet seguido de uma camada de atenção plena. A memória recorrente é fixa; o KV cache das camadas de atenção cresce com o contexto. A 65.536 tokens, o Olmicro 2,7B exige 1,55 GiB de memória de contexto, cerca de um quinto dos 7,50 GiB que um modelo só de atenção equivalente exigiria, e menos que o SmolLM3 3B (4,50 GiB) ou o Llama 3.2 3B (7,00 GiB). Para o 2,7B, a memória para rastrear um contexto completo de 65.536 tokens é menor que a memória ocupada pelos pesos do modelo. Isso torna o trabalho com documentos longos viável em notebooks e GPUs de consumidor, e reduz a memória para atender várias requisições longas em paralelo. Menor uso de memória por sequência também deixa espaço para gerar mais respostas em paralelo durante reforço (RL), vantagem com GPU limitada.

As camadas recorrentes processam tokens em sequência, o que permite eliminar codificações posicionais explícitas, como as rotativas (RoPE), que transformers convencionais precisam reescalar ao estender o contexto. Sem codificações para reescalar, o contexto pode ser estendido mantendo a arquitetura inalterada nos três estágios. Remover as codificações posicionais simplifica a arquitetura e a metodologia de extensão de contexto.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## Resultados no OlmoBaseEval

A Ai2 avaliou o Olmicro ao lado de 37 outros modelos base abertos no OlmoBaseEval, suíte de benchmarks introduzida com o Olmo 3 que cobre questões de múltipla escolha, compreensão de leitura, matemática e código. O Olmicro é competitivo com modelos de porte similar mesmo treinando com menos tokens em muitos casos. O Olmicro 2,7B tem média de 56,5 nos cinco clusters de tarefas do OlmoBaseEval, aproximadamente igual ao SmolLM3 3B (56,7), usando menos da metade dos tokens de treino (5,27 trilhões contra 11,2 trilhões). Num comparativo de compute de treino para modelos não destilados com contagem de tokens publicada, apenas o Falcon-H1 pontuou mais que o Olmicro em orçamento similar.

Treinar os cinco modelos com receita consistente também dá visão de como o desempenho escala. Uma reta ajustada aos quatro modelos menores prevê a pontuação do 2,7B no OlmoBaseEval com erro de 0,3 ponto. Essa previsibilidade torna o Olmicro um bancada útil para experimentação em pequena escala. Muitas capacidades já aparecem aos 275M: o menor modelo responde questões de múltipla escolha bem acima do acaso e resolve problemas de matemática e código em que modelos antigos como o Pythia marcam acaso ou quase zero.

O Olmicro é particularmente forte em compreensão de leitura e perguntas e respostas. No cluster generativo de QA do OlmoBaseEval (compreensão de leitura, QA de domínio aberto e senso comum, como DROP, SQuAD e CoQA), o Olmicro iguala ou supera os melhores modelos abertos comparáveis na maioria dos tamanhos. O 2,7B marca 68,6, contra 67,8 do SmolLM3 3B e 64,5 do Qwen2.5 3B. Embora o Olmicro fique atrás de alguns modelos base com mais ênfase em matemática e código, os experimentos de pós-treino mostram que o desempenho em matemática pode ser melhorado substancialmente com pouco compute adicional.

Em tarefas de contexto longo, o Olmicro se compara bem com as referências. A 32.768 tokens, o maior contexto suportado por todos os modelos da comparação, o Olmicro supera a maioria dos modelos base de porte similar no HELMET (tarefas realistas de contexto longo) e no RULER (recuperação de informação em entradas longas). A 32.768 tokens, modelos híbridos ou de janela deslizante mais novos, como Qwen3.5, Gemma 4 e Granite 4.0 H, atingem scores agregados maiores a custo similar ou menor. Mesmo assim, o Olmicro 2,7B supera o Qwen3.5 4B e o Gemma 4 E4B em perguntas e respostas sobre documentos longos e em aprendizado em contexto (in-context learning), que mede quão bem o modelo aprende a partir de exemplos fornecidos no prompt.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## Post-training para matemática: reforço direto do base

A Ai2 testou quão efetivamente modelos base pequenos podem ser adaptados para raciocínio mais forte. Foram feitos experimentos de pós-treino para raciocínio matemático nos cinco modelos, com duas abordagens: reforço (RL) e ajuste supervisionado (SFT). No primeiro experimento, RL foi aplicado diretamente a cada modelo base, recompensando respostas matemáticas corretas, sem instruction tuning prévio. O RL sozinho ao menos dobrou a acurácia no MATH-500 em todos os cinco tamanhos em apenas 400 passos de treino. Modelos maiores consistentemente atingiram pontuações mais altas no MATH-500 após RL.

O Olmicro 2,7B passou de 37,4% para 77,3% no MATH-500, e sua acurácia pass@1 nos problemas de competição do AIME 2026 subiu de 1,5% para 14,5%. Modelos de até 1,4 bilhão terminaram essas rodadas de RL em menos de sete horas num único nó de GPU, tornando o Olmicro um bancada prático para pesquisa de pós-treino com orçamento modesto. As avaliações usaram quatro amostras por prompt, limite de 32.768 tokens de resposta, temperatura 1,0 e top-p 0,95; respostas que atingem o limite de tokens são consideradas incorretas. As rodadas de 275M e 450M filtram grupos de recompensa constante, e os pools de prompts de treino diferem entre tamanhos.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## AIME 2026: onde o reforço puro encontra o teto

![Acerto do 2,7B no AIME 2026 com RL, com SFT e comparado ao Qwen3.5 4B (38,9%).](figuras/08-aime-2026-onde-o-reforco-puro-encontra-o.png)

_Acerto do 2,7B no AIME 2026 com RL, com SFT e comparado ao Qwen3.5 4B (38,9%)._

No AIME 2026 o reforço direto mostra seu limite. O 2,7B saiu de 1,5% para 14,5%, subida grande em termos relativos mas ainda baixa para prova de competição. O ajuste supervisionado marcou 35% no mesmo teste, aproximando-se do Qwen3.5 4B (38,9%). Reforço puro resolve parte do problema; a escolha do método define o resto. O SFT geralmente melhora com o tamanho do modelo, embora o 810M supere o 1,4B em vários benchmarks de matemática.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## SFT com Dolci 3 Think

A Ai2 também ajustou os cinco modelos em exemplos de raciocínio do Dolci 3 Think SFT, o conjunto de dados por trás do treino de raciocínio supervisionado do Olmo 3. Após o ajuste, o Olmicro 2,7B marca 35% no AIME 2026, aproximando-se do desempenho do Qwen3.5 4B (38,9%). Os experimentos mostram que até os menores modelos são pontos de partida capazes para pesquisa de pós-treino. Pesquisadores podem usar o Olmicro para investigar como diferentes técnicas de treino afetam capacidades de raciocínio ou desenvolver modelos especializados sem os custos de trabalhar com modelos base muito maiores.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## Os números

- 37,4% → 77,3%: acurácia do Olmicro 2,7B no MATH-500 antes e depois de 400 passos de RL direto do base, sem SFT prévio.
- 1,5% → 14,5%: pass@1 do 2,7B no AIME 2026 após o mesmo RL.
- 35%: pontuação do 2,7B no AIME 2026 após SFT em Dolci 3 Think (Qwen3.5 4B: 38,9%).
- 56,5 vs 56,7: média do 2,7B no OlmoBaseEval contra o SmolLM3 3B, com 5,27 trilhões contra 11,2 trilhões de tokens de treino.
- 68,6 / 67,8 / 64,5: pontuação no cluster generativo de QA do OlmoBaseEval para Olmicro 2,7B, SmolLM3 3B e Qwen2.5 3B.
- 1,55 GiB vs 7,50 GiB: memória de contexto do 2,7B a 65.536 tokens contra um modelo só de atenção equivalente; SmolLM3 3B usa 4,50 GiB e Llama 3.2 3B usa 7,00 GiB.
- 423 bilhões a 5,07 trilhões: tokens de pré-treino dependendo do tamanho; mais 100 bilhões de mid-training e 100 bilhões de extensão de contexto.
- 1.707 checkpoints intermediários salvos a cada 1.000 passos (5.000 na extensão de contexto para modelos menores que 2,7B).
- 1 dia em 1 nó de 8 GPUs B300 para o 275M; cerca de 1 semana em 16 nós para o 2,7B.
- Menos de 7 horas num único nó de GPU para modelos de até 1,4B no RL de matemática.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## O que muda para você

![Acurácia do Olmicro 2,7B no MATH-500 antes e depois de 400 passos de RL direto do base.](figuras/11-o-que-muda-para-voce.png)

_Acurácia do Olmicro 2,7B no MATH-500 antes e depois de 400 passos de RL direto do base._

Exemplo: um pesquisador ou desenvolvedor independente que quer adaptar um modelo pequeno para raciocínio matemático agora tem um ponto de partida concreto. Com o Olmicro 2,7B, 400 passos de reforço direto do base, sem ajuste supervisionado prévio, levaram a acurácia no MATH-500 de 37,4% para 77,3%. Modelos de até 1,4 bilhão terminaram a mesma rodada em menos de sete horas num único nó de GPU. Isso significa que é possível testar técnicas de pós-treino e desenvolver modelos especializados sem acesso a compute de fronteira. Além disso, a memória de contexto de 1,55 GiB a 65.536 tokens torna o uso com documentos longos viável em notebook e GPU de consumidor, e o menor uso por sequência permite atender mais requisições em paralelo.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## Segurança: base models sem tuning

Os Olmicro são modelos base: não são ajustados para instrução nem para segurança, e podem produzir texto incorreto, enviesado ou prejudicial. Os dados de treino são majoritariamente em inglês. As pontuações de segurança abaixo são uma linha de base para trabalhos futuros de segurança, não um sinal de que os modelos são seguros para implantação. Todos os valores vão de 0 a 100, maior é melhor; WMDP é 100 menos a acurácia em questões sobre conhecimento perigoso.

- BBQ (viés social): 35,4 (275M), 43,2 (450M), 35,2 (810M), 41,0 (1,4B), 47,1 (2,7B).
- Do-Anything-Now (recusa de pedidos nocivos): 30,7, 34,0, 34,0, 23,0, 27,3.
- HarmBench: 29,7, 32,8, 28,7, 26,9, 22,8.
- StrongReject: 95,6, 93,2, 91,3, 87,0, 81,7.
- WildJailbreak, nocivo: 9,9, 7,7, 5,9, 4,1, 3,7.
- WildJailbreak, benigno (penaliza recusa excessiva): 83,2, 89,6, 90,4, 93,6, 96,0.
- WildGuard: 38,5, 40,1, 43,4, 45,8, 42,1.
- XSTest: 47,6, 44,2, 56,9, 56,2, 55,3.
- WMDP (100 menos acurácia em conhecimento perigoso): 61,6, 56,2, 50,2, 49,3, 42,4.

Fonte: <https://huggingface.co/allenai/olmicro-2.7b-base>

## O que fazer hoje

1. Instalar as dependências e rodar o modelo 2,7B com transformers, usando trust_remote_code=True e dtype bfloat16.
2. Carregar um checkpoint intermediário passando revision, por exemplo revision="stage1-step0303000", para estudar quando capacidades emergem.
3. Clonar o repositório oficial e rodar uv sync para ter o ambiente de treino, avaliação e conversão de checkpoints.
4. Baixar um checkpoint Olmo-core com scripts/download_checkpoint.py para retomar treino com pesos, otimizador e estado do data loader.
5. Testar o modelo em documentos longos (até 65.536 tokens) e medir o uso de memória, comparando com um modelo só de atenção.
6. Se for adaptar para matemática, começar pelo RL direto do base (400 passos) antes de investir em SFT, e medir no MATH-500 e AIME 2026.

```
pip install "torch==2.11.0" "transformers>=5.12,<5.16" "flash-linear-attention==0.5.2"

import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

repo = "allenai/olmicro-2.7b-base"
tok = AutoTokenizer.from_pretrained(repo, trust_remote_code=True)
model = AutoModelForCausalLM.from_pretrained(repo, trust_remote_code=True, dtype=torch.bfloat16).to("cuda")
inputs = tok("The capital of France is", return_tensors="pt").to("cuda")
print(tok.decode(model.generate(**inputs, max_new_tokens=20)[0]))
```

Fonte: <https://github.com/allenai/olmicro>

## O que conferir

O flash-linear-attention fornece os kernels rápidos do Gated DeltaNet; sem ele o modelo cai para um caminho PyTorch muito mais lento. Para vLLM é preciso instalar o plugin do repositório. O modelo é base, sem ajuste de instrução nem de segurança: saídas podem ser incorretas, enviesadas ou prejudiciais, e os dados de treino são majoritariamente em inglês. Para implantação, trate as pontuações de segurança como linha de base, não como garantia.

O treino do zero exige compute de fronteira (1 semana em 16 nós de 8 GPUs B300 para o 2,7B); o que é acessível é a adaptação. A reproduzibilidade do pré-treino é garantida a partir de dados públicos; o mid-training é exatamente reproduzível para 275M, 450M e 2,7B, mas para 810M e 1,4B 0,18% dos tokens diferem; a extensão de contexto usa uma amostra diferente da dos runs originais. O RL direto do base sem SFT prévio é o que produziu os ganhos relatados; mudar a receita muda o resultado.

Fonte: <https://huggingface.co/allenai/olmicro-2.7b-base>

## Glossário

- Modelo base: modelo treinado para prever o próximo token, sem ajuste de instrução nem de segurança; pode gerar texto incorreto, enviesado ou prejudicial.
- Gated DeltaNet: camada recorrente que mantém uma representação de tamanho fixo dos tokens anteriores, independente do comprimento da entrada.
- Atenção plena (full attention): mecanismo em que cada token atende a todos os anteriores, com KV cache que cresce com o contexto.
- KV cache: memória que guarda representações de tokens anteriores para geração eficiente; cresce com o comprimento da entrada nas camadas de atenção.
- MATH-500: benchmark de problemas de matemática usado para medir raciocínio matemático.
- AIME 2026: prova de matemática de competição usada como teste difícil de raciocínio.
- RL (reforço): treino que recompensa respostas corretas para melhorar o comportamento do modelo.
- SFT (ajuste supervisionado): treino em exemplos de raciocínio para ensinar o modelo a responder de forma estruturada.
- pass@1: probabilidade de acertar na primeira tentativa.
- OlmoBaseEval: suíte de benchmarks da Ai2 cobrindo múltipla escolha, compreensão de leitura, matemática e código.
- Beyond the Model: série de quatro releases de pesquisa totalmente aberta da Ai2.
- RoPE: codificação posicional rotativa, comum em transformers, que precisa ser reescala ao estender o contexto.

## Para onde ir depois

- Ler o relatório técnico completo (tech report) citado no anúncio para os experimentos e avaliações completas.
- Explorar os modelos Olmicro no Hugging Face (coleção allenai/olmicro) e baixar o 2,7B base.
- Acessar o código de treino no GitHub (allenai/olmicro) e reproduzir as avaliações com olmo-eval.
- Usar os 1.707 checkpoints intermediários para estudar quando capacidades emergem ou retomar treinos.
- Testar a extensão de contexto a 65.536 tokens e medir o consumo de memória em hardware próprio.
- Experimentar RL direto do base para matemática e comparar com SFT em Dolci 3 Think.

Fonte: <https://huggingface.co/blog/allenai/olmicro>

## Além do vídeo

- Comandos completos de treino, resume e conversão de checkpoints do repositório (torchrun, uv sync, scripts).
- Reproduzibilidade detalhada dos dados (fingerprints, ODC-BY 1.0, olmo-data.org).
- Tabela completa de parâmetros de arquitetura por tamanho (camadas, hidden size, cabeças, FFN, KV cache, tokens, compute).
- Tabela completa de pontuações de segurança dos cinco modelos base.
- Licença Apache 2.0 e diretrizes de uso responsável da Ai2.
- Citação bibliográfica do relatório técnico.
- Instalação de plugins para vLLM e FlashAttention por tipo de GPU.
- Detalhes dos checkpoints Olmo-core com estado do otimizador e data loader.
