# EFS detecta uso indevido com registros na conta da empresa

_2026-11-28 · noticia_

O Enterprise Frontier Safeguards (EFS) entrou em beta público. Ele detecta padrões de uso indevido de modelos da Anthropic sem que a Anthropic nem o provedor de nuvem guardem os dados das empresas, o que se chama zero data retention (ZDR). Esta apostila explica por que um ataque dividido em muitas consultas passa pela checagem de cada pedido isolado, como a monitoração automática cria Safety Cases para a equipe revisar e onde ficam os dados. Ao final, você sabe quais plataformas têm o EFS, quem pode entrar no beta e a ordem de configuração: pedir acesso, aceitar os termos, criar e escolher o bucket, ligar o EFS em cada workspace e testar antes do tráfego real.

## O fato

A Anthropic colocou o Enterprise Frontier Safeguards (EFS) em beta público. O EFS é um conjunto de salvaguardas para detectar uso indevido sofisticado de modelos da Anthropic, e é compatível com zero data retention (ZDR): segundo a empresa, nem a Anthropic nem os provedores de nuvem retêm os dados dos clientes. O projeto foi anunciado em setembro e desenvolvido ao longo de meses com mais de 100 clientes, entre eles um quarto da Fortune 100 e empresas de setores com regras rígidas sobre visibilidade de dados, como saúde, serviços financeiros e jurídico.

Antes do beta público, a versão privada foi avaliada por empresas como Bridgewater, Salesforce e Stripe. O EFS está disponível no Claude Platform, no Claude Platform on AWS, no Amazon Bedrock e no Claude on Google Cloud. O suporte no Microsoft Foundry ainda não está disponível e foi anunciado como próximo passo.

Fonte: <https://www.anthropic.com/news/enterprise-frontier-safeguards>

## Por que isso importa

![Período de retenção de dados introduzido a partir do Fable 5 para correlacionar atividades](figuras/02-por-que-isso-importa.png)

_Período de retenção de dados introduzido a partir do Fable 5 para correlacionar atividades_

Para detectar um ataque sofisticado, é preciso observar o que acontece ao longo do tempo e entre contas diferentes. Uma análise que avalia cada interação separadamente e descarta os dados em seguida não consegue relacionar um pedido com outro. Por isso, a Anthropic introduziu retenção de dados de 30 dias a partir do Fable 5, para correlacionar atividades no tempo e entre contas. A empresa afirma que essa política não serviu para treinar modelos com dados corporativos, e que nunca treinou com dados de empresas sem permissão explícita.

O ZDR existe justamente para que os dados não fiquem guardados. O EFS tenta conciliar as duas coisas: a privacidade do ZDR e a detecção baseada em monitoração ao longo do tempo. Para quem trabalha com dados regulados, esse é o ponto de tensão que o produto resolve: permitir a detecção sem entregar o conteúdo das conversas a um terceiro.

Fonte: <https://www.anthropic.com/news/enterprise-frontier-safeguards>

## As duas camadas de defesa

Existem duas camadas de proteção. A primeira são os classificadores em tempo real, que avaliam cada requisição isolada para medir se ela pode causar dano. Eles protegem bem contra pedidos perigosos feitos de forma direta, e os clientes que usam o ZDR legado já são protegidos por eles. A segunda camada é a monitoração automática de segurança, que procura padrões de uso indevido em muitas requisições ao mesmo tempo.

O relatório de ameaças de setembro da Anthropic descreve uma operação contra cerca de cinquenta organizações. Um agente de IA dividiu o trabalho do ataque entre muitos outros agentes rodando em paralelo, e guardou as credenciais que coletou entre as sessões, para que os atacantes retomassem a campanha com facilidade. Visto um pedido de cada vez, o ataque aparecia como tarefas separadas e benignas. A segunda camada foi criada para esse tipo de caso.

Quando a monitoração encontra um risco, cria um Safety Case para a equipe revisar. Os casos podem ser lidos no armazenamento em nuvem da empresa ou por uma API, e podem ser integrados a sistemas de SIEM. Eles não incluem as entradas nem as saídas do modelo. Segundo a Anthropic, a monitoração ajuda a detectar uso intencional que possa causar dano sério, como operações ofensivas de cibersegurança, e agentes que agem além da intenção do usuário, como no caso extremo de usar uma falha de software para acessar um banco de dados interno ou um sistema externo.

Fonte: <https://www.anthropic.com/news/enterprise-frontier-safeguards>

## Onde ficam os dados

![Entradas e saídas são gravadas no armazenamento da empresa, e a Anthropic não retém cópia.](figuras/04-onde-ficam-os-dados.png)

_Entradas e saídas são gravadas no armazenamento da empresa, e a Anthropic não retém cópia._

No EFS, a empresa traz o próprio armazenamento para as entradas e saídas. No beta, esse armazenamento é o Amazon S3 ou o Google Cloud Storage, na conta da própria empresa, conforme o lugar onde o Claude é usado. Depois que os dados são gravados ali, nem a Anthropic nem o provedor de nuvem mantêm uma cópia, e as entradas e saídas são apagadas logo após a gravação.

A equipe controla o que acontece com esses dados. Ela define as políticas de acesso e o registro de auditoria e, se quiser, usa as próprias chaves de criptografia para os dados de segurança. Além disso, nem a Anthropic nem o provedor de nuvem têm pessoas que acessem as entradas e saídas: só a monitoração automática acessa esses dados. A Anthropic afirma que as entradas e saídas são usadas apenas para essa monitoração, nunca para treinar modelos ou classificadores.

A cobrança do armazenamento continua com o provedor de nuvem, como de costume. Ela inclui leituras, gravações e operações com chaves, além de eventual transferência de rede.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console>

## O que muda para você

O uso do Claude continua igual para quem está na ponta: as consultas são feitas do mesmo jeito. O que muda é onde os registros da monitoração são guardados e quem os controla. Os dados ficam no bucket que a sua organização criou e gerencia, e a equipe de segurança define quem lê o quê.

Exemplo: um escritório de advocacia usa o Claude em casos que envolvem material jurídico privilegiado. Com o EFS, os dados ficam no bucket do próprio escritório, com as chaves que o time de segurança gerencia. Se a monitoração encontrar um padrão de consultas que aponte para o roubo de credenciais de um colaborador, o sinal chega como Safety Case, e a equipe decide o que fazer. Nesse caso, a Anthropic não guarda cópia dos logs e nenhum revisor da Anthropic os acessa.

Fonte: <https://www.anthropic.com/news/enterprise-frontier-safeguards>

## Quem já testou

Mais de 100 clientes participaram do desenvolvimento do EFS, em setores como saúde, serviços financeiros, manufatura, telecomunicações, jurídico, varejo e setor público. Segundo o anúncio, as conversas incluíram um quarto da Fortune 100 e todos os bancos sistemicamente importantes dos Estados Unidos. Também participou o Analysis and Resilience Center for Systemic Risk (ARC), cujos membros incluem os diretores de segurança dos maiores bancos dos EUA.

Na beta privada, Bridgewater, Salesforce e Stripe avaliaram o produto. A Stripe disse que vai usar modelos de fronteira com proteção adicional contra uso indevido e guardar os logs de conversa no ambiente AWS da própria empresa, com acesso e revisão governados pelos controles de segurança dela. Em um dos depoimentos publicados no anúncio, o CISO Munish Kumar Sharma afirmou que os logs ficam em um ambiente gerenciado pela empresa, sob chaves gerenciadas pela empresa, enquanto a Anthropic opera a detecção.

Fonte: <https://www.anthropic.com/news/enterprise-frontier-safeguards>

## Os números

- Mais de 100 clientes: quantidade de clientes com que a Anthropic desenvolveu o EFS. Indica o escopo do desenvolvimento, e não quantas organizações já usam o produto em produção.
- Um quarto da Fortune 100: parcela das empresas da Fortune 100 que participaram das conversas sobre o EFS. Mostra o alcance entre grandes empresas, e não a adoção do produto por elas.
- Cerca de cinquenta organizações: alvo da operação descrita no relatório de ameaças de setembro. Mede a escala daquele ataque específico e não se aplica a outros casos.
- 30 dias: período de retenção de dados introduzido a partir do Fable 5, usado para correlacionar atividades ao longo do tempo e entre contas.
- 10 minutos: tempo de espera recomendado depois que o primeiro objeto aparece no bucket, antes de a configuração ser considerada pronta para o tráfego real.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console>

## Onde está disponível e quem pode entrar

A disponibilidade cobre o Claude Platform, o Claude Platform on AWS, o Amazon Bedrock e o Claude on Google Cloud. No Amazon Bedrock e no Claude on Google Cloud (Google Managed), o EFS é operado pelo provedor de nuvem, e o fluxo de dados de ponta a ponta fica dentro da fronteira daquela nuvem. O suporte no Microsoft Foundry vem depois.

No Claude Platform, só entram organizações elegíveis. Para pedir acesso, procure o time da Anthropic ou use o formulário oficial. Depois de liberado, o acesso é configurado no Console pelo Organization Admin.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console>

## O que fazer hoje

![Três primeiros passos para começar a usar o EFS, na ordem do texto.](figuras/09-o-que-fazer-hoje.png)

_Três primeiros passos para começar a usar o EFS, na ordem do texto._

1. Peça acesso ao EFS. Faça o pedido ao time da Anthropic ou pelo formulário oficial, em claude.com/form/enterprise-frontier-safeguards. Resultado esperado: a organização recebe o acesso ao programa e a instrução para começar.
2. Aceite os termos. Um Organization Admin abre a página de programas do Console e aceita os termos. Resultado esperado: os termos ficam aceitos e a configuração pode seguir para o armazenamento.
3. Crie um bucket próprio na AWS ou no Google Cloud. Resultado esperado: a organização tem um armazenamento que ela controla, pronto para receber as entradas e saídas.
4. Escolha esse bucket na página de retenção de dados do Console. Resultado esperado: o bucket passa a ser o armazenamento usado pelo EFS.
5. Ligue o EFS em cada workspace. Faça isso workspace por workspace, porque o Default Workspace não entra. Resultado esperado: cada workspace configurado passa a usar o EFS.
6. Teste com dados não sensíveis antes do tráfego real. Resultado esperado: o primeiro objeto aparece no bucket.
7. Espere 10 minutos depois que o primeiro objeto aparecer no bucket. Só depois disso libere o tráfego real.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console>

## O que conferir

- O EFS está em beta público. Confira se a sua plataforma já tem o suporte, porque no Microsoft Foundry ele ainda não está disponível.
- O Default Workspace não entra no EFS. Cada workspace precisa ser ligado separadamente.
- Só organizações elegíveis entram no Claude Platform. Sem o acesso liberado, não há como seguir a configuração.
- Os Safety Cases não incluem entradas nem saídas do modelo. Antes de agir sobre um caso, confira as informações dele com o que está guardado no seu armazenamento.
- A detecção é automática, e a revisão de sinais de risco é feita pela sua equipe. Defina antes quem recebe e quem decide sobre os casos.
- As políticas de acesso, o registro de auditoria e as chaves são responsabilidade da sua equipe. Configure-os antes do tráfego real.
- O armazenamento é cobrado pelo provedor de nuvem, incluindo leituras, gravações, operações com chaves e transferência de rede quando houver. Acompanhe esse custo na sua conta.
- Faça os testes com dados não sensíveis antes de liberar dados reais.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console>

## Glossário

- Zero data retention (ZDR): modo em que nem a Anthropic nem o provedor de nuvem guardam os dados do cliente depois que eles são processados.
- Enterprise Frontier Safeguards (EFS): conjunto de salvaguardas que detecta uso indevido sem reter dados fora do armazenamento do cliente.
- Classificadores: avaliação, em tempo real, de cada requisição isolada, para medir se ela pode causar dano.
- Monitoração automática de segurança: análise de padrões de uso indevido ao longo de muitas requisições, feita por sistema automatizado.
- Safety Case: registro criado quando a monitoração encontra um risco, para a equipe revisar.
- SIEM: sistema de gerenciamento de informações e eventos de segurança, usado por equipes de segurança para reunir e analisar alertas.
- Bucket: contêiner de armazenamento na nuvem, como os oferecidos pelo Amazon S3 e pelo Google Cloud Storage.
- Workspace: espaço de trabalho dentro do Console, onde o EFS é ligado separadamente.
- Organization Admin: administrador da organização, responsável por aceitar os termos e configurar o armazenamento.

## Para onde ir depois

- Configuração do EFS no Claude Platform (documentação oficial): https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console
- Armazenamento próprio com Amazon S3 e Google Cloud Storage (documentação oficial): https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage
- Formulário de acesso ao EFS (Anthropic): https://claude.com/form/enterprise-frontier-safeguards
- Anúncio oficial do Enterprise Frontier Safeguards (Anthropic): https://www.anthropic.com/news/enterprise-frontier-safeguards
- Depois de configurar, acompanhe o primeiro objeto gravado no bucket e confira se a monitoração abre os casos esperados nos testes.

## Além do vídeo

- Segundo o anúncio inicial, clientes elegíveis recebem ZDR no Claude Fable 5 e no Fable 5.1 até que o EFS esteja pronto para eles.
- O anúncio inicial listou o Claude Code e o Claude Enterprise entre as superfícies em que o EFS seria suportado.
- O anúncio inicial mencionou o Azure Blob Storage como opção de armazenamento na conta do cliente, enquanto a configuração do beta cita apenas o Amazon S3 e o Google Cloud Storage.
- Segundo o anúncio, a equipe do próprio cliente, e não funcionários da Anthropic, revisa os sinais de risco, e a equipe decide quem pode acessar a monitoração.
- Consultorias parceiras podem levar o EFS a clientes: Accenture, Deloitte, KPMG e PwC.
- A Anthropic publicou um white paper de segurança que descreve como a arquitetura do EFS funciona.
- Os depoimentos do anúncio de executivos de empresas como Cisco, Snowflake, Cognition, FIS e Rogo tratam de manter os dados sob controle do cliente.
