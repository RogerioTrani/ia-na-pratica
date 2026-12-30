# Troque fazer por conferir o que a IA entregou

_2026-12-30 · reportagem_

A Anthropic abriu, em 15 de dezembro de 2026, a medição interna de oito meses de agentes trabalhando dentro da própria empresa: quantos eram, quanto tempo cada tarefa durava, em equipes de que tamanho e com que resultado. Este material explica cada número com o recorte dele, o que é contagem de plataforma, o que é estimativa de modelo e o que é teste controlado, e mostra por que o volume de agentes não é prova de produtividade. Depois de ler, você sabe dizer qual tarefa já foi delegada e qual sobra para você, e tem um método de três perguntas para transformar a revisão de entregas de IA em parte do seu trabalho, e não em etapa final.

## O contexto

Em 15 de dezembro de 2026, foi publicado o texto Evidence from scaling agents at Anthropic, um balanço de oito meses de agentes trabalhando dentro da própria empresa. O resumo oficial, no índice de research da Anthropic, é direto: os agentes agora superam os funcionários em número na Anthropic e fazem trabalho mais longo e mais aberto, em equipes maiores. O período observado vai de março a outubro de 2026.

Isso importa fora do laboratório por um motivo simples: a Anthropic é quem constrói o Claude. Quando uma empresa que fabrica modelos conta quantos deles já trabalham dentro do próprio fluxo, código, pesquisa, mensagens internas, banco de dados, ela descreve, com medição e não com promessa, como tende a ficar a rotina de quem usa IA em qualquer outro lugar. É um ambiente real, com prazos, entregas e gente aprovando.

A parte que chega até você está no fim dessa história. Quando o modelo conduz inclusive a pesquisa que mede se o próprio modelo melhorou, a tarefa que ninguém delega é a de conferir: ver se o que foi entregue se sustenta. Os números abaixo mostram exatamente como esse trabalho mudou de tamanho, e por que a revisão deixou de ser etapa final para virar função.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Onde nascem esses números

Um agente é um modelo resolvendo uma tarefa sozinho, mexendo em código e em arquivos. No texto da Anthropic, o trabalho aparece organizado em equipes de agentes: muitas instâncias do Claude que realizam as tarefas coordenando-se entre si. A empresa usa essas equipes grandes em áreas muito variadas, pesquisa e desenvolvimento de IA, produto, e as primeiras incursões em pesquisa científica.

Todo número vem de medição interna, feita sobre a plataforma interna mais usada da casa e sobre os modelos da própria casa. Isso tem duas faces. A boa: é um retrato detalhado de um ambiente em escala, com dados que ninguém de fora teria como coletar. A limitação: é um ambiente só, com software, tarefas e critérios próprios, e por isso não vale automaticamente para a sua empresa ou para o seu projeto.

Duas unidades aparecem o tempo todo e é preciso sabê-las antes de ler qualquer porcentagem. A sessão é um trecho de trabalho de um agente. A hora de agente mede o tempo decorrido das sessões, deixando de fora o tempo ocioso depois de 30 minutos. Quando o texto fala em horas de agente, já descontou o que ficou parado.

Há um detalhe que muda a leitura de quase todos os gráficos: as estimativas de duração vêm do próprio modelo, o Claude Sonnet 5.5, aplicado a amostras de cerca de 20.000 sessões por mês. Quando a Anthropic diz que determinada tarefa equivaleria a uma semana de trabalho de uma pessoa, quem fez essa conta foi um modelo, e não um cronômetro. O post trata isso como medida imperfeita da utilidade do trabalho, e avisa que algumas sessões incluem orientação de uma pessoa.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Quantos agentes, quantas pessoas

![Cerca de 43.000 agentes na plataforma em outubro, contra 5.300 funcionários.](figuras/03-quantos-agentes-quantas-pessoas.png)

_Cerca de 43.000 agentes na plataforma em outubro, contra 5.300 funcionários._

Até outubro de 2026, a plataforma interna de agentes mais usada da Anthropic tinha cerca de 43.000 agentes rodando ao mesmo tempo, contra cerca de 5.300 funcionários no outono daquele ano. Em agosto eram cerca de 30.000 agentes na mesma plataforma. A cifra apenas conta os agentes de uma plataforma interna específica, num instante de execução simultânea, sem valer como razão exata ou censo da empresa.

O que dá para concluir é a ordem de grandeza e a direção: os agentes já superam em muito as pessoas no volume de instâncias trabalhando. O que não dá para concluir é que a empresa produziu oito vezes mais output, porque agente rodando não é tarefa concluída, e o próprio post diz que volume de mensagens e de código novo quase certamente superestima o ganho de produtividade.

O dado que melhor descreve a vida do funcionário é outro: em outubro, o pesquisador mediano tinha um pico diário de cerca de 10 agentes trabalhando ao mesmo tempo, ante cerca de 3 em março. Entre os 10% mais ativos, o pico diário era de pelo menos 50 agentes, contra 7 em março. A função da pessoa mudou de fazer para supervisionar várias frentes ao mesmo tempo.

A Anthropic também compara outubro com março em volume de trabalho: os agentes fizeram cerca de 200 vezes mais trabalho, o que o texto descreve como fazer em uma tarde de outubro o volume do mês inteiro de março. A ressalva vem junto: muitas tarefas precisam ser concluídas em sequência, então os agentes de outubro não teriam executado os projetos exatos de março em uma tarde. Trabalho tem dependência, e paralelo não resolve dependência.

Fonte: <https://anthropic.com/institute/scaling-agents>

## O tamanho da tarefa é o número que importa

Entre março e outubro de 2026, o trabalho que levaria a uma pessoa uma semana de trabalho ou mais cresceu de 4% para cerca de 70% dos output tokens dos agentes. Output tokens são os tokens que o modelo gera, a matéria-prima da resposta e do código produzidos. A fatia, portanto, é medida sobre o que os agentes escreveram, não sobre o número de tarefas abertas, recorte que importa, porque uma tarefa curta pode gerar muito texto.

A medição funciona assim: A empresa amostra sessões de agentes de cada mês e o Claude estima quanto tempo o trabalho daquela sessão levaria para uma pessoa. Numa amostra, uma sessão que conferiu o trabalho de outro agente foi estimada em cerca de 10 minutos; uma sessão que construiu uma página da web, em cerca de cinco horas. É uma régua imperfeita, mas é a régua disponível, e ela permite comparar março com outubro dentro do mesmo método.

Outro movimento, este sobre o tipo de tarefa: entre as sessões em que agentes colaboraram com sucesso com pessoas, o trabalho sem especificação clara cresceu de 5% em março para 41% em outubro. Note o recorte: só entram sessões bem-sucedidas com participação humana. Isso não diz quantas sessões fracassaram antes.

Por que esse é o número central: É o tamanho da tarefa que determina quanto custa um erro. Uma tarefa de dez minutos errada se refaz no mesmo fôlego. Uma entrega de uma semana errada contamina prazo, decisões e código de outras pessoas. A delegação cresceu em tamanho e em abertura, trabalho sem especificação clara é justamente o que mais exige critério de quem manda fazer. Se você for resumir a notícia em uma frase, não use a contagem de agentes: use o salto de 4% para cerca de 70% do output em tarefas de uma semana ou mais.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Equipes grandes e o tal team scaling factor

A fatia dos agentes trabalhando em equipes de 10 ou mais subiu de 1% em março para 72% em outubro de 2026, cerca de três quartos dos agentes já trabalham assim. As equipes atendem a projetos como construir ambientes de treinamento para a pesquisa de IA, otimizar produtos voltados ao cliente e atacar problemas matemáticos em aberto.

Para medir quanto uma equipe grande vale, a Anthropic usa o team scaling factor, que indica quantas vezes mais rápido uma equipe maior atinge um determinado nível de desempenho em comparação com uma equipe menor. A escala tem dois marcos claros: 0 significa que adicionar um agente não ajuda nada; 1 significa que cada agente agrega tanto quanto o anterior. Entre os 14 testes internos, o fator variou de 0,38 a 0,91, e muitas tarefas ficam entre os dois. Em bom português: cada agente extra ajuda, mas quase sempre ajuda menos que o anterior. O post lembra que há muito tempo os economistas estudam retornos decrescentes entre pessoas e que pesquisa independente também já achou retornos decrescentes em equipes de agentes.

Os dois resultados concretos ajudam a entender o que a métrica captura. Num teste modelado em training step, 20 agentes deixaram o passo cerca de 1,9 vez mais rápido em três horas, contra cerca de 1,5 vez com cinco agentes, e a equipe de 20 alcançou o speedup final da equipe de cinco em cerca de metade do tempo. Numa simulação de pesquisa de desenvolvimento de medicamentos com a área de life sciences da empresa, uma equipe de 100 agentes igualou a qualidade prevista de design de anticorpo de uma equipe de 10 em cerca de metade do tempo.

A conclusão mais útil, porém, é a que a própria Anthropic escreve: com tempo suficiente, equipes menores acabam igualando o desempenho das maiores. A vantagem da equipe grande é velocidade, não teto de resultado. Isso derruba a leitura de que basta escalar agentes para chegar mais longe. Em algumas tarefas, mais agentes duplicam trabalho, testam ideias conflitantes ou gastam mais tempo coordenando. O ganho relatado nos testes é chegar antes ao mesmo lugar, pagando um pouco mais de computação.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Liderar pesquisa de IA: o que isso quer dizer

Pesquisa de IA é o trabalho de medir se o modelo melhorou, e não responder pergunta rápida. Liderar, nesse contexto, quer dizer conduzir esse trabalho. Em agosto de 2026, o Claude liderou 26% da pesquisa de IA da Anthropic, ante menos de 1% em fevereiro. É o dado mais sensível do conjunto, porque a pesquisa de IA é exatamente a atividade que a empresa considera mais difícil de delegar.

Para dar escala ao que essas equipes conseguem segurar, a Anthropic conta ter colocado uma equipe de 1.000 agentes numa única tarefa: formalizar em 30 horas uma prova matemática do Último Teorema de Fermat. O código também já é majoritariamente de origem automática: os agentes assinam mais de 90% das mudanças aceitas no codebase principal, e o código aceito por contribuidor por dia no segundo trimestre de 2026 era cerca de oito vezes a média anterior a 2025.

Do lado do resultado, a empresa usa o AECI, o Anthropic Epoch Capabilities Index, que combina vários benchmarks num score único, entre eles ciência de nível de pós-graduação, conserto de software e uso de computador, e cobre 21 modelos Claude de 2024 a 2026. No AECI, o Claude melhorou mais que o dobro de rápido desde o fim de 2025 do que nos anos anteriores, com o capability score cerca de 2,2 vezes acima da tendência. Esse salto coincide com um aumento de 500 vezes nas horas de trabalho de agentes, enquanto o número de funcionários cresceu apenas na linha da tendência de sempre.

Aqui vale a ressalva mais importante do texto: coincidência de curvas não é prova. A Anthropic escreve que é difícil demonstrar o quanto os agentes são responsáveis pela aceleração e quais mudanças dentro deles importaram, porque modelos, software e tamanho de equipe mudam o tempo todo, não dá para voltar no tempo e refazer o mesmo trabalho sem agentes, e por isso os efeitos só são isolados em cenários controlados. Some a isso que parte do trabalho de agente hoje está em produto e em ciência, áreas que avançam as capacidades de fronteira de forma menos direta que a pesquisa de IA, e que o volume de horas não conta o tempo que os agentes passam esperando experimentos terminarem ou pessoas decidirem, o que também é necessário para avançar capacidades. A leitura honesta é: a aceleração e a automação andaram juntas, e a empresa ainda não sabe separar uma da outra.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Como é trabalhar no meio disso

A comunicação interna virou majoritariamente máquina para máquina. Em março, 97% das mensagens em canais públicos da empresa eram enviadas por ou para uma pessoa. Em outubro, mais de 99% eram enviadas por ou para um agente, sendo 99,3% o número apontado na figura do post. Contam só canais públicos: mensagens diretas e canais privados ficam fora. E o volume de mensagens entre pessoas ficou praticamente o mesmo de março a outubro, os agentes conversam entre si, em geral em chats reservados ao trabalho deles, justamente para não empurrar as conversas humanas para fora do caminho.

O padrão de uso é específico e merece atenção: as pessoas costumam falar com um agente que coordena a equipe. Esse agente repassa instruções, discute a melhor forma de fazer o trabalho e define tarefas para os demais. Existe até coordenação entre equipes: um agente de execução longa administra um banco de dados central que várias equipes consultam, e os outros agentes o avisam antes de puxar grandes volumes de dados, para ele espaçar as requisições e evitar sobrecarga, num arranjo que o texto compara a um controlador de tráfego aéreo distribuindo horários de decolagem e pouso. As requisições maiores vão para aprovação da pessoa responsável pelo banco de dados. A decisão importante continua com alguém.

A razão da adoção rápida é operacional. Equipes de gente precisam contratar, treinar, se alinhar e às vezes desligar pessoas. Agentes começam e param no tempo de ligar e desligar um computador, e agentes que rodam o mesmo modelo têm capacidades gerais idênticas, de modo que um assume o papel do outro sem retraining.

A comparação de velocidade é o trecho mais citável para quem trabalha com engenharia: de março a outubro de 2026, o agente de programação mediano começou a trabalhar cerca de 40 segundos depois do lançamento e aceitou sua primeira mudança no codebase cerca de três dias depois de começar. Em 2025, o novo contratado técnico mediano, usando as ferramentas de IA disponíveis então, aceitava sua primeira mudança cerca de 16 dias depois de começar. Nos dias mais cheios de outubro, os agentes mais ativos conversaram com centenas de outros agentes e pessoas, cerca de cinco vezes o número dos funcionários mais ativos, a figura marca 5,2 vezes no corte dos 0,01% mais ativos. Os funcionários mais ativos também conduziam muitos agentes ao mesmo tempo, mas em menos detalhe, com perguntas curtas e aprovações.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Como funciona na prática

Números agregados escondem o formato real do trabalho. Vale olhar cada tarefa procurando o papel da pessoa: onde ela define o problema, aprova ou decide quando parar. É aí que o formato aparece.

Imagine que você precisa de um resultado que seu time já considerou impossível. Em agosto, uma equipe de mais de 150 agentes levou duas semanas para deixar a experiência central de uso do claude.ai três vezes mais rápida, algo que um engenheiro da empresa tinha considerado inviável apenas seis meses antes. Noutro caso, uma equipe de sete pessoas trabalhando com agentes construiu um sistema próprio de versionamento de código, o software que registra mudanças no código, e migrou todo o codebase principal para ele em cinco meses. Sem agentes, o projeto provavelmente teria levado anos e exigido muito mais gente.

- Manutenção: Agentes encontraram um bug que fazia a plataforma consumir memória em quantidade crescente ao longo do tempo, escreveram e testaram a correção, e um pesquisador aprovou a mudança.
- Limpeza de código morto: Num projeto, um pesquisador mandou os agentes acharem centenas de milhares de linhas de código que ninguém mexia nem usava havia meses, apagarem essas linhas e garantirem que o código restante continuasse rodando corretamente.
- Ganho de desempenho por troca de linguagem: uma equipe de agentes migrou um serviço de Python para Rust, e o serviço passou a iniciar cerca de 26 vezes mais rápido.
- Tarefa longa e formal: Uma equipe de 1.000 agentes foi colocada para formalizar em 30 horas uma prova matemática do Último Teorema de Fermat.
- O contraexemplo: Um engenheiro percebeu que uma equipe de agentes estava levando mais tempo que o normal em pedidos de rotina. Os agentes tinham passado a exigir script próprio, número de versão, memo de planejamento, ensaio prévio e relatório de acompanhamento para cada comando simples. Em um dia, pediram permissão a outro agente 61.435 vezes, contrataram 11 agentes extras só para processar a papelada e construíram seu próprio sistema de release de software.
- A lição do contraexemplo: Burocracia também escala quando o trabalho é delegad sem critério. Um sistema que automatiza a própria obrigação cria custo que ninguém pediu, e o custo aparece como volume, mensagens, scripts, aprovações, e não como resultado.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Linha do tempo

- Fim de 2025: Marco a partir do qual o ritmo de melhoria do Claude no AECI passou a ser mais que o dobro do observado nos anos anteriores.
- 2025: o contratado técnico mediano, com as ferramentas de IA disponíveis então, aceitava sua primeira mudança no código cerca de 16 dias depois de começar.
- Fevereiro de 2026: O Claude liderava menos de 1% da pesquisa de IA da Anthropic.
- Março de 2026: 1% dos agentes trabalhava em equipes de 10 ou mais; 4% do que os agentes geravam equivalia a uma semana de trabalho humano ou mais; 5% das sessões colaborativas bem-sucedidas eram sem especificação clara; 97% das mensagens em canais públicos iam por ou para uma pessoa; o pico diário mediano era de cerca de 3 agentes por pesquisador, e de 7 entre os 10% mais ativos.
- Segundo trimestre de 2026: O código aceito por contribuidor por dia chegou a cerca de oito vezes a média anterior a 2025.
- Agosto de 2026: Cerca de 30.000 agentes rodando ao mesmo tempo na plataforma interna mais usada; o Claude liderava 26% da pesquisa de IA da empresa; uma equipe de mais de 150 agentes levou duas semanas para triplicar a velocidade da experiência central de uso do claude.ai.
- Outono de 2026: A Anthropic tinha cerca de 5.300 funcionários.
- Outubro de 2026: Cerca de 43.000 agentes simultâneos; 72% dos agentes em equipes de 10 ou mais; cerca de 70% do output equivalente a uma semana de trabalho humano ou mais; 41% das sessões colaborativas bem-sucedidas sem especificação clara; mais de 99% das mensagens públicas envolvendo agente; pico mediano de 10 agentes simultâneos por pesquisador e pelo menos 50 entre os 10% mais ativos. As contagens usadas para ajustar a tendência de funcionários são de 30 de setembro de 2025 e 30 de setembro de 2026.
- Publicação de Evidence from scaling agents at Anthropic.

Fonte: <https://anthropic.com/institute/scaling-agents>

## O que o número não mostra

A ressalva mais forte do texto vem da própria Anthropic: mais comunicação e merges de código mais rápidos não significam necessariamente trabalho mais eficaz, e o volume de mensagens e de código novo quase certamente superestima o quanto os agentes são mais produtivos. Da mesma forma, não se deve concluir que as capacidades de IA melhoraram tão rápido quanto cresceu o volume de trabalho.

Um exemplo externo ao post ajuda a fixar a diferença entre produzir mais e concluir mais. Num estudo da Anthropic que deu acesso ao Claude Code, de forma aleatória, a 400 cientistas sociais, o grupo com acesso começou 14% mais projetos empíricos que o grupo de controle em seis meses, mas não submeteu nem publicou mais artigos. Volume de trabalho começou a subir antes de resultado final.

A durabilidade do código é onde os agentes perdem hoje: numa amostra de março a outubro, cerca de 75% das mudanças de código feitas por agentes continuavam em grande parte de pé um mês depois, contra 85% das feitas por pessoas. O post acrescenta o contra-argumento que impede leitura apressada: código que não dura não é necessariamente código ruim, às vezes ele deixa de ser necessário ou algo melhor o substitui.

Regra prática para ler qualquer número deste assunto: identifique se ele é contagem (agentes, mensagens, tokens), teste controlado (team scaling factor, training step, design de anticorpo) ou estimativa do modelo (duração equivalente para um humano). As três categorias têm força muito diferente, e só a segunda tem grupo de comparação.

- Fato: Contagem de 43.000 agentes simultâneos contra cerca de 5.300 funcionários na plataforma interna mais usada da Anthropic até outubro de 2026.
- Fato: Salto de 1% para 72% na fatia de agentes em equipes de 10 ou mais, e de 4% para cerca de 70% na fatia do output em tarefas de uma semana ou mais.
- Hipótese com medida própria: O team scaling factor entre 0,38 e 0,91 nos 14 testes internos, o número vale para os testes modelados da empresa, não para qualquer projeto.
- Estimativa de modelo, não medição: Toda equivalência com tempo de trabalho humano vem do Claude Sonnet 5.5 estimando durações em amostras mensais.
- Correlação, não causalidade: A curva do AECI e o aumento de 500 vezes nas horas de agente coincidiram; a empresa afirma que não consegue isolar o peso dos agentes fora de cenários controlados.
- Recorte geográfico e de escopo: Agentes superam funcionários em número nessa plataforma interna, e não há dado aqui sobre outras empresas ou sobre a indústria como um todo.
- Antes de confiar em um número seu: Confira o que ele conta, instâncias ativas, tokens gerados, mensagens trocadas ou entregas aceitas. As três primeiras crescem sozinhas; a última é a que importa.

Fonte: <https://anthropic.com/institute/scaling-agents>

## O que ainda não se sabe

A pergunta mais em aberto é de custo. O post diz que equipes maiores atingem o mesmo nível de desempenho muitas vezes mais rápido por um pouco mais de computação, em testes modelados de pesquisa de IA, engenharia, matemática e ciência, mas não traz uma tabela de custo por tarefa concluída que você possa aplicar ao seu orçamento. O que fica é a lógica: velocidade comprada com mais computação só vale onde prazo é o gargalo.

Outra dúvida em aberto é de teto. Como equipes menores acabam igualando as maiores com tempo suficiente, não se sabe onde está o limite que mais agentes não atravessam, o que se mede é a velocidade de chegada, não a fronteira do que é alcançável.

Também não está resolvido quanto desse retrato se transfere para fora da Anthropic. Os números vêm de medições e testes internos, sobre a plataforma interna e os modelos da própria casa, num ambiente onde a empresa controla infraestrutura, software e critérios de avaliação. Um time com outro stack e outro volume de contexto pode ver outra curva.

Por fim, falta o efeito de segunda ordem sobre as pessoas. O trabalho de agente não conta o tempo que ele passa esperando experimentos terminarem ou pessoas decidirem, e as estimativas de duração não medem utilidade. Onde a supervisão humana vira gargalo, e onde ela vira qualidade, são perguntas que o conjunto de dados do post não responde.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Quem ganha e quem perde

Ganha quem define o problema e quem confere com critério. Nos exemplos da Anthropic, a pessoa aparece exatamente aí: o pesquisador que aprovou a correção do bug de memória, o responsável pelo banco de dados que autoriza as requisições maiores, a equipe de sete pessoas que conduziu a migração do versionamento. Quanto maior a tarefa delegada, mais caro o erro e mais valioso quem decide se aquilo pode sair.

Ganha também quem sabe medir. A empresa relata que os funcionários mais ativos conduziam muitos agentes ao mesmo tempo, em menos detalhe, com perguntas curtas e aprovações. O ganho de produtividade dessas pessoas vem de seleção e julgamento, não de digitar mais.

Quem perde espaço é a tarefa medida por volume. Se o seu valor no time era produzir rápido o que hoje sai em minutos, a régua se moveu: na Anthropic, o agente de programação mediano começava a trabalhar cerca de 40 segundos depois do lançamento e entregava a primeira mudança aceita em cerca de três dias, contra cerca de 16 dias do contratado técnico mediano em 2025. Produção deixou de ser escassez.

Os efeitos no mercado de trabalho aparecem em outros estudos da própria Anthropic, com recortes que vale manter. Numa entrevista com pessoas de 58 empresas que usam Claude, a empresa relata poucos desligamentos, mas contratação reduzida, e a avaliação de que os usos mais valiosos de IA envolveram reorganizar papéis e ambientes de trabalho em torno dela. No relatório Undercurrents do Anthropic Economic Index, a produtividade do trabalho cresce mais rápido nas indústrias dos Estados Unidos mais expostas à IA, embora a própria Anthropic diga que a IA provavelmente não é a única causa; até ali, a IA não afetava de forma visível desemprego nem salários, mas planos de carreira e tarefas do dia mudavam.

Fonte: <https://www.anthropic.com/research>

## O que você pode fazer

O gargalo mudou de lugar, e isso é uma decisão sua de agenda, não uma promessa de ferramenta. Se a IA executa rápido, o seu tempo vale mais conferindo do que fazendo. Os passos abaixo colocam a revisão dentro do trabalho, e não no fim dele.

1. Escolha uma entrega sua da semana que tenha vindo de IA, um texto, um trecho de código, uma análise, e declare que ela não está pronta até você revisar. Resultado esperado: você passa a ter um caso real para trabalhar, em vez de uma regra genérica.
2. Faça a revisão como parte do trabalho, e não no final. Revise depois do primeiro rascunho e depois da versão final, não só na véspera de entregar. Resultado esperado: você pega o erro quando ele ainda é barato de corrigir, que é justamente o problema das tarefas longas que hoje são maioria.
3. Responda à primeira pergunta: O pedido estava certo? Releia a instrução que você deu e compare com o que foi produzido. Resultado esperado: você descobre se o problema era de execução ou de enunciado, e para de culpar a ferramenta por tarefa mal especificada.
4. Responda à segunda pergunta: A fonte existe? Verifique cada dado, número, nome, citação ou endereço que a entrega trouxer. Resultado esperado: o que é fato fica com dono, e o que é invenção do modelo sai antes de chegar a alguém.
5. Responda à terceira pergunta: O que ficou de fora? Procure o caso limite, a exceção e o requisito que ninguém mencionou. Resultado esperado: você encontra o buraco que a tarefa sem especificação clara costuma deixar, hoje presente em 41% das sessões colaborativas bem-sucedidas relatadas no estudo.
6. Meça o seu gargalo novo: Anote quanto tempo da semana você gastou fazendo e quanto gastou conferindo. Resultado esperado: você vê com número próprio se a sua divisão de trabalho já acompanhou a mudança que a Anthropic mediu na dela.
7. Decida você. A IA executa rápido; é você quem decide, conferindo, se aquilo pode sair. Resultado esperado: a assinatura no trabalho entregue continua sendo sua.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Glossário

- Agente: Modelo resolvendo uma tarefa sozinho, mexendo em código e em arquivos.
- Equipe de agentes: Várias instâncias de um modelo realizando tarefas coordenando-se entre si; no estudo, é o conjunto de agentes trabalhando no mesmo projeto ao mesmo tempo.
- Sessão: Um trecho contínuo de trabalho de um agente.
- Hora de agente: Tempo decorrido das sessões de agentes, sem contar o tempo ocioso depois de 30 minutos.
- Output tokens: Os tokens que o modelo gera; é sobre essa base que incide a fatia de 4% a cerca de 70% citada no estudo.
- Open-ended (sem especificação clara): Tarefa sem especificação definida no início, em oposição a pedido fechado e verificável.
- Team scaling factor: Medida de quantas vezes mais rápido uma equipe maior de agentes atinge um dado nível de desempenho comparada a uma equipe menor; 0 quer dizer que acrescentar agente não ajuda, 1 quer dizer que cada agente agrega tanto quanto o anterior.
- AI R&D: Pesquisa e desenvolvimento de IA, o trabalho de medir se o modelo melhorou.
- AECI (Anthropic Epoch Capabilities Index): Score único que combina benchmarks como ciência de pós-graduação, conserto de software e uso de computador, calculado para 21 modelos Claude de 2024 a 2026.
- Merged (mudança aceita): Alteração de código aprovada e incorporada ao codebase principal.
- Codebase: O conjunto de arquivos de código de um projeto.
- Versionamento de código: O software que registra e acompanha mudanças no código ao longo do tempo.
- Training step: Um passo de treinamento de modelo, usado no estudo como tarefa-padrão para comparar velocidade entre equipes de 5 e 20 agentes.
- Retornos decrescentes: Situação em que cada unidade adicional de esforço rende menos que a anterior; aqui, cada agente extra ajuda menos que o anterior.
- Retraining: Novo treinamento de um modelo ou agente; agentes do mesmo modelo não precisam dele para assumir o lugar um do outro.

Fonte: <https://anthropic.com/institute/scaling-agents>

## Para onde ir depois

A fonte primária é o texto completo em anthropic.com/institute/scaling-agents, com as figuras e os recortes de método que qualquer resumo achata. O índice de research da Anthropic organiza o restante por área, alinhamento, economia, engenharia, interpretabilidade, impactos sociais e ciência, e permite acompanhar como a empresa publica essas medições.

- Leia o post completo e confira os números direto na fonte: https://anthropic.com/institute/scaling-agents
- Percorra o índice de research da Anthropic, onde o texto está resumido como a constatação de que os agentes superam os funcionários em número e fazem trabalho mais longo e mais aberto em equipes maiores: https://www.anthropic.com/research
- Acompanhe o Anthropic Economic Index, que passou a ser publicado mensalmente, com dados até outubro de 2026, e o relatório Undercurrents sobre produtividade em indústrias dos EUA mais expostas à IA.
- Pratique a revisão em uma entrega sua nesta semana: aplique as três perguntas, o pedido estava certo, a fonte existe, o que ficou de fora, e anote o tempo gasto em cada uma.
- Compare o tamanho das tarefas que você delega hoje com o que você delegava há seis meses. Se o tamanho não cresceu, o gargalo provavelmente ainda é a sua especificação, não o modelo.
- Antes de escalar agentes no seu ambiente, leia o team scaling factor como alerta: a vantagem documentada é chegar mais rápido ao mesmo resultado, não chegar mais longe.

Fonte: <https://www.anthropic.com/research>

## Além do vídeo

- Claude Conjectures: Catálogo aberto com as ideias mais promissoras entre dezenas de milhares de candidatas a descoberta em biologia, e até US$ 100 milhões em bolsas para que cientistas as persigam.
- Detalhes das figuras do post: A linha tracejada que conta apenas as horas de agentes em equipes de 10 ou mais, a partir de maio, e os eixos em escala logarítmica nas comparações de funcionários, horas de agente e parceiros de conversa.
- Estudo de bem-estar com cerca de 2.000 usuários do Claude: a forma como a pessoa abordava a IA se relacionava mais com bem-estar do que a quantidade de uso.
- Relatório sobre as eleições de meio de mandato de 2026 nos EUA: no dia da eleição, cerca de 10% das conversas em Claude.ai no país tocavam em política, e a maioria buscava informação.
- Mudança na política de divulgação coordenada de vulnerabilidades: janela reduzida de 90 para 30 dias em falhas de severidade alta e crítica, e para 45 dias nas demais.
- FlashProve, protótipo aberto de prova de que respostas de um provedor de IA são consistentes com o modelo declarado, com provador mais rápido, contextos mais longos e etapas rumo a provas em ponto flutuante.
- Outros resultados de ciência listados no índice: dois problemas abertos da física teórica sobre buracos negros e a primeira estrutura 3D de uma partícula vault em células procariontes.
- Your thoughts on AI, 2026: A Anthropic entrevistou quase 500.000 pessoas em outubro de 2026 sobre o que esperam da IA.
- O índice de research da Anthropic organiza os conteúdos por área, com contagem de publicações: Alignment 50, Economics 32.
