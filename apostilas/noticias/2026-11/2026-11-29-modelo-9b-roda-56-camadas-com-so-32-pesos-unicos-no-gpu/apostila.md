# Modelo 9B roda 56 camadas com só 32 pesos únicos no GPU

_2026-11-29 · noticia_

O SenseNova-Loop-9B é um modelo de pesos abertos que guarda 32 camadas únicas na GPU e executa 56 camadas por passo, porque repete as 24 camadas do meio com os mesmos pesos. Esta apostila explica como esse truque funciona, o que são as hiperconexões mHC e a atenção híbrida, e como ler os números divulgados contra a versão Preview e contra o Qwen3.8-27B. Você vai saber comparar parâmetros guardados com cálculo executado, estimar a memória de GPU para cada tamanho de contexto e instalar as bibliotecas para carregar o modelo.

## O fato

A SenseTime anunciou em 17 de novembro de 2026 a versão final do SenseNova-Loop-9B, um modelo de pesos abertos com cerca de 9 bilhões de parâmetros. O lançamento chega depois da versão SenseNova-Loop-9B-Preview, publicada em 31 de outubro de 2026. Em 18 de novembro, o repositório passou a listar também os links das versões quantizadas AWQ e GGUF.

A ideia central: o modelo tem 32 camadas de decodificador distintas, mas executa 56 camadas a cada passagem para a frente (forward pass). Isso acontece porque as 24 camadas do meio rodam duas vezes em sequência, com os mesmos pesos. A SenseTime afirma que, com só 9B parâmetros, o modelo fica competitivo com o Qwen3.8-27B em vários benchmarks.

O modelo aceita texto e imagens e gera texto. Foi desenhado para raciocínio complexo, programação, uso de ferramentas e tarefas multimodais, com contexto de até 512K tokens.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Por que isso importa

Quem roda modelos localmente conhece o gargalo: a memória da placa de vídeo costuma acabar antes de a qualidade chegar onde se quer. Modelos maiores têm mais camadas, e cada camada tem seus próprios pesos, que precisam caber na GPU. A conta normal é: mais profundidade, mais memória.

O SenseNova-Loop-9B separa duas coisas que costumam andar juntas. A memória de pesos depende de quantas camadas únicas existem (32). O trabalho de cálculo depende de quantas camadas são executadas (56). Ao reaproveitar os mesmos pesos numa segunda passada, o modelo ganha computação sem ocupar mais memória de pesos.

Por isso, ao avaliar um modelo, vale olhar duas colunas: parâmetros, que dizem o que fica guardado, e execuções de camada por passo, que dizem o que o modelo calcula. Um modelo de 9B que calcula como um modelo maior muda a comparação com rivais de 27B.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## O mecanismo: 24 camadas rodam duas vezes

![A entrada passa pelo bloco das camadas 4 a 27 duas vezes antes da saída.](figuras/03-o-mecanismo-24-camadas-rodam-duas-vezes.png)

_A entrada passa pelo bloco das camadas 4 a 27 duas vezes antes da saída._

A entrada passa primeiro pelas camadas 0 a 3. Em seguida, atravessa duas vezes o mesmo bloco de camadas 4 a 27, que são as 24 camadas do meio. Por fim, passa pelas camadas 28 a 31 e pela cabeça de saída. Chamando o bloco repetido de B e a sua entrada de h, a computação em loop se escreve B(B(h)): a saída da primeira passada vira a entrada da segunda.

Em cada forward pass, o modelo faz 56 computações de camada guardando 32 conjuntos de pesos.

Exemplo: imagine um revisor que lê um texto inteiro e depois relê o miolo dele com o mesmo critério, sem chamar um segundo revisor. O critério (os pesos) é um só; o esforço de leitura (o cálculo) dobrou no trecho central. Cada token atravessa as 56 execuções antes de sair.

Como o modelo faz 56 execuções contra as 32 de um modelo comum com 32 camadas, o cálculo por passo é cerca de 1,75 vez maior (56 dividido por 32). Você paga em computação e mantém enxuta a memória de pesos. Em termos de parâmetros, a ficha técnica traz cerca de 9B de parâmetros totais e cerca de 14,6B de parâmetros equivalentes na inferência.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Hiperconexões com restrição de variedade (mHC)

O loop não trabalha sozinho. O projeto o combina com hiperconexões com restrição de variedade (manifold-constrained hyper-connections, mHC), com o objetivo de ampliar a profundidade de cálculo dentro de um orçamento compacto de parâmetros. A versão final mantém a arquitetura em loop e as duas correntes de mHC que já existiam na Preview.

Dentro do bloco em loop, o mHC usa duas correntes residuais (residual streams) para carregar informação em volta das camadas. Mapeamentos aprendidos definem como cada camada lê dessas correntes, como mistura informação entre elas e como escreve a saída de volta no estado residual. Você pode imaginar dois conjuntos de estados ocultos carregados em paralelo.

O mapa de mistura entre as correntes é restringido por normalização de Sinkhorn, com 20 iterações na configuração do modelo. Essa normalização repetida de linhas e colunas limita como a informação se mistura entre as duas correntes. Atenção a uma confusão possível: as 20 iterações são internas ao mHC e não têm relação com as duas passadas pelo bloco em loop.

O intervalo de camadas do loop, o número de passadas e os parâmetros de roteamento do mHC definem juntos a configuração de execução do checkpoint. Uma implementação de inferência compatível precisa carregar esses parâmetros e manter a mesma ordem de cálculo. Na ficha técnica, o backbone usa precisão BF16 e os parâmetros de roteamento do mHC usam FP32.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Atenção híbrida e ficha técnica

O decodificador alterna atenção linear e atenção completa num padrão de quatro camadas: três camadas de atenção linear seguidas de uma de atenção completa. As fronteiras do loop (camadas 4 a 27) coincidem com grupos completos de quatro camadas, então as duas passadas preservam o mesmo padrão de atenção.

O treinamento incluiu texto, imagens, código e trajetórias de uso de ferramentas, com o contexto estendido a 512K tokens.

- Arquitetura: decodificador multimodal autorregressivo, com bloco em loop e mHC de duas correntes.
- Camadas distintas do decodificador: 32; execuções por forward pass: 56.
- Intervalo do loop e passadas: [4, 28) com 2 passadas, pesos compartilhados.
- Dimensão oculta: 4.096; dimensão da camada feed-forward: 12.288.
- Vocabulário: 248.320 tokens.
- Cabeças de atenção completa e cabeças KV: 16 e 4.
- Correntes residuais do mHC: 2; iterações de Sinkhorn: 20.
- Entrada: texto e imagens; saída: texto; contexto: 512K tokens.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Os números

![Resultados divulgados pela SenseTime: a versão final contra a Preview em três testes.](figuras/06-os-numeros.png)

_Resultados divulgados pela SenseTime: a versão final contra a Preview em três testes._

Todos os resultados abaixo foram divulgados pela própria SenseTime, no repositório oficial e no anúncio. Eles não são resultados de uma avaliação independente. A SenseTime diz que a versão final supera a Preview nos sete benchmarks mostrados.

- NL2Repo: de 19,91 na Preview para 41,36 na versão final.
- AutomationBench: de 14,33 para 36,67. Contra o Qwen3.8-27B, a versão final empata com os mesmos 36,67.
- GAIA: de 37,86 para 69,90 contra a Preview.
- Terminal-Bench 2.1: de 40,45 para 59,55 contra a Preview.
- AIDABench: 65,31 do SenseNova-Loop-9B contra 65,01 do Qwen3.8-27B.
- NL2Repo contra o Qwen3.8-27B: 41,36 contra 44,60, ou seja, o rival de 27B ainda fica à frente nesse teste.
- BIRD: 72,34, que fica 0,96 ponto percentual acima dos 71,38 da Preview.
- O que não dá para concluir: que o modelo supera o Qwen3.8-27B em geral. A comparação vale para os benchmarks citados, e há empate e derrota entre eles.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Loop scaling: o que acontece com mais passadas

A equipe testou quantas vezes repetir o bloco. Usando o modelo 9B original com uma única passada (Loop 1) como base, variou o número de loops mantendo dados de treino e demais ajustes. O desempenho melhora nas quatro tarefas avaliadas, com os melhores resultados em três ou quatro loops.

AIDABench-QA e Workbuddy-office têm o pico em três loops, com ganho de 6,42% e 16,93% sobre a base. LiveCodeBench V6 e a visualização de dados do AIDABench têm o pico em quatro loops, com ganho de 8,10% e 8,55%. Ir de dois para quatro loops melhora o LiveCodeBench V6 em 1,04 ponto percentual e a visualização de dados do AIDABench em 1,35 ponto percentual.

Para equilibrar eficiência de inferência, a Preview e a versão final usam dois loops por padrão. Os testes cobrem de um a quatro loops, e a equipe diz que pretende explorar arquiteturas de Dynamic Loop, que ajustam o número de loops a cada entrada conforme a complexidade da tarefa.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Memória e implantação enxuta

![Estimativa do projeto de memória de GPU para pesos de 4 bits em diferentes contextos.](figuras/08-memoria-e-implantacao-enxuta.png)

_Estimativa do projeto de memória de GPU para pesos de 4 bits em diferentes contextos._

A arquitetura compartilhada usa cerca de 9B de parâmetros distintos. Com quantização de pesos em 4 bits, os pesos ocupam cerca de 4,9 GB. Usar cache KV em 8 ou 4 bits reduz ainda mais a memória em contexto longo. Com pesos em 4 bits e cache KV de 8 bits, a inferência multimodal com contexto de 256K exige cerca de 15 GiB de GPU.

A tabela abaixo traz a estimativa de memória mínima de GPU para implantação, em GiB. Ela é estimativa do projeto, não garantia para todo hardware.

- Contexto de 64K: cerca de 10 GiB com cache KV de 8 bits e cerca de 9 GiB com cache de 4 bits.
- Contexto de 128K: cerca de 12 GiB com cache de 8 bits e cerca de 10 GiB com cache de 4 bits.
- Contexto de 256K: cerca de 15 GiB com cache de 8 bits e cerca de 12 GiB com cache de 4 bits.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Quais pesos baixar

O modelo tem três formatos de pesos. O BF16 traz os pesos da versão final em Safetensors, no Hugging Face e no ModelScope. O AWQ é a versão de 4 bits, publicada no lançamento para facilitar a implantação, e vem com o rascunho MTP correspondente. O GGUF traz as variantes BF16, Q8_0, Q5_K_M e Q4_K_M.

A licença é Apache-2.0, que permite baixar e rodar o modelo por conta própria.

- BF16: https://huggingface.co/sensenova/SenseNova-Loop-9B e https://modelscope.cn/models/sensenova/SenseNova-Loop-9B
- AWQ de 4 bits: https://huggingface.co/sensenova/SenseNova-Loop-9B-AWQ
- GGUF: https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF
- Código: https://github.com/OpenSenseNova/SenseNova-Loop

Fonte: <https://huggingface.co/sensenova/SenseNova-Loop-9B>

## O que muda para você

Para quem escolhe um modelo local, a regra prática passa a ser comparar execuções por passo ao lado dos parâmetros. Dois modelos com tamanho parecido em disco podem calcular quantidades bem diferentes por token.

Exemplo: imagine que você tem uma GPU com cerca de 15 GiB livres. Pela estimativa do projeto, essa memória comporta a versão de 4 bits com cache KV de 8 bits em contexto de 256K. Para contextos de 64K, a estimativa cai para cerca de 10 GiB. A escolha de contexto e de cache KV muda o que cabe na sua placa.

Também muda a expectativa de velocidade: como cada token passa por 56 execuções de camada, o cálculo por passo é maior que o de um modelo de 32 camadas sem loop. Os pesos abertos sob Apache-2.0 permitem testar isso na sua própria máquina.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## O que fazer hoje

1. Instale uma versão do PyTorch compatível com a sua CUDA, seguindo https://pytorch.org/get-started/locally/. Resultado esperado: o PyTorch importa sem erro no Python. O ambiente verificado pelo projeto na Preview usa PyTorch 2.11.0 e CUDA 13.0.
2. Instale as demais dependências com o comando da próxima seção. Resultado esperado: transformers 5.18.0, accelerate e safetensors instalados.
3. Baixe o modelo de https://huggingface.co/sensenova/SenseNova-Loop-9B (BF16) ou a versão AWQ de https://huggingface.co/sensenova/SenseNova-Loop-9B-AWQ para GPU menor. Resultado esperado: um diretório com configuração, tokenizador, chat template, código customizado do modelo e todos os shards de pesos.
4. Carregue o modelo com Transformers usando trust_remote_code=True, que carrega a implementação customizada SenseNova Loop. Resultado esperado: o modelo responde a uma pergunta simples, como 13 vezes 7.
5. Se for servir o modelo, escolha um motor de inferência (LightLLM, SGLang ou vLLM) e use a versão indicada pelo projeto. Resultado esperado: um servidor que responde a requisições compatíveis com a API da OpenAI.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Comando de instalação das bibliotecas

Depois de instalar o PyTorch compatível com a sua CUDA, este é o comando do repositório oficial para instalar as demais dependências.

```
python -m pip install "transformers==5.18.0" accelerate safetensors
```

Fonte: <https://huggingface.co/sensenova/SenseNova-Loop-9B>

## Servir o modelo AWQ no vLLM

Para texto, o projeto indica compilar o vLLM a partir do branch SenseNova Loop do PR #64832 do vLLM, que suporta o checkpoint AWQ publicado. O comando abaixo serve o checkpoint AWQ de 4 bits em uma única GPU; o vLLM detecta o AWQ pela configuração do checkpoint.

O projeto avisa que os comandos de implantação foram adaptados dos exemplos da Preview e que as versões de motor e configurações da versão final serão atualizadas junto com o modelo.

```
vllm serve sensenova/SenseNova-Loop-9B-AWQ \
 --served-model-name sensenova_loop \
 --dtype bfloat16
```

Fonte: <https://huggingface.co/sensenova/SenseNova-Loop-9B>

## O que conferir

- Os números de benchmark vêm da SenseTime. Fato é o que ela divulgou; que o modelo se comporte assim no seu caso de uso é hipótese até você testar.
- A comparação com o Qwen3.8-27B tem empate (AutomationBench), vantagem mínima (AIDABench, 65,31 contra 65,01) e desvantagem (NL2Repo, 41,36 contra 44,60). Leia por benchmark, sem generalizar.
- Parâmetros guardados não são custo de cálculo: cada token passa por 56 execuções de camada, cerca de 1,75 vez o cálculo de um modelo de 32 camadas sem loop.
- A memória de GPU da tabela é estimativa mínima e depende do tamanho do contexto e do tipo de cache KV (8 ou 4 bits).
- O diretório do modelo precisa conter configuração, tokenizador, chat template, código customizado e todos os shards de pesos, e o carregamento exige trust_remote_code=True. Esse parâmetro executa código do repositório do modelo, então baixe só de fontes oficiais.
- O ambiente verificado pelo projeto usa Transformers 5.18.0, PyTorch 2.11.0 e CUDA 13.0, medidos na Preview. Versões diferentes podem se comportar de outro jeito.
- No SGLang e no vLLM, o projeto indica versões que vêm de pull requests (PR #47281 do SGLang e PR #64832 do vLLM), e não das versões comuns dos motores.
- O repositório pede que uma implementação de inferência compatível preserve a ordem de cálculo e carregue os parâmetros de loop e de mHC. Implementações que ignorem isso não reproduzem o modelo.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Glossário

- Pesos abertos: parâmetros do modelo publicados para qualquer pessoa baixar e rodar, aqui sob licença Apache-2.0.
- Camada de decodificador: bloco de cálculo do modelo. Cada camada distinta tem seus próprios pesos.
- Forward pass: uma passagem completa da entrada pelo modelo até a saída.
- Looped block (bloco em loop): trecho de camadas executado mais de uma vez com os mesmos pesos. Aqui, as camadas 4 a 27 rodam duas vezes.
- mHC (hiperconexões com restrição de variedade): mecanismo que usa correntes residuais paralelas e mapeamentos aprendidos para misturar informação dentro do bloco em loop.
- Corrente residual: caminho que carrega o estado oculto em volta das camadas. O modelo usa duas.
- Normalização de Sinkhorn: normalização repetida de linhas e colunas que restringe a mistura entre as correntes. A configuração usa 20 iterações.
- Atenção linear e atenção completa: dois tipos de atenção, alternados em grupos de quatro camadas (três lineares e uma completa).
- Cache KV: memória que guarda dados de tokens anteriores para acelerar a geração em contexto longo.
- Quantização: representar os pesos com menos bits, como 4 bits, para ocupar menos memória.
- AWQ: formato de quantização de 4 bits publicado oficialmente para este modelo.
- GGUF: formato de arquivo de pesos, com variantes BF16, Q8_0, Q5_K_M e Q4_K_M.
- BF16: formato numérico de 16 bits usado no backbone do modelo.
- Parâmetros equivalentes na inferência: contagem que considera as camadas repetidas, cerca de 14,6B contra cerca de 9B de parâmetros totais.
- Preview: versão anterior do modelo, SenseNova-Loop-9B-Preview, lançada em 31 de outubro de 2026.

## Para onde ir depois

- Leia o repositório oficial em https://github.com/OpenSenseNova/SenseNova-Loop, que traz a ficha técnica, os exemplos de implantação e as instruções de treino.
- Carregue o modelo com Transformers e rode a pergunta de teste com o modo de raciocínio ligado e desligado (enable_thinking).
- Compare a versão AWQ de 4 bits com a BF16 no seu hardware, anotando memória usada e tempo de resposta.
- Pratique a leitura de benchmarks: para cada número divulgado, anote contra qual modelo ele foi comparado e em qual teste.
- Para ajustar o modelo, veja os exemplos SenseNova-Loop em OpenSenseNova/torchtitan, indicados pelo projeto para fine-tuning.

Fonte: <https://github.com/OpenSenseNova/SenseNova-Loop>

## Além do vídeo

- Atenção híbrida: três camadas de atenção linear e uma de atenção completa em cada grupo de quatro.
- Resultados do loop scaling de um a quatro loops e a escolha de dois loops como padrão.
- Tabela de memória mínima de GPU por tamanho de contexto e tipo de cache KV.
- Versões quantizadas AWQ (4 bits) e GGUF, com os formatos BF16, Q8_0, Q5_K_M e Q4_K_M.
- Treinamento com texto, imagens, código e trajetórias de uso de ferramentas, com contexto de 512K tokens.
- Ficha técnica completa: dimensão oculta 4.096, feed-forward 12.288, vocabulário 248.320, 16 cabeças de atenção e 4 cabeças KV.
- Exemplos de implantação com LightLLM, SGLang e vLLM, e suporte a decodificação especulativa MTP.
- Comparações adicionais: Terminal-Bench 2.1 de 40,45 para 59,55 e BIRD de 71,38 para 72,34.
- Parâmetros equivalentes na inferência: cerca de 14,6B contra cerca de 9B totais.
