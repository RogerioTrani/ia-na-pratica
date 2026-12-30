# Neutrino-2 lê o PDF inteiro no notebook, sem cortar em três partes

_2026-12-30 · noticia_

Esta apostila destrincha o Neutrino-2, o modelo de raciocínio de 26,4 bilhões de parâmetros que a Fermion Research comprimiu para 4,80 GB e colocou para rodar num MacBook Air M5 de 16 GB sem ventoinha. Você vai entender por que o arquivo encolhe, por que o cache de atenção era o gargalo real do contexto longo, e o que cada número mede e em que condição. No fim, sabe instalar o pacote pela sequência oficial do terminal, escolher a janela de contexto de acordo com a sua máquina, montar um teste de recuperação de trechos num documento grande e ler as condições comerciais da licença antes de colocar o modelo em produção. Ficam anotadas as armadilhas: velocidade medida em contexto curto, repetição de chamadas relatada por usuário sem log publicado e uma janela de 131.072 tokens que não é promessa de leitura completa de arquivo.

## Como usar esta lista

O Neutrino-2 não é um número só. É um conjunto de peças que, juntas, explicam como um modelo de raciocínio de 26,4 bilhões de parâmetros passou a caber num arquivo de 4,80 GB e a rodar num notebook sem ventoinha. Esta lista percorre cada peça pelo nome que ela tem na fonte: o modelo, o modelo-base, a compressão de cache, a cabeça especulativa, o pacote que instala tudo, a interface de agente, os requisitos de hardware, a licença e o que ainda pede atenção.

Cada item diz o que é, para que serve, quando ele é o gargalo e onde começa a parte que você roda na sua máquina. Os números vêm das medições publicadas pela Fermion Research, pela Thinking Machines Lab e pelo repositório oficial do modelo, sempre com a condição em que foram obtidos: em qual hardware, com qual teste e comparado a quê. Isso importa porque velocidade, memória e nota de benchmark não se transferem de um cenário para outro.

A lista serve a quem quer testar um modelo grande localmente, a quem compara opções de inferência privada e a quem precisa decidir se um documento seu pode sair da nuvem. Ela não promete resultado no seu computador: entrega o mapa do que foi medido e do que você precisa conferir antes de confiar.

Fonte: <https://www.fermionresearch.com/models/neutrino-2/>

## Por onde começar

São três comandos, na ordem em que o guia oficial os publica. Eles instalam o pacote, conferem a máquina antes de qualquer download e abrem o chat com o modelo no terminal.

1. Instale e atualize o pacote no terminal com pip install -U fermion-research. Resultado esperado: o comando fermion passa a existir no seu PATH e a versão mais recente do pacote entra no ambiente; a publicada no PyPI em 28/12/2026 é a 0.3.46.
2. Rode fermion doctor antes de baixar os pesos. Resultado esperado: a checagem devolve máquina, runtime e arquivos de peso, apontando o que falta no seu ambiente, o que evita um download longo para descobrir depois que a plataforma não atende.
3. Abra o chat local com fermion chat neutrino-2. Resultado esperado: na primeira execução o programa baixa os pesos, confere o SHA-256 de cada arquivo e abre a conversa no terminal, com a inferência rodando na sua máquina.

```
pip install -U fermion-research
fermion doctor
fermion chat neutrino-2
```

Fonte: <https://www.fermionresearch.com/docs/quickstart/>

## Neutrino-2

Neutrino-2 é o modelo que a Fermion Research publicou: um modelo de raciocínio de 26,4 bilhões de parâmetros com arquitetura recorrente, comprimido 10,87 vezes, de 52,14 GB de pesos em 16 bits para 4,80 GB. Modelo de raciocínio é o que produz etapas intermediárias de pensamento antes da resposta final, e isso costuma exigir mais memória e mais tokens por resposta do que um chat que devolve o primeiro token direto. É aí que o número de 4,80 GB pesa: um arquivo desse tamanho era associado a modelos pequenos, com pouco fôlego para encadear passos longos.

Existem dois arquivos de peso, e a escolha não é de tamanho, é de plataforma. Neutrino-2-server.weights, de 4.795.427.584 B, ou 4,80 GB, roda em GPU NVIDIA e pede o pacote fermion-research 0.3.1 ou mais recente. Neutrino-2-mac.weights, de 4.841.920.896 B, ou 4,84 GB, é o arquivo do Apple silicon. A diferença de alguns megabytes não muda a experiência; usar o arquivo errado na plataforma é o que trava o teste.

A janela de contexto anunciada é de 131.072 tokens, e a medição de memória publicada para essa janela é de cerca de 6,3 GB de RAM do processo num MacBook Air M5 de 16 GB, no modo Compact. Esse valor é modelo mais cache de atenção, não o consumo total do computador, e não é garantia em outra máquina: a mesma janela depende da memória livre no momento, do runtime e do tipo de tarefa. Tamanho de arquivo em base decimal também não significa economia proporcional de RAM nem de tempo.

- Neutrino-2-server.weights: 4.795.427.584 B (4,80 GB), GPU NVIDIA, requer fermion-research 0.3.1 ou mais recente.
- SHA-256 do arquivo de servidor: 6829da9862772172c0b299a882e1529d4fbdf615f32700a428912c63bdeac7be
- Neutrino-2-mac.weights: 4.841.920.896 B (4,84 GB), Apple silicon.
- SHA-256 do arquivo do Mac: 08112f22b4d24b6e71f2ea0b5f7dc01f086deab90045c36d524f78ea3a92e1e2
- A cabeça de decodificação especulativa fica em repositório separado, FermionResearch/Neutrino-2-Draft, e o programa baixa os dois arquivos na primeira execução.

Fonte: <https://huggingface.co/FermionResearch/Neutrino-2>

## Inkling-2-Mini

Nada aqui nasceu do zero. A Fermion Research montou o Neutrino-2 em cima do Inkling-2-Mini, da Thinking Machines Lab, lançado em 20 de novembro de 2026 com pesos abertos sob a licença Apache 2.0. Quando um modelo derivado aparece, a ficha da origem é parte do teste: é nela que se vê o que a base foi treinada para receber e devolver, e o que o derivado de fato promete.

A ficha oficial descreve o Inkling-2-Mini como um modelo geral e multimodal, que aceita texto e imagem como entrada e gera texto como saída. Isso não autoriza presumir as mesmas entradas no Neutrino-2. Se o seu caso depende de ler imagem, o documento a conferir é o do modelo derivado, não o da base.

A versão oficial do Inkling-2-Mini já comprimida ocupa 19,53 GB, contra os 52,14 GB dos pesos em 16 bits. Essa é a régua mais dura de comparação: o Neutrino-2 é 4,07 vezes menor que a versão oficial comprimida, além das 10,87 vezes em relação ao arquivo sem compressão. Quem compara com o número de 52,14 GB está comparando com a referência de precisão cheia, não com o que alguém realmente baixaria.

Fonte: <https://thinkingmachines.ai/model-card/inkling-2-mini/>

## Quantização de poucos bits e arquitetura recorrente

O arquivo pequeno vem da quantização: Cada peso passa a ser guardado com muito menos bits. Em vez de 16 bits por parâmetro, o modelo comprimido usa uma largura bem menor, e é isso que derruba 52,14 GB para 4,80 GB. O ganho imediato é de espaço e de banda de memória, porque menos bytes precisam ser lidos a cada token gerado, o que ajuda justamente numa máquina em que a memória é o limite.

A conta é que essa compressão não garante a mesma precisão parâmetro por parâmetro. Menos bits quer dizer mais arredondamento, e o efeito aparece onde o modelo tem menos folga, o conhecimento específico e raro. Nos modelos de raciocínio isso pesa mais, porque a parte interna se repete: um modelo recorrente roda parte da rede mais de uma vez para a mesma entrada, o que aumenta o trabalho interno antes de a resposta aparecer.

Entender o desenho evita ler mal os números. Arquivo menor não significa resposta mais curta, porque a rede pode dar várias voltas internas e ainda devolver um texto longo. Nota de benchmark não é qualidade geral, porque cada teste mede uma habilidade diferente. E as medições publicadas pela Fermion cobrem raciocínio, matemática, código e uso de ferramenta, que é o terreno onde ela disse ter medido, e não qualquer tarefa que você imagine.

Fonte: <https://www.fermionresearch.com/research/neutrino-2/>

## Neutrino-2

Cada token que o modelo lê deixa anotações guardadas na memória, para que ele possa voltar a elas enquanto escreve. Esse cache de atenção cresce junto com o texto, e é o Neutrino-2, da Fermion Research, o modelo que abre a janela de 131.072 tokens dentro do MacBook Air.

No MacBook Air M5 de 16 GB, com a janela completa de 131.072 tokens, o modo Compact ficou em 0,85 GB de cache e 6,3 GB de RAM do processo; o modo Balanced ficou em 1,01 GB de cache e 6,5 GB; o cache em 16 bits, o FP16, ocuparia 4,48 GB e levaria o processo a 9,9 GB, sob forte pressão de memória. Os dois modos comprimidos recuperaram 6 de 6 itens escondidos no texto. Um teste de agulha no palheiro verifica se o modelo acha trechos marcados, não se ele compreendeu o documento inteiro.

A escolha de modo não é cosmética: O Compact é o que se pede explicitamente e o que o modo automático usa a 131K, enquanto o Balanced é o que o automático usa a 32K e 65K. A 65K, o anúncio mede prefill 1,85 vez mais rápido e decodificação 1,35 vez mais rápida que o cache em 16 bits, o que mostra que a compressão também mexe no tempo, não só no espaço. Para dar escala: na mesma máquina e na mesma janela, com cache FP16 o Bonsai 2.5 27B chega a 14,7 GB e o Ministral-3 8B a 23,5 GB, os dois fora de memória, e a versão oficial do modelo-base precisa de 24,0 GB.

Quem precisa auditar antes de confiar trabalha com o que está publicado: as tabelas de memória.

- Fermion-KV Compact: 0,85 GB de cache, 6,3 GB de RAM total, cabe no MacBook Air de 16 GB, 6 de 6 itens encontrados.
- Fermion-KV Balanced: 1,01 GB de cache, 6,5 GB de RAM total, cabe, 6 de 6 itens encontrados.
- Cache FP16: 4,48 GB de cache, 9,9 GB de RAM total, com forte pressão de memória.

```
pip install -U huggingface_hub
hf download FermionResearch/Neutrino-2
hf download FermionResearch/Neutrino-2 --local-dir neutrino-2
```

Fonte: <https://www.fermionresearch.com/models/neutrino-2/>

## Velocidade medida no MacBook Air M5

![102,1 tokens por segundo sustentados, medidos num MacBook Air M5 de 16 GB sem ventoinha.](figuras/07-velocidade-medida-no-macbook-air-m5.png)

_102,1 tokens por segundo sustentados, medidos num MacBook Air M5 de 16 GB sem ventoinha._

Resolvida a memória, o que pesa é a velocidade de geração, e ela não é um número só. A Fermion mediu 102,1 tokens por segundo sustentados num MacBook Air M5 de 16 GB sem ventoinha, com a cabeça de decodificação especulativa de 131 MB ativa. Cabeça especulativa é um arquivo extra, um modelo pequeno que propõe candidatos ao próximo token enquanto o modelo grande só confere; quando a conferência bate, o passo sai praticamente de graça e a geração anda mais rápido. Na mesma máquina, o resultado cai para 98,9 tokens por segundo com o Fermion-KV a 32K e para 44,4 sem a cabeça. Desligando a GPU, o modelo continua andando: 17,3 tokens por segundo só em núcleos de CPU.

A condição manda mais que o recorde. A cabeça especulativa é conferida token por token pelo Neutrino-2 e deixa de atuar acima de 32.768 tokens de contexto, então os 102,1 tokens por segundo não descrevem a janela de 131.072 tokens. São duas medições de coisas diferentes, feitas em contextos diferentes, e nenhuma das duas é velocidade de leitura: o número diz com que rapidez o texto sai depois que o modelo já entendeu a tarefa.

Como todos os valores vêm do teste da própria empresa, o uso correto é comparar condições dentro da mesma tabela, e não contra o seu servidor ou contra outra suíte. A comparação com outros modelos na mesma máquina e no mesmo runtime Metal é o que dá noção de escala, e o número de servidor dedicado, obtido numa H100, pertence a um cenário completamente diferente.

- Neutrino-2 com a cabeça especulativa (4,8 GB + 131 MB): 102,1 tokens/s sustentados, 80,5 tokens/s em matemática e rajadas de até 150 tokens/s.
- Neutrino-2 com Fermion-KV a 32K (4,8 GB + 131 MB): 98,9 tokens/s.
- Neutrino-2 sem a cabeça especulativa (4,8 GB): 44,4 tokens/s.
- Neutrino-2 só na CPU (4,8 GB): 17,3 tokens/s.
- Na mesma máquina e em runtime Metal: AtomicChat 26B com 26,3 tokens/s (6,9 GB), Ministral-3 8B com 20,9 (5,2 GB), Unsloth 26B com 20,7 (7,8 GB), LookAtMyQuant v4 com 19,0 (4,7 GB), Bonsai 2.5 27B com 16,2 (6,0 GB), Gemma 4 12B com 14,0 (7,0 GB), Loyal-Puli 30B com 8,6 (7,0 GB); o Liquid LFM2.5 24B Q4, de 13,6 GB, ficou fora de memória.
- Numa GPU NVIDIA H100, em batch 288, o número publicado é 2.073 tokens/s, condição de servidor, sem comparação direta com o notebook.

Fonte: <https://huggingface.co/FermionResearch/Neutrino-2>

## Os nove benchmarks

A comparação de precisão foi feita num conjunto fixo: os mesmos nove testes para o Neutrino-2 e para a versão oficial, somando 11.689 prompts, com orçamento de raciocínio de 30.000 tokens, execução de código em ambiente isolado nos testes HumanEval+ e MBPP+ e o IFEval em modo prompt-strict. A média do modelo comprimido ficou em 86,97% contra 88,01% da versão oficial. O número 98,8% que aparece no anúncio é a razão entre essas duas médias, e não uma taxa geral de acerto.

Quatro dos nove resultados empatam ou superam a versão oficial: MATH-500, HumanEval+, MGSM e BFCL. A cobrança da compressão aparece no GPQA-Diamond, que cai de 85,61% na base para 78,79%, queda de 6,82 pontos percentuais. Esse é o teste de ciência de nível de pós-graduação, terreno em que o modelo precisa lembrar de fatos específicos, e não só encadear bem um raciocínio. Matemática e código, que dependem mais de procedimento, seguraram.

Cada teste mede uma coisa, então uma nota não vale como medida geral de qualidade, e nenhum desses números autoriza concluir sobre resumo de contrato, análise de risco ou atendimento em produção. A leitura honesta é por área: o que caiu pouco em conhecimento enciclopédico pode cair muito na sua tarefa, se ela depende de detalhe raro. Outro cuidado é que a tabela de comparação entre lançamentos comprimidos mistura origens: parte dos números de concorrentes vem das fichas dos próprios modelos, em suítes de 7, 8, 14 e 16 testes, medidas por outros autores, e não dos nove da Fermion.

- MATEMÁTICA - MATH-500 (500 questões): 98,40% contra 98,40% da base, 100,0% retido, empate.
- GSM8K (1.319): 96,36% contra 96,44%, 99,9% retido.
- HumanEval+ (164): 93,29% contra 92,68%, 100,7% retido, acima da base.
- MGSM (11 idiomas, 2.750): 89,78% contra 89,38%, 100,4% retido, acima da base.
- IFEval (prompt-strict, 541): 89,65% contra 92,98%, 96,4% retido.
- MMLU-Pro (2.000): 82,20% contra 84,05%, 97,8% retido.
- GPQA-Diamond (396): 78,79% contra 85,61%, 92,0% retido, queda de 6,82 pontos percentuais.
- BFCL, chamadas de ferramenta em uma rodada (3.641): 78,06% contra 76,13%, 102,5% retido, acima da base.
- MBPP+ (378): 76,19% contra 76,46%, 99,6% retido.
- Média dos nove: 86,97% contra 88,01%, 98,8% retido, com 4 de 9 resultados iguais ou acima.
- Retenção medida pela Fermion em outros lançamentos abaixo de 2 bits: Majorana-1 (5,6 GB) 98,3%, Bonsai 2.5 27B (6,0 GB) 97,4%, Majorana-1S (4,9 GB) 96,9%, LookAtMyQuant v4 (4,7 GB) 93,6%, Loyal Pack-of-Pups (16,1 GB) 92,0% e Loyal-Puli 30B (7,0 GB) 85,0%.

Fonte: <https://www.fermionresearch.com/models/neutrino-2/>

## 16,8 pontos por GB: a densidade divulgada

A Fermion divulgou 16,8 pontos por GB e apresenta isso como a maior densidade de inteligência entre os modelos abertos. A conta está escrita na tabela 1 do anúncio, cujo nome já diz o recorte: Intelligence Density Across Current Open Models (MMLU-Pro + GPQA-Diamond Points per GB). É a média de 80,5% entre MMLU-Pro, com 82,2%, e GPQA-Diamond, com 78,8%, dividida pelos 4,8 GB do arquivo. Não é a média dos nove testes.

O recorte limita a conclusão. A comparação vale para os modelos que a própria Fermion escolheu colocar no gráfico, nesses dois testes, e não para todos os modelos abertos; é uma leitura da fabricante sobre uma seleção dela, não um ranking universal e não uma medição de inteligência. A tabela ainda assim é útil por um motivo simples: ela mostra o efeito de escala do tamanho do arquivo, que é exatamente o que a compressão compra.

Para quem vai usar o modelo amanhã, o número que importa é outro, e está fora da fórmula: coube em 4,8 GB, cabeceu em 6,3 GB de RAM com a janela cheia no notebook medido e respondeu rápido naquela máquina. Densidade é argumento de marketing técnico; o seu gargalo é memória livre, tempo até a primeira resposta e quantos erros por documento você aceita conferir.

- Neutrino-2: 4,8 GB, média 80,5%, 16,8 pontos por GB.
- LookAtMyQuant v4: 4,7 GB, média 77,1%, 16,4 pontos por GB.
- Majorana-1: 5,6 GB, média 79,9%, 14,3 pontos por GB.
- Gemma 4 12B QAT: 7,0 GB, média 78,0%, 11,2 pontos por GB.
- Qwen3.5-4B: 9,3 GB, média 77,7%, 8,3 pontos por GB.
- Versão oficial do modelo-base: 19,5 GB, média 84,8%, 4,3 pontos por GB.
- Nemotron-3.5 30B NVFP4: 21,6 GB, média 78,7%, 3,6 pontos por GB.
- Mistral-Small-4 119B FP8: 120,9 GB, média 74,6%, 0,6 ponto por GB.
- O que esses números não sustentam: A versão oficial tem a maior média nos dois testes, 84,8% contra 80,5%. Densidade premia o arquivo pequeno, não a nota mais alta.

Fonte: <https://www.fermionresearch.com/research/neutrino-2/>

## fermion-research

Fermion-research é o pacote que traz o runtime, o modelo e as ferramentas. O guia oficial descreve o Neutrino-2 na versão 0.3.45 do pacote, e o PyPI traz a 0.3.46, publicada em 28/12/2026, então o caminho é instalar a mais recente. O requisito de 0.3.1 ou mais recente que aparece junto ao arquivo de pesos é o mínimo histórico daquele arquivo para GPU NVIDIA, não a versão recomendada hoje.

Depois do chat você tem quatro superfícies no mesmo pacote: o chat no terminal, o servidor HTTP compatível com OpenAI, o Studio local aberto no navegador e o Collider, a interface de agente. Compatível com OpenAI quer dizer que o endereço local aceita as mesmas chamadas que um cliente OpenAI já faz, o que permite apontar código existente para a sua máquina trocando a URL base, sem reescrever o resto. O download inicial pede espaço em disco e banda de rede, e o chat confere o SHA-256 de cada arquivo baixado, o que é checagem de cópia, não de segurança total.

- Fermion serve neutrino-2 sobe a API compatível com OpenAI em http://127.0.0.1:8000/v1.
- Fermion studio neutrino-2 --ctx 131k abre a interface do Studio local no navegador, servida pela máquina.
- Padrões documentados de execução: --effort medium, com as opções none, low, medium e high; orçamento de resposta de 16.384 tokens em --max-new; orçamento de raciocínio escalonado pelo esforço, de 2.048 no low, 4.096 no medium e 12.288 no high, e zero no none; e contexto de 32K, com as opções de 32K, 65K e 131K em --ctx.
- Cada chamada à API aceita reasoning_effort, max_tokens, thinking_budget e enable_thinking; com reasoning_effort em none, o modelo responde sem a etapa de raciocínio, o que economiza tokens de pensamento e muda a comparação de tempo com o modo alto.
- Entre os padrões do chat está um mecanismo de corte de loop de raciocínio. A existência dele não significa que as repetições tenham acabado.
- No Windows, o guia registra que instalar o pacote basta: não são necessários CUDA Toolkit nem Visual C++ Redistributable.
- A soma SHA-256 confere integridade da cópia baixada, não a segurança do arquivo para o seu uso.

```
pip install -U fermion-research
fermion doctor
fermion chat neutrino-2
fermion serve neutrino-2
fermion studio neutrino-2 --ctx 131k
--ctx 32k|65k|131k
--max-new
--effort medium
--no-spec
```

Fonte: <https://huggingface.co/FermionResearch/Neutrino-2>

## Fermion Collider

Fermion Collider é a interface de agente local que vem no mesmo pacote, lançada como software livre sob a licença Apache-2.0 e construída sobre o Hermes agent. Ela conversa com o Neutrino-2 pela API local, o que significa que o agente usa o mesmo modelo que você já teria rodado no terminal, em vez de chamar um serviço externo.

O que ela agrega são ferramentas: Espaço de trabalho com arquivos, módulos de ferramenta em Python e servidores MCP por stdio. MCP é o protocolo que permite ao modelo chamar funções de fora dele. No exemplo publicado pela Fermion, o pedido é inspecionar um repositório e rodar a suíte de testes, tarefa que exige ler arquivos e executar comandos, duas coisas que um chat sozinho não faz.

A escolha é de camada. Chat no terminal responde e pensa; o servidor compatível com OpenAI alimenta código seu; o Collider entra quando a tarefa precisa de ações encadeadas em arquivos e ferramentas. Cada camada extra é também uma superfície extra de risco, porque a máquina passa a executar o que o modelo pediu, e é justamente aí que um loop de repetição deixa de ser incômodo e vira prejuízo. Se você ligar servidores MCP, trate cada um deles como código que roda com as suas permissões.

- Collider abre a interface de agente apontando para o modelo local.
- Collider "Inspect this repo and run the test suite" é o exemplo oficial de tarefa com ferramentas.
- Collider --mcp-config ./examples/mcp_servers.example.json carrega servidores MCP a partir de um arquivo de configuração.

```
collider
collider "Inspect this repo and run the test suite"
collider --mcp-config ./examples/mcp_servers.example.json
```

Fonte: <https://huggingface.co/FermionResearch/Neutrino-2>

## Onde roda: requisitos oficiais de hardware e faixas de memória

O guia oficial é explícito sobre plataformas, e a lista é mais larga do que o feito do notebook sugere. No Mac, é preciso Apple silicon com macOS 26 ou posterior; o guia anuncia até 256K de contexto na plataforma, enquanto a medição de 6,3 GB publicada vale para os 131.072 tokens no MacBook Air de 16 GB. Anunciar 256K não é prometer a mesma memória da janela menor.

Em PC, o caminho é Linux x86_64 ou Arm64, ou Windows 10 e Windows 11 de 64 bits com GPU NVIDIA Turing ou mais recente, faixa que cobre T4, RTX das séries 20 a 50, A100, L4, H100, Grace Hopper e DGX Spark, com 6 GB ou mais de memória de vídeo. Suporte declarado a Turing quer dizer que a placa não precisa ser nova; também não quer dizer velocidade de placa nova.

Há rotas sem GPU NVIDIA dedicada: Execução só em CPU no Linux e no Windows, e caminho Vulkan 1.2 ou 1.3 para GPU da AMD e da Intel no Linux x86_64 e no Windows x64. O guia não promete paridade de desempenho nessas rotas. Na máquina que a Fermion mediu, o correspondente é 17,3 tokens por segundo só na CPU, marca suficiente para testar uma tarefa e desconfortável para uma sessão longa.

As faixas publicadas são de VRAM da NVIDIA, não da RAM do Mac, e cada uma entrega um alcance diferente de contexto. Nada disso é garantia em qualquer computador: depende da memória livre no momento, e memória de sistema não é VRAM. Antes de baixar, o fermion doctor é o ponto de checagem do que falta na sua máquina.

- MacOS: Apple silicon com macOS 26 ou posterior, com contexto anunciado em até 256K na plataforma.
- Linux: X86_64 ou Arm64, com rota também em CPU.
- Windows: 10 e 11 de 64 bits com NVIDIA Turing ou mais nova e 6 GB ou mais de VRAM; instalação do pacote sem CUDA Toolkit nem Visual C++ Redistributable.
- AMD e Intel: Execução via Vulkan 1.2 ou 1.3 no Linux x86_64 e no Windows x64, sem promessa de mesma velocidade.
- 6 GB de VRAM: roda com os especialistas de algumas camadas na RAM do sistema, contexto de 16K e velocidade menor; disponível a partir do fermion-research 0.3.38.
- 8 GB de VRAM: 32K de contexto com o cache de 4 bits do Fermion-KV, ou 12K em BF16.
- 16 GB de VRAM ou mais: a janela completa de 131K.
- MacBook Air de 16 GB: 131.072 tokens em cerca de 6,3 GB com o Fermion-KV no modo Compact.

Fonte: <https://www.fermionresearch.com/docs/quickstart/>

## As 164 chamadas idênticas

Um usuário relatou, na discussão oficial do modelo, que o Neutrino-2 fez 164 chamadas idênticas numa sessão com o Pi, em Swift, e não publicou o log completo. O relato é individual e sem log, o que significa que ninguém de fora pode conferi-lo: o que fica registrado é que a situação aconteceu para alguém, e que o terreno onde esse defeito custa caro é o de agentes, em que o modelo chama ferramentas em série e cada chamada repetida gasta tempo, tokens e, às vezes, escrita em arquivo.

A resposta da Fermion na mesma discussão informa que a versão 0.3.44 mitigou as repetições no servidor: o maior trecho de chamadas idênticas caiu de 142 para 4, em 20 tarefas do Terminal-Bench 2.1 com o Pi. São números de outro teste, não a reprodução da sessão relatada, então mostram direção sem provar que os loops sumiram.

Os dois fatos convivem sem se contradizer. Nos 11.689 prompts dos nove benchmarks a fabricante não registrou loop nenhum, e um benchmark não é uma sessão longa de agente com ferramentas. A repetição em raciocínio longo já foi documentada no modelo-base, o que lembra que um derivado herda defeitos junto com as capacidades. A condição prática é a de sempre com modelo autônomo: rode com supervisão, limite de tempo e passos curtos, e não deixe o agente escrever em produção sem alguém olhando.

- Relato de usuário: 164 chamadas idênticas numa sessão Swift com o Pi, sem log publicado.
- Resposta oficial na mesma discussão: Na 0.3.44, o maior trecho de chamadas idênticas caiu de 142 para 4, em 20 tarefas do Terminal-Bench 2.1 com o Pi.
- Nos 11.689 prompts dos nove benchmarks a fabricante não viu loop; isso não invalida o relato individual, porque a carga é outra.
- Repetição em raciocínio longo já foi documentada no modelo-base, o Inkling-2-Mini.

Fonte: <https://huggingface.co/FermionResearch/Neutrino-2/discussions/18>

## Fermion Community License 1.1

Licença é a parte que muita gente pula e depois paga. Pesos disponíveis para download não equivalem a licença aberta irrestrita. No Neutrino-2, os pesos, a cabeça especulativa, os tokenizadores, o software compilado que vem junto no pacote e os derivados caem sob a Fermion Community License 1.1.

O uso comercial é gratuito quando duas condições valem ao mesmo tempo: receita bruta total da organização e de suas afiliadas abaixo de US$ 1 milhão no exercício fiscal mais recente e captação total acumulada também abaixo de US$ 1 milhão, com registro comercial prévio. Pesquisa, educação e uso pessoal são gratuitos. Fora desses critérios, é preciso licenciar antes de usar o modelo em produto, serviço ou operação interna, com avaliação da empresa de até 30 dias e prazo de 60 dias quando o limite é ultrapassado durante o uso. Na prática, uma empresa que passa de US$ 1 milhão de receita ou de captação muda de categoria e precisa tratar isso como requisito de fornecedor.

Fora desse guarda-chuva ficam outras licenças: o Fermion Collider e a linha de comando fermion saem sob Apache-2.0, o mesmo Apache 2.0 do modelo-base Inkling-2-Mini, e SDKs e runtime da NVIDIA seguem acordo próprio quando entram no fluxo. A licença pede atribuição visível, salvo acordo que dispense, restringe treinar ou destilar um modelo não derivado usando estes pesos e exige revisão humana em decisões relevantes sobre pessoas. Se o seu uso envolve currículo, crédito, saúde ou qualquer julgamento sobre alguém, essa exigência é parte do contrato, não detalhe de rodapé.

- Pesos, cabeça especulativa, tokenizadores, software compilado distribuído no pacote e derivados: Fermion Community License 1.1.
- Uso comercial gratuito: Receita bruta da organização e afiliadas abaixo de US$ 1 milhão no exercício mais recente E captação acumulada abaixo de US$ 1 milhão, com registro prévio.
- Fora dos critérios: Licença comercial antes de produto, serviço ou operação interna, com avaliação de até 30 dias e prazo de 60 dias ao estourar o limite durante o uso.
- Pesquisa, educação e uso pessoal: Gratuitos.
- Fermion Collider e linha de comando fermion: Apache-2.0.
- Modelo-base Inkling-2-Mini: Apache 2.0.
- SDKs e runtime da NVIDIA: Acordo próprio, quando entram no fluxo.
- Obrigações gerais: Atribuição visível, restrição a treinar ou destilar modelo não derivado com estes pesos e revisão humana em decisões relevantes sobre pessoas.

Fonte: <https://huggingface.co/FermionResearch/Neutrino-2/raw/main/LICENSE.md>

## Documento longo: teste e confira

Imagine que você tem um manual técnico, um contrato ou um relatório que hoje vive cortado em três partes para caber na janela de contexto de um chat. A tarefa mais direta para testar o que mudou é pedir a localização de pontos específicos dentro do texto inteiro, por exemplo as cláusulas que citam prazo, os valores de multa ou os trechos que definem responsabilidade, cada um com a referência de trecho ou de página onde aparece.

É aqui que entra o número publicado: Nos testes com a janela de 131.072 tokens no MacBook Air de 16 GB, o Compact e o Balanced recuperaram 6 de 6 itens escondidos no texto. Recuperação pontual é achar o trecho pedido. Isso não valida resumo jurídico, não detecta contradição entre cláusulas e não comprova leitura de PDF digitalizado. Comparar trechos entre si é experimento seu, não resultado divulgado.

Duas práticas sustentam o teste. A primeira é reservar parte da janela para instruções, histórico e resposta, em vez de encher o contexto até a borda com o documento: com a janela inteira ocupada não sobra espaço para o raciocínio, e o orçamento de pensamento consome tokens antes da primeira linha útil. A segunda é exigir a referência de cada achado para conferir no original, porque um trecho localizado errado parece exatamente igual a um trecho localizado certo.

Por fim, a inferência do modelo roda local, o fluxo inteiro não. Se o texto vem de um PDF digitalizado, de um armazenamento em nuvem ou de uma ferramenta de extração, essa etapa pode sair do seu computador. Extraia texto de arquivo que você pode tratar aí e não envie conteúdo a ferramentas externas sem autorização. O que este teste mede é o ganho de ter o documento disponível de uma vez, com o custo de conferir cada citação.

- Escolha um documento seu que hoje precisa ser cortado para caber na janela.
- Peça localização de itens pontuais, com trecho ou página de origem.
- Reserve parte do contexto para instrução, histórico e resposta, em vez de usar a janela inteira com o texto.
- Confira cada achado no original antes de concluir algo.

Fonte: <https://www.fermionresearch.com/models/neutrino-2/>

## Cuidados

O que segue é o que precisa estar na sua cabeça antes de confiar em qualquer número desta apostila. A maior parte das medições vem da própria fabricante, no ambiente que ela descreveu, e isso não as invalida: só define até onde vão.

- Fato ou divulgação: Memória, velocidade e notas de precisão são medições da Fermion Research em máquinas e suítes definidas por ela. Trate como dado do fornecedor, não como laudo independente.
- Versão antes de tudo: O guia descreve o modelo na 0.3.45 e o PyPI traz a 0.3.46, de 28/12/2026. O requisito de 0.3.1 é o mínimo histórico do arquivo de pesos para NVIDIA, não a versão recomendada hoje.
- Não misture as duas medições: A cabeça especulativa deixa de atuar acima de 32.768 tokens, então 102,1 tokens/s e a janela de 131.072 tokens são condições diferentes, e nenhuma delas é velocidade de leitura.
- Arquivo não é RAM: 4,80 GB é o tamanho do arquivo em base decimal; a RAM medida no teste do notebook foi de 6,3 GB, somando modelo e cache.
- VRAM não é RAM de sistema: As faixas de 6 GB, 8 GB e 16 GB são de placa NVIDIA e dependem da memória livre na hora; 16 GB de RAM num PC não equivalem a 16 GB de VRAM.
- Custo de entrada: O download inicial pede disco e banda, baixa também a cabeça especulativa do repositório Neutrino-2-Draft e o Studio gera conteúdo local. A soma SHA-256 confere a cópia, não a segurança do arquivo.
- Escopo das notas: Cada benchmark mede uma habilidade, e nenhuma nota vale como qualidade geral. O recorte de densidade usa só MMLU-Pro e GPQA-Diamond, nos modelos que a Fermion selecionou.
- O que é fato e o que é hipótese: Fato é o relato de 164 chamadas idênticas e a informação oficial de que a 0.3.44 reduziu o maior trecho de 142 para 4 em 20 tarefas do Terminal-Bench 2.1; se os loops acabaram no seu fluxo é hipótese, que você testa.
- Revisão humana obrigatória: A licença exige revisão humana em decisões relevantes sobre pessoas, e a prática recomendada é supervisão, limite de tempo e passos curtos em qualquer uso agenticado.
- Privacidade: A inferência do modelo é local, o fluxo em volta pode não ser. Não mande conteúdo sensível a ferramentas de extração ou serviços externos sem autorização.
- Antes de tirar qualquer coisa da nuvem, meça na sua máquina o tempo até a primeira resposta, a RAM sobeando e a taxa de erro por conferência no original.

## Além do vídeo

- A árvore do modelo no Hugging Face coloca o Neutrino-2 como quantização do Inkling-2-Mini, que é ajuste fino do Inkling-2-Mini-Base, com 3 adapters, 4 finetunes e 11 quantizações derivados e 3 Spaces usando o modelo (https://huggingface.co/FermionResearch/Neutrino-2).
- O Neutrino-2 tem página no Hugging Face (https://huggingface.co/FermionResearch/Neutrino-2).
- A ficha do Inkling 2 Mini Base, o checkpoint de pré-treino anterior ao pós-treino, traz data de 11 de dezembro de 2026 e licença Apache 2.0 (https://thinkingmachines.ai/model-card/inkling-2-mini-base/).
- Na discussão 3 do repositório há um pedido de conversão para GGUF e de compatibilidade com llama.cpp, incluindo execução mista entre GPU e CPU, sem plano anunciado (https://huggingface.co/FermionResearch/Neutrino-2/discussions/3).
- Chat_template.jinja ocupa 9.552 B e tem SHA-256 própria, e tokenizer.json, config.json e WEIGHTS_MANIFEST.json aparecem listados como arquivos pequenos no manifesto (https://huggingface.co/FermionResearch/Neutrino-2).
- O runtime é descrito com kernels Metal 4 e CUDA, e a página do modelo marca o MATH-500 como empate com a base e HumanEval+, MGSM e BFCL como acima da base (https://www.fermionresearch.com/models/neutrino-2/).
- No anúncio, a empresa afirma superar modelos abertos de até 142 vezes o tamanho do Neutrino-2, citando Qwen4-35B em código em ambiente isolado e seguir instruções, e Nemotron-3.5 30B e Gemma 4 26B em raciocínio e matemática de competição (https://www.fermionresearch.com/research/neutrino-2/).
