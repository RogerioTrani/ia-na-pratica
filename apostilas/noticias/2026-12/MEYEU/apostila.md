# Você sabe conferir o que a IA entregou hoje?

_2026-12-22 · noticia_

A OpenAI publicou em 14 de dezembro de 2026 um texto assinado pelo chefe de alinhamento da empresa, Kai Chen, e pela própria OpenAI, chamado "Preserving human understanding in the age of superintelligence", em que trata de um problema que quase ninguém coloca na mesa: quando passamos tarefas importantes para os modelos, ganhamos velocidade e perdemos, sem perceber, a prática de julgar o que voltou. A apostila explica o mecanismo dessa troca, as três frentes que a empresa diz estar seguindo e o que cada uma pede na prática. Você vai entender o que é RSI e por que automatizar experimentos não é o mesmo que persegui-lo, o que é um safety case e o que quem assina se compromete a fazer. E vai sair com um teste de uma linha para aplicar na sua semana e saber onde ficam os limites do que o texto promete.

## O fato

Em 14 de dezembro de 2026, a OpenAI publicou o texto "Preserving human understanding in the age of superintelligence", classificado como Company, Safety and Alignment, assinado por Kai Chen (Head of Alignment) e pela OpenAI. O texto descreve como a empresa pretende manter a pesquisa de IA sob direção humana e afirma que não persegue o autoaperfeiçoamento recursivo completo, a sigla RSI.

O argumento central cabe em uma frase: Delegar pode produzir resultados melhores do que qualquer humano ou grupo de humanos alcançaria no mesmo prazo, mas, com o tempo, delegar pode virar dependência, corroendo a capacidade de julgamento independente que precisamos manter para continuar no comando. A empresa diz que um futuro em que a humanidade é uma dependente bem cuidada de algo mais eficiente, confortável, entretida e recompensada por atividades que já não influenciam a direção da civilização, não é um futuro que devemos querer.

Esse texto não trata dos riscos óbvios. A própria OpenAI coloca o assunto ao lado de misuse (mau uso), desrupção econômica e comportamento de modelo desalinhado, e diz que enfrentá-los continua sendo prioridade urgente no trabalho de pesquisa e de política. O que o texto olha é o que sobra em pé mesmo se esses riscos forem administrados: manter a agência humana num mundo com superinteligência.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Por que delegação vira dependência

Dependência e delegação parecem a mesma coisa no dia a dia: você escreve o pedido, o modelo devolve o trabalho e você usa o resultado. A diferença está em quem está treinando. Quando você delega uma tarefa e ainda examina o que voltou, o julgamento continua em uso. Quando passa a aceitar o resultado sem examinar, o julgamento vira capacidade que enferruja, e a queda não aparece em nenhuma semana normal, porque nada quebrou: apenas parou de ser verificado.

A OpenAI descreve isso como consequência do próprio sucesso dos modelos. Quanto mais capazes eles ficam, mais tentadora é entregar mais raciocínio e mais decisão, porque a rota automatizada é mais rápida e mais barata. Por isso a empresa fala em incentivos contrários: mecanismos que façam valer a pena inspecionar a fundo as saídas que têm consequência e exercitar julgamento independente em vez de pular essa etapa.

Note o que isso significa para o seu trabalho. O risco não é o modelo errar de forma dramática. É você chegar num ponto em que errar deixaria de ser notado por você, porque a conferência foi a primeira parte eliminada da rotina. É por isso que a empresa trata entendimento humano como meta explícita de pesquisa e não como efeito colateral.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Entendimento humano como meta explícita

Antes de propor qualquer regra, o texto define o alvo. Progresso científico e progresso moral, diz ele, sempre dependeram de dar sentido ao que antes era incompreensível. Se continuarmos escalando capacidade de modelo sem preservar a habilidade de entender e direcionar o trabalho deles, corremos o risco de nos tornarmos beneficiários estagnados de um progresso do qual já participamos.

Isso não quer dizer que é preciso entender tudo antes de aplicar. O texto usa dois exemplos históricos para mostrar que verificação muitas vezes basta. Ensaios clínicos fornecem evidência de que um tratamento funciona sem que saibamos o mecanismo de ação exato. Engenheiros melhoraram bastante a eficiência das máquinas a vapor décadas antes de as fundações da termodinâmica existirem. Em ambos os casos, o resultado foi usado com segurança baseado em verificação, não em compreensão.

O critério que o texto oferece é a consequência do erro: dependendo de como você pretende usar um resultado e do que acontece se estiver errado, a verificação pode bastar. Mesmo assim, a recomendação é continuar investindo em entendimento, e os modelos devem explicar suas saídas e ajudar a construir abstrações úteis para raciocinar sobre como e por que suas soluções funcionam. Em pesquisa de IA, o padrão é mais alto: a compreensão teórica de deep learning continua limitada, e produzir uma descrição mais rigorosa de como esses sistemas funcionam é tratado como objetivo de pesquisa importante.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Compreensão não é fixa

O texto admite o objeção óbvia: Preservar nossa capacidade de entender e direcionar o progresso limita o que é possível com IA. A resposta tem duas partes. A primeira é que a compreensão humana não é fixa, e os modelos devem ser treinados para ajudar a desenvolver conceitos e ferramentas de raciocínio que expandam a cognição. A segunda é que um futuro compreensível ainda pode trazer mudanças significativas: uma solução pode ser muito mais fácil de entender do que de descobrir.

Para sustentar a segunda parte, o texto lista o que surpreenderia: que curar o câncer, reverter o envelhecimento biológico, alcançar abundância material universal ou explorar os confins da galáxia exigissem ideias além da compreensão humana. A empresa quer trabalhar para expandir a compreensão humana e limitar as capacidades da IA em relação a ela, e não o contrário.

O texto traz um diagrama com três círculos que serve como mapa dessa ideia. Num círculo estão as capacidades atuais do modelo, com programação e prova de teoremas matemáticos. Noutro está a compreensão humana atual, que inclui escolher perguntas de pesquisa que valem a pena, boa escrita e a cura do câncer. No terceiro, a compreensão humana em expansão, estão coisas que hoje estão além da fronteira: nova física de propulsão, reversão do envelhecimento biológico, raciocínio sobre o comportamento de populações grandes de agentes e entender por que redes neurais generalizam. O próprio texto avisa que as posições no diagrama são ilustrativas, ou seja, servem para mostrar a ordem de grandeza da fronteira, não uma linha de chegada medida.

Uma nota de rodapé esclarece o que a empresa entende por ampliação: ferramentas e interfaces que apoiam as habilidades cognitivas existentes, sem presumir aprimoramento biológico nem interface cérebro-computador.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Três perguntas que continuam em aberto

O texto não fecha o assunto. Ele lista três perguntas sem resposta e é honesto sobre isso, o que importa porque qualquer plano de entendimento humano esbarra nelas. Cada uma delas muda o que você deve esperar de um sistema que promete ser compreensível.

A primeira é de quem é o entendimento necessário. Nenhuma pessoa precisa entender tudo, porque o conhecimento já está distribuído entre especialistas e instituições. O problema é que entender as partes pode não ser suficiente para avaliar o todo. Um time em que cada um compreende sua peça pode, junto, não ter ninguém capaz de julgar o sistema completo.

A segunda é como sustentar a expertise. Se a automação avança sobre a pesquisa, como os novos pesquisadores vão adquirir a experiência necessária para exercer julgamento independente? A resposta da empresa é manter oportunidades de treinamento, mentoria e participação real em pesquisa, mesmo quando delegar o trabalho seria mais rápido ou mais barato.

A terceira é como a compreensão se traduz em agência. Um grupo de elite que preserva o entendimento não garante que as outras pessoas consigam influenciar de forma significativa as decisões que moldam suas vidas. Preservar entendimento, sozinho, não resolve a governança democrática num mundo em que o poder está concentrado.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Primeira frente: pesquisa que preserva e amplia o entendimento

A primeira das três frentes da abordagem atual é investir em direções de pesquisa que preservem e aumentem o entendimento humano. A premissa é direta: não devemos presumir que modelos e suas saídas continuarão legíveis para humanos por padrão. Legibilidade, aqui, é uma propriedade que o produto teria que ter por construção, e não um acaso.

Dentro dessa frente, a empresa lista cinco linhas de trabalho. Cada uma ataca um jeito diferente de o trabalho do modelo ficar difícil de conferir, e juntas mostram que o problema depende sobretudo de quão fácil é olhar por dentro do que ele fez, e quão capaz o sistema é pesa menos.

- Treino sob supervisão mais fraca: Desenvolver métodos de treino que exijam que os modelos produzam trabalho que IAs ou humanos menos capazes possam avaliar com segurança.
- Legibilidade e comunicação: Treinar e avaliar modelos conforme suas explicações ajudam humanos a raciocinar sobre o trabalho por baixo. A OpenAI admite que internamente já sofre com modelos produzindo escrita prolixa e artefatos que dificultam avaliar o trabalho subjacente.
- Escalonamento transparente do computo em tempo de teste: buscar ganhos de capacidade a partir de coordenação multiagente e de mais computo de inferência, mantendo o trabalho de cada agente e o processo como um todo inspecionável.
- Interpretabilidade e monitoramento: Investir em métodos para examinar os internos do modelo e detectar falhas que não aparecem nas saídas nem no raciocínio que ele mesmo declara.
- Ferramentas de supervisão de pesquisa: Melhorar ferramentas internas para inspecionar experimentos, rastrear resultados até as evidências que os sustentam e revisar código e configurações de treino propostos pelo modelo.

Fonte: <https://openai.com/index/preserving-human-understanding>

## A régua que ainda não existe

O buraco no meio do plano. O texto diz que a área precisa de benchmarks que meçam a distância entre o que os sistemas de IA são capazes de produzir e o que humanos conseguem entender ou verificar com segurança. Essas medições deveriam informar quando o desenvolvimento precisa desacelerar ou parar. Mas transformar medição em limite concreto continua, nas palavras do próprio texto, uma pergunta aberta.

Guarde essa distinção, porque ela é o limite de tudo que o texto promete. Existe a intenção de que a medição freie o progresso, e existe um padrão pronto que diga quanto pode ser construído. Hoje só a primeira existe. Enquanto a régua não é construída, a afirmação de que determinado trabalho é verificável depende de julgamento humano, não de número.

A empresa diz estar construindo métricas quantitativas do entendimento e do controle que pesquisadores têm sobre pesquisa assistida por IA, para avaliar se essa supervisão funciona na prática. E faz um pedido ao setor: essa é uma área em que os desenvolvedores devem andar juntos, é preciso padrão compartilhado entre empresas e regras compartilhadas sobre o ritmo do desenvolvimento. A OpenAI diz que vai continuar publicando suas medições de progresso e trabalha nessas regras em conjunto.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Segunda frente: quem responde tem que explicar

A segunda frente é criar incentivos para o entendimento mantendo responsabilidade humana. Como delegar raciocínio está se tornando mais tentador, a empresa quer mecanismos que valham a pena para examinar a fundo as saídas com consequência. Na OpenAI, isso é mantido por autorias humanas e revisão explícita de safety cases.

Um safety case é o caso de segurança que acompanha um trabalho: a descrição do que roda, das proteções exigidas e das evidências de que isso é seguro. Quem é dono do trabalho precisa ser capaz de explicar por que a evidência sustenta sua avaliação e o que mudaria sua ideia. Essa segunda pergunta é a mais importante das duas, porque é ela que separa quem analisou de quem apenas assinou.

Na hora de escrever o texto, a empresa pedia que os donos de carga de trabalho fizessem uma declaração com este conteúdo: entender claramente os tipos de trabalho cobertos pelo caso de segurança, entender as proteções exigidas por ele, e acreditar que os trabalhos rodando sob aquele caso, conforme descrito, de boa-fé, não causarão incidentes de segurança, incluindo sandbox escape. E acrescenta a parte que cria consequência: se um incidente ocorrer, os responsáveis são encarregados de investigar o que deu errado e de corrigir as deficiências do caso. O texto avisa que a redação exata pode evoluir.

O ponto prático dessa frente é que a responsabilidade é nominal. Não basta dizer que o time revisou; existe uma pessoa que assina, que tem de explicar a evidência e que, quando algo falha, tem de descobrir o porquê e consertar o processo.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Exemplo: a declaração no dia a dia de um time

Imagine que, num time, o trabalho automatizado mais importante é a rotina que gera relatórios a partir de dados de clientes e propõe decisões com base neles. Sob a lógica do texto, essa rotina tem um dono. Esse dono precisa conseguir responder duas perguntas em qualquer dia: por que a evidência coletada sustenta a conclusão proposta, e o que mudaria sua ideia se a evidência fosse outra.

Na prática, isso muda três momentos da semana. Antes de aceitar o relatório, o dono rastreia o resultado até as evidências que o sustentam, que é exatamente o tipo de coisa que as ferramentas de supervisão de pesquisa do texto procuram tornar possível. Depois, ele escreve a condição de discordância, a evidência que o faria mudar de ideia, e é isso que assina junto com o caso. E se aparecer um relatório claramente errado, a resposta é investigar o que deu errado no processo e corrigir a falha, não apenas corrigir aquele caso.

O exemplo também mostra onde a declaração não ajuda. Se o time aceita o texto do relatório porque ele é bem escrito, a declaração vira assinatura vazia. O texto da OpenAI trata escrita prolixa e artefatos confusos como problema real de conferência dentro da própria empresa, então prolixidade é justamente o que mascara a ausência de julgamento.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Terceira frente: RSI sob direção humana

O assunto mais pesado do texto tem sigla: RSI, recursive self-improvement. O texto define autoaperfeiçoamento recursivo completo como um ciclo fechado de desenvolvimento em que sistemas de IA desenham, treinam e usam gerações sucessivas de modelos, sem humanos avaliando a pesquisa e decidindo quais resultados adotar ou escalar.

A distinção que a empresa faz é importante e é o oposto do alarme. Automatizar experimentos ou geração de dados sintéticos dentro de limites definidos e revisados por humanos não constitui, por si só, RSI completo. Mesmo assim, o texto diz que isso pode criar riscos significativos e exigir controle de ritmo. E dá o outro lado da moeda: envolvimento humano é necessário, mas não suficiente para controle significativo. Mesmo pesquisa que entendemos pode rapidamente produzir sistemas que não conseguimos avaliar, alinhar ou proteger de forma confiável. A frase final dessa parte é a mais dura: a OpenAI não persegue o RSI completo.

O que no lugar existe é um processo com dono humano. A empresa quer treinar modelos capazes de conduzir experimentos em larga escala e de propor novas abordagens para o desenvolvimento de IA. Mas, antes de incorporar um método a um treino grande, um dono humano de pesquisa deve apresentar a evidência experimental e responder perguntas de pesquisadores com experiência relevante na área. E as decisões de treinar ou implantar os sistemas resultantes também precisam ser sustentadas por safety cases revisados criticamente por humanos.

O objetivo declarado é preservar a capacidade dos pesquisadores de acompanhar a pesquisa e tomar decisões deliberadas e informadas sobre avanços de capacidade, mesmo quando isso deixa o progresso mais lento.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Por que o time que se chamava RSI mudou de nome

O texto traz uma nota de rodapé que explica uma mudança interna por causa do nome. Chamar uma das equipes de pesquisa de RSI criou confusão sobre se a intenção era que sistemas de IA construissem suas próprias sucessoras sem direção ou supervisão humanas. Para esclarecer o foco, a equipe passou a se chamar Research Intelligence.

Vale registrar o que essa troca faz e o que não faz. Ela remove uma ambiguidade de comunicação: o rótulo deixava de dizer com precisão o que o time fazia, e agora diz. Ela não substitui nenhuma das salvaguardas descritas no texto, porque a proteção anunciada está no processo, com dono humano, apresentação de evidência e safety cases revisados, e não no nome do grupo. Se você vir a equipe citada em algum lugar, o nome atual é Research Intelligence.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Os números

- 14 de dezembro de 2026: a data de publicação do texto no site da OpenAI. Indica quando o posicionamento foi ao ar; não é prazo, meta nem data de qualquer mudança em sistema algum.
- 3: o número de frentes da abordagem atual declarada no texto: pesquisa que preserva e amplia o entendimento, responsabilidade humana e RSI sob direção humana. São frentes anunciadas, não um protocolo verificado de fora.
- 5: as direções de pesquisa dentro da primeira frente: treino sob supervisão mais fraca, legibilidade e comunicação, escalonamento transparente do computo em tempo de teste, interpretabilidade e monitoramento, ferramentas de supervisão de pesquisa.
- 3: as perguntas que o texto deixa em aberto: de quem é o entendimento necessário, como sustentar a expertise e como o entendimento se traduz em agência.
- 2: as linhas que um dono de trabalho precisa conseguir responder: por que a evidência sustenta a avaliação e o que mudaria sua ideia. Quem responde só a primeira assinou sem julgar.
- 1: o teste prático de uma linha que sai desta leitura: qual evidência faria você discordar da resposta do modelo. Se a linha não aparece no papel, não houve julgamento.
- Nenhuma régua pronta: O texto afirma que a área precisa de benchmarks que meçam a distância entre o que a IA produz e o que humanos entendem ou verificam com segurança, e que transformar medição em limite concreto permanece pergunta aberta. Ou seja, hoje não existe número que diga até onde ir.

Fonte: <https://openai.com/index/preserving-human-understanding>

## O que muda para você

Se você usa IA no trabalho, o que muda é o critério de qualidade. A pergunta deixa de ser "o resultado está bom?" e passa a ser "eu conseguiria conferir este resultado, e quem menos experiente no meu time conseguiria?". A própria meta da empresa é que o trabalho possa ser avaliado por humanos ou IAs menos capazes que o modelo, e não pelo sistema mais brilhante entregue sem que ninguém entenda.

Isso tem um custo prático e a empresa o assume: aceitar progresso mais lento com sistemas menos eficientes, se isso preservar a capacidade de entender e moldar o mundo. Em decisões concretas, isso significa que um caminho mais lento e verificável pode ser a escolha certa quando o erro custa caro, e que verificação pode bastar quando o erro é barato e reversível.

E tem uma consequência desconfortável para quem quer crescer na área. Se toda a pesquisa fosse automatizada, ninguém formaria o julgamento que hoje existe, porque julgamento vem de ter visto errado e corrigido. Por isso o texto defende manter treinamento, mentoria e participação real em pesquisa mesmo quando delegar seria mais rápido ou mais barato.

Fonte: <https://openai.com/index/preserving-human-understanding>

## O que fazer hoje

![Passos para listar evidências e conferir a resposta que você mais automatizou.](figuras/14-o-que-fazer-hoje.png)

_Passos para listar evidências e conferir a resposta que você mais automatizou._

1. Pegue a tarefa que você mais automatizou e liste, em uma folha, as evidências que sustentam a última resposta que o modelo entregou nessa tarefa. Resultado esperado: uma lista de evidências, ou a constatação de que não há nada ali para listar.
2. Escreva uma linha ao lado dessa lista: Qual evidência faria você discordar da resposta do modelo. Resultado esperado: uma frase específica que nomeia o que derrubaria a conclusão. Se a linha não sai no papel, essa página em branco é o seu alarme, e a dependência já começou.
3. Confira se a resposta veio acompanhada de explicação que dá para usar: o que o modelo fez, por que fez assim e como verificar. Resultado esperado: você consegue repetir o caminho da resposta em seus próprios termos, sem precisar confiar na aparência de segurança do texto.
4. Escolha uma parte do seu trabalho para continuar fazendo manualmente esta semana, mesmo quando automatizar seria mais rápido ou mais barato. Resultado esperado: você mantém em uso o julgamento que a automação foi treinando a substituir.
5. Se você responde por algum trabalho ou carga, deixe por escrito por que a evidência sustenta sua avaliação e o que mudaria sua ideia, e assuma que, se algo falhar, a investigação do que deu errado e a correção da falha no processo são sua responsabilidade. Resultado esperado: existe um nome e uma frase que podem ser cobrados.
6. Ao olhar para um sistema automatizado em série, verifique o todo e não só as partes: cada peça pode estar compreendida e o conjunto ainda pode estar fora do alcance de quem julga. Resultado esperado: você identifica se alguém no time consegue avaliar o sistema completo.

Fonte: <https://openai.com/index/preserving-human-understanding>

## O que conferir

- Não confunda verificação com entendimento. O texto é explícito: dependendo do uso e das consequências de estar errado, a verificação pode bastar, como nos ensaios clínicos e nas máquinas a vapor. Mas isso não é licença para parar de investir em entendimento.
- Entender as partes não garante entender o todo. A pergunta de quem é o entendimento necessário segue aberta, e um time em que cada um compreende sua peça pode não ter ninguém capaz de avaliar o sistema inteiro.
- Automatizar experimentos ou gerar dados sintéticos dentro de limites revisados por humanos configura um RSI incompleto, e o texto diz que isso ainda pode criar riscos significativos e exigir controle de ritmo. Não trate "não é RSI" como "é seguro".
- A participação humana é necessária, mas não suficiente. Mesmo pesquisa que entendemos pode produzir rapidamente sistemas que não conseguimos avaliar, alinhar ou proteger de forma confiável.
- Não existe régua pública que diga o quanto de um trabalho automatizado dá para entender. O texto chama de pergunta aberta a tradução de medição em limite concreto, então qualquer número nesse terreno é promessa, não medição disponível.
- O diagrama de capacidades versus compreensão é ilustrativo, como o próprio texto avisa. Use-o como mapa do que está além da fronteira atual, não como linha de chegada medida.
- Mudar o nome do time de RSI para Research Intelligence é uma correção de comunicação. É fato declarado no texto; o que ele não prova é que o processo de supervisão seja eficaz, e é para isso que a empresa diz estar desenvolvendo métricas quantitativas.
- Trate o texto como posicionamento da empresa sobre o que ela faz e quer fazer, não como norma externa. Ele mesmo se apresenta como ponto de partida, publicado para provocar discussão mais ampla sobre por que esse objetivo importa e como persegui-lo.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Glossário

- RSI (recursive self-improvement): Ciclo fechado de desenvolvimento em que sistemas de IA desenham, treinam e usam gerações sucessivas de modelos, sem humanos avaliando a pesquisa e decidindo o que adotar ou escalar.
- Superinteligência: O sistema acima de qualquer pessoa, cujo desenvolvimento a OpenAI diz preferir nunca construir do que construir tirando da humanidade o controle do próprio futuro.
- Delegação: Entregar uma tarefa a outro, no caso, ao modelo, mantendo a avaliação do resultado.
- Dependência: O estado em que, com o tempo, quem delega perde a prática de avaliar e deixa de manter o julgamento independente.
- Legibilidade: Quão fácil é para um humano olhar o trabalho de um modelo e raciocinar sobre ele.
- Safety case: O caso de segurança que acompanha um trabalho, com a descrição do que roda, as proteções exigidas e as evidências de que é seguro, revisado criticamente por humanos.
- Autoria humana (human authorship): A exigência de que exista uma pessoa que responda pelo trabalho e explique a evidência.
- Computo em tempo de teste (inference compute): o cálculo gasto quando o modelo produz a resposta, e não quando ele é treinado.
- Coordenação multiagente: Vários agentes trabalhando em conjunto na mesma tarefa, o que exige que o trabalho de cada um continue inspecionável.
- Interpretabilidade: Métodos para examinar os internos do modelo e detectar falhas que não aparecem nas saídas nem no que ele declara sobre seu próprio raciocínio.
- Benchmark: Medida comparativa que permite avaliar sistemas; aqui, a que mediria a distância entre o que a IA produz e o que humanos conseguem entender ou verificar.
- Deep learning: A família de técnicas de redes neurais usada nos modelos atuais, cuja compreensão teórica a empresa considera ainda limitada.
- Sandbox escape: O incidente citado na declaração como exemplo do que o trabalho não deve causar, ou seja, o programa escapa do ambiente restrito em que deveria rodar.
- Pacing (controle de ritmo): O freio no avanço do desenvolvimento, com regras compartilhadas entre laboratórios.
- Agência: A capacidade de influenciar as decisões que moldam a própria vida, que o texto distingue de simplesmente compreender.
- Research Intelligence: O novo nome da equipe de pesquisa que se chamava RSI, adotado para esclarecer que o objetivo não é deixar a IA construir suas sucessoras sem direção humana.

Fonte: <https://openai.com/index/preserving-human-understanding>

## Para onde ir depois

O caminho natural é ler o texto na fonte e aplicar o teste de uma linha na tarefa mais automatizada da sua semana antes de qualquer outra coisa.

A OpenAI publicou na mesma linha editorial outros textos que aprofundam cada parte deste assunto: "Towards safety cases for frontier AI training" (28 de setembro de 2026, Safety and Alignment), "Perplexity and Intelligence" (22 de novembro de 2026, Research), que é a referência citada no texto para o compartilhamento de medições de progresso, "Research acceleration: The view inside OpenAI Research" (6 de setembro de 2026), "Staying in the loop: Measuring human oversight of agent-mediated AI research" (18 de dezembro de 2026, Research), sobre medição da supervisão humana de pesquisa mediada por agentes, "The judgement bubble" (15 de dezembro de 2026, Intelligence Age) e o documento "Industrial Policy for the Intelligence Age".

- Leia o texto completo em openai.com/index/preserving-human-understanding, prestando atenção nas três frentes e nas três perguntas que ficam em aberto.
- Aplique hoje o teste da linha da discordância na tarefa que você mais automatizou e guarde o resultado, mesmo que ele seja uma página em branco.
- Escolha uma parte do seu trabalho para continuar fazendo manualmente nesta semana e registre o que você aprendeu ao conferir o resultado.
- Se você responde por algum trabalho, escreva por que a evidência sustenta sua avaliação e o que mudaria sua ideia, e revise esse texto quando o trabalho mudar.
- Leia "Towards safety cases for frontier AI training" e "Staying in the loop: Measuring human oversight of agent-mediated AI research" para entender como a empresa quer medir a supervisão humana.

Fonte: <https://openai.com/news/>

## Além do vídeo

- A disposição explícita de aceitar progresso mais lento com sistemas menos eficientes, se isso preservar a capacidade de entender e moldar o mundo.
- Os dois exemplos históricos de que verificação pode bastar: ensaios clínicos sem conhecimento do mecanismo de ação e a melhoria da eficiência das máquinas a vapor antes da termodinâmica.
- A observação de que a compreensão teórica de deep learning permanece limitada e que uma descrição mais rigorosa de como esses sistemas funcionam é objetivo de pesquisa.
- A recomendação de que os modelos expliquem suas saídas e ajudem a construir abstrações úteis para raciocinar sobre como e por que suas soluções funcionam.
- A nota de rodapé que define ampliação como ferramentas e interfaces que apoiam as habilidades cognitivas existentes, sem aprimoramento biológico nem interface cérebro-computador.
- A decisão de treinar modelos capazes de conduzir experimentos em larga escala e de propor novas abordagens para o desenvolvimento de IA.
- A menção de que as decisões de treinar ou implantar os sistemas resultantes precisam ser sustentadas por safety cases revisados criticamente por humanos.
- A lista de itens além da fronteira atual do diagrama: nova física de propulsão, reversão do envelhecimento biológico, raciocínio sobre comportamento de populações grandes de agentes e entender por que redes neurais generalizam.
- A advertência de que preservar entendimento não resolve a governança democrática num mundo em que o poder está concentrado.
- A referência ao texto "Industrial Policy for the Intelligence Age" como parte do mesmo conjunto de posicionamento da empresa.
