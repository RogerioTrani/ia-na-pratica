# Jules fica com a tarefa que você empurrou para amanhã

_2026-12-27 · reportagem_

O Jules é o agente de código assíncrono do Google: você mostra o repositório no GitHub, escreve o pedido e ele trabalha numa máquina virtual na nuvem, devolvendo o diff das mudanças para a sua revisão. Esta apostila percorre a lista de tarefas que a página apresenta, Bug Fixing, Version Bump, Tests, Fixing Jed's Code e Feature Building, e explica o que cada uma significa na prática, com o caminho inteiro entre o pedido e a decisão de mesclar. Você vai aprender a ler o plano antes de qualquer linha mudar, a revisar o diff pelas dependências e pelo resultado dos testes e a separar os três momentos diferentes que são revisar, abrir pull request e fazer merge. As duas contas que mandam no uso, a janela móvel de 24 horas e o limite de tarefas simultâneas, aparecem com os números de cada plano, para você escolher com critério. No fim, sai com a primeira tarefa delegável já definida: a menor da sua semana, com resultado esperado e teste que prova que passou.

## Como usar esta lista

Esta lista reúne as tarefas que a página do Jules apresenta como o trabalho que ele assume: Bug Fixing, Version Bump, Tests, Fixing Jed's Code e Feature Building. Em comum, elas são tarefas necessárias e sem glamour, que ficam para amanhã, sem exigir sofisticação técnica. A lista serve para quem já trabalha com repositório no GitHub e quer tirar esse pedaço do caminho sem perder o controle do que entra no projeto.

O Jules é um agente de código assíncrono. Assíncrono quer dizer que o trabalho não acontece na sua frente, ocupando sua máquina e sua atenção: você faz o pedido, ele busca o repositório, clona numa máquina virtual na nuvem e volta com o diff das mudanças para a sua revisão. A decisão de aprovar, abrir pull request e mesclar continua sua.

Leia as cinco seções de tarefas para saber o que dá para delegar, depois as seções do fluxo (pedido, plano, diff, pull request) e as de limite (planos e paralelismo), que determinam o volume que você pode mandar de uma vez. Um aviso que atravessa tudo: os números citados nas seções de fluxo, arquivos, versões de biblioteca, vêm da demonstração publicada na página do Jules. São o tamanho daquele projeto de exemplo, não uma previsão para o seu.

Fonte: <https://jules.google>

## Por onde começar

A sequência abaixo é o caminho que a própria página mostra, do pedido à publicação, ajustada para o primeiro uso. Cada item diz o que fazer e o que você deve ver na tela para saber que deu certo.

1. Abra jules.google, escolha o repositório no GitHub e marque o ramo que vai receber o trabalho: o projeto e o ramo selecionados aparecem na tela, como o ramo `main` na demonstração da página.
2. Escreva o pedido com detalhe, dizendo o resultado esperado e o critério que define o fim da tarefa: o escopo em texto é o que o agente usa para montar o plano.
3. Escolha, para o primeiro teste, a menor tarefa que você empurrou nesta semana, com teste que diga se passou: o resultado fica conferível em poucos minutos, sem depender de contexto que só você tem.
4. Leia o plano antes de autorizar qualquer mudança: na demonstração, o plano informa quantos arquivos serão atualizados (22) antes de o código ser tocado, e o trabalho segue depois da sua resposta.
5. Revise o diff que volta, olhando as dependências afetadas e o resultado dos testes: a aprovação acontece na tela do Jules, sem nada descer para o seu computador.
6. Se a tarefa pedir pull request, aprove, faça o merge no ramo escolhido e publique no GitHub: o time passa a ver no repositório tudo o que mudou.

Fonte: <https://jules.google>

## Bug Fixing — correção de bug

Corrigir bug é descrever um comportamento que está errado hoje e outro que deveria acontecer, e mexer no código até a diferença desaparecer. É a tarefa mais fácil de delegar justamente porque o critério de pronto costuma caber em duas linhas: o sintoma, o resultado esperado e o teste que prova a mudança.

O que consome tempo num bug pequeno é o contexto: procurar onde o comportamento nasce, entender o que mais depende daquele trecho e conferir se a correção não quebrou outra coisa. O agente faz essa parte de procura e proposta numa máquina virtual na nuvem, sobre uma cópia do seu repositório, e devolve o resultado como diff, que é a lista legível das linhas que entraram e saíram.

Escolha bugs com reprodução clara, aqueles em que você sabe escrever o que acontece e o que deveria acontecer. Bug que ninguém consegue reproduzir precisa da sua investigação antes de qualquer delegação.

- Tecnologia: O pedido é feito em jules.google sobre um repositório do GitHub e um ramo; na demonstração da página, o plano é montado com o Gemini 3 Pro e a entrega chega como diff para revisão.
- Como começar: Escreva o comportamento esperado e o teste que prova que passou, e mande primeiro num ramo de trabalho, separado do ramo que o time usa.
- O que conferir antes de aprovar: O diff e o resultado dos testes. O merge é decisão sua.

Fonte: <https://jules.google/docs/>

## Version Bump — subida de versão

Subir versão de dependência é trocar o número de uma biblioteca que o projeto usa por uma versão mais nova. Parece pouco, e por isso mesmo fica para depois: a mudança pode arrastar ajustes em vários arquivos, e o risco aparece semanas depois, quando ninguém lembra por que aquela linha mudou.

A demonstração da página mostra exatamente esse tipo de pedido. O projeto de exemplo, `@kathy/flipdisc`, tem o Next.js levado para a versão 15 e é convertido para o app directory, a estrutura nova. O plano resultante aponta 22 arquivos a atualizar, e o diff mostra a dependência saindo de 10.2.3 e entrando em 15.4.5, com React e react-dom parados na 19.1.1. São números daquele projeto de exemplo, e a conversão para o app directory é demonstração, não receita para o seu projeto.

Para delegar bem uma subida de versão, peça uma dependência por vez, com a versão destino escrita no pedido, e trate migração de estrutura como trabalho separado. A revisão do diff, nesse caso, começa pelo bloco de dependências: é ali que se vê o que mudou de verdade.

- Tecnologia: A lista de dependências do projeto é o ponto de controle; o diff mostra linha por linha o que saiu e o que entrou.
- Como começar: Escolha uma dependência isolada do seu projeto, escreva a versão que você quer ver no lugar da atual e peça o teste que cubra o uso dela.
- Quando escolher: Atualização pontual de biblioteca, não a migração inteira de um projeto no primeiro teste.

```
10 "dependencies": {
11 - "next": "10.2.3",
11 + "next": "15.4.5",
12 "react": "19.1.1",
13 "react-dom": "19.1.1"
14 }
```

Fonte: <https://jules.google>

## Tests — escrita de teste

Teste é código cujo trabalho é responder a uma pergunta simples: o comportamento esperado aconteceu ou não. Quando uma tarefa chega com teste, o critério de pronto deixa de ser opinião e passa a ser algo que roda e diz se passou.

Delegar a escrita de testes tem uma vantagem dupla: você ganha a cobertura que estava adiando e ganha a régua que vai conferir as próximas tarefas delegadas, inclusive as de correção de bug e subida de versão. O teste escrito hoje é o que torna a revisão de amanhã mais rápida.

O ponto sensível é o critério. Se você descreve só a função a cobrir, o teste pode ficar verde sem provar nada do que importa. Escreva no pedido a situação que o teste deve garantir, o caso errado de hoje e o comportamento certo esperado, e leia o diff para conferir se ele cobre o caminho de falha, e não apenas o caminho feliz.

- Tecnologia: O pedido de teste entra pelo mesmo caminho das outras tarefas, em jules.google, sobre o repositório e o ramo escolhidos.
- Como começar: Escolha um trecho que hoje é conferido à mão, descreva o comportamento que o teste deve provar e revise o diff antes de aprovar.
- O que muda para você: Toda tarefa seguinte passa a ter como dizer se passou, sem depender de você rodar o projeto inteiro na cabeça.

Fonte: <https://jules.google/docs/>

## Fixing Jed's Code — o código que outra pessoa deixou

A página batiza essa tarefa com o nome de um colega hipotético, e a piada é o ponto: é o código que outra pessoa deixou para trás. Trecho sem dono, meia implementação, ajuste feito às pressas que ficou morando no repositório. Ninguém quer abrir.

Essa tarefa consome tempo de um jeito particular: antes de mudar qualquer linha, é preciso ler, entender a intenção original e descobrir o que mais depende daquele pedaço. É exatamente o tipo de trabalho de leitura e proposta que o agente faz na máquina virtual, sobre a cópia clonada do repositório, devolvendo o resultado em diff, que é também a melhor forma de entender o que aquele código estava fazendo, porque só entra na revisão o que precisa mudar.

Escolha pontos isolados e com sintoma conhecido: um comportamento estranho que aparece, uma função duplicada, um ajuste pendente. O que exige uma decisão de produto, ou conhecimento que só existe na conversa que você teve com quem escreveu, continua com você.

- Tecnologia: O agente busca o repositório e clona numa máquina virtual na nuvem, fora do seu computador, antes de propor qualquer edição.
- Como começar: Aponte no pedido o arquivo ou o comportamento que está errado e mantenha o critério de pronto no teste.
- Quando escolher: Código órfão com sintoma claro, em área que você consegue revisar linha por linha.

Fonte: <https://jules.google>

## Feature Building — construção de feature

Construir feature nova é a tarefa mais larga da lista: em vez de ajustar um ponto, cria-se comportamento novo, que costuma tocar rotas, componentes, dados e testes ao mesmo tempo. Por isso, é a que mais depende de um pedido bem escrito, com o resultado esperado declarado desde o começo.

A etapa de plano é o que torna isso administrável. Antes de mexer no código, o agente mostra o tamanho do trabalho, na demonstração da página, são 22 arquivos para atualizar. Nesse momento você decide se o escopo é o que você queria, se falta alguma coisa ou se é grande demais para uma entrega só, e responde antes de o trabalho seguir.

Boa prática: Quebre a feature em pedidos que possam ser revisados separadamente. Diff grande demais é diff que ninguém revisa de verdade, e a revisão é a parte que continua sendo sua.

- Tecnologia: O plano é montado com o Gemini 3 Pro na demonstração e a entrega chega como diff, com as linhas que entraram e saíram em cada arquivo.
- Como começar: Descreva a feature como comportamento visível, não como lista de arquivos, e defina o teste que prova que ela funciona.
- Quando escolher: Feature com critério de pronto claro e área do projeto que você consegue revisar.

Fonte: <https://jules.google>

## Do pedido ao plano: repositório, VM na nuvem e o tamanho do trabalho

Depois do pedido, o Jules busca o repositório no GitHub e clona numa máquina virtual na nuvem. Isso muda a natureza do trabalho: nada precisa ser instalado ou baixado na sua máquina para o agente atuar, e o que ele mexe é uma cópia, não o seu ambiente de desenvolvimento. Sua máquina continua no que você estava fazendo enquanto a tarefa anda.

Nessa cópia, ele monta o plano. Na demonstração da página, o plano é feito com o modelo mais novo do Gemini, o Gemini 3 Pro, e declara antes de qualquer edição quantos arquivos serão atualizados: 22. O número é uma informação sobre aquele projeto de exemplo, e o que ele ensina é o princípio, o plano existe para você ver o tamanho e o alcance do trabalho antes de ele acontecer, não depois.

O pedido pode entrar por dois caminhos: No site, escolhendo repositório, ramo e escrevendo o texto com detalhe, ou pelo GitHub, marcando a issue com a label `jules`. A leitura do plano e a resposta de continuação vêm em seguida, e é ali que o escopo é aceito ou cortado.

- O bloco abaixo é o pedido exatamente como a página o mostra: a primeira linha é a seleção de projeto e ramo, a segunda é o texto do pedido.
- Reproduza a forma, não o conteúdo: O exemplo converte um projeto específico para o app directory, e isso é demonstração.

```
@kathy/flipdisc main
Can you bump the version of next.js to v15 and convert the project to use app directory?
```

Fonte: <https://jules.google>

## A volta: o diff, as dependências e os testes

O diff é a lista das linhas que entraram e saíram em cada arquivo tocado. Ele é o documento de revisão: não é preciso executar o projeto, abrir o editor ou baixar nada para saber o que mudou, porque a mudança está descrita linha por linha, no formato em que o sinal de menos marca o que saiu e o de mais marca o que entrou.

Antes de aprovar, duas leituras valem mais que o resto. A primeira é o bloco de dependências: é ali que se vê se uma biblioteca mudou de versão e se entrou alguma que você não pediu. A segunda é o resultado dos testes: é o sinal de que a mudança foi exercitada, e não apenas escrita. Somando as duas, você aprova com base no que o projeto faz, não no tamanho do diff.

A revisão inteira acontece na tela do Jules. Nada disso precisa descer para o seu computador, o que desce, e quando desce, é decidido no passo seguinte, no pull request e no merge.

- Comece pelos arquivos listados no plano: Se algo fora do escopo apareceu no diff, pergunte antes de aprovar.
- Depois, leia as dependências afetadas e compare a versão que saiu com a que entrou.
- Por último, confira o resultado dos testes daquela rodada antes de aprovar qualquer edição.

Fonte: <https://jules.google/docs/>

## Pull request e merge são etapas separadas

![Revisar, abrir o pull request e mesclar são três momentos diferentes.](figuras/10-pull-request-e-merge-sao-etapas-separada.png)

_Revisar, abrir o pull request e mesclar são três momentos diferentes._

Revisar, abrir pull request e mesclar são três momentos diferentes, e misturá-los é o erro mais comum quando alguém começa a usar um agente de código. O pull request é o pedido formal para as mudanças entrarem no projeto: é a peça que documenta o que mudou e permite que o time veja e discuta. No fluxo do agente, ele cria o pull request com as mudanças.

A decisão depois disso continua sua: Você aprova, faz o merge no ramo que escolheu e publica no GitHub, onde o time vê tudo o que mudou. O agente cria o pull request, mas não substitui a sua aprovação.

Um detalhe que evita susto: Abrir o pull request não publica a aplicação. A publicação vem depois, no fluxo do seu repositório, e depende de como seu projeto foi configurado para ir ao ar.

- Sequência correta: Ler o diff, aprovar, deixar o Jules criar o pull request, fazer o merge no seu ramo, publicar.
- Se você não quer que nada entre no projeto principal, revise e pare no diff: nada foi mesclado e nada foi publicado.

Fonte: <https://jules.google/docs/>

## Os planos: 15, 100 e 300 tarefas por janela móvel de 24 horas

![Teto de tarefas por janela móvel de 24 horas em cada plano.](figuras/11-os-planos-15-100-e-300-tarefas-por-janel.png)

_Teto de tarefas por janela móvel de 24 horas em cada plano._

Cada plano tem teto de tarefas em uma janela móvel de 24 horas. A distinção importa porque ela não acompanha o calendário: não zera à meia-noite. As tarefas contam nos últimos 24 horas de uso, então uma rajada de pedidos de manhã ocupa espaço na fila até o dia seguinte.

O plano gratuito libera 15 tarefas nessa janela, o Jules no Pro sobe para 100 e o Jules no Ultra vai a 300, descrito na página para quem roda agentes em escala. São tarefas abertas, não linhas de código nem arquivos: uma correção pontual e uma feature que toca 22 arquivos ocupam o mesmo espaço na contagem. Por isso, a conta que você precisa fazer é de frequência de pedidos, e não de tamanho.

Antes de escolher, conte quantas tarefas reais você abre em um intervalo de 24 horas típico da sua semana. O que esses números não dizem, por si só, é a velocidade de cada tarefa nem quantas delas terminam aprovadas: elas cobrem o envio, e a revisão continua sendo o seu gargalo.

- Gratuito: 15 tarefas por janela móvel de 24 horas, apresentado na página como porta de entrada para tarefas reais de código.
- Jules no Pro: 100 tarefas por janela móvel de 24 horas, descrito para quem programa todo dia e quer ficar no fluxo.
- Jules no Ultra: 300 tarefas por janela móvel de 24 horas, descrito para quem roda agentes em escala.

Fonte: <https://jules.google/docs/usage-limits/>

## Paralelismo: 3, 15 e 60 tarefas simultâneas

![Quantas tarefas rodam ao mesmo tempo em cada plano.](figuras/12-paralelismo-3-15-e-60-tarefas-simultanea.png)

_Quantas tarefas rodam ao mesmo tempo em cada plano._

O limitante que costuma doer mais cedo é o paralelismo: quantas tarefas rodam ao mesmo tempo. É uma conta separada da janela de 24 horas. Você pode ter folga no total do dia e ainda assim ficar esperando uma tarefa acabar para mandar a próxima, se o teto de execução simultânea já estiver ocupado.

O plano gratuito roda 3 tarefas simultâneas e é apresentado na página como movido pelo Gemini 2.5 Pro. No Pro, o teto sobe para 15 e, no Ultra, para 60, descrito para fluxos massivamente paralelos. Nos planos pagos, a página descreve acesso maior ou prioritário aos modelos mais novos, começando pelo Gemini 3 Pro. Importante: o plano não define qual modelo executa cada tarefa, o que ele muda é o acesso, não a escolha garantida por tarefa.

Na prática, o paralelismo é o que permite mandar três correções de uma vez e seguir trabalhando no que você quer escrever, enquanto cada uma anda na sua máquina virtual na nuvem.

- Gratuito: 3 tarefas simultâneas, com o plano descrito na página como movido pelo Gemini 2.5 Pro.
- Jules no Pro: 15 tarefas simultâneas, com acesso maior aos modelos mais novos, começando pelo Gemini 3 Pro.
- Jules no Ultra: 60 tarefas simultâneas, com acesso prioritário aos modelos mais novos, começando pelo Gemini 3 Pro.
- Confira sempre as duas contas: Tarefas na janela de 24 horas e tarefas rodando juntas. Elas se esgotam em ritmos diferentes.

Fonte: <https://jules.google/docs/usage-limits/>

## A label `jules` numa issue: a tarefa entra na fila sem sair do GitHub

Quem trabalha com issue, a tarefa aberta dentro do repositório, tem um caminho curto: marcar a issue com a label `jules` coloca o trabalho na fila do agente sem sair do GitHub. A etiqueta funciona como uma ordem de serviço: a discussão, o histórico e o contexto já estão ali, escritos para pessoas, e o pedido não precisa ser redigido de novo em outra tela.

Esse caminho depende do repositório estar ligado ao Jules. Antes de contar com ele, confira a integração daquele repositório e as permissões que ela tem, porque um repositório sem integração ativa simplesmente não atende à etiqueta. É um passo de configuração, e não algo que valha automaticamente para todo projeto da sua conta.

Os dois caminhos não se excluem: O site é melhor quando o pedido precisa ser escrito do zero, com detalhe; a issue é melhor quando a tarefa já está documentada e discutida no repositório. Nos dois casos, o resto do fluxo é o mesmo, plano, diff, e a sua decisão sobre o pull request e o merge.

- Onde fazer: No repositório do GitHub, criando ou abrindo a issue e aplicando a label `jules`.
- O que verificar antes: Se o Jules está ligado àquele repositório e com quais permissões.
- Resultado esperado: A tarefa entra na fila a partir do que já está escrito na issue.

Fonte: <https://jules.google>

## Como saber que a tarefa chegou pronta

- [ ] O plano chegou antes de qualquer edição de código e você respondeu a ele: se a lista de arquivos é maior que o pedido, o escopo é corrigido aí, antes de o trabalho seguir.
- [ ] O diff aparece com as linhas que entraram e saíram em cada arquivo do escopo, inclusive no bloco de dependências.
- [ ] A versão da dependência no diff é a que você pediu no pedido, e nenhuma biblioteca extra entrou sem você notar.
- [ ] O resultado dos testes está visível na revisão, e você o leu antes de aprovar qualquer edição.
- [ ] A revisão inteira foi feita na tela do Jules, sem nada baixado no seu computador.
- [ ] Quando a tarefa pede pull request, ele aponta para o ramo escolhido, e o merge e a publicação acontecem depois, no fluxo do seu repositório.

Fonte: <https://jules.google/docs/>

## Cuidados

Antes de confiar no resultado, separe o que a ferramenta entrega do que é julgamento seu. O diff, o plano e o resultado dos testes são fatos conferíveis na tela. Se aquela mudança serve ao seu projeto é uma decisão humana, e ela continua sendo a etapa que define a qualidade do que entra.

As armadilhas abaixo são as que mais aparecem no primeiro uso de um agente assíncrono.

- Os números da demonstração não são previsão: os 22 arquivos, a saída do Next.js 10.2.3, a chegada na 15.4.5 e o React parado na 19.1.1 pertencem ao projeto de exemplo da página.
- A migração mostrada é demonstração, não receita: converter um projeto inteiro para o app directory não é o primeiro teste recomendado; comece pela menor tarefa da semana, com critério e teste.
- A cota não zera à meia-noite: 15, 100 e 300 tarefas valem para uma janela móvel de 24 horas.
- Paralelismo é outra conta: 3, 15 e 60 tarefas simultâneas são o teto de execução conjunta, separado da janela de 24 horas.
- O modelo varia com o plano: o gratuito usa o Gemini 2.5 Pro e os pagos dão acesso maior aos mais novos, começando pelo Gemini 3 Pro.
- A label `jules` só vale onde a integração existe: confira a integração e as permissões do repositório antes de contar com esse caminho.
- Depois que você revisa o diff, o Jules cria um pull request com as mudanças, e o merge continua sendo sua decisão.
- Abrir o pull request não publica a aplicação: a publicação vem depois, no fluxo do seu repositório.
- O trabalho acontece numa máquina virtual na nuvem, sobre uma cópia clonada do repositório: nada é alterado no seu ambiente enquanto você revisa.

Fonte: <https://jules.google/docs/usage-limits/>

## Glossário

- Agente de código assíncrono: Programa que recebe uma tarefa de programação, trabalha sem depender de você acompanhar cada passo e devolve as alterações para revisão.
- Repositório: A pasta do projeto no GitHub, com o código e o histórico das mudanças.
- Ramo (branch): Uma linha de trabalho dentro do repositório; o `main`, citado na demonstração, é o ramo base do projeto de exemplo.
- Issue: Tarefa aberta e discutida dentro do repositório no GitHub.
- Label: Etiqueta aplicada à issue para organizá-la; a label `jules` coloca a tarefa na fila do agente, onde a integração está ligada.
- Diff: A lista das linhas que entraram e saíram em cada arquivo tocado pela mudança.
- Pull request (PR): O pedido formal para as mudanças entrarem no projeto.
- Merge: A ação de incorporar as mudanças aprovadas ao ramo escolhido.
- Publicação: O passo que vem depois do merge, no fluxo do seu repositório; abrir o pull request não faz isso.
- Dependência: Biblioteca externa que o projeto usa, registrada no bloco `"dependencies"` mostrado no diff.
- Cloud VM (máquina virtual na nuvem): A máquina onde o Jules clona o repositório e executa o trabalho, fora do seu computador.
- Janela móvel de 24 horas: A contagem de tarefas nos últimos 24 horas de uso, que não zera à meia-noite.
- Tarefas simultâneas (paralelismo): Quantas tarefas o plano deixa rodando ao mesmo tempo.
- App directory: A estrutura de projeto citada no exemplo, para a qual a demonstração converte o projeto.
- Teste de aceitação: O teste que diz se a tarefa passou, escrito junto com o critério de pronto.
- Gemini 2.5 Pro e Gemini 3 Pro: Os modelos citados na página, o gratuito apresentado como movido pelo Gemini 2.5 Pro e o plano da demonstração montado com o Gemini 3 Pro.

Fonte: <https://jules.google>

## Para onde ir depois

Aproveite o que já está decidido: Você conhece a lista de tarefas delegáveis, o caminho entre o pedido e o merge e as duas contas de limite. O próximo passo é transformar isso em fila.

Comece pequeno e feche o ciclo uma vez por completo. Um único pedido pequeno, revisado do plano ao merge, ensina mais sobre o seu fluxo de trabalho do que dez tarefas grandes delegadas sem critério.

- Abra jules.google e refaça mentalmente a demonstração, repositório, ramo, pedido, plano com 22 arquivos, diff, pull request, comparando cada etapa com a sua lista de tarefas.
- Escolha a menor coisa que você empurrou nesta semana e escreva duas linhas: o resultado esperado e o teste que prova que passou.
- Mande esse pedido num ramo de trabalho, leia o diff e rode os testes antes de mesclar.
- Antes de usar a label `jules` numa issue, confira a integração e as permissões do repositório em https://jules.google/docs/.
- Compare os planos em https://jules.google/docs/usage-limits/ contando quantas tarefas você abre em uma janela de 24 horas e quantas precisa rodar juntas.
- Depois da primeira entrega, monte a fila de delegação: bugs com teste claro, subidas de versão isoladas e código deixado por outra pessoa são os candidatos naturais.
- No time, deixe claro em qual ramo o merge acontece e quem revisa o diff, para que o histórico no GitHub continue legível para todo mundo.

Fonte: <https://github.com>

## Além do vídeo

- A frase da página sobre escalar o uso, "from quick fixes to fully async, multi-agent development", que abre o bloco de planos.
- Os subtítulos de cada plano na página: "Get started with real coding tasks", "For devs who ship daily and want to stay in the flow" e "For builders who run agents at scale".
- Os textos da interface da etapa de plano e de aprovação, como "Here is my plan", "Update 22 Files" e "That looks good. Continue!", que são transcrição da tela, não conteúdo novo.
- Os links de Terms of Service e Privacy Policy no rodapé da página.
- A marca `@kathy/flipdisc` aparece só no bloco copiado do pedido de exemplo, sem espaço próprio para explicar o projeto de demonstração.
