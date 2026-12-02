# Pare de usar prompt único na IA (O método que faz ela corrigir os próprios erros)

_2026-12-02 · reportagem_

Esta apostila explica por que um prompt único costuma entregar um resultado que parece bom por fora e falha por dentro. Mostra a diferença entre loop, grafo e cascata de delegação, e o que muda quando a etapa de verificação é separada da execução. Ao final, você saberá escrever critérios de aceite, separar quem faz de quem revisa e fazer o ciclo voltar até a entrega passar. Também verá o que as demonstrações mostram e o que ainda não dá para afirmar com segurança.

## O contexto

Muita gente usa a IA do mesmo jeito: digita um prompt, aperta enter e aceita a primeira resposta. Isso funciona para perguntas simples, mas a barreira de entrada é baixa, e quem fica só nisso não chega às metodologias que tornam o resultado mais confiável em trabalhos maiores, como relatórios, sites e aplicativos.

Nesta apostila, a comparação parte de um prompt base e de três formas de organizar o trabalho: o prompt único, o loop e o grafo. Também aparecem a cascata de delegação, usada em estruturas com vários agentes, e o Maestro Mode, uma versão do método de loops que a comunidade Maestros da IA aplica na construção de sistemas.

## O prompt único e onde ele falha

Prompt único é o pedido feito de uma vez, com uma resposta que é aceita como pronta. Ele é rápido e pode ser suficiente para tarefas curtas. O problema aparece quando a tarefa tem várias partes que precisam funcionar juntas, porque ninguém confere cada parte antes de dar o trabalho por encerrado.

Exemplo: você pede a uma IA um site completo em um único prompt. O resultado pode ter cores, textos e layout bem acabados, e ainda assim um botão não leva a lugar nenhum ou um formulário não envia nada. Visualmente o trabalho parece pronto, mas a lógica está quebrada. Como ninguém verificou, o erro só aparece depois, quando você tenta usar.

Por isso, o prompt único consome tokens e tempo sem garantir qualidade. A falha não está necessariamente na capacidade da IA, e sim na ausência de uma etapa em que alguém, ou algo, confere a entrega contra uma regra clara.

## Loop: execução e verificação

![Loop: a execução passa pela verificação e volta até os critérios serem aceitos.](figuras/03-loop-execucao-e-verificacao.png)

_Loop: a execução passa pela verificação e volta até os critérios serem aceitos._

Loop é um ciclo com duas etapas: uma de trabalho, em que a entrega é feita, e uma de revisão, em que ela é conferida. O princípio do loop é a verificação. A etapa de verificação só é concluída quando os critérios de verificação são aceitos. Se não forem, o trabalho volta para a execução, e o ciclo se repete até que os critérios sejam atendidos.

Essa lógica pode ser implementada de formas diferentes: com subagentes, com agentes separados ou com sessões distintas, desde que exista uma parte que executa e outra que verifica. O que define o loop é a volta automática do trabalho reprovado para a construção, junto com a lista do que falhou.

## Grafos: vários loops em paralelo

Um grafo, no sentido usado aqui, é um conjunto de loops que rodam ao mesmo tempo. Cada loop gera um resultado, e esse resultado pode iniciar uma nova cascata de loops paralelos, que trabalha em outra parte até produzir o próximo resultado. Esse processo se repete quantas vezes for preciso.

Exemplo: em um projeto maior, um agente cuida da parte visual, outro cuida do banco de dados e um terceiro cuida de outra frente. Cada um passa pelo seu próprio ciclo de execução e verificação. No fim, as partes são juntadas, e cada uma já chega validada.

Grafo não é a mesma coisa que a metodologia de grafos de bancos e estruturas de dados. Aqui o termo descreve a forma como os loops se organizam: em paralelo, com saídas que alimentam novos ciclos.

## Cascata de delegação

![Cascata de delegação: Chief of Staff no topo, COO e heads no meio e workers na base.](figuras/05-cascata-de-delegacao.png)

_Cascata de delegação: Chief of Staff no topo, COO e heads no meio e workers na base._

A cascata de delegação organiza os agentes como uma empresa. Há um agente central, que coordena, e abaixo dele estão responsáveis por áreas, e depois os trabalhadores que executam tarefas específicas. Na demonstração do Galaria AI, essa estrutura aparece com um Chief of Staff no topo, sessões de COO e de heads, e os workers na base.

Na demonstração de cascata, a estrutura tinha um diretor e 5 especialistas de domínios diferentes, todos coordenados por esse diretor. A vantagem é a divisão de responsabilidades. O custo é que cada nível de delegação gera mais trabalho e mais consumo, por isso essa forma foi a mais cara entre as testadas.

## Maestro Mode: loops com critérios

O Maestro Mode aplica a lógica dos Gauntlet Loops. Segundo a proposta de quem o criou, a equipe começou usando essa lógica do jeito que todo mundo usa, encontrou uma série de problemas e criou uma versão que considera melhor. A ideia é manter a verificação como etapa obrigatória e reduzir os problemas de uso.

Na comparação de custo feita na demonstração, a cascata de delegação convencional foi a mais cara, com gasto acima de 10 dólares, e o grafo também foi caro. O Maestro Mode teve custo menor do que essas duas metodologias, e foi apontado como o melhor resultado entre as testadas.

## Como funciona na prática

![Landing page: no prompt único a lógica falha; com loop de verificação, o erro é refeito.](figuras/07-como-funciona-na-pratica.png)

_Landing page: no prompt único a lógica falha; com loop de verificação, o erro é refeito._

Exemplo: na demonstração no Galaria AI, o mesmo pedido de uma landing page foi feito de duas formas. No prompt único, a página ficou visualmente aceitável, mas com falha de lógica. Com o loop de verificação ativado, o sistema verificou a própria entrega, detectou o erro e refez o trabalho até a entrega passar.

O ponto que importa para você não é o nome da ferramenta, e sim o mecanismo: a entrega só é aceita depois de conferida contra uma regra. Se você reproduzir isso com qualquer IA, o que precisa existir é um critério escrito e uma etapa de revisão que o aplique.

## Quem ganha e quem perde

Quem usa só o prompt único perde tempo e tokens, porque aceita a primeira resposta e descobre os erros depois, quando já gastou o esforço. Quem trabalha com tarefas que têm várias partes costuma ser o mais afetado.

O Galaria AI, segundo a própria demonstração, é voltado para empresas já estruturadas, e não para o desenvolvedor solo que está abrindo a primeira empresa ou o primeiro SaaS. Para quem está começando, a lição útil é o método, que pode ser aplicado sem uma plataforma pronta: critérios, revisor separado e ciclo até passar.

## O que ainda não se sabe

As comparações foram feitas em uma demonstração, com um caso e um pedido. Um teste único não mostra como cada método se comporta em outros projetos, em outras linguagens ou com outros modelos de IA.

A avaliação de qualidade foi feita por quem conduziu a demonstração, de forma subjetiva. Em um dos testes, a versão sem loop chegou a ser considerada melhor, o que mostra que o loop não garante resultado sozinho. Ele depende de critérios bem escritos e de um revisor que aplique esses critérios com rigor.

- Um loop só é tão bom quanto os critérios que ele verifica: critério vago gera aprovação vaga.
- Revisão feita pelo mesmo agente que executou tende a aprovar o próprio trabalho. Por isso a separação entre executor e revisor importa.
- O custo varia conforme o número de agentes e de rodadas. Compare o gasto de tokens com o ganho de qualidade antes de adotar um método em escala.
- O Galaria AI é uma plataforma proprietária. O que foi mostrado é o recurso na demonstração, e não uma garantia de funcionamento em qualquer contexto.

## O que você pode fazer

1. escreva os critérios de aceite antes de pedir qualquer coisa. Resultado esperado: uma lista de itens objetivos que dizem o que precisa funcionar para a tarefa ser considerada pronta. Sem essa lista, qualquer resposta parece boa.
2. separe quem faz de quem revisa. Use um agente para executar e outro, distinto, só para auditar a entrega contra os critérios. Resultado esperado: o revisor aponta falhas com base na lista, e o mesmo agente nunca aprova o próprio trabalho.
3. feche o loop. Quando o revisor reprovar, devolva o trabalho para a execução junto com a lista de erros. Resultado esperado: a execução é refeita e a revisão roda de novo, repetindo o ciclo até a verificação passar em todos os critérios.

## Glossário

- Prompt único: pedido feito de uma só vez, cuja primeira resposta é aceita como pronta.
- Loop: ciclo de execução e verificação que se repete até a entrega passar na revisão.
- Critério de aceite: regra objetiva que define se uma entrega está pronta.
- Executor: agente ou etapa que produz o trabalho.
- Revisor: agente ou etapa separada que confere a entrega contra os critérios, sem ter feito o trabalho.
- Subagente: agente menor, criado por outro agente, para cumprir uma parte específica de uma tarefa.
- Grafo: conjunto de loops que rodam em paralelo, em que os resultados de um podem iniciar novos ciclos.
- Cascata de delegação: estrutura em níveis, em que um agente central distribui tarefas a responsáveis e estes a trabalhadores.
- Gauntlet loop: lógica de loops de execução e verificação da qual o Maestro Mode parte.
- Token: unidade de texto que a IA processa e que é usada para medir o consumo e o custo de cada uso.

## Para onde ir depois

- Escolha uma tarefa real que você já pediu à IA e que deu errado por falta de conferência.
- Escreva de três a cinco critérios de aceite para essa tarefa, com regras que possam ser checadas uma a uma.
- Rode a tarefa com um executor e um revisor separados, e registre em cada rodada o que foi reprovado.
- Compare o resultado com o que você obteve no prompt único, observando qualidade e gasto de tokens.

## Além do vídeo

- O Galaria AI tem modo de voo pelas sessões e modo de tiro, em que três tiros encerram uma sessão.
- Fixação de terminais no painel, para voltar à sessão usada anteriormente.
- Visor que mostra as páginas HTML e o uso do navegador pelos agentes, sem precisar trocar de aba.
- Controle por comando de voz para abrir sessões, enviar prompts e navegar pela plataforma.
- Modo constelação, que abre várias sessões ao mesmo tempo para acompanhamento.
- Tarefas agendadas com opção de pausar ou ativar, sem apagar a tarefa, e botão de rodar agora.
- Organograma em 3D que mostra chiefs, heads e workers, com skills globais em forma de esferas.
- Modo de notas em formato de quadro infinito, em que sessões podem ser conectadas a um tópico.
- Filtro de sessões por nome e separação entre sessões ociosas e sessões ativas.
- Rotação entre várias contas de uma mesma ferramenta e perfis diferentes por usuário.
