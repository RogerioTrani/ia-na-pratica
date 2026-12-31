# SageMaker AI assume o load test que o seu time fazia à mão

_2026-12-31 · noticia_

A apostila ensina a rodar o recommendation job do Amazon SageMaker AI dentro do seu cluster SageMaker HyperPod, no lugar do ciclo manual de deploy e load test. Você vai entender os seis passos de um job, o que ele toca e o que deixa intacto no cluster, e como ler as medidas que ele devolve. O texto cobre a stack de setup, os requisitos de cluster, quota, modelo e rede, e o objeto ComputeSpec.ClusterConfig, que é o campo que muda o modo de execução. Vem também como baixar o deployment.yaml medido, preencher os quatro placeholders e aplicar depois de fixar a imagem por digest e limitar o acesso ao servidor. Os runs publicados pela AWS com o Llama-3.2-3B-Instruct mostram onde uma otimização perde para o baseline, por que o ranking muda de um run para outro e qual é o limite de leitura desses números.

## Como usar esta lista

Cada bloco abaixo é uma peça do lançamento: como o job roda, o que ele muda no seu cluster, as medidas publicadas, o setup, a criação do job, a leitura do resultado, os limites de cobrança e a limpeza. Quem serve LLM em cluster SageMaker HyperPod orquestrado por Amazon EKS e ajusta configuração de serving na mão é o público de cada um desses blocos.

Os números vêm dos runs publicados pela AWS no post do blog de machine learning, com o Llama-3.2-3B-Instruct num nó ml.g7.12xlarge, sob workload sintético. Eles explicam como o job decide e reporta; o desempenho do seu modelo depende da sua workload.

Comando, endereço e versão aparecem copiados do anúncio, prontos para colar. Onde o texto fala de um arquivo, o nome do arquivo é o que o job escreve no Amazon S3.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Por onde começar

1. Confirme o cluster aberto e contínuo: HyperPod orquestrado por Amazon EKS com status InService e NodeProvisioningMode Continuous. As duas condições aparecem na descrição do cluster, e um cluster criado no Quick setup da console já vem com elas.
2. Verifique se o cluster já recebeu o patch UpdateClusterSoftware do HyperPod. Sem esse patch o job não consegue deletar nós e o nó de benchmark continua rodando e cobrando.
3. Consulte em quais Availability Zones o instance type que você vai benchmarkar existe. O nó de benchmark sobe na zona do subnet de menor ID do cluster, e subnet ID não segue a ordem de criação.
4. Peça as quotas antes de criar qualquer job: ao menos 1 de cluster usage para o tipo benchmarked e 1 de training job usage para o ml.m5.4xlarge, que é o load generator.
5. Rode a stack AWS CloudFormation de setup, uma por cluster, e copie o ExecutionRoleArn da saída. Na run da AWS o status chegou a CREATE_COMPLETE em 1 minuto e 55 segundos.
6. Monte a workload configuration com as distribuições de tokens tiradas dos seus logs de produção, ou com uma amostra real de requests no DatasetConfig. É esse passo que faz o ranking valer para o seu tráfego.
7. Crie o job com a mesma CreateAIRecommendationJob de sempre, acrescentando o ComputeSpec.ClusterConfig e apontando o RoleArn para a saída da stack. O job falha nos checks antes de adicionar nó se algo do setup estiver faltando.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## O que mudou

![O que muda com o ComputeSpec.ClusterConfig no SageMaker HyperPod](figuras/03-o-que-mudou.png)

_O que muda com o ComputeSpec.ClusterConfig no SageMaker HyperPod_

Antes, todo benchmark do SageMaker AI inference recommendations rodava em instâncias ml.* que o próprio serviço provisionava, on-demand ou pelas ML Reservations, e a saída era uma endpoint configuration do SageMaker AI. Quem serve no HyperPod recebia aquela recomendação e convertia em manifests Kubernetes na mão, e cada rodada de ajuste pedia uma tradução manual entre o relatório e o cluster.

Com o ComputeSpec.ClusterConfig, o job adiciona um nó de benchmark ao seu cluster, mede ali dentro da sua VPC, apaga cada configuração testada e retira o nó no fim. A resposta traz os manifests já medidos: um Deployment e um Service por candidato, salvos no Amazon S3.

O modo provisionizado continua sendo o default, e os dois modos coexistem na mesma API. Um job de cluster benchmarka um único instance type; no modo provisionizado ele compara até três, dados em ComputeSpec.InstanceTypes, e recomenda uma configuração de endpoint.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Os 6 passos

![Ordem de um job de cluster: o nó de benchmark só entra depois da otimização do modelo](figuras/04-os-6-passos.png)

_Ordem de um job de cluster: o nó de benchmark só entra depois da otimização do modelo_

Cada job de cluster segue a mesma sequência, e a ordem importa para entender custo e risco. O nó de benchmark só entra depois que a otimização do modelo termina, então nenhum nó do seu cluster fica esperando training job. Nos runs da AWS, um nó ml.g7.12xlarge novo levou 12 minutos antes de receber a primeira request de teste, e o load testing de três configurações nesse mesmo nó levou outros 58 minutos. O job de throughput inteiro durou 2 horas e 32 minutos, com 81 minutos de otimização de speculative decoding, e o job de TTFT durou 64 minutos, dos quais 12 de kernel tuning.

O load generator roda como training job do SageMaker AI numa instância ml.m5.4xlarge dentro da sua VPC, e por isso alcança cada candidato pela sua rede, sem proxy no caminho medido. Essa é também a razão de todas as medidas serem do lado do cliente.

- O job assume a sua role de execução e confere se consegue alcançar o cluster e se o setup está de pé; se um check falha, ele falha antes de adicionar qualquer nó, e o motivo da falha nomeia o que falta.
- Com OptimizeModel true, roda a otimização que a meta pede: um job de throughput treina um draft model EAGLE 3 para speculative decoding, um job de latência ajusta kernels, e uma meta de custo não roda nenhuma das duas. Cada otimização sai como training job do SageMaker AI na sua conta, fora do cluster, contando na sua quota de training job e escrevendo a saída no Amazon S3.
- O job adiciona o nó de benchmark. O primeiro job de um instance type cria um instance group daquele tipo no cluster, copiando a lifecycle configuration de um group existente, e os jobs seguintes reutilizam o group, adicionando um nó por vez.
- Cada candidato roda como Deployment e Service no seu namespace, um de cada vez, copiando do S3 os kernels ajustados ou o draft model quando a configuração usa otimização. O load generator manda a sua workload em níveis crescentes de concorrência e registra TTFT, latência entre tokens, latência de request e throughput de request e de tokens.
- A limpeza é automática: O job apaga cada candidato depois de medir e remove o nó de benchmark quando a rodada termina, sem tarefa sua entre jobs.
- As recomendações ranqueadas aparecem no DescribeAIRecommendationJob, e cada uma vem com o manifest medido no caminho recommendations/<rank>/deployment.yaml, além de um model package no SageMaker Model Registry.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## O que o job toca

O nó dos runs foi o ml.g7.12xlarge, com duas GPUs NVIDIA RTX PRO 4500 Blackwell de 32 GB cada, e ele entra com o taint PreferNoSchedule: o escalonador evita colocar pods ali, e nada é proibido. Se um pod seu cair nesse nó, ele para quando o nó sai do cluster.

Os candidatos rodam em prioridade 0 com política de preempção Never, então nunca atropelam seus pods. Seus pods de prioridade maior podem atropelar um candidato, e quando isso acontece a AWS tira aquela medição do ranking. O job não drena, não isola e não evicta nada nos seus outros nós, e adicionar o group de benchmark não altera os seus outros instance groups.

Os deep health checks ficam desligados apenas no group de benchmark, porque o HyperPod não aceita taint customizado num instance group que os roda. O job não benchmarka em nenhum nó que já exista: o nó que ele adiciona é a única capacidade que usa no seu cluster, e esse nó conta na sua quota de cluster do instance type enquanto o job dura.

Imagine que seu time serve um modelo nesse mesmo cluster enquanto o job roda.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Duas metas, dois jobs

A AWS publicou dois jobs no mesmo cluster, com OptimizeModel true, usando o Llama-3.2-3B-Instruct, modelo de 3 bilhões de parâmetros da Meta.

Os dois rodaram workload sintética de chat em streaming, com 64 tokens de saída em média e desvio padrão 10. O job de throughput mandava prompts de 100 tokens de entrada em média, com 3.000 requests por nível, e o de TTFT mandava prompts de 512 tokens, com 100 requests por nível; cada nível tinha 30 segundos de warmup. Os candidatos do primeiro run rodaram com tensor parallelism 1, ou seja, uma cópia do modelo por GPU, num namespace sem task governance.

Cada meta devolve um ranking próprio, e eles não precisam coincidir. O que pesa na leitura desses dois jobs é a diferença entre os candidatos dentro do mesmo teste, não o número absoluto, porque todas as medidas vieram de um modelo, um instance type e um tráfego sintético.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Job de throughput

![Tokens/s do rank 1 nos níveis de requests in flight (vLLM 0.35.0 sem speculative)](figuras/07-job-de-throughput.png)

_Tokens/s do rank 1 nos níveis de requests in flight (vLLM 0.35.0 sem speculative)_

O primeiro run mediu três candidatos em 64, 128 e 256 requests in flight, sendo requests in flight o número de requisições abertas ao mesmo tempo no cliente. O asterisco abaixo marca o nível recomendado de cada candidato, o ponto em que o job publicou a recomendação.

O container sem speculative decoding ficou em rank 1, e os dois candidatos com o draft model em rank 2 e rank 3. O job marcou a otimização como NotApplied e informou o baseline com que a comparou.

- Rank 1, vLLM 0.35.0 sem speculative decoding: 4.799,84 tokens/s a 64 requests, 5.993,76 a 128 e 6.466,74 tokens de saída por segundo a 256, o nível recomendado; são 86,4861 requests por segundo de média nesse ponto.
- Rank 1, latências no nível recomendado: TTFT p50 de 146,28 ms, p90 de 183,19 ms e p99 de 849,97 ms, com ITL p50 de 37,75 ms e latência de request p50 de 2.942,01 ms. O p99 de TTFT muito acima do p50 é a cauda do nível de maior carga, e não do ponto mais confortável.
- Rank 2, vLLM 0.35.0 com draft model EAGLE 3 propondo 3 tokens por vez: 2.678,52 tokens/s a 64, 3.050,55 a 128 e 3.309,78 a 256 requests in flight, com TTFT p50 de 96,58, 170,51 e 315,85 ms. Aquele número de 256 requests equivale a 51% do baseline.
- Rank 3, vLLM 0.34.0 com EAGLE 3: 2.686,45 a 64, 3.048,58 a 128 e 3.300,78 tokens/s a 256, com TTFT p50 de 96,41, 170,49 e 316,66 ms. Os dois ranks com draft ficaram separados por menos de 1% de throughput, diferença que não sustenta escolha de versão.
- A recomendação de throughput não é recorde de servidor: o job mede tudo no lado do cliente, pelo load generator, com o tokenizer nomeado na workload configuration.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Por que o draft perdeu

A avaliação do próprio optimization job explica o resultado. O Llama aceitou 23% dos tokens propostos pelo draft, o que dava 1,69 token por passo de decoding em vez de 1.

Essa avaliação rodou de 1 a 16 requests in flight: o draft ficou 2% a 16% mais rápido a 2, 4 e 8 requests e mais lento a 1 e a 16. O job de recomendação mediu de 64 requests in flight para cima, fora da faixa em que ele ajudava, e aí o speculative decoding baixou o throughput em 44% a 49% entre 64 e 256 requests.

Um draft model treinado em texto que não parece o seu tráfego perde aceitação, e a aceitação baixa transforma a otimização em custo de throughput.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## O segundo run

A AWS repetiu o job de throughput mudando uma coisa: o dataset de treino do draft model. Foram 3.000 conversas do Magpie-Llama-3.1-Pro-MT-300K-Filtered, com respostas escritas pelo Llama 3.1 70B Instruct, e a aceitação passou de 23% para 44%. O run mediu de 4 a 40 requests in flight.

Dessa vez o speculative decoding ficou 13% mais rápido a 4 requests in flight, com 507,93 contra 449,03 tokens de saída por segundo, e 5% mais rápido a 16. Nos níveis altos ele voltou a perder: 2% mais lento a 32 e 4% mais lento a 40.

O job compara uma otimização com o baseline no nível de maior throughput, que aqui foi 40 requests in flight, e por isso ranqueou de novo a configuração sem speculative decoding em primeiro. Se o seu tráfego roda em concorrência baixa, compare os níveis dentro do manifest, e não só o topo da lista. O run maior levou 4 horas e 12 minutos, contra 2 horas e 32 minutos do primeiro.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## O job de TTFT

No job de latência, o kernel tuning levou 12 minutos e não produziu nenhuma configuração ajustada. Ele rodou como optimization job num ml.g7.12xlarge separado da medição, e o OptimizationDetails dá o motivo: o tuner não achou kernels que ele ajusta para esse modelo nesse GPU. Os dois candidatos serviram então os kernels default do vLLM.

As medições foram feitas a 1, 8, 16 e 20 requests in flight, e a recomendação veio com o vLLM 0.35.0 a 8 requests. Quem tem a primeira resposta como meta precisa ler os outros níveis também, porque o rank 1 não ganhou tudo.

- Rank 1, vLLM 0.35.0 com kernels default no nível recomendado de 8 requests in flight: 853,83 tokens de saída por segundo, TTFT p50 de 30,06 ms, TTFT p99 de 39,10 ms, ITL p50 de 8,76 ms e latência de request p50 de 686,11 ms.
- O mesmo container, nos outros níveis: 120,95 tokens/s e TTFT p50 de 33,19 ms a 1 request; 1.536,41 tokens/s e TTFT p50 de 34,11 ms a 16; 1.715,46 tokens/s e TTFT p50 de 36,95 ms a 20 requests in flight.
- Rank 2, vLLM 0.34.0 com kernels default: 121,00 tokens/s a 1 request, 846,45 a 8, 1.522,40 a 16 e 1.774,25 tokens/s a 20, com TTFT p50 de 30,42 ms e p99 de 34,03 ms no nível recomendado de 8 requests.
- O 0.34.0 mediu mais throughput a 20 requests, 1.774,25 contra 1.715,46 tokens/s, e teve TTFT p99 menor no nível recomendado, 34,03 contra 39,10 ms. A diferença de throughput entre as duas versões a 8 requests, 853,83 contra 846,45, é pequena o bastante para o critério de escolha vir da sua curva de concorrência.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Validade da medição

Todo job passou pelos checks do benchmark node e, ainda assim, a AWS marcou cada recommendation com MeasurementDegraded como true. O check de start-up, o starting_state_sane, passou só numa forma mais fraca, e a medição contou mesmo assim e entrou na recomendação. A orientação do post é tratar um número degradado como indicativo do que a configuração faz, e não como valor confirmado.

O header de cada manifest repete a avaliação em texto, com o nível recomendado, o que passou em forma mais fraca e uma linha por nível medido. Toda medida veio do lado do cliente, pelo load generator, e cada job partiu da concorrência escrita na workload e subiu os níveis: de 64 a 256 no primeiro run de throughput, de 1 a 20 no de TTFT e de 4 a 40 no segundo run.

Tem outro ponto na conta das medidas. As workload configurations nomearam o tokenizer TinyLlama/TinyLlama-1.1B-Chat-v1.0, porque o tokenizer do Llama 3.2 no Hugging Face exige access approval. Esse TinyLlama contou 17% mais tokens de saída do que o model server reportou para as mesmas respostas, então os números de throughput das seções anteriores saem 17% acima do que sairiam com o tokenizer do modelo. Para contar com um tokenizer gated, guarde um token do Hugging Face no AWS Secrets Manager e nomeie o secret como hf_token em secrets na especificação da workload.

- MeasurementValidity = unvalidated: O SageMaker AI não conseguiu rodar todos os checks no nó.
- MeasurementDegraded = true: Os checks passaram com menos evidência do que o normal.
- MeasurementSweepIncomplete: Informa quanto da varredura de concorrência produziu medida utilizável.
- MeasurementRecoveredFrom: Traz o status final de um benchmark job que parou depois de a medição ter sido concluída, e a recomendação continua usando essa medição.
- Uma recommendation sem nenhuma dessas entradas passou todos os checks do benchmark node por inteiro.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Setup

O setup é uma stack AWS CloudFormation por cluster, criada uma vez. Ela cria a role de execução que o SageMaker AI assume para os seus jobs e a caller policy para as roles que chamam a API; no primeiro cluster de uma VPC, ela também cria o security group do load generator, e um segundo cluster na mesma VPC precisa de stack própria, recebendo o LoadGeneratorSecurityGroupId da primeira stack como parâmetro. Um VPC guarda um único security group de load generator, e a stack que não nomeia o existente falha.

No cluster, a stack cria o namespace dos jobs e dá à role de execução escrita nele e leitura de nodes, pods e priority classes em todo o cluster. Ela adiciona um PriorityClass com valor 0 e política de preempção Never para os pods de benchmark e, se o cluster não tem IAM OIDC provider, cria um. A saída ExecutionRoleArn é o RoleArn que os jobs daquele cluster usam.

A URL do template carrega a região em três lugares: troque us-west-2 pela sua antes de usar. Na run da AWS a stack chegou a CREATE_COMPLETE em 1 minuto e 55 segundos.

- ClusterArn: A ARN do seu cluster HyperPod, que precisa estar na região onde você cria o job; a stack confere se ele bate com o EksClusterName.
- EksClusterName e Namespace: O nome do cluster EKS que orquestra o HyperPod e o namespace onde os jobs rodam, criado pela stack quando não há task governance; com task governance, use o namespace do seu time.
- ModelS3Uris: De um a três prefixos S3 separados por vírgula, os únicos que os pods de benchmark conseguem ler.
- OutputS3Uri: O prefixo sob o qual os jobs escrevem, que não pode ser a raiz de um bucket nem se sobrepor a um prefixo de modelo.
- DatasetS3Uri: Prefixo dos datasets de prompts para treinar o draft model, num bucket só de datasets; um job com meta de throughput e OptimizeModel true precisa dele, e quem adiciona depois atualiza a stack com o novo valor.
- CallerRoleNames: Nomes de roles IAM existentes que chamam a CreateAIRecommendationJob, separados por vírgula; a stack anexa a caller policy a cada uma, sem criar roles novas. Quem entra pela IAM Identity Center deixa o campo vazio e anexa a política dos outputs CallerPolicyName e CallerPolicyPath ao permission set.
- TaskGovernance: True quando o cluster usa HyperPod task governance, o que exige o namespace do time, cuja quota cubra o nó de benchmark; a stack não cria quota.

```
https://aws-sagemaker-hyperpod-cluster-setup-us-west-2-prod.s3.us-west-2.amazonaws.com/resources/ai-recommendation/us-west-2/sagemaker-ai-recommendation-hyperpod-cluster.template.json
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Requisitos do cluster

As checagens abaixo vêm antes de qualquer job, e a maioria das falhas dos runs publicados tinha origem nelas. O describe de offerings lista em quais Availability Zones o instance type existe; o nó de benchmark sobe na zona do subnet de menor ID do cluster, e subnet ID não segue a ordem em que você criou os subnets, então o caminho seguro é colocar cada subnet do cluster numa zona que ofereça o tipo.

- HyperPod orquestrado por Amazon EKS, com status InService e NodeProvisioningMode Continuous. Cluster criado por CloudFormation ou AWS CLI precisa receber Continuous já na criação.
- Endpoint público do EKS ligado, com authentication mode API ou API_AND_CONFIG_MAP.
- Pelo menos um instance group com lifecycle configuration, porque o group de benchmark copia a dele.
- Quota de pelo menos 1 de cluster usage para o instance type benchmarked e 1 de training job usage para o ml.m5.4xlarge, que é a instância do load generator.
- Quota de training job de pelo menos 2 no instance type em que o kernel tuning roda; com menos que isso, o job pula o kernel tuning e segue sem ele.
- Instância livre do tipo escolhido na Availability Zone do subnet de menor ID. Em ml.g5.xlarge a ml.g5.8xlarge e em ml.g6.12xlarge, 9 de 16 recommendation jobs da AWS falharam por isso.
- Patch UpdateClusterSoftware aplicado no HyperPod, sem o qual o job não remove o nó de benchmark.

```
aws ec2 describe-instance-type-offerings --location-type availability-zone-id
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Modelo e rede

O modelo fica no Amazon S3 em formato Hugging Face, com pesos safetensors, sob um dos prefixos que você deu à stack e num bucket da sua conta.

A VPC precisa liberar HTTPS de saída, porta 443, para o Amazon S3 e o Hugging Face Hub, por exemplo com NAT gateway, porque o load generator depende disso. Uma VPC compartilhada por AWS Resource Access Manager não é suportada. Se o seu DHCP options aponta servidores DNS próprios, libere tráfego de DNS do security group do load generator até eles.

- Bucket de modelos: Artefatos em Hugging Face com pesos safetensors, sob um prefixo listado em ModelS3Uris.
- Bucket de datasets: Só datasets de prompts, apontado em DatasetS3Uri, com arquivo JSON Lines em formato ShareGPT, uma conversa por linha, cujo prefixo você nomeia em DatasetConfig. Com dataset no DatasetConfig, o job tira o comprimento de entrada dos prompts do arquivo e ignora prompt_input_tokens_mean.
- Speculative decoding pode treinar num instance type diferente do que você benchmarka, e tenta outros tipos se o primeiro não estiver disponível; nos runs da AWS as duas otimizações rodaram no próprio ml.g7.12xlarge.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Criando o job

O job nasce da CreateAIRecommendationJob de sempre. O que muda é acrescentar o ComputeSpec.ClusterConfig e apontar o RoleArn para a saída da stack. Nesse objeto você passa o ClusterArn, o Namespace e o ComputeAllowance, com uma única entrada em NodeLimits, que nomeia o instance type a benchmarkar em Selector.InstanceType e o teto de nós em MaxNodes.

O teto é limite dentro da sua quota: ele não reserva nó e não sobe quota, e o job usa um nó. Com task governance entra o QueueName, o Kueue LocalQueue do time, omitido em cluster sem governance; PriorityClassName aceita um WorkloadPriorityClass do Kueue, e o job recusa classe com valor acima de 0. Sem task governance, nomear uma classe faz o pedido ou o job falhar.

Na PerformanceTarget escolha throughput, ttft-ms ou cost e deixe o Target vazio: meta numérica ainda é ignorada nesses metrics, e um valor numérico em qualquer outra métrica é recusado. A saída em OutputConfig precisa ficar sob o OutputS3Uri da stack e o modelo sob um dos ModelS3Uris, ou o job falha antes de adicionar nó. Um cluster job benchmarka um único instance type, e o ClusterConfig não combina com InstanceTypes nem com CapacityReservationConfig.

A conta roda um job inacabado por cluster e instance type e quatro cluster jobs inacabados no total. Os pedidos seguintes voltam com erro ResourceInUse, que nomeia o job que está no caminho, e o retry é um job com nome novo mais adiante ou outro instance type para o qual você tenha quota de cluster. Nos clientes, o ClusterConfig exige AWS CLI v2 2.44.4 ou posterior, ou Boto3 e botocore 1.45.4 ou posteriores; versões anteriores rejeitam o pedido com erro de validação de parâmetro, antes de qualquer medição.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## O que vem de volta

As recomendações ranqueadas aparecem no DescribeAIRecommendationJob, melhor primeiro, cada uma com imagem de serving, tipo de instância, contagem de instâncias, cópias do modelo por instância, localização do modelo, variáveis de ambiente e a lista ExpectedPerformance. Essa lista traz latência de request em p50, p90 e p99, TTFT e latência entre tokens, além de throughput de request e de tokens de saída, cada valor com sua estatística e unidade. Os EnvironmentVariables usam o formato de um endpoint do SageMaker AI, e cada recomendação também vem com um model package no Model Registry.

A resposta da API não traz os argumentos de serving, os resource requests nem os containers que copiam os pesos. O que foi medido mesmo fica no deployment.yaml, salvo no Amazon S3, e o header desse arquivo lista as imagens com a origem de cada uma, diz como comparar o SHA-256 que o S3 guarda com o da sua cópia e repete as medidas por nível de concorrência.

O arquivo vem com quatro placeholders: NAMESPACE, SERVICE_ACCOUNT_NAME, WEIGHTS_ROLE_ARN e INSTANCE_GROUP_NAME. Os quatro entram como variáveis de ambiente, e uma única linha substitui todos e manda o arquivo ao cluster. A linha inicial para antes de enviar se qualquer um dos quatro vier vazio, porque o envsubst preencheria o que estiver unset com nada e o YAML iria incompleto.

Se o cluster roda o HyperPod inference operator como add-on do EKS na versão 1.4.0 ou posterior, o job escreve também um inference-endpoint-config.yaml na mesma pasta, traduzido do Deployment medido. Instalado por Helm, o arquivo não vem. Os dois descrevem a mesma configuração medida, então aplique um deles.

- NAMESPACE: O namespace onde você vai servir.
- SERVICE_ACCOUNT_NAME: A service account Kubernetes que os pods usam.
- WEIGHTS_ROLE_ARN: A role IAM que lê o modelo no S3 para essa service account via IRSA, com trust policy admitindo system:serviceaccount:<namespace>:<service account> pelo OIDC provider do cluster e permissões s3:GetObject e s3:ListBucket no prefixo do modelo, mais kms:Decrypt em bucket SSE-KMS.
- INSTANCE_GROUP_NAME: O instance group do HyperPod que vai servir, do tipo recomendado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Teste de pronto

Depois do apply, a confirmação vem em três lugares: o rollout do Deployment, o header do manifest que você acabou de aplicar e a comparação entre o header e o ExpectedPerformance da API.

- [ ] O rollout do Deployment medido termina antes do timeout: rode a linha de acompanhamento abaixo e espere a resposta de rollout concluído, o que confirma que os pods subiram no instance group informado no placeholder.
- [ ] O status do job no DescribeAIRecommendationJob chegou a Completed; em Failed, o campo FailureReason diz o que faltou, e um FailureReason com INSUFFICIENT_CAPACITY_ERROR significa zona sem instância livre.
- [ ] A benchmark instance group aparece no cluster com um nó, e os Deployments de candidato aparecem e somem no seu namespace enquanto o job roda.
- [ ] O header do manifest diz VALID no nível recomendado e nomeia o que passou só em forma mais fraca, como o starting_state_sane dos runs da AWS.
- [ ] As linhas de medida no header batem com o ExpectedPerformance da mesma rank na API, por exemplo o OutputTokenThroughput avg de 6466.74 Tokens/Second do rank 1 do job de throughput.

```
kubectl -n "$NAMESPACE" rollout status deploy --timeout=3600s
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Limites e cobrança

![Nos runs publicados, 9 de 16 recommendation jobs falharam com INSUFFICIENT_CAPACITY_ERROR](figuras/18-limites-e-cobranca.png)

_Nos runs publicados, 9 de 16 recommendation jobs falharam com INSUFFICIENT_CAPACITY_ERROR_

Nos runs publicados, 9 de 16 recommendation jobs falharam com INSUFFICIENT_CAPACITY_ERROR, do ml.g5.xlarge ao ml.g5.8xlarge e no ml.g6.12xlarge. A zona do subnet de menor ID é onde o nó sobe, e ela não tinha instância livre do tipo; o job percebe isso em cerca de um minuto, antes de medir qualquer coisa. É o erro mais frequente do conjunto e o mais barato de evitar, porque a checagem é anterior ao job.

O HyperPod precisa do patch UpdateClusterSoftware para conseguir deletar nós. Sem ele, o job não remove o nó de benchmark, que continua rodando e sendo cobrado. Alguns training jobs dos runs mantiveram a instância em warm pool por 30 minutos depois de terminar, e warm pool é cobrado.

A funcionalidade de inference recommendations nos clusters HyperPod não tem cobrança adicional: o que aparece na fatura é o uso das três peças. No modo cluster você paga o nó de benchmark como nó do seu cluster, o load generator como training job e os optimization jobs que rodarem. No modo provisionizado pagam-se as instâncias provisionizadas e os optimization jobs. Com o job rodando, o nó de benchmark ocupa quota do tipo, então servir no mesmo tipo durante o job exige um nó a mais de quota livre.

- 12 minutos de espera entre o pedido do nó e a primeira request de teste, no ml.g7.12xlarge dos runs: é o custo de uma rodada de provisionamento, e ele se repete a cada job que precisa de nó novo.
- 58 minutos para medir três configurações no mesmo nó, e 2 horas e 32 minutos no job de throughput completo, dos quais 81 minutos de otimização de speculative decoding em quatro training jobs.
- 64 minutos no job de TTFT, com 12 deles de kernel tuning que não produziu configuração ajustada.
- 30 minutos de warm pool cobrado, em training jobs que já tinham terminado nos runs da AWS.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Antes do apply

O header lista as imagens, e a de serving vem pinada por tag, não por digest. Um push posterior sob a mesma tag muda o que roda, então fixe o digest antes de você aplicar. A imagem do run veio como 763104351884.dkr.ecr.us-west-2.amazonaws.com/vllm:0.35.0-gpu-py314-cu132-ubuntu24.04-sagemaker.

O vLLM medido não usa API key, então qualquer pod que alcança o Service consegue chamá-lo. A saída é uma NetworkPolicy ou a flag de api key do vLLM, o --api-key. O arquivo, por outro lado, já traz containers sem root, sem privilege escalation e sem capabilities, sem token da API Kubernetes montado, sem host path e sem rede, PID ou IPC do host.

Os requests de CPU e memória do manifest são o que o nó de benchmark tinha livre, então ajuste se os seus nodes rodam mais DaemonSets. No run da AWS o replicas é 2, uma instância com uma cópia em cada uma das duas GPUs, mas cada cópia pedia a CPU e a memória do nó inteiro: os dois replicas precisariam de dois nós, a menos que você baixe os requests para a metade, e o job não mediu uma cópia desse tamanho. Confira também o SHA-256 que o S3 guarda para o objeto antes de editar o arquivo.

- Fixe a imagem de serving por digest, no formato repositório + @sha256: + digest, antes do apply.
- Decida o controle de acesso ao Service: NetworkPolicy no namespace ou --api-key no vLLM.
- Some quantos DaemonSets seus nodes rodam e ajuste os requests de CPU e memória do manifest.
- Com task governance, acrescente o label kueue.x-k8s.io/queue-name com o LocalQueue do time ao Deployment e ao pod template, e remova requests e limits de ephemeral-storage, que nenhuma quota de compute cobre.
- Ao usar o inference-endpoint-config.yaml do operator, lembre que ele exige enableCustomServiceAccounts ligado no add-on, padrão desligado, que o operator não define security context e portanto rejeita namespace que impõe o Pod Security Standard restricted, e que ele cria um load balancer interno sem autenticação num servidor que escuta na porta 8080.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Roteamento e quota

Outro efeito que aparece na leitura do arquivo: o Service manda cada conexão nova a uma réplica sem olhar a carga e prende cada request naquela mesma réplica. Uma réplica pode então receber mais que a sua parte e mostrar cauda de latência maior que a medida no teste. Para segurar os números medidos, o caminho é um balanceador ou gateway que escolha a réplica com menos requests em aberto.

A estratégia de update no arquivo é Recreate, porque um update rolling acorda o pod novo antes de o antigo devolver as GPUs. Isso corta capacidade durante o update e precisa entrar no seu plano de release.

Num cluster compartilhado com task governance, os candidatos passam pelo Kueue LocalQueue do time como qualquer workload. Admitir um candidato pode retomar a quota que o seu time emprestou e, com isso, preemptar o workload emprestado de outro time. A orientação do post é rodar os jobs com a quota do time parada de emprestar, ou desligar o lending, e isso é decisão de calendário e de conversa com os outros times, alçada acima do que o job controla.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Limpeza

1. Leve os jobs a estado terminal e apague recommendation jobs, benchmark jobs e workload configurations com delete_ai_recommendation_job, delete_ai_benchmark_job e delete_ai_workload_config. Um job que não estiver em estado terminal não sai.
2. Apague o Deployment recomendado, o Service, a service account e a role de leitura de pesos que você criou. O que não for apagado continua no cluster ou na conta.
3. Remova do cluster o instance group que você criou só para servir, num update de cluster com --instance-groups-to-delete. Os nodes de GPU continuam cobrando enquanto o group estiver lá.
4. Copie o LoadGeneratorSecurityGroupId das saídas da stack antes de apagá-la, porque você vai precisar dele para remover o security group depois.
5. Delete a stack e confira que ela falha se ainda houver pod de benchmark no namespace ou nó no cluster; pare os jobs ou espere o fim antes.
6. Limpe os resíduos que um job deixa: benchmark jobs com o prefixo ai-rec, as workload configurations ai-rec, o model package group nomeado pelo job e, depois de speculative decoding, dois models no SageMaker AI, um base e um otimizado.
7. Remova o group de benchmark vazio que fica para cada instance type benchmarkado e, se for apagar a VPC do cluster, delete antes o security group do load generator. Na run da AWS, apagar a VPC sem fazer isso falhou.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## O que os números sustentam

Os dois jobs publicados usaram um modelo, um instance type e um workload sintético de chat em streaming, com o throughput medido em três níveis e o TTFT em quatro. Cada número descreve o comportamento do job nessa configuração: quais candidatos ele competiram, como a otimização foi aplicada e como ela foi reportada.

O ganho de uma otimização para o seu modelo fica de fora dessa leitura, e o caminho para obtê-lo é rodar um job com workload configuration que case com o tráfego de produção. Uma amostra de requests reais vai no DatasetConfig, no lugar das distribuições de tokens, e a especificação da workload aceita ainda request rate, duração do benchmark, ajustes de warmup, conversas multi-turno e service level objectives pelo parâmetro goodput, que conta apenas as requests que respeitam os limites de latência que você definir.

O nível de um resultado é a concorrência no cliente, o número de requests que o load generator manteve em aberto, e não um parâmetro do servidor. O job parte da concorrência que você pôs na workload e sobe os níveis; nos runs foram de 64 a 256, de 1 a 20 e de 4 a 40, e todos os níveis rodaram com o --max-num-seqs do arquivo, que era 256 no run de throughput, igual ao nível recomendado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Disponibilidade

O lançamento vale para clusters SageMaker HyperPod orquestrados por Amazon Elastic Kubernetes Service, incluindo o model optimization, a partir da data do post. O modo de instâncias provisionizadas continua como default, e sem o ClusterConfig o SageMaker AI sobe instâncias on-demand ou pelas ML Reservations e recomenda uma endpoint configuration.

A escolha de rota depende de onde você serve. Quem serve no HyperPod e quer medidas vindo dos próprios nós, da própria rede e dos próprios ajustes de Kubernetes fica no modo cluster. Quem serve em endpoint do SageMaker AI, ou precisa comparar até três instance types num único job, fica no provisionizado.

- US East (N. Virginia), US East (Ohio) e US West (Oregon).
- Asia Pacific (Singapore) e Asia Pacific (Tokyo).
- Europe (Frankfurt) e Europe (Ireland).
- O run da AWS aconteceu em US West (Oregon), e o template publicado é o de us-west-2, com a região escrita em três lugares da URL.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Cuidados

Há também o que o job não entrega medido. Ele não devolve argumentos de serving nem os containers que copiam pesos na resposta da API, não faz o apply no seu namespace de serving e, no modo cluster, ignora meta numérica de performance.

- Fato: Os dois jobs publicados usaram o Llama-3.2-3B-Instruct, um ml.g7.12xlarge e workload sintética. Hipótese para o seu caso: qualquer ganho de otimização lido fora dessas condições.
- Fato: Toda recommendation dos runs veio com MeasurementDegraded como true, e o post manda tratar a medição como indicativa.
- Requisito que passa despercebido: O subnet de menor ID define a zona do nó, e a ordem de criação de subnets não tem relação com o ID.
- Versão de cliente abaixo de AWS CLI v2 2.44.4, ou de Boto3 e botocore abaixo de 1.45.4, faz o pedido ser recusado antes de qualquer medição.
- Sem o patch UpdateClusterSoftware o nó de benchmark fica no cluster cobrando, e o job não tem como removê-lo.
- Imagem pinada por tag pode mudar de conteúdo depois do teste; fixe o digest antes de aplicar.
- O servidor medido sobe sem API key, então o alcance do Service é o seu perímetro.
- Em cluster com task governance, rodar com quota emprestada pode preemptar o trabalho de outro time.
- Confirme que o uso do seu dataset de prompts está alinhado às políticas da sua organização antes de treinar draft model com ele.
- Revisão humana continua no caminho: os requests de CPU e memória, a estratégia Recreate e a ausência de balanceamento por carga exigem leitura sua antes do apply.

Fonte: <https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/>

## Glossário

- SageMaker HyperPod: Serviço da AWS para segurar grupos grandes de GPUs por semanas, treinando ou servindo modelos.
- TTFT: Time to first token, o tempo entre a request chegar e a primeira palavra do modelo aparecer.
- ITL: Inter-token latency, o intervalo entre tokens consecutivos de uma resposta em streaming.
- Requests in flight: Quantas requisições o cliente mantém abertas ao mesmo tempo; é a concorrência do lado do load generator.
- P50, p90, p99: percentis de uma medida, ou seja, o valor abaixo do qual ficam 50%, 90% e 99% das requests.
- Speculative decoding: Técnica em que um modelo pequeno, o draft model, propõe tokens que o modelo grande verifica de uma vez.
- EAGLE 3: Família de draft models usada pelo job de throughput para o speculative decoding.
- Kernel tuning: Ajuste dos kernels que o servidor executa, a otimização que o job aplica quando a meta é latência.
- Tensor parallelism: Número de GPUs que uma cópia do modelo ocupa; tensor parallelism 1 põe uma cópia inteira numa GPU.
- Taint: Marca no nó que diz ao escalonador como tratar pods ali; PreferNoSchedule desaconselha, sem proibir.
- PriorityClass e Never: Nomeiam a prioridade do pod e desligam a preempção, impedindo o candidato de atropelar seus pods.
- Load generator: A instância ml.m5.4xlarge que manda a workload e mede do lado do cliente.
- AIPerf: Ferramenta de benchmark com a qual o job mede os candidatos.
- Safetensors: formato de pesos de modelo; sharded significa dividido em vários arquivos com um model.safetensors.index.json.
- Envsubst: utilitário do shell que substitui variáveis de ambiente dentro de um arquivo, aqui usado para preencher os placeholders do YAML.
- Task governance e LocalQueue: Controle de quota por time no HyperPod, implementado sobre filas do Kueue.
- Warm pool: Instância mantida pronta depois do fim do job, com tempo cobrado.
- Deep health checks: Bateria de testes de hardware do HyperPod, desligada no group de benchmark por causa do taint customizado.

## Para onde ir depois

- Monte hoje uma workload configuration a partir dos seus logs de produção, com as distribuições de tokens reais; é o que faz o ranking valer para o seu tráfego.
- Se você tem uma amostra de requests reais, grave um JSON Lines em formato ShareGPT no prefixo de DatasetS3Uri e troque as distribuições de tokens pelo DatasetConfig.
- Rode o primeiro job num instance type pequeno, onde a quota e a zona são fáceis de garantir, e leia o header do deployment.yaml inteiro antes de aplicar.
- Confira as duas checagens que abrem o checklist: o patch UpdateClusterSoftware no HyperPod e a instância livre na zona do subnet de menor ID.
- Crie o hábito de rodar um job novo quando o modelo ou os pesos mudam, quando o tráfego muda e antes de subir para uma versão nova do seu software de serving.
- Consulte a documentação do SageMaker AI para os requisitos de cluster, a configuração completa da workload e os demais limites.
- Refaça a conta de custo do seu time com o nó de benchmark, o load generator e os optimization jobs, comparando com as rodadas manuais de deploy e load test que saem do caminho.

Fonte: <https://docs.aws.amazon.com/>

## Além do vídeo

- A avaliação do draft model no primeiro run durou 33 minutos e comparou o modelo com e sem o draft, depois de 10 minutos de treino EAGLE 3 e dois passos de preparação de dados.
- O output tokens do workload sintética tinha desvio padrão 10, e cada nível de concorrência tinha 30 segundos de warmup antes da medição.
- Os candidatos do primeiro run de throughput usaram o draft model propondo 3 tokens por vez, detalhe que define o custo de verificação do speculative decoding.
- O parâmetro goodput da workload deixa o job contar apenas as requests que respeitam limites de latência definidos por você, em vez de todas.
- A especificação da workload aceita request rate, duração do benchmark e conversas multi-turno, além das distribuições de tokens.
- O inference-endpoint-config.yaml do operator vem com um load balancer interno sem autenticação e com o servidor escutando na porta 8080.
- Um segundo cluster na mesma VPC precisa receber o LoadGeneratorSecurityGroupId da primeira stack, porque a VPC admite um único security group de load generator.
- Cada recommendation também corresponde a um model package no SageMaker Model Registry, com a ARN listada em ModelDetails.
- A lista de optimization jobs e training jobs residuais é encontrada pelo prefixo ai-rec, que usa o começo do nome do seu job.
- No run da AWS, os três níveis de 64, 128 e 256 requests apareceram no header com o status success e a validade valid para cada um, sem request falha.
