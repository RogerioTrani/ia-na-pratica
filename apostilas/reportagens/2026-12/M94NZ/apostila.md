# O MLflow chama o Claude Code para instalar o rastreio

_2026-12-29 · reportagem_

Esta apostila ensina a usar o MLflow para dar visibilidade às chamadas de uma aplicação de IA e, a partir dessa base, configurar avaliação, versionamento de prompts e governança de acesso aos modelos. Você vai entender o que o assistente oficial de configuração faz, quando o caminho manual é mais adequado e quais verificações separam um teste funcional de uma adoção pronta para produção. Também vai aprender a interpretar o que aparece no painel, sem confundir rastreio com avaliação automática de qualidade ou com garantia de segurança e controle de custos. Ao final, terá um roteiro prático para experimentar a plataforma em um projeto de teste, revisar as alterações e confirmar que os registros são úteis e seguros.

## Como usar esta lista

O MLflow é uma plataforma de código aberto, licenciada sob Apache-2.0 e mantida pela organização MLflow, para engenharia de IA com agentes, modelos de linguagem e modelos de machine learning. Seu papel é ajudar times a investigar, avaliar, monitorar e otimizar aplicações, reunindo rastreio, avaliação, gerenciamento e otimização de prompts e um gateway de IA. Recursos de controle de acesso e custos fazem parte do conjunto, mas dependem de configuração; sua presença na plataforma não garante, por si só, segurança ou economia.

O público diretamente atendido são times que constroem aplicações que usam modelos de linguagem para executar tarefas e, quando configuradas, chamar ferramentas. Em um agente que consulta sistemas, escolhe operações ou executa várias etapas, olhar apenas a resposta final esconde o caminho percorrido. O rastreio registra as operações instrumentadas para tornar esse caminho observável; avaliação e monitoramento usam essa base para examinar qualidade e comportamento ao longo do tempo.

Os itens a seguir organizam as capacidades e os pontos de entrada do MLflow. Eles se encaixam, mas resolvem problemas diferentes: o assistente e o caminho manual ligam o rastreio; Observability apresenta os traces; Evaluation produz avaliações; Prompts & Optimization trata do ciclo de vida dos textos enviados aos modelos; AI Gateway centraliza políticas de acesso e roteamento; Model Training cobre o ciclo de modelos de machine learning.

A adoção do projeto é grande, mas os números precisam ser lidos com a atribuição correta. O README afirma mais de 60 milhões de downloads mensais e uso por milhares de organizações; são alegações do próprio projeto, não uma medição independente nem uma contagem de usuários únicos. A página do repositório no GitHub exibia cerca de 30,5 mil estrelas em 26 de dezembro de 2026. Esses indicadores mostram alcance e interesse, mas não demonstram que o MLflow será a melhor escolha para um requisito específico.

Fonte: <https://github.com/mlflow/mlflow>

## Por onde começar

O caminho mais curto para experimentar é o assistente de configuração, mas ele deve ser usado primeiro em um projeto de teste ou em homologação, com dados sintéticos e autorização. Evite começar diretamente em produção: o assistente chama um agente que altera arquivos, e a segurança desse trabalho depende da revisão do código e do comportamento da aplicação.

1. Escolha uma branch ou cópia de teste do repositório Git, sem alterações pendentes, para que as mudanças do assistente possam ser separadas do seu trabalho e revisadas com segurança.
2. Confira o script oficial em https://mlflow.org/wizard/setup.sh e as dependências do ambiente antes de executá-lo; baixar e rodar um script remoto exige confiança no conteúdo e nas permissões concedidas.
3. Verifique se Claude Code, Codex ou OpenCode está acessível como executável no ambiente do terminal. O agente não precisa estar instalado dentro da pasta do projeto, mas precisa poder ser encontrado quando o assistente o invocar.
4. No terminal, dentro do repositório Git do projeto, execute o comando mostrado abaixo. O resultado esperado é a abertura do assistente de configuração, não a conclusão automática de instalação, validação e publicação.
5. Escolha o destino e acompanhe a execução do agente, inclusive o diff, isto é, o conjunto das linhas adicionadas, removidas e modificadas. Só considere concluído quando houver traces representativos no destino e sem sinais de segredo ou dado sensível nos registros.

```
curl -LsSf https://mlflow.org/wizard/setup.sh | sh
```

Fonte: <https://mlflow.org/wizard/setup.sh>

## MLflow setup wizard

O assistente de configuração é um script publicado pelo MLflow que roda no terminal do projeto. Ele guia a conexão a um servidor MLflow ou workspace Databricks. Depois abre o seu agente de programação para adicionar rastreio à aplicação. Por isso, não é uma instalação exclusiva do Claude Code nem uma substituição automática da revisão humana.

A orientação oficial é executar o assistente no repositório Git do projeto, com Claude Code, Codex ou OpenCode instalado. Essa recomendação vale para o caminho assistido; Git e agente não são requisitos absolutos para usar rastreio, pois existe configuração manual.

Antes de executar, confira no próprio script o que ele faz e quais dados envia. Os traces da aplicação são os registros de execução do seu app e seguem para o destino de rastreio escolhido. O pedido de modificação do código continua sujeito às permissões e à revisão do usuário.

- Tecnologia: Script shell publicado em mlflow.org, integração com Git e invocação de Claude Code, Codex ou OpenCode.
- Como começar: Trabalhe em uma cópia ou branch sem alterações pendentes, confira o script e execute o comando da seção "Por onde começar" no terminal do projeto.

Fonte: <https://github.com/mlflow/mlflow>

## O destino e a conexão

O assistente guia a conexão com um servidor MLflow ou um workspace do Databricks. Essa escolha determina para onde os registros da aplicação serão enviados e onde você os consultará. Não é apenas uma preferência visual: envolve autenticação, disponibilidade do servidor, armazenamento e controle de acesso aos dados registrados.

O assistente guia a conexão com um servidor MLflow ou um workspace do Databricks e depois aciona o agente de código para adicionar o rastreio ao app. A instrumentação persistente e a configuração da aplicação dependem da execução realizada pelo agente.

No passo a passo manual, o servidor MLflow é iniciado com `uvx mlflow server`. Se nenhum trace chega, confira se o servidor já foi iniciado e se responde no endereço configurado. A espera por um registro nem sempre é travamento: pode indicar que o servidor ainda não está no ar.

- Tecnologia: Conexão com Databricks ou servidor MLflow, incluindo implantação local do servidor de código aberto.
- Como começar: Decida antes da execução se quer usar infraestrutura existente ou um servidor local de teste e confira autenticação, experimento e endereço do servidor.

Fonte: <https://mlflow.org/wizard/setup.sh>

## O que o agente escreve e o que você valida

O assistente aciona o agente de código para adicionar rastreio à sua aplicação. Ele trabalha sobre o código do projeto, e a conferência do que foi instrumentado continua sendo sua: vale verificar se as etapas relevantes do fluxo apareceram nos traces.

Depois da instrumentação, execute uma entrada representativa, confirme o trace no destino e revise spans, tokens e custo quando disponíveis, duplicatas e proteção das credenciais. Contagem de tokens e custo podem não estar presentes em todas as chamadas; sua ausência não deve ser preenchida por suposição.

Exemplo: Imagine uma aplicação que recebe uma pergunta, consulta documentos e chama um modelo. Uma validação útil não se limita a ver uma linha nova no painel. Ela confere se a entrada usada no teste produziu um trace ligado ao experimento correto, se as etapas esperadas aparecem como spans, se não houve registro duplicado da mesma operação e se as credenciais continuam fora do código versionado. A avaliação de qualidade não é instalada automaticamente nesse passo.

- Tecnologia: Traces enviados a um destino MLflow.
- Como começar: Forneça ou execute uma entrada representativa em ambiente de teste e revise o código produzido antes de aceitar a alteração.
- Valide os spans, os tokens e o custo quando houver dados disponíveis, além da ausência de duplicatas e da proteção das credenciais.

Fonte: <https://mlflow.org/wizard/setup.sh>

## Get Started in 3 Simple Steps

![O caminho manual do README tem três partes: iniciar o servidor, ativar o logging e executa](figuras/06-get-started-in-3-simple-steps.png)

_O caminho manual do README tem três partes: iniciar o servidor, ativar o logging e executa_

O caminho manual do README é útil quando você quer controlar cada configuração, não dispõe de um agente compatível ou prefere entender exatamente o que entra no projeto. A sequência tem três partes: iniciar o servidor MLflow, ativar o logging no código e executar a aplicação. O exemplo usa integração com a OpenAI e não representa uma configuração universal para qualquer provedor ou ambiente de produção.

Para o comando uvx mlflow server, o pré-requisito é ter uv instalado, pois ele também fornece o comando uvx, que invoca ferramentas Python sem exigir sua instalação prévia no projeto. A documentação de quickstart também descreve ambiente Python 3.11+ para a instalação via pip e oferece alternativas com pip e Docker; independentemente da variante, é necessário um ambiente Python com bibliotecas compatíveis.

1. Inicie o servidor com o comando abaixo e mantenha-o rodando. O resultado esperado é uma interface local acessível na porta 5000, salvo configuração diferente.
2. No código da aplicação, antes de criar a OpenAI client, configure o endereço de rastreio e ative mlflow.openai.autolog(), como mostrado na seção "Enable Logging". O resultado esperado é que as chamadas cobertas por essa integração sejam registradas no destino configurado.
3. Forneça as credenciais do provedor de modelo de forma segura, sem gravá-las no repositório, e execute o código da aplicação. O resultado esperado é uma execução normal do programa, com traces gerados pelas operações instrumentadas.
4. Abra a interface do MLflow em http://localhost:5000 e confira traces e métricas. Se você configurou outra porta ou outro destino, use o endereço correspondente.
5. Crie ou selecione o experimento adequado na interface: a documentação recomenda um experimento para cada aplicação LLM ou agente. O resultado esperado é encontrar os registros no experimento correto, e não misturados com os de outro projeto.

```
uvx mlflow server
```

Fonte: <https://mlflow.org/docs/latest/genai/tracing/quickstart/>

## Enable Logging

Estas três linhas importam o MLflow, apontam o servidor de rastreio e ligam o registro automático da integração OpenAI. No exemplo do README, mlflow.openai.autolog() é ativado antes das chamadas ao modelo, ainda antes de o código do app rodar.

O endereço http://localhost:5000 significa que o servidor está na própria máquina e na porta 5000. Se o servidor for remoto, estiver atrás de outra configuração ou usar outra porta, o endereço precisa corresponder ao destino real. As credenciais do provedor são necessárias para a aplicação chamar o modelo, mas devem ser fornecidas por mecanismo seguro e nunca embutidas nesse trecho ou salvas no repositório.

- Tecnologia: Python SDK do MLflow e integração de autologging para OpenAI.
- Como começar: Coloque a configuração no ponto de inicialização, antes das chamadas ao modelo, e confirme que o servidor já está em execução.

```
import mlflow

mlflow.set_tracking_uri("http://localhost:5000")
mlflow.openai.autolog()
```

Fonte: <https://github.com/mlflow/mlflow>

## Run Your Code

O exemplo mínimo do README cria um cliente da OpenAI e faz uma chamada simples usando o modelo gpt-5.4-mini e a entrada "Hello!". Seu propósito é gerar uma execução real e observável sem introduzir a complexidade de um agente. Depois dessa chamada, os traces e as métricas correspondentes podem ser explorados na interface do MLflow.

Exemplo: Se o programa termina normalmente, mas nenhum trace aparece, não conclua de imediato que o MLflow está quebrado. Verifique em ordem se o servidor está rodando, se set_tracking_uri aponta para o servidor que você está abrindo, se autolog foi executado antes da chamada ao modelo e se você consulta o experimento certo. Uma porta diferente na configuração ou a abertura de outro servidor local produz exatamente o sintoma de "código funcionou, painel vazio".

- Tecnologia: Biblioteca openai em Python e integração mlflow.openai.autolog().
- Como começar: Execute este trecho somente com credenciais configuradas com segurança e depois abra a interface do MLflow para localizar a execução.

```
from openai import OpenAI

client = OpenAI()
client.responses.create(
    model="gpt-5.4-mini",
    input="Hello!",
)
```

Fonte: <https://github.com/mlflow/mlflow>

## Observability

Observability é a camada de rastreio que captura traces completos das aplicações e agentes instrumentados. Cada chamada ou operação coberta pela configuração aparece no painel com os dados disponíveis, incluindo latência, uso de tokens e operações instrumentadas. Latência permite localizar etapas lentas; os spans permitem entender a sequência de execução; tokens ajudam a discutir consumo, quando são reportados.

A base é OpenTelemetry, um padrão aberto e interoperável de rastreamento. Isso facilita integrar instrumentação produzida por diferentes tecnologias e receber traces de outras linguagens pelo endpoint de traces do MLflow. Mas interoperabilidade não significa captura automática garantida de cada chamada de qualquer framework. É preciso configurar uma integração existente ou escrever spans próprios para as operações que ela não cobre.

Custo, qualidade e indicadores de segurança exigem mais do que abrir o painel. O custo depende dos dados de uso disponíveis e também de infraestrutura, armazenamento e chamadas aos modelos. Qualidade exige avaliações e scorers configurados; indicadores de segurança dependem dos dados e dos avaliadores utilizados. Por fim, traces podem conter entradas, saídas e outros dados sensíveis: restrinja acessos, revise o que é enviado e configure proteção antes de produção.

- Tecnologia: OpenTelemetry, SDK do MLflow, integrações de tracing e endpoint de traces.
- Como começar: Consulte o catálogo de integrações para confirmar suporte e requisitos do seu framework, configure o rastreio e execute um caso representativo.
- Antes de ampliar o uso, revise retenção e acesso aos registros e procure entradas, saídas ou segredos que não deveriam estar armazenados.

Fonte: <https://mlflow.org/docs/latest/genai/tracing/>

## Evaluation

![O README informa mais de 50 métricas prontas e juízes de LLM para avaliação.](figuras/10-evaluation.png)

_O README informa mais de 50 métricas prontas e juízes de LLM para avaliação._

Evaluation é o conjunto voltado a avaliar sistematicamente aplicações e acompanhar métricas de qualidade ao longo do tempo. O README informa mais de 50 métricas prontas e juízes de LLM, que são modelos usados para atribuir avaliação às respostas conforme critérios definidos. Também é possível definir scorers próprios, isto é, funções ou critérios de pontuação adaptados ao comportamento que o seu time considera correto.

O rastreio sozinho não gera pontuação de qualidade. A avaliação precisa ser configurada e executada sobre entradas e dados apropriados para produzir resultados. O objetivo do processo é detectar regressões, pioras em relação a um comportamento anterior, antes que cheguem à produção, mas isso é um objetivo do processo bem conduzido, não uma garantia automática do software.

Juízes de LLM também podem errar e interpretar mal critérios vagos. Calibre esses juízes com critérios claros e exemplos representativos do seu caso, comparando suas notas com avaliações humanas nos casos importantes. Um placar maior só é útil se a métrica medir algo relevante para a tarefa e se o conjunto de testes representar o uso real.

- Tecnologia: Métricas integradas, LLM judges e scorers personalizados do MLflow.
- Como começar: Escolha critérios ligados à tarefa, prepare entradas representativas e execute uma avaliação; compare resultados somente com conjunto e métricas compatíveis.

Fonte: <https://mlflow.org/docs/latest/genai/eval-monitor/>

## Prompts & Optimization

Prompts são os textos e templates enviados aos modelos, e pequenas mudanças neles podem alterar bastante o comportamento da aplicação. O Prompt Registry do MLflow permite versionar, testar, publicar e reutilizar prompts com histórico de origem, facilitando saber qual versão estava em uso e reverter quando necessário. O histórico também apoia comparação entre versões.

No registro, template, mensagem e metadados iniciais de uma versão são imutáveis. Para editar, você cria outra versão em vez de sobrescrever a anterior. Essa regra preserva a rastreabilidade: se uma versão mudasse silenciosamente, seria difícil explicar por que duas execuções com o "mesmo" prompt tiveram resultados distintos.

A plataforma oferece otimização automática de prompts com algoritmos de ponta, mas ela não garante melhora. Antes e depois de uma mudança ou otimização, compare desempenho com entradas e métricas adequadas ao caso. Avaliar apenas um exemplo favorável pode selecionar uma versão que melhora aquele texto e piora o comportamento geral.

- Tecnologia: MLflow Prompt Registry, histórico de versões e algoritmos de otimização de prompts.
- Como começar: Registre a versão atual, crie uma nova versão para a alteração e compare ambas na mesma avaliação antes de publicar ou reverter.

Fonte: <https://mlflow.org/docs/latest/genai/prompt-registry/create-and-edit-prompts/>

## AI Gateway

AI Gateway é uma porta única para chamadas destinadas aos provedores de modelos suportados, com interface compatível com a OpenAI. Na configuração, você declara endpoints e credenciais dos provedores e políticas de limite, caminho reserva, fallback, usado quando uma rota falha, guardrails e divisão de tráfego. Guardrails são controles aplicados às interações, e sua efetividade depende das regras e da configuração adotadas.

Concentrar as credenciais no gateway ajuda a evitá-las espalhadas pelo repositório da aplicação, mas exige proteger o próprio gateway e seu armazenamento de configuração. O controle de custo e o gerenciamento de acesso também dependem das políticas efetivamente configuradas, e não apenas da existência do gateway.

A divisão de tráfego permite direcionar parte das chamadas para versões diferentes e conduzir testes A/B. Para comparar duas versões, porém, é preciso desenho e métricas adequados: dividir tráfego de forma inadequada ou observar métricas que não representam a qualidade pode produzir conclusão enganosa. O quickstart oficial começa localmente com SQLite e FastAPI; esse ponto de partida não representa uma infraestrutura completa de produção nem garante compatibilidade instantânea com qualquer provedor.

- Tecnologia: AI Gateway com interface compatível com OpenAI, SQLite e FastAPI no ambiente inicial do guia.
- Como começar: Siga o quickstart local, cadastre endpoints e credenciais de provedores suportados fora do repositório e configure políticas antes de apontar a aplicação.

Fonte: <https://mlflow.org/docs/latest/genai/governance/ai-gateway/quickstart/>

## Model Training

O MLflow não se limita a aplicações de IA generativa. Em Model Training, a plataforma oferece ferramentas para o ciclo de modelos de machine learning e deep learning: rastreamento de experimentos, avaliação, registro de modelos e publicação. Experiment Tracking guarda modelos, parâmetros, métricas e resultados de avaliação; parâmetros são escolhas de configuração do treinamento, enquanto métricas resumem resultados medidos.

Model Registry oferece gerenciamento colaborativo do ciclo de vida dos modelos para o time. Model Evaluation integra ferramentas de avaliação ao rastreamento de experimentos, evitando separar completamente os resultados do contexto que os produziu. Essa organização ajuda a responder qual configuração gerou determinado resultado e qual artefato está associado a uma versão candidata a uso.

O Deployment permite publicação em lote ou em tempo real, com destinos como Docker, Kubernetes, Azure ML e AWS SageMaker, entre outros. As capacidades centrais e integrações do MLflow são comuns, mas isso não significa que trocar de ambiente seja sem esforço: cada destino possui requisitos próprios de configuração, runtime, infraestrutura, credenciais e custo.

- Tecnologia: Experiment Tracking, Model Evaluation, Model Registry e Deployment do MLflow.
- Como começar: Escolha um experimento de machine learning, registre parâmetros e métricas e consulte a documentação do destino de publicação antes de configurar o deploy.

Fonte: <https://github.com/mlflow/mlflow>

## OpenTelemetry

Além de integrações nativas com OpenTelemetry e MCP, o MLflow aceita Python, TypeScript, JavaScript e Java. MCP, ou Model Context Protocol, é o padrão que conecta modelos a ferramentas externas. Para outras linguagens, a integração ocorre por instrumentação compatível com OpenTelemetry; isso não implica existir SDK nativo ou autologging específico para toda linguagem.

O README informa rastreio automático de uma linha para mais de 60 frameworks. Esse número descreve a amplitude do catálogo anunciado pelo projeto, não promete que toda operação de todo framework seja capturada sem configuração. Entre os exemplos listados no repositório estão LangChain, LangGraph, OpenAI Agent, DSPy, PydanticAI, Google ADK, CrewAI e LlamaIndex em Python, além de opções em TypeScript e Java.

O projeto também relaciona provedores e conexões como OpenAI, Anthropic, Gemini, Amazon Bedrock, Ollama e Mistral, além de ferramentas e gateways. Essas listas mostram possibilidades de integração, não eliminam a necessidade de verificar requisitos, autenticação e comportamento da ferramenta exata.

- Tecnologia: SDKs para Python, TypeScript/JavaScript e Java, OpenTelemetry e integração nativa com MCP.
- Como começar: Procure sua ferramenta no catálogo oficial, leia a integração específica e faça um teste confirmando quais spans aparecem antes de confiar na cobertura.

Fonte: <https://mlflow.org/docs/latest/genai/tracing/integrations/>

## Onde rodar e self-hosting

Como plataforma aberta, o MLflow pode ser executado no ambiente local, em clusters on-premises, em plataformas de nuvem ou em serviços gerenciados. O README também apresenta opções de hospedagem associadas a Databricks, Amazon SageMaker, Azure ML, Nebius e Red Hat OpenShift AI, além da modalidade self-hosted. A posição vendor-neutral significa que as capacidades centrais da plataforma não estão atreladas exclusivamente a um único fornecedor de ambiente.

No self-hosting, você pode hospedar a plataforma completa, tracing, avaliação, gerenciamento de prompts e AI Gateway, na própria infraestrutura, usando Docker, Kubernetes ou nuvem. Essa escolha aumenta o controle sobre implantação e armazenamento, mas não elimina o custo da infraestrutura nem a dependência dos provedores de modelos ou de serviços externos que a aplicação escolher usar.

Auto-hospedar também transfere para o time responsabilidades operacionais: manter o servidor disponível, cuidar do armazenamento e dos acessos, configurar segurança e controlar o custo total. Portanto, compare self-hosting e serviço gerenciado pelo requisito de governança, pela equipe disponível e pelo custo operacional, e não apenas pela ausência de licença proprietária da plataforma.

- Tecnologia: Implantação local, Docker, Kubernetes, clusters próprios, nuvem, serviços gerenciados e self-hosting completo.
- Como começar: Para avaliação inicial, use servidor local; para uso compartilhado, escolha o ambiente e defina autenticação, armazenamento e acesso aos traces antes de enviar dados reais.

Fonte: <https://mlflow.org/docs/latest/self-hosting/>

## Cuidados

- Licença e código: O projeto é open source sob Apache-2.0, mas uso de modelos externos, Databricks ou serviços gerenciados envolve condições e custos próprios desses serviços.
- Script remoto: Confira https://mlflow.org/wizard/setup.sh e as dependências antes de executar, use permissões restritas e evite rodar diretamente em produção.
- Git e revisão: Execute a partir do repositório Git do projeto, de preferência sem alterações pendentes, para poder revisar e reverter as edições do assistente.
- Escopo do assistente: Um comando inicia o assistente, mas não equivale a instalação validada e produção pronta. Permissões do agente e revisão humana continuam necessárias.
- Requisitos do caminho manual: Uv/uvx para uvx mlflow server, ambiente Python compatível, servidor iniciado e credenciais do provedor fornecidas com segurança; autologging da OpenAI deve ser ativado antes de criar o cliente.
- Cobertura: OpenTelemetry e autologging não garantem captura de toda chamada. Configure integrações ou spans próprios e confirme os traces no experimento correto.
- Dados sensíveis: Traces podem registrar entradas e saídas. Restrinja acessos, revise o conteúdo enviado e verifique ausência de segredos antes de produção.
- Métricas e custos: Tokens e custo podem não existir para todas as chamadas; custos totais incluem também infraestrutura e armazenamento. Qualidade exige avaliações e scorers configurados, e juízes de LLM precisam ser calibrados.
- Prompts e gateway: Otimização automática não garante melhora, imutabilidade exige nova versão para editar um prompt, e o quickstart do gateway com SQLite e FastAPI não representa ambiente completo de produção.

Fonte: <https://mlflow.org/wizard/setup.sh>

## Glossário

- Trace: Registro da execução de uma aplicação ou agente, reunindo as operações observadas e suas relações.
- Span: Unidade individual de um trace, representando uma etapa ou operação delimitada, como uma chamada a modelo ou ferramenta.
- Autologging: Registro automático oferecido por uma integração, sem escrever manualmente cada ponto de instrumentação.
- OpenTelemetry: Padrão aberto e interoperável para instrumentação e rastreamento, usado como base pelo tracing do MLflow.
- MCP: Padrão de conexão entre modelos e ferramentas externas; a sigla corresponde a Model Context Protocol.
- Experimento: Agrupamento de traces no servidor MLflow; a documentação recomenda um por aplicação LLM ou agente.
- Scorer: Critério ou função que atribui pontuação a uma saída durante uma avaliação.
- Juiz de LLM: Modelo usado para avaliar respostas conforme critérios definidos; suas notas podem conter erros e precisam de calibração.
- Regressão: Piora de qualidade em relação a um comportamento anterior observado em comparações adequadas.
- Prompt Registry: Repositório do MLflow para versionar, testar, publicar e reutilizar prompts.
- Fallback: Caminho reserva acionado quando a rota principal não atende à chamada.
- Guardrails: Controles configurados para limitar ou orientar comportamento e interações com modelos.
- Self-hosting: Hospedagem da plataforma na infraestrutura escolhida pelo próprio time.

Fonte: <https://mlflow.org/docs/latest/genai/tracing/>

## Para onde ir depois

Depois de validar o primeiro trace, o próximo passo útil é aumentar a representatividade, e não apenas a quantidade, dos testes. Reúna casos normais, entradas difíceis e falhas esperadas da sua aplicação e execute-os novamente. Só então vale configurar avaliação para que os registros respondam não apenas "o que aconteceu?", mas também "o comportamento ficou melhor ou pior?".

Para avançar de forma organizada, mantenha o rastreio e a avaliação ligados à mesma pergunta prática: qual etapa falha, qual mudança de prompt altera o resultado e qual política de acesso precisa ser aplicada. Ao levar para homologação, formalize os critérios do time para ativação: revisão do código, traces confirmados, dados sensíveis tratados, acessos restritos e métricas adequadas.

- Pratique o caminho assistido e o manual no mesmo pequeno projeto de teste e compare o código gerado com a configuração escrita por você.
- Consulte o quickstart de tracing e o catálogo de integrações para confirmar os requisitos exatos da sua stack antes de ampliar a instrumentação.
- Configure uma avaliação pequena com métricas escolhidas para a tarefa e calibração dos juízes com exemplos representativos.
- Quando prompt e custo forem prioridades, experimente separadamente o Prompt Registry e o AI Gateway, medindo antes e depois com o mesmo desenho de comparação.
- Se a plataforma for compartilhada pelo time, avalie a documentação de self-hosting e defina responsabilidade por infraestrutura, armazenamento, segurança e custo.

Fonte: <https://mlflow.org/docs/latest/>

## Além do vídeo

- A quickstart oficial também apresenta instalação local via pip com Python 3.11+ e uma opção com Docker Compose que sobe MLflow, PostgreSQL e MinIO.
- A documentação orienta criar o experimento pela interface em http://localhost:5000, clicando em Create e informando um nome, e recomenda um experimento por aplicação LLM ou agente.
- O repositório reúne uma lista extensa de integrações além das citadas no vídeo, incluindo frameworks como Haystack, Semantic Kernel e AutoGen, provedores como DeepSeek e Cohere e gateways como OpenRouter e Portkey.
- Para dúvidas de uso, o README aponta a documentação e o botão "Ask AI", além de eventos virtuais como office hours e meetups; issues são para bugs, documentação e pedidos de recurso.
- O projeto convida a contribuições por meio de issues marcadas como good-first-issues e help-wanted, e mantém um guia de contribuição.
- O README oferece lista de e-mail mlflow-users@googlegroups.com e Slack para discussões e anúncios de versões.
- Pesquisadores podem usar o botão "Cite this repository" do GitHub para obter formatos de citação como APA e BibTeX.
- A página do repositório exibia 380 watchers, 6,9 mil forks e 15.522 commits, além da lista de membros centrais de manutenção e contribuições da comunidade.
