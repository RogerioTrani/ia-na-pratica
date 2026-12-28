# Time fez 10 pipelines em 28 dias úteis

_2026-12-28 · noticia_

A SnapLogic criou o SLIM, o SnapLogic Intelligent Modernizer, um conjunto de agentes de IA que refaz integrações presas em plataformas legadas como Informatica PowerCenter e IBM DataStage. Esta apostila mostra como a ferramenta funciona por dentro: as cinco fases do ciclo de migração, a esteira de agentes que analisa o export, escreve a lógica em Python e gera os pipelines validados na SnapLogic, e os controles de segurança que isolam cada migração. Você vai entender a diferença entre migração e modernização, ler os números divulgados pela empresa com o recorte certo, ver o teste interno de 35 minutos e cerca de US$ 16 em modelo, e saber o que conferir antes de confiar esses resultados no seu caso. No fim há um passo a passo para levar a ideia até um fluxo real da sua empresa e um glossário dos termos técnicos que aparecem no assunto.

## O fato

A SnapLogic, empresa de software de integração e automação empresarial e parceira avançada de tecnologia da AWS, construiu o SLIM, o SnapLogic Intelligent Modernizer: um produto que usa agentes de IA para analisar integrações legadas, gerar os equivalentes delas na plataforma SnapLogic e testar e documentar o resultado. O SLIM foi construído sobre o Amazon Bedrock e o Amazon Bedrock AgentCore, com os modelos Claude, da Anthropic, fazendo o raciocínio sobre o código.

O trabalho descrito é a automação do ciclo completo de migração de integrações, que tem cinco fases, da leitura do sistema antigo até a entrega dos novos fluxos no ambiente do cliente. A SnapLogic coloca o SLIM em produção desde meados de 2026 e vende suas soluções no AWS Marketplace.

Os números que acompanham o anúncio, até 80% menos custo e cerca de 50% menos tempo, são relato da própria SnapLogic, com base no retorno dos primeiros clientes. Isso não invalida o que a ferramenta faz, mas muda o peso de cada cifra: são resultados da casa, contados pela casa, e não uma medição externa.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Por que isso importa: o baú de fluxos parados

Integração é o caminho que um pedido percorre de um sistema para outro. Muchas empresas ainda rodam milhares desses fluxos em plataformas como Informatica PowerCenter e IBM DataStage. Essas plataformas foram construídas para data centers próprios e tarefas em lote agendadas, não para arquiteturas cloud-native nem para aplicações orientadas por IA. Ou seja, o modelo de execução delas combina com servidor local e job de madrugada, não com uma aplicação que precisa de dado agora.

O problema não é só tecnológico. Cada workflow carrega a regra de negócio: como um pedido flui de um sistema para outro, quais registros são filtrados e por quê. Boa parte dessa lógica está documentada só no próprio workflow. Enquanto ela fica presa na plataforma legada, ela bloqueia a transformação digital e mantém os dados em pipelines em lote que aplicações modernas orientadas por IA não conseguem usar com facilidade.

A consequência prática é que a empresa tem o conhecimento mais valioso dela escrito numa linguagem que só um grupo pequeno de pessoas entende, rodando numa infraestrutura que as aplicações novas não leem. Tirar isso de lá é o que a migração de integração promete fazer, e é por isso que um ganho de tempo e custo nela muda o calendário de outros projetos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Migração e modernização não são a mesma coisa

O texto oficial separa os dois termos com cuidado, e essa distinção decide o que você espera do resultado. Migração é a saída da plataforma legada: pegar o fluxo que roda no sistema antigo e colocá-lo para rodar na plataforma nova, com o mesmo comportamento. Modernização é a mudança mais ampla, o salto para pipelines cloud-native e prontos para IA.

A diferença aparece na fase de desenvolvimento. O SLIM não copia componente por componente: ele gera pipelines cloud-native que usam a semântica própria da SnapLogic, em vez de reescritas um para um dos componentes legados. Isso importa porque copiar o antigo para o novo carrega o velho junto, inclusive as limitações que motivaram a troca.

Para quem avalia a ferramenta, a pergunta correcta é qual dos dois resultados se quer. Se o objetivo é apenas sair da plataforma antiga preservando o comportamento, a comparação é com a reescrita manual. Se o objetivo é ter dados servindo aplicações modernas, o trabalho inclui decidir o que aposentar e o que reformar no caminho.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## As três tentativas que não deram conta

A ideia de automatizar essa saída do sistema antigo não é nova, e os caminhos anteriores falharam de três formas diferentes. Reescrever na mão é lento e caro: uma migração manual típica leva de 12 a 18 meses, custa milhões de dólares e depende de engenheiros que ainda conhecem a plataforma legada, um conjunto de habilidades que fica mais difícil de encontrar a cada ano. Ou seja, o gargalo envolve dinheiro e também pessoas.

As ferramentas de conversão linha a linha resolveram outra coisa: elas reproduzem os padrões legados na plataforma nova em vez de usar as capacidades nativas dela. O resultado é um sistema novo com a mesma arquitetura de vícios de antes, o que costuma aparecer depois como dificuldade de manter e de integrar.

O terceiro caminho era fazer em casa: Construir a própria infraestrutura de agentes. A opção não era viável diante dos prazos e dos recursos envolvidos, porque colocar agentes em produção significa gerenciar ciclo de vida dos agentes, acesso a ferramentas, estado e observabilidade, o que seria um produto à parte. Foi esse cálculo que empurrou a SnapLogic para um runtime gerenciado em vez de servidores próprios.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## O que o SLIM faz

A resposta do SLIM tem três movimentos. Agentes de IA leem e documentam cada integração antiga. Outros escrevem a referência em Python. Depois, um agente gera os pipelines e compara com o original. Em vez de uma pessoa passando o trabalho de mão em mão, são sessões de agente encadeadas, cada uma com uma tarefa definida.

Por baixo dessa esteira estão duas camadas da AWS. O Amazon Bedrock é o serviço que oferece os modelos de fundação, e quem faz o raciocínio, a análise de código e a geração de código são os modelos Claude, da Anthropic. O Amazon Bedrock AgentCore é a plataforma para construir, conectar e otimizar agentes em escala, com qualquer framework ou modelo; a SnapLogic usa o AgentCore runtime, a capacidade que executa cada sessão de agente em ambiente isolado e cuida de ciclo de vida, isolamento, escala e versão.

Um detalhe que costuma preocupar quem trabalha com dados sensíveis: os dados do cliente enviados ao modelo através do Amazon Bedrock não são compartilhados com o provedor do modelo e não são usados para treinar o modelo. Os metadados do cliente ficam na AWS, sob controles do AWS Identity and Access Management, e o cliente mantém controle e governança dentro dos limites da própria conta.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## As cinco fases da migração

O SLIM cobre o ciclo de migração inteiro em cinco fases. O ponto de cada uma é que a máquina faz o trabalho pesado e a empresa mantém a decisão: em nenhum momento o plano é imposto, ele é proposto para confirmação ou ajuste.

- Analisar: O SLIM recebe os exports de metadados da plataforma legada, analisa a lógica por trás de cada workflow, mapeia os fluxos de dados e documenta o ambiente existente.
- Planejar: Ele gera um plano de modernização que o cliente pode confirmar ou refinar, decidindo para cada workflow se ele será aposentado, substituído ou reformado.
- Projetar e desenvolver: O SLIM gera pipelines cloud-native na SnapLogic, usando a semântica própria da plataforma em vez de reescritas um para um dos componentes legados.
- Testar e verificar: São gerados casos de teste e dados de teste para validar o comportamento da migração, com logs de depuração e ação corretiva automatizada.
- Liberar e apoiar: O SLIM produz a documentação e acompanha o cliente na implantação nos ambientes SnapLogic dele.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## A esteira de agentes por dentro

O SLIM é uma esteira de agentes especializados. Cada etapa é uma sessão de agente rodando Claude no Amazon Bedrock; a sessão lê o export legado, analisa o comportamento e escreve o resultado como arquivos: análises, código e pipelines. O processo tem três estágios.

- Analisar o código: Um agente inventaria o export e lista as integrações dele. Depois o processo se divide em um agente por integração, e cada um documenta a regra de negócio daquela integração, seus fluxos de dados e as considerações de migração. Os agentes por integração rodam em paralelo.
- Gerar uma implementação: Também em paralelo, para cada integração, um agente escreve uma representação de referência em Python. Essa versão captura o comportamento da integração em uma forma que pode ser executada e testada antes de qualquer pipeline SnapLogic existir.
- Produzir os pipelines da SnapLogic: Um agente seguinte transforma essa implementação de referência em ativos validados da SnapLogic e os compara com o original, documentando o alinhamento e as divergências em relação ao comportamento original.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Por que a esteira não vira bagunça

Rodar vários agentes ao mesmo tempo sobre código de produção exigiria confiança, e a SnapLogic colocou quatro regras de disciplina em volta do modelo. A primeira é a orquestração determinística: a ordem das etapas é fixa em código, e o raciocínio do modelo acontece dentro de cada sessão. Com isso a esteira fica previsível, pode ser testada sem chamadas ao modelo e não adiciona custo de modelo.

A segunda é a verificação das saídas. Antes de uma etapa contar como concluída, sua saída é conferida contra regras de conclusão. Se uma integração falha, ela fica de fora das etapas seguintes e as outras continuam; uma execução que só parcialmente succeeds ainda entrega tudo o que produziu, com um resumo do que falhou.

A terceira é a transparência: Cada decisão, ou cada lacuna de dado que poderia afetar uma decisão, é documentada de forma clara, o que dá auditabilidade e governança sobre os ativos gerados. Cada etapa nos pipelines finais é rastreável até a lógica e o comportamento originais.

A quarta é o controle de concorrência: O número de sessões de agente rodando ao mesmo tempo tem teto, para que um export grande não ultrapasse a capacidade disponível no Amazon Bedrock. É a diferença entre paralelizar e estourar o limite de quem fornece o modelo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Segurança e governança: o que o SLIM pode tocar

Antes de migrar integrações, um cliente quer saber três coisas: o que o SLIM pode acessar, para onde vão os dados dele e quem controla isso. Os controles descritos no post oficial respondem camada por camada, e vale lê-los como uma lista de perguntas para fazer a qualquer ferramenta desse tipo.

- Acesso de menor privilégio: O SLIM trabalha apenas com exports de metadados e nunca se conecta aos sistemas legados.
- Propriedade dos dados: O cliente mantém a posse total dos dados e pode remover valores sensíveis dos exports antes de enviá-los.
- Isolamento de ambiente: Cada trabalho de migração roda na sua própria sessão isolada do AgentCore, em uma microVM, de modo que computação, memória e estado de processo de uma sessão ficam separados dos de todas as outras.
- Governança de ferramentas: Cada sessão roda sob uma política de menor privilégio, em que uma habilidade só usa as ferramentas que declarou, toda chamada de ferramenta é verificada antes de rodar, acesso de rede e instalação de pacotes são bloqueados, escritas ficam restritas ao diretório do projeto e comandos de shell rodam em um sandbox com as credenciais removidas.
- Controles de IAM: A camada da aplicação usa um instance profile, e o AgentCore runtime tem uma execução com permissões restritas ao que os agentes precisam.
- Gestão de segredos: As credenciais ficam guardadas no AWS Secrets Manager, não no código nem na configuração.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Como a carga de trabalho circula na arquitetura

A arquitetura do SLIM é em camadas: Ela parte dos sistemas do cliente, passa pela aplicação do SLIM e pela orquestração de agentes na AWS, e chega ao ambiente de execução do cliente, onde os novos pipelines rodam. Perceber esse desenho ajuda a entender por que o sistema antigo não é tocado diretamente.

Um fluxo de trabalho de migração acontece assim. Um engenheiro de migração envia os exports de metadados da plataforma legada. Esse engenheiro é autenticado pelo provedor de identidade do cliente, e a requisição passa pelo Amazon Route 53, pelo AWS Certificate Manager e por um Application Load Balancer. A camada da aplicação coloca o trabalho de migração em uma fila. O AgentCore runtime roda a esteira de agentes: analisa o código, gera uma implementação e produz os pipelines da SnapLogic. Os artefatos gerados ficam guardados no Amazon Simple Storage Service, e os novos pipelines são entregues ao cliente, que os executa contra as próprias fontes de dados.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Os serviços da AWS por trás do SLIM

O SLIM não usa só o modelo. A lista de serviços abaixo é a de quem sustenta uma esteira de agentes em produção, e serve como mapa para quem quiser entender o que é preciso por trás de um produto desses.

- Amazon Bedrock (Anthropic Claude): Modelos de fundação para raciocínio, análise de código e geração de código.
- Amazon Bedrock AgentCore runtime: Runtime gerenciado de agentes, com ciclo de vida das sessões, isolamento, escala e versionamento.
- Amazon Simple Storage Service (Amazon S3) e Amazon S3 Files: o S3 guarda as importações do cliente, os artefatos gerados e o estado das sessões de agente; os agentes usam o S3 Files para compartilhar arquivos durante o fluxo.
- Amazon Aurora PostgreSQL-Compatible Edition: gerenciamento de metadados e de estado.
- AWS Secrets Manager: Tratamento seguro das credenciais.
- Amazon CloudWatch: Logs, traces e métricas para observabilidade e depuração.
- IAM, Amazon Virtual Private Cloud, AWS Certificate Manager, Amazon Route 53 e Elastic Load Balancing: segurança, rede e roteamento.
- Amazon EC2 e Amazon EC2 Auto Scaling group (ASG): máquinas virtuais que hospedam a camada web.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Os números

![As reduções anunciadas: custo de migração, tempo de ponta a ponta e análise.](figuras/12-os-numeros.png)

_As reduções anunciadas: custo de migração, tempo de ponta a ponta e análise._

Os números do anúncio vêm de duas fontes diferentes misturadas no mesmo texto: a comparação com a migração manual e o retorno dos primeiros clientes. Ler cada cifra com o seu recorte é a diferença entre entender o ganho e repetir uma promessa.

- Até 80% menos custo de migração: É o que a SnapLogic reporta, comparando com a migração manual. O 'até' significa que esse valor é o melhor caso observado, não a média esperada.
- 67% menos tempo de ponta a ponta: é o número da seção de resultados do post, que também diz que a fase de análise fica 80% mais curta. A comparação é com projetos manuais de 12 a 18 meses.
- Linha de base manual: Uma migração típica leva de 12 a 18 meses e custa milhões de dólares, catalogando dependências, reescrevendo a lógica dos pipelines e testando cada workflow de um em um.
- Duração típica de projeto com o SLIM: Semanas, contra a linha de base de projetos de 6 a 8 meses. Projetos que levavam seis meses passam a levar semanas.
- Escala: Milhares de workflows de integração, do tamanho de portfólios corporativos.
- Status: Em produção desde meados de 2026.
- Entrega real de um time: Em um dos atendimentos, um time sem nenhuma experiência prévia com SnapLogic entregou 10 pipelines em produção em 28 dias úteis, ritmo que normalmente levaria vários meses com esforço manual.
- Cronograma de um cliente inicial: Corte de pelo menos 50% no prazo, com a entrega antecipada do fim do ano seguinte para janeiro, feito com o pessoal que já existia e sem consultoria de terceiros adicional.
- Os números misturam comparação com migração manual e retorno inicial de clientes, e não são medição independente.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## O teste interno: 35 minutos e cerca de US$ 16

Para dar noção do esforço de uma execução única, o post traz um teste interno. Um fluxo do Apache NiFi, com uma integração só, foi do export até os pipelines da SnapLogic em cerca de 35 minutos de tempo de agente. O uso de modelo nesse teste foi de cerca de US$ 16 no Amazon Bedrock.

A divisão dos minutos é o que torna o dado útil: ele mostra onde o tempo vai e, portanto, onde vale otimizar. O dado mede uma execução com uma integração e não representa um número de projeto real; por isso não dá para concluir que um portfólio de milhares de fluxos leve o mesmo tempo por item.

- Análise do export: Cerca de 3 minutos.
- Análise da integração: Cerca de 4 minutos.
- Implementação de referência em Python: Cerca de 11 minutos.
- Pipelines da SnapLogic: Cerca de 17 minutos.
- Custo de modelo da execução: Cerca de US$ 16 no Amazon Bedrock.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Sem construir o motor: o que o AgentCore resolve

Para levar o agente do SLIM à produção, a SnapLogic precisou resolver três problemas: executar e atualizar o agente com confiabilidade, manter a sessão de migração de cada cliente separada das outras e entender quanto cada migração custava. Os três foram resolvidos pelo runtime gerenciado.

O primeiro problema era rodar o agente. Como a SnapLogic não queria gerenciar servidores de agente, ela empacotou o agente do SLIM como imagem de container e a implantou no AgentCore runtime, fixada pelo digest da imagem. Cada atualização cria uma nova versão de runtime, e para desfazer uma mudança basta reimplantar um digest de imagem anterior. O AgentCore inicia, escala e para as sessões de agente conforme a necessidade.

O segundo problema era isolamento: Cada sessão trabalha com o código de integração e os metadados de um cliente, então cada uma roda na sua própria microVM isolada, com computação, memória e estado de processo separados de todas as outras.

O terceiro problema era visibilidade de custo. O agente do SLIM manda traces OpenTelemetry para o Amazon CloudWatch através da AWS Distro for OpenTelemetry. Cada execução de uma habilidade do agente aparece como um span de IA generativa nas visões de observabilidade de IA generativa do CloudWatch, com spans filhos para as chamadas de API da AWS que ela faz. Cada span registra o custo do modelo daquela execução, o uso de tokens, o número de turnos e o tempo da API do modelo. A própria aplicação SLIM é rastreada separadamente, pelo seu coletor OpenTelemetry.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Mais que um conversor: o SLIM como sala de aula

O SLIM vai além de um conversor pontual. Ele também funciona como ambiente de aprendizagem: os exemplos trabalhados que ele produz constroem conhecimento e confiança do time na plataforma ao longo do tempo, e é assim que os clientes passam de uma migração assistida para a autonomia.

Esse ponto muda o cálculo de contratação. Um projeto que só entrega código deixa a empresa dependente de quem o entregou; um projeto que também documenta e ensina reduz a dependência de consultorias externas e deixa o time interno capaz de dar o próximo passo.

Os primeiros usos mostram o SLIM dentro de uma cadeia maior de modernização, ao lado de ferramentas como a SnapGPT, e não como peça única. Ou seja, ele entra no meio de outras soluções que a empresa já usa, e não no lugar delas.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## O que muda para você

Se a sua empresa tem fluxos que só rodam bem porque uma pessoa específica sabe mexer neles, o ganho aqui está sobretudo em reduzir essa dependência. Um projeto que hoje depende de um especialista escasso para catalogar dependências, reescrever lógica e testar workflow por workflow passa a ter a análise e a conversão automatizadas, com a decisão humana concentrada em dois pontos: confirmar o plano de aposentar, substituir ou reformar, e conferir as divergências que a própria esteira documenta.

Isso também muda o que vale perguntar antes de começar. Como o SLIM trabalha só a partir de exports de metadados e nunca se conecta ao sistema legado, a qualidade do export define o ponto de partida do trabalho. E como cada etapa é rastreável até a lógica original, a auditoria não vira um trabalho de memória: ela pode ser feita sobre o que foi gerado.

Exemplo: Imagine um fluxo que filtra e repassa registros de um sistema antigo para outro, cuja regra está escrita apenas dentro do workflow e na cabeça de quem o mantém. Nesse cenário, o ponto de partida é o export de metadados desse fluxo, e o resultado esperado do ciclo é um pipeline na plataforma nova, com casos e dados de teste gerados, documentação pronta e um registro de onde o comportamento novo se desvia do original. O que não muda é a responsabilidade de conferir: a ferramenta produz o conteúdo, a aprovação continua sendo da empresa.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## O que fazer hoje

1. Listar onde mora a integração antiga: Levante as plataformas que a sua empresa usa, como Informatica PowerCenter ou IBM DataStage, e quantos workflows rodam nelas. Resultado esperado: um inventário do que está preso no sistema legado, que é o ponto de partida de qualquer migração.
2. Escolher um único fluxo para o primeiro teste: pegue um workflow cuja regra de negócio esteja documentada só nele. Resultado esperado: um alvo pequeno, comparável ao do teste interno descrito no post, que trata um fluxo com uma integração.
3. Gerar o export de metadados desse fluxo a partir da plataforma legada e conferir o que ele descreve. Resultado esperado: um arquivo com a lógica e os caminhos de dados do fluxo, já que o SLIM trabalha apenas com exports de metadados e nunca se conecta aos sistemas legados.
4. Remover os valores sensíveis do export antes de enviá-lo, quando fizer sentido. Resultado esperado: um export que sobe para o trabalho sem carregar dado sensível desnecessário, já que os controles de propriedade dos dados permitem essa limpeza.
5. Confirmar a região da AWS antes de estimar prazo e custo. Resultado esperado: saber quais modelos estão disponíveis no Amazon Bedrock e se o Amazon Bedrock AgentCore está disponível na região do seu caso, porque a disponibilidade de ambos varia por região.
6. Definir quem confirma o plano antes da geração: os agentes analisam e propõem, e cabe à empresa confirmar ou refinar o que aposentar, substituir ou reformar em cada workflow. Resultado esperado: uma decisão registrada antes de os pipelines serem gerados, e não descoberta depois.
7. Abrir as páginas de produto do Amazon Bedrock AgentCore e do Amazon Bedrock, que o post oficial indica como ponto de partida, e ver onde a SnapLogic é contratada, já que ela está disponível no AWS Marketplace. Resultado esperado: entender o que o runtime de agentes faz e ter o caminho formal para avaliar a ferramenta dentro da sua conta AWS.
8. Pedir os números de observabilidade junto com o orçamento: com os traces OpenTelemetry no Amazon CloudWatch dá para ver, por execução de agente, o custo do modelo, o uso de tokens, o número de turnos e o tempo da API do modelo. Resultado esperado: saber quanto cada parte da migração custa antes de ela virar surpresa na conta.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## O que conferir

Os números do anúncio são da própria SnapLogic, obtidos do retorno inicial de clientes. Trate-os como direção, não como promessa para o seu caso: o 'até 80%' de redução de custo é o melhor caso observado, e os prazos dependem de o que existe no portfólio.

A disponibilidade varia por região: Os modelos no Amazon Bedrock e o Amazon Bedrock AgentCore não estão em todas as regiões da AWS. Isso precisa ser confirmado antes de qualquer estimativa, porque muda quais modelos podem fazer a análise e a geração de código.

A entrada do trabalho são exports de metadados. Como o SLIM nunca se conecta aos sistemas legados, qualquer coisa que não esteja no export não entra na análise. Antes de confiar no resultado, confira se o export cobre a lógica e os fluxos de dados do fluxo que você quer migrar.

A falha parcial é entregue, não bloqueada. Se uma integração falha, ela fica de fora das etapas seguintes, as outras continuam e a execução entrega o que produziu com um resumo do que falhou. Isso é bom para o ritmo, mas exige leitura do resumo: um resultado completo na entrega não significa que tudo foi migrado.

As divergências são documentadas de propósito. A esteira compara os ativos gerados com o original e registra alinhamento e desvio de comportamento. Essa documentação é o insumo da revisão humana: é nela que se decide se o comportamento diferente é correção ou problema.

O conhecimento legado continua escasso. A migração depende de engenheiros que ainda conhecem a plataforma antiga, e esse conjunto de habilidades fica mais difícil de encontrar a cada ano. Isso é um argumento para fazer o trabalho cedo, e também um motivo para usar a fase de documentação como forma de transferir conhecimento para o time interno.

O SLIM aparece dentro de uma cadeia maior de modernização, ao lado de ferramentas como a SnapGPT, e não como solução única. Se a sua meta é modernização ampla, o desenho do resto da cadeia continua sendo sua decisão.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Glossário

- SLIM (SnapLogic Intelligent Modernizer): Produto da SnapLogic que usa agentes de IA para analisar integrações legadas, gerar os equivalentes na SnapLogic e testar e documentar o resultado.
- Integração: fluxo que liga sistemas e carrega lógica de negócio, como o caminho de um pedido entre sistemas.
- Migração: A saída da plataforma legada, ou seja, tirar os fluxos do sistema antigo e colocá-los na plataforma nova.
- Modernização: A mudança mais ampla, que leva para pipelines cloud-native e prontos para IA.
- Pipeline: O fluxo de dados montado na plataforma nova.
- Workflow: O fluxo de integração que roda na plataforma legada e que carrega a lógica de negócio.
- Regra de negócio: A lógica que diz como um pedido flui de um sistema para outro, quais registros são filtrados e por quê.
- Export de metadados: Arquivo com as descrições dos fluxos do sistema antigo; é a única entrada de trabalho do SLIM.
- Agente de IA: Sessão que lê uma entrada, raciocina sobre ela e produz um resultado, aqui em forma de arquivos de análise, código e pipelines.
- Amazon Bedrock: Serviço da AWS que oferece modelos de fundação, usados aqui com os modelos Claude da Anthropic para raciocínio, análise e geração de código.
- Amazon Bedrock AgentCore: Plataforma da AWS para construir, conectar e otimizar agentes em escala, com qualquer framework ou modelo.
- AgentCore runtime: Capacidade do AgentCore que executa cada sessão de agente em ambiente isolado e cuida de ciclo de vida, isolamento, escala e versão.
- MicroVM: Máquina virtual isolada, reservada para uma única sessão de migração, com computação, memória e estado próprios.
- Digest da imagem: Identificador fixo de uma versão de container, usado para travar a versão em produção e para desfazer uma atualização reimplantando a imagem anterior.
- Implementação de referência em Python: Versão do comportamento da integração escrita em Python, que pode ser executada e testada antes de existir qualquer pipeline na SnapLogic.
- Ativos validados da SnapLogic: Os artefatos finais gerados pela esteira, comparados com o original para documentar alinhamento e divergência.
- Orquestração determinística: Arranjo em que a ordem das etapas é fixa em código e o modelo decide apenas dentro de cada sessão.
- OpenTelemetry: Padrão de rastreio que registra o que cada execução fez; o agente do SLIM manda esses traces para o CloudWatch.
- AWS Distro for OpenTelemetry (ADOT): Distribuição da AWS usada para enviar os traces ao CloudWatch.
- Span: O registro de uma execução dentro do rastreio; cada execução de habilidade aparece como um span de IA generativa, com spans filhos para as chamadas de API da AWS.
- Amazon CloudWatch: Serviço da AWS de observabilidade, onde aparecem logs, traces e métricas, incluindo custo do modelo, uso de tokens, número de turnos e tempo da API do modelo.
- Token: Unidade de texto consumida por um modelo; a quantidade aparece nos registros de custo.
- AWS Secrets Manager: Serviço da AWS onde as credenciais ficam guardadas, fora do código e da configuração.
- IAM (AWS Identity and Access Management): Serviço da AWS de controle de acesso, que limita o que cada camada e cada agente pode fazer.
- Instance profile: Perfil de instância usado pela camada da aplicação para obter permissões na AWS.
- Amazon S3: Serviço de armazenamento da AWS, que guarda importações do cliente, artefatos gerados e estado das sessões de agente; o S3 Files permite aos agentes compartilhar arquivos durante o fluxo.
- Amazon Aurora PostgreSQL-Compatible Edition: banco de dados da AWS usado para gerenciamento de metadados e de estado.
- AWS Marketplace: Catálogo onde a SnapLogic vende suas soluções.
- AWS Advanced Technology Partner: Nível de parceria que a SnapLogic mantém com a AWS.
- Apache NiFi: Plataforma de fluxo de dados usada no teste interno citado, com um fluxo de uma só integração.
- SnapGPT: Ferramenta citada como parte da cadeia de modernização mais ampla em que o SLIM se encaixa.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Para onde ir depois

O caminho sugerido pelo próprio post é começar pelas páginas de produto do Amazon Bedrock AgentCore e do Amazon Bedrock, para entender o runtime gerenciado e os modelos que fazem a análise e a geração de código. Para saber mais sobre o SLIM em si, o caminho é a SnapLogic ou o AWS Marketplace, onde ela está disponível.

- Pratique o raciocínio do ciclo num papel antes de qualquer ferramenta: pegue um workflow real, escreva as cinco fases para ele, o que precisa ser analisado, o plano de aposentar, substituir ou reformar, o que seria gerado, quais testes validariam o comportamento e qual documentação sairia.
- Antes de investir em qualquer migração grande, rode a ideia num fluxo pequeno, do tamanho do teste interno descrito: um fluxo com uma integração, para você ver de perto o que entra no export e o que sai como pipeline.
- Trate a documentação como parte do plano, não como sobra: é ela que transforma um projeto entregue por fora em capacidade do time interno, que é o que faz a empresa deixar de depender de uma pessoa só.

Fonte: <https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/>

## Além do vídeo

- Os dados do cliente enviados ao modelo através do Amazon Bedrock não são compartilhados com o provedor do modelo e não são usados para treinar o modelo.
- Os metadados do cliente ficam na AWS sob controles do IAM, e o cliente mantém controle e governança dentro dos limites da própria conta.
- Cada execução de uma habilidade do agente aparece no CloudWatch como um span de IA generativa, com spans filhos para as chamadas de API da AWS que ela faz.
- A aplicação SLIM é rastreada separadamente, pelo seu próprio coletor OpenTelemetry.
- A fase de teste e verificação inclui logs de depuração e ação corretiva automatizada.
- Em comandos de shell gerados durante a execução, as credenciais são removidas e o comando roda em um sandbox.
