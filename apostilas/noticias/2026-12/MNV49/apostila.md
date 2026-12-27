# O Team Mini ganha e-mail, Drive e PC na nuvem

_2026-12-11 · noticia_

O Google liberou os Team Minis, agentes de IA que recebem conta própria na empresa, com e-mail corporativo, Drive, agenda e computador na nuvem. Esta apostila explica o que são, como se diferenciam do Personal Mini e por que o Google também pôs Claude e GPT dentro do Gemini Agent. Depois de ler, você sabe o que muda com um agente que trabalha enquanto você não está presente, quais controles de segurança existem, quem pode usar e quanto custa. Você também sabe como começar com uma tarefa pequena, com acesso restrito e aprovação humana antes de qualquer envio.

## O fato

Segundo o anúncio oficial do Google, a empresa liberou o Gemini Agent for Business e, junto com ele, os Team Minis. São mini agentes de IA que você cria conversando em português, sem código e sem montar fluxos complicados de automação. O rollout global começou em 9 de dezembro de 2026, e o acesso está sendo liberado aos poucos. Os Minis ainda estão em preview e devem chegar em etapas nas próximas semanas.

A grande novidade não é só o agente em si. O Google anunciou que o Team Mini recebe uma identidade própria dentro da empresa, e modelos de terceiros, como o Claude, podem rodar dentro do Gemini Agent; o GPT entra em preview na semana de 14 de dezembro de 2026.

## Por que isso importa

Um chatbot comum só trabalha enquanto você está na conversa. Se você fecha a janela, ele para. Os Minis foram desenhados para o caso oposto. Eles têm memória persistente, ou seja, guardam o contexto de uma sessão para a outra, e rodam direto na nuvem. Isso significa que uma tarefa pode continuar sendo executada depois que você desliga o computador.

Esse é o conceito por trás da notícia: passar a tratar a IA como um executor de rotinas, e não como uma ferramenta que você abre para responder uma pergunta. Quem entende essa diferença consegue decidir melhor quando faz sentido delegar e quando é melhor manter a tarefa nas próprias mãos.

## Dois tipos de mini: Personal Mini e Team Mini

O Google dividiu os Minis em dois tipos. O Personal Mini é um assistente particular. Ele trabalha só para você, mexendo nos seus arquivos e nas ferramentas que você liberar. É uma evolução natural de assistentes que já existem.

O Team Mini é a parte que muda a lógica de trabalho. Ele não atende uma pessoa só, ele entra no time. Pense em um relatório aberto no Google Docs, com colegas escrevendo ao mesmo tempo. Você digita @ como faria com um colega e chama o agente para dentro do arquivo. Ele lê o contexto, edita, sugere e resolve. Deixa de ser um programa que você abre e passa a ser alguém presente na conversa.

## O kit de entrada de um Team Mini

![O Team Mini recebe e-mail, Drive, calendário, computador na nuvem e identidade dentro da e](figuras/04-o-kit-de-entrada-de-um-team-mini.png)

_O Team Mini recebe e-mail, Drive, calendário, computador na nuvem e identidade dentro da e_

Pense no que uma empresa entrega a um funcionário no primeiro dia: e-mail corporativo, acesso ao sistema, espaço no Drive, agenda e um computador. O Google deu esse mesmo kit ao Team Mini. Ele recebe uma conta no Google Workspace, que é o pacote de aplicativos de escritório da empresa, com e-mail próprio no formato @agents.asuacompanhia.com, armazenamento no Drive, calendário próprio, um computador dedicado na nuvem e uma identidade verificável dentro da organização.

Na prática, isso significa que o sistema da empresa não trata o agente como um programa instalado. Ele o trata como mais um integrante do time, com conta, endereço e um lugar definido na estrutura. Essa identidade é o que permite controlar o que ele vê e o que ele faz, como veremos mais adiante.

## Quando e para quem chega

A liberação não acontece de uma vez. Quem tem o Google Workspace Business Starter recebe o agente independente na Web e no celular. Quem está no Business Standard ou no Plus recebe tudo integrado ao Workspace, além do acesso pela Web e pelo celular. As empresas com plano Enterprise também vão receber o acesso aos poucos.

Quem usa o Google One pessoal ou o Workspace Education ficou fora dessa primeira leva. Se você é uma dessas pessoas, o caminho é acompanhar o anúncio oficial, porque o Google não deu data para a liberação desses casos.

## Integrações com Slack, Microsoft 365 e GitHub

O Gemini Agent não fica preso ao Gmail, ao Drive ou ao Docs. Ele já vem com integrações nativas com Slack, Microsoft 365, Teams, SharePoint, Salesforce e GitHub. A ligação entre o agente e esses sistemas é feita pelo protocolo MCP.

Pense no MCP como uma tomada universal. Ele conecta agentes de IA a qualquer software que aceite o protocolo. O agente puxa dados de um sistema e entrega o trabalho pronto em outro, respeitando as permissões que você configurou. Isso quer dizer que a qualidade do resultado depende também de quão bem você definiu quem pode acessar o quê.

## Claude e GPT dentro do Gemini Agent

![O Gemini Agent foi otimizado para o Gemini 4 Neon e pode usar modelos Claude e GPT, se lib](figuras/07-claude-e-gpt-dentro-do-gemini-agent.png)

_O Gemini Agent foi otimizado para o Gemini 4 Neon e pode usar modelos Claude e GPT, se lib_

O Gemini Agent foi otimizado para o Gemini 4 Neon, o modelo mais forte do Google. Mas o anúncio também prevê que, se o administrador da empresa liberar, os agentes podem usar o Claude Opus e o Claude Sonnet, da Anthropic. O suporte oficial aos modelos GPT, da OpenAI, entra em preview na semana de 14 de dezembro de 2026.

Existe ainda o modo automático. Nele, o próprio sistema analisa a tarefa e escolhe o modelo que considera mais adequado, seja do Google, da Anthropic ou da OpenAI. Você não precisa decidir qual modelo escreve melhor ou analisa dados mais rápido. Exemplo: se a tarefa é resumir uma planilha grande, o sistema decide qual modelo usar sem que você precise trocar de aba ou de assinatura.

## Segurança: começa sem acesso

Dar a um agente acesso ao e-mail, às planilhas e aos contratos da empresa traz risco. Um erro de interpretação, um vazamento ou uma instrução maliciosa escondida num e-mail externo pode causar estrago em segundos. Por isso o Google adotou um ponto de partida restritivo: um Team Mini recém-criado começa sem acesso aos dados privados, e a empresa libera pasta por pasta o que ele pode ver.

Além disso, o pacote traz registro completo de auditoria, para rastrear o que o agente fez e quando, controle de gastos, ambiente isolado de execução e aprovação humana obrigatória para ações sensíveis. O Google também afirmou que não usa dados corporativos para treinar seus modelos sem autorização explícita. Mesmo com tudo isso, nenhum sistema tem segurança total.

## Os números que você precisa entender

Os números da notícia são simples, mas cada um tem um sentido diferente. Leia cada um com o que ele mede e o que não permite concluir.

- 9 de dezembro de 2026: data em que começou o rollout global. Significa o início da liberação, não o acesso imediato para todos. A chegada é feita em etapas, por plano.
- 30 dias grátis: período do Team Standard, o plano para equipes que não usam o Workspace completo. Vale para até cinco pessoas. Não diz nada sobre o preço depois do período de teste.
- Até cinco pessoas: limite de usuários do Team Standard. Se a sua equipe é maior, o número indica que esse plano não serve para você.
- Cinco vezes mais capacidade: diferença do Team Premium em relação ao Team Standard. O anúncio fala em capacidade, sem detalhar a unidade, então não dá para transformar isso em uma quantidade exata de tarefas.
- Pagamento conforme o uso: forma de cobrança do Team Premium. O custo acompanha o consumo, e não um valor fixo mensal.

## Quem ganha e quem fica de fora

No Workspace Business Standard ou Plus, a liberação chega integrada ao que a empresa já paga, o que simplifica a adoção; no Starter, o agente é independente, na web e no celular; no Enterprise, chega aos poucos. Para equipes sem o pacote completo, há os planos Team Standard e Team Premium.

Quem ficou de fora nesta primeira leva são os usuários do Google One pessoal e do Workspace Education. O Sundar Pichai, CEO do Google, confirmou uma versão pessoal do agente para o consumidor comum, mas não deu data.

## O que muda para você

A mudança mais concreta é a forma de delegar. Em vez de abrir uma aba, colar um texto e copiar a resposta de volta, você descreve uma rotina e deixa o agente executá-la dentro do ambiente onde o trabalho já acontece.

Exemplo: um profissional de marketing de um canal digital pequeno pode pedir um agente que, todo dia, verifique os e-mails, separe as propostas novas de patrocínio, atualize a planilha de campanhas, destaque o contrato pendente e deixe um rascunho de resposta pronto. A regra importante é que nenhum e-mail sai sem a aprovação da pessoa. Você deixa de pedir ajuda pontual e passa a terceirizar uma rotina com regras claras e uma etapa final de revisão humana.

## A jogada do Google

Nos últimos anos, a disputa entre empresas de IA foi uma briga de motores. Cada lançamento trazia um modelo um pouco mais inteligente, mais rápido ou mais barato, e o cliente trocava de assinatura para acompanhar a novidade. Quem vende só o motor fica exposto ao próximo lançamento.

O Google já tem o e-mail, a agenda, os documentos, as planilhas e a nuvem de muitas empresas. Ao permitir que Claude e GPT rodem dentro do Gemini Agent, ele remove o principal motivo que o cliente teria para sair do ecossistema. O cliente pode usar outros modelos sem migrar os dados nem trocar de plataforma. A disputa passa a ser pelo ambiente onde o trabalho acontece, e não apenas pelo modelo mais inteligente.

## O padrão do mascote

Os Minis têm aparência simpática, quase de mascote. Essa escolha não é só estética. Delegar trabalho a uma máquina gera desconfiança, e um personagem amigável torna essa delegação mais fácil de aceitar do que uma tela preta de comando.

O mesmo movimento aparece em outras empresas. A OpenAI lançou os dots e a Meta, o Muse. Mas há uma diferença de foco: enquanto OpenAI e Meta apostam forte nos assistentes pessoais, o Google foi direto para o mercado corporativo, com conta própria, acesso aos arquivos da equipe e autonomia para executar tarefas.

## O que fazer hoje

![Três passos para testar um agente: escolher a tarefa, descrevê-la e liberar acesso restrit](figuras/14-o-que-fazer-hoje.png)

_Três passos para testar um agente: escolher a tarefa, descrevê-la e liberar acesso restrit_

Se você quer testar a ideia sem correr riscos, comece por uma tarefa pequena e repetitiva. Siga estes passos na ordem.

1. Escolha uma tarefa repetitiva que você faz toda semana, como separar e-mails de propostas. Resultado esperado: você tem uma rotina pequena e clara para delegar.
2. Descreva a tarefa em português normal, dizendo o que o agente deve fazer e o que não deve fazer. Resultado esperado: você tem uma instrução escrita, com limites explícitos.
3. Peça acesso restrito, liberando apenas a pasta ou o arquivo que a tarefa usa. Resultado esperado: o agente trabalha só com o que a tarefa exige, e não com todo o ambiente da empresa.
4. Mantenha a aprovação humana antes de qualquer envio ou ação sensível. Resultado esperado: nada sai em seu nome sem você ter visto antes.

## O que conferir antes de confiar

Antes de adotar um Team Mini, confira alguns pontos. A liberação ainda está em preview e acontece em etapas, então o acesso pode não aparecer para você no mesmo dia que aparece para outra empresa. Verifique em qual plano sua organização está e se ele já recebeu o recurso.

Confira também o recorte de cada modelo. Claude Opus e Claude Sonnet só aparecem se o administrador liberar. O suporte a GPT, da OpenAI, entra em preview na semana de 14 de dezembro de 2026. O modo automático escolhe o modelo, mas você continua responsável por conferir o resultado de tarefas importantes.

- Verifique seu plano: Business Starter, Business Standard, Plus, Enterprise, Team Standard, Team Premium e Google One ou Workspace Education têm regras diferentes.
- Confirme com o administrador quais pastas o agente pode acessar antes de liberar qualquer coisa.
- Revise toda ação sensível, como envio de e-mail, antes de ela sair.
- Lembre que o Google afirmou não usar dados corporativos para treinar modelos sem autorização explícita, mas segurança total não existe.
- Trate o modo automático como conveniência, e não como garantia de escolha do melhor modelo para a sua tarefa.

## Glossário

- Team Mini: agente de IA que trabalha para a equipe, com conta, e-mail, Drive e computador próprios na nuvem.
- Personal Mini: agente de IA que trabalha só para uma pessoa, com os arquivos e ferramentas que ela libera.
- Google Workspace: pacote de aplicativos de escritório do Google, como e-mail, Drive, Docs, agenda e planilhas, usado por empresas.
- Memória persistente: capacidade de guardar o contexto de uma sessão para a outra, sem começar do zero.
- MCP (protocolo): padrão que liga agentes de IA a diferentes softwares, funcionando como uma tomada universal.
- Preview: fase de teste em que o recurso já pode ser usado, mas ainda não está disponível para todos.
- Rollout: liberação gradual de um recurso, feita em etapas ao longo do tempo.
- Trilha de auditoria: registro do que o agente fez e quando, usado para rastrear ações.
- Aprovação humana: etapa em que uma pessoa confirma uma ação antes de ela ser executada.
- Modo automático: função em que o próprio sistema escolhe o modelo de IA que considera mais adequado para cada tarefa.

## Para onde ir depois

- Acompanhe a liberação no painel do seu plano e veja se o Gemini Agent já aparece para a sua conta.
- Escolha uma tarefa repetitiva e aplique o passo a passo desta apostila com acesso restrito.
- Depois de duas ou três semanas, avalie o que o agente fez, o que precisou de correção e o que pode ser delegado com mais liberdade.

## Além do vídeo

- A OpenAI lançou os dots e a Meta, o Muse, como outros exemplos de agentes com aparência de mascote, ambos com foco em assistentes pessoais.
- O Google afirmou que empresas com plano Enterprise também recebem o acesso aos poucos, sem detalhes de prazo.
- Exemplo de departamento de Minis: um pesquisador de notícias e fontes, um roteirista, um analista de desempenho e um coordenador de prazos, todos organizados pelo Gemini Agent.
- O modo automático escolhe o modelo entre Google, Anthropic e OpenAI conforme a tarefa, sem ação do usuário.
