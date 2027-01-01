# SpaceX usou respostas do concorrente Claude para treinar o Grok

_2026-12-31 · noticia_

Esta apostila destrincha o caso publicado pelo New York Times em 30 de dezembro de 2026: engenheiros da SpaceX usaram, em segredo, respostas do Claude para treinar o Grok, contra a regra escrita nos termos comerciais da Anthropic. Você vai entender o que é destilação de modelos, onde termina o uso de um serviço de IA e onde começa o uso dele como material de treino, e por que o contrato de infraestrutura firmado em maio muda a leitura do episódio. A linha do tempo vai do bloqueio de janeiro ao fim dos projetos em novembro. Em Memphis, mais de 220 mil processadores gráficos da NVIDIA e mais de 300 megawatts extras; os pagamentos à SpaceX por infraestrutura Nvidia podem chegar a US$ 120,5 bilhões até 2029.

## O fato

O New York Times publicou em 30 de dezembro de 2026 uma reportagem que relata engenheiros da SpaceX usando, em segredo, respostas do Claude para treinar o Grok, o chatbot da empresa. A apuração se apoia em relatos de funcionários e ex-funcionários. A Reuters repassou o caso e a ISTOÉ Dinheiro o publicou no Brasil na mesma data.

Os dois lados competem no mercado de assistentes de IA: o Claude é da Anthropic e o Grok é da SpaceX. Os termos comerciais da Anthropic proíbem usar os serviços da empresa para treinar modelos concorrentes sem autorização expressa, e é essa cláusula que dá contorno ao que foi relatado.

Existe ainda um vínculo comercial entre eles. A divisão de IA da SpaceX obtém a maior parte da receita alugando capacidade de processamento para concorrentes, entre eles a Anthropic e o Google, segundo a Reuters. Em maio, a Anthropic anunciou um acordo para usar toda a capacidade do Colossus 1, o data center da SpaceX em Memphis, no Tennessee.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Por que isso importa

Resposta de modelo de IA virou insumo de trabalho. Ela entra em documentos, planilhas e arquivos de código, e a forma como é reaproveitada define em qual categoria cai. Consultar um modelo para resolver uma tarefa consome o serviço contratado. Reunir essas respostas e usá-las como exemplo para ajustar outro modelo faz do serviço uma fonte de dados.

É no segundo movimento que a cláusula sobre concorrentes aparece. Uma equipe que treina um assistente próprio pode acabar pedindo que o assistente de outra empresa escreva boa parte do material de treino, e é contra isso que o texto da Anthropic se dirige.

O caso também expõe o peso da procedência dos dados. Um conjunto de treino que contém respostas copiadas de um modelo concorrente carrega junto a obrigação contratual de quem as gerou. Esse risco só aparece quando alguém compara a origem de cada linha com o que o plano contratado permite.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Como funciona a destilação de modelos

Na destilação de modelos de IA, as respostas de um sistema servem de exemplo para treinar outro. A ideia é obter um modelo que execute tarefas semelhantes às do sistema que gerou aquelas respostas, sem que alguém precise escrever e organizar todos os exemplos manualmente.

Quem usa IA no trabalho já faz isso em escala pequena. Colar a resposta de um chatbot num documento, numa planilha ou num trecho de código é aproveitar o texto gerado como material de trabalho. A mudança de categoria acontece quando esse material deixa de ser um trecho aproveitado e passa a alimentar um treino.

No relato do New York Times, o texto gerado pelo Claude virou material de treino do Grok, e a tarefa que o Grok deveria executar era semelhante à que o Claude resolvia nas respostas copiadas. O resultado do segundo modelo passa a carregar o estilo, a estrutura e as escolhas do primeiro.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## O que diz o contrato: termos comerciais e autorização expressa

A regra citada na história está nos termos comerciais da Anthropic. Eles proíbem usar os serviços da empresa para treinar modelos concorrentes sem autorização expressa dela. Autorização expressa é permissão dada por escrito, para um caso definido, e não se presume pelo fato de a empresa pagar pelo plano.

Pagar mais por um plano amplia limites de uso e libera ferramentas adicionais. Essa ampliação não equivale a uma licença para transformar as saídas do serviço em dados de treino de outro modelo, e é aí que a confusão costuma acontecer em equipes técnicas.

Para quem trabalha com IA na empresa, a consequência é operacional. Cada modelo tem um texto de contrato próprio, e a decisão sobre o que pode virar exemplo de treino precisa sair desse texto, e não do hábito da equipe ou do que o colega fez no projeto anterior.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Janeiro: o primeiro bloqueio e a mudança de rota

![Depois do bloqueio, a rota passa por contas pessoais e serviços de terceiros](figuras/05-janeiro-o-primeiro-bloqueio-e-a-mudanca-.png)

_Depois do bloqueio, a rota passa por contas pessoais e serviços de terceiros_

A reportagem situa em janeiro um primeiro bloqueio de acesso. Depois dele, alguns engenheiros passaram a usar contas pessoais e recorreram a serviços de terceiros, como o Blackbox AI, para continuar obtendo as respostas do Claude.

Trocar a porta de entrada muda pouco a natureza do que se produz. O material de treino continua sendo texto gerado por um modelo concorrente, e a origem fica mais difícil de acompanhar: conta pessoal não registra que aquelas respostas abasteceram um projeto da empresa, e um serviço intermediário acrescenta mais um contrato entre a equipe e o modelo que respondeu.

Esse padrão se repete em equipes que não têm nenhum projeto de treino. A conta de um funcionário no celular vira fonte rotineira de conteúdo que depois entra num documento oficial ou num sistema interno, e a procedência desse conteúdo é a primeira coisa que se perde no caminho.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Abril: a fala de Musk sobre validar resultados

A conversa pública sobre esse tipo de uso apareceu em abril, durante o julgamento de um processo contra a OpenAI. Musk respondeu a uma pergunta sobre o uso dos modelos da empresa pela xAI e disse, na época, que era prática comum recorrer a outras ferramentas de inteligência artificial para validar os resultados da própria IA.

Vale separar as duas coisas que essa resposta pode cobrir. Conferir uma resposta num segundo modelo é consultar: o resultado da checagem serve para decidir sobre o texto que você já escreveu. Transformar a resposta do concorrente em exemplo de treino é outro movimento, e é esse que a cláusula da Anthropic trata como vedado sem autorização.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Maio: a Anthropic contratou o Colossus 1 inteiro

Em maio, a Anthropic anunciou um acordo para usar toda a capacidade do Colossus 1, data center da SpaceX em Memphis, no estado americano do Tennessee. A instalação reúne mais de 220 mil processadores gráficos da NVIDIA.

O contrato dá à Anthropic acesso a mais de 300 megawatts de capacidade adicional, para atender à demanda por ferramentas como o Claude Code. A Reuters informa que a divisão de IA da SpaceX obtém a maior parte da receita alugando capacidade de processamento a concorrentes, entre eles a própria Anthropic e o Google.

O arranjo deixa evidente a dupla relação: a Anthropic compra capacidade de processamento da SpaceX e, ao mesmo tempo, compete com o Grok, o chatbot da mesma SpaceX. São duas frentes diferentes dentro de um mesmo fornecedor, e a cláusula sobre treino protege uma delas, não a outra.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Novembro: projetos encerrados e acesso bloqueado

Em novembro, depois de uma reclamação de executivos da Anthropic, a SpaceX encerrou projetos que envolviam centenas de pessoas no treinamento do Grok, de acordo com o jornal. A SpaceX e a Tesla avisaram seus funcionários de que o acesso aos modelos da Anthropic seria bloqueado imediatamente.

Um bloqueio imediato é decisão de administração de contas: a SpaceX e a Tesla avisaram seus funcionários de que o acesso aos modelos da Anthropic seria bloqueado na hora. O registro público do caso encerra nesse ponto. Procuradas pela Reuters, SpaceX e Anthropic não comentaram.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Os números

![A linha do tempo do caso, do bloqueio de janeiro à publicação da reportagem](figuras/09-os-numeros.png)

_A linha do tempo do caso, do bloqueio de janeiro à publicação da reportagem_

- 30 de dezembro de 2026: data de publicação da reportagem do New York Times, que se apoia em relatos de funcionários e ex-funcionários. É a data do texto, não a dos fatos relatados.
- Janeiro: Mês do primeiro bloqueio de acesso descrito na história, depois do qual parte dos engenheiros migrou para contas pessoais e serviços de terceiros.
- Abril: Mês em que Musk falou do uso de outras IAs para validar resultados, no julgamento de um processo contra a OpenAI.
- Maio: Mês do anúncio do acordo da Anthropic por toda a capacidade do Colossus 1.
- Novembro: Mês em que a SpaceX encerrou projetos de treino do Grok e o acesso dos funcionários da SpaceX e da Tesla aos modelos da Anthropic foi bloqueado.
- Mais de 220 mil: Quantidade de processadores gráficos da NVIDIA na instalação de Memphis. O número mede o tamanho do parque de máquinas e não informa quantos deles estavam a serviço da Anthropic.
- Mais de 300 megawatts: Capacidade adicional de energia a que o acordo dá acesso. É grandeza de infraestrutura, e não medida de desempenho de modelo, de velocidade ou de custo por tarefa.
- US$ 120,5 bilhões: valor até o qual os pagamentos da Anthropic à SpaceX pelo uso de infraestrutura com tecnologia da NVIDIA poderão chegar até 2029, conforme contratos descritos nos documentos de abertura de capital da Anthropic. Trata-se de uma projeção acumulada para um período de anos, e não de um montante já pago.
- Centenas de pessoas: Ordem de grandeza do contingente envolvido nos projetos encerrados em novembro. O dado vem de relatos a um jornal e não foi confirmado por comunicado das empresas.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Um caso concreto no seu time

![Quando o arquivo entra no treino, a resposta deixa de ser consulta e vira exemplo](figuras/10-um-caso-concreto-no-seu-time.png)

_Quando o arquivo entra no treino, a resposta deixa de ser consulta e vira exemplo_

Imagine que a sua equipe mantém um assistente interno e precisa de exemplos de boas respostas para treiná-lo. Alguém abre o Claude numa conta da empresa, repete a mesma tarefa em várias formulações, salva as respostas num arquivo e entrega esse arquivo para quem monta o conjunto de dados. Cada passo parece produtividade: a tarefa foi resolvida, o texto foi aproveitado e nenhum dado de cliente saiu da empresa.

O ponto de virada está no momento em que o arquivo entra no treino. Ali a resposta de um modelo de outra empresa deixou de ser consulta e passou a ser exemplo, e o contrato que autoriza o uso do serviço não autoriza, sozinho, esse segundo uso. Diante dessa situação, a equipe tem dois caminhos: obter autorização expressa da empresa dona do modelo ou retirar esse conteúdo do conjunto de dados e mantê-lo apenas como referência de leitura.

O mesmo raciocínio se aplica quando a resposta chega por conta pessoal de um funcionário ou por um serviço intermediário. O canal de entrada diferente não transforma o conteúdo em material interno, e a ausência de registro é o que impede a equipe de provar, meses depois, o que havia em cada linha do conjunto.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## O que fazer hoje

1. Escolha uma pessoa do time para ler os termos de uso de cada modelo contratado pela empresa, na página do plano que vocês pagam, e anotar o que cada contrato diz sobre treinar outros modelos com as respostas geradas; ao final você tem uma lista com o nome de cada modelo e a regra que se aplica a ele.
2. Registre com quem cuida de contratos ou com a área jurídica quais usos exigem autorização expressa e a quem pedir essa autorização; o resultado esperado é ter um contato e um caminho de aprovação para cada fornecedor, antes de qualquer projeto de treino.
3. Divida o material de treino já existente em dois grupos: o que foi escrito ou coletado internamente e o que veio de respostas geradas por modelos externos; no fim da separação você consegue apontar onde está cada arquivo e de onde ele veio.
4. Retire dos conjuntos de dados o conteúdo cuja procedência o contrato não cobre e deixe esse conteúdo disponível apenas como consulta manual; o próximo treino roda sem essas linhas e você consegue mostrar a decisão a quem perguntar.
5. Defina a regra de contas pessoais e de serviços de terceiros antes de precisar dela, dizendo se um funcionário pode usar a conta própria para trabalho e se serviços intermediários entram no fluxo; o resultado é uma regra curta, publicada em um lugar que a equipe consulta.
6. Faça essa conferência antes de montar o próximo conjunto de dados e repita a leitura dos contratos sempre que trocar de plano ou de modelo, porque vale o texto do contrato vigente na data em que o conteúdo foi gerado.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## O que conferir

- A notícia se baseia em relatos de funcionários e ex-funcionários ao New York Times. Procuradas pela Reuters, SpaceX e Anthropic não comentaram o caso, então a versão das empresas não integra o registro público da história.
- Os termos citados aqui são os comerciais da Anthropic. Cada fornecedor tem redação própria, e a regra que vale para a sua empresa é a do contrato do plano que vocês assinam; abra esse texto antes de decidir com base nesta explicação.
- US$ 120,5 bilhões é o limite até o qual os pagamentos poderão chegar até 2029, segundo contratos descritos em documentos de abertura de capital da Anthropic. Não dá para concluir desse valor quanto já foi pago nem qual é o preço unitário do aluguel do Colossus 1.
- Mais de 220 mil processadores gráficos e mais de 300 megawatts descrevem a instalação de Memphis. Esses números não dizem nada sobre qualidade de modelo, custo de treino ou velocidade de resposta.
- A fala de Musk em abril tratava do uso de modelos da OpenAI pela xAI, no julgamento de um processo contra a OpenAI. Ela não confirma nem nega o relato sobre o Claude e o Grok.
- O bloqueio de novembro atingiu o acesso dos funcionários da SpaceX e da Tesla aos modelos da Anthropic, e o contrato de infraestrutura do Colossus 1 é outra frente do relacionamento entre as duas empresas. Não trate as duas coisas como um evento só.
- Contas pessoais e serviços de terceiros como o Blackbox AI aparecem na história como rota usada depois do bloqueio de janeiro. Material obtido fora do contrato da empresa tem procedência difícil de provar e precisa ser rastreado antes de entrar em qualquer treino.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Glossário

- Destilação de modelos: Treino em que as respostas de um sistema servem de exemplo para ensinar outro a responder como ele.
- Termos comerciais: As regras do contrato entre a empresa que contrata um serviço de IA e a empresa que o fornece, incluindo o que se pode fazer com as respostas geradas.
- Autorização expressa: Permissão dada por escrito e para um caso concreto, diferente de uma permissão presumida pelo simples uso do serviço.
- Conjunto de dados de treino: o conteúdo organizado que serve de exemplo durante o ajuste de um modelo.
- Chatbot: Produto de IA em que a pessoa conversa com o modelo por texto; é o formato do Grok e do Claude.
- Processador gráfico (GPU): Chip usado para o cálculo pesado envolvido em treinar e executar modelos de IA.
- Megawatt: Unidade de potência elétrica, usada para dimensionar quanta energia uma instalação de data center pode entregar.
- Colossus 1: O data center da SpaceX em Memphis, no Tennessee, com mais de 220 mil processadores gráficos da NVIDIA, contratado em maio pela Anthropic em sua capacidade total.
- Blackbox AI: Serviço de terceiros citado na reportagem como rota usada por parte dos engenheiros depois do bloqueio de janeiro.
- Claude Code: Ferramenta da Anthropic citada entre as demandas de processamento atendidas pela capacidade de Memphis.
- XAI: empresa de IA citada na reportagem pelo uso de modelos da OpenAI, assunto de uma pergunta feita a Musk em abril.
- Abertura de capital: Operação em que uma empresa passa a ter ações negociadas em bolsa e precisa publicar documentos com contratos e valores relevantes.

Fonte: <https://istoedinheiro.com.br/spacex-ia-anthropic-treinamento-grok>

## Para onde ir depois

- Abra a página da Anthropic e localize os termos comerciais do plano usado pela sua empresa; anote a data da leitura, porque o texto muda e a versão anterior deixa de valer.
- Leia a reportagem original, do New York Times, e a cobertura da ISTOÉ Dinheiro com informações da Reuters, para acompanhar a linha do tempo.
- Refaça com a equipe a separação entre material interno e material gerado por modelo externo antes do próximo conjunto de dados, e salve o resultado no mesmo repositório do conjunto.
- Converse com quem administra as contas de IA na empresa sobre contas pessoais e serviços de terceiros, para que a regra fique aplicada no cotidiano em vez de virar exceção descoberta depois.

## Além do vídeo

- A ISTOÉ Dinheiro assinou o texto como da sua redação e registrou a publicação às 16:19 de 30/12/2026, encerrando o corpo da matéria com o crédito à Reuters.
