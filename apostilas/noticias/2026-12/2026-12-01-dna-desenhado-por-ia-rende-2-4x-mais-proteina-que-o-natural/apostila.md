# DNA desenhado por IA rende 2-4x mais proteína que o natural

_2026-12-01 · noticia_

CodonFM é um modelo aberto da NVIDIA, disponível pelo BioNeMo, que redesenha instruções de DNA para que células produzam mais da proteína de mira. Em validação feita pela Ansa Biotechnologies, sequências desenhadas pelo modelo renderam de 2 a 4 vezes mais proteína que as versões naturais. A Therna Biosciences já usa o modelo com a família Nemotron para buscar medicamentos de RNA individualizados. Esta apostila explica o que é o CodonFM, como funciona, o que a validação mostrou e como começar a usá-lo.

## O fato

A NVIDIA anunciou o CodonFM durante o GTC Washington, D.C. É um modelo aberto, disponível pelo NVIDIA BioNeMo, que melhora as instruções genéticas que dizem às células produzir a proteína que lhes dá capacidade de mira.

Em colaboração com a NVIDIA, a Ansa Biotechnologies sintetizou sequências desafiadoras desenhadas pelo CodonFM e validou que os designs liderados por IA produzem de 2 a 4 vezes mais proteína que as contrapartes naturais.

A Therna Biosciences usa o CodonFM junto com a família Nemotron para desenhar medicamentos de RNA individualizados para pacientes sem opções de tratamento. Sua plataforma de agentes já identificou candidatos promissores para uma doença neurológica rara e uma condição pulmonar rara.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## Por que isso importa

Projetar terapia esbarra num limite prático: a sequência natural nem sempre entrega a proteína na quantidade que o projeto pede. O DNA herdado impõe um teto que encarece a tentativa seguinte.

O CodonFM ataca esse teto reescrevendo as instruções da célula. O ajuste é fino, feito sobre a sequência existente, sem criar proteína nova do zero. O resultado aparece na célula, não só na simulação.

Como o modelo é aberto, quem projeta terapia começa de um DNA desenhado sob medida, em vez da sequência que a natureza deixou.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## O que é o CodonFM

CodonFM é uma família de modelos de fundação treinados diretamente em sequências de códons. A família principal, chamada Encodon, usa masked language modeling sobre códons, com arquiteturas escaláveis de 80 milhões a 1 bilhão de parâmetros.

O modelo foi treinado em 130 milhões de sequências codificadoras de proteína provenientes de mais de 20.000 espécies.

O repositório é totalmente de código aberto e inclui código, scripts de treinamento, ajuste fino e avaliação, ambientes em Docker, modelos de experimento e pesos pré-treinados sob licença aberta.

Fonte: <https://github.com/NVIDIA-BioNeMo/CodonFM>

## Como funciona: códons e masked language modeling

![Códons são escondidos da sequência e o modelo prevê cada um pelo contexto vizinho.](figuras/04-como-funciona-codons-e-masked-language-m.png)

_Códons são escondidos da sequência e o modelo prevê cada um pelo contexto vizinho._

Um códon é uma unidade de três nucleotídeos do DNA ou RNA que corresponde a um aminoácido na proteína. O modelo aprende representações contextuais dos códons, ou seja, como cada códon se relaciona com os vizinhos na sequência.

O treinamento por masked language modeling esconde códons da sequência e pede ao modelo que os preveja a partir do contexto. Assim o modelo aprende a gramática da tradução de códons.

A família Encodon tem quatro variantes pré-treinadas: 80M, 600M, 1B e 1B-Cdwt. A variante 1B-Cdwt usa masked language modeling com frequência de códons ponderada.

Uma versão acelerada do código está disponível no BioNeMo Framework Recipes, usando TransformerEngine para acelerar treinamento e inferência, com checkpoints acelerados para todas as variantes.

Fonte: <https://github.com/NVIDIA-BioNeMo/CodonFM>

## A validação em laboratório: 2 a 4 vezes mais proteína

A Ansa Biotechnologies fornece tecnologias avançadas para síntese de DNA para design terapêutico, agricultura e vacinas.

Por meio da colaboração com a NVIDIA, a Ansa sintetizou sequências desafiadoras desenhadas pelo CodonFM. Isso permitiu validar que designs liderados por IA produzem de 2 a 4 vezes mais proteína que as contrapartes naturais.

O dado é de teste inicial, em escala de bancada. Não é produto pronto, e o caminho até terapia é longo.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## Células imunes modificadas atacam melhor o alvo

Nos primeiros testes usando CodonFM, células imunes modificadas produziram mais da proteína de mira.

Elas também mataram as células que deviam atacar. Mais proteína de mira significa ataque mais confiável: o desenho do DNA virou alavanca de eficácia.

O teste mostrou o mecanismo funcionando, não o produto final.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## Therna Biosciences e medicamentos de RNA individualizados

A Therna Biosciences usa o CodonFM junto com a família Nemotron, modelos abertos de IA da NVIDIA, para desenhar medicamentos de RNA individualizados.

O alvo são pacientes sem opções de tratamento. A plataforma de agentes da empresa já identificou candidatos promissores para uma doença neurológica rara e uma condição pulmonar rara.

O contraste pesa: são casos em que não havia rota terapêutica disponível.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## Os números

![Taxa de sucesso da PCR da Medra sobe de 34% para 78% após o ajuste de condições.](figuras/08-os-numeros.png)

_Taxa de sucesso da PCR da Medra sobe de 34% para 78% após o ajuste de condições._

Cada número abaixo vem com o contexto em que foi medido.

- De 2 a 4 vezes mais proteína: ganho medido nas sequências desenhadas pelo CodonFM e validadas pela Ansa, comparado às contrapartes naturais, em teste inicial.
- 130 milhões de sequências codificadoras de proteína: volume do conjunto de treinamento do CodonFM, proveniente de mais de 20.000 espécies.
- 80 milhões, 600 milhões, 1 bilhão e 1 bilhão com CDSWT: tamanhos das variantes Encodon pré-treinadas.
- 34% para 78%: taxa de sucesso de uma reação de PCR em um experimento da Medra após o agente ajustar condições, em uma iteração. Dado de outro projeto citado no mesmo anúncio, não do CodonFM.
- $10.000 por 10 minutos de atraso: custo adicional no atendimento de AVC, ilustrando a urgência de levar cuidado especializado ao paciente. Dado do mesmo anúncio, não do CodonFM.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## O que muda para quem projeta terapia

Quem projeta terapia começa de um DNA desenhado sob medida, não da sequência que veio pronta. O ganho de proteína vira margem no projeto.

Exemplo: em vez de aceitar o teto de proteína imposto pela sequência natural e gastar ciclos de tentativa e erro, o pesquisador parte de uma sequência otimizada e valida em bancada.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## Modelos pré-treinados disponíveis

O repositório lista quatro variantes pré-treinadas da família Encodon, com tamanhos e configurações abaixo. Os checkpoints estão no Hugging Face.

- Encodon 80M: masked language modeling aleatório com p=0,15; hidden size 1024; 6 camadas; 8 cabeças; intermediário 4096. Checkpoint: huggingface.co/nvidia/NV-CodonFM-Encodon-80M-v1
- Encodon 600M: mesmo esquema; hidden size 2048; 12 camadas; 16 cabeças; intermediário 8192. Checkpoint: huggingface.co/nvidia/NV-CodonFM-Encodon-600M-v1
- Encodon 1B: hidden size 2048; 18 camadas; 16 cabeças; intermediário 8192. Checkpoint: huggingface.co/nvidia/NV-CodonFM-Encodon-1B-v1
- Encodon 1B (CDSWT): masked language modeling ponderado por frequência de códons; hidden size 2048; 18 camadas; 16 cabeças; intermediário 8192. Checkpoint: huggingface.co/nvidia/NV-CodonFM-Encodon-Cdwt-1B-v1

Fonte: <https://github.com/NVIDIA-BioNeMo/CodonFM>

## Como começar a usar o CodonFM

![Três passos: clonar o repositório, rodar run_dev.sh e, se quiser, ajustar diretórios.](figuras/11-como-comecar-a-usar-o-codonfm.png)

_Três passos: clonar o repositório, rodar run_dev.sh e, se quiser, ajustar diretórios._

O repositório recomenda usar o contêiner Docker fornecido para rodar os scripts.

1. 1. Clone o repositório: git clone https://github.com/NVIDIA-BioNeMo/CodonFM e entre na pasta com cd CodonFM.
2. 2. Rode o script de desenvolvimento: bash run_dev.sh. Ele constrói a imagem Docker, passa seus IDs de usuário e grupo e lança um contêiner com o código montado em /workspace, acesso à GPU e portas do Jupyter.
3. 3. Personalize diretórios de dados e checkpoints se quiser: bash run_dev.sh --data-dir /caminho/dos/dados --checkpoints-dir /caminho/dos/checkpoints.
4. 4. Dentro do contêiner, você terá um shell bash como usuário não-root, com o código disponível em /workspace.

```
git clone https://github.com/NVIDIA-BioNeMo/CodonFM
cd CodonFM
bash run_dev.sh
```

Fonte: <https://github.com/NVIDIA-BioNeMo/CodonFM>

## Treinamento, ajuste fino e avaliação

O ponto de entrada principal é python -m src.runner, também disponível como comando codon-fm. Suporta três modos: pretrain, finetune e eval.

- Pré-treinamento: use python -m src.runner pretrain com as flags --out_dir, --exp_name, --model_name, --data_path, --process_item mlm_memmap, --dataset_name CodonMemmapDataset, --lr, --num_gpus e --num_nodes.
- Opções de --process_item: mlm_memmap, mutation_pred_mlm, mutation_pred_likelihood, codon_sequence.
- --dataset_name disponível: CodonMemmapDataset.
- Opcional: --out_dir, --checkpoints_dir, --pretrained_ckpt_path.

```
python -m src.runner pretrain \
    --out_dir <output_dir> \
    --exp_name <experiment_name> \
    --model_name <model_size> \
    --data_path <path_to_data> \
    --process_item mlm_memmap \
    --dataset_name CodonMemmapDataset \
    --lr <learning_rate> \
    --num_gpus <num_gpus> \
    --num_nodes <num_nodes>
```

Fonte: <https://github.com/NVIDIA-BioNeMo/CodonFM>

## Aceleração com TransformerEngine

Uma versão acelerada do código está no BioNeMo Framework Recipes, que usa TransformerEngine para acelerar treinamento e inferência.

Checkpoints acelerados estão disponíveis para todas as variantes Encodon: 80M, 600M, 1B e 1B-Cdwt, com sufixo TE.

Documentação: docs.nvidia.com/bionemo-recipes/3.0.0/main/recipes/recipes/codonfm_ptl_te/

Fonte: <https://docs.nvidia.com/bionemo-recipes/3.0.0/main/recipes/recipes/codonfm_ptl_te/>

## O que conferir

Pontos a verificar antes de confiar nos resultados ou de usar o modelo em projeto.

- O ganho de 2 a 4 vezes mais proteína vem de teste inicial, em escala de bancada. Não é produto pronto e o caminho até terapia é longo.
- A validação foi feita pela Ansa Biotechnologies em sequências desenhadas pelo CodonFM; o dado é específico desse teste e não generaliza automaticamente para outros alvos ou condições.
- O modelo é aberto e os pesos estão disponíveis, mas treinar ou ajustar fino exige infraestrutura de GPU e preparação de dados conforme a documentação.
- Os notebooks de avaliação cobrem tarefas como previsão de expressão de proteína fluorescente, estabilidade de mRNA e eficiência de tradução. Use-os para validar o modelo no seu caso antes de tomar decisão.
- Revisão humana é necessária: o modelo sugere sequências; a validação experimental continua sendo responsabilidade do pesquisador.

Fonte: <https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>

## Glossário

- Códon: unidade de três nucleotídeos do DNA ou RNA que corresponde a um aminoácido na proteína.
- Proteína-alvo: proteína que o projeto quer que a célula produza em maior quantidade.
- Proteína de mira: proteína que dá à célula capacidade de reconhecer e atacar o alvo.
- Masked language modeling: técnica de treinamento que esconde partes da sequência e pede ao modelo que as preveja pelo contexto.
- Foundation model: modelo de base treinado em grande volume de dados, reaproveitável em várias tarefas.
- BioNeMo: plataforma da NVIDIA para modelos de IA em biologia.
- Nemotron: família de modelos abertos de IA da NVIDIA.
- TransformerEngine: biblioteca que acelera treinamento e inferência de modelos baseados em Transformer.
- CDSWT: variante que usa masked language modeling ponderado pela frequência de códons.
- mRNA: ácido ribonucleico mensageiro, molécula que carrega a instrução para fabricar proteína.

## Para onde ir depois

- Repositório oficial: github.com/NVIDIA-BioNeMo/CodonFM
- Documentação no BioNeMo Recipes: docs.nvidia.com/bionemo-recipes/3.0.0/main/recipes/recipes/codonfm_ptl_te/
- Coleção de modelos no Hugging Face: huggingface.co/collections/nvidia/codonfm
- Anúncio oficial: blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/
- Pre-print com metodologia e resultados: research.nvidia.com/labs/dbr/assets/data/manuscripts/nv-codonfm-preprint.pdf
- Notebooks de avaliação no diretório notebooks/ do repositório, incluindo zero-shot de variantes e tarefas de expressão.

## Além do vídeo

- Stroke care e ARPA-H: robótica para levar cuidado especializado ao paciente, com NVIDIA Isaac for Healthcare.
- Verily Health e o AI Research Assistant para investigar causas de doença.
- Danaher, Medra e Tecan usando Nemotron e OpenShell para controlar instrumentos de laboratório.
- Medra: agente ajustou condições após PCR falho e elevou sucesso de 34% para 78% em uma iteração; três runs de CRISPR.
- Xaira: robôs que movem amostras entre instrumentos, com checagem por modelo Cosmos.
- Lila Sciences: agente científico Iris conectando planejamento experimental a equipamentos automatizados.
- Custo de AVC: cerca de $10.000 por 10 minutos de atraso no tratamento.
- Notícias recentes citadas no anúncio: redes sem fio, GeoNeMo e robótica industrial.
- Scripts de curadoria de dados e geração de splits em data_scripts/.
- Notebooks de avaliação detalhados, incluindo variantes ClinVar e Cancer Hotspots.
- Citação acadêmica e autores do pre-print do CodonFM.
- Coleção de modelos no Hugging Face com mais de 30 coleções relacionadas à NVIDIA.
