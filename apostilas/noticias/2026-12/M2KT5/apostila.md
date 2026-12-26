# Claude Opus 5.6 guarda os dados da sua empresa por 30 dias

_2026-12-26 · noticia_

A Anthropic lançou o Claude Opus 5.6 e o Claude Sonnet 5.6 em 21 de dezembro de 2026 e incluiu o Opus 5.6 na lista de Modelos Abrangidos, regra que vale desde 9 de junho de 2026 e que passa a guardar prompts e respostas por pelo menos 30 dias, para monitoramento de segurança. Esta apostila explica o que exatamente a política alcança, onde ela não alcança, como ela se comporta em cada porta de entrada do Claude e por que os códigos HTTP 400 e HTTP 403 aparecem no primeiro teste do modelo. Você vai aprender a conferir contrato, configuração efetiva de retenção e elegibilidade de ZDR ambiente por ambiente, a ativar a retenção no Claude Console sem atingir outros modelos, a distinguir EFS, Enterprise Data Controls e ZDR e a tratar dados de saúde dentro das regras de BAA. Ao final, sai um plano de ação: inventário, teste isolado, leitura correta do erro e o caminho documentado para quando a retenção não couber no seu requisito.

## O fato

A Anthropic lançou o Claude Opus 5.6 e o Claude Sonnet 5.6 em 21 de dezembro de 2026, no mesmo anúncio oficial, dois modelos voltados a programação, análise e design, com salvaguardas reforçadas em áreas de alto risco.

Junto com o lançamento, a Anthropic classificou o Claude Opus 5.6 como Modelo Abrangido. Essa categoria obedece a uma regra que vale desde 9 de junho de 2026: por padrão, os prompts e as respostas ficam guardados por pelo menos 30 dias, para monitoramento de segurança.

A exigência incide sobre prompts e respostas dos modelos designados, não sobre todos os dados da empresa. Organizações elegíveis podem usar retenção zero, o ZDR, em condições específicas definidas por contrato e por plataforma. E quem já trabalha com retenção padrão não precisa reconfigurar o ambiente por causa dessa mudança.

O ponto que concentra a atenção das equipes de segurança e de dados é outro: a regra acompanha o modelo em cada porta de entrada do Claude, e cada porta tem dono, prazo e condição própria de habilitação.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Por que isso importa

Modelos Abrangidos são a categoria que a Anthropic usa para os modelos cujas capacidades avançaram o suficiente para exigir vigilância contínua do uso. No caso do Opus 5.6, a empresa atribui a decisão ao aumento das capacidades do modelo e ao risco de uso indevido, com destaque para o salto em tarefas científicas e de cibersegurança. Um ataque sofisticado raramente aparece em uma solicitação isolada: ele costuma vir distribuído em muitas solicitações que, tomadas uma por vez, parecem inofensivas.

Nesse ponto entra o monitoramento automatizado. Em vez de verificar cada solicitação de forma independente, os sistemas analisam padrões entre várias solicitações ao longo de 30 dias. O prazo não é um número arbitrário: ele é a janela que o monitoramento precisa para enxergar a sequência completa de um comportamento suspeito. Os classificadores em tempo real e as políticas de uso continuam valendo e se somam a esse monitoramento, e não são substituídos por ele.

Para quem opera Claude em empresa, a consequência prática é de arquitetura e de contrato, não de curiosidade. Integrações que assumiam nada ficar guardado depois da resposta da API passam a depender de uma condição nova para este modelo, e o erro aparece já na chamada, o que pega times de manutenção no meio de um deploy.

A sensibilidade do tema ficou clara na repercussão: quando o registro de alterações de 21 de dezembro informou que o Opus 5.6 exigia retenção por padrão, muitas equipes entenderam que a opção de não reter havia sumido da noite para o dia. No dia seguinte, o título da publicação foi ajustado para esclarecer a quem a política se aplica, sem alterar a exigência padrão de 30 dias. A lição para o leitor é a mesma que vale para qualquer fornecedor: leia o alcance da política antes de ler o marketing do modelo.

Fonte: <https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models>

## O que a regra de Modelos Abrangidos cobre e o que ela não cobre

O objeto da retenção são os prompts e as respostas dos modelos designados. Não é o banco de dados da sua empresa, não são os arquivos do seu sistema de arquivos interno, não são os documentos que você nunca enviou ao Claude. Dizer que o modelo guarda os dados da empresa por 30 dias é mais largo do que a política realmente é, e essa imprecisão gera retrabalho: equipes que entendem demais começam a reescrever integrações que não precisavam mudar.

O destino desses dados é o monitoramento de segurança automatizado. O guia de retenção para Modelos Abrangidos cita ameaças concretas que esse monitoramento procura, como jailbreaks do tipo Best-of-N, espionagem patrocinada por Estados e extorsão de dados. São cenários em que o sinal relevante aparece na combinação de várias solicitações ao longo do tempo, e não em uma mensagem isolada.

Duas coisas a regra não faz. Ela não transforma retenção comercial em treino de modelo: o treinamento exige autorização expressa, e a Anthropic afirma que não usa dados comerciais para treinamento sem permissão. E ela não significa ausência de salvaguardas: os classificadores em tempo real e as políticas de uso continuam ativos, e o ZDR não equivale a ficar sem proteção.

Fonte: <https://support.claude.com/en/articles/15425695>

## O ZDR legado: quem ainda pode continuar com retenção zero

ZDR é a sigla para zero data retention, retenção zero. No arranjo legado, o acordo normalmente evita guardar prompts e respostas depois que a API devolve a resposta. Esse acordo não desaparece com o Opus 5.6, mas também não se estende sozinho ao modelo novo: ele depende de elegibilidade confirmada e de aceite de termos.

Organizações elegíveis podem manter o acordo com o Opus 5.6, após confirmar a elegibilidade e aceitar os termos exigidos. A condição cobre uso interno e produtos em que o usuário final não envia solicitações diretamente ao Claude. Essa é a linha que separa um copiloto usado pelos próprios engenheiros de um produto que repassa a solicitação do cliente final ao modelo: a política trata os dois casos de forma diferente.

Há recortes por plataforma que valem tanto quanto a regra geral. No Amazon Bedrock e no Google Cloud, o ZDR para este modelo precisa estar ativo na conta ou no projeto, e não basta existir um acordo antigo no nome da empresa. Programas e ofertas específicas podem ter condições distintas das publicadas para o caso padrão. Antes de assumir que a sua organização está coberta, confirme o contrato, a configuração efetiva e o escopo da oferta que você assinou.

O ZDR legado tem exceções explícitas de natureza legal, de segurança e de funcionalidade. Retenção zero quer dizer que a rotina padrão não guarda o conteúdo, não que nunca nada será guardado em nenhuma circunstância.

Fonte: <https://support.claude.com/en/articles/16824617-turn-on-data-retention-for-a-workspace-in-a-zero-data-retention-organization>

## O primeiro teste: o que HTTP 400 e HTTP 403 querem dizer

O primeiro contato com o modelo novo, quando a retenção exigida não está ativa, costuma aparecer como resposta de erro da API. Na API direta do Claude, sem a retenção ativada e sem elegibilidade de ZDR confirmada, a solicitação devolve HTTP 400 de solicitação inválida, do tipo invalid_request_error. No Google Cloud operado pelo Google, o retorno é HTTP 403, de acesso proibido.

A armadilha mais comum desta notícia: o código isolado não prova a causa. HTTP 400 tem outros motivos além da retenção, e o que identifica a exigência de retenção é a mensagem específica que acompanha a resposta. Um erro também não prova sozinho que a causa é a retenção, e uma chamada que passa não prova ausência de retenção nem aprovação de ZDR. A leitura correta é sempre a do retorno completo do provedor.

No Google Cloud operado pelo Google, o HTTP 403 aparece quando duas condições estão juntas: o compartilhamento de dados está desativado e o projeto não tem ZDR aprovado para este modelo. Um único fator não basta para gerar o erro. O ZDR aprovado dispensa o compartilhamento; o compartilhamento é o que libera o acesso da Anthropic aos prompts e às respostas. Quem precisa de ZDR mantém o compartilhamento desligado e trata a liberação com a equipe de conta, em vez de acionar a chave por conta própria.

Esses retornos são diferentes de erro de autenticação, de permissão ou de integração, e confundir as famílias custa caro: a primeira leva leva o time a trocar chave de API ou revisar rede, quando o problema é de configuração de dados. E o comportamento descrito não vale para todas as ofertas do Google Cloud, porque o Claude no Google Cloud tem duas modalidades com regras próprias.

- API direta do Claude: HTTP 400, invalid_request_error, quando a retenção exigida não está ativa e não há elegibilidade de ZDR confirmada para a organização.
- Google Cloud operado pelo Google: HTTP 403 quando compartilhamento de dados desativado e projeto sem ZDR aprovado para este modelo, as duas condições ao mesmo tempo.
- O que confirma a causa: A mensagem específica da resposta, não o número do código HTTP.
- O que o código não permite concluir: Que o problema é de autenticação, de permissão de IAM ou de integração de rede.

Fonte: <https://platform.claude.com/docs/en/manage-claude/api-and-data-retention>

## Onde o Claude roda muda o que é retido e onde os dados ficam

![Onde o Claude roda muda o que é retido: cada porta de entrada tem sua própria guarda](figuras/06-onde-o-claude-roda-muda-o-que-e-retido-e.png)

_Onde o Claude roda muda o que é retido: cada porta de entrada tem sua própria guarda_

A regra de 30 dias acompanha o modelo em cada porta de entrada, mas a retenção varia por plataforma, inclusive quanto a quem administra a guarda e em qual ambiente físico e contratual os dados ficam. Misturar as portas é o erro mais frequente nesta história: a configuração feita no Claude Console não altera a configuração da nuvem, e o que vale no Bedrock não é o que vale no Copilot.

Na API direta e na Claude Platform on AWS, a Anthropic administra a retenção. No Amazon Bedrock e no Google Cloud operado pelo Google, os dados retidos ficam no ambiente do provedor de nuvem, o que muda a conversa com jurídico e com segurança, porque a localização do dado é do provedor. No Microsoft Foundry, a documentação orienta uma assinatura Azure separada para quem já usa ZDR e precisa de modelos com retenção.

O Claude no Google Cloud tem duas modalidades: a operada pelo Google e a gerenciada pela Anthropic. Na modalidade gerenciada pela Anthropic, a Anthropic também processa os dados, o que a aproxima do comportamento da API direta e a distancia da modalidade operada pelo Google, onde a retenção fica no ambiente do provedor. Tratar as duas como uma só leva a concluir erroneamente que o dado está inteiramente dentro do seu projeto.

No GitHub Copilot Business e Enterprise, a retenção padrão dos prompts e respostas é da Anthropic, para segurança. Ali, a aprovação do ZDR e a habilitação do modelo são decisões distintas: empresa aprovada no ZDR recebe o Opus 5.6 pela configuração padrão de modelos, enquanto nas demais o administrador habilita o modelo. A equipe de conta e as configurações de política de modelos informam a elegibilidade; o suporte comum não habilita. O ZDR aprovado no Copilot cobre uso interno, inclusive desenvolvimento e avaliação de produto, sem expor endpoints ou resultados do modelo. Fora do Copilot, uma oferta de ZDR depende da equipe de conta e dos termos aplicáveis.

- API direta do Claude: Endereço platform.claude.com, retenção administrada pela Anthropic.
- Google Cloud operado pelo Google: Endereço cloud.google.com, dados retidos no ambiente do provedor de nuvem.
- Claude no Google Cloud gerenciado pela Anthropic: endereço platform.claude.com, com processamento de dados pela Anthropic.
- Amazon Bedrock: Endereço aws.amazon.com/bedrock, dados retidos no ambiente do provedor e elegibilidade de ZDR confirmada com a AWS ou com a Anthropic, para a conta e a região.
- Microsoft Foundry: Endereço platform.claude.com, com orientação de assinatura Azure separada para quem já usa ZDR e precisa de modelos com retenção.
- Copilot Business: Endereço docs.github.com, retenção padrão dos prompts e respostas da Anthropic, para segurança.
- Copilot Enterprise: Endereço docs.github.com, ZDR aprovado por uso interno e habilitação do modelo tratadas como decisões separadas.

Fonte: <https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention>

## O que não mudou: planos pessoais e modelos não designados

A política corta em um ponto específico, e saber o que ficou de fora evita tanto pânico quanto complacência. O registro de alterações da plataforma informa que Free, Pro, Max e Ultra não tiveram mudança com esta política. A razão é simples: esses planos já retêm entradas e saídas e não são planos com Legacy ZDR. Para quem está neles, nada muda no comportamento de guarda porque a guarda já existia.

Do lado dos modelos, o Opus 5.5, o Sonnet 5.6 e os demais modelos não designados mantêm as condições existentes, inclusive o ZDR já contratado e aplicável a eles. O Sonnet 5.6 está fora da lista de Modelos Abrangidos: a exigência de retenção mínima de 30 dias descrita aqui é do Opus 5.6 como modelo designado, e não um carimbo que se cola automaticamente em tudo que saiu da Anthropic naquele dia.

Para quem não pode habilitar a retenção, a documentação deixa a alternativa registrada: continuar no Opus 5.5. Essa é a resposta oficial para o conflito entre requisito de dado e requisito de modelo, e vale anotá-la antes de tentar forçar uma configuração que a sua organização ainda não tem aprovada.

Fonte: <https://platform.claude.com/docs/en/models/opus-5-6/overview>

## Ativar a retenção no Claude Console, sem atingir outros modelos

O alcance da configuração vai além do modelo. A retenção padrão de um workspace vale para todos os modelos daquele workspace, o que inclui o espaço padrão e quem não selecionou workspace nenhum. Por isso a operação é delicada: habilitar a retenção de 30 dias em um espaço compartilhado faz com que o tráfego de outros modelos ali passe a ser registrado, inclusive de modelos que estavam no Legacy ZDR.

A configuração é feita em um workspace que não seja o padrão, com permissão de administrador da organização. O workspace padrão tem a retenção gerenciada no nível da organização, fora dessa mesma configuração, então não é por ali que se resolve o caso de um modelo específico.

Duas pré-condições vêm antes de qualquer clique: avaliação de impacto e autorização interna para a mudança. E há um detalhe irreversível na jogada: se o workspace usa chave de criptografia gerenciada pelo cliente, a retenção não pode ser desligada depois. Quem salva sem pensar nisso perde a opção de voltar.

1. Liste os workspaces existentes e marque quais modelos rodam em cada um. Resultado esperado: a certeza de que o Opus 5.6 vai para um espaço onde não há modelo hoje no Legacy ZDR.
2. Entre no Claude Console, na área de retenção de dados, com conta que tenha permissão de administrador da organização. Resultado esperado: a opção de configuração de retenção aparece disponível para edição.
3. Selecione um workspace dedicado, que não seja o padrão. Resultado esperado: a mudança atinge apenas aquele espaço, e não o nível da organização.
4. Escolha a retenção padrão, identificada como Standard data retention. Em certas organizações a opção aparece como Anthropic managed, e os demais workspaces seguem no Legacy ZDR. Resultado esperado: o workspace de destino mostra a retenção selecionada.
5. Reúna a avaliação de impacto e a autorização interna antes de salvar, registrando quem aprovou. Resultado esperado: a mudança tem dono e data, o que importa para auditoria e para reverter decisões de terceiros.
6. Se o workspace usa chave de criacão gerenciada pelo cliente, confirme a decisão com segurança da informação antes de prosseguir. Resultado esperado: a ciência de que, com essa chave, a retenção não pode ser desligada depois.
7. Salve e aceite os termos exigidos. Resultado esperado: o Console confirma o registro da nova configuração para o workspace.
8. Recarregue a página e confira a configuração. Resultado esperado: a retenção aparece ativa no workspace escolhido.
9. Rode a chamada de teste no workspace isolado e leia o retorno completo. Resultado esperado: a resposta da API deixa de indicar a exigência de retenção, o que deve ser confirmado pela mensagem, não apenas por um status genérico de sucesso.

Fonte: <https://platform.claude.com/data-controls/retention>

## Depois dos 30 dias: os prazos que valem para conversas sinalizadas

O prazo de 30 dias é o ciclo padrão, não o teto de tudo. Os logs dos Modelos Abrangidos são apagados depois do prazo, salvo quando há investigação de segurança ou obrigação legal. Essa exceção está no desenho da política e precisa constar de qualquer avaliação de risco: apagamento automático é a rotina, não uma garantia absoluta.

Quando os sistemas automatizados sinalizam uma conversa como violação da Política de Uso, os prazos mudam de escala. As entradas e as saídas dessa conversa ficam guardadas por até dois anos, e as pontuações de classificação de confiança e segurança ficam por até sete anos. São prazos que valem para as conversas sinalizadas, não para todas as solicitações, e é essa a diferença entre um dado de risco residual e um anúncio de retenção universal.

A revisão humana também tem recorte: Ela só ocorre em casos autorizados e registrados em trilha de auditoria. Isso não é revisão humana de todo o tráfego, e a distinção importa para quem precisa provar a um auditor o que foi visto, por quem e sob qual autorização.

Por fim, retenção comercial não é treino de modelo. O treinamento exige autorização expressa, e a política descreve a guarda como insumo de monitoramento de segurança. Confundir as duas coisas leva times a recusar configurações que seriam aceitáveis e a aceitar outras que violam o próprio contrato.

Fonte: <https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data>

## Enterprise Frontier Safeguards: a beta para requisito rígido de privacidade

Para organizações com requisito rígido de privacidade, a Anthropic abriu o Enterprise Frontier Safeguards, o EFS, em beta público, para clientes elegíveis. A ideia central é mudar onde o dado fica durante a verificação: cópias seladas de prompts, respostas e do raciocínio do modelo ficam 30 dias no armazenamento controlado pelo cliente, em vez de no armazenamento do fornecedor. A Anthropic e o provedor de nuvem não guardam essas cópias depois da entrega nem fazem revisão humana delas.

O monitoramento continua automatizado, mas o resultado do monitoramento é entregue para dentro da casa. Os sistemas geram Safety Cases, e a equipe do próprio cliente os revisa. Um ponto que costuma passar despercebido: estar no bucket da empresa não torna os dados legíveis direto por ela, o que significa que o desenho da chave e do acesso precisa ser trabalhado com a equipe de conta, não improvisado no console.

A distinção que mais gera erro de avaliação é entre EFS com armazenamento do cliente e Enterprise Data Controls com armazenamento gerenciado pela Anthropic. No segundo caso, mesmo com chave da empresa e revisão humana desligada, a Anthropic continua retendo cópias, e o arranjo não vira EFS nem ZDR automaticamente. Escapar do armazenamento gerenciado é uma coisa; entrar no EFS é outra; e chegar ao ZDR é uma terceira.

A ativação tem fronteira clara. Ela alcança as requisições da Messages API naquele workspace, a partir do momento em que o EFS entra em vigor, e não serve no workspace padrão. Fica fora o prazo próprio de outros recursos: execução de código, Files API, resultados da Batch API e sessões do Managed Agents. A Batch API e o Managed Agents não são suportados pelo EFS, e o prazo de 30 dias não se aplica a esses dados nem ao tráfego anterior à ativação.

A adesão é descrita plataforma por plataforma, e não existe um botão universal. Na Claude Platform, a ativação aparece em Programs, no Console; se o EFS não constar, a organização pede acesso pelo Verification Portal e depois um administrador aceita os termos e configura armazenamento e chaves da empresa, workspace por workspace. No Amazon Bedrock, o caminho corre com a AWS, e o selo de ativado não prova a conexão com o bucket próprio. Na oferta do Google Cloud operada pelo Google, a equipe de conta da Anthropic dá acesso e guia. O alcance de endpoints e modelos segue a oferta de cada plataforma. A Anthropic não cobra o EFS; a nuvem cobra armazenamento, operações e eventual transferência.

- Disponibilidade da beta: Claude Platform, Claude Platform on AWS, Amazon Bedrock e Claude no Google Cloud, para clientes elegíveis, com Microsoft Foundry previsto para depois.
- No Amazon Bedrock e no Google Cloud operado pelo Google, o prazo de 30 dias pode variar durante a beta, o que obriga a confirmar o número vigente na sua oferta antes de escrever política interna.
- Na Claude Platform, a ativação depende de um administrador da organização aceitar os termos para a organização.
- A chave gerenciada pelo cliente é opcional, e o vínculo com ela é permanente: escolher errada não tem volta simples.
- Aceitar os termos habilita a Compliance API na organização, e certas mudanças ligam o Access Transparency sem opção de desligar por conta própria.
- O Claude Managed Agents não roda sessões nem sonhos em workspace com o Human Review desligado: desligar revisão humana tem efeito funcional, não apenas de privacidade.
- No Amazon Bedrock e no Google Cloud operado pelo Google, clientes elegíveis podem ter ZDR no Opus 5.6 sem bucket próprio, com a configuração desse modelo a confirmar e sem extensão aos demais modelos.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview>

## Dados de saúde: HIPAA, BAA e o que o acordo não cobre

A HIPAA é lei dos Estados Unidos e não exige retenção zero em todos os casos. Essa é a premissa que destrava a decisão: uma organização brasileira ou norte-americana que trata informação de saúde protegida não precisa necessariamente do ZDR para operar, precisa de cobertura contratual válida e de configuração elegível. A cobertura do BAA, o acordo com fornecedores, depende das duas coisas juntas, contrato assinado e configuração elegível.

Existem ambientes HIPAA-ready com retenção padrão: a API HIPAA-ready e o Chat Enterprise HIPAA-ready. É nesses ambientes que os Modelos Abrangidos podem rodar nesse contexto. Quem depende da retenção zero para cumprir a lei precisa escolher entre a organização preparada para HIPAA e uma configuração elegível de Legacy ZDR, e não improvisar em espaço padrão.

A chegada dos modelos designados recém-lançados aos ambientes de saúde é por etapas. Nos planos Enterprise de assinatura, inclusive por assento, o modelo pode ainda não aparecer sem que exista qualquer erro de configuração, mesmo em configuração elegível. Antes de concluir que algo está quebrado, conferem-se disponibilidade, termos e elegibilidade. E se a cobertura depender do Legacy ZDR, o Opus 5.6 só entra com elegibilidade confirmada pela Anthropic.

O escopo do BAA da Anthropic tem exclusões que pegam muita gente de surpresa: ele não cobre o Claude em Amazon Bedrock nem na Google Cloud Agent Platform, e também fica de fora o Claude Code e o Cowork usados por provedor de nuvem de terceiros. Nesses ambientes, a cobertura é confirmada com o provedor e com a equipe de conta. No Enterprise HIPAA-ready, o Claude Code e o Cowork em modo local também podem ter cobertura e acessar os Modelos Abrangidos, o que exige a configuração HIPAA aplicada para ambos e mantém a retenção padrão. Essa situação não se confunde com a configuração regular, que não tem BAA.

O EFS não é elegível para HIPAA e não está coberto pelo BAA. Informação de saúde protegida não entra em organização que usa EFS, e separa-se a organização HIPAA-ready quando aplicável. O guia organiza contrato e ambiente; ele não certifica a aplicação da política nem substitui a legislação brasileira nem a revisão jurídica.

Fonte: <https://support.claude.com/en/articles/15455031>

## Os números da retenção

![As datas da regra: 9 de junho de 2026 e 21 de dezembro de 2026](figuras/12-os-numeros-da-retencao.png)

_As datas da regra: 9 de junho de 2026 e 21 de dezembro de 2026_

- 21 de dezembro de 2026: data de lançamento do Opus 5.6 e do Sonnet 5.6 e da inclusão do Opus 5.6 na lista de Modelos Abrangidos. Não é data de término da regra.
- 9 de junho de 2026: desde essa data a regra de Modelos Abrangidos vale. O Opus 5.6 entrou numa política que já existia, o que explica por que a arquitetura de monitoramento não foi construída para ele.
- Pelo menos 30 dias: período padrão de guarda de prompts e respostas, em dias, para monitoramento de segurança. É um mínimo, não uma média nem um teto, e não é a janela de guarda de todo dado da empresa.
- 30 dias: janela em que o monitoramento automatizado procura padrões entre várias solicitações, em vez de verificar uma solicitação por vez. É a razão operacional do prazo.
- Até 2 anos: guarda de entradas e saídas de conversas sinalizadas como violação da Política de Uso, medida em anos, só para as conversas sinalizadas, não para todas as solicitações.
- Até 7 anos: guarda das pontuações de classificação de confiança e segurança dessas conversas sinalizadas. São metadados de classificação, não o conteúdo da conversa.
- HTTP 400, invalid_request_error: Retorno da API direta quando a retenção exigida não está ativa e não há elegibilidade de ZDR confirmada. Não é um código exclusivo dessa causa.
- HTTP 403: Retorno no Google Cloud operado pelo Google quando o compartilhamento de dados está desativado e o projeto não tem ZDR aprovado para este modelo, as duas condições juntas. Não vale para todas as ofertas do Google Cloud.
- 40 dias não é o número de nenhuma oferta: o EFS usa os mesmos 30 dias, mas no armazenamento controlado pelo cliente, e o prazo pode variar no Amazon Bedrock e no Google Cloud operado pelo Google durante a beta.
- 0 reconfiguração para quem já está na retenção padrão: a mudança alcança quem precisa de retenção zero para o Opus 5.6, e não quem já retém por padrão.

Fonte: <https://support.claude.com/en/articles/15425695>

## Os números do lançamento: desempenho, contexto e custo

A leitura de retenção fica mais fácil quando se entende o que a Anthropic disse sobre o modelo em si, porque foi o salto de capacidade que motivou a classificação como Modelo Abrangido. As notas abaixo vêm da tabela publicada no anúncio de lançamento e, salvo indicação, valem no nível de esforço mais alto reportado para cada modelo, o que significa que o número do seu aplicativo, em effort médio ou baixo, não será esse.

Os custos e velocidades citados por comparadores independentes vêm da Artificial Analysis, com métricas baseadas na API da Anthropic, e as estimativas de custo por tarefa apresentadas nos gráficos do anúncio são estimativas da própria Anthropic a partir da contagem de tokens daquele comparador. Um número de benchmark é uma medição de conjunto de tarefas, não uma promessa para o seu pipeline.

- FrontierCode 2.0 (Main): Opus 5.6 marca 57,6% em Xhigh effort e Sonnet 5.6, 52,1%. Contra Opus 5.5 com 47,3%, Fable 5.2 com 50,2%, GPT-6.3 Astra com 44,1%, Gemini 4 Neon com 46,2% em High effort e Gemini Helium com 37,0%.
- Terminal-Bench 4.1: Opus 5.6 com 73,0% e Sonnet 5.6 com 67,9%. Na variante do Sonnet, o número fica abaixo dos 68,8% do Sonnet 5.5 e acima de GPT-6.3 Astra 67,3%, GPT-6.2 Sol 61,5%, Gemini 4 Neon 65,2% e Gemini Helium 60,0%.
- Terminal-Bench-Science 0.1: Opus 5.6 lidera o conjunto com 79,3%; Sonnet 5.6 marca 74,9%, atrás dos 78,9% do GPT-6.3 Astra.
- Harvey LAB 2.0 (Elo): Opus 5.6 com 2219, contra Opus 5.5 2031, Fable 5.2 2132, GPT-6.3 Astra 1996 e Gemini 4 Neon 1719; Sonnet 5.6 com 2109, contra Sonnet 5.5 2029 e GPT-6.3 Astra 1996.
- AA Intelligence Index v5.1: Opus 5.6 com 65, acima de Fable 5.2 62, GPT-6.3 Astra 61 e Opus 5.5 55; Sonnet 5.6 com 59, empatado com Gemini 4 Neon 59.
- AutomationBench 1.5: Opus 5.6 com 63,0% e Sonnet 5.6 com 50,0%, ambos atrás dos 71,0% do Gemini 4 Neon; Opus 5.5 marca 27,0% e Sonnet 5.5, 35,0%.
- HealthBench Professional (AA, raw): Opus 5.6 com 76,7% e Sonnet 5.6 com 76,1%, acima de Gemini 4 Neon 75,1%, GPT-6.3 Astra 72,0%, Opus 5.5 71,4% e Sonnet 5.5 70,8%.
- BenchCAD 2.1 com ferramentas: Opus 5.6 com 91,4%, contra Fable 5.2 83,5% e Opus 5.5 65,3%; Sonnet 5.6 com 82,0%, abaixo do Fable 5.2 e acima de GPT-6.2 Sol 73,1% e Sonnet 5.5 60,9%.
- RoboDojo Sim: Opus 5.6 com 82,2% e Sonnet 5.6 com 59,6%. Todas as pontuações dessa linha vêm de execuções próprias da Anthropic, com diferenças de metodologia e de setup descritas no system card, então não são comparáveis diretamente às linhas externas.
- CVE Rediscovery: Opus 5.6 com 91,2% contra 81,2% do Opus 5.5, e Sonnet 5.6 com 85,6% contra 82,5% do Sonnet 5.5. É avaliação interna rodada com as salvaguardas cibernéticas e biológicas desativadas, o que não representa o comportamento do produto em uso normal.
- Ciência computacional de materiais: Opus 5.6 com 56,6 e Sonnet 5.6 com 45,5, em benchmark interno da Anthropic.
- Preço da API registrado pela Artificial Analysis: US$ 4,00 por 1 milhão de tokens de entrada e US$ 20,00 por 1 milhão de tokens de saída, com desconto de cache de 95% e preço blended de US$ 2,94 na proporção 7:2:1 entre cache hit, entrada e saída; o valor pode variar por provedor.
- Preço dos modelos novos: O Opus 5.6 está disponível pelo mesmo preço do Opus 5.5, e o Sonnet 5.6 mantém o mesmo preço por token do Sonnet 5.5. Para trabalho cotidiano que não exige o nível do Opus 5.6, o Sonnet 5.6 custa metade por token na API.
- Custo e velocidade por tarefa, pela Artificial Analysis: US$ 11,54 e 26,5 minutos por tarefa do Intelligence Index, contra mediana de 8,8 minutos em modelos comparáveis; 200 mil tokens de saída por tarefa, contra mediana de 62,8 mil. O próprio comparador descreve o Opus 5.6 no esforço máximo como um tanto caro para a faixa de preço, notavelmente lento por tarefa e muito verboso.
- Contexto e entrada: Janela de 1 milhão de tokens, entrada de texto e imagem, saída de texto, com cinco níveis de esforço, max, xhigh, high, medium e low, e padrão no medium.
- Disponibilidade de uso: Limites ampliados em até duas vezes para clientes em planos pagos elegíveis de 21 de dezembro a 3 de janeiro, e o Sonnet 5.6 virou o modelo padrão do plano Free no claude.ai.
- Salvaguardas do lançamento: Cobrem biologia, cibersegurança, uma fatia estreita de pesquisa em IA, o pré-treinamento de LLMs, e criptografia, e na maioria dos casos redirecionam certas solicitações para um modelo anterior. A Anthropic adiou a disponibilização mais ampla do Opus 5.6 para reforçar essas proteções e afirma que elas são conservadoras no lançamento, ao ponto de poderem impedir algum trabalho legítimo.

Fonte: <https://artificialanalysis.ai/models/claude-opus-5-6>

## O que muda para você na prática

Imagine que uma empresa tem contrato de Legacy ZDR na Claude Platform e usa Claude em três frentes: integração própria pela API direta, o Copilot Enterprise para o time de engenharia e o Bedrock para um serviço interno de resumo de chamados. Ao adotar o Opus 5.6, o contrato único não resolve as três frentes, porque cada uma tem dono e poder de negociação diferentes.

Na API direta, a primeira chamada com o Opus 5.6, sem a retenção ativada e sem elegibilidade confirmada, devolve HTTP 400 de solicitação inválida. A equipe não deve concluir nada pelo código: HTTP 400 tem outras causas, e a mensagem específica é que identifica a exigência de retenção. A decisão real é escolher entre habilitar a retenção no workspace dedicado ou confirmar com a equipe de conta se a organização é elegível para manter o ZDR com este modelo, lembrando que a condição cobre uso interno e produtos em que o usuário final não envia solicitações diretamente ao Claude.

No Copilot Enterprise, duas decisões se separam. A aprovação do ZDR é uma coisa e a habilitação do modelo é outra. Se a empresa está aprovada no ZDR, o Opus 5.6 chega pela configuração padrão de modelos; se não está, o administrador habilita o modelo e a retenção padrão da Anthropic passa a valer para prompts e respostas. A elegibilidade é informada pela equipe de conta e pelas configurações de política de modelos, e o suporte comum não habilita nada.

No Amazon Bedrock, o dado retido fica no ambiente da AWS, e a elegibilidade de ZDR para este modelo se confirma com a AWS ou com a Anthropic, para a conta e a região específicas. Um acordo que existe no nome da empresa não se propaga automaticamente para outra conta nem para outra região. Uma mudança feita no Claude Console não altera nada aqui, e o contrário também é verdade.

Se o requisito de privacidade dessa empresa é rígido o bastante para não aceitar o armazenamento gerenciado pelo fornecedor, o caminho apresentado é o EFS, com as cópias seladas no bucket da empresa por 30 dias e a revisão dos Safety Cases pela equipe interna. Mas o EFS tem escopo: alcança requisições da Messages API no workspace, a partir da ativação, não cobre Batch API nem Managed Agents e não é elegível para HIPAA, então a organização de saúde dessa mesma empresa não pode usar EFS como solução.

Fonte: <https://docs.github.com/en/copilot/reference/ai-models/model-hosting>

## O que fazer hoje: inventário antes de teste

O trabalho que precede a adoção do Opus 5.6 é de inventário, não de integração. Quem mapeia o próprio Claude agora escolhe modelo e ambiente com calma e ganha um processo de dados que vale para qualquer fornecedor, porque a mesma planilha serve para o próximo modelo designado que chegar.

1. Liste onde o Claude da empresa roda hoje: API direta, Google Cloud nas duas modalidades, Amazon Bedrock, Microsoft Foundry, Claude Platform on AWS e Copilot Business e Enterprise. Resultado esperado: uma linha por ambiente, com dono de cada linha.
2. Para cada linha, confira contrato, configuração efetiva de retenção e elegibilidade de ZDR. Resultado esperado: três campos preenchidos por ambiente, com o que está assinado separado do que está tecnicamente ativo.
3. Registre quem administra a retenção naquele ambiente: se é a Anthropic, se são os dados do provedor de nuvem, ou se é a configuração de assinatura e política da plataforma. Resultado esperado: saber com quem falar para mudar, sem pedir ao suporte comum uma habilitação que ele não faz.
4. Separe os workspaces por modelo antes de qualquer mudança, colocando o Opus 5.6 em espaço próprio. Resultado esperado: a retenção padrão de um workspace, que alcança todos os modelos daquele espaço, não atinge quem está no Legacy ZDR.
5. Só então rode chamada de teste em ambiente isolado, com entradas fictícias e sem dado sensível, e somente com autorização interna, conferindo modelo e retenção. Resultado esperado: um retorno que pode ser lido inteiro, sem expor dado real a um ambiente cuja configuração você ainda não confirmou.
6. Leia o retorno específico do provedor quando o teste falhar. Resultado esperado: a causa identificada pela mensagem da resposta, e não pelo código HTTP isolado.
7. Se a retenção exigida não couber no requisito da empresa, acione a equipe de conta e siga o caminho documentado: manter o modelo anterior elegível enquanto as alternativas são confirmadas. Resultado esperado: a entrega continua sem improviso de configuração.
8. Documente a decisão, o ambiente, a data e o resultado da conferência. Resultado esperado: um registro de conformidade reutilizável na próxima mudança de política.

Fonte: <https://support.claude.com/en/articles/16824617-turn-on-data-retention-for-a-workspace-in-a-zero-data-retention-organization>

## O que conferir antes de confiar

Há quatro confusões que produzem a maior parte dos incidentes de configuração nesta história. A primeira é tratar sucesso de chamada como prova: uma chamada que passa não prova ausência de retenção nem aprovação de ZDR. A segunda é tratar erro como diagnóstico: um erro também não prova sozinho que a causa é a retenção.

A terceira é tratar armazenamento do cliente como dado legível pela empresa: estar no bucket da empresa não torna os dados legíveis direto por ela, e a chave gerenciada pelo cliente é opcional com vínculo permanente, ou seja, a escolha precisa ser decidida antes de feita e não depois.

A quarta é a escala dos prazos. Os 30 dias são o ciclo padrão para as conversas não sinalizadas; os prazos de até dois anos e até sete anos valem apenas para conversas sinalizadas como violação da Política de Uso, e os logs são apagados depois do prazo salvo investigação de segurança ou obrigação legal. Nenhuma das duas afirmações substitui a outra.

Sobre o EFS, confira o escopo antes de anunciar a solução internamente: Batch API e Managed Agents não são suportados, execução de código, Files API, resultados da Batch API e sessões do Managed Agents mantêm prazo próprio, e o tráfego anterior à ativação não entra no prazo de 30 dias. No Amazon Bedrock, o selo de ativado não prova a conexão com o bucket próprio, e o caminho corre com a AWS. A Anthropic não cobra pelo EFS; a nuvem cobra armazenamento, operações e eventual transferência, o que pode tornar a solução mais cara quanto maior o volume verificado.

Em saúde, o BAA não é um guard-chuva: Ele não cobre o Claude em Amazon Bedrock nem na Google Cloud Agent Platform, nem Claude Code e Cowork usados por provedor de nuvem de terceiros. O EFS não é elegível para HIPAA e não está coberto pelo BAA. E o modelo pode simplesmente ainda não aparecer em ambiente elegível, por etapas de disponibilização, sem que isso seja erro de configuração.

Por último, o que é fato e o que é hipótese neste assunto. Fato: a exigência padrão de 30 dias para prompts e respostas do Opus 5.6, a manutenção do ZDR legado para os modelos não designados e os códigos de erro documentados. Hipótese de planejamento: que a sua organização está coberta por um acordo antigo em todas as plataformas, que o prazo de 30 dias é o mesmo em toda oferta durante a beta e que habilitar retenção em um workspace é decisão reversível quando há chave gerenciada pelo cliente.

- Confirme se o que está assinado é o que está tecnicamente ativo: contrato, configuração de retenção do workspace e elegibilidade por conta, projeto e região.
- Separe as famílias de erro antes de abrir chamado: sem retenção aprovada, a API do Claude devolve 400 e o Google Cloud, 403.
- Verifique a oferta específica: Programas e ofertas particulares podem ter condições distintas das regras gerais, e o alcance de endpoints e modelos segue a oferta de cada plataforma.
- Cheque o efeito cascata do workspace: A retenção padrão alcança todos os modelos daquele espaço.
- Valide a reversibilidade: Com chave de criptografia gerenciada pelo cliente, a retenção não pode ser desligada depois.
- Confirme com a AWS ou com a Anthropic a elegibilidade de ZDR no Bedrock, no escopo de conta e região, e com a equipe de conta a habilitação no Copilot.
- Refaça a conferência a cada novo modelo designado, porque a entrada dele na lista de Modelos Abrangidos depende da classificação feita pela Anthropic.
- Para dado de saúde, confirme BAA e configuração elegível antes de enviar informação de saúde protegida, e não use organização com EFS.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/faq>

## Glossário

- Modelos Abrangidos: Categoria da Anthropic para modelos cujas capacidades exigem monitoramento contínuo de uso; neles, prompts e respostas ficam guardados por pelo menos 30 dias por padrão.
- Covered Models: Forma como a mesma categoria aparece na documentação em inglês.
- ZDR: Zero data retention, retenção zero; arranjo contratual em que a rotina padrão não guarda prompts e respostas depois da resposta da API.
- Legacy ZDR: O acordo de retenção zero no formato anterior, que pode continuar valendo para modelos não designados e, em organizações elegíveis, para o Opus 5.6 sob condições.
- Retenção padrão: Configuração em que a plataforma guarda entradas e saídas pelo prazo previsto em política, aqui de pelo menos 30 dias para o modelo designado.
- Workspace: Espaço de organização e projeto no Claude Console onde se configura a retenção; a retenção padrão do workspace alcança todos os modelos daquele espaço.
- Default Workspace: O workspace padrão da organização, cuja retenção é gerenciada no nível da organização, fora da configuração feita workspace por workspace.
- Claude Console: Console da plataforma do Claude, onde ficam as configurações de dados e de workspaces.
- API direta: Uso do Claude pela interface de programação da própria Anthropic, em oposição às ofertas hospedadas em nuvem de terceiros.
- Messages API: Interface de mensagens do Claude; no EFS, a ativação alcança as requisições dela no workspace, a partir da entrada em vigor.
- Safety Cases: Pacotes de sinal gerados pelo monitoramento automatizado no EFS, revisados pela equipe do próprio cliente.
- Enterprise Data Controls: Conjunto de controles empresariais com armazenamento gerenciado pela Anthropic, diferente do EFS com armazenamento do cliente.
- Access Transparency: Registro de acesso da plataforma que, em certas mudanças, é ligado sem opção de desligar por conta própria.
- Compliance API: Interface de conformidade habilitada na organização quando os termos do EFS são aceitos.
- Batch API: Interface para processamento em lote; não é suportada pelo EFS e tem retenção própria.
- Managed Agents: Serviço de agentes gerenciados do Claude; não é suportado pelo EFS e não roda sessões nem sonhos em workspace com Human Review desligado.
- Files API: Interface de arquivos, com prazo de retenção próprio, fora dos 30 dias do EFS.
- BAA: Acordo de business associate agreement, o contrato exigido com fornecedores em contextos regulados de saúde nos Estados Unidos.
- HIPAA: Lei dos Estados Unidos sobre proteção de informação de saúde; não exige retenção zero em todos os casos.
- HIPAA-ready: Configuração de ambiente preparada para o tratamento de informação de saúde, que pode conviver com retenção padrão.
- PHI: Protected health information, informação de saúde protegida.
- Esforço (effort): Nível de trabalho que o modelo dedica à tarefa, com max, xhigh, high, medium e low, e padrão em medium; as notas de benchmark mudam com ele.
- Jailbreak Best-of-N: Tentativa de contornar salvaguardas gerando muitas variantes de uma mesma solicitação e ficando com a que passou; um dos padrões que o monitoramento procura.

## Para onde ir depois

- Leia as práticas de retenção de dados para Modelos Abrangidos para entender o desenho do monitoramento e as ameaças citadas: https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models
- Abra o artigo de retenção de dados e Modelos Abrangidos do suporte para conferir alcance e exceções: https://support.claude.com/en/articles/15425695
- Estude o passo a passo de ativação de retenção em workspace de organização com ZDR: https://support.claude.com/en/articles/16824617-turn-on-data-retention-for-a-workspace-in-a-zero-data-retention-organization
- Consulte a visão do modelo Claude Opus 5.6 para comparar condições de uso por variante: https://platform.claude.com/docs/en/models/opus-5-6/overview
- Verifique a página de retenção de dados do Console antes de mexer em qualquer workspace: https://platform.claude.com/data-controls/retention
- Para quem opera na nuvem, leia a retenção no Google Cloud operado pelo Google e no Amazon Bedrock: https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed#data-retention e https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention
- Para quem usa Foundry ou Copilot, confira o tratamento de dados no Microsoft Foundry e a hospedagem de modelos no GitHub Copilot: https://platform.claude.com/docs/en/manage-claude/microsoft-foundry-data-handling e https://docs.github.com/en/copilot/reference/ai-models/model-hosting
- Avalie o EFS com calma técnica, lendo visão geral, configuração no Console e as ativações por nuvem: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview, https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console, https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock e https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform
- Em contexto de saúde, trabalhe o guia de HIPAA e BAA junto com o jurídico: https://support.claude.com/en/articles/15455031
- Pratique o processo: Monte o inventário com uma linha por ambiente, preencha contrato, retenção efetiva e elegibilidade, e repita a conferência a cada novo modelo designado que entrar na lista.
- Refaça a leitura dos prazos na Central de Privacidade, para fixar a diferença entre os 30 dias padrão, os até dois anos de conteúdo sinalizado e os até sete anos de pontuações de classificação: https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data

## Além do vídeo

- Os dois modelos estão em despligue no Claude Duet, o agente proativo para trabalho do dia a dia, e alimentam os Claude 3D Builds, novo tipo de artefato para criar e refinar modelos 3D a partir de instruções.
- No teste do computador virtual que roda um desktop Linux em uma aba do navegador, com 10 minutos de prazo, o Opus 5.6 concluiu a tarefa em três das cinco tentativas, com resultado funcional porém lento, e o Opus 5.5 declarou o prazo insuficiente; com 12 horas, os dois tiveram sucesso, com inicialização em 35 segundos contra dois minutos.
- No teste de projeto de placa de circuito que dobra como motor, a placa do Opus 5.6 passou em todas as verificações em três das cinco tentativas, faltando uma verificação nas outras duas, enquanto a do Opus 5.5 nunca passou em tudo; as placas foram simuladas e não construídas, as mensagens após a primeira foram escritas para o vídeo e as revisões de design foram automatizadas.
- Nos testes de design de aplicativo descritos no lançamento, todos os nomes de empresas são fictícios e o vídeo serve apenas de demonstração.
- Clientes do Cyber Verification Program relataram o Opus 5.6 em nível de equivalência ou mais forte que o Claude Mythos 5.2 em achado de vulnerabilidades, com bugs novos em código já revisado pelo Mythos 5.2.
- No teste da Tenable citado na cobertura, o Opus 5.6 reportou mais falsos positivos que o Opus 5.5.
- O Opus 5.6 não é modelo de imagem ou vídeo: não foi treinado especificamente para isso, e gera imagens e vídeos escrevendo software.
- Nos gráficos de esforço médio do FrontierCode 2.0, Opus 5.6 marca 56% contra 31% do Opus 5.5 a custo por rollout menor, e Sonnet 5.6 marca 47% contra 15% do Sonnet 5.5 por US$ 0,59 contra US$ 0,37; em Low effort, o Sonnet 5.6 marca 42% por US$ 0,48.
- No AA Intelligence Index em Medium effort, Opus 5.6 marca 59 contra 45 do Opus 5.5 e Sonnet 5.6 marca 49 contra 28 do Sonnet 5.5, ambos a custo menor por tarefa; em High effort, o Opus 5.6 iguala a melhor pontuação do GPT-6.3 Astra, 61, por cerca de um terço do custo.
- No benchmark interno de materiais, em Medium effort o Opus 5.6 marca 46 contra 33 do Opus 5.5 a cerca de dois terços do custo por tarefa, e o Sonnet 5.6 marca 37 contra 30 do Sonnet 5.5 em High effort, por custo parecido.
- A Anthropic atualizou a constituição do Claude, documento que descreve a visão de comportamento dos modelos, e publicou os testes preliminares de segurança e alinhamento no System Card do Claude Opus 5.6 e do Claude Sonnet 5.6.
- Na auditoria comportamental automatizada feita pela própria Anthropic, Opus 5.6 e Sonnet 5.6 igualaram ou melhoraram os modelos recentes na maioria das medidas de comportamento desalinhado.
