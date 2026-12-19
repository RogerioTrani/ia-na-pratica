# 'Obrigado' não pesa nada, milhões deles pesam

_2026-12-18 · reportagem_

Esta apostila desmonta, peça por peça, a conta por trás de uma ideia simples: cada 'por favor' e cada 'obrigado' enviado a um assistente de IA viaja até um data center e consome energia e água. Você vai entender a hipótese de 1 em cada 25 mensagens, o volume que ela produz em um dia — 100 milhões de mensagens, 34 mil kWh e 32 mil litros —, como a comparação com o consumo de umas 6 mil casas brasileiras ajuda a enxergar a cifra e onde está o limite do raciocínio: projeção, não medição. No fim, você sabe dizer o que esses números sustentam e o que eles não dizem, e consegue transformar isso em decisão prática: escrever de propósito, na instrução de um bot de atendimento, se ele retribui a gentileza ou vai direto ao assunto.

## O contexto: uma palavra que percorre um caminho físico

![A mensagem viaja até o data center, onde é processada e volta para a sua tela.](figuras/01-o-contexto-uma-palavra-que-percorre-um-c.png)

_A mensagem viaja até o data center, onde é processada e volta para a sua tela._

Quando você digita 'obrigado' para encerrar uma conversa, o hábito é tratar aquilo como um gesto social sem consequência. Mas a mensagem não fica no celular: ela viaja até um data center, o galpão de servidores onde a IA roda, e é ali que o trabalho acontece. Máquinas ligadas processam o texto que chegou e produzem o texto que volta para a sua tela. Esse trabalho tem custo elétrico e tem custo hídrico, porque o calor gerado dentro do galpão precisa ser removido o tempo inteiro.

Considerada sozinha, uma palavra não pesa nada. É exatamente essa a característica que torna o gasto invisível: nenhuma pessoa percebe o custo individual de um 'obrigado', e nenhuma tela mostra a conta enquanto a resposta aparece igual de sempre. O peso não vem da palavra; vem da repetição dela ao longo do dia.

O raciocínio que transforma hábito em cifra funciona assim: parte-se de uma proporção sobre quantas mensagens trazem gentileza, aplica-se essa proporção ao volume de conversas com IA em um dia inteiro e converte-se o total de mensagens em energia e água. É um modelo de escala, e ele é útil porque coloca lado a lado duas coisas que normalmente ninguém junta: uma educação de teclado e uma fatura.

Ter essa arquitetura em mente muda a leitura de tudo que vem depois. O debate não é sobre grosseria nem sobre economizar duas sílabas no chat: é sobre o fato de que linguagem é trabalho de máquina, e trabalho de máquina consome recurso real, mesmo quando o gesto que o originou é cortesía.

## A hipótese que sustenta tudo: 1 em cada 25 mensagens

A conta começa com uma suposição declarada: 1 em cada 25 mensagens enviadas a um assistente de IA chega com 'por favor' ou 'obrigado'. É uma fração pequena, quase nada — e essa é a intenção do raciocínio. Ela existe para mostrar que um comportamento irrelevante em nível individual deixa de ser irrelevante quando se aplica a tudo o que o mundo conversa com a IA em um dia inteiro.

Uma hipótese desse tipo é uma parede mestra: todos os números seguintes estão apoiados nela. Se a proporção real de mensagens educadas for maior, o volume sobe junto; se for menor, desce junto. Não existe aqui um resultado que fique de pé independentemente da premissa — existe uma direção que fica, e uma grandeza que se move.

Por isso vale separar as duas coisas antes de qualquer discussão. A direção é a de que gentileza digitada consome recurso físico real, porque mensagem nenhuma é processada de graça. A grandeza é estimada, e o tamanho dela depende inteiramente da proporção escolhida como ponto de partida.

Um segundo detalhe importa para não errar a leitura: a hipótese fala de mensagens que contêm 'por favor' ou 'obrigado', e não do total de mensagens trocadas com IA. Ela recorta uma fatia do tráfego justamente para provar que uma fatia pequena ainda gera conta.

## O volume: 100 milhões de mensagens educadas por dia

Aplicada a essa proporção, a conta chega a 100 milhões de mensagens educadas por dia, só com 'por favor' e 'obrigado'. A unidade é mensagens por dia, e o que se compara é o resultado agregado de um hábito individual distribuído ao longo de um dia inteiro de conversas.

Esse número não diz quantas mensagens o mundo inteiro troca com assistentes de IA — ele diz quantas, dentro desse total, carregariam uma das duas palavras. Também não é a leitura de um contador ligado a uma infraestrutura específica: é o produto da proporção assumida com o volume de conversas do cenário. Ler o número como censo de uma empresa seria passar do que ele sustenta.

A força dele está exatamente na natureza das mensagens: nenhuma delas, isoladamente, parece capaz de gerar gasto. São 100 milhões de gestos que individualmente não pesam nada, e é por isso que o consumo passa batido. O acúmulo é o mecanismo; a palavra é só o gatilho.

É também o ponto em que o raciocínio deixa de ser curiosidade e vira pergunta de projeto. Se uma fração pequena de mensagens gera um volume dessa ordem, então qualquer decisão de design que afete o tamanho médio das mensagens — tom, verbosidade, cortesias de abertura e de encerramento — está mexendo em consumo.

## A conta de energia: 34 mil kWh por dia

Esse volume de repetição tem preço elétrico: 34 mil kWh por dia. O quilowatt-hora é a unidade do consumo de energia — ele mede quanta potência uma máquina usa durante quanto tempo —, então um número em kWh por dia é a forma correta de expressar gasto contínuo de infraestrutura, e não pico de potência.

Para dar corpo à cifra, a comparação usada é com residências: é o tanto que umas 6 mil casas brasileiras consomem no mesmo período. Trata-se de uma equivalência didática montada sobre a EPE, referência pública de consumo residencial no Brasil, e não de uma medição feita dentro de um data center. O que ela faz é traduzir 34 mil kWh para uma escala que dá para imaginar.

O que não se conclui daí: qual é o consumo de um modelo específico, de uma empresa específica ou de um único chat. A comparação serve para tornar o número legível, não para apontar a origem física de cada quilowatt-hora. E, como tudo decorre da hipótese de 1 em cada 25, mudar a proporção move os 34 mil kWh juntos.

O ponto que a comparação ainda assim entrega é forte: uma energia dessa magnitude está sendo gasta antes de a resposta aparecer na sua tela. O trabalho já foi pago em eletricidade quando você vê o texto pronto — e uma parte desse pagamento existe porque alguém decidiu ser educado no fim da conversa.

## A conta de água: 32 mil litros pelo mesmo dia de conversa

Junto com a energia entra água: 32 mil litros, referentes ao mesmo dia de conversa. É o gasto que quase ninguém mede, porque ele não aparece em nenhuma conta que o usuário veja e acontece longe dos olhos de quem usa.

A razão pela qual água aparece numa discussão sobre IA é o calor. Servidores processando texto esquentam, e um galpão cheio deles precisa ter esse calor retirado o tempo inteiro para não parar. Retirar calor é trabalho, e em muitas instalações esse trabalho envolve água além de eletricidade. Por isso a conta de um dia de mensagens tem duas faturas, e não uma.

A unidade é litros por dia, comparada a quê? A nada no raciocínio apresentado — e isso é informativo por si: a água entra como consequência do volume, sem equivalência doméstica definida. O que ela sustenta é a existência do custo, não uma comparação de escala.

Enquanto isso, a experiência de quem usa não muda nada. A resposta chega no app igual de sempre, sem pedir licença, e o data center vai pagando as duas contas. É essa assimetria — percepção zero para quem gera, despesa real para quem roda — que faz o tema aparecer.

## Por que uma palavra pesa: o mecanismo por trás da repetição

Um assistente de IA faz trabalho proporcional ao texto envolvido. Mensagem mais longa significa mais texto para interpretar; resposta mais elaborada significa mais texto para gerar. Uma gentileza isolada acrescenta pouco dos dois lados — mas ela não vem sozinha: costuma puxar um cumprimento de volta, uma frase de encerramento, um gesto de cortesia que o outro lado retribui.

Some isso a 100 milhões de ocorrências em um dia e o arredondamento deixa de ser arredondamento. O mecanismo é sempre o mesmo: um custo unitário desprezível multiplicado por uma quantidade enorme produz um custo agregado que ninguém planejou. Nenhuma decisão individual foi cara; o conjunto ficou caro porque ninguém o decidiu.

Esse padrão aparece em muitos lugares da tecnologia, e reconhecê-lo vale mais do que decorar a cifra de hoje. Ele aparece em e-mails automáticos que disparam outros e-mails, em notificações que geram reabertura de aplicativo, em respostas longas que convidam a novas perguntas. Sempre que um sistema responde a um gesto barato com outro gesto, a escala faz o preço.

No caso específico da IA, há ainda um ponto de design: a cortesia é configurável. Um sistema pode devolver o 'obrigado' com uma frase de encerramento ou pode responder direto ao conteúdo e encerrar ali. Os dois funcionam; a diferença entre eles é consumo, e ela acontece milhões de vezes por dia.

Por isso a conversa não termina em 'seja menos educado'. Termina em 'decida onde a gentileza é de propósito e onde ela está só rodando no automático'.

## Linha do tempo das referências sobre o tema

![Datas associadas à discussão sobre o custo das conversas com IA.](figuras/07-linha-do-tempo-das-referencias-sobre-o-t.png)

_Datas associadas à discussão sobre o custo das conversas com IA._

A discussão sobre o custo real de mensagens trocadas com IA não nasce do nada: ela circula junto de declarações públicas e materiais de referência que ajudam a situar de onde vêm as perguntas. Abaixo, as datas que aparecem associadas ao tema, sem atribuir a nenhuma delas uma cifra específica do cenário.

- Dezembro de 2024 — uma pesquisa da Future é listada entre as referências que circulam junto dessa discussão sobre o custo das conversas com IA.
- Abril de 2025 — Sam Altman responde sobre o assunto no X.
- Junho de 2025 — Sam Altman assina o texto 'The Gentle Singularity', citado como referência associada ao tema.
- Julho de 2025 — Sam Altman trata do assunto em fala à Axios.
- Referência permanente — a EPE aparece como base pública de consumo residencial no Brasil, usada para a comparação entre kWh e casas brasileiras.

## Como funciona na prática: o bot de atendimento

Imagine que você toca uma caixa de entrada de atendimento em que um bot responde ao cliente sozinho. Clientes chegam educados: escrevem 'por favor' na pergunta e 'obrigado' no fecho. Se a instrução do bot manda ser cordial, cada uma dessas mensagens não gera só a resposta util: gera também o pacote de gentileza em volta — o cumprimento, o 'fico à disposição', o encerramento amável.

Agora multiplique isso pelo que o cenário descreve: cada 'obrigado' se multiplica junto com as respostas. Em atendimento, o efeito é duplo, porque a frase educada do cliente costuma provocar duas coisas — mais texto gerado na resposta e mais uma rodada inteira de conversa quando o bot retribui e o cliente responde de novo. É aqui que um hábito invisível vira despesa recorrente na infraestrutura que você opera.

A saída não é treinar um atendimento rude. É decidir a regra de propósito. Uma instrução pode dizer que o bot agradece uma única vez e vai direto à solução, ou que não retribui cortesia em mensagens de encerramento, ou que retribui sempre porque o tom da marca exige isso. Todas são escolhas legítimas; a ruim é a que ninguém fez, aquela em que o comportamento vem do padrão e roda milhões de vezes sem que ninguém tenha assinado aquilo.

Exemplo de raciocínio aplicado: uma conversa que termina com 'obrigado' e com uma resposta de despedida tem mais texto gerado do que a mesma conversa terminando com a informação pedida. O comportamento desejado é o mesmo nas duas versões — o cliente sai bem atendido — e a diferença está só no que foi decidido na instrução.

## Quem paga e quem percebe

A conta chega para quem opera infraestrutura: é o data center que vai pagando as duas faturas, a de energia e a de água, ao longo do dia de conversa. Essa é a parte do raciocínio que explica por que o tema aparece agora, com o volume de uso de IA crescendo.

Quem usa não percebe nada. A resposta chega no app igual de sempre, sem indicar que custou algo, sem pedir licença e sem mostrar qualquer sinal do caminho que a mensagem percorreu. A invisibilidade não é falha de quem usa: é característica da interface, que mostra o resultado e esconde o processo.

Existe um grupo em posição intermediária e ele é o mais acionado por essa discussão: quem configura sistemas de conversa — quem cuida de bots de atendimento, de assistentes internos, de fluxos automatizados. Essa pessoa não controla o preço da energia, mas controla quantas palavras o sistema dela gera por interação.

Para quem só conversa com IA, a mudança prática é pequena e voluntária: a gentileza continua sendo escolha pessoal. Para quem projeta a conversa de milhões de pessoas, a mesma escolha é decisão de arquitetura, e vale tratá-la como tal — escrita em algum lugar, não herdada do padrão.

## O que ainda não se sabe e onde a conta tem limite

Antes de aceitar as cifras, vale o limite honesto: nada aqui é contador ligado num data center. É projeção montada sobre uma hipótese de quantas pessoas são educadas. Mude a proporção e o resultado inteiro se move junto — os 100 milhões de mensagens, os 34 mil kWh e os 32 mil litros saem do mesmo pressuposto, então não são três medidas independentes que se confirmam entre si.

O que continua de pé mesmo com essa ressalva é a direção: ser educado consome recurso real, porque mensagem processada é trabalho de máquina. O número exato é estimado; a existência do custo é estrutural.

- Não atribua as cifras a um produto, modelo ou empresa: elas descrevem um cenário de uso, e não a medição da infraestrutura de ninguém.
- Confira a proporção antes de repetir o número: '1 em cada 25' é a premissa escolhida, não um dado medido em campo, e toda a conta herda esse caráter.
- Trate os 6 mil casas brasileiras como equivalência didática montada sobre a referência pública da EPE, e não como leitura do consumo de um data center.
- Não conclua nada sobre a água a partir da comparação com residências: ela existe no cenário em litros por dia, sem equivalência doméstica definida.
- Separe custo total da mensagem de custo da gentileza: a frase educada é um acréscimo de texto num trabalho que já aconteceria, e a conta do cenário não isola essa diferença com contador.
- Resista à conclusão de que o certo é ser rude: a pergunta produtiva é onde a cortesia é de propósito e onde ela roda no automático, não como eliminá-la por completo.
- Se você opera um bot, cheque o que sua instrução realmente diz hoje sobre cumprimento e despedida — o comportamento em escala vem do que estiver escrito ali, e não de uma decisão sua sobre economia.

## O que você pode fazer

A parte prática é curta, mas vale para quem tem conversas automatizadas rodando em volume: ser educado com a IA tem custo, e você escolhe como ele acontece.

1. Liste as conversas automatizadas que estão sob seu controle — começando pelo bot de atendimento, aquele que responde ao cliente sozinho. Resultado esperado: você sabe onde cada 'obrigado' se repete em escala, em vez de tratar o assunto como algo abstrato.
2. Decida a regra de cortesia do seu sistema: ele retribui a gentileza ou vai direto ao assunto. Resultado esperado: uma escolha formulada em uma frase, que você consegue repetir para outra pessoa sem hesitar.
3. Escreva essa decisão na instrução do bot, em vez de deixar no automático. Resultado esperado: o comportamento fica igual em todas as conversas e passa a ser algo que você pode revisar, ajustar e justificar.
4. Aplique o mesmo critério a qualquer outro fluxo que responda sozinho — mensagens de encerramento, confirmações, despedidas. Resultado esperado: a gentileza que continua existindo é a que você quis manter, não a que veio por padrão.

## Glossário

- Data center: o galpão de servidores onde a IA roda; é ali que a sua mensagem é processada e onde acontecem o gasto de energia e o de água.
- kWh (quilowatt-hora): unidade de consumo de energia; junta quanta potência uma máquina usa e por quanto tempo, por isso aparece em conta de luz.
- EPE: referência pública de consumo residencial no Brasil, usada para traduzir kWh em número de casas brasileiras.
- Hipótese: o ponto de partida assumido de um raciocínio — aqui, a proporção de mensagens que chegam com 'por favor' ou 'obrigado'.
- Projeção: resultado calculado a partir de uma hipótese, e não leitura de um medidor. Muda quando a premissa muda.
- Bot de atendimento: sistema que responde ao cliente sozinho, sem intervenção humana na conversa.
- Mensagem educada: mensagem que contém 'por favor' ou 'obrigado', a fatia que o cenário escolheu para contar.

## Para onde ir depois

- Abra a instrução do bot que você controla ainda hoje e localize o que ela diz sobre cumprimento e despedida; se não houver nada escrito ali, você acabou de encontrar o automático que ninguém assinou.
- Escreva a sua regra de cortesia em uma frase e teste a conversa de encerramento com ela aplicada, comparando o comportamento com o anterior.
- Leia as referências que circulam junto do tema: a resposta de Sam Altman no X, de abril de 2025, o texto 'The Gentle Singularity', de junho de 2025, e a fala dele à Axios, de julho de 2025.
- Consulte a EPE para entender o consumo residencial médio no Brasil e refazer sozinho a comparação entre kWh e casas.
- Refazendo a conta com outra proporção no lugar de 1 em cada 25, você percebe na prática o quanto o resultado é sensível à premissa — e passa a cobrar essa informação sempre que vir uma cifra parecida circulando.

## Além do vídeo

- No vídeo de origem, a pergunta é formulada sobre o ChatGPT, mas as cifras do cenário não são atribuídas a esse produto nem a qualquer outro assistente específico.
- A pesquisa da Future, de dezembro de 2024, aparece listada como referência sem que seja detalhado o que ela mediu.
- A resposta de Sam Altman ao tema, registrada como postagem de abril de 2025 no X, é apontada como referência sem que o conteúdo da resposta seja reproduzido.
- A nota de transparência de que as cenas são desenhadas, sem relação com as marcas citadas.
- Os 32 mil litros de água entram na conta sem comparação doméstica equivalente, diferentemente da energia, que ganhou a equivalência com as 6 mil casas.
