# Solar Mini 4.5: candidato a tarefa longa e barata

_2026-12-18 · noticia_

O Solar Mini 4.5, modelo de raciocínio proprietário que a Upstage lançou em dezembro de 2026, chegou ao mercado com preço por token de modelo econômico e uma nota 24 no Intelligence Index da Artificial Analysis, o maior resultado já medido num laboratório coreano no índice, em empate com o Solar Mini 4. Esta apostila destrincha cada número do anúncio: por que a nota 24 diz menos do que o salto de 10 pontos sobre o Solar Pro 4, o que significa o 64% no AutomationBench-AA e por que os 195 mil tokens de saída por tarefa importam mais do que a tabela de preço. Depois de ler, você sabe ler a ficha de qualquer modelo no índice da Artificial Analysis, distinguir preço por token de custo por tarefa, identificar onde o Solar Mini 4.5 entra na sua operação e onde ele falha, e executar um teste da sua tarefa real antes de trocar de modelo. O texto cobre também o freio que o anúncio expõe: a taxa de alucinação praticamente igual à do topo de linha anterior.

## O fato

![A nota 24 do Solar Mini 4.5 no Intelligence Index: a maior de um laboratório coreano.](figuras/01-o-fato.png)

_A nota 24 do Solar Mini 4.5 no Intelligence Index: a maior de um laboratório coreano._

A Upstage lançou em dezembro de 2026 o Solar Mini 4.5, um modelo proprietário de raciocínio, pago por API, que pensa antes de responder. Ele aceita entrada apenas de texto e devolve texto, sem leitura de imagem.

No Artificial Analysis Intelligence Index, a régua independente da casa Artificial Analysis, o modelo marca 24. É o maior resultado já medido num laboratório coreano nesse índice, em empate com o Solar Mini 4, lançado pela mesma Upstage em 30 de setembro de 2026. Não é o topo geral do índice: a casa testou 43 modelos e o lançamento aparece em 18º lugar.

O dado que pesa para quem já opera API em produção não é a nota geral. No AutomationBench-AA, a avaliação de tarefa de agente dentro do índice, o Mini 4.5 fez 64% contra 14% do Solar Pro 4, o topo de linha da própria Upstage. E o custo médio de resolver uma tarefa do índice ficou em US$ 1,02, com 195 mil tokens de saída por tarefa, 38% menos que os 311 mil do Solar Pro 4.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Quem mede: o índice da Artificial Analysis

A Artificial Analysis é uma casa independente que roda nos modelos de todos os fabricantes o mesmo conjunto de provas e devolve uma nota só. Isso resolve um problema concreto de quem escolhe modelo: cada empresa anuncia o benchmark em que vai melhor, e as listas não são comparáveis entre si. Uma nota única, medida por quem não vende o modelo, permite pôr lado a lado um modelo coreano, um americano e um chinês.

A versão em uso, o Intelligence Index v5.0.2, incorpora 9 avaliações: AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2 (Hard Subset) e Terminal-Bench-Science 0.1. São provas de trabalho de conhecimento agentic, tarefa de agente em ambiente de SaaS, código em terminal e em repositório aberto, raciocínio em física, raciocínio sobre documentos profissionais e checagem de conhecimento com penalidade para resposta errada dita com certeza.

A nota 24 é uma média ponderada desse conjunto, então ela não descreve nenhuma tarefa isolada. Ela também só vale dentro da classe de comparação escolhida pela casa: modelos de raciocínio são comparados a modelos de raciocínio e não de raciocínio; modelos proprietários são comparados a todos os do mesmo intervalo de preço, usando uma razão de preço combinada 3:1 entre entrada e saída, com faixas abaixo de US$ 0,15, entre US$ 0,15 e US$ 1, e acima de US$ 1 por milhão de tokens. O Solar Mini 4.5 cai na faixa intermediária, onde a mediana do índice é 24. Nesse recorte, ele está acima da média em inteligência e bem posicionado em preço.

Além da nota de inteligência, a casa publica três medidas que costumam decidir mais que o placar geral: tempo por tarefa, custo por tarefa e tokens de saída por tarefa. Elas existem porque dois modelos com a mesma nota podem custar cinco vezes mais um que o outro e levar horas a mais para fechar o mesmo lote de provas.

Fonte: <https://artificialanalysis.ai>

## O que a nota 24 quer dizer, e o que não quer dizer

![Solar Mini 4 (set 2026) e Solar Mini 4.5 (dez 2026): os dois marcaram 24, um empate.](figuras/03-o-que-a-nota-24-quer-dizer-e-o-que-nao-q.png)

_Solar Mini 4 (set 2026) e Solar Mini 4.5 (dez 2026): os dois marcaram 24, um empate._

Vinte e quatro pontos é, dentro do índice, uma nota respectable e não uma liderança. A casa mede dezenas de modelos e coloca o lançamento em 18º entre 43 testados. O que faz o número aparecer no anúncio é outro recorte: nenhuma outra nota de um laboratório coreano chegou a 24 nesse índice antes.

O detalhe que evita leitura errada é que o 24 não é inédito na própria Upstage. Em 30 de setembro de 2026, a casa publicou que o Solar Mini 4 também marcou 24 no Intelligence Index. Portanto o resultado de dezembro é um empate no topo dos laboratórios coreanos, não um recorde absoluto do índice e não a superação do modelo anterior da casa em inteligência medida pela nota geral.

Isso importa porque, se você comparar apenas a nota principal, Mini 4.5 e Solar Mini 4 parecem o mesmo produto. A separação aparece nas outras três colunas da ficha: tarefa de agente, tokens de saída e custo por tarefa. É ali que o lançamento de dezembro se distingue, e é por isso que a nota 24 deve ser lida como ponto de entrada na ficha, não como conclusão.

Uma nota de índice também não é a nota do seu caso. As provas são públicas e fixas; seu fluxo de trabalho é privado e muda. A própria casa oferece a rota para medir o seu caso, que é rodar a sua tarefa e comparar tokens de saída, tempo e custo, em vez de confiar no placar agregado.

Fonte: <https://artificialanalysis.ai/articles/korean-ai-lab-upstage-releases-solar-mini-4>

## O salto sobre o topo de linha da própria Upstage

O Solar Pro 4 é o topo de linha da Upstage e marca 14 no Intelligence Index. O Mini 4.5 marca 24, dez pontos acima, num modelo que a fabricante posiciona como opção econômica e que é chamado pelo mesmo preço de entrada e saída do Mini 4, US$ 0,10 por milhão de tokens de entrada e US$ 0,40 por milhão de saída.

A comparação que a casa faz no anúncio é com o Qwen4 35B A3B na configuração xhigh, que marca 25. O Mini 4.5 ficou a um ponto dele. Um modelo pequeno, pago na faixa mais barata da tabela, encostando no topo de um concorrente da mesma classe de tamanho declarado.

A leitura operacional não é que o Mini 4.5 substitui o topo de linha em tudo. É que a premissa de que só o modelo caro resolve tarefa difícil deixou de valer dentro da própria casa: a distância de preço deixou de comprar a distância de capacidade que ela tinha antes. Para quem escolhe modelo, isso significa que o teste precisa voltar a ser feito, porque a classificação antiga da linha pode estar vencida.

Nesse ponto vale a ressalva que a casa registra sobre modelos proprietários: o Solar Mini 4.5 não tem pesos públicos, então tamanho e arquitetura não podem ser verificados por fora. Os números que sustentam a comparação são os que a Artificial Analysis mediu pelo API, não os que a fabricante anunciou.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Automação de tarefa de agente: os 64% no AutomationBench-AA

![No AutomationBench-AA, o Mini 4.5 faz 64% e o Solar Pro 4, 14%: 50 pontos de diferença.](figuras/05-automacao-de-tarefa-de-agente-os-64-no-a.png)

_No AutomationBench-AA, o Mini 4.5 faz 64% e o Solar Pro 4, 14%: 50 pontos de diferença._

O AutomationBench-AA é a avaliação do índice que mede trabalho de agente em fluxos de SaaS: o modelo precisa executar uma tarefa que envolve várias etapas, chamadas a ferramenta e decisões encadeadas, e não apenas responder uma pergunta de uma vez. É a avaliação mais parecida com o que um agente faz num fluxo de automação de back-office.

Nessa prova o Mini 4.5 fez 64%, contra 14% do Solar Pro 4. São 50 pontos de distância, a maior diferença do anúncio e a que muda comportamento real. Como referência externa, o Qwen4 35B A3B (xhigh) marca 58% no mesmo teste, então o modelo da Upstage não só passou o topo de linha da casa como ficou acima do concorrente que o supera na nota geral.

A razão pela qual um modelo trava nesse tipo de tarefa é estrutural: em tarefa de agente, o histórico cresce a cada rodada e a resposta depende de manter o fio do que já foi decidido. O modelo que perde o contexto de uma etapa anterior refaz trabalho, chama a ferramenta errada ou encerra a tarefa sem resolvê-la. Um índice de sucesso mais alto quer dizer que ele chega ao fim do encadeamento com mais frequência.

Essa avaliação também aparece dentro dos índices de capacidade da casa: compõe o Finance & Accounting Index, o Strategy & Ops Index, o Legal Index e o Healthcare & Medical Index. Ou seja, o ganho em tarefa de agente se propaga para as notas setoriais, o que explica por que ele pesa tanto na ficha. O limite é óbvio e vale dizer: 64% é taxa de sucesso num conjunto de tarefas de SaaS escolhido pela casa, não a sua taxa de sucesso no seu processo, e 36% das tarefas do conjunto não foram resolvidas.

Há um dado adicional que ajuda a calibrar: no anúncio de setembro, a Artificial Analysis registrou 22% de AutomationBench-AA para o Solar Mini 4. A evolução de 22% para 64% dentro da mesma linha Mini é onde o trabalho de ajuste do modelo apareceu, já que a nota geral de inteligência permaneceu em 24.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Menos tokens de saída por tarefa resolvida

Token de saída é o que o modelo escreve, e é o token mais caro da tabela: US$ 0,40 por milhão, contra US$ 0,10 do de entrada. Num modelo de raciocínio, o texto de pensamento também sai por essa porta, mesmo quando você não o exibe. Por isso a coluna de verbosidade é a que mais explica a conta no fim do mês.

O Mini 4.5 gerou 195 mil tokens de saída por tarefa do índice, incluindo o raciocínio. É 38% menos que os 311 mil do Solar Pro 4 e coloca o modelo na faixa dos 205 mil do Qwen4 35B A3B (xhigh). A mesma tarefa ficou resolvida com resposta mais curta, e a fatura acompanhou.

Curtou por tarefa, o número continua alto. A mediana da comparação da casa é de 86,3 mil tokens de saída por tarefa, então 195 mil é mais que o dobro da referência: a própria ficha descreve o modelo como muito verboso. A leitura correta é relativa, não absoluta: ele é econômico para o padrão da linha Upstage, e ainda é um modelo que escreve bastante para resolver um índice de tarefas.

Para ter a dimensão do volume, a ficha mede 31,8 milhões de tokens de entrada por tarefa e uma razão de saída sobre entrada de 0,612%. Entrada é barata e enorme; saída é cara e pequena em peso relativo. É por isso que tentar economizar cortando o documento que você manda quase nunca muda a conta, enquanto encurtar a resposta do modelo muda.

A consequência prática é dupla. Menos token de saída por tarefa resolvida significa custo menor e tempo menor, porque a decodificação é o que consome o relógio. Se o modelo resolve, o custo por tarefa cai; se ele não resolve e você precisa repetir, o ganho desaparece e a conta volta a subir. As duas colunas precisam ser lidas juntas.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Por que o preço por token engana e o custo por tarefa não

A lição está no histórico recente da casa. Em setembro de 2026, a Artificial Analysis mediu o Solar Mini 4 com preço por token quase igual ao do GPT-6 Luna (max) e, ainda assim, custo por tarefa cerca de cinco vezes maior. O preço publicado na tabela estava certo e a fatura, errada. O preço por token é uma taxa; o que sai do orçamento é a taxa multiplicada pelo volume que o modelo precisa para terminar a tarefa.

O resultado dessa aritmética no Mini 4.5 é US$ 1,02 por tarefa do índice, em média, segundo a casa. É o número que deve entrar na sua planilha, porque já embute o raciocínio, as rodadas de ferramenta, o cache e as repetições da prova.

Um pedaço importante desse custo mora no cache. Tarefas agenticas reenviam a conversa crescente a cada rodada, então o cache hit é o que impede que o mesmo contexto seja cobrado como se fosse novo. Na medição de setembro da casa, só 48% do contexto repetido do Solar Mini 4 foi servido de cache, contra 99% do concagenta comparado, e a entrada sem cache respondia por US$ 0,30 de um custo de US$ 0,36 por tarefa. Preço de cache baixo não salva taxa de acerto de cache ruim.

Um detalhe de cobrança que passa despercebido: o valor publicado como preço de cache é o do cache hit. Escrita de cache e armazenamento de cache são cobrados separadamente e variam de provedor para provedor. Modelos com nota parecida podem ter preço de cache totalmente diferente conforme o endpoint escolhido, e comparar só a linha de entrada e saída deixa essa diferença de fora.

O desconto também tem prazo. A Upstage ofereceu 90% de desconto até 15 de dezembro. A partir de hoje, a conta é cheia. Comparar o número de um teste feito durante a promoção com a sua fatura atual é erro de leitura, não diferença de preço.

Como usar isso: pegue a sua tarefa mais caríssima e calcule quanto ela custaria a 195 mil tokens de saída, a US$ 0,40 por milhão, em vez de olhar a tabela. Depois verifique quantas vezes o mesmo bloco de contexto é reenviado. Se ele é reenviado muito, a coluna de cache vale mais que a coluna de entrada. O custo por tarefa é sempre a conta de cima; preço por token é só um dos fatores dela.

Fonte: <https://artificialanalysis.ai/articles/korean-ai-lab-upstage-releases-solar-mini-4>

## Ficha técnica: o que ele faz e onde roda

O Mini 4.5 é texto sobre texto. Entrada só de texto, sem leitura de imagem, e saída de texto. Se o seu fluxo depende de entender print, PDF digitalizado como imagem ou quadro, o modelo não cobre essa ponta, independentemente da nota.

A janela de contexto é de 512 mil tokens, o volume que ele consegue ler de uma vez, e a saída vai a até 128 mil tokens. Para dar escala, a casa converte esse contexto em aproximadamente 786 páginas A4 em fonte Arial 12. Contexto grande é o que sustenta a tarefa longa: dossier, base de código, contrato com anexos, tudo numa chamada só, sem quebrar em pedaços e costurar depois.

A saída máxima de 128 mil tokens é a outra ponta da mesma ficha e explica o desenho do modelo: ele precisa de espaço para escrever raciocínio e resposta longa sem ser cortado no meio.

O modelo é chamado pelo nome que aparece na tela, Solar Mini 4.5, o mesmo nos dois serviços que a casa lista como disponíveis, o console da Upstage e o OpenRouter. O OpenRouter funciona como catálogo, o que permite testar modelo sem montar infraestrutura própria.

Os pesos são fechados: não há download do modelo, então ele não roda na sua máquina. Toda a operação acontece por API, o que significa que latência, disponibilidade e forma de cobrança pertencem ao provedor, não a você, e que a saída do modelo passa pela rede.

Preço publicado: US$ 0,10 por milhão de tokens de entrada, US$ 0,40 por milhão de saída e US$ 0,01 por milhão de token em cache. É faixa de modelo econômico: mandar um documento inteiro custa centavos. Quem manda na conta é o tamanho da resposta, e é ali que o raciocínio cobra.

A casa descreve o preço de entrada como competitivo contra a mediana de US$ 0,21 e o de saída como competitivo contra a mediana de US$ 0,75 na mesma faixa de comparação. Isso posiciona o modelo como barato em taxa e ainda assim acima da mediana de inteligência da faixa, que é 24.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## O freio: a taxa de alucinação quase igual

O AA-Omniscience é a avaliação do índice dedicada a conhecimento com penalidade. Ela não premia só a resposta certa: pune a resposta errada dita com certeza. A casa publica três leituras dela, a acurácia, a taxa de alucinação e a taxa de abstenção, e é a combinação das três que mostra o comportamento real.

No Mini 4.5, a taxa de alucinação ficou em 20%, contra 21% do Solar Pro 4. A acurácia subiu de 18% para 21% e a taxa de abstenção dos dois modelos é parecida, 61% do Mini 4.5 contra 62% do Solar Pro 4, com taxa de resposta de 39%. A nota no AA-Omniscience v1.1 é 5. No anúncio, a casa resume dizendo que taxa de alucinação e conhecimento factual seguem parecidos com os do topo de linha.

Isso é o freio do lançamento. O modelo ficou muito mais capaz de resolver tarefa e continua com praticamente a mesma dificuldade de admitir que não sabe. Errar fingindo certeza não melhorou na mesma proporção do raciocínio agentic, e uma acurácia de 21% com 61% de abstenção significa que, quando ele responde, o acerto não é alto.

A consequência direta é que a verificação humana continua obrigatória na ponta: o texto precisa ser checado antes de ir para o cliente, e o desenho do fluxo deve distinguir resposta com base no contexto enviado de resposta que vem do conhecimento geral do modelo. Onde entra revisão depende do risco, e não da nota.

Vale ler a taxa de abstenção como informação útil e não como defeito: modelo que se abstém é modelo que admite limite, e um índice de abstenção de 61% mostra que a maior parte das perguntas de conhecimento ele não tenta responder. O problema não é o que ele diz que não sabe, é o que ele afirma sem saber.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Velocidade: resposta rápida por segundo, tarefa longa no relógio

A ficha traz 222 tokens por segundo de velocidade de saída e 24,42 segundos até o primeiro token da resposta. Em interação direta, com o texto aparecendo em streaming, isso passa sensação de agilidade: a resposta começa a fluir rápido e escreve rápido.

A coluna que dói é outra. O tempo médio por tarefa do índice é de 14,6 minutos, contra uma mediana de 6,2 minutos para modelos comparáveis, e a casa descreve o modelo como mais lento que a média por tarefa. A razão é a mesma da verbosidade: a velocidade é por token, e o Mini 4.5 precisa de muitos tokens para fechar uma tarefa.

A lição metodológica vale para qualquer modelo que você avaliar: tokens por segundo não é latência de tarefa. Duas grandezas que parecem a mesma se separam quando entra o volume escrito, o raciocínio e o número de rodadas. A pergunta certa é quanto tempo leva para a tarefa terminar, não quão rápido o texto aparece.

O recorte de medição ajuda a entender por que tempo e velocidade podem divergir: a casa mede o tempo por tarefa usando a velocidade no endpoint do próprio modelo ou a mediana entre provedores, o que depende de onde você chama. E o cálculo é feito a partir dos tokens de saída divididos pela velocidade de saída ponta a ponta.

Na decisão, o efeito é operacional: um modelo que leva mais que o dobro do tempo mediano por tarefa limita o throughput de um lote. Para processamento noturno, tanto faz. Para resposta síncrona dentro de um produto, é o primeiro número a testar.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Os números

Cada número abaixo vem da ficha do modelo ou do anúncio da Artificial Analysis e vem acompanhado do seu recorte: comparado a quê, medido em quê e o que ele não permite concluir.

- 24 no Artificial Analysis Intelligence Index: maior nota de um laboratório coreano no índice, em empate com o Solar Mini 4. Não é o topo do índice, e mediana da faixa de preço em que ele é comparado, US$ 0,15 a US$ 1 por milhão de tokens, é 24.
- 18º lugar entre 43 modelos testados pela casa na régua do índice: o modelo está no meio superior, não na liderança.
- 10 pontos acima do Solar Pro 4, que marca 14: a distância é dentro do índice da casa, medido pelo mesmo conjunto de provas, e não uma comparação entre anúncios de fabricantes.
- 1 ponto abaixo do Qwen4 35B A3B na configuração xhigh, que marca 25: a recíproca importa, o concorrente vence na nota geral e perde no teste de tarefa de agente.
- 64% no AutomationBench-AA contra 14% do Solar Pro 4 e 58% do Qwen4 35B A3B (xhigh): 50 pontos de distância sobre o topo de linha da Upstage, medidos em tarefa de agente em fluxos de SaaS. Os 36% restantes são tarefas não resolvidas no conjunto.
- 195 mil tokens de saída por tarefa do índice, incluindo raciocínio: 38% menos que os 311 mil do Solar Pro 4, na faixa dos 205 mil do Qwen4 35B A3B (xhigh), e acima da mediana de 86,3 mil da comparação, o que a casa descreve como verbosidade alta.
- US$ 1,02 de custo médio por tarefa do índice: já embute entrada, cache, raciocínio e resposta. Não é preço de uso comum, é custo de uma tarefa do conjunto de provas.
- US$ 0,10 por milhão de tokens de entrada, US$ 0,40 por milhão de saída e US$ 0,01 por milhão de cache hit: a casa marca entrada como competitiva contra mediana de US$ 0,21 e saída contra mediana de US$ 0,75. Cache hit não inclui escrita nem armazenamento de cache, cobrados à parte e variando por provedor.
- 512 mil tokens de contexto e até 128 mil tokens de saída máxima: a casa converte o contexto em cerca de 786 páginas A4 em Arial 12.
- 20% de taxa de alucinação no AA-Omniscience contra 21% do Solar Pro 4, com acurácia de 21% versus 18% e abstenção de 61% versus 62%: melhoria marginal em acertar, praticamente nula em fingir certeza.
- Nota 5 no AA-Omniscience v1.1 e taxa de resposta de 39%: das perguntas de conhecimento, ele tenta responder menos de metade.
- 222 tokens por segundo de velocidade de saída e 24,42 segundos até o primeiro token da resposta: rápido na linha de texto, o que não significa tarefa rápida.
- 14,6 minutos por tarefa do índice contra mediana de 6,2 minutos nos modelos comparáveis: mais que o dobro do tempo mediano, efeito direto do volume de saída.
- 31,8 milhões de tokens de entrada por tarefa e razão de saída sobre entrada de 0,612%: a entrada é grande e barata, a saída é proporcionalmente pequena e cara.
- 90% de desconto oferecido pela Upstage até 15 de dezembro: hoje a conta é cheia, e medições feitas durante a promoção não valem como preço atual.
- Peso fechado, sem pesos públicos: tamanho e arquitetura não são verificáveis por fora, e a comparação da casa com modelos proprietários é feita por faixa de preço combinada na razão 3:1 entre entrada e saída.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## O que muda para você

Imagine que você mantém um agente interno que pega um contrato longo, extrai cláusulas, consulta um sistema e devolve um resumo com pendências. Hoje isso roda no topo de linha da sua fornecedora, com custo controlado pelo preço por token e prazo resolvido durante a noite.

Nesse cenário, a ficha do Mini 4.5 muda três coisas ao mesmo tempo. A janela de 512 mil tokens permite carregar o contrato inteiro com anexos numa chamada, sem particionar e sem costurar respostas. O ganho de 14% para 64% no AutomationBench-AA diz que o encadeamento de etapas chega mais vezes ao fim, o que reduz o retrabalho de rodar de novo. E os 195 mil tokens de saída por tarefa, com US$ 1,02 de custo médio por tarefa do índice, dão a grandeza da fatura em regime de tarefa completa.

O que não muda: o modelo continua text-only, então página escaneada como imagem fica fora. E com 20% de taxa de alucinação, o parágrafo que inventa uma cláusula com certeza na frase continua possível. Se o resumo vai para o cliente, a verificação na saída permanece no fluxo, e o ganho de custo aparece depois dela, não no lugar dela.

O ponto de decisão é outro, então: não é trocar tudo por um modelo mais barato. É recolocar na fila, como candidato a tarefa longa e barata, um modelo que hoje entrega capacidade de topo de linha em tarefa de agente por preço de entrada. A nota geral em 24 e a lentidão por tarefa são razões suficientes para o topo de linha continuar no posto nas pontas em que ele é exigido.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## O que fazer hoje

A troca de modelo é uma decisão de medição, não de anúncio. Os passos abaixo usam apenas as grandezas publicadas pela casa, que são as mesmas que você deve comparar no seu resultado.

1. Escolha uma tarefa real e chata do seu fluxo, do tipo que envolve várias etapas e reenvio do histórico, e não uma pergunta única. Resultado esperado: você tem uma tarefa com início, meio e fim definidos, comparável ao recorte do AutomationBench-AA.
2. Abra o console da Upstage, em upstage.ai, ou o OpenRouter, em openrouter.ai, e localize o modelo na tela de catálogo. Resultado esperado: o modelo aparece listado com a ficha de preço de entrada, saída e cache.
3. Chame pelo nome Solar Mini 4.5, o mesmo nos dois serviços, na configuração padrão. Resultado esperado: a chamada responde em texto, confirmando que o identificador e o endpoint estão corretos.
4. Rode a tarefa escolhida e registre os tokens de saída consumidos, incluindo raciocínio. Resultado esperado: um número comparável às referências do índice, 195 mil no Mini 4.5, 311 mil no Solar Pro 4 e 205 mil no Qwen4 35B A3B (xhigh).
5. Registre também o tempo total da tarefa e o custo na faixa cheia, US$ 0,10 de entrada e US$ 0,40 de saída por milhão de tokens. Resultado esperado: um custo por tarefa seu, e não o preço por token da tabela, para comparar com o que você paga hoje.
6. Refaça a mesma tarefa com o modelo que está em produção hoje, no mesmo prompt e no mesmo contexto. Resultado esperado: um par de números lado a lado, custo por tarefa e tempo por tarefa, para a mesma entrada.
7. Confira quantas vezes o mesmo bloco de contexto foi reenviado e qual parte veio de cache. Resultado esperado: a consciência de quanto a sua conta depende do cache hit, que é o ponto que derrubou a economia do anúncio anterior da casa.
8. Amostre a saída de um dia de produção e verifique a taxa de alucinação no seu material, não no benchmark. Resultado esperado: uma decisão informada sobre manter, ajustar ou descartar o modelo no fluxo.
9. Documente o resultado da rodada antes de levar a troca para frente. Resultado esperado: uma linha de decisão sustentada pelos seus números, já que os do índice não cobrem o seu caso.

Fonte: <https://openrouter.ai>

## O que conferir

Os pontos abaixo são o que costuma escapar na leitura de um anúncio de modelo e virar retrabalho depois que o modelo entra em produção.

- Recorte da comparação: a casa mede modelos de raciocínio contra modelos de raciocínio e não de raciocínio, e modelos proprietários contra outros da mesma faixa de preço. Fora do seu recorte, o número perde sentido.
- Nota geral não é nota da sua tarefa: o Intelligence Index agrega 9 avaliações com pesos próprios, e um modelo pode estar bem no agregado e mal na avaliação que representa o seu caso.
- Custo por tarefa de índice não é custo do seu uso: o conjunto de provas, o volume de entrada e o número de rodadas são diferentes dos seus, e a casa mede no endpoint do próprio modelo ou na mediana entre provedores.
- Preço de cache é só o cache hit. Escrita e armazenamento de cache são cobrados separadamente e variam por provedor. Compare o preço cheio dos três.
- O desconto de 90% acabou em 15 de dezembro. Any teste feito em promoção precisa ser reprecificado antes de virar orçamento.
- Modelo de texto apenas: sem entrada de imagem, o fluxo que depende de documento escaneado visualmente precisa de outra etapa antes.
- Peso fechado: não roda na sua máquina, e latência, disponibilidade e custo pertencem ao provedor. Se o dado não pode sair, esse é o ponto de parada.
- Verificação na saída continua necessária com 20% de taxa de alucinação, acurácia de 21% e taxa de resposta de 39% no AA-Omniscience. Onde o texto vai para o cliente, entra revisão humana.
- Fato e hipótese no anúncio: os números medidos pela casa são fato medido em teste público. A hipótese que ainda não tem teste é o desempenho na sua tarefa, com o seu contexto e a sua tolerância a erro.
- Tamanho e arquitetura não verificáveis: em modelo proprietário, os parâmetros declarados pela fabricante não têm confirmação independente, então não use tamanho como argumento.

Fonte: <https://artificialanalysis.ai/models/solar-mini-4-5>

## Glossário

- Token: pedaço de texto que o modelo lê e escreve. Preço e limite de contexto são medidos em tokens, não em palavras.
- Tokens de saída: o texto que o modelo produz, incluindo o raciocínio interno nas linhas que pensam antes de responder. É o token mais caro da tabela.
- Modelo de raciocínio: modelo que gera etapas intermediárias de pensamento antes de devolver a resposta final. Custa mais tempo e mais tokens de saída.
- Artificial Analysis Intelligence Index: nota única calculada pela casa independente Artificial Analysis sobre um conjunto de provas, hoje na versão v5.0.2, com 9 avaliações.
- Benchmark: teste padronizado que permite comparar modelos diferentes nas mesmas condições.
- Agente: uso do modelo em loop, com etapas encadeadas e chamadas a ferramentas, em que a conversa cresce a cada rodada.
- AutomationBench-AA: avaliação do índice que mede tarefa de agente em fluxos de trabalho de SaaS.
- AA-Omniscience: avaliação de conhecimento factual que pune a resposta errada dita com certeza. Publica acurácia, taxa de alucinação e taxa de abstenção.
- Taxa de alucinação: fatia das respostas erradas que o modelo apresenta como certas.
- Abstenção: quando o modelo declara que não sabe ou não responde à pergunta, em vez de chutar.
- Janela de contexto: volume máximo de tokens que o modelo consegue processar de uma vez. O Mini 4.5 tem 512 mil.
- Saída máxima: teto de tokens que o modelo pode escrever em uma resposta. O Mini 4.5 vai a até 128 mil.
- Cache hit: trecho de prompt já processado antes, cobrado com desconto. Escrita e armazenamento de cache são cobrados à parte.
- Custo por tarefa: média em dólar para concluir uma tarefa do índice, somando entrada, cache, raciocínio e resposta. É o número que representa a fatura.
- Modelo proprietário: modelo de peso fechado, vendido por API, sem download nem execução local.
- OpenRouter: catálogo de modelos por API que permite testar modelos sem montar infraestrutura.
- Mediana: valor central de um conjunto, metade acima e metade abaixo. Serve de referência para saber se um número é alto ou baixo.
- Classe de comparação: grupo em que a casa coloca um modelo para compará-lo, definido por raciocínio, abertura de pesos e faixa de preço.
- Ponto de Pareto: posição em que nenhum concorrente é simultaneamente melhor em qualidade e mais barato no gráfico da casa.

Fonte: <https://artificialanalysis.ai>

## Para onde ir depois

A prática que transforma um anúncio em decisão é medir você mesmo. A rota mais curta é pegar uma tarefa sua, rodar em dois modelos e comparar custo por tarefa, tempo por tarefa e tokens de saída, que são exatamente as três colunas que separam o Mini 4.5 do topo de linha da Upstage.

- Leia a ficha do modelo no índice da Artificial Analysis e compare as quatro colunas, inteligência, tempo, custo e verbosidade, em vez de olhar só a nota.
- Abra o índice completo e veja em que tarefa o concorrente escolhido por você ganha, para saber onde o modelo atual continua necessário.
- Consulte o anúncio da casa sobre o lançamento anterior da linha Mini, que explica o mecanismo do custo, cache e volume de saída, com números comparáveis.
- Monte um pequeno conjunto de tarefas suas e rode a mesma lista em dois modelos, registrando tokens de saída e custo.
- Crie o hábito de anotar a data de cada número que você cita: preço, nota e desconto de modelo de API mudam em semanas.
- A Artificial Analysis também publica um gateway open-source de roteamento e gestão de tokens, o Tokedex, com instalação por npm no terminal.
- Na casa, a mesma lógica de avaliação aparece no Optima CLI, anunciado em 17 de dezembro de 2026, que serve para transformar arquivos locais em avaliações e rodar esses testes do terminal ou do próprio agente de código, cruzando modelos.

```
npm i -g @tokedex/cli
```

Fonte: <https://artificialanalysis.ai>

## Além do vídeo

- No anúncio de setembro, a casa mediu 83% em raciocínio de contexto longo (AA-LCR v1.1) para o Solar Mini 4, empatado com MiniMax-M3 e GPT-6 Luna (max), e à frente de Gemini 3.8 Flash (high) e GPT-6 Astra (max), com 81%.
- O Solar Mini 4 também marcou 48% no SciCode, acima de MiniMax-M3 e Inkling (xhigh), com 47%, e 1% no Terminal-Bench 4.0, com código agentic apontado como fraqueza relativa.
- Na mesma ficha de setembro, o Solar Mini 4 reportava 35 bilhões de parâmetros totais e 3 bilhões ativos, declarados pela Upstage, com novo ponto de Pareto em inteligência por parâmetro ativo para modelos abaixo de 3 bilhões ativos, sem verificação independente.
- O Solar Mini 4 tinha janela de contexto de 1 milhão de tokens, saída máxima de 262 mil, conhecimento até fevereiro de 2026 e os mesmos US$ 0,10, US$ 0,40 e US$ 0,01 por milhão de tokens.
- A casa também publicou no AA-Omniscience do Solar Mini 4 nota -11, 18% de acurácia, abstenção em cerca de metade das perguntas e taxa de não alucinação de 64%, acima de Inkling (xhigh) com 32% e GPT-6 Luna (max) com 23%.
- A página de um modelo exibe gráficos de inteligência contra custo por tarefa, tempo por tarefa e tokens de saída por tarefa, com linha de Pareto e quadrante mais atravesável, que é a forma de verificar se a promessa de preço se sustenta.
- A casa mantém índices paralelos que usam as mesmas avaliações: Coding Agent Index v2.1, Safety Index, Cyber Index v1, Decision Index e Capability Indexes de Engineering e Economics.
- A biblioteca de avaliações da casa vai além das 9 do índice e inclui provas como AA-AnalystAgent, Harvey LAB-AA v1.1, VIALS-AA, MKA, ATLAS-Finance-AA, GDPval-AA v2.1, AA-3D v2 e Code2Video-AA.
- O AA-PersonalityBench mede quatro eixos de comunicação, expressividade, organização, transparência e uso de linguagem genérica, em percentil de 1 a 100, útil quando o problema é o estilo da resposta e não o conteúdo.
