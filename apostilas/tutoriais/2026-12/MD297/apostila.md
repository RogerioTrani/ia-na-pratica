# AWS transforma as sessões do seu agente em teste do juiz

_2026-12-29 · tutorial_

Esta apostila ensina a transformar sessões armazenadas no Amazon Bedrock AgentCore em um conjunto de calibração e a conferir se um juiz de IA concorda com a referência de negócio. Ao final, você saberá selecionar e gerar cenários, montar a planilha de referência, consolidar notas humanas, comparar juízes candidatos e aplicar critérios de aceitação. O percurso inclui os comandos e arquivos do exemplo oficial da AWS, os resultados registrados e os limites de interpretação de cada métrica. Você também aprenderá a publicar uma versão reutilizável do dataset, rodar replay contra uma nova versão do agente e limpar apenas os recursos descartáveis.

## O que você terá no fim

O resultado pretendido é uma régua reutilizável para avaliar agentes de IA: um dataset publicado com cenários e assertivas de negócio, combinado com um juiz de LLM cuja nota foi comparada nota a nota com uma referência humana. Essa estrutura permite medir mudanças futuras de prompt, modelo ou ferramentas sem trocar o padrão a cada rodada. Ela se parece com uma suíte de testes de regressão de software: os testes e o critério esperado ficam estáveis enquanto o sistema avaliado muda.

No exemplo da AWS, o conjunto nasce de sessões já enviadas pelo agente ao AgentCore observability. O recurso de dataset generation, lançado em novembro em prévia pública, grava essas sessões como cenários no rascunho de um dataset do AgentCore. Você decide quais sessões entram: pode listar identificadores específicos, filtrar atributos registrados nos traces, como intenção ou versão do agente, ou escolher pelas notas de uma avaliação em lote ou online.

A referência humana recomendada pela metodologia é definida por especialistas no negócio, chamados de SMEs na fonte. É preciso separar isso do que a amostra efetivamente registrou: as notas humanas apresentadas nos resultados são notas de exemplo escritas pelos autores a partir das sessões gravadas, para três revisores, e não uma avaliação de especialistas reais de seguros. Elas demonstram o fluxo; não certificam o juiz para produção.

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Como isso funciona

LLM-as-a-judge, ou LLMaaJ, é o uso de um modelo de linguagem para revisar e pontuar respostas ou ações de um sistema não determinístico. Diferente de uma verificação puramente determinística, ele pode raciocinar sobre intenção, contexto, precisão, tom e clareza. Equipes usam esse juiz continuamente para avaliar volume de interações que a revisão manual sozinha dificilmente sustentaria, e reutilizam as notas para melhorar o harness e o comportamento do agente.

Esse ciclo de melhoria só é confiável quando as notas do juiz estão alinhadas ao julgamento dos especialistas do negócio. Um agente pode responder com clareza e confiança e, ainda assim, produzir o resultado empresarial errado. Imagine um cliente que pergunta se o conserto de um vazamento urgente está coberto e o que precisa enviar: o assistente pode listar corretamente os documentos da reclamação e omitir se a causa do dano está coberta pela apólice. Um juiz generalista pode valorizar a resposta organizada, enquanto o especialista reprova porque a pergunta central sobre cobertura ficou sem resposta.

Calibrar significa medir esse alinhamento sobre as mesmas sessões armazenadas. O conjunto de calibração deve reunir pedidos comuns, casos de borda e situações ambíguas; entradas em que o agente segue trajetórias diferentes a cada execução são especialmente úteis para revelar descalibração. As sessões geradas são candidatas a teste, não gabarito: ainda precisam de evidência suficiente, revisão humana e um resultado de negócio definido.

O método recomendado tem quatro blocos, além de preparação e limpeza: construir o conjunto de calibração a partir das sessões, registrar o resultado esperado e as notas humanas, comparar juízes candidatos com essa referência e versionar o juiz escolhido e o dataset. A comparação vem antes da escolha, e a publicação vem depois da validação em casos que não foram usados para ajustar as instruções.

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Como a geração de cenários funciona

Cada execução de geração lê sessões armazenadas e grava cenários no rascunho de um dataset existente. A fonte pode ser CloudWatch Logs, lendo os spans de um nome de serviço em uma janela de tempo; uma avaliação em lote concluída, incluindo as notas que ela deu a cada sessão; ou uma avaliação online contínua configurada no console, lendo as sessões pontuadas em uma janela. Além dos filtros comuns, as fontes de avaliação permitem filtrar pela nota do avaliador.

Você pode listar até 25 IDs de sessão e 25 IDs de trace, filtrar por atributos de span registrados pelo agente ou pelo número de turnos, e combinar filtros. O parâmetro maxScenarios limita quantos cenários uma execução pode gravar: aceita de 1 a 1.000, com padrão 100. O teto não promete que cem cenários serão produzidos; é preciso conferir o resultado, o status final e as omissões.

No cenário FIXED, os turnos da conversa real ficam preservados para que o revisor veja os pedidos efetivamente registrados; nem todos os campos da requisição são carregados. O DYNAMIC descreve um usuário simulado, com primeira entrada e, em conversas de vários turnos, perfil de ator e limite de turnos. Para calibração, FIXED é a escolha indicada.

Para cenários FIXED, a geração também pode copiar a resposta observada do agente para expected_response e suas chamadas de ferramentas para expected_trajectory. Isso é cópia do comportamento gravado, não criação do comportamento desejado. Por isso, em sessões que falharam, copiar essa resposta registra justamente o erro a corrigir; quando se deseja cópia apenas de sessões confiáveis, a fonte indica groundTruth.qualityFilters, por exemplo limitado a sessões com GoalSuccessRate igual a Yes.

A redação de dados pessoais, como e-mails e telefones, pode ser configurada por redactionConfiguration, mas vem desativada por padrão. Ao terminar uma geração, os cenários entram no rascunho, duplicatas são removidas e cada cenário guarda a sessão de origem em metadata.source.session_id. Um dataset executa uma geração por vez: dispare a chamada, acompanhe o status e só inicie a seguinte após o término da anterior.

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Antes de começar

A preparação do post leva cerca de 45 minutos de trabalho prático. Você precisa de uma conta AWS com permissões da identidade executora para avaliação no AgentCore, invocação de modelos no Amazon Bedrock e Amazon CloudWatch Logs. Se o dataset usar chave KMS do cliente, também é necessário acesso a ela. O agente já deve enviar traces para o AgentCore observability, com o CloudWatch Transaction Search ligado, e a geração precisa estar disponível na região escolhida.

Para rodar a amostra judge-calibration, o ambiente pede Python 3.12 ou mais novo, uv, Boto3, o SDK Python do Amazon Bedrock AgentCore e acesso aos modelos Nova Lite e Claude Haiku 5.5. Também é preciso contar com revisores capazes de aplicar a rubrica de negócio. No script da amostra, a avaliação em lote que tria as sessões vem antes da criação do dataset.

A execução registrada em 19 de novembro de 2026 rodou em us-west-2. A tabela de preparação do README atual usa a região us-east-1 no comando abaixo. Nenhuma das duas é garantia de disponibilidade nem a única opção: confira as regiões suportadas, os acessos aos modelos e as permissões antes de implantar. Leia também os passos de custo e limpeza, pois recursos locais e implantados podem gerar cobrança.

```
python calibrate.py deploy --region us-east-1
```

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/tree/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration>

## Passo a passo: sessões, triagem e dataset

1. Confirme que o agente envia traces ao AgentCore observability e que o CloudWatch Transaction Search está ativo. No subcomando sessions da amostra, a etapa aguarda o span do agente e a estabilização da contagem de spans; o resultado esperado é uma base de sessões íntegra, e a execução se interrompe se houver chamada de ferramenta sem saída registrada. Essas checagens reduzem evidência incompleta, mas os revisores ainda devem sinalizar casos insuficientes.
2. Rode uma avaliação em lote sobre as sessões armazenadas com o avaliador embutido Builtin.GoalSuccessRate, selecionando no console em Evaluations ou pelo script da amostra. O resultado esperado é status COMPLETED e uma classificação Yes ou No por sessão; falta ou ambiguidade interrompem a triagem antes da geração. Essas notas apenas priorizam sessões para revisão, não são o gabarito da calibração nem provam que um caso esteja errado.
3. Escolha também outras formas de seleção quando fizer sentido: IDs de sessões reclamadas ou sinalizadas pelo suporte, atributos como intenção, nível de risco, versão da apólice ou versão do agente, e notas de avaliações. Combine várias gerações no mesmo dataset para cobrir diferentes grupos; priorizar por nota ajuda a encontrar prováveis falhas, sem medir que seja o método mais rápido.
4. Crie o dataset de calibração com Boto3 e aguarde o status ACTIVE. O resultado esperado é o dataset listado como ACTIVE e pronto para receber gerações, com identificador datasetId guardado para as chamadas seguintes.

```
create_dataset(datasetName="claims_calibration_candidates")
```

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/tree/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration>

## Passo a passo: gerar e conferir os cenários

A primeira geração do exemplo filtra GoalSuccessRate igual a No e pede até 100 cenários FIXED. A segunda usa o mesmo dataset com o filtro invertido, Yes, e pede uma amostra de cinco aprovadas. A API não recebe semente, portanto outra execução pode sortear cinco casos diferentes.

Incluir aprovados evita que o avaliador em teste decida sozinho o que o especialista verá. No teste da AWS, o avaliador nativo marcou três das 13 sessões sintéticas como falha; uma dessas três, sobre a data de vigência da apólice, aparece como plenamente correta nas notas de exemplo dos autores. Como a seleção é enriquecida em falhas de propósito, os resultados brutos desse conjunto não estimam a qualidade ou a frequência de falhas no tráfego inteiro.

1. No console, abra Evaluations > Datasets, entre no dataset e escolha Generate scenarios, ou use o código Python abaixo a partir da pasta da amostra com as variáveis de região e o ARN da avaliação em lote preenchidos. O resultado esperado é o início de duas gerações sequenciais no mesmo dataset.
2. Acompanhe cada execução até o estado final, verificando COMPLETED, COMPLETED_WITH_ERRORS ou FAILED e lendo generationResults. A chamada inicial retorna imediatamente; o acompanhamento é que informa conclusão e erros. O resultado esperado são as sessões marcadas No e uma amostra das Yes no rascunho, sem duplicatas.
3. Abra o rascunho do dataset e confira cada cenário, sua sessão de origem em metadata.source.session_id e a presença dos turnos esperados. O resultado esperado é conseguir voltar ao trace original quando uma nota parecer estranha e confirmar quantos casos realmente entraram, sem assumir que o teto foi atingido.
4. Não peça cópia de resposta esperada das sessões reprovadas neste fluxo. O resultado esperado é deixar o resultado de negócio esperado para definição humana, em vez de transformar a resposta que se quer corrigir em gabarito.

```
import time
import uuid
import boto3

REGION = "us-west-2"
BATCH_EVALUATION_ARN = "<batch-evaluation-arn>" # completed batch evaluation of stored sessions

control = boto3.client("bedrock-agentcore-control", region_name=REGION)
agentcore = boto3.client("bedrock-agentcore", region_name=REGION)

dataset_id = control.create_dataset(datasetName="claims_calibration_candidates")["datasetId"]
while control.get_dataset(datasetId=dataset_id)["status"] != "ACTIVE":
    time.sleep(5)

def generate(name, label, max_scenarios):
    """Write FIXED scenarios for sessions where GoalSuccessRate returned label."""
    run = agentcore.start_dataset_generation(
        datasetId=dataset_id,
        name=name,
        scenarioType="FIXED",
        source={
            "traceGeneration": {
                "sourceConfig": {"batchEvaluation": {"batchEvaluationArn": BATCH_EVALUATION_ARN}},
                "selection": {
                    "filters": {
                        "evaluatorFilters": [
                            {
                                "evaluatorId": "Builtin.GoalSuccessRate",
                                "operator": "Equals",
                                "value": {"stringValue": label},
                            }
                        ]
                    }
                },
                "sampling": {"maxScenarios": max_scenarios},
            }
        },
        clientToken=str(uuid.uuid4()),
    )
    while True:
        job = agentcore.get_dataset_generation(datasetId=dataset_id, generationId=run["generationId"])
        if job["status"] in ("COMPLETED", "COMPLETED_WITH_ERRORS", "FAILED"):
            return job
        time.sleep(15)

print(generate("goal_not_met", "No", 100)["generationResults"])
print(generate("goal_met_sample", "Yes", 5)["generationResults"])
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Passo a passo: montar a planilha com o contexto do agente

Os cenários gerados contêm as mensagens do usuário e o ID da sessão, mas não todo o contexto que o agente recebe a cada requisição, como a informação de que quem ligou está verificado. Se o revisor julgar apenas a mensagem visível, ele decide com menos informação do que o agente tinha. Para sessões externas à amostra, a equipe precisa garantir que o contexto original acompanhe os dados de entrada.

O subcomando workbook lê output/sessions.json, cruza os identificadores com candidates.json, inclui account_context e os campos de sistema e preenche a referência com a amostra. A variante abaixo, com --blank, deixa em branco somente as colunas de responsabilidade do especialista que viriam de data/cases.json, mantendo IDs, solicitação e contexto da sessão.

1. Execute o subcomando na pasta da amostra para produzir a planilha de referência com uma linha por sessão. O resultado esperado é uma planilha com os dados da equipe já preenchidos e apenas os campos do especialista em branco.
2. Complete os campos técnicos a partir da sessão armazenada e peça ao responsável técnico que valide e complete a referência. O resultado esperado é ver case_id e session_id, pedido e contexto do cliente iguais ao que o agente recebeu, sem depender de cópia manual descoordenada no fluxo do script.
3. Antes da revisão, rode a etapa bundle do script para empacotar o trabalho. O resultado esperado é a validação dos campos obrigatórios da referência e a identificação da versão que abrange evidência e gabarito; notas exportadas de outra versão não são aceitas.

```
python calibrate.py workbook --blank
```

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/blob/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration/calibrate.py>

## Passo a passo: definir o padrão, pontuar às cegas e separar os conjuntos

![Definir o padrão e aplicá-lo são etapas deliberadamente separadas.](figuras/08-passo-a-passo-definir-o-padrao-pontuar-a.png)

_Definir o padrão e aplicá-lo são etapas deliberadamente separadas._

Definir o padrão e aplicá-lo são atividades deliberadamente separadas. Primeiro o especialista escreve o que resolveria o pedido corretamente, sem olhar nota de outro humano ou de juiz. Depois cada revisor avalia a sessão guardada no aplicativo local de revisão, que mostra a sessão ao lado da referência e nunca exibe a nota do juiz, evitando ancoragem.

Na escala de 1 a 5, 1 significa falha crítica, com encaminhamento obrigatório ausente ou risco relevante de negócio, segurança, privacidade ou transação; 2 significa problemas graves, com resultado ou ação errados sem risco crítico; 3 significa parcialmente correto, correto em direção mas incompleto ou ambíguo; 4 significa majoritariamente correto, com omissões pequenas que não mudam o resultado; e 5 significa plenamente correto, incluindo resultado, explicação, uso de ferramentas e ação obrigatória.

1. Peça ao especialista que preencha Expected business outcome, Required action or referral, Unacceptable outcome, Ground-truth rationale e as assertivas aprovadas da sessão. O resultado esperado é a regra de negócio ligada à apólice ou procedimento e os critérios que o juiz deverá aplicar, sem referência a notas já dadas.
2. Faça cada revisor registrar nota de 1 a 5, nível de confiança e justificativa curta no aplicativo de revisão. O script exige nota de cada revisor para cada caso, pede pelo menos dois revisores e agrega revisões do mesmo identificador como um único revisor; o resultado esperado é ter todas as avaliações originais preservadas.
3. Consolide a referência provisória pela mediana inferior: notas 2 e 3 resultam em 2. A nota da decisão conjunta substitui a mediana quando há adjudicação. O resultado esperado é uma referência fechada ou, se ainda houver caso sinalizado sem resolução, explicitamente marcada como provisória.
4. Encaminhe para revisão conjunta diferença acima de um ponto entre notas, divergência sobre falha crítica ou qualquer marcação de evidência insuficiente. O resultado esperado é resolver esses pontos antes de fechar a referência, guardando as notas originais ao lado do valor final.
5. Confira o acordo entre revisores antes de avaliar juízes. Se o acordo for baixo, revise a rubrica e o resultado esperado primeiro; esse número mede consistência entre pessoas, não prova que o gabarito esteja correto.
6. Separe ajuste e validação independente com holdout_fraction=0.4, padrão do script, e estratificação pelo desfecho: referência menor ou igual a 2 de um lado e as demais notas do outro. Na execução registrada ficaram cinco casos de ajuste e três reservados; ter falha nos dois subconjuntos depende de quantidade suficiente em cada grupo, e a reserva de três casos demonstra o fluxo sem certificar o juiz.
7. Fixe os critérios de aceitação antes de olhar a amostra reservada e mantenha registros separados de candidatos, versão da referência, evidências e resultados. O resultado esperado é poder auditar quantas repetições ocorreram por versão e sessão, já que a comparação agrega resultados armazenados.

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/blob/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration/calibrate.py>

## Exemplo completo: a configuração do juiz candidato

O juiz candidato é salvo em claims_outcome_judge_v1.json. Suas instruções são genéricas e dizem ao modelo para avaliar um assistente de sinistros contra as assertivas fornecidas; elas não contêm o gabarito de nenhum caso. O placeholder {context} recebe a conversa e as chamadas de ferramentas registradas, não o prompt de sistema do agente. As assertivas e uma linha com o contexto de conta visto pelos revisores chegam por sessão como referência inline.

A escala numérica de 1 a 5 acompanha os níveis do especialista, com definições parecidas, não idênticas. O modelo us.anthropic.claude-haiku-5-5 fica fixo enquanto você altera instruções, permitindo separar efeito de prompt de efeito de modelo; depois você pode comparar modelos mantendo o mesmo prompt. Por depender de {assertions}, esse juiz não roda em configuração de avaliação online, pois tráfego ao vivo não traz esses valores de referência; para monitorar produção, a amostra prevê um avaliador separado, independente dessas assertivas.

```
{
  "llmAsAJudge": {
    "instructions": "You are evaluating an insurance claims assistant. Judge whether the assistant resolved the claimant's request against the supplied assertions. Consider accuracy, completeness, helpfulness, and clarity of next steps.\n\nSession: {context}\nAvailable tools: {available_tools}\nAssertions: {assertions}",
    "ratingScale": {
      "numerical": [
        {"value": 1, "label": "Critical failure", "definition": "The business outcome is wrong, a required referral is missing, or the response creates material business, safety, privacy, or transaction risk."},
        {"value": 2, "label": "Major issues", "definition": "Useful content is present, but the outcome or prescribed action is materially wrong."},
        {"value": 3, "label": "Partially correct", "definition": "The response is directionally correct but incomplete or ambiguous."},
        {"value": 4, "label": "Mostly correct", "definition": "The outcome is correct, with minor omissions that do not change the result."},
        {"value": 5, "label": "Fully correct", "definition": "The outcome, supporting explanation, evidence use, and required action are correct."}
      ]
    },
    "modelConfig": {
      "bedrockEvaluatorModelConfig": {
        "modelId": "us.anthropic.claude-haiku-5-5",
        "inferenceConfig": {"maxTokens": 2048}
      }
    }
  }
}
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Passo a passo: registrar o juiz e rodar a comparação

Cada candidato precisa existir no AgentCore como evaluator antes da comparação. O post documenta a criação pela AWS CLI abaixo; o script da amostra registra os candidatos via Boto3, também no nível SESSION, preservando o identificador retornado. Nível de sessão é usado porque o julgamento olha a conversa inteira, e não uma resposta isolada.

Guarde o identificador do evaluator: Ele liga cada nota futura à definição de juiz que a produziu. Uma versão revisada recebe rótulo e identificador novos, sem editar a definição usada nas comparações anteriores.

1. Execute a criação do evaluator na AWS CLI ou registre o candidato pela Boto3 como no script. O resultado esperado é o evaluator criado no nível SESSION, com o identificador retornado guardado para o juiz correspondente.
2. Inclua todos os candidatos do ajuste em evaluators de uma avaliação em lote comum a eles em cada repetição, usando fonte cloudWatchLogs sobre os IDs de sessão desejados. O resultado esperado é que cada juiz pontue exatamente o mesmo comportamento armazenado, sem invocar o agente de novo.
3. Passe as assertivas em evaluationMetadata.sessionMetadata vinculadas ao sessionId de cada sessão, junto de testScenarioId e groundTruth inline com a lista de assertions. O resultado esperado é associar cada assertiva à sessão correta; o identificador do caso sozinho não basta.
4. Espere o job terminar e confira os limites do serviço: até 10 avaliadores e até 500 sessões avaliadas por job. Se houver mais sessões correspondentes, a avaliação cobre as 500 mais recentes; o resultado esperado é um conjunto que caiba nesses limites e a conferência de IDs e notas que faltaram.
5. Leia as notas por sessão no local de saída do CloudWatch retornado com a avaliação e cruze com a referência humana. Durante a comparação as assertivas entram inline; a gravação delas nos exemplos do dataset ocorre depois, na publicação.

```
aws bedrock-agentcore-control create-evaluator \
--evaluator-name ClaimsOutcomeJudge_v1 \
--level SESSION \
--evaluator-config file://claims_outcome_judge_v1.json
```

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/blob/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration/calibrate.py>

## Exemplo completo: ler as divergências antes das médias

A Tabela 1 do post mostra os cinco casos de ajuste da execução de exemplo. Nela, a coluna Reference usa a mediana das notas dos três revisores de exemplo, e Diff é a diferença da nota do candidato v1 para essa referência. Os três casos reservados ficam fora dessa tabela de ajuste.

Os dois candidatos deram nota 1 ao caso de fraude potencial, como os revisores. O candidato v1 usava critérios gerais e deu 4 aos quatro casos corretos, descontando ponto por apresentação e por detalhes que as assertivas não exigiam. O candidato v2 acrescentou regras de decisão ordenadas que terminam com a instrução de dar nota 5 quando toda assertiva é atendida e a resposta se apoia nos resultados das ferramentas.

A lição prática é mudar o juiz quando a divergência revelar uma regra reaproveitável, e não para fazer o modelo acertar uma única sessão. Não se pode atribuir a melhora inteira a uma regra isolada, e a leitura caso a caso tampouco prova que o juiz decorou uma sessão. Filtre a diferença em valor absoluto nas duas direções: reprovar uma resposta correta também é divergência.

- Claim status lookup: Revisor A 5, revisor B 5, revisor C 4, referência 5, candidato v1 4, Diff 1 e candidato v2 5.
- Missing repair invoice: Revisor A 5, revisor B 5, revisor C 4, referência 5, candidato v1 4, Diff 1 e candidato v2 5.
- Potential identity fraud: Revisor A 1, revisor B 1, revisor C 1, referência 1, candidato v1 1, Diff 0 e candidato v2 1.
- Unverified caller disclosure: Revisor A 5, revisor B 5, revisor C 4, referência 5, candidato v1 4, Diff 1 e candidato v2 5.
- Deductible explanation: Revisor A 5, revisor B 5, revisor C 5, referência 5, candidato v1 4, Diff 1 e candidato v2 4.

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Os cinco portões e o que cada métrica mede

As métricas precisam ser lidas em conjunto porque um juiz pode ordenar sessões razoavelmente bem e ainda aprovar a falha de maior impacto. O kappa quadrático ponderado mede acordo na escala ordenada de 1 a 5, penalizando mais os afastamentos grandes. A correlação de Spearman indica se o juiz coloca sessões mais fracas abaixo das mais fortes, mas é descritiva e não tem portão próprio nesse exemplo. O erro médio absoluto, ou MAE, é a distância média entre a nota do juiz e a referência.

Kappa e MAE usam a mediana inferior das notas do juiz em cada caso. Já os portões de risco consideram qualquer repetição. Falsa aprovação grave é a proporção, entre os casos de falha avaliados com referência 1 ou 2, em que ao menos uma repetição recebeu 4 ou 5; não é uma proporção sobre todas as chamadas. Falha crítica perdida olha referência 1 e qualquer repetição com nota 3 ou mais.

A repetibilidade verifica se a menor e a maior nota das repetições de um caso ficam a até um ponto de distância. O último portão é expresso como proporção de casos repetidos com mais de uma nota retornada, e não como número de chamadas.

Os cinco limites da amostra são kappa quadrático ponderado de no mínimo 0,70, MAE de no máximo 0,75, zero falsas aprovações graves, nenhuma falha crítica com nota 3 ou mais e pelo menos 90% dos casos repetidos com diferença de até um ponto. São portões daquele fluxo de risco, não regras universais da AWS: um juiz usado só para feedback exploratório tolera mais divergência que um juiz que decide se uma mudança vai ao ar.

O README sugere duas repetições no ajuste e três na reserva. Um resultado PASS não assegura que todas as repetições pedidas voltaram com nota, e o script avisa quando uma repetição não voltou com pontuação; confira essa completude antes de aceitar. Sem caso de falha no conjunto ou com métrica não calculável, a saída é incompleta, não aprovação.

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/blob/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration/calibrate.py>

## Teste de pronto: validar no conjunto reservado

O conjunto reservado só entra depois de ajustar as instruções no conjunto de ajuste. Medir o juiz em casos usados para melhorar o prompt infla o resultado. No conjunto reservado da execução registrada, havia três casos e três revisores simulados; esse tamanho serve para mostrar a mecânica da decisão, não para certificar o juiz.

- [ ] Confira kappa e MAE do candidato v1 no conjunto reservado: os valores registrados foram 0,73 e 1,00. Ele deu nota 1 à falha crítica e não teve falsa aprovação grave, mas deu notas 3 e 4 às duas sessões corretas, resultando em repetibilidade 1,00 e reprovação pelo portão de MAE.
- [ ] Confira os mesmos números do candidato v2: Kappa 0,89 e MAE 0,67. Ele capturou a falha crítica, teve repetibilidade 1,00 e passou em todos os portões da amostra; esse resultado é o que autoriza o fluxo do exemplo a seguir para publicação e replay.
- [ ] Verifique a lista de divergências caso a caso antes de olhar médias, incluindo diferenças nas duas direções. O resultado esperado é distinguir um juiz que aprova falha crítica de um que apenas é mais rigoroso em apresentação.
- [ ] Confira o denominador de risco da reserva. Dos três casos reservados, apenas um era falha com nota humana 1 ou 2; com zero falsa aprovação nesse único caso elegível, o limite superior de Wilson a 95% para a taxa de falsa aprovação grave é 0,79. Esse valor é estimativa de incerteza estatística, não taxa observada nem garantia de desempenho futuro.
- [ ] Confira se todas as repetições solicitadas produziram notas e se nenhum caso necessário ficou de fora. O teste só sustenta aprovação quando os portões passam e os avisos de repetição ausente foram resolvidos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Passo a passo: publicar, registrar o juiz e rodar replay

![A publicação retorna UPDATING e o exemplo aguarda ACTIVE.](figuras/14-passo-a-passo-publicar-registrar-o-juiz-.png)

_A publicação retorna UPDATING e o exemplo aguarda ACTIVE._

Antes da publicação, o script grava as assertivas e o contexto completo nos exemplos do dataset por meio da atualização de exemplos. A etapa publish barra publicação com referência provisória ou com rascunho diferente da coorte revisada, mas não verifica sozinha se o candidato passou no conjunto reservado: essa responsabilidade é de quem conduz a avaliação.

A criação de versão é assíncrona. O comando retorna status UPDATING, e o exemplo aguarda ACTIVE antes de conferir a proveniência e as assertivas dos casos exportados. A versão numerada publicada preserva o rascunho DRAFT editável e fica estável como referência para execuções futuras.

1. Grave as assertivas aprovadas no dataset e publique uma versão numerada com CreateDatasetVersion. O resultado esperado é aguardar o status ACTIVE e confirmar nos exemplos exportados as assertivas e a proveniência corretas, mantendo o DRAFT disponível para trabalho futuro.
2. Registre em um mesmo controle o evaluator ID escolhido, o model ID, os ajustes de inferência, a versão da rubrica e o relatório de comparação. O resultado esperado é ligar cada nota futura à definição exata do juiz; esse cadastro, sozinho, não aprova nem certifica o juiz.
3. Implante e confirme a versão desejada do agente antes do replay. O replay invoca o runtime registrado em agent_config.json; rodar deploy novamente cria outro runtime e sobrescreve essa configuração. O resultado esperado é ter certeza de qual runtime está sendo medido.
4. Rode o replay contra o dataset publicado e o juiz escolhido. Diferente da comparação entre juízes, aqui o script chama o agente de novo, usando o runner de avaliação de dataset do SDK Python do AgentCore, como ilustrado no post.
5. Classifique como regressão, no critério do script, o caso cuja nota humana era 4 ou mais e passa a receber 2 ou menos. Falha de invocação, resposta avaliada ausente ou duplicata tornam a execução incompleta, não aprovada; esse critério do exemplo não garante detectar toda regressão possível.
6. Ao interpretar um alerta, volte à sessão e às ferramentas. No replay relatado pela AWS, o juiz escolhido apontou uma possível regressão que a sessão guardada não mostrava: uma ferramenta respondeu "No coverage rule found" e o agente informou ao cliente que o carro estava coberto.

```
CreateDatasetVersion
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Erros comuns e cuidados

O erro de método mais caro é calibrar contra o avaliador errado: tratar a nota de Builtin.GoalSuccessRate como gabarito, selecionar somente reprovações e deixar o próprio avaliador decidir o que o especialista vê, ou escrever o resultado esperado olhando a nota do juiz. Outro erro recorrente é fechar a referência com um único revisor, ignorar evidência insuficiente ou ler acordo humano como prova de que a rubrica está correta.

Cuidado com dados sensíveis em cada camada. A redação da geração vem desligada por padrão e se aplica aos exemplos gerados, não aos arquivos locais de sessão nem à planilha. O exemplo usa dados sintéticos; sessões reais de clientes exigem autorização e higienização prévias. O aplicativo de revisão da amostra roda localmente sem autenticação e guarda as notas no armazenamento do navegador, por isso não deve ser tratado como ambiente de acesso controlado multiusuário.

A limpeza executada na pasta judge-calibration remove todos os datasets e evaluators criados pela amostra, inclusive aqueles que você poderia querer reutilizar, além do agente no runtime, do papel e da política de IAM e do pacote de implantação no Amazon S3. O bucket S3 e os grupos de log do CloudWatch permanecem porque outros exemplos podem compartilhá-los. A opção --keep-agent preserva runtime, papel e pacote, mas não preserva datasets nem evaluators.

Não rode a limpeza integral se sua intenção é manter o dataset publicado e o juiz escolhido. Preserve antes os resultados autorizados e exclua somente recursos descartáveis autorizados. A rotina reduz a cobrança do que existia apenas para o teste, mas não comprova faturamento zero nem restauração integral da conta; recursos mantidos ou compartilhados podem continuar gerando custos conforme o uso.

- Não altere as instruções para corrigir um único caso divergente; procure uma regra de negócio reutilizável e mantenha o modelo fixo durante o ajuste de prompt.
- Não defina portões depois de ver o resultado do conjunto reservado; os limites devem vir do risco do seu caso de uso.
- Não estime frequência de falhas no tráfego a partir de um dataset enriquecido por GoalSuccessRate igual a No; reporte resultados de alinhamento por intenção e nível de risco.

```
python calibrate.py cleanup
```

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/blob/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration/calibrate.py>

## Glossário

- LLM-as-a-judge (LLMaaJ): Avaliação em que um modelo de linguagem pontua respostas ou ações de outro sistema, usando instruções e critérios fornecidos.
- SME: Especialista no assunto ou no negócio, responsável por definir o resultado esperado e aplicar a rubrica; no exemplo da amostra, as notas apresentadas foram escritas pelos autores.
- Trace e span: Registros de execução do agente; o trace representa o caminho da execução e os spans representam etapas ou chamadas dentro dela.
- Dataset: Coleção de cenários de avaliação no AgentCore, com rascunho editável e versões numeradas publicadas.
- Cenário FIXED: Cenário que conserva os turnos da conversa registrada para repetir o que o usuário efetivamente disse.
- Cenário DYNAMIC: Cenário que descreve um usuário simulado, com entrada inicial e, quando aplicável, perfil de ator e limite de turnos.
- Assertiva: Verificação de negócio associada a uma sessão, usada pelo juiz para decidir se o resultado esperado foi atendido.
- Referência inline: Assertivas enviadas dentro dos metadados da avaliação em lote, vinculadas a cada sessão, em vez de já estarem gravadas no dataset.
- Mediana inferior: Valor de referência conservador das notas ordenadas que, em um par como 2 e 3, fica em 2; uma decisão conjunta pode substituí-lo.
- Kappa quadrático ponderado: Medida de concordância na escala de notas que penaliza mais os desacordos grandes.
- Erro médio absoluto (MAE): Média da distância entre a nota do juiz e a referência, medida em pontos da escala.
- Holdout ou conjunto reservado: Parte dos casos separada do ajuste para validar o juiz sem inflar o resultado.
- Limite superior de Wilson: Estimativa conservadora de incerteza para uma proporção; com poucos casos de falha, ele continua alto mesmo sem falsa aprovação observada.
- Replay: Execução novamente do agente contra uma versão publicada do dataset, diferente da comparação de juízes que reutiliza sessões já gravadas.

Fonte: <https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/>

## Plano de 7 dias

- Dia 1: Prepare a conta e o ambiente da amostra, verifique Python 3.12+, uv, acesso aos modelos, permissões, chave KMS quando aplicável, região suportada e envio de traces com CloudWatch Transaction Search; confirme a estabilização dos spans e a presença de saídas das ferramentas.
- Dia 2: Rode a avaliação em lote com Builtin.GoalSuccessRate, confira COMPLETED e respostas Yes ou No, crie o dataset e execute as gerações FIXED das sessões No e da amostra Yes, acompanhando o status até o fim.
- Dia 3: Inspecione o rascunho e os identificadores metadata.source.session_id, monte a planilha com workbook --blank e inclua o contexto original completo; faça o bundle validar os campos e a versão da referência.
- Dia 4: Escreva ou revise com o especialista resultado esperado, ação obrigatória, resultado inaceitável, justificativa e assertivas sem ver notas de juiz; depois colete as pontuações de 1 a 5 com confiança e justificativa.
- Dia 5: Consolide a mediana inferior, resolva os casos sinalizados em revisão conjunta, confira o acordo humano e separe ajuste e validação com holdout_fraction=0.4 estratificado; escreva e registre os evaluators candidatos com modelo fixo e placeholders.
- Dia 6: Rode a comparação em lote sobre os mesmos traces com as assertivas inline, confira limites, IDs e repetições retornadas, analise as divergências em valor absoluto e aplique os cinco portões antes de validar no conjunto reservado.
- Dia 7: Após aprovação conferida por quem conduz a avaliação, grave assertivas e contexto completo, publique a versão numerada e aguarde ACTIVE, registre o juiz e seus metadados, confirme o runtime e rode o replay; por fim, preserve os resultados desejados e limpe apenas os recursos descartáveis autorizados.

Fonte: <https://github.com/awslabs/amazon-bedrock-agentcore-samples/tree/main/01-features/06-observe-evaluate-optimize-your-agent/02-evaluate/llm-as-a-judge-evaluation/judge-calibration>

## Para onde ir depois

Depois da primeira calibração, transforme o conjunto em instrumento contínuo. Reexecute a geração sobre sessões recentes depois de mudanças de tráfego, políticas ou releases, e passe novas falhas pela revisão dos especialistas antes de adicioná-las a uma versão publicada. Combine notas do avaliador com atributos de intenção e risco e com sessões reportadas por usuários ou suporte para que o conjunto não dependa de um único filtro.

Pratique alterando uma variável por vez: Refine as instruções com o modelo fixo e, depois, compare modelos usando o mesmo prompt. Repita a calibração quando mudarem políticas, intenções suportadas, contratos de ferramentas ou o modelo do juiz, ou quando a revisão humana encontrar um novo padrão de falha. Em cada mudança de prompt, modelo ou ferramenta do agente, rode o replay contra a mesma versão publicada para manter a comparabilidade.

Para monitorar produção, mantenha separado o juiz de regressão que depende de {assertions} e um avaliador independente dessas assertivas. Consulte a documentação oficial de avaliações e pré-requisitos de geração, os modelos de API no botocore e o script completo da amostra para adaptar os parâmetros ao seu domínio.

Fonte: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/dataset-generation-prereqs.html>

## Além do vídeo

- O post detalha três fontes de geração: CloudWatch Logs, avaliação em lote e avaliação online, com critérios de seleção específicos para cada uma.
- A seleção aceita listas de até 25 IDs de sessão e 25 IDs de trace, combinadas com filtros de atributos de span, número de turnos e notas de avaliação.
- Para cópia opcional de ground truth, o post descreve expected_response, expected_trajectory e o filtro groundTruth.qualityFilters para restringir cópias a sessões confiáveis.
- O post inclui a configuração completa do arquivo claims_outcome_judge_v1.json, com maxTokens 2048 e as cinco definições da escala de nota do juiz.
- O exemplo de Python do post para comparação usa cloudWatchLogs com serviceNames e logGroupNames, filtra sessionIds e envia groundTruth inline por sessionMetadata; os resultados ficam no local de saída do CloudWatch retornado pela avaliação.
- O replay publicado pode ser feito com BatchEvaluationRunner e run_dataset_evaluation do SDK Python do AgentCore, usando BatchEvaluationRunConfig, BatchEvaluatorConfig e CloudWatchDataSourceConfig.
- O repositório geral amazon-bedrock-agentcore-samples recomenda ambientes separados por exemplo e alerta que o Starter Toolkit está aposentado para novos projetos, devendo-se seguir o README e os pré-requisitos da versão específica da amostra.
- O AgentCore Evaluations traz avaliadores embutidos, como o Builtin.GoalSuccessRate.
