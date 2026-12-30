# Anthropic: o Claude já ajuda a escrever o código do próprio Claude

_2026-12-30 · noticia_

Este material explica o que a Anthropic publicou sobre o papel do Claude no desenvolvimento dos próprios modelos: os números de produção interna, os níveis de automação que a empresa mede, o que ela apresenta como fato e o que ela apresenta como projeção. Você vai entender o que é autoaperfeiçoamento recursivo, o que significa o nível AL4, por que 8 vezes e 150 vezes não são a mesma medida e onde a pessoa continua sendo necessária no trabalho de pesquisa. A apostila destrincha as duas publicações da empresa, a previsão noticiada pelo Financial Times e o adiamento da próxima rodada de pré-treinamento. No fim você tem um roteiro prático para supervisionar agentes no seu próprio trabalho, com critério para conferir cada número antes de repetir qualquer promessa de produtividade.

## O fato

A Anthropic publicou em 4 de junho de 2026 o estudo When AI builds itself, do Anthropic Institute, que descreve o avanço da empresa em direção ao autoaperfeiçoamento recursivo: a situação em que um sistema de IA projeta e treina sozinho o seu sucessor. A empresa escreve que ainda não chegou a esse ponto e que esse desfecho não é inevitável.

Em 21 de dezembro de 2026 veio a atualização, no texto How AI is changing AI research, com dados internos mais amplos sobre como o trabalho de pesquisa em IA está mudando dentro da empresa. A conclusão central é a mesma nas duas publicações: a IA acelera a pesquisa de IA, e as pessoas seguem dirigindo o trabalho.

Juntos, os dois textos colocam números onde antes havia só impressão. A Anthropic informa que os engenheiros entregam, em média, 8 vezes mais código por trimestre do que entregavam entre 2021 e 2025, que mais de 80% das linhas incorporadas à base de produção em maio de 2026 foram atribuídas ao Claude e que cerca de metade dos fluxos de pesquisa e desenvolvimento atingiu o nível de automação AL4 no fim de novembro de 2026.

Fonte: <https://www.anthropic.com/institute/recursive-self-improvement>

## Por que isso importa

A história da IA foi escrita, até aqui, por pessoas executando cada etapa do ciclo: levantar a hipótese, escrever o código, rodar o treino, ler o resultado. O que a Anthropic descreve é um deslocamento nesse ciclo. Uma parte crescente do trabalho de desenvolver IA está sendo feita por sistemas de IA, sob direção humana. Isso encurta o intervalo entre uma ideia e o teste dela, e muda o que significa trabalhar numa empresa de fronteira.

O motivo de preocupação aparece na sequência lógica do raciocínio. Se o sistema acelera o trabalho de pesquisa, a próxima versão sai mais rápido e é projetada por um sistema melhor do que o anterior. Levado até o fim, com computação suficiente, esse encadeamento apontaria para um sistema capaz de construir sozinho o seu sucessor. Nesse ponto a empresa separa duas coisas: o que já está acontecendo, medido em dados internos, e o estágio final, que ela trata como possibilidade.

Por isso a distinção importa tanto quanto os números. Autoaperfeiçoamento recursivo não é o mesmo que agente escrevendo código com revisão humana. São situações com consequência prática, custo e risco diferentes. Confundir as duas coisas leva ou a descartar uma mudança real no trabalho de engenharia ou a anunciar como concluído um estágio que a própria empresa descreve como hipotético.

Há também um efeito fora do laboratório. O texto de junho afirma que, se um sistema fosse capaz de construir o próprio sucessor, isso seria um marco na história da tecnologia, com potencial de benefício grande em ciência e saúde, e que o mesmo cenário poderia aumentar o risco de as pessoas perderem o controle sobre os sistemas. Quanto mais o trabalho passa a rodar em agentes, mais peso ganham segurança, monitoramento e avaliação.

Fonte: <https://www.anthropic.com/institute/recursive-self-improvement>

## As cinco etapas do anúncio

O estudo organiza a mudança em cinco etapas, apresentadas como linha do tempo do trabalho interno da Anthropic. As três primeiras já passaram, a quarta é o presente descrito pela empresa e a quinta é um cenário projetado, sem prazo fixado na página de junho de 2026.

A sequência serve como régua. Quando alguém fala em IA que se constrói sozinha, é útil perguntar em qual dessas etapas a conversa está. A maior parte dos números publicados pela empresa se refere à quarta etapa, que ainda tem a pessoa no circuito.

- 2021 a 2023, construindo o primeiro Claude: o trabalho na empresa tinha o formato de qualquer empresa de tecnologia, com pessoas escrevendo código e documentos no laptop.
- 2023 a 2025, chatbots: as pessoas usaram os primeiros chatbots em partes do processo, gerando trechos curtos de código e colando a saída no editor.
- 2025 a 2026, agentes de programação: com agentes mais capazes, eles passaram a escrever e editar código sozinhos, às vezes arquivos inteiros.
- Hoje, agentes autônomos: Os agentes executam código por conta própria e delegam horas de trabalho a outros agentes, com supervisão humana por perto. Nessa etapa a pessoa dá a direção de alto nível e o agente leva a tarefa até o fim.
- Etapa final, fechar o ciclo: Agentes poderiam ficar capazes de construir e treinar modelos eles mesmos. Se isso acontecesse, versões futuras do Claude seriam melhoradas continuamente pelo próprio Claude. A página de junho marca esse estágio com data em aberto e a empresa escreve que não chegou ali e que o resultado não é inevitável.

Fonte: <https://www.anthropic.com/institute/recursive-self-improvement>

## O que é um agente e o que é o nível AL4

Agente de IA é um sistema que organiza e executa várias etapas de uma tarefa, com ferramentas e permissões configuradas para isso. Rodar código sozinho é uma característica comum dos agentes, mas não é o que define o agente nem é garantia de independência: um agente pode executar passos longos dentro de um objetivo que alguém deu e ainda depender de correção e aprovação humana.

Para medir o grau de independência, a Anthropic usa os níveis de automação definidos pela Epoch AI, que vão de AL0, sem envolvimento de IA, a AL5, totalmente automatizado. No AL3 a IA colabora sob direção estreita. No AL4 a pessoa atua como gerente: o agente lidera e conclui a maior parte da tarefa a partir de um pedido de alto nível, enquanto a pessoa supervisiona, corrige o rumo e aprova o resultado. O AL5 é o trabalho autônomo de ponta a ponta, com pouca ou nenhuma participação humana.

A empresa fez questão de detalhar esse ponto na atualização de dezembro. Ela afirma que a abreviação de AL4 como liderança da IA disfarça a supervisão que existe na definição completa, e registra que nenhuma frente de pesquisa chegou ao AL5. Para contar um trabalho como autônomo nesse índice, a autonomia precisa ser a norma ali: se a pessoa monta uma rotina para o agente e continua intervindo para revisar trabalho ou redefinir objetivos, aquilo não é totalmente autônomo. No nível de tarefas individuais isoladas, a empresa diz ver alguns casos em AL5.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## A rampa da automação e onde falta gente

A medição da Anthropic acompanha 542 fluxos de pesquisa e desenvolvimento de IA, classificados nos seis níveis de automação. A parcela de trabalho em AL4 era menos de 1% em fevereiro de 2026, chegou a 26% em agosto e a cerca de metade no fim de novembro. O movimento aconteceu em meses, não em anos, e é aí que está a informação nova: não é que a automação exista, é a velocidade com que ocupou o espaço intermediário entre a colaboração direta e a chefia de agentes.

A atualização de dezembro amplia a amostra para a empresa inteira. A equipe amostra o trabalho de cerca de 200 pessoas por semana, agrupa em 5.597 fluxos e classifica em quatro momentos: janeiro, abril, julho e outubro de 2026. O recorte de pesquisa e desenvolvimento de IA cobre cerca de 2.200 fluxos. A empresa avisa que esses números ainda não foram calibrados, que devem ser tratados como aproximados e que os níveis dessa base não são diretamente comparáveis com os do índice anterior, porque o escopo é definido de outra forma.

O segundo achado é o mais útil para entender o limite atual: a automação não é uniforme ao longo do trabalho. Ela é alta onde a tarefa está bem definida e cai onde o objetivo é difuso. A empresa apresenta os valores como estimativas internas aproximadas a partir de registros de trabalho, e não como prova de autonomia plena. Escolher problema, interpretar resultado e definir objetivo seguem como gargalo de julgamento humano. A leitura honesta da rampa é que a execução ficou barata e a decisão continua disputada.

- Tarefas de analisar: 78% em AL4 ou acima em outubro de 2026.
- Tarefas de construir, como escrever código e interpretar experimentos: 74%.
- Tarefas de comunicar: 70%.
- Tarefas de executar e rodar: 64%.
- Tarefas de projetar a experiência: 32%.
- Tarefas de decidir, como escolher no que trabalhar em seguida: 14%.
- No resumo do próprio relatório, sobre análise e construção somadas, a empresa usa o arredondamento de cerca de 75%, contra 14% das tarefas de decisão.
- Recorte complementar do mesmo texto: nas projeções da Anthropic, o trabalho dos modelos ainda teria supervisão humana.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Quanto código e quanto gasto: as medidas de produção

As publicações trazem mais de uma medida de produção, cada uma com período e base próprios. Elas não devem ser somadas nem lidas como uma série única, e a própria empresa sinaliza isso.

O número mais citado é o do estudo de 4 de junho de 2026: engenheiros da Anthropic entregam, em média, 8 vezes mais código por trimestre do que entregavam entre 2021 e 2025. No mesmo texto aparece outra conta, com base diária: no segundo trimestre de 2026 o engenheiro típico incorporava 8 vezes mais linhas por dia do que em 2024. Coincidência de fator, bases diferentes. A empresa explica o motivo do salto: grande parte do código é escrita pelo Claude, com o engenheiro dirigindo e revisando, em vez de digitar.

A empresa também informa que, em maio de 2026, mais de 80% do código incorporado à sua base de produção foi atribuído ao Claude, contra um número de baixo único dígito antes do lançamento do Claude Code em prévia de pesquisa, em fevereiro de 2025. A atualização de 21 de dezembro traz uma terceira medida: a produção de código por colaborador chegou a cerca de 150 vezes a média de 2021 a 2024 em novembro. É outra métrica, com outro período de referência, e não forma série comparável com os 8 de junho.

Sobre o trabalho de pesquisa em sentido estrito, a atualização de dezembro registra que pesquisadores das equipes de treinamento principal lançaram cerca de 6 vezes mais execuções de treinamento do que em 2025, e que evidências nos canais internos sugerem várias vezes mais trabalho concluído por pessoa em outubro do que em janeiro. A empresa diz não saber exatamente o quanto isso acelera o ganho de capacidade dos modelos, mas que indica afrouxamento de gargalos no processo de pesquisa.

O outro lado da régua é financeiro. A despesa mediana de um pesquisador com agentes de IA cresceu cerca de 100 vezes em 2026, medida pelos preços de tabela da API, considerando os times de pesquisa, segurança e inferência, em média móvel de 28 dias, até 22 de novembro. O gasto se concentra em poucos usuários intensos: no primeiro semestre, a pessoa no percentil 90 gastava de 4 a 5 vezes a mediana; no fim de novembro, 11 vezes. Como parte dos modelos internos não tem preço público, a empresa usa aproximações e informa que, conforme a hipótese adotada, o crescimento vai de cerca de 60 a cerca de 350 vezes, com valores em dólares variando mais que o dobro.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## O que os benchmarks externos mostram

O estudo de junho não usa só dados internos. Ele reúne sinais públicos de que o ritmo de melhora dos modelos está acelerando. A duração das tarefas que um modelo completa sozinho de forma confiável vinha dobrando a cada sete meses e passou a dobrar a cada quatro. No trecho citado, em março de 2024 o Claude Opus 3 resolvia tarefas de software que tomam cerca de 4 minutos de uma pessoa; um ano depois, o Claude Sonnet 3.7 chegava a tarefas de cerca de uma hora e meia; um ano após isso, o Claude Opus 4.6 chegava a tarefas de 12 horas. Se a tendência se mantiver, tarefas que tomam dias de uma pessoa qualificada podem entrar no alcance ainda em 2026, e em 2027 os sistemas poderiam chegar a tarefas que tomam semanas.

Os benchmarks são projetos que medem desempenho num domínio e ficam saturados quando os modelos chegam perto de 100%. O SWE-bench entrega ao modelo um repositório de código aberto real e um relatório de bug verdadeiro, e pede uma mudança que corrija o problema e passe nos testes do próprio projeto. Os modelos saíram de dígitos únicos para saturar a prova em dois anos. O CORE-Bench testa se um modelo consegue reproduzir pesquisa já publicada: ele recebe o código e os dados por trás de um artigo e precisa refazer tudo e confirmar os resultados. Os sistemas acertaram cerca de 20% das vezes em 2024 e saturaram a prova quinze meses depois.

O terceiro sinal vem do METR, que mede a capacidade de completar tarefas longas. A empresa cita a avaliação de que o Claude Mythos Preview conseguiu trabalhar por pelo menos 16 horas, no limite superior do que a medição alcança sem tarefas novas. Esses números dizem até onde vai a execução autônoma em tarefas definidas. Eles não dizem que o sistema escolhe o que vale a pena pesquisar.

Fonte: <https://www.anthropic.com/institute/recursive-self-improvement>

## A qualidade do código escrito pela IA

A Anthropic separa qualidade em dois critérios: o código funciona e o código é legível a ponto de outra pessoa entender e dar continuidade. No primeiro, a empresa apresenta melhora mensurável. A taxa de sucesso em tarefas muito abertas chegou a 76% em maio de 2026, alta de 50 pontos percentuais em seis meses, medida por um juiz de Claude que considera a sessão bem-sucedida quando o agente conclui as tarefas sem precisar de correção. A frequência com que a equipe corrige, redireciona ou assume o trabalho no meio da tarefa caiu de forma consistente ao longo de um ano.

No segundo critério a empresa admite que a diferença entre gente e IA persiste, mas fecha rápido: o código escrito por Claude era pior que o humano no fim de 2025, estaria em paridade hoje e deveria ficar melhor dentro do ano. Não há consenso interno sobre isso, e a própria avaliação depende de julgamento, o que é motivo para tratar a afirmação como leitura da empresa sobre o seu material, e não como medida objetiva.

Dois exemplos publicados mostram o tamanho do efeito. Em abril de 2026, o Claude entregou mais de 800 correções que reduziram uma classe de erros de API em um fator de mil; o engenheiro responsável estimou que uma pessoa levaria quatro anos para fazer esse trabalho, porque corrigir bug alheio é lento e exige segurar muito contexto desconhecido de uma vez. Noutro caso, uma atualização de rotina derrubou dezenas de milhares de execuções de treinamento e o Claude, recebendo só um texto de contexto e acesso ao cluster, isolou a flag de depuração responsável, reproduziu a falha e confirmou a correção em cerca de 2 horas, contra as 2 a 3 dias que o trabalho levaria normalmente.

A qualidade entra também no fluxo de revisão. Mudanças propostas na base de código passam por um revisador automático de Claude, que procura bugs, falhas de segurança e outros defeitos antes da incorporação. Numa análise retrospectiva, a empresa estima que a revisão automática de todas as mudanças teria pego cerca de um terço dos bugs por trás de incidentes anteriores no claude.ai antes de chegarem à produção. Isso muda o papel do revisor humano: menos caçar o erro óbvio, mais decidir se o que funciona é o que deveria ser construído.

Fonte: <https://www.anthropic.com/institute/recursive-self-improvement>

## A previsão da Anthropic no FT

A leitura jornalística do assunto veio numa matéria do Financial Times cujo cartão público circula desde 22 de dezembro de 2026. O título afirma que a Anthropic espera IA com autoaperfeiçoamento até o verão de 2027 no hemisfério norte. O subtítulo diz que a empresa acredita em sistemas capazes de se construir e se atualizar sozinhos, sem entrada humana, nos seis meses seguintes.

Vale notar o verbo. A página de 4 de junho não fixou prazo nenhum para a etapa de fechar o ciclo: ela marca o estágio com data em aberto e o apresenta como dependente de avanços futuros e de controles adequados. A matéria noticia uma expectativa da empresa, e não uma função disponível ou um compromisso publicado na página do estudo.

A cobertura do assunto mantém uma condição importante: nas descrições da Anthropic, os modelos projetados ainda teriam supervisão humana. A formulação é coerente com os relatórios da empresa, que separam o que roda sob supervisão do que ainda exige decisão humana. Autonomia na execução não equivale a ausência de governança. A leitura direta é sistemas que trabalham sem entrada humana em cada passo e continuam revisados por pessoas.

Nenhuma das publicações trata o monitoramento futuro como garantia. O objetivo declarado pela empresa é impedir que a IA se aprimore mais rápido do que as pessoas conseguem entender e controlar.

Fonte: <https://www.ft.com/content/ae669e4b-efb0-4e74-b0c5-8660ae4796b7>

## O pré-treinamento adiado e o reforço de segurança

No pacote de dezembro, a empresa informou que adiou a próxima grande rodada de pré-treinamento por pelo menos 6 semanas. O motivo declarado é reforçar a segurança dos pesos do modelo e avançar em alinhamento, além de转移 mais pessoas para trabalho de segurança e risco. As pesquisas menores e o pós-treinamento seguem em frente, então a pausa não interrompe a atividade do laboratório: ela segura especificamente o momento em que novos pesos passam a existir.

É uma decisão com leitura dupla. Para quem acompanha a corrida de fronteira, é a constatação de que um ciclo de treinamento adiado é uma alavanca de gestão de risco que a empresa tem nas mãos e usa. Para quem trabalha com IA no dia a dia, é um exemplo concreto de que o ritmo interno não é ditado apenas pela capacidade técnica, mas pela capacidade de garantir o que já foi produzido.

Os números de pessoal acompanham essa direção. O tempo de equipe dedicado a desenvolvimento de modelos cresceu 37% de janeiro a outubro de 2026, enquanto o tempo gasto com mitigação de risco quase triplicou, concentrado em segurança, proteção contra uso indevido e monitoramento de agentes. A empresa informa ainda ter decidido realocar mais de 100 pessoas adicionais para trabalho de segurança e proteção, e observa que boa parte da análise sobre o trabalho humano termina em outubro, portanto reflete só em parte essa mudança.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Quem publica os dados: o Anthropic Institute

Os dados vêm do Anthropic Institute, o braço de pesquisa da empresa, descrito como a instância que trabalha, de dentro de um laboratório de fronteira, nas consequências de sistemas de IA potentes. A página do instituto organiza o trabalho em quatro frentes de pesquisa.

A quarta frente é exatamente o assunto desta apostila: pesquisa e desenvolvimento conduzidos por IA, que pergunta como as pessoas ficam no circuito e como esses sistemas serão governados quando a IA for usada para desenvolver e melhorar IA de forma autônoma. Isso contextualiza o tipo de dado publicado: ele é feito para dar visibilidade ao desenvolvimento em fronteira, na formulação do próprio instituto.

O instituto também publicou em 10 de dezembro o resultado da escuta Your thoughts on AI, 2026. Em outubro de 2026 a equipe entrevistou quase 500 mil pessoas sobre o que esperam da IA. Entre as respostas, mais segurança liderou no cenário global e mais acesso liderou na África e na América Latina.

Convém delimitar o que esse levantamento é e o que ele não é. Não é uma consulta sobre o prazo de 6 meses do pré-treinamento nem sobre a previsão de seis meses noticiada como expectativa da empresa, e não constitui prova de apoio ao autoaperfeiçoamento. A amostra não representa toda a população, e um número grande de respostas não resolve o problema de quem foi ouvido.

- IA, trabalho e economia: Como a IA remodela empregos dentro e fora da Anthropic e como isso se acumula para economias em diferentes países.
- Ameaças e resiliência: Que oportunidades de resiliência social a IA potente traz e como o uso indevido pode ameaçar ou fraturar a coesão social.
- Como os sistemas de IA se comportam fora do laboratório: quais valores os sistemas avançados expressam, como as sociedades moldarão seu comportamento e como eles afetarão o nosso.
- Pesquisa e desenvolvimento conduzidos por IA: se os sistemas de IA desenvolvem e melhoram a si mesmos, como as pessoas permanecem no circuito e como esses sistemas são governados.

Fonte: <https://www.anthropic.com/institute>

## Os números

Cada número abaixo carrega a sua base de comparação e o seu período. Lido sem a base, ele vira slogan.

- 8 vezes mais código por trimestre, em média, por engenheiro, contra o período de 2021 a 2025: é a medida de ritmo de entrega de código, publicada na página de 4 de junho de 2026, e o próprio estudo ressalva que ela provavelmente superestima o ganho real de produtividade.
- 8 vezes mais linhas por dia no segundo trimestre de 2026, contra 2024: outra base, diária, vinda do gráfico interno do mesmo estudo. Não é o mesmo dado que os 8 trimestrais, ainda que o fator coincida.
- Mais de 80% das linhas incorporadas à base de produção atribuídas ao Claude em maio de 2026: é participação no código que entra, com atribuição estimada, porque saber qual ferramenta escreveu cada linha é uma estimativa.
- Baixo único dígito era a participação do Claude antes da prévia de pesquisa do Claude Code, em fevereiro de 2025: dá a escala da mudança em cerca de um ano e meio.
- Cerca de 150 vezes a média de 2021 a 2024 em código por colaborador, em novembro de 2026: outra métrica, da atualização de 21 de dezembro. Não significa 150 vezes mais produtividade e não é comparável com os 8 de junho; registra volume que passou a entrar, não qualidade do produto.
- Menos de 1% em fevereiro, 26% em agosto e cerca de metade no fim de novembro de 2026: fatia do trabalho de pesquisa e desenvolvimento em AL4, medida pela própria empresa sobre 542 fluxos.
- 78%, 74%, 70%, 64%, 32% e 14%: parcelas em AL4 ou acima em outubro de 2026 nas tarefas de analisar, construir, comunicar, executar, projetar e decidir. Estimativas internas aproximadas, a partir de registros de trabalho.
- Cerca de 100 vezes de crescimento na despesa mediana por pesquisador com agentes de IA em 2026, a preços de tabela da API: gasto, não resultado. Faixa de 60 a 350 vezes conforme as hipóteses de preço usadas.
- 11 vezes a mediana no percentil 90 de gasto com agentes no fim de novembro, contra de 4 a 5 vezes no primeiro semestre: concentração do uso em poucos usuários intensos.
- Cerca de 6 vezes mais execuções de treinamento lançadas por pesquisador das equipes de treinamento principal, em relação a 2025: indica mais experimentos rodando, não experimentos melhores.
- 4 vezes de produção mediana estimada em pesquisa interna com 130 pessoas, em março de 2026, comparando o trabalho com Mythos Preview ao que fariam sem IA: é autodeclaração subjetiva, e a empresa escreve que espera que o ganho real naquele mês tenha sido um pouco menor.
- 76% de taxa de sucesso nas tarefas mais abertas em maio de 2026, alta de 50 pontos percentuais em seis meses: medida por juiz de Claude, sujeita a variação quando muda a composição das tarefas.
- Cerca de um terço dos bugs por trás de incidentes anteriores no claude.ai poderia ter sido pego por revisão automática de Claude antes da produção, em análise retrospectiva.
- Mais de 800 correções entregues pelo Claude em abril de 2026, reduzindo uma classe de erros de API em um fator de mil: o engenheiro responsável estimou quatro anos de trabalho humano equivalente.
- Dobrar a cada 4 meses a duração de tarefa completada com confiança, contra a tendência anterior de 7 meses: é a medida externa de aceleração; sozinha, ela não diz quanto disso vira pesquisa nova.
- Pelo menos 6 semanas de adiamento da próxima grande rodada de pré-treinamento, com pesquisas menores e pós-treinamento mantidos.
- 37% de aumento no tempo de equipe com desenvolvimento de modelos e quase o triplo no tempo com mitigação de risco, de janeiro a outubro de 2026, com mais de 100 pessoas adicionais realocadas para segurança e proteção.
- Quase 500 mil pessoas entrevistadas em outubro de 2026 sobre expectativas em relação à IA: valor aproximado, amostra que não representa toda a população.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## O que muda para você

A mudança descrita na Anthropic não é a de uma IA que se reconstrói sozinha. É a de um jeito de trabalhar: sair de escrever cada linha para supervisionar agentes que escrevem, executam e propõem a correção. Isso vale para quem programa, para quem faz análise de dados e para quem cuida de infraestrutura, e é também o papel que a empresa descreve na própria equipe, o de gerente de agentes.

Imagine que você tem uma fila de ajustes pequenos e bem definidos no seu projeto, aqueles que ficam meses sem atenção porque corrigir aquilo é tedioso e exige carregar muito contexto de arquivos que você não escreve há tempo. Esse é exatamente o tipo de trabalho que os agentes já fazem em escala, com a pessoa estabelecendo o objetivo, conferindo a correção e decidindo o que entra. O ganho não vem de o agente acertar sempre, vem de o custo unitário de uma tentativa cair, o que permite atacar um estoque de trabalho que antes não valia o esforço.

O ponto que muda de verdade é onde vai a sua atenção. Execução deixa de ser o gargalo e decisão passa a ser: escolher o problema, definir o que conta como resultado, interpretar o que voltou. No retrato interno da empresa, a automação chega a três quartos nas tarefas de analisar e construir e fica em 14% nas de decidir. O mesmo desenho vale para uma pessoa que trabalha com agentes: quanto mais difuso o objetivo, menos automatizado o trabalho, e mais valor tem quem sabe formular o objetivo.

Isso tem consequência de carreira e de processo. Se mais código entra por período, a revisão se torna o ponto de estrangulamento, e a disciplina de teste deixa de ser etapa burocrática para ser o que sustenta o volume. A Anthropic explicita que não avalia as pessoas por linhas de código escritas, e ressalva que linhas medem quantidade, não qualidade, o que vale como aviso para qualquer equipe que seja tentada a adotar métrica parecida.

Fonte: <https://www.anthropic.com/institute/recursive-self-improvement>

## O que fazer hoje

![No nível AL4, a pessoa dá a direção, o agente executa e a pessoa corrige o rumo e aprova.](figuras/14-o-que-fazer-hoje.png)

_No nível AL4, a pessoa dá a direção, o agente executa e a pessoa corrige o rumo e aprova._

O formato de trabalho que a Anthropic descreve internamente no nível AL4 funciona assim: a pessoa dá a direção de alto nível, o agente executa, a pessoa corrige o rumo e aprova. Nenhuma rotina dispensa supervisão, e nenhuma delas equivale a construir uma IA sucessora.

1. Escolha uma tarefa repetitiva e de baixo risco, daquelas que não tocam produção, dados sensíveis ou comunicação externa. Resultado esperado: você tem uma tarefa em que um erro é barato de corrigir, o que permite medir o ganho sem expender crédito ou segurança.
2. Escreva o resultado esperado antes de rodar, com o critério de aceitação explícito. Resultado esperado: você consegue dizer se o agente concluiu, em vez de julgar pelo volume do que ele entregou.
3. Execute com dados de teste e com as permissões limitadas ao escopo da tarefa. Resultado esperado: o agente faz o trabalho sem acesso ao que não precisa, e você elimina a classe de incidente em que uma ferramenta autorizada de mais age fora do intended.
4. Mantenha revisão humana antes de qualquer ação voltada para fora: publicar, enviar, modificar produção, tocar dado de outra pessoa. Resultado esperado: nenhuma consequência externa acontece sem a sua decisão.
5. Meça o resultado da tarefa contra a linha de base que você tinha antes de usar agentes, com barra de medida clara. Resultado esperado: você sabe o que melhorou de fato, em vez de comparar com a impressão. Começar pequeno, com medição definida, é o caminho mais curto para um ganho real no seu próprio trimestre.
6. Registre onde o agente precisou de correção, redirecionamento ou interrupção sua. Resultado esperado: você identifica quais tarefas no seu fluxo ainda estão no nível de colaboração dirigida e quais já aceitam supervisão de gerência.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## O que conferir antes de confiar

Os números deste assunto são, quase todos, medidas divulgadas pela própria empresa sobre o próprio trabalho. Elas são informações legítimas e as melhores disponíveis, e ao mesmo tempo não são auditoria externa. Isso vale para os fatores de multiplicação, para os níveis de automação e para as estimativas de qualidade.

Há também uma distinção de status que precisa ser mantida: fato medido, projeção da empresa e previsão jornalística são coisas diferentes. A página de junho descreve o autoaperfeiçoamento recursivo como possibilidade, não como função disponível, e diz que ele não é inevitável. Os ganhos em ciência e saúde aparecem no texto como potencial. A previsão de seis meses vem de uma matéria, cujo próprio enquadramento fala em expectativa da empresa.

- Confira a base e o período de cada número antes de repetir um fator. Os 8 por trimestre, os 8 por dia e os 150 por colaborador vêm de estudos, bases e janelas distintas, e não formam série comparável.
- Lembre que linhas de código medem quantidade, não qualidade, e que o próprio estudo afirma que o fator de 8 provavelmente superestima o ganho real de produtividade. Mais código no repositório não é o mesmo que mais trabalho útil entregue.
- Trate a participação do Claude no código como estimativa: atribuir a ferramenta que escreveu cada linha tem limites reconhecidamente metodológicos.
- Considere as taxas de automação por tarefa como estimativas internas aproximadas, ainda não calibradas, obtidas a partir de registros de trabalho em canais internos. A empresa informa que a base não alcança alguns canais privados e deixa de fora times como vendas, políticas, finanças e jurídico.
- Não use a taxa de sucesso medida por juiz de Claude como medida independente. A avaliação é feita por um modelo, os registros de sessão dependem de correção para contar como falha e a empresa avisa que mudanças na composição das tarefas produzem flutuação de curto prazo.
- Separe automação de governança. Trabalho executado sem entrada humana em cada passo continua, nos relatos da empresa, sob supervisão, correção de rumo e aprovação humana.
- Na atualização de risco de 10 de dezembro de 2026, a empresa classificou como incertos os riscos catastróficos do cenário de pesquisa e desenvolvimento acelerado. Não baixos, não comprovadamente altos. Monitoramento, avaliações e supervisão estão no plano, sem promessa de eliminar o risco.
- Não confunda volume com velocidade de progresso. A empresa escreve que não sabe exatamente quanto o aumento de produção acelera o ganho de capacidade dos modelos.
- Confira o que é decisão publicada e o que é expectativa. O adiamento da rodada de pré-treinamento é anúncio da empresa; o prazo de seis meses para sistemas que se constroem e se atualizam é a previsão noticiada pela matéria, com a condição de supervisão humana mantida.
- Desconfie de leitura que transforma amostra grande em mandato. A escuta com quase 500 mil pessoas mede expectativas sobre IA e não valida nenhum cronograma técnico.

Fonte: <https://www.anthropic.com/institute/recursive-self-improvement>

## Glossário

- Autoaperfeiçoamento recursivo: Situação em que um sistema de IA projeta e treina sozinho a sua própria sucessão, num ciclo em que cada versão acelera a seguinte.
- Agente de IA: Sistema que organiza e executa várias etapas de uma tarefa, com ferramentas e permissões configuradas para isso.
- AL0 a AL5: Escala de níveis de automação definida pela Epoch AI, do trabalho sem IA ao trabalho autônomo de ponta a ponta.
- AL4: Nível em que o agente conduz a tarefa de ponta a ponta a partir de um pedido de alto nível e a pessoa supervisiona, corrige o rumo e aprova o resultado.
- AL5: Nível em que o trabalho é autônomo, com pouca ou nenhuma participação humana. A Anthropic informa que nenhuma frente de pesquisa chegou a esse patamar.
- Anthropic R&D Automation Index: Índice interno que classifica 542 fluxos de pesquisa e desenvolvimento de IA nos seis níveis de automação.
- Fluxo de trabalho: Linha de trabalho contínua, como manter uma suíte de avaliações. Diferente de unidade de trabalho, que é um job típico dentro dela, como corrigir uma avaliação quebrada.
- Registros de trabalho: Rastros que pessoas e agentes deixam em canais e documentos internos, usados como base da medição de automação.
- Pré-treinamento: Etapa em que o modelo aprende a partir de um volume grande de dados e passa a existir como conjunto de pesos; é o momento que a empresa decidiu adiar.
- Pós-treinamento: Ajustes feitos depois do pré-treinamento para refinar comportamento e desempenho do modelo; segundo a empresa, seguem em andamento durante a pausa.
- Alinhamento: Trabalho de fazer o modelo agir conforme a intenção e os limites definidos por quem o opera.
- Segurança dos pesos: Proteção do arquivo que contém os parâmetros treinados do modelo, cujo acesso indecido permite copiar ou manipular o sistema.
- O*NET for AI R&D: Taxonomia da Epoch AI que organiza o trabalho de pesquisa em IA em 62 tarefas de seis tipos: decidir, projetar, construir, executar, analisar e comunicar.
- SWE-bench: Prova que dá a um modelo um repositório real e um relatório de bug verdadeiro, pedindo uma correção que passe nos testes do projeto.
- CORE-Bench: Prova que dá a um modelo o código e os dados de um artigo publicado, pedindo que ele refaça a análise e confirme os resultados.
- METR: Organização que mede a duração das tarefas que um modelo consegue completar sozinho.
- Benchmark saturado: Prova em que os modelos chegam perto de 100% de desempenho, perdendo capacidade de diferenciar versões.
- Juiz de modelo: Avaliação feita por um modelo em vez de por pessoa, usada aqui para marcar se uma sessão de agente foi bem-sucedida.
- Preço de tabela da API: Valor público cobrado por chamada de modelo, usado pela empresa como unidade para medir o gasto com agentes, mesmo quando o custo interno real é outro.
- Laboratório de fronteira: Empresa que desenvolve modelos de grande porte na linha mais avançada da área.

Fonte: <https://www.anthropic.com/research/ai-changing-ai-research>

## Para onde ir depois

Para fechar o entendimento, vale voltar às fontes diretas, que trazem os gráficos e as notas de método usadas aqui, e depois praticar o papel de gerente de agentes num escopo pequeno.

- Leia When AI builds itself na página do Anthropic Institute, publicada em 4 de junho de 2026, para ver a linha do tempo de cinco etapas e as ressalvas sobre as medidas de linhas de código.
- Leia How AI is changing AI research, de 21 de dezembro de 2026, para acompanhar os apêndices de método das taxas de automação, do gasto com agentes e da coleta por registros de trabalho.
- Consulte a página do Anthropic Institute para ver as quatro frentes de pesquisa e os textos publicados em dezembro, incluindo a atualização de risco de 10 de dezembro e a escuta com quase 500 mil pessoas.
- Acompanhe a matéria do Financial Times para ver como a previsão de seis meses foi enquadrada pelo jornalismo e que condição de supervisão humana ela mantém.
- Pratique o nível AL4 no seu trabalho: Escolha uma tarefa repetitiva e de baixo risco, escreva o resultado esperado, execute com dados de teste e permissões limitadas e revise antes de qualquer ação para fora.
- Monte a sua régua antes de começar: Registre tempo e resultado da tarefa escolhida, para poder dizer depois o que melhorou, em vez de estimar pelo volume entregue.
- Repita o ciclo em tarefas cada vez mais abertas, observando onde você ainda precisa corrigir o rumo: é aí que está o seu gargalo real de supervisão.

Fonte: <https://www.anthropic.com/institute>

## Além do vídeo

- A empresa afirma que não avalia as pessoas pela quantidade de linhas de código que escrevem, e que o aumento de volume ocorre porque os sistemas escrevem mais código, não por pressão por métrica.
- Depoimento publicado em junho de uma pessoa da Anthropic dizendo que, cerca de cinco meses antes, parou de escrever código diretamente e passou a dirigir o modelo.
- A estimativa interna de que um humano levaria quatro anos para executar as mais de 800 correções que o Claude entregou em abril de 2026, porque corrigir bug alheio é lento e exige segurar muito contexto desconhecido.
- Caso publicado de incidente em que uma atualização de rotina derrubou dezenas de milhares de execuções de treinamento e o Claude isolou a flag de depuração responsável em cerca de 2 horas, contra 2 a 3 dias de trabalho humano.
- No texto de junho, a Anthropic separa o trabalho em engenharia e pesquisa, e afirma que na engenharia o humano fornece o objetivo sem precisar fornecer o método, enquanto na pesquisa o modelo já iguala ou supera pessoas qualificadas ao executar um experimento bem especificado.
- O estudo de junho projeta que, mantida a tendência de duração de tarefas, sistemas poderiam alcançar em 2027 trabalho que toma semanas de uma pessoa.
- Publicações de dezembro listadas na página do instituto: OSS Scanner, ferramenta gratuita e opt-in para achar vulnerabilidades em projetos de código aberto e sugerir correções, e Evidence from scaling agents at Anthropic, de 15 de dezembro, sobre agentes superando em número os funcionários.
- Estudo de economia citado na página do instituto: 400 cientistas sociais receberam acesso ao Claude Code e, após seis meses, haviam iniciado 14% mais projetos empíricos que o grupo de controle, sem ter submetido ou publicado mais artigos.
- Reportagem Working with AI, de 23 de novembro, com entrevistas em 58 empresas que usam Claude: poucas demissões, mas contratação reduzida, e os usos mais valiosos envolviam reorganizar funções e o local de trabalho em torno da IA.
- Política de divulgação coordenada de vulnerabilidades atualizada em 16 de novembro: prazo reduzido de 90 para 30 dias em falhas de severidade alta e crítica, e para 45 dias nas demais.
- Outras frentes listadas na página do instituto: índice econômico com dados mensais de adoção de IA, cenários de crescimento econômico até 2030 com comparação a mais de 10 mil americanos, verificação formal de propriedades de segurança em mais de 100 bibliotecas de código aberto e detecção de agentes fora do escopo com honeytokens.
