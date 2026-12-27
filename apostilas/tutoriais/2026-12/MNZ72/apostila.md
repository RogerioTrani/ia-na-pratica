# O erro de quem troca de nível durante a execução

_2026-12-27 · tutorial_

Esta apostila mostra como usar os níveis de raciocínio da Antigravity, Low, Medium, High e Extra, separando tarefa leve e tarefa pesada dentro da mesma conversa, sem reiniciar o agente. Você vai saber montar o par de planejador e executor do Orchestrator no app e no terminal, disparar tarefas sem abrir a interface e conferir os identificadores que a sua conta tem. No fim, entende até onde vai a sua chave pessoal de API, o que continua sendo cobrado pela cota do plano e por que uma troca de modelo só vale a partir da rodada seguinte.

## O que você terá no fim

Ao terminar a leitura você terá dois grupos de tarefa definidos na prática: texto curto e correção rápida rodando em Low ou Medium, e decisão de arquitetura ou caça-bug rodando em High ou Extra, tudo na mesma conversa e sem recomeçar o agente no meio do caminho.

Você também vai saber montar o Orchestrator, que coloca um modelo planejador e um modelo executor trabalhando na mesma tarefa, tanto pelo app quanto pelo terminal, e disparar uma tarefa com o modelo já informado na chamada, sem abrir a interface.

O último bloco trata da sua chave pessoal de API: quando ela faz sentido, quais recursos passam a ser cobrados nela e quais continuam na cota do plano. Nada aqui instala software: o ambiente já precisa estar de pé, e cada requisito aparece no lugar certo do passo a passo.

## Como funciona: o orçamento de raciocínio

A Antigravity dá acesso a modelos de raciocínio de ponta do Google DeepMind e de provedores parceiros, e você pode trocar de modelo a qualquer momento. Junto com a troca vem o nível de raciocínio, escolhido no seletor de modelo abaixo da caixa de prompt da conversa. Os níveis são Low, Medium, High e Extra, e o quarto só existe nos modelos que o trazem.

O nível controla o orçamento de raciocínio: quanto o modelo pode pensar antes e durante a execução. Ele não controla o tempo que a ferramenta promete para a primeira linha de resposta. Essa diferença importa porque é comum esperar que subir o nível signifique esperar mais alguns segundos e ver a mesma resposta; o que muda é a profundidade disponível para raciocínio em vários passos, não um cronômetro.

Medium é o padrão da maioria dos modelos Gemini ajustáveis, e o Helium vem de fábrica no High. Nos modelos ajustáveis que não trazem o quarto nível, o teto fica no High.

Fonte: <https://antigravity.google/docs/models#select-a-model>

## Os dois grupos de tarefa

A ideia central é separar dois grupos de tarefa na mesma conversa. No primeiro entra texto curto e correção rápida: é trabalho de resposta imediata, em que raciocínio longo só atrasa a entrega. Para esse grupo, Low ou Medium. No segundo entra decisão de arquitetura, caça-bug que atravessa vários arquivos, condição de concorrência difícil de reproduzir e migração envolvendo vários repositórios: aqui cada passo errado custa mais caro do que um raciocínio mais longo, então High ou Extra.

Cada mensagem entra com o esforço que a tarefa pede, e nada de recomeçar o agente no meio. A escolha de modelo de raciocínio fica salva entre as mensagens da conversa, então você ajusta mensagem a mensagem.

Vale dizer o que esse método não é: Separar tarefa leve de tarefa complexa é uma forma de experimentar a ferramenta, não uma promessa de redução de tempo ou de cota. Se você quiser comparar velocidade ou consumo, rode a mesma tarefa com o mesmo modelo em cada nível e meça o que mudou. Uma resposta curta não prova que houve ou não houve fase de plano, e o tamanho da resposta não é prova do esforço gasto.

Fonte: <https://antigravity.google/docs/models#choose-a-model>

## Antes de começar

Os requisitos mudam de etapa para etapa, e confundi-los é a primeira fonte de erro. Para os ajustes de nível e de Orchestrator você precisa da Antigravity App com uma conversa aberta e do terminal com o CLI instalado e autenticado, porque boa parte dos ajustes acontece nele.

A conta Google pessoal e o app de desktop na versão 2.38.0 ou mais nova são exigência só da chave pessoal, no penúltimo bloco. O Orchestrator, por sua vez, precisa estar incluído no seu plano: a escolha personalizada de planejador e executor existe no Google AI Pro pago e no Google AI Ultra, e no Gemini Enterprise o par vem fixo.

- Antigravity App com uma conversa aberta: É onde ficam o seletor de modelo, as configurações do Orchestrator e a área de chaves.
- Terminal com o CLI instalado e autenticado: é onde você monta o par, dispara tarefas sem interface e confere os identificadores da conta.
- Conta Google pessoal e app de desktop v2.38.0 ou mais nova: necessárias apenas para a chave pessoal de API.
- Plano com Orchestrator incluído: Sem ele, a opção não aparece no seletor.

Fonte: <https://antigravity.google/docs/models#bring-your-own-gemini-api-key>

## Passo a passo: escolher o nível para cada tarefa

1. Abra o seletor de modelo, o menu abaixo da caixa de prompt da conversa: o nome do modelo ativo aparece ao lado da caixa, e é ali que entram os níveis de raciocínio.
2. Leia o menu antes de escolher. Nome acinzentado indica modelo de plano pago, mostrado só para referência; escolha um liberado para a sua conta e continue daí.
3. Para correção curta ou texto rápido, selecione Low ou Medium: o seletor fica marcado com a escolha e ela passa a valer para as mensagens seguintes.
4. Para decisão de arquitetura, caça-bug em vários arquivos ou migração entre repositórios, suba para High ou Extra: o orçamento de raciocínio sobe quando o modelo tem aquele nível disponível.
5. Procure o nível Extra nos modelos que o trazem. Ele aparece ao lado de High apenas nesses modelos; nos demais ajustáveis o teto é High.
6. Se o agente estiver trabalhando, troque o modelo e aguarde: o turno em curso continua com o modelo anterior até completar os passos daquela vez, e a próxima mensagem usa a nova seleção.
7. Se a mudança precisar valer na hora, cancele a execução atual e reenvie o pedido: cancelar encerra o turno em andamento e a reenviada já sai com a seleção nova.

Fonte: <https://antigravity.google/docs/models#select-a-model>

## O quarto nível e como ele aparece no terminal

O Extra não é nome de marketing: Ele configura o orçamento de raciocínio no degrau Extra High, a profundidade máxima disponível. Três modelos acrescentam esse quarto nível no seletor: Gemini 4 Neon, Gemini Helium e Gemini 4 Hydrogen. Nos demais ajustáveis, o teto fica no High.

No terminal a mesma marcação aparece como xhigh, e ela entra na chamada junto com o modelo. É a escolha quando a tarefa inteira pede o máximo de raciocínio em um modelo só, sem divisão de papéis.

O plano decide o que você alcança. O Gemini 4 Neon não existe nos planos Free nem Plus, e traz janela de contexto de até 512 mil tokens, o que faz diferença em repositório grande. O Helium está liberado inclusive nesses dois planos, e é o padrão em Free, Google AI Plus e no teste padrão do Google AI Pro, muita gente já trabalhou nele sem perceber.

```
--model gemini-4-neon-xhigh
```

Fonte: <https://antigravity.google/docs/models#select-a-model>

## Orchestrator: dois modelos, um agente só

Orchestrator é uma opção do seletor de modelo que emparelha dois modelos em uma única conversa: um modelo maior de orquestração, o planejador, explora o código, escreve o plano e revisa o progresso; um modelo mais rápido, o executor, faz buscas, edições de arquivo, builds e testes. É um agente só na conversa, e ele precisa estar incluído no seu plano.

O fluxo é por fases e acontece dentro da mesma resposta. Cada mensagem começa com uma fase de planejamento somente leitura, em que o planejador explora o código, resolve ambiguidades e escreve um plano concreto de implementação, incluindo as condições que devem disparar um replanejamento. Se a sua mensagem for uma pergunta, uma revisão ou uma explicação que não pede mudança, o planejador responde direto, sem passar para o executor. Em acompanhamento pequeno, cujos passos já estão fechados, ele entrega um plano curto de imediato.

Com o plano pronto, o executor assume: Pesquisa, aplica edições, escreve código, roda builds e testes e confere o resultado contra o plano. O controle volta para o planejador quando algo inesperado acontece, uma etapa de verificação que falha duas vezes, uma interface que se comporta diferente do esperado ou uma escolha de design que o plano não fechou. Nesse caso o planejador inspeciona o estado da conversa, conserta o plano e devolve a execução.

Em tarefas longas, e sempre que você envia uma mensagem enquanto o executor trabalha, o executor reporta o progresso e o planejador confere o que foi feito contra o plano: fecha a tarefa concluída, continua os passos restantes ou atualiza o plano. Você não troca de modelo na mão entre plano e execução. E o Orchestrator não é um roteador que classifica o prompt antes e manda a request inteira para um modelo único: os dois modelos colaboram dentro da mesma tarefa.

Fonte: <https://antigravity.google/docs/models#orchestrator>

## Orchestrator não é paralelismo

Essa é a confusão mais comum com o Orchestrator, e vale fixar: ele mantém um único agente na conversa e alterna planejamento e execução dentro de cada turno. Ele não coloca vários agentes trabalhando ao mesmo tempo.

Se o que você quer é trabalho em paralelo ou agentes que conferem o trabalho uns dos outros, o caminho são outros mecanismos, cada um com a sua própria documentação oficial: subagentes, Swarm, Boost e Teamwork. São fluxos diferentes do emparelhamento planejador-executor.

- Subagentes: Https://antigravity.google/docs/subagents
- Swarm: Https://antigravity.google/docs/swarm
- Boost: Https://antigravity.google/docs/boost
- Teamwork: Https://antigravity.google/docs/teamwork

Fonte: <https://antigravity.google/docs/models#when-to-use-orchestrator>

## Os três trilhos de trabalho

Com níveis e Orchestrator entendidos, o dia a dia se organiza em três trilhos. O primeiro é o próprio Orchestrator como padrão do dia: é a recomendação do Google para a maior parte do desenvolvimento cotidiano, trabalho de funcionalidade, correção de bug, refatoração e debugging entre arquivos, em que o planejador de topo desenha e revisa enquanto um executor rápido implementa.

O segundo trilho guarda os casos em que cada passo intermediário pede profundidade máxima em um modelo só: desenhar sistema distribuído do zero, desatar condição de corrida sutil de concorrência ou rodar migração de vários repositórios. Ali entram o Gemini 4 Neon e o Gemini 4 Carbon.

O terceiro trilho é a manutenção rápida, sem fase de plano separada: subir dependência, deduplicar código, gerar estrutura repetitiva, escrever teste de função bem definida, atualizar documentação e gerar script rápido. Nesse trilho entram Helium e Hydrogen.

Há uma exceção que pega muita gente. Se você escolher o mesmo modelo nos dois papéis do Orchestrator e colocar os dois no mesmo nível de raciocínio, a ferramenta roda aquele modelo direto, sem hand-off separado. Em níveis diferentes, por exemplo High para planejar e Low para executar, a entrega entre os dois acontece normalmente.

Fonte: <https://antigravity.google/docs/models#when-to-use-orchestrator>

## Fixar o par padrão no app

1. Abra Settings > Models no app e entre na área do Orchestrator: essa é a tela dos dois selecionadores, o modelo orquestrador e o executor.
2. Confira os padrões antes de mudar. No planejamento o padrão é o Gemini 4 Neon; o catálogo aceita também Gemini 4 Carbon e Claude Opus 5.5.
3. Na execução o padrão é o Gemini 4 Hydrogen; entram também Gemini Helium, Gemini 4 Neon e Claude Sonnet 5.5, conforme o seu plano.
4. Escolha pela arquitetura, não pelo gosto: O modelo mais forte olha o desenho e revisa, o mais rápido faz a mão de obra. Os modelos disponíveis e os níveis de cada um acompanham o seu plano.
5. Salve. As novas conversas com Orchestrator já herdam o par definido, e a escolha personalizada vale para conversas locais.

Fonte: <https://antigravity.google/docs/models#orchestrator>

## Trocar o planejador em uma única conversa

1. Abra o seletor de modelo e passe o mouse sobre Orchestrator: o submenu abre com os nomes dos modelos e os níveis de raciocínio.
2. Escolha o planejador e o nível para aquela tarefa pelo submenu, que aparece no Google AI Pro e no Ultra.
3. Confirme. O submenu mostra planejador e nível para a conversa local atual, e o modelo ativo aparece ao lado de Orchestrator no seletor.
4. Lembre que essa escolha vale só para a conversa local atual e não substitui os padrões salvos nas configurações. A lógica é manter o padrão da conta intacto e tratar o caso raro como exceção, para que um dia difícil não vire o novo padrão de todo dia.

Fonte: <https://antigravity.google/docs/models#select-orchestrator>

## Montar o par no terminal

1. Rode o comando a seguir no terminal para abrir o seletor de modelos interativo.
2. Destaque a linha do Orchestrator: No Google AI Ultra e no Google AI Pro, use as setas para esquerda e para direita no Planner para escolher o planejador.
3. A partir da versão 1.5.14, aperte Tab para entrar no executor e ajustar o nível de raciocínio de cada papel, um por um.
4. Confirme com Enter no fim para a seleção fechar. A linha do Orchestrator passa a mostrar o plano escolhido.
5. A escolha persiste entre sessões: Você monta uma vez e trabalha dias sem repetir.
6. Se o Tab não aparecer, não olhe só a versão. Confira também o plano e as permissões da conta, porque o menu do planejador só existe no Google AI Pro e no Ultra.
7. No Gemini Enterprise o identificador documentado do par é gemini-pro-orchestrator e o par vem fixo; o submenu do planejador, as configurações de Orchestrator e a barra de Planner não existem ali.

```
/model
```

Fonte: <https://antigravity.google/docs/models#select-orchestrator>

## Abrir a sessão já com o par ativo

A chamada do CLI aceita o nome do modelo desejado logo na largada, e o Orchestrator entra ativo desde o primeiro prompt. A primeira mensagem já sai pelo planejador certo, sem rodada de aquecimento no padrão. Use o comando a seguir ao iniciar o CLI.

Como a escolha do seletor persiste entre sessões, é fácil esquecer o que está ativo. Confira o par informado na abertura, principalmente quando a mesma máquina atende projetos diferentes.

Se a sua conta for Gemini Enterprise, o nome de exibição não resolve: ali o identificador documentado é outro e o par vem fixo. Errar a grafia derruba a chamada.

```
agy --model "Orchestrator (Neon)"
```

Fonte: <https://antigravity.google/docs/models#select-orchestrator>

## Disparar sem abrir a interface

No modo sem interface, a instrução da tarefa vai escrita junto com o modelo escolhido na mesma chamada. A ferramenta executa, devolve o resultado no terminal e encerra sozinha, sem sessão aberta. O comando abaixo é o exemplo da documentação: adicionar validação ao formulário de cadastro e rodar os testes no mesmo disparo, com o Carbon apontado como par daquele comando.

Esse modo abre espaço para automação, mas o agendamento não se comporta como a sessão interativa. Um cron precisa de credenciais já estabelecidas e das permissões certas no ambiente onde roda; onde a sessão interativa funciona, o agendamento pode falhar por falta dessas credenciais.

Dispare apenas com identificador que a sua conta tem. A conferência vem no passo seguinte, porque lá fora não existe menu para corrigir um nome digitado errado.

```
agy -p "Add input validation to the signup form and run the tests." --model "Orchestrator (Carbon)"
```

Fonte: <https://antigravity.google/docs/cli/headless>

## Conferir os nomes liberados para a sua conta

Antes de automatizar, confira o que existe no seu ambiente. O comando a seguir imprime cada identificador de modelo disponível para a conta que está rodando naquele terminal.

A lista não é fixa: Ela acompanha o plano, a organização e o ambiente onde o comando roda. O identificador que funciona na sua conta de teste pode não existir na conta da empresa. Por isso a conferência vem antes de montar script ou tarefa agendada.

Vale guardar a saída como referência do ambiente, porque ela muda quando o plano muda. Copiar de lá é o jeito de não digitar um nome que a ferramenta não reconhece.

```
agy models
```

Fonte: <https://antigravity.google/docs/models#select-orchestrator>

## Esforço avulso não vale para o par

Com o Orchestrator selecionado, o controle de esforço avulso do CLI não se aplica: os níveis do planejador e do executor foram definidos dentro do seletor de modelos, e o conjunto manda. Quem roda o comando a seguir com o par ativo recebe o aviso de que o esforço não é ajustável para aquele par, no formato "Effort isn't adjustable for Orchestrator (Carbon)".

A leitura de arquitetura é simples: Quando dois modelos dividem a mesma rodada, o controle é do par, não de uma peça solta. Para mudar o esforço de um dos papéis, volte ao seletor e ajuste planejador e executor ali.

Fora do Orchestrator, com um modelo único escolhido, o ajuste avulso volta a funcionar, e continua dependendo de o modelo ser ajustável. Essa fronteira entre par e modelo único explica por que o menu que você espera nem sempre aparece.

```
/effort
```

Fonte: <https://antigravity.google/docs/cli/commands/effort>

## Sua chave pessoal de API: por que usar

Raciocínio fundo consome cota, e nem sempre essa cota é sua. Se você entrar com uma conta Google pessoal no app de desktop da Antigravity na versão 2.38.0 ou mais nova, pode adicionar a sua própria chave de API do Google AI Studio para rodar modelos Gemini diretamente contra a Gemini Developer API.

Use essa opção quando quiser que o uso de modelos nas conversas locais seja cobrado direto na sua conta de API, em vez de tirar da cota do plano Antigravity. A chave é salva na sua máquina e aparece mascarada nas configurações, mostrando só os dois últimos caracteres.

A opção tem limites claros: Ela não existe para contas Google Workspace, Gemini Enterprise, Pay As You Go nem contas corporativas gerenciadas, e a definição de chaves não aparece no Antigravity Web, no Android, nas extensões de IDE nem em sessões web abertas pelo CLI. No app, o envio vai direto para a API pública do Gemini Developer API; base de URL personalizada só é aceita no CLI.

Fonte: <https://antigravity.google/docs/models#bring-your-own-gemini-api-key>

## Configurar a chave no app

1. Crie a chave de API no Google AI Studio, em aistudio.google.com/apikey, entrando com a sua conta Google.
2. Entre no app de desktop da Antigravity na versão 2.38.0 ou mais nova com a sua conta Google pessoal: o app exige que você continue logado, diferente do CLI.
3. Abra Settings > Models e localize a seção API Keys, que fica acima de Model Quota.
4. Cole o valor no campo da chave e pressione Enter ou clique fora do campo: o valor é salvo automaticamente. Se quiser descartar um rascunho ainda não salvo, aperte Esc.
5. Clique em Relaunch ao lado do aviso de que a chave está inativa, ou reinicie o app manualmente: sem relançar, nada entra em uso, porque o roteamento é travado na inicialização.
6. Depois do relançamento, o status muda para Active. Active quer dizer que o roteamento foi ativado após reiniciar, não que a chave foi validada: a validação só acontece quando você envia uma solicitação.
7. Envie uma mensagem e confira o seletor nas conversas locais. Com a chave ativa, ele indica que está usando a sua chave de API, com um atalho para voltar às configurações.

Fonte: <https://antigravity.google/docs/models#configure-a-gemini-api-key-in-antigravity-app>

## O que a chave cobre e o que continua no plano

Enquanto a chave estiver ativa, ela sempre tem precedência sobre o plano nos recursos locais suportados. A Antigravity não consome primeiro a cota do plano e não volta automaticamente para ela se a chave atingir limite de requisições, ficar sem cota ou retornar erro de autenticação: as requisições falham até você corrigir ou trocar a chave, ou excluí-la e relançar.

Esse mapa evita descobrir o buraco no meio do trabalho. Conversas remotas na nuvem, modo de voz, ditado e outros recursos que não são de modelo continuam usando a cota do plano e o catálogo de modelos dele.

Não existe botão de pausar nem interruptor por conversa. Para voltar à cota do plano, exclua a chave salva no campo e clique em Relaunch; para usá-la de novo depois, cole e salve novamente e relance. Para substituir a chave salva, cole o novo valor, salve com Enter e clique em Relaunch no aviso de chave anterior em uso.

Há um efeito colateral que pega muita gente: com a chave ativa, as conversas locais só podem usar modelos Gemini disponíveis na Gemini Developer API. Modelos de parceiros, como Claude e modelos da OpenAI, ficam fora das conversas locais até você apagar a chave e relançar.

- Inferência de modelos nas conversas locais: sua chave pessoal, com preço da Gemini Developer API.
- Geração da mensagem de commit: Sua chave pessoal, com preço da Gemini Developer API.
- Conversas remotas na nuvem: Cota do plano Antigravity e o catálogo completo de modelos dele.
- Modo de voz, ditado e outros recursos não relacionados a modelo: cota do plano Antigravity.

Fonte: <https://antigravity.google/docs/models#what-uses-your-api-key-vs-your-antigravity-plan>

## O mesmo princípio em outras ferramentas

Escolher quanto raciocínio cada tarefa recebe não é exclusividade da Antigravity, e comparar ajuda a não confundir controles diferentes. No Copilot Cowork, da Microsoft, a seleção padrão de modelo se chama Auto e, ao escolher um modelo, o Cowork mantém essa seleção no dispositivo em uso até você mudá-la; se voltar para Auto, o Cowork retorna ao modelo padrão. Ali o Auto é o seletor de modelo da Microsoft, outro controle, não um seletor de nível de raciocínio.

A lista de modelos do Cowork também não é fixa: ela reflete os modelos que a sua organização disponibiliza para você, o mesmo princípio de conferir o que a sua conta tem antes de automatizar.

No Copilot Studio, a escolha do modelo se dá conforme o que o agente precisa em velocidade de resposta, qualidade de saída, raciocínio e custo. E a seleção do modelo primário é separada das configurações de deep reasoning (preview), de generative responses (preview) e dos modelos do prompt builder, ou seja, esforço de raciocínio e escolha de modelo são controles distintos lá também.

Fonte: <https://learn.microsoft.com/en-us/copilot/cowork/cowork-models>

## Teste de pronto

Este teste responde à dúvida que mais derruba gente: em que momento a troca de modelo pega. Ele demonstra só o que a documentação confirma.

- [ ] O seletor mostra o nome do modelo ativo ao lado da caixa de prompt, com o nível escolhido marcado.
- [ ] Com o agente trabalhando, mude o modelo e aguarde: o turno em curso fecha com a seleção anterior, sem interrupção.
- [ ] Envie a mensagem seguinte: Ela já responde com a nova seleção.
- [ ] Cancele a execução antes de trocar e reenvie o pedido: dessa vez a nova seleção entra na hora.
- [ ] Trocar o nível isolado no app não interrompe nem reinicia a execução.
- [ ] Compare o tamanho das respostas com cuidado: ele não é prova do esforço gasto. Para comparar velocidade ou cota, rode a mesma tarefa com o mesmo modelo em cada nível.
- [ ] No terminal, o par montado no seletor continua valendo em uma sessão nova.
- [ ] Com a chave pessoal ativa e o app relançado, o status aparece como Active e o seletor das conversas locais indica que está usando a sua chave de API.

Fonte: <https://antigravity.google/docs/models#select-a-model>

## Erros comuns e cuidados

Quase todos os tropeços deste fluxo vêm de esperar comportamento imediato de algo que é por mensagem, ou de assumir que o plano da sua conta é o plano de outra pessoa.

- Modelo acinzentado no menu é modelo de plano pago, exibido para referência: escolha um liberado para a sua conta.
- O Gemini 4 Neon não existe nos planos Free nem Plus. O Helium está liberado nesses dois e é o padrão em Free, Google AI Plus e no teste padrão do Google AI Pro.
- Trocar de modelo com o agente rodando não muda o turno em curso. Não é falha da ferramenta: a próxima mensagem usa a nova seleção.
- Subir o nível não garante que um modelo solo faça uma fase formal de plano antes de editar. Esse fluxo de planejar e entregar ao executor é do Orchestrator.
- Não trate latência nem economia de cota como resultado garantido ao mudar de nível. Meça a mesma tarefa com o mesmo modelo em cada nível.
- No Gemini Enterprise o par vem fixo, com Gemini 4 Carbon em High como planejador e Gemini 4 Hydrogen em High como executor; o identificador documentado é gemini-pro-orchestrator.
- O submenu do planejador, as configurações do Orchestrator e a escolha por conversa só existem no Google AI Pro e no Ultra. A presença ou a ausência dele não é prova da situação de pagamento da conta.
- Antes de script ou agendamento, confira os identificadores na sua conta: nome fora da lista derruba a chamada, e no cron não há menu para corrigir.
- O agendamento não se comporta como a sessão interativa: o ambiente do cron precisa de credenciais estabelecidas e das permissões certas.
- Status Active na chave não significa chave validada. A validação acontece quando você envia uma solicitação; chave inválida, revogada ou sem acesso a um modelo faz a requisição falhar.
- Não há retorno automático para a cota do plano quando a chave falha: as requisições falham até você corrigir, trocar ou remover a chave e relançar.
- Com a chave ativa, modelos de parceiros somem das conversas locais até você apagar a chave e relançar.
- O mesmo modelo nos dois papéis do Orchestrator, no mesmo nível de raciocínio, roda direto sem hand-off; em níveis diferentes a entrega entre os dois acontece.
- A chave é salva por usuário do sistema operacional, não por conta Google, e só é ativada quando você está logado com uma conta pessoal elegível. Não mostre a chave inteira em gravação de tela.
- A escolha do planejador pelo submenu vale para a conversa local atual e não substitui os padrões salvos nas configurações.

Fonte: <https://antigravity.google/docs/models#limitations>

## Glossário

- Orçamento de raciocínio: Quanto o modelo pode pensar antes e durante a execução; é o que os níveis controlam.
- Nível de raciocínio: A configuração Low, Medium, High ou Extra escolhida no seletor de modelo.
- Extra High: O degrau de profundidade máxima que o nível Extra configura; no terminal ele aparece como xhigh.
- Seletor de modelo: O menu abaixo da caixa de prompt da conversa, onde você escolhe modelo e nível.
- Orchestrator: Opção do seletor que emparelha um planejador e um executor na mesma conversa, com um agente só.
- Planejador: O modelo maior que explora o código, escreve o plano, resolve ambiguidades e revisa o progresso.
- Executor: O modelo mais rápido que pesquisa, edita arquivos, roda builds e testes e verifica o resultado contra o plano.
- Hand-off: A entrega do controle de um modelo para o outro dentro da mesma resposta.
- Janela de contexto: A quantidade de conteúdo que o modelo consegue considerar de uma vez; o Gemini 4 Neon traz até 512 mil tokens.
- Token: Unidade de texto que o modelo processa; é a base de medição de contexto e de consumo.
- CLI: A interface de linha de comando da Antigravity, onde o par se monta dentro do seletor.
- Modo sem interface: Execução em que a tarefa e o modelo vão na mesma chamada, o resultado volta no terminal e o processo encerra sozinho.
- Chave de API pessoal: Chave do Google AI Studio ligada ao app de desktop, que cobra o uso dos modelos em conversas locais na sua conta de API em vez da cota do plano.
- Cota do plano: O uso que a sua assinatura Antigravity cobre, incluindo conversas remotas, voz e ditado.
- Subagentes, Swarm, Boost e Teamwork: Mecanismos de múltiplos agentes trabalhando em paralelo ou se revisando, diferentes do emparelhamento do Orchestrator.

Fonte: <https://antigravity.google/docs/models>

## Plano de 7 dias

- Dia 1: Abra o seletor de modelo e classifique as tarefas da sua semana nos dois grupos: texto curto e correção rápida, e decisão de arquitetura ou caça-bug.
- Dia 2: Rode uma tarefa leve em Low e a mesma tarefa em High com o mesmo modelo, e compare o que mudou. Meça, não suponha.
- Dia 3: Numa tarefa de vários arquivos, use High ou Extra e confira se o seletor fica marcado com a escolha.
- Dia 4: Mende o par no app em Settings > Models, na área do Orchestrator, e confira o planejador e o executor salvos.
- Dia 5: Monte o mesmo par no terminal com o seletor de modelos, usando as setas para o planejador e Tab para o executor, e confirme com Enter.
- Dia 6: Rode a listagem de modelos da sua conta e dispare uma tarefa curta em modo sem interface, com o identificador copiado dessa lista.
- Dia 7: Teste o momento da troca, uma tarefa longa, troca de modelo no meio da execução e comparação entre deixar a rodada fechar e cancelar antes de reenviar.

Fonte: <https://antigravity.google/docs/models>

## Para onde ir depois

O próximo passo natural é medir na sua rotina o que cada nível entrega, em vez de assumir. Separe os dois grupos de tarefa, mantenha a mão rápida no serviço leve e suba o nível só quando o problema pedir fundo. O Orchestrator é a sugestão do Google para o trabalho diário quando ele está disponível no seu plano.

- Documentação de modelos da Antigravity: Https://antigravity.google/docs/models
- Comando de esforço no CLI: Https://antigravity.google/docs/cli/commands/effort
- Modo sem interface no CLI: Https://antigravity.google/docs/cli/headless
- Subagentes: Https://antigravity.google/docs/subagents
- Swarm: Https://antigravity.google/docs/swarm
- Boost: Https://antigravity.google/docs/boost
- Teamwork: Https://antigravity.google/docs/teamwork

Fonte: <https://antigravity.google/docs/models>

## Além do vídeo

- Onde a chave fica salva: Em macOS e Windows no gerenciador de credenciais ou keychain do sistema, sob o serviço antigravity.byok; em Linux, em um arquivo com permissão 0600 em ~/.config/antigravity/byok-secrets.json.
- A chave salva vale por login do usuário do sistema operacional, não por conta Google, e só é ativada quando você está logado com uma conta pessoal elegível.
- Ver o status da chave e salvar ou excluir chaves está bloqueado pelo Controle Remoto.
- No app não há endpoint personalizado: As requisições vão direto para a API pública do Gemini Developer API, e base de URL compatível com Gemini (GOOGLE_GEMINI_BASE_URL) é aceita só no CLI, junto de modelProvider e GEMINI_API_KEY.
- Para trocar a chave salva, cole o novo valor no campo, pressione Enter e clique em Relaunch no aviso de chave anterior em uso.
- Para voltar ao plano, clique no ícone de lixeira no campo da chave e em Relaunch no aviso de chave ainda ativa; para usar a chave de novo, cole e salve novamente e relance.
- Com a chave ativa, o seletor das conversas locais mostra que está usando a sua chave de API, com um atalho de gerenciamento que volta para Settings > Models > API Keys.
- O Gemini 4 Neon aparece no topo do seletor em todo plano que o inclui e é o modelo padrão de conversas novas quando você ainda não escolheu modelo.
- Cada planejador e cada executor também aparece como opção avulsa no seletor de modelo, conforme o plano.
- A tabela de planos traz modelos que não entram neste fluxo, como Gemini 4 Argon e Gemini 3.8, 3.7 e 3.6 Flash, disponíveis só em Gemini Enterprise.
- Claude Sonnet 5.5 e Claude Opus 5.5 com raciocínio aparecem no Google AI Pro apenas em assinaturas não gratuitas, e o Google mostra limites semanais e de cinco horas para modelos Gemini e para modelos Claude.
- A ferramenta de imagem generativa usa o Nano Banana 2 quando o agente produz mockup de interface, gera imagens para página ou aplicação, cria diagramas de sistema ou arquitetura.
