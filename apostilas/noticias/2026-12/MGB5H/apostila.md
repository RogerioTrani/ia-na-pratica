# Um clique no Gmail dispara um trabalho inteiro

_2026-12-18 · noticia_

Esta apostila explica a expansão global do Gemini agent for business, o agente para empresas que o Google abriu em 9 de dezembro para empresas em geral, no web e no mobile. Ela destrincha cada parte do anúncio: o agente operando dentro da AI Inbox do Gmail, a conexão com Jira, Microsoft 365, Salesforce, ServiceNow e Slack, a consulta direta a BigQuery, Databricks e Snowflake sem mover arquivo, os minis criados sem código e a escolha de modelo dentro da plataforma. Depois de ler, você sabe separar o que já está disponível do que ainda é preview, entende de onde vêm os números de precisão, latência e consumo de token apresentados pelo Google e o que eles não garantem.

## O fato

Em 9 de dezembro, o Google abriu o Gemini agent for business para empresas em geral, no mundo todo, com entrega no web e no mobile. O agente tinha nascido em outubro, reservado às grandes contas, e a expansão global vem acompanhada de recursos novos para o trabalho que os times fazem todos os dias. Na mesma nota, o Google antecipa uma experiência de agente pessoal para consumidores.

O agente trabalha dentro das ferramentas que a empresa já usa, ligado aos dados e aos controles da organização. Ele redige mensagens, consulta bancos de dados, organiza agendas e aciona assistentes especializados para tarefas repetíveis, tudo a partir de uma única caixa de prompt que carrega o contexto do negócio.

O anúncio se apoia em três frentes: o agente embutido no Google Workspace, a conexão direta com sistemas de registro e com dados em outras nuvens, e a liberação para que o administrador inclua modelos da Anthropic e da OpenAI ao lado dos modelos do Google. Empresas já podem usar essas capacidades, segundo o próprio Google.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## Por que isso importa

O Google descreve a mudança que está acontecendo com uma frase: as pessoas deixaram de querer que a IA saiba das coisas e passaram a querer que ela faça. Um modelo que responde bem continua dependente de alguém para executar. Um agente recebe a intenção, quebra em etapas, busca informação onde ela está, produz o resultado e devolve pronto para aprovação. A diferença não é de qualidade de resposta, é de quem faz o trabalho.

Isso explica por que a empresa começou pelo público corporativo. O Google afirma que levou o agente primeiro às grandes contas porque ali a barra de segurança, governança, privacidade e controles é mais alta. Quando um agente pode escrever em nome de alguém e mexer em sistemas, a pergunta deixou de ser apenas de desempenho de modelo e passou a ser de permissão, registro de auditoria e controle de quem vê o quê.

O segundo ponto é o lugar de entrada. Levar o agente para dentro do Gmail e do Sheets significa que a tarefa começa onde ela já estava, e não em uma janela separada para a qual é preciso copiar informação e depois colar o resultado de volta. Cada troca de janela perdida é contexto perdido, e contexto é justamente o que faz um agente acertar.

Para o mercado de IA aplicada, o anúncio marca também uma mudança de oferta. A escolha deixou de ser entre modelos e passou a ser entre plataformas: quem reúne, num só ambiente administrado, os modelos próprios e os de concorrentes tenta virar o ponto de controle do trabalho com IA dentro da empresa.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## Onde o agente aparece: dentro da AI Inbox do Gmail

O agente não mora em uma aba separada. Ele foi levado para dentro do Google Workspace, incluindo a AI Inbox do Gmail, a área da caixa de entrada onde as mensagens ficam organizadas por prioridade. É ali que uma mensagem chega e um único clique dispara um trabalho de várias etapas: redigir a resposta, puxar dados para uma planilha do Sheets ou combinar agendas.

Um clique que dispara várias etapas é o detalhe que torna isso útil. Um chat devolve texto e para aí. Um agente pega a intenção, decide quais passos são necessários, busca informação, monta o resultado e volta para você aprovar. O Google diz explicitamente que a coordenação de agendas acontece com a sua permissão: a pessoa continua no circuito antes de a ação sair.

A consequência prática para quem trabalha por e-mail é a redução do trajeto. A tarefa não começa em uma ferramenta de IA aberta ao lado, com copiar e colar no meio do caminho. Ela começa no ponto onde o trabalho já estava, aproveitando o contexto que a própria mensagem carrega, como quem escreveu, o que já foi dito e o que precisa ser feito em seguida.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Fora do Google: Jira, Microsoft 365, Salesforce, ServiceNow e Slack

O trabalho de um time não cabe inteiro em uma suíte. O mesmo agente se conecta diretamente a Jira, Microsoft 365, Salesforce, ServiceNow e Slack, entre outras ferramentas. Vêm junto mais de 20 integrações de parceiros de padrão aberto, e o Google traz Salesforce Data 360, Slack e Tableau para dentro do Gemini para empresas.

Padrão aberto significa que a conexão segue uma especificação pública, e não um acordo privado entre dois fornecedores. Na prática, isso barateia ligar um sistema novo e evita que cada integração vire um projeto separado de engenharia. A lista de integrações de parceiros está na página de parceiros do Google Cloud, que cobre ferramentas como HubSpot, Jira e ServiceNow.

O efeito para o usuário é a pergunta única. Responder hoje ao estado de um cliente costuma exigir abrir três sistemas e juntar as pontas na mão. Um agente que atravessa esses sistemas devolve uma resposta só, trazendo o que encontrou em cada lugar, e é aí que o ganho de tempo aparece para quem depende de informação distribuída.

Fonte: <https://cloud.google.com/blog/topics/partners/introducing-partner-plugins>

## Consulta ao dado onde ele já está

Esta é a parte que costuma virar projeto de TI. O agente se conecta diretamente aos dados da empresa no BigQuery, em aplicativos de negócio e em outras nuvens, sem mover arquivos e sem pagar taxa de transferência no caminho. Para Databricks e Snowflake, a consulta em linguagem simples está em preview.

Taxa de transferência é o custo de tirar dado de uma nuvem para processá-lo em outro lugar. Quando uma consulta analítica exige copiar tabelas grandes, esse custo aparece na fatura e no cronograma, e ainda cria uma cópia extra do dado circulando por aí. Consultar no local onde o dado já mora resolve as duas coisas ao mesmo tempo, o custo e a superfície de dados soltos.

A consulta em linguagem simples encurta o caminho entre a pergunta e a resposta. Uma pessoa que sabe o que quer medir não precisa mais esperar por quem sabe escrever a consulta; ela pergunta em português e o agente traduz para a base certa. O ganho típico não é de custo, é de fila: a informação deixa de depender de uma pessoa específica para existir.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## Knowledge Catalog: a peça por trás das respostas melhores

O Google atribui boa parte do ganho a uma peça chamada Knowledge Catalog, ligada por padrão e ainda em preview. A função de um catálogo desses é descrever o que os dados significam, qual tabela guarda clientes, o que cada campo quer dizer, quem tem autorização para ver o quê. Com esse mapa, o agente entende o contexto do negócio antes de responder.

É daí que vem também a parte de governança. Com o catálogo ativo, o agente enxerga apenas os registros que a pessoa tem autorização de ver. Sem esse mapa, a escolha de tabelas e linhas depende de inferência, e o resultado oscila entre responder errado e responder certo para a pessoa errada. Qualidade de resposta e controle de acesso nascem do mesmo lugar, o que torna o catálogo um investimento duplo.

A conta apresentada pelo Google para essa configuração é respostas quase 4 vezes mais precisas, latência até 33% menor e consumo de token até 75% menor, na mesma pergunta. Menos token consumido significa custo de inferência menor, porque modelos cobram por volume processado; menor latência significa resposta mais rápida. Os três números vêm do anúncio da empresa e dependem do tamanho e do desenho da base de cada organização, então funcionam como direção, não como garantia.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## Minis: colegas de IA especializados, sem uma linha de código

Minis são colegas de IA especializados, criados sem uma linha de código e apresentados em preview. O Google os aponta para o trabalho repetível do time, como onboarding de uma pessoa nova, relatório semanal de pipeline e checagem de lançamento. A pessoa descreve o que o mini deve fazer e libera o acesso ao conhecimento necessário para executar a tarefa.

Há duas camadas. Os minis pessoais funcionam como uma extensão privada do seu próprio fluxo, fazendo o que você faz sempre, sem que você precise pedir cada vez. Os minis de time cuidam da coordenação contínua entre pessoas e sistemas, o trabalho que hoje depende de alguém lembrar todo mundo de atualizar alguma coisa.

A segunda camada é onde o tamanho da mudança aparece. Todo mini recebe identidade própria, e o mini de time ganha conta no Workspace, o que permite a ele colaborar entre equipes. Identidade própria quer dizer que o mini entra no diretório da empresa como um ator com permissões próprias, e não como um script rodando com as credenciais de quem clicou. Para quem cuida de segurança, é isso que torna a ação auditável, porque permite perguntar quem fez o quê e revogar quando for preciso.

A Logitech é citada no anúncio como exemplo desse desenho: trata os minis como colegas novos, com caixa de entrada própria e assento na conversa do time. É uma forma de mostrar que o mini não é um assistente que responde quando chamado, e sim um participante do fluxo, com lugar e escopo definidos.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## Escolha de modelo: Claude hoje, OpenAI em preview

O anúncio parte de uma premissa explícita: nenhum modelo serve para todo trabalho. Além da família Gemini 4, o administrador da empresa pode optar por incluir modelos de outros fornecedores dentro do agente. Claude Opus 5.5 e Claude Sonnet 5.5, da Anthropic, já podem ser ligados pelo administrador. Os modelos da OpenAI entram no Gemini agent em preview na semana seguinte ao anúncio de 9 de dezembro, com expansão nas semanas seguintes.

O Google afirma que, uma vez liberados esses modelos, o Google Cloud será o único hyperscaler a oferecer os três grandes modelos fechados de fronteira dentro de uma única plataforma corporativa unificada. A frase é uma afirmação da empresa sobre o seu posicionamento, e não o resultado de um teste independente.

Por que isso importa para o time técnico: quando os modelos estão na mesma plataforma, a governança é uma só. Controle de acesso, registro de uso e política de dados valem para todos, e trocar de modelo deixa de exigir contrato novo, integração nova e ciclo de aprovação novo. Modelos fechados de fronteira são os vendidos por assinatura, sem pesos públicos, normalmente no topo de desempenho em tarefas difíceis, e hyperscaler é o grande provedor de nuvem.

Fonte: <https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent>

## O pano de fundo: a corrida de modelos e a programação agêntica

A expansão do agente não veio sozinha. No mesmo anúncio, o Google diz ter lançado quatro modelos da família Gemini 4 em sequência rápida, com o Neon posicionado como o ponto ideal entre raciocínio de fronteira, alta velocidade e custo menor, e informa que o modo de IA da Busca roda sobre esse modelo. O Google também cita o Nano Banana 3, seu modelo mais recente de geração de imagens, anunciado no dia anterior.

O dado mais interessante para quem trabalha com software vem da programação agêntica: em um período de quatro semanas usando um modelo do Gemini 4 no Antigravity, o Google afirma que seus engenheiros viram aumento superior a 35% no volume de código enviado e queda de 30% nos rollbacks, as reversões de mudanças que deram problema. A empresa também informa que os usuários ativos diários do Antigravity subiram mais de 60%.

Essa sequência explica a decisão de negócio. Um agente de trabalho só é confiável quando o modelo por trás dele acerta em tarefas longas, com muitas etapas encadeadas, e é exatamente aí que o Google está dizendo que houve salto. A leitura honesta é que a infraestrutura de modelos amadureceu o suficiente para justificar a abertura a um público muito maior, mesmo com várias funcionalidades ainda marcadas como preview.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## Os casos apresentados pelo Google

Desde outubro, quando o agente chegou a um grupo seleto de clientes, o Google cita quatro empresas que já trabalham com ele. Os casos valem menos como promessa e mais como mapa do que a plataforma faz hoje, porque cada um ilumina uma parte diferente do produto.

A leitura conjunta dos quatro é que o valor não aparece na conversa com a IA, aparece no ponto em que o agente atravessa duas ou mais ferramentas e devolve algo pronto, com uma pessoa aprovando no fim. É aí que dias viram minutos, como nos casos de proposta comercial.

- Deloitte Consulting LLP e Pyl.Tech: fluxos de go-to-market e de proposta que levavam dias, atravessando Outlook, HubSpot e Drive, passaram a rodar como tarefa automática e a fechar em minutos ou durante a noite. O caso mostra o agente ligando e-mail, CRM e armazenamento de arquivos sem intervenção em cada etapa.
- Logitech: está incorporando minis como novos colegas de time, com caixa de entrada própria e assento nas conversas. O caso mostra a camada de identidade do produto, em que o mini entra no fluxo de trabalho com lugar e permissões definidos.
- AirAsia Next: conectou o agente ao BigQuery, aos repositórios de código e ao Workspace em dias, transformando dado vivo em correção de engenharia e relatório pronto para compartilhar. O caso mostra o caminho entre consultar dado no lugar onde ele está e produzir um entregável que alguém usa.
- Os três casos vêm do anúncio do Google e descrevem uso em ambiente controlado, com clientes que tinham acesso antecipado. Eles não dizem quanto cada empresa economizou nem quanto Rendiam por tarefa.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## Os números do anúncio

Cada número abaixo vem do anúncio do Google ou do post correspondente no Google Cloud, e o que ele significa está escrito junto. O que não dá para concluir a partir dele também, porque em vários casos o recorte informado é mais estreito do que a manchete sugere.

- 9 de dezembro: data da expansão global do Gemini agent for business para empresas em geral, no web e no mobile.
- Outubro: mês em que o agente para empresas foi apresentado, primeiro para grandes contas.
- Mais de 20: integrações de parceiros de padrão aberto lançadas junto com a expansão.
- Quase 4 vezes: melhora de precisidade nas respostas atribuída pelo Google à camada do Knowledge Catalog, comparando a mesma pergunta feita com o catálogo ativo. Não é uma média garantida para qualquer base de dados.
- Até 33% a menos de latência: resposta mais rápida na mesma configuração. É um teto informado pelo Google, e o resultado depende do volume e do desenho da base de cada empresa.
- Até 75% a menos de consumo de token: custo de inferência menor na mesma configuração. Reduz o preço de cada chamada, mas não diz nada sobre quantas chamadas o seu uso vai gerar.
- Quase 90%: parcela da Fortune 100 que, segundo o Google, já usa Gemini. Isso não equivale a quantas usam o agente, e muito menos os minis, que estão em preview.
- Mais de 100 milhões: licenças de IA para trabalho de conhecimento vendidas pelo Google, somando todos os seus serviços de IA. É um total amplo, não o número de clientes do Gemini agent for business.
- 1 bilhão: pessoas que usam o aplicativo Gemini, citadas como contexto da mudança de uso de saber para fazer.
- Mais de 60%: crescimento dos usuários ativos diários do Antigravity, a ferramenta de desenvolvimento do Google.
- Mais de 35% de aumento em envios de código e 30% de queda em rollbacks: resultado observado por engenheiros do Google em um período de quatro semanas usando um modelo do Gemini 4 no Antigravity. Vale para esse ambiente interno, no recorte informado, e não é medida de produtividade de um time externo.
- Mais de 100 trilhões de tokens cruzados 50% mais rápido que os modelos anteriores: marca de adesão ao Neon, citada como sinal de recepção.
- Minutos ou durante a noite: tempo em que os fluxos de proposta da Deloitte Consulting LLP e da Pyl.Tech, que levavam dias, passaram a fechar.
- Dias: tempo que a AirAsia Next levou para ligar o agente ao BigQuery, aos repositórios de código e ao Workspace.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## O que muda para você

Para uma empresa que já usa o Workspace, a mudança começa pequena e é concreta: uma caixa na entrada em que um clique resolve o que hoje é copiar, colar e esperar. O ponto de virada é que o trabalho repetível passa a ter um dono automático, e a pessoa sai do papel de mensageiro entre sistemas.

Para quem cuida de TI e segurança, a conversa muda de natureza. Em vez de avaliar mais uma ferramenta isolada, entra em pauta o escopo de acesso de cada agente, a identidade dos minis no diretório e o que o catálogo de conhecimento expõe. Vale lembrar que o próprio Google lembra que recursos de IA generativa são experimentais, o que reforça a necessidade de revisão humana antes de qualquer saída chegar a um cliente.

Para quem não usa Google no trabalho, ainda há sinal relevante: as integrações com Salesforce, Slack, Jira, ServiceNow e Microsoft 365 mostram que o desenho do mercado é atravessar sistemas, e não prender o usuário a uma suíte. A expectativa criada aqui se aplica a qualquer fornecedor que venha depois.

Imagine que o seu time entrega um relatório de pipeline toda sexta-feira. Descreva numa frase o que esse relatório precisa mostrar, libere o acesso à planilha e ao sistema onde a informação já está, e acompanhe o resultado por uma semana. Escolha uma tarefa chata, repetível e visível, porque é assim que dá para perceber se o agente economizou tempo de verdade.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Onde ativar

Empresas que já usam o Workspace entram pelo programa Gemini Beta. Nos planos Team, a inscrição acontece de forma automática, no próprio fluxo de cadastro do plano. Grandes contas tratam a ativação com o time de contas do Google.

O post do Google Cloud sobre o agente, assinado por Thomas Kurian e publicado em 9 de dezembro, detalha o lado administrativo e cita um console de administração dedicado à gestão do ambiente. O post do Google Workspace descreve o agente operando dentro das ferramentas do dia a dia, é a leitura mais direta para quem vai usar e não configura.

```
https://knowledge.workspace.google.com/p/gemini-agent-beta
https://enterprise.gemini.google.com/signup/gemini_team
https://cloud.google.com/blog/topics/partners/introducing-partner-plugins
```

Fonte: <https://knowledge.workspace.google.com/p/gemini-agent-beta>

## O que fazer hoje

O caminho mais curto para testar o agente não é instalar nada, é escolher bem a primeira tarefa. Uma tarefa resolvida por semana vale mais que dez promessas de roadmap, e os passos abaixo servem tanto para quem já tem acesso quanto para quem vai pedir ao administrador.

1. Escolha a tarefa repetível que consome o seu fim de semana, como uma proposta comercial, um relatório semanal de pipeline ou um onboarding, e anote quanto tempo ela leva hoje e por quantas ferramentas o dado passa. Resultado esperado: você tem uma tarefa com linha de base, capaz de ser comparada depois de uma semana.
2. Descreva numa frase o que o agente deve fazer, do input ao output, como se estivesse explicando para uma pessoa nova do time. Resultado esperado: a frase vira a configuração do mini e o critério com que você vai cobrar o resultado.
3. Libere apenas o acesso necessário para aquela tarefa, nenhuma planilha, sistema ou pasta além do que a frase do passo anterior exige. Resultado esperado: o mini trabalha com escopo mínimo, e você consegue explicar a um auditor por que cada permissão está ali.
4. Rode a tarefa por uma semana real e compare o resultado com a linha de base anotada no primeiro passo, olhando tempo, correções necessárias e o que ainda ficou com você. Resultado esperado: você decide com evidência se a tarefa escala para o time ou volta para a prancheta.
5. Peça ao administrador a liberação do que depende dele, como o acesso ao Workspace, os modelos externos e o catálogo de conhecimento, e confirme o que ainda está marcado como preview. Resultado esperado: a ativação não trava no meio por uma permissão que ninguém tinha previsto.

Fonte: <https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/>

## O que conferir

Antes de desenhar um processo em cima desse agente, separe o que já está liberado do que ainda está em preview, e lembre que preview quer dizer funcionalidade exposta ao uso sem compromisso de versão final. A maior parte das novidades que chamam atenção está nessa segunda categoria, e a porta de entrada delas é o administrador da sua empresa, não você.

Os números de ganho são declarações do fornecedor, com recorte que ele não detalha publicamente. Use-os como direção de investimento, não como meta contratual, e confirme na sua base o que eles prometem.

- Estão em preview: os minis, a consulta em linguagem simples a Databricks e Snowflake, o Knowledge Catalog ligado por padrão e a chegada dos modelos da OpenAI ao agente, prevista para a semana seguinte ao anúncio de 9 de dezembro, com expansão nas semanas seguintes.
- Já disponível hoje: a liberação, pelo administrador, de Claude Opus 5.5 e Claude Sonnet 5.5 dentro do ambiente, ao lado da família Gemini 4.
- Muitas decisões passam pelo administrador: acesso a dados, modelos habilitados, escopo de cada mini e integração com sistemas externos. Alinhe isso antes de prometer automação para o seu time.
- A execução no Gmail depende de permissão explícita, inclusive na organização de agendas. Confira o que o agente pode fazer sem você aprovar e o que exige um clique seu.
- Os números de precisão, latência e token são do Google, para a configuração que ele descreve, e não são SLA nem média de mercado. Não generalize para uma base de tamanho ou organização diferentes.
- Quase 90% da Fortune 100 usa Gemini, e mais de 100 milhões de licenças de IA para trabalho de conhecimento foram vendidas somando todos os serviços do Google. Nenhum dos dois números mede adoção do agente nem dos minis.
- O resultado de produtividade em código vale para engenheiros do Google, em quatro semanas, no Antigravity, usando um modelo do Gemini 4. Não é medida de um time externo em outro ambiente.
- Revisão humana continua obrigatória: proposta comercial e resposta a cliente saem em nome da empresa, e o próprio anúncio trata recursos de IA generativa como experimentais.
- Confira na página de parceiros do Google Cloud se a ferramenta específica do seu time aparece entre as integrações de padrão aberto, porque a lista é o que sustenta a promessa de atravessar sistemas.
- Trate cada mini como um novo colaborador no inventário de acessos: identidade própria, conta no Workspace para os minis de time, escopo documentado e responsável humano definido para o que ele envia.

Fonte: <https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent>

## Glossário

- Agente: programa de IA que executa uma tarefa em várias etapas, buscando informação e agindo em sistemas, em vez de apenas responder a uma pergunta.
- AI Inbox: área da caixa de entrada do Gmail onde mensagens são organizadas por prioridade e onde o agente é acionado com um clique.
- Mini: colega de IA especializado, criado sem código, para uma tarefa repetível do time. Pode ser pessoal ou de time.
- Mini pessoal: extensão privada do fluxo de uma pessoa, fazendo o que ela pede de forma recorrente.
- Mini de time: agente que cuida da coordenação contínua entre pessoas e sistemas, com conta própria no Workspace.
- Knowledge Catalog: catálogo que descreve os dados da empresa, o que cada base significa e quem pode ver o quê, dando contexto ao agente.
- Preview: fase em que o recurso já pode ser usado, mas ainda não é uma versão final nem tem compromisso de disponibilidade.
- Hyperscaler: grande provedor global de nuvem, como Google Cloud, Amazon Web Services e Microsoft Azure.
- Modelo fechado de fronteira: modelo de IA de maior desempenho, vendido por assinatura, cujos pesos não são públicos.
- Integração de padrão aberto: conexão entre sistemas construída sobre uma especificação pública, em vez de um protocolo privado de fornecedor.
- Taxa de transferência: custo cobrado por mover dados de fora de uma nuvem. Consultar o dado no lugar onde ele está evita essa cobrança.
- Token: unidade de texto que os modelos de IA processam. O volume de tokens usados é o que a maioria dos planos cobra.
- Latência: tempo entre a pergunta e o início ou fim da resposta do modelo.
- Sistema de registro: ferramenta onde a informação oficial de uma empresa fica guardada, como CRM ou gestão de projetos.
- Fluxo de go-to-market: sequência de trabalho que leva um produto ou proposta até o cliente, incluindo material comercial e orçamento.
- Rollback: reversão de uma mudança já aplicada, geralmente porque ela causou problema.
- Antigravity: ferramenta de desenvolvimento com IA do Google, usada nos números internos de programação agêntica citados no anúncio.
- Gemini Beta: programa de acesso antecipado para empresas que já usam o Workspace.

## Para onde ir depois

- Leia o anúncio oficial do Google sobre a expansão global do agente para empresas, que traz as categorias de uso e os números de precisão, latência e consumo de token.
- Leia o post do Google Cloud, assinado por Thomas Kurian, para o lado administrativo e de plataforma, e o post do Google Workspace para o comportamento do agente dentro do Gmail, do Sheets e das demais ferramentas.
- Consulte a página de parceiros do Google Cloud para ver as integrações de padrão aberto disponíveis, incluindo HubSpot, Jira e ServiceNow.
- Pratique a escrita da tarefa: descreva em uma frase, para três tarefas do seu time, o que o agente deveria fazer do input ao output. Essa frase é o que define se o mini vai funcionar.
- Faça o teste de uma semana em uma única tarefa, com escopo mínimo de acesso, e escreva o resultado comparado à linha de base que você anotou antes.
- Abra com o administrador a conversa sobre identidade de minis e permissões de dados antes de escalar qualquer tarefa para o time, para que a governança venha junto com o primeiro caso de uso.

Fonte: <https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace>

## Além do vídeo

- A página do anúncio traz um bloco de matérias relacionadas do Google Cloud, entre elas um post sobre o que líderes da área esperam de cibersegurança em 2027.
- Entre as matérias relacionadas aparece também a divulgação de um treinamento conjunto do Google com a Kaggle sobre avaliação de IA, além de um modelo de decisão da família Gemini e um post sobre transcrição de áudio real.
- A página encerra com a divulgação da certificação de Google Cloud Professional Agentic Architect.
- O anúncio usa a expressão sistemas de registro e controles corporativos para descrever onde o agente se conecta, mas não detalha quais controles de administração existem em cada plano.
