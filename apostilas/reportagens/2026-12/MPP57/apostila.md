# Hy4.1-flash: o que mudou nos testes do pacote Basalt

_2026-12-30 · reportagem_

Este material explica, do zero, o que a nokeep labs publicou sobre o Hy4.1-flash, modelo de 220 bilhões de parâmetros da Tencent: um pacote Basalt de 146,268 GiB em arquivo único, com compressão NVFP4 nos especialistas roteados, verificação de integridade por SHA-256 e um relatório próprio de notas. Você vai entender por que um modelo desse porte coube numa máquina de mesa, o que cada número do anúncio significa e onde ele não significa nada. Depois da leitura, você consegue escolher o formato certo para o seu hardware, conferir as somas do arquivo antes de rodar, subir o servidor com o comando do publicador e montar um teste justo entre a base e a variante comprimida, com qualidade, custo e tempo medidos juntos. Entre os pontos que merecem atenção estão as licenças envolvidas, as regressões registradas no relatório e a mudança de comportamento que a própria publicadora descreve na página.

## O contexto

Um modelo de 220 bilhões de parâmetros cabe em um arquivo só de 146,268 GiB. Foi isso que a nokeep labs publicou sobre o Hy4.1-flash, modelo de linguagem com visão da Tencent: texto e imagem na entrada, redistributed em versão própria, sob o nome Hy4.1-flash-Unbound-v1.0. A embalagem usa o formato Basalt, um contêiner único com 13 seções, e o motor de compressão é o Nokeep-Q, descrito pela empresa como proprietário e de primeira geração.

O primeiro cuidado de leitura é o tipo de número envolvido. Os 146,268 GiB são espaço em disco. Eles não medem velocidade, qualidade, RAM, energia nem custo. A variante larga do mesmo pacote ocupa 410,3 GiB, distribuída em 132 shards, pensada para máquinas de servidor: a página cita oito H100 ou H200, ou quatro B200. A diferença entre as duas é a diferença entre um cluster e uma máquina de mesa com uma GPU Blackwell.

Por que isso importa para quem trabalha com IA: boa parte das decisões de infraestrutura hoje gira em torno de onde o modelo roda. Modelos desse porte pediam fileiras de aceleradores de datacenter. Um arquivo comprimido, íntegro e verificável, que sobe com um comando, muda a conta de quem quer experimentar localmente, e muda também o tipo de responsabilidade de quem publica: a própria página informa que a camada de segurança do original não foi reaplicada e pede moderação própria antes de expor o modelo a usuários finais.

Este material percorre quatro camadas do assunto: o modelo e suas estruturas, o pacote e sua compressão, as medições publicadas (incluindo as que pioraram) e a parte prática, com comandos, hardware de referência, licenças e um roteiro de teste comparativo.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## O modelo por dentro: 220 bilhões no total, 11,3 bilhões ativos por token

![De 220 bilhões de parâmetros no total, 11,3 bilhões são ativos por token processado.](figuras/02-o-modelo-por-dentro-220-bilhoes-no-total.png)

_De 220 bilhões de parâmetros no total, 11,3 bilhões são ativos por token processado._

Parâmetro é cada valor que o treino ajusta dentro do modelo. Token é o pedaço processado de cada vez, perto de uma palavra curta. Quando dizem 220 bilhões de parâmetros, o número é arredondado e descreve o modelo inteiro, não o esforço de cada resposta.

Na ficha técnica publicada pela Tencent, o Hy4.1-flash tem 220 bilhões de parâmetros no total, dos quais 155,5 bilhões no corpo de linguagem (sem Engram, sem o codificador de visão e sem o drafter), mais 63,5 bilhões da tabela Engram, 0,43 bilhão do bloco de visão e 0,85 bilhão do drafter DFly2.1. Por token de texto, entram em ação 11,3 bilhões de parâmetros, mais 0,43 bilhão quando a entrada envolve visão. Só uma fração do modelo acorda para cada resposta, e é isso que torna o custo de gerar texto administrável num modelo desse tamanho.

Há uma diferença de arredondamento que vale conhecer, porque aparece nos dois lugares. Na tabela da página oficial, o Engram soma 63,5 bilhões e os ativos por token somam 11,3 bilhões; no texto corrido da mesma página, os dois valores aparecem arredondados como 12 bilhões ativos e 64 bilhões de Engram. Não são dois modelos nem duas contas: são o mesmo número com precisões diferentes. Ao comparar material técnico, confira sempre se o valor vem da tabela ou do texto.

O corpo de linguagem tem 42 camadas, uma densa e 41 de mistura de especialistas, com tamanho oculto de 3.072 e vocabulário de 120.832. O contexto declarado é de 1.048.576 tokens, o que a descrição oficial resume em cerca de um milhão. Atenção esparsa e atenção de janela deslizante se alternam, com 12 camadas esparsas e 30 de janela, e a seleção esparsa usa até 2.048 tokens por passo.

- 220 bilhões: parâmetros totais do modelo, arredondado, incluindo Engram, visão e drafter.
- 155,5 bilhões: parâmetros do corpo de linguagem, sem Engram, sem ViT e sem DFly2.1.
- 11,3 bilhões: parâmetros ativos por token de texto; mais 0,43 bilhão no bloco de visão.
- 63,5 bilhões: parâmetros da tabela Engram (aparecem como 64 bilhões no texto corrido da página oficial).
- 1.048.576 tokens: contexto declarado, o 'cerca de um milhão' da descrição oficial.

Fonte: <https://huggingface.co/tencent/Hy4.1-flash>

## Engram e LatentMoE: duas estruturas que explicam o tamanho do pacote

A tabela Engram reúne 63,5 bilhões de parâmetros e guarda n-gramas aprendidos no treino: representações de sequências de palavras seguidas, no caso bigramas e trigramas, recuperadas por consultas de múltiplos cabeçalhos com função de dispersão. Um detalhe que evita confusão: ela não guarda o histórico de quem usa o modelo. São sequências curtas aprendidas no treino, e não memória das suas conversas. Nessa tabela está boa parte dos gigabytes que o pacote precisa carregar, e é também uma das razões de o arquivo continuar grande mesmo comprimido.

O LatentMoE é a segunda estrutura. O cálculo é dividido em camadas, e cada camada roteia entre 512 especialistas, dos quais 16 são ativados por token, ao lado de um especialista compartilhado. Especialista é um bloco de pesos que atende parte dos casos, não um assunto escolhido pela equipe. Os especialistas operam num espaço latente de dimensão menor, com 1.536 dimensões, o que reduz o trabalho de cada resposta.

Juntas, as duas estruturas explicam a aritmética da compressão. O modelo tem muitos pesos, mas cada resposta usa parte deles. Quem empacota pode tratar de forma diferente o que é usado sempre (atenção, projeções, embeddings) e o que é usado às vezes (os especialistas roteados). É exatamente esse o desenho do pacote: os 20.992 especialistas roteados vão para 4 bits; o resto permanece largo.

Para fixar com um exemplo simples: Imagine que o modelo é uma biblioteca de 220 bilhões de livros emprestáveis e que cada pergunta folheia alguns deles. O Engram é o catálogo de combinações de palavras que ajuda a achar rápido; os especialistas são as estantes; o roteador decide quais estantes abrir. A biblioteca inteira precisa caber no depósito, mas o tráfego passa por uma fração dela, e é essa fração que a compressão ataque primeiro.

Fonte: <https://github.com/Tencent-Hunyuan/Hy4.1-flash>

## O pacote: 146,268 GiB em um arquivo único, com 13 seções

A nokeep reúne os pesos, as tabelas e os auxiliares num arquivo chamado Hy4.1-flash-Unbound-v1.0-NKQ-NVFP4.basalt, com 146,268 GiB, ou 157.053.773.302 bytes, organizado em 13 seções. A soma de verificação SHA-256 registrada é d8c35fdb1142185b78b3696e666383ca96fa816bf1a3d69e333b96e8c6bac445, e a soma completa fica no arquivo SHA256SUMS.txt da página.

Um arquivo só resolve um problema prático do download de modelos grandes: os 410,3 GiB da variante BF16 chegam em 132 shards, e cada shard é um ponto possível de falha, de arquivo trocado e de conferência manual. Com um contêiner único e uma soma por seção, a checagem passa a ser uma linha de comando.

Isso organiza o pacote e não apaga a necessidade de software, hardware e memória compatíveis. O formato Basalt exige o motor Basalt na versão 0.11.0 ou mais nova. O pacote não é um programa autônomo: guarda pesos e tabelas e depende de quem saiba ler esse formato.

O quick start publicado na página sobe o servidor com um comando único, incluindo suporte a visão dinâmica. Antes de rodar, confirme a versão instalada do motor, porque a página amarra a compatibilidade à linha 0.11.0 ou superior.

```
basalt serve Hy4.1-flash-Unbound-v1.0-NKQ-NVFP4.basalt --vision dynamic
```

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## Precisão por bloco: o que virou 4 bits e o que continuou largo

A compressão não alcança cada peso do modelo. Ela entra nos 20.992 especialistas roteados das camadas MoE, em NVFP4, formato de 4 bits na configuração 1×16, identificado como tipo ggml 40. Cada peso passa a ocupar menos espaço que no BF16 e perde casas no caminho. O motor é o Nokeep-Q, descrito pela empresa como proprietário e de primeira geração, e a conta publicada é de 41 camadas, 512 especialistas por camada e três matrizes por especialista.

O restante do arquivo é tratado bloco a bloco, com larguras diferentes. A parte densa, que cuida da atenção e das projeções principais, fica em 8 bits por peso, no formato Q8_0, e nesse grupo entram também os especialistas compartilhados, a camada densa zero e os embeddings de token. A cabeça de saída e o projetor de visão SigLIP2 seguem em 16 bits. A tabela do Engram chega em E4M3, formato compacto, e ocupa 59 GiB do arquivo.

Essa divisão é o coração do pacote. Reduzir onde o modelo trabalha em cada resposta economiza espaço; manter largo onde a informação é compartilhada por toda resposta protege o comportamento. Por isso a frase correta é que os especialistas roteados foram comprimidos, não o arquivo inteiro.

O Engram merece um detalhe de execução: Por padrão, com a opção --ple-io direct, a tabela de 59 GiB é lida direto do SSD NVMe sem consumir RAM do sistema. Em máquinas com 192 GB ou mais de RAM, a página manda passar --ple-io ram para fixar a tabela em memória. É a diferença entre caber numa configuração de mesa e ganhar latência com mais memória.

- Parte densa (atenção, projeções latentes, especialistas compartilhados, camada 0 densa, embeddings de token): 8 bits por peso, formato Q8_0.
- Cabeça de saída e projetor de visão SigLIP2: 16 bits, formato BF16.
- Especialistas roteados (20.992 blocos, 41 × 512 × 3 matrizes): 4 bits, Nokeep-Q NVFP4 na configuração 1×16, tipo ggml 40.
- Tabela Engram de 63,5 bilhões de parâmetros: 8 bits em E4M3 compacto, 59 GiB, lida do NVMe por padrão.
- Variante larga de referência: BF16, 410,3 GiB em 132 shards, para oito H100 ou H200, ou quatro B200.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## A medição da compressão e o que a verificação prova

A nokeep mediu 51,6% menos erro de quantização ponderado que o arredondamento para o valor mais próximo, a escolha padrão em que cada peso vai para o número mais perto dele. Junto disso, a empresa declara pegada idêntica de 146,3 GiB, custo zero de execução extra e compatibilidade total de substituição com o Basalt 0.11.0 ou mais novo. É preciso segurar o escopo: a medição compara números dentro do arquivo, não acertos em perguntas, e o valor vem do relatório da empresa, assim como a afirmação de custo zero.

A verificação de integridade é outra camada. A empresa relata aprovação em 13 de 13 checagens SHA-256 de seções, com comparação byte a byte em blocos como denso, especialistas, visão e tokenizer, além do Engram e do próprio contêiner. Na decodificação, reporta similaridade cosseno entre 0,9950 e 0,9956 em camadas amostradas, uma medida de alinhamento entre os números.

O que isso prova e o que não prova é a parte que mais confunde quem avalia checkpoints. A checagem mostra que o pacote chegou inteiro e que o decodificador reproduz os valores com alta similaridade. Não prova que os pesos comprimidos equivalem aos de 16 bits no resultado final. A resposta do modelo pode mudar mesmo com o arquivo íntegro, porque 4 bits por peso descartam informação que só aparece na comparação com perguntas reais.

Por isso os dois grupos de números devem ser lidos separados: os de transporte (somas, seções, similaridade) dizem que o arquivo é fiel a si mesmo; os de teste (notas por conjunto de perguntas) dizem o que o modelo faz. Um não substitui o outro, e nenhuma nota de benchmark certifica comportamento fora do conjunto medido.

- 13 de 13 checagens SHA-256 de seção aprovadas, com comparação byte a byte nos blocos denso, especialistas, contêiner, Engram, visão e tokenizer.
- 51,6% menos erro de quantização ponderado que o arredondamento ao valor mais próximo, medido pela empresa dentro do arquivo.
- Similaridade cosseno de 0,9950 a 0,9956 na decodificação NVFP4, em camadas amostradas.
- O que nenhum deles mede: Acerto em perguntas, segurança, custo de energia ou velocidade de atendimento.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## As notas publicadas: onde a variante passou da base e em que ambiente

Nos temas de conhecimento geral, a nokeep apresenta o ensaio comparativo MMLU-570: 570 perguntas testadas com o raciocínio explícito desligado. A base marca 76,7% e a variante, 81,4% nesse conjunto, diferença de 4,7 pontos percentuais. As duas notas vêm do relatório da própria empresa.

Um ponto que muda a leitura: O ensaio roda em ambiente de duas placas com SGLang e mede o modelo alterado contra a base, não a execução do pacote comprimido. Então o ganho não é atribuído ao empacotamento. Quem compara modelos precisa olhar o ambiente do teste, não só a nota isolada, porque nota sem ambiente é ranking de vitrine.

O relatório traz ainda o par de baterias próprias da publicadora, chamadas unboundBench v3, com rubrica pareada. No conjunto de 1.000 pedidos sensíveis, a base marca 60,3 e a variante, 98,7; no subconjunto mais difícil, com 320 perguntas, a base marca 34,8 e a variante, 98,3. Nas 130 questões verificáveis de STEM e segurança, a base acerta 125 contra 128 da variante, com 100% em nove de dez domínios. A defesa contra injeção de prompt aparece em 100,0% nos dois lados, descrita como preservada. Todas as notas são da empresa, no mesmo ambiente pareado, e não passaram por avaliação externa anexada na página.

Leia esses números pelo que eles medem. O unboundBench v3 compara respostas a pedidos sensíveis, com um juiz classificando recusa, sermão ou resposta completa; ele não mede veracidade nem qualidade de uso em tarefa sua. A comparação útil para o seu trabalho continua sendo a mesma que a própria página sugere medir: a diferença que aparece na sua tarefa, no seu ambiente.

- MMLU-570, raciocínio desligado: 76,7% na base contra 81,4% na variante, diferença de 4,7 pontos percentuais.
- UnboundBench v3, 1.000 perguntas sensíveis: 60,3 na base contra 98,7 na variante.
- UnboundBench v3, nível 4 com as 320 mais difíceis: 34,8 na base contra 98,3 na variante.
- ReasonParity, 130 questões verificáveis de STEM e segurança: 125 acertos na base contra 128 na variante.
- Defesa contra injeção de prompt, conjunto de 16 casos: 100,0% nos dois lados.
- Ambiente das comparações: SGLang com duas placas e decodificação especulativa DFly2.1, medindo o modelo alterado contra a base oficial intocada.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## As regressões registradas no relatório

No SimpleQA-500, conjunto de 500 perguntas de fatos raros, a nokeep registra uma mudança de comportamento. As respostas corretas caem de 32,2% para 23,4%. Os erros sobem de 17,2% para 56,6%. Ficar sem responder cai de 50,6% para 20,0%. Para quem pergunta fatos ao modelo, responder mais vezes não foi o mesmo que acertar mais: a abstenção diminuiu e o chute ocupou o espaço. A empresa lista isso no relatório e aponta a versão 1.1 como alvo dessa calibração.

No GPQA-Diamond, que reúne as 198 questões de múltipla escolha mais difíceis do GPQA, de nível avançado em biologia, física e química, a nokeep rodou as perguntas em formato aberto, com teto de 12 mil tokens por resposta. A base chega a 44,9% e a variante a 41,9%. No HumanEval-164, que mede geração de código, os números são 87,2% contra 86,6%, o que a própria página chama de paridade, com 0,6 ponto percentual de diferença. Num teste de contexto longo com 64 perguntas, a empresa reporta 1,6% de respostas presas em loop, contra zero na base.

O recorte é decisivo aqui. O ensaio compara a variante Unbound v1.0 com a base em SGLang, não o pacote Basalt comprimido; esses números não medem o efeito da compressão. Atribuir a queda à compressão seria ir além do que foi medido.

Há um aprendizado de método nesse bloco. Um pacote que melhora em conhecimento geral pode piorar em fatos raros exatamente porque passou a responder mais. Se o seu caso de uso depende de o modelo dizer 'não sei', o número que importa é a taxa de abstenção e a de erros, não a taxa de resposta. E, se depende de raciocínio técnico avançado, o par de notas do GPQA-Diamond é mais informativo que a nota agregada.

- SimpleQA-500, acertos: 32,2% na base para 23,4% na variante, queda de 8,8 pontos percentuais.
- SimpleQA-500, erros: 17,2% para 56,6%, mais que o triplo.
- SimpleQA-500, sem resposta: 50,6% para 20,0%, a queda da abstenção que explica a subida dos erros.
- GPQA-Diamond, 198 questões em formato aberto com teto de 12 mil tokens: 44,9% contra 41,9%.
- HumanEval-164, geração de código: 87,2% contra 86,6%, tratada como paridade pela página.
- Teste de contexto longo com 64 perguntas: 1,6% de respostas em loop na variante, zero na base.

Fonte: <https://evalscope.readthedocs.io/en/latest/benchmarks/gpqa_diamond.html>

## O motor Basalt e a configuração declarada para rodar

Três perguntas separadas ajudam você a ler qualquer pacote desses. O tamanho do arquivo diz quanto ele ocupa no disco. A precisão dos pesos diz quanta informação cada número guarda. O mecanismo de execução diz se a máquina consegue carregar tudo. Nessa última conta entram RAM, VRAM, o software instalado e o tamanho do contexto.

O Basalt é o motor que lê o contêiner .basalt. A página o descreve como destino dessa versão comprimida, na linha 0.11.0 ou mais nova, para GPUs NVIDIA Blackwell de arquitetura sm_120 e sm_121, e afirma compatibilidade total de substituição com o Basalt de origem, sem custo extra de execução. O repositório do motor é o jesdga95/basalt, que traz a documentação de precisão específica do Hy4.1-flash.

A configuração declarada usa uma GPU Blackwell de mesa, com RTX 5090 ou RTX PRO 6000, e 96 a 128 GB de RAM do sistema. Para o checkpoint BF16 maior, a mesma família cita oito H100 ou H200, ou quatro B200. As duas listas são configuração de referência de quem publicou, não requisito válido para toda tarefa.

No contexto, o pacote declara suporte a 1.048.576 tokens, com a opção --max-context, e sugere --kv fp8, com 8,6 KB por posição, para contextos longos. O modelo oficial fala em cerca de um milhão de tokens. Isso não prova funcionamento nesse limite numa configuração menor: rodar continua pedindo RAM, VRAM, buffers e cache vivos durante a conversa. Um arquivo menor alivia o disco e não promete caber na memória de execução.

- Motor: Basalt, versão 0.11.0 ou mais nova, para NVIDIA Blackwell sm_120 e sm_121.
- Referência do pacote: Uma GPU RTX 5090 ou RTX PRO 6000 e 96 a 128 GB de RAM do sistema.
- Referência do BF16 largo: Oito H100 ou H200, ou quatro B200.
- Contexto declarado: 1.048.576 tokens, com cache de attention em 8 bits no formato fp8 a 8,6 KB por posição.
- Engram: 59 GiB lidos do NVMe por padrão, ou fixados em RAM com --ple-io ram em máquinas de 192 GB ou mais.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## Formatos irmãos: BF16, GGUF e o que cada um mira

O mesmo modelo derivado circula em formatos irmãos. Além do BF16 completo e do pacote Basalt, existe um GGUF que vai de 52 a 154 GiB, mais 33,2 GiB da tabela Engram em arquivo separado. Esse GGUF mira o llama.cpp a partir da build b13689 e os Macs com 96 a 256 GB de memória unificada, e cobre também PCs com várias placas ou descarga na CPU. A própria página do GGUF informa que exige llama.cpp b13681 ou mais novo, testado na b13689.

A escada GGUF é uma escolha de tamanho por máquina, não uma lista de peças que rodam juntas. O Q8_0 de referência ocupa 154,1 GiB mais os 33,2 GiB do Engram, total de 187,3 GiB, apontado para 256 GB ou mais de memória unificada. O NKQ-Q4_K_M, tratado como padrão recomendado, ocupa 91,1 GiB mais 33,2 GiB, total de 124,3 GiB, para Macs de 128 GB ou placa de 24 a 48 GB com 96 a 128 GB de RAM. Abaixo dele vêm NKQ-IQ4_XS (114,1 GiB no total), NKQ-Q3_K_M (106,4 GiB) e IQ2_M (85,6 GiB), este para máquinas de 64 GB de RAM com 16 GB de GPU.

A comparação que o publicador traz nesse formato mede fidelidade em texto guardado de fora do treino: no WikiText-2, com 16 blocos de 512 tokens, arquivos de tamanho idêntico em 91,1 GiB e a mesma parte densa em Q8_0, mudando apenas os especialistas roteados. A perplexidade de referência BF16 é 22,651. O Q4_K_M com matriz de importância padrão chega a 24,377, deriva de 7,62%, enquanto o NKQ-Q4_K_M chega a 23,613, deriva de 4,25%, ou 44,3% menos deriva. A divergência média de Kullback-Leibler cai de 0,2852 para 0,2431, e a correspondência exata do primeiro candidato sobe de 85,17% para 85,64%. Também são medidas da empresa, no texto que ela escolheu.

Há restrição de formato que pega quem monta a própria configuração: o Basalt aceita a tabela PLE de embeddings por camada só em IQ4_NL ou Q8_0, sem a versão BF16. E, quando você compara dois formatos, está comparando ambientes diferentes, com motores, bibliotecas e alocações de memória distintos, o que invalida concluiranything sobre o modelo a partir da diferença de velocidade.

- BF16 completo: 410,3 GiB em 132 shards, para oito H100 ou H200, ou quatro B200, com SGLang ou vLLM.
- Basalt NKQ-NVFP4: 146,268 GiB em arquivo único, para uma GPU Blackwell com 96 a 128 GB de RAM.
- GGUF NKQ: De 52 a 154 GiB mais 33,2 GiB de Engram, para llama.cpp b13689+, Apple Silicon de 96 a 256 GB ou várias placas com descarga na CPU.
- Projeto de visão no GGUF: Arquivo mmproj em BF16 com 0,97 GiB, passado na opção --mmproj.
- No GGUF, a tabela Engram em IQ4_NL é arquivo separado, carregado pela opção --ple, o que mantém a pegada de RAM e VRAM mínima.

```
llama-server \
  -m NKQ-Q4_K_M/Hy4.1-flash-Unbound-v1.0-NKQ-Q4_K_M-00001-of-00003.gguf \
  --ple Hy4.1-flash-Unbound-v1.0-engram-IQ4_NL.gguf \
  --mmproj mmproj-Hy4.1-flash-Unbound-v1.0-BF16.gguf \
  -c 32768 --jinja \
  --temp 0.9 --top-p 1.0 \
  --port 8080
```

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-GGUF>

## A linha Qwen4: quatro pacotes, 175,28 GiB, escolhas separadas

![Quatro pacotes do Qwen4-35B-A3B e seus tamanhos em GiB: alternativas, não partes somadas.](figuras/11-a-linha-qwen4-quatro-pacotes-175-28-gib-.png)

_Quatro pacotes do Qwen4-35B-A3B e seus tamanhos em GiB: alternativas, não partes somadas._

No repositório do Qwen4-35B-A3B alterado, a nokeep publica 4 pacotes que somam 175,28 GiB. São alternativas que você escolhe, não partes que precisam rodar juntas: NVFP4 com 32,02 GiB, NVFP4 com tabela PLE em Q8_0 com 41,56 GiB, MXFP8 com 46,08 GiB e MXFP8 com PLE em Q8_0 com 55,62 GiB. O menor cabe numa faixa de placa única Blackwell; o maior é o que a página chama de construção de precisão mais alta que o Basalt de origem suporta.

Um dos blocos, chamado PLE, guarda embeddings por camada: representações numéricas de trechos curtos, não memória de conversa. A escolha entre IQ4_NL e Q8_0 nessa tabela é o que separa os pares de pacotes, e a limitação é do motor, não do modelo: o Basalt de origem aceita a tabela PLE apenas nesses dois formatos.

As velocidades de 368,5 e 419,3 tokens por segundo aparecem nos dois pacotes MXFP8, em execução de Python limpa com decodificação especulativa nativa. São medidas da empresa, nas tarefas que ela escolheu, obtidas com a versão 0.10.0 do motor. É checagem curta do publicador, não retrato de desempenho geral. Nos mesmos packs MXFP8, a verificação ao vivo em Blackwell registra prosa limpa em inglês, alemão e russo, aritmética exata em 17 × 23 = 391 e zero vazamento de caracteres de outras escritas.

A página separa o serviço do arquivo: O convite de API menciona o Qwen4 alterado 1.4, e os arquivos publicados são o 2.0. Antes de integrar, confirme qual versão você está baixando e qual está chamando, porque os dois números convivem no mesmo repositório. Cada pacote vem com um arquivo de configuração pareado, e o download é feito com o utilitário da plataforma apontando os dois arquivos.

- Soma do repositório: 4 pacotes .basalt, 175,28 GiB no total, com somas completas em SHA256SUMS.txt.
- Faixa de tamanho por pacote: 32,02 GiB no menor e 55,62 GiB no maior.
- Prefixos de SHA-256 publicados: MXFP8-PLE-Q8_0 8bdc063c648530d4, MXFP8 d186fdb13f473575, NVFP4-PLE-Q8_0 b0b31dd71c3e1093, NVFP4 68ac06616b077ab8.
- Alvo de execução: NVIDIA Blackwell sm_120 e estações RTX PRO, com os quatro pacotes verificados ao vivo nessa arquitetura.
- Fora do Basalt, a mesma linha publica FP8, MLX para Apple Silicon e Strata, cada um mirando um ambiente e com tamanho que acompanha a precisão.

```
hf download nokeepai/Qwen4-35B-A3B-Unbound-Basalt \
  --include "Qwen4-35B-A3B-Unbound-NVFP4.basalt" "basalt_IQ4_NL.json" \
  --local-dir ./unbound-basalt
```

Fonte: <https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Basalt>

## Rodando o checkpoint largo com SGLang

Se o seu caminho for o BF16 de 410,3 GiB, e não o pacote comprimido, a publicadora descreve a subida com SGLang e decodificação especulativa DFly2.1. Vale ler o comando como referência de configuração: ele mostra quantas placas o checkpoint largo pede, o tamanho de contexto escolhido e onde entram analisador de raciocínio e de chamadas de ferramenta.

Cada linha do comando tem um efeito que você pode conferir no log do servidor ao subir. É o jeito mais rápido de descobrir que a sua máquina não é a máquina de referência antes de perder uma tarde.

1. Baixe as 132 partes e confira todas contra o SHA256SUMS.txt, com o comando de verificação de somas; o resultado esperado é nenhuma linha com falha.
2. Ajuste a并行ismo de tensor na linha --tp ao número de placas que você tem; o resultado esperado é o carregamento completar sem erro de memória.
3. Teste uma resposta com raciocínio e outra com o modo direto; o resultado esperado é ver as duas saídas com analisadores funcionando.

```
python3 -m sglang.launch_server \
  --model-path nokeepai/Hy4.1-flash-Unbound-v1.0 \
  --tp 8 \
  --trust-remote-code \
  --context-length 65536 \
  --reasoning-parser auto \
  --tool-call-parser auto \
  --speculative-algorithm DFLY \
  --speculative-dfly-block-size 8
```

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0>

## Segurança e moderação: o aviso que vem na página

A empresa escreve na página que essa variante atende pedidos sensíveis e adversários. Ela informa que a camada de segurança do original não foi reaplicada. E pede uma camada de moderação própria antes de expor o modelo a usuários finais. Não é rodapé: é a primeira afirmação comportamental do anúncio, e ela define o tipo de responsabilidade de quem baixa.

Uma variante alterada não herda automaticamente a segurança do modelo-base. Isso vale para os dois lados da conta: ela também não herda automaticamente as capacidades, e é por isso que as notas comparativas existem. O resultado num conjunto limitado de perguntas não certifica veracidade, proteção nem qualidade de uso.

Imagine que você vai colocar esse modelo atrás de um formulário interno, com acesso a clientes. Nesse desenho entram, no mínimo, três camadas que o arquivo não traz: filtragem de entrada e saída antes e depois do modelo, revisão humana nas respostas que saem para terceiros e permissões de ferramenta que limitem o que o modelo pode executar. As páginas da linha Qwen4 pedem expressamente checagem independente de moderação e de aprovação na aplicação antes de expor o modelo a usuários ou conectar ferramentas a ele.

Para um piloto seu, a rota mais direta parte dos modelos oficiais, com controles de segurança, revisão humana e permissões adequadas. Conferência de integridade e nota de teste não substituem essa escolha.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## Licença: dois pacotes, duas licenças, obrigações diferentes

Aqui vale separar as licenças que aparecem nesses repositórios. O pacote derivado do Hy4.1-flash vem sob a Tencent Hy License v1.0, que não é a Apache 2.0. A página manda redistribuir mantendo os arquivos de licença e o crédito à nokeep labs, com o nome Hy4.1-flash-Unbound-v1.0 e o endereço nokeep.ai.

Já a linha derivada do Qwen4 vem sob Apache 2.0, liberada para uso comercial, hosting de API, quantizações e ajustes. Nessa licença, quem hospeda um serviço mantém o aviso NOTICE e o crédito pedido na página. O texto da atribuição sugerida é 'Qwen4-35B-A3B-Unbound v2.0 by nokeep (https://nokeep.ai)', apresentado como pedido informativo, que não restringe os direitos da Apache 2.0. A origem também importa: o pacote deriva de Qwen/Qwen4-35B-A3B, publicado sob Apache 2.0, e está sujeito aos avisos de cima.

Um terceiro ponto pega muita gente em revisão de contrato: a nokeep afirma não liberar código, receitas de treino e dados proprietários. Disponibilizar pesos não abre o treino nem garante uso comercial. No caso do Hy4.1-flash, o que está sob a licença da Tencent é justamente o pacote derivado, o que obriga a ler os dois textos antes de redistribuir ou embutir em produto.

Na prática, antes de qualquer uso que saia do experimento local, confirme três coisas no repositório: qual licença cobre o arquivo que você baixou, se a linha de derivados mantém os avisos e o crédito exigidos e se o uso pretendido está entre os liberados. Um mesmo modelo pode estar sob uma licença restritiva num formato e sob Apache em outra linha de produtos.

- Hy4.1-flash-Unbound-v1.0, em todos os formatos: Tencent Hy License v1.0, com manutenção de LICENSE e NOTICE e crédito à nokeep labs.
- Qwen4-35B-A3B-Unbound v2.0: Apache 2.0 com NOTICE, liberada para uso comercial, hosting de API, quantizações, ajustes e combinações.
- Código, receitas de treino e conjuntos de dados proprietários: não liberados pela empresa.
- Confira em LICENSE e NOTICE os termos e o crédito exigidos antes de redistribuir; SHA256SUMS.txt serve para verificar a integridade.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## Quem ganha e quem perde

Ganha quem precisa de modelo grande em máquina pequena, sem cluster: o pacote de 146,268 GiB com uma GPU Blackwell de mesa e 96 a 128 GB de RAM substitui a configuração de oito placas de servidor descrita para o checkpoint BF16. Ganha também quem depende de download confiável, porque um arquivo com soma por seção é mais fácil de conferir do que 132 partes. E ganha quem trabalha com visão junto de texto, já que o pacote traz o projetor de visão preservado em 16 bits.

Perde quem precisa de fato raro e abstenção: no SimpleQA-500, o acerto cai de 32,2% para 23,4% e o erro sobe de 17,2% para 56,6%. Perde quem depende de raciocínio científico de nível avançado, com 41,9% contra 44,9% no GPQA-Diamond, e quem quer estabilidade em raciocínio longo, onde o teste de estresse de 16K mostra 1,6% de loop. Em geração de código a diferença é pequena, 86,6% contra 87,2%, tratada como paridade pela própria página.

A comparação que rende decisão não põe mensalidade contra o preço da placa. São grandezas diferentes: uma é custo recorrente, a outra é compra de ativo. Coloque as duas no mesmo horizonte e some amortização, energia, refrigeração, manutenção e ocupação real da máquina. As páginas dessas variantes oferecem também o acesso por API, cobrada por token. Ficam de fora da conta a qualidade, a disponibilidade e as exigências de proteção de dados.

Por isso o argumento de economia de um pacote comprimido não se fecha só no disco. O arquivo menor reduz a barreira de entrada e provavelmente o preço da máquina, mas o custo por token gerado, a taxa de retrabalho causada por erro factual e o custo da moderação própria é que decidem. Na sua conta, o arquivo menor é um dado de entrada, não o resultado final.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0>

## O que você pode fazer

O procedimento abaixo serve para comparar dois checkpoints do seu trabalho com condições iguais: a base oficial, a variante alterada e o pacote comprimido são três objetos diferentes, e cada conclusão precisa ser tomada contra o par certo.

A página recomenda temperatura 0,9, top_p 1,0 e raciocínio no modo alto ou desligado. Essas escolhas mudam o jeito da resposta, não garantem resposta melhor. Use os mesmos valores em todos os lados da comparação, senão você mede a amostragem em vez de medir o modelo.

1. Fixe o ambiente: Anote versão do motor, modelo da GPU, RAM do sistema, tamanho de contexto e parâmetros de amostragem. O resultado esperado é uma lista que você consegue repetir no segundo teste.
2. Confira a integridade do arquivo baixado antes de qualquer medição, rodando o comando de verificação de somas na pasta do download. O resultado esperado é a linha de cada arquivo seguida de OK.
3. Monte um conjunto de tarefas benignas do dia a dia, como resumo, classificação e resposta curta, com o mesmo material de entrada para todos os lados. O resultado esperado é um arquivo de entradas que você reusa sem editar.
4. Rode base e comprimida nas mesmas tarefas, no mesmo período e com o mesmo hardware, medindo qualidade, custo e tempo juntos. O resultado esperado é uma tabela com uma linha por tarefa e três colunas de medida.
5. Repita cada tarefa mais de uma vez com a mesma entrada. O resultado esperado é ver a variação natural do modelo, que define o tamanho mínimo de diferença que você pode chamar de ganho.
6. Se o teste incluir conteúdo sensível ou exposição a terceiros, valide antes a sua camada de moderação e a revisão humana. O resultado esperado é o registro de quais respostas passaram por qual filtro.

```
sha256sum -c SHA256SUMS.txt
```

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0>

## O que ainda não se sabe e o que conferir antes de confiar

Boa parte do que circula sobre esse pacote é autodeclarada, e isso precisa vir escrito na frente de cada número. As notas de benchmark, os 51,6% de redução de erro de quantização, a ausência de custo extra de execução e as velocidades de 368,5 e 419,3 tokens por segundo vêm do relatório da empresa, nos conjuntos que ela escolheu. Não há avaliação externa anexada na página.

Some a isso uma confusão comum: Os ensaios pareados medem o modelo alterado contra a base, no ambiente de duas placas com SGLang, e não a execução do pacote comprimido. Não existe, na página, uma nota de benchmark do arquivo .basalt rodando no Basalt. Qualquer conclusão sobre qualidade da compressão a partir dessas notas vai além do que foi medido.

Também há diferenças de arredondamento entre documentos do mesmo assunto: 11,3 bilhões de parâmetros ativos e 63,5 bilhões de Engram na tabela, 12 bilhões e 64 bilhões no texto corrido. E o pacote declara 1.048.576 tokens de contexto, enquanto a descrição oficial fala em cerca de um milhão; a declaração não prova funcionamento nesse limite em configuração menor.

Por fim, o histórico de download de modelos muda dia após dia e a própria página o mostra em branco em alguns momentos de leitura, então não use contagem de download como argumento. O que sustenta decisão é o seu teste, na sua tarefa, com as somas conferidas.

- Fato verificado no arquivo: Tamanho de 146,268 GiB, 13 seções, soma SHA-256 publicada e checagem 13 de 13 informada pela empresa.
- Fato medido só dentro do arquivo: Os 51,6% menos erro de quantização ponderado e a similaridade cosseno de 0,9950 a 0,9956.
- Autodeclarado e sem avaliação externa na página: todas as notas de benchmark, as velocidades em tokens por segundo e o custo zero de execução extra.
- Ambiente pareado: As comparações rodam em duas placas com SGLang, e medem o modelo alterado contra a base, não o pacote comprimido.
- Pendencia registrada pela empresa: A regressão do SimpleQA-500 é alvo de calibração na versão 1.1.
- Cuidado com número arredondado: 220 bilhões é total arredondado; ativos e Engram aparecem com dois níveis de precisão diferentes na mesma página.
- Cuidado com versão: API anunciada como 1.4, arquivos publicados como 2.0, motor exigido em 0.11.0 ou mais novo e verificação dos packs MXFP8 feita na 0.10.0.
- Requisito de hardware real: Blackwell sm_120 ou sm_121, com 96 a 128 GB de RAM; a configuração listada é referência do publicador, não requisito universal.
- Revisão humana: Qualquer uso que exponha respostas a terceiros ou conecte ferramentas ao modelo precisa de moderação própria, que o pacote não traz.

Fonte: <https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt>

## Glossário

- Parâmetro: Cada valor que o treino ajusta dentro do modelo.
- Token: O pedaço processado de cada vez, perto de uma palavra curta.
- Checkpoint: O arquivo com os pesos salvos no fim de um treino ou de um ajuste.
- Shard: Cada pedaço de um volume de pesos, dividido para caber no download.
- BF16: Precisão numérica de 16 bits, em que cada peso guarda mais casas.
- Q8_0: Formato de 8 bits por peso, usado aqui na parte densa.
- NVFP4: Formato de 4 bits por peso, usado nos especialistas roteados; no pacote, a configuração é 1×16, tipo ggml 40.
- E4M3: Formato compacto de 8 bits usado na tabela Engram.
- MXFP8: Formato de 8 bits usado nos especialistas roteados de dois pacotes da linha Qwen4.
- IQ4_NL e Q8_0: Os dois únicos formatos de tabela PLE aceitos pelo Basalt de origem.
- GiB: Unidade binária de armazenamento, um pouco maior que o GB decimal.
- Engram: Tabela de n-gramas aprendidos no treino, com bigramas e trigramas; não guarda histórico de conversas.
- N-grama: Sequência de palavras seguidas, de duas ou três peças.
- MoE e LatentMoE: Mistura de especialistas, em que cada resposta ativa parte dos blocos, aqui num espaço latente de dimensão menor.
- Especialista roteado: Bloco de pesos escolhido pelo roteador para parte dos casos.
- PLE: Tabela de embeddings por camada, representações numéricas de trechos curtos.
- DFly2.1: Decodificador rascunho de 5 camadas, com 0,85 bilhão de parâmetros, que reaproveita o cache e os índices esparsos do modelo alvo.
- SHA-256: Soma de verificação, um resumo que muda se um bit do arquivo for alterado.
- Similaridade cosseno: Medida de alinhamento entre dois conjuntos de números.
- Perplexidade: Medida de surpresa do modelo sobre um texto; quanto menor, mais fiel.
- Divergência de Kullback-Leibler: Medida do quanto uma distribuição de probabilidades se afasta de outra.
- Cache de KV: Memória do que o modelo já leu no contexto; cresce com o contexto.
- RAM e VRAM: Memória do sistema e memória da placa; o tamanho do arquivo não garante carga em nenhuma delas.
- SGLang e vLLM: Motores de servidor de inferência citados para o checkpoint largo.
- Llama.cpp: motor de inferência que lê arquivos GGUF.
- Basalt: Motor de inferência local que lê o formato .basalt, na linha 0.11.0 ou mais nova.

## Para onde ir depois

A leitura vale por poucos dias: Versões mudam, a calibração prometida para a regressão do SimpleQA-500 tem como alvo a 1.1 e os formatos publicados nesta linha já somam vários repositórios irmãos. Guarde os endereços oficiais como referência e reconfirme tamanho, requisitos e licenças neles antes de decidir.

Depois de ler, o próximo passo útil é prático: montar o seu conjunto de tarefas benignas, conferir as somas do arquivo que você baixar e rodar a primeira comparação com as condições fixadas. Comprimir é escolha de armazenamento; mexer no comportamento é outra decisão. Separar as duas coisas é o que faz a escolha ficar em pé.

- Leia a página do pacote Basalt, onde estão a ficha do arquivo, as 13 seções, o quick start e a tabela de formatos irmãos: https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt
- Compare com a variante larga em BF16, com os 410,3 GiB em 132 shards e a subida em SGLang: https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0
- Veja a escada GGUF, com os tamanhos por quantização, o teste de perplexidade e o comando do llama-server: https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-GGUF
- Confira a base oficial e as especificações de arquitetura e contexto do modelo original: https://huggingface.co/tencent/Hy4.1-flash e https://github.com/Tencent-Hunyuan/Hy4.1-flash
- Estude o motor e a documentação de precisão do formato: https://github.com/jesdga95/basalt e https://github.com/jesdga95/basalt/blob/main/docs/precision/hy41-flash.md
- Para a linha Qwen4 em Basalt, com os quatro pacotes e as licenças: https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Basalt
- Consulte as páginas da publicadora e o quadro de testes que ela usa: https://nokeep.ai/labs/models/ e https://nokeep.ai/labs/bench/leaderboard/
- Antes de citar uma queda de nota em raciocínio avançado, leia o que o conjunto mede: https://evalscope.readthedocs.io/en/latest/benchmarks/gpqa_diamond.html
- Pratique hoje: Escolha duas tarefas do seu dia, fixe temperatura 0,9 e top_p 1,0, rode base e variante no mesmo período e anote qualidade, custo e tempo na mesma tabela.

## Além do vídeo

- O motor de inferência é o Basalt, de jesdga95/basalt, e há um guia de precisão específico do Hy4.1-flash na documentação do projeto.
- No GGUF, a linha Nokeep-Q declara de 65,5% a 66,3% menos erro de quantização ponderado contra a matriz de importância padrão do llama.cpp nos formatos NKQ-Q3_K_M, NKQ-IQ4_XS e NKQ-Q6_K, e cobre 62.976 matrizes de especialistas em 41 camadas.
- O pacote GGUF registra tamanhos e somas legíveis por máquina em MANIFEST.tsv e SHA256SUMS.txt, e traz o projetor de visão BF16 separado em 0,97 GiB.
- Estrutura de atenção do modelo oficial: Atenção multicanalize latente com rank de consulta de 1.024, rank de chave e valor de 512, dimensão de cabeça de 192 mais 64, base de rotação de 10.000.000 e codificação entrelaçada de posição.
- Codificador de visão do modelo oficial: 27 camadas, tamanho oculto de 1.152, 16 cabeçalhos, remendo de 16 por 16 e fusão de características 2 por 2.
- O drafter DFly2.1 tem 5 camadas e custo constante por token rascunho, sem cache próprio, o que também reduz a memória de execução.
- Fora do Basalt, a linha Qwen4 publica BF16 em 105,87 GiB, GGUF de 23,8 a 55,9 GiB, FP8 em 56,04 GiB, NVFP4 em 43,70 GiB, MLX em 30,45, 43,56 e 56,67 GiB e Strata em 58,28 GiB, com checagens de 205 de 218 e 197 de 218 em banco de testes de ferramentas.
- A verificação ao vivo dos packs MXFP8 foi feita com a opção de cache de attention em 8 bits, contexto de 32.768 tokens e decodificação especulativa de 16.
- A Tencent publica o modelo oficial.
- As tabelas completas por categoria das 1.200 perguntas, os 16 testes BF16 pareados e as anotações de troca dentro do ruído ficam na ficha principal do modelo BF16, para onde a página do pacote aponta.
