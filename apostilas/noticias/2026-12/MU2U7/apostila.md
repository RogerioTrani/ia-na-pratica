# Seu agente roda em produção sem o seu loop

_2026-12-12 · noticia_

A AWS passou a oferecer o Claude Managed Agents for Amazon Bedrock, em preview, um serviço que roda por você o loop do agente de IA: o ciclo em que o modelo pede uma ferramenta, recebe o resultado e repete até concluir a tarefa. Esta apostila explica as quatro peças do serviço (agent, environment, session e events), como cada ferramenta recebe controle de acesso, onde ficam os dados e como o uso é cobrado. Ao final, você saberá criar um agente e uma sessão pelo console, enviar uma tarefa por código e identificar o que continua sob a sua responsabilidade.

## O fato

![Antes, quem construía o agente mantinha três camadas; agora a AWS gerencia essa camada.](figuras/01-o-fato.png)

_Antes, quem construía o agente mantinha três camadas; agora a AWS gerencia essa camada._

Em 1º de dezembro, a Anthropic anunciou o preview do Claude Managed Agents for Amazon Bedrock. Segundo a AWS, clientes do Amazon Bedrock já podem criar e executar agentes autônomos de longa duração, e a própria AWS opera o serviço e processa os dados.

Antes, quem construía um agente precisava escrever e manter três coisas: o loop que chama o modelo e executa as ferramentas, o ambiente seguro onde essas ferramentas rodam e o controle do estado da conversa entre as etapas. Com o serviço, essa camada passa a ser gerenciada na AWS. As ferramentas continuam rodando em um ambiente que você controla, e os controles da AWS que você já usa continuam valendo.

## Por que isso importa

![O ciclo do agente: o modelo pede uma ferramenta, ela roda e devolve o resultado, e o ciclo](figuras/02-por-que-isso-importa.png)

_O ciclo do agente: o modelo pede uma ferramenta, ela roda e devolve o resultado, e o ciclo_

Um agente é um modelo de IA que trabalha em etapas, usando ferramentas como executar um comando, ler um arquivo ou chamar uma API. Uma única chamada ao modelo responde uma mensagem. Já o agente precisa de várias chamadas, e o ciclo que se repete até a tarefa terminar é chamado de agent loop: sua aplicação envia a tarefa ao modelo, o modelo decide o próximo passo e pede uma ferramenta, a ferramenta roda e devolve o resultado, e esse ciclo se repete quantas vezes a tarefa exigir.

O modelo não guarda memória entre as chamadas. Por isso, a cada etapa, a conversa inteira vai de novo: a tarefa, cada pedido de ferramenta e cada resultado. Gerenciar essa conversa é uma das partes do trabalho de quem constrói o agente.

Um protótipo costuma funcionar bem na máquina de quem o escreveu. Para rodar de forma confiável em produção, a equipe precisa escrever código para chamar o modelo, executar as ferramentas em um ambiente isolado, guardar a conversa entre as etapas e mostrar o progresso ao usuário. Quase todo time escreve esse mesmo código, que não é específico do negócio e precisa de manutenção sempre que o modelo ou as ferramentas mudam. É esse trabalho repetido que o serviço assume.

## Agent: a definição do agente

O agent é a definição do agente. Ele reúne o modelo Claude que será usado, as instruções (o system prompt, que descreve como o agente deve se comportar) e a lista de ferramentas que ele pode acionar.

Você cria essa definição uma vez. Cada mudança de configuração gera uma versão nova, o que permite saber o que mudou depois, algo útil quando um agente se comporta de um jeito diferente do esperado. Exemplo: você cria um agente de redação técnica com instruções de tom e sem ferramentas externas. Semanas depois, troca uma instrução. A página do agente mostra a versão anterior e a nova, e você compara o que mudou.

## Environment: onde as ferramentas rodam

O environment é o lugar onde as ferramentas do agente executam. Há duas opções: o Amazon Bedrock AgentCore runtime, um ambiente de execução que a AWS gerencia para você, ou um computador ou servidor seu. Você escolhe o environment ao iniciar a sessão.

A escolha define o que o agente alcança. Um comando que roda no AgentCore runtime usa o ambiente da AWS e o papel IAM do runtime. Um comando que roda na sua máquina enxerga os arquivos, a rede e as credenciais dela. Por isso, essa escolha é uma decisão de segurança, não só de comodidade.

## Session e events: a conversa e o progresso

A session é uma conversa com um agente, e ela guarda o histórico entre as mensagens. Por isso você pode fazer perguntas de acompanhamento sem repetir o contexto. Para cada tarefa, abre-se uma sessão nova, que começa vazia. Esse isolamento evita que o contexto de um trabalho vaze para outro.

Os events são as mensagens trocadas com a sessão. Sua tarefa entra como um evento, e a sessão responde com eventos de progresso, como cada chamada de ferramenta e as respostas do agente. Você pode acompanhar tudo em tempo real ou listar os eventos depois, o que ajuda a revisar o que o agente fez.

## Onde o tool runner roda

O tool runner é o processo, dentro do environment, que executa as ferramentas do agente, como comandos de shell e edição de arquivos. Ele é o que roda o trabalho de verdade, e por isso o seu cuidado com ele é o mesmo que você teria com um script seu rodando na mesma máquina.

No AgentCore runtime, o serviço inicia um container novo para cada sessão na sua conta AWS. Cada sessão tem o próprio container, o que mantém as sessões isoladas, e você não administra servidores. O tool runner então se conecta de saída ao serviço e recebe as chamadas de ferramenta por essa conexão. Você não abre portas de rede para ele.

Em compute próprio, você roda o tool runner em qualquer máquina que execute a imagem de container ou o binário, como Amazon EC2, Amazon ECS, Amazon EKS, AWS Lambda MicroVMs ou o seu notebook. Sua aplicação pede uma ativação para a sessão e inicia o tool runner com ela. Você inicia um tool runner para cada sessão, antes da primeira mensagem. Essa opção faz sentido quando o agente precisa de arquivos ou ferramentas que existem só naquela máquina. Nesse caso, deixe fora do alcance dela tudo o que a tarefa não precisa.

## Quem aprova cada ferramenta

Para as ferramentas embutidas e as do tipo MCP, você escolhe o controle de acesso de cada uma. O padrão é Auto, em que um modelo Claude revisa a chamada antes de ela rodar. As outras opções são Always ask, que exige sua aprovação em cada chamada, Always allow, que libera a ferramenta sem revisão, e Always deny, que bloqueia.

O controle por ferramenta permite, por exemplo, deixar a leitura de arquivos em Always allow e exigir aprovação para a escrita. Mas lembre: a revisão e a aprovação decidem se a chamada roda. Depois que ela roda, o comando faz o que o usuário do executor permitir.

- Auto (padrão): um modelo Claude revisa a chamada antes de ela rodar.
- Always ask: cada chamada espera a sua aprovação.
- Always allow: a ferramenta roda sem revisão.
- Always deny: a ferramenta fica bloqueada para o agente.

## Os três tipos de ferramenta

![Os três tipos de ferramenta do agente, cada um executado por um lugar diferente.](figuras/08-os-tres-tipos-de-ferramenta.png)

_Os três tipos de ferramenta do agente, cada um executado por um lugar diferente._

O agente pode usar três tipos de ferramenta, e cada um é executado por um lugar diferente. Saber quem roda cada tipo ajuda a decidir onde ficam os dados e as credenciais.

As ferramentas embutidas rodam comandos de shell e leem, escrevem, editam e buscam arquivos, sempre no tool runner. As ferramentas customizadas são código que você escreve, como uma consulta ao seu banco de dados. Nesse caso, quem executa é a sua aplicação, e a sessão espera até você devolver o resultado. As ferramentas MCP usam servidores MCP colocados atrás do Amazon Bedrock AgentCore Gateway, um recurso do Amazon Bedrock AgentCore dentro da sua conta AWS. O serviço chama o gateway, e não o tool runner, e assina cada chamada com o papel do agente. Assim, não há segredos de cliente para gerenciar. Cada destino atrás do gateway, como um servidor MCP, uma função AWS Lambda ou um conector gerenciado, aparece para o agente como uma ferramenta. O gateway também pode aplicar as próprias políticas a cada chamada que recebe.

- Ferramentas embutidas: comandos de shell e arquivos, executados pelo tool runner.
- Ferramentas customizadas: código seu, executado pela sua aplicação.
- Ferramentas MCP: servidores MCP atrás do AgentCore Gateway, chamados pelo serviço com o papel do agente.

## Agentes em equipe e memória entre sessões

Algumas tarefas rendem mais com agentes de funções diferentes, como um que escreve um rascunho e outro que o revisa. Para isso, você define um agente coordenador e lista os agentes que ele pode chamar. O coordenador envia a cada agente a sua parte da tarefa, e cada um trabalha com as próprias instruções e ferramentas, na mesma sessão e no mesmo tool runner. Um coordenador pode chamar até 20 agentes, e esses agentes não podem chamar outros agentes.

Uma sessão guarda o próprio histórico, mas uma sessão nova começa vazia. Para levar informação de uma sessão para a seguinte, existe o memory store, um conjunto de arquivos de texto com memórias, como preferências de um usuário ou o que uma execução anterior aprendeu. Você cria o memory store uma vez, adiciona as ferramentas de memória ao agente e anexa o store à sessão. O agente lê e grava memórias durante a sessão, e qualquer sessão posterior com o mesmo store pode lê-las. O agente decide quando salvar uma memória, e você também pode colocar nelas conteúdo seu.

## Segurança, dados e observabilidade

O serviço funciona com os controles da AWS que você já usa. Só papéis IAM podem chamar a API, e as requisições são assinadas com AWS Signature Version 4. Não há chave de API separada para gerenciar. As políticas IAM decidem quem pode criar agentes, iniciar sessões ou ler eventos, até o nível de um agente ou de uma sessão específica.

As chamadas ao modelo rodam com o papel da sessão, que é o papel do agente por padrão. Por isso aparecem no AWS CloudTrail da sua conta, e o registro de invocação do Amazon Bedrock pode gravar cada chamada com o ID da sessão. Cada chamada de ferramenta e cada resposta do agente vira um evento da sessão, o que permite revisar o que ele fez. No AgentCore runtime, os logs do tool runner vão para o Amazon CloudWatch Logs da sua conta.

Sobre dados, a AWS é a processadora. Transcrições de sessões, eventos e memory stores ficam guardados até você apagá-los, e isso é o que permite ao agente manter contexto entre as etapas. As configurações de retenção que você já tem no Amazon Bedrock valem para as entradas e saídas do modelo. O conteúdo armazenado é criptografado em repouso. Se quiser usar uma chave própria do AWS Key Management Service (AWS KMS) para o conteúdo de um projeto, defina a chave no projeto antes do primeiro agente, sessão ou memory store.

## Os números

Estes são os números que aparecem na configuração e nos limites do serviço. Cada um tem um significado próprio, e nenhum deles mede desempenho ou custo total de um agente.

- 13 ferramentas: é o total que o agente recebe quando o Claude built-in tools está ligado no console.
- 6 ferramentas de comando e arquivo (bash, read, write, edit, glob e grep): vêm em Auto, ou seja, cada chamada é revisada por um modelo Claude antes de rodar.
- 7 ferramentas de memória: vêm em Always allow no console.
- 20 agentes: é o limite de agentes que um coordenador pode chamar, e esses agentes não chamam outros.
- 1 tag, ManagedAgentsExecutionRole com o valor enabled: é o que o papel IAM do agente precisa ter. O número mede exigência de configuração, não tamanho de uso.

## O que muda para você

Com o serviço, o seu código deixa de montar o loop. Ele envia mensagens para a sessão e lê os eventos que mostram o andamento. Você ainda pode orientar o agente enquanto ele trabalha ou interrompê-lo. O cache de prompt, que reaproveita trechos repetidos da conversa, já vem embutido, e você não precisa implementá-lo.

O que continua sendo seu é a definição do que o agente deve fazer, quais ferramentas ele recebe e qual é o critério de um bom resultado. Também continuam sendo seus o controle de acesso de cada ferramenta e as permissões dos arquivos, da rede e das credenciais que o tool runner alcança.

Exemplo: sua equipe quer um agente que lê um repositório e escreve notas de versão a partir do histórico do git. Antes, seriam semanas de código de loop e de execução. Agora, a equipe escreve as instruções, dá ao agente acesso só ao repositório e deixa a ferramenta de escrita em Always ask, para revisar cada alteração antes de ela ser feita.

## Preço e disponibilidade

Não há cobrança separada pelo próprio serviço. O uso dos modelos Claude segue a tabela de preços já existente do Amazon Bedrock. Os recursos AWS que a sessão cria ou usa têm preço próprio, como o AgentCore runtime pelo tempo em que as sessões rodam e o Amazon S3 pelos arquivos guardados. Tudo é cobrado pela sua conta AWS.

O preview está disponível apenas em algumas regiões da AWS.

## Antes de começar

Antes de criar o primeiro agente, você precisa de três coisas. Elas são pré-requisitos, e a falta de qualquer uma impede o restante do passo a passo.

- Uma conta AWS em uma região onde o preview está disponível.
- Um papel IAM com permissões para usar o Claude Managed Agents. A documentação lista as permissões necessárias.
- Uma imagem de container do tool runner em um repositório privado do Amazon Elastic Container Registry (Amazon ECR), na mesma região. Para criar o repositório e enviar a imagem, siga a seção Create the repository and push the image da documentação. Depois, a imagem é usada pelo Quick create runtime, ou você pode usar um runtime existente.

## O que fazer hoje

Os passos abaixo criam um agente de redação técnica e uma sessão que roda dois comandos de shell, para você ver o loop funcionando.

1. Abra o serviço: no console do Amazon Bedrock, escolha Agent solutions e depois Claude Managed Agents. Resultado esperado: a página lista seus agentes, sessões e memory stores. Escolha Create agent and session.
2. Escolha o template: selecione o template Technical writer, que preenche nome, modelo, system prompt e descrição. Dê ao agente o nome getting-started-demo. Resultado esperado: o modelo aparece como Claude Sonnet 5.5. Você pode editar o system prompt se quiser outro comportamento.
3. Confira as ferramentas: deixe Claude built-in tools ligado, o que dá 13 ferramentas ao agente. Deixe AgentCore Gateway desligado e Multiagent vazio. Resultado esperado: as 6 ferramentas de comando e arquivo aparecem em Auto e as 7 de memória em Always allow.
4. Defina a permissão: em Permission, escolha Create default role se você não tem papel ainda, ou Use another role, que precisa confiar no Amazon Bedrock e ter a tag ManagedAgentsExecutionRole com o valor enabled. Clique em Next. Resultado esperado: a etapa de sessão abre.
5. Configure a sessão: dê um nome à sessão e uma mensagem inicial, como pedir que o agente rode uname -a e df -h e descreva a máquina. Em Environment, escolha AgentCore Runtime e selecione um runtime existente ou Quick create runtime. Clique em Next. Resultado esperado: a etapa de revisão mostra as configurações escolhidas.
6. Crie e acompanhe: confira as configurações e escolha Create agent and session. Resultado esperado: a sessão mostra Running enquanto o agente trabalha na mensagem inicial, e Idle quando ele termina e aguarda a próxima mensagem.
7. Pegue o código de envio: na página do agente, escolha View invocation code para ver o trecho pronto em Python, TypeScript ou Java.

## Enviar uma tarefa por código

O console cria agentes e sessões, mas não mostra as respostas do agente. Para ver o fluxo completo, envie a tarefa por código e imprima a resposta. O trecho abaixo usa o SDK da Anthropic com o cliente do Amazon Bedrock, que assina as requisições com as suas credenciais AWS. Ele abre uma sessão nova para o agente que você criou, envia uma tarefa, pede sua aprovação para as chamadas que o Auto pausar e imprime a resposta ao final.

Antes de rodar, troque os dois valores entre sinais de menor e maior: o ID do agente, que está na página do agente, e o ARN do seu AgentCore Runtime.

```
# pip install "anthropic[bedrock]"
from anthropic import AnthropicBedrock

client = AnthropicBedrock(aws_region="us-west-2")

# The session runs as the agent's IAM role by default.
session = client.beta.sessions.create(
    agent="<agent ID from the agent's page>",
    environment_id="<your AgentCore Runtime ARN>",
)

with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[{"type": "user.message", "content": [
            {"type": "text", "text": "Run uname -a and df -h and describe this machine."}]}],
    )
    for event in stream:
        if event.type == "agent.message":
            for block in event.content:
                if block.type == "text":
                    print(block.text, end="")
        elif event.type == "agent.tool_use" and event.evaluated_permission == "ask":
            # Auto paused this call for your approval
            answer = input(f"\nAllow {event.name}? [y/N] ")
            client.beta.sessions.events.send(
                session.id,
                events=[{
                    "type": "user.tool_confirmation",
                    "tool_use_id": event.id,
                    "result": "allow" if answer.lower() == "y" else "deny",
                }],
            )
        elif event.type == "session.status_idle":
            if event.stop_reason.type != "requires_action":
                break
        elif event.type == "session.status_terminated":
            break
```

## O que conferir

Antes de confiar em um agente, confira estes pontos. Eles separam o que o serviço garante do que continua sendo responsabilidade sua.

- Auto não é uma barreira absoluta: um modelo Claude revisa a chamada antes de ela rodar, mas o comando, depois de liberado, faz o que o usuário do executor permitir. O executor não limita o que um comando faz. Dê só os arquivos, a rede e as credenciais que a tarefa precisa.
- Compute próprio exige um tool runner por sessão, iniciado antes da primeira mensagem. Esse tool runner usa um papel IAM cuja única permissão é bedrock:CreateAnthropicSessionConnection.
- O papel de uma sessão não pode ser trocado depois que a sessão é criada. Um papel diferente só pode ser usado se quem chama tiver iam:PassRole sobre ele.
- Histórico, eventos e memory stores persistem até você apagá-los. Defina a política de retenção antes do primeiro agente.
- O agente de memória grava o que decide. Se ele guardar informação sensível, ela ficará no store até a exclusão.
- A AWS cobra a imagem do tool runner no Amazon ECR e os logs no Amazon CloudWatch Logs mesmo sem sessão rodando, até você apagá-los.
- No modelo, use um ID de inference profile da sua região: us. (exemplo: us.anthropic.claude-sonnet-5-5) nas regiões dos EUA, eu. (exemplo: eu.anthropic.claude-sonnet-5-5) nas regiões da UE, ou global. (exemplo: global.anthropic.claude-sonnet-5-5).
- O preview está em regiões selecionadas, então confirme a região antes de criar qualquer recurso.

## Glossário

- Agent loop: o ciclo em que o modelo pede uma ferramenta, recebe o resultado e repete até concluir a tarefa.
- System prompt: as instruções fixas que definem como o agente deve se comportar.
- Agent: a definição do agente, com modelo, instruções e ferramentas.
- Environment: o lugar onde as ferramentas do agente executam.
- Session: uma conversa com um agente, que guarda o histórico entre as mensagens.
- Events: as mensagens trocadas com a sessão, incluindo o progresso e as chamadas de ferramenta.
- Tool runner: o processo que executa as ferramentas do agente no environment.
- Ambiente isolado: um lugar onde os comandos do agente não mexem no resto do sistema.
- IAM (AWS Identity and Access Management): o sistema de papéis e permissões da AWS.
- MCP (Model Context Protocol): um padrão para conectar ferramentas externas a modelos de IA.
- Memory store: um conjunto de arquivos de texto que leva memórias de uma sessão para a seguinte.
- Cache de prompt: reaproveitamento de trechos repetidos da conversa para processar menos texto a cada chamada.

## Para onde ir depois

- Repita o passo a passo com outra tarefa e compare a resposta com o que o agente fez nos eventos da sessão.
- Mude uma ferramenta de Auto para Always ask e veja como a aprovação aparece no código.
- Experimente adicionar um memory store ao agente e rode duas sessões seguidas para ver o que a segunda consegue ler.
- Depois, teste uma ferramenta customizada ou conecte um destino pelo AgentCore Gateway.

## Além do vídeo

- Resposta de exemplo do agente sobre a máquina de teste, com arquitetura, versão do kernel e uso de disco.
- Repositório de exemplos com os casos trabalhados e o guia de início rápido do serviço.
- Lista das permissões IAM exigidas para usar o Claude Managed Agents, detalhada na documentação.
