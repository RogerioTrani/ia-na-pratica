# Em setor regulado, 3 frentes travam o agente depois do protótipo

_2026-12-11 · reportagem_

Esta apostila explica o método que a equipe de engenharia de campo da Anthropic usa para levar um agente de IA da ideia à produção em grandes empresas. Você vai entender por que um protótipo costuma ficar pronto em dias, enquanto a produção leva bem mais tempo, sobretudo em setores regulados. Vai conhecer as cinco fases e as treze etapas do método e o que decide a passagem de cada uma. Ao final, saberá fazer a triagem de uma ideia de agente, montar o documento de requisitos e preparar a aprovação para entrar no ar.

## O contexto

![As três frentes em torno do agente: acesso aos sistemas, especialistas e aprovação.](figuras/01-o-contexto.png)

_As três frentes em torno do agente: acesso aos sistemas, especialistas e aprovação._

Hoje, uma equipe corporativa consegue montar um protótipo de agente funcional em dias. Chegar com esse protótipo à produção, porém, costuma levar muito mais tempo, especialmente em setores regulados. Segundo a Anthropic, a maior parte desse tempo vai para o trabalho em torno do agente, e não para o agente em si.

Esse trabalho em torno do agente tem três frentes. A equipe precisa de acesso aos sistemas de onde o agente lê e onde ele escreve. Precisa de horas de especialistas no assunto para revisar se as respostas estão certas. E precisa da aprovação de quem responde pelo resultado, normalmente as áreas de risco e compliance, caso algo dê errado.

Sem uma metodologia clara, esse caminho pode parecer grande demais. Áreas diferentes da empresa costumam ter expectativas distintas sobre o que o agente deve fazer e sobre quais provas exigem antes de entrar no ar. Sem método, os problemas aparecem tarde: falta de acesso a dados, um critério de aceite que muda e uma primeira revisão de segurança na semana anterior ao lançamento. O método apresentado aqui serve para antecipar esses passos e manter o projeto andando em direção à produção. A área ainda é nova, e muitas empresas estão construindo essa capacidade operacional agora.

## As cinco fases e as treze etapas

![As cinco fases do método, da priorização do caso de uso ao lançamento gradual.](figuras/02-as-cinco-fases-e-as-treze-etapas.png)

_As cinco fases do método, da priorização do caso de uso ao lançamento gradual._

O método tem cinco fases e treze etapas. A primeira fase é priorizar o caso de uso: decidir se o trabalho tem formato de agente, se vale a pena construí-lo e se a organização está pronta para isso. A segunda fase é descobrir e desenhar, o que inclui entender como o trabalho é feito hoje, desenhar a arquitetura do agente, a plataforma em que ele roda e os critérios de aceite.

A terceira fase é construir, avaliar e provar o agente em produção. Nela entram o protótipo, a criação dos evals, o ajuste do agente contra esses evals, a preparação do ambiente de produção e a execução em modo sombra, ao lado da equipe que faz o trabalho hoje. A quarta fase é a decisão de entrar no ar, com base nas evidências, e a assinatura final de aprovação. A quinta fase é sustentar: lançar o agente, reduzir a revisão humana à medida que ele ganha confiança e manter um dono que continue medindo o resultado.

O método funciona como um ciclo. Cada etapa prepara a seguinte, e os problemas que surgem tarde no projeto costumam ter origem em uma etapa anterior que foi pulada ou feita às pressas.

## Antes de priorizar: a ambição da empresa

Antes de escolher casos de uso, a empresa precisa definir sua estratégia de IA e o lugar que pretende ocupar no ecossistema. Programas de agentes bem-sucedidos começam com uma ambição clara e com alinhamento entre a liderança e o escritório de transformação. A pergunta central é até onde e com que velocidade a empresa quer ir, e como vai preparar a organização para essa mudança.

A ambição define quais casos de uso merecem prioridade e o quanto eles estão próximos da fronteira da tecnologia. O ritmo define a abordagem: a empresa pode transformar a organização por partes, em vários lugares ao mesmo tempo, ou criar uma versão nova da organização, construída desde o início de forma nativa em IA.

## Fase 1: a triagem da ideia

Empresas costumam ter de dezenas a centenas de ideias de casos de uso com agentes. O primeiro trabalho da equipe é reduzir essa lista aos casos de alto valor e prontos para construir. Cada caso passa por duas checagens, e a triagem costuma cortar muitas ideias.

Antes da checagem de formato, vale perguntar se outra solução resolve o trabalho melhor. Se um produto Claude existente já cobre a tarefa, o ponto de partida pode ser ele. Uma ferramenta sem IA pode ser melhor: um modelo de ML costuma ser mais adequado para previsão, um solver de otimização (OR) para otimização, código comum para fluxos totalmente determinísticos e uma única chamada de API para uma classificação ou um resumo em uma só passada. A maioria dos processos reais mistura tipos de solução. Uma revisão de sinistro, por exemplo, tem etapas determinísticas, algumas decisões de julgamento e muita busca e formatação de dados entre elas. Por isso o processo deve ser avaliado passo a passo: onde regras fixas bastam, a recomendação é escrever código.

Um erro comum é construir um agente para um trabalho que, ao ter as regras escritas, se revela totalmente determinístico. Esse erro sai caro porque o projeto avança antes de a pergunta básica ser respondida.

## Checagem 1: isso tem formato de agente?

Um bom caso com formato de agente aproveita a capacidade de raciocínio dos modelos e traz impacto real para o negócio. A checagem tem duas metades. Se a resposta for sim, ou quase sim, na maior parte dos itens, a recomendação é construir um agente.

A metade técnica pergunta se um agente consegue fazer esse trabalho bem. A metade comercial pergunta se vale a pena construí-lo. As duas metades juntas posicionam o caso numa grade de critérios técnicos e comerciais.

- Técnico, orquestração: o trabalho passa por várias etapas e sistemas, com raciocínio necessário entre elas?
- Técnico, julgamento: cada caso exige interpretar contexto, ambiguidade ou política, ou segue regras fixas?
- Técnico, dirigibilidade: existe um procedimento escrito (SOP), uma política ou um modelo para orientar o agente? Se não existe, alguém conseguiria escrever um em dias?
- Técnico, saída verificável: o resultado é estruturado e pode ser conferido, como um relatório, um protocolo, uma extração ou um memorando de decisão?
- Técnico, definição: em uma frase cada, dá para nomear o gatilho, as entradas e o que significa concluir?
- Comercial, valor: existe um resultado mensurável que o negócio se importa, como custo, tempo de ciclo, capacidade, receita ou redução de risco?
- Comercial, volume e frequência: o volume é alto o bastante para que a automação pague o retorno, já incluído o custo por caso?
- Comercial, tolerância a erro: o fluxo aguenta o modo de erro e o perfil de risco do agente? Se não aguenta, que revisão humana e que controles seriam necessários?
- Comercial, controles compensatórios: há camadas de controle, como revisão humana em duplas, conciliações e atestados, para que uma verificação perdida não leve um erro do agente ao resultado final?
- Comercial, durabilidade: o caso ainda valerá a pena daqui a um ano, ou novas capacidades dos modelos devem torná-lo desnecessário em pouco tempo?

## Checagem 2: a equipe está pronta para construir?

Um caso pode ter formato de agente e valor, e mesmo assim não estar pronto. Esta checagem olha o que a construção vai exigir e pergunta se cada item está no lugar ou tem data firme. Só depois disso uma equipe dedicada é designada. Os itens são estes:

Sistemas e ambientes: sistemas de origem e APIs identificados, credenciais e caminhos de rede confirmados e um ambiente de teste que espelhe a produção, para que nem os servidores MCP nem o ambiente de produção sejam bloqueados depois. Conhecimento do processo: SOPs atuais, lógica de decisão documentada e os casos de borda que as pessoas experientes resolvem por instinto. Acesso a dados: leitura dos dados reais de produção, de preferência com um jeito de gerar um snapshot. Pessoas: um DRI de negócio com autoridade para resolver casos em disputa, especialistas com tempo semanal dedicado, um engenheiro que consiga construir e publicar os conectores, um patrocinador executivo que destrave impasses e equipes prontas para adotar a nova forma de trabalho. Segurança e compliance: o caminho de revisão identificado e iniciado cedo o bastante para rodar em paralelo à construção, e não no dia do lançamento.

Segundo a Anthropic, é nessa lista que mora a maior parte do risco de cronograma. Os pedidos de acesso, o provisionamento de ambientes e as revisões de segurança e de arquitetura costumam depender de outras equipes e podem demorar mais que a própria construção. Por isso a recomendação é começar tudo isso no primeiro dia. Um caso com formato de agente que ainda não está pronto vai para a rota de adiamento, com uma lista curta do que precisa mudar. Os casos que passam nas duas checagens recebem equipe dedicada e seguem para a fase 2.

## Fase 2: a descoberta e o documento do agente

Em muitas empresas, o conhecimento de como o trabalho é feito hoje não está escrito, e quando está, costuma estar desatualizado. Ele fica com as pessoas que fazem o trabalho, que têm pouco tempo. Por isso a descoberta precisa usar bem esse tempo. A descoberta anda mais rápido quando há SOPs bem definidos, casos de borda claramente descritos, um DRI de negócio que resolve informações conflitantes, especialistas com tempo de revisão reservado e gravações de sessões de descoberta para o Claude analisar.

A descoberta é feita em uma série de sessões aprofundadas com especialistas do negócio e engenheiros. Nessas sessões, o fluxo é observado de ponta a ponta, registrando cada etapa e os sistemas e ferramentas usados. A equipe também registra métricas de base, como volume, tempo de ciclo, taxa de erro e a medida de qualidade que a área já usa. Essas métricas viram a linha de base de valor do caso.

As sessões geram o ARD (Agent Requirement Document), um documento de requisitos do agente, parecido com um documento de requisitos de produto. Ele cobre o problema de negócio e seu impacto, o fluxo atual, o escopo proposto para o agente, as barreiras de proteção e a revisão humana, os critérios de avaliação e sucesso, a segurança e a governança, os papéis, riscos e cronograma. Levantar os riscos e dependências de cada seção durante a descoberta dá a cada uma delas um dono e tempo para ser resolvida junto com a construção. Os problemas que aparecem na semana anterior ao lançamento são justamente as surpresas que costumam empurrar o prazo.

A dica do método é começar o ARD no primeiro dia da descoberta, antes de a maioria das seções estar preenchida. As lacunas do rascunho definem a pauta de cada sessão aprofundada, que é um uso muito melhor da hora de um especialista do que uma entrevista aberta. O rascunho também mostra cedo se o escopo é estreito demais para escalar ou amplo demais para ser viável tecnicamente. Ao fim da descoberta, o ARD é o documento de trabalho de onde parte o desenho do agente.

- Problema de negócio e impacto
- Fluxo atual
- Escopo proposto do agente
- Barreiras de proteção e revisão humana
- Avaliação e critérios de sucesso
- Segurança e governança
- Papéis, riscos e cronograma

## Desenhar o processo antes do agente

Com o processo atual mapeado, a tentação é encaixar um agente no fluxo antigo. O método sugere o contrário: repensar o fluxo de ponta a ponta, perguntando como ele deveria ser com um agente dentro. Alguns passos somem, outros entram, e o próprio fluxo pode mudar. Também vale planejar cedo como o novo processo se encaixa nos fluxos relacionados que dependem dele.

O estado-alvo define quais etapas o agente executa, quais continuam com pessoas e o que essas pessoas passam a fazer de outro jeito. Também define onde alguém revisa o trabalho do agente e o que acontece com o caso que ele não consegue resolver. A dica é escrever o estado-alvo no mesmo nível de detalhe do estado atual, para que os especialistas comparem os dois lado a lado e confirmem que nada do que fazem hoje foi deixado de fora.

Só então se desenha a arquitetura do agente para esse fluxo: gatilhos, ferramentas, pontos de decisão, caminhos de escalonamento e a divisão do trabalho entre sub-agentes e ferramentas. O método indica o texto Building effective agents como referência para os padrões composíveis que a equipe costuma usar primeiro.

## A plataforma do agente

Em seguida, desenha-se a plataforma do agente. Ela inclui os servidores MCP, que conectam o agente aos sistemas da empresa, o ambiente de execução (runtime) e a infraestrutura de apoio. Na primeira construção, esses componentes são desenhados junto com o caso de uso, porque são difíceis de acertar no abstrato. Depois, a plataforma deve ser reaproveitada: cada novo agente da mesma unidade de negócio se apoia nela, em vez de redesenhá-la.

Os servidores MCP são desenhados listando as leituras e escritas que cada etapa precisa. Elas são agrupadas em servidores, geralmente um por sistema de origem, e as ferramentas são desenhadas em torno das tarefas do agente, não espelhando cada endpoint de API. O ambiente de execução é o espaço isolado em que o agente roda e suas ferramentas são executadas, e seu desenho precisa levar em conta isolamento, tratamento de credenciais e acesso à rede. A infraestrutura de apoio cobre o ciclo de vida dos contêineres, o armazenamento do estado das sessões e a observabilidade.

Segundo o método, uma plataforma central compartilhada, com um runtime comum e um gateway MCP, reduz muito o tempo que as equipes gastam nessa etapa. Na experiência da Anthropic, uma plataforma por empresa ou por unidade de negócio funciona bem; uma nova plataforma para cada caso de uso, não.

## Critérios de aceite

Os critérios de aceite são tudo o que os aprovadores vão usar para julgar o agente. Eles cobrem os componentes mais críticos que definem o valor, o risco e a funcionalidade do agente. Devem ser acordados por escrito, com as equipes que vão assinar, antes de a construção começar.

Um ponto central é o prazo de travamento. Metas de qualidade específicas são um ponto de partida, e devem ser ajustadas depois de experimentos reais com dados reais, porque é difícil saber o que é alcançável antes disso. Mas, antes dos testes de produção, a meta precisa ficar fixa, porque uma barra que continua se mexendo é motivo comum de atraso no lançamento. A meta acordada é um portão para entrar no ar, não um teto: a equipe pode continuar melhorando o agente depois que ele estiver no ar.

- Metas de precisão: como são medidas, incluindo a cobertura de amostragem e a forma de testar regressões.
- Erros críticos: lista curta de falhas que o agente nunca pode cometer, ou que sempre devem ser detectadas, acordada com risco e compliance.
- Níveis de risco: tipos de risco organizados em faixas, com metas de precisão para cada faixa.
- Checkpoints com humano no ciclo: barreiras para ações de alto risco ou irreversíveis.
- Permissões: quais sistemas e dados o agente pode ler, em quais pode escrever e o que fica somente com pessoas.
- Interação: como o agente é acionado, onde os usuários veem o resultado e como escalonam ou corrigem a resposta dele.
- Métricas de negócio: as medidas antecedentes e as defasadas, e como cada uma terá sua linha de base.

## Fase 3: o protótipo e os evals

![Os cinco passos da fase 3: do protótipo ao modo sombra ao lado de quem faz o trabalho.](figuras/11-fase-3-o-prototipo-e-os-evals.png)

_Os cinco passos da fase 3: do protótipo ao modo sombra ao lado de quem faz o trabalho._

A fase 3 segue cinco passos: construir um protótipo do agente, criar os evals que definem o que é um bom resultado, ajustar o agente contra eles, preparar a produção e rodar o agente em modo sombra ao lado de quem faz o trabalho hoje. Na prática, os passos se sobrepõem, porque os evals crescem e o ajuste acontece durante o modo sombra. Ainda assim, o método recomenda começar na ordem indicada.

O protótipo é construído com base no SOP e no ARD. Ele reúne os blocos centrais do agente: o prompt de sistema, as skills que registram como o trabalho é feito, as ferramentas que alcançam os sistemas da empresa e o conhecimento que o agente consulta. Especialistas dão retorno sobre um protótipo muito mais rápido do que sobre uma especificação escrita. Depois da reação das SMEs à demonstração, a primeira versão funcional é construída no runtime escolhido.

## Criar os evals: o conjunto dourado

O agente é medido contra um conjunto dourado (golden dataset): casos reais, com as entradas que o agente recebe e os resultados que o trabalho deveria produzir. Quanto mais próximos da produção forem os dados de avaliação, melhor. O agente aprende com o trabalho que de fato vai fazer, e um agente construído sobre dados diferentes da produção continua com desempenho abaixo do ideal por mais tempo.

O melhor ponto de partida é um snapshot de cada sistema de produção que o agente lê, com todos os casos de um período, e não um conjunto de casos antigos escolhidos e exportados à mão pelas SMEs. O método recomenda montar os evals a partir de snapshots, servidos por servidores MCP simulados que correspondam aos equivalentes de produção. Usar dados de produção tem duas vantagens: elimina uma etapa intermediária, pois a equipe não precisa ajustar o agente primeiro em dados históricos e depois refazê-lo com dados reais, e antecipa o trabalho de preparar o ambiente de produção. Além disso, poupa as especialistas de criar casos de teste e deixa o tempo delas para revisar as respostas, marcar onde o agente errou e explicar em texto simples o que deveria ter feito. Uma interface de revisão simples costuma ajudar as SMEs a fazer isso sem tocar em código.

Por trás dela fica um harness de avaliação: um único comando roda todos os casos pelo agente, dá nota aos resultados e informa uma pontuação, para que cada rodada de retorno possa ser comparada com a anterior. O agente transforma esse retorno em propostas de mudança no prompt ou nas skills, que um engenheiro revisa, e cada correção vira um novo caso de eval.

- Congele as entradas como o agente as vê. Sem limpeza prévia nem seleção de casos: se o dado de produção é bagunçado, o dado de avaliação também deve ser.
- Respeite as proporções da produção. Cubra os caminhos comuns, os casos de borda e as variantes difíceis na mesma mistura que a equipe vê hoje.
- Guarde a justificativa, não só o rótulo. Um aprovado ou reprovado sem raciocínio diz que o agente errou, mas não ajuda a corrigir.
- Versione e trave o conjunto. Ajuste o agente contra uma versão congelada e adicione novos casos na versão seguinte. Se um caso se revelar errado, corrija ou remova, e considere isso antes de comparar duas execuções, para que uma mudança de nota reflita o desempenho do agente, e não o conjunto.
- Mantenha um conjunto de reserva. Mudanças repetidas em prompts e skills podem ajustar o agente ao conjunto de avaliação em vez da tarefa. Antes de cada liberação, confira o desempenho nos casos que não foram usados no ajuste.
- Combine o tratamento de dados sensíveis antes de qualquer movimentação deles.

## Como os evals são julgados

Os critérios de aceite da fase 2 viram graders. Quando a resposta pode ser comparada com exatidão, o grader é um teste baseado em código. Para decisões de julgamento, o grader é uma nota de um modelo, feita com base em uma rubrica redigida pelas SMEs, com as SMEs revisando uma amostra. A equipe costuma dar peso aos graders conforme o custo de cada erro. Em fluxos regulados, o erro que passa despercebido pesa muito mais que um alarme falso.

## Hillclimbing: ajustar o agente contra os evals

Hillclimbing é o processo iterativo de refinar as instruções do agente para melhorar o desempenho numa tarefa de referência, até que ele atenda aos critérios de aceite. A equipe costuma usar fluxos baseados no Claude Code para revisar as execuções, identificar modos de falha e propor melhorias. A ordem importa: agrupar as falhas antes de corrigir é o que mantém o agente ajustado ao fluxo de ponta a ponta, e não a casos isolados.

Uma iteração típica começa com a execução do conjunto completo, de preferência com várias tentativas por caso. Depois, as SMEs leem os rastros, ou seja, a saída e a transcrição completa com chamadas de ferramentas, raciocínio e resultados intermediários, e apontam os passos positivos e negativos. As falhas são então agrupadas por causa raiz, como parar antes de verificar a saída ou escolher a ferramenta errada. A correção começa pelo modo mais frequente, e não pelo caso mais recente. Em seguida, ajustam-se o prompt de sistema, as ferramentas ou as skills, e o conjunto completo é rodado de novo para confirmar a melhora e verificar que nada regrediu.

O método também recomenda corrigir o gabarito quando ele estiver errado. Um exemplo do texto: um revisor de sinistros marcou um caso como "aprovar", mas o agente negou corretamente, porque a política foi atualizada no trimestre anterior. Versões liberadas com registro claro ajudam a saber qual versão produziu qual resultado. Antes de começar, a equipe pode definir um orçamento e uma regra de parada, porque cada rodada roda todos os casos com os graders, e o custo de execuções longas soma depressa. Para checagens rápidas fora do ciclo, usa-se um subconjunto menor, e as execuções completas ficam para mudanças que valem a confirmação.

## Exemplo: a triagem de uma revisão de sinistro

Exemplo: uma revisão de sinistro tem etapas determinísticas, como conferir campos obrigatórios, algumas decisões de julgamento, como interpretar uma cobertura ambígua, e muita busca e formatação de dados no meio do caminho. Pelo método, a equipe não decide sobre o processo inteiro de uma vez. Ela avalia cada passo: os campos obrigatórios podem virar código comum; a busca e a formatação podem virar ferramentas; a interpretação ambígua é o trecho em que um agente agrega valor.

Depois dessa separação, o caso passa pelas duas checagens. O agente só entra onde o julgamento pesa, e a revisão humana fica definida no ponto em que o erro teria custo alto. Assim, o desenho do agente nasce do processo decomposto, e não de uma ideia genérica de automatizar a revisão inteira.

## Fase 3: ambiente de produção e modo sombra

Quando o agente atinge a meta no conjunto dourado, a pilha é levada para o ambiente de produção. A equipe interna publica os servidores MCP, os contêineres e o runtime do ambiente de teste na produção. Cada ferramenta passa a apontar para os sistemas de registro reais, com credenciais de produção. O agente é integrado aos sistemas ao redor, como gestão de casos, chamados ou repositórios de documentos. Depois, implementa-se o gatilho que inicia o agente, que pode ser uma agenda, um evento de um sistema anterior ou um pedido do usuário. Também é publicada a interface do agente, onde usuários e revisores veem o resultado e agem sobre ele. Por fim, são aplicadas a identidade do agente, os controles de acesso e as permissões acordadas nos critérios de aceite. Depois disso, o método recomenda um teste de fumaça em produção, para confirmar que o agente alcança todas as ferramentas e consegue concluir um caso.

Com a produção pronta, o agente roda em casos reais ao lado do processo atual, sem agir sobre as respostas dele. As SMEs avaliam o agente e o processo atual com a mesma rubrica. Os erros encontrados entram no conjunto dourado, e o ajuste continua. O modo sombra também cria confiança antes do lançamento, mede custo e latência e revela problemas de integração que nunca aparecem num ambiente de teste. O método recomenda colocar o agente em modo sombra o quanto antes, porque o ajuste pode continuar ali, e a equipe pode ir congelando casos reais em um conjunto de avaliação estático enquanto o agente trabalha de verdade.

## Fase 4: a aprovação para entrar no ar

Nesta altura, a decisão de entrar no ar deve estar quase mecânica. As áreas envolvidas já concordaram com os critérios da fase 2, e as evidências contra esses critérios já foram reunidas na fase 3. A equipe registra a decisão de ir ou não ir, com as evidências, e fecha a aprovação com o patrocinador de negócio e com as instâncias de governança exigidas. Por isso, combinar os critérios de aceite cedo, com as pessoas certas, compensa: os aprovadores confirmam uma meta que eles mesmos definiram, com as evidências que pediram.

Duas falhas ainda são comuns nesta fase.

- Nenhum dono único da decisão: várias áreas têm cada uma parte da decisão, e a escolha de ir ou não ir trava porque ninguém consegue tomá-la.
- A operação não está pronta: falta um dono nomeado, um gatilho de reversão ou uma equipe treinada. Em áreas reguladas, os documentos de governança podem não refletir o novo processo.

## Fase 5: o lançamento gradual

Depois da aprovação, a última fase é lançar o agente e mantê-lo funcionando. Ao contrário das fases 1 a 4, ela só termina quando o agente é aposentado. A equipe precisa decidir se lança tudo de uma vez, primeiro para certos tipos de caso ou por meio de um piloto com prazo. Em um lançamento gradual, começa-se pelos tipos de caso em que o agente foi melhor no modo sombra, e o escopo se amplia depois. A revisão humana segue a mesma lógica: a maioria dos agentes em trabalho regulado entra com uma pessoa conferindo parte ou toda a saída, até que as áreas de negócio e de risco concordem com as evidências que permitem revisar amostras menores.

O método recomenda também planejar a virada antes do lançamento, incluindo os casos já em andamento, e definir um gatilho de reversão específico o bastante para que quem estiver de plantão possa agir sem reunião. As pessoas que vão trabalhar com o agente precisam saber o que ele faz e o que não faz, como escalonar e como corrigi-lo. Elas também precisam saber que corrigir o agente é esperado, e não sinal de que algo deu errado. Treinamento não basta sozinho: explicar como o agente funciona muitas vezes não muda a forma como as pessoas trabalham. Para cada grupo de usuários, é preciso explicar por que usar: o que fica mais fácil, o que muda no dia a dia e o que continua com elas.

## Manter o agente

O método recomenda nomear um dono do agente antes do lançamento, normalmente o líder técnico do caso de uso com o líder das SMEs. O dono mantém os manuais de operação, a suíte de evals, os prompts e o procedimento de reversão atualizados. Isso permite que pessoas fora da equipe original rodem e alterem o agente. O dono também integra o agente ao processo de liberação já existente na empresa, para que mudanças em prompts, ferramentas ou no modelo sejam revisadas, testadas contra a suíte de evals e liberadas em etapas, como qualquer outro sistema de produção.

Depois do lançamento, o dono tem duas responsabilidades principais. A primeira é medir o agente: fazer controle de qualidade por amostragem sobre a saída real, rodar evals de regressão a cada mudança, incluindo atualizações de modelo, e criar alertas para desvio e para o custo por caso. Quando um revisor encontra um caso em que o agente errou, esse caso entra no conjunto dourado, para que a próxima mudança seja testada contra ele. A segunda é manter o agente e o SOP alinhados. Quando um procedimento muda, as instruções do agente são atualizadas no mesmo momento, para que ele não trabalhe com o guia antigo e o novo lado a lado. O caminho inverso também vale: cada decisão que as SMEs tomam durante a construção volta para o SOP, e a empresa fica com procedimentos mais afiados para suas pessoas, e não só para o agente.

## Quem ganha e quem perde

Quem ganha com o método é a equipe de trabalho, que enfrenta menos sobressaltos quando os problemas aparecem cedo. Os aprovadores também ganham, porque aprovam uma meta que definiram com as evidências que pediram. As especialistas ganham tempo: em vez de criar casos de teste, revisam a saída do agente, o que pesa menos no dia a dia delas.

Quem perde é quem trata o protótipo que funciona como a linha de chegada. Sem os pedidos de acesso e as revisões de segurança iniciados no começo, o projeto costuma atrasar justamente quando parecia pronto. Para o restante da organização, o ganho depende de as pessoas aceitarem a nova forma de trabalhar, e isso exige treinamento e gestão de mudança, além da própria tecnologia.

## O que ainda não se sabe

Algumas partes do método dependem de condições da empresa e precisam ser conferidas no caso concreto. As metas de qualidade são ponto de partida: é difícil saber o que é alcançável antes de experimentos com dados reais, e o método pede que elas sejam ajustadas nesse momento. Também é difícil antecipar o custo total de cada rodada de ajuste, que roda todos os casos com os graders; por isso, o orçamento e a regra de parada devem ser definidos antes de começar.

Sobre dados sintéticos, a orientação é cautela. O método desaconselha depender deles além dos primeiros protótipos, porque é difícil chegar a uma boa qualidade de avaliação com eles. A alternativa indicada são dados históricos higienizados e mascarados, que mantenham a estrutura e a bagunça que o agente vai de fato enfrentar. Quando o acesso aos dados reais demora, a equipe pode começar com casos históricos, com as SMEs anotando o raciocínio de cada resultado, mas isso costuma gerar mais trabalho no modo sombra, porque os registros históricos tendem a cobrir os caminhos comuns e raramente trazem o raciocínio.

Por fim, o agente pode aprender demais com o conjunto de avaliação. Mudanças repetidas podem ajustá-lo ao conjunto, e não à tarefa. Por isso, o conjunto de reserva e a revisão humana por amostragem das notas do modelo são parte da verificação, não um detalhe.

## O que você pode fazer

1. Liste as ideias de agente da sua área e, para cada uma, pergunte primeiro se um produto existente, um modelo de ML, um solver, código comum ou uma chamada de API resolve melhor. Resultado esperado: uma lista de casos que realmente pedem raciocínio.
2. Passe cada caso restante pelas duas checagens: formato de agente, com as perguntas técnicas e comerciais, e prontidão para construir. Resultado esperado: cada caso sai com uma rota clara, como construir, adiar ou descartar.
3. Comece hoje os pedidos de acesso a sistemas, de ambiente de teste e de revisão de segurança, sem esperar o protótipo. Resultado esperado: os pedidos estão feitos e têm data, em vez de aparecer na semana do lançamento.
4. Abra o ARD no primeiro dia da descoberta, mesmo com seções vazias. Resultado esperado: a lista de lacunas define a pauta da próxima sessão com especialistas.
5. Escreva o estado-alvo do processo no mesmo nível de detalhe do estado atual e leve os dois para as SMEs compararem. Resultado esperado: nenhuma etapa que elas executam hoje fica sem destino.
6. Acorde os critérios de aceite por escrito com quem vai assinar, antes da construção. Resultado esperado: uma meta fixa antes dos testes de produção.
7. Monte o conjunto dourado a partir de snapshots dos sistemas reais, congele-o com versão e separe um conjunto de reserva. Resultado esperado: uma base de avaliação estável para comparar cada mudança.

## Glossário

- ARD (Agent Requirement Document): documento de requisitos do agente, parecido com um documento de requisitos de produto, que reúne o problema, o fluxo atual, o escopo, a revisão humana, os critérios e os riscos.
- Compliance: área que verifica se a operação segue leis, normas e políticas internas.
- Critérios de aceite: metas e condições, acordadas antes da construção, que o agente precisa atender para entrar no ar.
- DRI (directly responsible individual): pessoa de negócio com autoridade para resolver casos em disputa e informações conflitantes.
- Eval: teste que mede o desempenho do agente em casos com resultado esperado.
- FDE (forward deployed engineer): engenheiro que atua dentro das empresas clientes para levar o agente à produção.
- Golden dataset (conjunto dourado): conjunto de casos reais, com entradas e resultados esperados, usado como referência para medir o agente.
- Grader: critério de nota de um eval, feito por código quando a resposta pode ser comparada com exatidão, ou por um modelo com rubrica quando há julgamento.
- Hillclimbing: processo iterativo de refinar as instruções do agente para melhorar o desempenho num conjunto de referência.
- Modo sombra (production shadow mode): execução do agente com dados reais, sem agir sobre as respostas, ao lado do processo atual.
- Runtime do agente: ambiente isolado em que o agente roda e suas ferramentas são executadas.
- Servidor MCP: componente que conecta o agente aos sistemas da empresa por meio de ferramentas.
- SME (subject matter expert): especialista no assunto do negócio que revisa as respostas do agente.
- Snapshot: cópia do estado de um sistema em um momento, usada para montar avaliações com dados parecidos com os de produção.

## Para onde ir depois

Os textos a seguir aprofundam partes do método. Leia-os na ordem em que cada tema aparece no seu projeto.

- Building effective agents: diferença entre fluxos de trabalho e agentes, e os padrões entre eles. Próximo passo: identifique qual padrão cabe no seu caso.
- Scaling Managed Agents: como separar o cérebro das mãos do agente. Próximo passo: avalie se a sua plataforma precisa dessa separação.
- Self-hosted Claude Managed Agents: como rodar o Claude Managed Agents na sua própria infraestrutura. Próximo passo: compare essa opção com a hospedagem gerenciada, considerando onde os dados podem ficar.
- Claude Agent SDK overview: visão geral do SDK para construir agentes. Próximo passo: monte um protótipo simples com ele.
- Securely deploying AI agents: como isolar agentes, gerenciar credenciais e controlar o acesso à rede. Próximo passo: revise o desenho de credenciais do seu protótipo.
- Writing effective tools for agents: como desenhar ferramentas que o agente usa bem. Próximo passo: reescreva uma ferramenta em torno de uma tarefa, e não de um endpoint.
- Define success criteria and build evaluations: como transformar critérios de aceite em evals mensuráveis. Próximo passo: converta cada critério da sua lista em um grader.
- Demystifying evals for AI agents: como pensar a avaliação de agentes. Próximo passo: crie um conjunto de reserva antes do próximo ajuste.

## Além do vídeo

- Ambição e estratégia de IA da empresa, com a discussão sobre transformar a organização por partes, em paralelo ou criando uma versão nativa em IA.
- Os critérios detalhados da checagem de formato de agente, como orquestração, controles compensatórios e durabilidade, além da grade que combina os critérios técnicos e comerciais.
- Orientação sobre desenho de servidores MCP, como agrupar leituras e escritas por sistema e modelar ferramentas em torno das tarefas.
- Componentes de infraestrutura de apoio: ciclo de vida dos contêineres, armazenamento do estado das sessões e observabilidade.
- Opções de hospedagem do runtime e da infraestrutura, e os critérios usados pelas equipes para escolher entre elas.
- Regras para o conjunto de avaliação, como congelar entradas, respeitar proporções, manter a justificativa e lidar com casos errados.
- Uso do Claude Code para agrupar trajetórias de agentes e feedback das SMEs em clusters de falhas, e a regra de corrigir primeiro o modo mais frequente.
- Lançamento em etapas por tipo de caso e reversão planejada, incluindo casos em andamento.
- Métricas do modo sombra, como custo e latência, e os problemas de integração que só aparecem em produção.
- Revisão dos processos de liberação e dos marcos de governança antes da construção, para adaptá-los à criação de agentes.
- Aposentadoria do agente como fim da quinta fase e a ideia de que o método gera também uma plataforma, uma suíte de evals e manuais reutilizáveis.
- Dados de tempo típicos de construção: o método afirma que o gargalo costuma ser a preparação do ambiente, o acesso, a disponibilidade de especialistas, a definição do escopo e a aprovação, e não a construção em si.
