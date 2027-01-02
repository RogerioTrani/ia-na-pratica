# Hatchet: tarefa que falha pode ser repetida com um clique

_2027-01-02 · reportagem_

Você vai entender como uma plataforma de tarefas em segundo plano que guarda o histórico de cada execução trata uma falha de forma diferente de uma fila que apaga a tarefa quando ela termina. A explicação percorre o caminho do Hatchet: o Postgres como camada de durabilidade, o monitoramento no painel web, a volta de um fluxo durável ao último checkpoint e os controles de prioridade, rate limit e concorrência que seguram a operação em escala. Cada comparação com Celery, BullMQ, Temporal, DBOS, Airflow, Prefect e Dagster vem com o critério que a usa, incluindo o preço em recursos que a durabilidade cobra. Depois de ler, você instala a CLI local, levanta o servidor e monta a lista de avaliação que decide se a plataforma serve para a sua automação com IA.

## O contexto

![Uma automação com IA tem vários trechos: cada um pode levar segundos ou minutos.](figuras/01-o-contexto.png)

_Uma automação com IA tem vários trechos: cada um pode levar segundos ou minutos._

Uma automação com IA raramente é um passo só. Um agente lê uma fonte, chama um modelo, grava um resultado e dispara o passo seguinte, e cada um desses trechos pode levar segundos ou minutos. Quando o terceiro falha, a pergunta deixa de ser técnica e vira contábil: o que já rodou, com quais dados de entrada, e o que acontece se aquilo rodar de novo.

A resposta depende de uma decisão de arquitetura que a maioria das filas toma no dia zero: guardar ou não a execução depois que ela sai da fila. Se o registro some junto com a tarefa, quem opera herda a tarefa de reconstruir o estado à mão, consultando logs espalhados ou reprocessando dados sem saber o que já foi aplicado.

O Hatchet entra nesse espaço como uma plataforma de código aberto que mantém o histórico de todas as execuções até um período de retenção definido por quem opera, usando o Postgres como camada de durabilidade. Com esse registro, uma falha no meio do caminho deixa de ser um buraco e passa a ser um ponto conhecido, com entrada visível e motivo de erro anotado, de onde se pode recomeçar.

Fonte: <https://github.com/hatchet-dev/hatchet>

## O que é o Hatchet

O Hatchet é um motor de orquestração para três tipos de carga: tarefas em segundo plano, agentes de IA e fluxos duráveis. Tarefa em segundo plano é o trabalho que roda fora do pedido do usuário, como processar um arquivo enviado num formulário. Agente de IA é um programa que executa passos em sequência. Fluxo durável é aquele que continua de onde parou, mesmo depois de uma falha no meio.

A plataforma aceita aplicações escritas em Python, TypeScript, Go e Ruby, e funciona como serviço no Hatchet Cloud ou em máquina própria, no caminho de self-hosting. O pacote de recursos cobre enfileiramento, retentativas automáticas, durabilidade, monitoramento em tempo real, alertas e logs, o que coloca o Hatchet na categoria de plataforma completa, e não de biblioteca de fila que resolve só a entrega da mensagem.

Tecnicamente, o que separa o Hatchet de outras soluções é o uso do Postgres como camada de durabilidade tanto para o runtime de tarefas quanto para o sistema de observabilidade. Uma banco só guarda a fila, o histórico e os dados que o painel lê, o que simplifica a operação e torna o self-hosting mais direto do que em arquiteturas que dependem de broker, banco de métricas e armazenamento de histórico separados.

O projeto se apresenta como opção para sistemas que exigem corretude, confiabilidade, escalabilidade horizontal e observabilidade, e descreve o próprio código como engine para rodar tarefas de longa duração. A licença é MIT, o que significa usar, modificar e redistribuir dentro dos termos desse tipo de licença aberta.

Fonte: <https://github.com/hatchet-dev/hatchet>

## Por que guardar o histórico muda o trabalho

Um broker como Redis ou RabbitMQ segura a tarefa enquanto ela está na fila e enquanto roda; depois disso, ela desaparece. O Hatchet persiste o histórico de todas as execuções até o período de retenção que você define, e essa escolha tem efeito prático direto: dá para abrir uma execução de ontem, ver o input que ela recebeu e ler o motivo pelo qual falhou.

Esse registro é o que sustenta o monitoramento e a depuração. Sem histórico, a equipe acaba escrevendo ferramenta administrativa própria para recuperar tarefas que falharam e saíram da fila, trabalho que a documentação do Hatchet descreve como consequência comum de operar filas tradicionais em escala. Com histórico, a consulta existe na plataforma e aparece no painel.

A retenção é um fator de custo, não um botão de liga e desliga. Guardar mais execuções significa mais linhas no Postgres, mais disco e mais trabalho de banco; o período definido por você decide até onde a inspeção vai antes de os dados serem descartados.

Fonte: <https://github.com/hatchet-dev/hatchet>

## Replay: repetir uma tarefa que falhou

Repetir uma execução que falhou é a parte mais concreta da promessa de durabilidade. No Hatchet, o caminho passa pelo histórico persistido de todas as execuções, que sustenta o monitoramento e a depuração da falha.

1. Abra o painel web do Hatchet e localize a execução que falhou; você deve ver a tarefa na lista de execuções.
2. Entre nos detalhes dessa execução; ali aparecem o input, que são os dados de entrada, e o motivo da falha.
3. Abra o painel web e localize a execução que falhou no histórico, base da depuração.
4. Confirme que a execução segue registrada no histórico da plataforma, com o estado de cada etapa disponível para inspeção.

Fonte: <https://docs.hatchet.run>

## Fluxos duráveis e a volta ao último checkpoint

Num fluxo durável, a retomada segue outra lógica. Checkpoint é o ponto salvo onde o fluxo pode recomeçar sem refazer os passos anteriores. Se o worker, que é o processo que executa a tarefa, cai no meio do caminho, a plataforma retoma do último checkpoint e não roda de novo os passos que já tinham terminado, o que evita refazer trabalho e duplicar ações.

O preço dessa garantia aparece no código. O trecho entre um checkpoint e outro precisa ser determinístico, ou seja, produzir o mesmo resultado a cada execução. Numa tarefa comum isso não é exigência; num fluxo que pode ser retomado, um passo que depende de hora atual, de sorteio ou de consulta externa não controlada pode levar a um resultado diferente na retomada, e é isso que a exigência de determinismo protege.

A plataforma combina essa retomada com condições de pausa e retomada mais ricas: `durable sleep` para o fluxo dormir por um período e continuar depois, `event waits` para esperar um evento chegar, e a combinação das duas. As `durable tasks` convivem com DAGs, que são grafos acíclicos dirigidos usados para pipelines de dados e fluxos simples, e a documentação mantém um guia próprio para escolher entre os dois modelos.

Para o dia a dia, a diferença é esta: retentativa automática repete a mesma tarefa do zero, enquanto fluxo durável continua uma execução que já avançou. Workflows longos e tolerantes a falhas se recuperam de erros sem recomeçar a sequência inteira, que é o comportamento desejado quando um passo caro ou não repetível já aconteceu.

Fonte: <https://docs.hatchet.run/v1/durable-tasks>

## Hatchet diante de Celery e BullMQ

Celery e BullMQ são filas de tarefas que trocam durabilidade por throughput. A tarefa persiste no broker, tipicamente Redis ou RabbitMQ, enquanto executa, e não persiste depois disso, como descreve a comparação publicada no repositório do Hatchet. Sem estado intermediário persistente, fica difícil montar fluxos complexos e fica difícil recuperar e repetir tarefas que falharam e saíram da fila.

O Hatchet se apresenta como fila de tarefas durável: guarda o histórico de todas as execuções até o período de retenção, e com isso entrega monitoramento, depuração e os recursos de tarefa durável no mesmo lugar. A escolha real entre os dois modelos é quanto vale cada um desses benefícios na sua operação, porque a durabilidade não vem de graça.

O ponto de atrito é o custo em recursos. Uma fila montada sobre Redis ou RabbitMQ chega a um volume bem maior de tarefas por segundo do que o Hatchet, que tem overhead nas features de durabilidade. Quem hoje opera Celery ou BullMQ numa carga simples e altíssima tem pouco a ganhar trocando de ferramenta só pelo histórico, e muito a perder em consumo.

Fonte: <https://docs.celeryq.dev/en/main/getting-started/introduction.html>

## Hatchet diante de Temporal e DBOS

Temporal e DBOS pertencem à categoria de plataformas de execução durável, o mesmo nicho das `durable tasks` do Hatchet. A comparação do projeto afirma que esse recurso funciona como substituto direto de workflows escritos para Temporal ou DBOS.

O que a plataforma diz somar ao modelo é observabilidade ponta a ponta dos fluxos duráveis via OpenTelemetry, monitoramento e logs, além de recursos de operação em escala como rate limiting, roteamento complexo e controle de slots no nível do worker. Multi-tenancy, usuários e papéis vêm prontos, sem montagem extra.

A diferença de posicionamento está no escopo. Em vez de só executar duravelmente, o Hatchet pode funcionar como fila de uso geral, como orquestrador baseado em DAG, como motor de execução durável, ou como os três juntos, o que permite a um time concentrar processamento assíncrono e tarefas de segundo plano numa única plataforma.

Fonte: <https://github.com/hatchet-dev/hatchet>

## Hatchet diante de Airflow, Prefect e Dagster

Airflow, Prefect e Dagster são plataformas baseadas em DAG, pensadas em geral para engenheiros de dados e não desenhadas para rodar como parte de uma aplicação de alto volume. Elas costumam ter latência maior e custo maior, e o principal argumento de venda delas são as integrações com repositórios de dados e conectores já prontos.

O recorte que decide a comparação é o seu trabalho. Se a ideia é usar um framework de DAG, escrever as próprias integrações e funções e exigir throughput acima de 100 tarefas por segundo, o projeto aponta o Hatchet como caminho. Se a necessidade são outros repositórios de dados e conectores funcionando de saída, as plataformas de DAG permanecem a escolha.

Uma confusão frequente é tratar os dois mundos como equivalentes porque ambos organizam passos em grafo. Orquestrador de dados serve a pipelines com conectores e janelas de execução; motor de tarefas de aplicação serve a cargas disparadas por usuário, evento e webhook, com exigência de latência baixa e retomada por worker.

Fonte: <https://github.com/hatchet-dev/hatchet>

## Controles de escala, gatilhos e operação

Uma plataforma de tarefas se julga pelos controles que oferece quando a carga sobe. Os itens abaixo são os recursos listados na documentação e no repositório do Hatchet, com o problema que cada um resolve; eles valem para a plataforma como um todo, e não como garantia de desempenho num hardware específico.

Vale ler a lista com a sua carga em mente: rate limiting e concorrência protegem APIs de terceiros e limites de modelo, enquanto prioridade e slots protegem a máquina que executa. Roteamento por labels e afinidade é o que permite separar worker caro de worker comum num mesmo cluster.

- Tarefas em segundo plano avulsas são definidas como funções simples, nos modos `fire-and-forget` e `fire-and-wait`, este último com subscriptions para acompanhar o resultado.
- Políticas de retentativa são flexíveis e configuráveis, com `exponential backoff` opcional para espaçar as tentativas em vez de martelar o serviço que falhou.
- Prioridade coloca tarefas críticas na frente de tarefas que não são sensíveis a latência, como jobs de backfill.
- Rate limiting protege APIs de terceiros e pode impor limites por usuário com `dynamic rate limits`.
- Agendamento por cron jobs e por scheduled runs executa tarefa em um ponto futuro definido.
- Roteamento de tarefa usa condições estritas com `worker labels` ou regras ponderadas mais complexas com `worker affinity`.
- Slots de worker limitam quanto trabalho cada worker pode assumir, impedindo que um processo aceite mais do que suporta.
- Agendamento justo usa políticas de concorrência para fixar limite de tarefas simultâneas com base em chaves dinâmicas.
- Disparo por evento e listeners montam sistemas orientados a evento e altamente distribuídos, e disparo por webhook aciona tarefas a partir de fontes de dados a montante.
- Pausa e retomada complexas combinam `durable sleep` e `event waits`.
- Observabilidade inclui painel web em tempo real com alertas, monitoramento e logs, OpenTelemetry com coletor embutido ou destino externo, e métricas Prometheus.
- Multi-tenancy vem por padrão, de forma que uma instância do Hatchet atende múltiplos times, com gestão de usuários e papéis.

Fonte: <https://docs.hatchet.run>

## Os números do projeto

- Até 10 mil tarefas por segundo é o limite até o qual o Hatchet foi load-tested, segundo a equipe do projeto; o número vale para as condições daquele teste e não é teto garantido no seu hardware nem no seu padrão de acesso ao banco.
- Mais de 100 tarefas por segundo é a faixa em que a comparação do projeto recomenda o Hatchet em vez de um framework de DAG, e é condição de uso, não medida de pico.
- Redis e RabbitMQ, usados como broker por filas tradicionais, chegam a um volume bem maior de tarefas por segundo, ao preço de não manter o histórico depois da execução.
- 9,1 mil estrelas, 617 forks e 27 watchers descrevem o interesse do público no repositório no momento da coleta; nada disso mede qualidade, throughput ou custo.
- 4.210 commits é o total do histórico do repositório, um indicador de atividade de desenvolvimento, sem relação com desempenho em produção.
- Licença MIT define as condições de uso, modificação e redistribuição do código aberto.
- Python, TypeScript, Go e Ruby são as linguagens de aplicação suportadas pela plataforma.

Fonte: <https://github.com/hatchet-dev/hatchet>

## Instalar a CLI e rodar no próprio servidor

O caminho oficial mais rápido para rodar localmente é instalar a Hatchet CLI, disponível para MacOS, Linux ou WSL, e levantar o servidor por ela. A CLI exige Docker instalado na máquina para funcionar, então essa é a dependência que precisa existir antes do primeiro start.

Mesmo para quem pretende se hospedar sozinho, a recomendação do projeto é criar conta no Hatchet Cloud primeiro, para ver a plataforma completa já implantada e saber com que arranjo de recursos e painel você vai trabalhar. A versão administrada acrescenta autoscaling e planos pay-as-you-go, implantações multi-região, SSO e desempenho melhor em monitoramento, logs e observabilidade.

1. Instale o Docker na máquina, consultando a página oficial de início; sem ele a CLI não sobe o servidor local.
2. Rode o comando de instalação da CLI e confirme com `hatchet --version`: a saída mostra a versão da ferramenta, o que prova que a instalação está no PATH.
3. Suba o servidor com `hatchet server start`; o resultado esperado é o Hatchet rodando localmente, com painel e API disponíveis para conectar workers.
4. Consulte a documentação de self-hosting para a configuração de produção, onde entram banco e implantação; o guia fica em https://docs.hatchet.run/self-hosting.

```
curl -fsSL https://install.hatchet.run/install.sh | bash
hatchet --version
hatchet server start
```

Fonte: <https://docs.hatchet.run/self-hosting>

## Como funciona na prática

![Na fila comum o estado se perde; no fluxo durável a retomada volta ao último ponto salvo.](figuras/12-como-funciona-na-pratica.png)

_Na fila comum o estado se perde; no fluxo durável a retomada volta ao último ponto salvo._

Imagine que um agente recebe um arquivo, chama uma API externa para transformá-lo e grava o resultado numa base da equipe. A fila comum entrega a tarefa ao worker, o worker conclui os dois primeiros passos e o processo cai antes de gravar. O broker não sabe mais nada: a tarefa saiu da fila e o estado intermedio vive só no log do worker, se você teve o cuidado de escrever algo.

Imagine a mesma sequência como fluxo durável. Os passos concluídos ficam registrados como checkpoints, e a retomada do worker recomeça do último ponto salvo, pulando o que já terminou. A gravação não acontece duas vezes, e o trabalho de reprocessar o arquivo não recomeça do zero.

Agora a mesma execução numa tarefa avulsa que falhou por limite de taxa da API externa. A política de retentativa com `exponential backoff` tenta de novo em intervalos crescentes, o rate limiting da plataforma espaça as chamadas para não estourar o limite do fornecedor, e a prioridade mantém essa tarefa atrás das chamadas críticas do produto. Se ainda assim ela falhar, o painel web guarda o histórico da execução, o que facilita depurar e reexecutar a tarefa.

Um detalhe que muda o desenho: um passo que lê a hora atual ou faz uma consulta externa livre entre checkpoints precisa ser determinístico, então o valor lido tem de entrar como input do fluxo, e não como leitura feita dentro do passo. Fluxo que depende de dados voláteis sem tratamento vira comportamento imprevisível na retomada.

Fonte: <https://docs.hatchet.run/v1/durable-tasks>

## Limites e o que conferir antes de confiar

Adotar uma fila durável é trocar throughput por registro, e a troca precisa ser medida na sua carga antes da decisão, não depois. Os três pontos abaixo são os que costumam aparecer depois da implantação, quando o custo já é real.

- A durabilidade consome mais recursos que uma fila montada em Redis ou RabbitMQ; antes de migrar, meça CPU, memória e carga de banco da sua carga atual e compare com o orçamento da instância onde o Postgres vai morar.
- O histórico só existe até o período de retenção definido; decida o valor com base no tempo de investigação real dos incidentes, porque uma execução descartada não volta para inspeção.
- O número de 10 mil tarefas por segundo vem do load test da equipe do projeto, nas condições dele, e não substitui um teste com o seu padrão de acesso, o seu esquema e a sua máquina.
- Código entre checkpoints precisa ser determinístico; revise os passos que leem relógio, aleatoriedade ou serviços externos sem input explícito, pois são os que produzem resultados divergentes na retomada.
- Autoscaling, planos pay-as-you-go, implantações multi-região e SSO são recursos do Hatchet Cloud; no self-hosting, esses itens exigem montagem própria.
- Os ganhos de latência e custo citados contra Airflow, Prefect e Dagster pressupõem que você escreve as próprias integrações; se o projeto depende de conectores prontos com repositórios de dados, a comparação pende para o lado oposto.
- Os recursos listados na plataforma valem para o Hatchet como produto aberto e administrado, e as variações por plano ou versão de SDK devem ser conferidas na documentação antes de virar requisito de time.

Fonte: <https://github.com/hatchet-dev/hatchet>

## Quem ganha e quem perde

Ganha a equipe que monta automações com IA e convive com fluxos de vários passos, em que uma queda no meio obriga a saber o que já foi feito. Para ela, histórico por execução, retomada por checkpoint e repetição de uma tarefa a partir do painel eliminam o retrabalho manual de reconstruir estado.

Ganha também quem quer uma plataforma só para fila de uso geral, orquestração por DAG e execução durável, principalmente em organização que precisa isolar times numa instância única, já que multi-tenancy, usuários e papéis vêm prontos. Quem precisa manter tudo em infraestrutura própria encontra no Postgres único um arranjo de operação mais simples.

Perde quem opera fila simples em volume extremo com orçamento apertado de máquina, porque a durabilidade cobra overhead e Redis ou RabbitMQ alcançam throughput bem maior. Perde também o time de dados cujo valor está no conector pronto com repositórios externos, caso em que as plataformas de DAG atendem melhor.

Fica fora do ganho quem precisa de uma conclusão de desempenho fora das condições testadas pela equipe do projeto: os números publicados descrevem o teste deles e não substituem a sua medição.

Fonte: <https://github.com/hatchet-dev/hatchet>

## O que você pode fazer hoje

1. Abra a automação com IA mais crítica da sua equipe e liste os passos que ela executa em sequência; o resultado esperado é um mapa onde dá para apontar qual passo caro ou não repetível ficaria perdido numa retomada.
2. Inclua dois pontos na lista de avaliação antes de adotar uma plataforma de tarefas: se ela guarda o histórico de cada etapa e se permite repetir a tarefa depois de uma falha, como as tarefas duráveis do Hatchet.
3. Estime o volume esperado em tarefas por segundo e compare com o patamar de teste da plataforma, que é de até 10 mil tarefas por segundo, e com o throughput bem maior que sistemas construídos sobre Redis ou RabbitMQ alcançam em comparação ao Hatchet.
4. Rode a CLI localmente com os três comandos de instalação e confirme `hatchet --version`; o resultado esperado é a ferramenta disponível na sua máquina com Docker instalado.
5. Leia a comparação oficial entre `durable tasks` e DAGs na documentação; o resultado esperado é uma decisão tomada por critério de retomada e paralelismo, não por hábito de ferramenta.
6. Abra um cookbook da documentação e reconstrua um fluxo seu, com retentativa configurada e um passo que falha de propósito; o resultado esperado é ver a execução registrada no painel com input e motivo da falha.

Fonte: <https://docs.hatchet.run/cookbooks>

## Glossário

- Tarefa em segundo plano: Trabalho executado fora do pedido do usuário, sem bloquear a resposta a ele.
- Agente de IA: Programa que executa uma sequência de passos para cumprir um objetivo, como ler, chamar um modelo e gravar resultado.
- Fluxo durável: Sequência de passos que continua de onde parou depois de uma falha, em vez de recomeçar.
- Checkpoint: Ponto salvo do fluxo onde a execução pode recomeçar sem refazer os passos anteriores.
- Determinístico: Código que produz o mesmo resultado a cada execução, requisito do trecho entre um checkpoint e outro.
- Worker: Processo que executa a tarefa; quando ele cai no meio, a retomada parte do último checkpoint.
- Broker: Sistema que guarda a tarefa enquanto ela espera e executa, como Redis ou RabbitMQ.
- Input: Dados de entrada da tarefa.
- DAG: Grafo acíclico dirigido, modelo usado para pipelines de dados e fluxos com dependências entre passos.
- Retentativa automática: Repetição automática de uma tarefa que falhou, com política configurável.
- Exponential backoff: Espaçamento crescente entre tentativas sucessivas de uma tarefa.
- Rate limit: Limite de chamadas por período, usado para proteger APIs externas ou impor teto por usuário.
- Worker affinity: Regra ponderada que escolhe quais workers recebem uma tarefa, mais flexível que a condição estrita por labels.
- Fire-and-forget: Modo de tarefa disparada sem espera de resultado; fire-and-wait espera, com subscriptions.
- Self-hosting: Rodar a plataforma na própria infraestrutura, em contraste com o serviço administrado.
- Observabilidade: Capacidade de inspecionar o que aconteceu na execução, com métricas, logs e rastreamento, como OpenTelemetry e métricas Prometheus.
- Multi-tenancy: Arranjo em que uma instância atende vários times separados, com usuários e papéis.
- Throughput: Quantidade de tarefas processadas por unidade de tempo, medida que difere de latência.
- WSL: Ambiente Linux rodando dentro do Windows, um dos sistemas suportados para a CLI.
- MIT: Licença de código aberto que define condições de uso, modificação e redistribuição.

Fonte: <https://docs.hatchet.run>

## Para onde ir depois

- Leia a documentação oficial em https://docs.hatchet.run, que o projeto aponta como fonte mais atualizada.
- Percorra os cookbooks em https://docs.hatchet.run/cookbooks para ver fluxos completos, do disparo ao resultado.
- Consulte o guia de escolha entre `durable tasks` e DAGs em https://docs.hatchet.run/cookbooks/durable-tasks-vs-dags.
- Abra o repositório em https://github.com/hatchet-dev/hatchet para ler o código e acompanhar as issues.
- Compare com a documentação de Celery em https://docs.celeryq.dev/en/main/getting-started/introduction.html e com a página do BullMQ em https://bullmq.io/, cuja documentação fica em https://docs.bullmq.io/.
- Instale o Docker a partir de https://www.docker.com/get-started se ainda não estiver na máquina onde a CLI vai rodar.
- Confira os termos da licença MIT em https://opensource.org/licenses/MIT antes de redistribuir código derivado.

Fonte: <https://github.com/hatchet-dev/hatchet>

## Além do vídeo

- Os canais de suporte listados pelo projeto: Discord para falar com mantenedores, GitHub Issues para relatar bugs, GitHub Discussions para discussões técnicas longas e o e-mail contact@hatchet.run para suporte do Hatchet Cloud, cobrança e exclusão de dados.
- O pacote npm `@hatchet-dev/typescript-sdk` e a referência da biblioteca em Go no pkg.go.dev, publicados como badges no repositório.
- Os arquivos `AGENTS.md`, `AI_POLICY.md`, `CONTRIBUTING.md`, `SECURITY.md` e `CHANGELOG.md` na raiz do repositório.
- Os arranjos de contêiner no repositório: `docker-compose.yml`, `docker-compose.infra.yml` e `docker-compose.release.yml`, além de `Caddyfile`.
- As tags do repositório: Concurrency, dag, distributed, distributed-systems, durable-execution, event-driven, fastapi, golang, nodejs, python, queue, typescript e workflow-engine.
- O pedido do projeto para quem quer contribuir avisar no canal #contributing do Discord.
- A pasta `contributing/developer-guides` e o diretório `api-contracts`, que descrevem o contrato da API em `api/v1/server`.
- O site https://hatchet.run e o portal https://cloud.hatchet.run como entradas da plataforma administrada.
