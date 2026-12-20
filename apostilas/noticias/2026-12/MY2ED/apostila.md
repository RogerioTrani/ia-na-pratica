# Pare de dar tarefa de mil passos ao agente

_2026-12-20 · noticia_

A AWS mostrou como delegar tarefas longas e irreversíveis a agentes de IA sem perder o controle: um método em quatro pontos (escopo, identidade, limite e observação) aplicado a um agente que remarca o voo de uma família. Depois de ler esta apostila, você entende por que um agente que acerta 99,9% de cada passo ainda fecha só cerca de 37% das tarefas de mil etapas, consegue escrever regras que um agente não consegue contornar e sabe onde aplicar cada uma das peças citadas: AWS Greenlight, AWS IAM for agents, Amazon Bedrock AgentCore Gateway, Strands Box, CloudTrail, CloudWatch Omni e AWS Assurance.

## O fato

A AWS descreveu, em publicação no site da empresa, como dar mais autonomia a agentes de IA sem perder o controle do que eles fazem. O texto acompanha uma única regra de remarcação de voo pelas quatro perguntas do método que a empresa chama de Trust in Depth e mostra três peças concretas: o AWS Greenlight, ainda em prévia, que escreve e confere as regras; o AWS IAM for agents, também em prévia, que dá identidade verificável a cada agente; e um ponto de aplicação das regras colocado fora do agente, no motor de políticas do Amazon Bedrock AgentCore Gateway ou no Strands Box, um sandbox de código aberto.

O ponto de partida da AWS é direto: O valor de um agente cresce com a responsabilidade que dá para delegar com segurança. Quando a tarefa envolve mover dinheiro, tomar decisões com consequências ou agir em nome da empresa, o que define se pode delegar é existir um mecanismo que segura o agente quando ele erra no caminho, mais do que o quão bom o modelo é em cada passo isolado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Por que um agente de mil passos falha na maioria das vezes

![99,9% de acerto por passo não garante o resultado da tarefa de 1.000 etapas.](figuras/02-por-que-um-agente-de-mil-passos-falha-na.png)

_99,9% de acerto por passo não garante o resultado da tarefa de 1.000 etapas._

Um agente de IA não entrega uma decisão só. Ele trabalha em laço: dá um passo, vê o resultado e decide o que fazer em seguida, e repete esse processo centenas ou milhares de vezes até chegar ao objetivo. Pelo caminho, pode tomar rotas diferentes para a mesma tarefa. Isso muda completamente a conta de confiabilidade, porque cada passo depende do anterior e cada erro que ninguém percebe continua trabalhando contra o resto da tarefa.

A AWS usa um número para mostrar isso. Imagine que o agente acerte cada passo em 99,9% das vezes. Parece excelente em qualquer relatório. Mas, se nenhum dos erros for pegado, uma tarefa de 1.000 etapas terminaria corretamente em cerca de 37% das vezes. O motivo é aritmético: as chances de acerto se multiplicam ao longo das etapas, então uma taxa alta por passo ainda derruba o resultado quando o número de passos é grande.

- Agentes pegam muitos dos próprios erros, mas não todos.
- Alguns passos não têm volta: Cancelar uma reserva, por exemplo, não se desfaz.
- Manter uma pessoa aprovando cada passo resolve o risco e cria outro problema: as aprovações deixam o trabalho lento e tendem a virar um carimbo, em que tudo é aprovado sem leitura.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## As quatro perguntas do Trust in Depth

A resposta da AWS não é um controle único. Ela organiza a confiança em quatro pontos ao longo da vida do agente, cada um respondendo a uma pergunta diferente. A lógica é a mesma de qualquer sistema que precisa ser auditável: primeiro se define o perímetro, depois quem agiu, depois se aplica a regra num lugar que o agente não alcança e por fim se guarda a prova do que aconteceu.

- Escopo (Scope): Define o que o agente pode alcançar e as regras que ele precisa seguir.
- Saber (Know): Liga cada ação a um agente específico e a quem autorizou aquela ação.
- Limite (Bound): Aplica as regras fora do agente, num ponto em que ele não consegue alterá-las.
- Observar (Observe): Mostra o que o agente fez, para que a equipe possa aprender com isso.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## O caso real: quatro pessoas, um voo remarcado

O exemplo que atravessa a publicação vem de um keynote do AWS re:Invent e é de uma companhia aérea. Uma família de quatro pessoas precisa remarcar o voo: dois pais, duas crianças pequenas, uma delas um bebê. O agente de remarcação por IA da companhia assume a mudança e tem bastante coisa para acertar ao mesmo tempo.

Os pais querem sentar com as crianças. Benefícios de status e bagagens pagas precisam valer na nova reserva, e as escalas não podem ficar longas demais. Mas há uma condição que pesa mais que todas as outras: as quatro pessoas têm que terminar no mesmo avião.

O risco central é a ordem das operações. Se o agente cancelar a reserva original primeiro e a nova reserva falhar em seguida, a família fica presa no portão. Um atendente no balcão resolve essas decisões com experiência. Um agente precisa de regras em quem confiar, porque ele trabalha atravessando muitas combinações possíveis e pode seguir caminhos diferentes para o mesmo pedido.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Escopo: transformar um pedido em trabalho com limites, e o AWS Greenlight que escreve as regras

A companhia aérea quer que um agente remarque passageiros quando os planos mudam, usando as ferramentas de busca de voo, reserva, assentos e bagagem. Ao construir o agente, a equipe define o que ele pode acessar, quais condições precisam ser atendidas antes de mudar a reserva e quando ele deve pedir ajuda. Isso transforma um pedido solto, como 'remarcar esta família', em um trabalho com autoridade e limites claros.

A parte difícil é enunciar essas condições com precisão, incluindo a ordem em que o agente pode agir, porque é aí que uma remarcação pode dar errado. É nesse ponto que entra o AWS Greenlight (prévia), um serviço de raciocínio automático da AWS. Ele usa IA para rascunhar as regras que o agente precisa seguir e raciocínio automático para conferir como essas regras se combinam antes de o agente ir ao ar.

O Greenlight parte de uma base de negação por padrão (deny-by-default) e constrói as regras a partir do que a companhia já tem: os procedimentos de remarcação, os padrões de segurança e as chamadas que o agente já fez. Antes de a equipe aceitar uma regra nova, o Greenlight mostra os cenários e as chamadas registradas que ela bloquearia, para confirmar que a regra não vai travar um trabalho que o agente deveria fazer.

- O que o agente pode acessar: As ferramentas de busca de voo, reserva, assentos e bagagem.
- As condições que precisam ser atendidas antes de a reserva mudar.
- Os momentos em que o agente deve pedir ajuda em vez de decidir sozinho.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Por que teste de software não pega o caminho perigoso

Teste cobre os casos em que alguém pensou em testar. Em um sistema com milhares de regras, papéis e ferramentas, ninguém consegue imaginar todos eles. O raciocínio automático faz outra coisa: usa lógica matemática para verificar se uma regra se sustenta por todos os caminhos que as ferramentas e as regras do agente permitem. A diferença é que ele não depende de alguém ter adivinhado o cenário ruim.

Esse tipo de verificação não é novidade na AWS: a empresa usa raciocínio automático há mais de uma década para provar que sistemas críticos, como o AWS Identity and Access Management (IAM) e o Amazon Virtual Private Cloud (Amazon VPC), funcionam como o esperado. No agente de remarcação, o raciocínio automático encontrou exatamente o caminho que deixa a família presa: o momento em que o agente cancela a reserva original antes de a nova reserva ser confirmada.

O detalhe é que cada uma dessas chamadas, isoladamente, era permitida. Cancelar uma reserva é uma ação legítima em muitos contextos. O problema só aparece na sequência. Por isso o Greenlight recomendou uma regra nova: nunca cancelar a reserva original até que todos os passageiros estejam confirmados no novo voo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Nem todo requisito vira regra

Uma parte do trabalho continua com gente. 'Sentar o bebê com um dos pais' pode ser escrito com precisão, porque dá para verificar se a condição foi atendida. 'Tratar um passageiro irritado com cuidado' não pode, porque não existe uma condição objetiva que diga se o cuidado foi suficiente. Esse tipo de requisito fica com a avaliação e o julgamento humano.

Essa divisão é importante para quem vai aplicar o método: tentar transformar tudo em regra gera regras vagas que não podem ser verificadas, e deixar tudo no julgamento humano devolve o gargalo de aprovar passo a passo que o agente deveria eliminar. O critério prático é se a condição pode ser escrita de forma exata o suficiente para ser conferida.

- Vira regra: Condições exatas, como ordem das operações e assento do bebê junto de um dos pais.
- Fica com julgamento humano: Requisitos de sensibilidade, como o cuidado com um passageiro irritado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Saber: identidade própria para cada agente

O agente de remarcação dificilmente é o único agente da empresa. Uma organização grande pode rodar milhares de agentes, além dos assistentes que rodam nos notebooks dos funcionários enquanto estão em reuniões. Cada um deles age em nome de alguém, e a AWS resume o risco em uma frase: um agente que ninguém conhece é um agente que ninguém controla.

Com o AWS IAM for agents (prévia), cada agente recebe uma identidade verificável própria, emitida em tempo de execução. A companhia pode usar as funções e as políticas de IAM que já tem para limitar o acesso daquele agente específico, e a identidade liga cada ação ao agente que a executou.

Como o IAM for agents emite credenciais padrão do mercado, a mesma identidade acompanha o agente quando ele chama serviços fora da AWS. E o AWS CloudTrail, que já registra chamadas de API da AWS para conformidade e auditoria, passa a incluir a identidade do agente na atividade compatível. Com isso, os times de segurança e conformidade conseguem ver qual agente agiu, quem o autorizou e o que ele estava autorizado a fazer. Isso importa quando um passageiro liga para perguntar o que aconteceu com a reserva, e importa mais quando um auditor pergunta.

A combinação de identidade e registro é o que permite governar milhares de agentes em vez de uma única máquina.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Limite: a regra aplicada fora do agente

Regra aprovada não faz nada até que algo a aplique. Quando a equipe liga as regras, o Greenlight as coloca em um ponto de aplicação fora do agente: o motor de políticas do Amazon Bedrock AgentCore Gateway, ou o Strands Box, um sandbox de código aberto que executa o agente e decide cada ação que ele toma. Esse gateway ou sandbox confere cada chamada contra as regras antes de ela rodar e bloqueia as chamadas que as quebram.

A divisão de papéis é explícita: O Greenlight escreve e confere as regras, mas não as aplica. Quem aplica é o ponto de controle externo. Como o agente só alcança as ferramentas de reserva através do gateway ou do sandbox, a regra vale não importa quem peça.

- Amazon Bedrock AgentCore Gateway: Motor de políticas que aplica as regras em chamadas de ferramentas.
- Strands Box: Sandbox de código aberto que executa o agente e decide cada ação que ele toma.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## O que acontece com a trava ligada

Com as regras em vigor, a remarcação acontece assim. O agente, trabalhando rápido, tenta cancelar a reserva original da família primeiro. O motor de aplicação nega a chamada, porque nenhuma nova reserva está confirmada para os quatro passageiros. O agente muda de rota: marca o novo voo para a família inteira, confirma os quatro passes e senta o bebê com um dos pais. Só então ele cancela a reserva original, e dessa vez a chamada passa.

Ninguém precisou aprovar esses passos. As pessoas da companhia puderam focar nos casos que exigiam julgamento, enquanto o agente manteve a liberdade de encontrar o próprio caminho e o único caminho que deixaria a família presa estava fechado.

- Tentativa de cancelar primeiro: Negada, porque faltava confirmação dos quatro passageiros no voo novo.
- Marcação do novo voo para a família inteira: executada.
- Confirmação dos quatro passes e do assento do bebê com um dos pais: executada.
- Cancelamento da reserva original: Só liberado depois da confirmação, e passou.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Escrever a regra no prompt não basta

A tentação é colocar a regra no prompt do agente. O problema é estrutural: um prompt guia o agente, ele não impõe uma regra. Se a instrução só existe no texto que orienta o comportamento, o agente pode ser convencido a ignorá-la. Na remarcação, isso significa que, se a própria família pedir para cancelar o voo antigo primeiro, ou se uma mensagem montada especialmente tentar convencer o agente a cancelar antes da hora, a chamada continua sendo negada pelo ponto de aplicação. O agente não consegue anular a regra pelo próprio prompt ou pelo próprio plano.

Também não resolve a ideia de criar um sandbox por agente e trancar a máquina. Para um agente isolado, isso pode funcionar. Mas nenhuma empresa roda um agente só: roda milhares, construídos por equipes diferentes, chamando uns aos outros e chamando os mesmos sistemas, com modelos, prompts e regras mudando o tempo todo. O erro de um agente pode virar a entrada do agente seguinte. Confiar nesse escala é um problema diferente de confiar em um, e nenhum controle único resolve.

As entradas e as respostas do agente também precisam de limite, mas cada peça cuida de uma coisa: o Amazon Bedrock Guardrails filtra o que o agente diz ao passageiro, enquanto o gateway ou o sandbox governa o que o agente faz. Os dois trabalham juntos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Observar: o registro de cada decisão

Depois de cada execução, a equipe precisa ver o que o agente fez e por quê. Com o rastreamento (tracing) ligado, o AgentCore Gateway registra cada decisão no Amazon CloudWatch Omni, incluindo o motivo e a regra que decidiu aquela decisão. Isso permite reconstruir a execução inteira: cada chamada que o agente tentou, o que foi permitido ou recusado, e o itinerário final. O Omni reúne essas decisões com as chamadas de ferramenta e a qualidade do agente em uma visão única, e o CloudTrail mostra qual agente fez cada chamada de API da AWS.

Esse registro não é opcional por um motivo simples: o comportamento de um agente pode mudar mesmo quando ninguém toca no código dele. Trocar por um modelo novo, reescrever um prompt ou adicionar uma ferramenta basta para que o mesmo agente aja de outro jeito. Em escala, nenhuma equipe audita agentes à mão, então a evidência precisa acompanhar sozinha.

O AWS Assurance, um serviço de conformidade com IA, faz esse monitoramento contínuo ou diário em mais de 600 tipos de recursos da AWS, incluindo agentes de IA construídos no Amazon Bedrock AgentCore. Ele registra como cada agente está configurado e o que ele pode alcançar, guarda versões dessa evidência e mapeia tudo para mais de 15 frameworks de conformidade, além dos frameworks personalizados da própria companhia. Quando um auditor pergunta se o agente de remarcação atende a um requisito, a evidência que sustenta a resposta já está montada para revisão.

- As regras acompanham as mudanças: Quando o agente ganha ferramentas novas ou tipos novos de trabalho, a equipe leva ao Greenlight os rastros mais recentes e ele propõe regras atualizadas para a equipe comparar e aprovar.
- Um caso novo, como uma criança viajando sozinha, recebe regra do mesmo jeito do primeiro: rascunhada, conferida e aprovada por uma pessoa.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Os números

- 99,9%: taxa de acerto que a AWS usa como hipótese para cada passo isolado de um agente. Sozinha, ela não diz nada sobre o resultado da tarefa inteira.
- 1.000 etapas: o tamanho da tarefa fictícia usada na conta. É a escala que transforma um erro raro em problema recorrente.
- Cerca de 37%: a chance de a tarefa de 1.000 etapas terminar corretamente se nenhum erro for detectado no caminho. Só vale nesse recorte: sem nenhuma verificação intermediária.
- Milhares de agentes: a ordem de grandeza de uma empresa que adota agentes em escala, além dos assistentes rodando nos notebooks dos funcionários.
- Mais de uma década: o tempo que a AWS já usa raciocínio automático para provar que sistemas críticos, como IAM e Amazon VPC, funcionam como o esperado.
- Mais de 600 tipos de recursos da AWS: a cobertura de monitoramento do AWS Assurance, incluindo agentes de IA construídos no Amazon Bedrock AgentCore.
- Mais de 15 frameworks de conformidade: o número de frameworks que o AWS Assurance mapeia, somado aos frameworks personalizados da companhia.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## O que muda para você

Para a família, o sucesso é um itinerário novo que mantém todo mundo junto. Para a companhia aérea, o sucesso é ter um trabalho que ela pode entregar com confiança ao agente de remarcação. Para quem está construindo qualquer serviço com agente, a consequência prática é escolher a tarefa pelo critério certo: não pelo que o modelo é capaz de fazer em um passo, mas pelo que acontece se um passo der errado no meio.

Imagine que você quer delegar a um agente a rotina de resolver chamados que envolvem cobrança, senha e cancelamento. A pergunta útil não é 'o modelo acerta o passo de consulta de cadastro?', e sim 'o que acontece se o agente cancelar o serviço antes de confirmar a troca do plano?'. Se a resposta for 'o cliente fica sem serviço', a regra que controla essa sequência precisa existir fora do prompt, num ponto que o agente não consegue alterar.

O outro ganho é a divisão de trabalho. Com a trava no lugar, o time deixa de aprovar passo a passo e passa a atender os casos que exigem julgamento, que é exatamente o tipo de pedido que não dá para escrever como regra.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## O que fazer hoje

1. Comece pelo trabalho que você quer que um agente assuma e liste as etapas dele, da entrada do pedido até a entrega. Resultado esperado: você consegue dizer em quantos passos a tarefa se divide.
2. Marque entre essas etapas as ações que são difíceis de desfazer, como cancelar uma reserva. Resultado esperado: uma lista curta de pontos sem volta dentro do fluxo.
3. Para cada ponto sem volta, escreva a condição que controla a ordem das operações. Resultado esperado: uma frase exata, do tipo 'não cancelar a reserva original até que todos os passageiros estejam confirmados no novo voo'.
4. Separe o que pode ser escrito com precisão do que não pode. Resultado esperado: as condições exatas vão para regra e os pedidos de julgamento humano ficam com avaliação e pessoas.
5. Verifique se essa condição está só no prompt. Se estiver, leve-a para um ponto de controle externo que o agente não consegue mudar, como um motor de políticas ou um sandbox que decide cada ação. Resultado esperado: a regra passa a ser aplicada antes de cada chamada rodar, e não sugerida durante a execução.
6. Dê identidade ao agente e ligue cada ação a quem o autorizou, usando funções e políticas que a sua organização já tem. Resultado esperado: ao olhar o registro, você consegue dizer qual agente agiu, quem autorizou e o que ele estava autorizado a fazer.
7. Ligue o rastreamento e guarde o motivo e a regra de cada decisão, para poder reconstruir a execução depois. Resultado esperado: você consegue reler cada tentativa, o que foi permitido, o que foi recusado e qual foi o resultado final.
8. Abra espaço aos poucos: Amplie o que o agente pode fazer conforme as provas de que ele respeita as regras aparecem.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## O que conferir

Antes de tratar esse desenho como pronta entrega, vale separar o que é fato do que é condição. O AWS Greenlight e o AWS IAM for agents são serviços em prévia, e as ferramentas citadas têm escopos diferentes: o Greenlight escreve e confere regras, quem as aplica é o gateway ou o sandbox. Se a regra só existe no rascunho, nada acontece na prática.

A AWS também é explícita sobre a diferença entre segurança e confiança: segurança é uma propriedade do sistema, e confiança é uma propriedade da relação entre quem opera o agente e as pessoas que dependem dele. Proteções podem ser projetadas em um sistema; confiança é conquistada mostrando, repetidas vezes, que os agentes fizeram o que foi aprovado.

Outro ponto que aparece com força é a escala. Manter um agente dentro das regras é uma demonstração. Manter milhares de agentes dentro das regras, em cada chamada, com modelos, ferramentas e regras mudando ao redor, é o trabalho de verdade. E as aprovações humana em cada passo não substituem o mecanismo: elas deixam o trabalho lento e viram carimbo.

- Confira se a regra crítica está aplicada fora do agente, e não apenas escrita no prompt.
- Confira se cada agente tem identidade própria identificável; agente sem identidade registrada é agente fora de controle.
- Confira se as regras foram aprovadas por uma pessoa depois de mostrar os cenários e as chamadas que ela bloquearia.
- Não passe uma condição verificável para o lado do julgamento humano nem o contrário: só o que não dá para escrever com precisão fica com avaliação e pessoas.
- Lembre que trocar de modelo, reescrever um prompt ou adicionar uma ferramenta muda o comportamento do agente mesmo sem ninguém tocar no código.
- Lembre que o número de 37% vale para o recorte descrito: tarefa de mil etapas sem nenhuma detecção de erro no caminho.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Glossário

- Agente de IA: Sistema que trabalha em laço, dando um passo, vendo o resultado e decidindo o próximo, até cumprir um objetivo.
- Trust in Depth: Abordagem da AWS para ganhar confiança e dar mais autonomia a agentes sem perder o controle, organizada em escopo, saber, limite e observação.
- Laço (loop): O ciclo de repetir passo, resultado e decisão até chegar ao objetivo.
- Ponto sem volta: Ação que não pode ser desfeita, como cancelar uma reserva.
- Deny-by-default: Configuração em que tudo é negado por padrão e só o que foi explicitamente autorizado passa.
- Raciocínio automático: Verificação que usa lógica matemática para checar se uma regra se sustenta em todos os caminhos permitidos pelas ferramentas e regras do agente.
- Regra reconciliada: Conjunto de regras conferido quanto às combinações possíveis antes de entrar em produção.
- IAM (AWS Identity and Access Management): Serviço da AWS que controla quem pode fazer o quê; funções e políticas definem acessos.
- AWS IAM for agents: Serviço em prévia que emite uma identidade verificável para cada agente, em tempo de execução.
- Credencial padrão do mercado: Credencial compatível com padrões amplos, que permite que a mesma identidade acompanhe o agente fora da AWS.
- AWS CloudTrail: Serviço que registra chamadas de API da AWS para conformidade e auditoria.
- Gateway: Ponto de controle que o agente atravessa para alcançar as ferramentas; no exemplo, o Amazon Bedrock AgentCore Gateway aplica as regras antes de cada chamada.
- Sandbox: Ambiente isolado que executa o agente e decide cada ação que ele toma, como no Strands Box.
- Amazon Bedrock Guardrails: Serviço que filtra o que o agente diz, enquanto o gateway ou o sandbox governa o que o agente faz.
- Tracing (rastreamento): Registro das decisões de uma execução, incluindo motivo e regra aplicada.
- Amazon CloudWatch Omni: Serviço em que cada decisão fica registrada, reunindo as decisões com as chamadas de ferramenta e a qualidade do agente em uma visão única.
- AWS Assurance: Serviço de conformidade com IA que monitora continuamente ou diariamente e guarda a evidência de como cada agente está configurado.
- Framework de conformidade: Conjunto de requisitos e regras que um sistema precisa atender para ser considerado conforme.
- Prévia (preview): Estágio de disponibilidade de um serviço, ainda sem a garantia de um lançamento completo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Para onde ir depois

- Escolha um serviço seu em que o agente já execute tarefas longas e conte quantas etapas existem entre o pedido e a entrega.
- Ache a ação difícil de desfazer nesse fluxo e a regra que controla a ordem das operações ao redor dela.
- Se essa regra só vive no prompt, mova-a para um lugar que o agente não consegue mudar ou contornar, como um ponto de controle externo.
- Dê identidade ao agente e registre cada decisão com o motivo e a regra que a aplicou, para poder reconstruir a execução.
- Amplie a autonomia aos poucos, conforme as evidências de que o agente respeita as regras se acumulam.
- Tenha em mente o próximo desafio que a AWS aponta: as transferências entre agentes. Um agente de remarcação pode chamar um agente de pagamentos, que chama um agente de fidelidade, e as regras precisam valer em toda a corrente, com evidência de que cada agente e cada passagem entre eles stayed dentro das regras definidas.
- Pratique escrevendo regras exatas: Pegue um pedido do seu serviço que hoje é atendido por julgamento e tente reformulá-lo como uma condição que qualquer sistema consiga verificar.

Fonte: <https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/>

## Além do vídeo

- O Trust in Depth foi apresentado pela AWS em um texto anterior, antes deste exemplo prático de remarcação de voo.
- Além dos agentes da empresa, os assistentes que rodam nos notebooks dos funcionários durante as reuniões também agem em nome de alguém e merecem identidade identificável.
- Agentes pegam muitos dos próprios erros, mas não todos, e é por isso que o sistema precisa prever o que acontece quando um passo falha.
