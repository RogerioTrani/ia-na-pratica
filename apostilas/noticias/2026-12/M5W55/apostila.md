# A AWS lançou dois Claudes para trabalhar em dupla

_2026-12-28 · noticia_

A AWS anunciou o Claude Opus 5.6 e o Claude Sonnet 5.6 no Amazon Bedrock, e os dois também saem no Claude Platform on AWS, na América do Norte: um para decidir, outro para executar o volume. Esta apostila explica a divisão de papéis no fluxo de agentes, o que cada modelo ganhou de novo, onde cada um está disponível e por que o processamento em lote entrega os mesmos trabalhos com 50% de desconto. Ela trata ainda da condição de uso que muita gente deixa para depois: o Claude Opus 5.6 é modelo coberto, retém prompts e respostas por até 30 dias com revisão humana e exige o modo aws_review definido antes da primeira chamada. No fim, você sabe montar o fluxo em duas camadas, rodar os dois modelos pelo Workbench ou pelo Boto3 com os IDs exatos e conferir o que é fato, o que é afirmação do fabricante e o que depende de configuração.

## O anúncio da AWS

A AWS anunciou o Claude Opus 5.6 e o Claude Sonnet 5.6 no Amazon Bedrock, e os dois modelos também estão disponíveis no Claude Platform on AWS, na América do Norte. Não são duas versões do mesmo produto: cada um tem um papel no fluxo. A descrição oficial chama o Claude Opus 5.6 de Opus mais inteligente para código complexo e trabalho profissional, e apresenta o Claude Sonnet 5.6 como um passo acima no código, nos agentes e no trabalho de conhecimento que as equipes rodam todos os dias.

Os dois já estão no ar para quem trabalha na AWS, chamados pelos perfis de inferência entre regiões no bedrock-runtime. A AWS oferece ferramentas para aplicar controles de uso aos dois modelos hospedados no Bedrock, o que coloca a novidade dentro de um ambiente com governança, e não como um teste isolado.

Esta apostila explica como a divisão de papéis funciona na prática, o que cada modelo ganhou de novo, onde cada um está disponível, quanto o processamento em lote reduz a conta e qual ajuste de retenção de dados precisa ser feito antes da primeira chamada. Ao terminar a leitura, você sabe desenhar o fluxo em duas camadas e rodar os dois modelos pelo console ou pelo código, com os IDs exatos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Por que isso importa

Boa parte do custo de um fluxo com agentes vem de fazer o modelo caro trabalhar no volume. Ler arquivos, recolher dados e rodar testes são tarefas mecânicas e, quando elas sobem para o modelo líder, cada token é pago no preço do líder. A lógica da dupla resolve isso por papel: o modelo forte decide e fatia, o modelo leve executa cada passo pequeno.

O paralelismo é a segunda metade do argumento. Várias instâncias do Sonnet 5.6 rodam ao mesmo tempo, cada uma com uma tarefa pequena e bem definida, então o volume de trabalho não fica preso ao tempo de uma única chamada do modelo líder. Na prática, ninguém espera um terminar o serviço do outro.

A terceira razão é o encaixe na conta. Os dois modelos chegam com ferramentas de controle conhecidas de quem opera AWS: o AWS Identity and Access Management (IAM) governa o acesso, o AWS CloudTrail registra a atividade, o Amazon CloudWatch reporta métricas e o Amazon Bedrock Guardrails fornece salvaguardas de conteúdo. Isso desloca a conversa de 'podemos usar?' para 'como aplicamos política de uso?'.

Para quem já usa modelos Claude fora da AWS, a novidade é de arquitetura, não só de catálogo: a divisão líder-executor deixa de ser improvisada e passa a ser um arranjo descrito pela AWS, com custo e paralelismo como argumentos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## O que há de novo no Claude Opus 5.6

O Opus 5.6 é o modelo de decisão. Para equipes que já constroem sobre o Opus, a AWS o apresenta como um upgrade forte: ele audita um código grande ou rastreia uma falha até a causa raiz, trabalhando por horas com pouco direcionamento. Essa é a definição prática de modelo líder: ele segura a parte que exige julgamento, e não a parte que exige repetição.

Em áreas em que a resposta depende de documentos longos, como finanças e direito, a AWS afirma que o Opus 5.6 lê mais do material de origem antes de responder, comparado aos modelos Opus anteriores. É uma melhoria que importa exatamente onde o erro costuma vir de informação que ficou fora da leitura.

O avanço em visão e entendimento espacial faz dele, segundo a AWS, o Claude Opus mais forte para simulação física e engenharia, explicadores animados, desenvolvimento 3D e criação de vídeo. Em trabalho 3D, ele constrói simulações e protótipos interativos, cria experiências 3D a partir de fotos e conduz explorações criativas quando solicitado. Ele também raciocina sobre como peças físicas se encaixam e funcionam juntas, o que ajuda a transformar desenhos e especificações em designs que podem ser testados em simulação.

Há um detalhe de engenharia que muda o custo de manter conteúdo: os vídeos curtos e explicadores animados são gerados por código. Como cada vídeo vem de código, a equipe atualiza um número, um rótulo ou uma cena e renderiza de novo no próprio ambiente, por exemplo numa função AWS Lambda ou no code interpreter do Amazon Bedrock AgentCore, capacidade do Amazon Bedrock AgentCore. Em áreas computacionais como física e ciência de materiais, a AWS descreve um passo acima do Claude Opus 5.5: o pesquisador pede uma simulação ou o ajuste de um modelo aos seus dados e confere o trabalho pelas figuras e animações produzidas.

O Opus 5.6 também tem uso do computador: Opera sites e aplicativos de desktop lendo a tela e usando mouse e teclado, e a AWS liga isso ao entendimento espacial mais forte para executar passos visuais precisos. É ele, ou o Claude Fable 5.2, quem ocupa o lugar de líder no fluxo de agentes.

Exemplo: Um time de plataforma que precisa descobrir por que um serviço degradou depois de um deploy usa o Opus 5.6 para ler o histórico, levantar a hipótese e decidir o caminho; a varredura de arquivos e a execução dos testes vêm depois, em outra camada.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## O que há de novo no Claude Sonnet 5.6

O Sonnet 5.6 melhora o Claude Sonnet 5.5 em código, tarefas de agente e trabalho profissional. Diante de um bug, uma função nova ou um pull request para revisar, ele trabalha dentro das convenções já existentes do projeto e, antes de devolver o resultado, confere suas próprias saídas e explica cada mudança. O efeito declarado é código mais fácil de mergear, que é onde a revisão humana costuma travar.

No trabalho de conhecimento, ele redige e revisa relatórios, planilhas e apresentações, lê o material de origem com cuidado e ajuda a pegar erros e inconsistências. A AWS também o posiciona em assistentes que ficam de pé o dia inteiro: produtos de Chief of Staff e assistente pessoal construídos sobre o Sonnet 5.6 podem tocar um dia de trabalho de e-mail, agenda e follow-ups, levando tarefas longas adiante com menos vaivém.

Muito do trabalho rotineiro é visual. O Sonnet 5.6 lê capturas de tela, formulários escaneados, gráficos e mockups de design e converte isso em dados estruturados, resumos ou código funcional; como ele liga o que está na imagem ao texto em volta, a rotina visual fica mais fácil de automatizar. A partir de uma descrição curta, ele monta aplicações web interativas e componentes de front-end que o desenvolvedor refina depois.

No uso do computador, a AWS aponta a automação de rotina em volume em ferramentas sem API: preencher formulários, mover dados entre sistemas e conferir o resultado na tela. É esse conjunto que faz do Sonnet o modelo das etapas mecânicas de um fluxo maior.

O Sonnet 5.6 traz salvaguardas ampliadas em biologia e criptanálise, e o desenvolvedor pode configurar caminhos alternativos para que requisições sinalizadas sejam repetidas em outro modelo Claude. Quem monta fluxo de produção deveria escrever essa regra de fallback antes de precisar dela, e não depois de um incidente.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Como os dois trabalham juntos

![O líder fatia o serviço, o Sonnet 5.6 executa cada tarefa e devolve um relatório curto.](figuras/05-como-os-dois-trabalham-juntos.png)

_O líder fatia o serviço, o Sonnet 5.6 executa cada tarefa e devolve um relatório curto._

O padrão descrito no anúncio é um modelo líder no comando do fluxo de agentes: o Claude Opus 5.6 ou o Claude Fable 5.2 fatia o serviço e repassa ao Claude Sonnet 5.6 tarefas pequenas e bem definidas, como explorar um código, coletar dados ou rodar testes.

O que faz a dupla funcionar é o formato do retorno. O Sonnet devolve um relatório curto, completo o bastante para o líder agir em cima dele. Um relatório curto só serve se contiver o necessário: se faltar informação, o líder relê o trabalho inteiro e a economia desaparece. Esse contrato de saída é a parte do desenho que mais gente erra.

Várias instâncias rodam em paralelo, e o efeito declarado pela AWS é manter os custos baixos, guardando o Claude Opus e o Claude Fable para os problemas mais difíceis. Para quem desenha o fluxo, a consequência é direta: a qualidade da delegação depende da qualidade da tarefa escrita, porque pequena e bem definida é o critério que passa adiante.

Imagine que o líder recebe o pedido de descobrir por que uma implantação ficou lenta. Ele fica com a hipótese e a decisão, manda a leitura do código para um Sonnet, a coleta de métricas para outro e a execução dos testes para um terceiro, e decide com os três relatórios curtos em mãos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## As tarefas que vão para o Sonnet

Há duas origens diferentes de trabalho para o Sonnet 5.6 no anúncio: a lista de tarefas delegáveis do fluxo de agentes e a seção de uso do computador. Elas se misturam no fluxo real, mas cada uma tem uma origem, e manter a separação evita prometer a um modelo uma capacidade que foi descrita para outro contexto.

- Explorar um código grande: Exemplo citado no fluxo de agentes, em que o líder pede o levantamento e recebe um relatório curto.
- Coletar dados: Exemplo citado no fluxo de agentes.
- Rodar testes do projeto: Exemplo citado no fluxo de agentes.
- Mover dados entre sistemas: Vem da seção de uso do computador do Sonnet 5.6, junto com preencher formulários e conferir o resultado na tela, e é o tipo de tarefa resolvida sozinha em ferramenta sem API, lendo a tela.
- Cada linha dessa lista pode ter uma instância própria do Sonnet 5.6 trabalhando, e várias instâncias rodam em paralelo.
- No fim do desenho, o Opus fica reservado ao que é mais difícil, e é isso que derruba o custo do fluxo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Processamento em lote: os mesmos trabalhos com 50% de desconto

![Processamento em lote no Amazon Bedrock tem 50% de desconto sobre o preço sob demanda.](figuras/07-processamento-em-lote-os-mesmos-trabalho.png)

_Processamento em lote no Amazon Bedrock tem 50% de desconto sobre o preço sob demanda._

Nem toda tarefa precisa de resposta na hora. No Amazon Bedrock, os dois modelos suportam batch inference, o processamento em lote, que processa grandes volumes de requisições de forma assíncrona com 50% de desconto em relação ao preço sob demanda. A troca é simples: você abre mão do tempo de resposta imediato e paga metade.

Os casos citados no anúncio são resumir documentos, extrair dados, classificar conteúdo e avaliar modelos. São trabalhos que não precisam de resposta em tempo real, o que os encaixa no lote sem dor.

Interpretação do número: Os 50% incidem sobre o preço sob demanda do próprio modelo no Bedrock. O percentual não informa o preço absoluto nem quantos tokens a tarefa consome, e desconto nenhum compensa mover para o lote um trabalho que realmente exige resposta imediata. Mesma rotina, conta menor, desde que a rotina possa esperar.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Retenção de dados, revisão humana e retenção zero

A Anthropic classifica o Claude Opus 5.6 como Covered Model, um modelo coberto. Por padrão, o uso exige reter prompts e respostas por até 30 dias, com revisão humana de segurança. No Amazon Bedrock, essa revisão é feita por pessoal da AWS, dentro do perímetro da AWS.

Há um passo obrigatório antes do primeiro uso: definir o modo de retenção de dados aws_review na conta ou no projeto, antes de invocar o modelo. É configuração de conta, e não parâmetro da chamada, razão pela qual ele aparece no caminho de quem só queria rodar um prompt e trava na primeira tentativa.

Para quem precisa de retenção zero, o caminho são os Enterprise Frontier Safeguards (EFS), construídos em colaboração com a AWS. O EFS combina a privacidade da zero data retention (ZDR) com salvaguardas para detectar uso indevido e funciona armazenando os dados na infraestrutura de nuvem controlada pelo cliente. Clientes elegíveis ao EFS podem usar o Opus 5.6 com retenção zero: elegibilidade é condição, e não opção de chave.

Na hora de planejar, trate essas três informações como requisitos de arquitetura. Onde os prompts ficam guardados, por quanto tempo, quem lê e o que acontece se sua conta não estiver habilitada no EFS são perguntas que mudam o desenho do sistema, não apenas o texto do contrato.

```
aws_review
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Controles de conta: IAM, CloudTrail, CloudWatch e Guardrails

A AWS descreve um conjunto de ferramentas para aplicar controles ao uso dos dois modelos hospedados no Amazon Bedrock. O AWS Identity and Access Management (IAM) governa o acesso, o AWS CloudTrail registra a atividade, o Amazon CloudWatch reporta métricas e o Amazon Bedrock Guardrails fornece salvaguardas de conteúdo.

Cada peça responde a uma pergunta diferente. IAM responde quem pode chamar o modelo. CloudTrail responde quem chamou e quando. CloudWatch responde quanto isso custou em volume e latência. Guardrails responde o que não deveria passar. Montar o fluxo sem responder às quatro perguntas é deixar para depois a parte que costuma travar a aprovação interna.

- IAM: Controla o acesso ao modelo; no caminho por código, as permissões necessárias são bedrock:InvokeModel e bedrock:InvokeModelWithResponseStream.
- AWS CloudTrail: Registra a atividade, a trilha de quem chamou o quê.
- Amazon CloudWatch: Reporta as métricas de uso.
- Amazon Bedrock Guardrails: Aplica salvaguardas de conteúdo.
- Regra prática: Defina política de IAM antes de dar acesso ao modelo a um time inteiro, porque depois da adoção o recuo é caro.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Antes de rodar por código: o ambiente

O exemplo oficial usa o AWS SDK for Python (Boto3) com a API InvokeModel. Também é possível chamar os dois modelos com a Anthropic Messages API no bedrock-runtime pela Anthropic SDK, e usar as APIs Invoke e Converse no bedrock-runtime pela AWS CLI e pelo AWS SDK.

1. Ter conta AWS ativa com acesso ao Amazon Bedrock; sem isso, a chamada ao bedrock-runtime não autoriza.
2. Instalar e configurar o AWS CLI; com ele configurado, o comando aws sts get-caller-identity devolve a identidade usada pela sessão.
3. Usar Python 3.10 ou versão mais nova; o exemplo não foi descrito para versões anteriores.
4. Instalar o Boto3 com o comando abaixo; se o import boto3 rodar sem erro, o ambiente está pronto.
5. Conceder as permissões IAM bedrock:InvokeModel e bedrock:InvokeModelWithResponseStream ao papel ou usuário que vai chamar o modelo; sem elas, a resposta é erro de acesso negado.

```
pip install boto3
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Rodando os dois modelos no mesmo script

O bloco abaixo é o exemplo da AWS para os dois modelos. Ele percorre a lista de IDs e chama cada um pelo InvokeModel, com anthropic_version definida como bedrock-2023-05-31 e max_tokens em 4096, na região us-east-1. Os IDs de modelo são global.anthropic.claude-opus-5-6 e global.anthropic.claude-sonnet-5-6, escritos exatamente assim: um caractere errado no ID devolve modelo não encontrado.

Um detalhe que quebra código adaptado às pressas: a resposta pode trazer um bloco de thinking antes do bloco de texto. Por isso o exemplo seleciona o bloco de texto pelo tipo, em vez de assumir uma posição fixa na lista. Quem usa content[0] recebe o bloco errado ou um erro de índice, e jura que o modelo respondeu vazio.

O prompt do exemplo pede uma classe TokenBucketRateLimiter thread-safe em Python, com método allow(key), testes de pytest para burst, refill e chamadas concorrentes, e a explicação da principal decisão de design em duas frases. Serve como comparação porque cobra código, teste e justificativa na mesma resposta.

Leia a saída assim: Um cabeçalho com o ID do modelo e, embaixo, o texto daquela resposta. Rodar os dois IDs no mesmo script, com o mesmo prompt, é a forma mais barata de ver se a diferença de preço faz sentido no seu caso.

```
import boto3
import json

bedrock_runtime = boto3.client(
    service_name="bedrock-runtime",
    region_name="us-east-1"
)

MODEL_IDS = [
    "global.anthropic.claude-opus-5-6",
    "global.anthropic.claude-sonnet-5-6",
]

PROMPT = "Write a thread-safe Python class TokenBucketRateLimiter with an allow(key) method that enforces a per-key rate and burst set in the constructor. Include pytest tests for burst, refill, and concurrent calls, then explain your main design choice in two sentences."

for model_id in MODEL_IDS:
    response = bedrock_runtime.invoke_model(
        modelId=model_id,
        contentType="application/json",
        accept="application/json",
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 4096,
            "messages": [{"role": "user", "content": PROMPT}]
        })
    )
    result = json.loads(response["body"].read())

    # The response may include a thinking block before the text block,
    # so select the text block rather than a fixed index.
    print(f"--- {model_id} ---")
    print(next(b["text"] for b in result["content"] if b["type"] == "text"))
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Onde cada modelo está disponível

Os dois modelos estão disponíveis no Amazon Bedrock por perfis de inferência entre regiões (CRIS) no bedrock-runtime. O perfil é parte do nome do modelo e decide em que chão o processamento acontece, o que importa para requisito de localização de dados.

Para experimentar sem escrever uma linha de código: abra o console do Amazon Bedrock, selecione Claude Opus 5.6 ou Claude Sonnet 5.6 no catálogo e rode o prompt direto no Workbench depois de escolher Open in Workbench. A tela do catálogo mostra o modelo selecionado, e o Workbench devolve a resposta ali mesmo.

- Claude Opus 5.6: Perfis Global, US e AWS GovCloud (US).
- Claude Sonnet 5.6: Perfis Global, US, India e AWS GovCloud (US).
- Os dois modelos também no Claude Platform on AWS, na América do Norte.
- IDs de modelo usados no código: global.anthropic.claude-opus-5-6 e global.anthropic.claude-sonnet-5-6.
- A lista completa de regiões suportadas está na documentação do Amazon Bedrock, e o preço, na página de pricing do Amazon Bedrock.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Os números do anúncio

Cada número abaixo vem com o que ele mede e com o que não dá para concluir dele. É o mínimo para não transformar percentual de desconto em promessa de economia.

- 50%: desconto do processamento em lote no Amazon Bedrock em relação ao preço sob demanda, válido para os dois modelos e só para trabalho que não exige resposta em tempo real. Não é preço absoluto nem comparação com outros fornecedores.
- 30 dias: tempo máximo de retenção de prompts e respostas do Claude Opus 5.6 no padrão, com revisão humana de segurança feita por pessoal da AWS dentro do perímetro da AWS. Retenção zero é caminho separado, pelo EFS.
- 4 perfis de inferência para o Sonnet 5.6 (Global, US, India e AWS GovCloud (US)) contra 3 para o Opus 5.6 (Global, US e AWS GovCloud (US)): quando o requisito é de região, a diferença entre os dois modelos aparece no nome do perfil.
- 2 portas de entrada: Amazon Bedrock e Claude Platform on AWS, esta última na América do Norte.
- 2 permissões IAM no caminho por código: bedrock:InvokeModel e bedrock:InvokeModelWithResponseStream.
- Python 3.10+: Versão mínima listada como pré-requisito do exemplo com Boto3.
- 4096 tokens: max_tokens usado no exemplo oficial, o limite superior de saída daquela chamada, e não uma característica do modelo.
- 4 tipos de trabalho citados para o lote: resumir documentos, extrair dados, classificar conteúdo e avaliar modelos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## O pano de fundo: cibersegurança e o Project Glasswing

A novidade de modelos na AWS aparece num momento em que a Anthropic trata capacidade de código como assunto de segurança pública. Em 7 de abril de 2026, a Anthropic anunciou o Project Glasswing, iniciativa conjunta com Amazon Web Services, Apple, Broadcom, Cisco, CrowdStrike, Google, JPMorganChase, a Linux Foundation, Microsoft, NVIDIA e Palo Alto Networks para proteger o software mais crítico. A justificativa é que os modelos atingiram um nível de codificação em que superam todos os humanos, salvo os mais habilidosos, em encontrar e explorar vulnerabilidades de software.

Em 6 de outubro de 2026, a Anthropic relançou uma versão expandida do Cyber Verification Program (CVP), com três níveis de acesso, cada um incluindo os modelos mais capazes da empresa, entre eles Claude Opus 5.5, Claude Sonnet 5.5 e Claude Mythos 5.1, além dos novos modelos. O acesso foi estendido a mais de 40 organizações que constroem ou mantêm infraestrutura crítica de software, com até 100 milhões de dólares em créditos de uso do Claude Mythos Preview e 4 milhões de dólares em doações diretas a organizações de segurança open-source.

Esse pano de fundo explica a postura de controle que cerca os modelos Claude, inclusive a condição de uso do Opus 5.6. A Anthropic diz que não planeja tornar o Claude Mythos Preview disponível de forma geral e afirma precisar progredir em salvaguardas de cibersegurança que detectem e bloqueiem as saídas mais perigosas do modelo, com novas salvaguardas previstas junto a um próximo modelo Claude Opus. É também a razão pela qual modelos de fronteira chegam a clientes por programas com níveis de acesso, e não por um botão de ativação.

- No benchmark CyberGym (reprodução de vulnerabilidades de segurança), o Claude Mythos Preview marca 83,1% contra 66,6% do Claude Opus 4.6.
- SWE-bench Verified: 93,9% contra 80,8%.
- SWE-bench Pro: 77,8% contra 53,4%.
- SWE-bench Multilingual: 87,3% contra 77,8%.
- SWE-bench Multimodal: 59,0% contra 27,1%, em implementação interna da Anthropic, com nota não diretamente comparável ao leaderboard público.
- Terminal-Bench 2.0: 82,0% contra 65,4%, com harness Terminus-2, adaptive thinking no esforço máximo, orçamento total de 1 milhão de tokens por tarefa, alocação de recursos 1× garantida e 3× de teto, média de cinco tentativas por tarefa.
- GPQA Diamond: 94,6% contra 91,3%.
- Humanity's Last Exam: 56,8% sem ferramentas contra 40,0%, e 64,7% com ferramentas contra 53,1%.
- BrowseComp: 86,9% contra 83,7%, usando 4,9× menos tokens, o que fala de eficiência de tokens e não de acerto.
- OSWorld-Verified: 79,6% contra 72,7%.

Fonte: <https://www.anthropic.com/glasswing>

## O que muda para você

Exemplo: Um time de automação interna mantém um catálogo de formulários em sistemas legados que não têm API. Hoje, cada novo formulário é um projeto de integração. Com o uso do computador do Sonnet 5.6, a rotina de preencher formulário, mover dados entre sistemas e conferir o resultado na tela vira trabalho de agente em volume, e o Opus 5.6 entra só quando algo estrutural precisa ser decidido.

Exemplo: Uma esteira de documentação que resume contratos e classifica conteúdo roda todo mês sobre milhares de documentos. Nenhuma dessas requisições pede resposta em segundos. Movê-las para o processamento em lote no Bedrock aplica o desconto de 50% sobre o preço sob demanda do modelo escolhido, sem mudar o trabalho em si, muda o prazo e a fatura.

Imagine que você hoje usa um único modelo caro para tudo: ler o repositório, coletar dados, rodar testes e decidir. A reorganização em duas camadas mantém a decisão no modelo líder e joga o volume para o Sonnet 5.6 em instâncias paralelas, com relatório curto de volta. O ganho aparece no preço por tarefa concluída e no tempo total, porque as etapas deixam de esperar umas pelas outras.

O que muda também é a lista de tarefas antes da primeira chamada: definir aws_review na conta ou no projeto, decidir entre retenção padrão de até 30 dias e EFS com retenção zero se sua conta for habilitada, e escrever a regra de fallback para requisições sinalizadas no Sonnet 5.6.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## O que fazer hoje

São sete movimentos, todos dentro do que a AWS descreve para começar. Faça na ordem: o terceiro depende do primeiro.

1. Defina o modo de retenção de dados aws_review na sua conta ou no seu projeto. Resultado esperado: a configuração de retenção do modelo coberto está aplicada antes de qualquer chamada ao Claude Opus 5.6.
2. Escolha a porta de entrada: Amazon Bedrock pelos perfis de inferência entre regiões ou Claude Platform on AWS, na América do Norte. Resultado esperado: você sabe de onde vai chamar cada modelo.
3. Abra o console do Amazon Bedrock e selecione Claude Opus 5.6 ou Claude Sonnet 5.6 no catálogo. Resultado esperado: o modelo aparece selecionado na tela do catálogo.
4. Escolha Open in Workbench e rode seu primeiro prompt. Resultado esperado: a resposta do modelo aparece no Workbench, sem você escrever código.
5. Prepare o ambiente para código: AWS CLI instalada e configurada, Python 3.10+, Boto3 instalado e as permissões bedrock:InvokeModel e bedrock:InvokeModelWithResponseStream no papel ou usuário. Resultado esperado: o import boto3 roda e a chamada ao bedrock-runtime é autorizada.
6. Rode o script com os dois IDs de modelo, global.anthropic.claude-opus-5-6 e global.anthropic.claude-sonnet-5-6, e o mesmo prompt. Resultado esperado: duas saídas no terminal, cada uma precedida do cabeçalho com o ID do modelo.
7. Liste os trabalhos do seu time que não pedem resposta imediata, resumir documentos, extrair dados, classificar conteúdo, avaliar modelos, e mova-os para o processamento em lote. Resultado esperado: as mesmas rotinas rodando com 50% de desconto sobre o preço sob demanda.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## O que conferir antes de confiar

A lista abaixo separa o que é fato anunciado do que depende de condição, configuração ou elegibilidade. É a parte que evita retrabalho em produção.

- Cobertura de modelo: A retenção de até 30 dias com revisão humana é do Claude Opus 5.6, por padrão, e a revisão no Amazon Bedrock é feita por pessoal da AWS dentro do perímetro da AWS. Trata-se de política do fabricante aplicada na plataforma, e não de escolha de implementação sua.
- Retenção zero é condição, não recurso: Os Enterprise Frontier Safeguards valem para clientes habilitados, e só eles armazenam dados na infraestrutura controlada pelo cliente. Confirme a elegibilidade da conta antes de desenhar o fluxo contando com ZDR.
- Não misture os modelos: As notas de benchmark citadas são do Claude Mythos Preview contra o Claude Opus 4.6. Elas não dizem nada sobre o Claude Opus 5.6 nem sobre o Claude Sonnet 5.6.
- Memorização sinalizada: A Anthropic admite que telas de memorização sinalizaram um subconjunto de problemas nas avaliações SWE-bench Verified, Pro e Multilingual, e que o bom rendimento do Mythos em baixo esforço no Humanity's Last Exam pode indicar algum nível de memorização.
- Configuração declarada importa: A nota 82,0% no Terminal-Bench 2.0 vale para harness Terminus-2, adaptive thinking no esforço máximo, 1 milhão de tokens por tarefa e média de cinco tentativas. Comparar essa nota com a de outra configuração é erro de leitura.
- SWE-bench Multimodal foi medido em implementação interna, com notas não diretamente comparáveis às do leaderboard público.
- O desconto de 50% do lote é relativo ao preço sob demanda do mesmo modelo. Economia real depende de quantos tokens a tarefa consome, e não do percentual isolado.
- Perfil de inferência não é detalhe de nome: Opus 5.6 e Sonnet 5.6 têm conjuntos diferentes de perfis, e a região do cliente no exemplo é us-east-1. Confira o perfil antes de publicar a integração.
- A Anthropic afirma que, sem as salvaguardas necessárias, essas capacidades podem ser usadas para explorar falhas existentes em software crítico e tornar ciberataques muito mais frequentes e destrutivos. É a razão declarada do programa, e não previsão de mercado.
- Afirmação de melhoria em visão, documentos longos e trabalho 3D é da AWS sobre os modelos dela; trate como descrição do fabricante até você medir no seu material.
- O custo global do cibercrime é descrito pela fonte como difícil de estimar, com valor possivelmente em torno de 500 bilhões de dólares por ano. A ordem de grandeza serve de contexto, não de base de cálculo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Glossário

- Amazon Bedrock: Plataforma da AWS para usar modelos de IA sob demanda e por API, com controles de conta.
- Claude Platform on AWS: Segunda porta de entrada para os dois modelos, disponível na América do Norte.
- Perfil de inferência entre regiões (CRIS): Perfil que distribui a chamada do modelo entre regiões; os nomes citados são Global, US, India e AWS GovCloud (US).
- Bedrock-runtime: endpoint da AWS pelo qual se chama o modelo, usado pelo InvokeModel, pelas APIs Invoke e Converse e pela Anthropic Messages API.
- InvokeModel: API que envia o prompt ao modelo; InvokeModelWithResponseStream é a variante com resposta em fluxo.
- Boto3: SDK da AWS para Python.
- Batch inference (processamento em lote): execução assíncrona de grandes volumes de requisições, com 50% de desconto sobre o preço sob demanda.
- Preço sob demanda: Preço padrão do modelo, sem desconto, comparado pelo lote.
- Workbench: Ambiente do console do Bedrock para rodar um prompt no modelo escolhido sem escrever código.
- Covered Model (modelo coberto): Classificação da Anthropic que traz obrigações de retenção e revisão humana; o Opus 5.6 está nessa condição.
- Aws_review: nome do modo de retenção de dados a definir na conta ou no projeto antes de invocar o modelo.
- Zero data retention (ZDR): Retenção zero de dados; é o EFS que guarda os dados na infraestrutura controlada pelo cliente.
- Enterprise Frontier Safeguards (EFS): Conjunto de salvaguardas feito em colaboração com a AWS, que combina retenção zero com detecção de uso indevido, para clientes habilitados.
- IAM, CloudTrail, CloudWatch, Guardrails: Serviços da AWS que governam acesso, registram atividade, reportam métricas e aplicam salvaguardas de conteúdo, respectivamente.
- Computer use (uso do computador): Capacidade de o modelo operar sites e aplicativos de desktop lendo a tela e usando mouse e teclado.
- Thinking block: Bloco de raciocínio que pode vir antes do bloco de texto na resposta; é por isso que o exemplo seleciona o texto pelo tipo.
- Token: Unidade de texto que o modelo lê e gera; os preços citados são por milhão de tokens.
- Zero-day: Vulnerabilidade ainda desconhecida pelos desenvolvedores do software.
- Cyber Verification Program (CVP): Programa da Anthropic com três níveis de acesso para profissionais de segurança.
- SWE-bench, CyberGym, Terminal-Bench, GPQA, Humanity's Last Exam, BrowseComp, OSWorld: conjuntos de testes públicos usados para comparar modelos em código, segurança e tarefas longas.

## Para onde ir depois

Depois de ler, o próximo passo é medir no seu material, porque as descrições de melhoria são do fabricante e só viram decisão com um teste seu.

- Rode o mesmo prompt realista nos dois modelos pelo script, comparando as duas saídas e o custo por tarefa concluída.
- Abra o post oficial da AWS sobre o Claude Opus 5.6 e o Claude Sonnet 5.6 para ver a descrição completa de cada capacidade.
- Consulte a documentação de retenção de dados do Amazon Bedrock para confirmar como o modo aws_review se aplica à sua conta ou projeto.
- Confira a página de pricing do Amazon Bedrock antes de estimar qualquer economia com o lote.
- Leia a página do Project Glasswing na Anthropic para entender como a empresa trata modelos de fronteira em tarefas de segurança.
- Pratique o desenho em duas camadas: Escreva dez tarefas do seu time, marque três como de líder e sete como de executor, e descreva o relatório curto que o executor devolve.
- Republique o fluxo com três melhorias: Tarefa de volume no lote, regra de fallback para requisições sinalizadas no Sonnet 5.6 e política de IAM revisada.

Fonte: <https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>

## Além do vídeo

- Membros existentes do Project Glasswing são transferidos para o nível Specialized Access do CVP.
- As doações de 2,5 milhão de dólares para Alpha-Omega e OpenSSF, por meio da The Linux Foundation, e de 1,5 milhão de dólares para a Apache Software Foundation.
- A vulnerabilidade de 27 anos encontrada no OpenBSD, que permitia a um atacante derrubar remotamente qualquer máquina do sistema operacional só por se conectar a ela.
- A vulnerabilidade de 16 anos no FFmpeg, localizada em uma linha de código que ferramentas de teste automatizado já haviam atingido cinco milhões de vezes sem detectar o problema.
- A cadeia de vulnerabilidades no kernel do Linux, encontrada e encadeada de forma autônoma, que leva de acesso de usuário comum a controle total da máquina.
- O trabalho previsto com os parceiros do Glasswing: detecção local de vulnerabilidades, black box testing de binários, proteção de endpoints e testes de penetração.
- Para muitas vulnerabilidades, a Anthropic divulga apenas um hash criptográfico dos detalhes e revela as especificações depois de a correção estar aplicada.
- A afirmação da Anthropic de que o Mythos Preview tem as maiores notas de qualquer modelo até hoje desenvolvido em várias tarefas de codificação agentic, e de que, dez anos após o primeiro DARPA Cyber Grand Challenge, os modelos de fronteira se tornam competitivos com os melhores humanos em encontrar e explorar vulnerabilidades.
