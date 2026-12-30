# 100 vezes mais gasto com agente na Anthropic

_2026-12-30 · noticia_

A Anthropic abriu os números internos de 2026 sobre o uso de agentes de IA na sua própria pesquisa, e o dado de choque é o gasto: o pesquisador mediano das áreas de Research, Safety e Inference passou a gastar cerca de 100 vezes mais em agentes do que em janeiro, medido a preço de lista da API. A apostila explica como essa conta foi feita, o que é a escala de automação AL0 a AL5 criada pela Epoch AI, onde a IA já conduz a tarefa de ponta a ponta e onde ela ainda não chega, e por que quase metade do trabalho em AL4 não significa nenhuma frente totalmente autônoma. Você vai entender o funil que vai do gasto ao código e deste ao trabalho concluído, os seis ingredientes que um agente precisa para fechar serviço sozinho e a diferença entre trabalho nítido e trabalho embaçado. No fim, você saberá aplicar o mesmo método à sua equipe: levantar o custo por pessoa, achar quem já usa demais, mapear o que falta para o agente terminar sozinho e decidir por onde começar.

## O fato

A Anthropic publicou uma atualização do relatório em que mede como a IA está mudando o trabalho de pesquisa em IA dentro da própria empresa, com dados de 2026. O número de abertura: o pesquisador mediano das organizações Research, Safety e Inference passou a gastar cerca de 100 vezes mais com agentes de IA do que gastava em janeiro, medido em preços de lista da API, ou seja, o que um cliente pagaria por aquelas chamadas.

O relatório traz dois conjuntos de medidas. Um é o Anthropic R&D Automation Index, que divide a pesquisa em 542 frentes contínuas de trabalho e dá a cada uma uma nota de automação, de AL0 a AL5. O outro é um dataset novo, mais amplo, construído a partir dos rastros que pessoas e agentes deixam nos canais internos. A janela não é única: o gasto diário por pesquisador vai até 22 de novembro em média móvel de 28 dias, as avaliações de automação foram feitas em janeiro, abril, julho e outubro de 2026, e alguns indicadores correm até o fim de novembro ou o início de dezembro.

A conclusão central tem duas faces. No fim de novembro, cerca de metade do trabalho de pesquisa e desenvolvimento em IA estava em AL4, o nível em que a IA conduz a tarefa e a pessoa supervisiona e aprova, contra menos de 1% em fevereiro e 26% em agosto. E nenhuma frente chegou a AL5, o nível de autonomia total: a empresa afirma que não há nenhuma área da sua pesquisa sendo feita de forma totalmente autônoma.

No mesmo período de publicações, a Anthropic também soltou o Working with AI, um estudo qualitativo com empresas clientes nos Estados Unidos sobre adoção de IA fora do laboratório. A empresa diz que considera isso crítico para o público e para formuladores de política porque a IA passa a ter papel crescente no seu próprio desenvolvimento, e afirma ter ficado satisfeita por ver a OpenAI publicar relatórios parecidos de uso interno, com incentivo a mais transparência de outros laboratórios.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Por que isso importa

Um laboratório de fronteira é o lugar onde a automação do trabalho de IA aparece primeiro, porque é ali que os modelos são testados na tarefa mais difícil que existe: melhorar os próprios modelos. Quando a Anthropic mostra que o gasto por pesquisador subiu 100 vezes num ano, ela está mostrando uma mudança de organização do trabalho, não só de consumo de ferramenta. A pessoa deixa de ser a que executa e passa a ser a que dirige.

Isso é o que o relatório chama de virada de AL3 para AL4. Em AL3 a IA colabora sob direção próxima da pessoa. Em AL4 a IA conduz a tarefa de ponta a ponta a partir de um pedido de alto nível, e a pessoa supervisiona, corrige o rumo e aprova o resultado. A empresa diz que, em boa parte da sua pesquisa, a pessoa hoje dá a direção geral e supervisiona enquanto a IA faz a maior parte do trabalho, muitas vezes vários agentes ao mesmo tempo.

O segundo ponto é o gargalo. A Anthropic descreve um funil: o crescimento encolhe à medida que se aproxima do resultado final. Gasto subiu cerca de 100 vezes, código por pessoa subiu cerca de 30 vezes e trabalho concluído por pessoa, cerca de 9 vezes. A leitura da empresa é o padrão clássico de processo: acelerar uma etapa empurra o gargalo para a etapa seguinte, porque código é só uma entrada da pesquisa.

Por fim, há o efeito no ritmo do avanço. A empresa diz que os dados sugerem que gargalos do processo de pesquisa podem estar se afrouxando, mas afirma estar insegura sobre exatamente quanto isso acelera o aumento de capacidades, e é por isso, segundo ela, que adotou passos para dar ritmo ao desenvolvimento dos seus próprios modelos. Quem lê os números precisa ler os dois lados juntos: a medição mais detalhada publicada até agora sobre automação interna convive com um pedido explícito de freio.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Como foi medido: preço de lista e o recorte

A conta não usa o custo próprio da Anthropic. Cada uso é precificado ao que um cliente pagaria pela chamada correspondente na API, em preço de lista. Como alguns modelos internos não têm preço público, a empresa faz suposições simples, como usar o preço do modelo público mais próximo, e diz que essas escolhas envolvem juízo. Dependendo das hipóteses de preço, o crescimento do gasto ficou entre cerca de 60 vezes e 350 vezes, e os valores em dólares se moveram por um fator de dois ou mais.

O uso medido abrange Claude Code, Cowork, o Claude no Slack e os agentes internos. Ficam de fora os assistentes pessoais e o uso direto da API. A população considerada são os funcionários das organizações Research, Safety e Inference, definidos por linha de reporte. O gasto é por pesquisador, por dia, em média dos 28 dias de calendário anteriores, e o crescimento é medido em relação aos 28 dias que terminam em 31 de janeiro, indo até 22 de novembro.

A Anthropic diz que segue o método da OpenAI no que pode, e registra três diferenças. Ela conta o uso não interativo, divide entre as pessoas de um canal os agentes ali compartilhados, na proporção do uso individual de cada uma, e deixa de fora assistentes pessoais e uso direto de API. Por causa disso, os números das duas empresas não se comparam linha a linha.

O gasto também oscila com preço e popularidade dos modelos. A empresa separa isso do uso de fundo: o gasto variou com a curva de preços, mas o uso subjacente subiu de forma constante na maior parte do ano. Nas figuras, as linhas tracejadas mostram o uso individual do pesquisador e as linhas cheias somam a parte que lhe corresponde nos agentes usados em comum pelas equipes.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## O índice de automação: a escala AL0 a AL5

O Anthropic R&D Automation Index organiza a pesquisa em 542 frentes contínuas de trabalho, os workstreams, e avalia cada uma numa escala de seis níveis definida pela Epoch AI, de AL0, sem envolvimento de IA, a AL5, totalmente automatizado. As notas são dadas por agentes Claude. A escala completa fica assim: AL0 sem IA; AL3 com a IA colaborando sob direção close da pessoa; AL4 com a IA conduzindo e a pessoa gerenciando; AL5 com execução autônoma de ponta a ponta com pouca ou nenhuma participação humana.

A Anthropic fez questão de desfazer um atalho de linguagem. Ela usou antes a expressão AI leads para o AL4 e agora diz que o encurtamento esconde a supervisão que está na definição completa da Epoch: a IA lidera e conclui a maior parte da tarefa a partir de um pedido de alto nível, enquanto a pessoa supervisiona, corrige o rumo e aprova as saídas. Já o AL5 exige autonomia de ponta a ponta com pouca ou nenhuma participação humana.

Foi nesse AL4 que a fatia do trabalho de pesquisa e desenvolvimento em IA chegou a cerca de metade no fim de novembro, contra menos de 1% em fevereiro e 26% em agosto. É um salto dentro da AL4 em menos de dez meses, medido sobre o mesmo conjunto de frentes.

Nenhuma frente chegou a AL5, e a razão é metodológica tanto quanto técnica. O índice só conta AL5 quando o trabalho totalmente autônomo é a norma ali. Se a pessoa configura uma tarefa recorrente para o agente mas continua entrando para revisar o trabalho ou reavaliar os objetivos, aquilo não é considerado autônomo, porque a pessoa segue necessária. Também pesa a granularidade: as frentes do índice são largas, então um sistema automatizado criado por gente pode cobrir só parte de uma frente ou atravessar várias frentes onde a autoridade ainda é humana. A empresa diz estar explorando níveis intermediários entre AL4 e AL5, por exemplo para marcar o ponto em que o agente faz o trabalho sem ajuda enquanto a pessoa ainda decide no que trabalhar e o que liberar.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Por tipo de tarefa: o que a IA conduz e o que ela não decide

![Fatia de tarefas em AL4 ou acima, por tipo de tarefa, em outubro.](figuras/05-por-tipo-de-tarefa-o-que-a-ia-conduz-e-o.png)

_Fatia de tarefas em AL4 ou acima, por tipo de tarefa, em outubro._

Para ver onde a automação entra, a Anthropic decompôs o trabalho por tipo, usando uma taxonomia da Epoch AI, o O*NET for AI R&D, que lista 62 tarefas em seis grupos: decidir, desenhar, construir, rodar, analisar e comunicar. Nessa taxonomia, uma tarefa é um passo dentro de uma unidade de trabalho, como disparar um run ou revisar código. Cada unidade rastreada foi desmontada nas tarefas que a compõem e cada tarefa recebeu um nível de automação.

Em outubro, a fatia de tarefas em AL4 ou acima ficou em 78% para analisar, 74% para construir, 70% para comunicar, 64% para rodar, 32% para desenhar e 14% para decidir. No resumo do relatório, cerca de 75% das tarefas de análise e construção, como escrever código ou interpretar experimentos, já rodavam nesse patamar, contra 14% das tarefas de decidir, como escolher no que trabalhar em seguida. Analisar é ler resultado de teste e entender o que aconteceu. Decidir é escolher o próximo experimento da fila.

A ordem não é um detalhe: Ela descreve o formato da nova divisão de trabalho. A IA assume as etapas em que existe um critério de acerto, leitura de dados, implementação, execução, comunicação de status, e deixa com a pessoa as etapas em que se escolhe objetivo e prioridade. A empresa alerta que só vê as tarefas que deixam registro nos canais internos e que os valores de tarefas individuais são aproximados.

Um ponto que evita leitura errada: Tarefa individual automatiza antes da frente inteira. Uma frente reúne muitas tarefas, algumas lentas de automatizar, então ver tarefas em AL5 não contradiz o índice, onde nenhuma frente está em AL5. As tarefas que a Anthropic viu rodarem sem pessoa no meio são passos rotineiros dentro de uma unidade maior, como monitorar runs, corrigir falhas comuns e postar atualização de status.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Na prática: kernels, ambientes de reforço e o código do repositório

O uso de agentes de código é a melhor ilustração de AL4. A Anthropic havia reportado que, em maio de 2026, o Claude assinava mais de 80% do código incorporado ao repositório, muitas vezes em colaboração turno a turno com uma pessoa. Hoje a maior parte do código é escrita pelos agentes internos, com a pessoa agindo mais como gestora, frequentemente dirigindo vários agentes ao mesmo tempo, e quase todas as mudanças aceitas no repositório são autoradas por esses agentes. A empresa identifica aí a passagem de AL3 para AL4: a mesma produção de código, mas com o humano mudando de posição na tarefa. Código merged é o que entra no repositório oficial.

O trabalho com kernels, o código de baixo nível que roda nas placas, também está quase todo em AL4. Os agentes propõem e testam ganhos de velocidade e a pessoa decide o que entra em produção. Em um caso citado, um modelo interno acelerou um dos kernels mais otimizados da empresa em menos de um dia.

O segundo caso mostra volume de candidatos, não só velocidade. Um pesquisador montou um sistema em que o Claude criou ambientes de reforço a partir de um briefing curto. Em três semanas saíram muitos candidatos e, depois da revisão humana, cerca de 2% deles viraram treino de produção. A taxa baixa é o ponto: sem a triagem humana, o sistema produzia mais candidatos do que trabalho aproveitável.

A Anthropic lembra que casos assim ainda são fatia pequena da pesquisa, mas pesam mais do que o número sugere, porque o índice pondera pelo tempo humano gasto na tarefa, e não pela contribuição dela para o avanço da IA. Ganho grande concentrado em poucas áreas pode aparecer subestimado nas médias. Ela também registra que a IA tem papel menor na geração de ideia: 23% das tarefas do tipo ter a ideia central estavam em AL4 ou acima, e a maior parte dos insights por trás dos avanços ainda vem de pessoas, embora veja sinais iniciais de o modelo achar boas ideias sozinho, com gente necessária para revisar, refinar e integrar.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## O funil: gasto, código, runs e trabalho concluído

![Multiplicadores dos registros de sistema, cada um com a sua base de comparação.](figuras/07-o-funil-gasto-codigo-runs-e-trabalho-con.png)

_Multiplicadores dos registros de sistema, cada um com a sua base de comparação._

Os registros de sistema contam o mesmo movimento por outro caminho. Em novembro, as linhas de código alteradas por contribuidor chegaram a cerca de 150 vezes a média da empresa entre 2021 e 2024. Os times centrais de treino lançavam cerca de 6 vezes mais training runs por semana do que a média de 2025, e no percentil 90 o salto foi de quase 30 vezes. Training run é uma execução de treino do modelo, do começo ao fim.

De janeiro a outubro, o funil fecha assim: Gasto do pesquisador mediano cerca de 100 vezes, linhas de código por pessoa cerca de 30 vezes, trabalho concluído por pessoa cerca de 9 vezes. No workstream mediano de pesquisa e desenvolvimento em IA, o trabalho concluído por pessoa cresceu cerca de 9 vezes, e a metade central das frentes cresceu entre cerca de 3 e 25 vezes, num conjunto de aproximadamente 1.100 frentes com trabalho concluído em janeiro e no mês analisado.

Para contar trabalho concluído, a empresa só considera concluída uma unidade que foi terminada e usada, e que uma pessoa pediu, trabalhou ou aprovou. Usada significa que outra pessoa incorporou, aprovou ou agiu sobre o resultado, porque agentes às vezes começam trabalho que ninguém aproveita depois.

Como quase nada disso tem registro automático, a Anthropic conferiu os dois métodos nos mesmos tipos de serviço, software e experimentos de modelo. Os rastros de trabalho mostraram alta de cerca de 11 vezes em software e 8 vezes em experimentos de modelo. Os registros de sistema deram cerca de 16 vezes para mudanças de código por autor e 4 vezes para runs de treino por pesquisador. As duas medidas contam coisas diferentes de formas diferentes, então os múltiplos não têm de coincidir, e ambas apontam para output várias vezes maior. O sinal de trabalho concluído é o mais ruidoso dos três, porque mudança de código e run de treino saem direto do sistema. A leitura da empresa é a de sempre em processo industrial: acelerar uma etapa empurra o gargalo para a etapa seguinte.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Os seis ingredientes que faltam para o agente fechar sozinho

![Os seis ingredientes de que o agente precisa para concluir a unidade de trabalho sozinho.](figuras/08-os-seis-ingredientes-que-faltam-para-o-a.png)

_Os seis ingredientes de que o agente precisa para concluir a unidade de trabalho sozinho._

Para concluir uma unidade de trabalho sozinho, o agente precisa de seis ingredientes, definidos no apêndice do relatório: iniciativa para perceber a necessidade e começar, mesmo dentro de um pedido mais amplo de alguém; mandato para assumir a tarefa; acesso aos sistemas e dados relevantes; contexto sobre planos e preferências das pessoas e como isso interage com o resto; capacidade, isto é, inteligência e julgamento para fazer a tarefa certa assumindo o que veio antes; e autoridade para prosseguir e liberar sem aprovação humana.

A medição é concreta: A Anthropic rastreada cerca de cinco unidades por frente em janeiro, abril, julho e outubro e marcava onde uma pessoa entrava para fornecer um dos seis ingredientes. Uma frente conta como tendo o ingrediente quando ninguém entrou em pelo menos quatro das cinco unidades. Em outubro, o mandato aparecia em 96% das frentes, tendo saído de cerca de 10% em janeiro. O acesso foi de quase zero a 66%. Capacidade ficou em 42%, contexto em 29%, iniciativa em 26% e autoridade em 19%.

Essa distribuição conta a história inteira. O agente já tem permissão para tocar o trabalho e já chega aos sistemas, mas ainda não tem o plano da cabeça das pessoas nem a palavra final. A empresa escreve que a capacidade segue sendo restrição de modelo, enquanto as lacunas de acesso e de autoridade refletem escolhas que ela mesma faz. Em outras palavras, mesmo em AL4 poucas frentes ficam de fora das mãos humanas: a pessoa ainda entra e decide o que vai para produção.

Unidades que andam sozinhas: Cerca de 14% das unidades de trabalho foram de ponta a ponta sem pessoa no meio em outubro, quase sempre sob um pedido amplo e de baixo risco, como postar um status. Entre as unidades com os seis ingredientes, cerca de 3% eram de alto risco, como mexer em sistema de produção ou em treino, o que dá 0,4% do total. A autonomia também se aglomera em configurações específicas de trabalho: o mesmo tipo de tarefa pode ser quase manual num canal e quase autônomo em outro, o que pode refletir adoção desigual.

Medido por duração, o movimento é parecido. Entre as unidades em que o agente tinha mandato, para tarefas que uma pessoa levaria de 2 a 4 horas, a conclusão autônoma subiu de cerca de 20% para cerca de 50% ao longo do ano. A unidade mediana levaria cerca de um dia de trabalho de uma pessoa. A OpenAI reportou alta parecida nesse porte, com estimativa de 46% de conclusão autônoma em outubro contra 23% em março, mas a Anthropic avisa que os dois números não são diretamente comparáveis: ela rastreia unidades inteiras em vez de tarefas de sessão de código, conta como assistida quando alguém forneceu acesso ou contexto, e usa outro modelo para estimar o tempo humano. Também não se comparam aos benchmarks de tempo de tarefa da METR, porque ali a pessoa fornece acesso e contexto desde o início e o conjunto de tarefas é fixo e curado, enquanto os resultados da Anthropic vêm de uma mistura cambiante de trabalho real.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Primeiro o trabalho nítido, depois o embaçado

O índice separa o trabalho nítido do trabalho embaçado. Nítido é o que tem meta já dada e sem disputa, como deixar um sistema mais rápido: com fatos, habilidade e experimentos suficientes, todos concordariam sobre o resultado melhor. Embaçado é o que exige decidir o objetivo ou trocar um bem por outro, como montar a pauta de pesquisa: pessoas bem informadas e concordes sobre os fatos ainda podem discordar. A classificação foi feita pelo Claude, que comparava pequenos grupos de frentes em muitas rodadas, e o resultado foi convertido num escore único por frente. Como verificação, a empresa reordenou um subconjunto usando só descrições de janeiro e fevereiro, quando quase nada estava em AL4, e achou o mesmo padrão.

Em outubro, 78% do quintil mais nítido estavam em AL4 ou acima, contra 14% do quintil mais embaçado. No ano, a fatia do tempo da equipe no grupo mais nítido caiu de 24% para 13%, e a do grupo mais embaçado subiu de 19% para 25%, tudo depois de julho. A leitura da empresa é que as pessoas mantiveram o controle dos objetivos, mas ela reconhece que o padrão também pode refletir o que os modelos ainda não fazem, e que a automação já começa a subir no trabalho embaçado.

Para o leitor que quer aplicar isso, a lição operacional é de sequência: automação pega primeiro onde a meta é nítida, porque aí o agente pode falhar barato e ser corrigido por um critério objetivo. Onde a meta é disputada, a máquina acelera a execução de uma decisão que ainda precisa ser tomada por gente.

O prompt é o próprio instrumento de ordenação, publicado pela Anthropic como ela o usou, em inglês. Ele instrui o modelo a ordenar frentes de trabalho da mais embaçada à mais nítida, julgar as decisões tomadas naquele trabalho e não ordenar por importância, dificuldade, senioridade nem por quem faz a tarefa.

```
You compare workstreams at an AI company. A workstream is a recurring kind of work, given as its place in the company's map of work, its purpose, and what one unit of that work looks like. Order them by how fuzzy or crisp the work is.

CRISP work has a goal that is already fixed and uncontested. The only question is how best to reach it, and it is clear what a better result looks like. With enough facts, skill, or experiments, everyone would agree on the answer. Examples: fixing a failing build, making code run faster.

FUZZY work involves deciding what the goal should be, or how to trade one good against another. Well-informed people who agree on all the facts could still disagree, because they value different things, such as whose interests count, what risk is acceptable, or what counts as a good result. Examples: setting a research agenda, deciding how a model should behave when values conflict.

Every workstream has a mix. Judge the decisions made in this work, not decisions made elsewhere that it serves. Work that is hard, or that has many possible designs, can still be crisp. Do not rank by importance, difficulty, how sensitive the topic sounds, seniority, or who or what does the work.

Reply with one line only: the item numbers from MOST fuzzy to MOST crisp, separated by spaces. Include every item once. No ties.
```

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Desenvolver modelos e reduzir risco: o tempo da equipe muda de lado

A Anthropic também dividiu o trabalho pelo objetivo principal, em oito áreas agrupadas em duas. Desenvolvimento de modelos é o que pode acelerar a própria pesquisa: treino central, harnesses de agentes, ferramentas de pesquisa e infraestrutura de treino. Mitigação de risco é o que avalia ou reduz dano: pesquisa e avaliação de segurança do modelo, monitoramento e contenção de agentes, salvaguardas contra uso indevido, segurança e preparação societal. A empresa admite que a linha é judgement call: treinar o modelo para ser mais honesto conta como mitigação, embora também o torne mais útil, e corrigir ambientes de reforço que permitem reward hacking conta como desenvolvimento, embora seja crucial para segurança.

Em outubro, 58% do trabalho de desenvolvimento de modelos estava em AL4 ou acima, contra 37% do de mitigação de risco. A diferença cai de 21 para cerca de 6 pontos quando se compara trabalho tão embaçado quanto o outro, porque a mitigação é desproporcionalmente embaçada: 26% do tempo nela cai no quintil mais embaçado, contra 12% no desenvolvimento. A nebulosidade da meta explica quase todo o vão de automação, mas não explica tudo.

A movimentação de gente é o dado mais revelador. De janeiro a outubro, o tempo da equipe em mitigação de risco quase triplicou, alta de 191%, contra 37% no desenvolvimento de modelos. Dentro da mitigação, o crescimento foi de cerca de 4 vezes em segurança e em monitoramento e contenção de agentes, e de cerca de 2 vezes em pesquisa e avaliação de segurança do modelo, que inclui alignment, interpretabilidade e testes de segurança. Segurança foi a maior fonte de tempo adicional. Essas estimativas contam só o tempo humano, não o trabalho dos agentes, e misturam realocação de gente que já estava na empresa com contratação nova.

A Anthropic acrescenta que moveu mais de 100 pessoas para trabalho de segurança e que isso é posterior aos dados de outubro, então a mudança aparece só parcialmente no relatório. A preocupação explícita é de ritmo: se a automação de desenvolver modelos avança mais rápido que a automação de proteger, a distância pode dificultar que a mitigação acompanhe. A empresa diz que quer a mitigação acompanhando o desenvolvimento e que, em parte do trabalho de segurança, mantém pessoas no loop por decisão, não por limitação do modelo.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Nas empresas: o relatório Working with AI

Fora do laboratório, a Anthropic publicou o Working with AI, resultado de 66 entrevistas com 58 empresas clientes nos Estados Unidos. Todas estavam em processo de adoção de IA, a maioria também usa ferramentas de outros fornecedores, e o elenco vai de startups nativas de IA a negócios centenários, com fabricantes, escritórios de advocacia, fundos, engenheiros estruturais, dentistas e contadores.

O achado que contraria o senso comum é a fonte de valor: a maioria das aplicações relatou ganhar aumentando a produção, e não cortando custo. Cerca de metade desse aumento veio de acelerar ou ampliar trabalho que já existia e a outra metade de melhorar qualidade de produto e serviço ou criar produtos novos. Os ganhos de valor maiores tenderam a exigir mudança real de processo ou de função, como revisão de IA em cada commit de código ou um gerente de marketing que passa a editar arquivos de diretrizes de marca em vez de desenhar peças individuais.

O estudo também descreve os dois modos de implantar e seus custos. Distribuir a ferramenta e esperar adoção de baixo para cima gera uso valioso, mas cria gargalos de adoção desigual e implantações de tarefa única. Impor uma solução de cima para baixo pode produzir insegurança de emprego, medo de vigilância no trabalho e resistência dos especialistas cuja colaboração é justamente o que precisa para montar um fluxo eficaz e duradouro. Nos relatos, houve muito poucos exemplos de demissões domésticas causadas por automação de IA; algumas empresas contrataram mais por causa da IA e a maioria relatou contratar menos, com muitas reduzindo o uso de terceiristas, sobretudo no exterior.

O caso mais didático é o de três escritórios de advocacia do mesmo setor, com a mesma tecnologia, que tiveram desfechos diferentes. Um automatizou o fluxo e ganhou eficiência com risco de deslocamento de função. Um travou nos gargalos de adoção, com atrasos, conteúdo gerado com erros e resistência ao uso, o que segurou tanto o ganho de produtividade quanto a demissão. Um reorganizou o trabalho sem eliminar postos: o time de TI passou a construir infraestrutura segura para hospedar aplicativos, e os advogados juniores foram obrigados a pegar o primeiro rascunho escrito pela IA e trabalhá-lo lado a lado com um sócio, para não perder a capacidade de julgar se um rascunho é bom.

Fonte: <https://www.anthropic.com/research/working-with-ai>

## As decisões de ritmo anunciadas pela empresa

Junto com os números, a Anthropic listsou medidas que diz estar tomando para dar ritmo ao próprio desenvolvimento, depois de tratá-las no seu AI R&D Risk Update de dezembro. A principal é o atraso do próximo grande pretraining run, o treino inicial do modelo. O motivo declarado é reforçar a segurança dos pesos do modelo e avançar em alignment, além de realocar mais gente para safety e security.

A empresa é explícita sobre o escopo desse freio: nada disso pausa pesquisa de menor escala, runs de pretraining subfrontier ou experimentais, nem pós-treino dos modelos de base já existentes. Entrou também um período experimental antes de aplicar um modelo frontier novo à pesquisa de capacidades, e recursos estão sendo realocados para o problema de acompanhar o ritmo com trabalho de segurança.

A lista de política pública que ela defende para laboratórios de fronteira inclui avaliação de risco, teste e auditoria, avaliadores embutidos, limite de velocidade para o autoaperfeiçoamento recursivo e ritmo controlado na fronteira. A Anthropic diz que passos voluntários não bastam sozinhos.

Outra frente é técnica: Verificação formal, no qual a pessoa revisa uma especificação curta do que o programa deve fazer e a IA escreve o código junto com uma prova verificável por máquina de que o código atende à especificação. É o tipo de supervisão que não depende de gente lendo cada linha, e a empresa disse em dezembro de 2026 que planeja detalhar isso. O objetivo declarado no relatório é impedir que a IA se melhore mais rápido do que as pessoas conseguem entender e controlar.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Os números

Cada número abaixo vem de uma base de comparação diferente, e é ela que diz o quanto ele vale. Gasto é medido em preço de lista de API contra a média móvel de 28 dias que termina em 31 de janeiro; código é medido por contribuidor ativo contra a média da empresa de 2021 a 2024; runs de treino são contra a média de 2025; automação e trabalho concluído são contra janeiro. Por isso, um múltiplo não se traduz em outro, e nenhum deles traduz progresso em capacidades.

- Gasto do pesquisador mediano em agentes: Cerca de 100 vezes janeiro, a preço de lista de API, em média móvel de 28 dias até 22 de novembro. É gasto equivalente de cliente, não custo interno da Anthropic, e não diz quantas horas foram economizadas.
- Faixa de sensibilidade do número: O crescimento vai de cerca de 60 vezes a 350 vezes conforme as suposições de preço dos modelos internos, e os valores em dólares mudam por um fator de dois ou mais. O múltiplo de 100 vezes é um ponto central, não uma medida exata.
- Concentração do gasto: O pesquisador do percentil 90 gastava 4 a 5 vezes o mediano no primeiro semestre e passou a 11 vezes no fim de novembro, com a abertura da distância no começo de agosto. Mostra que o crescimento vem de poucos usuários pesados, e não de um deslocamento uniforme.
- AL4 no trabalho de pesquisa e desenvolvimento em IA: cerca de metade no fim de novembro, 26% em agosto, menos de 1% em fevereiro. É a fatia do trabalho em que a IA conduz e a pessoa supervisiona, medida no índice de 542 frentes.
- AL5: Nenhuma frente. O índice só conta AL5 quando a autonomia total é a norma naquela frente, então o zero não prova que nada é autônomo, prova que nada é autônomo de forma regular e ampla.
- Automação por tipo de tarefa em outubro, em AL4 ou acima: analisar 78%, construir 74%, comunicar 70%, rodar 64%, desenhar 32%, decidir 14%. A comparação é entre tipos de tarefa dentro do mesmo mês, e não entre pessoas ou times.
- Código assinado pelo Claude: Mais de 80% do código incorporado ao repositório em maio de 2026, em colaboração turno a turno; hoje quase todas as mudanças aceitas vêm dos agentes internos. A comparação é com a própria medição anterior da empresa, não com outra empresa.
- Linhas de código alteradas por contribuidor: cerca de 150 vezes a média da empresa de 2021 a 2024, em novembro. Inclui testes e mudanças escritas por agentes; linha de código não mede valor nem qualidade do que foi entregue.
- Training runs por pesquisador em times centrais de treino: cerca de 6 vezes a média de 2025 por semana, com quase 30 vezes no percentil 90. Run lançado não é run bem-sucedido nem resultado usado.
- O funil de janeiro a outubro: Gasto do pesquisador mediano cerca de 100 vezes, código por pessoa cerca de 30 vezes, trabalho concluído por pessoa cerca de 9 vezes. A queda de um múltiplo ao outro é o gargalo se movendo para a etapa seguinte.
- Dispersão do trabalho concluído: A metade central das frentes cresceu entre cerca de 3 e 25 vezes, num conjunto de aproximadamente 1.100 frentes com trabalho concluído em janeiro e no mês analisado. A média de 9 vezes esconde uma distribuição muito aberta.
- Conferência cruzada: Rastros de trabalho deram cerca de 11 vezes em software e 8 vezes em experimentos de modelo; registros de sistema deram cerca de 16 vezes para mudanças de código por autor e 4 vezes para runs por pesquisador. Os métodos não deveriam coincidir, porque contam coisas diferentes.
- Seis ingredientes em outubro: Mandato 96%, acesso 66%, capacidade 42%, contexto 29%, iniciativa 26%, autoridade 19%. Mandato saiu de cerca de 10% em janeiro e acesso de quase zero. Autoridade é o ingrediente que continua humano.
- Unidades autônomas: Cerca de 14% das unidades foram de ponta a ponta sem pessoa em outubro; entre as que tinham os seis ingredientes, cerca de 3% eram de alto risco, o que dá 0,4% do total. Autonomia existe, mas quase nunca em trabalho sensível.
- Tarefa de 2 a 4 horas de trabalho humano: Conclusão autônoma subiu de cerca de 20% para 50% na Anthropic; a OpenAI estimou 46% em outubro contra 23% em março. Os dois números não são comparáveis entre si nem com os benchmarks da METR.
- Nítido contra embaçado: 78% do quintil mais nítido em AL4 ou acima contra 14% do mais embaçado; tempo no quintil mais nítido caiu de 24% para 13% e no mais embaçado subiu de 19% para 25%. A automatização segue a clareza da meta, e a equipe migra para o trabalho que define metas.
- Desenvolver contra proteger: 58% do trabalho de desenvolver modelos em AL4 ou acima contra 37% do de mitigação de risco, diferença que cai para cerca de 6 pontos quando a nebulosidade é igual. A nebulosidade explica quase todo o vão.
- Tempo da equipe de janeiro a outubro: Mitigação de risco +191%, quase o triplo, contra +37% no desenvolvimento de modelos. Conta tempo humano, não trabalho de agente, e mistura realocação com contratação.
- Fora do escopo da medição: Canais restritos somaram no máximo cerca de 6% dos tokens dos agentes internos em cada mês avaliado e incluí-los moveria a automação em cerca de 3 pontos ou menos. O relatório também exclui assistentes pessoais, uso direto de API, trabalho dentro do harness, trabalho presencial não registrado e os times de vendas, policy, finanças e jurídico.
- Três laboratórios, três desfechos: No Working with AI, três escritórios de advocacia do mesmo setor com a mesma tecnologia automatizaram o fluxo, travaram na adoção ou reorganizaram sem eliminar postos. A tecnologia foi a mesma; o desenho do trabalho foi o que mudou.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## O que muda para você

Imagine que você coordena um time de dez pessoas que já usa agentes de IA e precisa explicar por que o custo subiu dez vezes no trimestre enquanto a entrega de projeto quase não mudou. Os dados da Anthropic descrevem exatamente esse formato de curva e dão a razão estrutural: código, análise e comunicação escalam rápido porque a meta é nítida, e trabalho concluído escala menos porque depende de decisão humana sobre o que fazer e do que aceitar. O gargalo se moveu para a etapa seguinte, não desapareceu.

A régua mais útil para o seu caso é a dos seis ingredientes. Numa tarefa em que o agente trava, pergunte o que faltou: iniciativa para perceber o trabalho, mandato para assumi-lo, acesso aos sistemas, contexto do plano do time, capacidade de fazer bem ou autoridade para liberar. No levantamento da Anthropic, capacidade ficou em 42% e autoridade em 19%, e a própria empresa diz que as lacunas de acesso e autoridade refletem escolhas suas, não limitação do modelo. Se o que falta é acesso ou autoridade, o custo é de política interna, não de modelo, e a correção é uma decisão de gestão.

Exemplo: Se os seus agentes escrevem bom código mas nada vai ao ar sem alguém revisar, você provavelmente tem mandato e acesso altos, capacidade razoável e autoridade zerada, o retrato do AL4. Nesse ponto, o ganho não vem de um modelo melhor, e sim de reduzir o risco da liberação, com teste automatizado, ambiente isolado e critério claro de aceitação, para poder dar autoridade em parcelas pequenas.

O Working with AI acrescenta a parte organizacional. A maioria dos casos de valor veio de aumentar produção, e não de cortar custo, e distribuir ferramenta sem redesenhar o trabalho produz uso bom em poucas pessoas e adoção desigual no resto. Antes de esperar resultado, escolha uma tarefa nítida, defina o critério de acerto e decida quem revisa o quê.

Fonte: <https://www.anthropic.com/research/working-with-ai>

## O que fazer hoje

A Anthropic mede a própria mudança amostrando funcionários, classificando o nível de automação e rastreando unidades. A ordem abaixo é uma sugestão nossa, inspirada no relatório, do diagnóstico à decisão de onde automatizar.

1. Abra o painel de custo da sua conta de IA e olhe os últimos 30 dias, separando o valor por pessoa. A Anthropic usa média móvel de 28 dias; o objetivo aqui é ver concentração, não bater número. Resultado esperado: uma lista curta que mostra quanto do gasto total se concentra em poucas pessoas.
2. Identifique as duas ou três pessoas no topo e anote o múltiplo delas em relação à mediana da equipe. Resultado esperado: você sabe se o crescimento é geral ou se vem de usuários pesados, o que muda a decisão de onde investir atenção.
3. Sente uma hora com uma dessas pessoas, com a tela dela aberta, e peça para percorrer uma tarefa real do começo ao fim. Resultado esperado: um roteiro escrito de onde ela entra, onde o agente trabalha sozinho e onde a tarefa para.
4. Anotado o roteiro, marque quais dos seis ingredientes o agente teve em cada etapa: iniciativa, mandato, acesso, contexto, capacidade e autoridade. Resultado esperado: você enxerga o que falta, e distingue o que é limitação do modelo do que é decisão sua sobre acesso e permissão.
5. Registre o que ela mesma revisa antes de qualquer coisa ir para produção, e por quê. Resultado esperado: a lista do que ainda é critério humano explícito, que é a base para decidir o que pode ser delegado depois.
6. Classifique as tarefas do time em nítidas e embaçadas, usando a definição do relatório: nítida é a que tem meta dada e critério de acerto evidente; embaçada é a que exige decidir o objetivo. Resultado esperado: duas colunas que viram a fila de automação, começando pela coluna nítida.
7. Repita a rotina com o resto do time e compare as planilhas. Resultado esperado: você vê se a diferença entre pessoas e canais é capacidade, acesso ou mando, e ataca o que for gargalo de verdade antes de trocar de ferramenta.
8. Decida um único ponto de liberação para automatizar por vez, em tarefa de baixo risco, com teste e responsável definidos. Resultado esperado: uma autoridade real delegada, com alguém que confere e uma forma de voltar atrás.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## O que conferir

Os números são grandes e a base é nova. Antes de citar qualquer um deles como prova de velocidade de progresso, repare no que a própria Anthropic marca como limite: as estimativas de automação vêm de modelos sobre registros que pessoas e agentes deixam em canais e documentos internos.

- As estimativas não estão calibradas: A empresa trata os valores como aproximados e diz que ainda não calibrou os números dessa análise. Trate cada múltiplo como ordem de grandeza.
- Quem avalia é o avaliado: A coleta e a avaliação das amostras foram feitas por agentes e classificadores Claude, e os rótulos desse dataset ainda não foram comparados com avaliadores humanos. Na metodologia parecida do índice de automação, o Claude concordou com as avaliações dos funcionários com a mesma frequência com que os funcionários concordam entre si.
- A amostra são canais internos abertos. Ficam de fora conversas privadas, DMs e alguns canais restritos, que responderam por no máximo cerca de 6% dos tokens dos agentes internos em qualquer mês avaliado; incluí-los moveria o resultado de automação em cerca de 3 pontos ou menos.
- Ficam fora o trabalho de agentes dentro do harness, o trabalho presencial que não deixa registro e times como vendas, policy, finanças e jurídico. Monitoramento e contenção de agentes, salvaguardas contra uso indevido, segurança e preparação societal entram como mitigação de risco, mas não contam como pesquisa e desenvolvimento em IA no recorte.
- Os intervalos de 90% cobrem ruído de amostragem, não erro de rótulo. Só se veem tarefas que deixam registro nos canais internos e os valores de tarefas individuais são aproximados.
- Parte do crescimento medido provavelmente reflete o fato de o trabalho deixar mais rastro hoje do que em janeiro, e em alguns casos a linha de base pode estar subestimada. As caudas dos gráficos de trabalho concluído são parcialmente ruído, porque cada frente repousa em poucas unidades rastreadas.
- Mais atividade de pesquisa não significa necessariamente progresso mais rápido. A empresa diz estar insegura sobre exatamente quanto isso acelera o aumento de capacidades, e afirma que não existe uma métrica única que mostre o quão perto a IA está de conseguir construir a própria sucessora.
- O peso é o tempo humano, não a contribuição para o avanço. As médias podem subestimar ganhos grandes vindos de poucas áreas, e o progresso pode acelerar forte a partir de poucas frentes mesmo com humanos no loop.
- As medidas não são um padrão de reporte recomendado: a supervisão exigiria métodos comuns e verificação independente. Isso vale especialmente quando quem produz o número é o mesmo sistema cujo efeito está sendo medido.
- Os níveis de automação do dataset de rastros não são diretamente comparáveis aos do índice de automação, que tem escopo sobreposto mas definido de outro modo. Não misture os dois ao comparar mês a mês.
- Não compare linha a linha com a OpenAI: O método difere em uso não interativo, rateio de agentes compartilhados e exclusão de assistentes pessoais e uso direto de API. E os resultados de conclusão autônoma não são comparáveis aos benchmarks da METR, que fornecem acesso e contexto desde o início e usam conjunto fixo e curado de tarefas, enquanto a Anthropic rastreia uma mistura cambiante de trabalho real.
- No caso de trabalho que não deixa registro automático, a estimativa de volume depende de taxa de amostragem e do julgamento do modelo sobre o que conta como unidade concluída e usada. Confira a definição antes de replicar o número no seu painel.
- Os números do Working with AI são autoavaliados: os valores atribuídos às aplicações são descrições qualitativas das pessoas entrevistadas, tipicamente sem teste A/B ou outra avaliação quantitativa, e a amostra não é aleatória nem representativa. A maior parte da análise do trabalho humano termina em outubro, então a realocação posterior de mais de 100 pessoas para segurança só aparece parcialmente.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Glossário

- Agente de IA: Programa que conduz uma tarefa inteira a partir de uma instrução, em vez de responder a um único pedido de texto.
- Workstream (frente de trabalho): Linha de trabalho contínua e recorrente, com um assunto só e uma unidade de trabalho repetível.
- Unidade de trabalho: O produto repetível mais comum de uma frente, com começo e fim claros, como a resposta a uma pergunta, uma mudança de código incorporada ou o escrito de um experimento.
- AL0 a AL5: Escala de seis níveis definida pela Epoch AI para automação, de nenhum envolvimento de IA até totalmente automatizado.
- AL3: A IA colabora sob direção próxima da pessoa.
- AL4: A IA conduz e conclui a maior parte da tarefa a partir de um pedido de alto nível, enquanto a pessoa supervisiona, corrige o rumo e aprova.
- AL5: Execução autônoma de ponta a ponta, com pouca ou nenhuma participação humana, contada como norma da frente.
- Preço de lista da API: O que um cliente pagaria por aquela chamada, usado como régua em vez do custo interno da empresa.
- Média móvel de 28 dias: Gasto por pesquisador calculado sobre os 28 dias de calendário anteriores a cada dia, o que suaviza picos de uso.
- Percentil 90: Linha que separa os 10% que mais gastam do resto da população medida.
- Rastro de trabalho (work trace): Registro que pessoas e agentes deixam em canais e documentos internos, usado como fonte de dados quando não há log de sistema.
- Training run: Uma execução de treino do modelo, do começo ao fim.
- Código merged: Mudança de código incorporada ao repositório oficial.
- Kernel: Código de baixo nível que roda nas placas.
- Harness: A estrutura que envolve o agente e define ferramentas, contexto e limites com que ele trabalha.
- Nítido e embaçado (crisp e fuzzy): Classificação do trabalho conforme a meta já estar dada ou precisar ser decidida.
- Mitigação de risco: Trabalho cujo objetivo principal é avaliar ou reduzir dano, como segurança do modelo, monitoramento e contenção de agentes e salvaguardas.
- Pretraining run: O treino inicial do modelo, a etapa mais cara e mais ampla do ciclo.
- Subfrontier: Modelo ou treino abaixo da fronteira de capacidade da empresa, que continua rodando apesar das medidas de ritmo.
- Autoaperfeiçoamento recursivo: O ciclo em que a IA acelerada pelo próprio trabalho de pesquisa produz modelos que aceleram ainda mais a pesquisa.
- Avaliadores embutidos: Esquema de supervisão em que verificadores atuam de dentro do laboratório, com acesso ao trabalho.
- Verificação formal: A pessoa revisa uma especificação curta e a IA escreve o código com prova verificável por máquina de que o código cumpre a especificação.

Fonte: <https://epoch.ai/benchmarks/epoch-automation-reports>

## Para onde ir depois

O caminho de leitura começa pelo relatório completo, em How AI is changing AI research, que traz os apêndices de método onde cada figura explica como foi calculada, incluindo a faixa de 60 a 350 vezes conforme as premissas de preço e as definições de escopo que separam desenvolvimento de mitigação de risco. A página de pesquisa da Anthropic também mantém o Working with AI, com as entrevistas sobre adoção em empresas, e o post anterior que apresenta o índice de automação.

- Leia o relatório na fonte, com apêndices de método: https://www.anthropic.com/research/ai-changing-ai-research
- Leia o estudo com empresas clientes, sobre valor, gargalos e reorganização do trabalho: https://www.anthropic.com/research/working-with-ai
- Veja a escala AL0 a AL5 e os relatórios de automação da Epoch AI, que definem os níveis usados pelo índice: https://epoch.ai/benchmarks/epoch-automation-reports
- Considere que os benchmarks da METR, como o de horizonte de conclusão de tarefas, são difíceis de comparar com as métricas do relatório.
- Pratique o método da planilha por duas semanas: custo por pessoa, conversa com quem está no topo, mapa dos seis ingredientes e uma fila de tarefas ordenada do mais nítido ao mais embaçado.
- Refaça a medição depois de automatizar um ponto de liberação, comparando o mesmo intervalo de 28 dias antes e depois, para ver se o gargalo se moveu em vez de ter sumido.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Além do vídeo

- A figura de gasto por percentil mostra também o 25º e o 75º percentis como múltiplo da mediana, não só o percentil 90.
- O dataset amplo de rastros de trabalho foi montado amostrando cerca de 200 funcionários por semana e organizando o que eles fizeram em 5.597 frentes, das quais cerca de 2.200 são de pesquisa e desenvolvimento em IA.
- Cerca de três quartos do trabalho identificado casaram com as 62 subcategorias da taxonomia da Epoch; o resto, como manter plataformas de engenharia, ficou fora do gráfico por tipo de tarefa, e a empresa diz que incluí-lo não mudaria o padrão geral.
- A contagem de mudanças autoradas pelos agentes internos exclui bots de regra que não são agentes de IA.
- Nas linhas de código por contribuidor entram testes e mudanças escritas por agentes; contribuidor é quem fez commit nos 12 meses anteriores e cada mudança é limitada ao percentil 99 de tamanho, em média móvel de 28 dias.
- Nos runs de treino por pesquisador contam pretraining e pós-treino estimados com pelo menos um passo de treino, para uma lista fixa de times centrais, com média limitada a 100 runs por pesquisador por dia.
- O índice de automação não cobre alguns grupos de pesquisa restritos: reavaliar as frentes mais afetadas com esse trabalho visível moveria a fatia de AL4 em outubro em cerca de 1 ponto.
- No Working with AI, as pessoas entrevistadas descreveram 100 programas escritos com IA com detalhe suficiente para categorizar: 80% automatizavam trabalho antes manual, como atualização de planilha ou anotação de reunião, e 20% substituíam software comprado de fornecedores externos.
- O gráfico principal do Working with AI posiciona quase 300 aplicações de IA conforme o valor relatado pela empresa e a profundidade da mudança organizacional, numa escala de 0 a 100 em que 100 significa funções ou papéis fundidos ou cortados.
- As entrevistas do Working with AI foram anônimas para pessoas e empresas, com pseudônimos no texto, e a amostra foi escolhida por variedade de setor, tamanho e uso de IA, sem ser aleatória nem sistematicamente representativa.
- O relatório descreve que agentes atuam em trabalhos como enviar faxes entre consultórios, orientar técnico quando um aparelho de raio X quebra, marcar pontos em imagens, ler escrituras de propriedade do século XIX, calcular rotas de entrega e sugerir onde acrescentar vagas a partir do organograma da empresa.
- Os autores do relatório de pesquisa são Jun Shern Chan e Francesco Mosconi, com direção de Charles Yang, e o índice de automação foi apresentado pela primeira vez no post anterior sobre medições do ritmo de desenvolvimento de IA dentro de laboratórios de fronteira.
