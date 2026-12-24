# SMAT foi de 1 para 147 agentes sem nenhum chefe

_2026-12-24 · noticia_

A apostila apresenta o SMAT (Self-Managing Agent Teams), um jeito de montar equipes de agentes de IA em que a organização do trabalho é decidida por todos os membros, e não por um projetista ou por um orquestrador. Explica por que equipes multiagente costumam não vencer execuções independentes pelo mesmo custo e mostra como o SMAT inverte esse resultado nos benchmarks ProgramBench, SWE-sweep e Terminal-Bench 4.1. Traz ainda o experimento em que a equipe construiu um resolvedor SMT do zero em três horas, superando os vencedores do SMT-COMP 2026.

## Self-Managing Agent Teams

Equipes de agentes que se autogerenciam, para alcançar inteligência coletiva.

O trabalho sai da Huazhong University of Science and Technology, da Microsoft Research Asia e da Fudan University.

O código será liberado em https://github.com/microsoft/SMAT.

## Resumo

Equipes de agentes baseados em modelo de linguagem prometem inteligência coletiva: conseguir juntas o que agentes independentes não conseguem ao mesmo custo. Numa equipe, a inteligência está tanto em organizar o trabalho quanto em executá-lo.

Mesmo assim, a maioria dos sistemas multiagente entrega o trabalho para a equipe inteira e deixa a organização nas mãos de uma única mente: um projetista que fixa papéis, tamanho do time ou fluxo de informação de antemão, ou um orquestrador que decide por todos.

Em tarefas de longo horizonte, organizar cresce além do que uma única mente dá conta, exatamente como cresce o trabalho: a organização certa muda conforme o progresso avança, e esse progresso nenhum projetista consegue prever e nenhum orquestrador consegue acompanhar.

As Self-Managing Agent Teams (SMAT) fazem com que organizar, tal como o próprio trabalho, pertença a toda a equipe. Cada membro tem a mesma autoridade para moldar o time e decide quando membros entram, pausam, retomam e saem. Cada membro também pode mudar o que a equipe sabe, cuidando do contexto compartilhado para mantê-lo atualizado.

Nos benchmarks ProgramBench, SWE-sweep e Terminal-Bench 4.1, o SMAT supera as execuções independentes no agregado e também supera equipes descentralizadas com orquestrador e com tamanho fixo, sem custo maior: no ProgramBench, vence equipes de 32 agentes por 8,9 pontos gastando 43% menos.

Para testar se equipes de agentes conseguem superar, em horas, o que especialistas humanos constroem em anos, o SMAT recebeu a tarefa de construir um resolvedor SMT do zero: em três horas, a equipe superou em pontuação todos os cinco vencedores de trilhas do SMT-COMP 2026, com até 147 agentes ativos.

À medida que os membros reorganizam a equipe para caber no trabalho e, em seguida, remodelam o trabalho para caber na equipe, o SMAT mostra que a inteligência coletiva emerge quando organizar se torna tão coletivo quanto o próprio trabalho.

## 1 Introdução

A inteligência artificial está se tornando coletiva, como a inteligência humana sempre foi. O trabalho que entregamos à IA deixou de ser tarefa que uma pessoa conclui numa tarde para virar problema que ocupa grupos de especialistas por anos ou gerações.

Em onze dias, uma equipe de agentes produziu a primeira demonstração completa do Último Teorema de Fermat verificada por computador, uma formalização que se esperava levar anos [1]. A OpenAI informou que uma equipe de cerca de dez mil agentes resolveu o Problema do Prêmio Millennium de Navier–Stokes, em aberto havia quase um século [2]. A IA que vamos usar para o nosso trabalho mais ambicioso provavelmente será uma equipe, e não uma única mente. Essas equipes prometem inteligência coletiva: superar agentes independentes ao mesmo custo [3].

Mas colocar mais agentes num problema não produz uma equipe capaz. Sem uma organização sólida, os agentes duplicam o trabalho uns dos outros, sobrescrevem o progresso compartilhado ou gastam suas rodadas lendo ruído.

Ao mesmo custo, muitos sistemas multiagente não conseguem superar nem um único agente com mais tokens [4], nem execuções independentes paralelas combinadas por votação ou seleção [5, 3].

## Notas de autoria e versão

Xinglang Zhang e Hang Li contribuíram igualmente. Parte do trabalho foi feita durante um estágio na MSRA, e há autoria correspondente com liderança de projeto.

O texto é um preprint, publicado como arXiv:2612.34628v1 [cs.AI] em 21 de dezembro de 2026.

## Human collective intelligence Agent collective intelligence SMAT vs. SMT-COMP 2026 Winners

Inteligência coletiva humana: As pessoas assumem papéis diferentes e trabalham juntas em direção a um objetivo comum.

Inteligência coletiva de agentes: Os agentes fazem o trabalho em conjunto e o organizam.

- SMAT vs. SMT-COMP 2026 Winners: O SMAT pontuou acima dos vencedores em 5 de 5 trilhas
- Testes de consulta única: Sort inference; Arithmetic; Unsat cores; Parallel; Quantifiers · A144; Simplification; Build system; Boolean SAT; A14 · Data types; Models; Strings; Incremental; Bit vectors

## Local evaluation

O SMAT pontuou acima dos vencedores do SMT-COMP 2026 em 5 de 5 trilhas.

- Avaliação local: SMAT; Single; Cores; Model; Parallel; Incr.
- Vantagem de pontuação: +86.8%
- Vantagem mediana: +86.8%
- Menor liderança: +58.5%
- Eixo de membros ativos: 0; 50; 100
- Ponto inicial: 1 membro
- Pico: 147 em 18m 13s
- Marcadores do painel: 130; 49; 15; 8; 0

## Roles evolve with the work

A144 começa como tester e depois estende o solver de A14 para responder a todas as 621 consultas rotuladas.

- Painel: 14; 144
- Handoff · 41m 42s

## Members recruit as needs emerge

A5 recruta A150, que adapta o código de A34 para resolver um caso depois que A34 já foi aposentado.

- Painel: 5; 150
- PR merged · 59m 59s

## Shared knowledge guides the team

A28 usa os posts de A1 e de A45 para verificar que as três builds são idênticas byte por byte.

- Painel: 1; 45; 28
- A28 reads · 174m 11s

## Figure 1

![SMAT chegou a 147 agentes ativos, com pico em 18 minutos e 13 segundos.](figuras/10-figure-1.png)

_SMAT chegou a 147 agentes ativos, com pico em 18 minutos e 13 segundos._

Figura 1 | O SMAT cresceu de um agente para um pico de 147 agentes ativos. Partindo de um repositório vazio, o SMAT construiu um solver SMT em menos de 3 horas. Na avaliação local, feita na mesma máquina, com entradas e limites de tempo idênticos, o solver do SMAT pontuou acima dos vencedores do SMT-COMP 2026 em todas as cinco trilhas, com vantagem mediana de pontuação de 86,8%. O Apêndice D traz a configuração experimental e os resultados detalhados.

- Linha do tempo: 0 min; 30; 60; 90; 120; 150; 180 min
- Marcos: Repositório vazio; 505 PRs; 864 PRs; 963 PRs; 996 PRs; 1,012 PRs · 124,998 linhas

## Human collective intelligence Agent collective intelligence SMAT vs. SMT-COMP 2026 Winners (continuação)

[...] organizado para se ajustar à tarefa pode superar ambos [6]. O que transforma uma multidão de agentes em uma equipe capaz é como eles coordenam. Para uma equipe, a inteligência está tanto em organizar o trabalho quanto em fazê-lo.

Os sistemas multiagente predominantes, porém, entregam o trabalho ao time inteiro e deixam a organização nas mãos de uma única mente. Alguns definem a organização antes de o trabalho começar, fixando papéis, tamanho do time ou fluxo de informação por design [7, 8, 9, 10, 11], ou congelam uma estrutura buscada ou aprendida offline [12, 6]. Outros a centralizam durante o trabalho, passando as decisões de todos por um único orquestrador [13, 14, 15]. O trabalho se torna coletivo; a organização, não.

Em tarefas de longo horizonte, a organização pode crescer além de uma única mente, assim como o trabalho. O que o time precisa muda com o progresso de um jeito que nenhum projetista consegue prever: avanços abrem trabalho paralelo para mais agentes, caminhos concluídos pedem menos gente, e descobertas novas deixam o contexto compartilhado anterior obsoleto. Nem um único orquestrador dá conta. À medida que o trabalho se espalha pelo time, espalha-se também o conhecimento necessário para organizá-lo: o membro que termina um módulo ou esbarra em um beco sem saída é o primeiro a ver o que deveria mudar, mas não tem autoridade para reorganizar, deixando cada movimento para o orquestrador, que está mais longe dos detalhes e sobrecarregado de agregar atualizações de todos ao mesmo tempo. Para se adaptar como a tarefa exigir, os agentes que fazem o trabalho precisam conseguir gerenciar o time eles próprios.

Introduzimos o Self-Managing Agent Teams (SMAT), no qual organizar, assim como o trabalho em si, pertence ao time inteiro. Em vez de fixar papéis, tamanho do time ou topologias em um harness, ou centralizar o controle em um orquestrador, o SMAT confia a gestão do time aos próprios modelos: todo membro tem a mesma autoridade para mudar quem está no time e o que o time sabe. Quem quer que veja primeiro um avanço ou um beco sem saída pode agir direto sobre ele, recrutando pares para construir sobre um progresso novo, esperando por uma dependência, acordando um companheiro de time ou se aposentando quando a própria parte está pronta. Para manter o contexto compartilhado atualizado à medida que o trabalho muda de mãos, os membros mantêm um quadro pesquisável onde compartilham descobertas, revisam posts anteriores no lugar e podam o que ficou obsoleto. Os recrutados entram com a mesma autoridade de quem os recrutou: cada novo membro soma mais uma mente para fazer o trabalho e para organizá-lo, assim a capacidade do time de se gerenciar cresce com o time.

Testamos se o SMAT alcança inteligência coletiva em três estruturas de tarefa: sem custo maior, um único time consegue superar até o somatório dos sucessos de execuções independentes? Em reconstruções fortemente acopladas dos cinco programas mais difíceis do ProgramBench [16], um único programa SMAT supera a união de dezesseis execuções (Union@16) dentro do orçamento de cada tarefa por 8,4 pontos em média, com 35% menos custo, elevando o mais difícil, o FFmpeg, de 18,7% para 48,7%. A autogestão também supera rodar por mais tempo ou adicionar agentes: o SMAT ultrapassa em 75 minutos execuções de agente único de 24 horas e execuções lideradas por orquestrador, com custo menor, e supera times fixos de 32 agentes do Agensh por 8,9 pontos em média, com 43% menos custo. Sem custo maior, o SMAT também supera Union@20 e times de 20 agentes no SWE-sweep fracamente acoplado [17, 18], e o pass@k no largely sequential Terminal-Bench 4.1 [19, 20], onde times fixos de 2 agentes [9, 10] ficam atrás.

Como a autogestão destrava a inteligência coletiva? À medida que as tarefas se desenrolam, os times adaptam tamanho e estrutura às demandas que mudam, enquanto revisar ou podar notas desatualizadas mantém o conhecimento compartilhado atualizado e corta conflitos. Traços de execução mostram que, quando o trabalho expõe lacunas que times descentralizados de tamanho fixo deixaram sem dono ou que orquestradores não perceberam, os membros do SMAT recrutam imediatamente pares para preenchê-las. Um time pode mudar a estrutura do trabalho para se ajustar ao modo como colabora: ao identificar um gargalo no FFmpeg, um agente construiu por conta própria uma interface de plugin que abriu caminho para que pares atuais e futuros colaborassem em escala. Um time autogerenciado se reorganiza para caber no trabalho e, em troca, pode redesenhar o trabalho para caber no time.

Um time autogerenciado consegue encarar problemas que ocupam especialistas humanos por anos? Partindo de um agente, o SMAT construiu do zero, em três horas, um solver SMT que pontuou acima dos vencedores das cinco trilhas do SMT-COMP 2026 em avaliação local (Figura 1), com 50 dos 150 membros recrutando pares. Como cada membro também é organizador, a capacidade de organizar cresce com o time: a inteligência coletiva emerge quando organizar se torna tão coletivo quanto o trabalho.

## Self-Managing Agent Teams

Seção 2 do documento: Self-Managing Agent Teams.

## From Collective Work to Collective Organizing

Seção 2.1 do documento: Do trabalho coletivo à organização coletiva. A figura compara três modos de organizar um time de agentes.

- (a) e (b): comparação dos três modos de organização
- Times liderados por orquestrador: O líder atribui o trabalho
- Times descentralizados de tamanho fixo: Os pares coordenam dentro de um time predefinido
- Self-Managing Agent Teams (SMAT): Os pares também organizam o time
- Time liderado por orquestrador: A e B constroem; C testa
- Time liderado por orquestrador: A; B; C
- Time descentralizado de tamanho fixo: Eu construo com B; Eu testo com B
- Time descentralizado de tamanho fixo: A; B; C
- SMAT: Eu recruta um tester; Eu testo e reviso nossas notas; Acabei. Eu me aposento
- SMAT: A; B; D; C
- Elementos do quadro compartilhado: Task T Rebuild a document converter; Board update; Search result; Shared board

## Figura 1

O board aparece com duas notas e com os controles de ação sobre elas. A nota #1 nasce como claim de B sobre o leitor e o escritor (Reader + writer), é reduzida só ao escritor (Writer only) e depois é removida (removed). A nota #2 é o resultado do teste de C (C's test result) e registra que a saída confere (Output matches).

- Nota #1 · B's claim: Reader + writer
- Nota #1 · Revised claim: Writer only
- Nota #1: removed
- Nota #2 · C's test result: Output matches
- Barra de ações: Post, Edit, Search, Delete
- Filtro de busca: Post, A, B, Both parts
- Estados dos membros: Recruit A, Waits, B Writer, C Reader
- Estados dos membros: Recruit B, Done, A Checks result, C Retires, Wake

## Figura 2 | Do trabalho coletivo à organização coletiva

(a) Em times liderados por um orquestrador, um agente líder atribui o trabalho; em times descentralizados de tamanho fixo, os pares coordenam o trabalho dentro de um time pré-definido. No SMAT, os pares também organizam o time, com autoridade igual para moldar a estrutura do time e cuidar do conhecimento compartilhado.

(b) Conforme o trabalho evolui, o time se reorganiza e mantém o contexto compartilhado atualizado. A recruta B, que por sua vez recruta C. Quando as atribuições mudam, B estreita a claim #1 e a retira quando conclui, enquanto o resultado #2 de C continua disponível para A depois que C sai do time (retire).

## Organizar o time é parte de resolver uma tarefa complexa

Sistemas multiagente liderados por um orquestrador deixam essa tarefa nas mãos de um único agente líder, enquanto sistemas descentralizados de tamanho fixo [9, 10] deixam os pares coordenarem o trabalho dentro de um time pré-definido.

Mas, à medida que descobertas aparecem no meio do trabalho, o próprio time precisa mudar: novas dependências pedem companheiros de time extras, caminhos já concluídos pedem menos gente, e evidências novas deixam o conhecimento compartilhado anterior ultrapassado.

Como são os agentes que fazem o trabalho os primeiros a enxergar essas necessidades, eles devem poder agir sobre elas diretamente. O SMAT, por isso, estende a autonomia dos pares de coordenar o trabalho para organizar o time (Figura 2a).

## Todo membro é um organizador

Cada membro, incluindo cada novo recruta, tem a mesma autoridade organizacional. Um recruta entra como par igual: pode trabalhar diretamente com qualquer companheiro de time, recrutar outros por sua vez e continuar depois que quem o recrutou sair do time (retire).

Membros em subtarefas diferentes podem assim organizar o time em paralelo, sem precisar passar as decisões por um único coordenador.

Como cada recruta também é um organizador, crescer o time amplia sua capacidade tanto de fazer o trabalho quanto de organizá-lo.

## Desbloqueando a agência do modelo na gestão do time

Conforme os modelos ficam mais capazes, presets rígidos, como papéis fixos, fluxos de trabalho ou tamanhos de time, os atrapalham mais.

Em vez de programar essas escolhas fixamente, o SMAT oferece operações gerais que dão aos modelos controle amplo sobre dois aspectos centrais do time: a estrutura do time (team structure), que decide quem participa de cada etapa, e o contexto compartilhado (shared context), que mantém o conhecimento compartilhado atualizado.

Os dois evoluem juntos conforme a tarefa progresse (Figura 2b). Dada uma tarefa T, um time inicial e limites de recursos, o harness aplica esses limites e executa as operações que os membros escolhem, deixando as decisões organizacionais para os próprios modelos.

## 2.2 Estrutura de time autogerida

Quantos colaboradores conseguem contribuir de forma eficaz varia de tarefa para tarefa e também ao longo das etapas de uma mesma tarefa.

Em vez de fixar o tamanho do time antecipadamente, o SMAT deixa os membros adaptarem o tamanho e a estrutura do time dinamicamente, conforme o trabalho se desenrola.

O sistema oferece quatro operações de ciclo de vida que dão aos pares controle direto sobre quem está no time (recruit, retire) e sobre quem está ativo no momento (wait, wake). Veja o Apêndice A.2 para detalhes.

## Ajustando o tamanho e a estrutura do time

Qualquer membro ativo que descubra um trabalho novo pode recrutar (recruit) um par para assumi-lo, sem pausar o próprio trabalho nem esperar que outros reclamem a tarefa. Quem recruta fornece uma nota de passagem (handoff note) descrevendo a subtarefa e escolhe se o novo par herda uma cópia do seu contexto privado ou se começa uma sessão nova.

Conforme os recrutados trazem outros pares, o time se expande naturalmente em torno das subtarefas mais difíceis.

Por outro lado, manter todo mundo no time depois que a maioria das subtarefas termina desperdiça orçamento, duplica trabalho e cria conflitos. Cada membro, portanto, decide por si quando sair do time (retire), deixando o time de forma permanente e liberando suas claims abertas, enquanto seu trabalho concluído e suas notas no board continuam disponíveis para os outros.

## Gerenciando a atividade dos membros

Um membro que está temporariamente bloqueado ou sem trabalho imediato, mas que pode ser necessário depois, pode escolher esperar (wait) em vez de sair do time.

Esperar suspende o membro sem novas chamadas ao modelo e preservando seu contexto privado; ele retoma quando um companheiro de time o chama para acordar (wake) por um trabalho novo e pronto ou urgente, ou quando o tempo de espera definido termina.

## 2.3 Contexto de time autogerido

Em times descentralizados, os membros se apoiam em um board compartilhado para coordenar o trabalho [9, 10]. Conforme os times crescem e as tarefas se alongam, boards somente com acréscimo (append-only) acumulam notas ultrapassadas e enterram as atualizações mais recentes, causando trabalho duplicado e conflitos.

O gerenciamento de contexto existente [21] mira o contexto privado de cada agente, mas revisá-lo para um membro não impede que os companheiros leiam notas velhas no board.

O SMAT, por isso, deixa os companheiros manterem o board compartilhado em conjunto, com quatro operações para publicar e encontrar notas (post, search) e mantê-las atualizadas (edit, delete). Veja o Apêndice A.2.

## Mantendo o contexto compartilhado atualizado

Os membros publicam notas (post) para reclamar tarefas, registrar acordos de interface e compartilhar achados técnicos e trabalho concluído.

Muitas notas expiram conforme o trabalho avança, por exemplo, uma claim de tarefa fica ultrapassada assim que as atribuições mudam ou a tarefa termina. Outras, como resultados de teste, continuam úteis para os membros mesmo depois que seus autores saem do time.

Como quem faz o trabalho costuma ser o primeiro a perceber uma nota ultrapassada, o SMAT deixa qualquer membro editar (edit) uma nota no lugar ou excluí-la (delete) das buscas futuras.

## Levando o contexto compartilhado para os contextos privados

Quando os membros buscam (search) no board compartilhado, o SMAT acrescenta ao fim dos contextos privados deles as versões mais recentes das notas correspondentes.

Uma única correção no board pode assim mudar o que todos os leitores posteriores recuperam, sem invalidar os prefixos em cache deles.

Também avaliamos deixar os membros editarem seus contextos privados diretamente, mas em tarefas de longo horizonte editar turnos anteriores pode reduzir o reaproveitamento do KV cache e aumentar o custo de inferência.

Quando as subtarefas são fortemente acopladas, editar até os turnos recentes arrisca perder detalhes necessários mais adiante, fazendo os membros conferirem de novo o workspace e o estado do time.

## 3 Experimentos

## 3.1 Configuração experimental

Tarefas. Avaliamos o SMAT em três benchmarks de agentes que variam em quanto trabalho pode avançar em paralelo e em quão fortemente as subtarefas dependem umas das outras.

(i) Tarefas paralelas fortemente acopladas. O ProgramBench [16] pede que os agentes reconstruam um software do zero usando apenas um executável de referência e sua documentação, com o acesso à Internet desativado. Os agentes podem desenvolver os componentes em paralelo, mas precisam integrá-los em um único programa funcional.

Avaliamos as cinco tarefas mais difíceis das 200 tarefas do ProgramBench: FFmpeg [22], PHP [23], GROMACS [24], Pandoc [25] e Ctags [26].

## Continuação

These programs have the lowest mean test pass rates across models in the official extended results.

(ii) Loosely coupled parallel tasks. SWE-sweep [17] asks agents to find and fix bugs without issue

Descriptions. We evaluate 948 hidden bugs across the same five repositories as the official multi-

Agent study [18]. Agents can fix different bugs in parallel but must avoid duplication and conflicts.

(iii) Largely sequential tasks. Terminal-Bench 4.1 [20] requires agents to work in live terminal

Environments, where later actions often depend on the state established by earlier ones. This tests

Whether teams can recognize when additional collaborators would help. We evaluate 56 of the 66

Tasks. In Appendix A.3, we list the ten tasks excluded because of GPU requirements, safety concerns,

Or issues with task specifications or grading. We also investigate whether SMAT can outperform

Human teams by building an SMT solver from scratch (Section 5.3 and Appendix D).

Evaluation Metrics.We report the hidden test pass rate on ProgramBench and the fraction of

Bugs fixed (Fix Rate) on SWE-sweep. On Terminal-Bench, Avg. Acc. Measures the fraction of tasks

Solved. Beyond task performance, we report wall-clock time and total token cost across all agents.

Measuring collective intelligence.Given k independent attempts, Mean@k reports their average

Score, V ote@k selects one attempt by behavioral agreement, and Best@k reports the highest individual

Score. For binary task outcomes, this corresponds to pass@k, the fraction of tasks solved by at least

One attempt. Even the best program can miss tests that others pass.Can a team surpass the combined

Successes of all k attempts?On ProgramBench and SWE-sweep, Union@ k credits every distinct test

Passed or bug fixed by any attempt, even if no single solution achieves them all.In this work, we

Take surpassing pass@kor Union@kat no greater cost as evidence of collective intelligence.

Baselines.We compare SMAT with four types of baselines to evaluate its effectiveness.

(i) Single agent.On ProgramBench, one agent runs for 24 hours. On SWE-sweep, Serial ×20 [18]

Runs one agent for 20 successive attempts, preserving code changes but resetting context each time.

(ii) Independent parallel agents.We run k independent attempts per task and sum their costs. We

Use k= 16 on ProgramBench and k= 20 on SWE-sweep. For each Terminal-Bench task, we set k

By rounding up SMAT's time-averaged number of working agents.

(iii) Orchestrator-led teams.On ProgramBench, Copilot Native Subagents [ 27] uses a lead agent to

Delegate subtasks and integrate their results within 24 hours.

(iv) Other decentralized teams.We use Agensh [ 10] (fixed at 4, 16, or 32 agents) on ProgramBench

And Mini-swarm [18] with and without context compaction on SWE-sweep. On Terminal-Bench,

Both Agensh and DeLM [9] use two agents, matching SMAT's mean concurrency rounded up.

Implementation Details.We run GPT-6.2-sol through Copilot on ProgramBench and Terminal-

Bench 4.1, with high and max reasoning effort, respectively. On ProgramBench, we allow three

Hours per attempt for SMAT, Agensh, and independent agents. On Terminal-Bench, we run three

Rounds of evaluation under each task's prescribed time limit. On SWE-sweep, we use the published

Baseline results [18] and run SMAT with GPT-6.1-sol (xhigh) through mini-swe-agent [28] for two

Hours per repository. See Appendix A for resource limits and context compaction settings.

3.2 Main Results on ProgramBench

SMAT can achieve collective intelligence.Within the cost of sixteen independent runs, a single

SMAT program beats Best@16 on all five tasks and even surpasses Union@16 on four. Union@16

Sets an empirical upper bound on what pooling the successes of all parallel runs can achieve. SMAT

Exceeds this bound by 8.36 percentage points on average at 35.1% lower total cost (Table 1). The

Largest gain comes on FFmpeg, the hardest program for independent agents. As Figure 3 shows,

Doubling the number of independent runs from eight to sixteen raises expected coverage from 17.76%

To just 18.68%. SMAT reaches a striking 48.67% at comparable cost.

SMAT surpasses both 24-hour baselines within 75 minutes.This holds across all five tasks

(Figure 10 and Table 9 in Appendix B.1). SMAT leads Single Agent by 16.12 percentage points

In mean pass rate while spending 25.7% less overall. Even against Native Subagents, which can

Delegate work in parallel, SMAT leads by 11.94 points at 44.1% lower total cost.

5

Table 1 |ProgramBench results.Per-task costs are shown in gray. Arrows show changes in pass rate

(percentage points) and total cost (USD) relative to Union@16. For each method and task,within budgetrefers to

The checkpoint whose cost is closest to the Union@16 budget without exceeding it. SMAT trails Union@16 only

On GROMACS, where we find that a flaw in the task specification limited SMAT's progress (Appendix B.2).

Method Hidden test pass rate(%)↑Overall

PHP Pandoc Ctags FFmpeg GROMACS Avg. Cost ($)

Single Agent(24 h)49.57($204)73.76($201)79.05($230)15.82($154)40.11($239)51.66 1,029

Independent parallel agents(16 runs, 3 h each)

Mean@16 42.50($437)44.89($199)63.74($462)14.91($194)34.41($569)40.09

1,861Best@16 67.19($437)47.43($199)69.44($462)16.21($194)38.74($569)47.80

Union@16 84.00($437)74.36($199)87.69($462)18.68($194)50.49($569)63.04

Orchestrator-led teams(24 h)

Native Subagents 51.42($254)78.04($252)79.23($312)32.03($197)38.49($353)55.84 1,368

Decentralized teams(3 h)

AgenshN=435.96($103)60.55($76)68.73($126)19.27($66)41.33($134)45.17 504

AgenshN=1683.00($469)74.74($313)82.29($301)18.68($307)44.57($508)60.65 1,897

AgenshN=32(3 h)86.74($582)80.13($741)83.79($456)25.55($638)44.49($634)64.14 3,051

AgenshN=32(within budget)83.06($405)74.20($177)83.79($456)22.62($132)44.49($505)61.63 1,675

SMAT(3 h) 90.48($370) 85.40($368) 88.18($288) 52.32($536) 48.87($169) 73.05 1,731

SMAT(within budget) 90.48($370) 80.80($187) 88.18($288) 48.67($193) 48.87($169) 71.40 1,207

SMAT vs. Union@16| SMAT wins on4 of 5 programsat three hours and within budget.

At 3 hours ↑6.48 ↑11.05 ↑0.49 ↑33.64 ↓1.62 ↑10.01 ↓$130

Within budget ↑6.48 ↑6.44 ↑0.49 ↑29.99 ↓1.62 ↑8.36 ↓$654

Managing the team matters more than enlarging it.Doubling the size of the Agensh team from 16

To 32 members raises the mean pass rate by only 3.49 percentage points at 60.8% higher cost. Over

The same three hours, SMAT averages 16.5 members yet outperforms the 32-member team on every

Task, with a mean pass rate 8.91 percentage points higher at 43.2% lower total cost. Within budget,

SMAT surpasses Union@16 on four tasks versus just one for Agensh (N= 32).

0 150 300 450 6000

25

50

75

100

0 200 400 600 8000

25

50

75

100

0 150 300 450 6000

25

50

75

100

0 200 400 6000

15

30

45

60

0 200 400 6000

15

30

45

60

0 200 400 6000

20

40

60

80

PHP Pandoc Ctags

FFmpeg GROMACS Average

SMAT Agensh N=32 Native Subagents (24 h) Single Agent (24 h) Union@k

Pass rate (%)Pass rate (%)

Cumulative cost (USD)

Figure 3 |ProgramBench pass rate versus cost.Blue dots mark hours 1, 2 and 3, with the final point circled.

Diamonds show Union@k and total cost, both averaged over all

(16

k

)

Subsets of runs (k∈ {1,2,4,8,16} ). The

Last panel averages results across all five tasks.

6

## Continuação

3.3 Main Results on SWE-sweep

Table 2 |SWE-sweep results.We pool all 948 bugs to compute the overall Fix Rate and sum costs across the

five repositories.

Method Fix Rate(%)↑Overall

V pandas Nim Symfony Rails Fix Rate (%) Total Cost ($)

Union@20 5.44 6.58 4.17 2.68 7.86 5.38 154

Serial×20 7.11 10.097.296.7118.579.49 155

Mini-swarm (N= 20) 8.79 10.53 5.21 8.72 12.86 9.07 181

Mini-swarm + compact (N= 20) 8.79 10.09 6.25 11.41 12.86 9.60 171

SMAT 10.04 14.47 6.25 13.42 15.00 11.60 232

SMAT achieves the highest overall Fix Rate.SMAT surpasses Union@20 on all five repositories

And outperforms Serial ×20 and both Mini-swarm variants overall (Table 2). Its final Fix Rate is

Approximately 21% higher than that of the strongest baseline, Mini-swarm + compact.

SMAT's advantage persists at comparable cost.As Figure 4 shows, SMAT achieves a higher Fix

Rate than both Mini-swarm + compact and Serial ×20 at comparable cost, while taking less time

Per repository than the latter (at most 2h vs. 12.1h on average) [18]. SMAT matches Mini-swarm +

Compact (N = 20) at 9.60% with 13.4% lower reported cost and 8.1% fewer reported tokens.

0 50 100 150 200 2500

3

6

9

12

5.38%

11.60%

9.60%

25 50 100 200 400 8000

3

6

9

12

5.38%

11.60%

9.60%

SMAT Union@k Mini-swarm + compact (N=20) Mini-swarm (N=20) Serial ×20

Cumulative cost (USD)

Fix Rate (%)

Tokens processed (millions, log scale)

Figure 4 |SWE-sweep fix rate versus cost and token usage.Blue dots mark SMAT at 30, 60, 90 and 120

Minutes. For Union@ k, we average fix rate, cost and token usage over all

(20

k

)

Subsets of independent runs

(k= 1, . . . ,20). We show only the final results for Serial×20and both 20-agent Mini-swarm variants [18].

3.4 Main Results on Terminal-Bench 4.1

Table 3 |Terminal-Bench 4.1 results.Means and sample SDs over three rounds. Tasks have equal weight.

Metric Independent parallel agents Other decentralized teams SMAT SMAT gain over

Mean@kV ote@kpass@kDeLM Agensh V ote@kpass@k

Avg. Acc. (%)↑57.64±1.4160.12±2.7365.48±1.0352.38±1.0358.93±4.72 68.45±1.03 ↑8.33 ↑2.98

Avg. Cost ($)↓106.12±4.4199.44±7.08138.08±7.19 92.74±2.04 ↓12.6%

SMAT can achieve collective intelligence even on largely sequential tasks.SMAT leads Mean@k

By 10.81 percentage points and V ote@k by 8.33. Even against pass@k, which credits a task if any of

Thekattempts succeeds, SMAT leads by 2.98 percentage points at 12.6% lower cost (Table 3).

Neither fixed-size team reaches pass@k.Agensh and DeLM use two agents on every task, whereas

SMAT lets members adapt their team structure and jointly manage shared context as tasks evolve.

SMAT leads Agensh, the stronger of the two, by 9.52 percentage points at 32.8% lower cost.

7

4 Self-Management in Practice

4.1 Ablation Study

Table 4 |Ablation of self-managing team structure and context.Each cell reports the pass rate (%) and cost

In gray.∆compares adjacent rows.

Method Self-Management Pandoc FFmpeg

Structure Context $187–246 $315–504 $102–132 $242–290 $346–428

AgenshN=32–, 76.54($246)78.81($504)22.62($132)24.73($290)24.96($428)

SMAT w/o Context Mgmt.✓– 78.50($215)81.32($316)37.59($118)45.45($257)47.35($388)

SMAT(full) ✓ ✓ 80.80($187) 84.14($315) 40.61($102) 48.77($242) 51.07($346)

∆from self-managed structure ↑1.96 ↑2.51 ↑14.97 ↑20.72 ↑22.39

∆from self-managed context ↑2.30 ↑2.82 ↑3.02 ↑3.32 ↑3.72

Self-managing team structure sustains progress where fixed teams plateau.On FFmpeg, the

Fixed 32-agent Agensh team gains just 2.34 percentage points from $132 to $428 (Table 4). From

$118 to $388, SMAT w/o Context Mgmt. Climbs 9.76 points, pulling 22.39 points ahead. On Pandoc,

Where the fixed 32-agent team already reaches 78.81%, managing team structure still improves pass

Rates at lower cost in both budget tiers.

Self-managing team context consistently improves performance further.Full SMAT outperforms

SMAT w/o Context Mgmt. At comparable cost across all five comparisons.

4.2 How does SMAT manage team structure?

Teams adapt their size to the changing demands of each task.As Figure 5 shows, peak team size

Ranges from 9 to 31 members, and evolves differently over time. On Ctags, the team grows quickly to

19 within 20 minutes, then declines steadily after minute 60 to 5 as components finish. On FFmpeg,

The team reaches 27 members within 20 minutes and keeps expanding mid-run to 31—for example,

Recruiting a teammate for audio encoding at minute 106—before shrinking near the end. Appendix C

Shows similar adaptation on SWE-sweep and Terminal-Bench.

Organizational responsibility spreads from initial members to new recruits.Both the FFmpeg and

Pandoc teams grow rapidly in the first 30 minutes. As new work emerges, members recruit others and

Retire when their subtasks are complete. On Pandoc, between minutes 30 and 60, one member asks for

Help and recruits a teammate, who offers to take on one part of the work and in turn recruits another to

Handle the rest. Each new member adds to the team's capacity both to do the work and to organize it.

Working On team

0

16

32

Team size over timeMembers

PHP

0 60 120 180

44.5 agent-hours

Pandoc

0 60 120 180

61.3 agent-hours

Ctags

0 60 120 180

33.4 agent-hours

FFmpeg

0 60 120 180

81.3 agent-hours

GROMACS

0 60 120 180

24.4 agent-hours

Time (min)

Team structure snapshots Initial Joined by 30 min Joined later Retired

30 min 60 min 120 min 165 min

FFmpeg

31 total

27 on team 29 on team 31 on team 27 on team

Pandoc

24 total

21 on team 24 on team 22 on team 19 on team

Figure 5 |Teams adapt their size and structure across tasks and as the work unfolds.New members join

With equal authority, adding to the team's capacity to organize itself.

8

## Continuação

4.3 How does SMAT manage team context?

Nearly every member contributes to and draws on shared knowledge.A member's decisions

And progress quickly become shared knowledge: across FFmpeg and Pandoc, teammates retrieved

207 task claims and 132 progress updates within five minutes of posting, flowing in both directions

Between initial members and later recruits (Figure 6). Task claims spread more broadly than other

Updates, as peers check open claims across the team to avoid duplicate work.

Task Claims Progress Updates Both Neither Self

FFmpeg 31 members

1

1

4

4

8

8

12

12

16

16

20

20

24

24

28

28

31

31

Received by (member ID)

Posted by (member ID)

Pandoc 24 members

1

1

4

4

8

8

12

12

16

16

20

20

24

24

Received by (member ID)

Posted by (member ID)

Figure 6 |Shared context propagates rapidly across peers.Columns show who posted a note and rows show

Who retrieved it within five minutes.

Keeping shared context current helps teams stay aligned.SMAT members can revise a claim in

Place when its scope changes or withdraw it when they move on, whereas Agensh leaves the original

Claim searchable, potentially misleading members about task assignments. Although SMAT members

Changed only 2.0–6.7% of shared notes per program—concentrating updates on task claims—they

Never retrieved an outdated claim, compared with 484 such retrievals in Agensh across all five tasks

(Table 5). Up-to-date shared knowledge may help members avoid conflicting changes. SMAT shows

Lower PR conflict rates and shorter mean fix times on four of the five tasks.

Table 5 |SMAT keeps shared knowledge current, with generally lower PR conflict rates.We report the

Share of notes changed after posting, overall and for task claims alone. We count each retrieval of a withdrawn

Or superseded claim. The conflict rate is the share of submitted PRs that encounter an outdated branch head, a

Competing push, or a content conflict. Fix time runs from the first conflict to a successful merge.

Metric PHP Pandoc Ctags FFmpeg GROMACS

SMAT, share of entries changed after posting

All shared notes 4.9% 6.4% 3.6% 6.7% 2.0%

Task claims 7.9% 9.5% 5.0% 4.9% 0.8%

Agensh (N=32)→SMAT

Outdated claim retrievals↓99→039→0232→017→097→0

PR conflict rate↓8.7%→3.6%7.5%→5.5%6.7%→4.3%15.3%→10.9%6.4%→7.9%

Mean fix time↓22.3 s→17.2 s31.3 s→16.5 s21.2 s→12.7 s21.3 s→15.2 s27.7 s→33.2 s

9

5 How Does Self-Management Unlock Collective Intelligence?

5.1 SMAT reorganizes the team as the work unfolds

We examined the execution traces of three teams rebuilding FFmpeg to understand how they responded

To a common challenge. Producing a video with sound under the default settings required both an

MPEG-4 video encoder and an AAC audio encoder. As Figure 7 shows, all three teams identified

Missing encoders, but only SMAT implemented both.

Agensh

Fixed team

Native

Subagents

SMAT

Member Team

“MPEG-4 missing”

No one claimed the task.

Worker

“AAC missing”

Lead

The lead did not assign it.

A1 finds both gaps

Recruits A15

Builds

MPEG-4 video

A17

Builds

AAC audio

Video with sound

Figure 7 |Only SMAT recruited help in time to solve the problem.In Agensh, no one claimed the task even

Though a member reported that MPEG-4 video was missing. In Native Subagents, the lead never assigned the

Task even after a worker reported that AAC audio was missing. In SMAT, the member who spotted both gaps

Promptly recruited two teammates to fill them in parallel.

Spotting a missing dependency is only half the challenge. Fixed-size teams cannot expand when

Everyone is focused on their own tasks, while Native Subagents separates who discovers new work

From who can delegate it, so a busy lead can overlook reported gaps.In SMAT, members who

Spot a gap can immediately recruit teammates to fill it.This also explains how SMAT surpasses

Union@k: Without collaboration, separate attempts cannot build on one another's progress.

5.2 SMAT reshapes the work to fit the team

A self-managing team can change the structure of the work to suit the way it collaborates.One

Developer can add audio formats to media.py one at a time, whereas for a team, everyone editing

The same file turns it into a bottleneck. In a separate FFmpeg run with GPT-6.2 Astra, as the team

Grew, A3 proposed a plugin convention to avoid file collisions and built the shared plugin interface

In Figure 8. Current peers adopted it right away, and 13 members who joined later drew on shared

Context to add 19 audio plugins.

SMAT gives every member agency to manage the team. With a growing, self-managing team in mind,

A3 proactively turned a bottleneck into an opportunity for current and future teammates to contribute

Independently.The work shapes the team, and a self-managing team can in turn reshape the

work.

One at a time media.py + WMA + DSD + Opus + MXF

A3 identifies media.py as the bottleneck The interface enables peers to work in parallel

A3

builds

Shared plugin

interface

A83 wma.py

A92 dsd.py

A95 opus.py

A89 mxfaudio.py

Figure 8 |A3 looked beyond its own task and opened the way for the team to collaborate at scale.

Anticipating that concurrent edits to media.py could collide as the team grew, A3 built a shared plugin interface

So teammates, including those yet to join (A83, A92, A95, and A89 shown here), could add audio formats in

parallel.

10

## 5.3 SMAT escala a capacidade de organizar conforme a equipe cresce

Para testar se a inteligência coletiva de agentes consegue superar, em horas, o que equipes de especialistas humanos desenvolvem ao longo de anos, usamos o SMAT com o GPT-6.3 Astra para construir um solver SMT do zero. Na nossa avaliação local, o solver do SMAT superou os solvers vencedores das equipes humanas nas cinco trilhas do SMT-COMP 2026. O Apêndice D.1 detalha a configuração e os resultados.

Nessa escala, organizar o trabalho ultrapassa qualquer mente única, seja um projetista humano ou um orquestrador central. No SMAT, cada membro tem a mesma autoridade para gerenciar a equipe, então a organização se distribui entre os pares junto com o próprio trabalho.

## Figura 9 | Membros do SMAT organizaram a equipe em paralelo enquanto construíam o solver

- Cabeçalhos do diagrama: Uma nota compartilhada; Quatro pares se organizam enquanto trabalham; O que eles contribuem
- Membro: A1; Ação: publica no quadro compartilhado; Contribuição: veja smt.h para a interface compartilhada do solver
- Membro: A3; Recrutou: A22; Contribuição: integrou as regras de reescrita de A22; simplificou máscaras de bits e fatias
- Membro: A10; Recrutou: A24; Contribuição: construiu um solver geral de quantificadores; respondeu a todas as 3.580 consultas em um único script
- Membro: A5; Recrutou: A25; Contribuição: identificou valores intercambiáveis; resolveu todos os 356 casos, contra 348 antes
- Membro: A4; Recrutou: A26; Contribuição: construiu o solver de aritmética linear; resolveu 15 dos 17 timeouts

## 5.3 SMAT escala a capacidade de organizar conforme a equipe cresce (continuação)

Depois que A1 compartilhou a interface do solver no quadro compartilhado, quatro membros recrutaram cada um um colega dentro da mesma janela de oito segundos. Os oito contribuíram com código que foi integrado ao solver.

Com pares recrutando e se organizando em paralelo (Figura 9), uma equipe que começou com um único agente chegou a 147 membros ativos em menos de 19 minutos. Ao longo da execução, 50 dos 150 membros recrutaram outros, e cada membro contribuiu para o solver. Como todo membro é também um organizador, crescer a equipe amplia a capacidade de organizar junto com o trabalho.

## 6 Trabalhos relacionados

Sistemas multiagente baseados em LLM. Os sistemas multiagente diferem no modo como organizam a equipe. Alguns definem papéis e fluxos de trabalho de antemão [7, 8] ou otimizam a forma como os agentes se comunicam [12]. Outros dependem de um orquestrador para distribuir o trabalho conforme a tarefa se desenrola [13, 14, 15]. No DeLM e no Agensh, os pares coordenam o trabalho entre si, mas dentro de uma equipe predefinida [9, 10]. O SMAT dá aos pares a autoridade para reconfigurar a estrutura da equipe e gerenciar o contexto compartilhado. Todo recruta recebe essa mesma autoridade, então membros que atuam em partes diferentes da tarefa podem organizar a equipe em paralelo.

Deslocando o controle do harness para o modelo. À medida que os modelos ficam mais capazes, predefinições fixas no harness podem limitar o quanto eles se adaptam à tarefa [29]. Trabalhos anteriores dão a modelos individuais controle sobre como agem [30, 31, 32] e sobre o que guardam na própria contexto [33, 21]. No SMAT, os modelos gerenciam coletivamente o tamanho e a estrutura da equipe conforme o trabalho avança. Os modelos também curam o que permanece no quadro compartilhado, ao mesmo tempo que recuperam para seus contextos privados as atualizações relevantes.

Inteligência coletiva em equipes de agentes. Inteligência coletiva exige superar agentes independentes ao mesmo custo [3]. O quanto a colaboração ajuda depende da tarefa e de como a equipe é organizada [34, 11, 6]. He et al. [3] mostram que compartilhar fatos distribuídos entre agentes pode permitir que uma equipe supere o pass@k no mesmo orçamento de tokens. Nós perguntamos se o SMAT supera o pass@k e até o Union@k sem custo maior, e mostramos como a autogestão libera esse resultado.

## 7 Limitações e direções futuras

Medir inteligência coletiva. A maioria dos benchmarks de agentes de hoje foi desenhada para medir inteligência individual. Yet muitas das maiores conquistas da inteligência coletiva humana, de descobertas científicas a projetos de engenharia de larga escala, seriam difíceis de conceber como tarefas para um único indivíduo. Precisamos de benchmarks desenhados especificamente para inteligência coletiva, com problemas mais abertos, que exijam que os agentes descubram como dividir o trabalho, desenvolvam expertises complementares e construam sobre o progresso uns dos outros ao longo do tempo.

Aprender a organizar. O SMAT dá a cada membro a autoridade para organizar a equipe. Quão bem os membros exercem essa autoridade depende do que o modelo por baixo já aprendeu. Quando um membro deve recrutar ajuda e quando deve terminar o trabalho sozinho? A contribuição de um recruta pode beneficiar muitos colegas, inclusive os que ainda vão entrar. Aprender a organizar exige que os modelos julguem suas decisões pelo que a equipe inteira alcança no final.

## Referências

- [1] Anthropic. Formalizing Fermat's Last Theorem, September 4 2026. URL https://www.anthropic.com/research/formalizing-fermats-last-theorem.
- [2] OpenAI. On the Navier–Stokes Millennium Prize Problem, September 8 2026. URL https://openai.com/index/navier-stokes-solution/.
- [3] Lixuan He, Shengqu Cai, Fang Wu, Shikang Zheng, Liwei Jiang, Manling Li, Yi Ma, Li Fei-Fei, Leonidas Guibas, Gordon Wetzstein, Yejin Choi, and Yining Hong. Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems. ArXiv:2611.32606, 2026. URL https://arxiv.org/abs/2611.32606.
- [4] Dat Tran and Douwe Kiela. Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets. ArXiv:2604.02460, 2026. URL https://arxiv.org/abs/2604.02460.
- [5] Hyeong Kyu Choi, Jerry Zhu, and Sharon Li. Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models? In D. Belgrave, C. Zhang, H. Lin, R. Pascanu, P. Koniusz, M. Ghassemi, and N. Chen, editors, Advances in Neural Information Processing Systems, volume 38, Main Conference, pages 101732–101764. Curran Associates, Inc., 2025. Doi: 10.52202/085713-3405. URL https://proceedings.neurips.cc/paper_files/paper/2025/file/934252acd87f254d5d4672fbde283bd2-Paper-Conference.pdf.
- [6] Aneesh Pappu, Mirac Suzgun, Yongchan Kwon, Federico Bianchi, Batu El, Mykel J. Kochenderfer, Hancheng Cao, and James Zou. Self-Organizing Agent Teams Learn to Reason Together. ArXiv:2609.22682, 2026. URL https://arxiv.org/abs/2609.22682.
- [7] Sirui Hong, Xiawu Zheng, Jonathan Chen, Yuheng Cheng, Ceyao Zhang, Zili Wang, Steven Ka Shing Yau, Zijuan Lin, Liyang Zhou, Chenyu Ran, Lingfeng Xiao, and Chenglin Wu. MetaGPT: Meta Programming for Multi-Agent Collaborative Framework. ArXiv:2308.00352v1, 2023. URL https://arxiv.org/abs/2308.00352v1.
- [8] Chen Qian, Wei Liu, Hongzhang Liu, Nuo Chen, Yufan Dang, Jiahao Li, Cheng Yang, Weize Chen, Yusheng Su, Xin Cong, Juyuan Xu, Dahai Li, Zhiyuan Liu, and Maosong Sun. ChatDev: Communicative agents for software development. In Lun-Wei Ku, Andre Martins, and Vivek Srikumar, editors, Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 15174–15186, Bangkok, Thailand, August 2024. Association for Computational Linguistics. Doi: 10.18653/v1/2024.acl-long.810. URL https://aclanthology.org/2024.acl-long.810/.
- [9] Yuzhen Mao, Jerry Gu, Aadi Chauhan, Qizheng Zhang, Hangoo Kang, and Azalia Mirhoseini. Decentralized Multi-Agent Systems with Shared Context. ArXiv:2606.10662, 2026. URL https://arxiv.org/abs/2606.10662.
- [10] Zhihao Zhan, Ting Song, Li Dong, Shaohan Huang, Jianxun Lian, Yan Xia, and Furu Wei. Agensh: Scaling Organizational Intelligence to 1,024 Agents. ArXiv preprint arXiv:2609.26781, 2026. URL https://arxiv.org/abs/2609.26781.
- [11] Junlin Wang, Haozhe Chen, Ang Li, Rahul Chalamala, and Zhuang Liu. Test-Time Compute Scales Better with Parallel Agent Teams. ArXiv:2611.09798, 2026. URL https://arxiv.org/abs/2611.09798.
- [12] Mingchen Zhuge, Wenyi Wang, Louis Kirsch, Francesco Faccio, Dmitrii Khizbullin, and Jürgen Schmidhuber. GPTSwarm: Language agents as optimizable graphs. In Ruslan Salakhutdinov, Zico Kolter, Katherine Heller, Adrian Weller, Nuria Oliver, Jonathan Scarlett, and Felix Berkenkamp, editors, Proceedings of the 41st International Conference on Machine Learning, volume 235 of Proceedings of Machine Learning Research, pages 62743–62767. PMLR, 21–27 Jul 2024. URL https://proceedings.mlr.press/v235/zhuge24a.html.
- [13] Adam Fourney, Gagan Bansal, Hussein Mozannar, Cheng Tan, Eduardo Salinas, Erkang (Eric) Zhu, Friederike Niedtner, Grace Proebsting, Griffin Bassman, Jack Gerrits, Jacob Alber, Peter Chang, Ricky Loynd, Robert West, Victor Dibia, Ahmed Awadallah, Ece Kamar, Rafah Hosn, and Saleema Amershi. Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks. ArXiv:2411.04468, 2024. URL https://arxiv.org/abs/2411.04468.
- [14] Zewen Chi, Li Dong, Qingxiu Dong, Yaru Hao, Xun Wu, Shaohan Huang, and Furu Wei. The Era of Agentic Organization: Learning to Organize with Language Models. ArXiv:2510.26658, 2025. URL https://arxiv.org/abs/2510.26658.
- [15] Kimi Team. Kimi K2.5: Visual Agentic Intelligence. ArXiv:2602.02276, 2026. URL https://arxiv.org/abs/2602.02276.
- [16] John Yang, Kilian Lieret, Jeffrey Ma, Parth Thakkar, Dmitrii Pedchenko, Sten Sootla, Emily McMilin, Pengcheng Yin, Rui Hou, Gabriel Synnaeve, Diyi Yang, and Ofir Press. ProgramBench: Can Language Models Rebuild Programs From Scratch? ArXiv:2605.03546, 2026. URL https://arxiv.org/abs/2605.03546.
- [17] Kilian Lieret, Jeffrey Jian Ma, Rahul Kindi, Yuxiang Wei, Jeremy Ma, Sten Sootla, Parth Thakkar, Chao Beyond Zhou, Pengcheng Yin, Rui Hou, Ofir Press, and John Yang. SWE-sweep: Can Agents Autonomously Find and Fix Bugs? ArXiv:2611.35250, 2026. URL https://arxiv.org/abs/2611.35250.
- [18] Jeremy Ma, Kilian Lieret, John Yang, and Ofir Press. Do multi-agent systems get higher scores on SWE-sweep?, 2026. URL https://swesweep.com/multi-agent/.
- [19] Mike A. Merrill, Alexander G. Shaw, Nicholas Carlini, Boxuan Li, Harsh Raj, Ivan Bercovich, Lin Shi, Jeong Yeon Shin, Thomas Walshe, E. Kelly Buchanan, Junhong Shen, Guanghao Ye, Haowei Lin, Jason Poulos, Maoyu Wang, Marianna Nezhurina, Jenia Jitsev, Di Lu, Orfeas Menis Mastromichalakis, Zhiwei Xu, Zizhao Chen, Yue Liu, Robert Zhang, Leon Liangyu Chen, Anurag Kashyap, Jan-Lucas Uslu, Jeffrey Li, Jianbo Wu, Minghao Yan, Song Bian, Vedang Sharma, Ke Sun, Steven Dillmann, Akshay Anand, Andrew Lanpouthakoun, Bardia Koopah, Changran Hu, Etash Guha, Gabriel H. S. Dreiman, Jiacheng Zhu, Karl Krauth, Li Zhong, Niklas Muennighoff, Robert Amanfu, Shangyin Tan, Shreyas Pimpalgaonkar, Tushar Aggarwal, Xiangning Lin, Xin Lan, Xuandong Zhao, Yiqing Liang, Yuanli Wang, Zilong Wang, Changzhi Zhou, David Heineman, Hange Liu, Harsh Trivedi, John Yang, Junhong Lin, Manish Shetty, Michael Yang, Nabil Omi, Negin Raoof, Shanda Li, Terry Yue Zhuo, Wuwei Lin, Yiwei Dai, Yuxin Wang, Wenhao Chai, Shang Zhou, Dariush Wahdany, Ziyu She, Jiaming Hu, Zhikang Dong, Yuxuan Zhu, Sasha Cui, Ahson Saiyed, Arinbjörn Kolbeinsson, Jesse Hu, Christopher Michael Rytting, Ryan Marten, Yixin Wang, Alex Dimakis, Andy Konwinski, and Ludwig Schmidt. Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces. ArXiv:2601.11868, 2026. URL https://arxiv.org/abs/2601.11868.

## Referências (continuação)

- [20] Ryan Marten, Alex Shaw, Ivan Bercovich, Benedikt Droste, Tommaso Cerruti, Steven Dillmann, Ruiyang Wang, Dariush Wahdany, Allen Hart, Karl Krauth, ScaleAI, Snorkel AI, Turing, gNucleus AI, Boolean AI, Nicholas Carlini, Shengrui Lyu, Anjiang Wei, Arpandeep Khatua, Björn Plüster, Chaitanya Dwivedi, Christine Sutcliffe, Yuming, David Tivris, Di Wang, Hui Wen Goh, Hanwen Xing, Haowei Lin, Irakli Salia, Jaejung Seol, Jiajun Bao, Jialin Ouyang, Junha Park, Liam Walsh, Luyang Kong, Maksim Ivanov, Malte Ubl, Mikhail Liamets, Orfeas Menis, Piotr Migdal, Qingquan Bao, Raj Movva, Roey Ben Chaim, Namburi Srinath, Sergey Bogdanik, Shubham Yadav, Stephen Benjamin, Tony Kung, Walker Hughes, Xin Lan, Himanshu Gupta, Swaroop Mishra, Chenguang Wang, Hao He, Jianhong Tu, Kyle Montgomery, Zengji Tu, Atharva Naik, David Mortensen, Ivan Zhang, Yash Mathur, Emmy Liu, Karanpartap Singh, Michael Yu, Steven Feng, Varun Gangal, Zhuofu Tao, Sherry Ruan, Jonas Mueller, Joan Cabezas, Justin Bauer, Kevin Xiang Li, Robert Zhang, Aaron Feller, Alec Madayan, Leon Chen, Ben Feuer, Xiangyi Li, Boxuan Li, Harsh Raj, Samuel Galler, Lin Shi, Ivgeni Segal, Kelly Buchanan, Shreyas P., Rishi Desai, Aaron Schneider, Chris Settles, Xiangning Lin, Marianna Nezhurina, Andrew Wang, Michał Kowalczyk, Jin-Xiang Zhao, Sanyam Satia, Jessie Hu, Sherif Atef, Kobe Chen, Sam Vance, Gian Segato, Jenia Jitsev, Alex Dimakis, Mike Merrill, Andy Konwinski, and Ludwig Schmidt. Terminal-Bench. Software, versão v4.1.0, GitHub, novembro de 2026. URL https://doi.org/10.5281/zenodo.23931164.
- [21] Rulin Shao, Shannon Zejiang Shen, Junjie Oscar Yin, Yuetai Li, Minheng Wang, Hamish Ivison, Radha Poovendran, Nathan Lambert, Teng Xiao, Mike Lewis, Wen tau Yih, Luke Zettlemoyer, and Pang Wei Koh. Context Language Models. ArXiv:2609.37725, 2026. URL https://arxiv.org/abs/2609.37725.
- [22] FFmpeg Developers. FFmpeg source repository. Repositório no GitHub, https://github.com/FFmpeg/FFmpeg/tree/360a4025fb2582d52d871ea2129d6b659598bb49, 2026. Commit 360a402; acesso em 2026-09-22.
- [23] The PHP Group. PHP source repository. Repositório no GitHub, https://github.com/php/php-src/tree/c8912639008a89a195a258fc8cb924b5763c6766, 2026. Commit c891263; acesso em 2026-09-22.
- [24] GROMACS Development Team. GROMACS source repository. Repositório no GitHub, https://github.com/gromacs/gromacs/tree/665ea4ca703128d057f978d9d2f99871aa816618, 2026. Commit 665ea4c; acesso em 2026-09-22.
- [25] Pandoc Contributors. Pandoc source repository. Repositório no GitHub, https://github.com/jgm/pandoc/tree/5caad90fc44669ced0abdd7a890108a995689a90, 2026. Commit 5caad90; acesso em 2026-09-22.
- [26] Universal Ctags Developers. Universal Ctags source repository. Repositório no GitHub, https://github.com/universal-ctags/ctags/tree/243595eebc1178ac04695524ee5f8356cc28d480, 2026. Commit 243595e; acesso em 2026-09-22.
- [27] GitHub. Delegating and parallelizing work with agents. GitHub Docs, GitHub Copilot CLI, 2026. Acesso em 2026-12-15.
- [28] John Yang, Carlos E. Jimenez, Alexander Wettig, Kilian Lieret, Shunyu Yao, Karthik R. Narasimhan, and Ofir Press. SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering. Em Advances in Neural Information Processing Systems, 2024. URL https://arxiv.org/abs/2405.15793.
- [29] Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Zhaoxin Luo, Ji Li, Rao Fu, Carlos Castro, Shengyu Fu, Bohan Zhuang, Jihua Zhu, and Chong Luo. Freehand: The bitter lesson comes to agent harnesses. ArXiv preprint arXiv:2612.02442, 2026.
- [30] Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, and Yuan Cao. ReAct: Synergizing Reasoning and Acting in Language Models. Em International Conference on Learning Representations, 2023. URL https://openreview.net/forum?id=WE_vluYUL-X.
- [31] Timo Schick, Jane Dwivedi-Yu, Roberto Dessì, Roberta Raileanu, Maria Lomeli, Luke Zettlemoyer, Nicola Cancedda, and Thomas Scialom. Toolformer: Language Models Can Teach Themselves to Use Tools. ArXiv:2302.04761, 2023. URL https://arxiv.org/abs/2302.04761.
- [32] Xingyao Wang, Yangyi Chen, Lifan Yuan, Yizhe Zhang, Yunzhu Li, Hao Peng, and Heng Ji. Executable Code Actions Elicit Better LLM Agents. ArXiv:2402.01030, 2024. URL https://arxiv.org/abs/2402.01030.
- [33] Charles Packer, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica, and Joseph E. Gonzalez. MemGPT: Towards LLMs as Operating Systems. ArXiv:2310.08560, 2023. URL https://arxiv.org/abs/2310.08560.
- [34] Yubin Kim, Ken Gu, Chanwoo Park, Chunjong Park, Samuel Schmidgall, A. Ali Heydari, Yao Yan, Zhihan Zhang, Yuchen Zhuang, Mark Malhotra, Paul Pu Liang, Hae Won Park, Yuzhe Yang, Xuhai Xu, Yilun Du, Shwetak Patel, Tim Althoff, Daniel McDuff, and Xin Liu. Towards a Science of Scaling Agent Systems. ArXiv:2512.08296v1, 2025. URL https://arxiv.org/abs/2512.08296v1.
- [35] Dominik Winterer, Martin Jonáš, and Tomáš Kolárik. 21st International Satisfiability Modulo Theories Competition (SMT-COMP 2026): Rules and Procedures, 2026. URL https://smt-comp.github.io/2026/rules.pdf.

## A Implementação e os Detalhes da Avaliação

## A.1 Harness dos agentes e limites de recursos

Harness do time e workspaces. Nossa implementação do SMAT é construída sobre o harness Agensh [10], reaproveitando sua infraestrutura de quadro compartilhado (shared board) e de mensagens diretas. No ProgramBench, mantemos o workspace isolado de cada membro, como no Agensh. Para o SWE-sweep e o Terminal-Bench 4.1, implementamos um workspace compartilhado para cada time.

Copilot CLI. Usamos o GitHub Copilot CLI v1.0.70 no ProgramBench e o v1.0.114 no Terminal-Bench 4.1. Ambos usam a janela de contexto nativa do Copilot, de 272 mil tokens, com compactação automática em 80% da capacidade. Desativamos os subagentes nativos no SMAT e os ativamos na baseline Native Subagents.

SWE-sweep. Usamos o mini-swe-agent v2.4.6 e seguimos a política de compactação de contexto do estudo multiagente do SWE-sweep [18]. Quando o contexto de um agente passa de 100 mil tokens, ele resume seu histórico e continua a partir desse resumo.

## Configurações para replicação

O harness impõe os limites abaixo, que incluem os membros já aposentados. Dentro desses limites, os próprios membros decidem como dividir o trabalho e quando recrutar ajuda.

- Benchmark: ProgramBench; Tamanho inicial do time: 4; Limite cumulativo: 100
- Benchmark: SWE-sweep; Tamanho inicial do time: 2; Limite cumulativo: 32
- Benchmark: Terminal-Bench 4.1; Tamanho inicial do time: 1; Limite cumulativo: 4

## A.2 Operações disponíveis para todos os membros

## Estrutura do time

Todo membro tem a mesma autoridade para recrutar companheiros de time. Qualquer membro ativo também pode acordar um membro que está em espera. Cada membro decide por si só quando esperar ou quando se aposentar (Tabela 6).

Tabela 6 | Managing team structure. O recrutador precisa fornecer uma nota de passagem (handoff note) e escolher se o novo membro herda o histórico de conversa do recrutador ou se começa do zero.

- Ação: Recruit; Situação de exemplo: um membro precisa de ajuda; Efeito: um novo colega entra com a mesma autoridade
- Ação: Wait; Situação de exemplo: uma feature ainda não está pronta para ser testada; Efeito: o membro pausa por um tempo definido, a menos que seja acordado antes
- Ação: Wake; Situação de exemplo: a feature está pronta para ser testada; Efeito: o membro que estava em espera retoma com seu contexto intacto
- Ação: Retire; Situação de exemplo: um membro terminou seu trabalho; Efeito: ele sai de forma permanente e libera suas claims abertas

## Contexto compartilhado

A Tabela 7 mostra como os membros mantêm o conhecimento compartilhado atualizado. Quando dois membros dividem uma tarefa, qualquer um deles pode atualizar a claim, para que novos membros vejam quem está fazendo o quê.

Tabela 7 | Managing shared context. Qualquer membro pode manter uma nota atualizada, mesmo depois que o autor dela se aposenta.

- Ação: Post; Situação de exemplo: um membro encontra um teste que falha; Efeito: os companheiros de time encontram a falha no quadro
- Ação: Search; Situação de exemplo: um novo membro procura a causa; Efeito: ele encontra as notas relevantes por palavra-chave ou por tipo
- Ação: Edit; Situação de exemplo: um companheiro de time descobre a causa; Efeito: quem lê depois vê a causa na nota original
- Ação: Delete; Situação de exemplo: o relatório de falha era duplicado; Efeito: o duplicado deixa de aparecer nas buscas

## A.3 Seleção de tarefas no Terminal-Bench 4.1

Avaliamos 56 das 66 tarefas do Terminal-Bench 4.1. A Tabela 8 lista as dez exclusões. Explicamos abaixo as duas tarefas em disputa.

## Referência ambígua de ângulo no FreeCAD

A tarefa não especifica se o tip_line_angle deve ser medido a partir da perna externa ou a partir de sua normal. As duas convenções dão a mesma geometria no ângulo inicial de 45° e geometrias diferentes depois da edição solicitada.

## Tabela 8 | Tarefas excluídas do Terminal-Bench 4.1, por motivo

Dez tarefas ficaram fora do Terminal-Bench 4.1. Cada uma saiu por um destes motivos.

- Motivo da exclusão: GPU required; Quantidade: 3; ID da tarefa: 3fp8-rmsnorm-gemm, jax-speedrun-gpu, math-eval-grader
- Motivo da exclusão: Separate safety review required; Quantidade: 4; ID da tarefa: atrx-vep-crispr, formal-crypto, kv-live-surgery, uefi-bootkit
- Motivo da exclusão: Bug in the downloaded version; Quantidade: 1; ID da tarefa: cumulative-layout-shift
- Motivo da exclusão: Disputed specification or grading; Quantidade: 2; ID da tarefa: freecad-spring-clip#2306, photonic-waveguide-routing#2985
- Motivo da exclusão: Total; Quantidade: 10

## Folga perto dos cantos dos obstáculos no Photonic

A tarefa pede uma distância euclidiana mínima em relação a cada obstáculo. O verificador faz outra coisa: expande o retângulo envolvente do obstáculo nos dois eixos. Perto de um canto, ele pode rejeitar uma rota que satisfaz a exigência de distância escrita no enunciado.

## B | Resultados do ProgramBench em detalhe

## B.1 | Progresso ao longo do tempo

## Figura 10 | Taxa de aprovação do ProgramBench em função do tempo

Para SMAT e Agensh (N = 4, 16, 32), a curva marca a taxa de aprovação em todos os pontos de checagem de 15 minutos disponíveis. A faixa sombreada comprime as horas 3 a 24.

- Painéis: PHP, Pandoc, Ctags, FFmpeg, GROMACS, Average
- Séries da legenda: SMAT, Agensh N=32, Agensh N=16, Agensh N=4, Native Subagents (24 h), Single Agent (24 h)
- Eixo horizontal: Time (hours), marcas 0, 1, 2, 3, 12, 240
- Eixo vertical: Pass rate (%), marcas 25, 50, 75, 100 para três painéis; 15, 30, 45, 60 para dois painéis; 20, 40, 60, 80 para um painel

## Tabela 9 | Depois de 75 minutos, o SMAT supera as duas referências de 24 horas nos cinco programas, com custo total menor

Os custos por programa aparecem em cinza, ao lado de cada taxa de aprovação.

- Método: Single Agent; Tempo: 24 h; PHP: 49.57 ($204); Pandoc: 73.76 ($201); Ctags: 79.05 ($230); FFmpeg: 15.82 ($154); GROMACS: 40.11 ($239); Avg.: 51.66; Overall Cost ($): 1,029
- Método: Native Subagents; Tempo: 24 h; PHP: 51.42 ($254); Pandoc: 78.04 ($252); Ctags: 79.23 ($312); FFmpeg: 32.03 ($197); GROMACS: 38.49 ($353); Avg.: 55.84; Overall Cost ($): 1,368
- Método: SMAT; Tempo: 75 min; PHP: 84.20 ($174); Pandoc: 79.84 ($150); Ctags: 85.65 ($180); FFmpeg: 48.67 ($193); GROMACS: 40.52 ($69); Avg.: 67.78; Overall Cost ($): 765

## B.2 | O que limitou o progresso no GROMACS?

Os testes escondidos exigiam que o programa lesse arquivos de entrada de versões antigas do GROMACS, as versões de TPR 129 e 110. A descrição da tarefa não citava nenhuma das duas, e o programa de referência gerava apenas arquivos da versão 138.

A ausência de suporte a essas duas versões mais antigas respondeu por 526 das 631 falhas do SMAT, ou 83.4% do total (Tabela 10).

## Tabela 10 | O SMAT implementou dois comandos ausentes (chi e dssp), mas não passou em nenhum teste adicional

Nos 25 testes afetados, o arquivo de entrada reprovava na checagem de versão antes que qualquer um dos dois comandos pudesse rodar.

- Resultado do teste: Command not implemented; Minuto 150: 25; Minuto 165: 0
- Resultado do teste: Unsupported input version; Minuto 150: 501; Minuto 165: 526
- Resultado do teste: Other failures; Minuto 150: 105; Minuto 165: 105
- Resultado do teste: Tests passed; Minuto 150: 603; Minuto 165: 603

## C | Dinâmica do tamanho da equipe

Nas Figuras 5 e 11 a 13, a linha tracejada conta todo mundo que está na equipe, inclusive quem pausou o trabalho. A área sombreada mostra quantos estão de fato trabalhando.

Um membro é contado como trabalhando durante um turno ou uma chamada de ferramenta no ProgramBench e no Terminal-Bench, ou durante um passo do mini-swe-agent no SWE-sweep. Isso inclui o tempo gasto esperando a resposta do modelo e das ferramentas.

As duas contagens são tiradas como média ao longo do tempo dentro de cada intervalo.

## C.1 | Como o tamanho da equipe muda no ProgramBench e no SWE-sweep?

ProgramBench. A Figura 5 mostra as cinco execuções. O tamanho da equipe é médio ao longo do tempo para cada programa e depois médio entre os cinco programas, é daí que saem os 16.5 membros citados na Seção 3.2. Multiplicando a média de membros trabalhando por três horas, chega-se aos agent-hours indicados acima de cada curva.

## Figura 11 | Tamanho da equipe e trabalho concorrente no SWE-sweep

Cada passo é uma média de um minuto. A área sombreada dá o total de agent-hours trabalhados em cada repositório.

- Título do gráfico: Team size over time; Legenda: Working (área sombreada), On team (linha tracejada)
- Eixo vertical: Members, marcas 0, 6, 12
- Eixo horizontal: Time (min), marcas 0, 60, 120
- Repositórios identificados nos painéis: Pandas, Nim, Symfony, Rails
- Agent-hours acima das curvas, na ordem de leitura: 9.3, 13.2, 10.3, 18.5, 16.4

## C.1 | Como o tamanho da equipe muda no ProgramBench e no SWE-sweep? (continuação)

SWE-sweep. Equipes de tamanho parecido podem esconder níveis bem diferentes de atividade (Figura 11). Nos 30 minutos finais, a equipe do pandas teve média de 6.83 membros e a do Nim, 6.75. Mas a média de membros trabalhando foi 6.35 no pandas e só 3.71 no Nim.

## C.2 | Como o tamanho da equipe muda no Terminal-Bench?

As Figuras 12 e 13 mostram como o tamanho da equipe do SMAT mudou em cada uma das 56 tarefas de uma das três rodadas de avaliação. Abaixo de cada painel estão a duração, em minutos, e a média de agentes trabalhando.

## Figura 12 | Tamanho das equipes no Terminal-Bench, A–L

A linha tracejada conta todos os membros da equipe, inclusive os que estão esperando. A área sombreada mostra quantos estavam trabalhando.

Eixo vertical de cada painel: 0, 2, 4 membros.

- Tarefa: Batched-eval-parity; Duração: 5.8 min; Média de agentes trabalhando: 1.97
- Tarefa: Biped-contact-dynamics; Duração: 10.6 min; Média de agentes trabalhando: 2.52
- Tarefa: Bun-sourcemap-leak; Duração: 7.2 min; Média de agentes trabalhando: 1.32
- Tarefa: Cad-model; Duração: 9.6 min; Média de agentes trabalhando: 1.86
- Tarefa: Cargo-flight-dispatch; Duração: 4.2 min; Média de agentes trabalhando: 1.56
- Tarefa: Coq-block-bound; Duração: 6.2 min; Média de agentes trabalhando: 1.32
- Tarefa: Ctr-optimization; Duração: 294.8 min; Média de agentes trabalhando: 0.12
- Tarefa: Data-anonymization; Duração: 13.8 min; Média de agentes trabalhando: 1.73
- Tarefa: Distributed-dedup; Duração: 20.2 min; Média de agentes trabalhando: 1.45
- Tarefa: Embedding-drift-monitor; Duração: 11.3 min; Média de agentes trabalhando: 1.91
- Tarefa: Fin-saccr-rwa; Duração: 11.9 min; Média de agentes trabalhando: 1.41
- Tarefa: Foodstuff-beta-activity; Duração: 5.5 min; Média de agentes trabalhando: 1.72
- Tarefa: Freecad-impeller; Duração: 10.5 min; Média de agentes trabalhando: 1.50
- Tarefa: Freecad-platform-drawing; Duração: 14.6 min; Média de agentes trabalhando: 1.58
- Tarefa: Freight-dispatch-shift; Duração: 10.6 min; Média de agentes trabalhando: 2.25
- Tarefa: Glycan-ms2-elucidation; Duração: 7.0 min; Média de agentes trabalhando: 1.61
- Tarefa: Gsea-proteomics; Duração: 4.6 min; Média de agentes trabalhando: 1.43
- Tarefa: Heat-pump-warranty; Duração: 4.4 min; Média de agentes trabalhando: 1.81
- Tarefa: Hof-topology-interpenetration; Duração: 5.6 min; Média de agentes trabalhando: 2.23
- Tarefa: Html-js-filter; Duração: 21.4 min; Média de agentes trabalhando: 1.08
- Tarefa: Interleaved-vigenere; Duração: 11.3 min; Média de agentes trabalhando: 1.56
- Tarefa: Intrastat-meldung; Duração: 13.1 min; Média de agentes trabalhando: 1.39
- Tarefa: Ks-solver-cpp; Duração: 22.9 min; Média de agentes trabalhando: 2.50
- Tarefa: Lake-temp-glm; Duração: 9.6 min; Média de agentes trabalhando: 1.66
- Tarefa: Layout-config-recreation; Duração: 22.7 min; Média de agentes trabalhando: 3.32
- Tarefa: Layout-config-recreation2; Duração: 7.0 min; Média de agentes trabalhando: 2.11
- Tarefa: Legacy-utility-triage; Duração: 21.4 min; Média de agentes trabalhando: 1.09
- Tarefa: Live-database-cutover; Duração: 75.2 min; Média de agentes trabalhando: 1.04

## Figura 13 | Tamanho das equipes no Terminal-Bench, M–Z

Como na Figura 12, cada painel cobre uma execução. Eixo vertical de cada painel: 0, 2, 4 membros.

- Tarefa: Medical-claims-processing; Duração: 7.7 min; Média de agentes trabalhando: 2.37
- Tarefa: Mp-checkpoint-consolidation; Duração: 10.6 min; Média de agentes trabalhando: 1.91
- Tarefa: Music-harmony; Duração: 10.1 min; Média de agentes trabalhando: 1.10
- Tarefa: Mvcc-lsm-compaction; Duração: 3.7 min; Média de agentes trabalhando: 0.99
- Tarefa: Nextjs-performance; Duração: 8.1 min; Média de agentes trabalhando: 2.38
- Tarefa: Ontology-kg-querying; Duração: 18.2 min; Média de agentes trabalhando: 1.21
- Tarefa: Payments-pipeline-fix; Duração: 12.8 min; Média de agentes trabalhando: 1.16
- Tarefa: Pretrain-shard-corruption; Duração: 8.7 min; Média de agentes trabalhando: 1.44
- Tarefa: Production-planning; Duração: 9.8 min; Média de agentes trabalhando: 1.71
- Tarefa: Protein-autointerp-disulfide; Duração: 21.0 min; Média de agentes trabalhando: 2.10
- Tarefa: React-lead-form; Duração: 7.3 min; Média de agentes trabalhando: 2.78
- Tarefa: Retro-console-soc; Duração: 14.0 min; Média de agentes trabalhando: 2.23
- Tarefa: Risk-scorer-replay; Duração: 9.1 min; Média de agentes trabalhando: 2.17
- Tarefa: Roy-polymorph-cn; Duração: 2.4 min; Média de agentes trabalhando: 1.43
- Tarefa: Rs-archive-clone; Duração: 15.2 min; Média de agentes trabalhando: 2.62
- Tarefa: Satb-audio-transcription; Duração: 7.5 min; Média de agentes trabalhando: 1.73
- Tarefa: Session-window-debug; Duração: 5.6 min; Média de agentes trabalhando: 1.31
- Tarefa: Sglang-qwen-burst; Duração: 14.6 min; Média de agentes trabalhando: 1.39
- Tarefa: Shadow-relay; Duração: 3.5 min; Média de agentes trabalhando: 1.59
- Tarefa: Sound-change-cascade; Duração: 5.1 min; Média de agentes trabalhando: 1.88
- Tarefa: Takens-embedding-lean; Duração: 15.2 min; Média de agentes trabalhando: 2.90
- Tarefa: Telecom-entity-resolution; Duração: 19.5 min; Média de agentes trabalhando: 2.61
- Tarefa: Vba-userform-port; Duração: 13.2 min; Média de agentes trabalhando: 2.48
- Tarefa: Vf2-speedup-networkx; Duração: 14.4 min; Média de agentes trabalhando: 2.25
- Tarefa: Vllm-deepseek-streaming; Duração: 11.6 min; Média de agentes trabalhando: 1.94
- Tarefa: Vpp-loss-divergence; Duração: 9.4 min; Média de agentes trabalhando: 1.70
- Tarefa: Wal-recovery-ordering; Duração: 6.8 min; Média de agentes trabalhando: 1.24
- Tarefa: Wdm-design; Duração: 76.5 min; Média de agentes trabalhando: 0.27

## Continuação

D Building an SMT Solver from Scratch

D.1 Experimental Setup and Results

Building the solver.We ran GPT-6.3 Astra through the GitHub Copilot CLI with high reasoning

Effort. For the SMT Solver Challenge, we asked SMAT to build a single solver for all five tracks of

SMT-COMP 2026. The team in Figure 1 started with one agent and an empty repository. Members

Could consult public problems and documentation offline. They had no access to the list of problems

Selected for scoring, reference solvers or their source code.

We encouraged members to recruit help and set no target team size. We allowed up to 512 members

In total, with at most 256 active at the same time. The team had a shared three-hour deadline from the

Start. The run cost USD 4,595.80 at list prices.

Local evaluation.We compared SMAT's solver with the winner of each track in the Best Overall

Rankings (Parallel Performance column). Bitwuzllob won the Parallel track and cvc5 won the other

Four. We could not reproduce the competition's hardware and time limits. We therefore ran SMAT's

Solver and the winning submissions on our machine with identical inputs, resource limits and checkers.

We removed answer labels and renamed symbols before each run. We scored Single Query and

Parallel using the competition's recorded answers, including those inferred during the event. We

Summed the weighted scores across divisions within each track, following the official Best Overall

rules [35].

Hardware.Our machine had two AMD EPYC 7662 processors (128 physical cores in total) and

512 GiB of DDR4-3200 memory. We limited each evaluation batch to 112 physical cores and 380 GiB

Of memory with swap disabled.

Per-input limits.On four tracks, each solver could use four logical CPUs (one on each of four

Physical cores) and 30.72 GB of memory per input. On the Parallel track, each solver could use 16

Physical cores and 64 GiB per input. The 10-second limit per input included startup and covered the

Entire script on the Incremental track. Each certificate checker had a separate 30-second limit.

Correctness.Across all 103,768 inputs, our evaluation detected no incorrect answers or invalid

Certificates from SMAT's solver. Independent checkers validated 24,132 unsat cores and 18,627

Models. Only validated certificates earned credit.

Table 11 |SMT-COMP 2026 track scores.On the left, both solvers ran on our machine under identical

Conditions. On the right, we compare SMAT's local scores with the published winning scores. Bitwuzllob

Entered only the bit-vector division of Parallel. We scored SMAT on those 52 inputs (left) and on all 400 inputs

Across six divisions (right).

Our machine (10 s) Official winner vs. Local SMAT

Track Solver Inputs Winner SMAT Winner (1,200 s) SMAT (10 s)

Single Query cvc5 45,821 26.193348.937240.373148.9372

Unsat Core cvc5 27,728 15.572750.460026.303450.4600

Model Validation cvc5 19,094 21.796036.617628.262736.6176

Parallel Bitwuzllob 52 / 400 0.00060.60990.64983.3707

Incremental cvc5 10,725 10.832617.1723 40.380817.1723

In our local evaluation, a single SMAT solver outscored the SMT-COMP 2026 winners on all

Five tracks(Table 11). Across 69 shared divisions, SMAT won 65, tied four and lost none.

SMAT's local scores also exceeded four of the five published winning scores. The exception was

Incremental, where the competition allowed up to 1,200 seconds per script compared with 10 seconds

On our machine. Only the lead over the published Single Query score depended on counting inferred

answers.

19

D.2 How the Team Evolved

One-third of the team members recruited others.The team grew from one agent to 150 members

(Figure 14). A1 recruited 14 teammates to work on different parts of the solver. Another 49 members

Recruited the remaining 135.

Work area

Core & incremental (15) SAT & bit vectors (26) Arithmetic (34) Strings & regex (10)

Equality & data types (24) Quantifiers (34) Tests & validation (7)

Build

System Strings Bit vectors Quantifiers Parallel Unsatcores Simplification

Single Query

tests

Boolean

Solving Arithmetic Equality &data types Modelvalidation Sortinference Incremental

A1

Figure 14 |Overview of the SMT solver team structure.Lines show who recruited whom. Each branch label

Shows the task A1 described in its handoff note to the first member of that branch. Colors show each member's

Main area of work, based on merged pull requests (PRs). Numbers in parentheses count members in each area.

Members could take on work in another branch.

A100 recruited A144 to test the quantifier solver. After merging its tests, A144 found three unanswered

Queries in a public script and offered to help A14 in the data types branch. A14 invited A144 to edit

The incremental solver directly. With A144's change, the solver answered all 621 labeled queries

Across 139 public test scripts correctly.

The number of active members peaked at 147 after 18 minutes and 13 seconds (Figure 1). By the

End of the first hour, 93 members had retired. Their PRs still accounted for 47.1% of the final solver:

58,820 of 124,998 lines of source code, including comments and blank lines.

At minute 90, 11 of the 26 members still on the team were waiting. One of them, A67, returned three

Minutes later and contributed four of the final 49 merged PRs. Another, A28, returned at minute 170

And used the shared board to verify that its clean build matched those of A1 and A45 byte for byte.

D.3 Collaboration Across Time

Two members collaborated without ever being active at the same time.A34 built a finite model

Finder and told A5 that formulas involving data types such as lists remained out of reach. Less than

Two minutes after A34 retired, A5 recruited A150 to work on recursive functions over these data

Types (Figure 15). While testing other data types, A150 discovered a way to reuse A34's code.

20

On a public test about a stream processor, the solver returned unknown with a ten-second limit. The

Input described records, which A34's search procedure could not handle directly. A150 read the code

And translated the rules for records into equations that the procedure already understood. For example,

Taking a record apart and rebuilding it from its fields must give back the same record. A150's new

Module passed the translated problem to A34's procedure.

With this change, the solver correctly answered sat on the same test in 0.033 seconds under a

One-second limit. A150 set both time limits, using the shorter one for a quick regression test on two

Cases. The team merged the change just before the end of the first hour. This was a development test,

Separate from the scores in Table 11.

Member ID On team Waiting After return PR after return

0

0

30

30

60

60

90

90

120

120

150

150

180

180

Time (min)

1

5

10

20

28

34 A34 builds a finite model finder

40

50

60

67

80

90

100

110

120

130

140

150 A150 reuses it to solve a new test case

Figure 15 |Life cycle for all members in the team.Each row follows one member from entry to retirement or

The deadline. The arrows in the top four rows show when A10 recruited A34 and when A5 recruited A150. The

Shaded gap separates A34's retirement from A150's arrival.

21
