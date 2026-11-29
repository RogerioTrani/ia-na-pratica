# EFS detecta uso indevido com registros na conta da empresa

_2026-11-29 · noticia_

O Enterprise Frontier Safeguards (EFS) é o conjunto de proteções da Anthropic que detecta uso indevido de modelos sem que a Anthropic ou o provedor de nuvem guarde os dados da empresa, e entrou em beta público. Nesta apostila você entende por que checar cada requisição isolada deixa passar ataques que se espalham por muitas consultas, como funciona a segunda camada de monitoramento e o que é um Safety Case. Também vai ver o que a retenção zero de dados (ZDR) significa quando o armazenamento é da sua própria empresa, em quais plataformas o EFS está disponível e como ativá-lo no Claude Console, com os cuidados antes de enviar tráfego real.

## O fato

A Anthropic colocou o Enterprise Frontier Safeguards (EFS) em beta público. O EFS detecta uso indevido sofisticado de modelos e é compatível com a retenção zero de dados (zero data retention, ou ZDR): nem a Anthropic nem os provedores de nuvem guardam os dados da empresa.

O programa foi desenvolvido por alguns meses com mais de 100 clientes, entre eles um quarto da Fortune 100 e empresas de setores com regras rígidas sobre visibilidade de dados, como saúde, serviços financeiros e jurídico. Bridgewater, Salesforce e Stripe já avaliavam o EFS em beta privado. O anúncio original foi feito em setembro, e agora o produto abre para organizações elegíveis.

## Por que isso importa

Os classificadores em tempo real da Anthropic avaliam cada requisição isolada para verificar se ela pode causar dano. O problema é que ataques sofisticados costumam se espalhar por muitas consultas, e cada uma pode parecer inofensiva sozinha. A empresa cita, como exemplo, uma operação contra cerca de cinquenta organizações descrita no relatório de ameaças de setembro: um agente de IA dividiu o trabalho do ataque entre vários outros agentes rodando em paralelo e guardou as credenciais que colheu entre as sessões, para que os atacantes retomassem a campanha com facilidade. Visto uma requisição de cada vez, o ataque aparecia como tarefas separadas e mais benignas.

Detectar esse tipo de padrão exige guardar dados por um tempo suficiente para correlacioná-los entre sessões e contas. Por isso a Anthropic introduziu retenção de 30 dias a partir do Fable 5. Muitas empresas, sobretudo em setores regulados, tinham dificuldade para usar modelos com retenção de dados. O EFS foi desenhado para dar as duas coisas ao mesmo tempo: a privacidade do ZDR e o monitoramento ao longo do tempo e entre contas. A Anthropic afirma que a política de 30 dias não foi motivada pelo desejo de treinar com dados corporativos, e que nunca treinou com dados empresariais sem permissão explícita.

Fonte: <https://www.anthropic.com/news/enterprise-frontier-safeguards>

## Duas camadas de defesa

![Primeira camada analisa cada requisição; a segunda procura padrões em muitas requisições.](figuras/03-duas-camadas-de-defesa.png)

_Primeira camada analisa cada requisição; a segunda procura padrões em muitas requisições._

A primeira camada são os classificadores em tempo real, que analisam cada requisição separadamente. A segunda é o monitoramento automático de segurança (automated safety monitoring), que procura padrões de uso indevido em muitas requisições. É essa segunda camada que permite perceber que tarefas aparentemente separadas fazem parte de uma mesma operação.

Pelo EFS, a Anthropic oferece esse monitoramento sem armazenar dados do cliente. O sistema automático analisa dados guardados inteiramente na infraestrutura que o cliente controla. Segundo a empresa, o monitoramento ajuda a detectar uso intencional capaz de causar dano grave, como operações ofensivas de ciberataque, e também agentes que agem além da intenção do usuário. Em casos extremos, isso inclui um agente que usa uma falha de software para acessar um banco de dados interno ou um sistema externo.

## Safety Case: o que chega à sua equipe

![O monitoramento encontra um risco, cria um Safety Case e a equipe o revisa.](figuras/04-safety-case-o-que-chega-a-sua-equipe.png)

_O monitoramento encontra um risco, cria um Safety Case e a equipe o revisa._

Quando o monitoramento encontra um risco, ele cria um Safety Case para a sua equipe revisar. O caso pode ser lido no armazenamento em nuvem da própria empresa ou por uma API, e pode ser integrado a sistemas de SIEM, que reúnem e analisam eventos de segurança. Os sinais vão diretamente para o cliente, que decide o que fazer com eles.

Um Safety Case não traz as entradas nem as saídas do modelo. A equipe recebe o sinal de risco sem receber o conteúdo das conversas, e para investigar o contexto completo precisa consultar os dados no próprio armazenamento, com as políticas de acesso que ela definiu.

## Retenção zero com o seu próprio armazenamento

No EFS, a empresa traz o próprio armazenamento para as entradas e saídas, no Amazon S3 ou no Google Cloud Storage. Depois que os dados são gravados nesse armazenamento, nem a Anthropic nem o provedor de nuvem guardam uma cópia. As entradas e saídas são apagadas logo depois de gravadas ali.

A empresa mantém a custódia dos dados. Ela define as políticas de acesso, o registro de auditoria e, se quiser, as próprias chaves de criptografia, inclusive para os dados de monitoramento. A Anthropic também garante que nenhum funcionário da Anthropic ou do provedor de nuvem acessa entradas e saídas, e que só o monitoramento automático tem acesso a esses dados. Entradas e saídas são usadas apenas para o monitoramento, nunca para treinar modelos ou classificadores.

## Quem já testou o EFS

Antes do beta público, o EFS foi desenvolvido com mais de 100 clientes de setores como serviços financeiros, saúde, manufatura, telecom, direito, varejo e setor público. A Anthropic também trabalhou com os parceiros de nuvem Amazon Web Services, Google Cloud e Microsoft Azure. Entre os testes privados estão Bridgewater, Salesforce e Stripe.

A Stripe vai guardar os logs de conversa no próprio ambiente AWS, com acesso e revisão governados pelos controles de segurança da empresa. Em um depoimento publicado pela Anthropic, o CISO Munish Kumar Sharma descreveu o arranjo: os logs ficam em um ambiente gerenciado pela própria empresa, sob chaves dela, e a Anthropic opera a detecção. Segundo ele, esse arranjo permite usar modelos de fronteira com segurança.

## Os números

- Mais de 100 clientes: número de clientes com quem a Anthropic conversou para desenhar o EFS, em setores como saúde, serviços financeiros e direito. Mostra a amplitude dos testes, mas não indica quanto cada cliente usou o produto.
- Um quarto da Fortune 100: parte das empresas da Fortune 100 que participou das conversas de desenho do EFS. É um recorte de quem participou, não uma medida de adoção.
- Cerca de cinquenta organizações: alvo da operação descrita no relatório de ameaças de setembro, usada como exemplo de ataque distribuído entre agentes e sessões.
- 30 dias: período de retenção de dados que a Anthropic introduziu a partir do Fable 5. O EFS foi desenhado para conciliar a visibilidade que esse período permite com a privacidade do ZDR.
- 10 minutos: espera depois que o primeiro objeto aparece na pasta `slab/` do bucket, antes de enviar tráfego real. A ordem é a da documentação de configuração.

## Onde o EFS está disponível

O EFS está disponível no Claude Platform, no Claude Platform on AWS, no Amazon Bedrock e no Claude on Google Cloud. O suporte no Microsoft Foundry está previsto como "em breve", e as organizações elegíveis serão avisadas com instruções quando chegar.

Quando o uso passa pelo Amazon Bedrock ou pelo Claude on Google Cloud (Google Managed), a operação fica com o provedor de nuvem, e o fluxo de dados de ponta a ponta permanece dentro dos limites dessa nuvem. Nesse caso, o armazenamento usado é o Amazon S3 ou o Google Cloud Storage da própria conta, conforme a plataforma.

## Como ativar o EFS no Claude Console

A ativação depende de acesso liberado, de papéis de administração na organização e de um bucket na conta de nuvem da empresa. Os passos abaixo seguem a documentação oficial de configuração.

1. Peça acesso ao EFS pelo formulário oficial em https://claude.com/form/enterprise-frontier-safeguards ou ao time da Anthropic. Resultado esperado: o pedido segue para análise, e apenas organizações elegíveis recebem o acesso.
2. Com o acesso liberado, um Organization Admin aceita os termos na página de programas do Console. Resultado esperado: os termos ficam aceitos e a configuração pode seguir.
3. Um administrador de nuvem roda o arquivo de configuração que o Console gera e cria o bucket na AWS ou no Google Cloud. Resultado esperado: o bucket existe na conta de nuvem da empresa.
4. O Organization Admin escolhe esse bucket na página de retenção de dados. Resultado esperado: a organização passa a usar esse bucket para os dados do EFS.
5. O Organization Admin liga o EFS em cada workspace. O Default Workspace não entra, então ele precisa ficar fora da lista de ativação. Resultado esperado: cada workspace ligado passa a usar o EFS.
6. Antes do tráfego real, faça testes sem dados sensíveis. Resultado esperado: o primeiro objeto aparece na pasta `slab/` do bucket.
7. Espere 10 minutos depois que o primeiro objeto aparecer na pasta `slab/` do bucket. Resultado esperado: a configuração está pronta para receber o tráfego real.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console>

## Exemplo: uma equipe com dados regulados

Imagine uma empresa de serviços financeiros que quer usar um modelo de fronteira para analisar documentos internos. Pelo modelo de retenção tradicional, os registros das conversas ficariam fora do controle da equipe de segurança. Com o EFS, os registros ficam no bucket da própria empresa, na conta de nuvem dela, com as chaves e as políticas de acesso que ela define.

Quando o monitoramento encontra um risco, a equipe recebe um Safety Case, lê o alerta sem o conteúdo das conversas e, se precisar, consulta os dados no próprio armazenamento. Quem confirma um uso indevido e quem descarta um falso positivo são os revisores internos da empresa. O arranjo se parece com o que a Stripe descreveu para os seus logs, guardados no ambiente AWS da empresa.

## O que muda para você

Se a sua empresa lida com dados regulados e hoje evita modelos com retenção de dados, o EFS propõe conciliar as duas coisas. A empresa mantém a custódia dos dados, e a Anthropic opera a detecção sem revisão humana da própria Anthropic. Isso muda também quem precisa de acesso: a equipe interna define quem vê os alertas e os dados.

A conta também muda. O armazenamento é cobrado pelo provedor de nuvem como de costume, incluindo leituras, gravações, operações com chaves e transferência de rede quando houver. O custo de guardar os dados aparece na fatura do seu provedor de nuvem, e precisa entrar no planejamento antes da ativação.

## O que fazer hoje

1. Confirme em qual plataforma a sua equipe usa Claude: Claude Platform, Claude Platform on AWS, Amazon Bedrock ou Claude on Google Cloud. Resultado esperado: você sabe se o EFS já atende ao seu caso, já que o suporte no Microsoft Foundry ainda está previsto para depois.
2. Identifique quem é o Organization Admin e quem administra a conta de nuvem da empresa. Resultado esperado: os dois papéis estão definidos antes de começar a configuração.
3. Envie o pedido de acesso pelo formulário oficial em https://claude.com/form/enterprise-frontier-safeguards ou peça ao time da Anthropic. Resultado esperado: o pedido segue para análise de elegibilidade.
4. Leia a documentação de configuração antes de criar qualquer recurso. Resultado esperado: você conhece os pré-requisitos e a ordem dos passos.

## O que conferir

- O EFS está em beta público. Antes de depender dele em produção, confirme na documentação oficial o que está disponível para a sua plataforma.
- O suporte no Microsoft Foundry ainda não tem data informada. Não planeje o uso nessa plataforma como se já estivesse disponível.
- O Default Workspace não entra no EFS. Cada workspace precisa ser ligado separadamente pelo Organization Admin.
- No anúncio de setembro, o Azure Blob Storage aparece como exemplo de armazenamento para os dados de monitoramento. Na beta, os armazenamentos citados são o Amazon S3 e o Google Cloud Storage. Confirme a opção antes de desenhar a arquitetura.
- Um Safety Case não traz entradas nem saídas. Quem investiga um alerta precisa de acesso aos dados brutos no próprio armazenamento, e esse acesso deve ser planejado nas políticas da empresa.
- O monitoramento é automático e não há revisão humana da Anthropic. A confirmação de um uso indevido e a decisão sobre falsos positivos ficam com a equipe do cliente, e ela precisa ter revisores treinados e autorizados para isso.
- Responsabilidade pelos dados: a Anthropic e o provedor de nuvem entregam os dados ao seu armazenamento, e a partir daí as políticas de acesso, as chaves e a auditoria são da sua equipe. Revise essas configurações antes do tráfego real.

## Glossário

- Zero data retention (ZDR): acordo em que nem a Anthropic nem o provedor de nuvem guardam os dados do cliente.
- Enterprise Frontier Safeguards (EFS): conjunto de proteções que detecta uso indevido com os dados guardados na infraestrutura do próprio cliente.
- Classificadores: verificações em tempo real que avaliam cada requisição isolada.
- Monitoramento automático de segurança: análise de padrões de uso indevido em muitas requisições ao longo do tempo.
- Safety Case: registro criado pelo monitoramento quando encontra um risco, para a equipe revisar.
- SIEM: sistema que reúne e analisa eventos de segurança de uma organização.
- Bucket: contêiner de armazenamento na nuvem, como no Amazon S3 ou no Google Cloud Storage, onde os dados ficam guardados.
- Organization Admin: papel de administrador da organização no Claude Console, responsável por aceitar os termos e ligar o EFS.
- Workspace: espaço de trabalho dentro da organização no Console, ao qual o EFS é ligado separadamente.
- Falso positivo: alerta gerado para algo que não é uso indevido.
- Credencial vazada: chave ou senha de acesso exposta, que outra pessoa pode usar.
- Beta público: fase em que o produto fica aberto a organizações elegíveis antes da disponibilidade geral.

## Para onde ir depois

- Leia a documentação oficial de configuração: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console
- Leia o anúncio oficial do EFS: https://www.anthropic.com/news/enterprise-frontier-safeguards
- Leia o white paper de segurança citado pela Anthropic para entender como a arquitetura funciona por dentro.
- Se a implantação for complexa, a Anthropic indica consultorias parceiras, como Accenture, Deloitte, KPMG e PwC, para implantar o EFS.
- Pratique com dados não sensíveis: siga os passos de configuração em um ambiente de teste e confirme que o primeiro objeto aparece na pasta `slab/` do bucket antes de qualquer tráfego real.

## Além do vídeo

- O anúncio de setembro indica que o EFS também será suportado no Claude Code e no Claude Enterprise, além das plataformas da beta.
- Até o EFS estar pronto, clientes elegíveis recebem ZDR nos modelos Fable 5 e Fable 5.1, segundo o anúncio de setembro.
- O anúncio de setembro cita o Analysis and Resilience Center for Systemic Risk (ARC), cujos membros incluem CISOs de grandes bancos americanos, entre os grupos que ajudaram a desenhar o EFS.
- Depoimentos publicados no anúncio de setembro de empresas como Snowflake, Cognition, FIS e Rogo, sobre o uso do EFS com dados sensíveis.
