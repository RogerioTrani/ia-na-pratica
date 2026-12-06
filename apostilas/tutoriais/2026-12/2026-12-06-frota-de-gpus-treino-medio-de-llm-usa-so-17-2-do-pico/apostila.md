# Frota de GPUs: treino médio de LLM usa só 17,2% do pico

_2026-12-06 · tutorial_

Esta apostila ensina a calcular a eficiência real de uma frota de GPUs NVIDIA usando a Tensor Flop Utilization (TFU), uma fração do pico dos Tensor Cores que sai da telemetria da própria placa, sem fórmula de FLOPs por modelo. Você vai instalar o DCGM Exporter, amarrar cada GPU ao job que a usa, conferir os campos de atividade e clock, calcular a TFU de cada amostra e fechar a média do job com a consulta publicada pela NVIDIA. Depois vai colocar seu número na régua de 54,8 milhões de horas-GPU medidas em produção, onde o treino geral de LLM fica em 17,2% e os runs bem ajustados entre 30% e 40%. A leitura teach também a separar o que é gargalo de job (atividade baixa dos Tensor Cores) do que é gargalo de infraestrutura (clock abaixo do de referência), e a validar o resultado contra o MFU que a sua aplicação reporta.

## O que você terá no fim

No fim da leitura você consegue tirar da sua própria frota um número de eficiência por GPU e por job que não depende de rederivar FLOPs a cada mudança de modelo: a Tensor Flop Utilization (TFU), que é a fatia do pico dos Tensor Cores que o job realmente entregou. Ela se monta com duas leituras que a placa já reporta — a atividade do pipe dos Tensor Cores e o clock da SM — mais o relógio de referência do modelo de placa.

O caminho vai do coletor até o painel: subir o DCGM Exporter no nó, rotular cada GPU pelo job que a usa, conferir se os dois campos chegam, calcular a TFU de cada amostra, fechar a média do job e posicionar o resultado na régua que a NVIDIA publicou a partir de 54,8 milhões de horas-GPU de produção.

A régua externa é o que transforma um percentual isolado em decisão. Ela permite dizer se a sua frota está saturada ou ociosa comparando o seu job com jobs do mesmo tipo, e não com a expectativa interna do time.

A medição também separa duas causas que costumam ser tratadas como uma só. Atividade baixa dos Tensor Cores aponta para o job: paralelismo, tamanho de batch, alimentação de dados. Clock abaixo do de referência aponta para a infraestrutura: limite de energia ou temperatura. Cada uma tem um ajuste diferente, e a TFU mostra qual delas está comendo o seu orçamento de treino.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## A régua nova: o que a NVIDIA mediu

Em 4 de dezembro de 2026 a NVIDIA publicou no seu blog técnico o método e os resultados de medir eficiência de GPU por telemetria em escala de frota, introduzindo a TFU como substituta prática do MFU quando o objetivo é acompanhar milhares de placas. O método completo e a validação estão no paper Instant GPU Efficiency Visibility at Fleet Scale.

A medição cobre 54,8 milhões de horas-GPU, com os jobs separados em sete tipos por um classificador automático. Cada ponto é ponderado por horas-GPU, então um job grande pesa muito mais que dezenas de jobs pequenos, e o número conta a experiência de quem paga a conta de treino, não a média aritmética de experimentos.

- Treino geral de LLM: média de 17,2% de TFU. É o valor das horas-GPU de treino como elas realmente rodam em produção, incluindo experimentos e debug, e não o teto de um run afinado.
- Demais tipos de job: entre 5,8% e 11,4%. São categorias que não competem com pré-treino grande por saturação de Tensor Cores, então o valor baixo não é, por si só, desperdício.
- Execuções mais bem ajustadas: entre 30% e 40% de TFU; no pré-treino de LLM bem ajustado, a faixa observada é de cerca de 35% a 40% ou mais.
- 787 execuções de treino de LLM, somando 1,0 milhão de horas-GPU, ficaram em 30% de TFU ou mais, com média de 32,3%. É a prova de que o 17,2% é uma média puxada para baixo pela massa de jobs que nunca foram otimizados para desempenho.
- Amostra por tipo: cerca de 450 a 790 jobs, com peso maior nos jobs grandes, e a TFU cobre de 55% a 93% das horas-GPU de cada tipo. A comparação válida é entre tipos parecidos, não entre um job de treino e um de inferência.
- Abaixo de cerca de 5% em job de treino: a leitura da NVIDIA é que isso normalmente indica problema corrigível, como GPUs esperando carregamento de dados ou multiplicações de matriz rodando em FP32 nos CUDA Cores em vez dos Tensor Cores.
- Inferência limitada por largura de banda de memória e reforço com muito rollout: rendem menos e isso é esperado. Não use o 17,2% como meta para esses workloads.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Como isso funciona: TFU, MFU e HFU

Model FLOPs Utilization (MFU) foi apresentada pelo Google no paper do PaLM como a razão entre a vazão observada, em tokens por segundo, e a vazão máxima teórica de um sistema rodando a pico de FLOP/s. A pergunta que ela faz é direta: das tokens por segundo que o modelo poderia produzir no limite dessa hardware, que fatia ele está produzindo de fato? Como a vazão teórica máxima não é publicada por ninguém, ela é reconstruída dividindo o pico de FLOP/s de todas as GPUs do job pelos FLOPs necessários para treinar um token. O topo da conta considera apenas as operações do passo para frente e do passo de retorno, sem a rematerialização.

Hardware FLOPs Utilization (HFU) é a métrica que os relatórios usavam antes: os FLOPs executados pelo dispositivo divididos pelo pico teórico dela. A diferença importa: a HFU conta todo FLOP que o hardware executa, incluindo o de rematerialização, então ela pode subir sem que o treino fique nenhum pouco mais rápido. A MFU conta só o trabalho que o modelo exige.

A TFU entra como uma substituta da MFU que vem de telemetria, e não de uma fórmula de FLOPs. Ela se apoia num fato de arquitetura: as multiplicações de matriz concentram a maior parte dos FLOPs do aprendizado profundo, e rodam nos Tensor Cores, unidades dedicadas que a NVIDIA introduziu na arquitetura Volta e cuja vazão cresceu a cada geração. Como os CUDA Cores entregam muito menos FLOP/s, dá para assumir que a placa chega ao pico quando os Tensor Cores estão ocupados em todo ciclo e o clock da SM está no relógio máximo de referência — o relógio por trás do pico publicado.

A conta então multiplica duas coisas: o tensor pipe activity (TPA), fração dos ciclos em que o pipe dos Tensor Cores fica ocupado, pela razão entre o clock atual da SM e o clock máximo de referência. O termo de clock não é decorativo: o TPA conta ciclos, não tempo, e quando a placa bate limite de energia ou temperatura ela reduz o clock — um H100 a 1.500 MHz com TPA de 100% entrega só cerca de 82% do pico, porque 1.500 dividido por 1.830 dá isso.

Uma vantagem extra é que a TFU não depende de precisão. O mesmo pipe executa as multiplicações em BF16, FP8 ou FP4, então um pipe saturado lê o mesmo número nos três casos: o pico de FLOP/s muda por formato, mas o FLOP/s atingido muda no mesmo fator, e a razão entre os dois permanece. É isso que torna a TFU comparável entre jobs de precisões diferentes, algo que a contabilidade de precisão mista estraga no MFU.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Por que MFU e HFU não fecham numa frota

As duas métricas são valiosas no papel e difíceis no cluster. A HFU pode ser contada de dois jeitos, e nenhum sobrevive a milhares de GPUs com workloads mistos. A primeira via é a contagem por contadores de hardware: ferramentas como o Nsight Compute contam os FLOPs que cada kernel executa, mas coletar esses números adiciona uma sobrecarga considerável, o que deixa o profiling como instrumento para afinar uma execução isolada e não para monitorar produção. A segunda via é a contabilidade analítica, com os FLOPs trabalhados à mão para cada workload, o que exige saber exatamente o que cada implementação executa.

A MFU escapa do profiling porque é calculada analiticamente a partir de tokens por segundo, da configuração do modelo e do pico publicado pelo hardware. Tokens por segundo é fácil de coletar; os outros dois insumos são frágeis. O pico de FLOP/s depende de precisão: uma GB300 faz aproximadamente o dobro de FLOPs em FP8 do que em FP16, e com treino em precisão mista já comum não há padrão estabelecido para somar operações em precisões diferentes. As folhas de especificação ainda citam picos com esparsidade estruturada, que são o dobro do valor denso que a maioria dos workloads deveria usar.

O segundo insumo frágil é o FLOPs por token: não existe fórmula única que cubra todas as arquiteturas. Modelos de mistura de especialistas precisam de derivação própria, e o modelo muda várias vezes durante os experimentos. A falha é comum — no estudo do paper, 608 jobs de treino em produção sobre H100 tinham 82 com FLOPs calculados errado. O resultado é uma MFU valiosa porém quebradiça e uma HFU impraticável de coletar de forma contínua na frota inteira.

Há um terceiro limite, que vale para as três métricas: na prática, quando se fala de treino, MFU e HFU contam apenas os FLOPs de multiplicação de matriz, que são a esmagadora maioria dos FLOPs de um Transformer grande. Operações fora de matmul — funções de ativação, softmax, normalização — continuam consumindo tempo. No treino de BERT, as multiplicações de matriz responderam por 99,8% dos FLOPs mas por apenas 61% do tempo de execução, como mostra o paper de 2021 Data Movement is All you Need: a Case Study on Optimizing Transformers. Nenhuma métrica dá crédito a esse trabalho, então uma nota baixa não diz se o tempo foi gasto nessas operações, em comunicação ou em ociosidade.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## O que a TFU conta e o que ela deixa fora

A TFU tem três limitações declaradas, e conhecê-las é o que evita ler o número torto. A primeira é que ela exclui os FLOPs fora de multiplicação de matriz, simplificação que a MFU normalmente também faz. A segunda é que ela conta a atividade dos Tensor Cores inclusive quando o trabalho é desperdiçado: padding entra na TFU mesmo sem contribuir com trabalho útil, e nos testes de multiplicação de matriz do paper isso fez a TFU ler de 1 a 2 pontos acima da MFU. A terceira é que ela inclui os FLOPs de rematerialização, o trabalho repetido para economizar memória que a MFU, como definida pela PaLM, deixa fora.

Essa terceira limitação também é uma vantagem. Quando o checkpointing de ativações derruba a MFU, a TFU mostra o quão ocupados os Tensor Cores estão de verdade. Por isso a comparação entre as duas é, ela mesma, um diagnóstico: como a TFU conta todo o trabalho de Tensor Cores, a MFU deve normalmente sair igual ou abaixo dela.

Duas leituras de divergência valem como regra prática. Se a MFU aparecer nitidamente acima da TFU, a fórmula de FLOPs ou o pico de FLOP/s usado por ela provavelmente está errado. Se a MFU aparecer muito abaixo, procure rematerialização ou padding antes de desconfiar da fórmula. E há um aviso de contexto: a maioria dos experimentos não é otimizada para desempenho, e por isso os números medidos em produção saem menores do que os de um run de treino bem afinado e de longa duração, que é o caso que sustenta a faixa de 30% a 40%.

- TFU muito acima da MFU: espere isso em jobs com rematerialização pesada ou padding, porque a TFU soma esse trabalho.
- MFU acima da TFU: revise a fórmula de FLOPs do modelo e o pico de FLOP/s usado como denominador.
- TFU muito abaixo da MFU: cheque rematerialização e padding antes de culpar o cálculo.
- Número do dia a dia menor que o do paper: comum, porque a frota real carrega experimentos e debug que nunca foram afinados.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Antes de começar

O ambiente necessário é o que a coleta já pressupõe: GPUs NVIDIA no nó, um runtime de container para subir o coletor e um Prometheus raspando as métricas. O DCGM Exporter publica a telemetria do NVIDIA Data Center GPU Manager (DCGM) no formato de texto do Prometheus, e os dois campos que a TFU precisa — atividade dos Tensor Cores e clock da SM — vêm coletados por padrão. Um ponto de atenção da documentação do projeto: o Exporter deve rodar com a versão do DCGM pareada àquela release do exporter.

Em cluster Kubernetes você não instala nada avulso: o Exporter é implantado como parte do GPU Operator. A instalação abaixo é o caminho de nó avulso. As flags têm função específica: --gpus all expõe todas as GPUs ao container, --cap-add SYS_ADMIN libera a leitura dos campos de profiling e -p 9400:9400 publica o endpoint de métricas na porta 9400, que é de onde o Prometheus lê.

Duas coisas de contrato antes de subir: o código-fonte do Exporter está sob a Apache License, Version 2.0, e o uso da imagem no NGC também está sujeito ao NVIDIA Software License Agreement. O passo não encosta no seu ambiente de treino — é só leitura de telemetria.

```
docker pull nvcr.io/nvidia/k8s/dcgm-exporter:latest
docker run -d --rm --name dcgm-exporter --gpus all --cap-add SYS_ADMIN -p 9400:9400 nvcr.io/nvidia/k8s/dcgm-exporter:latest
```

Fonte: <https://docs.nvidia.com/datacenter/dcgm/latest/installation/install-dcgm-exporter.html>

## Passo a passo

1. Suba o coletor no nó onde as GPUs ficam: cole as duas linhas do container acima; a imagem oficial desce do NGC e o nó passa a expor telemetria das GPUs em formato Prometheus na porta 9400.
2. No Kubernetes, confirme que o Exporter já está de pé pelo GPU Operator em vez de instalar uma cópia avulsa; as métricas das GPUs dos nós aparecem raspando na mesma porta 9400.
3. Dê rótulo às GPUs pelo job: no Kubernetes o Exporter usa os rótulos de pod e namespace; em Slurm e outros escalonadores HPC você aponta o diretório de mapeamento de job para que o label hpc_job entre nas séries; o resultado esperado é ver as métricas agrupadas pelo ID do seu job, em vez de soltas por GPU.
4. Confira no Prometheus se os dois campos chegam para cada GPU do job: a atividade dos Tensor Cores entre 0 e 1 e o clock da SM preenchido, ajustando a coleta e o scrape para 30 segundos ou menos; o resultado é ter as duas séries presentes e sem buraco.
5. Calcule a TFU de cada amostra, multiplicando a atividade pela razão entre o clock atual da SM e o clock de referência da placa, com a mesma unidade dos dois lados; o resultado é um percentual entre 0% e 100% por GPU monitorada.
6. Agregue a TFU do job: média sobre todas as GPUs do job e todas as amostras entre o começo e o fim do treino, descartando leitura faltante; o resultado é um número único de eficiência para o job inteiro.
7. Compare com a régua pública: 17,2% de média para treino geral de LLM e 30% a 40% nos runs mais bem ajustados, dentro das 54,8 milhões de horas-GPU medidas; o resultado é saber se o seu job está na média da produção ou na faixa dos afinados.
8. Monte o painel contínuo da frota: importe o dashboard do Grafana versionado no repositório ou monte suas telas com as mesmas séries de atividade, clock e TFU; o resultado é ver tendência por job antes que o custo do próximo treino vire surpresa.
9. Ajuste a fila com base no que a TFU apontou: atividade baixa pede mexer em paralelismo e batch; clock abaixo do máximo pede olhar energia e temperatura; o resultado é atacar a causa certa e comparar de novo o número do job.
10. Valide contra o MFU que a sua aplicação reporta, num job pequeno e conhecido; o resultado esperado é ficar perto, na ordem de 1 ponto percentual de diferença média, o que confirma que a telemetria está confiável.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Dar rótulo às GPUs por job

Sem rótulo a telemetria chega solta e você não consegue dizer de qual job veio cada série. No Kubernetes, o próprio Exporter rotula as métricas de cada GPU pelo pod e pelo namespace que a está usando, o que já resolve a pergunta "quem ocupou essa placa". Em Slurm e em outros escalonadores HPC, o Exporter acrescenta o label hpc_job a partir de arquivos de mapeamento de job; o conjunto desse mecanismo é o que a NVIDIA chama de DCGM workload labels.

Em Slurm, a configuração é apontar o diretório onde o escalonador grava os arquivos de mapeamento, pela flag de linha de comando abaixo ou pela variável de ambiente DCGM_HPC_JOB_MAPPING_DIR. Dentro do diretório, cada arquivo se nomeia apenas pelo ID da GPU — por exemplo 0 — ou pelo par ID da GPU mais ID da instância, no modo MIG, e traz um ID de job por linha.

O Exporter lê esse arquivo e anexa às séries daquela GPU o rótulo com o ID do job, como hpc_job="123456". É exatamente esse rótulo que a consulta de agregação usa para filtrar, então o rótulo é pré-requisito do número do job: sem ele você tem eficiência por placa e nenhuma eficiência por treino. Se os rótulos não pegarem, confira se o label existe com a escrita exata definida no submit ou no pod spec.

```
--hpc-job-mapping-dir <caminho>
```

Fonte: <https://docs.nvidia.com/datacenter/dcgm/latest/reference/command-line-reference/dcgm-exporter.html>

## Conferir os campos que chegam

Os dois campos que a TFU consome mudam de nome conforme a versão do Exporter. Na 4.9.0 ou mais nova, a atividade do pipe dos Tensor Cores vem como DCGM_FI_PROF_TENSOR_UTIL_RATIO e o clock da SM vem como DCGM_FI_DEV_SM_CLOCK_HERTZ, em hertz. Nas versões anteriores, os nomes são DCGM_FI_PROF_PIPE_TENSOR_ACTIVE e DCGM_FI_DEV_SM_CLOCK, com o clock em megahertz. São campos de telemetria diferentes com nomes diferentes, e não sinônimos que possam ser trocados à vontade.

A amostragem tem um teto que vem do próprio DCGM: o contador de atividade de Tensor Core faz média em janelas de até 30 segundos. Por isso a coleta e o scrape precisam estar em 30 segundos ou menos. Coletar mais esparso do que isso faz você perder a janela e esvaziar a série, e o erro aparece depois como um TFU que parece instável.

Imagine que você tem uma máquina só na mão e nenhum Prometheus. Nesse caso a conferência vai direto ao terminal da placa, com o comando abaixo, que imprime a atividade do Tensor Core e o clock da SM em MHz para cada GPU, renovando a cada 1 segundo. Os códigos 1004 e 100 correspondem, respectivamente, a DCGM_FI_PROF_PIPE_TENSOR_ACTIVE e DCGM_FI_DEV_SM_CLOCK — os nomes antigos, em megahertz. Essa é a razão pela qual a escala da conferência de terminal não é a mesma da consulta com Exporter 4.9.0 ou mais novo: ali o clock é hertz.

Se vier nulo, leia o log do container e verifique se o Exporter está apontando para o endpoint correto do DCGM, depois ajuste a amostragem para 30 segundos ou menos. A validação da medição em larga feita pela NVIDIA usou justamente esses dois campos por GPU, então a série completa é o que sustenta o número final.

```
dcgmi dmon -e 1004,100
```

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Calcular a TFU de cada amostra

A conta de cada amostra é uma multiplicação só: TFU da amostra = TPA × (clock atual da SM ÷ clock de referência). A divisão pelo clock de referência já é o próprio ratio, então não existe uma segunda divisão no fim da expressão. Nada além disso entra no cálculo.

As unidades precisam bater dos dois lados. Desde o DCGM Exporter 4.9.0 o clock da SM chega em hertz, então o relógio de referência de 1.830 MHz entra na conta como 1,83e9 Hz. Se o resultado passar de 100%, a quase certa explicação é hertz no numerador com megahertz no denominador.

O relógio de referência é o usado para o pico publicado de FLOP/s em Tensor Cores da placa. Quando nenhum pico é publicado, use o clock máximo da SM. O comando nvidia-smi -q -d CLOCK é o caminho de onde os valores vêm, e os próprios valores abaixo são o clock máximo da SM reportado por ele, com uma exceção: em H100 e H200 foram usados 1.830 MHz, o relógio que casa com o pico de FLOP/s publicado. São os relógios usados na medição, e não especificação oficial de produto.

- A100 SXM4 80 GB: 1.410 MHz
- H100 SXM 80 GB: 1.830 MHz
- H200 SXM 141 GB: 1.830 MHz
- B200 SXM 192 GB: 1.965 MHz
- GB200 NVL 192 GB: 2.062 MHz
- GB300 NVL 288 GB: 2.070 MHz
- Qualquer placa fora dessa lista: use o clock máximo da SM como referência

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Agregar a TFU do job inteiro

Uma GPU sozinha não conta a história. A TFU do job é a média de tudo: todas as GPUs atribuídas ao job e todas as amostras coletadas entre o começo e o fim do treino, excluindo as leituras faltantes. É esse número único que se compara com a régua e que serve de base para decisão de infraestrutura.

A consulta abaixo é o exemplo publicado pela NVIDIA: o job 123456, que rodou 24 horas em GPUs H100, avaliado no momento do fim do job. Ela é escrita com os nomes de campo das versões anteriores ao Exporter 4.9.0, em que o clock chega em megahertz e o denominador é o 1830 da referência da H100. Em Slurm, a seleção das GPUs é pelo hpc_job, e não pelo pod.

Leia a consulta por partes para poder adaptá-la com segurança. O casamento por UUID une as duas séries da mesma GPU física, o que impede que o clock de uma placa multiplique a atividade de outra. O clamp_max com teto 1 segura a razão de clock quando o clock atual passa do valor de referência. O avg fecha a média entre GPUs daquela amostra, e o avg_over_time com a janela [24h:30s] varre as amostras de 30 segundos dentro das 24 horas do job, que é o mesmo passo de 30 segundos da janela de média do contador do DCGM.

Se a média ficar instável, aumente a janela do agregador ou filtre amostras com leitura nula. Se um número único ainda não bastar, mantenha as três séries separadas por job — atividade, clock e TFU — porque a média esconde justamente o que você precisa distinguir quando quiser saber se o job está ocioso ou se a placa está rodando devagar.

```
avg_over_time( avg( DCGM_FI_PROF_PIPE_TENSOR_ACTIVE{hpc_job="123456"} * on (UUID) clamp_max(DCGM_FI_DEV_SM_CLOCK{hpc_job="123456"} / 1830, 1) )[24h:30s] )
```

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Exemplo completo: da leitura crua ao percentual

![No exemplo, TPA de 0,45 sugere 45% mas a TFU dá 41%; com TPA 100% a 1.500 MHz, são 82%.](figuras/12-exemplo-completo-da-leitura-crua-ao-perc.png)

_No exemplo, TPA de 0,45 sugere 45% mas a TFU dá 41%; com TPA 100% a 1.500 MHz, são 82%._

O caso de exemplo é uma H100 com atividade de Tensor Core de 0,45 e clock da SM em 1.650 MHz. A conta é 0,45 × 1.650 ÷ 1.830, o que dá aproximadamente 41%. Note que o TPA de 0,45 sozinho sugeriria 45%, e o clock abaixo do de referência comeu a diferença: o job estava deixando trabalho no pipe e ainda rodando a placa mais devagar.

O segundo caso mostra o peso isolado do clock. Um H100 rodando a 1.500 MHz com TPA de 100% entrega apenas cerca de 82% do pico, porque 1.500 dividido por 1.830 é isso. Aqui o pipe está saturado, não há batch pequeno nem paralelismo errado para corrigir: é contenção de energia ou temperatura. Tentar resolver isso mexendo no código do treino só queima semanas.

A leitura combinada dos dois fatores é o que dá valor ao número. Atividade é uma fração de ciclos, e o clock diz quanto vale cada ciclo. Duas execuções podem mostrar 100% de utilização de GPU no relatório que a placa faz por padrão e TFU completamente diferente, porque utilização de GPU pergunta se havia algum kernel rodando, enquanto a TFU pergunta se o trabalho era nos Tensor Cores e a que velocidade de clock.

Num job inteiro, o mesmo raciocínio se aplica agregado: um TFU de job em 17,2% significa que, em média, as horas-GPU daquele treino pagaram pelo pico de Tensor Cores e entregaram pouco mais de um sexto dele. Comparado aos 30% a 40% dos runs bem ajustados, a diferença é de mais ou menos o dobro de tempo ou de mais ou menos o dobro de custo pela mesma quantidade de treino, e é assim que a régua vira dinheiro.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Onde o job está perdendo e como acompanhar a frota

A TFU serve para apontar onde o job está perdendo, e o ajuste vem dessa separação. Atividade baixa dos Tensor Cores sugere paralelismo excessivo ou batch pequeno: ajuste e compare de novo o mesmo job, porque só a comparação antes e depois diz se o mexido ajudou. Clock da SM abaixo do máximo é problema de infraestrutura, e o comando abaixo imprime o clock máximo suportado e o clock atual de cada GPU, incluindo o clock da SM que entra na conta.

Monitorar continuamente é o que dá base para a decisão. O repositório do DCGM Exporter versiona um painel pronto do Grafana no arquivo grafana/dcgm-exporter-dashboard.json, que lê as mesmas séries de atividade dos Tensor Cores, clock da SM e TFU. Você também pode montar suas próprias telas com essas séries, e o conjunto mínimo por job é o de três painéis: atividade, clock e TFU ao longo do tempo. Com os três você enxerga tendência antes que o custo do próximo treino vire surpresa.

Quando o job já está com TFU alta para o seu tipo, os próximos ganhos vêm de menos FLOPs ou de precisão menor, por exemplo recomputando menos. Ambos podem acelerar o treino sem aumentar a TFU, então nesse ponto o julgamento muda de instrumento: passe a decidir por tokens por segundo ou por tempo de passo. A TFU mede se o seu run é limitado por FLOPs; ela não mede se os FLOPs resultam num modelo melhor, e para isso entram as avaliações de modelo.

Por fim, utilização diz que há espaço para melhorar, não onde. Para localizar o gargalo é preciso profilear o workload com uma ferramenta como o Nsight Systems, e tratar a TFU como um sinal entre vários: julgar desempenho por tempo de passo e tokens por segundo e conferir que mudanças como a precisão menor não derrubaram a qualidade do modelo.

```
nvidia-smi -q -d CLOCK
```

Fonte: <https://github.com/NVIDIA/dcgm-exporter>

## Teste de pronto

- [ ] O endpoint está no ar: ao consultar a porta 9400 do nó, as métricas das GPUs aparecem no formato de texto do Prometheus, com os campos de atividade dos Tensor Cores e de clock da SM presentes por padrão.
- [ ] O rótulo pegou: as séries do seu job vêm com o label que você definiu — hpc_job com o ID do job no Slurm, pod e namespace no Kubernetes — e o ID que aparece é o do seu submit, não o 123456 do exemplo.
- [ ] Os campos estão populados: para cada GPU do job a atividade aparece entre 0 e 1 e o clock vem preenchido, com a escala certa para a sua versão do Exporter, hertz na 4.9.0 ou mais nova e megahertz nas anteriores.
- [ ] A conferência por terminal funciona: o comando de dmon renova os valores de cada GPU a cada 1 segundo, o que confirma que o DCGM está entregando os dois campos no próprio nó.
- [ ] A conta por amostra fica na faixa: o resultado da multiplicação está entre 0% e 100% para cada GPU monitorada, o que indica que as unidades do clock e da referência batem.
- [ ] A agregação fecha um número: a consulta do job devolve um único valor de eficiência, estável ao longo de janelas maiores, e ele cai na régua comparável a 17,2% para treino geral de LLM.
- [ ] A validação contra a aplicação passa: a TFU média do job fica perto do MFU que a aplicação reporta, na ordem de 1 ponto percentual de diferença em média, como na validação da NVIDIA em 174 jobs com correlação de 0,98.
- [ ] A telemetria sustenta decisão: com os valores confiáveis, o número é usado para decidir paralelismo, memória e custo da próxima rodada de treino.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Erros comuns e cuidados

- Permissão negada no container: repita o comando com sudo antes do docker. É a correção prevista para o passo de instalação.
- Duas unidades na mesma conta: resultado acima de 100% significa que o clock atual veio em hertz e a referência em megahertz. Desde a 4.9.0 o campo é DCGM_FI_DEV_SM_CLOCK_HERTZ, em hertz, então 1.830 MHz entra como 1,83e9 Hz.
- Nomes de campo por versão: na 4.9.0 ou mais nova são DCGM_FI_PROF_TENSOR_UTIL_RATIO e DCGM_FI_DEV_SM_CLOCK_HERTZ; nas anteriores são DCGM_FI_PROF_PIPE_TENSOR_ACTIVE e DCGM_FI_DEV_SM_CLOCK, com divisão por 1830 em MHz. Copiar a consulta do exemplo num Exporter 4.9.0 ou mais novo sem ajustar os nomes deixa a série vazia.
- Amostragem frouxa: se o intervalo de coleta ou scrape passar de 30 segundos, você sai da janela de média do contador de atividade do DCGM e o número perde fidelidade. Se vier nulo, leia o log do container e ajuste para 30 segundos ou menos.
- Rótulo que não pega: confira se o label existe com a grafia exatamente definida no submit ou no pod spec, e em Slurm se o arquivo de mapeamento tem o nome só com o ID da GPU, ou o par com a instância no modo MIG, com um ID de job por linha.
- Divergência grande entre TFU e MFU no seu job: revise os rótulos do job e confirme que a coleta está limpa antes de desconfiar da métrica.
- Média instável: aumente a janela do agregador ou filtre amostras com leitura nula.
- Leitura alta que não é vitória: a TFU soma padding e rematerialização que a MFU deixa fora, então ela pode ler de 1 a 2 pontos acima, sobretudo em jobs com checkpointing de ativações.
- Relógios de referência não são spec oficial: são os valores usados na medição do estudo. Para placa fora da lista publicada, use o clock máximo da SM, obtido em nvidia-smi -q -d CLOCK.
- Número baixo que não é defeito: inferência limitada por largura de banda de memória e reforço com muito rollout rendem menos por natureza, e a comparação válida é contra jobs do mesmo tipo.
- Ordem de investigação: com o número abaixo da régua, olhe primeiro a queda de clock por limite de energia ou temperatura e só depois o modelo, começando pela leitura de clock por GPU.
- Escopo do que a métrica prova: a TFU mede se o run é limitado por FLOPs, não se o treino produz um modelo melhor; qualidade continua sendo aferida por avaliação de modelo, e desempenho por tempo de passo e tokens por segundo.
- Revisão humana do número: antes de transformar TFU em meta de time, alguém precisa conferir se os jobs comparados são do mesmo tipo, já que a régua pública é separada por categoria de workload e ponderada por horas-GPU.
- Contrato de uso: o código do Exporter é Apache License 2.0 e a imagem do NGC também está sujeita ao NVIDIA Software License Agreement.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Glossário

- TFU (Tensor Flop Utilization): fatia do pico de throughput de Tensor Cores de uma GPU que um job realmente entregou, calculada de telemetria.
- MFU (Model FLOPs Utilization): razão entre a vazão observada em tokens por segundo e a vazão teórica máxima a pico de FLOP/s, considerando só o passo para frente e o de retorno. Foi introduzida pelo Google no paper do PaLM.
- HFU (Hardware FLOPs Utilization): FLOPs atingidos pelo dispositivo divididos pelo pico teórico dele, contando tudo que o hardware executou, inclusive rematerialização.
- TPA (tensor pipe activity): fração dos ciclos em que o pipe dos Tensor Cores fica ocupado.
- Tensor Cores: unidades dedicadas da GPU para multiplicação de matriz, introduzidas na arquitetura Volta, onde está a maior parte do pico de FLOP/s.
- CUDA Cores: núcleos de propósito geral da GPU, que entregam muito menos FLOP/s que os Tensor Cores.
- SM clock: relógio dos streaming multiprocessors, que define quanto vale cada ciclo da placa naquele instante.
- Clock de referência: relógio usado para o pico publicado de FLOP/s de Tensor Cores da placa; sem pico publicado, usa-se o clock máximo da SM.
- Rematerialização: recalcular ativações na hora do passo de retorno para economizar memória; a TFU conta esse trabalho, a MFU não.
- Checkpointing de ativação: técnica de rematerialização que faz a TFU ler mais acima da MFU.
- Padding: enchimento de dimensões para a multiplicação de matriz render bem; conta na TFU sem produzir trabalho útil.
- FLOPs por token: quantidade de operações que o modelo exige para treinar um token; cada arquitetura, como os modelos MoE, precisa de derivação própria.
- MoE (Mixture-of-Experts): família de arquitetura de modelo que exige contagem de FLOPs própria.
- Precisão mista, BF16, FP8, FP4, NVFP4: formatos numéricos de treino e inferência; o mesmo pipe de Tensor Cores atende todos, e é por isso que a TFU não depende de precisão.
- Esparsidade estruturada: formato que faz a folha de especificação publicar picos que são o dobro do valor denso.
- hora-GPU: uma GPU operando por uma hora; é a unidade usada para somar o consumo da frota nas medições.
- DCGM (Data Center GPU Manager): o gerenciador de GPUs de datacenter da NVIDIA, de onde vem a telemetria.
- DCGM Exporter: exporta a telemetria do DCGM no formato de texto do Prometheus, incluindo os campos de profiling.
- Prometheus: sistema de monitoramento que raspa as séries métricas no endpoint exposto pela porta configurada.
- GPU Operator: implantação que já traz o DCGM Exporter no Kubernetes, sem instalação avulsa.
- DCGM workload labels: o conjunto de rótulos que liga cada GPU à carga de trabalho que a usa, como o pod e namespace no Kubernetes ou o hpc_job em Slurm.
- hpc_job: label acrescentado pelo Exporter a partir dos arquivos de mapeamento de job nos escalonadores HPC.
- MIG: modo de partição da GPU em instâncias, que aparece no nome do arquivo de mapeamento como ID da GPU mais ID da instância.
- UUID: identificador único da GPU física, usado para casar as séries de atividade e de clock da mesma placa.
- Nsight Compute: ferramenta que conta FLOPs por kernel via contadores de hardware, com sobrecarga alta, própria para afinar uma execução.
- Nsight Systems: ferramenta de profiling usada para localizar onde está o gargalo, o que a TFU não diz.
- tokens por segundo e tempo de passo: métricas de velocidade real do treino, que continuam sendo o critério final.
- Grafana: painel onde as séries de atividade, clock e TFU viram gráficos por job.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Plano de 7 dias

- Dia 1: suba o DCGM Exporter no nó com as duas linhas de container e confirme que a porta 9400 devolve telemetria das GPUs em formato Prometheus. Em Kubernetes, verifique que o Exporter já veio com o GPU Operator.
- Dia 2: dê rótulo às GPUs pelo job — pod e namespace no Kubernetes, diretório de mapeamento para gerar o hpc_job em Slurm — e confirme que o ID do seu job aparece nas séries.
- Dia 3: confira os campos no Prometheus com os nomes da sua versão e ajuste coleta e scrape para 30 segundos ou menos; na máquina isolada, rode a conferência pelo dmon e veja os valores renovarem a cada 1 segundo.
- Dia 4: calcule a TFU de cada amostra por GPU, multiplicando a atividade pela razão de clock com a referência da sua placa, na mesma unidade dos dois lados, e confirme que nenhum resultado passa de 100%.
- Dia 5: agregue a TFU do job com a consulta de média por GPU e por amostra, descartando leitura faltante, e anote o número único do job.
- Dia 6: posicione o resultado na régua — 17,2% de treino geral de LLM, 30% a 40% nos runs bem ajustados, menos para inferência limitada por memória e reforço com rollout — e monte o painel com atividade, clock e TFU por job.
- Dia 7: leia o clock por GPU, decida se o ajuste é de job ou de infraestrutura, aplique, compare de novo e valide a TFU média contra o MFU que a aplicação reporta.

Fonte: <https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/>

## Para onde ir depois

- Leia o paper Instant GPU Efficiency Visibility at Fleet Scale para ter o método completo e os resultados de validação, incluindo a fase de pré-treino em precisão mista de um MoE híbrido Mamba-Transformer em 6.144 GPUs GB200 por cerca de 30 dias.
- Configure o Prometheus para o DCGM Exporter seguindo a página oficial de configuração, e mantenha o intervalo dentro dos 30 segundos da janela do contador de atividade.
- Consulte a referência de métricas do DCGM Exporter para os nomes de campo por versão e a referência de linha de comando do dcgm-exporter para o mapeamento de job em Slurm.
- Guarde a referência de instalação do DCGM Exporter para o deploy de container e a compatibilidade de versão com o DCGM, e a página do produto DCGM para o que a telemetria cobre.
- Importe o painel versionado no repositório, no endereço do arquivo grafana/dcgm-exporter-dashboard.json, e a imagem oficial no NGC para acompanhar as releases.
- Pratique num job que você já conhece bem: rode a consulta agregada, compare com o MFU que a aplicação reporta e exercite a leitura separada de atividade e clock, que é o que sustenta a decisão de paralelismo, memória e custo.
- Depois de dois ciclos de medição, comece a comparar os seus próprios jobs entre si por tipo, porque a régua pública separa as categorias de workload e pondera por horas-GPU.

Fonte: <https://docs.nvidia.com/datacenter/dcgm/latest/learn/getting-started-for-system-administrators/configure-prometheus-for-dcgm-exporter.html>

## Além do vídeo

- A sigla TFU substitui o termo Overall Flops Utilization (OFU), cunhado na versão inicial do paper.
- A figura de pico denso por geração de GPU mostra os CUDA Cores muito abaixo dos Tensor Cores, fundamento para estimar o pico da placa pela ocupação do pipe de Tensor Cores.
- No gráfico de TFU por tipo de job, as barras são intervalos de confiança de 95% para erro de amostragem.
- A página oficial de instalação cobre deploy, configuração, verificação, administração e troubleshooting do Exporter, e há uma página própria de compatibilidade de versão tratando de pacotes e conexão remota com o DCGM pareado à release.
- As definições dos campos coletados por padrão ficam no arquivo etc/default-counters.csv do repositório.
- O repositório mantém chart do Helm com configuração e troubleshooting, além de testes de Kubernetes e de container versionados.
- O suporte comunitário do Exporter é por issue no repositório, com reporte de vulnerabilidade tratado em processo separado de segurança.
- Uma infraestrutura de IA bem montada parte do princípio de que extrair o máximo de cada GPU passou a importar tanto quanto implantar mais GPUs.
