# Troque o chute por uma medição antes de dividir o modelo

_2026-12-27 · tutorial_

Dividir um modelo entre nós de GPU é decidir quanto tráfego sai da máquina, e essa decisão pesa mais do que a rede: na medição da AWS em dois p5en.48xlarge, trocar o corte do mesmo treino derrubou a vazão em 47%, e um fallback silencioso do EFA para sockets custou 64%. Esta apostila monta o fluxo completo, em cinco etapas e quinze passos: confirmar que o NCCL está de fato no EFA, ler a hierarquia de rede dos nós, medir o custo de cada corte com um modelo e um batch fixos, ordenar os ranks e pedir nós próximos ao escalonador. Cada passo traz o comando copiado, o resultado esperado e o que fazer quando algo não bate. No fim você tem um teste isolado para reproduzir a queda de transporte, um glossário dos termos de paralelismo e um caminho de limpeza que não destrói dados compartilhados.

## O que você terá no fim

Ao terminar esta apostila você terá um fluxo de trabalho consciente de colocação para treino multi-nó em Amazon EKS e SageMaker HyperPod, com Slurm no HyperPod ou no AWS ParallelCluster como alternativa. O fluxo transforma duas decisões, como fatiar o modelo entre as GPUs e em quais nós o job roda, em cinco etapas que se aplicam a todo job multi-nó.

Na prática, você vai saber: Travar o job para que ele só registre resultado com o tráfego de coletivos de fato no EFA, publicar os contadores de hardware da placa no monitor, ler as camadas de rede dos nós pelos rótulos do cluster ou pela API, medir a latência entre pares de nós, precificar cada corte com um modelo e um batch idênticos, ordenar a lista de hosts pela hierarquia e pedir ao escalonador nós próximos.

Duas etapas carregam a maior parte do ganho: verificar o transporte e escolher o corte do modelo. As outras três tornam a colocação deliberada, o que muda pouco no treino e pesa mais na inferência, tema da segunda parte do guia da AWS.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## O fato: o que a AWS mediu em dois p5en.48xlarge

Quando um job de treino ocupa mais de um nó de GPU, uma parte de cada passo espera a rede, e todas as GPUs esperam junto. Nos testes internos da AWS em dois nós p5en.48xlarge, uma escolha de corte custou 47% da vazão do mesmo modelo, e um fallback silencioso do Elastic Fabric Adapter (EFA) para sockets TCP custou 64%.

O procedimento foi validado num cluster Amazon EKS de oito nós e num cluster Slurm, com o contêiner NVIDIA NeMo Framework rodando Megatron-LM. O resultado central do ensaio é uma divisão de responsabilidade: o corte do modelo (o layout) decidiu quase tudo, e a escolha dos nós (a colocação) decidiu quase nada, naquele tamanho de cluster.

Isso não significa que a colocação seja irrelevante. Significa que, para treino, ela tem menos influência que o fatiamento, e que a mesma hierarquia de rede responde de forma diferente na inferência, o que a segunda parte do guia trata.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## As cinco etapas, na ordem de uso

As etapas seguem a ordem de uso, porque cada uma entrega a entrada da seguinte: sem confirmar o transporte você não sabe em que terreno está medindo; sem ler a hierarquia você não tem como ordenar nem agendar; sem medir o custo dos cortes você não tem como escolher o layout.

1. Verificar o transporte: Travar todo job para que o NCCL use o EFA e acompanhar os contadores de hardware do EFA. Resultado esperado: o job só grava resultado com o transporte confirmado.
2. Ler a topologia: Descobrir quais nós compartilham o mesmo nó de rede, pelos rótulos do EKS ou pela API DescribeInstanceTopology. Resultado esperado: você sabe qual par de nós é o mais próximo da sua alocação.
3. Escolher o layout: Manter o paralelismo de tensor, que conversa a cada camada, dentro do nó, e deixar data e pipeline paralelismo cruzarem. Resultado esperado: o tráfego frequente fica no NVLink.
4. Ordenar os ranks: Ordenar a lista de nós pela topologia, para que o anel do NCCL use os links mais curtos. Resultado esperado: o padrão de comunicação entre nós acompanha a hierarquia.
5. Agendar a colocação: Deixar o escalonador manter os nós de cada job próximos. Resultado esperado: o job sobe nos nós certos, e não em qualquer par disponível.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Como isso funciona: a rede debaixo dos seus nós

![NVLink dá 900 GB/s dentro do nó; pelo EFA, entre nós, são 50 GB/s: nove vezes menos.](figuras/04-como-isso-funciona-a-rede-debaixo-dos-se.png)

_NVLink dá 900 GB/s dentro do nó; pelo EFA, entre nós, são 50 GB/s: nove vezes menos._

Um nó p5en.48xlarge tem oito GPUs NVIDIA H200. Dentro do nó, NVLink e NVSwitch conectam cada GPU a todas as outras a 900 GB/s por GPU. Entre nós, o tráfego passa pelo EFA: 16 interfaces de rede e 3.200 Gbps por nó, o que dá 400 Gbps (50 GB/s) por GPU em cada direção, cerca de um nono do que cada GPU tem dentro da máquina. Comparando os dois sentidos, a relação é de nove vezes.

Quem decide qual tráfego sai do nó é o corte do modelo. A NVIDIA Collective Communications Library (NCCL) roda esses coletivos, e o plugin aws-ofi-nccl leva esse tráfego entre nós pelo EFA.

A pilha do ensaio usa Amazon FSx for Lustre como armazenamento compartilhado, com datasets e arquivos de checkpoint no Amazon S3, e Amazon CloudWatch ou Prometheus para as métricas do EFA. Tudo roda em uma única zona de disponibilidade, porque tráfego EFA não atravessa zonas de disponibilidade. Esse é o primeiro requisito silencioso: dois nós em AZs diferentes não formam um par próximo, pois não têm caminho EFA entre si.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Os quatro cortes e o que cada um manda pela rede

Jobas grandes combinam quatro formas de dividir o trabalho, e cada uma tem um volume e uma cadência de comunicação diferentes. Entender essa cadência é entender por que um corte dói menos que outro.

O paralelismo de tensor (TP) divide as matrizes de peso de cada camada entre as GPUs. Cada camada então precisa de quatro all-reduces por micro-lote (dois no caminho direto, dois no caminho de volta): operações coletivas que somam resultados parciais no grupo. Eles são frequentes, e a camada seguinte espera por cada um. O paralelismo de dados (DP), incluindo o fully sharded data parallelism (FSDP), dá a cada grupo de GPUs dados diferentes; os grupos combinam gradientes uma vez por passo, em mensagens grandes que podem se sobrepor ao cálculo.

O paralelismo de pipeline (PP) coloca camadas diferentes em GPUs diferentes e passa ativações entre estágios vizinhos, um par de GPUs por fronteira, na cadência dos micro-lotes. O paralelismo de especialistas (EP) espalha os especialistas de um modelo mixture-of-experts pelas GPUs e roteia cada token aos seus especialistas com trocas all-to-all. A frequência com que cada dimensão fala, porém, depende do esquema de paralelismo e da implementação, não é um número fixo por nome de técnica.

Fonte: <https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/parallelism-guide.html>

## Os números do ensaio, e o que cada um significa

Todos os números abaixo vêm do ensaio da AWS descrito no guia, e servem como referência de ordem de grandeza, não como expectativa para o seu cluster. Cada item diz o que o número mede e o que ele não permite concluir.

- 74.659 tokens/s: configuração A (tensor paralelo 8 dentro de cada nó, data paralelo 2 cruzando os nós), no Slurm do ensaio, com sequência de 4.096 tokens. É a linha de base; só o gradiente atravessa entre os nós.
- 72.204 tokens/s: configuração P (tensor 8 dentro do nó, pipeline 2 cruzando), cerca de 3% abaixo da base, arredondamento de um cálculo de 3,29% entre 72.204 e 74.659. No EKS do ensaio, em duas rodadas alternadas, o relato é de 2,4%.
- 39.820 tokens/s: configuração B (tensor paralelo 16 esticado pelos dois nós), cerca de 47% a menos que a base (46,66% no cálculo).
- 40.204 tokens/s: controle B', um nó só fazendo o trabalho por GPU de B, com modelo mais estreito. Ficou pouco acima do resultado esticado; como o modelo do controle é diferente, não é controle perfeitamente equivalente.
- 1.568 all-reduces por passo no controle B' (os mesmos do tensor 16), todos sobre NVSwitch, contra 784 na configuração A: a fatia respondeu por cerca de 95% do custo e a rede por cerca de 5%.
- 2%, 24% e 19% de vazão perdida ao dividir um grupo de tensor 8 entre dois nós, com mensagens de 32 MiB, 64 MiB e 128 MiB. São cifras do ensaio, para reproduzir na sua faixa de sequência.
- 8,2, 9,3 e 11,3 µs de latência de ida de mensagem de 8 bytes: piso dentro do nó, pares do mesmo nó de rede de camada 3 e pares que só dividem a camada 2. Cruzar para um nó de outro grupo da camada 3 somou cerca de 2 µs, 22% a mais.
- 35,0 µs: a latência única que o plugin aws-ofi-nccl reporta para todo salto entre nós no p5en.48xlarge, perto ou longe.
- 392, 4,4 e 19 GB/s: largura de barramento do mesmo coletivo de 256 MiB em 16 GPUs, com transporte EFA confirmado, no fallback em pods do EKS e nos nós Slurm. Não é capacidade física da placa nem taxa de treino.
- 27.795 contra 77.635 tokens/s: o job inteiro no EKS rodando em sockets em vez de EFA, cerca de 64% menos vazão. São tokens por segundo, grandeza diferente da largura de barramento acima.
- 0,36%: diferença de vazão do par mais distante (cerca de 27% a mais de latência) no teste de colocação. Chamar essa variação de ruído exige incerteza medida no seu cluster.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Antes de começar

Você precisa do cluster (no EKS, com os plugins NVIDIA e EFA); falta cota, o tipo de instância e duas permissões de leitura. Definir o Topology do Kueue pede cluster-admin; sem ele, use o nodeSelector.

- Um cluster Amazon EKS com os plugins de dispositivo da NVIDIA e do EFA, ou um cluster SageMaker HyperPod no EKS ou em Slurm. No Slurm, o AWS ParallelCluster 3.14 ou posterior também serve.
- Cota para pelo menos dois nós de GPU com EFA habilitado, numa única zona de disponibilidade.
- Tipos de instância que suportem ec2:DescribeInstanceTopology, necessários para as etapas de colocação.
- Permissões IAM de leitura ec2:DescribeInstances e ec2:DescribeInstanceTopology.
- Cerca de duas horas de tempo de nó GPU: É a estimativa de tempo do ensaio, não um orçamento fixo nem uma garantia. Confira o preço atual antes.
- Armazenamento compartilhado (Amazon FSx for Lustre, com datasets e checkpoints no S3) e um destino para as métricas do EFA (CloudWatch ou Prometheus).

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Etapa 1: por que a verificação do transporte vem primeiro

A falha aqui é silenciosa. Se o NCCL não consegue carregar o plugin do EFA, ele cai para sockets TCP e o job conclui sem报错, sem erro nenhum na saída. É por isso que essa verificação vem antes de qualquer medição: sem ela, você pode estar comparando cortes em transportes diferentes e atribuindo a queda ao layout.

A diferença é grande o bastante para enganar. O mesmo coletivo de 256 MiB em 16 GPUs alcançou 392 GB/s de largura de barramento no EFA; no fallback, o registro é de 4,4 GB/s nos pods do EKS e de 19 GB/s nos nós Slurm. Num job inteiro, a configuração A treinou 64% mais devagar em sockets no EKS: 27.795 tokens por segundo contra 77.635.

A correção é dupla: Fixar o caminho absoluto da biblioteca dentro do contêiner, e fazer cada job recusar registrar resultado enquanto qualquer processo do NCCL não reportar Using network Libfabric.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 1: fixe o plugin do EFA pelo caminho absoluto

Rode isto dentro do contêiner, em cada nó, antes de o torchrun ou o srun iniciar o job. A variável aceita um nome válido: o NCCL tenta carregar exatamente esse nome, depois procura a biblioteca de plugin de rede com o sufixo e, sem plugin, pode usar uma implementação interna. Um nome que não resolve derruba o job para o transporte de reserva.

As imagens da AWS instalam a biblioteca em diretórios diferentes, então o caminho é buscado em vez de digitado. Ligar a depuração faz cada processo declarar, no log de inicialização, a rede que usou; os contadores do EFA também ajudam a confirmar.

Fixar o provedor do libfabric é um ajuste diferente e não substitui o plugin: uma variável força a rede usada pelo NCCL, a outra escolhe o provedor do libfabric, e nenhuma das duas carrega o plugin no lugar da outra.

- Ação: Exportar as três variáveis antes do lançador. Resultado esperado: o job sobe e o log do NCCL passa a registrar a rede usada por cada processo.
- Ação: Conferir com NCCL_DEBUG=INFO que a linha de inicialização declara a rede correta em todos os ranks, antes de ler qualquer número de desempenho.

```
export NCCL_NET_PLUGIN=$(find /opt/amazon -name libnccl-net-ofi.so | head -1)
export NCCL_DEBUG=INFO
NCCL_DEBUG_SUBSYS=INIT,NET
```

Fonte: <https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html#nccl-net-plugin>

## Passo 2: verifique se cada processo ficou no EFA

Rode isto depois do job, com o log já gravado. Contar linhas de log engana, e é tentador fazer isso: o teste extrai o host e o identificador do processo, elimina duplicatas e compara processos identificados, não máquinas. Em dois nós com oito GPUs cada, o mundo do treino tem dezesseis ranks, e dois hosts não significam dezesseis.

A checagem certa pede duas coisas ao mesmo tempo: todos os ranks esperados em Libfabric e zero registro em socket. Passado esse portão, o job só grava resultado com o transporte confirmado, e aí dá para olhar a rede por fora.

- Ação: Ajustar WORLD para o número de ranks do seu job (aqui, 16) e rodar o script sobre o arquivo de log. Resultado esperado: nenhuma saída, ou seja, todos os processos no Libfabric.
- Ação: Se aparecer qualquer linha de Socket ou contagem menor que WORLD, o script avisa e aborta com exit 1, descarte aquela rodada em vez de anotar a vazão.

```
WORLD=16
efa=$(grep -oE "[A-Za-z0-9.-]+:[0-9]+:[0-9]+ [[0-9]+] NCCL INFO Using network Libfabric" job.log \
  | cut -d: -f1,2 | sort -u | wc -l)
tcp=$(grep -c "Using network Socket" job.log)
if [ "$tcp" -gt 0 ] || [ "$efa" -lt "$WORLD" ]; then echo "NOT EFA: $efa of $WORLD processes on Libfabric, $tcp on sockets; discard this run"; exit 1 fi
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 3: publique os contadores do EFA no monitor

O log prova o transporte no instante da inicialização; ele não conta o que acontece durante o passo. Para isso entram os contadores de hardware da placa, exportados como métricas por nó. Quatro bastam para começar: bytes lidos, bytes escritos, retransmissões e descartes recebidos.

O sample oficial efa-node-exporter publica esses contadores no Prometheus como node_amazonefa_<counter> e no agente do CloudWatch como métricas efa_*. No SageMaker HyperPod, o coletor já vem com o complemento de observabilidade. Num cluster EKS comum, rode o coletor como DaemonSet, porque os pods da aplicação podem não enxergar os contadores.

O guia não é um comando único: Antes vêm região, conta, imagem e versionamento, o envio da imagem ao registro e a soma do repositório do Helm. Só então os dois comandos abaixo geram o arquivo de valores e instalam o chart, e a instalação deve ser feita por operador autorizado a instalar no cluster.

- Ação: Seguir os pré-requisitos do guia (região, conta, imagem e versionamento, imagem enviada ao registro, repositório Helm) e depois rodar os dois comandos. Resultado esperado: um pod do coletor por nó.
- Ação: Procurar no painel as séries node_amazonefa_* subindo durante o treino. Resultado esperado: bytes lidos e escritos acompanhando o job.
- Ação: Se a contagem de bytes RDMA não sair do lugar num job de dois nós, trate como indício de tráfego fora do EFA, e confirme cruzando janela, dispositivo, log e carga de um job vizinho antes de concluir.

```
envsubst < ./efa-exporter-values-temp.yaml > efa-exporter-values.yaml
helm install efa-node-exporter -f efa-exporter-values.yaml prometheus-community/prometheus-node-exporter
```

Fonte: <https://github.com/aws-samples/awsome-distributed-training/blob/main/observability/efa-node-exporter/EKS/README.md>

## Passo 4: leia as camadas de rede dos nós

A AWS descreve a rede sob os seus nós como uma hierarquia de camadas de nós de rede. No EKS, essa hierarquia já chega como rótulo em cada nó, e é nela que o planejador se apoia depois. Peça as camadas de uma a quatro e veja qual o seu tipo realmente preenche.

Não assuma quatro níveis: A maioria dos tipos suportados, como o p5en.48xlarge, reporta três, e p6-b200.48xlarge e p6-b300.48xlarge reportam quatro. Pedir a camada que o seu tipo não reporta devolve coluna vazia.

No cluster de oito nós medido no ensaio, todos os nós dividiam um único nó de rede de camada 1 e um de camada 2, e os valores de camada 3 os separavam em cinco grupos. Com os rótulos em mãos, o primeiro par de nós próximos já aparece.

- Ação: Rodar o comando de listagem com os rótulos de camada 1 a 4. Resultado esperado: cada nó volta com os identificadores de rede por camada, e os iguais na camada de baixo formam o par mais próximo.
- Ação: Anotar os identificadores do seu cluster. Os IDs são derivados por conta, então leia os seus em vez de copiar de print.

```
kubectl get nodes -l node.kubernetes.io/instance-type=p5en.48xlarge \
  -L topology.k8s.aws/network-node-layer-1 \
  -L topology.k8s.aws/network-node-layer-2 \
  -L topology.k8s.aws/network-node-layer-3 \
  -L topology.k8s.aws/network-node-layer-4
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 5: consulte a hierarquia direto na API

Os rótulos do cluster saem dessa mesma consulta, feita no serviço de computação. No Slurm, ela é o caminho para ler a hierarquia: a configuração de topologia do escalonador também pode expô-la, conforme o cluster. Nos dois ambientes do ensaio a consulta serve, no EKS confirma os rótulos, e no Slurm alimenta o arquivo de topologia.

A leitura da saída é simples: Cada instância volta com os nós de rede de cima para baixo, na mesma ordem das camadas dos rótulos. Duas instâncias que dividem as duas primeiras camadas e divergem na terceira estão mais longe do que um par igual na terceira.

Guarde essa saída: Ela é a entrada do passo seguinte, que mede quanto custa cada camada. Sem a permissão de descrever instâncias e topologia, o comando falha, e alguns tipos de instância não sustentam a consulta.

- Ação: Trocar os IDs de exemplo pelos IDs das suas instâncias e rodar. Resultado esperado: uma linha por instância com os nós de rede em ordem, do nível mais alto para o mais baixo.
- Ação: Comparar os dois IDs de camada 3 do seu par candidato. Resultado esperado: você sabe se o par é o mais próximo disponível antes de agendar o job.

```
aws ec2 describe-instance-topology --instance-ids i-1111111111example i-2222222222example \
  --query 'Instances[].[InstanceId,NetworkNodes]' --output text
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 6: meça a latência entre pares de nós

Rótulo diz onde o nó está; a sonda diz quanto custa estar ali. A medição usa o fi_pingpong do libfabric para a latência de ida de uma mensagem de 8 bytes entre dois nós, com o mesmo nome de dispositivo EFA em todos os nós e, no procedimento relatado, quatro rodadas por par com a primeira descartada.

O primeiro comando lista os domínios RDM deste nó e serve para escolher um dispositivo que todos os nós tenham, o nome muda por nó, e comparar pares com dispositivos diferentes não compara nada. No p5en.48xlarge são 16 domínios RDM, um por dispositivo EFA.

O segundo bloco sobe o servidor num nó e o cliente no outro. A coluna usec/xfer traz o tempo de cada transferência, em microssegundos; o ensaio lê esse número como latência de ida da mensagem.

- Ação: Listar os domínios e escolher um com nome igual em todos os nós. Resultado esperado: uma lista de domínios -rdm, e um nome escolhido para DEV.
- Ação: Rodar a primeira linha no nó servidor e a segunda no cliente, com o endereço do nó servidor. Resultado esperado: uma tabela por transferência, com o valor de usec/xfer.
- Ação: Repetir dentro da alocação do job e registrar quais nós ele usou, porque um nome pode apontar para hardware diferente depois de uma redução de escala.

```
/opt/amazon/efa/bin/fi_info -p efa | awk '/domain:/ && /-rdm/ {print $2}' | sort -u
FI=/opt/amazon/efa/bin/fi_pingpong; DEV=rdmap85s0-rdm
$FI -p efa -e rdm -d $DEV -S 8 -I 2000
$FI -p efa -e rdm -d $DEV -S 8 -I 2000 <node-A-address>
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Exemplo: o que a sonda mostrou em oito nós

Imagine que você rodou essa sonda em todos os pares de oito nós p5en.48xlarge de um cluster EKS, como o sample efa-latency faz: ele roda isso para todos os pares como job do Kubeflow MPI Operator e agrupa os pares por quantas camadas de rede eles compartilham. Um piso medido entre dois dispositivos do próprio nó impede que uma máquina lenta pareça distante.

No ensaio, esse agrupamento concordou com os rótulos. Os quatro pares sob um mesmo nó de rede de camada 3 foram mais rápidos que todos os outros 24 pares, por pelo menos 1,5 µs, e mensagens de 1.024 bytes se separaram do mesmo jeito. Esses números vêm de uma única zona de disponibilidade, um tipo de nó e uma hora: repita a sonda na sua alocação antes de tratá-los como seus.

- Piso dentro de um nó (8 nós medidos): 8,2 µs em média, com faixa de 8,0 a 8,4 por nó.
- Mesmo nó de rede de camada 3 (4 pares): 9,3 µs em média, faixa de 9,2 a 9,3.
- Nós de camada 3 diferentes, mas mesma camada 2 (24 pares): 11,3 µs em média, faixa de 10,8 a 11,9.
- Cruzar para um nó de outro grupo da camada 3 somou cerca de 2 µs, 22% a mais sobre a latência do par mais próximo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 7: fixe o modelo e o batch de comparação

Antes de julgar qualquer corte, o trabalho por passo precisa ser idêntico entre os cenários. Por isso o ensaio fixa um GPT de cinco bilhões de parâmetros, com vinte e quatro camadas e dados simulados, e roda cada configuração com o mesmo batch global. A dimensão oculta e a sequência são 4.096, e cada cenário roda oitenta iterações.

O modelo caberia numa única GPU; essa escolha é deliberada, porque faz da comunicação uma fatia grande de cada passo e deixa as diferenças entre cortes visíveis. No ensaio, cada configuração rodou em três a cinco alocações separadas, que concordaram em cerca de 2%.

Duas flags descrevem comprimentos diferentes: uma define o tamanho da sequência de treinamento, outra a tabela de posições. São conceitos distintos, mas a tabela de posições precisa suportar a sequência escolhida; no exemplo, os dois parâmetros foram associados para comparar comprimentos. A vazão vem do tempo por iteração, na mediana das últimas oito janelas registradas pelo ensaio.

- Ação: Exportar CUDA_DEVICE_MAX_CONNECTIONS=1 em cada nó e definir o bloco MODEL. Resultado esperado: o Megatron-LM aceita o tensor paralelo, que essa variável exige.
- Ação: Conferir no primeiro log se os comprimentos combinados são os que você quer medir. Resultado esperado: o treino inicia sem erro de posição fora da tabela.

```
export CUDA_DEVICE_MAX_CONNECTIONS=1
MODEL="--num-layers 24 --hidden-size 4096 --num-attention-heads 32 --seq-length 4096 \
  --max-position-embeddings 4096 --micro-batch-size 1 --global-batch-size 16 --bf16 \
  --mock-data --tokenizer-type NullTokenizer --vocab-size 32000 --lr 1.5e-4 \
  --train-iters 80 --log-interval 5 --eval-iters 0 --eval-interval 1000"
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 8: rode o tensor paralelo dentro do nó

Esse é o cenário de referência e serve de linha de base para tudo que vem depois. O tensor paralelo de oito dentro de cada nó segura a comunicação no NVLink, e só o gradiente atravessa entre os dois grupos de dados. Anote o seu número de partida: sem essa base, qualquer queda depois vira impressão.

No Slurm do ensaio, essa configuração marcou 74.659 tokens por segundo. O comando usa o rendezvous estático do torchrun com o rank de nó explícito, porque a ordem dos nós importa no passo seguinte.

Rode nas duas variáveis de ambiente NODE_RANK e NODE_0 já definidas, uma execução por nó, com o plugin do passo 1 exportado em ambos.

- Ação: Rodar o comando em cada um dos dois nós, com NODE_RANK 0 e 1. Resultado esperado: o treino sobe nos 16 GPUs.
- Ação: Ler o log e registrar a vazão em tokens por segundo. Resultado esperado: um número de partida, na mesma faixa de ordem do ensaio para esse layout.

```
torchrun --nnodes 2 --nproc-per-node 8 --node-rank $NODE_RANK --master-addr $NODE_0 \
  pretrain_gpt.py $MODEL --tensor-model-parallel-size 8
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 9: acrescente o paralelo de pipeline

Aqui a rede deixa de levar só o gradiente. O pipeline leva ativações no caminho direto e gradientes no caminho de volta, um par de GPUs por fronteira, na cadência dos micro-lotes. Manter o comando do passo anterior e acrescentar esta flag na chamada do treino, junto do bloco MODEL.

No ensaio em Slurm, com o GPT de cinco bilhões em sequência de 4.096, esse corte perdeu cerca de 3% da vazão: foram 72.204 tokens por segundo contra 74.659 da linha de base, arredondando um cálculo de 3,29%. No EKS do ensaio, em duas rodadas alternadas, o relato é de 2,4%.

A ociosidade nas duas pontas do passo depende do número de micro-lotes e da agenda, então compare sempre com o mesmo batch e guarde o seu próprio número antes de concluir. Os dois percentuais valem para o layout de referência, não são taxa prevista para qualquer modelo.

- Ação: Acrescentar a flag ao comando do passo 8, mantendo modelo, batch e iterações. Resultado esperado: o mesmo treino divide camadas entre os dois nós e registra a própria vazão.
- Ação: Comparar com a linha de base do seu cluster, não com o número do ensaio. Resultado esperado: uma diferença percentual sua, na mesma ordem de grandeza.

```
--pipeline-model-parallel-size 2
```

Fonte: <https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/parallelism-guide.html>

## Passo 10: estique o tensor paralelo pelos dois nós

Esta é a divisão que mais perde nos mesmos dois p5en.48xlarge. Levar o tensor para 16 derrubou a vazão de 74.659 para 39.820 tokens por segundo, cerca de 47% a menos (46,66% no cálculo). Troque a flag no mesmo comando do passo 8, mantendo batch e iterações.

O controle do ensaio roda a mesma fatia de cada GPU num nó só, com o modelo mais estreito, metade das cabeças de atenção, da largura feed-forward e do vocabulário, e marcou 40.204 tokens por segundo. Isso é pouco acima do resultado esticado, não abaixo; como o modelo do controle é diferente, ele não é um controle perfeitamente equivalente.

A leitura do ensaio é que quase nada dessa queda é rede. Cada GPU ali repete os 1.568 all-reduces por passo do tensor largo, contra 784 da linha de base com tensor 8, todos sobre o NVSwitch do nó. Matriz menor rende menos e todo coletivo tem custo fixo, mesmo no NVLink; no relato, o fatiamento respondeu por cerca de 95% da perda e a rede por 5%. Antes de cortar, separe quanto é fatia e quanto é travessia, senão você otimiza o problema errado.

- Ação: Substituir o tamanho do tensor paralelo no comando do passo 8. Resultado esperado: cada camada passa a somar resultados nos 16 GPUs.
- Ação: Registrar a vazão e compará-la com a linha de base do seu próprio passo 8. Resultado esperado: você vê se a queda do seu cluster tem a mesma origem do ensaio.

```
--tensor-model-parallel-size 16
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 11: compare mensagens maiores mudando o comprimento

O custo da travessia não é fixo: Ele acompanha o tamanho da mensagem. Para medir isso, o ensaio isola a travessia comparando um grupo de tensor 8 num nó com o mesmo grupo dividido 4 + 4 entre dois nós, e muda os dois comprimentos juntos, a sequência de treinamento e a tabela de posições, para não desalinhar a comparação. No grupo dividido, o mesmo tensor 8 usou quatro GPUs por nó, com as quatro primeiras visíveis em cada um.

O tempo extra por coletivo saltou mais de dez vezes entre as mensagens de 32 e 64 MiB, e um modelo mais largo com os mesmos tamanhos de mensagem pagou algo parecido. Restringir o algoritmo de árvore derrubou a perda para cerca de 12% e 9% nos dois comprimentos maiores, no mesmo relato; isso é configuração de disponibilidade, não garantia de desempenho, com efeito e escrita mudando por versão, e nas versões recentes permitindo escolha por coletivo.

- Sequência 4.096, mensagem de 32 MiB: 2% de vazão perdida ao dividir o grupo de tensor 8 entre dois nós.
- Sequência 8.192, mensagem de 64 MiB: 24% de perda.
- Sequência 16.384, mensagem de 128 MiB: 19% de perda.
- Nos dois comprimentos maiores, a rede respondeu por aproximadamente 30% do tempo extra do tensor de 16 no relatório do ensaio.
- Para testar a restrição de algoritmo: NCCL_ALGO=allreduce:^tree, e teste primeiro nos seus próprios tamanhos de mensagem, porque isso substitui a escolha do NCCL em todo all-reduce.

```
NCCL_ALGO=allreduce:^tree
```

Fonte: <https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html#nccl-algo>

## Passo 12: ordene a lista de hosts pela hierarquia

O NCCL não enxerga a rede sob os seus nós, mas você pode arranjar o que ele vê. Ele numera os nós na ordem em que os ranks aparecem e constrói o anel de cada nó para o seguinte, então o arquivo de hosts decide quais nós trocam tráfego, a ordem influencia o padrão de comunicação, sem garantir a montagem de um único anel físico.

O guia de topologia do aws-ofi-nccl traz o script hostfile-topologify.py, que ordena um arquivo de hosts pela DescribeInstanceTopology para o mapeador sequencial do Open MPI; o sample topology-aware-nccl-tests faz o mesmo para Slurm. O script espera um arquivo com um host por linha, pede as dependências instaladas num ambiente virtual e as permissões de consulta do EC2.

O sample oficial de Slurm traz um arquivo com nome de script com sublinhado, diferente do nome usado no plugin; use o nome do arquivo que está no repositório que vocêclonou.

- Ação: Gerar um arquivo com um host por linha, instalar as dependências num ambiente virtual e rodar o script com entrada e saída nomeadas. Resultado esperado: um arquivo de hosts agrupado por camada de rede.
- Ação: Conferir se as permissões de consulta do EC2 estão presentes na conta que executa o script. Resultado esperado: a consulta de topologia responde em vez de falhar.

```
python3 hostfile-topologify.py --input hostfile --output hostfile_topo_aware
```

Fonte: <https://github.com/aws/aws-ofi-nccl/tree/master/contrib/scripts/topology_aware>

## Passo 13: compare as duas ordens nos coletivos

Depois de ter os dois arquivos, rode os coletivos nas duas ordens e compare. O laço abaixo usa quatro workers sob dois nós de rede de camada 3 (A1, A2, B1 e B2), com os nomes de host do arquivo do MPI: uma lista ordenada e uma intercalada. O Open MPI posiciona os ranks na ordem do --host, e o NCCL monta o anel entre nós na ordem dos ranks.

No ensaio, essa comparação não mostrou diferença consistente de 32 MiB para cima: dentro de 1% no all-reduce e cerca de 3% no all-gather e no all-to-all, nos dois sentidos. Abaixo de 4 MiB, a variação entre rodadas superou os cerca de 2 µs por salto que a sonda prevê, então mensagens pequenas ficam sem preço.

Um detalhe de leitura: O primeiro tamanho de cada rodada pode carregar configuração de primeira vez, que chegou a ser até 2,3 vezes mais lento em qualquer uma das ordens. Compare de 32M para cima e alterne as duas ordens em várias rodadas.

- Ação: Rodar o laço com os quatro hosts, agrupados ou intercalados. Resultado esperado: três coletivos por ordem, com largura de barramento por tamanho.
- Ação: Alternar as duas ordens em várias rodadas e comparar só de 32M para cima. Resultado esperado: você sabe se a ordenação vale algo no seu cluster, em vez de supor.

```
for HOSTS in $A1:8,$A2:8,$B1:8,$B2:8 $A1:8,$B1:8,$A2:8,$B2:8; do
  for TEST in all_reduce_perf all_gather_perf alltoall_perf; do
    mpirun --allow-run-as-root -np 32 --host $HOSTS --bind-to none -x PATH -x LD_LIBRARY_PATH \
      -x NCCL_NET_PLUGIN="$PLUGIN" /opt/nccl-tests/build/$TEST -b 16M -e 4G -f 2 -g 1
  done
done
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Passo 14: preserve a ordem dentro do lançador

A lista ordenada só vale se o lançador respeitar a sequência. No torchrun, fique com o rendezvous estático padrão e passe o rank de nó com --node-rank; na versão e no backend relatados pelo ensaio, o backend dinâmico c10d ordena os nós pelo nome do host e descarta esse rank, não é regra de todo torchrun.

No Slurm, a distribuição arbitrária usa a ordem do arquivo de hosts, enquanto a opção de lista ordena os nomes por conta própria. O sample oficial de Slurm roda em modo AMI e em modo contêiner, cada um com seu script de submissão: use o caminho compatível com o seu cluster, não uma receita universal.

Trocar de escalonador sem rever isso é um jeito barato de perder o agrupamento montado no passo anterior. No EKS, o operador de MPI escreve o arquivo de hosts na ordem dos workers, de modo que o anel do NCCL segue para onde os pods caírem, mais um motivo para tratar a colocação como parte do mesmo assunto.

- Ação: No torchrun, conferir se o lançador usa o rendezvous estático com o rank de nó informado. Resultado esperado: a ordem do seu arquivo se mantém.
- Ação: No Slurm, passar a lista ordenada e usar a distribuição arbitrária. Resultado esperado: os nós sobem na ordem do arquivo, sem reordenação por nome.

```
--distribution=arbitrary
```

Fonte: <https://github.com/aws-samples/awsome-distributed-training/tree/main/micro-benchmarks/nccl-tests/slurm/topology-aware-nccl-tests>

## Passo 15: peça nós próximos ao escalonador

Quanta colocação ainda dá para escolher depende de como você-obteve a capacidade: grupo de instâncias de um cluster HyperPod, plano de treinamento flexível do HyperPod ou Capacity Block, cujos nós são posicionados próximos automaticamente. Capacity Blocks não suportam grupos de colocação, e a topologia não serve para subir um nó perto de um já existente. O que sobra é escolher em quais dos nós que você tem o job roda, e a ordem dos ranks.

No EKS com o agendamento consciente de topologia do Kueue, os níveis recebem os rótulos de rede e uma anotação no grupo de pods, como kueue.x-k8s.io/podset-required-topology: topology.k8s.aws/network-node-layer-3. Definir essa topologia exige direito de administrador do cluster; sem ele, o rótulo da camada inferior vai no seletor dos workers, com um valor que bastantes nós compartilhem. Use network-node-layer-3 em p5.48xlarge, p5e.48xlarge e p5en.48xlarge, e network-node-layer-4 em p6-b200.48xlarge e p6-b300.48xlarge.

No Slurm com topologia em árvore, o pedido fixa switches folha e o tempo de espera: um switch e até 10 minutos. Vencido o prazo, o escalonador pode aceitar mais switches, e a espera pode aumentar o tempo até o job começar. No HyperPod a topologia já vem configurada e o arquivo pode ser refeito quando os nós trocam; no ParallelCluster o arquivo fica com você.

- Ação: Colocar o rótulo da camada inferior no seletor dos workers, com valor lido do seu kubectl do passo 4. Resultado esperado: os workers sobem sob a mesma camada de rede.
- Ação: No Slurm, pedir um switch folha com tempo de espera. Resultado esperado: o job espera o switch pedido e, vencido o prazo, pode começar com mais switches.
- Ação: Conferir no painel onde os pods caíram depois de subir. Resultado esperado: você sabe se o pedido de proximidade foi atendido de fato.

```
nodeSelector:
  node.kubernetes.io/instance-type: p5en.48xlarge
  topology.k8s.aws/network-node-layer-3: nn-4444444444example
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Exemplo completo: a queda de 47%, lida passo a passo

![Vazão nos três cortes em dois nós p5en.48xlarge: 74.659, 72.204 e 39.820 tokens/s.](figuras/25-exemplo-completo-a-queda-de-47-lida-pass.png)

_Vazão nos três cortes em dois nós p5en.48xlarge: 74.659, 72.204 e 39.820 tokens/s._

Junte as peças como o ensaio faz. Em dois p5en.48xlarge, com o GPT de cinco bilhões e sequência de 4.096, o tensor paralelo 8 dentro de cada nó e o data paralelo 2 cruzando deu 74.659 tokens por segundo: só o gradiente atravessou a rede. Trocar o data paralelo 2 por pipeline 2 deu 72.204, cerca de 3% menos: o tempo ocioso das pontas do passo pesa mais que o all-reduce.

Esticar o tensor para 16 pelos dois nós deu 39.820 tokens por segundo, cerca de 47% a menos. O raciocínio que separa as causas: o controle de um nó só, com o trabalho por GPU igual ao do tensor 16 e um modelo mais estreito, marcou 40.204, quase o mesmo número. Se rodar tudo num nó só com a mesma fatia por GPU custa praticamente o mesmo, o gargalo está no fatiamento mais fino, com 1.568 coletivos por passo e custo fixo em cada um, dentro do próprio NVLink, e a travessia entre nós pesa pouco.

Mudar o comprimento muda esse balanço: Com mensagens de 64 MiB e 128 MiB, a rede passa a ter participação crescente no custo, e no relatório do ensaio responde por cerca de 30% do tempo extra do tensor 16 nos dois comprimentos maiores. Por isso a decisão de corte se toma comparando frequência, bytes, sobreposição da comunicação e memória, e não repetindo um layout de exemplo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Teste de pronto: reproduza o fallback do transporte

Este teste isola a queda de transporte, num ensaio sintético de coletivo, e não é medição de produtividade nem promessa para outro cluster. Rode-o no lançador do MPIJob do nccl-tests, com 16 GPUs em dois nós: a primeira rodada nomeia o plugin pelo caminho absoluto, a segunda nomeia um que não resolve e conclui em sockets, sem erro.

O bloco abaixo faz as duas rodadas e filtra do log justamente as duas linhas que importam: qual rede foi usada e a largura de barramento média do coletivo.

- [ ] Primeira rodada: A saída registra "Using network Libfabric" e uma largura de barramento média perto de 392 GB/s.
- [ ] Segunda rodada: A saída registra "Using network Socket" e cerca de 4,4 GB/s.
- [ ] Se as duas rodadas reportarem Libfabric, o nome que você colocou na segunda rodada está resolvendo para uma biblioteca de plugin, confira qual arquivo foi carregado antes de tratar o teste como válido.
- [ ] Repita o teste na sua máquina antes de tratar 392 ou 4,4 GB/s como um número seu: são largura de barramento desse coletivo, não capacidade física.

```
PLUGIN=$(find /opt/amazon -name libnccl-net-ofi.so | head -1)
for NET in "$PLUGIN" no-such-plugin; do mpirun --allow-run-as-root -np 16 -N 8 --bind-to none -x PATH -x LD_LIBRARY_PATH \
  -x NCCL_NET_PLUGIN="$NET" -x NCCL_DEBUG=INFO \
  /opt/nccl-tests/build/all_reduce_perf -b 256M -e 256M -g 1 | grep -E "Using network|Avg bus bandwidth" done
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Erros comuns e cuidados

As armadilhas deste fluxo são quase todas silenciosas: nada na saída avisa que o transporte mudou ou que a ordem dos nós foi perdida. Por isso cada checagem abaixo existe como portão, e não como dica.

- Nome curto no plugin: Um nome que não resolve faz o NCCL procurar libnccl-net-<sufixo>.so e, sem plugin, usar a implementação interna. Fixar o provedor do libfabric não evita a queda, porque o libfabric não inicia sem o plugin.
- Contar linhas de log: Contagem de hosts distintos não prova nada. Compare processos identificados com os ranks esperados, exige zero registro em Socket e leia o histórico de falhas.
- Contador parado: É indício, não prova sozinho. Um job multi-nó com bytes RDMA parados aponta tráfego fora do EFA, mas cruze janela, dispositivo, log e carga de um job vizinho antes de reler a série.
- Camada que o tipo não reporta: Pedir network-node-layer-4 num tipo que reporta três devolve coluna vazia. Confira antes de usar a camada como chave de agendamento.
- Comprimentos desalinhados: Mudar só --seq-length, sem a tabela de posições, desalinha a comparação. Os dois parâmetros mudam juntos.
- Número de outro cluster: A latência medida pela sonda vem de uma zona, um tipo de nó e uma hora. As perdas vêm de várias alocações. Compare a diferença entre os dois cortes, não o valor de cada rodada.
- Algoritmo do NCCL: Restringir algoritmo é configuração de disponibilidade, não garantia de desempenho, e vale para todos os all-reduces. Teste na sua faixa de mensagem.
- Lançador que reordena: Na versão e no backend relatados pelo ensaio, o rendezvous dinâmico ordena por nome de host e ignora o rank de nó, e a opção de lista do Slurm ordena os nomes. Confirme a ordem depois de subir o job.
- Permissões: Definir a topologia do Kueue exige direito de administrador do cluster; sem ele, use o rótulo no seletor dos workers. A consulta de topologia só precisa de ec2:DescribeInstances e ec2:DescribeInstanceTopology.
- Afinidade obrigatória: Quando os workers sobem juntos, eles podem cair primeiro num nó sem vizinho disponível e deixar o resto pendente; a afinação por rótulo funciona melhor com um pod já posicionado.
- HyperPod e arquivo de topologia: O HyperPod reescreve o arquivo quando troca nós, e edições feitas à mão no controlador podem ser sobrescritas. Gere o arquivo por automação sempre que os nós mudarem.
- Grandezas diferentes: 392, 4,4 e 19 GB/s são largura de barramento de um coletivo; 27.795, 77.635 e 74.659 são vazão de treino em tokens por segundo. Não misture as duas medidas numa conclusão.
- Chamar variação de ruído: Uma diferença pequena de vazão só vira ruído com incerteza medida no seu cluster; sem isso, trate como diferença não explicada.
- Limpeza: Encerre os jobs e libere só os recursos exclusivos do teste cuja remoção foi autorizada. Datasets e checkpoints compartilhados ficam preservados, e não se destrói armazenamento compartilhado para fechar um ensaio.

Fonte: <https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>

## Glossário

- EFA (Elastic Fabric Adapter): Interface de rede de alta performance da AWS que leva o tráfego entre nós de GPU; seu tráfego não atravessa zonas de disponibilidade.
- NCCL: Biblioteca de comunicação da NVIDIA que executa as operações coletivas entre GPUs.
- Aws-ofi-nccl: plugin que leva o tráfego do NCCL entre nós pelo EFA.
- Libfabric: camada de abstração de rede usada pelo EFA, com provedores escolhíveis por variável de ambiente.
- Coletivo: Operação em que um grupo de GPUs soma ou troca dados; all-reduce soma resultados parciais, all-gather junta pedaços e all-to-all roteia dados entre todos.
- Paralelismo de tensor (TP): Divide as matrizes de peso de cada camada entre as GPUs; comunica a cada camada.
- Paralelismo de dados (DP): Dá dados diferentes a cada grupo de GPUs e combina gradientes uma vez por passo.
- FSDP: Forma de paralelismo de dados que fragmenta também os estados do modelo.
- Paralelismo de pipeline (PP): Põe camadas diferentes em GPUs diferentes e passa ativações entre estágios vizinhos.
- Paralelismo de especialistas (EP): Espalha os especialistas de um modelo mixture-of-experts e roteia tokens com all-to-all.
- NVLink e NVSwitch: Interconexão dentro do nó, que conecta cada GPU a todas as outras a 900 GB/s por GPU no p5en.48xlarge.
- Nó de rede (network node): Elemento das camadas de rede sob as instâncias; mesmo nó na camada mais baixa, par mais próximo.
- Latência de ida: Tempo para uma mensagem chegar de um nó ao outro, medida aqui em microssegundos para uma mensagem de 8 bytes.
- Largura de barramento: Vazão efetiva atingida por um coletivo, em GB/s; não é a capacidade física do link.
- Vazão de treino: Tokens processados por segundo; medida de produtividade, não de rede.
- DaemonSet: Objeto do Kubernetes que mantém um pod em cada nó do cluster.
- Rendezvous: Fase em que os processos do treino se encontram para formar o grupo; o backend escolhido pode reordenar os nós.
- Ranks: Processos participantes do treino; em dois nós com oito GPUs cada, o mundo tem dezesseis ranks.
- Kueue: Sistema de filas do Kubernetes, usado no EKS, ciente da topologia de rede.
- Topology/flat e topology/tree: Plugins do Slurm; o flat vê todos os nós como igualmente próximos; o tree sem arquivo pode não deixar o slurmctld iniciar.
- Usec/xfer: coluna da saída do fi_pingpong com o tempo por transferência, em microssegundos.

## Além do vídeo

- O passo 1 e o passo 2 da limpeza: Encerrar os jobs do teste e liberar os recursos exclusivos, com os comandos de exclusão do cluster no HyperPod e no ParallelCluster, e a conferência item por item de capacidade reservada, armazenamento e backups.
- Os samples gpu-efa-test, que confirma que o tráfego entre pods de dois nós passa pelo provedor EFA e não por TCP, e gpu-cluster-healthcheck, que roda teste de loopback por dispositivo EFA agendado.
- O sample efa-latency, que roda a sonda de latência para todos os pares de nós no EKS como job do Kubeflow MPI Operator e agrupa os pares pelas camadas compartilhadas.
- O sample cluster-topology, que desenha as camadas de um cluster HyperPod como diagrama.
- O sample ec2-topology-aware-for-slurm, que gera o topology.conf a partir da DescribeInstanceTopology; no ParallelCluster a partir da 3.14, o update-cluster apaga um topology.conf colocado à mão e um topology/tree sem arquivo pode impedir o slurmctld de iniciar.
- O YAML de podAntiAffinity para manter dois workers sob nós de rede de camada 3 diferentes, usado quando o objetivo é um par distante.
- A observação de que a afinidade de pod obrigatória por rótulo funciona quando um pod já está posicionado, e workers que sobem juntos podem cair primeiro num nó sem vizinho e deixar o resto pendente.
- Os números do cluster EKS do ensaio: 47% de A para B, 25% para o grupo de tensor 8 dividido na sequência 8.192, nada mensurável em 4.096 e 2,4% para pipeline, com a rede respondendo por cerca de 10% do custo do tensor 16 em 4.096.
- A experiência com a latência reportada pelo plugin: baixar OFI_NCCL_NET_LATENCY para 10 µs em dois nós fez o NCCL escolher NVLS tree para all-reduces de 8 MiB, 18% mais lento que tree, e 8% mais rápido em 16 MiB; nenhum valor foi melhor em todo lugar, então o padrão fica.
- A regra de mapear as dimensões de paralelismo que mais sofrem com a distância nos links mais curtos: tensor dentro do nó, especialista e contexto no grupo de nós mais fechado, pipeline e dados nos mais distantes.
- Os detalhes das execuções de referência: B' com metade das cabeças de atenção, largura feed-forward e vocabulário reduzidos, e o grupo 4+4 precisando das quatro primeiras GPUs visíveis em cada nó.
- O aviso de que a primeira mensagem de cada rodada pode carregar configuração de primeira vez, chegando a ser até 2,3 vezes mais lenta em qualquer ordem de hosts.
