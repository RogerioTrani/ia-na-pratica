# OpenBot: o bot que roda na sua infraestrutura

_2026-12-15 · reportagem_

Esta apostila explica o OpenBot, projeto aberto e auto-hospedável da CopilotKit para rodar bots de IA na sua própria infraestrutura, escolhendo o agente, o modelo e as ferramentas. Você vai entender a diferença entre um bot de plataforma fechada e um bot que você hospeda, como as três partes do OpenBot se organizam e o que é o trecho de conexão que liga um agente seu ao Bot. Também vai ver quais nove frameworks têm conexão documentada, como começar pelo app para computador e quais licenças e limites conferir antes de decidir. No fim, você terá um caminho prático para avaliar se o OpenBot serve ao seu caso.

## O fato

O OpenBot é um projeto da organização CopilotKit, publicado no GitHub em github.com/CopilotKit/openbot. Ele se apresenta como uma alternativa aberta e auto-hospedável aos bots de IA fechados, pronta para produção e totalmente personalizável. A promessa é se conectar a qualquer stack: qualquer agente, qualquer modelo e qualquer ferramenta.

Auto-hospedável quer dizer que você instala e roda o sistema na sua própria máquina ou no seu servidor, em vez de usar um serviço que só existe na nuvem do fornecedor. O OpenBot se descreve como um workspace modular para agentes de IA, em que você escolhe os modelos, traz os seus agentes e mantém a própria infraestrutura.

Fonte: <https://github.com/CopilotKit/openbot>

## Por que isso importa

Um bot de plataforma fechada é aquele que a empresa vende pronto. Você usa o modelo, as ferramentas e o agente que ela oferece, e não troca essas peças por outras. Isso simplifica o começo, mas deixa a decisão com o fornecedor: se ele não oferece um modelo ou uma ferramenta, você fica sem ela.

O OpenBot propõe a lógica oposta. Você roda o sistema na sua infraestrutura e decide quais peças usar. Isso muda a pergunta de quem decide para quanto controle você quer ter sobre modelo, ferramenta, dados e execução. Para equipes que já têm agentes próprios, a diferença é grande, porque o agente existente pode continuar onde está e ser conectado ao Bot.

Fonte: <https://github.com/CopilotKit/openbot>

## As três partes do OpenBot

O OpenBot tem três partes. Os frontends são as interfaces por onde as pessoas usam o workspace: Mac, Windows, web, iOS, Android, Slack e Teams. Todas se conectam ao mesmo espaço de trabalho, e conversas, resultados interativos, visualização do computador do Bot e aprovações se adaptam a cada superfície.

O backend do OpenBot roda a API do workspace e os Bots integrados, conecta agentes externos e ferramentas, gerencia os computadores dos Bots e aplica identidade, permissões, políticas de ação e auditoria. Ele é publicado como imagens assinadas e Helm charts, e roda em Kubernetes com PostgreSQL e armazenamento persistente.

A terceira parte é o CopilotKit Intelligence, que cuida de conversas duráveis, memória, aprendizado automático e governança corporativa. Ele tem licença separada e roda no Kubernetes junto com o OpenBot. Quem usa o aplicativo para computador não precisa montar essas peças à mão, porque o próprio instalador cuida delas.

Fonte: <https://github.com/CopilotKit/OpenBot>

## Bots integrados e seus agentes

![Bots integrados e seus agentes compartilham o mesmo workspace.](figuras/04-bots-integrados-e-seus-agentes.png)

_Bots integrados e seus agentes compartilham o mesmo workspace._

Existem dois tipos de bot no OpenBot. Os bots integrados, que já vêm prontos, rodam no servidor do próprio OpenBot. Eles são a opção para quem quer começar sem levar nada de fora.

Os seus agentes são outra coisa. Eles podem rodar lado a lado com o OpenBot, no mesmo servidor, ou em qualquer plataforma de execução de agentes que você escolher. Nos dois casos, a comunicação usa o padrão AG-UI, e os dois podem compartilhar o mesmo workspace, ou seja, o mesmo espaço de trabalho. Assim, um agente feito com um framework e um agente feito com outro podem trabalhar no mesmo lugar.

Fonte: <https://github.com/CopilotKit/openbot>

## Conectar o seu agente: o trecho de ligação

![O trecho de ligação conecta o seu agente ao OpenBot.](figuras/05-conectar-o-seu-agente-o-trecho-de-ligaca.png)

_O trecho de ligação conecta o seu agente ao OpenBot._

Para usar um agente que você já tem, é preciso ligá-lo ao OpenBot. A documentação mostra como fazer isso para cada framework, com poucas linhas de código. Esse trecho de ligação dá ao modelo o papel do Bot e a orientação sobre como usar as ferramentas disponíveis.

A ideia central é que o que muda de um framework para outro é esse trecho. O resto do workspace é o mesmo. Por isso, a primeira decisão prática é descobrir qual framework o seu agente usa, porque é ele que define o trecho que você vai adicionar.

A documentação cobre nove casos: LangGraph, Pydantic AI, Mastra, CrewAI, Claude Agent SDK, Agno, CopilotKit, AWS Strands e o agente A2A. Se o seu agente for de um desses, a documentação de conexão é o próximo lugar para olhar.

Fonte: <https://github.com/CopilotKit/openbot/tree/main/docs>

## Trocar o modelo sem trocar a plataforma

![O modelo é uma peça separada e pode ser trocado no OpenBot.](figuras/06-trocar-o-modelo-sem-trocar-a-plataforma.png)

_O modelo é uma peça separada e pode ser trocado no OpenBot._

No OpenBot, o modelo de linguagem é uma peça separada. Você pode usar modelos da OpenAI, Claude ou Gemini, ou modelos abertos por meio de um endpoint compatível com a API da OpenAI. Esse endpoint pode ser hospedado por um provedor ou rodar na sua própria infraestrutura. O projeto afirma que você pode manter suas relações com os provedores e trocar de modelo quando suas necessidades mudarem.

Exemplo: imagine que sua equipe usa um agente de atendimento que, hoje, responde com um modelo da Claude. Se amanhã um modelo aberto, rodando no servidor da empresa, atender melhor às exigências de dados, a troca acontece na configuração do modelo, sem reconstruir o workspace. O agente continua ligado ao OpenBot pelo mesmo trecho de conexão, e as ferramentas continuam as mesmas.

Fonte: <https://github.com/CopilotKit/OpenBot>

## Os números

Alguns números ajudam a dimensionar o que o OpenBot entrega. Eles são pequenos, mas mudam a leitura do projeto.

- Nove frameworks: é a quantidade de casos com trecho de conexão documentado. Cada um precisa de algumas linhas de código no seu agente. Não significa que outros frameworks não funcionam, só que estes nove têm a conexão descrita na documentação.
- Três partes: frontends, backend e CopilotKit Intelligence. Separar essas partes permite que as interfaces e o backend evoluam de forma independente, mas também significa que um servidor completo tem mais de um componente para instalar e manter.
- Duas licenças: o template do OpenBot é MIT, e o CopilotKit Intelligence tem licença separada. Isso quer dizer que usar o código aberto não basta para entender todos os custos e condições de uso do conjunto.

Fonte: <https://github.com/CopilotKit/OpenBot>

## O que muda para você

Na prática, a mudança é de controle. Em um bot fechado, o fornecedor escolhe o modelo e as ferramentas. No OpenBot, você troca essas peças sem trocar a plataforma inteira, e isso vale para qualquer agente, modelo ou ferramenta da sua stack.

Exemplo: imagine uma equipe que já tem um agente feito com LangGraph e quer dar a ele uma interface de conversa com aprovação de ações sensíveis. Em vez de reescrever o agente, a equipe adiciona o trecho de conexão indicado para LangGraph, escolhe o modelo e as ferramentas e usa o workspace. O agente continua sendo dela, e a plataforma é a única peça nova.

Fonte: <https://github.com/CopilotKit/openbot/tree/main/docs>

## O que fazer hoje

1. identifique o framework do seu agente entre os nove da documentação. Resultado esperado: você sabe qual é o trecho de conexão que precisa estudar.
2. abra a documentação de conexão em github.com/CopilotKit/openbot/tree/main/docs e localize a página do seu framework. Resultado esperado: você vê as poucas linhas de código que ligam o seu agente ao Bot.
3. se quiser testar sem montar a infraestrutura, baixe o app do seu sistema pelos links oficiais: Mac com Apple silicon, Mac com Intel ou Windows. Resultado esperado: você tem o instalador correspondente ao seu computador.
4. instale e abra o app. Ele reúne, em uma só aplicação, o frontend do OpenBot e o backend em Docker, e roda no seu laptop. Resultado esperado: o OpenBot roda localmente, com o frontend e o backend juntos.

Fonte: <https://github.com/CopilotKit/OpenBot>

## O que conferir

Antes de confiar no OpenBot para algo sério, confira alguns pontos. O primeiro é que conectar o agente é tarefa sua. O trecho de ligação é adicionado ao seu framework, e o ganho depende de você ligar um agente que já existe no seu projeto. Não existe um clique que resolve tudo.

O segundo é a licença. O template é MIT, mas o CopilotKit Intelligence tem licença separada. No computador pessoal, a configuração local exige uma licença gratuita de Intelligence, e o próprio instalador cuida disso. Na avaliação em Kubernetes, é preciso uma licença de teste gratuita, que se solicita pelo formulário de avaliação. Para a versão corporativa, há acesso antecipado, com contato com engenheiros.

O terceiro é a diferença entre os bots integrados e os seus agentes. Os integrados rodam no servidor do OpenBot. Os seus podem rodar junto ou em outra plataforma, mas, nesse caso, a plataforma de execução continua sendo sua responsabilidade. Cada escolha tem custos e requisitos próprios.

Por fim, a afirmação de que o OpenBot é pronto para produção é do próprio projeto. Trate-a como a posição do projeto e avalie seus requisitos de segurança, identidade e auditoria com a sua equipe antes de implantar.

Fonte: <https://github.com/CopilotKit/OpenBot>

## Glossário

- Auto-hospedável: software que você instala e roda na sua própria máquina ou servidor.
- AG-UI: padrão de comunicação usado para ligar agentes ao OpenBot.
- Agente: programa de IA que executa tarefas, usando um modelo e ferramentas.
- Bot: assistente do OpenBot que executa tarefas no workspace. Os integrados rodam no servidor do OpenBot.
- Framework de agente: biblioteca que ajuda a montar agentes, como LangGraph, CrewAI ou Agno.
- Workspace: espaço de trabalho compartilhado onde agentes, modelos e ferramentas se reúnem.
- Endpoint compatível com a OpenAI: endereço de um modelo que aceita as mesmas chamadas da API da OpenAI.
- MCP: padrão que conecta ferramentas a agentes, usado pelo OpenBot para ferramentas.
- Kubernetes: sistema que organiza e executa aplicações em vários servidores.
- Docker: tecnologia que empacota um programa com o que ele precisa para rodar.
- Helm chart: pacote de configuração que instala aplicações no Kubernetes.
- White-label: uso de um software com a marca de quem o adota.
- Licença MIT: licença de código aberto que permite usar, modificar e redistribuir o código.

## Para onde ir depois

- Leia a página de conexão do framework que você usa, na documentação do OpenBot.
- Instale o app em um computador de teste e observe as três partes funcionando juntas.
- Escolha um modelo para testar e anote qual endpoint ele usa.
- Pratique a conexão com um agente pequeno e simples, antes de ligar um agente que já está em produção.

Fonte: <https://github.com/CopilotKit/openbot/tree/main/docs>

## Além do vídeo

- Links de download do app para Mac com Apple silicon, Mac com Intel e Windows, e o link de notas de lançamento.
- Aplicativos OpenBot para iPhone e Android, e a informação de que dispensam terminal ou ferramentas de desenvolvedor.
- Lista de integrações do padrão AG-UI com outros frameworks e plataformas, como Google ADK, Microsoft Agent Framework e Amazon Bedrock AgentCore.
- Lista de plataformas de execução de agentes compatíveis, como Claude Managed Agents, Google Agent Platform e Microsoft Foundry Agent Service.
- Instalação em Kubernetes com os Helm charts openbot-bundle e openbot, e a diferença entre eles.
- Lista de computadores externos e sandboxes compatíveis, como Daytona, E2B e Modal.
- Cofres de segredos compatíveis, como 1Password, HashiCorp Vault e AWS Secrets Manager.
- Canais de uso: web, Slack e Teams, com acesso antecipado.
- Versão OpenBot for Business, com login corporativo, permissões de ferramenta, aprovações e auditoria.
- Afirmação de que o CopilotKit é usado em produção por grande parte das empresas da Fortune 500.
- Detalhes de licenciamento por tipo de uso: laptop pessoal, avaliação em Kubernetes e uso corporativo.
- Documentação de arquitetura, serviços e portas, e a página de integração de agentes próprios.
