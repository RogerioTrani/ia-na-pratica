# Muse da Meta roda 24 horas, mas só rende se você configurar antes

_2026-12-14 · reportagem_

Esta apostila ensina a configurar o Muse, o assistente de IA da Meta que executa tarefas por você em vez de só responder perguntas. Você vai entender como um agente combina modelo de linguagem, ferramentas e rotinas, e como preparar o começo: dados do Instagram, conversas separadas por assunto e conexões. Também vai aprender a criar skills e rotinas, proteger seus dados, personalizar os arquivos do agente e reconhecer os limites atuais no Brasil. Ao final, você terá um caminho para testar tudo com tarefas pequenas antes de confiar ao Muse uma tarefa grande.

## O contexto

O Muse é um assistente de IA da Meta que vai além do chat comum. Um chat responde perguntas; um agente executa tarefas por você, como reservar hotéis, comprar passagens ou fazer compras, e pode continuar trabalhando sem que você esteja olhando. A proposta do Muse é justamente essa: fazer por você, e não só explicar como fazer.

Outras empresas apresentaram agentes com a mesma promessa. A diferença prática está em quatro pontos: o agente fica ligado em um computador próprio, acessa as ferramentas que você conecta, aprende tarefas e as repete com proatividade. Entender isso antes de configurar evita usar o Muse como se fosse apenas mais um chat.

## Como um agente é montado

![O agente reúne a cognição, o harness e as rotinas e skills.](figuras/02-como-um-agente-e-montado.png)

_O agente reúne a cognição, o harness e as rotinas e skills._

Um agente junta três partes. A primeira é a cognição: um modelo de linguagem, que entende o pedido e decide o que fazer. No caso do Muse, esse modelo é o da própria Meta.

A segunda é o harness, o conjunto de ferramentas que o agente pode usar. Você conecta contas e serviços, e o agente passa a acessar esses serviços, buscar dados e executar ações por você. Como o Muse roda em uma máquina própria, também é possível conectar ferramentas que não aparecem na lista visual do aplicativo.

A terceira são as rotinas e as skills. Skill é uma tarefa que o agente aprendeu a fazer do seu jeito, com um processo que dá bom resultado. A rotina é o que faz o agente executar essas skills de forma proativa, sem você pedir. Um chat comum espera a pergunta; uma rotina age antes. Quanto mais contexto o agente tem sobre você, melhor ele age.

## Primeiros passos: convite e contexto

O Muse funciona com convite. Você pode convidar pessoas ou receber um convite para entrar. Ao criar a conta, o Muse pede um nome para o assistente. Escolha o nome que quiser, porque ele será o jeito de você chamar o agente.

Logo depois, o passo que mais economiza tempo é pedir que o Muse puxe os dados que a Meta já tem sobre você. O Instagram já vem conectado por padrão, então ele consegue ler sua bio, seus posts e seus stories e entender o que você faz. Isso poupa a fase de explicar tudo do zero.

Faça isso antes de qualquer tarefa grande. Toda tarefa depende do contexto que o agente já tem sobre você.

## Conversa principal e side chats

O Muse tem uma conversa principal, que funciona como orquestradora: é onde você conversa de forma contínua e onde o agente coordena o resto. Ela tende a acumular tudo, e assuntos misturados podem poluir a memória do agente.

Para cada assunto, use um side chat, uma conversa paralela que começa limpa. Tudo que você abre para trabalhar no Muse vira um side chat. Assim, uma conversa sobre saúde não se mistura com finanças, e o contexto geral continua organizado.

Para encontrar uma conversa antiga, use a barra de busca. No Mac, o atalho indicado é command K.

## Conecte as ferramentas

Os conectores dão ao agente acesso aos serviços que você usa. O Muse traz uma lista em três grandes categorias: business, produtividade e social. Há também a categoria health, recém-lançada, com dois aplicativos. Gmail e outros serviços básicos estão na lista, e o Instagram e o Facebook já vêm conectados por padrão.

Ferramentas que não aparecem na lista podem ser adicionadas como MCP ou API. Diferente dos conectores da lista, elas não têm botão de conexão: você pede no chat. Depois de conectadas, aparecem na lista de conectores como customizadas.

Para reunir muitas ferramentas em um só lugar, o compose.dev permite conectar mais de 1.500 ferramentas com uma única chave API ou um único MCP, inclusive MCPs personalizados.

Você também pode conectar o Muse ao seu WhatsApp. Pelo app, escolha a opção de link device e escaneie o QR code. No teste, a conexão funcionou com o WhatsApp comum, mas não funcionou com o WhatsApp Business.

## Rotinas e skills

A rotina é a ponte entre o que você já sabe fazer e o que o agente faz sozinho. Quando uma tarefa sai bem, você pode pedir que o Muse a salve como skill. Assim, ele repete o mesmo processo e entrega sempre o mesmo tipo de resultado.

Exemplo: você pede um design, um meme ou um GIF e fica satisfeito com o resultado. Diga ao Muse para salvar uma skill disso. Na próxima vez que você pedir algo parecido, ele segue o mesmo processo.

Vale também criar uma rotina diária em que o agente olha seu fluxo de trabalho e sugere skills reutilizáveis. Outra prática útil é pedir autoauditoria: que ele avalie o que está fazendo bem, o que está fazendo mal e o que pode melhorar em fluxo e em memória.

## Espaços: dashboards que você cria

Os espaços são painéis que você cria com o Muse: dashboards, gráficos e pequenos sistemas com dados da sua rotina. O agente faz a parte de trás, o back-end, e você ganha a interface. Por isso, o recurso pode ser visto como um software próprio feito sob medida, em que você acompanha finanças, saúde, empresa ou trabalhos freelance no mesmo lugar.

Os espaços aparecem também no celular, com a mesma estrutura que está no computador. Você pode ajustar o espaço conversando com o Muse, à medida que suas necessidades mudam.

## Objetivos, feed e ideias

Em objetivos, o Muse oferece categorias para você acompanhar: saúde, relacionamento, finanças, carreira, interesses, produtividade e outras. Ao escolher uma, ele abre um side chat e faz perguntas para montar o objetivo. Em geral, ele oferece três opções prontas. Isso reduz o esforço de decidir do zero, mas também faz você pensar menos. Leia as opções e escolha com critério, sem aceitar a primeira.

O Muse também monta um feed de notícias personalizado com base no que identificou sobre você, como interesses que aparecem no seu Instagram. As primeiras opções do feed são ações: editar o prompt, pedir ideias e acompanhar os objetivos.

Na aba de ideias, o Muse mostra modelos de tarefa com o nome, o que está incluso e como a tarefa funciona. Exemplos citados: postar um site que você ama para ele construir uma versão própria, cancelar assinaturas, criar um resumo do seu ano a partir do Instagram, montar metas e hábitos e fazer gestão financeira.

## Privacidade e controle dos dados

Antes de usar o Muse com informações sensíveis, configure o controle de dados. Em Settings (Configurações), abra Data control, que em português aparece como controle de dados, e desative a opção para que seus dados não sejam usados para treinar o modelo. Essa é a recomendação para reduzir a exposição dos seus dados à empresa.

Mesmo com a opção desativada, a regra prática é expor o mínimo: pense no que você conecta, no que deixa salvo no cofre de credenciais e no que pede ao agente.

Também é possível exportar as conversas, os arquivos e outras informações do Muse. A exportação ajuda se você quiser mover sua estrutura para outro lugar. Para importar, cole o conteúdo exportado no chat principal: o agente lê o texto e passa a entender quem você é, quais são suas preferências e seus projetos.

## Os arquivos que personalizam o agente

Em Biblioteca, o botão de escritório, arquivos do sistema, abre a área de trabalho do computador onde o Muse está hospedado. É ali que ficam os documentos que definem como o agente trabalha. Você pode criar e editar esses arquivos sozinho ou pedir ao próprio Muse, no chat lateral, que ajude a escrevê-los. Para o user.md, por exemplo, peça que ele entreviste você.

Os principais arquivos são estes:

- user.md: quem você é, como gosta de receber respostas, como trabalha, qual o seu ambiente de trabalho e o contexto de vida.
- soul: a alma do agente, isto é, como ele performa, o que prioriza, como deve responder, quais são seus limites e qual o tom de voz.
- tools: as ferramentas que você usa e que já conectou.
- agent.md: como o agente funciona, o que ele lê ao começar, para onde vão os seus pedidos e como funciona a memória.
- heartbeat: a batida do agente, que acontece a cada 1 hora e define o que ele precisa olhar.
- identidade: quem é o agente, como ele pensa, como responde e qual o tom de voz.
- memory: o bloco de notas em que ficam as informações que ele aprende sobre você, além das notas diárias de tudo que você trabalhou.

## O que ele faz no dia a dia

Fora do chat, o Muse faz tarefas do seu dia a dia: preencher formulários no navegador, emitir nota fiscal, escrever post, legenda, roteiro e e-mail, pesquisar voos, hotéis e produtos, criar lembretes e organizar tarefas. Você pode mandar um áudio pelo celular ou pelo computador e pedir a tarefa. No WhatsApp, ele lê o áudio sem que você precise instalar nenhuma ferramenta de transcrição.

Para compras, o Muse já vem conectado a 20 e poucas empresas brasileiras, como Magalu, Shopee e Renner. A Amazon não funciona por enquanto. Para pagar, existe uma carteira onde você pode colocar um cartão de crédito. Ela usa o Stripe por trás. Credenciais de acesso também podem ser salvas no próprio Muse.

Ele também pode cancelar assinaturas, pedir reembolsos, abrir reclamações e vigiar preços. Um exemplo citado: salvar um reel de viagem e pedir ao Muse que ajude a comprar a passagem, ou salvar um reel de comida e pedir um cardápio.

Com o computador ligado, o Muse pode operar o computador e os aplicativos do Mac. Pela extensão do Chrome, ele também pode operar o navegador: acessar uma página e executar ações nela.

Em Aprovações, você vê o que já aprovou e o que está pendente. Essas aprovações são o guardrail, a camada de segurança que impede ações sem o seu sinal. Ao aprovar, escolha permitir uma vez ou sempre. Em permissões, você define até onde ele pode agir sem perguntar, e pode resetar tudo se não estiver confortável. No histórico, vê o que ele fez e o que deixou de fazer, e pode corrigir o comportamento a partir dele.

## Conexões avançadas: MCP e API

Além da lista de conectores, você pode conectar um MCP ou uma API próprios. O exemplo citado é o GBrain, uma estrutura de cérebro para agentes disponível no GitHub, conectada como MCP. Depois da conexão, o agente passa a ter acesso às páginas e aos trechos desse cérebro. Com mais contexto, ele fica mais proativo e o resultado tende a melhorar.

Se você usa outros agentes, pode pedir a eles que criem um MCP ou uma API. Assim, o Muse funciona como um agente orquestrador e acessa os seus outros agentes. O Hermes, por exemplo, tem MCP e API.

Lembre que MCP e API são pedidos pelo chat, porque não existe botão para isso.

## Como funciona na prática

Imagine que você quer entender o que as pessoas mandam no seu WhatsApp. Peça ao Muse um espaço com um dashboard que categorize essas conversas por tópico, convites e assuntos que precisam da sua atenção. O resultado é uma visão analítica do que chega no seu número, e não uma lista de mensagens soltas.

Com o espaço pronto, você vai personalizando as categorias conforme os tipos de mensagem aparecem. Esse é o ponto do recurso: você não programa o painel do zero. Você descreve o que quer ver, e o agente monta a estrutura e a mantém com você.

## Quem ganha e quem perde

Ganha quem tem tarefas repetitivas, relatórios, e-mails e decisões que exigem informação reunida. O agente rende mais quando tem contexto, então quem organiza o próprio contexto, com user.md, conversas separadas e conectores bem escolhidos, tira mais proveito.

Perde quem espera acerto sem configurar nada. Sem contexto e sem conversas organizadas, o resultado tende a ser genérico. Também perde quem entrega dados pessoais sem controle: a recomendação é reduzir a exposição de dados à empresa, desativar o uso para treinamento e conectar só o necessário.

Por fim, quem depende de uma única ferramenta corre risco. Com as conversas e o contexto guardados fora do agente, a troca de ferramenta fica mais fácil.

## O que ainda não se sabe

Antes de confiar tarefas ao Muse, confira os limites atuais. O uso gratuito inclui 100 milhões de tokens por semana. Há planos pagos com mais tokens, e preço e franquia aparecem na própria tela de planos do Muse. Confira esses valores antes de contar com um volume alto de uso.

- WhatsApp Business: a conexão não funcionou no teste. Use a conta comum do WhatsApp.
- Voz e vídeo: ainda não foram lançados no Brasil.
- Ligações: o recurso aparece com o símbolo dos Estados Unidos, o que indica que ainda não está disponível no Brasil.
- Amazon: não funciona com o Muse no momento.
- Health: a categoria acabou de ser lançada e tem apenas dois aplicativos.
- Compras e pagamentos: confira cada ação antes de aprovar, especialmente quando envolver cartão de crédito.
- Memória: a conversa principal tende a acumular contexto. Revise de tempos em tempos o que foi salvo na memória do agente.

## O que você pode fazer

1. Crie sua conta com o convite e dê um nome ao assistente. Resultado esperado: o Muse aparece com o nome que você escolheu e está pronto para receber pedidos.
2. No chat principal, peça que o Muse puxe seus dados do Instagram. Resultado esperado: ele descreve sua bio, seus posts e seus stories e o que você faz.
3. Em Settings, abra Data control e desative a opção de uso dos seus dados para treinamento. Resultado esperado: a opção aparece desligada.
4. Abra um side chat para cada assunto que você quer tratar. Resultado esperado: a conversa nova começa sem o histórico da principal.
5. Em conectores, conecte uma ferramenta que você usa, como o Gmail. Resultado esperado: ela aparece na lista de conectores como conectada.
6. Peça ao Muse que monte o user.md, com uma entrevista sobre você. Resultado esperado: o arquivo traz quem você é, como gosta de receber respostas e como trabalha.
7. Peça para salvar como skill uma tarefa que deu bom resultado. Resultado esperado: a tarefa fica salva e o Muse a repete quando você pedir algo parecido.
8. Abra Aprovações e confira o que está pendente. Resultado esperado: você sabe o que já aprovou e o que ainda depende da sua decisão.

## Glossário

- Agente: sistema de IA que executa tarefas por você, e não apenas responde perguntas.
- Modelo de linguagem (LLM): o modelo que entende o pedido e decide o que fazer.
- Harness: o conjunto de ferramentas que o agente pode usar.
- Skill: tarefa que o agente aprendeu a fazer de um jeito que dá bom resultado.
- Rotina: execução proativa de skills, sem que você precise pedir.
- Side chat: conversa paralela, aberta para um assunto, que começa limpa.
- Conversa principal: conversa orquestradora, onde o contexto geral tende a se acumular.
- Conector: serviço que o agente pode acessar depois de conectado.
- MCP: protocolo que conecta ferramentas e fontes de dados a um agente.
- API: interface que permite a um programa trocar informações com outro serviço.
- Token: unidade que mede o uso do modelo de linguagem.
- Guardrail: camada de segurança que pede sua aprovação antes de uma ação.
- user.md: arquivo com as características e preferências sobre você.
- Heartbeat: batida periódica do agente, a cada 1 hora, em que ele verifica o que precisa olhar.
- Espaço: dashboard ou sistema criado com o Muse, visível no computador e no celular.
- Data control: área de configurações onde você controla o uso dos seus dados.
- GBrain: estrutura de cérebro para agentes, disponível no GitHub, usada como exemplo de MCP.
- compose.dev: serviço que reúne muitas ferramentas em uma única chave API ou um único MCP.

## Para onde ir depois

- Em algumas semanas, revise o user.md, a memória e as skills salvas, e corrija o que estiver desatualizado.
- Guarde uma cópia fora do Muse: exporte as conversas e mantenha o contexto em um GitHub ou no GBrain.
- Guarde senhas e chaves API em um cofre de senhas, como o 1Password, que é o cofre citado como exemplo.
- Teste o mesmo pedido em outro agente e compare os resultados, para não depender de uma única ferramenta.

## Além do vídeo

- O Muse tem também o Muse Charm, um bichinho virtual no estilo Tamagotchi, citado como novidade do aplicativo.
- Dá para criar um Muse voltado para pequenos negócios, construindo uma empresa com o agente.
- O Muse pode ser acessado pelo smartwatch, com conversa pelo relógio.
- Em uma demonstração, o GBrain conectado tinha 7.059 páginas e 46.496 trechos indexados, que o agente consultava.
- Os agentes Duet, do Claude, e Dots, da OpenAI, têm interfaces parecidas com a do Muse, com botões para controlar tarefas; o da OpenAI é o mais simples, com três botões.
- Os agentes de IA podem sincronizar a memória com um segundo cérebro, criando uma nota por agente em pastas separadas.
