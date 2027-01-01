# O Dory2.0 de 4 bilhões da NVIDIA acerta mais sem crescer

_2027-01-01 · noticia_

O Dory2.0 é um modelo de linguagem looped de 4 bilhões de parâmetros da NVIDIA, com cartões de modelo datados de 22 de dezembro de 2026 e relatório técnico publicado em 29 de dezembro na arXiv como 2612.47240. Ele repete um bloco recorrente compartilhado de uma a quatro vezes em cada token, e essa escolha é feita na inferência: os pesos não mudam e nenhum parâmetro novo entra no caminho. Depois de ler esta apostila você sabe qual dos quatro formatos baixar (BF16, NVFP4, GGUF em BF16 e GGUF em NVFP4), onde ajustar o número de voltas em cada engine e o que as notas de 43,3 a 58,6 nos 13 testes realmente sustentam. Você consegue subir o modelo na sua máquina com os comandos de build do llama.cpp e do vLLM prontos para copiar, e sabe medir o efeito do ajuste na sua própria carga. A apostila também marca os limites que o próprio relatório impõe: avaliação feita pela NVIDIA, uma execução por configuração, teto de throughput medido em batch 1 e suporte de runtime ainda em revisão.

## Como usar esta lista

Esta lista reúne os quatro pacotes de pesos que a NVIDIA publicou do Dory2.0 e os caminhos de execução que cada um abre. Todos os formatos carregam o mesmo modelo: 4 bilhões de parâmetros, arquitetura híbrida Gated DeltaProduct com attention, contexto de até 256K tokens, idioma suportado inglês e licença OpenMDW License Agreement, version 1.1. A diferença entre eles está em precisão numérica, tamanho de arquivo e onde rodam.

Serve para três perfis: Quem avalia modelos abertos e quer entender o mecanismo de loop antes de confiar na nota, quem opera IA em produção e precisa comparar custo por tarefa, e quem quer rodar o modelo local, no notebook ou na estação de trabalho, sem montar inferência em nuvem. Cada formato tem uma seção com o que faz, quando escolher e como começar, com o endereço oficial.

Os números desta apostila vêm do relatório técnico e dos cartões de modelo. Onde o relatório apresenta resultado como avaliação dos próprios autores, o texto diz isso, porque a origem do dado muda o peso que você dá a ele.

Fonte: <https://huggingface.co/papers/2612.47240>

## Por onde começar

1. Abra o cartão do formato que você pretende usar e confira as três linhas de ambiente em Model Summary: contexto de até 256K tokens, idiomas suportados em inglês e licença OpenMDW License Agreement, version 1.1. Você sai daqui sabendo se o modelo atende ao seu caso de uso antes de baixar gigabytes.
2. Escolha o pacote pela memória disponível: BF16 para fidelidade numérica, NVFP4 para caber em menos memória de GPU, GGUF em BF16 para rodar local com precisão cheia e GGUF em NVFP4, quantizado em 4 bits.
3. Defina o orçamento de voltas por tipo de tarefa. O cartão recomenda duas voltas como ponto de partida por equilibrar precisão e computação; use uma volta quando o objetivo é o menor cálculo por token gerado e reserve as quatro quando precisão importa mais, principalmente em tarefas agênticas como Terminal-Bench e SWE-bench.
4. Ajuste o número no parâmetro da engine que você usa: n_recurrent_loops no vLLM, via --hf-overrides; num_loops na chamada forward do NeMo AutoModel; --override-kv dory2.num_loops=int:N no llama.cpp, com N de 1 a 4. Um único checkpoint atende às três faixas.
5. Meça latência e custo de ponta a ponta na sua carga antes de fixar o valor. O cartão orienta essa medição porque mais voltas reduzem a quantidade de tokens gerados, e isso mexe na conta final dos dois lados.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## O que a NVIDIA publicou

O Dory2.0 veio em etapas, e cada etapa tem data própria. Os cartões dos quatro pacotes de pesos marcam lançamento em 22 de dezembro de 2026. O relatório técnico, intitulado Dory2.0 4B: A Looped Language Model That Teaches Itself, foi publicado em 29 de dezembro de 2026 e registrado na arXiv como 2612.47240. A página do Hugging Face Papers registra a submissão em 31 de dezembro de 2026, com o trabalho atribuído à organização nvidia.

São oito autores: Faisal Ladhak, Shantanu Acharya, Adi Renduchintala, Brian Chmiel, Santiago Akle Serano, Simeng Sun, Krishna C Puvvada e Boris Ginsburg. Faisal Ladhak e Shantanu Acharya assinam com contribuição igual. A página do paper é um material de divulgação do relatório, então o texto de referência é o abstract dos autores.

O pacote de pesos saiu em BF16, NVFP4 e GGUF, este último em duas variantes de precisão. O cartão declara o modelo pronto para uso comercial ou não comercial, sob o OpenMDW-1.1. A página do projeto fica em research.nvidia.com/labs/nemotron/dory2.0.

Fonte: <https://huggingface.co/papers/2612.47240>

## A arquitetura: camadas GDP e de attention

![As camadas GDP e de attention formam um bloco recorrente compartilhado.](figuras/04-a-arquitetura-camadas-gdp-e-de-attention.png)

_As camadas GDP e de attention formam um bloco recorrente compartilhado._

O Dory2.0 é um modelo híbrido. Ele combina camadas Gated DeltaProduct, abreviada GDP, com camadas de attention, e aplica um bloco recorrente compartilhado de uma a quatro vezes.

A escolha tem consequência direta em memória. As camadas GDP mantêm um estado de tamanho fixo, que não cresce conforme o contexto aumenta. As camadas de attention leem a sequência inteira, e por isso carregam o cache de chaves e valores que cresce com o contexto e com o número de voltas. Um modelo híbrido joga parte do trabalho de manter o estado para as camadas baratas e deixa as caras para onde a leitura completa da sequência é necessária.

Só o bloco recorrente se repete. O treinamento usa o que a NVIDIA chama de Elastic Latent Recurrence, e o cartão descreve o funcionamento assim: o bloco roda k vezes, com k de 1 a 4 escolhido por requisição, cada volta soma de volta a saída do bloco de entrada, chamada de h_in, e recebe o loop conditioning c_i, que codifica a posição dentro das voltas pedidas e o orçamento total. A arquitetura é montada para que a mesma rede possa trabalhar mais ou menos na hora da resposta.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## Como o loop decide o esforço em cada token

Duas peças sustentam o loop. O adaptive-delta update aprende o quanto o estado oculto de cada token avança em cada volta, em vez de aplicar sempre o mesmo passo. O loop conditioning informa ao bloco recorrente em que ponto do número de voltas pedido ele está, junto com o orçamento total. Importante: essa posição é a posição dentro das voltas, não a posição do token na sequência do texto.

Sem o loop conditioning, uma rede recorrente tratariam a segunda e a terceira passada como se fossem a mesma coisa, e repetir não traz informação nova sobre quanto esforço ainda falta. Com ele, o bloco sabe que está na primeira de quatro e age de acordo, o que torna o comportamento previsível quando você muda o orçamento entre requisições.

O efeito prático é que a precisão sobe com o esforço aplicado ao mesmo token. O relatório descreve o ganho como aumento de computação por token sem adicionar parâmetros, e o cartão reforça que o mesmo checkpoint atende a orçamentos diferentes de inferência, sem novo treino e sem trocar de modelo no meio do dia.

Fonte: <https://huggingface.co/papers/2612.47240>

## Os três nomes do ajuste de voltas

![O parâmetro de voltas em cada engine: n_recurrent_loops, num_loops e dory2.num_loops.](figuras/06-os-tres-nomes-do-ajuste-de-voltas.png)

_O parâmetro de voltas em cada engine: n_recurrent_loops, num_loops e dory2.num_loops._

Cada engine expõe o ajuste com um nome diferente, e errar aqui significa rodar com o valor padrão sem perceber. No vLLM, o parâmetro é n_recurrent_loops, passado dentro de --hf-overrides. No NeMo AutoModel, é num_loops na chamada forward do modelo Dory2ForCausalLM, conforme a documentação da NVIDIA. No llama.cpp, é a chave dory2.num_loops, aplicada com --override-kv e aceitando N de 1 a 4.

Um cuidado com o exemplo que circula: o valor 4 que aparece no comando de serviço do vLLM é o valor daquele comando de exemplo, e não um padrão comprovado do arquivo de configuração. Quando você quiser outro orçamento, edite n_recurrent_loops dentro de --hf-overrides no mesmo comando. A documentação do NeMo AutoModel traz a variante de chamada direta, para quem carrega o modelo em Python.

- VLLM: n_recurrent_loops dentro de --hf-overrides, no mesmo dicionário que define recurrent_kv_cache_mode.
- NeMo AutoModel: Num_loops na chamada forward do modelo Dory2ForCausalLM.
- Llama.cpp: --override-kv com a chave dory2.num_loops, no formato int:N, com N de 1 a 4.

```
--override-kv dory2.num_loops=int:2
```

Fonte: <https://docs.nvidia.com/nemo/automodel/nemo-automodel/nemo_automodel/components/models/dory2>

## Os números do loop: de 43,3 a 58,6

No conjunto de 13 benchmarks do relatório, a nota média sai de 43,3 com uma volta e chega a 58,6 com quatro. São números do checkpoint BF16, uma execução por configuração, medidos pela NVIDIA sob um harness consistente, identificado nos cartões como NeMo Gym e NeMo Evaluator SDK. O texto do relatório apresenta essas medições como avaliações do próprio time.

Compare com cautela. Trata-se de média, o que não implica melhora teste a teste, e uma execução por configuração não mede variância. Parte da média vem de uma conversão de unidade: o GDPval é publicado em Elo e entra na média convertido pela fórmula que subtrai 500 e divide por 20. Quem lê a média junto com o Elo puro pode tirar conclusão errada sobre a magnitude do ganho.

- 43,3 é a nota média com uma volta, nos 13 testes do relatório. Serve de linha de base das comparações.
- 55,0 com duas voltas e 57,8 com três. A maior parte do ganho aparece já na segunda passada, o que sustenta a recomendação do cartão de começar com duas.
- 58,6 com quatro voltas, a maior média entre os modelos avaliados no relatório. É comparação de nota média, não disputa tarefa a tarefa.
- Faixa de origem: Todos os números de accuracy saem do checkpoint BF16, com uma execução por configuração. Não são medidos no pacote NVFP4 nem no GGUF.
- GDPval entra convertido de Elo. No cartão, o Elo vai de 651 com uma volta a 943 com quatro; na média do relatório ele aparece depois da conversão (Elo − 500) / 20.

Fonte: <https://huggingface.co/papers/2612.47240>

## Notas por teste no cartão do modelo

O cartão publica a tabela com as quatro configurações de loop lado a lado, e as linhas individuais contam mais que a média. Abaixo, os valores de uma a quatro voltas para o Dory2.0-4B nas linhas que mostram o comportamento com mais clareza.

Duas linhas lembram que a curva não sobe sempre. Terminal-Bench 2.1 pico em 30,8 com três voltas e recua para 30,1 com quatro, e o τ³-Banking faz o mesmo caminho de 20,0 para 19,7. O melhor número de voltas depende do teste, e por isso o cartão manda medir latência e custo na sua workload em vez de adotar o máximo por padrão.

- GDPval (trabalho de conhecimento, Elo): 651, 878, 941 e 943 de uma a quatro voltas.
- Τ³-Banking: 10,7, 18,4, 20,0 e 19,7.
- Terminal-Bench 2.1: 14,5, 25,8, 30,8 e 30,1.
- HLE (Humanity's Last Exam): 8,5, 13,7, 15,7 e 15,8.
- GPQA (ciência em nível de pós-graduação): 65,7, 72,5, 74,6 e 75,6.
- AIME25: 74,8, 91,4, 93,2 e 94,6.
- AIME26: 72,8, 89,6, 91,4 e 93,4.
- IMO-AnswerBench (matemática olímpica): 59,2, 76,6, 81,4 e 82,8.
- SciCode: 20,3, 32,4, 35,2 e 35,2.
- LiveCodeBench v6: 57,8, 72,8, 76,0 e 77,4.
- SWE-bench Verified: 47,1, 61,5, 64,1 e 65,5.
- IFBench (seguimento de instrução): 67,0, 72,7, 75,3 e 76,0.
- AA-LCR (contexto longo): 57,0, 69,2, 72,2 e 73,0.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## A comparação com modelos maiores

O abstract afirma que, ao subir de uma para quatro voltas, o Dory2.0 fica no nível de um modelo com quase nove vezes mais parâmetros totais. O cartão traz a tabela completa com os comparados: Qwen3.5 4B, Qwen3.5 9B, Gemma4 12B, Gemma4 26B-A4B e Qwen3.6 35B-A3B, este último a referência de escala, com quase nove vezes mais parâmetros. Com quatro voltas, a média de 58,6 é a maior entre os modelos avaliados.

A linha de destaque por teste diz onde a virada acontece: com quatro voltas o Dory2.0-4B tem a maior nota entre os comparados em τ³-Banking, AIME25, AIME26, IMO-AnswerBench e AA-LCR. Em outras linhas da mesma tabela o Qwen3.6 35B-A3B segue na frente, caso do GDPval, que fecha em 987 contra 943 do Dory2.0 com quatro voltas.

Recorte necessário: A paridade é de nota média e de destaque em linhas específicas, com a avaliação feita pela NVIDIA. Ela não autoriza dizer que um modelo de 4 bilhões substitui um de dezenas de bilhões em qualquer tarefa, e o argumento que os autores sustentam é outro, o de que mais precisão de raciocínio com menos tokens gerados coloca um modelo pequeno numa faixa antes ocupada por modelos bem maiores.

Fonte: <https://huggingface.co/papers/2612.47240>

## Saída mais curta e custo por tarefa resolvida

O loop muda também o tamanho da resposta. Contra uma volta, o Dory2.0 gera 34%, 42% e 44% menos tokens de saída com duas, três e quatro voltas, na média de todos os benchmarks, com redução de cerca de 50% nas tarefas de matemática e nas agênticas. A explicação do cartão é direta: o cálculo extra por token vai para o raciocínio em espaço latente em vez de virar texto mais longo.

Resposta mais curta não embute conta mais barata. Cada token gerado custa mais computação quando o bloco dá mais voltas, então a economia depende de a resposta resolver a tarefa na primeira. O cartão define custo por tarefa resolvida como a combinação de comprimento de saída, throughput de decodificação e taxa de resolução, relativo a uma volta, com valores abaixo de 1,0× indicando custo menor.

O resultado vem em faixa, e a faixa importa para quem decide orçamento: com duas voltas o custo por tarefa resolvida cai em 10 dos 13 benchmarks, caindo mais que pela metade em SciCode, GDPval e Terminal-Bench 2.1. Com quatro voltas, cai em seis dos 13. Se o seu objetivo é custo, o ponto ótimo está em duas voltas; quatro voltas compra precisão.

- 34% menos tokens de saída com duas voltas, 42% com três e 44% com quatro, contra uma volta, na média de todos os benchmarks.
- Redução de cerca de 50% no comprimento da saída nas tarefas de matemática e nas agênticas.
- Custo por tarefa resolvida menor em 10 de 13 testes com duas voltas e em 6 de 13 com quatro.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF>

## Depth distillation: o modelo treina para menos voltas

Depth distillation é o estágio de pós-treinamento que o relatório introduz. Nela, o modelo rodando com mais voltas funciona como professor dele mesmo rodando com menos voltas. O efeito é uma curva de precisão melhorada em toda a faixa de loop, com o maior ganho exatamente onde a rede tem menos computação: com uma volta, a nota média vai de 38,5 a 43,3.

Esse desenho ataca o modo econômico, a faixa da resposta rápida e barata que quase todo tráfego de produção ocupa. Ajustar o modelo para ela muda o custo por consulta, porque a volta extra deixa de ser o único jeito de chegar à precisão desejada.

As quedas por teste continuam no quadro. O IFBench cai em todas as voltas, o GDPval cai com quatro e o τ³-Banking cai com uma e com quatro. A média subir não apaga o recuo em teste individual, e se a sua métrica é justamente uma dessas, a escolha do orçamento precisa olhar a linha do teste, não a média.

Fonte: <https://huggingface.co/papers/2612.47240>

## Last-loop KV caching

Por padrão, cada volta mantém seu próprio cache KV de attention, e a memória cresce com o número de voltas. O cartão quantify: o caching padrão por volta usa 2,5 vez mais memória KV de attention com quatro voltas do que com uma. O last-loop KV caching troca isso por um único cache por camada recorrente de attention, em que cada volta sobrescreve as entradas da anterior, de modo que o cache guarda apenas chaves e valores da última volta.

O resultado é a memória de atenção parada no tamanho do cenário de uma volta, independentemente de o modelo rodar com quatro, sem reentrenamento. O custo aparece na precisão: cerca de 1,4 ponto a menos na média de 10 testes, com o cartão informando que a accuracy com caching de última volta fica próxima do modo por volta e com comprimentos de saída quase inalterados. As camadas GDP seguem mantendo um estado por volta, que é outra conta.

Para ligar, troque o valor da chave recurrent_kv_cache_mode para last_loop, onde hoje os comandos de serviço trazem per_loop. A sobra de memória vai para onde dói: contexto mais longo ou mais requisições simultâneas, o que costuma ser a restrição real em serving com 256K tokens.

- Memória KV de attention fixa no footprint de uma volta para qualquer contagem de voltas.
- Comparação de referência: O modo por volta usa 2,5 vez mais memória KV de attention com quatro voltas do que com uma.
- Custo medido: Cerca de 1,4 ponto a menos na média de 10 testes.
- Ativação: Recurrent_kv_cache_mode com valor last_loop, no lugar de per_loop.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## Self-speculative decoding

Decodificação especulativa normalmente exige um segundo modelo, pequeno, para rascunhar tokens que o modelo grande valida. O Dory2.0 dispensa essa peça: o mesmo checkpoint rascunha tokens com menos voltas e os valida com o número de voltas da requisição, em uma única passada. No comando de serviço, o método é loop_draft, com num_speculative_tokens em 3 e draft_loops em 1, e a regra é draft_loops ficar abaixo de n_recurrent_loops.

O ganho reportado é de até 1,78 vez o throughput de decodificação da decodificação padrão de quatro voltas, no mesmo checkpoint. O recorte do teto é estreito e precisa acompanhar o número: ele vale em batch 1 com prompts de 8K. Em batch 64, o ganho cai para 1,45 vez. Servir com lote grande é justamente o cenário de produção, então esse é o número a usar na sua estimativa.

Três detalhes de configuração que pegam quem copia o comando: remova --speculative-config para servir sem especulação; com especulação ligada, o prefix caching fica desligado a menos que você passe --enable-prefix-caching; e as entradas de prefix cache ficam separadas por contagem de voltas. O modo especulativo funciona tanto com per_loop quanto com last_loop no caching de KV.

- 1,78 vez o throughput da decodificação padrão de quatro voltas: teto medido em batch 1 com prompts de 8K.
- 1,45 vez em batch 64, o valor mais próximo de um serviço em lote.
- Draft_loops precisa ser menor que n_recurrent_loops, ou a configuração não vale.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## Dory2.0 em BF16

É o pacote com a precisão completa dos pesos em BF16. É a escolha quando há memória de sobra e a prioridade é fidelidade numérica, seja para reproduzir as notas do relatório, seja para observar o comportamento de loop como ele foi medido, já que toda a tabela de benchmarks saiu desse checkpoint.

Os cartões informam 4 bilhões de parâmetros, contexto de até 256K tokens, suporte a inglês, licença OpenMDW License Agreement, version 1.1 e lançamento em 22 de dezembro de 2026, com uso liberado para fins comerciais e não comerciais. Como base de comparação e de avaliação, comece por aqui e só desça de precisão depois de fechar o número de voltas.

- Precisão: BF16, a mais alta publicada.
- Para que serve: Avaliação fiel, reprodução das notas do relatório e serviço com memória folgada.
- Quando escolher: Primeira instalação, comparação de voltas e qualquer medição que você queira confrontar com a tabela do cartão.
- Como começar: Sirva com o comando de vLLM desta apostila, apontando --max-model-len para o contexto que sua GPU aguenta, ou baixe o arquivo GGUF derivado para rodar local.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## Dory2.0 em NVFP4

Este pacote guarda os números do modelo em ponto flutuante de baixa largura. O cartão descreve pesos em NVFP4 e MXFP8, misturados por matriz, com ativações em BF16. É uma representação compacta, feita para caber em menos memória de GPU e liberar banda na placa.

Para quem mantém IA rodando na empresa, este é o pacote do atendimento em volume: menos memória por instância significa mais requisições simultâneas na mesma máquina. A troca é conhecida na quantização, um pouco de precisão numérica por custo de infraestrutura menor, e o relatório mediu a tabela de benchmarks no checkpoint BF16, então confira as notas que importam para você antes de fixar o formato em produção.

- Precisão: NVFP4 e MXFP8 nos pesos, misturados por matriz, com ativações em BF16.
- Para que serve: Caber em menos memória de GPU e sustentar volume de atendimento.
- Quando escolher: Serviço em produção com restrição de memória ou com várias réplicas na mesma máquina.
- Como começar: O cartão traz o comando de serviço idêntico ao do BF16, mudando apenas o nome do repositório, como no bloco abaixo.

```
vllm serve nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4 \
  --dtype bfloat16 \
  --max-model-len 262144 \
  --hf-overrides '{"n_recurrent_loops": 4, "recurrent_kv_cache_mode": "per_loop"}' \
  --speculative-config '{"method": "loop_draft", "num_speculative_tokens": 3, "draft_loops": 1}' \
  --enable-prefix-caching \
  --attention-config '{"backend": "FLASH_ATTN"}' \
  --reasoning-parser nemotron_v3 \
  --tool-call-parser qwen3_coder \
  --enable-auto-tool-choice
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4>

## Dory2.0 GGUF em BF16

O GGUF é o formato que os runtimes locais carregam, e aqui os pesos chegam em BF16. Um detalhe barra a instalação automática: o suporte do Dory2.0 no llama.cpp está em PR no repositório oficial, o ggml-org/llama.cpp#32766, que depende do #32765, então carregar direto em qualquer build atual não funciona. Até o suporte entrar em uma release, o caminho é compilar a partir da fonte habilitada.

O material de instalação usa o branch nemotron-academia, travado na revisão c7a2009584dce855eb7dece379010e89f1ceb521, a mesma que o cartão fixa. O comando abaixo clona esse branch e destaca o commit, criando a pasta llama.cpp-dory exatamente no ponto que carrega o suporte ao loop. A partir daí o ajuste de voltas roda no notebook ou na estação de trabalho, sem montar inferência em nuvem.

Os pesos GGUF ficam num repositório próprio da NVIDIA no Hugging Face, separado do pacote BF16 de servidor. O arquivo usado nos exemplos é o NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16.gguf.

- Precisão: BF16 em contêiner GGUF.
- Para que serve: Execução local com fidelidade, em laptop ou workstation.
- Quando escolher: Você quer testar o loop na sua máquina, sem servidor, e tem memória para os pesos em BF16.
- Como começar: Clone o branch travado no commit, compile o llama-server e baixe o arquivo GGUF para a pasta do build.

```
git clone --branch nemotron-academia https://github.com/shan18/llama.cpp.git llama.cpp-dory && cd llama.cpp-dory && git checkout --detach c7a2009584dce855eb7dece379010e89f1ceb521
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF>

## Dory2.0 GGUF em NVFP4

É o pacote GGUF já quantizado em NVFP4, um dos quatro formatos de pesos liberados. Atende a quem tem pouca memória disponível e ainda assim quer subir o número de voltas numa consulta difícil, porque o ajuste de esforço continua disponível no mesmo arquivo.

A troca é uma linha de configuração, com o número escolhido de 1 a 4, e o exemplo oficial usa 2. O bloco abaixo é o parâmetro aplicado no llama.cpp. Um único checkpoint cobre orçamentos diferentes de inferência, então você não troca de modelo no meio do dia e muda apenas o esforço pedido por consulta.

No vLLM o suporte também está em revisão, o que exige instalar de um branch específico em vez de usar a release. O nome do parâmetro muda para n_recurrent_loops, e no modo especulativo os ajustes de rascunho, loop_draft e draft_loops, ficam abaixo dele.

- Precisão: NVFP4 em contêiner GGUF, formato de 4 bits.
- Para que serve: Rodar com pouca memória e ainda poder escolher quantas voltas fazer.
- Quando escolher: Hardware limitado, teste de subida de voltas em consulta difícil, protótipo rápido.
- Como começar: Aplique o parâmetro abaixo no comando do llama-server e ajuste o número conforme a tarefa, entre 1 e 4.

```
--override-kv dory2.num_loops=int:2
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4-GGUF>

## Instalando o vLLM com suporte ao Dory2.0

1. Confirme que o suporte ainda está em revisão no vllm-project/vllm#69214. Enquanto não entrar em uma release, o cartão manda instalar do branch dory2-rebase-20261103, que adiciona o modelo Dory2.0, contagem de voltas por requisição, last-loop KV caching e self-speculative decoding com prefix caching.
2. Rode o bloco abaixo. VLLM_USE_PRECOMPILED=1 reaproveita os kernels vLLM pré-compilados do commit upstream em que o branch se baseia, o 0b5a44fe08, evitando compilação local de CUDA.
3. Resultado esperado: O pip instala um vLLM com suporte ao Dory2.0 e o comando vllm serve fica disponível no mesmo ambiente, sem build de kernel na sua máquina.

```
VLLM_USE_PRECOMPILED=1 \
VLLM_PRECOMPILED_WHEEL_COMMIT=0b5a44fe08c86883a71223ec2920865ca5c1a227 \
pip install "git+https://github.com/fladhak/vllm.git@dory2-rebase-20261103"
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## Servindo o Dory2.0 no vLLM

1. Suba o servidor com o bloco abaixo. Resultado esperado: o endpoint local no ar, carregando o checkpoint BF16 com quatro voltas e caching por volta.
2. Ajuste o contexto com consciência: 262144 é o contexto validado de 256K tokens. Abaixe --max-model-len se você estiver com memória apertada ou quiser folga de KV cache em concorrência alta.
3. Para mudar o orçamento de voltas, edite n_recurrent_loops dentro de --hf-overrides. Para trocar para o caching de última volta, troque per_loop por last_loop no mesmo dicionário.
4. Para servir sem especulação, remova a linha --speculative-config inteira. Para servir sem prefix caching, deixe de passar --enable-prefix-caching, já que com especulação o prefix caching vem desligado.

```
vllm serve nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 \
  --dtype bfloat16 \
  --max-model-len 262144 \
  --hf-overrides '{"n_recurrent_loops": 4, "recurrent_kv_cache_mode": "per_loop"}' \
  --speculative-config '{"method": "loop_draft", "num_speculative_tokens": 3, "draft_loops": 1}' \
  --enable-prefix-caching \
  --attention-config '{"backend": "FLASH_ATTN"}' \
  --reasoning-parser nemotron_v3 \
  --tool-call-parser qwen3_coder \
  --enable-auto-tool-choice
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## Compilando o llama.cpp no Apple Silicon

1. Instale o Homebrew e as Command Line Tools da Apple antes de começar, com xcode-select --install, e depois as dependências do build. Resultado esperado: cmake, openssl@3 e git disponíveis no PATH.
2. Clone o branch nemotron-academia e destaque o commit travado. Resultado esperado: a pasta llama.cpp-dory existe e está exatamente na revisão c7a2009584dce855eb7dece379010e89f1ceb521, que é a que carrega o suporte ao loop.
3. Configure e compile o target llama-server. O build usa Metal e uma interface de navegador pré-compilada, e não exige ambiente Python nem build de JavaScript para rodar o servidor.
4. Baixe o checkpoint NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16.gguf e coloque dentro de llama.cpp-dory/.
5. Rode o comando de listagem de dispositivos. Resultado esperado: a saída reporta a GPU Apple antes de você subir o servidor; se reportar só a CPU, o build não pegou Metal e a inferência vai arrastar.

```
xcode-select --install
brew install cmake openssl@3
git clone --branch nemotron-academia https://github.com/shan18/llama.cpp.git llama.cpp-dory
cd llama.cpp-dory
git checkout --detach c7a2009584dce855eb7dece379010e89f1ceb521
HF_UI_VERSION=b12110 cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DCMAKE_OSX_SYSROOT="$(xcrun --show-sdk-path)" \
  -DGGML_METAL=ON -DGGML_METAL_EMBED_LIBRARY=ON \
  -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=Apple \
  -DLLAMA_BUILD_SERVER=ON \
  -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF -DLLAMA_BUILD_APP=OFF \
  -DLLAMA_BUILD_UI=OFF -DLLAMA_USE_PREBUILT_UI=ON \
  -DLLAMA_OPENSSL=ON -DOPENSSL_ROOT_DIR="$(brew --prefix openssl@3)"
cmake --build build --target llama-server --parallel
./build/bin/llama-server --list-devices
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF>

## Subindo o servidor local no llama.cpp

1. Execute o bloco a partir de llama.cpp-dory/, com o arquivo GGUF na pasta. Resultado esperado: servidor local em 127.0.0.1 na porta 8080, com dois voltas e raciocínio ligado.
2. Confirme no log do servidor que a chave dory2.num_loops foi aplicada com o valor que você pediu. Se o valor não aparecer, o override não foi lido e você está rodando com o padrão do arquivo.
3. Para testar outro orçamento, mude apenas o número em dory2.num_loops e reinicie o servidor, sem baixar outro checkpoint. A chave recurrent_kv_cache_mode aceita per_loop no exemplo, e last_loop é o modo que trava a memória de attention no footprint de uma volta.
4. No Linux com CUDA, o mesmo servidor vem de build-cuda/bin/llama-server, com --ctx-size 32768 no exemplo do cartão e a variável LD_LIBRARY_PATH apontando para o diretório de saída do build.

```
./build/bin/llama-server \
  -m ./NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16.gguf \
  --alias dory \
  --host 127.0.0.1 --port 8080 \
  -ngl 999 \
  --ctx-size 4096 --parallel 1 \
  --batch-size 512 --ubatch-size 512 \
  --cache-type-k f16 --cache-type-v f16 \
  --flash-attn on \
  --no-context-shift \
  --jinja --reasoning on \
  --temp 1.0 --top-p 0.95 --top-k 0 --min-p 0 --repeat-penalty 1 \
  --override-kv "dory2.num_loops=int:2,dory2.recurrent_kv_cache_mode=str:per_loop"
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF>

## Compilando o llama.cpp no Linux com CUDA

1. Separe os pré-requisitos: Linux com GPU NVIDIA suportada e driver atual, CUDA toolkit, compilador C/C++, CMake e Git. Rode os comandos do diretório que vai conter a pasta llama.cpp-dory/.
2. Clone o branch, destaque o commit travado, configure o build com CUDA e compile o llama-server, como no bloco abaixo. Para uma NVIDIA GB300, adicione -DCMAKE_CUDA_ARCHITECTURES=103 à configuração; em outra GPU, ajuste para a capacidade de computação CUDA do modelo ou omita a opção para detecção nativa.
3. Exporte a variável que faz o binário encontrar as bibliotecas do build antes de chamar o servidor.
4. Resultado esperado: O comando de listagem reporta a GPU NVIDIA. Sem essa linha no output, o servidor vai rodar em CPU e os números de throughput não valem para nada.

```
git clone --branch nemotron-academia https://github.com/shan18/llama.cpp.git llama.cpp-dory
cd llama.cpp-dory
git checkout --detach c7a2009584dce855eb7dece379010e89f1ceb521
HF_UI_VERSION=b12110 cmake -S . -B build-cuda \
  -DCMAKE_BUILD_TYPE=Release \
  -DGGML_CUDA=ON -DGGML_CUDA_GRAPHS=ON \
  -DGGML_NATIVE=OFF \
  -DLLAMA_BUILD_SERVER=ON \
  -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF -DLLAMA_BUILD_APP=OFF \
  -DLLAMA_BUILD_UI=OFF -DLLAMA_USE_PREBUILT_UI=ON
cmake --build build-cuda --target llama-server --parallel
export LD_LIBRARY_PATH="$PWD/build-cuda/bin${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
./build-cuda/bin/llama-server --list-devices
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF>

## Onde ler e baixar

O relatório completo está na arXiv como 2612.47240, e o PDF abre pela página do Hugging Face Papers, que reúne também a discussão e os links dos quatro pacotes de pesos. A página do projeto fica em research.nvidia.com/labs/nemotron/dory2.0, e a documentação do NeMo AutoModel documenta o modelo Dory2 com o parâmetro num_loops na chamada forward.

Quem mantém agentes no terminal pode puxar o texto do relatório para dentro do agente com o comando abaixo, o que é útil para fazer perguntas longas sobre o documento sem copiar nada à mão. Se o seu HF CLI estiver desatualizado, a própria página traz a linha de instalação.

Um cuidado de leitura: O resumo automático que aparece no topo da página do paper é gerado pelo modelo deepseek-ai/DeepSeek-V4.1-Flash, externo ao trabalho. Ele serve de índice, e a referência continua sendo o abstract dos autores. A página também lista 7 modelos que citam o relatório.

- ArXiv: https://arxiv.org/abs/2612.47240
- Página do paper: Https://huggingface.co/papers/2612.47240
- Página do projeto: Https://research.nvidia.com/labs/nemotron/dory2.0
- Documentação do modelo no NeMo AutoModel: https://docs.nvidia.com/nemo/automodel/nemo-automodel/nemo_automodel/components/models/dory2
- Suporte no llama.cpp: Https://github.com/ggml-org/llama.cpp/pull/32766, dependendo de https://github.com/ggml-org/llama.cpp/pull/32765

```
hf papers read 2612.47240
curl -LsSf https://hf.co/cli/install.sh | bash
```

Fonte: <https://huggingface.co/papers/2612.47240>

## Cuidados

Antes de baixar qualquer pacote, passe as três condições de ambiente que o cartão impõe. O contexto validado chega a 256K tokens, o idioma suportado é só inglês e o uso segue a OpenMDW License Agreement, version 1.1, que permite uso comercial e não comercial. Uma aplicação em outro idioma precisa de teste próprio antes de entrar em produção.

- As notas de accuracy vêm do checkpoint BF16, com uma execução por configuração, medidas pela NVIDIA sob harness próprio. NVFP4 e GGUF não têm tabela própria nesta documentação, então a nota do BF16 não é promessa para os pacotes quantizados.
- A avaliação é dos próprios autores, e o texto do relatório usa essa formulação. Isso não invalida o resultado, mas significa que não há medição independente publicada.
- O ganho de throughput de 1,78 vez é teto, medido contra a decodificação padrão de quatro voltas do mesmo checkpoint, em batch 1 com prompts de 8K. Em batch 64 o número é 1,45 vez.
- A paridade com o Qwen3.6 35B-A3B, de quase nove vezes mais parâmetros totais, é de nota média. O Qwen3.6 35B-A3B mantém a frente em linhas individuais como GDPval, com 987 contra 943.
- Mais voltas não garantem mais acerto em cada teste. Terminal-Bench 2.1 recua de 30,8 para 30,1 entre a terceira e a quarta volta, o τ³-Banking de 20,0 para 19,7, e o IFBench recua em todas as voltas no quadro da depth distillation.
- Custo por tarefa resolvida favorece duas voltas, com queda em 10 de 13 testes, contra 6 de 13 com quatro. Reduzir 44% a saída não implica conta menor, porque cada token passa a custar mais computação.
- O last-loop KV caching cobra cerca de 1,4 ponto na média de 10 testes em troca de memória de attention travada no tamanho de uma volta.
- O suporte de runtime ainda está em revisão nos dois caminhos, com PRs abertos no llama.cpp e no vLLM. Branch travado em commit específico pode mudar, e um build montado hoje pode quebrar na atualização de amanhã.
- Antes de confiar no build local, confira a saída de --list-devices: ela precisa reportar a GPU Apple ou a GPU NVIDIA. Rodar em CPU invalida qualquer comparação de throughput.
- Confira a licença e o idioma no cartão do pacote que você baixou, e não presuma que o GGUF em NVFP4 herda as notas medidas no BF16.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16>

## Glossário

- Modelo looped: Modelo de linguagem que executa o mesmo trecho de rede mais de uma vez por token, ganhando computação em vez de ganhar parâmetros.
- Bloco recorrente compartilhado: Conjunto de camadas reutilizado, com os mesmos pesos, a cada volta pedida na requisição.
- Gated DeltaProduct (GDP): Tipo de camada que mantém um estado de tamanho fixo, que não cresce com o contexto.
- Attention: Camada que lê a sequência inteira para calcular dependências, e que por isso consome cache KV proporcional ao contexto.
- Estado oculto: A representação interna de um token enquanto a rede processa; é sobre ela que o loop aplica esforço extra.
- Adaptive-delta update: Regra que aprende o quanto o estado oculto de cada token avança em cada volta.
- Loop conditioning: Sinal que informa ao bloco recorrente em que ponto das voltas pedidas ele está e qual é o orçamento total.
- Depth distillation: Pós-treinamento em que a versão do modelo com mais voltas ensina a versão com menos voltas.
- Last-loop KV caching: Caching que mantém um único cache de attention por camada, sobrescrito a cada volta, travando a memória no tamanho de uma volta.
- Self-speculative decoding: O mesmo checkpoint rascunha tokens com menos voltas e valida com o número de voltas da requisição, sem modelo de rascunho separado.
- BF16: Formato numérico de 16 bits com alcance de ponto flutuante, a precisão cheia dos pesos neste lançamento.
- NVFP4: Formato de ponto flutuante de 4 bits, usado para comprimir pesos e caber em menos memória de GPU.
- GGUF: Formato de arquivo de pesos usado por runtimes locais como o llama.cpp.
- Checkpoint: O arquivo com os pesos treinados; aqui um único checkpoint cobre os orçamentos de 1 a 4 voltas.
- Throughput de decodificação: Quantidade de tokens gerados por unidade de tempo no serviço.
- Elo: Sistema de pontuação por confronto usado no GDPval; a média do relatório converte esse valor subtraindo 500 e dividindo por 20.
- OpenMDW 1.1: Licença aberta de modelo, que autoriza uso comercial e não comercial.
- Harness de avaliação: O conjunto de ferramentas que roda os testes; aqui NeMo Gym e NeMo Evaluator SDK.

Fonte: <https://huggingface.co/papers/2612.47240>

## Para onde ir depois

- Baixe o GGUF em NVFP4, formato comprimido de 4 bits, e suba o servidor local com o número de voltas desejado (de 1 a 4).
- Rode a mesma consulta com 1, 2, 3 e 4 voltas e anote nota, comprimento da resposta e tempo. Você vai ver na sua máquina onde a curva do seu caso achata.
- Compare custo por tarefa resolvida na sua carga, não o custo por token: a vantagem aparece em duas voltas e parte dela se perde em quatro.
- Leia a seção de benchmarks do cartão e confira as linhas dos testes que importam para o seu produto, já que a média esconde recuos individuais.
- Acompanhe os PRs do suporte nos runtimes, ggml-org/llama.cpp#32766 e vllm-project/vllm#69214, para saber quando sair do branch travado e voltar para a release.
- Teste o modo especulativo e o caching de última volta separadamente, medindo ganho de throughput e o custo de cerca de 1,4 ponto antes de combinar os dois.
- Estude o Dory1.0-4B, citado entre os trabalhos relacionados na página do paper, para entender de onde veio a linha de modelos looped da NVIDIA.

Fonte: <https://research.nvidia.com/labs/nemotron/dory2.0>

## Além do vídeo

- As linhas completas de Qwen3.5 4B, Qwen3.5 9B, Gemma4 12B e Gemma4 26B-A4B na tabela de benchmarks do cartão, com a leitura de que o Qwen3.6 35B-A3B lidera GDPval, GPQA e SWE-bench Verified.
- A contagem de upvotes da página do paper no momento da coleta, que varia entre os registros feitos.
- Os trabalhos relacionados sugeridos na página do paper: LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine (2026), Post-Training Loops Work in Hybrid LLMs (2026), ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models (2026), LooM: Loop-Invariant Memory for Causal Encoder-Decoder Language Models (2026), Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models (2026) e OmegaLoop: Towards Scalable Deep Looping in Language Models (2026).
- O contador de modelos e Spaces que citam o paper na página do Hugging Face, com 7 modelos listados no momento da coleta.
