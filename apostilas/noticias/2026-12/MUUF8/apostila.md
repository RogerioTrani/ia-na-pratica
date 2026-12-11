# ThinkingCap pensa até 47% menos e acerta quase igual

_2026-12-11 · noticia_

O ThinkingCap é uma versão do Qwen4-35B-A3B, publicada pela BottleCap AI, que gera em média 29% menos tokens de saída. O acerto médio ficou em 76,7%, contra 77,9% do modelo original, em sete testes. Esta apostila explica de onde saem esses números, o que eles significam e em quais casos o corte custa acerto. Você vai entender por que o tamanho da saída pesa na conta, quais testes mostram corte maior e menor e quando o esforço baixo deixa de compensar. Também vai saber subir o modelo com vLLM numa GPU de 96 GB, escolher uma versão menor e medir se a troca vale no seu caso.

## O fato

Em 9 de dezembro de 2026, a BottleCap AI publicou no Hugging Face o modelo ThinkingCap-Qwen4-35B-A3B. Ele é um ajuste fino (finetune) do Qwen4-35B-A3B, modelo base da equipe Qwen, de 2026. O objetivo declarado é manter o desempenho do original em tarefas difíceis e com agentes, reduzindo o volume de texto que o modelo gera ao pensar. A licença é a Apache 2.0, a mesma do modelo base.

O número central da página é este: em média, o modelo gera 29% menos tokens de saída, com corte que vai de 19% a 47% conforme o teste. O acerto médio ficou em 76,7%, contra 77,9% do Qwen4-35B-A3B original. Os valores são de sete testes medidos pela própria BottleCap AI, com o modelo original e o ThinkingCap rodados nas mesmas condições.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Por que isso importa

![O pensamento vem antes da resposta final, e os dois somam os tokens de saída.](figuras/02-por-que-isso-importa.png)

_O pensamento vem antes da resposta final, e os dois somam os tokens de saída._

Um modelo de IA responde em pedaços de texto chamados tokens. Antes de dar a resposta final, modelos com raciocínio geram um trecho de pensamento, que a página marca como <think>. A página mede o que chama de tokens de saída: o pensamento mais a resposta, somados. Quanto mais tokens de saída, mais tempo o modelo leva para responder e, em muitos serviços pagos, mais você paga, porque a cobrança é feita por token gerado.

Por isso um corte de saída chama atenção. Só que menos texto gerado nem sempre quer dizer resposta igual. O modelo pode pensar menos e errar mais. A pergunta prática é quanto de acerto você aceita trocar por quanto de saída economiza. A ThinkingCap foi feita para empurrar essa troca para um ponto melhor que o do original, e os testes da página mostram onde isso funciona e onde não funciona.

O controle de esforço de raciocínio também entra nessa conta. A página usa quatro níveis: xhigh, high, low e off. O padrão do modelo, definido no template de chat, é high. A comparação principal da página usa xhigh, um nível acima do padrão. Ou seja, os números de corte são medidos num esforço alto, e o resultado muda quando o esforço muda.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Corte médio e acerto médio

A média de 29% é a média simples dos cortes de cada teste. Ela não é a razão entre a soma de todos os tokens gerados num conjunto de testes e a soma do original.

Do lado do acerto, a média caiu de 77,9% para 76,7%, uma queda de 1,25 ponto percentual medida no mesmo esforço xhigh. Essa queda é pequena na média, mas a média esconde testes em que o acerto subiu e testes em que ele caiu forte, como você vai ver nas próximas seções.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Onde o corte é maior e onde é menor

O corte de saída muda muito de teste para teste. No GPQA-Diamond, um teste de conhecimento e raciocínio, a saída caiu 47,4%, o maior corte da página. No Terminal-Bench 2.1, de tarefas de terminal com agente, caiu 38,1%. No ERQA, de raciocínio sobre imagens, caiu 26,8%. No RealWorldQA, também sobre imagens, caiu 24,3%. No SWE-bench Pro, de correção de programas com agente, caiu 24,2%. No DeepSWE, de programação com agente, caiu 22,5%. E no τ²-bench, de atendimento em companhia aérea, varejo e telecom, caiu 18,7%, o menor corte entre os sete.

Quem usa o modelo para uma tarefa parecida com a do GPQA pode esperar um ganho grande de economia. Quem usa para tarefas de agente longas, como as do τ²-bench, deve esperar um ganho menor. A diferença entre os testes é o principal motivo para medir a sua própria tarefa antes de decidir.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Onde o acerto cede

No GPQA-Diamond, o modelo original acerta 86,99% das perguntas e a ThinkingCap acerta 84,22%. A queda é de cerca de 2,8 pontos percentuais, no teste em que o corte de saída foi o maior da página. A perda é pequena, mas é real, e importa em tarefas em que cada resposta certa conta.

Os números de acerto vêm com uma faixa de variação. A página mostra intervalo de 95% entre sementes de amostragem: quanto a resposta muda só porque a semente aleatória muda, com a temperatura de 1,0 recomendada pela Qwen. No GPQA-Diamond, o original tem ±1,10 e a ThinkingCap tem ±1,59. Quando a diferença entre dois modelos é menor que essa faixa, ela pode ser ruído, e não um efeito real.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Esforço baixo: onde o limite aparece

![Com esforço low, o acerto médio é 73,75% no original e 69,99% na ThinkingCap.](figuras/06-esforco-baixo-onde-o-limite-aparece.png)

_Com esforço low, o acerto médio é 73,75% no original e 69,99% na ThinkingCap._

O limite mais claro aparece com o esforço baixo. Quando você pede menos raciocínio, o modelo original também corta saída, mas a ThinkingCap corta mais: no nível low, a redução média chega a 69,0% contra o original em xhigh, enquanto o original em low corta 51,4%. Mas o acerto também cai mais. No nível low, a ThinkingCap fica em 69,99% de acerto médio, e o original no mesmo nível fica em 73,75%.

Isso quer dizer que a economia só vale se o seu caso aguenta essa queda. Num nível de esforço mais alto, o corte é menor, porém a perda de acerto também é menor. Antes de baixar o esforço para economizar, compare o acerto nos dois níveis com a sua tarefa.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Subir o modelo com vLLM

O vLLM (github.com/vllm-project/vllm) é um motor de inferência e servidor para modelos de linguagem. Ele expõe uma API compatível com a da OpenAI, então outros programas conversam com o modelo como se fosse um serviço. A página do modelo diz que é preciso usar a imagem vllm/vllm-openai:qwen4 ou um build nightly do vLLM, já que a versão 0.36.0 ainda seria lançada. Sem essa versão, o suporte ao Qwen4 não está disponível.

O comando abaixo carrega o modelo a partir do repositório da BottleCap AI. Os parâmetros --reasoning-parser qwen4 e --tool-call-parser qwen4 fazem duas coisas: o raciocínio volta num campo separado (reasoning) em vez de vir misturado na resposta, e as chamadas de ferramenta chegam em formato estruturado. O parâmetro --max-model-len auto usa o maior contexto que cabe na memória, e --max-num-seqs 128 limita as requisições em paralelo.

A memória é o ponto que mais derruba quem tenta rodar. Os pesos em bf16 ocupam cerca de 68 GB de memória de GPU. Com os padrões do vLLM, o servidor não sobe numa GPU de 96 GB. Com este comando, uma GPU de 96 GB, testada numa NVIDIA RTX PRO 6000, atende o contexto completo de 1.048.576 tokens. Com decodificação especulativa por MTP, o mesmo teste chegou a 886.720 tokens.

```
vllm serve bottlecapai/ThinkingCap-Qwen4-35B-A3B --trust-remote-code \
--reasoning-parser qwen4 --enable-auto-tool-choice --tool-call-parser qwen4 \
--max-model-len auto --max-num-seqs 128
```

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Versões menores: FP8 e NVFP4

Se a sua placa tem menos memória do que a versão bf16 pede, há duas versões quantizadas. Quantização é guardar os pesos do modelo com menos bits, para ocupar menos memória. A versão FP8 ocupa cerca de 60 GB, contra 113,7 GB da versão bf16 completa. A NVFP4, com pesos em 4 bits nos especialistas, ocupa cerca de 46 GB, e a página mede 45,7 GB no arquivo. As duas são para vLLM e mantêm o mesmo modelo, o mesmo template de chat e a mesma licença.

Menos memória não é acerto grátis. A própria página diz que o acerto pode mudar em cada caso. Nos testes em esforço low, feitos contra o bf16 com o mesmo ambiente, nenhuma mudança de acerto foi detectável para a FP8 e a NVFP4, porque todos os intervalos incluem zero. Ainda assim, o teste é do modelo nessas condições, e a sua tarefa pode se comportar de outro jeito.

```
vllm serve bottlecapai/ThinkingCap-Qwen4-35B-A3B-FP8 \
--trust-remote-code \
--reasoning-parser qwen4 --enable-auto-tool-choice --tool-call-parser qwen4
```

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-FP8>

## Rodar no seu computador com llama.cpp e GGUF

O llama.cpp (github.com/ggml-org/llama.cpp) é um programa em C/C++ que roda modelos de linguagem no próprio computador. Ele usa o formato GGUF, que guarda o modelo num arquivo para ser lido pelo llama.cpp e por outros programas compatíveis, como o Ollama e o LM Studio. A versão GGUF da ThinkingCap vem em variantes de BF16 até IQ4_XS, e cada uma troca memória por precisão.

O arquivo é dividido em três partes. Aponte para a primeira parte, com final -00001-of-00003; o llama.cpp carrega as outras duas sozinho. A página indica que o primeiro build que roda o Qwen4-35B-A3B, incluindo a decodificação MTP, é o b13005, de 5 de dezembro de 2026. Builds anteriores não são o caminho certo para este modelo. O comando abaixo baixa e responde a uma pergunta com a variante Q4_K_M.

```
llama-cli -hf bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF:Q4_K_M -p "Hi" -st
```

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF>

## Os números

- 29%: corte médio de tokens de saída em sete testes, contra o original em esforço xhigh. É a média simples dos cortes de cada teste, com peso igual para cada um.
- 76,7% contra 77,9%: acerto médio do ThinkingCap e do original, na mesma comparação. A diferença é de 1,25 ponto percentual.
- 47,4%: maior corte, no GPQA-Diamond. Mostra o potencial do modelo, mas não é o corte esperado para toda tarefa.
- 18,7%: menor corte, no τ²-bench. Vale para quem usa o modelo em tarefas longas de agente.
- 84,22% contra 86,99%: acerto no GPQA-Diamond. É a queda de acerto que acompanha o maior corte.
- 69,99% contra 73,75%: acerto médio em esforço low, ThinkingCap e original.
- ±1,10 e ±1,59: intervalos de 95% de variação entre sementes no GPQA-Diamond. Diferenças menores que isso podem ser só variação da amostragem.
- 262.144 tokens: janela de contexto usada nos testes, um quarto da janela nativa de 1.048.576 tokens, para caber em hardware local. Mudar a janela pode mudar o resultado.
- 96 GB: memória da GPU em que o comando com --max-model-len auto atendeu o contexto completo, testado numa RTX PRO 6000.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## O que muda para você

![No DeepSWE, a saída cai 22,5%, mas o acerto médio cai de 59,07% para 52,21%.](figuras/11-o-que-muda-para-voce.png)

_No DeepSWE, a saída cai 22,5%, mas o acerto médio cai de 59,07% para 52,21%._

Imagine que você paga por token de saída e usa o modelo para programar com um agente. Pelo teste DeepSWE, a saída caiu 22,5%, o que parece uma boa economia. Só que o acerto médio caiu de 59,07% para 52,21% no mesmo teste. Se cada tarefa errada exige retrabalho, a economia de saída pode ser comida pelo custo de corrigir os erros.

Agora pense numa tarefa de conhecimento, como o GPQA-Diamond. O corte é maior, de 47,4%, e a perda de acerto é de cerca de 2,8 pontos. Para perguntas em que um erro é aceitável e o volume é grande, a conta pode fechar. Para decisões em que um erro custa caro, a perda pesa mais.

Em resumo, o que muda para você não é o número de 29%. É o resultado do seu caso, medido contra o modelo que você usa hoje, com o mesmo esforço de raciocínio.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## O que fazer hoje

1. Confirme a memória da sua GPU. Onde: sua máquina, com o comando de informação da placa do seu sistema. Resultado esperado: você sabe se cabe a versão bf16, que pede cerca de 68 GB de memória para os pesos, ou se precisa da FP8, da NVFP4 ou do GGUF.
2. Prepare o vLLM na versão exigida. Onde: o ambiente onde o servidor vai rodar, com a imagem vllm/vllm-openai:qwen4 ou um build nightly. Resultado esperado: a versão tem suporte ao Qwen4, condição para o comando funcionar.
3. Suba o servidor com o comando da seção de vLLM. Onde: o terminal do ambiente preparado. Resultado esperado: o servidor sobe e, nas respostas, o raciocínio aparece no campo reasoning, separado da resposta no campo content.
4. Mande uma pergunta de texto e, se quiser, uma imagem, pela API compatível com a da OpenAI. Resultado esperado: a resposta chega com o raciocínio separado. A página diz que, com essa imagem, a versão FP8 e a NVFP4 testadas numa RTX PRO 6000 leram imagem e devolveram chamada de ferramenta.
5. Configure a amostragem como na página do modelo: temperatura 1,0, top_p 0,95 e top_k 20. Resultado esperado: sua configuração bate com a usada nos testes da própria BottleCap AI.
6. Meça a sua tarefa antes de trocar. Onde: a sua aplicação, com um conjunto de perguntas reais. Resultado esperado: você tem o acerto e a quantidade de tokens de saída do modelo atual e do ThinkingCap, lado a lado, no mesmo esforço de raciocínio.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## O que conferir

- Condições dos testes: a página mediu o corte em esforço xhigh, uma etapa acima do padrão high, e com janela de 262.144 tokens. Em outro esforço ou com outra janela, o corte e o acerto podem mudar.
- Acerto no DeepSWE: o corte de 22,5% veio com queda de acerto de 59,07% para 52,21%. Nesse teste, a economia não deve ser lida como ganho sem custo.
- Variação entre sementes: os intervalos de 95% são grandes em alguns testes, como ±9,74 e ±14,61 no SWE-bench Pro. Antes de concluir que um modelo é melhor, veja se a diferença passa dessa faixa.
- Esforço baixo: o corte é maior, mas o acerto cai mais. Use esse nível só se a sua tarefa tolera a perda medida pela página.
- Versões quantizadas: o acerto pode mudar em cada caso. A página mediu que, em esforço low, nenhuma mudança de acerto da FP8 e da NVFP4 contra o bf16 é detectável, mas o seu teste é que vale.
- Amostragem: greedy decoding, com temperatura zero, pode fazer o modelo entrar em loop. Mantenha a temperatura recomendada, de 1,0.
- llama.cpp: aponte para a primeira parte do GGUF e use pelo menos o build b13005. Builds anteriores não são o caminho para este modelo.
- Licença: Apache 2.0, a mesma do modelo base. Confira a licença antes de usar o modelo em produto.
- Revisão humana: antes de trocar um modelo em sistema que atende clientes ou toma decisões, revise amostras das respostas, principalmente nas tarefas em que o acerto caiu.

Fonte: <https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B>

## Glossário

- Token: pedaço de texto, às vezes uma palavra inteira e às vezes parte dela, que o modelo lê ou gera.
- Tokens de saída: os tokens que o modelo gera para responder, contando o raciocínio e a resposta final.
- Raciocínio (thinking): o trecho em que o modelo pensa antes de responder, marcado como <think> na página.
- Esforço de raciocínio: o nível que define quanto o modelo pensa antes de responder. A página usa xhigh, high, low e off.
- Benchmark (teste): conjunto de perguntas ou tarefas usado para medir um modelo.
- Acerto (accuracy): fração das respostas que estão corretas.
- Ponto percentual (pp): diferença entre duas porcentagens, como 77,9% menos 76,7%, que dá 1,2 ponto percentual.
- Intervalo de 95%: faixa que mostra quanto o resultado varia quando só a semente aleatória muda.
- Quantização: guardar os pesos do modelo com menos bits, para ocupar menos memória.
- GPU: placa de vídeo, que roda modelos de IA com mais velocidade e memória própria.
- vLLM: motor de inferência e servidor para modelos de linguagem, com API compatível com a da OpenAI.
- llama.cpp: programa em C/C++ que roda modelos de linguagem no próprio computador.
- GGUF: formato de arquivo de modelo usado pelo llama.cpp e por programas compatíveis.
- MTP: cabeça de previsão que o modelo usa para propor tokens à frente, acelerando a geração em decodificação especulativa.

## Para onde ir depois

- Leia a página do modelo, com a tabela completa de testes e a comparação por esforço de raciocínio: https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B
- Veja a versão FP8, se a sua placa tem cerca de 60 GB de memória para ela: https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-FP8
- Veja a versão NVFP4, com cerca de 46 GB: https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-NVFP4
- Veja a versão GGUF, para o llama.cpp: https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF
- Consulte a documentação do vLLM para instalação e receitas de execução: https://github.com/vllm-project/vllm
- Consulte o repositório do llama.cpp para compilar e atualizar o programa: https://github.com/ggml-org/llama.cpp
- Consulte o modelo base Qwen4-35B-A3B para o uso recomendado e os parâmetros de amostragem: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Rode suas próprias tarefas com o modelo atual e com o ThinkingCap, e registre acerto e tokens de saída de cada uma.

## Além do vídeo

- RealWorldQA: acerto de 82,88% para 82,14%, com 826 tokens de saída no original e 625 na ThinkingCap.
- τ²-bench: acerto de 82,30% para 82,40%, média entre os domínios de companhia aérea, varejo e telecom.
- SWE-bench Pro, no subconjunto HARD-51: acerto de 82,35% para 84,31%, com intervalos de ±9,74 e ±14,61 e corte de 24,2%.
- Comparação por esforço: no esforço high, a ThinkingCap fica em 74,08% de acerto contra 75,27% do original em high, com redução média de 56,6% em relação ao original em xhigh.
- Decodificação especulativa com MTP, numa H200 com 3 tokens de rascunho: média de 2,55 tokens aceitos por passo no GPQA-Diamond, contra 2,21 com a versão anterior do MTP.
- Tamanhos dos arquivos GGUF: IQ4_XS com 32,0 GB, Q4_K_M com 35,2 GB, Q6_K com 51,3 GB, Q8_0 com 60,0 GB e BF16 com 112,8 GB. O arquivo de visão (mmproj) tem 0,9 GB.
- Velocidade no llama.cpp, numa H200 NVL com uma requisição: o BF16 decodifica a 132 tokens por segundo e o Q4_K_M a 162, com ganho de cerca de 1,25 vez sobre o BF16 nos arquivos quantizados.
- Distância entre distribuições de próximo token (KL) das versões FP8, NVFP4 e GGUF em relação ao BF16, medida em 358 turnos de modelo, com 186.347 tokens de saída avaliados. É medida de distância, não de acerto.
