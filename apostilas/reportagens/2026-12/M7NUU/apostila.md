# Rubin: 336 bilhões de transistores. Em 1947, o primeiro tinha 1

_2026-12-30 · reportagem_

A NVIDIA documentou o GPU Rubin com 336 bilhões de transistores distribuídos em dois dies de silício, e esse número muda de tamanho conforme o objeto descrito: vale por GPU, não pelo rack Vera Rubin NVL72, que reúne 72 dessas GPUs. Esta apostila parte daí para explicar o que é um transistor, como bits viram letras, fotos e vídeos, por que o nanômetro não é uma régua única e como a litografia EUV imprime padrões de circuito com luz de 13,5 nm. Depois percorre a arquitetura do Rubin (dies, SMs, Tensor Cores, HBM4, NVLink 6), o rack como unidade de compute, os seis chips da plataforma Vera Rubin e o que muda entre treinar um modelo e responder a uma pergunta. No fim você sabe ler uma ficha técnica de hardware de IA com o recorte certo, separando pico declarado de desempenho real, e tem um exercício de quatro colunas para medir o que a IA já mudou na sua semana.

## O contexto

Em 1947, um transistor montado à mão no Bell Labs. Em 2026, um único chip de IA da NVIDIA soma 336 bilhões deles. A contagem está na documentação técnica do GPU Rubin, publicada no blog de desenvolvedores da NVIDIA, e descreve uma GPU feita de dois dies de silício unificados no mesmo encapsulamento.

O primeiro detalhe que organiza toda a leitura é o objeto da contagem. Os 336 bilhões valem para uma GPU. Não valem para o rack Vera Rubin NVL72, que junta 72 dessas GPUs em um só domínio de execução. Quando uma especificação de hardware de IA diz "por chip", "por rack" e "por plataforma", ela está falando de três coisas diferentes, e misturá-las é o erro mais comum ao divulgar esses números.

No meio desse caminho está a Intel 4004, de 1971, com 2.300 transistores. Os três marcos não são equivalentes: 1947 é um dispositivo experimental com um transistor, 1971 é uma CPU inteira, hoje é uma GPU de dois dies. A comparação é de quantidade, não de velocidade, área, densidade ou eficiência energética.

O contexto comercial também importa. A NVIDIA apresenta a Vera Rubin como plataforma para inferência agêntica, aquela que roda em muitos passos de raciocínio e mantém o data center trabalhando o tempo todo, em vez de responder a um prompt isolado. É por isso que o anúncio fala de memória, interconexão e refrigeração com o mesmo destaque que fala de transistores.

Fonte: <https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/>

## O que é um transistor: chave e amplificador

Um transistor controla a passagem da corrente elétrica num circuito. Ele faz isso de duas maneiras. Como chave, deixa a corrente passar ou bloqueia. Como amplificador, usa um sinal pequeno para comandar um sinal muito maior. Toda a conversa sobre chips de IA depende de entender que essas duas funções não são a mesma máquina: uma sustenta a lógica, a outra sustenta o sinal.

A função de chave é a que aparece dentro do processador, porque é ela que materializa os uns e zeros da lógica digital. A função de amplificador é a mais antiga das duas e já aparece na primeira montagem feita em laboratório: em dezembro de 1947, no Bell Labs, John Bardeen e Walter Brattain obtiveram ação de transistor num dispositivo de contato pontual, em que a tensão aplicada a um contato modulava a corrente no outro. O princípio de origem era ganhar sinal, não apenas ligar e desligar.

Isso explica por que dizer que um transistor é só um interruptor é verdade incompleta. A comparação é útil para entender o estado ligado e desligado, mas esconde a parte que fez o dispositivo funcionar na primeira vez: a capacidade de um sinal fraco controlar um sinal forte. Um chip com 336 bilhões desses elementos é, na prática, uma multidão de chwares organizadas em funções, com circuitos de suporte que amplificam e restauram sinais o tempo todo.

Para o leitor de notícias de IA, a consequência prática é direta: contagem de transistores diz o quanto há de material lógico no pacote, não o quão rápido o chip resolve um problema. Velocidade, consumo e rendimento dependem de como esses elementos foram agrupados, do que sai do chip e para onde voltam os dados.

## Bits e bytes: a letra A como número

Na tabela ASCII, a letra A maiúscula recebe o valor 65. Num byte de oito bits, esse 65 é escrito 01000001: dois bits ligados e seis desligados. Fotos e vídeos também viram bits, cada arquivo segundo o seu formato.

O cuidado aqui é não fechar a cadeia de analogias cedo demais. "Ligado é 1, desligado é 0" explica o estado lógico, mas não significa que existam oito transistores físicos ali, dois ligados e seis desligados. Cada bit é um estado elétrico definido por circuitos, e esses circuitos usam vários transistores por bit ou por função: parte segura o valor, parte decide quando escrever, parte restaura o sinal, parte leva o dado para fora.

É por isso que a comparação entre 336 bilhões de transistores e o número de letras que um modelo processa não funciona como divisão simples. Uma letra ocupada por oito bits pode custar muitos transistores em storage, lógica de controle e caminhos de dados. A contagem de transistores mede o hardware disponível, não a quantidade de informação que ele representa.

Exemplo: Imagine um arquivo de texto e um arquivo de imagem com o mesmo número de caracteres visíveis. Os dois viram bits, mas cada um segundo o seu formato, com estruturas diferentes de compressão e metadados. A matéria-prima é a mesma; o significado depende de como os bits foram organizados.

```
01000001
```

## Nanômetro: por que a régua muda a cada geração

A escala de um chip moderno se mede em nanômetros, unidade de comprimento igual a um bilionésimo de metro. Só que a medida depende da geometria de cada transistor e do processo de cada geração, não de uma régua única. Um número em nanômetros que designa uma geração de fabricação não é a largura física de uma porta do transistor.

O caso mais confundido é o da litografia EUV, feita nos sistemas da ASML, que usa luz de 13,5 nanômetros de comprimento de onda. Esse 13,5 descreve a luz empregada para imprimir o circuito, não o tamanho de cada transistor. Dizer que um transistor mede 13,5 nanômetros é trocar a ferramenta pela peça.

Outra régua que costuma ser lida errado é a frequência de clock. Ela diz com que ritmo a lógica avança de passo em passo, não que todo transistor do chip alterna no mesmo ritmo. Boas partes de um acelerador ficam ociosas enquanto esperam dados, e a arquitetura de um chip de IA é justamente o esforço para manter occupied o maior número possível de transistores.

Ao ler um anúncio de hardware, a pergunta que resolve é simples: esse número em nanômetros é comprimento de onda, é dimensão de uma estrutura impressa ou é nome de nó de processo? As três respostas aparecem em materiais oficiais com a mesma unidade, e cada uma sustenta uma conclusão diferente.

Fonte: <https://www.asml.com/en/technology/lithography-principles/light-and-lasers>

## Litografia EUV: como a luz imprime padrões de circuito

A geração da luz ultravioleta extrema nos sistemas de litografia da ASML é um ciclo de pulsos. Um laser de CO2 dispara dois pulsos separados sobre uma gotícula de estanho em movimento rápido. O primeiro pulso achata a gotícula de estanho fundido; o segundo vaporiza essa gota até virar plasma, que emite radiação ultravioleta extrema de 13,5 nanômetros. O ciclo se repete até 50 mil vezes por segundo.

Essa radiação imprime padrões de circuito pela litografia, uma etapa entre muitas da fabricação de um chip. O laser não desenha transistor por transistor: ele grava estruturas, e outras etapas de deposição, gravação e interconexão constroem o dispositivo final. A litografia EUV é uma tecnologia exclusiva da ASML, o que a coloca como ponto único da cadeia para os processos mais avançados.

Entender esse ponto muda a leitura de qualquer notícia sobre gargalos de produção de chips de IA. Um acelerador com 336 bilhões de transistores só existe porque a máquina de luz consegue repetir o mesmo pulso de gravação dezenas de milhares de vezes por segundo, com controle de processo suficiente para que os padrões se alinhem camada após camada.

O recorte final: A ASML fabrica os sistemas de litografia EUV, e a NVIDIA desenha as suas GPUs, com produção feita por parceiros de manufatura. A cadeia que entrega um chip de IA é dividida entre quem projeta, quem imprime e quem integra, e um anúncio de produto não apaga essa divisão.

Fonte: <https://www.asml.com/en/products/euv-lithography-systems>

## O GPU Rubin: dois dies que se comportam como um

O GPU Rubin é construído a partir de dies de compute limitados pela área máxima que a litografia consegue expor de uma vez, os chamados limites de retícula. São dois dies unificados num único encapsulamento por uma interface de alta velocidade entre dies, a NVIDIA High-Bandwidth Interface, NV-HBI. É essa união que permite chamar os 336 bilhões de transistores de um só componente.

A densidade de compute vem do conjunto: 224 streaming multiprocessors, 896 Tensor Cores e uma terceira geração do Transformer Engine, que adapta a precisão numérica entre formatos. Com isso, a NVIDIA declara até 50 petaflops de desempenho de inferência em NVFP4, mantendo a acurácia. Os SMs são os blocos de processamento; os Tensor Cores são as unidades dedicadas às operações de matriz que dominam o cálculo de modelos.

Além da multiplicação de matrizes, o Rubin organiza recursos em Graphics Processor Clusters com um grande cache L2 centralizado. O GigaThread Engine coordena o trabalho, o MIG Control particiona a GPU para várias cargas simultâneas e o NV-DEC acelera decodificação. Essa parte define o rendimento real: dois chips com o mesmo número de transistores produzem resultados diferentes se o agendamento e o cache não acompanharem.

A arquitetura responde a um problema específico das cargas agênticas: o trabalho alterna entre raciocínio, geração, recuperação de informação e uso de ferramentas. Manter o compute produtivo nesse vaivém depende mais de como os blocos são alimentados do que do pico de cada bloco isolado.

Fonte: <https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/>

## Memória e comunicação: HBM4, NVLink 6 e PCIe Gen 6

O Rubin integra até 288 GB de memória HBM4, com controladores dedicados e pilhas 12-Hi, entregando até 22 TB/s de banda de pico. A HBM4 dobra a largura da interface em relação à geração anterior, e é isso que sustenta modelos de trilhões de parâmetros, janelas de contexto maiores e inferência com alta concorrência sem descarregar o KV cache para fora da GPU.

Movimento de dados dentro do chip é função do Tensor Memory Accelerator, o TMA, que lida com formatos de tensor complexos. Em modelos de mistura de especialistas, o Rubin adiciona atualização inline de descritores: em vez de reescrever o descritor na memória, o kernel mantém um descritor único para tensores de mesmo layout e sobrescreve campos como ponteiro de memória e stride direto na instrução TMA. Menos overhead de metadados significa mais tempo de GPU dedicado ao cálculo útil.

Fora do chip, três links dividem o trabalho. O NVLink 6 entrega 3.600 GB/s de banda de escala para comunicação todas-para-todas entre GPUs, via NVLink Switch. O NVLink-C2C entrega 1.800 GB/s de comunicação coerente entre CPU e GPU. E a conexão com o host é x16 PCIe Gen 6, de até 256 GB/s.

A sincronização também mudou: O recurso de counted writes organiza a sincronização das transferências NVLink iniciadas pelo próprio dispositivo, reduzindo latência em inferência distribuída. É um detalhe de baixo nível com efeito visível no usuário final, porque passos de raciocínio encadeados sofrem com a espera entre GPUs, não só com o tempo de cálculo.

Fonte: <https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/>

## Contexto longo: esparsidade, softmax e a dimensão K

Conforme a janela de contexto cresce, o modelo precisa comparar mais tokens, normalizar matrizes de pontuação maiores e aplicar esses scores aos valores que alimentam a camada seguinte. A atenção vira o caminho mais caro para aumentar tokens por segundo por usuário, e o Rubin ataca três frentes: throughput de matriz, compressão da atenção intermediária e exponenciais do softmax.

Na matriz, o Rubin dobra o throughput dos Tensor Cores por clock ao dobrar a quantidade de dados processados na dimensão K. Numa execução dividida entre muitas GPUs, cada uma recebe uma fatia pequena da saída enquanto a dimensão de redução continua grande. Dobrar o K reduz iterações do laço: uma GEMM que exige quatro iterações no Blackwell é concluída em duas no Rubin, com melhor uso dos Tensor Cores em contextos e em decode.

Na atenção, um primeiro cálculo denso de Q vezes K transposto gera as pontuações intermediárias. O Rubin pode carregar esses dados da Tensor Memory para uma forma esparsa estruturada 2:4, produzindo os valores não nulos e os metadados para usá-los, o que reduz o custo de escrita e o armazenamento das pontuações. O softmax passa a operar sobre os valores não nulos, e a multiplicação seguinte com a matriz V densa usa MMA esparso. O pipeline em volta continua esperando saída densa, então o ganho vem sem mudar a interface do modelo.

No softmax, o gargalo é matemática exponencial e redução por linha. A NVIDIA publica o avanço em forma de comparativo direto:

Os números de tabela são throughput por clock por SM, expressos em múltiplos da base do Blackwell, e valem como comparação entre gerações da própria NVIDIA. Eles não traduzem sozinhos o ganho de um modelo específico, que depende de formato, paralelismo e regime de potência.

- Blackwell: 1x em FP32 e 1x em BF16/FP16
- Blackwell Ultra: 2x em FP32 e 2x em BF16/FP16
- Rubin: 2x em FP32 e 4x em BF16/FP16

Fonte: <https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/>

## A plataforma Vera Rubin: o rack como unidade de compute

A plataforma trata o data center, e não o servidor, como unidade de compute. O carro-chefe é o rack Vera Rubin NVL72, que reúne 72 GPUs Rubin e 36 CPUs Vera num único domínio de execução, com computação, rede, refrigeração líquida e Intelligent Power Smoothing integrados. O projeto é da NVIDIA; a produção passa por parceiros de manufatura. O NVL72 funciona como um único acelerador, com topologia todas-para-todas do NVLink 6 e cálculo SHARP dentro da própria rede.

Essa ideia começou na geração anterior: O Blackwell NVL72 foi a primeira arquitetura rack-scale, tirando GPUs, CPUs e interconexões do limite do servidor tradicional e elevando o rack a unidade primária de integração. O passo seguinte é a bandeja: módulos de compute e de switch que permitem montagem até 18 vezes mais rápida e manutenção com troca a quente. Em escala de produção, a NVIDIA declara que suavização de potência, buffer local de energia e controle sensível à rede elétrica pelo Omniverse DSX permitem provisionar até 40% mais GPUs dentro do mesmo orçamento de potência e até 30% mais capacidade de GPU por megawatt.

O avanço da plataforma se apoia em três leis de escala que a NVIDIA descreve como motor do progresso em IA: pré-treino, onde o modelo aprende seu conhecimento; pós-treino, onde aprende a pensar por ajuste fino e reforço; e teste, onde o modelo raciocina gerando mais tokens na inferência. As três se compõem, e é o efeito combinado que pressiona potência, confiabilidade, segurança e velocidade de implantação ao mesmo tempo.

No software, a plataforma mantém compatibilidade retroativa completa com CUDA e traz bibliotecas CUDA-X, NeMo Framework com Megatron Core para treino em larga escala e frameworks de inferência TensorRT-LLM, vLLM, SGLang e Dynamo para serving com alto volume de comunicação. A segurança acompanha o desenho: computação confidencial de pilha completa cobre CPUs, GPUs e interconexões em escala de rack, com TEE-I/O protegendo dados em repouso, em trânsito e em uso.

- NVIDIA Vera CPU: 88 núcleos Olympus projetados pela NVIDIA, com compatibilidade total com Arm, para orquestrar dados, memória e controle
- NVIDIA Rubin GPU: Compute de IA com HBM4 e nova geração do Transformer Engine
- NVIDIA NVLink 6 switch: Malha de escala interna de sexta geração, com 3,6 TB/s de banda GPU para GPU
- NVIDIA ConnectX-9: Interface de rede de alta vazão e baixa latência na ponta, para escala externa
- NVIDIA BlueField-4: DPU em pacote de dois dies, com Grace CPU de 64 núcleos para descarga de infraestrutura e segurança, mais ConnectX-9 integrado
- NVIDIA Spectrum-6: Switch Ethernet de escala externa com óptica empacotada junto do chip
- Implantação em DGX SuperPOD: Oito sistemas DGX Vera Rubin NVL72 com escala externa Spectrum-X, orquestração Mission Control e armazenamento certificado
- Atualização de 16 de março de 2026: A plataforma passou a ter um sétimo chip, o NVIDIA Groq 3 LPX, acelerador de inferência de baixa latência

Fonte: <https://developer.nvidia.com/blog/inside-the-nvidia-rubin-platform-six-new-chips-one-ai-supercomputer/>

## Treinar é diferente de responder

Esses chips trabalham de dois modos. No treino, modelos de IA exigem milhares de chips juntos por semanas. A quantidade e o prazo mudam com o tamanho do modelo, o hardware e o método, e modelos menores rodam em poucos dispositivos. Nenhuma especificação de GPU isolada responde sozinha à pergunta de quanto treino cabe numa instalação.

Na resposta a cada pergunta, as GPUs entram em processamento paralelo, a mesma função que cumprem no cálculo científico. Aqui o que pesa é outra combinação: latência por passo baixa, alto throughput de decode, atenção eficiente em contexto longo, capacidade grande de KV cache e a possibilidade de escalar modelos em domínios de GPUs fortemente acoplados.

A diferença prática aparece no dimensionamento. Treino é uma obra: lote grande, janela longa, tolerância a interrupções planejadas. Inferência agêntica é operação contínua: cada passo depende do anterior, e a latência acumulada da cadeia é o que o usuário sente. Uma arquitetura voltada a contexto longo e a sincronização mais barata entre GPUs entrega ganho no segundo cenário mesmo quando o primeiro já está fechado.

Para quem compra capacidade ou planeja um projeto, a leitura correta é separar as cargas. A NVIDIA declara, no nível da plataforma, treino com um quarto das GPUs, dez vezes mais throughput de inferência e dez vezes menor custo por token em relação à geração anterior. São números de plataforma, obtidos no desenho de referência da própria NVIDIA, e cada um vale para a carga que ele descreve.

Fonte: <https://www.estadao.com.br/tecmundo/inteligencia-artificial/nvidia-e-ia-por-que-seus-chips-dominam-o-mercado/>

## Vera Rubin, a astrônoma por trás do nome

O nome da plataforma vem da astrônoma Vera Rubin. Nos anos 1970, ela mediu a velocidade orbital das estrelas em galáxias espirais, inclusive nas regiões mais externas. O trabalho rendeu evidência observacional forte da existência de matéria escura.

A matéria escura é inferida por efeitos gravitacionais e segue sem identificação direta. Ela não foi isolada nem observada como partícula: o que se mede é o comportamento das estrelas e do gás, que não fecha com a massa visível. Esse é o status do conhecimento, e vale registrar como fato o que foi medido e como hipótese aberta a natureza daquilo que explica a medição.

A relação entre o chip e o invisível fica como analogia. Não há nenhuma consequência técnica do nome: ele não indica que o acelerador processe matéria escura nem que a arquitetura tenha origem em pesquisa astronômica.

A analogia, porém, ensina um hábito útil. O trabalho de Vera Rubin consistiu em inferir algo que não podia ser visto a partir de medidas bem feitas de outra coisa. Ler especificação de hardware de IA exige o mesmo ceticismo produtivo: medir o efeito observado, desconfiar da explicação que ainda não foi isolada.

## Como funciona na prática

Imagine que você faz uma pergunta que exige consultar um material longo, comparar trechos, usar uma ferramenta e só então responder. Um modelo agêntico não resolve isso num único cálculo: ele encadeia passos de raciocínio, e cada passo consome contexto e produz tokens. A aposta da arquitetura Rubin é justamente tornar esse encadeamento sustentável em escala, com ganho declarado de até dez vezes mais throughput agêntico por unidade de energia em relação ao Blackwell.

Num rack, esse encadeamento depende menos do pico de um chip e mais de três coisas que aparecem na documentação. Primeiro, o contexto longo precisa caber perto do compute: até 288 GB de HBM4 por GPU e banda de até 22 TB/s evitam descarregar o KV cache para fora da GPU. Segundo, a atenção é comprimida em forma esparsa 2:4 e o softmax recebe mais throughput de exponenciais, o que reduz o trabalho na parte mais cara do cálculo. Terceiro, os passos não podem esperar a rede: NVLink 6 com 3.600 GB/s e counted writes reduzem a latência da sincronização entre GPUs.

Exemplo: Um modelo de mistura de especialistas roteia cada token por parte das redes de especialistas, e localizar e mover esses pesos é parte do custo. Com atualização inline de descritores no TMA, o kernel mantém um descritor único para tensores de mesmo layout e sobrescreve ponteiro e stride na própria instrução, em vez de reescrever metadados na memória. O resultado documentado é menos overhead de gestão de metadados e de movimento de dados, o que libera tempo de GPU para o cálculo de inferência.

A cadeia fecha no que o usuário percebe: Tokens por segundo por usuário e latência por passo. Mais transistores não viram produtividade sozinhos; o que converte densidade em resposta é a memória, a interconexão e a eficiência entre kernels.

Fonte: <https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/>

## Linha do tempo

- Dezembro de 1947: No Bell Labs, John Bardeen e Walter Brattain obtêm ação de transistor num dispositivo de contato pontual. A montagem foi manual: dois contatos de ouro bem próximos, sustentados por uma cunha sobre um pedaço de germânio de alta pureza. Um transistor só, e a função demonstrada era amplificar sinal.
- 1971: a Intel apresenta o 4004, microprocessador comercial de quatro bits, com 2.300 transistores num encapsulamento de 16 pinos. Ele fazia parte do conjunto MCS-4, concebido para uma calculadora, a Busicom.
- Anos 1970: A astrônoma Vera Rubin mede a velocidade orbital das estrelas em galáxias espirais, inclusive nas regiões mais externas, e produz evidência observacional forte de matéria escura.
- 5 de janeiro de 2026: a NVIDIA publica o detalhamento técnico da plataforma Vera Rubin, com seis novos chips e o rack NVL72 descrito como um único acelerador em escala de rack.
- 16 de março de 2026: a NVIDIA atualiza os materiais da plataforma e anuncia o sétimo chip, o acelerador de inferência de baixa latência NVIDIA Groq 3 LPX.
- 21 de julho de 2026: a NVIDIA publica o detalhamento da arquitetura do GPU Rubin, com os 336 bilhões de transistores, 224 SMs, 896 Tensor Cores e HBM4 de até 288 GB.

Fonte: <https://developer.nvidia.com/blog/inside-the-nvidia-rubin-platform-six-new-chips-one-ai-supercomputer/>

## Quem ganha e quem perde

Ganha quem opera infraestrutura com restrição de energia. As declarações da NVIDIA de provisionar até 40% mais GPUs no mesmo orçamento de potência e até 30% mais capacidade por megawatt atingem exatamente o gargalo que hoje limita a expansão de centros de dados: os projetos pararam de ser travados por chip e passaram a ser travados por watt e por resfriamento.

Ganha quem serve produtos de IA que raciocinam em muitos passos. Latência por passo e throughput de decode são o que define a experiência em agentes, e é aí que entram compressão da atenção, exponenciais mais rápidos, counted writes e a banda do NVLink 6. O ganho declarado de dez vezes menor custo por token é o argumento econômico que sustenta rodar contextos longos o ano inteiro.

Ganha também o desenvolvedor que já tem código no ecossistema CUDA, porque a plataforma mantém compatibilidade retroativa completa e já lista suporte em TensorRT-LLM, vLLM, SGLang e Dynamo, além de NeMo com Megatron Core no treino. Menos portabilidade significa menos atrito para testar a nova geração com o que já existe.

Fica em desvantagem quem ainda planeva capacidade por servidor. Quando o rack é a unidade de integração, comprar e operar unidades isoladas perde sentido econômico: a topologia todas-para-todas, o SHARP na rede e as bandejas intercambiáveis só pagam quando o conjunto é tratado como um só.

E perde quem esperava que o número gigante fosse chegar a dispositivos pessoais. Os 336 bilhões de transistores por GPU são o coração de um rack de data center desenhado pela NVIDIA e produzido por parceiros de manufatura. A comparação com 1947 e 1971 serve para dar escala histórica, não para prometer o próximo aparelho na sua mesa.

Fonte: <https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/>

## O que ainda não se sabe

Há quatro tipos de erro recorrente ao ler esses anúncios: trocar o objeto da contagem, tratar pico declarado como desempenho médio, comparar gerações diferentes pelo critério errado e transformar analogia em fato. Cada item abaixo existe para bloquear um deles.

- Os 336 bilhões de transistores valem por GPU, que reúne dois dies. Não atribuía o número ao rack Vera Rubin NVL72, que junta 72 GPUs.
- O valor de 13,5 nanômetros é o comprimento de onda da luz usada na litografia EUV, não a dimensão de cada transistor. A medida do transistor depende da geometria e do processo de cada geração.
- A litografia é uma etapa entre muitas da fabricação: o laser não desenha transistor por transistor.
- Os números da NVIDIA vêm prefixados de até e são declarados pela empresa, incluindo o comparativo de dez vezes mais throughput agêntico por unidade de energia, obtido em carga interna de MoE de 2 trilhões de parâmetros. Não garantem o mesmo ganho em qualquer modelo, framework, formato numérico ou regime de potência.
- A comparação 1947, 1971 e Rubin é de quantidade de transistores, não de velocidade, área, densidade ou eficiência energética. Os três objetos também não são equivalentes: um dispositivo experimental, uma CPU completa e uma GPU de dois dies.
- Frequência de clock não significa que todo transistor alterna no mesmo ritmo.
- É comparação de escala, não contagem de aparelhos entregues a alguém.
- Bit não é transistor: 01000001 para a letra A maiúscula, valor 65, descreve oito estados lógicos, e os circuitos que os mantêm usam vários transistores por bit ou por função.
- Uma CPU programável não é um computador completo: o Intel 4004 pedia memória e componentes de suporte, e a contagem de transistores não começou nele, porque circuitos integrados já existiam antes.
- Matéria escura é inferida por efeitos gravitacionais e segue sem identificação direta. A ligação entre o nome do chip e o invisível é analogia, não propriedade técnica.
- A NVIDIA desenha a plataforma e a produção passa por parceiros de manufatura; a ASML é a fabricante dos sistemas de litografia EUV. Um anúncio de produto não concentra a cadeia inteira numa empresa só.
- Treino exige milhares de chips juntos por semanas, mas a quantidade e o prazo mudam com o tamanho do modelo, o hardware e o método, e modelos menores rodam em poucos dispositivos. O número não é uma constante da indústria.

## O que você pode fazer

A escala de 1947 para hoje só vira decisão prática quando você mede o que a IA já mudou no seu trabalho. O exercício abaixo leva dez minutos por tarefa e produz a base para escolher a próxima automação.

1. Escolha três tarefas que você já faz com IA e escreva o nome de cada uma em uma linha da sua planilha. Resultado esperado: três linhas nomeadas, sem categoria vaga.
2. Anote, para cada tarefa, quantas vezes ela aparecia antes de você usar IA e quanto tempo consumia. Resultado esperado: uma linha de base com frequência e tempo, que depois você poderá comparar.
3. Registre quanto custa agora a mesma tarefa, no seu tempo e no dos colegas que a recebem. Resultado esperado: o novo custo por ocorrência, na mesma unidade usada na linha de base.
4. Conte quantos erros ficam depois da sua revisão em cada tarefa. Resultado esperado: um número de retrabalho por tarefa, que é o que separa automação útil de automação cara.
5. Compare as colunas e decida qual das três tarefas recebe a próxima automação, começando pela que tinha mais frequência, mais tempo e menos erro residual. Resultado esperado: uma ordem de prioridade escrita, em vez de escolha por impulso.
6. Abra a documentação técnica do GPU Rubin e a página do produto do rack e identifique, na tela, o que é número por GPU e o que é número de rack. Resultado esperado: você consegue dizer, sem hesitar, de onde vêm os 336 bilhões e quais são os 72 GPUs e as 36 CPUs do NVL72.
7. Refaça a sua planilha em uma semana, com as mesmas tarefas. Resultado esperado: volume de trabalho e erro residual em duas leituras consecutivas, o que mostra se a mudança foi real ou novidade.

Fonte: <https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/>

## Glossário

- Transistor: Elemento que controla a passagem da corrente num circuito, funcionando como chave e como amplificador.
- Chave: Modo do transistor que deixa a corrente passar ou bloqueia, sustentando a lógica de uns e zeros.
- Amplificador: Modo do transistor que usa um sinal pequeno para comandar um sinal muito maior; foi a função do primeiro dispositivo de 1947.
- Bit: Estado elétrico definido por circuitos, lido como 1 ou 0. Não corresponde a um transistor único.
- Byte: Conjunto de 8 bits. Na tabela ASCII, a letra A maiúscula é o valor 65, escrito 01000001.
- Nanômetro: Unidade de comprimento igual a um bilionésimo de metro, usada para descrever escala de circuitos e comprimento de onda da litografia.
- Litografia EUV: Gravação de padrões de circuito usando luz ultravioleta extrema de 13,5 nm de comprimento de onda, nos sistemas da ASML.
- Die: Fatia de silício com circuitos. O GPU Rubin reúne dois dies no mesmo encapsulamento.
- NV-HBI: Interface de alta velocidade entre os dois dies do GPU Rubin, que os unifica num único componente.
- Limite de retícula: Restrição de área que a litografia consegue expor de uma vez, que motivou dividir o compute em dois dies.
- Streaming multiprocessor (SM): Bloco de processamento do GPU; o Rubin tem 224.
- Tensor Core: Unidade do GPU dedicada a operações de matriz; o Rubin tem 896.
- Transformer Engine: Circuito que ajusta a precisão numérica conforme o formato; a terceira geração entrega até 50 petaflops em NVFP4.
- HBM4: Memória de alta largura de banda empilhada; até 288 GB e 22 TB/s por GPU Rubin, em pilhas 12-Hi.
- NVLink 6: Malha de escala entre GPUs do rack, com 3.600 GB/s por GPU para comunicação todas-para-todas.
- NVLink-C2C: Link coerente entre CPU e GPU, com 1.800 GB/s.
- KV cache: Memória das chaves e valores já calculados ao longo de um contexto longo; cabe na GPU quando a banda e a capacidade acompanham.
- MoE: Mistura de especialistas, arquitetura que roteia cada token por parte das redes de especialistas.
- GEMM: Multiplicação geral de matrizes, base do cálculo dos modelos; a dimensão K é o eixo de redução.
- Softmax: Etapa da atenção que transforma pontuações em pesos, dependente de exponenciais e de reduções por linha.
- Esparsidade 2:4: formato que mantém dois valores de cada quatro, com metadados que recuperam a posição de cada um.
- TMA: Tensor Memory Accelerator, hardware de movimento de dados que no Rubin aceita atualização inline de descritores.
- Rack-scale: Arquitetura em que o rack inteiro opera como um único domínio de execução, iniciada no Blackwell NVL72.
- Inferência agêntica: Trabalho de IA que raciocina em vários passos, usa ferramentas e verifica resultados intermediários antes de responder.
- DPU: Processador dedicado à infraestrutura; o BlueField-4 reúne um Grace CPU de 64 núcleos e um ConnectX-9.
- Co-packaged optics: Óptica montada junto do switch Ethernet, usada no Spectrum-6 para eficiência e confiabilidade.
- Confidential Computing com TEE-I/O: Proteção de dados em repouso, em trânsito e em uso, inclusive nas entradas e saídas do dispositivo.
- CUDA: Plataforma de software da NVIDIA, com compatibilidade retroativa completa na Vera Rubin.

## Para onde ir depois

- Leia a documentação técnica da arquitetura do GPU Rubin para conferir transistores, SMs, Tensor Cores, Transformer Engine e memória: https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/
- Leia o detalhamento da plataforma Vera Rubin, que explica o rack, os seis chips, o software e a operação em escala de AI factory: https://developer.nvidia.com/blog/inside-the-nvidia-rubin-platform-six-new-chips-one-ai-supercomputer/
- Compare a especificação do produto na página oficial do rack Vera Rubin NVL72, com 72 GPUs Rubin e 36 CPUs Vera: https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/
- Consulte a página das GPUs Rubin e da plataforma no site de data center da NVIDIA: https://www.nvidia.com/en-us/data-center/technologies/rubin/
- Entenda a fonte da luz usada na litografia EUV, com pulsos de laser sobre gotículas de estanho até 50 mil vezes por segundo: https://www.asml.com/en/products/euv-lithography-systems
- Aprofunde o papel da luz e dos lasers nos princípios da litografia: https://www.asml.com/en/technology/lithography-principles/light-and-lasers
- Leia a explicação de por que os chips da NVIDIA pesam tanto no avanço da IA, do treino à resposta de cada pergunta: https://www.estadao.com.br/tecmundo/inteligencia-artificial/nvidia-e-ia-por-que-seus-chips-dominam-o-mercado/
- Pratique o exercício de quatro colunas por uma semana: frequência anterior, tempo consumido, custo atual e erros depois da sua revisão.
- Ao encontrar um número novo de hardware, escreva ao lado dele o objeto medido: chip, die, rack ou plataforma. Se a fonte não diz, trate o número como incompleto.

## Além do vídeo

- Para dar ideia da escala: Um transistor é mais estreito que um vírus da gripe, e mais de mil deles caberiam lado a lado na espessura de um fio de cabelo.
- Na mesma escala de comparações, o plasma de estanho ficaria cerca de 40 vezes mais quente que a superfície do Sol.
- Na comparação entre os dois marcos da litografia moderna, a contagem atual de transistores seria cerca de 146 milhões de vezes a do Intel 4004.
- Afirmativa do material de que um transistor pode ligar e desligar bilhões de vezes por segundo, sem vinculação a um modelo específico de chip.
- Descrição do primeiro processador comercial como do tamanho de uma unha.
- Enquadramento original em formato de curiosidade curta, com chamadas de legenda, que não cabe numa apostila.
