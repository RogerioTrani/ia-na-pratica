# Ergo faz tarefa de código em 14,3 min; Kimi K3.1 Pro leva 21,7

_2026-12-05 · noticia_

A Amazon lançou o Ergo, um modelo de raciocínio para agentes e programação com pesos abertos, o que permite rodá-lo no seu próprio hardware ou ajustá-lo com os seus dados. Nesta apostila você vai entender o que significa um modelo de pesos abertos, como ler os números de tempo e custo por tarefa e onde o Ergo fica atrás de outros modelos. Também vai ver como usar o Ergo no Amazon Bedrock ou por conta própria, e quais cuidados tomar antes de escolher um modelo para o seu fluxo de trabalho.

## O fato

Em 1º de dezembro de 2026, a Amazon, pela equipe Amazon Frontier Model Research (FMR), anunciou o Amazon Ergo. Trata-se de um modelo de raciocínio agêntico, criado para trabalho real, especialmente para tarefas de software e de agentes de IA. Segundo o anúncio, ele é um dos modelos mais rápidos e de menor custo disponíveis hoje. A empresa também o liberou como modelo de pesos abertos, ou seja, com os pesos disponíveis para download.

O anúncio afirma que o Ergo tem bom desempenho em provas comuns de agentes, como DeepSWE, AutomationBench-AA e Terminal-Bench Science 0.1. Segundo a Amazon, ele fica em primeiro lugar entre os modelos de pesos abertos dos Estados Unidos em todas as sete provas de programação que ela reporta, e em primeiro ou segundo entre todos os modelos de pesos abertos com que se compara. Essas afirmações vêm da própria empresa, e os números de cada prova estão na seção sobre desempenho.

## Por que isso importa

Um modelo de IA pode ser de dois tipos quanto ao acesso. Num modelo fechado, você usa o modelo por uma interface ou API, mas não tem os pesos, que são os números que definem como ele responde. Num modelo de pesos abertos, os pesos são publicados, e quem recebe pode baixar, rodar e, em alguns casos, modificar o modelo. Quem opera agentes de IA costuma valorizar esse controle, porque define onde os dados passam e como o modelo se comporta no ambiente da empresa.

Agentes são sistemas que executam uma sequência de passos sozinhos: leem arquivos, escrevem código, rodam testes e decidem o próximo passo. Nesse caso, dois fatores pesam na conta. O primeiro é o tempo que o agente leva para terminar uma tarefa. O segundo é o custo de cada tarefa, que é cobrado por tokens consumidos. Como o agente roda muitas vezes, pequenas diferenças por tarefa se repetem e viram diferença no total. Por isso o anúncio destaca tempo e custo por tarefa, além da pontuação nas provas.

## Pesos abertos: o que muda para você

A Amazon diz que os clientes pediram pesos abertos para ter controle sobre a própria IA. Com o Ergo, você pode escolher entre duas formas de usar o modelo. Na primeira, usa o Ergo pelo Amazon Bedrock, sem gerenciar a infraestrutura. Na segunda, baixa os pesos e roda o modelo no seu hardware, com SGLang ou vLLM, que o anúncio diz terem suporte desde o primeiro dia.

A outra possibilidade é ajustar o modelo com os seus próprios dados. O anúncio cita o Amazon SageMaker AI para fazer ajuste fino e hospedar o Ergo na AWS. Em qualquer caso, a flexibilidade vem com responsabilidade: quem faz ajuste fino ou hospeda o modelo por conta própria precisa avaliar e proteger a sua implantação, inclusive os dados de execução. A seção de segurança e privacidade explica essa divisão.

## Velocidade e custo por tarefa

![Tempo médio por tarefa na AI SWE: Ergo 14,3 min e Kimi K3.1 Pro 21,7 min.](figuras/04-velocidade-e-custo-por-tarefa.png)

_Tempo médio por tarefa na AI SWE: Ergo 14,3 min e Kimi K3.1 Pro 21,7 min._

O anúncio mede o tempo e o custo do Ergo na prova AI SWE, que é o FMR-Bench, uma prova interna da própria Amazon. Nela, o Ergo leva em média 14,3 minutos por tarefa, e o Kimi K3.1 Pro leva 21,7 minutos. Segundo a empresa, isso representa uma execução 50% mais rápida. No custo, o Ergo sai por US$ 1,41 por tarefa, contra US$ 1,58 do Kimi K3.1 Pro, cerca de 10% mais barato.

Esses números valem para uma tarefa média dessa prova. Para ler o resultado, lembre que menor é melhor nos dois casos: menos minutos e menos dólares por tarefa. Numa tarefa isolada, a diferença de custo é pequena. Ela importa quando o agente roda muitas tarefas por dia, porque a diferença por tarefa se soma. A Amazon também diz que o ganho em velocidade e custo aparece nessa comparação, e não necessariamente em todas as outras provas.

## Desempenho: onde o Ergo lidera e onde fica atrás

![AI SWE: Ergo com 65,4 pontos, acima dos pesos abertos comparados e abaixo de Opus 5.5 e GP](figuras/05-desempenho-onde-o-ergo-lidera-e-onde-fic.png)

_AI SWE: Ergo com 65,4 pontos, acima dos pesos abertos comparados e abaixo de Opus 5.5 e GP_

Os resultados do Ergo mudam de prova para prova, e a leitura exige atenção ao recorte. Na AI SWE, prova interna da Amazon, o Ergo fez 65,4 pontos, à frente de todos os modelos de pesos abertos que a empresa comparou. O Kimi K3.1 Pro ficou com 58,6 e o Inkling 2 Small com 51,3. Com modelos fechados na mesma prova, o Opus 5.5 chegou a 85,3 e o GPT-6 Astra a 80,8, ambos acima do Ergo.

No DeepSWE, uma prova pública, o Ergo fez 74,2 e ficou em segundo entre os modelos listados. O Kimi K3.1 Pro fez 77,9. Na AutomationBench-AA, o Ergo teve 70,0 e ficou em segundo, atrás do Kimi, com 73,3. Esse resultado é de um placar público rodado de forma independente. No Terminal-Bench Science 0.1, o Ergo fez 21,3 e ficou em quarto. O GPT-6 Astra fez 67,9, o Opus 5.5 fez 61,2 e o Kimi K3.1 Pro fez 35,7.

A Amazon também diz que o Ergo ficou em primeiro entre os modelos de pesos abertos em um conjunto de tarefas reais de seus próprios negócios, de varejo a design de chips. Essas tarefas ficaram fora dos dados de treino, e a empresa acredita que elas são a medida mais objetiva para problemas reais. Ainda assim, são tarefas internas, e o leitor deve ler o resultado como a visão da Amazon sobre o próprio modelo.

## Os números

Os números abaixo são os que o anúncio traz para o Ergo. Cada um vale para o contexto em que foi medido, e a lista traz o que cada número quer dizer e o que ele não permite concluir sozinho.

- AI SWE, 65,4 pontos (0 a 100, maior é melhor): pontuação do Ergo na prova interna FMR-Bench, em pass@1. Serve para comparar modelos nessa prova, não para prever o desempenho em todo tipo de código.
- DeepSWE, 74,2% (pass@1): desempenho do Ergo em uma prova pública de agentes de programação, em que ele ficou em segundo entre os modelos listados. O Kimi K3.1 Pro fez 77,9%.
- AutomationBench-AA, 70,0: pontuação do Ergo em um placar público rodado de forma independente, em que ele ficou em segundo. O Kimi K3.1 Pro fez 73,3.
- Terminal-Bench Science 0.1, 21,3% (pass@1): desempenho do Ergo, em quarto lugar entre os modelos listados. Esse é um dos pontos em que o Ergo fica mais atrás.
- Tempo por tarefa na AI SWE, 14,3 minutos: média do Ergo. O Kimi K3.1 Pro fez 21,7 minutos. Quanto menor, melhor.
- Custo por tarefa na AI SWE, US$ 1,41: média do Ergo. O Kimi K3.1 Pro fez US$ 1,58. Quanto menor, melhor.
- Parâmetros: 1,1 trilhão no total, mas apenas 55 bilhões ativos por token. Isso significa que cada palavra gerada usa só uma parte da rede.
- Contexto de 1M de tokens, e saída máxima de 128 mil tokens: quanto texto o modelo pode receber e quanto ele pode devolver em uma resposta.
- Velocidade no Amazon Bedrock, mais de 400 tokens por segundo: quantos tokens de resposta saem por segundo, segundo o anúncio.
- Preço no Amazon Bedrock: US$ 1 por milhão de tokens de entrada, US$ 0,03 por milhão de tokens de entrada em cache e US$ 3 por milhão de tokens de saída. Como a saída custa mais que a entrada, respostas longas pesam mais na conta.

## Arquitetura e eficiência de treino

O Ergo é um transformer do tipo mistura de especialistas (mixture-of-experts). Nesse desenho, a rede tem muitas partes especializadas, mas cada token passa só por uma pequena parte delas. Por isso o modelo tem 1,1 trilhão de parâmetros no total e usa só 55 bilhões em cada token. A ideia é ganhar capacidade sem pagar, em cada token, o custo de usar a rede inteira.

A Amazon diz que construiu a infraestrutura de treino do Ergo do zero em 11 meses. Segundo a empresa, o pré-treino alcançou 96% de goodput, que é a fração do tempo de computação que virou treino útil, sem perdas. A empresa afirma que o Ergo base tem eficiência de compute 19,6 vezes maior que a do Kimi K2 Base em código e 5,9 vezes maior em documentos. Essa medida é estimada pela própria Amazon e usa o Kimi K2 Base como referência igual a 1. Na perda em código, o Ergo base marcou 0,1559 nats por byte, abaixo de 0,1564 do Kimi K3.1 Pro e do Kimi K3. Em documentos, ficou 0,0002 atrás do Kimi K3, com 0,4301 contra 0,4299.

## Velocidade no Bedrock e modo Turbo

![Ergo no Bedrock acima de 400 tokens por segundo; no modo Turbo, chega a 2.200.](figuras/08-velocidade-no-bedrock-e-modo-turbo.png)

_Ergo no Bedrock acima de 400 tokens por segundo; no modo Turbo, chega a 2.200._

No Amazon Bedrock, o Ergo roda em aceleradores AWS Trainium3, segundo o anúncio, com velocidade acima de 400 tokens por segundo. A Amazon diz que isso é mais que o dobro de modelos comparáveis. A velocidade vem de um projeto que une o modelo, o hardware e o software, desenhados em conjunto.

Há também o modo Turbo, que roda o Ergo em Trainium3 combinado com o Trainium3SR, um chip com memória SRAM voltado à fase de geração de tokens da inferência. Segundo o anúncio, nesse modo o Ergo chega a 2.200 tokens por segundo, quase cinco vezes a velocidade padrão. O Turbo está em prévia limitada, e o preço ainda não foi anunciado.

## Segurança e privacidade

Um agente que executa comandos também pode apagar arquivos ou expor credenciais. Por isso a Amazon diz ter avaliado o Ergo antes do lançamento em três áreas: conteúdo nocivo, comportamento agêntico e privacidade. Em cada área, a empresa testou dois lados: se o modelo recusa o que deve recusar e se continua ajudando em pedidos legítimos. Segundo o anúncio, o Ergo recusa pedidos nocivos mesmo quando disfarçados de ficção, encenação ou autoridade, e responde perguntas legítimas sobre temas sensíveis.

No Bedrock, a Amazon afirma que o Ergo roda com retenção zero de dados: prompts e saídas não são armazenados, nem usados para treinar modelos. A execução usa a infraestrutura AWS Nitro System, com zero acesso de operadores. O Amazon Bedrock Guardrails é uma camada opcional de proteção. Em implantações próprias, com os pesos baixados, a responsabilidade pela avaliação e pela proteção é de quem implanta. A Amazon também diz ter avaliado o Ergo com empresas especializadas, pelo Frontier Model Safety Framework, em áreas como ciberataques ofensivos, armas químicas, biológicas, radiológicas e nucleares, perda de controle e manipulação nociva.

## Licença e onde rodar

Os pesos do Ergo estão sob a Amazon Ergo Open-Weights License. Segundo o anúncio, a licença é gratuita e permite rodar, ajustar, modificar e redistribuir o modelo, inclusive para construir produtos comerciais, desde que você siga a política de uso aceitável.

Para uso em ferramentas de código, o anúncio cita Claude Code, Codex, OpenCode e Kiro. O Ergo também está disponível no Kiro desde o lançamento. Os pesos podem ser baixados no Hugging Face.

## O que muda para você

Exemplo: imagine que você tem uma fila de tarefas de programação que um agente executa sozinho, como implementar uma funcionalidade a partir de um documento de design. Se o agente leva 21,7 minutos por tarefa com um modelo e 14,3 minutos com o Ergo, a conta por tarefa muda pouco no começo. Mas, ao longo do dia, o tempo de espera do agente cai, e você passa menos tempo aguardando resultados. Já no custo, o mesmo raciocínio vale: US$ 1,41 contra US$ 1,58 por tarefa, cerca de 10% a menos.

A decisão depende do que você mede. Se o seu gargalo é tempo e custo por tarefa, o Ergo merece um teste na sua própria fila. Se o trabalho exige o topo em uma prova específica como DeepSWE, o Kimi K3.1 Pro ainda leva a melhor naquela medida, segundo o anúncio.

## O que fazer hoje

1. Abra o Amazon Bedrock e encontre o Ergo. Resultado esperado: você vê o preço por milhão de tokens de entrada e de saída, e pode fazer chamadas ao modelo.
2. Pegue cinco ou mais tarefas reais do seu fluxo e rode-as com o Ergo e com o modelo que você usa hoje. Resultado esperado: você tem tempo e custo por tarefa medidos no seu próprio trabalho, e não só os números do anúncio.
3. Se precisa de controle sobre os dados, baixe os pesos no Hugging Face e rode o modelo com SGLang ou vLLM. Resultado esperado: o Ergo roda no seu hardware, com os seus dados ficando no seu ambiente.
4. Se quer ajustar o modelo com os seus dados, veja o Amazon SageMaker AI. Resultado esperado: você consegue ajustar e hospedar o Ergo na AWS.

## O que conferir

Antes de escolher o Ergo, separe o que é medição independente do que é medição da própria Amazon. Os números marcados como resultado de placar público rodado de forma independente vêm de outro lugar. Os demais foram medidos pela Amazon, e a AI SWE e as tarefas internas são provas da própria empresa. Os resultados de eficiência em compute de outros laboratórios, como Muse Spark e Kimi K3, são autodeclarados por cada laboratório.

Compare sempre no mesmo recorte: a mesma prova, o mesmo critério e o mesmo conjunto de modelos. O Ergo lidera a AI SWE entre modelos de pesos abertos, mas fica atrás do Kimi K3.1 Pro no DeepSWE e no AutomationBench-AA, e atrás do Kimi no Terminal-Bench Science 0.1. Não transfira o resultado de uma prova para outra.

Por fim, leia o preço do Turbo como ainda não anunciado, e trate o modo como prévia limitada. A licença é gratuita, mas exige seguir a política de uso aceitável. Se você hospeda o modelo, a proteção dos seus dados de execução é sua.

- Cheque se a prova do número é a mesma que a sua tarefa: AI SWE, DeepSWE e Terminal-Bench medem coisas diferentes.
- Confirme se o resultado é da Amazon ou de um placar público independente.
- Faça um teste com as suas tarefas antes de decidir pelo custo ou pela velocidade.
- Para uso em produção com pesos próprios, defina controles de execução e de proteção de dados.

## Glossário

- Pesos abertos: modelo de IA cujos pesos são publicados para download, permitindo rodá-lo e, conforme a licença, modificá-lo.
- Pesos: os números internos de um modelo, que definem como ele responde.
- Agente de IA: sistema que executa uma sequência de passos sozinho, como ler arquivos, escrever código e rodar testes.
- Token: pedaço de texto que o modelo lê ou gera. Custos e velocidades são medidos em tokens.
- Mistura de especialistas (mixture-of-experts): arquitetura em que cada token passa só por parte da rede, reduzindo o custo de cada passo.
- Parâmetros ativos: parte dos parâmetros de um modelo que é usada para processar cada token.
- pass@1: taxa em que o modelo resolve a tarefa com uma única tentativa.
- Benchmark: prova padronizada usada para comparar modelos.
- Amazon Bedrock: serviço da AWS para usar modelos de IA por API, sem gerenciar a infraestrutura.
- Ajuste fino (fine-tuning): treino adicional de um modelo com os seus próprios dados.
- Retenção zero de dados: compromisso de não armazenar prompts e saídas depois da execução.

## Para onde ir depois

- Leia a página do produto Amazon Ergo, citada no anúncio, para acompanhar os detalhes do lançamento.
- Escolha uma tarefa real que você repete toda semana e meça tempo e custo com o Ergo e com o seu modelo atual.
- Teste o Ergo nas ferramentas de código que você já usa, como Claude Code, Codex, OpenCode ou Kiro, se elas forem o seu caso.
- Acompanhe a disponibilidade do modo Turbo e o anúncio do seu preço, já que ele ainda não foi divulgado.

## Além do vídeo

- Exemplos de trabalho do Ergo a partir de um único prompt: um jogo de xadrez completo contra o computador, uma simulação de luz curvada por um buraco negro e a triagem de um fim de semana de e-mails de suporte.
- Tarefas do Ergo em áreas de pesquisa, educação e análise jurídica citadas no anúncio, como verificar documentos contra uma política.
- Resultados em Ultra Long Horizon, Code Quality Rubric, FrontierSWE v2, ProgramBench, FrontierML, GDPval-AA e Briefcase-AA, presentes na tabela completa do anúncio.
- Resultado no conjunto de tarefas reais da Amazon em comparação com GPT-5.5 e Opus 4.8, modelos fechados da geração anterior.
- Curva de escala (scaling ladder): a previsão de perda do Ergo de 55 bilhões de parâmetros, de 0,1562 em código e 0,4311 em documentos, contra os valores obtidos de 0,1559 e 0,4301.
- Ausência de interrupções no treino do pré-treino, do início ao fim, segundo a Amazon.
- Detalhes da avaliação de segurança por empresas especializadas e o Ergo AI Service Card, citados como fontes de consulta pela Amazon.
- Conteúdo sobre o Amazon Bedrock Guardrails como camada opcional de proteção, com detalhes de configuração não informados no anúncio.
- Lançamentos correlatos do re:Invent 2026 citados no fim do anúncio, como Trainium3SR, AWS Greenlight e AWS Continuum, que não fazem parte do Ergo.
