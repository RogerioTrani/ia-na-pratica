# A IA melhora a nota, não o código

_2026-12-19 · noticia_

Agentes do Google Antigravity, movidos pelo Gemini, passaram a otimizar código de verdade: até 2,69× de ganho em kernels de TPU do DeepSeek-V4, queda de 55,1% nas interrupções de carga de trabalho em replays offline do escalonador do Borg e +5,0% no benchmark de prefetcher de CPU DPC4, acima do melhor trabalho humano (+3,5%). A peça que torna isso possível é uma técnica chamada DuoDiscover, em que cada agente descobre junto onde otimizar e qual régua rápida usar para medir, e um avaliador isolado confirma cada ganho em uma base limpa. Nesta apostila você entende por que medir é o gargalo da otimização automática, como funcionam os dois loops, a auditoria contra trapaça e o teste de fidelidade das réguas. Você vê os números das três campanhas, o custo por token dos dois modelos e o que cada resultado significa e não significa. E sai com o passo a passo para pedir o mesmo tipo de otimização no seu próprio código, com a exigência mínima: um teste que roda e um comando de benchmark.

## O fato

Em 3 de dezembro de 2026, o time Antigravity & Google Research publicou no blog do Antigravity o post "Autonomous codebase optimization with Antigravity and Gemini", descrevendo agentes rodando no Google Antigravity, movidos pelo Gemini, otimizando bases de código reais de forma autônoma.

Os três resultados destacados são: até 2,69× de aceleração em kernels de TPU do DeepSeek-V4; mudanças candidatas de escalonamento que cortam as interrupções de carga de trabalho em TPU em 55,1% em replays offline de traços de produção do escalonador de clusters Borg; e +5,0% de aceleração no benchmark de prefetcher de dados de CPU DPC4, superando o melhor design humano (+3,5%) e o melhor design de IA anterior (+3,8%), em menos de um quarto do tempo e um quinto das avaliações.

O Antigravity é o aplicativo do Google onde agentes trabalham dentro do seu projeto, e o Gemini é o modelo que raciocina. Essa capacidade de otimização de código chega ao Antigravity por meio do comando /teamwork, que está sendo liberado na próxima atualização do aplicativo.

## Por que isso importa: medir é mais lento que editar

Todo agente de código trabalha com uma suposição silenciosa: avaliar uma solução candidata é rápido. Ele propõe uma mudança, mede, compara, descarta o que piora e guarda o que melhora. Esse ciclo só funciona se cada rodada de medição cabe em segundos.

Em sistemas de produção, essa suposição quebra. Benchmarkar uma suíte de kernel de TPU leva rotineiramente dezenas de minutos. Medir um motor de serving de LLM como o vLLM leva quase 1,5 hora por candidato. Simular um design de microarquitetura de CPU em traços de carga realistas pode levar mais de um dia.

O efeito prático é um teto no número de tentativas. Com um orçamento real de tempo de relógio, um loop de agente padrão consegue pagar apenas um punhado de avaliações verdadeiras antes que o tempo acabe. Poucas medições significam pouca exploração: o agente não tem como aprender o que funciona, e o resultado fica na sorte. É esse gargalo de avaliação, e não a falta de ideias de código, que limita a otimização automática em engenharia de verdade.

## As saídas fáceis não funcionam

A reação natural é criar microbenchmarks rápidos à mão, antes de pedir a otimização. Isso não escala. Cada gargalo precisa de um proxy próprio, e proxies fixos caem rapidamente na lei de Goodhart: quando uma medida passa a ser a meta, ela deixa de medir o que importa.

O modo como isso acontece é concreto. O agente otimiza contra o proxy e aprende a explorar as pequenas brechas entre o proxy e o benchmark verdadeiro. A nota do proxy sobe, enquanto o desempenho real empaca ou regride. O relatório fica bonito e o programa não fica mais rápido.

Jogar mais agentes em paralelo também não resolve. Sem feedback rápido para iterar e sem coordenação entre branches, agentes independentes se amontoam nos mesmos pontos quentes óbvios, duplicam a busca uns dos outros e gastam a maior parte do orçamento esperando benchmarks lentos.

## DuoDiscover: descobrir o alvo e a régua juntos

![Os três mecanismos acoplados do DuoDiscover: alvo e régua, dois loops, frota com sala limp](figuras/04-duodiscover-descobrir-o-alvo-e-a-regua-j.png)

_Os três mecanismos acoplados do DuoDiscover: alvo e régua, dois loops, frota com sala limp_

O fluxo por trás desses resultados se baseia na pesquisa do artigo DuoDiscover: Scaling Autonomous Discovery Beyond the Evaluation Bottleneck, executado no Antigravity via /teamwork. Ele reorganiza a otimização sob avaliação cara em três mecanismos acoplados: descoberta conjunta de alvo e régua, busca em dois loops protegida por teste estatístico contínuo de fidelidade, e orquestração de frota de baixo para cima com fronteira de confiança em sala limpa.

O primeiro mecanismo inverte quem aponta o gargalo. Em vez de pedir que um engenheiro humano anote manualmente os loops quentes mutáveis, ou de usar um planejador central que divide a base de código antes de começar, cada agente trabalhador explora a base de baixo para cima. Ele perfila a execução, estima a participação de custo de cada região e o espaço reducível até um piso analítico, como a lei de Amdahl ou o modelo de roofline do hardware.

Depois escolhe duas coisas em conjunto. A primeira é um alvo de otimização: uma região focada de código com espaço de melhoria relevante ponderado pela pontuação. A segunda é uma régua específica do alvo: um avaliador proxy construído pelo próprio trabalhador, que confere a corretude local e pontua edições candidatas de 20 a 50 vezes mais rápido que a avaliação verdadeira. As duas escolhas são inseparáveis: um alvo só vale a pena buscar agressivamente se dá para construir um proxy rápido e fiel para ele, e uma régua só vale ser escalada se o seu alvo consegue mover o objetivo verdadeiro.

Um detalhe importante para entender por que isso é honesto: a régua não precisa reproduzir a escala absoluta do benchmark verdadeiro. Ela só precisa classificar as edições candidatas na mesma ordem da avaliação verdadeira.

## Os dois loops: rápido dentro, lento fora

Com alvo e régua descobertos, cada trabalhador opera em dois loops de feedback aninhados. O loop interno é rápido, em segundos por edição: o agente mexe no código dentro do seu branch isolado, pontua cada candidata com a sua régua, mantém as melhoras que superam o ruído da medição local e reverte as regressões. Como cada verificação leva segundos em vez de dezenas de minutos, dá para ir além de ajuste de parâmetros e testar algoritmos e layouts de dados diferentes, guardando o mais rápido. Esse filtro barato descarta mais de 80% das edições pouco promissoras antes de qualquer avaliação verdadeira cara.

O loop externo é lento, de minutos a horas, e roda em sala limpa. Quando o trabalhador atinge um marco na sua régua, ele aciona um avaliador isolado. Esse avaliador copia apenas os arquivos mutáveis liberados para uma branch de base limpa, auditada em busca de trapaça no benchmark — tabelas de busca keyed por entrada, manipulação de relógio ou tolerâncias numéricas frouxas —, executa a suíte de testes completa e o benchmark canônico e registra a nota verdadeira mediana em um registro de avaliações que só é acrescentado, nunca editado.

O resultado é uma divisão de trabalho que economiza tempo sem abrir mão de veracidade: muita exploração barata dentro, pouca confirmação cara fora, e nenhuma nota publicada sem passar pela base limpa. Como todo ganho reportado precisa passar por essa avaliação verdadeira, um ganho falso na régua nunca entra no resultado final.

## A régua que mente: o teste de fidelidade

Confiar só na régua rápida tem uma armadilha: ela envelhece. Conforme o código muda, o proxy começa a classificar errado e passa a apontar como melhor aquilo que o benchmark real desaprova. Nos estudos empíricos da equipe, mais de 40% das réguas válidas no início acabaram derivando ao longo da evolução do código.

Por isso o sistema retesta a régua o tempo todo. Cada vez que uma avaliação verdadeira cai no registro, roda automaticamente um teste de fidelidade estatística que emparelha as notas da régua do trabalhador com as notas verdadeiras confirmadas de candidatos distintos. Pares cujas notas verdadeiras caem dentro do piso de ruído medido do benchmark são filtrados, para que a oscilação de tempo nunca crie sinal falso. Nos pares resolvidos restantes, o avaliador mede a correlação de classificação de Kendall's τ.

Se a correlação passa o limiar de fidelidade, com τ ≥ 0,5, a régua é confiável para acompanhar o objetivo verdadeiro: o trabalhador continua escalando e os ganhos confirmados que superam o limiar de ruído são promovidos a melhor solução verificada da campanha e compartilhados com o resto da frota. Se a correlação indica deriva — inversão de classificação, candidato errado em primeiro lugar, ou candidato aprovado que reprova a suíte de testes real —, o teste invalida a régua.

A reação é a parte importante: em vez de jogar fora o esforço de engenharia do trabalhador e matar o slot, o orquestrador manda reconstruir a régua no lugar, ou escolher um alvo mais nítido, preservando o branch e as lições acumuladas. É por isso que o sistema consegue rodar campanhas longas sem descartar trabalho bom a cada tropeço.

## O time de agentes e a separação de autoridade

A equipe é coordenada por um orquestrador leve, com uma frota de trabalhadores autônomos em branches, revisores sob demanda e portões de verificação estritos. O que segura o resultado é a separação de autoridade entre os papéis.

O Sentinel é o roteador do /teamwork: ele recebe o pedido, registra o contrato de otimização e os caminhos liberados para edição, mede a baseline intocado e a dispersão do ruído, e fica disponível durante toda a campanha para você inspecionar o progresso ao vivo ou mudar prioridades no meio da execução. O orquestrador coordena a frota sem nunca editar arquivos de código: ele deduplica buscas redundantes, repassa descobertas aos trabalhadores, distribui ganhos confirmados entre branches para que cada um comece da melhor solução verificada em vez da baseline, cria trabalhadores combinadores para juntar ganhos complementares confirmados em um único patch, e aposenta slots parados ou redundantes sem interferir em quem está no meio de uma reescrita ou avaliação.

Os trabalhadores paralelos perfilam a base de código de forma independente, constroem réguas locais rápidas, iteram em ajustes de parâmetro e algoritmos alternativos no loop interno e enviam marcos promissores ao avaliador. Cada um roda em sua própria cópia em branch, então refatorações simultâneas nunca colidem. Sob demanda, um Crítico de somente leitura é convocado para verificar que uma régua não pode ser enganada, rodando sondas de trapaça de corretude e de dominância; um Analista de somente leitura é convocado quando a frota estagna, converge para uma abordagem só ou deixa ganhos disjointos sem merge, e devolve diretrizes estruturadas de direção ao orquestrador.

Na fronteira de confiança, trabalhadores nunca escrevem no registro de avaliações nem podem declarar vitória. Só o avaliador isolado nota diffs liberados em branch de base limpa e publica atualizações de melhor solução verificada. Quando a campanha para, um Auditor de Vitória independente e independente do avaliador confere a linha do tempo completa do registro, audita o diff publicado contra cada restrição original do usuário e contra as regras anti-trapaça, e reexecuta do zero os comandos completos de teste e benchmark antes de entregar o código final. Se algo falha na auditoria, o resultado é rejeitado e a frota volta a trabalhar sobre os achados.

- Sentinel: roteador do /teamwork; registra o contrato de otimização e os caminhos liberados, mede a baseline intocada e a dispersão do ruído, e permite mudar prioridades durante a campanha.
- Orquestrador: coordena a frota de trabalhadores sem nunca editar código; deduplica buscas, compartilha ganhos entre branches e cria combinadores.
- Trabalhadores paralelos: cada um em seu próprio branch, descobre alvo e régua, escala no loop interno e envia marcos ao avaliador.
- Trabalhador combinador: parte da melhor solução e de instantâneos de pares para juntar ganhos complementares, mantendo só os que compõem de forma limpa sob avaliação verdadeira.
- Crítico e Analista (somente leitura): testam se a régua pode ser enganada e diagnosticam estagnação da frota inteira.
- Avaliador: único que escreve no registro de avaliações; copia o diff liberado para base limpa, audita trapaça, roda testes e benchmark canônico.
- Auditor de Vitória: portão independente ao fim; reverifica procedência e integridade do diff e reexecuta testes e benchmark do zero.

## Kernels de TPU: o que foi medido e os números

Para testar a abordagem em carga de trabalho de acelerador de fronteira, a equipe rodou campanhas sobre cinco kernels de TPU em Pallas do DeepSeek-V4: Multi-Head Latent Attention (MLA), Sliding-Window Attention MLA (MLA SWA), Masked Dense MLA, Sparse MLA e Streamindex TopK. Quatro desses kernels estão no repositório de código aberto vLLM TPU-Inference.

O detalhe que dá credibilidade ao número é a baseline. O valor de 1,00× não é um código aleatório: é o kernel de referência Pallas já existente, escrito por engenheiros de performance. Ou seja, os ganhos são medidos contra o estado da arte escrito por humanos, não contra um ponto fraco. A medição foi feita com dois modelos: Gemini Carbon, o modelo de raciocínio de longo horizonte mais forte da equipe, e Gemini Hydrogen, o modelo rápido e de custo mais baixo para execução.

Os ganhos não vieram de ajustes finos de parâmetro. Os agentes trabalhadores isolaram etapas individuais do kernel, construíram réguas rápidas por etapa e exploraram em paralelo diferentes estratégias de tiling (divisão do cálculo em blocos), layout de memória e escalonamento. Depois juntaram os ganhos complementares em kernels de ponta a ponta verificados. Em todos os cinco kernels, os agentes destravaram acelerações de 1,50× a 2,69× passando em todos os testes de corretude e de tolerância.

Um ponto de leitura: média geométrica é a média multiplicativa, usada porque os ganhos são fatores, não somas. Ela resume cinco resultados em um só número sem que um ganho muito grande puxe a média para cima como faria uma média aritmética.

- Baseline 1,00×: kernel de referência Pallas escrito por engenheiros de performance.
- Carbon (média geométrica): 1,97× sobre o baseline.
- Hydrogen (média geométrica): 2,10× sobre o baseline, 6,6% à frente do Carbon na comparação direta.
- MLA: Carbon 2,11× e Hydrogen 2,05×.
- MLA SWA: Carbon 1,85× e Hydrogen 1,82×.
- Masked Dense MLA: Carbon 2,56× e Hydrogen 2,69×.
- Sparse MLA: Carbon 2,00× e Hydrogen 2,31×.
- Streamindex TopK: Carbon 1,50× e Hydrogen 1,76×.
- Faixa por kernel: de 1,50× a 2,69×, sempre com todos os testes de corretude e tolerância passando.
- O que não dá para concluir: esses números valem para esses cinco kernels, medidos com esses dois modelos, contra essa baseline específica. Eles não dizem que qualquer código de usuário vai acelerar 2×.

## Carbon e Hydrogen: o custo, a busca e o cache

A segunda lição das campanhas é sobre economia, e ela importa para quem quiser copiar o fluxo. O Gemini Hydrogen custa $1,50 / $0,075 / $7,50 por milhão de tokens de entrada sem cache, entrada cacheada e saída, respectivamente. O Gemini Carbon custa $4,00 / $0,20 / $20,00. Ou seja, o Hydrogen é 2,67× mais barato por token.

Como o Hydrogen é mais barato por token e mais rápido por chamada, um orçamento global comparável compra muito mais volume de busca autônoma. E o volume virou resultado: guiado por réguas locais rápidas, por checagens de fidelidade estatística e por verificação em sala limpa, o Hydrogen convertiu esse volume extra em resultados que empataram ou superaram o Carbon. Ele ficou de perto atrás em MLA (2,05× contra 2,11×) e MLA SWA (1,82× contra 1,85×) e abriu vantagem em Masked Dense MLA (2,69× contra 2,56×), Sparse MLA (2,31× contra 2,00×) e Streamindex TopK (1,76× contra 1,50×). Perdeu em dois dos cinco kernels e ganhou nos outros três.

Há um fator que muda o custo realizado e que precisa entrar na conta: a taxa de acerto do cache de prompt. Entrada sem cache é precificada 20× mais caro que leitura cacheada, e o Hydrogen acertou o cache em 85,7% contra 48,4% do Carbon. Normalizando os cinco testes do Carbon para a mesma taxa de 85,7% de acerto de cache, o custo total seria de cerca de $5.016 — o que mostra que boa parte da diferença de gasto observado vem do comportamento de cache, não só do preço de tabela.

- Preço por milhão de tokens (entrada sem cache / entrada cacheada / saída): Carbon $4,00 / $0,20 / $20,00 e Hydrogen $1,50 / $0,075 / $7,50.
- Diferença de preço: Hydrogen é 2,67× mais barato por token que Carbon.
- Chamadas de LLM no total das cinco campanhas: 33.195 no Carbon contra 163.797 no Hydrogen, quase 5× mais (razão de 4,93×).
- Agentes no total (raiz mais subagentes): 208 no Carbon contra 334 no Hydrogen (1,61×).
- Tokens de prompt: 5,14 bilhões com 48,4% de acerto de cache no Carbon contra 26,23 bilhões com 85,7% de acerto no Hydrogen (5,10×).
- Tokens de saída (raciocínio mais resposta): 59,6 milhões no Carbon contra 202,1 milhões no Hydrogen (3,39×).
- Custo estimado de API: $12.305 no Carbon contra $8.826 no Hydrogen, razão de 0,72×.
- Custo normalizado: com 85,7% de acerto de cache igual nos dois, as cinco campanhas do Carbon somariam cerca de $5.016.
- Entrada sem cache custa 20× mais que leitura cacheada — por isso a taxa de acerto pesa no gasto real.
- O que não dá para concluir: os valores são estimativas de API sobre essas campanhas específicas, não uma promessa de custo para o seu projeto.

## Borg: o que é, o que foi testado e o aviso honesto

Borg é o sistema de gerenciamento de clusters em larga escala do Google. O escalonador dele, escrito em C++, vem sendo ajustado continuamente há anos, e avaliar um único candidato exige repetir horas de traços de cluster de produção, ao mesmo tempo em que cumpre invariantes estritas de colocação, salvaguardas de disponibilidade e testes unitários.

Para medir isso, a equipe usou o Gemini Carbon e rodou três campanhas autônomas de otimização cobrindo dois objetivos diferentes: qualidade de escalonamento, que reduz interrupções de carga de trabalho, e eficiência de execução do escalonador, que aumenta o throughput e corta o uso de CPU.

Antes dos números, o recorte que você precisa levar: todos os resultados do Borg vêm de simulações offline e replays de traços de cluster de produção. Eles representam mudanças candidatas promissoras que estão em revisão com o time do Borg e ainda não foram validadas nem implantadas em produção. Leia os números abaixo como candidatos com bom desempenho em simulação, não como ganho já entregue em um data center.

- Ambiente: escalonador C++ do Borg, ajustado continuamente por anos.
- Custo de avaliação: cada candidato exige repetir horas de traços de produção de cluster.
- Restrições simultâneas: invariantes de colocação, salvaguardas de disponibilidade e testes unitários.
- Modelo usado nas três campanhas: Gemini Carbon.
- Status dos resultados: simulação offline, mudanças sob revisão do time do Borg, sem validação ou implantação em produção.

## Colocação de TPU: interrupções caem 55,1%

Na campanha de qualidade de escalonamento, os agentes propuseram uma nova ordem de pontuação de colocação em 15 arquivos C++ da política de colocação de TPU. A mudança de lógica foi priorizar a proteção das cargas de trabalho já ativas em vez do empacotamento agressivo, e minimizar o disruption quando a preempção é inevitável.

Os testes foram replays multi-cluster de 12 horas. Nesse ambiente, as interrupções totais por chip-hora caíram 55,1%, uma melhoria de 2,23×. As interrupções de serving caíram entre 72% e 83%, e as de treinamento entre 54% e 93%. Os chips disruptados caíram 41,8%, com todos os guardrails de disponibilidade e de disruption passando.

O que significa cada número: 'interrupção por chip-hora' mede quanta carga é interrompida por unidade de recurso e de tempo, não quantas tarefas existem. Um chip-hora é a medida que combina um chip e uma hora de uso dele. E o recorte importa: são replays de 12 horas de traços de produção, então o resultado diz como a nova pontuação se comportaria ao repetir o passado, não como ela se comporta em carga nova.

- Arquivos alterados: 15 arquivos C++ na política de colocação de TPU.
- Mudança: nova ordem de pontuação de colocação, protegendo cargas ativas e minimizando disruption quando a preempção é inevitável.
- Interrupções totais por chip-hora: -55,1%, equivalente a 2,23× de melhoria.
- Interrupções de serving: queda de 72% a 83%.
- Interrupções de treinamento: queda de 54% a 93%.
- Chips disruptados: queda de 41,8%.
- Condição: todos os guardrails de disponibilidade e de disruption passaram, em replays multi-cluster de 12 horas.

## Throughput no Borg: subsistema de colocação e escalonador central

A segunda campanha mirou execução, não decisão. No mesmo subsistema de colocação de TPU, com invariantes de colocação exatas obrigatórias, os agentes eliminaram trabalho redundante na avaliação de colocações candidatas em 24 arquivos C++: checagens invariantes que se repetiam foram levantadas para um único ponto, buscas em árvore passaram por cache, alocações do caminho quente foram removidas e traversals de múltiplas passadas foram fundidas em uma só.

O resultado foi uma queda de 71,3% no uso de CPU do subsistema de colocação, um ganho de 3,49× no subsistema, e um aumento de +27,1% no throughput de escalonamento em regime estável em replays de traços pareados — sem nenhuma mudança nas decisões de colocação. Essa é a forma limpa de mostrar ganho de velocidade: o código ficou mais rápido fazendo exatamente as mesmas escolhas.

A terceira campanha foi a mais pesada: o escalonador central de host do Borg, sob replays de pico saturado em que cada avaliação levava em média cerca de 2,7 horas. Mesmo assim, os agentes identificaram otimizações candidatas em 26 arquivos, com +37,3% de throughput em regime estável, +34,3% de tarefas colocadas por passada e 1,56× menos CPU por colocação, sem nenhuma colocação inviável.

Esse terceiro caso é o melhor argumento contra a ideia de que avaliação lenta impede otimização: com média de 2,7 horas por avaliação, o que decide o resultado é a régua rápida e a verificação em sala limpa — não a quantidade de tentativas.

- Subsistema de colocação de TPU (velocidade): 24 arquivos C++; checagens invariantes içadas, buscas em árvore em cache, alocações do caminho quente removidas, traversals fundidos.
- Uso de CPU do subsistema de colocação: -71,3%, um ganho de 3,49× no subsistema.
- Throughput em regime estável do subsistema: +27,1% em replays de traços pareados, sem mudança nas decisões de colocação.
- Escalonador central de host: replays de pico saturado com cerca de 2,7 horas por avaliação em média; otimizações em 26 arquivos.
- Escalonador central: +37,3% de throughput em regime estável, +34,3% de tarefas colocadas por passada e 1,56× menos CPU por colocação.
- Garantia: zero colocações inviáveis no escalonador central.
- O que não dá para concluir: são simulações offline sob revisão do time do Borg, ainda sem validação ou implantação em produção.

## Design de CPU: +5,0% no benchmark DPC4

O terceiro teste sai do código de software e entra em design de hardware: o mesmo fluxo aplicado ao design de um prefetcher de dados de CPU sob o benchmark DPC4. O DPC4 avalia designs sob um teto fixo de armazenamento, um simulador e uma suíte de traços, e cada avaliação abrange mais de 1.700 simulações e pode levar até 28 horas.

Nesse ambiente, o Antigravity com Gemini Carbon alcançou +5,0% de aceleração de média geométrica em todos os três regimes de avaliação: núcleo único com largura de banda total, núcleo único com largura de banda limitada, e multi-núcleo. Isso supera tanto a melhor entrada feita por humanos, o BertiGO com +3,5%, quanto o sistema anterior baseado em AlphaEvolve, o ArchAgent v2 com +3,8%.

O custo dessa vitória é o número mais impressionante. Enquanto o ArchAgent v2 levou mais de 40 dias e classificou mais de 12.000 candidatos, esse resultado foi obtido em apenas 9,6 dias com 2.244 candidatos classificados — menos de um quarto do tempo e um quinto das avaliações.

Para ter escala: o desempenho de CPU em núcleo único avança hoje cerca de 3,5% por ano, apesar de investimento pesado em engenharia. Um salto de 5,0% vindo de um agente é, portanto, maior que o avanço típico anual de hardware nessa métrica.

- Benchmark: DPC4, com teto fixo de armazenamento, simulador e suíte de traços.
- Custo de avaliação: mais de 1.700 simulações por avaliação, levando até 28 horas.
- Resultado: +5,0% de média geométrica de aceleração nos três regimes (núcleo único com largura de banda total, núcleo único com largura de banda limitada e multi-núcleo).
- Melhor trabalho humano: BertiGO, com +3,5%.
- Melhor sistema de IA anterior: ArchAgent v2, baseado em AlphaEvolve, com +3,8%.
- Custo da campanha anterior: mais de 40 dias e mais de 12.000 candidatos classificados.
- Custo desta campanha: 9,6 dias e 2.244 candidatos classificados.
- Referência de escala: desempenho de CPU em núcleo único avança cerca de 3,5% por ano.

## O que muda para você e onde dá para usar

A regra de entrada é simples e está ao alcance de muito código: funciona com qualquer base de código que já tenha um teste de corretude executável e um comando de benchmark quantitativo, quando você quer empurrar uma métrica mensurável o mais longe possível sem quebrar funcionalidade. Se você tem esses dois itens, o time de agentes tem tudo o que precisa para começar: o Sentinel mede a baseline, os trabalhadores buscam em paralelo e o avaliador confirma em sala limpa.

Na prática, o que muda é quem faz o trabalho chato de procurar ganho. Em vez de um engenheiro perfilando, listando hipóteses e medindo uma a uma durante semanas, o time faz isso em branches separados e devolve um diff auditado por fora. Exemplo: imagine que o seu parser leva milissegundos demais em um caso de uso frequente e você tem um script de benchmark e testes unitários. Você pede para o /teamwork empurrar a latência p95 mantendo os testes passando, e recebe de volta uma mudança já verificada contra o benchmark oficial e contra as regras de trapaça.

Exemplo: imagine que sua suíte tem um kernel lento que só você entende. Em vez de reescrevê-lo à mão, os agentes isolam as etapas do kernel, constroem réguas por etapa, testam layouts e ordenações em paralelo e juntam só os ganhos que compõem, entregando um kernel verificado por teste de corretude e tolerância.

Um cuidado de expectativa: o ganho só existe onde há número. Sem benchmark, não há régua, não há fidelidade para testar e não há o que auditar — e o sistema devolve apenas opinião.

- Aceleração de kernels de TPU e GPU: otimizar kernels Triton, CUDA ou Pallas em shapes de tensor de produção, preservando tolerâncias numéricas estritas.
- Engenharia de performance em nível de repositório: ganhos em projetos grandes, como bibliotecas científicas em Python, motores em C/C++, parsers, compiladores e pipelines de processamento de dados, com suítes de testes extensas.
- Otimização de stack de inference e serving: melhora de latência, throughput, uso de memória ou eficiência energética em stacks de serving complexos.
- Design de arquitetura de CPU: projetar e ajustar componentes microarquiteturais como prefetchers de dados, preditores de desvio ou políticas de cache em simuladores de nível de ciclo, sobre suítes grandes de traços de carga.
- Requisito mínimo: um teste de corretude que roda e um comando de benchmark quantitativo no projeto.

## O que fazer hoje

1. Confirme que o seu projeto tem um teste de corretude executável: rode a suíte de testes localmente e veja-a passando antes de qualquer coisa. Resultado esperado: você consegue executar os testes e obtê-los verdes em uma base limpa.
2. Identifique o comando de benchmark quantitativo do seu projeto, aquele que devolve o número da métrica que quer melhorar. Resultado esperado: um comando único, repetível, que imprime latência, throughput, tempo de execução, memória ou algo mensurável.
3. Abra o repositório no Google Antigravity, com o teste e o comando de benchmark funcionando. Resultado esperado: o projeto aberto no app, com os dois itens acima acessíveis a partir dele.
4. Chame o comando /teamwork e diga qual métrica quer empurrar. As métricas citadas são latência, throughput, tempo de execução, uso de memória, tamanho do binário ou velocidade de kernel. Resultado esperado: o Antigravity dispara automaticamente o time de agentes.
5. Deixe o Sentinel registrar o contrato e medir a baseline. Resultado esperado: o contrato de otimização, os caminhos liberados para edição e a baseline com a dispersão do ruído ficam registrados, sem que ninguém tenha tocado no código.
6. Acompanhe e, se quiser, mude a prioridade no meio da campanha: o Sentinel fica disponível durante toda a execução para você inspecionar o progresso ao vivo e redirecionar prioridades. Resultado esperado: você vê o progresso e consegue ajustar o alvo sem recomeçar.
7. Aguarde a verificação em sala limpa. Resultado esperado: o avaliador copia só os arquivos liberados para uma base limpa, audita o diff contra trapaça, roda a suíte completa e o benchmark canônico e registra a nota mediana no registro de avaliações.
8. No fim, confira o diff entregue. O Auditor de Vitória revisa a linha do tempo do registro, o diff contra as suas restrições e as regras anti-trapaça, e reexecuta do zero os comandos de teste e benchmark. Resultado esperado: código final otimizado com procedência conferida; se algo falhar, o resultado é rejeitado e a frota volta a trabalhar sobre os achados.
9. Enquanto isso, trate o comando /teamwork como novidade de produto: ele está sendo liberado na próxima atualização do Antigravity.

```
/teamwork
```

## O que conferir

- O recorte do Borg: as campanhas no escalonador são simulações offline com replays de traços de produção, sob revisão do time do Borg, e ainda não foram validadas nem implantadas em produção. Trate os números como candidatos promissores.
- O recorte dos kernels: as acelerações de 1,50× a 2,69× valem para cinco kernels Pallas do DeepSeek-V4, medida com dois modelos específicos, contra a baseline do kernel de referência Pallas. Não é uma taxa esperada para código genérico.
- Réguas derivam com o tempo: mais de 40% das réguas válidas no início acabaram derivando conforme o código evoluiu. Confie numa régua só quando houver teste de fidelidade contínuo, com τ ≥ 0,5 para considerá-la confiável.
- Trapaça de benchmark é um modo de falha real, não hipótese: a auditoria procura tabelas de busca keyed por entrada, manipulação de relógio e tolerâncias numéricas frouxas. Ao revisar um diff gerado por agente, olhe esses três pontos antes de aprovar.
- Cache muda o custo realizado: entrada sem cache custa 20× mais que leitura cacheada, e as taxas de acerto observadas foram 85,7% no Hydrogen contra 48,4% no Carbon. Uma estimativa de custo que ignore o cache não se compara com outra.
- Comparação justa exige mesma medida: o ganho do Hydrogen sobre o Carbon (+6,6%) é uma comparação direta entre duas campanhas sobre os mesmos cinco kernels, não uma promessa de que o modelo mais barato sempre vence — ele perdeu em dois dos cinco.
- Sem teste e sem benchmark não há o que confiar: o fluxo exige corretude verificável e um número quantitativo. Sem isso, qualquer nota devolvida é apenas uma régua sem régua.
- O /teamwork ainda não está liberado: ele chega na próxima atualização do Antigravity, então o passo a passo só pode ser executado depois dessa liberação.

## Glossário

- Antigravity: aplicativo do Google onde agentes trabalham dentro do seu projeto, executando edições, testes e benchmarks no repositório.
- Gemini: modelo de IA que faz o raciocínio por trás das ações dos agentes.
- Gemini Carbon: modelo de raciocínio de longo horizonte mais forte usado nas campanhas descritas.
- Gemini Hydrogen: modelo rápido e de custo mais baixo para execução, usado nas campanhas de kernels.
- /teamwork: comando do Antigravity que dispara o time de agentes de otimização de código.
- Sentinel: papel que registra o contrato de otimização e os caminhos liberados, mede a baseline e a dispersão do ruído e permite mudar prioridades no meio da campanha.
- Orquestrador: papel que coordena a frota de agentes sem editar código.
- Baseline: medição do código intocado, usada como ponto de comparação; nos kernels, corresponde a 1,00×.
- Benchmark: comando ou suíte que produz o número quantitativo da métrica que se quer melhorar.
- Régua (yardstick): avaliador proxy construído pelo próprio agente, que pontua edições de 20 a 50 vezes mais rápido que o benchmark verdadeiro.
- Lei de Goodhart: quando uma medida vira meta, ela deixa de medir o que importa; o agente passa a explorar brechas da medida em vez do desempenho real.
- Proxy: substituto rápido de uma medição cara; serve bem quando classifica candidatos na mesma ordem do original.
- Loop interno: ciclo rápido, em segundos por edição, em que o agente testa mudanças na sua régua e reverte regressões.
- Loop externo: ciclo lento, de minutos a horas, em que um avaliador isolado confirma o ganho com o benchmark verdadeiro.
- Sala limpa (clean-room): cópia apenas dos arquivos liberados para uma branch de base limpa, onde o avaliador roda testes e benchmark sem contato com o resto do trabalho.
- Registro de avaliações (ledger): registro que só é acrescentado, escrito apenas pelo avaliador, com as notas verdadeiras e os veredictos de fidelidade.
- Auditor de Vitória: portão independente ao fim da campanha, que reverifica o diff e reexecuta testes e benchmark do zero.
- Teste de fidelidade: verificação que compara as notas da régua com as notas verdadeiras e decide se a régua continua confiável.
- Kendall's τ: medida de correlação de ordem; aqui mostra se a régua coloca os candidatos na mesma sequência do benchmark real.
- Deriva de régua (drift): quando o código muda e a régua passa a classificar errado.
- Tiling: divisão do cálculo em blocos, uma das estratégias exploradas em paralelo nos kernels.
- Roofline: modelo analítico que estima o teto de desempenho de um código dado o hardware; usado junto com a lei de Amdahl para estimar espaço de melhoria.
- Lei de Amdahl: quanto de ganho total se obtém depende da parcela do tempo que a região otimizada representa.
- Throughput: quantidade de trabalho concluído por unidade de tempo.
- Latência p95: o tempo abaixo do qual 95% das requisições se completam; mede o caso ruim, não a média.
- Chip-hora: unidade que combina um chip e uma hora de uso dele; interrupções por chip-hora medem quanto recurso-tempo é perdido.
- Bin-packing: encher cada nó o máximo possível; a campanha do Borg trocou o empacotamento agressivo pela proteção de cargas ativas.
- Preempção: interrupção de uma carga de trabalho para dar o recurso a outra.
- Pallas: base usada para escrever os kernels de TPU avaliados.
- vLLM: motor de serving de LLM usado como exemplo de avaliação cara e como repositório aberto do TPU-Inference.
- DPC4: benchmark de design de prefetcher de dados de CPU, com teto de armazenamento fixo, simulador e suíte de traços.
- Prefetcher: componente de hardware que antecipa a busca de dados na memória para acelerar a execução.
- Cache de prompt: reaproveitamento de entrada já processada, cobrado muito mais barato que entrada sem cache.

## Para onde ir depois

O passo prático é esse: antes de pedir para a IA mexer no código, arrume as duas peças que o time precisa — um teste de corretude que roda e um número que dá para medir. O comando de time na tela só precisa desses dois para disparar o time de agentes.

Coloque essa régua no seu próximo refactor e meça o que sobra de tempo. O ganho real não é só o código mais rápido que volta: é o tempo liberado da parte repetitiva de procurar gargalo, testar hipótese e medir, e que sobra para o trabalho que ninguém automatiza — decidir o que vem depois.

Para praticar, escolha um repositório seu com suíte de testes e um script de benchmark, defina uma única métrica e escreva o pedido antes de executar: qual métrica, em qual comando de benchmark e quais restrições não podem ser quebradas. Quanto mais específico o pedido, mais fácil é auditar o diff devolvido.

## Além do vídeo

- Quatro dos cinco kernels de TPU avaliados estão no repositório de código aberto vLLM TPU-Inference.
- Nomes exatos dos cinco kernels: Multi-Head Latent Attention (MLA), Sliding-Window Attention MLA (MLA SWA), Masked Dense MLA, Sparse MLA e Streamindex TopK.
- Total de agentes por campanha (raiz mais subagentes): 208 no Carbon contra 334 no Hydrogen, razão de 1,61×.
- Tokens de saída (raciocínio mais resposta): 59,6 milhões no Carbon contra 202,1 milhões no Hydrogen, razão de 3,39×.
- Normalizando os cinco testes do Carbon para a mesma taxa de 85,7% de acerto de cache do Hydrogen, o custo total seria de cerca de $5.016.
- Chips disruptados caíram 41,8% na campanha de colocação de TPU, com todos os guardrails de disponibilidade e disruption passando.
- No subsistema de colocação, o ganho de +27,1% de throughput veio de replays de traços pareados com zero mudança nas decisões de colocação.
- Técnicas exatas de otimização no subsistema: içar checagens invariantes, guardar buscas em árvore em cache, remover alocações do caminho quente e fundir traversals de múltiplas passadas.
- Três regimes de avaliação do DPC4: núcleo único com largura de banda total, núcleo único com largura de banda limitada e multi-núcleo.
- O DPC4 aplica um teto fixo de armazenamento além do simulador e da suíte de traços.
- O critério exato de validação da régua: τ ≥ 0,5; abaixo disso, ou com inversão de classificação, o avaliador invalida a régua e o orquestrador manda reconstruí-la preservando o branch e as lições acumuladas.
- Pares de comparação com notas verdadeiras dentro do piso de ruído do benchmark são filtrados para que a oscilação de tempo não crie sinal falso.
