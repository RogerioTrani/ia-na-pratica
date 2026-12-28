# A Claude sugeriu mais de 250 hipóteses a partir de dados genéticos

_2026-12-28 · noticia_

Esta apostila destrincha o Claude Conjectures, catálogo público de hipóteses científicas geradas com a Claude a partir de dados genéticos públicos, anunciado pela Anthropic em 17 de dezembro. Você vai entender a ordem dada ao modelo, o funil que levou 2,3 milhões de pistas a uma lista de algumas centenas, e por que nenhuma dessas conjecturas é descoberta confirmada. Depois vai poder ler o programa de bolsas com precisão: quanto entra em dinheiro, quanto entra em créditos, quem pode se candidatar, o que a Anthropic pede em seis meses e o que ela não promete. Vai conhecer, com nome e data, o que pesquisadores elogiaram e o que criticaram, e por que a briga de fundo é sobre quem financia qual pergunta científica. No fim, sai sabendo reproduzir o método com dados abertos seus: formular a hipótese, fixar os critérios de comparação antes do teste, validar com dados independentes e passar por revisão humana.

## O fato

A Anthropic abriu o Claude Conjectures, catálogo público anunciado em 17 de dezembro em anthropic.com/conjectures. O que foi publicado são conjecturas: hipóteses científicas ainda não testadas, que a empresa diz terem sido produzidas com a Claude a partir de dados genéticos públicos. Os temas vão de genes de tubarão a doenças autoimunes.

A estimativa de mais de 250 hipóteses vem da reportagem da MIT Technology Review publicada em 21 de dezembro. No anúncio, a empresa descreve várias centenas de conjecturas selecionadas. Nenhuma das duas formulações é uma contagem independente de descobertas confirmadas: são hipóteses, e a diferença entre os dois números é de fonte e de critério, não de resultado.

A própria Anthropic relata evidência experimental preliminar a favor de quatro delas, em um preprint, e isso não confirma o catálogo. A empresa informa que alguns colaboradores externos já começaram pesquisas. O lançamento gerou debate entre os pesquisadores entrevistados e citados pela cobertura, que discutem tanto o valor das ideias quanto o efeito de uma empresa privada financiar o teste delas.

Fonte: <https://www.anthropic.com/conjectures>

## Por que isso importa

Uma hipótese científica não vale pelo que ela afirma, e sim pelo que um experimento mostra depois dela. O ponto novo do Claude Conjectures é o catálogo ser público e vir acompanhado de verba para testar as ideias. A Anthropic paga pesquisadores de fora para rodar, no próprio laboratório, experimentos que podem confirmar ou derrubar uma conjectura que o modelo propôs.

Isso desloca uma decisão que tradicionalmente fica com agências de fomento e com pares acadêmicos: qual pergunta merece verba. Quem financia escolhe, na prática, o que a ciência vai testar primeiro. Uma empresa com catálogo próprio e programa de bolsas entra nesse jogo com uma vantagem que nenhuma agência tem: ela pode pagar rápido e pagar muitas coisas ao mesmo tempo.

O contexto pesa. Nos EUA, as verbas públicas de pesquisa enfrentam atrasos, menos concessões e mudança de prioridades. A reportagem de 21 de dezembro foi atualizada para esclarecer um ponto específico: o Congresso bloqueou os cortes propostos ao NIH, de modo que não se pode falar em queda generalizada do financiamento federal. Fala-se em incerteza, e incerteza basta para tornar tentadora qualquer porta que abra com dinheiro e prazo.

Para quem trabalha com IA aplicada, a lição é de método, não de biologia. O anúncio separa formalmente a pista gerada pela máquina da conjectura aprovada por humanos, e o programa separa o aporte inicial do resultado esperado. São duas fronteiras que todo mundo que usa IA para analisar dados precisa saber onde ficam.

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## Por que biologia não é matemática

Parte da resistência vem de uma diferença de natureza entre campos. Resultados em matemática podem ser provados no papel: basta a demonstração. Na biologia, uma afirmação sobre um gene ou uma via metabólica costuma exigir anos de experimentação com células, tecidos ou organismos vivos. A consequência é direta: para saber se a Claude é excepcionalmente boa em gerar ideias científicas, alguém tem de fazer os experimentos.

Isso explica por que a escala de geração não convence sozinha. Um modelo pode produzir milhões de pistas em semanas. Um laboratório testa uma delas em meses, com verba, reagentes, ética e agenda. A distância entre as duas velocidades é onde mora a desconfiança de biólogos céticos, que apontam esse obstáculo como algo que a matemática não tem.

O debate não é novo para o campo. Incentivadores de IA, incluindo o CEO da Anthropic, Dario Amodei, vinham dizendo há meses que o progresso visto na matemática naquele ano estava chegando à biologia também. O catálogo chegou como a prova prática da promessa, e também como o motivo da pergunta sobre o que muda para o pesquisador humano.

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## A instrução dada à Claude

A ordem dada à Claude foi procurar, nos dados genômicos públicos, o que fosse novo, incomum ou sem precedente. Algo que, se verdadeiro, mudasse a biologia ou abrisse caminho para uma ferramenta. A frase original da empresa, citada na cobertura, define o alvo pela consequência: "ache o que, se for verdade, muda o que sabemos", em vez de listar genes pouco estudados.

A equipe de biologia molecular trabalhou com agentes Claude sobre dados científicos públicos, entre eles genômica e estruturas de proteínas. Foram cerca de dois meses de trabalho conjunto entre pesquisadores humanos e agentes. Não foi uma pergunta solta respondida de uma vez: foi um processo contínuo de geração e filtragem sobre acervos abertos.

A empresa separa as pistas das conjecturas. As conjecturas passaram por análise, discussão e refinamento de pesquisadores humanos e são consideradas plausíveis, não confirmadas. O que saiu foi uma seleção curada, não a geração inteira. Essa distinção é a coisa mais útil do anúncio para quem copia o método: geração é etapa de máquina, conjectura é etapa com assinatura humana.

```
“novel, unusual, or unprecedented that would, if true, change our understanding of biology or provide us with a lead for a new tool.”
```

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## O funil: das pistas brutas ao catálogo

![O funil: 2,3 milhões de pistas brutas, 60 mil apresentadas a cientistas humanos e 690](figuras/05-o-funil-das-pistas-brutas-ao-catalogo.png)

_O funil: 2,3 milhões de pistas brutas, 60 mil apresentadas a cientistas humanos e 690_

O funil relatado na cobertura do lançamento traz três contagens de etapas sucessivas: 2,3 milhões, 60 mil e 690. As três contagens são momentos de um encadeamento em que a responsabilidade muda de mão, e por isso só se leem em sequência. A lista publicada vem depois, em outra etapa.

A Claude gerou 2,3 milhões de pistas brutas. Uma pista é ponto de partida, não descoberta comprovada: pode ser um padrão estranho em uma sequência, uma correlação entre genes, uma lacuna em estruturas de proteínas. Dali, 60 mil foram apresentadas a cientistas humanos da Anthropic. E 690 conjecturas foram encaminhadas por esses cientistas a uma equipe de especialistas.

São mais de 250 hipóteses publicadas na lista. É o encadeamento entre agentes e pesquisadores que está no catálogo, e por isso o número final não mede a qualidade do modelo: mede o quanto de trabalho humano foi embutido na peneira.

- 2,3 milhões de pistas brutas geradas pela Claude: insumo de busca, sem valor de descoberta.
- 60 mil pistas apresentadas a cientistas humanos da Anthropic: primeira leitura humana.
- 690 conjecturas encaminhadas por esses cientistas a uma equipe de especialistas: triagem de mérito.
- Mais de 250 hipóteses na lista publicada, etapa posterior ao funil descrito no anúncio.

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## O que a Anthropic paga por projeto aceito

O aporte de 120 mil dólares é inicial e chega por projeto aceito, não pela inscrição. Inscrever-se não gera direito a nada: a seleção segue as condições do programa, sem garantia de bolsa. Dentro do total, até 20 mil dólares cobrem custos indiretos; se a instituição exigir menos que isso, o saldo vai para a pesquisa.

Cada projeto aceito recebe ainda 100 mil dólares em créditos da Claude. A regra declarada é uma bolsa por conjectura. Um laboratório pode enviar mais de uma candidatura, e a Anthropic se reserva o direito de limitar as candidaturas por pesquisador ou organização, sem fixar um número. Dentro dos termos da bolsa, o laboratório pode destinar parte do aporte a outras pesquisas suas, o dinheiro não é carimbado exclusivamente para o experimento da conjectura.

Os 100 milhões de dólares citados no anúncio são o teto anunciado do programa, não valor já distribuído. Não há prazo fixo de inscrição, e a análise começa na primeira semana de janeiro. A diferença entre teto e desembolso é a armadilha de leitura mais comum nessa história: teto de programa não é orçamento disponível para o seu projeto.

Fonte: <https://www.anthropic.com/conjectures>

## Quem pode se candidatar

A inscrição exige vínculo com instituição acadêmica ou sem fins lucrativos, aprovação da instituição e acesso ao Claude pelo plano Team ou Enterprise. Os três requisitos são cumulativos: pesquisador independente sem instituição, ou instituição sem aprovação interna, ou laboratório que só tem plano individual de uso não atende às condições como estão anunciadas. O requisito de plano também significa custo de entrada, porque o acesso institucional ao Claude é condição, não cortesia.

Quem já trabalha em uma ideia estreitamente relacionada, inclusive com dados ainda não publicados, também pode se candidatar, sem abandonar o projeto próprio. É uma porta relevante: a candidatura não obriga o laboratório a congelar sua agenda nem a entregar dados inéditos para participar.

O formulário fica ao lado de cada conjectura no catálogo, na página do Claude Conjectures. A estrutura é incomum: a candidatura nasce da hipótese escolhida, não de uma chamada aberta por tema. Antes de escrever qualquer coisa, o pesquisador precisa ler a conjectura e decidir se ela é testável no seu laboratório com a infraestrutura que ele já tem.

- Vínculo com instituição acadêmica ou sem fins lucrativos.
- Aprovação da instituição para o projeto.
- Acesso ao Claude pelo plano Team ou Enterprise.
- Candidatura feita pelo formulário que aparece ao lado da conjectura escolhida no catálogo.

Fonte: <https://www.anthropic.com/conjectures>

## Progresso público em seis meses

O laboratório roda o próprio experimento, e os resultados pertencem aos pesquisadores. A Anthropic diz que não manda no que é publicado e pede que os resultados sejam compartilhados publicamente, inclusive quando o resultado é nulo. Resultado negativo virar material esperado é uma mudança importante: a conta do fracasso do teste não fica só com o cientista.

Para pleitear financiamento adicional, a condição é mostrar progresso publicamente em até seis meses. Um preprint ou um conjunto de dados público bastam. O programa não exige publicação concluída em periódico revisado dentro desse prazo e não promete nova bolsa. As duas coisas que a regra pede, então, são visibilidade e velocidade, não validação por pares.

É justamente aí que bate a crítica experimental. Tom Ellis, pesquisador de genômica do Imperial College London, chama o prazo de curto demais. Na estimativa pessoal dele, 90% das conjecturas não se testam nesse prazo, com cerca de 100 mil dólares para a pesquisa direta. O motivo que ele dá é de escopo: muitas conjecturas partem de achar coisas estranhas em organismos que os laboratórios não estudam, e um laboratório de micróbios não assume da noite para o dia um projeto de imunologia de beija-flor.

Leia a regra com cuidado: O prazo de seis meses é condição para pedir mais dinheiro, não exigência para receber o primeiro aporte nem prova de que a hipótese foi confirmada. Quem confunde as três coisas erra o cálculo do risco antes de se candidatar.

Fonte: <https://www.anthropic.com/conjectures>

## A leitura de quem viu valor na lista

Michael Eisen, professor de genética na UC Berkeley, comentou em 20 de dezembro. Para ele, a Anthropic criou um jeito automático de gerar proposta de tese de pós-graduação de primeira qualidade, e chamou isso de genuinamente interessante. A comparação é precisa e diz muito sobre o que o catálogo entrega: proposta de tese é uma pergunta bem formulada, com caminho plausível de teste, e não uma resposta.

Entender o elogio pelo que ele não afirma é parte da leitura. Uma boa proposta de tese é exatamente o que ainda não foi provado. Eisen está descrevendo qualidade de formulação, não resultado experimental. A cobertura registra que outros pesquisadores também compararam as conjecturas às perguntas que um pós-doutorando leva no primeiro ano, ou seja, questões afiadas, ainda sem evidência.

Fonte: <https://x.com/mbeisen/status/2134493784457224298>

## As reservas sobre a lista

Em 18 de dezembro, Michael Baym considerou raras as boas ideias e criticou a avaliação da qualidade feita pelos cientistas da Anthropic. Na leitura dele, o conjunto ficava perto do trabalho esperado de um pós-doutorando razoável no primeiro ano. A crítica tem duas pontas: o nível das ideias e o circuito fechado de quem as julgou, já que a primeira peneira foi feita por cientistas da própria empresa que publica e financia.

Um professor da Johns Hopkins chamou as conjecturas de "trivialities" e de perda de tempo; Tom Ellis, pesquisador de genômica no Imperial College London, considerou o prazo curto demais. Nenhuma das falas afirma ter invalidado o catálogo. A objeção não é "isso é falso", e sim "isso é óbvio demais, ou o prazo e o dinheiro para testar não fecham".

Em 17 de dezembro foi a vez de Vivek Natarajan, pesquisador do Google DeepMind, com o argumento mais estrutural: para ele, a escassez de conjecturas não verificadas não é o gargalo da ciência. A proposta dele é ampliar a capacidade de os cientistas conduzirem suas questões até a evidência experimental e a publicação revisada. Nessa visão, gerar mais hipóteses num sistema que já não consegue testar as que existem aumenta o estoque de perguntas órfãs, em vez de resolver o problema. São impressões de quem leu a lista, não validação experimental.

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## O incômodo de quem se vê substituído

Nikolay Kukushkin, pesquisador da Universidade de Nova York que estuda memória celular, se impressionou com o volume de ideias plausíveis e se pergunta qual será a relevância do cientista humano. Ele descreveu o sentimento de alguém que vê outro circular pelo próprio espaço de trabalho apontando problemas que ninguém tinha visto antes, e se pergunta se ainda mora ali. A admiração e a ansiedade vêm juntas, e é essa mistura que explica por que o catálogo mexeu com a área.

Kukushkin também critica o sistema acadêmico existente: para ele, o financiamento público à ciência caiu sob a administração Trump, e os laboratórios de IA entram nesse vazio. Ainda assim, evita ver a empresa como vilã, e diz que não acredita que reste aos cientistas muito poder de negociação, o que eles teriam a oferecer, na leitura dele, seriam as mãos.

Esse é o eixo que separa as reações. A cobertura registra que a controvérsia entre os biólogos mais críticos não é tanto se as ideias de Claude são boas, e sim o fato de a Anthropic pagar cientistas para testá-las e, ao fazer isso, poder influenciar, de forma crescente, como a ciência é feita. A escolha colocada na mesa é disputar verba pública minguada para testar a própria ideia ou aceitar o aporte para testar a ideia do modelo.

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## Confiança em xeque: a suspeita de apropriação

Um pesquisador de Berkeley viu semelhança entre uma conjectura do catálogo e assuntos que discutia com o chatbot, e alegou apropriação. Matt Durrant, pesquisador da Anthropic, negou e atribuiu aquela conjectura a dados públicos e a um preprint já existente. A matéria não estabelece apropriação e registra que a empresa não respondeu de imediato ao pedido de comentário. Até aqui, o que existe é uma suspeita levantada e negada, não um caso provado.

O efeito prático já aparece independentemente do desfecho. A liberação das conjecturas tornou alguns biólogos menos dispostos a usar a Claude, pelo receio de que o próprio trabalho deles vire matéria-prima das descobertas da empresa. Esse comportamento importa para qualquer um que use IA em trabalho sensível: a desconfiança muda o que as pessoas enviam, mesmo antes de qualquer prova de mau uso.

Outra crítica recorrente entre os mais céticos tem outra base: a de que a empresa se beneficia do acesso aberto aos dados científicos para construir modelos progressivamente mais capazes e depois fecha a porta, usando os modelos mais inteligentes para as próprias descobertas e cobrando dos cientistas o uso de versões menos capazes. É uma discussão sobre as regras do intercâmbio científico, não sobre a veracidade de uma conjectura específica, e a publicação a apresenta como a leitura desses pesquisadores, não como fato estabelecido.

Fonte: <https://x.com/mgdurrant/status/2134073330173174034>

## Os números

Cada número abaixo vem de um lugar diferente: anúncio da empresa, cobertura da reportagem ou comentário pessoal de pesquisador. Ler o valor sem o dono do valor é o erro mais comum neste assunto.

- 17 de dezembro: data do anúncio do catálogo, em anthropic.com/conjectures. Marca o início do programa, não um resultado.
- 21 de dezembro: data da reportagem da MIT Technology Review que estima mais de 250 hipóteses no catálogo.
- 2,3 milhões de pistas: volume bruto gerado pela Claude. São pontos de partida sem valor de descoberta; não indicam acerto nem qualidade.
- 60 mil pistas: o subconjunto apresentado a cientistas humanos da Anthropic.
- 690 conjecturas: as encaminhadas por esses cientistas à triagem de especialistas. É o corte mais estreito descrito no funil.
- Mais de 250 hipóteses: Estimativa da reportagem para a lista publicada, etapa posterior ao funil. No anúncio, a empresa fala em dezenas de milhares de candidatos e várias centenas de selecionadas; não há contagem independente de confirmação.
- Cerca de dois meses: Duração do trabalho conjunto entre pesquisadores humanos e agentes sobre dados públicos.
- Quatro conjecturas: As que a Anthropic relata ter evidência experimental preliminar a favor, em um preprint. Isso não confirma o restante do catálogo.
- 120 mil dólares: aporte inicial por projeto aceito, não por inscrição. Até 20 mil cobrem custos indiretos.
- 100 mil dólares: créditos da Claude por projeto aceito. A estimativa pessoal de Tom Ellis é que 90% das conjecturas não se testam em seis meses com esse valor para a pesquisa direta, opinião de um pesquisador, não medição.
- 100 milhões de dólares: teto anunciado do programa, não valor já distribuído.
- Seis meses: Prazo para mostrar progresso público e poder pleitear financiamento adicional. Não é prazo de artigo revisado nem garantia de nova bolsa.
- Primeira semana de janeiro: Início da análise das candidaturas, sem prazo fixo de inscrição.
- Team ou Enterprise: Planos de acesso ao Claude exigidos como condição de candidatura.

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## O que muda para você

Imagine que você tem um arquivo de vendas fictícias e quer usar IA para achar algo que valha investigação. A pergunta que o caso Claude Conjectures ensina a fazer não é "o que você conclui sobre estas vendas", e sim "o que aqui seria novo, incomum ou sem precedente". A diferença é de contrato: na primeira formulação, o modelo entrega uma narrativa; na segunda, entrega candidatos a teste.

Faça isso em duas camadas, como o catálogo faz. Primeiro, deixe o modelo gerar pistas: padrões estranhos, combinações que ninguém olhou, anomalias recorrentes. Nenhuma dessas pistas é conclusão, elas são o equivalente às 2,3 milhões de pistas brutas do caso da Anthropic, só que na sua escala. Depois, faça você mesmo a triagem humana que a Anthropic fez: escolha as poucas que são testáveis com os dados que você tem acesso e com o esforço que você pode pagar.

O ganho está na separação entre hipótese e conclusão. Detectar um padrão não prova novidade nem causalidade, e escala de geração não prova qualidade. Se você registra a hipótese por escrito, com o critério que a derrubaria, o teste seguinte tem alvo fixo. Se você pula essa etapa, acaba escolhendo a conclusão depois de ver o número, que é exatamente o que o catálogo evita ao chamar suas entradas de conjecturas.

Para quem trabalha com IA em produto, o espelho é direto: a Anthropic não publicou a geração inteira, publicou uma seleção curada e rotulou cada item como plausível e não confirmado. Uma entrega interna de IA que mistura as duas coisas, o que o modelo inventou e o que os dados sustentam, é a que gera decisão errada com ar de autoridade.

## O que fazer hoje

São duas trilhas possíveis: Ler o caso como notícia, ou copiar o método para o seu material. Os passos abaixo servem para as duas.

1. Abra anthropic.com/conjectures e leia o catálogo. Resultado esperado: você vê as conjecturas publicadas e confirma que cada uma tem um formulário ao lado, o que mostra que a candidatura nasce da hipótese escolhida.
2. Escolha uma conjectura e classifique-a em uma frase: o dado de onde ela saiu e o experimento que a testaria. Resultado esperado: você consegue distinguir, na prática, pista gerada de afirmação comprovada.
3. Se você pensa em se candidatar, confira as três condições antes de escrever qualquer proposta: vínculo com instituição acadêmica ou sem fins lucrativos, aprovação da instituição e acesso ao Claude pelo plano Team ou Enterprise. Resultado esperado: você sabe se atende às condições ou o que falta, com a análise começando na primeira semana de janeiro e sem prazo fixo de inscrição.
4. Pegue um conjunto aberto de dados seu, um arquivo de vendas fictícias serve, e pergunte à IA o que ali seria novo, incomum ou sem precedente. Resultado esperado: uma lista de pistas que ainda não são conclusões.
5. Registre cada hipótese por escrito e estabeleça os critérios de comparação antes de testar. Resultado esperado: o critério não muda depois que você vê o resultado.
6. Valide as hipóteses com dados independentes dos que geraram a pista, e nunca envie informação confidencial sem autorização. Resultado esperado: o teste não confirma o que o mesmo dado já insinuava.
7. Antes de qualquer decisão, exija evidência e passe por revisão humana. Resultado esperado: nenhuma conjectura vira escolha de produto ou de pesquisa sem um responsável nomeado.

Fonte: <https://www.anthropic.com/conjectures>

## O que conferir

Os números e as declarações deste assunto têm donos diferentes, e a força de cada um depende de onde veio. Antes de repetir qualquer um deles, confira a etiqueta correta.

- Conjectura não é descoberta: O catálogo se apresenta como hipóteses plausíveis e não confirmadas. Fato é a existência da lista; a validade de cada item é hipótese.
- As quatro conjecturas com evidência experimental preliminar vêm de um relato da própria Anthropic, em preprint. Preprint não é periódico revisado, e isso não confirma o catálogo inteiro.
- O funil de 2,3 milhões, 60 mil e 690 são contagens de etapas sucessivas relatadas na cobertura, não três taxas de corte independentes. O total publicado é outra etapa.
- Mais de 250 é estimativa da reportagem de 21 de dezembro; várias centenas selecionadas é a formulação do anúncio. Não existe contagem independente de descobertas confirmadas nesse caso.
- 100 milhões de dólares são teto anunciado do programa, não valor distribuído. 120 mil dólares são aporte inicial por projeto aceito, sem garantia de concessão, e a Anthropic pode limitar candidaturas por pesquisador ou organização sem fixar número.
- Os comentários de Michael Eisen e Nikolay Kukushkin são impressões e posições de quem leu a lista. Nenhum deles é validação experimental, e nenhum dos críticos afirma ter invalidado o catálogo.
- A estimativa de que 90% das conjecturas não se testam em seis meses é cálculo pessoal de Tom Ellis, não medição de programa.
- A alegação de apropriação feita por um pesquisador de Berkeley não foi estabelecida pela matéria. A Anthropic negou, por meio de Matt Durrant, e atribuiu a conjectura a dados públicos e a um preprint já existente. Trate como em aberto.
- Sobre as verbas públicas nos EUA, o quadro é de atrasos, menos concessões e mudança de prioridades. A reportagem foi atualizada para registrar que o Congresso bloqueou os cortes propostos ao NIH, o que impede falar em queda generalizada do financiamento federal.
- Escala de geração não prova qualidade. Detectar padrão não prova novidade nem causalidade. Só teste com dados independentes autorizados move uma hipótese para结论.
- Confira as condições de uso de qualquer dado antes de enviá-lo a um modelo: informação confidencial não vai sem autorização.
- O prazo de seis meses condiciona o pedido de financiamento adicional, não a primeira bolsa, e não exige artigo revisado no prazo nem promete nova bolsa.

## Glossário

- Conjectura: Afirmação plausível ainda sem prova experimental, que serve de ponto de partida para um teste.
- Pista: Sinal observado nos dados que sugere algo a investigar; está um degrau abaixo de conjectura e não passou pela triagem humana.
- Preprint: Versão de um trabalho científico divulgada antes da revisão por pares.
- Revisão por pares: Avaliação de um trabalho por outros pesquisadores do campo antes da publicação em periódico.
- Custo indireto: Parcela do aporte que cobre despesas institucionais da pesquisa, como infraestrutura e administração.
- Créditos de uso: Valor em consumo do modelo que acompanha a bolsa, separado do dinheiro da pesquisa.
- Plano Team ou Enterprise: Modalidades de acesso ao Claude exigidas como condição de candidatura.
- Genômica: Área que estuda o conjunto de genes de um organismo.
- Estrutura de proteína: Arranjo tridimensional da molécula, usado como dado de entrada em busca de padrões biológicos.
- Doença autoimune: Condição em que o sistema de defesa do corpo ataca tecidos próprios.
- Triagem: Etapa em que humanos decidem o que avança e o que é descartado.
- Dados independentes: Conjunto diferente daquele que gerou a hipótese, usado para testá-la sem confirmar a si mesmo.
- Pós-doutorando: Pesquisador que já concluiu o doutorado e faz pesquisa de aprofundamento; usado nas críticas como régua comparativa do nível das conjecturas.
- NIH: Agência federal dos EUA de financiamento de pesquisa biomédica, citada no contexto das verbas públicas.

## Para onde ir depois

A história tem seguimento certo: Os primeiros testes anunciados pela Anthropic, os comentários públicos dos pesquisadores e a abertura da análise das candidaturas na primeira semana de janeiro.

- Leia o catálogo e as condições do programa, inclusive o formulário ao lado de cada conjectura, em https://www.anthropic.com/conjectures.
- Leia a cobertura da reação da biologia ao lançamento, com as críticas e os elogios com data, em https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/
- Acompanhe os comentários públicos que estruturam o debate: a leitura favorável de 20 de dezembro em https://x.com/mbeisen/status/2134493784457224298, as reservas de 18 de dezembro em https://x.com/baym/status/2133952661582127344 e em https://x.com/StevenSalzberg1/status/2133726285197095393, e o argumento do gargalo de 17 de dezembro em https://x.com/vivnat/status/2133652832809365914.
- Consulte a negativa da empresa sobre a suspeita de apropriação, de 18 de dezembro, em https://x.com/mgdurrant/status/2134073330173174034.
- Pratique o método no seu material: Uma pergunta de novidade sobre um conjunto aberto de dados, hipóteses registradas, critérios fixados antes do teste e validação com dados independentes autorizados.
- Reveja a lista a cada novo anúncio de programa de financiamento privado para pesquisa: o ponto decisivo é quem escolhe qual pergunta recebe verba, mais do que a qualidade da ideia.

Fonte: <https://www.technologyreview.com/2026-12-21/1154381/why-biologists-sense-an-ai-reckoning-ahead/amp/>

## Além do vídeo

- Um post citado pela reportagem descreve o arranjo oferecido pela Anthropic como um Y Combinator para a ciência.
- Uma bióloga do MIT sugeriu, na reportagem, que a Anthropic poderia buscar novidades científicas passando pente-fino em mensagens que o sistema sinaliza como risco de biossegurança.
- Um biólogo da Universidade Nacional de Seul escreveu no LinkedIn que está tirando o laboratório de vez da Anthropic, por não confiar que a empresa não usa as ideias dele.
- A reportagem usa também a formulação quase 300 pistas para o conjunto de leads que os cientistas julgariam aproveitáveis, outra forma de descrever o mesmo catálogo, sem contagem própria.
- Kukushkin aponta um problema anterior à IA no sistema acadêmico: biólogos costumam se adequar aos interesses de um pequeno grupo de periódicos comerciais prestigiosos.
