# Você fecha o notebook e o agente entrega o relatório

_2026-12-28 · noticia_

O Google anunciou em 9 de dezembro de 2026 os Gemini minis, agentes de IA especializados que rodam dentro do Workspace e executam etapas em vários aplicativos, ao lado de um Gemini agent geral. Nesta apostila você entende a diferença entre os dois tipos de mini, o Personal, que trabalha para uma pessoa, e o Team, que entra na empresa com conta própria, e o que cada um consegue ou não enxergar. Você também aprende como um agente é criado (por descrição, em linguagem natural, com acesso configurado à parte), o que o administrador precisa fazer para liberar o beta no plano da organização, e por que o Google desaconselha usar carga crítica nesse período experimental. No fim, há um caminho de adoção em três passos para transformar a tarefa mais chata da sua semana em um agente com dono definido.

## O fato

![O Gemini agent executa etapas dentro do Workspace: Gmail, Docs, Drive, Agenda e Chat.](figuras/01-o-fato.png)

_O Gemini agent executa etapas dentro do Workspace: Gmail, Docs, Drive, Agenda e Chat._

Em 9 de dezembro de 2026, o Google anunciou o Gemini agent, um agente geral, e os Gemini minis, agentes especializados para tarefas de trabalho. A proposta é que esses agentes atuem dentro do Google Workspace, o pacote de ferramentas que a empresa oferece a organizações, com Gmail, Docs, Drive, Agenda e Chat, executando etapas em vários aplicativos, em vez de responder perguntas isoladas em uma janela de conversa.

O detalhe que muda a leitura do anúncio é o que vem junto: o agente depende do acesso que você libera, dos limites do plano e de aprovação humana. Ele executa etapas sozinho, mas não é uma garantia de que a tarefa termine concluída do começo ao fim sem ninguém olhando. A entrega final depende das permissões concedidas, de o processo chegar ao fim e das aprovações que estiverem no caminho.

Os minis são otimizados para o Gemini 4 Neon e chegam como uma reformulação da oferta de Gemini para empresas. A ferramenta começou a ser disponibilizada de forma experimental para clientes corporativos, com liberação gradual, ou seja, não está disponível para toda conta no dia do anúncio.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Por que isso importa: a diferença entre um chat e um agente

Um chatbot convencional responde: Você pergunta, ele devolve texto, e a execução é sua, você copia o resultado para o documento, marca a reunião, envia o e-mail. Um agente troca de lugar na cadeia de trabalho: ele recebe uma responsabilidade contínua e executa etapas dentro dos aplicativos, acompanhando o andamento de algo ao longo do tempo.

Na prática, isso desloca o trabalho de 'operar a ferramenta' para 'escrever e revisar a função'. Em vez de fazer você mesmo o relatório semanal toda sexta, você descreve uma vez o que aquele relatório precisa conter, com quais regras e em quais fontes, e passa a revisar o que o agente produz. O ganho vai além do tempo: também traz previsibilidade, porque a rotina fica registrada em instruções que podem ser ajustadas.

Importante manter essa distinção em mente ao ler qualquer anúncio de agente: a autonomia existe, mas é condicionada. O agente só alcança o que tem permissão para alcançar, e ações sensíveis podem exigir que uma pessoa responsável aprove antes. Quem espera que o agente 'resolva tudo sozinho' se decepciona; quem o trata como um colaborador com acesso limitado e supervisão consegue usar.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Os dois tipos de mini e por que a lógica muda entre eles

O Google criou 2 tipos de agente, com lógicas bem diferentes, e entender a diferença é o que evita erro de configuração desde o começo. O Personal mini serve uma pessoa só: ele trabalha com as ferramentas e os arquivos que foram concedidos a ela, e age sob a identidade do Workspace daquele usuário. O Team mini, por outro lado, tem conta própria dentro da empresa e pode receber solicitações de diferentes integrantes de uma equipe.

O Personal mini é um especialista privado. Ele usa as permissões da conta do dono, mas não herda acesso irrestrito a tudo que aquela pessoa consegue ver, e não envia comunicação externa sem aprovação explícita. Isso é um ponto que costuma ser mal interpretado: 'usar as permissões da conta' não significa que o agente possa abrir qualquer coisa na conta, o que ele alcança continua sendo o que foi concedido a ele.

O Team mini funciona como um integrante da equipe: identidade própria, histórico próprio, pedidos de vários colegas. A colaboração simultânea de vários usuários no mesmo agente e o suporte aos Personal minis foram anunciados para ondas posteriores, não para todos no primeiro dia. Quem vai testar a primeira fase encontra os minis de equipe na frente.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Conta própria: o que o Team mini recebe

Cada Team mini entra na organização com uma conta no Workspace, como qualquer pessoa receberia. Isso significa endereço de e-mail no subdomínio agents do domínio da empresa, no formato nome@agents.suaempresa.com, espaço de armazenamento no Google Drive, agenda e um computador na nuvem.

Esse conjunto é o que permite ao agente continuar trabalhando depois que você fecha o notebook. O Google informa que fluxos agendados, recorrentes ou longos podem continuar rodando na nuvem, não enquanto uma aba do seu navegador está aberta, e sim como um processo que vive do lado da organização. É por isso que a conta própria não é um detalhe burocrático: sem identidade, armazenamento e agenda, o agente não teria onde guardar o que produz nem onde se agendar.

A ressalva continua valendo: 'continuar trabalhando' não é sinônimo de 'entregar sozinho'. O resultado final depende das permissões que o agente tem, de o processo chegar ao fim e de eventuais aprovações no meio do caminho. Um fluxo agendado pode parar esperando um OK humano e só seguir quando alguém responde.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Como se cria um mini: descrever a função, não programar

Criar um agente é escrever uma descrição, não programar. A documentação dos agentes em beta confirma que o agente personalizado é definido por nome, avatar, instruções, habilidades e rotinas, tudo em linguagem natural. Você diz o que aquele agente faz, quais regras ele segue e quais ferramentas pode tocar.

O erro comum é achar que a linguagem natural substitui a configuração de acesso. Não substitui: escrever a função é uma parte, e conceder acesso aos arquivos e às integrações é uma configuração separada, feita à parte. Criar um agente de equipe depende de autorização do administrador, o usuário comum não cria um Team mini por conta própria se a criação não estiver habilitada para ele.

Exemplo: Imagine que a função seja 'reunir os números da semana e montar o relatório'. Escrever essa frase é o começo, não o fim. Falta dizer de onde vêm os números, em que formato o relatório deve sair, o que fazer quando um dado faltar e quais pastas o agente pode consultar para buscá-los. Quanto mais detalhe na descrição, menos suposição o agente faz, e menos retrabalho na revisão.

Um jeito prático de escrever instruções é tratar como se fosse o recado que você daria a alguém no primeiro dia de trabalho: o objetivo, o passo a passo, os padrões que devem ser seguidos e o que nunca deve ser feito sem perguntar.

Fonte: <https://knowledge.workspace.google.com/p/gemini-agent-beta>

## O que o agente consegue fazer no dia a dia

Os Gemini minis são desenhados para atividades específicas e repetitivas da rotina empresarial, que costumam tomar tempo sem exigir decisão estratégica. São tarefas do tipo: todo mundo sabe como fazer, mas ninguém quer fazer toda semana.

A divisão de trabalho entre agentes é onde a proposta ganha força. É possível repartir um projeto entre assistentes diferentes, atribuindo a cada um uma responsabilidade: enquanto um agente acompanha o andamento de uma atividade, outro reúne informações e prepara o relatório. Diferentes etapas podem rodar em paralelo, cada uma com escopo próprio.

Independentemente do exemplo, o padrão de uso é o mesmo: escolha algo que se repete, tenha fonte definida e formato de saída conhecido, e descreva a função com detalhe suficiente para outra pessoa executar sem perguntar.

- Acompanhar a integração de novos clientes.
- Elaborar relatórios semanais de vendas.
- Verificar as etapas necessárias para o lançamento de produtos.
- Identificar obstáculos em projetos.
- Organizar listas de tarefas.
- Revisar documentos conforme orientações da empresa, como as diretrizes de identidade de uma marca.

Fonte: <https://www.techtudo.com.br/guia/2026/12/google-apresenta-gemini-minis-agentes-de-ia-que-trabalham-em-equipe-edsoftwares.ghtml>

## Como funciona na prática: Chat e Docs

No Google Chat, você menciona o agente do mesmo jeito que menciona um colega e pede a tarefa: pedindo para ele fazer algo, esclarecendo uma dúvida ou compartilhando um resultado com o resto do time. No Google Docs, você chama o agente em um comentário pedindo uma alteração em um trecho do documento.

A vantagem desse desenho é que nada de novo precisa ser instalado ou aprendido: a interação acontece onde a equipe já conversa e já escreve. E, no Docs, a mudança pedida ao agente fica registrada no histórico de versões, pronta para alguém revisar antes de valer, a mesma mecânica de acompanhamento que a equipe já usa em qualquer edição feita por um colega.

- No Chat, marque o agente como marcaria um colega e escreva o pedido da tarefa.
- No Docs, abra um comentário no trecho do documento e chame o agente pedindo a alteração.
- Depois da ação do agente, confira o histórico de versões e revise a mudança antes de tratá-la como definitiva.
- Confirme se a colaboração já apareceu na sua conta: o suporte a vários usuários em Chat, Docs e e-mail chega em ondas, nas próximas semanas.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## O que o agente enxerga — e o que ele não enxerga

O Team mini recém-criado começa sem acesso a nada privado. Ele não entra na sua caixa de e-mail, não lê conversas privadas e não abre arquivos fechados. Para que o agente consulte um conteúdo, é preciso autorizar: compartilhando a pasta ou o documento, encaminhando a mensagem para ele ou incluindo o agente em grupos e espaços específicos.

Essa barreira é importante e também é fácil de exagerar. 'Não enxerga seu e-mail' é uma barreira de acesso, não uma garantia de privacidade. Uma vez compartilhado, o conteúdo passa a fazer parte do alcance do agente, e tudo que estiver naquele alcance pode ser usado na tarefa. Do outro lado, o Personal mini tem comportamento diferente: ele age sob a identidade e as permissões da conta do usuário, ainda que só alcance o que lhe foi concedido.

Por isso, a regra de desenho de acesso é a mesma de qualquer fornecedor de serviço: conceda o mínimo necessário para a tarefa. Se o relatório semanal usa três planilhas, o agente precisa das três, não da pasta inteira do time. Cada mini ainda tem um humano responsável, e ações consideradas sensíveis podem exigir a aprovação dessa pessoa.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Os números

- 9 de dezembro de 2026: data do anúncio público do Gemini agent e dos Gemini minis.
- 7 de dezembro de 2026: início da distribuição gradual, confirmado na documentação dos agentes em beta, dois dias antes do anúncio público.
- 2 tipos de agente: Personal mini (para uma pessoa, sob a identidade dela) e Team mini (com conta própria na organização).
- 4 planos elegíveis na primeira fase: Business Standard, Business Plus, Enterprise Standard e Enterprise Plus.
- 4 categorias fora da primeira fase: contas pessoais, Google One, Education e Enterprise Starter.
- 1 endereço de e-mail por Team mini, no formato nome@agents.suaempresa.com, no subdomínio agents do domínio da empresa.
- 0 data anunciada: o Google não informou quando os minis chegam a contas pessoais nem quando haverá disponibilidade geral.

Fonte: <https://knowledge.workspace.google.com/p/gemini-agent-beta>

## Quem pode usar hoje

Os Gemini minis são voltados inicialmente a clientes corporativos do Google Workspace. A versão experimental está disponível para organizações com os planos Business Standard, Business Plus, Enterprise Standard e Enterprise Plus, e só depois que o administrador habilita os recursos Beta. A distribuição é gradual e mundial, o que significa que mesmo uma organização elegível pode não ver a novidade na conta no primeiro dia.

Na primeira etapa, os Team minis são a prioridade. Os agentes pessoais e as outras funcionalidades de colaboração serão liberados posteriormente, sem data. As contas que ficam de fora dessa fase são as pessoais, o Google One, a linha Education e o Enterprise Starter.

Vale separar os dois produtos do anúncio para não haver confusão. O Gemini agent geral, que é o agente geral, também está previsto para novos clientes do plano Business Starter, mas em uma experiência separada, na web e no aplicativo móvel, não se trata dos minis. São frentes diferentes, com disponibilidade diferente.

Se a sua organização não está em nenhum dos quatro planos, o caminho prático é confirmar com quem cuida do Workspace em qual unidade organizacional a liberação já chegou, antes de montar qualquer plano de uso.

Fonte: <https://knowledge.workspace.google.com/p/gemini-agent-beta>

## Como o administrador liga o beta

A habilitação é feita pelo console de administração do Workspace, e exige conta de superadministrador. O resultado esperado é que o grupo ou a unidade organizacional escolhida passe a ter acesso aos recursos beta do Workspace com Gemini, e é justamente esse ponto que exige atenção: ativar ali liga todas as funções beta disponíveis naquele grupo, não só os minis.

1. Entre em admin.google.com com uma conta de superadministrador. Resultado esperado: acesso ao console de administração da organização.
2. Abra o menu AI and agents e depois Settings. Resultado esperado: as configurações de IA e agentes da organização aparecem.
3. Entre em Gemini in Workspace e localize Gemini Beta features. Resultado esperado: a tela de controle dos recursos beta do Workspace com Gemini.
4. Selecione o grupo ou a unidade organizacional que vai receber o acesso. Resultado esperado: apenas aquele escopo é afetado, e não a organização inteira.
5. Ative o recurso. Resultado esperado: O grupo ou a unidade organizacional escolhida passa a ter acesso aos recursos beta do Workspace com Gemini.
6. Antes de confirmar, leia os termos e as restrições que aparecem na tela, já que a ativação inclui todas as funções beta do grupo, não apenas os minis.

```
admin.google.com > AI and agents > Settings > Gemini in Workspace > Gemini Beta features > escolher grupo ou unidade organizacional > ativar
```

Fonte: <https://knowledge.workspace.google.com/admin/generative-ai/workspace-with-gemini/turn-access-to-google-workspace-with-gemini-beta-on-or-off>

## Como começar na prática: trate como uma contratação

A regra prática é escrever a vaga antes de criar o agente. Um agente é uma função com escopo, acesso e responsável, os três elementos de uma contratação. Quem pula a etapa da descrição costuma criar um agente vago e desiste dele na primeira revisão.

Há dois pontos de administrador envolvidos. Quem cria o Team mini é quem recebeu liberação do administrador: nas organizações Enterprise, a criação de agentes de equipe nasce desativada por padrão, e o administrador habilita essa capacidade por grupo. A gestão dos agentes fica concentrada em gemini.admin.google.com, um console anunciado para administrar agentes, gestores, regras de acesso, aprovações, uso e gastos, com liberação gradual.

1. Escolha uma tarefa chata e recorrente da sua semana, com fonte de dados definida e formato de saída conhecido. Resultado esperado: uma tarefa delimitada, do tipo 'reunir os números da semana e montar o relatório'.
2. Escreva a vaga: Nome, cargo e a tarefa descrita em detalhe, incluindo regras e o que o agente deve fazer em caso de dado faltante. Resultado esperado: instruções que outra pessoa conseguiria seguir sem perguntar.
3. Confirme com o administrador se a criação de agentes de equipe está habilitada para o seu grupo. Resultado esperado: você sabe se pode criar agora ou se precisa de liberação.
4. Defina quem é o humano responsável pelo agente e deixe a ação sensível esperando aprovação dessa pessoa. Resultado esperado: existe alguém designado para responder pelo que o agente faz.
5. Conceda só o acesso necessário à tarefa, por compartilhamento de pastas, encaminhamento ou inclusão em espaço autorizado. Resultado esperado: o agente alcança o que precisa e nada além disso.
6. Rode um primeiro teste com relatório não crítico e dados explicitamente compartilhados. Resultado esperado: você vê o resultado antes de ampliar acessos.
7. Revise o primeiro resultado com atenção e ajuste as instruções antes de liberar mais acesso. Resultado esperado: a função melhora com feedback, em vez de virar um erro repetido toda semana.

Fonte: <https://gemini.admin.google.com>

## O que muda para você

Exemplo: Uma equipe de vendas monta toda sexta-feira o relatório semanal com os números da semana. Hoje, alguém coleta as informações, confere, formata e envia, e o trabalho para se a pessoa viaja ou sai de férias na quinta.

Com um Team mini configurado para essa função, o agente recebe um endereço no subdomínio agents da empresa, um espaço no Drive para guardar os relatórios e uma agenda para o fluxo recorrente. Quem cuida do relatório pode encaminhar a base de números para o agente ou compartilhar a pasta onde os dados ficam, sem abrir o restante doDrive para ele. O fluxo agendado roda na nuvem mesmo com o notebook fechado, e o relatório fica pronto para revisão, a pessoa deixa de ser o gargalo e passa a ser o revisor.

O que muda no seu dia: Menos execução manual e mais revisão. E o que não muda: alguém continua responsável, alguém continua aprovando ações sensíveis, e o acesso continua sob controle de quem compartilha. O ganho real aparece nas tarefas chatas e repetitivas, não nas decisões que exigem julgamento.

Fonte: <https://www.techtudo.com.br/guia/2026/12/google-apresenta-gemini-minis-agentes-de-ia-que-trabalham-em-equipe-edsoftwares.ghtml>

## O que conferir antes de confiar

- O beta não tem SLA, garantias contratuais nem suporte técnico. Isso significa que falhas não têm prazo de correção garantido e não há canal de suporte dedicado para esses agentes nessa fase.
- O Google desaconselha usar o beta com cargas críticas e repositórios sensíveis. Some isso ao fato de que algumas proteções de conformidade ainda não cobrem os dados do agente nem ações executadas em segundo plano, é motivo para não colocar informação sensível em experimento sem avaliação prévia da equipe de TI.
- Ativar o Gemini Beta features no console libera todas as funções beta disponíveis para aquele grupo ou unidade organizacional, não só os minis. Leia os termos e as restrições antes de permitir.
- Criação de agente de equipe está desativada por padrão nas organizações Enterprise; o administrador precisa habilitar por grupo. Antes de prometer um agente a um time, confirme essa habilitação.
- Barreira de acesso não é garantia de privacidade. Uma vez compartilhado um documento ou encaminhada uma mensagem ao agente, aquele conteúdo entra no alcance dele.
- 'Continuar trabalhando na nuvem' não é promessa de entrega automática. A entrega final depende das permissões, da conclusão do processo e das aprovações no caminho.
- A liberação é gradual e mundial: Se a novidade ainda não aparece na sua conta, isso é esperada e não indica erro de configuração.
- Desligar o beta bloqueia a criação de novos agentes, mas não apaga nem interrompe automaticamente os que já existem. Para bloqueio e exclusão, existe um procedimento administrativo específico, não faça isso por padrão.
- Nada de acesso amplo por conveniência: Conceda só o que a tarefa pede, e revise os acessos sempre que a função mudar.

Fonte: <https://knowledge.workspace.google.com/p/gemini-agent-beta>

## Glossário

- Google Workspace: O pacote de ferramentas da Google para empresas, que inclui Gmail, Docs, Drive, Agenda e Chat.
- Gemini agent: O agente geral anunciado pelo Google em 9 de dezembro de 2026, que executa etapas em vários aplicativos do Workspace.
- Gemini mini: Agente de IA especializado em tarefas de trabalho, criado por descrição em linguagem natural e otimizado para o Gemini 4 Neon.
- Personal mini: Mini que atende uma única pessoa, trabalhando com as ferramentas e os arquivos concedidos a ela e sob a identidade da conta do usuário.
- Team mini: Mini com conta própria dentro da organização, capaz de receber solicitações de diferentes integrantes da equipe.
- Agente em beta: Recurso experimental liberado por escolha do administrador, com liberação gradual e sem as garantias de um produto final.
- SLA: Acordo de nível de serviço, o compromisso formal de prazo e disponibilidade; não existe para os agentes em beta.
- Unidade organizacional: Divisão da estrutura de uma empresa no console de administração, usada para aplicar configurações a um subconjunto de usuários.
- Superadministrador: Conta com permissão máxima no console de administração do Workspace, necessária para ativar recursos beta.
- Histórico de versões: Registro de alterações de um documento no Google Docs, que permite ver e reverter mudanças feitas por pessoas ou por agentes.
- Console de administração dos agentes: Ambiente em gemini.admin.google.com, anunciado para administrar agentes, gestores, regras de acesso, aprovações, uso e gastos, com liberação gradual.

Fonte: <https://knowledge.workspace.google.com/p/gemini-agent-beta>

## Para onde ir depois

- Comece pela tarefa mais chata da sua semana e escreva a função dela como se estivesse descrevendo um cargo: nome, escopo, regras e o que fazer quando algo faltar.
- Confirme com o administrador da sua organização em qual grupo ou unidade organizacional a liberação já chegou e se a criação de agentes de equipe está habilitada.
- Monte o primeiro piloto com relatório não crítico e dados explicitamente compartilhados, sem conceder acessos desnecessários.
- Defina o humano responsável pelo agente e configure as ações sensíveis para esperarem aprovação.
- Revise o primeiro resultado com calma e ajuste as instruções antes de ampliar o acesso.
- Acompanhe as próximas ondas de liberação, já que os minis pessoais e a colaboração com vários usuários em Chat, Docs e e-mail chegam depois dos Team minis.

Fonte: <https://gemini.admin.google.com>

## Além do vídeo

- O Gemini agent geral, além dos minis, também está previsto para novos clientes do plano Business Starter, mas apenas em uma experiência separada na web e no aplicativo móvel, não se trata dos minis.
- O Google não anunciou data para a disponibilidade geral dos minis nem para quando os recursos chegarão a usuários de contas pessoais.
- Entre as aplicações citadas está revisar documentos conforme as diretrizes da empresa, como as diretrizes de identidade de uma marca.
- O console de administração dos agentes em gemini.admin.google.com foi anunciado para concentrar agentes, gestores, regras de acesso, aprovações, uso e gastos, com liberação gradual.
