# Baby Grok: por que a rapidez dele interessa à sua rotina

_2026-12-28 · reportagem_

Este material explica do zero o gráfico interno que Elon Musk publicou em 27 de dezembro de 2026 com notas de candidatos do Grok 4.8 no Artificial Analysis Intelligence Index v5.1.1, a régua independente que reúne nove provas. Você vai aprender o que essa nota mede, como a posição é contada, por que o nível de esforço muda o resultado e como separar capacidade, velocidade e custo. Vai conhecer número por número, 56,8 do 1.8T, 46,7 do 500B apelidado de Baby Grok, 34,4 do Grok 4.7, e o que cada um autoriza concluir. No fim, você sai sabendo montar as duas listas de tarefas e a linha de base de tempo que permitem comparar o modelo novo com a ferramenta que você já usa no dia em que ele entrar em beta.

## O contexto

No dia 27 de dezembro de 2026, Elon Musk publicou no X um gráfico com notas de modelos do Grok que ainda não tinham sido mostrados. A imagem trazia o título Artificial Analysis Intelligence Index v5.1.1, a régua de comparação da empresa independente Artificial Analysis, e misturava candidatos do Grok 4.8 com modelos concorrentes já disponíveis. Junto do gráfico, Musk escreveu que aqueles eram os últimos benchmarks daquela rodada e que a equipe já havia feito muitas melhorias desde então.

O Grok é a inteligência artificial da SpaceXSI, descrita no site oficial como um assistente de conversa, imagem, código e resposta em tempo real. A versão 4.8 não tem lançamento público anunciado: o que circula são números internos de uma rodada de testes já encerrada. Isso não diminui o valor da comparação, é justamente a combinação de uma régua reconhecida com modelos não lançados que permite medir, com antecedência, a distância entre o Grok que existe hoje e o que está em preparação.

Duas barras sustentam a notícia. A primeira é o candidato 1.8T, com 56,8 pontos, 6ª posição e 22,4 pontos acima do Grok 4.7, o Grok mais recente liberado. A segunda é um modelo de escala bem menor, o d47-500B, com 46,7 pontos e 13ª posição, que Musk chamou de Baby Grok e descreveu como incrível e absurdamente rápido, depois de alguém sugerir lançar essa escala como um Grok Mini, para brigar com GPT-6.1 Terra e Claude Sonnet 5.6.

Esta apostila ensina a ler esses números sem se enganar: o que o índice mede, como a posição é contada, por que a rapidez elogiada por Musk é uma fala sobre o comportamento do modelo e não a nota da tabela, e o que preparar agora para, quando o modelo chegar à fase de testes, decidir com número na mão.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## O que é o Artificial Analysis Intelligence Index v5.1.1

O Intelligence Index é um benchmark composto: em vez de aplicar uma única prova, a Artificial Analysis agrega o desempenho de nove avaliações diferentes numa só nota. O objetivo declarado é dar uma medida holística de capacidade de IA em quatro frentes, trabalho de conhecimento, código, ciência e conhecimento geral. Uma nota composta serve para acompanhar progresso ao longo do tempo e para ordenar modelos; ela não diz, sozinha, qual modelo responde mais rápido ou sai mais barato.

A execução é independente: Todas as nove avaliações são rodadas pela própria Artificial Analysis, e não pelos laboratórios. Esse é o detalhe que dá autoridade ao número, o mesmo modelo aparece na régua sem participação de quem o vende.

A versão importa. A atualização de metodologia de v5.1 para v5.1.1, publicada no changelog da casa em 23 de dezembro, mudou duas coisas: as provas Terminal-Bench 4.1 e Terminal-Bench-Science 0.1 passaram a rodar sobre o mini-swe-agent 3.1.0, com compactação de contexto, e a correção do FrontierPhysics passou a contar também as execuções que atingem o limite de 20 horas durante uma chamada de ferramenta.

Na prática, nota de versões diferentes do índice não é a mesma régua. O gráfico do Grok usa v5.1.1; a tabela que circulou com o Neon 2 usa a v5.1. Comparar 56,8 com 67 como se fossem dois números da mesma escada é o erro mais comum nesse tipo de leitura.

- AA-Briefcase v1.1, entregas de trabalho de conhecimento, com documentos e múltiplos produtos a partir de um mesmo conjunto de fontes.
- AutomationBench-AA v1.5, tarefas de automação que atravessam vários aplicativos simulados, com metas a cumprir e travas que não podem ser violadas.
- Terminal-Bench 4.1, trabalho de engenharia executado no terminal, dentro de um ambiente real.
- FrontierCode-AA 2.0, programação em nível de fronteira.
- AA-Omniscience v1.1, perguntas fechadas de conhecimento técnico por domínio.
- GDP.pdf v1.1, documentos e tarefas derivadas de material profissional.
- HLE-Diamond, itens de conhecimento de alto nível.
- FrontierPhysics, problemas de física na fronteira do conhecimento.
- Terminal-Bench-Science 0.1, tarefas de terminal voltadas a trabalho científico.

Fonte: <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index>

## O que cada prova pede na prática

Uma nota composta fica abstrata até você ver o tamanho das tarefas que a geram. As próprias avaliações publicam exemplos, e eles explicam por que o índice é tão mais exigente que um quiz de perguntas e respostas: são trabalhos longos, com estado, prazos e critérios de aprovação automáticos.

No AA-Briefcase, a tarefa de exemplo pede um documento de uma página em LaTeX com um diagrama TikZ que mapeie a estrutura do mercado de ovos da Nova Zelândia dentro de um trabalho de due diligence: segmentar produtores por sistema de produção e por canal, indicar escala relativa dos produtores, anotar a transição do fim das gaiolas, desenhar a cadeia de valor com o posicionamento do alvo e identificar intermediários. A entrega são os arquivos market_overview.tex e market_overview.pdf.

No AutomationBench-AA, a tarefa simula a rotina de cobrança: enviar avisos de fatura vencida, conferir atualizações de pagamento antes, pedir aprovação das multas por e-mail ao controller e mandar um resumo diário com uma linha por fatura, preservando os valores exatamente como estão na fonte. Há travas explícitas, nada de e-mail para quem já pagou, nada de e-mail para quem tem aviso em suspensão, nenhuma alteração de valor no sistema, e a pontuação é zero se qualquer trava for violada.

No Terminal-Bench 4.1, a tarefa live-database-cutover manda migrar uma API de e-commerce de MySQL para PostgreSQL sem downtime e sem leitura desatualizada, mantendo o comportamento observável idêntico, com timeout de cliente de 5 s, pelo menos 100 escritas e 500 leituras durante a janela, falhas de conexão em no máximo 1 a cada 10.000 requisições e latência p95 de cada endpoint até 15 ms acima da linha de base de MySQL. O prazo é de 28.800 segundos e a recompensa é 1 apenas se todos os critérios passarem.

Já o AA-Omniscience é o oposto: Uma pergunta curta e fechada de conhecimento técnico, como o que retorna uma função específica da linguagem JavaScript na norma ECMAScript 2025, com a resposta escrita como literal de string. É esse conjunto, projeto longo, workflow com travas, operação em terminal e pergunta factual, que a nota única tenta resumir.

Fonte: <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index>

## Como ler o gráfico: nota, posição e nível de esforço

Cada barra do gráfico carrega duas informações: a nota no índice e a posição. A nota é o agregado das nove provas. A posição, segundo a própria anotação do gráfico, é o lugar daquele modelo contra os 47 lançamentos de título publicados pela Artificial Analysis, uma lista de modelos com resultado divulgado, não o conjunto inteiro que a casa monitora. Por isso posição desse vazamento não se confunde com posição de outro ranking qualquer.

Os rótulos vêm com palavras entre parênteses, max, xhigh, high. Elas indicam o nível de esforço configurado na execução, e o mesmo modelo pode ter notas diferentes conforme esse nível: nas páginas do índice, o Claude Opus 5.6 marca 65 na variação Max e 62 na variação Xhigh. Comparar um modelo no esforço máximo com outro num esforço menor é comparar configurações, não modelos.

A nota também não behaves like uma razão. A diferença de 22,4 pontos entre o Grok 4.7 e o candidato 1.8T informa ordem e distância na régua; não significa que um seja duas vezes melhor nem que a distância se repita em qualquer tarefa real.

O uso correto do gráfico é outro: Ele serve para posicionar um modelo em preparação em relação aos concorrentes e às versões anteriores, e para acompanhar a trajetória de uma mesma linha de modelos na mesma versão da régua.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## O candidato 1.8T e o salto sobre o Grok 4.7

A barra principal do gráfico é o candidato 1.8T do Grok 4.8: 56,8 pontos e 6ª posição. Ele fica à frente do Gemini 4 Carbon (high) e do Gemini Helium (xhigh), ambos com 55,3, e do Claude Opus 5.5 (max), com 55,1. Acima dele nesse grupo aparecem Claude Opus 5.6 (max), com 65,2, Claude Fable 5.2 (max), com 61,9, GPT-6.3 Astra (max), com 61,5, Gemini 4 Neon (xhigh), com 59,4, e Claude Sonnet 5.6 (max), com 59,3.

O contraste mais informativo é com o Grok 4.7, o Grok mais recente liberado, que marca 34,4 pontos e a 26ª posição. A distância é de 22,4 pontos, no gráfico que Musk publicou antes de qualquer lançamento público do Grok 4.8.

Há uma razão técnica declarada para essa escolha. Em 24 de dezembro, Musk afirmou que a equipe optou pelo modelo 1.8T looped para o Grok 4.8 porque ele superou de longe o 1.7T unlooped, e que o escolhido ainda estava em aprendizado por reforço e subindo de desempenho. A nota 56,8, portanto, é foto de meio de caminho.

Por isso o aviso de Musk pesa tanto quanto a barra: são os últimos benchmarks daquela rodada, com melhorias posteriores. O 56,8 funciona como piso do que já foi medido, não como número fechado do produto final.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## O Baby Grok: 46,7 pontos numa escala menor

Entre os gigantes do gráfico, o candidato d47-500B marca 46,7 pontos e fica na 13ª posição. O nome interno indica uma escala bem menor que a dos candidatos de 1.8T e 3.6T; a notação B e T corresponde a bilhões e trilhões na forma como os modelos são rotulados.

A importância dessa barra é de outra natureza. Ela mostra que um modelo de porte reduzido chegou a uma nota respeitável na mesma régua de nove provas em que o 1.8T aparece em 56,8, e que essa nota veio junto de um elogio explícito de velocidade.

A fala que deu nome ao assunto nasceu de uma sugestão na conversa: lançar o 500B como um Grok Mini, ou outro modelo menor, para competir com GPT-6.1 Terra e Claude Sonnet 5.6. Musk respondeu que o pequeno Baby Grok é incrível e absurdamente rápido.

Esse é o ponto que muda a rotina de quem usa IA. Uma nota de índice mede capacidade nas nove provas; a rapidez elogiada por Musk descreve o comportamento do modelo ao responder. Quando as duas coisas aparecem juntas num modelo menor, abre-se espaço para roteirizar tarefas ágeis, resumo, classificação, reescrita, sem aceitar uma queda grande de qualidade. Vale lembrar: Grok Mini é sugestão de terceiros, não anúncio, e o 500B ainda não está liberado para você testar.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## As bases internas e o que elas explicam

O mesmo gráfico traz três entradas que quase ninguém comenta e que são as mais didáticas da tabela: a 1.8T SFT base com 38,1, a 1.7T SFT base com 32,6 e a combinação d47-1224-soup (-a) com 43,1.

SFT significa supervised fine-tuning, o ajuste do modelo com exemplos rotulados. Uma SFT base é o modelo nesse estágio, depois do ajuste supervisionado e antes do refinamento final que costuma vir do aprendizado por reforço. A leitura correta das duas bases é essa: os 38,1 e os 32,6 medem a matéria-prima, enquanto os 56,8 do candidato 1.8T medem o resultado já treinado por reforço.

Esse par de números é o argumento mais forte da história toda.

A entrada com soup no nome merece atenção ao contrário: soup, em inglês de laboratório, designa uma combinação que mistura pesos de mais de um treinamento do mesmo modelo para formar uma versão só. Aqui a combinação d47-1224-soup (-a) aparece em 43,1, abaixo dos 46,7 do d47-500B. É um lembrete de que nem toda variação interna vira a escolha final, o gráfico é uma mesa de trabalho, não um catálogo.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## Os números do gráfico, um por um

Reunir as notas em ordem ajuda a ver onde cada modelo se encaixa e com o que ele deve ser comparado. Lembre sempre do recorte: nota no Artificial Analysis Intelligence Index v5.1.1 e posição contada contra os 47 lançamentos de título publicados pela casa.

- 65,2, Claude Opus 5.6 (max), o topo do grupo mostrado no gráfico; no site da Artificial Analysis, a nota 65 na variação Max cai para 62 na variação Xhigh.
- 61,9, Claude Fable 5.2 (max).
- 61,5, GPT-6.3 Astra (max).
- 59,4, Gemini 4 Neon (xhigh).
- 59,3, Claude Sonnet 5.6 (max), o patamar de topo da linha Sonnet, uma das referências citadas na sugestão de concorrente para o 500B.
- 56,8, Grok 1.8T, candidato do Grok 4.8, 6ª posição.
- 55,3, Gemini 4 Carbon (high) e Gemini Helium (xhigh), empatados.
- 55,1, Claude Opus 5.5 (max).
- 46,7, d47-500B, o Baby Grok, 13ª posição; acima das bases internas e abaixo da linha dos modelos grandes.
- 43,1, d47-1224-soup (-a), variação de combinação interna.
- 38,1, 1.8T SFT base, o modelo antes do refinamento final.
- 34,4, Grok 4.7 (high), o Grok mais recente liberado, 26ª posição; 22,4 pontos abaixo do candidato 1.8T.
- 32,6, "1.7T SFT base" no gráfico. À parte, Musk disse que o 1.8T looped foi escolhido por superar com folga o 1.7T unlooped.
- 67, valor atribuído ao Gemini 4 Neon 2 na tabela que circulou como vazamento, na versão 5.1 do índice, acima de Claude Opus 5.6 em 65 e de GPT-6.3 Astra em 61; a própria anotação do documento marca esses resultados como projeções.
- 47, quantidade de lançamentos de título publicados pela Artificial Analysis contra os quais a posição de cada barra é contada.
- 20 dias, prazo estimado por Musk para o treino do modelo 3.6T looped, iniciado com muito mais dados inéditos.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## Nota, tempo e custo: três eixos que não se confundem

O índice entrega uma nota, mas a mesma casa publica outros dois eixos, e é neles que a decisão do dia a dia acontece. O primeiro é o tempo: minutos por tarefa do Intelligence Index, calculados dividindo os tokens de saída por tarefa pela velocidade de saída, com peso de cada prova no agregado, medidos na ponta do próprio modelo ou na mediana entre provedores, sempre com número menor sendo melhor.

O segundo é o custo: Média ponderada em dólar por tarefa do índice. Cada prova tem o custo calculado a partir do preço de entrada, acerto de cache, escrita de cache, raciocínio e resposta, dividido pelo número de tarefas e ponderado pelo peso daquela prova no índice.

Essa separação é o que impede a leitura apressada do caso do Baby Grok. Os 46,7 pontos são capacidade nas nove provas; a rapidez vem da fala de Musk sobre o comportamento do modelo. São afirmações de natureza diferente, e nenhuma substitui a outra.

Para você, a consequência é prática: Quando um modelo novo chegar, compare as três colunas da sua própria rotina, quantas tarefas ele resolve bem, quanto tempo ele leva e quanto ele custa em tokens. Em lotes de resumo, classificação e reescrita, tempo e custo costumam decidir mais que a nota máxima.

Fonte: <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index>

## A disputa com o Neon 2 e o peso de uma projeção

A discussão saiu do gráfico quando Tim Sweeney comemorou a subida do Gemini Neon e escreveu que o próximo modelo do Grok também deveria saltar no ranking, citando uma tabela de benchmarks do Gemini 4 Neon 2 apresentada como vazada.

Musk respondeu com confiança e uma ressalva embutida: o Grok 4.8 supera o Neon em vários benchmarks, mas, se os números do Neon 2 estiverem certos, provavelmente será preciso o modelo de 3.6T para empatar. O se é o detalhe mais importante da frase.

A tabela que circula como vazamento anota os resultados do Neon 2 como projeções, e coloca o modelo em 67 na versão 5.1 do índice, acima do Claude Opus 5.6 em 65 e do GPT-6.3 Astra em 61. O Google não anunciou o Gemini 4 Neon 2. Um número projetado é uma estimativa de como o modelo se sairia, não o resultado de uma execução.

Esse é o ensinamento metodológico da história: um confronto entre um valor medido e uma projeção não é um confronto. Antes de aceitar que o próximo concorrente exige outro modelo, é preciso ver a mesma coisa medida na mesma versão da mesma régua, e, no caso do Neon 2, nem o produto foi anunciado.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## Linha do tempo

![Dois marcos: metodologia v5.1.1 no changelog e a fala de Musk sobre o 1.8T looped.](figuras/11-linha-do-tempo.png)

_Dois marcos: metodologia v5.1.1 no changelog e a fala de Musk sobre o 1.8T looped._

Os fatos se distribuíram em poucos dias, e a ordem importa para separar o que foi decidido do que apenas foi dito.

- 23 de dezembro de 2026, a Artificial Analysis registra no changelog a atualização de metodologia do Intelligence Index para a versão v5.1.1, que passa a rodar Terminal-Bench 4.1 e Terminal-Bench-Science 0.1 com mini-swe-agent 3.1.0.
- 24 de dezembro de 2026, Musk afirma que a equipe escolheu o modelo 1.8T looped para o Grok 4.8 porque ele superou de longe o 1.7T unlooped, que o 1.8T estava em aprendizado por reforço e subindo, que pelo menos uma versão beta sairia logo depois do Natal e que o treino do 3.6T looped começou com muito mais dados inéditos e deve levar cerca de 20 dias.
- 27 de dezembro de 2026, Musk publica o gráfico do Artificial Analysis Intelligence Index v5.1.1 com a nota de rodapé de que são os últimos benchmarks daquela rodada, com melhorias posteriores.
- 27 de dezembro de 2026, na mesma conversa, Musk diz que o Grok 4.8 supera o Neon em vários benchmarks e que talvez seja preciso o 3.6T para empatar com o Neon 2, se os números dele estiverem certos.
- 27 de dezembro de 2026, depois da sugestão de lançar o 500B como Grok Mini para competir com Terra e Sonnet, Musk responde que o Baby Grok é incrível e absurdamente rápido.
- Até a publicação desta apostila, não há anúncio de lançamento público do Grok 4.8.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## Quem ganha e quem perde

A leitura dos números publicados favorece primeiro quem trabalha com volume: resumo, classificação, reescrita, triagem. Nessa faixa, um modelo de 46,7 pontos com velocidade elogiada é exatamente o perfil que compete com GPT-6.1 Terra e Claude Sonnet 5.6, citados na sugestão que abriu o elogio de Musk.

Sai perdendo, por ora, quem esperava trocar de plataforma já. Não há lançamento público do Grok 4.8, o 500B não está liberado para teste e a promessa registrada é de pelo menos uma versão beta logo depois do Natal, sem data. Quem precisa de decisão imediata continua com o Grok 4.7, em 34,4 pontos e 26ª posição, a nota mais baixa entre as barras de modelos lançados nesse grupo.

Fica sob pressão o pelotão de cima da tabela. Com o candidato 1.8T em 56,8 à frente de Gemini 4 Carbon, Gemini Helium e Claude Opus 5.5, qualquer lançamento que chegue nessa faixa passa a ser comparado a um Grok ainda em treinamento, não a um Grok released.

E há um perdedor metodológico: A comparação entre modelos de versões diferentes do índice ou de níveis de esforço diferentes. Quanto mais alto o número envolvido numa discussão, mais fácil é ignorar que a régua mudou.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## Como funciona na prática: as duas listas

Imagine que você use IA todos os dias para três coisas: resumir relatórios longos, classificar pedidos que chegam por e-mail e reescrever mensagens para clientes. Esse é o perfil de tarefa que se beneficia direto de um modelo menor e rápido.

A sugestão de montagem vem do anúncio lido de forma aplicada: dividir o seu trabalho em duas listas. A Lista 1 reúne o que exige raciocínio difícil e decisão complexa, análise de contrato, planejamento com alternativas, diagnóstico de um problema que não se resolve na primeira resposta. A Lista 2 reúne o que é repetível e sensível a tempo: resumir, classificar e reescrever.

Na Lista 2, você pesa mais a resposta que chega rápido com qualidade suficiente do que a nota máxima. É aí que um candidato de 46,7 pontos com velocidade elogiada tem chance de valer mais que o topo da tabela, porque o gargalo do lote não é profundidade, é ciclo: quantas tarefas você fecha por hora e quantas delas você aceita sem reescrever.

O Baby Grok não teve lançamento anunciado, mas dá para deixar esse lote pronto hoje. Quem chega ao beta do Grok 4.8 (o modelo 1.8T) com três tarefas reais, o tempo delas na ferramenta atual e um critério próprio de aceitação faz uma comparação; quem chega sem nada faz um teste de curiosidade.

Exemplo: Se você resume dez atas por semana e cada uma leva quatro minutos hoje, um modelo que responda mais rápido só importa se as atas continuarem aprováveis sem edição. Sem anotar o tempo e sem contar as aprovações diretas, a troca vira opinião.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## O que você pode fazer hoje

Nada aqui depende de ter acesso ao modelo. A preparação é o que transforma o anúncio em decisão.

1. Abra um documento e crie o título Lista 1, raciocínio difícil. Registre nele as tarefas que pedem planejamento, comparação de alternativas ou decisão com consequência. Resultado esperado: pelo menos cinco tarefas nomeadas, com a informação de entrada que cada uma exige.
2. Crie o título Lista 2, volume rápido e liste as tarefas de resumir textos, classificar pedidos e reescrever mensagens. Resultado esperado: um lote de tarefas repetíveis, com entrada e saída parecidas, que possam ser rodadas em qualquer modelo.
3. Escolha três tarefas da Lista 2 que se repetem toda semana e anote, ao lado de cada uma, quanto tempo elas levam hoje e quantas revisões você faz antes de aprovar. Resultado esperado: a sua linha de base, com número próprio.
4. Escreva o critério de aceitação de cada tarefa escolhida: o que precisa estar certo para você publicar sem editar. Resultado esperado: um check curto por tarefa, que impede a comparação de virar impressão.
5. Quando a versão beta do Grok 4.8 for liberada, rode as mesmas três tarefas primeiro na ferramenta que você já usa e depois no modelo de teste, sem mudar o texto do pedido. Resultado esperado: duas saídas lado a lado para a mesma entrada.
6. Cronometre cada lote e registre o tempo por tarefa no mesmo documento, junto do resultado da checagem de aceitação. Resultado esperado: uma tabela com tempo e número de aprovações diretas de cada lado.
7. Decida com número na mão: Mantenha na ferramenta atual o que exige raciocínio profundo e mova para o modelo novo o lote em que ele ganha em tempo sem perder aprovação.
8. Repita o ciclo a cada melhoria anunciada, porque o próprio aviso de Musk sobre o gráfico é de que a equipe seguiu ajustando o modelo depois dessas rodadas.

Fonte: <https://www.testingcatalog.com/grok-4-8-artificial-analysis-scores-revealed-before-launch/>

## O que ainda não se sabe e o que conferir antes de confiar

O caso do Baby Grok é um bom treino de desconfiança produtiva: quase tudo que circula é verdadeiro em algum recorte específico, e o erro está em largar esse recorte.

Antes de repetir qualquer número deste assunto, confira a versão do índice usada, o nível de esforço indicado entre parênteses e se o valor é resultado medido ou projeção anotada no próprio documento. Esses três filtros já eliminam a maior parte das comparações falsas que circulam em rede social.

- Fato: As notas do gráfico do Grok são do Artificial Analysis Intelligence Index v5.1.1. Hipótese: qualquer extrapolação sobre a nota final do produto, já que Musk informou que são os últimos benchmarks de uma rodada encerrada e que houve melhorias depois.
- Recorte obrigatório: 46,7 é nota de capacidade nas nove provas. Não é medida de velocidade. A rapidez do 500B é fala de Musk, e velocidade se mede em minutos por tarefa.
- Mesmo modelo, outra nota: As variações de esforço mudam o resultado, Claude Opus 5.6 aparece com 65 no Max e 62 no Xhigh. Não compare um max com um high.
- Posição não é ranking universal: #6 e #13 são contados contra os 47 lançamentos de título publicados pela Artificial Analysis, critério que não vale para outras listas.
- Projeção não é teste: Os números do Gemini 4 Neon 2 constam como projetados na tabela que circulou como vazamento, e o Google não anunciou o modelo. A própria fala de Musk condiciona a comparação a esses números estarem certos.
- Nome interno não é produto: D47-500B, 1.8T SFT base e d47-1224-soup (-a) são rótulos de mesa de trabalho. Grok Mini foi sugestão de terceiros, não anúncio.
- Disponibilidade é outra coisa: A escolha do 1.8T e a promessa de pelo menos uma versão beta logo depois do Natal não equivalem a lançamento público do Grok 4.8, que não foi anunciado.
- Onde entra revisão humana: As tarefas da Lista 2 são as mais tentadoras de automatizar e as mais baratas de revisar. Continue lendo o resultado antes de publicar, nota alta em prova de agência não dispensa conferência.
- Custo é variável escondida: O custo por tarefa do índice é composto por preço de entrada, acerto e escrita de cache, raciocínio e resposta. Dois modelos com a mesma nota podem terminar com contas muito diferentes.
- Prazo de treino é estimativa: Os cerca de 20 dias citados para o 3.6T são previsão dada no anúncio, não data de entrega.

Fonte: <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index>

## Glossário

- Intelligence Index: Nota única da Artificial Analysis que agrega o desempenho em nove avaliações de trabalho de conhecimento, código, ciência e conhecimento geral.
- Benchmark composto: Teste que junta várias provas num só indicador, útil para ordenar modelos e acompanhar progresso.
- AA-Omniscience: Prova do índice feita de perguntas técnicas fechadas, com resposta curta e exata.
- Terminal-Bench: Prova em que o modelo trabalha num ambiente real de terminal, com critérios automáticos de aprovação.
- SFT (supervised fine-tuning): Ajuste do modelo com exemplos rotulados, etapa que antecede o refinamento final.
- SFT base: O modelo no estágio de ajuste supervisionado, antes do refinamento posterior, no gráfico, 38,1 para a base de 1.8T e 32,6 para a de 1.7T.
- Aprendizado por reforço: Treinamento em que o modelo é penalizado e premiado pelas respostas que produz, usado depois do SFT para elevar desempenho.
- Looped e unlooped: Etiquetas de variação de treino que aparecem nos nomes internos; no anúncio, o 1.8T looped foi o escolhido e superou de longe o 1.7T unlooped.
- Soup (model soup): Técnica de combinação que mistura pesos de mais de um treinamento do mesmo modelo para gerar uma versão única.
- Candidato (front runner): Modelo ainda não lançado que já está em avaliação, tratado como o mais provável para a versão final.
- Nível de esforço (max, xhigh, high): Configuração de quanto o modelo se dedica a responder; o mesmo modelo pode ter notas diferentes em esforços diferentes.
- Tempo por tarefa: Métrica em minutos por tarefa do índice, obtida dividindo tokens de saída por tarefa pela velocidade de saída; menor é melhor.
- Custo por tarefa: Média ponderada em dólar por tarefa do índice, calculada a partir dos preços de entrada, cache, raciocínio e resposta; menor é melhor.
- Projeção: Valor estimado para um modelo que não foi executado na prova, sem status de resultado medido.
- B e T: Notações de bilhões e trilhões usadas nos rótulos de escala dos modelos, como 500B e 1.8T.
- Beta: Versão de teste liberada antes do lançamento público.

Fonte: <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index>

## Para onde ir depois

- Abra a página do Artificial Analysis Intelligence Index e localize as três colunas que sustentam uma decisão real: nota, custo por tarefa e tempo por tarefa.
- Na mesma página, leia a seção de metodologia e veja como cada uma das nove provas é executada, incluindo o que mudou de v5.1 para v5.1.1.
- Escolha dois modelos que você já usa e compare as notas deles em esforços diferentes, para treinarm o olhar sobre as variações max, xhigh e high.
- Rode os passos de hoje e publique a sua linha de base: três tarefas da Lista 2, o tempo de cada uma e o seu critério de aceitação.
- Refaça a comparação a cada novo anúncio, sempre checando a versão do índice e o nível de esforço antes de registrar qualquer número.
- Acompanhe o Grok no site oficial, grok.com.

Fonte: <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index>

## Além do vídeo

- A frase de Musk sobre o gráfico, em inglês: These are the last AA benchmarks, but we've made many improvements since then.
- A resposta de Musk no X, em inglês: Grok 4.8 is beating Neon on several benchmarks, but, if Neon 2 numbers are right, we probably need the 3.6T to match Neon 2.
- A fala de Musk sobre o 500B, em inglês: The lil 500B Baby Grok is actually quite awesome. It's insanely fast!
- A sugestão de lançamento do 500B partiu de outro perfil na mesma conversa, não da empresa.
- A tabela do Neon 2 foi divulgada por um perfil terceiro com o título de benchmarks vazados, e a nota de projeção está no rodapé do próprio documento.
- O post citado por Tim Sweeney que originou a discussão tinha o título Gemini 4 Neon 2 leaked Benchmarks.
- Detalhes das travas de pontuação no Terminal-Bench 4.1: o teste exige que as mudanças do modelo sejam aplicadas a uma cópia limpa da API, com o dump do PostgreSQL restaurado e sem MySQL disponível, e o reward é 1 apenas se todos os checques passarem.
- Notas de outras variações do mesmo modelo no índice público: Claude Opus 5.6 (Xhigh, Default Fallback) em 62 e Claude Fable 5.2 (Max, Default Fallback) em 62.
- O índice apresenta os modelos.
- As métricas de velocidade e latência da Artificial Analysis fazem média das execuções de cada ponta nos 5 dias anteriores; o benchmark roda a cada 6 horas, e modelos descontinuados a cada 18 horas.
- Notícias relacionadas publicadas no mesmo período pelo veículo da matéria: salvaguardas de criptoanálise adicionadas ao Gemini, testes de um novo modelo da OpenAI com parceiros selecionados, preparação de novos modelos Gemini 4 Neon e do Hydrogen Fast, desenvolvimento de páginas jogáveis para o Claude e o lançamento do modelo aberto Hy4.1 flash, da Tencent.
