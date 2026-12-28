# 4.157 palavras viraram mais de 375 mil linhas

_2026-12-27 · noticia_

A OpenAI lançou o OpenAI Voyager, um programa que dá a um grupo pequeno de empresas e centros de pesquisa acesso a capacidades de IA que ainda não chegaram ao uso geral, e o primeiro modelo do programa é o GPT-Ada. Além do software, a empresa mostrou resultados em chip design, otimização de kernels de GPU, mundos 3D e jogos, robótica, engenharia física e previsão. Nesta apostila você entende o que é o Voyager, quem participa, como funciona o método de restrições que gerou o motor de JavaScript, quais são os números de cada frente com o que eles significam e o que ainda não se sabe sobre eles. No fim, você sabe o que fazer hoje para tentar o mesmo método no seu próprio trabalho e o que conferir antes de confiar em qualquer um desses números.

## O fato: a OpenAI cria o Voyager e apresenta o GPT-Ada

Em 21 de dezembro de 2026, a OpenAI anunciou o OpenAI Voyager, um programa novo que coloca empresas e centros de pesquisa perto do que ainda está dentro do laboratório. A ideia é dar a um grupo pequeno de parceiros acesso a capacidades de IA emergentes e trabalhar junto com eles para desenvolver capacidades inteiramente novas, incluindo algumas que podem ser exclusivas de cada parceria.

O primeiro modelo disponibilizado pelo programa é o GPT-Ada. A empresa diz que ainda está explorando as capacidades dele e que o que está sendo compartilhado são resultados iniciais (early results) do uso próprio e dos parceiros. O nome do modelo vem de Ada Lovelace, matemática do século 19 que imaginou que uma máquina feita para fazer aritmética pudesse um dia compor música.

Dentro da própria OpenAI, a empresa afirma que o GPT-Ada melhorou software já muito otimizado, com ganhos que excedem o que ela esperaria de uma nova geração de hardware, e que permitiu a uma pessoa construir pedaços de software muito maiores do que nunca, como um único engenheiro que, em dois dias, construiu um motor de JavaScript usado internamente e sendo preparado para produção.

Fonte: <https://openai.com/index/voyager>

## Quem está no programa e por que a lista importa

A OpenAI começa com um grupo pequeno de parceiros. Na página oficial aparecem AMD, Shopify, Higgsfield, Epic Games e Diode Computers como parceiros destacados, além da equipe do filme CRITTERZ e da Mazda. Mas nem toda frente vem desses contextos: o chip, o kernel, a robótica, a previsão e o motor de JavaScript vêm de testes da própria OpenAI; o jogo, de uma equipe da OpenAI com a do CRITTERZ; a placa, com a Diode, e a aerodinâmica, com a Mazda.

O programa se apoia no princípio de implantação iterativa: o que se aprende nas parcerias ajuda a avançar os modelos que a OpenAI disponibiliza para todos. Em alguns casos os parceiros usam os modelos diretamente; em outros, os pesquisadores da OpenAI fazem experimentos em nome deles com modelos ainda em desenvolvimento.

A empresa também declara que trabalha capacidades que podem ser únicas para cada parceria e que pretende levar muitas dessas capacidades aos modelos de uso geral no futuro.

- AMD: Parceira de design de chip, com resultados de otimização de kernel medidos em placas Instinct MI355X.
- Shopify: Empresa que testou o modelo nos próprios problemas de engenharia.
- Higgsfield: Casa de produto com um benchmark novo de código para vídeo, no qual o GPT-Ada estabeleceu novo recorde.
- Epic Games: Dona do Unreal Engine, motor usado no jogo feito com a equipe do filme CRITTERZ.
- Diode Computers: Criadora do PCB Gym, benchmark de posicionamento e rota de trilhas em placas.
- Equipe do filme CRITTERZ: Estúdio por trás do filme animado que virou ilha jogável.
- Mazda: Montadora que aparece no caso de arrasto simulado do CX-5.

Fonte: <https://openai.com/index/voyager>

## O que é o Voyager, em conceitos: programa de acesso a parceiros

Um programa como o Voyager existe porque capacidade de IA hoje não chega ao mercado de uma vez só. Em vez de esperar o lançamento de um produto para todos, o laboratório libera capacidades para um punhado de organizações que têm um problema concreto e engenharia para acompanhá-lo. A contrapartida é que os resultados saem de ambientes específicos, e não de um produto fechado que qualquer pessoa possa repetir.

O anúncio lista as áreas em que o programa pode gerar mudanças: chip design, otimização de kernel, engenharia de software, animação e desenvolvimento de jogos, robótica, engenharia física, previsão e pesquisa quantitativa, cosmologia e física de partículas. Nas páginas do programa, cada uma dessas frentes tem um exemplo com número.

Para quem lê, a consequência prática é simples: quando alguém apresenta um resultado do Voyager, a pergunta certa é "em qual frente, com qual modelo e em qual ambiente isso foi medido", além de "quanto foi". A seguir, cada frente vem com o número e o recorte dele.

Fonte: <https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596>

## O caso central: um motor de JavaScript escrito em dois dias

O resultado de engenharia de software que mais impressiona no anúncio é o do motor de JavaScript. Um engenheiro do time do Codex usou o GPT-Ada para construir um motor sob as necessidades de segurança e infraestrutura da OpenAI em dois dias. A OpenAI descreve o projeto como um exemplo do modelo trabalhar bem em projetos ambiciosos, de várias etapas e com vários agentes, como infraestrutura de baixo nível e migrações: em vez de montar um time de especialistas para supervisionar a saída incremental de agentes cuidadosamente comandados, o modelo entregou a primeira versão de um projeto profundamente complexo conforme a especificação, com orientação mínima.

O que o time notou, segundo a empresa, foi a capacidade dos agentes de tomar decisões de arquitetura sustentáveis à medida que o software mudava: eles construíram o sistema do zero sem erosão arquitetural nem camadas frágeis de código. A propriedade, diz a OpenAI, não tinha sido observada nesse grau em modelos anteriores. O motor recebeu o nome jillclimb.

Vale entender o que é um motor de JavaScript antes de ler os números. É o software que executa os scripts de uma página: recebe o código escrito em JavaScript e o traduz em instruções que a máquina de verdade entende, cuidando de memória, tipagem e interpretação. É uma peça de infraestrutura de baixíssimo nível, cheia de detalhes de especificação, e por isso traditionally obra de time grande e de anos.

Fonte: <https://openai.com/index/voyager>

## Por que a OpenAI quis um motor próprio

Havia uma razão de produto, não curiosidade. Nos produtos da empresa, os modelos escrevem JavaScript para chamar ferramentas. Isso é chamado de Programmatic Tool Calling, ou Code Mode. A OpenAI oferece isso desde março, e é o padrão (default) dos modelos da empresa desde o GPT-5.6.

O problema aparece quando os programas demoram a terminar. A implementação atual tem limitações em programas de longa duração e exigiu investimento significativo em segurança da infraestrutura. O motor hoje usado não suporta salvar e restaurar em momentos arbitrários. Isso pesa porque é comum o modelo usar JavaScript para esperar alguma operação: na infraestrutura da OpenAI, hoje existem cerca de 100 programas esperando para cada programa executando ativamente.

Sem salvar e restaurar, os produtos dependem de cada instância de JavaScript ser fácil de reconstruir caso o modelo estivesse esperando algo quando a instância for descartada em manutenção. Some a isso o fato de a empresa continuar encontrando vulnerabilidades relevantes no motor V8, o motor do Chrome, quando aplica seus modelos de fronteira para red teaming, mesmo com o compilador just-in-time desligado. A OpenAI atribui parte disso à complexidade massiva das especificações de JavaScript e à implementação não segura em memória do motor usado, e mitig com escaneamento proativo e contínuo e várias camadas de sandboxing, do isolamento de memória dentro do processo até isolamento completo de hypervisor e rede.

Fonte: <https://openai.com/index/voyager>

## Os dois objetivos do engenheiro e o que sobrou de cada um

Um dos engenheiros tinha dois objetivos principais que as opções existentes não suportavam. O primeiro era execução segura dentro do processo, para reduzir o custo da proteção contra JavaScript malicioso. O segundo era snapshots versionados de forma granular do estado em tempo de execução em pontos de pausa arbitrários, para não precisar regenerar o código.

A execução segura dentro do processo era um dos objetivos. O outro, o snapshot: uma foto do estado da máquina em qualquer ponto de pausa. Quem não suporta salvar e restaurar em momentos arbitrários é o motor que a empresa usa hoje.

Exemplo: Imagine um programa que precisa aguardar uma resposta externa por vários minutos. Com snapshot, ele guarda o estado exato e volta dali depois, sem recomeçar. Sem snapshot, cada descarte em manutenção obriga o modelo a reconstruir a instância do zero, o que custa tempo e código.

- Objetivo: Execução segura dentro do processo, que barateia a proteção contra JavaScript malicioso.
- Objetivo: Snapshots granulares do estado do runtime em pontos de pausa arbitrários.
- Limitação declarada do motor em uso hoje: não salva nem restaura a qualquer momento.

Fonte: <https://openai.com/index/voyager>

## Os números do motor de JavaScript, e o que cada um significa

A conta impressiona pela desproporção entre o que foi pedido e o que foi entregue. O engenheiro escreveu 2.130 palavras, distribuídas em 88 mensagens, para levar o motor a uma taxa de aprovação acima de 98% nos testes de JavaScript que ele mesmo escolheu. Somando todas as saídas descritas no anúncio, o total chega a 4.157 palavras em 178 mensagens.

Em dois dias, uma frota de cerca de 70 agentes GPT-Ada trabalhando ao mesmo tempo acumulou mais de 3.000 horas-agente para construir o jillclimb. Em média, o projeto usava cerca de 270 CPUs e mais de 1 TiB de RAM por vez, o equivalente a aproximadamente mil gigabytes. No acumulado, os trabalhadores usaram mais de 12.000 horas de vCPU e quase 50.000 horas de RAM em GiB.

A curva de conformidade subiu ao longo dos dois dias: 8% em 57 minutos, 41% em 2,5 horas, 59% em 3 horas, 97% em 9,5 horas, 98% em 45,5 horas e 100% no final, marca que inclui trabalho de vários modelos. Em 45,5 horas ainda faltavam 2% dos testes, entre eles o Uppercase.js, que reconhece letras maiúsculas como o A e o Ω, a letra grega omega. É regra de caractere, não mistério de arquitetura: o motor ficou muito pronto.

Antes de repetir um número, confira qual recorte ele descreve.

- 2.130 palavras em 88 mensagens: a instrução do engenheiro para levar o motor a mais de 98%.
- 4.157 palavras em 178 mensagens: o total de instrução para todas as saídas descritas no anúncio.
- Cerca de 70 agentes GPT-Ada trabalhando ao mesmo tempo, por dois dias.
- Mais de 3.000 horas-agente acumuladas no projeto.
- Cerca de 270 CPUs e mais de 1 TiB de RAM em uso por vez.
- Mais de 12.000 horas de vCPU e quase 50.000 horas de RAM em GiB no total acumulado.
- Acima de 98% de conformidade nos testes escolhidos pelo engenheiro; 2% dos testes ficaram de fora, incluindo Uppercase.js.
- Curva de aprovação em cinco pontos: 8% em 57 minutos, 41% em 2,5h, 59% em 3h, 97% em 9,5h e 98% em 45,5h.

Fonte: <https://openai.com/index/voyager>

## O método: ele deu restrições, não passo a passo

Daí vem a desproporção: O método mudou. O engenheiro definiu o desenho inicial, escolheu os testes que valeriam e impôs uma trava de linguagem: o motor só podia usar Rust seguro, sem biblioteca padrão e sem dependência externa. Rust é a linguagem que, por projeto, não deixa o programa bagunçar a memória, o que fecha muito furo de segurança. Com essa trava, o caminho entre a largada e a chegou ficou com os agentes: eles dividiram o trabalho, construíram o motor e rodaram os testes, com orientação apenas esporádica do engenheiro.

A OpenAI resume assim: A capacidade de julgamento arquitetural do modelo permitiu fornecer um conjunto de restrições e um objetivo, e os agentes fizeram o trabalho. O gargalo deixa de ser o tamanho do time e passa a ser a clareza das restrições escritas.

Exemplo: Em vez de escrever 'faça o parser de tal forma, depois a função X', escreva 'a linguagem é só Rust seguro, sem stdlib, sem dependência externa; estes são os testes que valem; o alvo é passar neles'. A primeira frase define o espaço de soluções e a segunda define quando está pronto. O que fica de fora é exatamente o que os agentes precisam decidir sozinhos, e é ali que o julgamento arquitetural aparece.

- Defina o desenho inicial antes de pedir execução.
- Escolha os testes que valem: Eles são a régua do projeto, não um detalhe.
- Imponha travas duras de linguagem e de dependência, como Rust seguro sem biblioteca padrão nem dependência externa.
- Escreva o alvo final, para que exista um critério de pronto verificável.
- Acompanhe a arquitetura de longe, em vez de comandar cada passo.

Fonte: <https://openai.com/index/voyager>

## Chip design: um core RISC-V de 64 bits desenhado do zero

A OpenAI considera o design de chips um dos fatores mais importantes para tornar sistemas de IA mais rápidos e eficientes, e lembra trabalhos anteriores em que os modelos ajudaram a melhorar o Jalapeño, o primeiro chip de inferência personalizado da empresa, além dos designs de GPU e CPU flagship da AMD. Com o GPT-Ada, a empresa diz ter chegado a um ponto de inflexão na capacidade de projetar chips mais complexos do zero.

O teste foi assim: Em vez de pedir um core RISC-V de 32 bits relativamente simples, como em avaliações anteriores, a empresa deu uma especificação escrita e pediu um core RISC-V de 64 bits de alto desempenho, out-of-order, desenhado do zero. O objetivo era superar um core de referência RISC-V out-of-order respeitando um limite fixo de área de chip. O core tinha de executar corretamente o conjunto de instruções padrão RISC-V RV64GC e seguir as regras de como os dados são compartilhados no sistema. A microarquitetura ficou a critério do modelo, que escreveu o código em register-transfer level (RTL) para implementá-la.

Todo o processo usou ferramentas de automação de design eletrônico (EDA) para verificar os designs e estimar desempenho. Para conferir se cada core funcionava como pretendido, a empresa comparou o comportamento em simulação com o Spike, simulador de referência de RISC-V. No esforço máximo de raciocínio, 90% dos designs do modelo cumpriram os três critérios e superaram o core de referência em todos os workloads reservados. Em simulação, o core projetado dá boot no Linux e passa num teste de memória.

O throughput é estimado, e é importante ler isso direto: a empresa multiplicou o número de instruções que cada design completava por ciclo de relógio em simulação pela velocidade máxima de clock estimada. A média de throughput estimado foi calculada só sobre os designs aprovados, e a ponderação por tokens usou apenas as tentativas com dados de uso disponíveis. Ou seja: 5,0× estima as instruções por segundo de um conjunto de designs que passaram, sem medir um chip fabricado.

- 90% dos designs do GPT-Ada, no esforço máximo de raciocínio, cumpriram os três critérios e superaram o core de referência em todos os workloads reservados.
- Throughput estimado médio dos designs aprovados: 5,0× o do core RISC-V de referência.
- GPT-6.3 Astra: Média de 2,1× nos designs aprovados.
- GPT-6.2 Astra: Média de 1,6× nos designs aprovados.
- Verificação: Comportamento em simulação comparado ao Spike, simulador de referência de RISC-V.
- Em simulação, o core projetado pelo GPT-Ada dá boot no Linux e passa num teste de memória.

Fonte: <https://openai.com/index/voyager>

## GDPx: 37,1 contra 15,6, com uma aresta na comparação

![Na porção de chip design do GDPx, o GPT-Ada marcou 37,1 contra 15,6 do Claude Fable 5.2](figuras/10-gdpx-37-1-contra-15-6-com-uma-aresta-na-.png)

_Na porção de chip design do GDPx, o GPT-Ada marcou 37,1 contra 15,6 do Claude Fable 5.2_

Além do teste próprio, a OpenAI avaliou o modelo na porção de chip design do GDPx, um benchmark desenvolvido pela SemiAnalysis. Ele mede se a IA consegue identificar falhas de projeto, melhorar desempenho dentro de limites apertados de consumo de energia e área de chip, e otimizar o layout físico do chip. O GPT-Ada marcou 37,1 em persistent mode, o modo de trabalho longo do agente, mais que o dobro dos 15,6 do Claude Fable 5.2.

A comparação tem uma aresta que precisa ficar explícita: GPT-Ada e GPT-6.3 Astra usaram Persistent mode, enquanto Claude Fable 5.2 e GPT-6.2 Astra usaram Max reasoning. São modos de trabalho diferentes, então 37,1 contra 15,6 não é uma corrida nas mesmas condições. O que a empresa conclui é mais modesto: os resultados sugerem que a IA pode assumir tarefas de complexidade crescente ao longo do processo de desenvolvimento de chip, de desenhar circuitos a verificar que funcionam como pretendido.

- GPT-Ada: 37,1 na porção de chip design do GDPx, em persistent mode.
- Claude Fable 5.2: 15,6, mais que o dobro abaixo.
- Recorte dos modos: GPT-Ada e GPT-6.3 Astra em Persistent mode; Claude Fable 5.2 e GPT-6.2 Astra em Max reasoning.
- O que o benchmark mede: Achar falha de projeto, ganhar desempenho sob limites rígidos de energia e área e otimizar o layout físico.

Fonte: <https://openai.com/index/voyager>

## Kernels de GPU: de US$ 100 milhões a US$ 28 milhões

Kernel, aqui, é o trecho de código que faz a conta pesada na placa de vídeo, não o miolo do sistema operacional. Otimizar esses kernels melhora bastante o desempenho do hardware que já existe, permitindo fazer mais trabalho com os mesmos recursos. A OpenAI lembra que, alguns meses antes, documentou como o GPT-5.6 Sol ajudou a melhorar o software dos serviços de inferência da empresa. Desde então, diz a empresa, o GPT-Ada entregou ganhos de desempenho significativamente maiores com muito menos orientação dos engenheiros.

Um exemplo interno: Um time de agentes usando GPT-Ada aumentou o throughput do GPT-6.3 Astra no Codex em mais de 30% com latência comparável. Para testar até onde o modelo acelera uma base já forte, a empresa aplicou seu fluxo de trabalho ao Kimi K3.1-Pro, modelo da Moonshot AI, em NVIDIA GB300 NVL72 (72 GPUs por rack) e AMD Instinct MI355X (8 GPUs por servidor), usando o benchmark AgentX 1.0 para comparar o código do modelo com as implementações públicas mais eficientes do Kimi K3.1-Pro.

Em cada plataforma, um engenheiro da OpenAI deu ao Codex acesso às GPUs junto com um prompt simples para acelerar o código existente preservando a qualidade do modelo. O modelo então coordenou um time de agentes para rodar experimentos em paralelo, reescrevendo kernels de GPU e mudando como eles são agendados entre as GPUs.

Os benchmarks da OpenAI, validados pela SemiAnalysis, sugerem que o software escrito pelo GPT-Ada pode reduzir uma conta de hardware de US$ 100 milhões para até US$ 28 milhões pelo mesmo tráfego, dependendo da velocidade de geração-alvo. Nas GPUs AMD, o código MI355x escrito pelo modelo supera, por dólar, a melhor implementação pública externa do KK3.1Pro em GB300 NVL72. Nas GPUs Nvidia o resultado se repetiu: o código GB300 NVL72 escrito pelo modelo supera, por dólar, a melhor implementação pública externa do KK3.1Pro em Vera Rubin NVL72, em velocidades de inferência maiores que 300 tokens por segundo por usuário. A empresa já treina os modelos de próxima geração para escrever kernels para a plataforma MI455X da AMD e a Vera Rubin da Nvidia.

- Mais de 30% de aumento no throughput do GPT-6.3 Astra no Codex, com latência comparável, por um time de agentes usando GPT-Ada.
- Plataformas testadas: NVIDIA GB300 NVL72 (72 GPUs por rack) e AMD Instinct MI355X (8 GPUs por servidor).
- Benchmark usado: AgentX 1.0, comparando o código do modelo com as implementações públicas mais eficientes do Kimi K3.1-Pro.
- De US$ 100 milhões para até US$ 28 milhões de conta de hardware pelo mesmo tráfego, dependendo da velocidade de geração-alvo.
- AMD: Código MI355x do modelo supera, por dólar, a melhor implementação pública externa do KK3.1Pro em GB300 NVL72.
- Nvidia: Código GB300 NVL72 do modelo supera, por dólar, a melhor implementação pública externa do KK3.1Pro em Vera Rubin NVL72, acima de 300 tokens por segundo por usuário.
- Próximo passo da empresa: Treinar os próximos modelos para escrever kernels para AMD MI455X e Nvidia Vera Rubin.

Fonte: <https://openai.com/index/voyager>

## Mundos 3D e jogos: da descrição escrita ao jogo jogável

Na parte criativa, os modelos do programa criam mundos 3D progressivamente mais realistas e totalmente editáveis, assumindo parte do trabalho de construção e dando ao artista controle preciso sobre aparência, movimento e som. Para ilustrar, um modelo candidato do Voyager partiu de uma descrição escrita e construiu uma cena de carro de rally em estrada molhada de floresta no Blender, o programa aberto de modelagem 3D.

Para acertar o tremor da câmera, o modelo escreveu uma simulação de física que confere o piso sob cada pneu 480 vezes por segundo. Cada lombada comprime a suspensão, balança o motorista no assento e manda vibrações pelo suporte da câmera. O modelo capturou também o céu refletido nas poças da estrada e o modo como os reflexos das árvores que passam se deslocam pelo viseira do motorista a cada giro de cabeça. As 12 faixas de áudio foram geradas inteiramente em código, e o som da chuva no para-brisa vem das mesmas gotas que o limpador afasta. Como a cena por baixo é totalmente editável, um animador pode mudar o clima lá fora sem mexer no resto.

Esse detalhe de editabilidade é o que separa esse tipo de resultado de um clipe que só se aceita ou regenera: dá para inspecionar o que foi construído, mudar uma parte e manter o resto. É o que abre fluxo de trabalho para quem não tem uma grande equipe de produção.

Na ponta produtiva, ao longo de um sprint curto, um time pequeno da OpenAI trabalhando com a equipe do CRITTERZ, estúdio por trás do filme animado, usou o GPT-Ada para transformar a CRITTERZ Island em um jogo jogável no Unreal Engine, um dos motores de jogo mais usados no mercado. O modelo construiu todos os personagens, animações, ambiente e mecânicas de jogo, para que os desenvolvedores pudessem testar mais ideias e focar nas tarefas criativas. No vídeo de demonstração, tudo foi gerado pelo modelo, exceto a música. O jogo está disponível para download em Mac e Windows.

- Cena do carro de rally: Descrição escrita virando cena no Blender, com simulação de física escrita pelo modelo.
- A física confere o piso sob cada pneu 480 vezes por segundo.
- As 12 faixas de áudio foram geradas inteiramente em código.
- A cena é totalmente editável: Dá para trocar o clima sem alterar o restante.
- CRITTERZ Island virou jogo no Unreal Engine, com personagens, animações, ambiente e mecânicas feitos pelo modelo.
- No demo, tudo foi gerado pelo modelo, exceto a música.
- O GPT-Ada estabeleceu um novo recorde no benchmark novo de código para vídeo da Higgsfield.

Fonte: <https://openai.com/index/voyager>

## Robótica: um robô que melhora com correção de um pesquisador

A OpenAI diz que, há décadas, um dos desafios mais duros da robótica foi a troca entre desempenho e generalidade, e que vê um salto de etapa na capacidade de superá-la. As avaliações internas de robótica medem o quão bem um único modelo executa uma variedade de tarefas comuns em casas e fábricas. Os testes internos comparam modelos no controle de um robô nas mesmas 50 tarefas, de abrir um cadeado com chave a separar blocos numa esteira em movimento. O GPT-Ada superou modelos anteriores da OpenAI tanto no mundo real quanto em simulação.

A empresa se disse especialmente surpresa com o quão bem o modelo lida com tarefas e objetos que nunca encontrou durante o treino, e com o fato de que, à medida que o leque de tarefas cresceu, ele também ficou mais rápido e mais proficiente em tarefas individuais. Em um experimento, o modelo foi pedido para operar um robô a abrir uma impressora 3D, retirar um vase recém-impresso e fechar a porta. Ao levantar o vase, o modelo notou que ele estava torto, levantou a mão livre do robô para conseguir uma vista lateral pela câmera no pulso e usou essa vista para guiar a outra mão enquanto endireitava o vase e o apoiava ao lado da impressora.

O outro lado é a resposta a feedback. Um pesquisador ajudou um robô a praticar a Dança da Fada do Açúcar de Tchaikovsky, dando feedback como um professor de piano daria a um aluno. Entre as tomadas, o modelo testava movimentos diferentes de mão em simulação antes de tentar no piano. Em um trecho, o robô passou de errar 12 de 59 notas para tocar todas as 59 corretamente em menos de 20 minutos.

A OpenAI também abre o programa para organizações que constroem ou usam robôs, incluindo o uso da sua API de robótica em tempo real para controlar robôs ao encontrarem objetos ou situações desconhecidas. E escreve o freio: a empresa diz estar ainda nos primeiros dias de entendimento de como as capacidades do modelo se traduzem para robótica, que esse trabalho exigirá padrões consideravelmente mais altos de segurança e confiabilidade, e que garantir que esses sistemas ajam com segurança, de acordo com a intenção humana e dentro dos limites definidos continuará sendo parte central dos esforços.

- 50 tarefas nos benchmarks internos, de abrir um cadeado com chave a separar blocos numa esteira em movimento.
- O GPT-Ada superou modelos anteriores da OpenAI no mundo real e na simulação.
- Piano: De 12 notas erradas em 59 para as 59 corretas em menos de 20 minutos, com feedback de um pesquisador.
- Vídeo do vaso: Cerca de 73 minutos de quatro sessões em 58 segundos, com tempo total incluindo interrupções por conectividade.
- Parceria aberta: Organizações que constroem ou usam robôs, incluindo uso da API de robótica em tempo real.

Fonte: <https://openai.com/index/voyager>

## Engenharia física: arrasto do CX-5, PCB Gym e um notebook inteiro

A OpenAI defende que acelerar pesquisa e desenvolvimento é uma das maiores oportunidades comerciais da IA: projetar e lançar produtos físicos historicamente exigiu enorme energia, coordenação e conhecimento técnico de centenas a milhares de engenheiros. Com ganhos recentes em raciocínio quantitativo, compreensão 2D e 3D, capacidade de codificar e agora conhecimento de engenharia, a empresa vê a chance de empresas de produto físico comprimir cada aspecto da operação, da ideação ao design à fabricação.

Na Mazda, um modelo candidato do Voyager identificou um design que reduziu o arrasto simulado do CX-5 em 9,3%. A empresa descreve o trabalho como combinar design de engenharia, simulação e orquestração de agentes para explorar dezenas de iterações em paralelo, mantendo as mudanças ancoradas em física do mundo real. No PCB Gym, benchmark da Diode Computers que testa posicionamento e rota de trilhas em placa de circuito, o GPT-Ada alcançou a maior pontuação até hoje, mais que o dobro dos modelos de fronteira concorrentes, numa escala de 0 a 100.

O modelo também foi testado em outras tarefas de engenharia. Em estudos de design automotivo, explorou sozinho escolhas de material, otimizou a geometria de componentes que suportam carga e ajustou o chassi para equilibrar downforce, arrasto e velocidade. Em um exemplo, o GPT-Ada projetou um notebook do zero, reunindo placa-mãe, bateria, sistema de refrigeração e carcaça em um único design 3D. Em testes separados, ele realizou as verificações de engenharia detalhadas necessárias para garantir que os produtos funcionem de forma confiável quando fabricados em escala.

- Mazda: Modelo candidato do Voyager reduziu 9,3% do arrasto simulado do CX-5.
- PCB Gym, da Diode Computers: O GPT-Ada teve a maior pontuação até hoje, mais que o dobro dos modelos de fronteira concorrentes, numa escala de 0 a 100.
- Estudos automotivos: Exploração de materiais, otimização de geometria de componentes estruturais e ajuste do chassi entre downforce, arrasto e velocidade.
- Notebook projetado do zero, com placa-mãe, bateria, refrigeração e carcaça em um único design 3D.

Fonte: <https://openai.com/index/voyager>

## Previsão: 14,5% menos erro em 824 perguntas

A OpenAI descreve os modelos do Voyager como os melhores da empresa em estimar quão provável é que um evento aconteça e em identificar os sinais que ajudam a prever. A diferença importa porque decisões mudam de tamanho com a probabilidade: a diferença entre 55% e 95% de chance altera quanto um trader protege a posição, se uma companhia aérea desvia voos e quanto estoque um fabricante mantém. Melhorias pequenas nessas estimativas podem criar valor econômico significativo quando se acumulam em milhares de decisões numa empresa.

O teste foi um backtest com 824 perguntas do ForecastBench. Um modelo candidato do Voyager reduziu o erro de previsão em 14,5% em comparação com o consenso de mercados de previsão e comunidades de previsão, onde participam humanos e sistemas automatizados. As perguntas vieram de nove rodadas do ForecastBench realizadas depois do cutoff de conhecimento dos cinco modelos, o que elimina o risco de memorização. Durante o backtest, as buscas na web foram limitadas a páginas arquivadas antes do prazo de cada previsão. Para cada pergunta, as estimativas dos modelos foram comparadas com a probabilidade implícita no preço de mercado ou na previsão da comunidade naquele prazo.

A régua é a Brier score, que compara probabilidades previstas com os resultados reais e pune mais pesadamente os erros confidentes. Em outras palavras, não basta acertar: errar com muita certeza custa mais. A OpenAI também diz que primeiros adotantes na indústria destacaram a força do GPT-Ada em gerar e perseguir sozinho ideias novas e impactantes em problemas de pesquisa abertos.

- 824 perguntas do ForecastBench, em nove rodadas realizadas depois do cutoff de conhecimento dos cinco modelos.
- Redução de 14,5% no erro de previsão frente ao consenso de mercados de previsão e comunidades de previsão.
- Métrica: Brier score, que compara probabilidades previstas com resultados reais e pune mais quem erra confiante.
- Buscas na web limitadas a páginas arquivadas antes do prazo de cada previsão.

Fonte: <https://openai.com/index/voyager>

## Quem testou por fora e o que relatou

Os parceiros que testaram o modelo descrevem o efeito em palavras fortes, e vale ler o recorte de cada uma. Alex Starr, Corporate Fellow Applied AI da AMD, diz que o GPT-Ada via Voyager demonstrou habilidades em tarefas complexas de design de silício que, para a empresa, não eram possíveis com modelos anteriores, e que esse ponto de inflexão no design guiado por IA chegou mais rápido do que se esperava.

Tom Pritchard, Staff Engineer da Shopify, diz ter gasto duas semanas testando o GPT-Ada nos seus problemas de engenharia mais difíceis e ter visto o maior salto entre gerações de modelos que já viu: ele foi mais longe em duas horas do que versões anteriores foram em dias. Davide Asnaghi, CEO da Diode Computers, diz que o modelo destravou novas capacidades por velocidade e eficiência de tokens nas tarefas de engenharia mais duras da casa, e que demonstra habilidade e raciocínio de um engenheiro experiente de layout de PCB ao otimizar em conjunto posicionamento e rota para placas mistas de alta velocidade exigentes e designs com restrição apertada de energia, num ritmo não visto no design tradicional de PCB.

Daniel Vogel, Chief Operating Officer da Epic Games, diz que desenvolvimento de jogos nunca mais será o mesmo e que o mais empolgante talvez seja quantas ideias agora dá para simplesmente tentar. Axultan Alimkulov, Head of Product da Higgsfield, diz que até agora a IA deixava as pessoas mais rápidas no que já sabiam fazer, e que o GPT-Ada é o primeiro que as deixou mais ambiciosas: um único filmmaker pode agora dirigir um trabalho que exigia um time de especialistas em modelagem 3D, simulação, iluminação e composição.

- AMD: Capacidades em design de silício que antes não eram possíveis, com o ponto de inflexão chegando mais rápido que o esperado.
- Shopify: Maior salto entre gerações de modelos já visto; duas horas equivalendo a dias das versões anteriores.
- Diode Computers: Ritmo de posicionamento e rota que o design tradicional de PCB não conhece.
- Epic Games: Quantidade de ideias que agora dá para tentar.
- Higgsfield: Um filmmaker solo dirigindo trabalho que antes exigia time de especialistas.

Fonte: <https://openai.com/index/voyager>

## Quem pode usar o GPT-Ada e como se entra

Não há autosserviço. A OpenAI pede que organizações interessadas registrem interesse e entrem em contato, em openai.com/index/voyager. O acesso vai depender dos problemas que a organização quer resolver e das capacidades de que precisa: a empresa concede acesso a parceiros em casos de uso específicos, com base no problema que eles querem resolver, e diz que o que aprender junto vai informar como pensar em expandir o acesso no futuro.

Na prática, o GPT-Ada chega ao Codex, à OpenAI API e a plataformas de parceiras. Em alguns casos os parceiros usam os modelos diretamente; em outros, os pesquisadores da OpenAI fazem experimentos em nome deles com modelos ainda em desenvolvimento. A empresa afirma que planeja levar muitas dessas capacidades aos seus modelos de uso geral.

Sobre segurança, o anúncio diz que o GPT-Ada passou pela suíte completa de testes de segurança, segurança da informação e alinhamento da empresa, incluindo com terceiros, e vem com salvaguardas embutidas como todos os modelos amplamente disponíveis. A OpenAI também trabalhou com avaliadores independentes para avaliar capacidades e testar salvaguardas. Sob o Preparedness Framework, o GPT-Ada, como o GPT-6.3 Astra, atinge o limiar Critical para cibersegurança e os limiares High para capacidades biológicas e químicas e para autofmelhoria de IA. A empresa diz que, à medida que as capacidades avançam, a capacidade de entender, alinhar e proteger esses sistemas precisa ficar à frente.

- Registro de interesse e contato: Sem autosserviço, o acesso é caso a caso.
- Critério de acesso: O problema que a organização quer resolver e as capacidades necessárias.
- Onde o GPT-Ada está disponível: Codex, OpenAI API e plataformas de parceiras.
- Avaliação de segurança: Suíte completa de testes da empresa, mais avaliadores independentes.
- Limiares no Preparedness Framework: Critical em cibersegurança; High em biológico, químico e autofmelhoria de IA.

Fonte: <https://openai.com/index/voyager>

## O que muda para você, com um exemplo

Imagine que você tem um problema antigo na sua equipe: uma rotina de integração que ninguém quer reescrever, um script que quebra a cada mudança de dependência, ou uma peça de engenharia que precisa de dezenas de iterações de simulação. O padrão do anúncio sugere trocar a forma de pedir. Em vez de descrever o passo a passo, escreva as restrições: qual linguagem é permitida, o que é proibido, quais testes valem como régua e qual é o alvo final.

Imagine que, no seu caso, o alvo seja 'passar em todos os testes de conformidade escolhidos'. Essa é exatamente a régua que o engenheiro do Codex deu, e é ela que permitiu que os agentes dividessem o trabalho, construíssem e testessem sem comando contínuo. O que você ganha com restrições claras é um critério de pronto objetivo; o que você perde é o controle de cada decisão no caminho, e é esse controle que precisa ser substituído por acompanhamento de arquitetura.

O outro lado do exemplo é o custo. O projeto do motor consumiu mais de 3.000 horas-agente, cerca de 270 CPUs e mais de 1 TiB de RAM por vez. Um time pequeno que tentar o mesmo precisa planejar capacidade de computação e tempo de acompanhamento, não só o prompt. E o resultado não chega fechado: 2% dos testes ficaram de fora.

Fonte: <https://openai.com/index/voyager>

## O que fazer hoje

1. Escreva suas restrições antes de pedir execução: linguagem permitida, travas de segurança, o que é proibido e dependências aceitas. Resultado esperado: um parágrafo que qualquer pessoa leria e saberia o que não pode mudar.
2. Escolha os testes ou os critérios que valem como régua do projeto. Resultado esperado: uma lista de verificações que dizem objetivamente quando está pronto.
3. Declare o alvo final em uma frase. Resultado esperado: um critério de conclusão verificável, como 'passar em todos os testes escolhidos'.
4. Delegue o caminho e acompanhe a arquitetura de longe, em vez de comandar cada passo. Resultado esperado: menos mensagens suas e decisões de arquitetura sustentáveis à medida que o software muda.
5. Registre o custo desde o começo: Horas de agente, CPUs e memória em uso. Resultado esperado: você sabe se o experimento cabe na sua capacidade antes de gastar.
6. Se sua organização tem um problema de longa data, registre interesse no programa em openai.com/index/voyager e entre em contato. Resultado esperado: seu interesse fica registrado; o acesso é concedido a parceiros para casos de uso específicos.
7. Para quem trabalha com jogos, baixe o CRITTERZ Island e veja o resultado no Unreal Engine com os próprios olhos. Resultado esperado: você tem uma peça concreta do tipo de trabalho gerado para analisar.

Fonte: <https://openai.com/index/voyager>

## O que conferir antes de confiar nesses números

A primeira leitura possível do anúncio é a de resultados iniciais: a OpenAI diz estar ainda explorando as capacidades do GPT-Ada e chama o que compartilha de early results de uso próprio e de parceiros. Isso não invalida nada, mas muda o peso de cada número: são medições de um laboratório sobre o próprio modelo, não produção auditada.

As avaliações de robótica são benchmarks internos da OpenAI, e o caso de software é um exemplo interno. Fora dos kernels, o anúncio também cita referências externas: GDPx, da SemiAnalysis, PCB Gym, da Diode, ForecastBench, o benchmark da Higgsfield e avaliadores independentes de segurança.

O throughput das CPUs é estimativa: Multiplica instruções por ciclo em simulação pela velocidade máxima de clock estimada, com comportamento verificado em simulação contra o Spike. A média foi calculada só sobre os designs aprovados e a ponderação por tokens usou apenas as tentativas com dados de uso disponíveis. Não dá para concluir dali que um chip assim foi fabricado ou quanto ele custa.

No GDPx, os modos de trabalho não foram os mesmos para todos: GPT-Ada e GPT-6.3 Astra usaram Persistent mode, e Claude Fable 5.2 e GPT-6.2 Astra usaram Max reasoning. A redução da conta de hardware para US$ 28 milhões depende da velocidade de geração-alvo. E a curva de conformidade do motor traz um aviso da própria empresa: os resultados finais incluem trabalho com vários modelos, e os scores anteriores são estimativas.

Parte dos resultados é atribuída a 'um modelo candidato do Voyager', não nominalmente ao GPT-Ada: a cena 3D do carro de rally, o design da Mazda e o backtest do ForecastBench. No ForecastBench, trata-se de backtest com buscas limitadas a páginas arquivadas antes do prazo de cada previsão. No demo do CRITTERZ Island, tudo no vídeo foi gerado pelo modelo exceto a música. E os 58 segundos de vídeo de robótica condensam quatro sessões cujo tempo total inclui interrupções por problemas de conectividade.

Há ainda um limite de produto que continua de pé: o motor JavaScript usado hoje não salva nem restaura em momentos arbitrários, e a OpenAI reconhece que sua implementação de Programmatic Tool Calling tem limitações em programas de longa duração e exigiu investimento significativo em segurança de infraestrutura. Na robótica, a empresa afirma que garantir que esses sistemas ajam com segurança, de acordo com a intenção humana e dentro dos limites definidos continuará sendo parte central dos esforços.

- Tratar tudo como early results: A OpenAI diz estar ainda explorando as capacidades do modelo.
- Robótica é benchmark interno e o software, exemplo interno; a validação externa citada vai além dos kernels.
- Throughput de CPU é estimativa sobre os aprovados; o Spike verificou o comportamento dos núcleos.
- No GDPx, os modos diferem entre os modelos comparados.
- A economia de US$ 100 milhões para US$ 28 milhões depende da velocidade de geração-alvo.
- Cena 3D, caso Mazda e ForecastBench vêm de um modelo candidato, não nominalmente do GPT-Ada.
- O backtest só permitia buscas em páginas arquivadas antes do prazo de cada previsão.
- No demo do CRITTERZ Island, tudo foi gerado pelo modelo exceto a música.
- Os 58 segundos de robótica condensam cerca de 73 minutos de quatro sessões, com paradas por conectividade.
- O motor de JavaScript em uso não salva nem restaura em momentos arbitrários.

Fonte: <https://openai.com/index/voyager>

## Glossário

- Motor de JavaScript: O software que executa os scripts de uma página, traduzindo o código em instruções que a máquina entende.
- Programmatic Tool Calling (Code Mode): Prática em que os modelos escrevem JavaScript para chamar ferramentas; offered pela OpenAI desde março e padrão dos modelos desde o GPT-5.6.
- Rust: Linguagem de programação cujo projeto não deixa o programa bagunçar a memória, o que fecha muitos furos de segurança.
- Biblioteca padrão (stdlib): Conjunto de código que já vem com a linguagem; aqui, o projeto foi proibido de usá-la.
- RISC-V: Arquitetura de processador aberta, que qualquer empresa pode usar sem licença.
- Out-of-order: Modo de execução de um processador que reordena instruções para aproveitar melhor o hardware.
- RV64GC: O conjunto de instruções padrão de RISC-V de 64 bits que o core projetado tinha de executar corretamente.
- RTL (register-transfer level): A descrição de circuito que implementa a microarquitetura de um processador.
- EDA (electronic design automation): Ferramentas de automação usadas para verificar designs de chip e estimar seu desempenho.
- Spike: Simulador de referência de RISC-V usado para comparar o comportamento dos cores em simulação.
- Throughput estimado: Número de instruções por segundo, calculado multiplicando instruções por ciclo em simulação pela velocidade máxima de clock estimada.
- Persistent mode: Modo de trabalho longo do agente, usado pelo GPT-Ada e pelo GPT-6.3 Astra no GDPx.
- Max reasoning: Modo de raciocínio máximo, usado pelo Claude Fable 5.2 e pelo GPT-6.2 Astra no GDPx.
- GDPx: Benchmark criado pela SemiAnalysis que mede se a IA identifica falhas de projeto, melhora desempenho sob limites de energia e área e otimiza o layout físico.
- Kernel de GPU: Trecho de código que faz a conta pesada na placa de vídeo; não é o miolo do sistema operacional.
- AgentX 1.0: Benchmark usado para comparar o código do modelo com as implementações públicas mais eficientes do Kimi K3.1-Pro.
- Placement e routing: Posicionamento dos componentes e rota das trilhas numa placa de circuito, o que o PCB Gym da Diode mede numa escala de 0 a 100.
- DFM: Verificações de manufaturabilidade que avaliam se um design pode ser fabricado sem problemas.
- Downforce: Força que cola o carro ao chão; aumentar downforce e reduzir arrasto são objetivos que competem entre si.
- Brier score: Medida de erro de previsão que compara probabilidades previstas com resultados reais e pune mais quem erra confiante.
- Backtest: Teste feito sobre perguntas cujo resultado já se conhece, para medir quão boas eram as previsões.
- Consenso de mercados de previsão: Probabilidade implícita no preço de mercado ou na previsão de comunidades onde participam humanos e sistemas automatizados.
- Knowledge cutoff: Data até a qual um modelo tem conhecimento; usar rodadas depois dela reduz o risco de memorização.
- Snapshot: Foto do estado da máquina em tempo de execução em um ponto de pausa, que permitiria retomar de lá.
- Sandboxing: Camadas de isolamento que limitam o que um código em execução consegue alcançar, de isolamento de memória até hypervisor e rede.
- JIT (just-in-time): Compilador que traduz código durante a execução; a OpenAI o desligou no V8 e ainda assim achou falhas relevantes.
- V8: O motor de JavaScript usado pelo Chrome.
- Unreal Engine: Um dos motores de jogo mais usados no mercado, no qual o CRITTERZ Island foi feito.
- Blender: Programa aberto de modelagem 3D usado na cena do carro de rally.
- Codex: Produto da OpenAI que terá o GPT-Ada para parceiros no programa Voyager, e onde atua o engenheiro do motor de JavaScript.
- Preparedness Framework: Estrutura da OpenAI que classifica capacidades em limiares, como Critical e High.

Fonte: <https://openai.com/index/voyager>

## Para onde ir depois

- Reproduza o método em um problema pequeno: Escreva as restrições, escolha os testes que valem e declare o alvo antes de pedir execução.
- Meça o custo do seu experimento em horas de agente, CPUs e memória, como foi feito no projeto do motor, para saber se a tentativa cabe na sua infraestrutura.
- Confira a régua de cada número que você for repetir: qual frente, qual modelo, qual modo de trabalho e qual recorte (designs aprovados, estimativa, benchmark interno ou validação externa).
- Se sua organização tem um problema antigo e caro de perseguir, registre interesse no programa em openai.com/index/voyager e descreva o problema e as capacidades necessárias.
- Acompanhe as frentes em treinamento declaradas pela empresa: os próximos modelos já estão sendo treinados para escrever kernels para a plataforma AMD MI455X e a Nvidia Vera Rubin.
- Para quem trabalha com robôs, observe o que a empresa sinaliza como próxima etapa: modelos do Voyager帮助 cientistas desenhar e realizar experimentos do começo ao fim, com padrões mais altos de segurança e confiabilidade.

Fonte: <https://openai.com/index/voyager>

## Além do vídeo

- A OpenAI lembra trabalhos anteriores em que seus modelos ajudaram a melhorar o Jalapeño, o primeiro chip de inferência personalizado da empresa, e os designs de GPU e CPU flagship da AMD.
- No demo de robótica, o modelo percebeu que o vase estava torto, levantou a mão livre do robô para obter uma vista lateral pela câmera no pulso e usou essa vista para endireitar o vase e apoiá-lo ao lado da impressora 3D.
- O modelo capturou o céu refletido nas poças da estrada e o modo como os reflexos das árvores que passam se deslocam pela viseira do motorista a cada giro de cabeça; o som da chuva no para-brisa vem das mesmas gotas que o limpador afasta.
- Em estudos de design automotivo, o modelo explorou sozinho escolhas de material, otimizou a geometria de componentes que suportam carga e ajustou o chassi para equilibrar downforce, arrasto e velocidade.
- A OpenAI afirma que a implementação atual de Programmatic Tool Calling tem limitações em programas de longa duração e exigiu investimento significativo em segurança da infraestrutura, com escaneamento proativo e contínuo e várias camadas de sandboxing.
- A empresa diz que primeiros adotantes na indústria destacaram a força do GPT-Ada em gerar e perseguir sozinho ideias novas e impactantes em problemas de pesquisa abertos.
- No anúncio no OpenAI Developer Community, o programa também lista cosmologia e física de partículas entre as áreas com potencial de aplicação, e cita dois jogos construídos em duas semanas com a Native Foreign e a Amersia: CRITTERZ e Bite Size Town, este último feito do zero no Unreal Engine.
- Nos testes de kernel, um engenheiro da OpenAI deu ao Codex acesso às GPUs, junto com um prompt simples para acelerar o código existente preservando a qualidade do modelo, e o modelo coordenou um time de agentes que rodou experimentos em paralelo.
- A curva de aprovação do motor de JavaScript foi reportada ponto a ponto: 8% em 57 minutos, 41% em 2,5h, 59% em 3h, 97% em 9,5h e 98% em 45,5h, com aviso de que os resultados finais incluem trabalho com vários modelos e que os scores anteriores são estimativas.
- O anúncio diz que o GPT-Ada passou pela suíte completa de testes de segurança, segurança da informação e alinhamento da OpenAI, incluindo com terceiros, e que avaliadores independentes foram usados para avaliar capacidades e testar salvaguardas.
- O total de instrução escrita foi de 4.157 palavras em 178 mensagens, incluindo as 2.130 palavras em 88 mensagens do projeto do motor.
- O OpenAI Voyager está aberto a organizações que constroem ou usam robôs, incluindo o uso da API de robótica em tempo real da empresa para controlar robôs diante de objetos ou situações desconhecidas.
