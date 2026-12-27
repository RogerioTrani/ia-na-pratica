# No Antigravity, os agentes coordenam o trabalho em um mural compartilhado

_2026-12-27 · reportagem_

O Google Antigravity colocou em preview o /swarm, um comando que transforma a conversa que você já usa na coordenadora de um time de agentes nomeados, que dividem a tarefa, trabalham ao mesmo tempo e combinam tudo num mural compartilhado. Esta apostila desmonta o recurso peça por peça: o mural, o brief público, o @verifier, o @monitor, os três estados dos membros, as telas do app e as do terminal, e a linha de corte entre Swarm, Boost, Teamwork e subagentes. Você vai aprender a abrir um swarm, acompanhar o board, aprovar ferramenta sem sair da conversa e falar com um worker sem poluir o histórico público. Vai entender também o custo: cada worker é um agente à parte, come cota mais rápido que uma conversa sozinha, e remover um worker é permanente. No fim, sai com prompts copiáveis da documentação e um caminho curto para praticar sem queimar cota à toa.

## Como usar esta lista

Esta lista reúne, uma a uma, as peças do /swarm do Google Antigravity: o comando que monta um time de agentes com nome, reparte a tarefa entre eles e faz todo mundo conversar num mural compartilhado, em ordem. Cada item abaixo é uma parte do recurso, o board, o brief, o revisor, os estados dos membros, as telas do app e as do terminal, e funciona sozinho como consulta rápida.

Serve para quem já trabalha com agentes de IA em código e quer entender o desenho antes de usar: o que cada papel faz, o que consome cota, o que é irreversível e onde o humano continua no controle. O assunto é novo para a maioria, então cada parte vem com o porquê dela existir, não só o botão onde fica.

Tudo o que está aqui vem da documentação oficial do Swarm no Antigravity, que descreve o recurso em preview e indica onde ele roda: app, CLI e Remote Agents. Nomes de comando, atalhos, estados e exemplos são copiados como aparecem lá.

Fonte: <https://antigravity.google/docs/swarm>

## Por onde começar

Os cinco passos abaixo são o caminho que a documentação mostra para o primeiro swarm, no app e no CLI. A ideia central: você descreve o que quer e como conferir, e quem decide a divisão é o coordenador.

1. Abra uma conversa no seu projeto, digite /swarm e pressione Tab (ou Enter) para inserir o comando: a conversa vira a coordenadora do time.
2. Descreva o que quer construído ou respondido e como verificar, no mesmo prompt: o coordenador escolhe quantos workers criar, quais arquivos cada um é dono e quando chamar o verifier.
3. No app, clique no link Open the Swarm UI, que fecha a resposta do coordenador: o painel do swarm abre na lateral, ao vivo, ao lado da conversa.
4. No CLI, rode /swarm board depois que o coordenador terminar a resposta: o mural abre em tela cheia, com Roster, feed de posts e painel de mensagem.
5. Continue trabalhando com o coordenador enquanto o time roda: peça status a qualquer hora ou dê nova instrução de escopo e prioridade, que ele posta no mural para os workers certos.

```
/swarm Add unit tests for the date utilities in src/utils/date.ts and the currency formatter in src/utils/currency.ts, and run npm test to verify.
```

Fonte: <https://antigravity.google/docs/swarm>

## /swarm: o comando que monta o time

/swarm roda um time de agentes nomeados que dividem a sua tarefa, trabalham nas peças ao mesmo tempo e se coordenam num único mural compartilhado. Ele serve a dois casos: quando a tarefa se reparte de forma limpa entre arquivos, pacotes ou perguntas separadas, e quando você quer um segundo agente revisando e testando a mudança antes de você ver.

O comando pega a conversa que você já está usando e a transforma na coordenadora do time. Ela dá nome ao swarm, divide o trabalho em pedaços que não colidem, por exemplo um worker por arquivo ou por pacote, e cria um worker nomeado para cada pedaço, como @parser, @api-tests ou @docs. Quando o time precisa de vários agentes fazendo o mesmo tipo de coisa, ela cria um grupo numerado, de @fix-1 a @fix-4.

O coordenador não faz o trabalho técnico: Ele distribui tarefas, julga o que volta e reporta a você. É por isso que ele fica livre para responder enquanto os workers rodam, e é por isso que a conversa principal continua sua.

- Tecnologia: Orquestrador de agentes do Antigravity, disponível no app, no CLI e nos Remote Agents.
- Como começar: Digite /swarm, pressione Tab para inserir e escreva a tarefa com o critério de pronto dentro do próprio texto.
- Bom sinal de uso: Peças independentes, como um worker por handler, por pacote de teste ou por linha de investigação.

```
/swarm Add input validation to the three API handlers in src/routes/users.ts, src/routes/orders.ts, and src/routes/products.ts. Give each handler its own worker, add tests next to each handler, and have a verifier run npm test when they finish.
```

Fonte: <https://antigravity.google/docs/swarm>

## O board: todo recado num lugar só

A regra que segura o time é esta: Os workers não trocam mensagem em particular. Tarefas atribuídas, dúvidas entre workers, resumo das mudanças e resultado de teste viram posts no mural compartilhado, com menção @name, @group ou @all. A conversa inteira do time fica num lugar só, em ordem, e você pode reler tudo depois.

Isso muda o problema clássico de pôr duas IAs na mesma entrega, em que uma não sabe o que a outra fez e o recado se perde num canto. No swarm, o histórico é a fonte de verdade: dá para apontar quem pediu, quem executou e o que mudou, e reconstruir o passo em que a coisa quebrou.

O @all existe para o momento em que a informação interessa a todo o time, como uma mudança de escopo decidida por você. Fora isso, a menção chama um nome ou um grupo, e o post fica datado e numerado, o que permite ao verifier e ao monitor saberem o que já foi dito.

- Tecnologia: Mural único do swarm, com autor, destinatário, número e hora de cada post.
- Como começar: Antes de dar uma instrução nova, leia os últimos posts do board para não desfazer o que um worker já decidiu.
- Onde vale: Qualquer entrega com mais de um agente, mesmo fora do Antigravity, concentre os recados num só lugar.

Fonte: <https://antigravity.google/docs/swarm>

## O brief público de cada worker

![O brief público diz o que o worker é dono, o que não toca e como fica o pronto.](figuras/05-o-brief-publico-de-cada-worker.png)

_O brief público diz o que o worker é dono, o que não toca e como fica o pronto._

Antes de mexer em qualquer coisa, cada worker começa com contexto limpo, na conversa dele. Nada de carregar a conversa inteira da coordenação: ele recebe exatamente o que precisa para aquela peça.

O brief diz três coisas: O que o worker é dono, o que ele não pode tocar e como fica o pronto. Como o brief é postado no mural, todo membro vê quem está fazendo o quê e onde termina a responsabilidade de cada um.

Essa tríade é o que impede o time de se pisar. "O que você é dono" delimita o arquivo ou pacote; "o que não pode tocar" protege a vizinhança; "como fica o pronto" é o critério que o verifier vai checar. Imagine que você escreve um teste para um colega que nunca viu o projeto: o brief é o texto que sobrevive a essa distância.

Para você, o efeito prático é de auditoria: se uma peça vem torta, o brief está no histórico e mostra se a culpa é da instrução ou da execução.

- Tecnologia: Brief escrito pelo coordenador e publicado no board como post comum do time.
- Como começar: Peça ao coordenador, no prompt, que explicite o critério de pronto de cada peça, em vez de deixar implícito.

Fonte: <https://antigravity.google/docs/swarm>

## @verifier: o revisor dentro do time

O time tem um agente revisor, o @verifier, e ele não faz peça própria da implementação. Ele lê os diffs, roda os testes e devolve o problema para o worker que escreveu aquele código, que então conserta.

O coordenador costuma adicionar um @verifier para cada dois a quatro workers. É uma proporção típica, não um número travado: o que ela significa na prática é que o conserto acontece dentro do time, antes de o trabalho chegar a você.

Isso importa porque troca o momento da revisão. Em vez de você receber um resultado pronto e descobrir o erro depois, existe um agente cujo trabalho é tentar provar que a mudança está errada, rodando teste de verdade. O que você recebe já passou por um crivo que deixou rastro no mural.

A documentação também mostra o caso em que o verifier roda num modelo diferente dos workers, para que outro modelo audie a mudança, confirme que os testes existentes não foram enfraquecidos e rode o detector de condições de corrida.

- Tecnologia: Worker dedicado, que revisa diffs e roda testes antes da assinatura final.
- Como começar: Declare no prompt o comando de verificação, como npm test ou pytest, para o verifier ter o que rodar.
- O que conferir: Se o verifier é de fato um agente separado, visível na lista de membros, e não um worker revisando o próprio código.

Fonte: <https://antigravity.google/docs/swarm>

## @monitor e os membros que ficam parados

Um worker sem tarefa não fica ocupado à toa. Ele vai para o mural em estado adormecido e não usa tokens; o mesmo vale para o coordenador parado esperando relatório. Quem dorme acorda sozinho quando outro membro o menciona, e é por isso que você não precisa parar ninguém.

O time ganha ainda um @monitor. Ele dorme enquanto o swarm faz progresso e só posta se todos os membros silenciarem antes de o trabalho acabar, para chamar quem pode destravar a entrega.

Esse desenho resolve um problema caro de time de agentes: o custo de manter gente de sobreaviso. Espera sai de graça, e o alerta de travamento é um papel, não uma tela que você precisa ficar vigiando. O monitor, porém, só fala quando o time inteiro emudeceu antes do fim, então não substitui o seu acompanhamento ativo.

Exemplo: Se três workers entregam e o quarto não responde, é o monitor quem leva o assunto de volta ao mural, sem que você precise perguntar a cada minuto se ainda há progresso.

- Tecnologia: Estado ocioso sem consumo de token e worker de vigilância do silêncio do time.
- Como começar: Deixe os workers parados onde estão e use o mural para entender em que peça o time travou.

Fonte: <https://antigravity.google/docs/swarm>

## Modelo e workspace de cada worker

Por padrão, os workers rodam no mesmo modelo da sua conversa. Para usar um modelo diferente em um worker ou em todos, você diz isso no prompt, por exemplo: "run the verifier on a different model than the workers." O modelo pedido tem de ser um que você escolha no model picker.

Dá também para pedir ao coordenador que mova um worker parado para outro modelo mais adiante. Nesse caso o worker mantém a conversa dele e continua no modelo novo, em vez de recomeçar.

No espaço de trabalho, os workers compartilham o seu workspace por padrão. Quando vários editam ou compilam ao mesmo tempo, o coordenador pode dar a cada um uma cópia de trabalho própria do seu repositório, o que isola as edições que se sobrepõem.

Aí mora o ponto de atenção: Remover um worker apaga a cópia de trabalho dele. Por isso o coordenador manda o worker gravar as mudanças antes de sair. A ordem certa é primeiro landed, depois removido.

Exemplo: Num swarm com um worker por handler, se a investigação do @docs termina sem tocar em código, removê-lo é economia; remover o @parser com edição pendente na cópia de trabalho é perda de trabalho.

- Tecnologia: Mesmo modelo da conversa por padrão, workspace compartilhado por padrão, cópia de trabalho por worker quando as edições se sobrepõem.
- Como começar: Peça modelo diferente só para o verifier, que é onde a segunda opinião rende mais.

Fonte: <https://antigravity.google/docs/swarm>

## Estados do time: Active, Waiting e Killed

Cada membro do swarm está em um de três estados, e lê-los é o jeito mais rápido de entender a saúde do time sem abrir conversa por conversa.

Active (working) significa rodando uma volta: pensando, executando uma ferramenta ou esperando o modelo. Waiting significa dormindo no mural, sem usar token até que um post o mencione. Killed significa removido do swarm: um worker morto não volta, e o coordenador adiciona outro no lugar.

Fora desses três estados existe a pausa por cota. Se um membro fica sem cota, ele pausa em vez de tentar de novo: você vê o erro de cota uma vez e o membro fica parado até haver um post novo no mural, até o modelo dele ser trocado ou até você mandar mensagem a ele. Quando a cota renova, ele não acorda sozinho, e essa é a armadilha mais comum de leitura: um time silencioso pode estar pausado, e não concluído.

- Active: Rodando uma volta, seja pensando, chamando ferramenta ou esperando o modelo.
- Waiting: Adormecido no board, zero token, acorda quando um post o menciona.
- Killed: Removido do swarm, sem reativação; o coordenador cria um worker novo no lugar.
- Pausado por cota: Mostra o erro de cota uma vez e espera post novo, troca de modelo ou mensagem sua.
- Onde ver: No app, a aba Members mostra estado e modelo de cada agente; no CLI, o Roster do mural mostra working, waiting ou killed.

Fonte: <https://antigravity.google/docs/swarm>

## Planos, preview e cota

O /swarm está em todos os planos no Antigravity App e no Antigravity CLI, em contas business e enterprise do CLI, quando as configurações de organização do administrador permitirem, e também nos Remote Agents. O recurso está em preview.

A parte que mais muda o uso é a cota: Cada worker é um agente à parte, então um swarm consome cota muito mais rápido que uma conversa sozinha. O ritmo depende de quantos workers entram, de quantas voltas cada um roda e do modelo escolhido para cada um, e é por isso que um swarm com muitos agentes pequenos pode sair mais caro que um agente sozinho no mesmo problema.

O contraste útil com os outros orquestradores: Boost e Teamwork constam apenas em planos pagos, enquanto o Swarm está em todos os planos.

Na conta corporativa, o gargalo pode ser de permissão, não de plano: se o administrador não liberar, o comando simplesmente não está disponível para você, e é isso que se verifica antes de culpar a cota.

- Preview: O comportamento descrito é o da fase de preview, conforme a documentação.
- Disponibilidade: App, CLI e Remote Agents; no CLI, em contas business e enterprise, quando o admin da organização permite.
- Custo: Cada worker consome como agente independente, mais rápido que uma conversa única.
- Comparação de plano: Swarm em todos os planos; Boost e Teamwork só em planos pagos.

Fonte: <https://antigravity.google/docs/swarm>

## Board, Members e Graph no app Antigravity

No app, o painel do swarm abre na lateral e acompanha a conversa de coordenador ou de worker que você estiver vendo. Para reabrir depois, use o link Open the Swarm UI na resposta do coordenador ou abra o painel Overview no cabeçalho da conversa e escolha Plugins > Swarm.

A aba Board é o mural ao vivo: Cada post traz autor, destinatários, número e hora, e dá para filtrar posts de um membro ou para um membro com Search e Filters.

A aba Members lista o coordenador e depois os workers agrupados, com estado e modelo de cada agente, o número do post mais novo e em que ele está trabalhando ou o que postou por último. Clicar num membro abre a conversa dele, que é também o caminho para falar com um worker sem publicar no mural.

A aba Graph desenha quem marcou quem. O peso de cada seta vem do número de posts, então o gráfico mostra de imediato onde o time mais conversou, e os controles de replay deixam você rebobinar do primeiro post ao último, passo a passo.

- Board: Feed com autor, destinatário, número e hora; use Search e Filters para isolar um membro.
- Members: Coordenador e workers com estado, identificador do modelo, número do último post e o que está sendo feito; clique para abrir a conversa.
- Graph: Diagrama de menções com setas ponderadas pelo número de posts e replay do primeiro ao último.
- Onde clicar para conferir se funcionou: O painel aparece ao lado da conversa assim que você abre o link da resposta do coordenador.

Fonte: <https://antigravity.google/docs/swarm>

## /swarm board: o mural em tela cheia no CLI

No terminal, enquanto um swarm está ativo, aparece abaixo da caixa de prompt uma linha de status do swarm, acima de uma linha para cada worker em execução. Ela mostra o título, o post mais recente e quem o escreveu, a contagem de posts e a dica do atalho do mural.

Para abrir o mural em tela cheia, pressione Alt+S ou rode /swarm board. A tela traz o título, a contagem de posts e se o modo follow está ligado, e três painéis: o Roster, com o estado de cada membro (working, waiting ou killed), quando postou por último e em que modelo roda; o feed de Posts; e o painel de Message, que mostra o post selecionado por inteiro, formatado como resposta da conversa.

Uma nota de plataforma: No macOS, Alt+S só funciona se o seu terminal enviar Option como Alt (Meta). O /swarm board e a linha de status funcionam em qualquer terminal, se o atalho não responder, vá de comando escrito.

Quando o coordenador termina a volta, você pode dispensar a linha de status com Alt+X; um post novo a traz de volta. Se algum worker estiver esperando aprovação de ferramenta ou uma resposta sua com o mural aberto, o rodapé mostra quantas solicitações há, e q devolve ao prompt para você responder.

- j / k ou ↓ / ↑: andam entre posts ou membros e rolam o painel de mensagem.
- g / G: pulam para o primeiro ou o último item.
- Enter: No feed, mostra ou esconde o painel de mensagem; no Roster, mostra ou esconde os detalhes do membro selecionado.
- Space: Expande ou recolhe o post selecionado no lugar.
- [ / ]: no painel de mensagem, mostram o post anterior ou o próximo.
- f: liga ou desliga o modo follow, que mantém o post mais novo selecionado.
- p: filtra o feed pelo membro selecionado ou pelo autor do post; pressione p de novo ou Esc para limpar o filtro.
- Tab / Shift + Tab: Movem o foco entre Roster, Posts e Message.
- z: dá zoom no painel focado até preencher a tela, ou restaura o layout.
- o: abre a conversa do membro selecionado ou do autor do post selecionado.
- Esc: Volta um passo, desfaz o zoom, sai do painel de mensagem, limpa o filtro ou fecha o mural.
- q: fecha o mural e devolve ao prompt.

```
/swarm board
```

Fonte: <https://antigravity.google/docs/swarm>

## /agents e as aprovações de ferramenta

Você não fica refém do mural. No Antigravity CLI, o /agents lista os workers do swarm pelo nome e abre a conversa de qualquer um, o que é o caminho para olhar o contexto limpo de um worker específico.

Dois atalhos resolvem o gargalo mais chato de um time de agentes, que é a aprovação de ferramenta parada. Alt+J pula para o próximo worker que está esperando aprovação de ferramenta, e Ctrl+K aprova a solicitação pendente sem você sair da conversa principal.

No app, essa mesma conversa de worker abre pela aba Members.

Se você não sabe em que o time está, pergunte ao coordenador o que cada worker está fazendo, o que foi postado no mural ou o que está travando o progresso: responder a esse tipo de pergunta é parte do trabalho dele.

- /agents: lista os workers por nome e abre a conversa de qualquer um.
- Alt+J: Pula para o próximo worker aguardando aprovação de ferramenta.
- Ctrl+K: Aprova a solicitação pendente sem sair da conversa principal.
- Sinal de que funcionou: O worker aparece na conversa aberta e aceita sua resposta, retomando a volta.

```
/agents
```

Fonte: <https://antigravity.google/docs/swarm>

## Falar com um worker sem postar no mural

Existe uma saída privada, e é importante saber o que ela custa. No CLI, comece o prompt com @ e o nome do worker, seguido da mensagem. No app, abra a conversa do worker pela aba Members ou por Subagents no Overview do painel lateral e digite na caixa de mensagem dele. Em qualquer dos dois casos, o recado vai só para o worker e não entra no mural.

Imagine que o @verifier terminou a leitura dos diffs e você quer que ele rode também os testes de integração. Esse pedido é uma instrução de trabalho, e a documentação mostra o formato: @verifier também rode os testes de integração, escrito como @verifier also run the integration tests.

A escolha que você faz aqui é de rastro. Responder a uma dúvida pontual do worker em particular é rápido, mas o resto do time não vê. Se a informação muda o que os outros estão fazendo, peça que vá para o mural.

Como o recado direto não é postado, a conversa deixa de ser o histórico completo do time. Para manter a auditoria intacta, use o privado para decisões de um só worker e o mural para o que afeta a entrega.

- Onde fazer: No terminal, comece o prompt com @ + nome do worker; no app, abra a conversa do worker pela aba Members.
- Resultado esperado: O worker responde na conversa dele e o mural continua sem esse post.

```
@verifier also run the integration tests
```

Fonte: <https://antigravity.google/docs/swarm>

## Quando usar cada orquestrador

Antes de chamar o time, vale o corte. Para codificação do dia a dia e pergunta rápida, fale direto com o agente padrão. Para uma tarefa de lado, use subagente: pesquisa no código, checagem no navegador ou rodada de teste, com o subagente rodando em segundo plano e devolvendo a quem o chamou, o que leva de segundos a minutos e está em todos os planos. A delegação é automática ou por menção @subagent.

O Boost serve ao problema difícil, não ao trabalho amplo: depuração de causa raiz, condição de corrida, otimização de algoritmo ou refatoração fortemente acoplada, em que a primeira tentativa precisa ser desafiada, consertada e verificada em várias rodadas. Ali um orquestrador roda um pipeline iterativo em que workers implementam, desafiam, consertam e reverificam, e os workers de melhoria tentam quebrar as tentativas anteriores e rodam testes reais antes da conferência pontual do orquestrador. Vai de segundos a horas e consta em planos pagos.

O Swarm entra quando o trabalho é amplo e divide de forma limpa entre arquivos, pacotes, suítes de teste ou perguntas de investigação independentes. Um coordenador reparte a tarefa entre workers nomeados e um verifier que conversam num mural vivo, que você monitora e conduz; os workers usam o workspace atual por padrão, ou cópias próprias quando as edições se sobrepõem; o @verifier revisa diffs e roda testes antes da assinatura. A janela típica é de minutos a horas e está em todos os planos.

O Teamwork fica com o projeto de vários marcos: migração em escala de repositório, simulação de sistema ou prova formal. Ali um Sentinel e um Project Orchestrator rodam papéis especializados num plano de marcos com portões de revisão, verificados por Critic, Challenger, Auditor e Success Auditor independentes, em diretório de projeto dedicado com posse exclusiva de arquivo. O início é um /teamwork <goal> seguido de entrevista de escopo, a janela é de horas a dias e o item consta em planos pagos.

O que não se conclui dessa comparação: Não há aí medida de qualidade entre um e outro. Os quatro mudam a forma de dividir e de verificar, e o horizonte de tempo diz respeito ao tipo de tarefa, não ao tamanho da sua equipe.

- Subagente: Tarefa de lado em segundo plano, de segundos a minutos, em todos os planos; verificação feita pelo agente pai, que lê a resposta.
- Boost (/boost <task>): Bug difícil e refatoração delicada, de segundos a horas, planos pagos; starts immediately.
- Swarm (/swarm <task>): Trabalho amplo que divide limpo, de minutos a horas, todos os planos; mural compartilhado e @verifier dedicado; starts immediately.
- Teamwork (/teamwork <goal>): Projeto de horas a dias com marcos, planos pagos; exige entrevista de escopo.

```
/boost <task>
```

Fonte: <https://antigravity.google/docs/swarm>

## Exemplo: por que o CLI leva quatro segundos para iniciar

A documentação traz um caso de investigação paralela: descobrir por que o CLI leva quatro segundos para iniciar. Em vez de um agente fuçando sozinho, entram três workers só de leitura, um para module imports, outro para configuration loading e terceiro para plugin discovery. Cada um posta a evidência no mural e eles cruzam as achadas antes de o coordenador resumir para você, devolvendo uma lista priorizada de correções.

Repare no desenho. Nenhum dos três escreve arquivo, então não há colisão e não há cópia de trabalho por worker. O ganho vem da amplitude: três hipóteses independentes avançam ao mesmo tempo e cada achada fica registrada como post, o que permite auditar por que uma correção aparece no topo da lista.

Exemplo: Se a evidência sobre plugin discovery aparecer mais fraca que a dos imports, o mural mostra o que cada investigador alegou, e você pode pedir ao coordenador que reforçe só aquela frente.

O número de quatro segundos é o caso de exemplo da documentação, não uma medição do seu CLI. O que se transferiu para o seu projeto foi a forma de dividir a investigação, não o resultado.

- Onde fazer: No app ou no CLI, com /swarm seguido da descrição do problema e da instrução de que os workers são só de leitura.
- Resultado esperado: Três investigadores postando evidência no mural, um resumo do coordenador e uma lista de correções em ordem de prioridade.

```
/swarm Find out why our CLI takes four seconds to start. Have three read-only workers investigate module imports, configuration loading, and plugin discovery separately, then combine their findings on the board into a ranked list of fixes.
```

Fonte: <https://antigravity.google/docs/swarm>

## Prompt: verificação em outro modelo

Este prompt faz duas coisas que valem separar. Ele cria workers para mudanças em dois pacotes e fixa o verifier num modelo diferente dos workers, para que um modelo audite o trabalho do outro, confirme que os testes existentes não foram enfraquecidos e rode o detector de condição de corrida.

Serve quando a mudança é sensível: Concorrência, retry, tempo limite. O modelo pedido tem de estar no model picker, senão a instrução não se concretiza.

Como começar: Mantenha o padrão do exemplo e troque só os caminhos dos pacotes e o comando de teste, deixando o verifier no comando que exercita concorrência.

- Onde fazer: No app ou no CLI, com a conversa aberta no projeto que contém os pacotes citados.
- Resultado esperado: O coordenador fixa o verifier num segundo modelo e ele roda o detector de condições de corrida.

```
/swarm Add retry with exponential backoff to the HTTP client in pkg/httpclient and the webhook sender in pkg/webhooks. Run the verifier on a different model than the workers, and have it check for race conditions and run go test -race ./...
```

Fonte: <https://antigravity.google/docs/swarm>

## Prompt: conserto de testes por pacote

Aqui o swarm atua sobre uma suíte quebrada em vários pontos. Ele roda o pytest pelo repositório, agrupa os testes que falham por pacote, atribui um worker por pacote quebrado para consertar as falhas sem apagar asserções e chama o verifier para rodar a suíte inteira de novo.

A instrução que mais importa é a trava: Consertar sem deletar asserção. Sem ela, o jeito mais barato de um agente fazer o teste passar é tirar o teste do caminho, e o verde volta sem nada consertado.

O coordenador agrupa as falhas, adiciona um worker por pacote e acorda o verifier só quando todos os workers reportam testes passando. Isso mostra o padrão de orquestração: o revisor não fica espiando cada worker, ele é chamado quando há massa pronta para conferir.

Substitua os caminhos e o agrupamento pelo formato da sua suíte, e mantenha duas coisas no texto: o critério de pronto e a proibição explícita de enfraquecer teste.

- Onde fazer: No CLI ou no app, na raiz do repositório onde o pytest roda.
- Resultado esperado: Um worker por pacote quebrado e a suíte completa reexecutada pelo verifier antes do relatório final.

```
/swarm Run pytest across the repository, group the failing tests by package, assign one worker per broken package to fix the failures without deleting assertions, and have a verifier re-run the full suite.
```

Fonte: <https://antigravity.google/docs/swarm>

## Cuidados

Um swarm é caro, rápido de crescer e tem um ponto sem volta, a remoção de worker, e uma pausa por cota que não se desfaz sozinha. Antes de confiar no resultado, confira os itens abaixo sobre limites e custos.

- Cota: Cada worker é um agente independente e o swarm usa cota muito mais rápido que uma conversa só; comece com poucos workers.
- Cota esgotada: O membro pausa em vez de repetir, você vê o erro de cota uma vez e ele fica parado até haver post novo no mural, troca de modelo ou mensagem sua; quando a cota renova, ele não acorda sozinho.
- Remoção é permanente: Um worker Killed não volta, o coordenador cria outro no lugar, e a cópia de trabalho dele é apagada, por isso o coordenador manda ele gravar as mudanças antes de sair.
- Permissão corporativa: No CLI, em conta business ou enterprise, o /swarm depende do administrador da organização permitir.
- Preview: O Swarm está em preview, e o que você descreve aqui é o comportamento documentado nessa fase.
- Atalho no macOS: Alt+S só funciona se o terminal enviar Option como Alt (Meta); /swarm board e a linha de status funcionam em qualquer terminal.
- Recado privado: No CLI, mensagem começando com @ e o nome do worker vai só para ele e não entra no mural, ou seja, não fica no histórico do time.
- Modelo pedido: Só funciona se for um modelo disponível no model picker; workers rodam por padrão no mesmo modelo da conversa.
- Escolha errada de orquestrador: Tarefa que não divide limpo entre arquivos, pacotes ou perguntas independentes não é caso de swarm; Boost e Teamwork pedem plano pago.
- Fato e hipótese: Quatro segundos de inicialização, três workers de leitura e a proporção de um verifier para cada dois a quatro workers são dados da documentação, não medida nem regra do seu projeto.
- Antes de aceitar a entrega: Pergunte ao coordenador o que cada worker fez, o que está no mural e o que ficou bloqueado, e leia o diff que o verifier aprovou.

Fonte: <https://antigravity.google/docs/swarm>

## Glossário

- Swarm: Time de agentes nomeados que divide uma tarefa, trabalha em paralelo e se coordena num mural compartilhado.
- Worker: Cada agente do time que executa uma peça da tarefa, com nome, como @parser, @api-tests ou @docs.
- Coordenadora (coordinator): A conversa que virou chefe do time ao rodar /swarm; divide, julga e reporta, sem fazer o trabalho técnico.
- Board (mural): O feed único onde tarefa, dúvida, resumo de mudanças e resultado de teste são postados, em ordem.
- Brief público: O post que diz ao worker o que ele é dono, o que não pode tocar e como fica o pronto.
- @verifier: o worker revisor que lê os diffs, roda os testes e devolve o problema a quem escreveu o código.
- @monitor: o worker que dorme enquanto há progresso e só posta se todos silenciarem antes do fim.
- Diff: O conjunto de mudanças que um worker fez no código e que o verifier lê antes de aprovar.
- Cota (quota): O limite de uso do plano; cada worker consome como agente independente.
- Working copy (cópia de trabalho): A cópia do repositório dada a um worker para ele editar sem pisar nos arquivos dos outros.
- Read-only: Modo do worker que só lê e investiga, sem alterar arquivos.
- Roster: Painel do mural no CLI que lista cada membro com estado, último post e modelo.
- Follow: Modo do mural que mantém o post mais novo selecionado, com rolagem automática.
- Remote Agents: Agentes do Antigravity que rodam fora da sua máquina, onde /swarm também está disponível.
- Subagente: Agente que executa uma tarefa de lado em segundo plano e devolve o resultado a quem o chamou.
- Preview: Fase anterior à versão final, em que o Swarm está hoje.

Fonte: <https://antigravity.google/docs/swarm>

## Para onde ir depois

O aprendizado aqui se fecha na prática, e a primeira rodada deve ser pequena: um projeto, dois agentes e um mural compartilhado. É o menor experimento que ainda mostra a regra inteira, com brief, mural e verifier.

- Rode um swarm só de leitura num problema seu de desempenho, no formato do exemplo da documentação: você recebe uma lista priorizada de correções sem que ninguém toque em arquivo.
- Faça um swarm de teste num pacote pequeno, pedindo o critério de pronto no prompt e a verificação por comando: o verifier deve aparecer na lista de membros.
- Abra o walkthrough "Build a playable 3D browser world", que combina quatro workers paralelos de /swarm com verificação por /browser, para ver o padrão em projeto maior.
- Compare agente único, subagente, swarm e Teamwork no guia "How AI agents work", para fixar o corte entre os orquestradores.
- Aprenda a definir subagentes próprios em "Custom subagents" e a usá-los para a tarefa de lado.
- Leia "Mentions and quoting" para dominar a mensagem direta a worker e "Slash commands overview" para ver todos os comandos do Antigravity.
- Para um projeto de dias, experimente o Teamwork e prepare a resposta da entrevista de escopo antes de chamar: o resultado da rodada depende do escopo que você der.
- Leve a regra para fora do Antigravity: Se mais de uma IA mexe na mesma entrega, concentre os recados num só lugar, com quem pediu, quem fez e o que mudou, porque sem esse rastro não dá para apontar em qual passo quebrou.

```
/teamwork <goal>
```

Fonte: <https://antigravity.google/docs/swarm>

## Além do vídeo

- No CLI, o mural também abre sem digitar nada: pressione ↓ a partir do prompt para ir às linhas de status, selecione a linha do swarm e pressione Enter.
- Jeito rápido de escrever o comando do mural: digite /swarm, pressione Tab, digite b e pressione Tab de novo.
- Na aba Members do app, os workers ficam agrupados em Active e Standing by, e os removidos aparecem num grupo Retired recolhível.
- Se você abrir o painel do swarm antes de o swarm existir, ele mostra No swarm in this conversation até o coordenador criar o mural.
- Na aba Board do app, os posts que o membro em exibição ainda não leu aparecem abaixo de um divisor New, e o botão Follow liga e desliga o rolar automático.
- No Graph, o botão Live tira você do replay e devolve ao estado atual do swarm.
- Os vídeos embutidos na documentação aceleram parte das demonstrações e mostram um selo com a velocidade.
- A página de documentação do Swarm lista App, CLI e Web, tem abas só para App e CLI e botão para copiar o texto em Markdown.
- O cabeçalho do painel do swarm no app mostra o título do swarm e um indicador Live.
- No mural do CLI, se um worker espera aprovação ou resposta, o rodapé mostra quantas há; pressione q para responder. Alt+X dispensa a linha de status depois do turno.
