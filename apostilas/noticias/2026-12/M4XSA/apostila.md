# A Anthropic freou o próximo Opus antes de perder o controle

_2026-12-20 · noticia_

A Anthropic afirmou que o Claude passa a recusar pedidos ligados ao pré-treinamento, a primeira etapa da criação de grandes modelos de linguagem, e que a regra já vale para o próximo lançamento Opus. Aqui você entende o que é pré-treinamento, por que uma melhoria algorítmica é mais difícil de conter do que um chip e quais frentes de pesquisa ficam travadas. Você vê também o que continua liberado, os prazos anunciados, ao menos seis semanas de atraso e um teste de espera de 14 dias, e um jeito prático de aplicar a régua de 'horas contra semanas' ao seu próprio trabalho.

## O fato

A Anthropic, empresa que cria o Claude, afirmou na sexta-feira (18) que está ampliando as salvaguardas para o uso do Claude em pesquisas sobre inteligência artificial. Uma das medidas é bloquear pesquisas de pré-treinamento em seu próximo lançamento Opus, destinado a grandes modelos de linguagem (LLMs). O anúncio foi publicado em 19/12/2026 pelo C-Level, da Folha, com informação da Reuters.

As medidas pretendem evitar avanços rápidos e difíceis de controlar na IA. Na prática, a nova política faz o Claude recusar solicitações relacionadas ao pré-treinamento, e o recorte vale para modelos de todos os tamanhos, não só para o modelo maior.

Vale registrar quem decide: A regra é da própria Anthropic, sobre o produto que ela fabrica. Não é uma regulação externa nem uma decisão de outro fornecedor de IA.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## Por que o pré-treinamento é o alvo da restrição

Um grande modelo de linguagem é construído em etapas, e a primeira delas é o pré-treinamento. É nessa fase que o modelo lê uma quantidade enorme de texto e aprende a representar a linguagem e boa parte do conhecimento que ele depois usa para responder. As etapas seguintes ajustam, refinam e alinham esse comportamento, mas partem de uma base já formada.

Por isso o pré-treinamento aparece como o ponto sensível: é ali que se decide o que o modelo será capaz de aprender, não só como ele responde. Um avanço nessa etapa tem efeito em cascata sobre tudo que vem depois, e é por isso que a empresa escolheu travar essa frente em vez de travar o uso geral do Claude.

Entender essa separação é o que explica o resto da notícia. As restrições não alcançam quem programa com IA nem quem treina um modelo para prever fraudes; elas alcançam o trabalho de construção de um novo modelo de linguagem a partir do zero.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## As cinco frentes travadas

Segundo a nova política, o Claude recusará solicitações ligadas ao pré-treinamento e as áreas bloqueadas incluem cinco frentes. Cada uma é uma decisão de engenharia que precisa ser tomada antes de o modelo ser treinado, e cada uma pode ser o lugar onde um atalho dá mais ganho.

As cinco valem em modelos de todos os tamanhos: não existe uma versão pequena da restrição. Isso é relevante porque muita pesquisa acontece justamente em modelos menores, usados para testar ideias baratas antes de escalar.

- Dados de treinamento: O acervo de exemplos brutos com que o modelo aprende. Definir origem, filtragem e composição é a decisão que mais influencea o que ele sabe depois.
- Tokenizadores: A peça que fatia o texto em pedacinhos que o modelo consegue ler. A forma de fatiar muda o custo e o comportamento do treino inteiro.
- Arquiteturas de modelos: O desenho interno da rede, isto é, como as camadas e as conexões são organizadas.
- Otimizadores: O método matemático que ajusta os parâmetros do modelo durante o treino, e que influencia a velocidade e a estabilidade dessa aprendizagem.
- Escalonamento: Como se aumenta o tamanho do modelo, do dado e do cálculo para obter mais capacidade.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## Multiplicadores de computação: quando o atalho substitui o poder de fogo

A Anthropic está limitando os recursos de pesquisa em IA do Claude para lidar com uma questão que ela chama de "multiplicadores de computação". O nomedesigna melhorias algorítmicas, mudanças no método, que permitem aos desenvolvedores treinar um modelo com menor poder computacional.

A lógica é simples de enxergar: Em vez de contratar mais processamento, você encontra um jeito de obter o mesmo resultado com menos processamento. Um multiplicador é uma ideia aplicada no método de treino, não uma peça de hardware. É por isso que ele não ocupa estoque, não passa por alfândega e não deixa rastro em uma fábrica.

O ponto que a empresa levanta é de tendência: a IA está cada vez melhor em encontrar esses atalhos. Se o próprio modelo consegue descobrir otimizações de treino, o ganho pode se repetir de forma mais rápida a cada rodada.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## Chip se controla, ideia não

A empresa avalia que os chips são produzidos em um pequeno número de fábricas especializadas, o que torna relativamente fácil controlar sua distribuição. Quem quer acompanhar a chegada de poder computacional a um país ou a um grupo pode, em tese, olhar para poucos pontos de saída.

Um multiplicador de computação não tem esse gargalo. Ele se dissemina por artigos publicados, materiais vazados, códigos compartilhados ou pela mudança de emprego de pesquisadores, todos caminhos que não dependem de uma fábrica e que não passam por controle de exportação.

A consequência é a que justifica a pressa: Uma vez que se torna público, não há como retirá-los de circulação. Um lote de chips pode ser retido; uma técnica publicada não pode ser despublicada.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## O que continua liberado

A Anthropic afirmou que não bloqueará todas as pesquisas em IA. Não são alvo as atividades de programação e aprendizado de máquina em modelos que não sejam LLMs, ou seja, quem usa IA para escrever e revisar código, ou para treinar modelos com outra finalidade, não está no recorte.

Entram nessa faixa, por exemplo, modelos financeiros, sistemas de recomendação e ferramentas de prevenção a fraudes. Um time de banco que quer melhorar um modelo de detecção de transação suspeita não esbarra nessa restrição; o que foi travado é a rota que fabrica um novo grande modelo de linguagem.

Para quem trabalha com IA no dia a dia, essa é a informação mais operacional da notícia: a ferramenta continua disponível para a maior parte dos usos corporativos, e a restrição é específica de pesquisas de pré-treinamento de LLMs.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## O ritmo do treino dos modelos públicos

Além de travar pesquisas, a empresa vai mudar a forma como treina seus modelos disponibilizados publicamente, para que eles evoluam mais lentamente nesse tipo de tarefa. A intenção declarada é impedir que os novos modelos avancem muito além das capacidades do Claude Opus 5.5 nessa área.

Isso significa que o Opus 5.5 funciona como uma régua: ele marca o patamar de capacidade em pré-treinamento que a empresa quer respeitar nos lançamentos seguintes, em vez de deixar que cada rodada salte à frente sem observação.

Para quem acompanha a evolução dos modelos, o efeito prático é que a melhoria nessa frente específica tende a ser mais gradual do que vinha sendo, e a comparação com a versão anterior passa a ter um limite proposital, não só uma questão de progresso natural.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## Os números

![Comparação da empresa sobre um mesmo trabalho: mais de 1 ano antes, algumas horas depois.](figuras/08-os-numeros.png)

_Comparação da empresa sobre um mesmo trabalho: mais de 1 ano antes, algumas horas depois._

Cada número abaixo tem um recorte próprio. Eles não significam o mesmo e não permitem concluir que toda pesquisa de IA ficou parada.

- 18 de dezembro de 2026, sexta-feira: data em que a Anthropic afirmou estar ampliando as salvaguardas para o uso do Claude em pesquisas sobre inteligência artificial.
- 5 áreas bloqueadas: dados de treinamento, tokenizadores, arquiteturas de modelos, otimizadores e escalonamento, vale para modelos de todos os tamanhos.
- Mais de 1 ano e algumas horas: Comparação feita pela empresa sobre um mesmo trabalho. Um trabalho que antes exigia mais de um ano de especialistas poderá, em breve, ser realizado por um modelo em apenas algumas horas. É uma projeção da empresa sobre um tipo de tarefa, não a medida de um teste específico.
- Ao menos 6 semanas: Atraso na próxima grande rodada de pré-treinamento announced pela empresa; "ao menos" indica prazo mínimo, não um prazo final.
- 14 dias: período de espera que a Anthropic está testando antes de usar qualquer novo modelo avançado para ajudar a desenvolver seus sucessores.

Fonte: <https://c-level.folha.uol.com.br/ia/2026/12/anthropic-diz-que-ampliou-limitacoes-do-claude-em-pesquisas-de-inteligencia-artificial.shtml>

## O que muda para você

Imagine que você lidera um time pequeno e tem uma lista de tarefas que leva semanas porque depende de pessoas raras: uma análise específica, um relatório que ninguém sabe montar, uma revisão que só um especialista faz. A régua que a notícia oferece é simples: anote quanto tempo cada tarefa leva e por que leva. Quando o motivo for "depende de gente difícil de achar", e não "depende de aprovação externa", essa tarefa é candidata a ir para a IA primeiro.

Exemplo: Em vez de pedir ao modelo que ajude a desenhar a arquitetura de um novo modelo de linguagem, frente travada pela política —, você pede apoio em programação, na revisão de código ou na construção de um modelo de recomendação para o seu catálogo. Todas essas atividades seguem fora do bloqueio.

O que muda no seu dia é a ordem das coisas: primeiro o que a IA resolve em horas, depois o que continua exigindo pessoas. O gargalo deixa de ser executar e passa a ser saber pedir e reconhecer o resultado certo.

Fonte: <https://www.anthropic.com>

## O que fazer hoje

1. Pegue a lista de tarefas da sua semana e anote, ao lado de cada uma, quanto tempo ela leva hoje. Resultado esperado: um número ao lado de cada item, em dias ou horas.
2. Marque as tarefas cujo atraso vem de depender de uma pessoa específica, e não de uma etapa externa. Resultado esperado: uma lista curta das tarefas cujo gargalo é mão de obra disponível.
3. Nessas tarefas marcadas, escolha primeiro o que o modelo resolve em horas, como texto, revisão, resumo ou código. Resultado esperado: uma primeira leva enviada ao modelo, sem misturar pesquisa de pré-treinamento.
4. Use o Claude para programação e para aprendizado de máquina em modelos que não sejam LLMs, como sistemas de recomendação ou ferramentas de prevenção a fraude. Resultado esperado: o pedido é atendido normalmente, porque essas atividades não são alvo das restrições.
5. Se um pedido tocar dados de treinamento, tokenizadores, arquiteturas, otimizadores ou escalonamento de um LLM, espere recusa e reformule o trabalho em torno de outras etapas do projeto. Resultado esperado: você sabe antes de investir tempo em um pedido que a política recusa.
6. Revise o resultado recebido antes de usar. Resultado esperado: você identifica o que está correto e o que precisa de ajuste humano, que é onde continua stando a sua parte do trabalho.

## O que conferir

- A restrição é uma política da empresa sobre o próprio produto. Ela não é uma lei e não se aplica a outros fornecedores de IA: o que vale é o que a Anthropic declarou sobre o Claude.
- O bloqueio mira o pré-treinamento de grandes modelos de linguagem, e não a pesquisa em IA em geral. Programação e aprendizado de máquina em modelos que não sejam LLMs não são alvo.
- As cinco frentes travadas valem para modelos de todos os tamanhos. Não dá para concluir que um projeto pequeno está fora da restrição.
- A comparação entre mais de um ano de especialistas e algumas horas é uma avaliação da empresa sobre o que pode acontecer em breve, ligada ao fato de a IA estar cada vez melhor em encontrar atalhos. Não é o resultado de um experimento publicado.
- O atraso de ao menos seis semanas é um prazo mínimo informado pela empresa, e o período de espera de 14 dias está em teste. Os dois podem mudar de forma ou de duração.
- A trava no Claude Opus se aplica ao próximo lançamento Opus, que ainda não foi anunciado como disponível. Confira no site oficial da empresa o que está em vigor no modelo que você usa hoje.

Fonte: <https://www.anthropic.com>

## Glossário

- Pré-treinamento: Primeira etapa da criação de um grande modelo de linguagem, em que o modelo aprende a partir de grandes volumes de dados.
- LLM (large language model): Grande modelo de linguagem, o tipo de sistema que gera e entende texto.
- Tokenizador: Peça que fatia o texto em pedacinhos que o modelo consegue ler.
- Arquitetura de modelo: O desenho interno da rede, com suas camadas e conexões.
- Otimizador: Método que ajusta os parâmetros do modelo durante o treino.
- Escalonamento: Aumento do tamanho do modelo, dos dados e do cálculo para obter mais capacidade.
- Multiplicador de computação: Melhoria algorítmica que permite treinar um modelo com menor poder computacional.
- Autoaperfeiçoamento recursivo: O ciclo em que a IA ajuda a desenvolver a próxima versão dela mesma.
- Salvaguardas: Limites e regras aplicados ao uso de um sistema para reduzir riscos.
- Claude Opus 5.5: Modelo da família Opus usado como referência de capacidade nessa área.

## Para onde ir depois

- Leia a nova política no site oficial da Anthropic, em https://www.anthropic.com, para saber exatamente o que o Claude recusará no modelo que você usa.
- Volte às cinco frentes travadas e marque qual delas mais se parece com o trabalho que você faz. Isso mostra se o seu caso está dentro ou fora do escopo abordado.
- Escolha uma tarefa da sua semana que leva dias por depender de uma pessoa específica e rode o mesmo pedido com e sem IA, medindo o tempo dos dois lados.
- Depois, teste um uso que está liberado, programação ou um modelo que não seja de linguagem, e guarde o resultado como referência do que dá para delegar em horas.

Fonte: <https://www.anthropic.com>

## Além do vídeo

- A Anthropic também alertou que a IA está cada vez melhor em encontrar atalhos, e não apenas que os atalhos existem.
- As salvaguardas ampliadas valem para o uso do Claude em pesquisas sobre inteligência artificial como um todo, e não só para uma etapa isolada.
- A empresa avalia que é relativamente fácil controlar a distribuição dos chips por saírem de um pequeno número de fábricas especializadas.
- O anúncio foi feito por meio de informação da Reuters, publicada no C-Level Folha em 19/12/2026 às 11h02.
