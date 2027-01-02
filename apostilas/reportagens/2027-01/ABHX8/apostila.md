# Samsung trocou um agente por três níveis no login

_2027-01-01 · reportagem_

A equipe de SRE do Samsung Account montou no Amazon Bedrock AgentCore um sistema de agentes que opera o login usado por cerca de 2,1 bilhões de pessoas. Esta apostila explica a arquitetura de três níveis e os seis domínios de operação, do roteamento do pedido à resposta consolidada. Você vai ver os números de latência e tokens medidos pela equipe e como a avaliação contínua protege a qualidade a cada mudança. Também vai entender a execução aprovada por humanos, com scheduler e blackboard, e o tratamento de dado pessoal nos logs. Depois de ler, conseguirá mapear as áreas do seu próprio trabalho e planejar um começo por investigações somente leitura, como a equipe fez.

## O contexto

O Samsung Account é o sistema unificado de autenticação que conecta cerca de 2,1 bilhões de usuários no mundo aos dispositivos e serviços da Samsung. Samsung Wallet, Bixby, SmartThings e Samsung Health dependem dele para ligar o usuário ao serviço, com tráfego global o dia inteiro. Para dar conta disso, o serviço usa uma arquitetura ativa-ativa em várias regiões, buscando alta disponibilidade para gente em qualquer fuso.

Quem sustenta a operação é o time de SRE, a engenharia de confiabilidade do serviço. Esse time gerencia microsserviços espalhados por várias regiões e contas da AWS, investiga alertas de monitoramento, rastreia incidentes que cruzam fronteiras de serviço e produz avaliações recorrentes de segurança e relatórios de custo. À medida que mais usuários e serviços dependem do login, essas dependências tornam a operação mais complexa.

A equipe enfrentava três desafios recorrentes. Dependências complexas: um incidente raramente fica num componente só, e uma métrica fora do normal no banco pode virar erro na aplicação e depois afetar o usuário. Carga de manutenção crescente: cada tecnologia nova acrescenta uma pilha para operar, as checagens de segurança se multiplicam e ainda é preciso ajustar métricas de monitoramento, otimizar recursos e gerenciar custo. Pressão por resposta imediata: num serviço voltado ao cliente, o incidente afeta a experiência do usuário diretamente, e a investigação só manual não conseguia acompanhar de forma consistente a complexidade do ambiente.

Os agentes de IA generativa ofereceram um caminho para reduzir essa carga: o operador pergunta em linguagem natural, e os agentes consultam sistemas, analisam evidência e resumem o resultado. O objetivo era liberar as pessoas para o trabalho que exige julgamento e experiência, com três metas: automatizar a base do trabalho operacional, manter os próprios agentes operáveis com avaliação e observação contínuas, e definir fronteiras claras entre autonomia e controle humano.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## A hierarquia de três níveis

![Hierarquia de três níveis, com o Orchestrator no topo, os Supervisores no meio e os sub-ag](figuras/02-a-hierarquia-de-tres-niveis.png)

_Hierarquia de três níveis, com o Orchestrator no topo, os Supervisores no meio e os sub-ag_

A primeira opção considerada foi um agente só, forte, capaz de atender todo pedido. À medida que o número de ferramentas e domínios cresceu, os julgamentos dele ficaram menos precisos e o roteamento de cada pedido virou um problema em si. A largura do trabalho de SRE pedia fronteiras mais claras, e a equipe escolheu uma hierarquia de três níveis: Orchestrator, Supervisor de domínio e sub-agente.

No topo, o Orchestrator analisa o pedido e o encaminha ao Supervisor da área certa. Cada Supervisor conhece o seu domínio e aciona os sub-agentes que fazem o trabalho ali; cada sub-agente carrega só as ferramentas do seu pedaço. O julgamento de cada chamada fica mais preciso porque a lista de opções que o modelo pesa é menor e específica da área.

A hierarquia também permite investigação paralela. O Orchestrator chama os Supervisors relevantes ao mesmo tempo, cada um delega aos seus especialistas, e os resultados voltam combinados numa análise única. Um agente restrito a um domínio perderia o contexto nas anomalias que cruzam áreas; com a separação, o operador começa por uma explicação consolidada, em vez de juntar evidência console por console, como era feito à mão antes do sistema.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Os seis domínios e os grupos de apoio

O sistema atual organiza as responsabilidades operacionais em seis domínios, cada um com seu Supervisor e seus especialistas. Ligados direto ao Orchestrator, fora dos domínios, ficam dois grupos de apoio que suportam ou administram o próprio sistema de AIOps.

- Incident: Resposta a incidentes, investigação de causa raiz e recuperação de desastre. O Incident Analyzer faz análise de alerta em tempo real com orientação de correção; o Dependency Mapper simula impacto pela topologia; o DR Status Checker confere a saúde da região e a prontidão para failover; o DR Failover Executor executa a troca de recuperação pelo Amazon Application Recovery Controller (ARC).
- DB: Saúde e análise de incidentes de banco. O Aurora Monitor cobre o Amazon Aurora, o DynamoDB Monitor cobre as tabelas do Amazon DynamoDB e o Valkey Monitor cobre o Amazon ElastiCache for Valkey.
- SecOps: Segurança da infraestrutura, compliance e avaliação de vulnerabilidades. O Security Inspector roda mais de 130 checagens de segurança e devolve a correção junto da análise de impacto.
- Infra: Operação do Amazon EKS, rastreamento de mudanças, análise de rede e infraestrutura como código. O EKS Operator acompanha saúde de cluster e nós; o CloudTrail Analyzer procura mudanças e atividade incomum no AWS CloudTrail; o Infra Log Analyzer faz análise de rede com VPC Flow Logs; o Code Reviewer revisa PRs de Terraform com análise de impacto.
- FinOps: Anomalias de custo, custo unitário e otimização de compromissos. O Anomaly Analyzer analisa anomalias de custo; o Unitcost Manager produz estatísticas e tendências mensais de custo unitário; o RI/SP Manager gerencia e renova os compromissos de reserva.
- Task: Planejamento, revisão e execução baseados em Skills, com colaboração humana. O Task Planner cria e revisa planos, o Task Reviewer revisa e aplica os ajustes pedidos, o Task Executor executa as tarefas aprovadas por meio de mudanças de código, e o Skills Calibrator melhora as Skills com histórico de execução e feedback.
- General Assistant: Ligado direto ao Orchestrator, o SA-Kiro responde perguntas gerais de SRE e conversa aberta usando Skills.
- System: Ligado direto ao Orchestrator, o System Manager cuida dos metadados do sistema de AIOps, o Agent Evaluator roda avaliações e testes dos agentes, e o Agent Builder constrói agentes novos a partir de pedidos em linguagem natural.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Duas entradas e um bloco comum a todos os agentes

![Os canais Slack e web console desaguam no Amazon SQS, que enfileira os pedidos para o mesm](figuras/04-duas-entradas-e-um-bloco-comum-a-todos-o.png)

_Os canais Slack e web console desaguam no Amazon SQS, que enfileira os pedidos para o mesm_

Os operadores entram por dois canais: o Slack, que recebe alertas e pedidos, e um web console, que recebe pedidos de tarefa. Os caminhos de infraestrutura são diferentes: no Slack, o Amazon API Gateway recebe e repassa ao AWS Lambda para processamento assíncrono; no console, o Amazon CloudFront serve as páginas estáticas e o Amazon EKS roda um proxy síncrono. Os dois desaguam no Amazon SQS, que enfileira os pedidos para o mesmo Orchestrator, com a mesma lógica de análise e as mesmas regras de processamento. Mudar uma política ou acrescentar um agente é mexer num ponto só, em vez de manter uma implementação por interface.

No Orchestrator ficam quatro responsabilidades: manter a sessão e o contexto de cada usuário e canal, aplicar guardrails com detecção, bloqueio ou anonimização de dado pessoal, escolher o Supervisor certo para o pedido e manter a memória de longo prazo com o histórico de análise para diagnósticos futuros.

Todo agente usa o mesmo módulo compartilhado para chamada de modelo, memória da conversa, uso de ferramenta e acesso às contas; quem escreve um agente novo cuida só da lógica de domínio. Para chamar outro agente, ele resolve o ARN de execução pelo nome num registro e usa a mesma interface em qualquer andar da hierarquia, como no trecho publicado abaixo. Registrar um agente novo já o deixa visível no sistema todo, e um agent builder prepara o código e o registro de agentes novos a partir de pedidos em linguagem natural, seguindo a estrutura dos existentes.

```
# All agents use the same invocation interface and resolve their ARN by name.
def get_agent_arn(name: str) -> str:
    """Look up an agent ARN. Add new agents to the registry."""
    return AGENT_REGISTRY.get(name, "")

# The invocation pattern is the same at every level of the hierarchy.
invoke_agent(get_agent_arn("db-supervisor"), prompt)
invoke_agent(get_agent_arn("incident-analyzer"), prompt)
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Onde os agentes rodam: o AgentCore Runtime

Uma interface de linha de comando local resolve durante o desenvolvimento, mas a produção tem outras exigências: o alerta chega de madrugada e vários engenheiros podem enviar pedidos ao mesmo tempo. O agente precisa estar disponível quando chamado e aguentar trabalho concorrente, e o AgentCore Runtime fornece esse ambiente de execução gerenciado.

Os agentes implantados recebem pedidos sem que o time aprovisione servidor ou configure infraestrutura própria de escala. Cada sessão roda numa microVM isolada, por até 8 horas, e uma sessão não compartilha estado nem credencial com a outra; vários operadores trabalham em paralelo sem interferência. O suporte a trabalho longo permite levar investigações extensas e tarefas de várias etapas até o fim.

O runtime também cuida das imagens de contêiner e do gerenciamento de versões. Um endpoint oferece um ARN estável, então uma mudança de versão acontece sem downtime para quem chama o agente.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Observabilidade: do traço de um pedido ao painel do período

Um pedido atravessa o Orchestrator, um Supervisor e vários sub-agentes antes de virar resposta. Sem uma visão completa desse percurso, fica difícil saber onde a latência e o consumo de tokens se concentram. O AgentCore Observability, somado à instrumentação do módulo compartilhado, registra cada trecho: hooks no módulo comum gravam chamadas de ferramenta, chamadas de modelo e chamadas entre agentes, todas ligadas por um trace ID. Os registros distinguem chamadas entre agentes (span), chamadas de ferramenta (tool_span) e chamadas de modelo (llm_span).

No traço de exemplo publicado, o pedido inteiro levou 15,0 segundos. O Orchestrator chamou o supervisor de banco e o de incidente ao mesmo tempo; as respostas voltaram em 8,5 e 12,0 segundos e foram combinadas numa análise só. A soma dos dois caminhos passa dos 15,0 segundos justamente porque eles rodaram em paralelo. As durações vêm de um traço de exemplo, não de um benchmark do serviço.

A segunda visão é o painel de métricas operacionais: tempo de resposta, uso de tokens e taxa de sucesso de invocação por agente, exibidos no web console. Com esse corte, a equipe reduziu chamadas de ferramenta nos caminhos lentos e ajustou os prompts dos agentes que mais consumiam tokens, melhorando latência e custo. O snapshot de 20 de junho de 2026 mostra o volume e o consumo de cada domínio naquele momento.

- No traço de exemplo, o request total leva 15,0 segundos; o caminho do banco (db-supervisor) leva 8,5 e o do incidente (incident-supervisor), 12,0, em paralelo.
- Dentro do caminho do banco: aurora-monitor 4,0 segundos, dynamo-monitor 3,0 e valkey-monitor 2,0.
- Dentro do caminho do incidente: o incident-analyzer ocupa 11,5 dos 12,0 segundos do supervisor.
- Chamadas de ferramenta no traço: get_aurora_metrics() 2,5 segundos, get_aurora_slow_queries() 1,2 segundo, get_dynamo_metrics() 2,7 segundos, get_valkey_info() 1,8 segundo, get_alarm_details() 2,0 segundos e analyze_alarm() 8,0 segundos, a ferramenta mais pesada do pedido.
- Painel de 20/06/2026: 881 chamadas no total, sendo Orchestrator 428, Incident 161, DB 105, Infra 91, SecOps 46, FinOps 31 e Task 19. Quase metade do volume passa pelo Orchestrator, que classifica, encaminha e devolve a síntese consolidada.
- Tempo médio de resposta no painel: 9,9 segundos; 16 agentes ficam em até 10 segundos, 9 em até 30 e 1 acima de 30.
- Consumo de tokens no mesmo snapshot: 8,0 milhões no total, sendo Incident 1,8 milhão, Infra 1,6 milhão, Orchestrator 1,2 milhão, DB 1,1 milhão, SecOps 820 mil, Task 800 mil e FinOps 680 mil.
- Tempo médio por domínio: Orchestrator 3,2 segundos, FinOps 7,2, DB 8,5, SecOps 11,7, Infra 12,1, Incident 14,8 e Task 22,4.
- O contraste do painel está no Task: menor volume, 19 chamadas, e a resposta mais longa, 22,4 segundos; o Orchestrator responde em 3,2 segundos porque quase tudo que faz é encaminhar.
- Os valores do painel vêm de um único snapshot, não de uma comparação antes e depois.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Avaliação a cada mudança

Uma resposta bem-sucedida isolada não estabelece a qualidade de um agente baseado em LLM: mexer num prompt ou numa ferramenta pode degradar outras respostas sem aviso. Para tornar esse efeito visível, a equipe criou o agent-evaluator, que roda um fluxo de quatro etapas. Primeiro, uma mudança no agente é detectada. Depois, o avaliador compara os casos de teste existentes e os revisa ou acrescenta novos. Em seguida, roda os casos com métricas próprias do papel de cada agente e pontuação dada por um LLM judge, outro modelo que atribui a nota. Por fim, entrega os resultados, com notas e relatórios, no Slack e no web console.

As métricas acompanham a função: para um agente de análise, sucesso no objetivo e utilidade da resposta; para um agente que depende de chamadas de ferramenta, também a precisão dessas chamadas. O gerenciamento dos casos, a detecção de mudança e a entrega dos resultados fazem parte do workflow de aplicação do próprio time. Rodar esse ciclo depois de cada mudança ajuda a identificar regressões e a basear decisões de melhoria em resultados medidos.

Na avaliação sob demanda do incident-analyzer, dez casos de teste recebem três notas: Goal Success Rate, Helpfulness e Tool Accuracy, a precisão no uso de ferramenta. As médias ficam em 0,86, 0,83 e 0,88, respectivamente. O melhor caso é o alerta de pico de CPU no Aurora; o pior é o estouro do limiar de memória do Valkey, e a filtragem de falsos positivos também derruba as notas. Caso a caso, os cenários e as notas são:

- TC-01, análise de alerta de pico de CPU no Aurora: 0,95 em Goal Success Rate, 0,92 em Helpfulness e 0,93 em Tool Accuracy.
- TC-02, priorização de alertas concorrentes de vários bancos: 0,88, 0,85 e 0,90.
- TC-03, rastreamento da causa de um pico de consultas lentas: 0,91, 0,73 e 0,88.
- TC-04, tratamento de alertas de throttling no DynamoDB: 0,94, 0,90 e 0,95.
- TC-05, resposta a estouro do limiar de memória do Valkey: 0,62, 0,58 e 0,71.
- TC-06, deduplicação de alertas em cascata: 0,89, 0,87 e 0,91.
- TC-07, decisão sobre a necessidade de failover de DR: 0,93, 0,91 e 0,92.
- TC-08, detecção de anomalias de métrica sem alerta disparado: 0,86, 0,84 e 0,89.
- TC-09, análise de causas combinadas de CPU e memória: 0,90, 0,88 e 0,90.
- TC-10, filtragem de alertas falsos positivos: 0,68, 0,82 e 0,78.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Guardrails e dado pessoal no caminho

O Samsung Account autentica pessoas no mundo inteiro, então identificadores pessoais podem aparecer em logs e prompts. O sistema usa o Amazon Bedrock Guardrails para detectar as categorias configuradas de informação sensível na entrada do modelo, antes da inferência, e na saída, depois dela. Quando há detecção, a ação configurada anonimiza ou bloqueia o conteúdo, e o usuário recebe uma resposta sanitizada.

O Orchestrator é o ponto comum de inspeção, e a configuração centralizada mantém a mesma política à medida que o número de agentes cresce. A inferência dos agentes vem do Amazon Bedrock, que fornece os modelos Claude e os guardrails.

O registro de auditoria guarda a detecção sem reter o valor completo: fica o valor mascarado, com os três primeiros e os três últimos caracteres do que foi detectado, os 16 primeiros caracteres hexadecimais de um hash SHA-256 para correlação, e o trace ID. Assim dá para auditar e correlacionar eventos sem armazenar o dado pessoal inteiro.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Como funciona na prática

![Um alerta de custo no Aurora aciona o Orchestrator, as frentes rodam em paralelo e voltam](figuras/09-como-funciona-na-pratica.png)

_Um alerta de custo no Aurora aciona o Orchestrator, as frentes rodam em paralelo e voltam_

Exemplo: Um alerta de anomalia de custo no Amazon Aurora dispara a análise automaticamente. O Orchestrator aciona os Supervisors com base em palavras-chave do alerta. No FinOps, o cost-anomaly-agent localiza a janela do pico de custo e suas causas, e o ri-sp-manager confere o status da cobertura de RI/SP, os compromissos de reserva. No DB, o aurora-monitor examina métricas e padrões de consulta do Aurora. No Infra, o cloudtrail-analyzer olha deployments recentes e mudanças de configuração registrados no AWS CloudTrail.

As três frentes rodam em paralelo e voltam combinadas numa análise só, correlacionando evidência de custo, banco e infraestrutura. Entender a causa de um pico de custo exige exatamente esse cruzamento: volume de consultas, mudanças recentes e cobertura de recursos. Para o operador, o resultado é uma explicação consolidada logo de início, com cada domínio investigado pelo especialista que conhece aquele pedaço.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## A escala de autonomia e o scheduler

Modelos de linguagem são não determinísticos: respondem de forma diferente à mesma pergunta e ocasionalmente erram o julgamento. Mesmo depois de 10.000 respostas bem-sucedidas, uma ação incorreta pode causar um incidente grave em produção, e uma mudança errada pode ser difícil ou impossível de reverter. Por isso a equipe tratou a autonomia como progressão, com a confiança avaliada a cada transição, partindo de uma linha de base de operação só humana, o nível 0.

No nível 1, vários agentes analisam em conjunto e as pessoas decidem e executam. A análise foi a primeira área automatizada porque o trabalho de leitura carrega menos risco e consumia boa parte do tempo do time: buscar métricas e logs depois de um alerta, estreitar causas possíveis, conferir a saúde do sistema e preparar relatórios recorrentes. O nível 2 acrescenta planejamento e execução mediante aprovação humana. No desenho do modelo de maturidade, uma linha tracejada entre o nível 2 e o nível 3 marca a autoridade de execução direta do agente, ainda não alcançada; o nível 3 prevê execução direta de tarefas padronizadas de baixo risco com revisão posterior, e o nível 4, intervenção humana mínima. O sistema atual chegou aos níveis 1 e 2, e a autonomia plena é direção de longo prazo.

A execução passa por um scheduler separado. O agente não tem permissão direta de escrita: quando uma tarefa exige mudança, ele registra no scheduler o que deve rodar e como. Antes de executar, o scheduler pede aprovação, e um engenheiro revisa os comandos ou o código exatos. Só depois o scheduler executa exatamente o que foi revisado, e apenas trabalho revisado por gente chega à produção.

Separar quem propõe de quem executa cria uma fronteira clara e evita que o agente faça mudanças em produção com credencial própria. Para automatizar outra categoria de trabalho, a equipe acrescenta um procedimento validado às operações suportadas pelo scheduler, mantendo a mesma barreira de aprovação humana em vez de afrouxar as permissões dos agentes.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## O blackboard e os três modos de processamento

A execução aprovada usa o padrão blackboard, um espaço de tarefa compartilhado em que agentes e pessoas se alternam conforme o estado muda. No planejamento, o agente escreve o plano e o engenheiro revisa, com liberdade de redirecionar a abordagem antes de qualquer coisa mexer no sistema. A execução segue pelo caminho aprovado, e um engenheiro verifica o resultado antes de a tarefa ser fechada. O processo é assíncrono: cada participante consulta o estado e continua quando pode, sem ficar preso esperando o turno do outro.

Cada tarefa fica organizada por identificador, em tasks/task-id/, com seis artefatos: request.json (o pedido), plan.json (o plano do agente), plan_review.json (a revisão humana do plano), execution.json (a preparação da execução), exec_review.json (a revisão humana da execução) e result.json (o resultado). Como planos, comentários e resultados ficam associados à tarefa, outra pessoa entende o status e assume de onde parou. Um trabalho de 2025 sobre sistemas multiagente com arquitetura de blackboard, citado pela equipe, reporta desempenho competitivo com menor uso de tokens.

Nem toda tarefa pede a mesma sequência. Exigir plano completo de uma tarefa simples acrescenta demora, enquanto uma tarefa de alto risco pede preparação e revisão explícitas. A equipe definiu três tipos de processamento e escolhe as etapas conforme as características do trabalho:

- Plan only: o agente escreve só o plano e a pessoa executa. É o caminho do trabalho de alto risco, como migração de landing zone, mudança de schema e de parâmetros no banco e otimização de recursos.
- Execute only: a tarefa roda direto, sem plano, para procedimento padronizado e repetitivo, como mudanças de código Terraform, restart de serviço e concessão de permissão. Nesse tipo, o time registra que o agente é mais rápido que digitar comandos CLI à mão e comete menos erros.
- Plan + execute: o agente vai do plano até a execução, para trabalho recorrente e complexo mas padronizado, como upgrade de versão de cluster EKS, patch in-place e infraestrutura nova.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Skills que melhoram com o uso

Uma Skill é um documento Markdown que captura como um engenheiro de SRE executa uma tarefa recorrente: o procedimento, os critérios de decisão e a forma de reverter. Há um arquivo por tarefa, como keycloak-group-permission.md, rds-aurora-ddl-change.md e elasticache-inplace-patch.md. A estrutura cobre metadados de escopo e descrição, visão geral e repositório alvo, procedimentos por tipo de tarefa, regras de decisão com níveis de risco, guia de especificação da tarefa e o caminho de volta com precauções.

Os agentes de tarefa, task-planner, task-reviewer e task-executor, selecionam dinamicamente a Skill adequada: o planner escreve o plano com base nela, o reviewer revisa antes da aprovação humana e o executor segue o documento passo a passo. Acrescentar uma Skill traz uma tarefa nova ao fluxo de colaboração sem mudar os agentes por baixo.

O skill-calibrator fecha o ciclo de melhoria. Ele lê os artefatos acumulados no blackboard e o feedback do histórico, identifica lacunas nos planos e pedidos de correção repetidos, acrescenta pontos de revisão recorrentes, corrige passos desatualizados e cobre padrões de falha. Cada proposta vira um pull request, e uma pessoa revisa e aprova antes do merge. Repetindo esse ciclo de execução, coleta de artefatos e atualização revisada, o conhecimento operacional codificado no sistema melhora com o uso.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Memória de operação no AgentCore Memory

As Skills descrevem como fazer o trabalho; o AgentCore Memory guarda a experiência do que aconteceu. A equipe usa a memória de longo prazo sem construir banco de dados, schema ou pipeline de ingestão próprios. O Orchestrator é configurado com uma estratégia de extração semântica: quando a conversa é salva, o processo identifica fatos úteis e os consolida na memória, juntando os parecidos e mantendo tudo atualizado, em vez de guardar cada conversa como transcrição bruta.

A extração classifica o conteúdo em conhecimento de domínio (tarefas, incidentes, custo, infraestrutura), correções dos usuários e regras de operação. Recuperar esses fatos ajuda os agentes a seguir o jeito de operar da casa e a não repetir erros anteriores.

O prazo de 90 dias, definido em eventExpiryDuration, vale para os eventos de conversa de origem; os fatos extraídos na memória de longo prazo não se limitam a esse prazo. O bloco abaixo reproduz a configuração de extração semântica do Orchestrator publicada pela equipe, com o identificador do modelo abreviado; ele representa a configuração do time, não uma requisição de API completa e independente.

```
// Semantic extraction strategy configured for Orchestrator Memory
{
  "name": "sre_knowledge_extraction",
  "type": "SEMANTIC_OVERRIDE",
  "extraction": {
    "appendToPrompt": "Extract concise facts worth remembering from the conversation, including domain knowledge, user corrections, and operating rules. Do not extract facts from casual conversation.",
    "modelId": "us.anthropic.claude-..."
  }
}
// eventExpiryDuration: 90 days for the source conversation events.
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Quem ganha e quem perde

Quem opera o serviço ganha tempo. O trabalho de leitura, como buscar métricas e logs, estreitar causas, conferir saúde e montar relatórios, consumia boa parte do dia da equipe, e a investigação só manual não conseguia acompanhar de forma consistente a complexidade do ambiente. Com a hierarquia, o operador começa por uma explicação consolidada em vez de juntar evidência console por console. Nos procedimentos padronizados do tipo execute only, o time registra que o agente é mais rápido que digitar comandos CLI à mão e comete menos erros.

Perdem precisão as arquiteturas que concentram demais. Um agente único e forte foi a primeira opção considerada, mas os julgamentos dele ficaram menos precisos e o roteamento mais complicado à medida que ferramentas e domínios cresceram. Um agente restrito a um único domínio, por outro lado, perderia o contexto nas anomalias que cruzam áreas, como um pico de custo no Aurora que exige olhar consultas, deployments e cobertura de recursos ao mesmo tempo.

O controle da execução continua com as pessoas. Os agentes analisam e propõem; engenheiros aprovam planos e comandos exatos antes de qualquer escrita em produção. Essa fronteira existe porque uma ação incorreta pode afetar o serviço imediatamente, e a confiança para delegar mais autoridade cresce com evidência, degrau a degrau.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## O que ainda não se sabe

Cada número publicado tem um recorte, e respeitá-lo evita conclusões erradas ao aplicar o método em outro ambiente.

- As durações do traço, como os 15,0 segundos do pedido e os 11,5 do incident-analyzer, vêm de um traço de exemplo; elas mostram onde o tempo se concentra num pedido, não o desempenho típico do serviço.
- Os números do painel são de um único snapshot, de 20/06/2026; não medem ganho antes e depois da adoção.
- A avaliação do incident-analyzer tem quedas fortes em dois cenários: estouro de limiar de memória do Valkey (0,62 em Goal Success Rate, 0,58 em Helpfulness, 0,71 em Tool Accuracy) e filtragem de falsos positivos (0,68, 0,82, 0,78); o caso de pico de consultas lentas tem Helpfulness de 0,73. Respostas nesses cenários pedem revisão humana redobrada.
- A pontuação da avaliação vem de um LLM judge, e o gerenciamento dos casos, a detecção de mudança e a entrega dos resultados são partes do workflow de aplicação do time; replicar o fluxo exige montar essas peças.
- A autoridade de execução direta do agente, o nível 3, ainda não foi alcançada; o sistema atual opera nos níveis 1 e 2, com aprovação humana para escrita, e a autonomia plena é direção de longo prazo.
- O setting eventExpiryDuration de 90 dias controla a retenção dos eventos de conversa de origem; os fatos extraídos na memória de longo prazo não se limitam a esse prazo.
- Na configuração central do modelo, guardrail_redact_input=True substitui o texto de entrada quando o guardrail intervém, mas guardrail_redact_output=False não substitui a saída no histórico da conversa pela mensagem customizada; confira esse comportamento antes de copiar a configuração.
- Os trechos de código publicados são específicos da implementação do time: a configuração de repositório e ferramentas do skill-calibrator é interna, e o trecho de extração semântica não é uma requisição de API completa.
- Este é o primeiro post de uma série de duas partes; o uso no dia a dia, a mudança no trabalho operacional e os próximos passos rumo a mais autonomia ficam para a segunda parte.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## O que você pode fazer

O conselho da equipe para quem quer começar um caminho parecido é partir de um conjunto pequeno de investigações somente leitura, avaliar os resultados e ampliar a responsabilidade conforme a evidência sustenta. Os passos abaixo aplicam esse conselho ao seu próprio trabalho.

1. Liste as áreas que o seu trabalho de operação cruza e escreva o que cada uma precisa saber para responder sozinha; o resultado é um mapa de domínios, e uma pergunta que exige informação de três lugares marca onde entra o primeiro separador de área.
2. Escolha um conjunto pequeno de investigações somente leitura para começar, como buscar métricas e logs depois de um alerta ou conferir a saúde de um serviço; o resultado esperado é uma análise que você consegue verificar antes de qualquer ação.
3. Avalie o resultado de cada investigação, comparando com o que você checaria à mão, e amplie a responsabilidade dos agentes só conforme a evidência sustentar.
4. Mantenha qualquer escrita em produção sob aprovação humana: revise o plano e os comandos ou código exatos antes da execução, como no fluxo de scheduler da Samsung.
5. Abra o Amazon Bedrock AgentCore Developer Guide em docs.aws.amazon.com/bedrock-agentcore e a documentação do Strands Agents SDK em strandsagents.com para montar o ambiente do primeiro agente de leitura.

Fonte: <https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/>

## Glossário

- SRE: Engenharia de confiabilidade do serviço; o time que mantém um sistema disponível e saudável em produção.
- AIOps: Uso de IA para apoiar tarefas de operação de sistemas, como análise de alertas e de custos.
- Agente de IA: Programa que usa um modelo para decidir passos e chamar ferramentas em direção a um objetivo.
- LLM: Modelo de linguagem de grande porte, o tipo de modelo que gera e analisa texto; responde de forma não determinística.
- Orchestrator: Agente do topo que recebe o pedido, escolhe a área e consolida a resposta.
- Supervisor: Agente que coordena os especialistas de um domínio.
- Sub-agente: Especialista que executa uma parte do trabalho com as ferramentas do seu domínio.
- MicroVM: máquina virtual leve e isolada; aqui, o ambiente de cada sessão de agente.
- Token: Unidade de texto que o modelo processa; o consumo mede quanto texto entrou e saiu.
- Trace ID: Identificador que liga todos os registros de um mesmo pedido.
- Span: Registro de um trecho do pedido, com início, fim e quem chamou quem.
- Guardrail: Regra configurada que inspeciona entrada e saída do modelo para bloquear ou anonimizar conteúdo sensível.
- PII: Dado pessoal identificável, como identificadores de usuário que podem aparecer em log ou prompt.
- LLM judge: Modelo que pontua a resposta de outro agente segundo uma métrica.
- Failover: Troca para uma região ou recurso de reserva quando o principal falha.
- DR: Recuperação de desastre; o conjunto de procedimentos para restaurar o serviço após uma falha grave.
- Blackboard: Espaço de tarefa compartilhado onde agentes e pessoas registram plano, revisão e resultado.
- Skill: Documento Markdown com o procedimento de uma tarefa recorrente, incluindo critérios de decisão e forma de reverter.
- PR (pull request): Proposta de mudança num repositório, revisada por uma pessoa antes do merge.
- ARN: Nome de recurso da AWS que identifica um agente ou endpoint de forma única.

## Para onde ir depois

A equipe aponta dois documentos de partida. O Amazon Bedrock AgentCore Developer Guide fica na página central da documentação, docs.aws.amazon.com/bedrock-agentcore, que oferece o guia em HTML, PDF e Markdown; o PDF direto está em docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-dg.pdf. A documentação do Strands Agents SDK fica em strandsagents.com; o projeto descreve uma abordagem orientada a modelo para construir agentes de IA com poucas linhas de código, e o repositório da documentação está em github.com/strands-agents/docs.

Como primeiro exercício, escolha uma investigação somente leitura do mapa de domínios que você montou, rode e avalie o resultado antes de ampliar o escopo. A segunda parte da série da Samsung cobre o uso do sistema no dia a dia e a preparação para níveis mais altos de autonomia, um acompanhamento natural para quem quer ver a progressão continuar.

Fonte: <https://docs.aws.amazon.com/bedrock-agentcore/>

## Além do vídeo

- HALO (2025): Pesquisa citada como referência sobre hierarquia de três níveis com agentes de planejamento, desenho de papéis e inferência.
- LLM-based Multi-Agent Blackboard System for Information Discovery in Data Science (2025): descreve um agente central postando pedidos num quadro compartilhado para outros agentes atenderem.
- Benchmarking Multi-Agent LLM Architectures for Financial Document Processing (2026): compara padrões de orquestração, incluindo supervisor-trabalhador, em custo, precisão e escala em produção.
- ToolScope (2025): Estuda a seleção de ferramentas quando o agente vê apenas as ferramentas relevantes ao seu contexto.
- O repositório github.com/strands-agents/docs foi arquivado; o desenvolvimento da documentação mudou para o monorepo strands-agents/harness-sdk.
