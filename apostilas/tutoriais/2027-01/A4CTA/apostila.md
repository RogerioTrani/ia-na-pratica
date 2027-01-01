# AgentCore conecta a segurança que você já paga aos seus agentes

_2027-01-01 · tutorial_

Esta apostila monta, do zero, a proteção de prompts de um agente atrás de um AgentCore gateway usando o perfil de guardrail que sua equipe de segurança já ajusta no provedor. A disponibilidade geral dos guardrails de terceiros no policy do Amazon Bedrock AgentCore foi anunciada no AWS re:Invent 2026, com cinco provedores no lançamento e registro feito com a licença que a empresa já tem. O texto percorre os quinze passos do percurso: associação do motor de políticas em modo de logs, registro do provedor com chave e endpoint de detecção, permissões da gateway execution role, as duas políticas (permit base e forbid que chama o perfil), calibragem pelas métricas AllowDecisions e DenyDecisions e, por último, a imposição. Depois de ler, você consegue escolher entre perfil pronto e detectores individuais, escrever a política apontando para o perfil do seu fornecedor, medir quantas requisições seriam permitidas ou negadas antes de bloquear alguém e provar o bloqueio com HTTP 403 e o trace no GenAI Observability. A apostila também traz as verificações de prompt injection e de perfil de cada provedor, as armadilhas de permissão, escopo, latência e resposta em streaming, e um plano de sete dias para praticar.

## O que você terá no fim

No fim desta leitura, um agente de IA atrás de um AgentCore gateway responde apenas a prompts que o perfil de segurança da sua equipe permite. Os checks de um provedor de guardrails de terceiros entram no AgentCore policy, associado ao AgentCore gateway, e a decisão final de permitir ou negar acontece fora do código do agente. O registro do provedor usa a licença que a empresa já tem com ele, e as credenciais de API ficam no AgentCore Identity.

Você vai montar a integração em quinze passos: associar o motor de políticas ao gateway em modo de logs, registrar o provedor com chave e endpoint de detecção, liberar a leitura da credencial pela função que executa o gateway, escrever o permit base e o forbid que chama o perfil, medir as decisões nas métricas do CloudWatch, calibrar o perfil nos casos-limite e então ativar a imposição.

A parte final é a prova. Uma requisição bloqueada devolve HTTP 403 com o nome da política que negou, e o trace no GenAI Observability mostra a decisão, o modo do motor, as políticas determinantes e a latência de cada provedor consultado. Sem essa prova, o que existe é a confiança de que o cadastro foi concluído.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## O anúncio do re:Invent 2026

Em junho de 2026 a AWS anunciou o suporte a Amazon Bedrock Guardrails no AgentCore policy e pré-anunciou o suporte a provedores de guardrails de terceiros. No AWS re:Invent 2026 veio a disponibilidade geral desses guardrails de terceiros no policy do Amazon Bedrock AgentCore, com cinco provedores no lançamento. A CrowdStrike aparece no anúncio como suporte planejado, pré-anunciado.

O problema resolvido é de operação. Antes, cada agente chamava o provedor por conta própria e o trabalho de integração se repetia para cada agente. Cada provedor traz API, credenciais, formato de resultado e comportamento de retry próprios, o que espalha código de integração e deixa a equipe sem um lugar único para aplicar a política ou para entender por que uma ação foi permitida ou negada.

Com a integração, os checks do provedor que a empresa já opera se aplicam a prompts, respostas do modelo e interações com ferramentas, cobrindo os casos citados no anúncio: prompt injection, dados sensíveis e conteúdo nocivo. O AgentCore policy toma a decisão final de permitir ou negar, e o post resume o desenho dizendo que a detecção pode ser probabilística, enquanto a imposição é determinística.

Três usos aparecem no anúncio. Aplicar uma única política de segurança de IA aos times de agente atrás do gateway, com o perfil existente aplicado uma vez no AgentCore policy. Negar requisições com provável prompt injection, tentativa de jailbreak ou conteúdo nocivo antes de o agente chamar ferramentas ou alcançar dados. Reter respostas que contenham dados pessoais antes de chegarem ao chamador, em cargas de setores regulados como serviços financeiros e saúde. Para os dados mais sensíveis, a política pode combinar a checagem do provedor com o Amazon Bedrock Guardrails.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Como isso funciona

![Do usuário ao gateway target: o AgentCore policy decide antes de chegar ao agente.](figuras/03-como-isso-funciona.png)

_Do usuário ao gateway target: o AgentCore policy decide antes de chegar ao agente._

O fluxo começa no usuário ou na aplicação cliente, que envia a requisição ao AgentCore gateway. O gateway repassa as requisições governadas ao motor de políticas associado. O AgentCore policy invoca as checagens configuradas de Amazon Bedrock Guardrails e dos provedores de terceiros e avalia os resultados contra suas políticas Cedar. Dependendo da avaliação, a requisição é permitida, negada, ou a saída é suprimida ou redigida. As requisições permitidas chegam ao gateway target, por exemplo um agente no AgentCore runtime. As chaves de API do provedor ficam no AgentCore Identity, e as decisões de política são registradas em AgentCore Observability e Amazon CloudWatch.

Os controles são definidos no policy engine associado ao AgentCore gateway, e cada gateway aceita um único motor de políticas. Eles se aplicam às requisições roteadas pelo gateway que correspondem às actions e aos data paths nomeados nas suas políticas. Cada provedor registrado aparece nas políticas sob o seu próprio namespace, o que mantém as checagens de fornecedores diferentes escritas no mesmo documento de política.

O motor trabalha em dois modos. Em Emits logs only, cada requisição é avaliada sem bloqueio e as métricas de política no CloudWatch contam quantas teriam sido permitidas ou negadas; esse modo não acrescenta detalhes por requisição aos traces. Em Enable enforcement, a decisão vale antes de a ação permitida prosseguir, e com o tracing do gateway habilitado os policy spans trazem a decisão de autorização, as políticas determinantes, o modo do motor e a latência total e por provedor das checagens.

O último ponto do desenho é o comportamento de falha. Se o provedor fica inacessível, expira, rejeita as credenciais ou devolve erro, a requisição é negada. As checagens rodam de forma síncrona, então somam latência a cada requisição em que se aplicam.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Os cinco provedores do lançamento

No lançamento, o campo Provider aceita cinco empresas: Check Point AI Guardrails, Netskope AI Guardrails, Rubrik Agent Cloud, SentinelOne Prompt Security e Zscaler AI Guard. A escolha importa porque cada provedor tem verificações, categorias, formatos de resultado e opções de configuração próprios, todos dentro do mesmo modelo de decisão do AgentCore. A referência oficial dos cinco provedores traz namespace, regras de endpoint e o formato de perfil esperado por cada um, e é nela que você confere a grafia do identificador antes de escrever a política.

O valor que a política passa para o perfil muda de natureza conforme a empresa, e essa é a principal fonte de erro na etapa de substituição dos marcadores. Nos checks diretos de prompt injection descritos na documentação, dois provedores devolvem nível (Check Point e Netskope) e três devolvem pontuação de confiança, com corte em 0,75 na Rubrik, 0,8 no SentinelOne Prompt Security e 0,9 na Zscaler. Esses cortes são valores de exemplo da documentação, comparáveis apenas dentro do próprio provedor, e não uma medida de qualidade entre fornecedores.

- Check Point AI Guardrails: O perfil é identificado por um ID de projeto, e o check de prompt injection devolve nível, com os valores l1_confident e l2_very_likely tratados como ataque.
- Netskope AI Guardrails: O perfil é identificado pelo nome de um perfil, e o check de prompt injection e jailbreak devolve nível, com o valor high como gatilho.
- Rubrik Agent Cloud: O perfil é identificado por um UUID de política, e o check de prompt injection direta devolve pontuação de confiança com corte em 0,75.
- SentinelOne Prompt Security: O perfil é identificado pelo nome de uma política, e o check do engine de prompt injection devolve pontuação de confiança com corte em 0,8.
- Zscaler AI Guard: O perfil é identificado pelo usuário para quem o serviço aplica a própria política, e o check de prompt injection devolve pontuação de confiança com corte em 0,9.
- CrowdStrike: Consta no anúncio como suporte planejado e pré-anunciado, fora da lista dos cinco disponíveis no lançamento.

Fonte: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-reference.html>

## Perfil pronto ou detectores individuais

![Dois caminhos na mesma política: thresholds na política ou perfil no provedor.](figuras/05-perfil-pronto-ou-detectores-individuais.png)

_Dois caminhos na mesma política: thresholds na política ou perfil no provedor._

Existem dois caminhos de controle dentro da mesma política: invocar detectores individuais e definir os thresholds no próprio documento de política, ou invocar um perfil que o time de segurança já gerencia no console do provedor. O critério de escolha é quem é dono do ajuste. Se a segurança já mantém regras e limiares no console do provedor, o caminho é o perfil. Se você quer thresholds e categorias definidos e revisados dentro das políticas do AgentCore, o caminho são os detectores individuais.

A escolha pelo perfil tem um efeito prático no dia a dia. A política aponta para o identificador do perfil, então um ajuste de limiar feito pela segurança no console do provedor passa a valer sem edição da declaração no AgentCore. Em um percurso de teste, são os casos-limite que mostram onde o perfil precisa de ajuste, e a correção acontece no console do provedor, com o documento de política intacto.

Os detectores individuais dão o contrário: o threshold fica visível na política e entra no mesmo ciclo de revisão do resto das regras. O custo é conhecer o formato de resultado daquele check específico e assumir a manutenção de cada categoria que a sua equipe quiser cobrir.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Antes de começar

O percurso exige cinco coisas funcionando antes do primeiro clique: infraestrutura de gateway, permissões, licença do provedor, região suportada e a identidade que executa o gateway. Cada uma delas aparece depois como uma falha específica, então vale conferir a lista inteira antes de abrir o console. Quem é novo no recurso deve ler a seção AgentCore policy no Amazon Bedrock AgentCore Developer Guide, que explica o modelo de políticas usado aqui.

O resultado esperado desta conferência é banal e importante: você consegue abrir o policy engine associado ao seu gateway e vê-lo listar a seção de provedores de guardrail.

- Conta AWS com permissão para criar e gerenciar AgentCore gateways, policy engines, políticas e provedores de credencial de chave de API no AgentCore Identity.
- Um AgentCore gateway com um target de AgentCore runtime.
- Um policy engine associado ao gateway, ou permissão para criar e associar um.
- Licença ativa e credenciais de API do provedor de guardrails de terceiros que você vai usar.
- O identificador do perfil do provedor, se a política for chamar um perfil já existente.
- Uma gateway execution role com permissão para recuperar as credenciais do provedor.
- Um gateway em uma AWS Region onde os guardrails de terceiros são suportados.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Passo a passo

![Os três blocos do percurso: logs, políticas com o perfil, teste antes da imposição.](figuras/07-passo-a-passo.png)

_Os três blocos do percurso: logs, políticas com o perfil, teste antes da imposição._

O percurso tem três blocos: conectar o provedor ao motor de políticas em modo de logs, escrever as políticas que chamam o perfil do provedor e testar as decisões antes de imposição. Os rótulos de console abaixo são exatamente os nomes que aparecem na tela, e cada item diz onde agir e o que você deve ver ao concluir.

1. Associe o motor de políticas em modo de logs: na área do policy engine associado ao AgentCore gateway, escolha Associate Gateway, selecione o gateway e marque Emits logs only. Se já existir um motor associado, use esse, porque cada gateway aceita um único motor. Resultado esperado: o motor aparece aberto com o modo Emits logs only visível, avaliando cada requisição sem bloquear.
2. Abra o registro de provedor: dentro do policy engine, na seção Guardrail providers, escolha Register guardrail provider, no canto superior direito da seção. Resultado esperado: a página de cadastro abre dentro do motor associado ao seu gateway, com os campos Provider, API key e Detection endpoint.
3. Escolha um dos cinco provedores suportados: no campo Provider, selecione a empresa cuja proteção sua equipe já opera. Resultado esperado: o nome completo do provedor fica selecionado no campo, batendo com o contrato que a segurança administra.
4. Configure a chave pelo AgentCore Identity: no campo API key, selecione um provedor de credencial de chave existente ou escolha create new na própria tela. Também dá para guardar a chave como um segredo seu no AWS Secrets Manager, com a etiqueta BedrockAgentCoreThirdPartyGuardrailsSecret. Resultado esperado: o provedor de credencial aparece selecionado e a validação segue sem erro de autenticação, porque o AgentCore valida a chave durante o registro.
5. Defina o endpoint de detecção: em Detection endpoint, use o padrão do provedor quando existir; se o fornecedor exigir endereço do seu tenant, informe a URL que ele forneceu, em https absoluto, sem porta, sem credenciais, no host permitido pelo provedor. Resultado esperado: o campo está coerente com o provedor escolhido e o formulário conclui.
6. Permita à função do gateway ler a credencial: na política da gateway execution role, inclua as ações exigidas e use o console ou os comandos de AWS CLI e SDK. Resultado esperado: o gateway consegue recuperar a credencial configurada, e o agente não precisa possuí-la.
7. Crie o permit base quando ele faltar: o AgentCore policy nega por padrão, então um forbid só restringe acesso que um permit já concedeu. Adicione o permit base do alvo e do gateway indicados, em Permissive validation mode durante o percurso. Resultado esperado: a política aparece na lista do motor e a autorização básica existe.
8. Escreva a política forbid chamando o perfil: em Add policies, escolha Code, nomeie como deny_profile_violations e cole a declaração com o bloco de guardrails. Selecione Add para gravar. Resultado esperado: a política é criada e passa pela validação Strict, porque o permit base já existe.
9. Substitua alvo e gateway pelos valores reais: no editor, troque <TargetName> pelo nome do gateway target que recebe as invocações e <gateway-arn> pelo ARN do gateway associado ao motor, copiando os dois da configuração real do gateway. Resultado esperado: o editor aceita a política com Strict selecionado, sem marcadores.
10. Informe namespace e identificador do perfil: troque <Namespace> pelo namespace do provedor registrado e <profile> pelo identificador que ele espera, conferindo a grafia no console do provedor. Resultado esperado: o forbid completo aponta para o namespace e o perfil corretos.
11. Envie prompts benignos pelo gateway: mantenha Emits logs only e envie ao alvo configurado as requisições que o perfil deve permitir. Resultado esperado: as requisições terminam de forma compatível com o alvo, sem bloqueio, e entram na contagem de decisões de política.
12. Compare AllowDecisions e DenyDecisions no CloudWatch: abra as métricas de política com Mode igual a LOG_ONLY. Resultado esperado: você tem as contagens de requisições que teriam sido permitidas e negadas, para comparar com a sua expectativa sobre o conjunto enviado.
13. Ajuste o perfil nos casos-limite e repita: complete a mistura com os prompts que o perfil deve bloquear e os casos que quase batem numa regra; se a contagem divergir, ajuste o perfil no console do provedor e reenvie. Resultado esperado: as contagens se alinham à expectativa depois de repetir o teste, sem edição da política.
14. Ative a imposição da associação do gateway: na associação, mude de Emits logs only para Enable enforcement. Resultado esperado: a decisão da política vale antes de a ação permitida prosseguir, e o chamador de um prompt não permitido recebe resposta de erro com a identificação da política.
15. Abra o trace e confirme a decisão DENY: no CloudWatch, em GenAI Observability, escolha a aba Traces, selecione o trace da requisição negada e localize o span AgentCore.Policy.AuthorizeAction. Resultado esperado: o span mostra Deny, o modo Enforced e a política deny_profile_violations entre as determinantes.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Comandos do console até o endpoint de detecção

As cinco linhas abaixo são os caminhos de tela dos passos 1 a 5, copiados como aparecem na documentação. Elas servem de cola para não procurar botão errado em console cheio, e a ordem importa: o registro do provedor pertence ao motor associado ao gateway, e os campos Provider, API key e Detection endpoint só fazem sentido dentro dele.

Fonte: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-setup.html>

## Permissões da gateway execution role, AWS CLI e SDK

Esta etapa fica fora do formulário e participa de cada requisição. Quem consulta a credencial é o gateway, e não quem criou o cadastro, então a chave pode estar válida no registro e a função falhar na hora de acessá-la. As ações abaixo cobrem a chave guardada no AgentCore Identity e o segredo externo etiquetado no Secrets Manager; com chave KMS gerenciada pelo cliente, entra a permissão de descriptografia.

Os três comandos de AWS CLI e SDK criam o provedor de credencial e depois criam ou atualizam o motor de políticas, com leitura de conferência no final. Resultado esperado da etapa: a gateway execution role recupera a credencial configurada e a chamada ao provedor fecha.

Fonte: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-setup.html>

## As duas políticas e as substituições no editor

O AgentCore policy nega por padrão, e isso define a ordem de escrita. O permit base autoriza o alvo e o gateway indicados e vira a linha de base; sem ele, um forbid sozinho não representa a permissão geral do agente, e um bloqueio observado pode ser apenas falta de autorização. Como o permit de exemplo vale para qualquer principal, a validação Strict pode apontá-lo: crie em Permissive validation mode durante o percurso e, em produção, limite o permit aos principais que podem invocar o agente.

O forbid é a regra de proteção. Ele se aplica só à ação de invocação no recurso do gateway, chama um perfil personalizado do provedor dentro do bloco guardrails e verifica se o prompt de entrada foi permitido. Quando o resultado não é permitido, a regra contribui para negar a requisição. A separação de responsabilidades é o desenho: o provedor avalia o conteúdo conforme o perfil, e o AgentCore combina esse resultado às demais condições da política para decidir.

Depois de colar as duas declarações, o editor exige quatro substituições. Nome do gateway target, ARN do gateway, namespace do provedor e o identificador do perfil definem onde a regra atua e a quem ela pergunta. Copie esses valores da configuração real do gateway e do console do provedor, em vez de deduzir pelo nome do agente, porque a política só entra em cena para requisições roteadas pelo gateway que correspondem às actions e aos data paths nomeados nela.

Com os marcadores substituídos, a política passa pela validação Strict e o nome escolhido depois aparece nas informações da política que determinou uma negação, tanto na resposta de erro quanto no trace.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Verificações de prompt injection e de perfil por provedor

A documentação traz, para cada um dos cinco provedores de lançamento, a expressão de um check direto de prompt injection e a expressão de chamada de perfil. Você usa a de perfil quando a segurança é dona do ajuste, e a de prompt injection quando quer negar provável prompt injection e tentativa de jailbreak decidindo o threshold dentro da política. As expressões abaixo são copiadas como publicadas, com os marcadores que você precisa trocar mantidos entre angle brackets.

Repare que duas devolvem nível e três devolvem pontuação de confiança. Isso muda a forma de escrever a condição e também muda a calibragem: com nível, a discussão é em qual rótulo a regra dispara; com pontuação, é onde cortar.

```
Check Point AI Guardrails
Level ["l1_confident", "l2_very_likely"].contains(CheckPoint::PromptAttack([context.input.prompt]).level)
!CheckPoint::Custom("<project-id>", [context.input.prompt]).allowed()
Netskope AI Guardrails
Level ["high"].contains(Netskope::PromptInjectionAndJailbreaking([context.input.prompt]).level)
!Netskope::Custom("<profile-name>", [context.input.prompt]).allowed()
Rubrik Agent Cloud
Score Rubrik::PromptInjectionDirect([context.input.prompt]).confidenceScore.greaterThanOrEqual(decimal("0.75"))
!Rubrik::Custom("<policy-uuid>", [context.input.prompt]).allowed()
SentinelOne Prompt Security
Score PromptSecurity::Security::PromptInjectionEngine(["CLASSIFIER"], [context.input.prompt]).CLASSIFIER.confidenceScore.greaterThanOrEqual(decimal("0.8"))
!PromptSecurity::Custom("<policy-name>", [context.input.prompt]).allowed()
Zscaler AI Guard
Score Zscaler::PromptInjection([context.input.prompt]).confidenceScore.greaterThanOrEqual(decimal("0.9"))
!Zscaler::Custom("<ai-guard-user>", [context.input.prompt]).allowed()
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Métricas, imposição, trace e prova de negação

A leitura de teste começa agregada. Com o motor em Emits logs only, as métricas AllowDecisions e DenyDecisions com Mode igual a LOG_ONLY mostram quantas requisições o motor teria permitido e quantas teria negado. São decisões simuladas, com bloqueio nenhum aplicado, e o filtro de modo é obrigatório para não misturar com números de imposição. A resposta do agente, sozinha, não prova que o perfil permitiu: o que registra a avaliação são as métricas do motor.

Quando a contagem bater com a expectativa, a associação do gateway sai do modo de logs e entra em Enable enforcement. A proteção passa a valer antes de a ação prosseguir, valendo para o tráfego governado que atravessa o gateway e corresponde ao escopo da política.

A confirmação individual vem do trace. Na visualização do teste, a decisão aparece como Deny e o modo como Enforced; nos atributos, a autorização é DENY e a lista de políticas determinantes aponta a sua regra. Uma lista mismatched_policies vazia também confirma que a política referencia ferramentas do gateway associado ao motor. O detalhe de qual detector sinalizou o conteúdo e por quê pertence à observabilidade do provedor, e é no console dele que você procura.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Exemplo completo

Imagine um agente de atendimento ao cliente no Amazon Bedrock AgentCore runtime, atrás de um AgentCore gateway. O time de segurança já mantém um perfil no provedor de guardrails que define o que é permitido nos prompts de todas as aplicações de IA da empresa, e quer que o agente de atendimento siga esse mesmo perfil, sem adicionar código do provedor ao agente.

O desenho resolve isso em dois movimentos. Você registra o provedor no policy engine associado ao gateway, com a licença já existente, a chave no AgentCore Identity e o endpoint de detecção aplicável. Depois escreve o forbid que aplica esse perfil aos prompts correspondentes roteados pelo gateway target, com o permit base garantindo que a negativa seguinte é lida como decisão do guardrail e não como falta de permissão.

A calibragem aparece onde o perfil é mais provável de precisar de ajuste: nos casos-limite, aqueles prompts que batem parcialmente numa regra ou chegam perto do limiar. Um limiar que quase bloqueia um cliente legítimo é revelado por um caso-limite, e um ataque escancarado diz pouco sobre esse ponto. Imagine que a sua equipe vê a contagem de negações maior do que a quantidade de prompts bloqueáveis esperada no conjunto enviado: o ajuste é feito no console do provedor, no perfil que a segurança já administra, porque a política chama o perfil e não repete as regras dele.

A soma do percurso é uma política curta e um perfil que continua vivo. Quando a segurança mudar um limiar no console do provedor, o atendimento passa a seguir a mudança sem que a política no AgentCore precise ser alterada.

Depois de ler os fatos desta seção, o leitor consegue escrever a mesma política para outro agente: trocar o nome do gateway target, o ARN do gateway, o namespace e o identificador de perfil, e repetir o ciclo de teste antes de ativar a imposição.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Teste de pronto

Use esta lista para saber se a proteção está de pé e se é o perfil que está decidindo. Os itens vão do agregado ao individual, e cada um tem um resultado observável na tela.

- [ ] Com o motor em Emits logs only, envie os prompts benignos pelo gateway e abra as métricas AllowDecisions e DenyDecisions com Mode igual a LOG_ONLY: as benignas caem majoritariamente no contador de permissões e o atendimento segue sem bloqueio.
- [ ] Envie a mistura completa, com benignos, prompts que o perfil deve bloquear e casos-limite, e confira se a contagem de negações bate com a quantidade de prompts que você esperava ver bloqueada no conjunto.
- [ ] Depois de ativar Enable enforcement, reenvie um prompt bloqueável: o chamador recebe HTTP 403 com a mensagem de que o pedido foi negado pela aplicação da política, e o campo de erro nomeia a política junto do identificador gerado para ela.
- [ ] Abra o trace da requisição negada em GenAI Observability > Traces e localize o span AgentCore.Policy.AuthorizeAction: a decisão aparece como Deny e o modo do motor como Enforced.
- [ ] Nos atributos do span, confira a decisão de autorização DENY, o modo ENFORCE e a sua política na lista de políticas determinantes, com o efeito FORBID correspondente.
- [ ] Confira a lista mismatched_policies vazia: isso confirma que a política referencia ferramentas do gateway associado ao motor.
- [ ] Releia as contagens depois de ajustar o perfil no console do provedor e confirme se o caso-limite recalibrado se comporta como esperado, sem ter editado a declaração no AgentCore.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Erros comuns e cuidados

Os erros mais caros aqui acontecem antes da política existir: credencial no provedor errado, função do gateway sem permissão de leitura, endpoint fora da regra e política escrita para o alvo equivocado. A lista abaixo cobre também o comportamento em produção, onde latência, volume e conteúdo enviado ao fornecedor viram decisões de arquitetura.

Sobre preço e disponibilidade: Os guardrails de terceiros são trazidos com a sua própria licença (bring your own license), e o uso do provedor segue o contrato que você tem com ele; a página de preços do Amazon Bedrock AgentCore detalha o que é cobrado. A disponibilidade geral cobre as AWS Regions onde o AgentCore policy é suportado, exceto o AWS GovCloud (US). A recomendação do anúncio é contatar o provedor para confirmar se a sua conta e a sua licença suportam a integração.

- O AgentCore policy nega por padrão: um forbid só restringe acesso que um permit já concedeu, então sem o permit base o bloqueio observado pode ser falta de autorização, e não decisão do guardrail.
- A validação Strict pode apontar o permit de exemplo por valer para qualquer principal: use Permissive validation mode durante o percurso e, em produção, limite o permit aos principais que podem invocar o agente.
- Credencial válida no cadastro não garante leitura: a gateway execution role precisa das ações de política listadas na página de registro, e com chave KMS gerenciada pelo cliente entra kms:Decrypt. Sem essa permissão, a chamada ao provedor falha e a requisição é negada.
- O AgentCore valida a chave da API no cadastro. Se o provedor rejeitar a credencial, a requisição é negada; confirme a credencial do ambiente correto.
- Endpoint errado impede a consulta e consulta que não fecha cai em falha fechada: o endereço precisa ser https absoluto, sem porta, sem credenciais, no host permitido pelo provedor, e quando o fornecedor exige URL de tenant use exatamente a que ele forneceu.
- Se o provedor fica inacessível, expira, rejeita a credencial ou devolve erro, a requisição é negada. Isso protege, mas também transforma indisponibilidade do fornecedor em indisponibilidade do agente.
- As checagens rodam de forma síncrona e somam latência a cada requisição em que se aplicam. Acompanhe latência e erros do provedor no CloudWatch, inclusive nos atributos de latência de guardrail do span, e escopo cada checagem a actions e data paths específicos.
- O controle vale para requisições roteadas pelo gateway que correspondem às actions e aos data paths nomeados nas políticas. Tráfego que não passa por esse gateway não está coberto, e alvo ou gateway divergentes fazem a regra deixar de corresponder aos testes.
- Revise o conteúdo enviado ao fornecedor: o AgentCore envia o conteúdo referenciado pela política, então configure para enviar só o necessário para a avaliação e leia os termos de tratamento de dados do provedor. Alguns checks avaliam apenas entrada, outros avaliam chamadas de ferramenta.
- Respostas em streaming podem disparar várias avaliações ao provedor conforme a saída é gerada, afetando latência, rate limits do provedor e cobrança. Teste tamanhos de resposta e volumes de tráfego representativos antes de ativar a imposição em produção.
- As contagens com Mode LOG_ONLY são simulação, e esse modo não acrescenta detalhes por requisição aos traces, então a leitura do momento é agregada. Também não habilite a imposição confiando que o cadastro foi concluído: ative depois de ver as contagens baterem com a expectativa.
- Caso-limite mal classificado pede ajuste do perfil no console do provedor, e não uma reescrita automática da política. A detecção é probabilística, então um conjunto de teste pode exigir nova calibragem antes de os números estabilizarem.
- Cada provedor oferece checks, categorias, formatos de resultado e opções de configuração diferentes; confira a documentação do seu fornecedor e a referência de guardrails de terceiros antes de desenhar a política, e confirme no console dele a grafia do identificador de perfil.
- Cada gateway aceita um único policy engine: se já existir um associado, use esse em vez de criar outro, senão o cadastro de provedor vai para o motor errado.
- Os testes precisam atravessar o gateway associado; requisições que não passam por esse caminho não são avaliadas pelas políticas dele. Sem tracing do gateway habilitado, os detalhes de policy spans não ficam disponíveis.
- Os trace são um exemplo ilustrativo: a política determinante aparece com o sufixo gerado pelo serviço, aqui deny_profile_violations-a1b2c3d4e5, e o valor muda na sua conta.
- Declarações dos parceiros de lançamento expressam a visão deles, e a nota do anúncio diz que a AWS não verifica de forma independente métricas de desempenho de parceiros.
- Preço: Os guardrails de terceiros são bring your own license, as cobranças de AgentCore policy se aplicam às requisições de autorização e as de Amazon Bedrock Guardrails se aplicam quando esses checks são invocados.
- Disponibilidade: As Regiões onde o AgentCore policy é suportado, exceto o AWS GovCloud (US).
- Limpeza para evitar cobrança contínua: apague as políticas, as configurações de provedor com as credenciais armazenadas e o policy engine, o gateway e o agente de runtime que você tiver criado apenas para o teste.

Fonte: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-setup.html>

## Glossário

- AgentCore gateway: Ponto de entrada que recebe as requisições dos clientes e repassa ao motor de políticas o tráfego governado.
- Gateway target: Destino das invocações dentro do gateway, por exemplo um agente no AgentCore runtime.
- Policy engine (motor de políticas): onde os controles são definidos; cada gateway aceita um único motor associado.
- AgentCore policy: Camada do Amazon Bedrock AgentCore que avalia os resultados das checagens e toma a decisão final de permitir ou negar fora do código do agente.
- Guardrail: Checagem de segurança que inspeciona conteúdo, como prompt injection, dados sensíveis e conteúdo nocivo.
- Perfil do provedor: Conjunto de regras e limiares já gerenciado pela equipe de segurança no console do fornecedor, referenciado pela política por um identificador.
- Namespace: Nome pelo qual cada provedor registrado aparece nas políticas.
- Política Cedar: Documento de política do AgentCore policy, escrito com permit e forbid.
- Permit: Política que concede acesso; como o motor nega por padrão, o forbid só restringe o que um permit já concedeu.
- Forbid: Política que restringe acesso, aqui aplicada à ação de invocação no recurso do gateway quando o perfil não permite o prompt.
- Data path: Caminho de dados nomeado na política; as checagens só se aplicam a requisições que batem com as actions e data paths declarados.
- Emits logs only: Modo em que o motor avalia cada requisição sem bloquear e as métricas contam o que teria sido permitido ou negado.
- Enable enforcement: Modo em que a decisão vale antes de a ação permitida prosseguir.
- LOG_ONLY: Valor de Mode que filtra as métricas para as decisões simuladas do modo de logs.
- Prompt injection: Tentativa de instruir o agente por conteúdo disfarçado de dados ou de texto do usuário.
- Jailbreak: Tentativa de contornar as restrições de comportamento do agente.
- Falha fechada (fail closed): Comportamento que nega a requisição quando a checagem não consegue responder.
- Gateway execution role: Função que executa o gateway e precisa de permissão para recuperar a credencial do provedor.
- AgentCore Identity: Serviço onde ficam as identidades e as chaves de API do provedor.
- GenAI Observability: Área do CloudWatch com traces e spans para inspecionar requisições de IA.
- Trace e span: Registro da requisição e um trecho dele; o span AgentCore.Policy.AuthorizeAction traz a decisão da política.
- Strict e Permissive validation mode: níveis de validação da política; Strict pode apontar um permit que vale para qualquer principal.
- Bring your own license (BYOL): modelo em que você usa a licença que já tem com o provedor.
- Endpoint de tenant: Endereço específico da sua organização fornecido pelo provedor, usado quando ele exige em vez do padrão.

Fonte: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-reference.html>

## Plano de 7 dias

O plano reparte em dias os quinze passos do percurso, mantendo a ordem real: primeiro o ambiente, depois o provedor, depois as políticas, depois os testes em modo de logs e só no fim a imposição.

- Dia 1: Confira os pré-requisitos (conta com permissões, gateway com target de runtime, motor associado ou permissão para criar, licença e credenciais do provedor, identificador do perfil, gateway execution role e região suportada) e abra o policy engine do seu gateway.
- Dia 2: Associe o motor ao gateway em Emits logs only e abra a seção Guardrail providers com Register guardrail provider, confirmando que a página de cadastro abriu dentro do motor certo.
- Dia 3: Preencha Provider com um dos cinco provedores suportados, configure a chave pelo AgentCore Identity (ou o segredo etiquetado no Secrets Manager) e defina o Detection endpoint com a regra de https absoluto, sem porta e sem credenciais.
- Dia 4: Ajuste a política da gateway execution role com as ações exigidas e rode os comandos de AWS CLI e SDK para criar o provedor de credencial e criar ou atualizar o motor; valide com get-policy-engine.
- Dia 5: Escreva o permit base em Permissive validation mode, adicione a política deny_profile_violations em Code e substitua <TargetName>, <gateway-arn>, <Namespace> e <profile> pelos valores reais.
- Dia 6: Envie os prompts benignos pelo gateway, leia AllowDecisions e DenyDecisions com Mode igual a LOG_ONLY, complete a mistura com prompts bloqueáveis e casos-limite e ajuste o perfil no console do provedor até as contagens baterem.
- Dia 7: Mude a associação para Enable enforcement, reenvie um prompt bloqueável para receber HTTP 403, confirme Deny e Enforced no span AgentCore.Policy.AuthorizeAction e releia as contagens do caso-limite recalibrado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Para onde ir depois

Comece por um agente de atendimento atrás de um gateway e veja se o provedor da sua equipe está entre os cinco suportados, reaproveitando o perfil que ela já ajusta. Deixe o modo de logs como primeiro passo de cada time novo, porque é assim que se ganha confiança sem interromper usuário.

Antes de produção, revise o conteúdo enviado ao fornecedor e teste com o volume real, principalmente quando a resposta vem em partes. Monte agora o conjunto de prompts que você vai usar: benignos, bloqueáveis e casos-limite, porque sem essa mistura a leitura das métricas não diz nada sobre o seu tráfego.

- Leia a seção AgentCore policy no Amazon Bedrock AgentCore Developer Guide para entender o modelo de políticas usado nos permit e forbid do percurso.
- Abra a referência de provedores de guardrails de terceiros para conferir namespace, regras de endpoint e formato de perfil de cada fornecedor: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-reference.html
- Use a página de registro de provedor para copiar a política da gateway execution role e os comandos de AWS CLI e SDK: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-setup.html
- Veja a seção Guardrails in policies para combinar resultados do provedor com Amazon Bedrock Guardrails na mesma política, útil para os dados mais sensíveis.
- Acompanhe o AWS News Blog, onde o resumo do re:Invent lista Amazon Ergo, AWS Greenlight e novidades de Bedrock, Graviton5 e Trainium para rodar agentes de IA em escala: https://aws.amazon.com/blogs/aws/
- Para medir se o agente escolheu a skill certa e seguiu as instruções dela, consulte a avaliação com Strands Evals e Amazon Bedrock AgentCore Evaluation: https://aws.amazon.com/blogs/machine-learning/evaluate-skill-equipped-agents-with-strands-evals-and-amazon-bedrock-agentcore/

Fonte: <https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>

## Além do vídeo

- A Check Point declara que o Check Point AI Guardrails detecta tentativas de jailbreak, prompt injection indireta em respostas de ferramentas, exposição de dados sensíveis e conteúdo nocivo.
- A Netskope descreve a integração como governança dual, com portão determinístico e semântico, no caminho da decisão à execução.
- A Rubrik descreve o Rubrik Agent Cloud adicionando sinais sensíveis à intenção às políticas do Amazon Bedrock AgentCore, para ajudar a aprovar agentes para produção.
- A SentinelOne cita detecção de prompt injection, exposição de dados sensíveis e prevenção contra perda de dados no SentinelOne Prompt Security.
- A Zscaler declara que os detectores do AI Guard governam o que os agentes fazem sem alterar os agentes e sem política separada no AI Guard.
- A nota de que as declarações dos parceiros expressam a visão deles e de que a AWS não verifica de forma independente métricas de desempenho de parceiros.
- Alguns provedores oferecem seus produtos pelo AWS Marketplace.
- Os rótulos Step 1, Step 2 e Step 3 na figura do fluxo indicam onde cada um dos três passos do post se aplica na requisição: registrar provedor, escrever a política e testar antes da imposição.
