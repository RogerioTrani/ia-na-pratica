# Qwen 3 0,6B aprende a raciocinar sem cadeias anotadas

_2026-12-06 · reportagem_

O Google Research apresentou em 4 de dezembro de 2026 o commitment tuning: uma família de perdas de pós-treino, chamada J_Q, que reúne SFT e RLVR nas duas pontas de um eixo controlado por um único parâmetro, o comprometimento q. A leitura prática é direta: dá para ensinar um modelo a raciocinar usando apenas pares de pergunta e resposta, sem nenhuma cadeia de raciocínio anotada, desde que q seja alto o bastante para tirar o modelo do treino frio. Depois de ler esta apostila, você sabe diagnosticar se o seu problema é frio ou rótulo sujo, medindo o acerto em amostra única antes de gastar qualquer hora de anotação. Você também sabe quais limiares foram medidos em Qwen 3 0,6B, Qwen 3 8B e Gemma 4 E4B, quanto cada configuração perde quando 20% das respostas do treino são trocadas e por que o meio do eixo é o ponto de equilíbrio. E entende o que ainda é projeção teórica do que é resultado medido, para não levar número de benchmark para dentro de produção sem conferir.

## O contexto: dois estágios, um pré-requisído caro

![A receita padrão de pós-treino tem duas etapas: aquecimento com SFT e, depois, RLVR.](figuras/01-o-contexto-dois-estagios-um-pre-requisid.png)

_A receita padrão de pós-treino tem duas etapas: aquecimento com SFT e, depois, RLVR._

A receita padrão de pós-treino de um modelo de raciocínio tem duas etapas. Primeiro vem o aquecimento, normalmente supervised fine-tuning (SFT) sobre traços de raciocínio anotados, às vezes destilação ou prompting cuidadoso, que ensina o modelo a raciocinar passo a passo no formato exigido. Depois vem o reinforcement learning from verifiable rewards (RLVR), que melhora a acurácia na tarefa. A sequência é amplamente usada e funciona, mas deixa em aberto três perguntas que o anúncio do Google Research de 4 de dezembro de 2026 assume como ponto de partida: por que o RLVR estaciona sem o aquecimento de SFT, o que o SFT entrega que o reforço não entrega e por que as duas etapas rodem nessa ordem e não ao contrário.

Existe ainda uma condição prévia silenciosa: é preciso que existam traços de raciocínio limpos. Onde nenhum traço pode ser obtido, o aquecimento não tem com que se ajustar, e o RLVR sozinho estaciona quando o modelo quase nunca acerta de início. Quando os traços ou as respostas são sujos, o SFT ajusta o ruído — ele memoriza o erro junto com o padrão. São duas falhas com a mesma raiz, e o trabalho trata as duas como um único ajuste dentro da perda de treino.

Os dois problemas crescem conforme o pós-treino sai do texto. Em robótica, cross-modal control e ciência, o traço de raciocínio muitas vezes não é linguagem natural e é difícil de anotar: são os waypoints que um robô planeja antes de se mover, os cliques que um agente faz dentro de um aplicativo, a sequência de mudanças de ligação por trás de uma reação química. Anotar passo a passo custa caro, e onde não existe quem escreva esses traços a receita padrão simplesmente não parte.

A resposta vem de um único parâmetro, chamado comprometimento. A demonstração do anúncio é que, definido alto o bastante durante o commitment tuning, o modelo aprende a raciocinar a partir de pares pergunta-resposta, sem cadeias anotadas. Os experimentos apresentados cobrem pergunta e resposta em texto, e o método é descrito como projetado para funcionar também nos domínios mais difíceis citados acima.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## A família de perdas J_Q: o eixo com um só botão

O trabalho propõe as perdas J_Q, construídas sobre o logaritmo q de Tsallis, para unificar SFT e RLVR como duas pontas de um espectro. A família é indexada pelo comprometimento q, um escaluar entre 0 e 1. Não são duas funções de perda concorrentes: é uma função com um botão que desliza entre os extremos.

Em q = 0 a perda é o RLVR. Sob supervisão por igualdade exata (exact match), a probabilidade de acerto do modelo é igual à sua acurácia esperada, então maximizar essa probabilidade é reforço sobre uma recompensa verificável. É a ponta da exploração: o modelo vai atrás do que já consegue acertar.

Em q = 1 o objetivo passa a ser a log-verossimilhança da resposta correta com o traço de raciocínio marginalizado, tratado como variável latente. Aqui mora a diferença fina que explica o SFT: fazer SFT sobre traços anotados maximiza um limite inferior desse mesmo objetivo, só que com o traço fixado na anotação em vez de deixar o traço livre. Ou seja, SFT e probabilidade marginal não são parentes distantes — são a mesma conta com o traço preso ou solto.

O resultado é um contínuo entre uma perda de exploração (q = 0, RLVR) e uma perda de estimação de densidade (q = 1, log-probabilidade marginal). Todos os pontos ao longo do eixo compartilham a mesma direção de gradiente; o que o comprometimento altera é um único fator de escala por instância. Isso importa na prática porque trocar de q não muda o caminho do aprendizado, muda apenas quanto peso cada exemplo recebe.

Fonte: <https://arxiv.org/abs/2604.25907>

## O que o comprometimento faz com o gradiente

O parâmetro q define uma amplificação de gradiente por exemplo: a probabilidade de acerto elevada a menos q, ou P(acerto)^-q. O fator amplia o gradiente de cada exemplo de forma inversa à probabilidade atual de acerto, subindo o peso das respostas-alvo que o modelo hoje considera improváveis. É um puxão que recai justamente sobre as perguntas que o modelo está errando, e é isso que dá tração para começar a resolvê-las.

Um ajuste global de taxa de aprendizado não reproduz esse comportamento, porque move o passo de todos os exemplos juntos, enquanto o fator do comprometimento é por exemplo. É essa diferença que permite tratar um caso difícil específico sem arrastar o lote inteiro. No gráfico de amplificação, a razão entre o gradiente de cada perda e o do RL puro (REINFORCE, q = 0) aparece como reta de inclinação -q em eixos log-log, e essa ponderação se mantém sob otimizados adaptativos como Adam.

A ordem de grandeza ajuda a sentir o efeito. Num exemplo que o modelo quase nunca resolve, com probabilidade de sucesso em torno de 10^-9, valor medido na faixa do Qwen 3 0,6B sem prompt de tarefa, q = 1 amplifica o gradiente desse exemplo em um bilhão de vezes em relação ao RL. No mesmo regime, q = 0,75 amplifica cerca de 5,6 milhões de vezes. Numa pergunta financeira complexa do FinQA que o modelo nunca respondeu certo, a probabilidade de gerar o número correto é próxima de zero, e um passo de gradiente comum mal move o modelo.

No frio do Qwen 3 0,6B sem prompt, a probabilidade inicial de acerto medida pelo anúncio é de no máximo 10^-8 nas perguntas dos benchmarks — no máximo uma em cem milhões. É por isso que a amplificação importa tanto nesse ponto: sem ela, o sinal de treino simplesmente não chega.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## Comprometimento é o irmão de treino da temperatura de inferência

Uma analogia útil para fixar o conceito: comprometimento é o contraparte de treino da temperatura de inferência. No momento da amostragem, a temperatura define o quanto o modelo se prende à própria distribuição. Durante o treino, o comprometimento define o quanto cada atualização é puxada em direção a sinais de supervisão que o modelo ainda não produz — inclusive sinais que contradizem a previsão atual dele.

Comprometimento alto torna esse puxão forte, o que produz escape rápido do treino frio. Comprometimento alto fraco torna o puxão fraco, o que deixa o treino robusto a supervisão com ruído. É a mesma alavanca nos dois sentidos, e é por isso que o anúncio apresenta o eixo como fechado por ambas as pontas: em uma o modelo não sai do lugar, na outra ele grava o que era erro.

Pense no dial como uma escolha entre obedecer a rótulo e confiar no modelo. No fundo do eixo, o modelo só é recompensado pelo que ele mesmo já consegue acertar. No topo, ele é forçado em direção ao rótulo, quer o rótulo diga a verdade quer não. No meio, as duas forças coexistem com pesos diferentes.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## Por que o SFT vem antes do RL

Ver o fluxo de pós-treino como contínuo de comprometimento esclarece por que os fluxos padrão exigem que SFT preceda RL. As duas pontas do eixo diferem no tempo que levam para escapar do frio — o regime em que o modelo quase nunca produz resposta correta — e no que cada ponta paga pela velocidade.

O comprometimento alto escapa rápido. O tempo de escape cresce apenas logaritmicamente conforme a probabilidade inicial de sucesso cai em direção a zero, mas o custo é que a perda ajusta o sinal de treino exatamente como ele veio, erros incluídos. O comprometimento baixo é robusto a ruído justamente porque a perda limitada filtra supervisão corrompida; o preço é que o tempo de escape cresce pelo menos como o inverso da probabilidade inicial de sucesso, então um modelo frio quase não se move.

Essa assimetria explica a receita. SFT em comprometimento alto tira o modelo do frio. RLVR em comprometimento baixo vem depois porque a robustez a recompensa ruidosa só é útil quando o modelo já está no ar. Rodar na ordem inversa expõe os dois defeitos em sequência: em q = 0 o modelo mal escapa do frio e, em q = 1, passa a ficar exposto a memorizar ruído.

A leitura para quem treina é a mais concreta possível: o problema nunca foi a ordem SFT-then-RL como ritual, e sim o fato de o comprometimento alto estar na primeira etapa e o baixo na segunda. Se um só estágio pode entregar os dois efeitos, a ordem deixa de ser obrigatória.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## O GARL: um estágio só, a partir de pares entrada-saída

Montado o eixo, o salto abrupto do alto para o baixo deixa de ser o único caminho viável. Uma única configuração intermediária mantém amplificação suficiente para escapar do frio e continua robusta a ruído. Ela não precisa de cadeias de raciocínio anotadas porque a amplificação por exemplo faz o trabalho de escape que o SFT fazia.

O algoritmo resultante é o GARL, sigla de Gradient-Amplified RL: treina um modelo de raciocínio em um estágio só, a partir apenas de pares de entrada e saída. Ele é um estimador de Monte Carlo que amostra traços de raciocínio do próprio modelo, a amostragem da prior, e amplifica o gradiente de RL sobre esses traços pelo fator por exemplo já descrito, P(acerto)^-q. Exemplos que o modelo quase nunca acerta recebem muito mais peso, e o escape vem sem cadeia anotada e sem recompensa desenhada à mão.

Duas bordas do GARL valem memorizar, porque conectam o método ao que já existia. Em q = 1, o procedimento equivale a SFT sobre os traços que o próprio modelo amostrou, cada um ponderado pela probabilidade de levar à resposta correta — anotação humana saindo de cena, entrada no lugar. Conforme o comprometimento cai de 1 para 0, o GARL se move de SFT em direção a RL; em q = 0 ele reduz ao algoritmo VeriFree.

O ponto de projeto é que o método mira justamente os domínios onde as cadeias não existem. Nesses cenários a etapa de aquecimento não tem com que se ajustar, e uma perda de estágio único que escapa do frio usando só pares de entrada e saída abre um caminho que o fluxo padrão não oferece.

Fonte: <https://arxiv.org/abs/2604.25907>

## O teste congelado e os limiares por modelo

![Limiar de q para escapar do frio: 0,75 no Qwen 3 0,6B, 0,85 no Qwen 3 8B.](figuras/07-o-teste-congelado-e-os-limiares-por-mode.png)

_Limiar de q para escapar do frio: 0,75 no Qwen 3 0,6B, 0,85 no Qwen 3 8B._

O experimento central congela tudo: pergunta e resposta, sem prompt e sem cadeia. Nesse regime, o RLVR puro com Group Relative Policy Optimization (GRPO) nunca sai do chão em nenhum dos três modelos testados, registrando acurácia zero em FinQA, HotPotQA e MuSiQue. Não é queda parcial de desempenho: é zero.

A partir daí aparece um limiar, e ele é específico de cada modelo. No Qwen 3 0,6B, GARL em q até 0,5 compartilha o mesmo destino, enquanto q = 0,75 e acima escapa nos três benchmarks. No Qwen 3 8B o limiar sobe para q = 0,85. No Gemma 4 E4B o escape vem em q = 0,5 no FinQA e no HotPotQA e sobe para q = 0,75 no MuSiQue.

A observação empírica bate com a previsão teórica: o tempo de escape cresce rápido conforme o comprometimento encolhe, de modo que, para qualquer orçamento fixo de treino, existe um q crítico abaixo do qual o treino nunca escapa. Isso produz um limiar abrupto, e não uma queda suave de desempenho — detalhe que muda a forma como se procura o valor certo, porque ficar um degrau abaixo do necessário zera o resultado.

A a acurácia é medida em perguntas de teste reservadas, de três maneiras, e as três respondem coisas diferentes: uma única amostra, alguma amostra entre dezesseis e o voto da maioria entre dezesseis. Um método pode ser fraco em amostra única e forte em voto majoritário, e é isso que separa acerto aleatório de capacidade real de resolver.

- pass@1: com que frequência uma única amostra está correta.
- pass@16: com que frequência pelo menos uma entre 16 amostras está correta.
- maioria @16 (majority vote): com que frequência a resposta mais comum entre 16 amostras está correta.
- Qwen 3 0,6B: escapa a partir de q = 0,75; em 0,5 para baixo não escapa.
- Qwen 3 8B: o limiar sobe para q = 0,85.
- Gemma 4 E4B: q = 0,5 no FinQA e no HotPotQA, q = 0,75 no MuSiQue.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## GARL sem prompt contra GRPO com prompt

O GARL não precisa dos remédios padrão de cold start que dependem de conhecimento prévio da tarefa, como prompting e recompensa redesenhada (reward shaping). A comparação relevante é contra a linha de base forte: GRPO treinando com as duas coisas, e ainda treinando diretamente sobre a recompensa usada na avaliação.

Ainda assim, com q escolhido em dados de validação, o GARL pontua mais alto em maioria @16 e em pass@16 para cada modelo e cada benchmark testados. A vantagem em maioria @16 vai de +1,5 a +2,0 pontos no Qwen 3 0,6B, de +3,7 a +6,9 no Qwen 3 8B e de +2,8 a +29,7 no Gemma 4 E4B. A vantagem em pass@16 é maior, de +3,6 a +43,6.

Esses números são pontos de acurácia nos critérios citados, no recorte medido: treino frio, sem prompt de tarefa, nos três benchmarks e nos três modelos. Não se conclui deles ranking geral entre GRPO e GARL fora dessa configuração, nem ganho em outra tarefa, nem vantagem em pass@1, que é outro eixo de medição. O resultado mais forte é o do Gemma 4 E4B no intervalo de maioria @16, justamente o modelo em que a dispersão entre benchmarks aparece maior.

O recorte importa porque inverte a intuição comum de que abrir mão de prompt e de recompensa desenhada custa desempenho. Aqui a etapa de aquecimento é que foi embora, e a amplificação de gradiente assumiu o lugar dela.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## O limite: comprometimento alto grava o ruído

A assimetria de tempo de escape tem uma imagem espelhada. O comprometimento baixo escapa lentamente do frio exatamente porque sua perda limitada se recusa a correr atrás de alvos de baixa probabilidade. Essa mesma recusa deveria fazê-lo ignorar supervisão corrompida, porque um exemplo com rótulo errado é, para o modelo, apenas mais um alvo de baixa probabilidade em que a perda limitada se recusa a se comprometer. Já o comprometimento alto, que escapa rápido puxando forte o que lhe mandam, deveria memorizar essa corrupção com a mesma facilidade com que aprende sinal verdadeiro. A teoria prevê, então, uma ordem de robustez oposta à ordem de escape: a ponta que escapa mais rápido é a mais frágil a ruído.

O teste fez isso direto na supervisão do FinQA: em 20% dos exemplos de treino, a resposta foi substituída pela resposta de outra pergunta de treino. O Qwen 3 0,6B foi treinado do frio em q = 1 e em q = 0,75, as duas configurações que escapam do frio nessa escala, e cada uma foi comparada com o mesmo q treinado em dados limpos.

Em q = 1 a degradação foi marcada: pass@1 caiu 29% no relativo, saindo de 21,9 para 15,6; pass@16 caiu 12%; maioria @16 caiu 19%. Em q = 0,75 a mesma corrupção custou no máximo 3% de queda relativa em qualquer métrica.

Junto com a transição de fase, isso fecha o eixo pelos dois lados: q = 1 escapa do frio mas ajusta o ruído, e q até 0,5 não escapa nessa escala. No meio, q = 0,75 leva os dois — escapa do frio e quase não se move com 20% de rótulo errado. É por isso que o valor não é um detalhe de implementação: ele é a troca explícita entre velocidade de escape e imunidade a dado sujo.

- 20% é a fração de exemplos de treino do FinQA que teve a resposta trocada pela resposta de outra pergunta.
- q = 1: pass@1 cai 29% relativo (21,9 para 15,6), pass@16 cai 12%, maioria @16 cai 19%.
- q = 0,75: queda de no máximo 3% relativo em qualquer métrica.
- Qwen 3 0,6B: resultado de pass@1 é média de até três sementes; as demais barras são execuções únicas.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## Como funciona na prática

Imagine que você tem o Qwen 3 0,6B e uma pergunta financeira do FinQA que o modelo nunca acertou. O alvo é um número, e a chance de o modelo gerar o número certo hoje é próxima de zero. Um passo de gradiente comum mal move esse exemplo: o sinal existe, mas é fraco demais para produzir mudança observável. É o que o anúncio chama de treino frio, medido em no máximo uma em cem milhões nesse modelo sem prompt de tarefa.

Agora coloque o mesmo exemplo no eixo de comprometimento. O gradiente daquele caso é multiplicado pelo inverso da probabilidade de acerto elevado a q. Em q = 1, com probabilidade de sucesso na faixa de 10^-9, a amplificação chega a um bilhão de vezes em relação ao RL puro. Em q = 0,75, o mesmo exemplo recebe cerca de 5,6 milhões de vezes mais tração. O modelo passa a conseguir aprender a partir de um exemplo que antes era invisível para o treino — sem que ninguém precise ter escrito o passo a passo da solução.

O passo seguinte é o que muda a decisão de projeto. Suponha que parte das suas respostas esteja errada, como no teste do anúncio, em que 20% das respostas do FinQA foram trocadas pela resposta de outra pergunta. Rodando em q = 1, o ganho de escape vem junto de memorização: o pass@1 cai de 21,9 para 15,6, uma queda de 29% no relativo. Rodando em q = 0,75, o escape continua acontecendo e a queda fica em no máximo 3%. O meio do eixo é o ponto em que a amplificação ainda é forte o suficiente para sair do frio e a perda ainda é limitada o bastante para recusar rótulo improvável demais.

O exemplo termina com a comparação que o anúncio monta: do outro lado da mesa está o GRPO treinado com prompt e recompensa redesenhada, ou seja, com os dois remédios que dependem de conhecimento prévio da tarefa. O GARL treinado sem prompt, só em pares pergunta-resposta, supera essa linha de base em maioria @16 e pass@16 em todos os modelos e benchmarks testados, mesmo com o GRPO treinando diretamente sobre a recompensa avaliada.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## Linha do tempo

- Antes deste trabalho, o logaritmo q de Tsallis já era usado em aprendizado de máquina para substituir o logaritmo natural na entropia cruzada, em classificação robusta.
- Receita vigente: SFT sobre traços de raciocínio anotados, seguido de RLVR com recompensa verificável — receita eficaz, mas dependente de que existam traços limpos.
- O estudo propõe as perdas J_Q e o parâmetro de comprometimento q, unificando as duas etapas como pontas de um mesmo eixo.
- 4 de dezembro de 2026: o Google Research publica o anúncio do commitment tuning, com o algoritmo GARL de estágio único, os limiares de escape medidos em Qwen 3 0,6B, Qwen 3 8B e Gemma 4 E4B e o teste de rótulo sujo no FinQA.
- No mesmo anúncio, o trabalho completo é disponibilizado no arXiv como How Fast Should a Model Commit to Supervision? Training Reasoning Models on the Tsallis Loss Continuum.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## Quem ganha e quem perde

Ganha quem tem pares de entrada e saída mas não tem traços anotáveis. Os casos citados no anúncio são exatamente esses: os waypoints que um robô planeja antes de se mover, os cliques que um agente faz num aplicativo e a sequência de mudanças de ligação de uma reação química. Nesses domínios a etapa de aquecimento não tem com que se ajustar, e uma perda de estágio único abre um caminho que o fluxo padrão não oferece. Ganha também quem depende de anotação terceirizada: o pré-requisito de ter cadeias limpas escritas por alguém deixa de existir, e o custo que ela carrega cai junto.

Ganha ainda quem trabalha com modelo pequeno em tarefa difícil. No Qwen 3 0,6B sem prompt, o RLVR puro com GRPO não sai de acurácia zero em FinQA, HotPotQA e MuSiQue, e só escapa a partir de q = 0,75. Sem o eixo de comprometimento, esse modelo simplesmente não entra em treino útil nesse tipo de dado.

Perde o monopólio da ordem obrigatória: a sequência SFT-then-RL deixa de ser lei e passa a ser um atalho válido para atravessar o eixo de q. Perdem também o prompting e a recompensa desenhada como remédio padrão de cold start, que são justamente os dois recursos que a linha de base de GRPO precisou usar para, ainda assim, ficar abaixo do GARL em maioria @16 e pass@16 nos testes apresentados.

Ninguém leva isso de graça. O q é mais um hiperparâmetro a escolher em dados de validação, o limiar é específico de modelo e de benchmark, e o lado alto do eixo continua punindo dado sujo com memorização. Um modelo maior pode exigir comprometimento maior, não menor: no Qwen 3 8B o escape veio em 0,85.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## O que ainda não se sabe

É preciso separar o que foi medido do que é desenho. Os resultados apresentados são de pergunta e resposta em texto, nos modelos Qwen 3 nas variantes 0,6B e 8B e Gemma 4 E4B, nos benchmarks FinQA, HotPotQA e MuSiQue. A extensão para robótica, controle multimodal e ciência aparece como o alvo para o qual o método foi projetado, não como resultado medido neste conjunto de experimentos.

O limiar não é transferível. q = 0,75 resolveu no Qwen 3 0,6B nos três benchmarks; no Qwen 3 8B foi preciso 0,85; no Gemma 4 E4B bastou 0,5 no FinQA e no HotPotQA e foi preciso 0,75 no MuSiQue. Como o escape tem forma de transição abrupta, copiar o valor de outro modelo pode não dar desempenho pior — pode dar acurácia zero. O valor certo é escolhido em dados de validação seus.

O teste de ruído tem recorte estreito: foi aplicado no FinQA, com 20% das respostas substituídas, e só no Qwen 3 0,6B. As quedas de 12% a 29% em q = 1 e de no máximo 3% em q = 0,75 valem para esse cenário. A relação geral — ponta alta grava ruído, ponta baixa filtra — é o que a teoria prevê e o experimento sustentou; a magnitude exata em outro dataset não está dada.

O anúncio descreve o método e os resultados, mas até aqui não liberou um repositório de código oficial dedicado ao GARL. Quem quiser reproduzir o procedimento trabalha a partir da descrição no post e no paper.

Por fim, os números são acurácia em perguntas de teste reservadas, e a maioria das barras apresentadas vem de execução única. Antes de levar a configuração para produção, a decisão continua pedindo revisão humana sobre o seu próprio conjunto de dados, medindo as três métricas no seu domínio, porque o comportamento do modelo fora dos benchmarks testados é hipótese, não resultado.

- Fato medido: acurácia zero do GRPO puro sem prompt em FinQA, HotPotQA e MuSiQue, nos três modelos.
- Fato medido: limiares de escape 0,75 no Qwen 3 0,6B, 0,85 no Qwen 3 8B e 0,5/0,75 no Gemma 4 E4B conforme o benchmark.
- Fato medido: queda relativa de 12% a 29% em q = 1 e de no máximo 3% em q = 0,75 no teste de 20% de rótulo trocado no FinQA.
- Previsão teórica confirmada pelo experimento: tempo de escape cresce logaritmicamente no topo do eixo e pelo menos como o inverso da probabilidade inicial na base, e a robustez a ruído segue a ordem oposta.
- Projeção de escopo, ainda não medida neste trabalho: funcionamento em robótica, controle multimodal e ciência, onde o traço não é linguagem natural.
- Sem repositório de código oficial do GARL publicado junto com o anúncio.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## O que você pode fazer

A sequência abaixo parte do diagnóstico e termina na escolha de q. A ordem importa: medir antes de anotar é o que evita gastar horas de curadoria num problema que era de frio, não de qualidade de rótulo.

1. Faça o diagnóstico de frio. Rode o modelo no seu próprio par de pergunta e resposta, sem prompt de tarefa e sem cadeia de racione um número de acerto em amostra única (pass@1). No Qwen 3 0,6B sem prompt, o anúncio mediu no máximo uma em cem milhões — se você chegar perto de zero, o problema é frio, não capacidade do modelo.
2. Meça as três métricas antes de anotar qualquer cadeia: pass@1, pass@16 e maioria @16. Resultado esperado: você consegue dizer se o modelo nunca chega à resposta certa ou se chega, mas não de forma consistente, o que leva a decisões diferentes sobre q.
3. Se a chance de acerto é minúscula, suba o comprometimento. Se o rótulo é duvidoso, fique no meio termo. No Qwen 3 0,6B, q = 0,75 entregou os dois: escapou do frio e teve queda de no máximo 3% com 20% de resposta trocada.
4. Valide o limiar no seu modelo, não no do anúncio. Repita a varredura de q esperando transição abrupta: no Qwen 3 0,6B nada escapou em q até 0,5 e tudo escapou em 0,75; no Qwen 3 8B foi preciso 0,85; no Gemma 4 E4B, 0,5 bastou no FinQA e no HotPotQA e foi preciso 0,75 no MuSiQue. Resultado esperado: um valor mínimo de q acima do qual a acurácia sai de zero.
5. Escolha q em dados de validação e monte a linha de base completa antes de comparar. A comparação feita no anúncio foi GARL sem prompt contra GRPO com prompt e recompensa redesenhada, em maioria @16 e pass@16. Resultado esperado: números seu nos mesmos dois critérios, não só em pass@1.
6. Teste a tolerância a rótulo sujo antes de subir demais o q. Reproduza o procedimento do anúncio no seu dado: substitua a resposta de uma fração dos exemplos de treino pela resposta de outra pergunta, o teste usou 20%, e compare cada q treinado com o mesmo q em dado limpo. Resultado esperado: queda pequena em q intermediário e queda grande em q = 1, que foi de 12% a 29% no FinQA.
7. Não invirta a receita antiga sem necessidade. Se você decidir manter dois estágios, lembre do motivo medido: SFT em comprometimento alto tira o modelo do frio e RLVR em comprometimento baixo só protege de recompensa ruidosa depois que o modelo já está no ar.
8. Confira o que é resultado publicado antes de copiar a configuração. Os números desta apostila vêm do anúncio do Google Research e do paper no arXiv, medidos em texto; para o seu domínio, eles são ponto de partida e não garantia.

Fonte: <https://arxiv.org/abs/2604.25907>

## Glossário

- Comprometimento (q): parâmetro escalar entre 0 e 1 que indexa a família de perdas J_Q e decide quanto peso cada exemplo recebe no treino.
- Cold start (treino frio): regime em que o modelo quase nunca produz resposta correta, e por isso o sinal de reforço não tem com o que trabalhar.
- SFT (supervised fine-tuning): ajuste supervisionado sobre traços de raciocínio anotados, que ensina o passo a passo no formato exigido.
- RLVR (reinforcement learning from verifiable rewards): reforço sobre recompensa verificável, aquela que pode ser checada automaticamente contra a resposta certa.
- Traço de raciocínio anotado: passo a passo da solução escrito por alguém (ou destilado de outro modelo) para servir de alvo no SFT.
- J_Q: família de perdas de pós-treino construída sobre o logaritmo q de Tsallis, que trata SFT e RLVR como pontas de um mesmo eixo.
- Logaritmo q de Tsallis: generalização do logaritmo natural já usada em classificação robusta para substituir o logaritmo comum na entropia cruzada.
- Probabilidade marginal do alvo: verossimilhança da resposta correta somando sobre todos os traços possíveis, em vez de fixar um traço.
- GARL (Gradient-Amplified RL): algoritmo de um estágio só, estimador de Monte Carlo que amostra traços do próprio modelo e amplifica o gradiente de RL por P(acerto)^-q.
- VeriFree: algoritmo ao qual o GARL se reduz na base do eixo, em q = 0.
- GRPO (Group Relative Policy Optimization): método de reforço usado como linha de base nos testes, aqui treinado com prompt e recompensa redesenhada.
- Recompensa verificável: sinal de acerto que pode ser conferido automaticamente, como igualdade exata com a resposta esperada.
- Recompensa redesenhada (reward shaping): ajuste manual da função de recompensa para dar sinal ao modelo quando o acerto puro é raro.
- pass@1: frequência com que uma única amostra do modelo está correta.
- pass@16: frequência com que pelo menos uma entre 16 amostras está correta.
- Maioria @16 (majority vote): frequência com que a resposta mais comum entre 16 amostras está correta.
- FinQA, HotPotQA e MuSiQue: os três benchmarks de pergunta e resposta em texto usados nos testes de escape do frio; o FinQA foi também o do teste de rótulo sujo.
- Exact-match supervision: supervisão em que o acerto é decidido por igualdade exata com a resposta-alvo, o que torna a probabilidade de acerto igual à acurácia esperada.
- REINFORCE: forma básica de otimização por reforço, o q = 0 contra o qual a amplificação de gradiente é medida.
- Adam: otimizado adaptativo sob o qual a ponderação por exemplo do comprometimento se mantém.
- Temperatura de inferência: parâmetro de amostragem que define o quanto o modelo se prende à própria distribuição no momento de gerar.
- Cross-modal control: controle que combina modalidades, como decidir cliques de um agente dentro de um aplicativo, onde o traço de raciocínio não é texto.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## Para onde ir depois

- Leia o anúncio do Google Research com a explicação do eixo de comprometimento, os gráficos de transição de fase e de ruído: research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales
- Leia o trabalho completo no arXiv, How Fast Should a Model Commit to Supervision? Training Reasoning Models on the Tsallis Loss Continuum: arxiv.org/abs/2604.25907
- Pegue os modelos usados nos testes nas páginas oficiais: huggingface.co/Qwen/Qwen3-0.6B, huggingface.co/Qwen/Qwen3-8B e huggingface.co/google/gemma-4-E4B
- Pratique o diagnóstico: escolha vinte pares pergunta-resposta do seu domínio, rode sem prompt de tarefa e anote o pass@1. É esse número que decide se o seu gargalo é frio.
- Pratique a escolha de q: varie o comprometimento em degraus (0,5, 0,75, 0,85) no seu modelo e procure o ponto em que a acurácia deixa de ser zero.
- Pratique a resistência a ruído: corrompa 20% das respostas do seu conjunto de treino trocando-as por respostas de outras perguntas e compare q = 1 com q = 0,75 no seu dado.

Fonte: <https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/>

## Além do vídeo

- No gráfico de transição de fase, linhas verticais marcam o limiar específico de cada modelo e linhas horizontais tracejadas marcam a linha de base do GRPO treinado com prompt e recompensa redesenhada.
- No gráfico de ruído, as barras de erro correspondem a ±1 desvio padrão sobre 3 sementes, e todas as demais barras são execuções únicas.
- O anúncio tem uma versão HTML do paper em arxiv.org/html/2604.25907v1.
- O post é etiquetado como General Science, Machine Intelligence e Natural Language Processing.
- A página do anúncio lista, na mesma semana, outros posts: MedGemma 2 em 3 de dezembro de 2026, Verifiable Social Reasoning for LLM Assistants em 25 de novembro de 2026 e a evolução do Duplex para chamadas no Gemini em 20 de novembro de 2026.
