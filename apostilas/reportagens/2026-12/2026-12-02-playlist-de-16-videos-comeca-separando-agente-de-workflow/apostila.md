# Playlist de 16 vídeos começa separando agente de workflow

_2026-12-02 · reportagem_

Esta apostila explica a playlist Stanford CS329Z Engineering AI Agents, curso de engenharia de agentes de IA com 16 vídeos. Ela começa pela diferença entre agente e workflow, que organiza toda a série, e percorre contexto, RAG, ferramentas e MCP, frameworks, padrões de design, memória, sistemas multiagentes, otimização e avaliação. Ao final, você saberá dizer o que separa um agente de um workflow, reconhecer para que serve cada tema da série e escolher por onde começar a estudar.

## O contexto

A CS329Z é uma disciplina de pós-graduação da Stanford sobre engenharia de sistemas agênticos, que vão de pipelines simples com LLM até sistemas compostos e agentes autônomos. A playlist reúne 16 vídeos e foi publicada pela Stanford Online. Ela é ensinada pelo professor Diyi Yang, com os doutorandos Michael Ryan, ligado ao DSPy, e John Yang, ligado ao SWE-bench e ao SWE-agent.

O objetivo do curso é ensinar a decompor um problema, escolher os componentes, coletar e organizar dados, construir avaliações e raciocinar sobre os compromissos de design de agentes reais. Por isso a série não é uma lista de ferramentas. Ela parte de perguntas de arquitetura, como quando usar um agente, quando basta um workflow e quais partes precisam ser medidas.

Fonte: <https://cs329z.stanford.edu/>

## Agente ou workflow: a distinção que organiza a série

![Um agente recebe um objetivo, decide a ação e usa o resultado para seguir adiante.](figuras/02-agente-ou-workflow-a-distincao-que-organ.png)

_Um agente recebe um objetivo, decide a ação e usa o resultado para seguir adiante._

Um workflow é uma sequência de passos definidos de antemão pelo programador. Cada etapa roda na ordem prevista, e o modelo de linguagem, quando aparece, apenas cumpre a parte que lhe foi atribuída. Esse formato é previsível e fácil de testar, e costuma resolver bem tarefas com caminho conhecido.

Um agente de IA recebe um objetivo e decide, a cada passo, qual ação tomar em seguida, usando o resultado das ações anteriores. A primeira aula da playlist, Palestra 1 com Diyi Yang, trata exatamente dessa diferença e mostra exemplos de sistemas agênticos reais. Ela é a base para entender por que a arquitetura muda quando o próprio modelo escolhe o caminho.

Essa distinção importa porque quem monta um agente sem saber se o problema pede decisão ou apenas execução tende a refazer a arquitetura depois. Uma boa regra é começar pelo workflow e só introduzir autonomia onde a sequência de passos não pode ser fixada.

Fonte: <https://cs329z.stanford.edu/>

## Engenharia de contexto e RAG

A Aula 2, com Michael Ryan, trata de LLMs para criadores de agentes e de engenharia de contexto. Engenharia de contexto é o trabalho de decidir o que entra na janela do modelo a cada chamada: instruções, histórico, resultados de ferramentas e informações recuperadas. O objetivo é que o agente interprete bem a tarefa antes de agir, porque a qualidade da decisão depende do que ele enxerga naquele momento.

A Aula 3, com Diyi Yang, cobre RAG, sigla de retrieval-augmented generation. Nesse padrão, o sistema busca trechos relevantes em uma base externa e os entrega ao modelo junto com a pergunta. A aula parte do BM25, um método clássico de busca por palavras, e chega ao RAG agêntico, em que o agente decide quando buscar, o que buscar e se o resultado serve antes de usá-lo.

A diferença prática está no controle. No RAG simples, a busca acontece sempre do mesmo jeito. No RAG agêntico, o agente participa da busca, o que dá mais flexibilidade e também exige avaliar se a informação recuperada é adequada.

Fonte: <https://cs329z.stanford.edu/>

## Como funciona na prática: ferramentas, function calling e MCP

![O modelo indica a função, o sistema executa a chamada e devolve o resultado.](figuras/04-como-funciona-na-pratica-ferramentas-fun.png)

_O modelo indica a função, o sistema executa a chamada e devolve o resultado._

A Aula 4, com Diyi Yang, detalha como um agente usa ferramentas externas. Um agente sozinho só gera texto. Para consultar um banco de dados, abrir um arquivo ou chamar uma API, ele precisa de uma ponte. O function calling é o mecanismo em que o modelo indica qual função chamar e com quais parâmetros, e o sistema executa a chamada e devolve o resultado.

O Model Context Protocol, o MCP, é o protocolo que padroniza essa ligação entre o agente e as ferramentas. Em vez de cada aplicação criar sua própria integração, o MCP define um formato comum para expor ferramentas e recursos.

Exemplo: imagine um agente que precisa responder quantos pedidos foram feitos na semana. Ele não sabe a resposta de cabeça. Ele chama uma ferramenta de consulta, recebe o número e só então responde. Sem a ferramenta, ele apenas inventaria o valor. Esse é o papel da ponte: transformar a intenção do modelo em uma ação verificável.

Fonte: <https://cs329z.stanford.edu/>

## Frameworks: DSPy e LangGraph

A Aula 5, com Michael Ryan, compara dois frameworks para programar agentes. Um framework é uma biblioteca que organiza a construção do sistema, poupando trabalho repetitivo. A comparação entre DSPy e LangGraph ajuda a entender que as ferramentas partem de perguntas diferentes sobre como programar um agente.

Antes de escolher um framework, vale entender o problema que ele resolve. Ferramentas diferentes organizam melhor a decomposição da tarefa, o fluxo de código ou a otimização dos prompts. A aula serve para comparar esses critérios, e não para eleger um vencedor.

Fonte: <https://cs329z.stanford.edu/>

## Padrões de design: ReAct, CodeAct e Reflexion

![No ReAct, o agente formula um passo, executa uma ação, lê o resultado e segue.](figuras/06-padroes-de-design-react-codeact-e-reflex.png)

_No ReAct, o agente formula um passo, executa uma ação, lê o resultado e segue._

A Aula 6, com Michael Ryan, apresenta padrões de design para agentes: ReAct, CodeAct e Reflexion. Um padrão de design é uma receita reutilizável para organizar o comportamento do agente. Ele não é uma biblioteca. É uma forma de estruturar o ciclo de pensar, agir e observar o resultado.

O ReAct intercala raciocínio e ação: o agente formula um passo, executa uma ação, lê o resultado e segue. O CodeAct usa código como forma de ação, para que o agente execute trechos de programa em vez de apenas chamar funções fixas. O Reflexion adiciona uma etapa em que o agente avalia o próprio resultado e tenta corrigir o erro em uma nova rodada.

Esses padrões aparecem em quase todos os sistemas agênticos. Conhecê-los ajuda a reconhecer, em um projeto alheio, qual ciclo está sendo usado e onde o agente pode falhar.

Fonte: <https://cs329z.stanford.edu/>

## Memória e sistemas multiagentes

A Aula 7 explica a memória de agentes de IA, com foco no MemGPT e nos tipos de memória usados por agentes. Um modelo de linguagem não lembra de conversas anteriores por conta própria. Quando a informação não cabe na janela de contexto, o sistema precisa guardá-la fora e trazê-la de volta quando for útil. O MemGPT é uma das propostas para gerenciar essa troca entre memória externa e contexto ativo.

A Palestra 8 trata de sistemas multiagentes, em que vários agentes trabalham juntos. O tema discute coordenação, competição e os limites de equipes de agentes. Mais agentes não garantem melhor resultado: a comunicação entre eles tem custo, e a coordenação pode falhar. A aula serve para pesar esses custos antes de dividir uma tarefa entre vários agentes.

Fonte: <https://cs329z.stanford.edu/>

## Otimização: instruções e pesos

A Aula 9 trata de como melhorar um agente depois que ele existe. Há dois caminhos principais. O primeiro é ajustar as instruções, ou prompts, sem mudar o modelo. O segundo é ajustar os pesos do modelo, por meio de fine-tuning.

A aula cobre o GEPA, técnica de prompt optimization, e o GRPO, que é um método de fine-tuning por reforço. A pergunta central é onde vale investir: em instruções, que são mais baratas de alterar, ou em treinamento, que altera o comportamento do modelo de forma mais profunda e exige dados e avaliação mais cuidadosos.

Fonte: <https://cs329z.stanford.edu/>

## Avaliação de agentes: Terminal-Bench

O Terminal-Bench é um benchmark de execução de agentes. Um benchmark é um conjunto padronizado de tarefas usado para comparar sistemas. Nesse caso, as tarefas acontecem no terminal, e o objetivo é medir se o agente realmente executa o que foi pedido.

A palestra convidada tem Alex Shaw e Ryan Marten, do Laude Institute, criadores do benchmark. Ela mostra por que medir agentes exige tarefas de execução real, e não apenas respostas em texto. Um agente que escreve uma boa explicação de como instalar um programa ainda pode falhar ao instalá-lo.

Fonte: <https://cs329z.stanford.edu/>

## Ordem das aulas

![Visualizações de cinco aulas da playlist; a Palestra 1 tem alcance muito maior que as dema](figuras/10-ordem-das-aulas.png)

_Visualizações de cinco aulas da playlist; a Palestra 1 tem alcance muito maior que as dema_

A lista abaixo mostra as aulas na ordem da série, com a duração e o número de visualizações de cada vídeo na playlist. As visualizações indicam alcance, e não qualidade do conteúdo.

- Palestra 1, O que são agentes de IA, com Diyi Yang: 1:09:36, 617 mil visualizações.
- Aula 2, Engenharia de Contexto, com Michael Ryan: 1:17:53, 82 mil visualizações.
- Aula 3, RAG Agêntico, com Diyi Yang: 1:16:31, 66 mil visualizações.
- Aula 4, Ferramentas e MCP, com Diyi Yang: 1:19:16, 50 mil visualizações.
- Aula 5, DSPy vs. LangGraph, com Michael Ryan: 1:17:14, 41 mil visualizações.
- Aula 6, Padrões de Design, com Michael Ryan: 1:16:51, 53 mil visualizações.
- Aula 7, Memória de Agentes: 1:18:55, 50 mil visualizações.
- Palestra 8, Sistemas Multiagentes: 1:18:56, 34 mil visualizações.
- Aula 9, Otimização com GEPA e GRPO: 1:20:34, 29 mil visualizações.
- Terminal-Bench, Palestra Convidada, com Alex Shaw e Ryan Marten: 1:13:24, 49 mil visualizações.

Fonte: <https://cs329z.stanford.edu/>

## Exemplo: a mesma tarefa em workflow e em agente

Exemplo: imagine uma tarefa de triagem de e-mails de suporte. Em um workflow, o programador define que todo e-mail passa por classificação, depois por uma resposta padrão e depois por envio. Cada passo é fixo, e o sistema faz sempre o mesmo caminho.

Imagine agora que o agente recebe o objetivo de resolver cada e-mail. Ele decide se precisa consultar o histórico do cliente, se deve chamar uma ferramenta de pedidos e se a resposta está pronta. O caminho muda conforme o caso. O ganho é flexibilidade. O custo é que o comportamento fica menos previsível e precisa de avaliação constante.

Fonte: <https://cs329z.stanford.edu/>

## O que conferir antes de confiar

Antes de adotar qualquer técnica da série, separe o que é fato do que é hipótese de projeto. Os nomes dos autores, o título de cada aula e a duração são dados da playlist. A eficácia de um padrão ou de um método depende do problema, dos dados e da avaliação usada, e as aulas mostram casos e compromissos, não uma garantia universal.

Agentes exigem revisão humana em decisões com impacto real, como envio de mensagens, alteração de dados e pagamentos. A autonomia aumenta a utilidade, mas também aumenta o alcance de um erro.

- Número de visualizações mede alcance, não qualidade técnica.
- Um padrão funciona em um cenário de teste; confirme no seu caso antes de adotar.
- Sistemas multiagentes aumentam custo de coordenação; comece com um agente só.
- Toda ação que altera dados externos deve ter aprovação humana ou registro para auditoria.

Fonte: <https://cs329z.stanford.edu/>

## Glossário

- Agente de IA: sistema que recebe um objetivo e decide, passo a passo, quais ações tomar.
- Workflow: sequência de passos definidos antes da execução, com pouca ou nenhuma decisão do modelo.
- Engenharia de contexto: escolha do que entra na janela de contexto do modelo a cada chamada.
- RAG: geração aumentada por recuperação; o sistema busca informação externa e a entrega ao modelo.
- RAG agêntico: versão em que o agente decide quando buscar, o que buscar e se usa o resultado.
- BM25: método clássico de busca por palavras-chave, usado como ponto de partida na Aula 3.
- Function calling: mecanismo em que o modelo indica qual função chamar e com quais parâmetros.
- MCP (Model Context Protocol): protocolo que padroniza a ligação entre agentes e ferramentas externas.
- ReAct: padrão que intercala raciocínio e ação, lendo o resultado de cada passo.
- CodeAct: padrão em que o agente usa código como forma de ação.
- Reflexion: padrão em que o agente avalia o próprio resultado e tenta corrigir o erro.
- MemGPT: proposta de gerenciamento de memória que move informação entre armazenamento externo e contexto ativo.
- Sistema multiagente: conjunto de agentes que trabalham juntos em uma tarefa.
- DSPy: framework que organiza a programação e a otimização de chamadas a modelos de linguagem.
- LangGraph: framework para construir fluxos de agentes como grafos de código.
- GEPA: técnica de prompt optimization, que melhora as instruções do sistema.
- GRPO: método de fine-tuning por reforço, que ajusta os pesos do modelo.
- Benchmark: conjunto padronizado de tarefas usado para comparar sistemas.
- Fine-tuning: ajuste dos pesos de um modelo com dados adicionais.

## Para onde ir depois

- Acesse o site oficial do curso, em https://cs329z.stanford.edu/, para acompanhar a disciplina.
- Assista à Palestra 1 e anote, com suas palavras, uma diferença entre agente e workflow.
- Escolha um projeto pequeno seu e desenhe primeiro o workflow; só então marque onde faria sentido dar autonomia ao agente.
- Assista à Aula 4 e liste três ferramentas que um agente do seu projeto precisaria chamar.
- Assista ao Terminal-Bench e pense em como mediria se o seu agente completa uma tarefa de ponta a ponta.

Fonte: <https://cs329z.stanford.edu/>

## Além do vídeo

- Palestra com Andrew Ng, em formato de conversa, citada na descrição da playlist.
- Tema de treinamento de agentes: trajetórias, ambientes e qualidade dos dados.
- Tema de avaliação de agentes com LLM-as-a-judge, além dos benchmarks.
- Tema de segurança de agentes, agentes de programação e agentes proativos.
- Trabalho de John Yang com SWE-bench e SWE-agent, citado como parte da equipe do curso.
- Curso online de Agentic AI da Stanford Online, com página de catálogo própria para quem quer estudar com mais profundidade.
