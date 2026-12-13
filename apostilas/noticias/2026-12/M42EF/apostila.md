# Mostre a rotina uma vez e o Kimi Work repete

_2026-12-13 · noticia_

Esta apostila explica a atualização do Kimi Work que conecta a mais de 30 apps de produtividade e traz o Record-to-Skill, função que grava uma rotina demonstrada uma vez e a repete quando você pedir. Você vai entender como a gravação vira uma Skill, quais apps e categorias entram no fluxo e por que a disponibilidade de cada conector depende do sistema e da autorização da conta. No fim, terá um passo a passo para testar a primeira rotina com um projeto pequeno, como o resumo semanal, e saberá o que conferir antes de depender dela.

## O fato

A Moonshot AI anunciou que o Kimi Work agora se conecta a mais de 30 apps de produtividade. A atualização reúne conexões com chats, e-mails, reuniões, documentos e gerenciadores de tarefas, e inclui uma função nova chamada Record-to-Skill, que aprende uma rotina quando você a demonstra.

A proposta é reduzir a troca constante entre programas. Em vez de passar pelos mesmos cliques em cada ferramenta, você faz o fluxo uma vez e o Kimi passa a executá-lo quando você chamar.

## Por que isso importa

Muitas tarefas de escritório se repetem quase do mesmo jeito toda semana: integrar um colega novo, fechar o resumo de um projeto, responder a uma thread de e-mail de cliente, preparar a pauta de uma reunião. Em todas, a parte mecânica (abrir programas, procurar arquivos, copiar dados) toma tempo que poderia ir para a decisão em si.

Para entender a novidade, vale separar três conceitos. Uma Skill é um fluxo salvo: uma sequência de ações que pode ser executada de novo sem que você refaça cada passo. Um conector, ou plugin, é a ligação entre o Kimi e um app de terceiros, feita com a sua autorização. A automação é o resultado de juntar os dois: a sequência de ações passa a acontecer nos apps que você já usa.

## Record-to-Skill: como funciona

![Record-to-Skill: você demonstra a rotina, as ações são gravadas e viram uma Skill.](figuras/03-record-to-skill-como-funciona.png)

_Record-to-Skill: você demonstra a rotina, as ações são gravadas e viram uma Skill._

O Record-to-Skill registra as ações que você executa enquanto mostra a rotina ao Kimi. Você demonstra o fluxo uma vez, e a ferramenta guarda cada ação na ordem em que aconteceu. A partir dessa sequência, o Kimi cria uma Skill reutilizável.

A Moonshot AI cita como exemplos a integração de um novo colega e a elaboração de um resumo semanal. Qualquer rotina repetitiva pode entrar, desde que você consiga demonstrá-la do início ao fim. Quanto mais clara for a sequência que você mostra, mais previsível tende a ser a execução depois.

```
/
```

## Como chamar a Skill

Depois de criada, a Skill fica disponível para ser chamada. Na próxima vez que precisar da rotina, você digita a barra e escolhe a Skill salva. O Kimi executa a sequência que você gravou, sem que você repita os cliques.

O uso da barra não é o único jeito de escolher ferramentas. Segundo a Moonshot AI, o Kimi escolhe o plugin adequado para a tarefa, mas você também pode selecionar um manualmente, usando a barra ou o sinal de mais.

```
+
```

## Conexões com os apps

![O Kimi conectado a apps de tarefas, clientes, quadros e arquivos citados no anúncio.](figuras/05-conexoes-com-os-apps.png)

_O Kimi conectado a apps de tarefas, clientes, quadros e arquivos citados no anúncio._

Para que a rotina toque nos seus programas, o Kimi precisa estar conectado a eles. A atualização amplia essa lista e organiza os conectores em categorias. Para quem trabalha com tarefas, o Asana, o Jira, o ClickUp e o Trello permitem acompanhar o andamento de projetos. Para quem atende clientes, o Salesforce permite consultar contas, e o Zendesk e o Intercom permitem resumir chamados.

Há ainda conectores para ideias e quadros, como o Miro e o Notion, e para arquivos, como Google Drive e OneDrive. O Kimi também pode usar, segundo o anúncio, um site favorito ou um repositório do GitHub como plugin próprio, o que amplia o alcance para ferramentas que não estão na lista oficial.

## E-mails e agenda

Com o Gmail, o Outlook ou qualquer caixa de correio IMAP, o Kimi acompanha a conversa inteira de uma thread. Ele mostra o que já foi combinado, o que ainda está em aberto e pode preparar uma resposta pronta para enviar. Cada ponto aponta de volta para o e-mail original, para que você possa conferir a fonte antes de agir.

Na agenda, o Kimi consulta o Google Calendar ou o Outlook, encontra um horário que funcione para todos e junta arquivos do projeto e notas de reuniões anteriores num rascunho de slides de preparação. A mudança prática é tirar da sua mão a busca por material antes de cada chamada.

## Chats e documentos do projeto

O Kimi lê conversas do Slack e do Microsoft Teams, além de documentos do projeto, para reunir as atualizações mais recentes. Ele também sinaliza informações conflitantes e perguntas em aberto, sempre com as fontes anexadas.

Esse recurso serve para acompanhar um projeto sem precisar ler todo o histórico de mensagens. Você pede o resumo, verifica as fontes dos pontos sinalizados e decide o que precisa da sua atenção.

## Os números

Os números abaixo vêm do anúncio. Cada um tem um sentido específico, e nenhum deles mede desempenho ou tempo economizado.

- Mais de 30 apps: total de conectores de produtividade anunciados. Não indica quantos estão disponíveis na sua conta ou no seu sistema.
- 8 categorias de plugins: Comunicação; E-mail e agenda; Reuniões; Arquivos e escritório; Conhecimento e quadros; Gestão de projetos; CRM e operações de negócio; Automação de desktop. Mostram a amplitude da lista, não a quantidade de ações possíveis em cada app.
- Word, Excel e PDF: vêm pré-instalados no Kimi Work, segundo o anúncio. Os demais conectores dependem de instalação e autorização.
- 24/7: runtime gerenciado do Kimi Hosted Agents, voltado a agentes para equipes e produtos. Não se aplica à execução manual de uma Skill no seu computador.

## O que muda para você

![Resumo de projeto toda sexta: como era feito antes e como fica com a Skill.](figuras/09-o-que-muda-para-voce.png)

_Resumo de projeto toda sexta: como era feito antes e como fica com a Skill._

Exemplo: você fecha o resumo de um projeto toda sexta. Hoje, abre o Asana, copia as tarefas concluídas, abre o Gmail, procura as mensagens do cliente e cola tudo num documento. Na primeira vez, demonstra essa sequência ao Kimi com o Record-to-Skill. Na sexta seguinte, digita a barra, escolhe a Skill e o Kimi executa os mesmos passos nos mesmos apps.

O ganho está na repetição. A rotina continua sendo sua, mas o trabalho mecânico deixa de exigir a sua atenção a cada semana. O tempo passa a ir para a leitura do que mudou e para a conversa com a equipe.

## O que fazer hoje

1. Escolha uma rotina pequena e repetida, como o resumo semanal de um projeto, uma thread de e-mail de cliente ou um fluxo que você repete toda segunda-feira. Resultado esperado: você tem uma sequência clara, com início e fim, para demonstrar.
2. Confira se o conector do app que a rotina usa está disponível no seu sistema e na sua conta. Resultado esperado: o plugin aparece como disponível e você consegue autorizar a conta.
3. Autorize a conta no conector do app. Resultado esperado: o Kimi passa a ter acesso aos dados que a rotina usa, dentro da autorização que você concedeu.
4. Demonstre a rotina uma vez, do início ao fim, usando o Record-to-Skill. Resultado esperado: o Kimi registra as ações e transforma a sequência em uma Skill reutilizável.
5. Na próxima vez em que precisar da rotina, digite a barra e escolha a Skill salva. Resultado esperado: o Kimi executa a sequência gravada e você confere o resultado antes de usá-lo.

## O que conferir

A disponibilidade varia conforme o sistema. Nem todo conector está disponível em todas as plataformas, e a autorização pode mudar de uma plataforma para outra. Antes de contar com uma Skill em um dia de prazo, confirme que o conector da sua conta está liberado no seu sistema.

O conector de desktop depende do sistema operacional. A lista do anúncio separa a automação para macOS, com o Apple Productivity, da automação para Windows, com o Kimi Computer Use. Confirme qual se aplica ao seu computador.

Revise o que a Skill fez antes de enviar algo para outra pessoa. Quando a rotina envolve e-mail, cliente ou dados sensíveis, a verificação humana continua necessária, principalmente na primeira execução de cada Skill.

Os resultados de leitura do Kimi vêm com fontes anexadas. Confira essas fontes antes de tomar uma decisão com base em um resumo, sobretudo quando o Kimi sinaliza informações conflitantes.

## Para equipes e produtos

Quem quer levar esses fluxos para uma equipe ou para um produto próprio pode usar o Kimi Hosted Agents, na plataforma Kimi Open Platform. A ideia é criar agentes que atuam nas ferramentas que a equipe ou os usuários já utilizam.

Segundo o anúncio, é possível montar plugins oficiais de apps como Gmail, Outlook, Google Calendar, Notion e Jira, referenciando cada um pelo ID. A plataforma oferece um runtime gerenciado 24/7, autorização segura de conta para cada usuário e a inclusão contínua de novos plugins.

## Glossário

- Skill: fluxo salvo, uma sequência de ações que pode ser executada de novo sem refazer cada passo.
- Record-to-Skill: função que registra as ações demonstradas por você e as transforma em uma Skill.
- Plugin ou conector: ligação entre o Kimi e um app de terceiros, feita com a autorização da sua conta.
- Autorização: permissão que você concede para o Kimi acessar os dados de uma conta em um app.
- IMAP: protocolo usado por muitos serviços de e-mail para acessar caixas de correio.
- Runtime: ambiente em que um programa é executado; no caso dos Hosted Agents, o ambiente gerenciado que roda os agentes.
- Thread: sequência de mensagens de e-mail ligadas ao mesmo assunto.

## Para onde ir depois

- Pratique com uma rotina pequena: grave o resumo semanal de um projeto e execute a Skill na semana seguinte.
- Depois de dominar o fluxo individual, avalie se ele pode ser levado para a equipe e quais conectores ela precisa autorizar.
- Explore os plugins disponíveis e teste um conector de cada categoria que você usa no dia a dia.
- Baixe o Kimi Work e confira a lista de conectores disponíveis no seu sistema.

## Além do vídeo

- Galeria de casos do anúncio: Project Launch Check, Client Email Recap e Meeting Prep Summary, com a descrição de cada um.
- Conector para Word, Excel e PDF com a observação de que a disponibilidade de plugins e as exigências de autorização variam por plataforma.
