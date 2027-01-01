# Claude Code no AgentCore: validei as 4 funções em 6 chamadas

_2027-01-01 · tutorial_

Esta apostila monta, passo a passo, o caminho de um agente que chama modelos sem humano na sala: o Claude Code roda no Amazon Bedrock AgentCore runtime e cada requisição passa por um inference target do AgentCore gateway. Você cria o gateway com authorizer JWT restrito ao client do agente, liga o conector bedrock-mantle, publica a imagem ARM64 no runtime e aponta três variáveis de ambiente para o endpoint certo. Ao terminar, é você quem roda a ficha de aceite de cerca de seis chamadas, que confere prompt caching, extended thinking, entrada de imagem e uso de ferramenta pela rota nova, e quem repete essa ficha como checklist antes de cada troca de modelo ou de rota. Vale conferir de perto os pontos que costumam passar despercebidos: as duas ações IAM, o 401 gerado pelo apiKeyHelper, o 400 das flags anthropic-beta, o log group que guarda o texto dos prompts e a limpeza que evita cobrança pendurada na conta.

## O que você terá no fim

No fim da leitura você consegue montar, na sua conta AWS, o caminho de modelo de um agente autônomo: o Claude Code roda no Amazon Bedrock AgentCore runtime, sem credencial da AWS para acesso a modelo no container e sem login em navegador, e cada chamada sai por um gateway que valida o token antes de chegar ao Amazon Bedrock. A base é o sample Claude Code with Gateway inference targets, no repositório awslabs/agentcore-samples, em agentcore-samples/01-features/02-host-your-agent/01-runtime/04-coding-agents/07-claude-code-with-gateway-inference-targets.

Você também sai com uma ficha de aceite de cerca de seis chamadas de modelo, precisa só do gateway de pé e responde se o caminho continua inteiro. É o teste curto antes de mexer em produção: manda requisições reais à Messages API e confere sinais de resposta de cada capacidade: cache, thinking, imagem e uso de ferramenta.

Quem mantém agente em pipeline ganha ainda o desenho de identidade por trás disso: o agente troca um client secret por um JWT de vida curta, a permissão do modelo fica na IAM role do gateway e a revogação acontece no provedor de identidade, sem tocar em IAM. Sobram o arquivo de estado que permite retomar ou limpar uma execução interrompida e a sequência de scripts que vai do provisionamento à derrubada da pilha.

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Como isso funciona

Agente de código saiu do notebook do desenvolvedor: ele roda em pipeline de CI, em fábrica de software agêntica e em resposta a um ticket ou a um teste que quebrou. Numa esteira que aplica o conserto de um aviso de segurança recém-publicado não existe ninguém para clicar em tela de login, e é exatamente esse buraco que o padrão vem fechar. A AWS descreve a solução com o grant client_credentials do OAuth 2.0, fluxo máquina a máquina muito usado: você registra cada agente, ou cada classe de agentes, como um client OAuth no seu IdP, e o agente troca o client ID e o secret por um JSON Web Token de vida curta.

Quatro propriedades interessam num agente sem operador. O token nasce de uma única chamada HTTPS, então o agente se autentica no instante em que a sessão começa. A identidade do agente vive no mesmo IdP do resto das cargas de trabalho, o que deixa escopo, auditoria e revogação num sistema só, e a lista oficial inclui Okta, Ping Identity e Amazon Cognito. O agente não carrega credencial da AWS para acessar modelo: a permissão no Amazon Bedrock fica só na IAM role do gateway. E o escopo fica pequeno e reversível, porque um comprometimento expõe um client OAuth, que você desativa no IdP sem tocar em IAM, enquanto os tokens já emitidos expiram dentro da própria vida curta.

No sample, o AgentCore identity guarda as credenciais OAuth e executa o grant contra o IdP, então o client secret nunca chega ao código do agente. Claude Code manda cada requisição ao gateway com o JWT no cabeçalho Authorization: Bearer. O gateway confere assinatura, client e escopo do token e só então chama o Amazon Bedrock com a própria role, servindo a Anthropic Messages API, por isso o Claude Code entra em modo Anthropic-compatível, e não em modo Amazon Bedrock. Do lado de fora, isso dá ao time de operações um único ponto para observar e controlar o uso do modelo, com política de custo, de acesso e trilha de auditoria.

O desenho não depende do gateway do AgentCore. Quem já opera um gateway central de LLM pode usar o mesmo fluxo client_credentials, desde que esse gateway valide tokens do seu IdP e sirva uma API que o Claude Code aceite, como aponta a própria documentação de conexão do Claude Code a um gateway. O que o sample entrega é a versão gerenciada disso, com o inference target fazendo o papel de porta de modelo sem software para você operar.

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Antes de começar

A conta precisa de acesso ao Amazon Bedrock AgentCore e aos modelos Claude que você pretende usar na região escolhida; nem todo modelo aparece em todo lugar, então a disponibilidade regional entra como requisito, não como detalhe. O exemplo usa Amazon Cognito como IdP justamente para caber numa conta única.

Ferramenta que cria os recursos também tem versão mínima. O setup do sample usa boto3 e pede uma biblioteca recente o bastante para suportar inference gateway targets: SDK velho faz você desconfiar do gateway quando o problema é só a biblioteca que cria o recurso. O AgentCore runtime exige imagem ARM64, então Docker com buildx faz parte do pré-requisito, com emulação QEMU instalada antes em máquina Linux x86_64.

O repositório de samples mistura gerações de ferramentas. O Starter Toolkit está sendo retirado, e o caminho suportado para runtime em Python é o SDK bedrock-agentcore, distinto do Toolkit descontinuado e do AgentCore CLI em Node.js. Como alguns exemplos antigos ainda apontam para o Toolkit, a instalação se confere por sample, e instalar dependência na raiz do repositório acaba juntando comandos que não conversam entre si. Por fim, duas advertências que o próprio repositório coloca: chamadas locais de modelo e recursos implantados podem gerar cobrança, e não se deve pedir permissão ampla de administrador ou de modelo só para seguir um exemplo.

- Conta AWS com acesso ao Amazon Bedrock AgentCore e aos modelos Claude da região usada, conferida na tabela de disponibilidade regional.
- AWS CLI configurado com credenciais, para os scripts conseguirem criar recursos.
- Python 3.10 ou posterior no ambiente onde os scripts vão rodar.
- Boto3 em versão recente o suficiente para criar inference gateway targets.
- Docker com buildx e suporte a imagem linux/arm64, já incluído no Docker Desktop e em hosts ARM64.
- Emulação QEMU instalada antes, se a máquina for Linux x86_64.

```
pip install --upgrade boto3
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Passo a passo

Os scripts do sample cobrem o ciclo inteiro e ficam todos na pasta do exemplo, o que torna o procedimento reproduzível: provisionar, verificar, implantar, invocar, observar, atualizar e limpar. Cada bloco abaixo tem uma seção própria adiante, com o comando copiado e o motivo de cada escolha.

1. Clone o repositório e entre na pasta do sample de Claude Code com inference targets; resultado esperado: os scripts de setup, verificação, deploy, invocação, logs, atualização e limpeza à mão num terminal só para ela.
2. Atualize o boto3 e valide o acesso da conta ao AgentCore e aos modelos Claude da região; resultado: o SDK reconhece a configuração de inference target e os modelos escolhidos aparecem como disponíveis.
3. Rode o script de setup na região do exemplo; resultado: user pool, app client, role, gateway e target criados, com cada ID gravado no arquivo de estado no momento em que nasce.
4. Restrinja o authorizer ao client do agente e ao escopo bedrock-gateway/invoke; resultado: só tokens daquele client, com aquele escopo, passam pela validação contra o IdP.
5. Crie o inference target mantle com o conector bedrock-mantle e a credencial GATEWAY_IAM_ROLE; resultado: o target aparece no gateway sem nenhum segredo de provedor configurado.
6. Conferira política do role do gateway e confirme as duas ações; resultado: bedrock-mantle:ListModels e bedrock-mantle:CreateInference presentes, e o target consegue listar modelos.
7. Rode a ficha de aceite; resultado: quatro sinais verdes, leitura de cache acima de zero, tokens de thinking, cor da imagem nomeada e bloco tool_use na resposta.
8. Passe a flag de thinking explícito nos modelos sem adaptive thinking; resultado: a resposta volta com tokens de thinking e o teste de raciocínio passa como nos modelos adaptativos.
9. Deploye o agente; resultado: Runtime criado no AgentCore, imagem no ECR e credential provider OAuth2 referenciado pelo nome dentro do container.
10. Configure as três variáveis do Claude Code sem usar apiKeyHelper; resultado: as chamadas saem pelo endpoint do gateway com um único cabeçalho de autenticação e o modelo responde.
11. Fixe os dois modelos pelo prefixo do target; resultado: cada chamada sai pelo target mantle e o modelo escolhido responde, sem o agente decidir a rota.
12. Teste a conectividade pedindo a palavra ok; resultado: o agente devolve ok, prova de que token, authorizer, target e modelo funcionam em sequência.
13. Gere um identificador de sessão e escreva um arquivo; resultado: o agente escreve answer.txt, lê de volta e no turno seguinte responde o que estava no arquivo.
14. Leia tempos e falhas nos logs; resultado: cada turno aparece com tempo e detalhe de falha no CloudWatch.
15. Atualize a imagem depois de mudar código ou configuração; resultado: o runtime existente passa a rodar a imagem nova, com o mesmo ARN.
16. Rode a limpeza ao terminar; resultado: runtime e gateway removidos em ordem inversa, com o log group dos prompts junto.

```
git clone https://github.com/awslabs/agentcore-samples.git
cd agentcore-samples/01-features/02-host-your-agent/01-runtime/04-coding-agents/07-claude-code-with-gateway-inference-targets
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Provisione o gateway com o script de setup

![As cinco peças criadas pelo setup.py, do user pool do Cognito ao target mantle.](figuras/05-provisione-o-gateway-com-o-script-de-set.png)

_As cinco peças criadas pelo setup.py, do user pool do Cognito ao target mantle._

A criação da pilha de gateway é um script só. Python setup.py --region us-east-1 levanta o user pool do Cognito com um resource server que define o escopo bedrock-gateway/invoke, cria o app client restrito ao grant client_credentials, que é a identidade do agente, e cria a IAM role do gateway com confiança para bedrock-agentcore.amazonaws.com. Em seguida registra o gateway com authorizerType CUSTOM_JWT e um inference target chamado mantle.

Cada ID criado entra em .provision-state.json no momento em que nasce, e é essa escolha que torna a demonstração reproduzível: se a execução parar no meio, o arquivo permite retomar ou limpar o que já foi criado, sem refazer a pilha inteira. Guarde o arquivo na pasta do sample, porque o passo de limpeza trabalha em cima dele. A região us-east-1 é a do exemplo; troque pela sua quando os modelos escolhidos estiverem liberados lá, lembrando que a disponibilidade regional muda de região para região.

O sinal de que a pilha existe é a lista de IDs gravada. Confira o arquivo antes de seguir, porque os próximos dois passos mexem exatamente nesses identificadores.

```
python setup.py --region us-east-1
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Restrinja o authorizer ao client e ao escopo

![Assinatura, client e escopo são conferidos antes de a chamada chegar ao modelo.](figuras/06-restrinja-o-authorizer-ao-client-e-ao-es.png)

_Assinatura, client e escopo são conferidos antes de a chamada chegar ao modelo._

O authorizer é o ponto onde a porta fica pequena. Ele recebe o discovery URL do IdP, que no exemplo é o Amazon Cognito, a lista de clients permitidos, com o client do agente, e os escopes liberados, com o valor bedrock-gateway/invoke. Assinatura, client e escopo são conferidos antes de a chamada chegar ao modelo.

Sem essa lista, qualquer client do mesmo user pool que emita token entra no gateway. No Cognito o risco sobe um degrau, porque o token client credentials não carrega o claim aud: não há destinatário registrado no token para confrontar com o recurso chamado. É a lista de clients que fecha essa brecha.

A mesma triagem é o que torna a troca de provedor um ajuste de configuração. Apontar o authorizer para o OpenID Connect discovery URL do IdP da empresa mantém o desenho inteiro, e Okta e Ping Identity usam esse caminho. Feche a porta antes de criar o target, porque o target que fala com o Bedrock depende dela.

```
"allowedClients": [client_id]
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Crie o target mantle e confira as duas ações IAM

O inference target é a peça que transforma o gateway em porta de modelo, e a criação não pede segredo de provedor. Você dá o nome mantle ao target, escolhe o conector bedrock-mantle e define a credencial como GATEWAY_IAM_ROLE: o gateway assina a chamada ao Bedrock com a própria role. O conector cuida da descoberta de modelos e da tradução dos identificadores, sem chave longa dentro do container, e quem gira credencial passa a ser o IAM, e não o código do agente.

O script concede ao role do gateway duas ações, bedrock-mantle:ListModels (descoberta dos modelos do target) e bedrock-mantle:CreateInference. O agente não tem permissões do Bedrock. O role não é administrador do Bedrock: ele enxerga a lista de modelos e cria a inferência, nada além.

Dois pontos aqui pegam gente experiente. O namespace bedrock-mantle é próprio e não está coberto por bedrock:*, então uma política escrita para o Bedrock clássico deixa o caminho sem permissão. E a falha aparece atrasada: sem ListModels a criação do inference target funciona normalmente, e o target quebra durante a descoberta de modelos, o que parece bug do gateway quando você olha o console e vê o target criado. Confira as duas ações antes de rodar a ficha.

Como o conector expõe os modelos disponíveis para a role do gateway, limitar o que o agente pode chamar é outra conversa, resolvida com provider configuration explícita no inference target.

```
"connectorId": "bedrock-mantle"
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Rode a ficha com as quatro funções

A verificação é pequena de propósito: cerca de seis chamadas de modelo, sem nada além do gateway de pé. O script gera um token e manda requisições reais para a Messages API, olhando os sinais da resposta em vez do status HTTP, porque um 200 mudo não prova que a capacidade passou.

Se um item falha, você já sabe qual camada do caminho está errada, e é isso que transforma a ficha em ferramenta de depuração. O aceite confirma se a rota preserva a capacidade; qualidade de raciocínio está fora do que ele mede.

- Prompt caching: A primeira chamada reporta cache_creation_input_tokens maior que zero e uma segunda chamada idêntica reporta cache_read_input_tokens maior que zero.
- Extended thinking: A resposta traz tokens de thinking maiores que zero.
- Entrada de imagem: O modelo nomeia a cor de um PNG embutido na requisição.
- Uso de ferramenta: Diante de uma definição de tool, a resposta vem com um bloco tool_use.

```
python verify.py
python verify.py --thinking-form enabled
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Ative o thinking em modelos sem adaptive

Existem modelos sem adaptive thinking, e nesses casos a resposta não traz os tokens que a ficha espera. A saída é acrescentar ao comando de verificação a flag que liga o thinking explícito, que devolve a sinalização procurada pelo script e faz o teste de raciocínio passar do mesmo jeito que nos modelos adaptativos.

Vale entender a lógica para não marcar falso positivo. Se você troca de modelo e esquece a flag, o teste parece falhar sem que a rota tenha mudado. Anote a flag junto da ficha e ela entra no seu padrão de aceite.

```
python verify.py --thinking-form enabled
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Deploye o agente no runtime ARM64

O script de deploy faz três coisas de uma vez: constrói a imagem ARM64, formato exigido pelo AgentCore runtime, sobe um repositório novo no Amazon ECR e cria o runtime. Junto nasce um credential provider OAuth2 do AgentCore identity, que guarda o client secret no AWS Secrets Manager.

Ao container vai só o nome do provider, nunca o segredo. O motivo é direto: qualquer permissão bedrock-agentcore:GetAgentRuntime lê as variáveis de ambiente do runtime, então um segredo ali estaria exposto para quem tem essa leitura. A leitura do secret no Secrets Manager acontece apenas quando a request vem pelo AgentCore, condição que bloqueia comando rodando dentro do container, como uma chamada de Bash, de ler o valor diretamente.

A role de execução é enxuta e não tem nenhuma permissão no Bedrock: ela pega token daquele provider, puxa a imagem do repositório do sample e escreve nos log groups do runtime em /aws/bedrock-agentcore/runtimes/*, mantendo permissão de leitura do secret só naquele segredo específico. Dentro do container, um pequeno servidor HTTP implementa o contrato do runtime: a cada invocação ele busca um token novo no AgentCore identity e roda o Claude Code sem interface, com leitura, escrita e shell liberados e limite de 1800 segundos por turno. Um timeout desse tamanho segura tarefas longas, mas também define o teto do turno: tarefa que precisa de mais tempo pede outra configuração, e não adianta aumentar o tempo se a sessão passar da vida do token.

```
python deploy.py --region us-east-1
["claude", "-p", prompt, "--allowedTools", "Read,Write,Bash"]
timeout=1800,
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Configure as três variáveis e os dois modelos

Três variáveis colocam o Claude Code para dentro do gateway, e nelas mora o erro mais traiçoeiro do caminho. ANTHROPIC_BASE_URL recebe o endpoint de inferência do gateway, montado com o ID dele e a região. Como o gateway serve a Anthropic Messages API, o Claude Code usa o modo Anthropic-compatível, não o modo Bedrock. ANTHROPIC_AUTH_TOKEN carrega o JWT emitido na hora, que sai no cabeçalho Authorization como Bearer.

Não use apiKeyHelper. Ele manda a credencial em Authorization e em x-api-key ao mesmo tempo, e o gateway devolve 401. A terceira variável, CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1, corta as flags anthropic-beta experimentais que o Amazon Bedrock rejeita com 400 invalid beta flag; ferramenta, cache e streaming continuam funcionando normalmente com ela ligada.

Os modelos são endereçados por identificadores qualificados pelo target: a parte antes da barra diz qual target do gateway responde. O deploy trava mantle/anthropic.claude-sonnet-5 em ANTHROPIC_MODEL e mantle/anthropic.claude-haiku-4-5 em ANTHROPIC_DEFAULT_HAIKU_MODEL, então o exemplo não escolhe modelo sozinho. Confira os dois no endpoint bedrock-mantle da sua região antes de rodar, porque a disponibilidade muda de região para região; veja Regional availability by models, na documentação do Amazon Bedrock.

O prefixo mantle tem consequência de arquitetura: ele aponta para o target, não para o Bedrock direto, e a governança inteira continua no gateway quando você criar um segundo target com outra política.

```
https://<gateway-id>.gateway.bedrock-agentcore.<region>.amazonaws.com/inference
env["CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS"] = "1"
mantle/anthropic.claude-sonnet-5
mantle/anthropic.claude-haiku-4-5
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Primeira chamada, sessão e workspace

A primeira chamada depois do deploy deve ser boba de propósito: pedir que o agente responda exatamente a palavra ok. Ela atravessa o caminho inteiro sem depender de tarefa real, e o resultado conta uma história grande, o identity emitiu o token, o authorizer aceitou, o target resolveu o modelo e o Claude Code devolveu texto. O script de invocação passa o seu ARN como runtimeUserId, porque o runtime entrega o workload access token só quando a chamada nomeia um usuário. Sua identidade IAM precisa de bedrock-agentcore:InvokeAgentRuntime e também de bedrock-agentcore:InvokeAgentRuntimeForUser.

Um agente que resolve ticket precisa lembrar do turno anterior, e isso tem um truque na invocação: gere um identificador de sessão e repita o mesmo valor em cada chamada. A sessão carrega junto o workspace do container. O primeiro prompt manda escrever a palavra gateway num arquivo e ler de volta; o segundo pergunta o que o arquivo contém, sem repetir contexto. Quando a resposta vem certa, você tem duas provas numa tacada só: o uso de ferramenta funciona dentro do runtime e a memória sobrevive entre invocações.

Omitir o identificador de sessão a cada chamada cria conversa nova, e o arquivo some sem erro nenhum. Esse par de prompts é o teste de ferramenta mais completo do exemplo porque exige escrita, leitura e memória juntas.

```
python invoke.py 'Reply with exactly the word: ok'
SESSION_ID=$(uuidgen)
python invoke.py --session-id "$SESSION_ID" 'Write the word gateway to answer.txt, then read it back and reply.'
python invoke.py --session-id "$SESSION_ID" 'What does answer.txt contain?'
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Logs, atualização da imagem e limpeza

O script de logs puxa do Amazon CloudWatch o tempo de cada turno e o detalhe das falhas, e é ali que dá para separar problema de token, de target e de prompt. Um ponto de responsabilidade acompanha essa visibilidade: o grupo de logs do runtime contém o texto dos prompts, então quem conversa com o agente sobre código proprietário escreve esse conteúdo em log. A saída é tratar o log como dado sensível, com acesso limitado e retenção definidos antes de rodar em conta de produção, e não desligar a observabilidade.

Mudar o código do agente e não ver efeito tem explicação específica aqui. O runtime fixa o digest da imagem resolvida no momento da criação, então publicar uma tag :latest nova não altera o que está rodando. O script de update resolve isso: reconstrói a imagem e rola o runtime existente para o novo digest, mantendo o mesmo ARN, que é o identificador usado nas integrações, nas permissões e no histórico. Pensando como implantação de endereço fixo, você troca o conteúdo e mantém o contrato.

Fechar a torneira faz parte do procedimento. O script de limpeza derruba a pilha do runtime primeiro e depois a do gateway, na ordem inversa da criação, o que evita depender de um recurso já apagado, e inclui o log group criado automaticamente pelo AgentCore em /aws/bedrock-agentcore/runtimes/<runtime-id>-DEFAULT, onde está o texto dos prompts. O que falhar ao ser apagado continua no arquivo de estado para nova tentativa. Se o estado do gateway se perdeu, a flag de descoberta localiza os recursos pelo prefixo de nome.

```
python logs.py
python update.py --region us-east-1
python cleanup.py
python cleanup.py --discover
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Exemplo completo

Imagine que sua esteira recebe um aviso de segurança e precisa abrir um pull request com o conserto. Ninguém está diante de tela para autorizar login, e mesmo assim o agente autentica, chama o modelo e escreve no workspace.

A sessão começa quando o AgentCore identity roda o grant client_credentials contra o IdP e devolve um JWT curto, usando as credenciais guardadas no credential provider OAuth2 e no Secrets Manager, sem que o client secret apareça em variável de ambiente do container. O Claude Code manda a requisição ao endpoint de inferência do gateway com esse token em Authorization: Bearer, e o authorizer confere assinatura, client e escopo bedrock-gateway/invoke antes de qualquer chamada ao modelo.

O gateway, com a própria role, entrega a request ao target mantle, que resolve o identificador do modelo e cuida da tradução. O turno roda com leitura, escrita e shell liberados e limite de 1800 segundos, e o resultado aparece no CloudWatch com tempo e detalhe de falha. Se algo der errado, o script de verificação (cerca de seis chamadas) confere cache, thinking, imagem e tool use. Um modelo sem adaptive thinking exige --thinking-form enabled, e usar apiKeyHelper gera 401, porque a credencial vai em Authorization e x-api-key.

Como o ARN do runtime não mudou na atualização de imagem, as integrações que apontam para ele continuam valendo, e o mesmo acontece se você criar um segundo target com outra política: o prefixo no ID do modelo escolhe a rota, e a governança fica no gateway. Ao final do experimento, o cleanup derruba runtime e gateway em ordem inversa, incluindo o log group que guardou os prompts.

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Teste de pronto

Cada verificação abaixo corresponde a um sinal concreto na resposta ou no console, então você decide por evidência e não por impressão.

- [ ] O arquivo de estado lista os IDs de user pool, app client, role, gateway e target criados pelo setup, o que confirma que a pilha inteira existe.
- [ ] A política da role do gateway traz bedrock-mantle:ListModels e bedrock-mantle:CreateInference, e o target consegue listar modelos na descoberta.
- [ ] Python verify.py devolve os quatro sinais: cache_read_input_tokens acima de zero na segunda chamada idêntica, tokens de thinking maiores que zero, a cor do PNG nomeada e um bloco tool_use na resposta.
- [ ] Em modelo sem adaptive thinking, a mesma ficha passa quando você roda python verify.py --thinking-form enabled.
- [ ] Python invoke.py 'Reply with exactly the word: ok' devolve exatamente ok, prova de que token, authorizer, target e modelo funcionam em sequência.
- [ ] Com o mesmo SESSION_ID nos dois turnos, a segunda resposta informa o conteúdo de answer.txt escrito no turno anterior.
- [ ] Python logs.py mostra cada turno com tempo e detalhe de falha no log group do runtime.
- [ ] Depois do update, o runtime responde pelo mesmo ARN e python logs.py registra o novo comportamento, o que indica que o digest rolou.
- [ ] Após o cleanup, gateway, runtime e o log group dos prompts desaparecem do console, e o que restou continua listado no arquivo de estado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Erros comuns e cuidados

Quase toda dor de cabeça deste caminho vem de quatro lugares: cabeçalho de autenticação duplicado, permissão IAM de namespace novo, disponibilidade regional de modelo e estado que ninguém leu. Cada item abaixo é checável antes de virar incidente.

Há também duas coisas que são hipótese de trabalho e não garantia: a ficha mede a rota, não a qualidade do modelo, e os números do exemplo valem para o caminho testado, com as Variáveis e permissões descritas aqui. Antes de levar para produção, confirme a disponibilidade regional dos modelos e trate o gateway e o target como infraestrutura, usando CloudFormation, que suporta inference targets pela tipologia AWS::BedrockAgentCore::GatewayTarget.

- 401 no meio do caminho: procure apiKeyHelper na configuração do Claude Code. Ele envia a credencial em Authorization e em x-api-key, e o gateway rejeita assim; deixe a credencial saindo só em Authorization.
- 400 invalid beta flag: falta CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1. Com a variável ligada, ferramenta, cache e streaming seguem funcionando.
- Target criado e nada responde: sem bedrock-mantle:ListModels a criação funciona e a falha aparece só na descoberta de modelos, o que parece bug do gateway.
- Política herdada do Bedrock clássico não vale aqui: bedrock-mantle é namespace próprio e não está coberto por bedrock:*.
- Modelo sem acesso liberado na região falha mesmo com o caminho inteiro certo; confira os dois IDs no endpoint bedrock-mantle da região antes de rodar.
- Credencial no container: Qualquer permissão bedrock-agentcore:GetAgentRuntime lê as variáveis de ambiente do runtime, então passe o nome do credential provider e não o client secret.
- Conteúdo sensível em log: O log group do runtime guarda o texto dos prompts, e é nele que código proprietário acaba escrito; defina acesso e retenção antes de produção.
- Mudança que não aparece: O runtime mantém o digest da imagem travado da criação, e uma tag :latest nova sozinha não altera o que roda.
- Arquivo que some sem erro: sem repetir o mesmo SESSION_ID em cada chamada, cada invocação vira conversa nova e o workspace anterior não aparece.
- Falha que parece do modelo: sem bedrock-agentcore:InvokeAgentRuntimeForUser o runtime não entrega o workload access token.
- Sessão longa demais: O Claude Code lê ANTHROPIC_AUTH_TOKEN uma vez por processo, o que basta porque cada turno é um processo curto; para sessões que ultrapassam a vida do token, a orientação é rodar um proxy no container que injete um token novo a cada requisição.
- Escopo de permissão: O repositório recomenda não conceder permissões amplas de administrador ou de modelo só para seguir um exemplo, porque chamadas locais e recursos implantados geram cobrança.
- Cada tipo de agente ou time pede um client OAuth próprio, para permitir atribuir uso e revogar acesso nesse nível.

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Glossário

- Inference target: Recurso do gateway do Amazon Bedrock AgentCore que funciona como porta de modelo, recebendo a chamada autenticada e encaminhando ao provedor.
- Authorizer CUSTOM_JWT: Configuração do gateway que valida um JSON Web Token contra o IdP, conferindo assinatura, client e escopo.
- OAuth 2.0 client credentials grant: fluxo máquina a máquina em que um cliente troca seu client ID e secret por um token de vida curta, sem envolver usuário.
- JWT: JSON Web Token, o credencial assinada que o agente carrega no cabeçalho Authorization como Bearer.
- IdP: Provedor de identidade que emite os tokens; o exemplo usa Amazon Cognito e aceita Okta e Ping Identity.
- Discovery URL: Endereço do OpenID Connect do IdP, de onde o authorizer lê as chaves para validar assinatura.
- Claim aud: Campo do token que indica a quem o token se destina; os tokens client credentials do Cognito não o carregam.
- Scope bedrock-gateway/invoke: Permissão declarada no resource server do user pool e exigida pelo authorizer para chamar o gateway.
- Bedrock-mantle: conector do inference target que faz descoberta de modelos e tradução de identificadores; é também um namespace próprio de IAM.
- GATEWAY_IAM_ROLE: Tipo de credencial que faz o gateway assinar a chamada ao Bedrock com a própria IAM role.
- ID qualificado pelo target: Identificador de modelo com prefixo do target antes da barra, como mantle/anthropic.claude-sonnet-5.
- RuntimeUserId: identificador de usuário passado na invocação, necessário para o runtime entregar o workload access token.
- Adaptive thinking: Comportamento de alguns modelos de devolver tokens de raciocínio sem configuração explícita; nos demais, usa-se --thinking-form enabled.
- Tool_use: bloco de resposta que sinaliza que o modelo chamou uma ferramenta definida na requisição.
- Credential provider OAuth2: Recurso do AgentCore identity que guarda as credenciais do client OAuth e emite o token, evitando segredo no código.
- Digest de imagem: Referência imutável ao conteúdo construído, travada pelo runtime no momento da criação.
- Log group: Agrupamento de logs no Amazon CloudWatch; o do runtime guarda o texto dos prompts.

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Plano de 7 dias

- Dia 1: Clone o repositório, entre na pasta do sample e atualize o boto3, deixando um terminal exclusivo para a pasta.
- Dia 2: Valide o acesso da conta ao AgentCore e aos modelos Claude da região e rode python setup.py --region us-east-1, conferindo os IDs gravados em .provision-state.json.
- Dia 3: Restrinja o authorizer ao client do agente e ao escopo bedrock-gateway/invoke, depois crie o target mantle com o conector bedrock-mantle e a credencial GATEWAY_IAM_ROLE.
- Dia 4: Confirme as duas ações do role do gateway e rode python verify.py, depois python verify.py --thinking-form enabled no modelo sem adaptive thinking.
- Dia 5: Rode python deploy.py --region us-east-1, ajuste as três variáveis do Claude Code sem apiKeyHelper e fixe os dois modelos pelo prefixo mantle.
- Dia 6: Teste a conectividade com python invoke.py 'Reply with exactly the word: ok', gere SESSION_ID com uuidgen, escreva e releia answer.txt e rode python logs.py.
- Dia 7: Altere o agente e rode python update.py --region us-east-1 para conferir que o ARN continua o mesmo, finalize com python cleanup.py e transforme python verify.py em checklist da sua esteira.

Fonte: <https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/>

## Para onde ir depois

O próximo passo é tirar a ficha do terminal e colocá-la na esteira: rode python verify.py a cada troca de modelo ou de rota de acesso, enquanto o gateway estiver de pé, e trate cada sinal que abrir como o ponto de partida do diagnóstico.

- Leia o post da AWS que descreve o padrão de acesso governado a modelo com inference targets do Amazon Bedrock AgentCore, que é a fonte dos comandos e das verificações desta apostila.
- Abra a pasta do sample no repositório awslabs/agentcore-samples e compare os scripts de setup, verify, deploy, invoke, logs, update e cleanup com o que você rodou.
- Consulte a documentação do Amazon Bedrock AgentCore em docs.aws.amazon.com/bedrock-agentcore para a disponibilidade regional dos modelos e as configurações de gateway e runtime.
- Se você prefere operar por linha de comando em vez de scripts, o AgentCore CLI em Node.js fica em github.com/aws/agentcore-cli e precisa de Node.js 20.12 ou posterior, com instalação por npm install -g @aws/agentcore.
- Estude o SDK Python suportado em github.com/aws/bedrock-agentcore-sdk-python, que é o caminho de runtime recomendado no lugar do Starter Toolkit descontinuado.
- Revisite a documentação de instalação e variáveis de ambiente do Claude Code em code.claude.com/docs/en/setup antes de mexer na configuração do container.
- Depois de trocar o Cognito pelo IdP da empresa, monte um segundo inference target com outra política e confirme que o prefixo do target continua escolhendo a rota pelo gateway.
- Pratique com os workshops oficiais de AgentCore, o de getting started e o de deep dive, para ampliar gateway, identity e observabilidade além deste sample.

Fonte: <https://github.com/awslabs/agentcore-samples>

## Além do vídeo

- O repositório de samples é licenciado sob Apache License 2.0.
- O repositório do Claude Code informa que a instalação via npm está deprecated, com alternativas recomendadas por script de instalação e Homebrew no macOS/Linux e por script de instalação e WinGet no Windows.
- O Claude Code coleta feedback de uso, incluindo dados como aceitação ou rejeição de código, dados de conversa associados e o enviado pelo comando /bug.
- O AgentCore CLI é um pacote Node.js que exige Node.js 20.12 ou posterior e conflita com o Starter Toolkit porque os dois instalam um comando chamado agentcore, daí a orientação de desinstalar o Toolkit.
- A orientação do repositório é usar ambiente separado por sample: o requirements.txt da raiz instala apenas JupyterLab e seu kernel, e não traz o SDK de runtime, os provedores de modelo nem as ferramentas de deploy.
- Alguns notebooks provisionam recursos faturáveis ou falam com provedores externos, e a recomendação é não colar credenciais nem tokens em células ou saídas.
- O guia de migração e alguns labs Harness do repositório miram a CLI v0; a orientação é seguir os pré-requisitos de cada versão em vez de misturar comandos v0 e v1.
- O AgentCore é agnóstico de framework e de modelo: o repositório cita Strands Agents, CrewAI, LangGraph e LlamaIndex entre os frameworks suportados, sem reescrita de código.
- O post da AWS tem um complemento sobre hospedagem de agentes de código no AgentCore runtime, que trata do ambiente de execução; o texto desta apostila cobre a outra metade, o acesso governado ao modelo.
- O SDK Python permite registrar um hook de warmup na plataforma V2 do runtime: são duas chamadas POST, memory e disk, antes de o runtime ficar READY, com limite conjunto de 120 segundos.
