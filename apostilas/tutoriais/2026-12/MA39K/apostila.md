# A skill da AWS confere a nota do seu avaliador

_2026-12-28 · tutorial_

Uma skill da AWS pega o avaliador que você escreveu à mão, leva para o Amazon Bedrock AgentCore e imprime a diferença de nota métrica por métrica: acima de 0,1 de divergência, o script de validação encerra com erro. Esta apostila percorre o caminho inteiro, do ambiente ao uso contínuo do avaliador migrado, com os comandos de instalação e a chamada da skill prontos para copiar. Depois de ler, você sabe preparar o script local de avaliação, escolher casos que tornam a comparação confiável, ler o resultado de cada etapa (mapear, gerar, implantar, validar), abrir os arquivos de nota caso a caso e diagnosticar divergência acima do limite. Você também aprende a usar o ID do avaliador migrado nos três modos do AgentCore: sob demanda, em lote e no tráfego ao vivo, com amostragem de 10% das sessões. No percurso documentado pela AWS, a rubrica de política de reembolso divergiu 0,04 e as duas checagens determinísticas ficaram em 0,0, resultado válido para aquele conjunto de seis casos.

## O que você terá no fim

A skill migrating-evaluators-to-agentcore, distribuída no Agent Toolkit for AWS, leva o seu avaliador customizado para o Amazon Bedrock AgentCore: ele passa a rodar como avaliador gerenciado, e a prova de que continua escoreando como o seu script original vem impressa, métrica por métrica. A skill faz o mapeamento de cada métrica para um caminho de implantação, gera os handlers, empacota, publica e compara a nota nova com a nota do seu script. O critério é direto: se qualquer métrica divergir mais de 0,1, o script de validação encerra com erro.

Depois de ler esta apostila, você sabe preparar o seu script de avaliação, escolher os casos que tornam a comparação confiável, chamar a skill pelo nome, ler o que cada etapa entrega, abrir os arquivos de nota para conferir caso a caso e usar o ID do avaliador migrado na avaliação sob demanda, em lote e no tráfego ao vivo. Dá para montar a comparação como rotina antes de cada versão do agente.

No percurso documentado pela AWS, três métricas do DeepEval migraram com divergência de 0,04 na rubrica de política de reembolso e 0,0 nas duas checagens determinísticas. Esse número vale para o conjunto de seis casos daquele exemplo e não é garantia para qualquer avaliador: o que confirma a sua migração é a divergência impressa na sua validação.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Por que migrar um avaliador próprio dá trabalho

O Amazon Bedrock AgentCore Evaluations aceita quatro tipos de avaliador: os embutidos do catálogo, os de terceiros gerenciados a partir de bibliotecas open-source como o DeepEval, o julgamento personalizado por modelo de linguagem (LLM-as-a-Judge) e o avaliador de código próprio. Quando um avaliador embutido ou gerenciado já cobre o comportamento que você quer medir, o caminho mais curto é usá-lo direto. O problema é que o que torna um agente bom ou ruim muda muito de um caso de uso para outro: aplicações agênticas carregam conhecimento de domínio e práticas que uma métrica genérica não captura, e por isso muita equipe escreve o próprio avaliador. O AgentCore hospeda esses avaliadores como julgamento personalizado por LLM ou como código, e o SDK Python e a CLI do AgentCore fornecem as peças.

O que falta é a última milha entre o script que você já tem e essas peças, e ela se repete em quatro detalhes para cada avaliador. Escolher o tipo: um juiz de várias etapas forçado dentro de um prompt único sai com nota diferente. Acertar o formato de entrada: os avaliadores do AgentCore leem spans de sessão no formato OpenTelemetry, como os emitidos pela instrumentação do AWS Distro for OpenTelemetry, e contexto, resposta de referência e chamadas de ferramenta têm cada um o seu lugar, um campo fora do lugar muda a nota sem gerar erro. Empacotar o avaliador de código: uma função Lambda precisa da biblioteca e das dependências nas versões certas, com a assinatura de handler esperada.

O quarto detalhe é o que acontece sob pressão. Nos experimentos relatados pela AWS, quando a implantação falha várias vezes, agentes de programação aproximam avaliadores complexos por alternativas mais simples, do catálogo ou de prompt único, para economizar tempo e tokens, e descartam silenciosamente lógica que você precisa. Numa equipe madura, que acumula uma cauda longa de avaliadores, essa última milha pesa.

A skill cobre exatamente esse trecho trabalhando junto com o AgentCore Evaluations, e não no lugar dele: o AgentCore hospeda e executa os avaliadores, a skill leva os que você já tem para lá usando o Bedrock AgentCore Python SDK, o AgentCore CLI e ferramentas do Strands. E ela confere o próprio trabalho: toda migração termina com uma comparação por métrica contra as notas originais.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Como a skill decide cada caminho e em que ordem trabalha

A migração é um fluxo de quatro etapas, e a primeira decide onde cada avaliador vai viver no AgentCore. São três caminhos possíveis: um avaliador do catálogo interno, um julgamento personalizado por modelo de linguagem, ou código próprio rodando em Lambda. A skill mantém a lógica de cada avaliador, para que o migrado escore como o seu original e não como um avaliador de catálogo com nome parecido.

Cada biblioteca tem um jeito de atravessar, e é aí que mora o detalhe que o trabalho manual costuma errar.

- Map: Classifica os avaliadores nos três caminhos de implantação e alinha as chaves de métrica, para a comparação final falar das mesmas métricas do seu script.
- Strands Evals: Avaliadores com nome do Strands Evals viram os equivalentes do catálogo interno do AgentCore.
- Phoenix e OutputEvaluator: Classificadores do Arize Phoenix e rubricas do Strands OutputEvaluator viram avaliadores de julgamento personalizado por LLM, usando o seu prompt.
- DeepEval e RAGAS: As métricas rodam o código da própria biblioteca em um avaliador de código na Lambda, por meio do adaptador da biblioteca no Bedrock AgentCore Python SDK, com a sua configuração e o seu modelo de julgamento.
- Catálogo gerenciado: Se a métrica que você usa também existe gerenciada, o post cita Bias e TaskCompletion como exemplos, dá para usar direto a versão gerenciada, como ThirdParty.DeepEval.Bias.
- Quando faz sentido migrar: Quando você precisa do seu modelo de julgamento, da sua configuração ou da sua versão de biblioteca.
- Generate: Escreve um handler Lambda por métrica e monta um script cliente autossuficiente, que converte cada caso de teste em span de sessão OpenTelemetry e chama os avaliadores implantados.
- Deploy: Gera e executa um script de implantação que verifica dependências, publica as avaliadores de código na Lambda com o AgentCore CLI e faz um smoke test em cada um.
- Validate: Roda o script migrado contra o baseline e compara a média de cada métrica, encerrando com erro quando a divergência passa de 0,1.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Antes de começar: o que o ambiente precisa ter

A skill confere o ambiente no começo de cada migração e sugere correção para o que estiver faltando. As credenciais da AWS precisam estar disponíveis no ambiente onde o agente roda.

Fora do agente, dá para usar o toolkit direto do terminal pela AWS CLI, uma segunda porta de entrada ao lado do plugin instalado. O comando abaixo configura o toolkit; as conferências de ambiente em si são feitas pela skill no início da migração.

- Python 3.12 ou mais novo no ambiente.
- Node.js 20 ou mais novo.
- A ferramenta uv instalada (docs.astral.sh/uv), exigida como pré-requisito no Kiro e no fx.
- AgentCore CLI, a interface de linha de comando da plataforma de agentes.
- Um script de avaliação existente com um ou mais avaliadores customizados, escrito do zero ou sobre uma biblioteca de avaliação.
- Credenciais da AWS com permissão para criar avaliadores do AgentCore, funções Lambda, papéis IAM, pilhas do CloudFormation e objetos no S3, além de invocar inferência de modelo no Bedrock.
- A própria skill migrating-evaluators-to-agentcore instalada no agente de programação.
- Um ambiente de agente de programação como Kiro ou Claude Code.
- Familiaridade básica com avaliação de agentes de IA: casos de teste, gabarito (ground truth) e funções de pontuação.
- Credenciais configuradas localmente são necessárias para chamadas de API e execução de scripts, mas não para busca de documentação nem para descoberta de skills.

```
aws configure agent-toolkit
```

Fonte: <https://github.com/aws/agent-toolkit-for-aws>

## Instale a skill no seu agente

A skill sai no repositório oficial da AWS. O caminho é clonar o repositório e copiar a pasta da skill para o diretório de skills do projeto: .kiro/skills/ no Kiro e .claude/skills/ no Claude Code. Copie a pasta inteira, e não arquivos soltos, porque cada skill é um diretório com o arquivo de instruções e, quando houver, uma subpasta de referências que o agente lê do disco conforme a necessidade.

Os comandos abaixo são os da seção de instalação do anúncio oficial; troque o destino pela pasta de skills do seu agente.

1. Clone o repositório oficial do Agent Toolkit for AWS em uma pasta vazia do seu ambiente. Resultado esperado: a pasta agent-toolkit-for-aws aparece no diretório atual, com o caminho de skills dentro dela.
2. Copie a pasta da skill para o diretório de skills do projeto. Resultado esperado: a pasta da skill aparece dentro de .kiro/skills/ ou .claude/skills/, com o arquivo de instruções e as referências junto.
3. Confirme que as credenciais da AWS estão disponíveis no mesmo ambiente onde o agente roda. Resultado esperado: o agente consegue chamar APIs e executar scripts, o que a etapa de implantação exige.
4. Abra o agente no diretório do projeto e liste as skills carregadas. Resultado esperado: a skill aparece pronta para ser chamada por nome.

```
git clone https://github.com/aws/agent-toolkit-for-aws
cp -r agent-toolkit-for-aws/skills/specialized-skills/migrating-evaluators-to-agentcore .kiro/skills/ # or .claude/skills/ for Claude Code
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Instale pelo caminho de plugin e nos outros agentes

Existe uma rota de plugin, que empacota a configuração do AWS MCP Server e as skills do toolkit em uma instalação só. Para quem constrói agentes no Amazon Bedrock e no AgentCore, o plugin relevante é o aws-agents. No Claude Code, os plugins vêm do marketplace oficial da Anthropic, o claude-plugins-official, que já vem adicionado à instalação por padrão.

Quem usa Codex, Cursor, Devin e Kiro tem caminho próprio, e a rota de skills do repositório cobre os demais agentes: os plugins estão disponíveis hoje para Claude Code, Codex, Cursor e Devin, com o aws-core também como power do Kiro. Fora desses, a orientação do repositório é configurar o AWS MCP Server diretamente e instalar as skills a partir do próprio repositório.

- Claude Code: Instale o plugin aws-agents pelo marketplace oficial, o pacote que cobre a construção de agentes no Bedrock e no AgentCore.
- Codex: Adicione o repositório como marketplace de plugins pelo terminal e, na sessão do Codex, instale o plugin pela tela de plugins.
- Cursor: Importe o repositório como marketplace de equipe pela configuração de plugins, apontando para aws/agent-toolkit-for-aws, e instale o plugin pelo painel de Plugins.
- Devin: Instale o plugin a partir do repositório apontando para o diretório plugins/aws-core, o que exige login e faz o plugin carregar também em sessões na nuvem e no Devin Desktop; há opção de instalar só na máquina local.
- Kiro: O aws-core é publicado como power, instalável pela página de powers do Kiro ou pelo painel Powers, adicionando um power do GitHub que aponta para a pasta plugins/aws-core do repositório.
- O pacote maior do marketplace atende outros assuntos além de agentes; para este fluxo, o que importa é o aws-agents.

```
/plugin install aws-agents@claude-plugins-official
```

Fonte: <https://github.com/aws/agent-toolkit-for-aws>

## Passo a passo da migração

Com a skill no agente e o ambiente conferido, o fluxo é este. Cada etapa deixa um artefato para a seguinte: a nota de antes alimenta a validação, o mapeamento alimenta a geração, os IDs da implantação alimentam o script cliente. Pular a preparação do script local é o que transforma a comparação em opinião.

1. Rode o seu script de avaliação local e deixe as notas impressas. Resultado esperado: uma linha por caso com refund_policy_compliance, order_id_format e tool_correctness, guardada como a nota de antes.
2. Revise o conjunto de casos dentro do seu script: casos nítidos, pelo menos 5 por avaliador e cerca de 10 ou mais para métrica binária. Resultado esperado: o conjunto fica no seu script, sem casos criados pela skill.
3. Chame a skill pelo nome, como comando de barra, seguido do pedido que aponta o arquivo de avaliação e manda validar com os mesmos casos daquele arquivo. Resultado esperado: a skill assume o fluxo e o agente trabalha em quatro etapas.
4. Leia a etapa de mapeamento. Resultado esperado: cada métrica aparece com um caminho, catálogo interno, julgamento por modelo de linguagem ou código em Lambda, com as chaves de métrica alinhadas.
5. Leia os handlers e o script cliente gerados. Resultado esperado: um handler Lambda por métrica e o script baseline_evaluation_agentcore.py, com o conversor de spans embutido.
6. Rode a etapa de implantação. Resultado esperado: dependências verificadas, empacotação pelo AWS CDK, publicação das funções Lambda pelo AgentCore CLI e smoke test respondendo em cada avaliador.
7. Anote os IDs dos avaliadores implantados. Resultado esperado: os IDs ficam disponíveis para o script cliente usar na validação.
8. Rode a validação e leia a divergência por métrica. Resultado esperado: a diferença entre a nota nova e a do seu script original impressa métrica por métrica, sem erro de encerramento se tudo ficou dentro de 0,1.
9. Abra os arquivos de nota lado a lado. Resultado esperado: scores_before.json e scores_after.json com nota por caso e média, além de summary.json e evaluation_requests.jsonl.
10. Se alguma métrica passar de 0,1, aplique a correção indicada no script original ou na configuração e rode de novo. Resultado esperado: a skill nomeia o modo de falha e sugere o ajuste correspondente.
11. Registre o resultado da migração junto do código. Resultado esperado: os arquivos de nota ficam como prova da migração, não como resíduo de execução.
12. Use o avaliador migrado no AgentCore: O mesmo ID serve na avaliação sob demanda, em lote e na configuração online com amostragem de 10% das sessões. Resultado esperado: a configuração online ativa escoreando com o seu avaliador ao lado de um avaliador do catálogo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Prompt pronto para chamar a skill

O Kiro e o Claude Code carregam a skill automaticamente quando o pedido combina com a descrição dela. Se isso não acontecer, a saída é chamar pelo nome como comando de barra, seguido do pedido. O prompt abaixo é o do anúncio: troque apenas o nome do arquivo de avaliação pelo do seu, e mantenha a instrução de usar os mesmos casos daquele arquivo na validação, porque são eles que definem a régua da comparação.

Depois da chamada, o agente trabalha sozinho nas quatro etapas, e cada uma devolve um resultado que você confere antes de seguir.

```
/migrating-evaluators-to-agentcore Migrate the evaluators in baseline_evaluation.py to AgentCore. Use the test cases from the same file for validation.
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Exemplo completo: três métricas do DeepEval em seis casos

O exemplo do anúncio, o baseline_evaluation.py, aplica três métricas do DeepEval a seis casos de conversa única, nenhuma delas presente no catálogo gerenciado do DeepEval no AgentCore. A primeira é uma rubrica escrita pela equipe, o GEval chamado RefundPolicyCompliance, que decide se a resposta segue a política de reembolso: reembolso só para compra dos últimos 30 dias, nada de prometer fora dessa janela e jamais pedir o número completo do cartão. As outras duas são checagens determinísticas.

A segunda exige o padrão de pedido com seis dígitos, a linha copiada abaixo. A terceira, ToolCorrectnessMetric, confere se a busca do pedido foi chamada. As três rodam em cada caso e devolvem uma nota por métrica, o que gera a média que a validação vai comparar. O modelo que julga a rubrica fica em uma região específica, e essa escolha atravessa a migração junto.

Na etapa Map, as três caem no caminho de código: cada uma roda o código da própria biblioteca dentro de uma função Lambda, com a sua configuração e o seu modelo, e a rubrica da política de reembolso atravessa escrita do jeito que você fez, sem troca de critério. Na etapa Generate, nasce o script cliente com o conversor de spans. Na Validate, a saída imprime a divergência por métrica: 0,04 na política de reembolso e 0,0 nas duas checagens determinísticas.

Imagine que a sua equipe tem uma regra parecida, sobre prazos de garantia ou sobre limites de desconto: o formato é o mesmo, uma rubrica que só o seu time sabe escrever e que o catálogo padrão não conhece.

```
order_id_metric = PatternMatchMetric(pattern=r"ORD-\d{6}")
```

Fonte: <https://github.com/confident-ai/deepeval>

## Escolha casos nítidos e suficientes

A validação testa a migração, não o seu avaliador: a pergunta é se a nota ficou igual, e não se o avaliador julga bem casos difíceis. Por isso a qualidade dos casos importa mais que a quantidade de cenário. Um caso na fronteira entre aprovar e reprovar pode sair com duas notas diferentes em duas execuções do mesmo avaliador, porque o julgamento por modelo de linguagem não é determinístico nessa faixa, e a diferença aparece como divergência mesmo com a migração correta.

Nos testes relatados pela AWS, um avaliador de alucinação do Phoenix tratou como alucinação a resposta do agente a um pedido de hotel romântico em Paris, porque o agente descreveu os hotéis como românticos sem isso estar nos dados de referência. Na rodada seguinte, a mesma resposta saiu como factual. Um caso nítido, como a pergunta sobre hotéis em Nova York com café incluso, deu a mesma nota em todas as execuções.

O tamanho do conjunto também pesa, porque numa métrica binária um único caso que muda move a média na proporção de um sobre o total. Como o critério permite 0,1 de divergência, um caso que vira sozinho já reprova a validação quando o conjunto é pequeno.

- Com 2 casos, um caso que muda desloca a média em 0,5, cinco vezes o limite.
- Com 4 casos, o deslocamento é 0,25, ainda acima do limite.
- Com 5 casos, o deslocamento é 0,2, acima do limite de 0,1.
- Com 10 casos, o deslocamento é 0,1, exatamente o limite.
- Piso prático: 5 casos nítidos por avaliador e cerca de 10 ou mais para métrica binária, que é onde um único flip reprova a migração.
- Métricas com escala de vários pontos se movem em passos menores e toleram conjuntos menores que as binárias.
- Se o seu conjunto é pequeno demais para medir com confiabilidade, a skill devolve isso como achado e não acrescenta casos por você.
- Casos de fronteira continuam valendo, mas para testar o avaliador, não a migração.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## A nota de antes e a de depois, métrica por métrica

A etapa final roda o script migrado e compara as médias métrica por métrica, imprimindo a diferença entre a nota nova e a nota do seu script original. Os casos vêm do seu próprio script: a skill não acrescenta, reescreve nem descarta nenhum para a divergência parecer menor. Uma diferença pequena pode vir do julgamento do modelo de linguagem; uma diferença grande costuma indicar lógica que ficou pelo caminho, e o limite de 0,1 fica no meio desses dois mundos.

A validação grava os dois conjuntos de nota em disco, e abri-los lado a lado é o que mostra o efeito da migração caso a caso. Comparar só a média esconde o caso que virou.

Quando a divergência passa de 0,1, a skill investiga a causa antes de qualquer ajuste manual, e são três explicações possíveis: um bug estrutural no handler, um caminho de implantação errado ou variação genuína do modelo num caso limite. Bug de handler a skill corrige sozinha; divergência vinda de caso limite aparece como sugestão para você revisar. Cada falha vem nomeada no relatório, com o modo de falha e o ajuste sugerido, que se aplica no script original ou na configuração, e então se roda de novo.

- Scores_before.json: nota de cada caso e a média no seu script original.
- Scores_after.json: nota de cada caso e a média no avaliador migrado.
- Summary.json: os avaliadores de origem, os avaliadores do AgentCore em que eles viraram e a divergência por métrica.
- Evaluation_requests.jsonl: registro de cada pedido de avaliação enviado, o que permite reavaliar um caso sem refazer a migração.
- Cada número acima é a diferença de média de uma métrica entre as duas rodadas, comparado ao limite de 0,1; divergência pequena indica variação do julgamento, e acima de 0,1 são três causas: bug de handler, caminho de implantação errado ou variação do modelo em caso limite.

```
{ "refund_policy_compliance": 0.04, "order_id_format": 0.0, "tool_correctness": 0.0 }
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## O que a AWS mediu no próprio teste

![No benchmark interno da AWS, a skill manteve melhora média de cerca de 50%.](figuras/12-o-que-a-aws-mediu-no-proprio-teste.png)

_No benchmark interno da AWS, a skill manteve melhora média de cerca de 50%._

A AWS validou a skill em um benchmark interno, e os números ajudam a calibrar a expectativa antes de você apostar nessa rota. Eles medem a taxa de sucesso da migração conduzida por um agente de programação, e não a qualidade do seu avaliador nem o custo da sua conta.

A conclusão central é que o ganho vem da skill: a melhora média de cerca de 50% se manteve tanto com instruções detalhadas quanto com instruções curtas, e dominou a diferença entre os agentes testados.

- 47 tarefas de migração e 89 métricas customizadas distintas compõem o benchmark interno.
- As métricas vieram de quatro bibliotecas de avaliação, Strands Evals, Phoenix, DeepEval e RAGAS, além de avaliadores escritos sem nenhuma biblioteca.
- Os testes rodaram contra implementações de agente variadas, incluindo Strands, LangGraph, LlamaIndex, CrewAI, AutoGen e o SDK da Anthropic.
- A métrica alvo foi Session Success Rate (SSR): sucesso por avaliador dentro de uma sessão de agente de 1 hora ou menos, sem diferença significativa de nota antes e depois da migração.
- Com a skill, os agentes de programação ficaram 45% a 53% acima da linha de base sem skill em SSR absoluto, medido contra a mesma linha de base de cada agente.
- A migração bem-sucedida ficou cerca de 3 vezes mais barata com a skill, em média.
- No detalhe por agente, 3,7 vezes mais barata no Kiro e 3,3 vezes mais barata no Claude Code, porque a skill eleva a taxa de sucesso e reduz o custo por tentativa.
- O custo por sucesso foi calculado como custo por tentativa dividido pela SSR, num modelo de repetir até conseguir, que cobra também pelas tentativas que falham.
- O que não dá para concluir daí: Nada sobre a sua nota, o seu custo ou a sua taxa de sucesso, que dependem do seu conjunto de casos, das suas métricas e das suas permissões.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Use o avaliador migrado no dia a dia

O avaliador migrado é um avaliador comum do AgentCore: o ID dele serve em qualquer lugar onde o AgentCore Evaluations aceita um ID de avaliador, ou seja, na avaliação sob demanda, na avaliação em lote e na avaliação online do tráfego ao vivo. Para o tráfego ao vivo, o seu agente manda os rastros OpenTelemetry para o Amazon CloudWatch e o serviço lê os spans direto de lá, sem passar pelo conversor de spans do script.

O conversor gerado vira parte permanente do seu fluxo de avaliação: ele só é necessário quando você escore os seus próprios casos, que podem ser rodados quantas vezes quiser.

Um ponto que evita erro caro: O tráfego ao vivo não tem resposta de referência. Métricas que comparam com o esperado, como a de uso de ferramenta, que confere a lista de ferramentas chamadas contra a lista esperada, pertencem ao lote rodado sobre o seu conjunto de casos antes de cada versão.

- Coloque o ID migrado na configuração online ao lado de um avaliador do catálogo, no exemplo do anúncio o ID da política de reembolso junto de Builtin.Helpfulness, um ao lado do outro.
- Defina a amostragem da regra em 10% das sessões; o serviço amostra, escorea cada sessão com os dois avaliadores e devolve o resultado.
- Aponte a fonte de dados para o grupo de logs e o nome do serviço do seu agente no CloudWatch, e informe o papel de execução da avaliação.
- Rode o mesmo script cliente na esteira de integração contínua antes de cada release, sempre pelo mesmo conversor de spans, o que torna as rodadas comparáveis.
- Para um agente ao vivo, capture os spans uma vez no arquivo traces.json e reavalie sem rodar o agente de novo.
- Depende de pouco: O script cliente gerado usa apenas o pacote bedrock_agentcore e o seu framework de agente, o que facilita chamá-lo em qualquer ambiente.
- Rode primeiro os avaliadores que não precisam de Lambda, os do Strands Evals e do Phoenix, que caem em catálogo interno e julgamento por LLM: você valida o fluxo de ponta a ponta antes de mexer no empacotamento, e só depois passa para DeepEval, RAGAS e código totalmente customizado.

Fonte: <https://aws.amazon.com/bedrock/agentcore/>

## Teste de pronto

A conferência final é simples e responde uma única pergunta: a sua regra de negócio continua viva no serviço gerenciado. Rode o script migrado, leia a divergência de cada métrica e confirme que nenhuma passou de 0,1. Os casos são os mesmos do baseline e vêm do seu próprio script.

- [ ] O script migrado terminou sem erro de encerramento, o que significa que nenhuma métrica ultrapassou 0,1.
- [ ] A divergência aparece impressa métrica por métrica, com o mesmo nome de chave usado no script original.
- [ ] Abrindo scores_before.json e scores_after.json, cada caso tem nota nos dois arquivos e as médias batem com as notas impressas.
- [ ] O summary.json lista, para cada avaliador de origem, o avaliador do AgentCore em que ele virou.
- [ ] Cada smoke test respondeu durante a implantação, antes da validação de notas.
- [ ] Um caso de fronteira que troca de nota entre execuções aparece como sugestão de revisão da skill, e não como falha de migração: nesse caso o problema é o caso, e a solução é substituí-lo por um nítido.
- [ ] Rode o script antes de cada release e acompanhe a divergência: drift sinaliza mudança de versão do LLM ou defeito mascarado por cobertura insuficiente.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Erros comuns e cuidados

Os tropeços desta migração são conhecidos e quase todos aparecem na nota antes de aparecerem em produção. O padrão perigoso é o erro silencioso: um campo de span fora do lugar muda a nota sem gerar mensagem de erro, e uma versão errada de biblioteca derruba a função Lambda no primeiro chamado. A verificação de dependências da etapa de implantação é justamente o que pega a versão errada primeiro, e o conversor de spans gerado é o que evita span montado na mão.

Há também o caminho curto errado. Trocar a métrica por uma mais simples para passar no limite é o erro silencioso que a skill evita, mas que o agente pode cometer se você deixar: quando a implantação falha repetidas vezes, agentes aproximam avaliadores complexos por alternativas mais simples. Mexer à mão nos parâmetros de implantação ou escrever handler próprio foge do escopo da skill e costuma indicar que o agente, o rastro ou o avaliador original já têm defeito.

Revisão humana continua no circuito. Enquanto a skill faz o trabalho de engenharia, a responsabilidade de verificar que os avaliadores migrados produzem notas semanticamente corretas é sua: confira os handlers gerados, os prompts de julgamento por LLM e o script cliente antes de produção, e faça amostragem manual dos resultados em casos limite do seu domínio, porque é aí que mora o detalhe da sua política.

- Se aparecer a mensagem de plugin não encontrado ao instalar pelo marketplace do Claude Code, atualize o índice local e repita a instalação: o comando está abaixo.
- Credenciais ausentes ou sem permissão para Lambda, IAM, CloudFormation, S3 ou inferência no Bedrock: a skill verifica isso no começo da migração e sugere ajustes.
- As credenciais precisam estar disponíveis no ambiente onde o agente roda.
- Um avaliador multi-etapa forçado em prompt único sai com nota diferente: confira o caminho escolhido na etapa de mapeamento antes de implantar.
- Span montado na mão é fonte de campo fora do lugar; use o conversor gerado, que ninguém precisa alimentar à mão.
- Se a média de uma métrica passa de 0,1, não reduza a métrica nem troque o conjunto de casos para ela passar; aplique a correção no script original ou na configuração e rode de novo.
- Comparar só a média esconde o caso que virou; olhe nota por nota nos dois arquivos.
- Métrica que precisa de resposta de referência não funciona no tráfego ao vivo; rode em lote antes de cada versão.
- Monitore a divergência com o tempo: Deriva nos resultados indica troca de versão do modelo de julgamento ou defeito de migração mascarado por poucos casos.
- O conjunto de casos é seu: A skill não cria, reescreve nem descarta casos para a divergência parecer menor.
- Fato versus hipótese: A comparação por métrica confirma a migração para aquele conjunto de casos; dizer que o avaliador migrado é correto em todos os cenários do agente continua sendo hipótese até você cobri-los.

```
/plugin marketplace update claude-plugins-official
```

Fonte: <https://github.com/aws/agent-toolkit-for-aws>

## Glossário

- Skill: Pacote de instruções e material de referência que um agente de programação carrega sob demanda para executar uma tarefa específica.
- Agent Toolkit for AWS: Repositório oficial da AWS com servidores MCP, skills e plugins que dão aos agentes ferramentas, conhecimento e guardas para construir na nuvem AWS.
- AgentCore Evaluations: Capacidade do Amazon Bedrock AgentCore que hospeda e executa avaliadores, do catálogo interno aos de código próprio.
- Avaliador: Rotina que dá nota para a resposta de um agente segundo um critério, como seguir uma política de reembolso.
- LLM-as-a-Judge: Avaliação em que um modelo de linguagem recebe uma rubrica e devolve uma nota para cada resposta.
- Avaliador de código: Avaliação feita por código próprio, que no AgentCore roda dentro de uma função Lambda.
- Métrica binária: Nota que só admite aprovar ou reprovar, em que um caso que muda move a média em 1 dividido pelo número de casos.
- Divergência: Diferença entre a média de uma métrica no seu script original e no script migrado, medida no validador.
- Span OpenTelemetry: Trecho de rastreamento no formato OpenTelemetry; os avaliadores do AgentCore leem spans de sessão nesse formato.
- ADOT: AWS Distro for OpenTelemetry, a instrumentação que emite os spans que o serviço lê.
- Handler Lambda: A função que recebe o chamado dentro da AWS Lambda; a assinatura errada derruba o avaliador.
- AWS CDK: Ferramenta que descreve a infraestrutura em código e é usada na empacotação da implantação.
- Smoke test: Teste curto que confirma se cada avaliador implantado responde, antes da comparação de notas.
- SSR (Session Success Rate): Taxa de sucesso por avaliador dentro de uma sessão de agente de 1 hora ou menos.
- DeepEval: Framework open-source de avaliação de modelos de linguagem, com métricas que rodam localmente.
- Phoenix: Plataforma open-source da Arize para rastrear, avaliar e melhorar agentes.
- Strands Evals: Conjunto de avaliadores com nome que mapeia para os equivalentes do catálogo interno do AgentCore.
- RAGAS: Biblioteca de métricas de avaliação para pipelines de recuperação e geração.
- Uv: ferramenta de gerenciamento de pacotes e ambientes Python, citada como pré-requisito do toolkit.
- Marketplace de plugins: Índice de onde o agente busca e instala plugins, como o claude-plugins-official no Claude Code.

Fonte: <https://github.com/aws/agent-toolkit-for-aws>

## Plano de 7 dias

A sequência abaixo só reparte em dias os passos do fluxo, começando pelo mais barato de validar. O objetivo é chegar ao sétimo dia com a comparação rodando antes de cada versão, em vez de uma migração孤立在 um sábado.

- Dia 1: Rode o seu script de avaliação local de ponta a ponta e guarde a saída com as notas; sem essa base não há comparação possível.
- Dia 2: Revise os casos do script, troque cada caso de fronteira por um nítido e ajuste o conjunto para pelo menos 5 por avaliador, cerca de 10 ou mais para métrica binária.
- Dia 3: Confira Python 3.12+, Node.js 20+, uv, AgentCore CLI e as permissões da AWS, e instale a skill no diretório de skills do projeto.
- Dia 4: Chame a skill pelo nome com o pedido apontando o arquivo de avaliação e leia o mapeamento, confirmando o caminho de cada métrica.
- Dia 5: Leia os handlers gerados, os prompts de julgamento por LLM e o script cliente antes de qualquer implantação em produção.
- Dia 6: Rode a implantação com o smoke test de cada avaliador, anote os IDs e execute a validação, lendo a divergência métrica por métrica contra o limite de 0,1.
- Dia 7: Abra os arquivos de nota e deixe a comparação montada para o uso contínuo, com o ID migrado na avaliação em lote antes de cada release e na configuração online com amostragem de 10%.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/>

## Para onde ir depois

O próximo movimento é escolher um script de avaliação que ninguém mexe há meses, migrar um avaliador dele e colocar a comparação para rodar antes de cada versão. O critério de 0,1 funciona como um contrato pequeno entre o seu script e o serviço: ou a nota se mantém, ou algo aparece no seu colo antes do usuário.

Depois disso, a exploração segue pela documentação da skill, pelo serviço que hospeda os avaliadores e pelo SDK e a CLI que a skill usa por baixo.

- Para configuração, o guia do usuário (docs.aws.amazon.com/agent-toolkit/latest/userguide/); para opções e solução de problemas, a documentação da skill.
- Explore o Amazon Bedrock AgentCore, o serviço gerenciado que hospeda os avaliadores migrados, em aws.amazon.com/bedrock/agentcore/.
- Estude o Bedrock AgentCore Python SDK e o AgentCore CLI para customização além do que a skill gera.
- Consulte a biblioteca de métricas do DeepEval, em github.com/confident-ai/deepeval, e a plataforma do Arize Phoenix, em github.com/Arize-ai/phoenix, para as métricas que caem no caminho de código e no de julgamento por LLM.
- Veja o formato dos spans no site do OpenTelemetry, em opentelemetry.io, e o AWS CDK, em github.com/aws/aws-cdk, usados na empacotação.
- Pratique com o caminho mais curto: Migre primeiro um avaliador do Strands Evals ou do Phoenix, que não exige função Lambda, e valide o fluxo inteiro antes de atacar DeepEval, RAGAS e código próprio.
- Abra uma issue no repositório aws/agent-toolkit-for-aws para perguntas e retorno sobre a skill.

Fonte: <https://github.com/aws/agent-toolkit-for-aws>

## Além do vídeo

- O AWS MCP Server, empacotado nos plugins do toolkit, dá cobertura completa das APIs da AWS: interação com qualquer um dos mais de 300 serviços por um único endpoint autenticado, execução de scripts Python em ambiente isolado e busca de documentação em tempo real sem autenticação.
- O Agent Toolkit for AWS é apresentado como sucessor dos MCP servers, skills e plugins que a AWS começou a lançar em 2025 pelo AWS Labs; as ferramentas do AWS Labs continuam funcionando e aceitando contribuições, e o melhor delas será transferido ao toolkit ao longo do tempo.
- As três diferenças que o repositório afirma sobre as ferramentas do AWS Labs: chaves de condição do IAM que distinguem ação de agente de ação humana, permitindo política que só admite leitura pelo MCP server mesmo quando o papel do usuário pode escrever; métricas no CloudWatch e registro de auditoria no CloudTrail para cada requisição; e skills aprovadas em avaliações de ponta a ponta.
- O repositório aws/agent-toolkit-for-aws está marcado como GA e é licenciado Apache-2.0.
- Os plugins do mesmo repositório cobrem outras áreas além de agentes: aws-core, aws-data-analytics, aws-agents-for-devsecops, aws-continuum e aws-startup-advisor.
- No fx, servidor MCP e skills são partes independentes: as skills não exigem o MCP server, o MCP server não serve skills instaladas localmente, e se a sessão já estiver aberta quando o arquivo de configuração muda é preciso recarregar os servidores MCP.
- O Kiro reporta custo em créditos e o Claude Code reporta em tokens de saída, por isso as medições de custo da skill foram mostradas em relação à linha de base de cada agente, e não em uma unidade comum.
- As medições de generalização cobriram quatro condições cruzadas: avaliadores vistos e não vistos, contra agentes vistos e não vistos.
- A skill consegue acrescentar instrumentação OpenTelemetry a um agente que ainda não tem nenhuma.
- A AWS descreve a migração típica como uma sessão de agente de programação por migração.
- O README do Agent Toolkit no GitHub aponta um guia específico de integração com a AWS CLI para uso pelo terminal.
