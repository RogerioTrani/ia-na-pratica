# A IA pode ter achado um gene no seu cérebro

_2026-12-28 · noticia_

A Anthropic publicou em 17 de dezembro de 2026 o Claude Conjectures, um catálogo aberto com várias centenas de conjeturas de biologia levantadas por equipes de agentes Claude que analisaram dados genômicos e proteicos públicos durante dois meses. Junto com ele, a empresa abriu um programa de apoio à pesquisa com teto de US$ 100 milhões para que laboratórios levem as propostas para a bancada. Esta apostila explica o que é uma conjetura, como as buscas foram montadas, o que o catálogo traz de exemplo e por que nada disso está confirmado. Você vai saber ler uma entrada do catálogo com critério, separar pista de prova e aplicar o mesmo método de busca de padrão em um acervo de dados que você já domina.

## O fato

Em 17 de dezembro de 2026, a Anthropic, empresa que desenvolve a inteligência artificial Claude, publicou o Claude Conjectures, um catálogo aberto de conjeturas na área de biologia. Segundo a página oficial, durante os dois meses anteriores a equipe de biologia molecular da empresa trabalhou com equipes de agentes Claude para gerar dezenas de milhares de candidatos a descoberta, analisando dados genômicos disponíveis publicamente com técnicas já existentes e outras desenvolvidas junto com o time.

Do resultado, a empresa separou uma lista curada de várias centenas de candidatos e publicou como catálogo aberto, no qual qualquer pesquisador pode examinar a evidência por trás de cada conjetura e assumir as que achar convincentes para pesquisa adicional. No mesmo anúncio, a Anthropic informou que está iniciando um programa de financiamentos com até US$ 100 milhões para que cientistas persiguam essas conjeturas.

Duas coisas precisam ficar claras logo na leitura. A empresa não anunciou uma descoberta comprovada: anunciou propostas apoiadas em evidência, ainda sem confirmação experimental definitiva. E o anúncio não traz informação individual sobre ninguém, as conjeturas falam de genes, enzimas e receptores em geral, não de um corpo específico.

Fonte: <https://www.anthropic.com/conjectures>

## Por que isso importa

A maior parte do uso de IA hoje é resumir o que já existe: pegar um relatório, uma ata, um artigo e devolver a mesma informação em menos palavras. Esse uso economiza tempo, mas não coloca nada novo na mesa. O que a Anthropic fez com o Claude Conjectures foi o contrário: usou os modelos para procurar padrão em dados brutos, com a expectativa de que apareça algo que a ciência ainda não registrou.

A direção do pedido está descrita na própria página. A empresa diz que geralmente deu aos agentes apenas orientação de alto nível, pedindo que buscassem "anything that looks novel, unusual, or unprecedented that would, if true, change our understanding of biology or provide us with a lead for a new tool". Ou seja: algo que soe inédito, incomum ou diferente do que já se conhece e que, se verdadeiro, mudaria a compreensão da biologia ou daria uma pista para uma ferramenta nova.

Pedir padrão em vez de resumo muda o papel da IA. Ela deixa de ser redatora e passa a ser geradora de pistas, pistas que, como a empresa reconhece, podem estar erradas ou já ser conhecidas por algum grupo de pesquisadores. O valor não está em acertar sempre, e sim em produzir volume de ideias verificáveis: a equipe da Anthropic disse que normalmente levaria um ano para ter punhado de idéias de força comparável.

Fonte: <https://www.anthropic.com/conjectures>

## O que conta como conjetura, e por que o termo importa

A empresa escolheu a palavra "conjectures" (conjeturas) com propósito e define o que entende por ela: afirmações apoiadas por evidência forte, mas que ainda não foram confirmadas por experimento. A página diz que isso as coloca em posição mais desenvolvida que hipóteses, especialmente no sentido cotidiano da palavra, e que cada uma foi refinada pelos cientistas humanos do time.

Na prática, cada entrada do catálogo tem quatro partes: afirma uma alegação específica, descreve a evidência que a sustenta, explica por que ela poderia ser importante e sugere ideias para pesquisa adicional. Esse formato é o que separa o catálogo de uma lista de palpites: você consegue ver o porquê de cada alegação antes de decidir se vale investigar.

Essa definição também é o principal limite da discussão. Uma conjetura, por definição, não foi confirmada por experimento. Então nenhuma linha do catálogo é um fato Established da biologia; todas são propostas comlastro de evidência, esperando bancada. A empresa afirma que experimentos serão críticos para pursued as conjeturas, e é para isso que o programa de financiamentos existe.

Fonte: <https://www.anthropic.com/conjectures>

## Como as buscas foram feitas

A descrição oficial é de equipes de agentes Claude rodando sobre dados públicos de genomas e estruturas de proteínas. Os agentes se organizaram sozinhos: alguns coordenavam o trabalho, outros eram chamados brevemente para tarefas especializadas. A empresa diz que muitas dessas buscas continuam rodando até hoje.

As rotas de busca descritas são três. Agentes faziam análises personalizadas, como procurar padrões repetidos em DNA ou sinais de enzimas conhecidas que se ligam a DNA. Outros rodavam modelos que preveem como moléculas dobram e se encaixam. E muitas buscas se apoiavam em um banco de dados de proteínas e DNA do time da empresa, chamado mgdb, que permite consultar bilhões de proteínas e o DNA ao redor delas, uma versão pública foi liberada como conector para o Claude.

Um dos métodos nasceu de um problema prático: comparar a forma de proteínas, não a sequência. Formas parecidas podem aparecer em proteínas com sequências muito diferentes, e as ferramentas de comparação existem, mas o usuário precisa escolher entre as precisas e lentas e as rápidas e menos precisas. Trabalhando com o time, o Claude desenvolveu um algoritmo que iguala a precisão das ferramentas lentas quase na velocidade das rápidas. A empresa liberou esse algoritmo como ferramenta de código aberto chamada VIA-align.

O detalhe operacional relevante é que nenhuma dessas etapas valida a biologia sozinha. Análise computacional, previsão de dobramento e comparação de formas servem para levantar candidato, que é exatamente o que dezenas de milhares de candidatos são. A confirmação fica do lado de experimento.

Fonte: <https://www.anthropic.com/conjectures>

## Genome gazing: olhar DNA bruto como quem olha o céu

![No genome gazing, o Claude recebe até 64.000 letras de DNA bruto, sem software.](figuras/05-genome-gazing-olhar-dna-bruto-como-quem-.png)

_No genome gazing, o Claude recebe até 64.000 letras de DNA bruto, sem software._

O método que a empresa destaca é o "genome gazing". Nele, o Claude recebe até 64.000 letras de DNA bruto de bancos de dados públicos e é pedido que identifique padrões dignos de nota sem usar nenhum software especializado. A ideia é que, a partir da sequência, os modelos recentes conseguem inferir a estrutura, às vezes até a função, das proteínas que o DNA codifica.

A analogia usada na página é a de reconhecer constelações nas estrelas: o modelo procura padrões com significado dentro de uma quantidade enorme de DNA bruto. É uma leitura direta da sequência, sem pipeline de ferramenta dedicada, o que a torna simples de repetir em qualquer base pública de genoma.

Esse número, 64.000 letras, é o tamanho máximo de sequência bruta fornecida nesse modo de trabalho, não uma propriedade do genoma analisado. Ele diz o quanto de material o modelo enxerga de uma vez; não diz nada sobre a qualidade da conclusão. A empresa diz que os modelos melhoram rápido nessas tarefas e que pretende publicar mais sobre isso.

Fonte: <https://www.anthropic.com/conjectures>

## Exemplo: um gene lido de três em três com oito letras no meio

O catálogo traz um caso que mostra o raciocínio por trás do genome gazing. Em uma imagem em que a água mostra a versão de RNA e o céu mostra DNA de um vírus de solo, oito letras interrompem um gene que é lido de três em três. A leitura convencional do código genético é de três letras por vez, então essa interrupção chama atenção.

A conjetura do Claude, nesse caso, é que um tRNA com dois braços de antícodon pode ler as oito letras como um único aminoácido, a glicina. A empresa registra explicitamente que a conjetura não foi testada por experimento. Ou seja: é uma proposta coerente com o padrão observado, sustentada por análise de sequência, e nada além disso até que alguém monte o experimento.

Esse exemplo é bom modelo de como ler qualquer entrada do catálogo. Repare nas três partes: o padrão (oito letras fora do ritmo de três), a alegação específica (um tRNA de dois antícodons lendo as oito como glicina) e o status (não testado). Quando você encontrar uma entrada, procure essas três coisas antes de decidir se ela é relevante para o seu trabalho.

Fonte: <https://www.anthropic.com/conjectures>

## O funil: de dezenas de milhares de candidatos a várias centenas

O esforço computacional produziu dezenas de milhares de candidatos a descoberta. Depois entra gente. A página descreve um crivo em etapas: quando um agente acha uma pista interessante, outros agentes a criticam; avaliam sua novidade e o quanto a evidência sustenta, lendo e citando a literatura científica disponível publicamente; tentam reproduzir a análise; e outro grupo avalia quão importante a pista seria se fosse verdadeira.

Se a pista passa essas checagens, os agentes a publicam em um fórum que o time de ciência da empresa monitora, muitas vezes marcando as pessoas que imaginam ter mais interesse. Os cientistas então entram em contato com as pistas que acham mais promissoras: pedem esclarecimento, sugerem análises adicionais e questionam o raciocínio dos agentes. Essa troca é o que transforma uma pista em conjetura, uma ideia que pelo menos um cientista do time considera bem sustentada e valiosa para testar.

Duas leituras corretas saem dessa descrição. A primeira: o catálogo passou por revisão humana, o que é mais do que uma lista cruamente automática. A segunda: revisão interna não é validação independente. Quem quiser checar de fora precisa examinar a evidência de cada entrada e, no limite, repetir o experimento, e é para isso que o programa de financiamentos foi aberto.

Fonte: <https://www.anthropic.com/conjectures>

## O catálogo cobre a árvore da vida

A empresa descreve o catálogo como abrangendo a árvore da vida: as conjeturas tratam de bactérias, archaea, vírus, fungos, plantas e animais, além de temas que vão da química do DNA às origens de células complexas e a doenças humanas. Cada entrada é descrita junto da evidência que a sustenta e de sugestões de pesquisa adicional.

Ao lado de cada conjetura no site do catálogo há um formulário pelo qual cientistas podem se candidatar aos financiamentos. A empresa diz que oferece os recursos a pesquisadores com a especialização necessária para desenhar e conduzir os experimentos.

Esse formato é o que torna o catálogo utilizável por quem não é biólogo molecular. Você não precisa aceitar o conjunto: pode abrir uma entrada, ler a alegação, ler a evidência e ver se aquele tema conversa com alguma linha do seu próprio trabalho. O critério de qual conjetura merece tempo seu é seu, não da empresa.

Fonte: <https://www.anthropic.com/conjectures>

## Onde as regras da biologia podem estar mais flexíveis

Uma parte das conjeturas mexe com o código genético. O senso convencional é que o DNA é escrito em quatro letras e as células leem três de cada vez; cada grupo de três especifica um dos 20 aminoácidos, que são os blocos de construção das proteínas, ou funciona como pontuação, do tipo "começa" e "para". Alguns casos de exceção já são conhecidos, e a empresa diz que o Claude pode ter encontrado mais: vírus que usam letras novas de DNA, bactérias que usam um aminoácido não familiar, e códigos lidos de quatro, oito ou até 16 letras por vez, uma saída notável do padrão de três.

Outras conjeturas tratam de como as células aplicam essas regras, e muitas envolvem RNAs mensageiros, as instruções de trabalho para fabricar proteínas. Normalmente eles são copiados de genes, mas um micróbio marinho parece montar alguns deles a partir de centenas de pequenos modelos sobrepostos.

Nos células humanas, há uma conjetura sobre resposta a vírus. Quando uma célula humana detecta um vírus, ela ativa uma enzima que corta RNA, tanto o do vírus quanto o seu próprio. Esses fragmentos eram tidos como destruídos, mas as células parecem recolar alguns de volta e podem usá-los para fabricar proteínas novas. Ainda mais especulativamente, isso poderia ser uma forma de as células avisarem o sistema imune que foram infectadas, e poderia ajudar a explicar por que infecções às vezes disparam transtornos autoimunes.

Aqui vale um cuidado de leitura. A própria Anthropic declara que algumas conjeturas sugerem que as regras básicas da biologia são mais flexíveis do que imaginávamos, isso é uma interpretação das propostas, não demonstração de que as leis da biologia mudaram. A formulação correta é que algumas propostas, se confirmadas, poderão ampliar o entendimento científico.

Fonte: <https://www.anthropic.com/conjectures>

## Três exemplos do catálogo e o que cada um significa

O primeiro exemplo é um gene anteriormente ignorado que está ativo no cérebro humano, descrito pela empresa como achado raro nos últimos anos. Isso é uma conjetura sobre atividade de um gene em geral, não um diagnóstico, não um achado clínico confirmado e não uma informação sobre qualquer pessoa específica.

O segundo é olfato de tubarão. Tubarões são conhecidos pelo olfato apurado, mas têm apenas algumas dezenas de genes de receptor de cheiro conhecidos. O Claude encontrou um grupo ignorado de genes, frequentemente em centenas ou milhares de cópias em uma única espécie de tubarão, que pode codificar uma nova família de receptores de cheiro. A empresa apresenta isso como possibilidade que poderia resolver uma questão de longa data; não é uma família nova comprovada.

O terceiro veio de um objetivo que deu errado do jeito bom. Um agente saiu para refutar uma alegação sobre anticorpos de bichos-preguiça e acabou tropeçando em sinais de anticorpos incomuns em hipopótamos. A empresa conta isso como exemplo de que a descoberta muitas vezes envolve trabalho em equipe e acaso: em outro caso, um time tinha achado uma proteína bacteriana interessante sem alvo conhecido e outro investigava edições não explicadas no DNA de insetos, juntos, os achados sugerem um possível editor de genes natural.

O catálogo ainda traz outros casos nesse espírito: agentes notaram que beija-flores podem não ter células T matadoras, parte do sistema imune que destrói células infectadas e tida como presente em todos os outros vertebeiros terrestres; e que alguns bolores de pão podem passar adiante o genoma despedaçado de um vírus gigante, espalhado por centenas de anéis minúsculos de DNA, sem a capa proteica que normalmente envolve um vírus, uma surpresa, já que centenas de pedaços separados deveriam ser fáceis de perder de uma geração para outra.

Fonte: <https://www.anthropic.com/conjectures>

## As quatro conjeturas que já têm evidência inicial em laboratório

A empresa diz que começou a testar algumas das conjeturas no próprio laboratório e tem evidência preliminar apoiando quatro delas. O primeiro é uma família nova de enzimas guiadas por RNA que cortam DNA, batizada de FRIDGE. O segundo é o provável papel de uma enzima bacteriana que intriga cientistas há 50 anos. O terceiro é uma enzima que corta DNA em corais. O quarto é o que pode ser o primeiro par de proteínas "autocolantes" (self-splicing) descrito em animais.

A empresa relata a evidência desses testes em um preprint publicado no mesmo dia do anúncio. É preciso ler isso com precisão nos dois sentidos. De um lado, 四条 conjeturas com teste preliminar são o ponto mais forte da discussão: há dados de laboratório, ainda que iniciais e não revisados por terceiros. De outro, isso não valida o conjunto, as demais continuam como propostas apoiadas em evidência preliminar, sem comprovação definitiva em bancada.

Um preprint é um texto científico publicado antes da revisão por pares concluída. Isso significa que a evidência está disponível para inspeção, mas ainda não passou pelo crivo da comunidade. É exatamente o tipo de material que você pode ler para julgar, por conta própria, quão sólida uma conjetura parece.

Fonte: <https://www.anthropic.com/conjectures>

## Os números

- Dois meses: O período em que a equipe de biologia molecular da Anthropic trabalhou com equipes de agentes Claude para gerar os candidatos a descoberta. Indica a escala do esforço, não a qualidade das conclusões.
- Dezenas de milhares de candidatos: O volume de candidatos a descoberta produzido pela varredura. Esse número conta propostas geradas, não descobertas confirmadas.
- 270 conjeturas: O total exato da lista curada da edição inaugural. Vieram de um filtro de especialistas sobre hipóteses geradas por IA.
- Até US$ 100 milhões: O teto anunciado para o programa de financiamentos que permite a cientistas pursued as conjeturas. Não é valor já distribuído nem garantia de verba para qualquer laboratório.
- Até 64.000 letras de DNA: A quantidade máxima de sequência bruta fornecida ao modelo no modo genome gazing. Mede o tamanho da janela de leitura, não a força da inferência.
- 137 modelos armazenados: uma bactéria encontrada no intestino de mouse pode reescrever parte de um gene usando uma biblioteca de 137 modelos guardados. É a escala do mecanismo sugerido pela conjetura.
- Cerca de 60 conjeturas: O número listado no catálogo sob o grupo "Nature's gene editors" (os editores de genes da natureza). Mostra que há uma família inteira de propostas nesse tema, não um caso isolado.
- Quatro conjeturas: As que têm evidência preliminar em testes do próprio laboratório da empresa, relatadas em preprint. Não validam as demais.
- 50 anos: o tempo que uma enzima bacteriana intriga cientistas, segundo a descrição da conjetura sobre ela.
- 20 aminoácidos: o número de blocos de construção das proteínas que cada grupo de três letras do código genético especifica, na leitura convencional de três em três.

Fonte: <https://www.anthropic.com/conjectures>

## O programa de até US$ 100 milhões

Junto com o catálogo, a Anthropic anunciou um programa de apoio à pesquisa com teto de US$ 100 milhões, para que cientistas persigam as conjeturas. A empresa é direta sobre o que é e o que não é: é o teto anunciado para quem for atrás da comprovação em bancada, não um valor já distribuído e não uma garantia de verba para qualquer laboratório.

O caminho descrito é prático. Os cientistas podem se candidatar por um formulário que aparece ao lado de cada conjetura no site do catálogo. A empresa diz que oferece os recursos a pesquisadores com a especialização necessária para desenhar e conduzir os experimentos, e afirma que experimentos serão críticos para pursued as conjeturas.

Sobre propriedade, a formulação segura é a da própria empresa: os resultados dos experimentos pertencem aos laboratórios participantes. Não trate isso como cláusula contratual sobre todo dado, resultado e invenção; quem tiver interesse real precisa ler os termos aplicáveis do programa antes de decidir.

Fonte: <https://www.anthropic.com/conjectures>

## O que muda para você

Se você trabalha com dados, a transferência daqui é de método, não de biologia. O movimento que produziu o catálogo é: pegar um acervo grande que alguém já mediu e publicou, pedir que um modelo procure padrão que soe inédito ou incomum, e tratar o que aparecer como candidato a investigar. Nada nessa sequência exige que você seja especialista no assunto do acervo, exige que você saiba julgar se uma pista aguenta verificação.

O ponto que a maioria das pessoas pula é o segundo passo. Pedir resumo devolve o que já se sabe; pedir padrão abre a possibilidade de pista nova, com o custo de que parte delas estará errada ou já será conhecida. É um troca: você ganha volume de ideias e assume o trabalho de peneirar.

Exemplo: Imagine que você cuida de relatórios de um setor e tem anos de planilhas públicas e autorizadas sobre aquele setor. Em vez de pedir um resumo do que os relatórios dizem, você poderia pedir que um modelo apontasse combinações de variáveis que aparecem juntas com mais frequência do que o esperado, e depois confrontar cada apontamento com os critérios do setor e com o que você já sabe. O resultado útil é a lista de afirmações verificáveis que a IA deixa na mesa, e não o texto que ela devolve.

## Como aplicar o método no seu trabalho

1. Escolha um acervo de dados que você conhece bem. Critério: você precisa saber o que cada coluna ou campo significa e o que seria estranho nele. Resultado esperado: você tem uma base para dizer depois se um padrão apontado faz sentido.
2. Verifique se esses dados são autorizados para esse uso. Use dados sintéticos ou agregados e autorizados, não registro de cliente nem transcrição de reunião. Resultado esperado: você pode levar a análise adiante sem expor confidencialidade.
3. Faça uma pergunta específica sobre esse acervo, pedindo padrão e não resposta. Exemplo de direcionamento: "o que neste acervo se afasta do que se espera?" Resultado esperado: uma lista de apontamentos, não um texto corrido resumindo o óbvio.
4. Pergunte também o que todo mundo ali trata como regra e pode não ser. Regras de sector costumam ser o lugar onde padrões estranhos aparecem. Resultado esperado: você tem candidatos sobre exceções, não só sobre médias.
5. De tudo que a IA levantar, escolha a hipótese verificável: a que dá para confrontar com dados, com critérios do setor e com o que você já sabe do assunto. Resultado esperado: uma ou duas afirmações testáveis, em vez de uma lista grande de sugestões.
6. Separe uma tarde para checar se essa escolha aguenta. Cruzar a pista com os dados originais e com a documentação do processo. Resultado esperado: você sabe se a pista sobrevive, e se não sobreviver, você acabou de economizar tempo de alguém.
7. Escreva o que você verificou, com a fonte de onde veio cada dado. Resultado esperado: uma nota que outra pessoa do seu time consegue reproduzir. Resultado de IA é uma pista, não uma prova.

## O que conferir antes de confiar

- Nada no catálogo está confirmado. As conjeturas são propostas apoiadas por evidência preliminar e sem comprovação experimental definitiva, a própria definição dada pela empresa é de afirmações com evidência forte que ainda não foram confirmadas por experimento.
- A empresa reconhece que algumas conjeturas sem dúvida se provarão falsas e que outras podem já ser conhecidas de cientistas. Isso é o custo natural de pedir um grande volume de ideias, e não uma falha do projeto.
- Revisão humana não é validação independente. O crivo descrito é feito pelo time da Anthropic; quem quiser validar de fora precisa examinar a evidência da entrada e, no limite, repetir o experimento.
- Banco de dados público só devolve o que alguém já mediu e colocou lá dentro. Um padrão ausente no acervo não significa que ele não exista na natureza; significa que ninguém o mediu e publicou.
- As afirmações sobre regras biológicas mais flexíveis são interpretação das hipóteses, não demonstração de mudança nas leis da biologia. Prefira a formulação "se confirmadas, poderão ampliar o entendimento científico".
- Os US$ 100 milhões são um teto anunciado, não um valor distribuído e não uma garantia de financiamento para qualquer laboratório. Antes de qualquer candidatura, leia os termos aplicáveis do programa.
- Dezenas de milhares de candidatos é medida de produção, não de acerto. Não use esse número como evidência de que as conjeturas são boas.
- Este conteúdo não instrui experimentação biológica. Se você não é da área, o caminho é ler a evidência de cada entrada e, se quiser levar adiante, procurar um laboratório com a especialização necessária.
- Antes de repetir o método com dados do seu trabalho, confirme a autorização de uso e a confidencialidade. Dados sintéticos ou agregados e autorizados são o caminho; registro de cliente e transcrição de reunião não são.

Fonte: <https://www.anthropic.com/conjectures>

## Glossário

- Conjetura: Afirmação apoiada por evidência forte que ainda não foi confirmada por experimento; mais desenvolvida que uma hipótese no uso cotidiano da palavra.
- Agente de IA: Programa que executa tarefas de forma autônoma a partir de um objetivo, no caso equipes de agentes trabalhando sobre dados científicos.
- Genoma: O conjunto completo de DNA de um organismo.
- Dado genômico público: Sequências de DNA que alguém mediu e publicou em banco de dados aberto; é o que os agentes analisaram.
- Estrutura proteica: A forma tridimensional que uma proteína assume, que influencia como ela funciona e com o que se encaixa.
- Aminoácido: Bloco de construção das proteínas; 20 deles são especificados pelo código genético na leitura convencional.
- RNA mensageiro (mRNA): A instrução de trabalho copiada de um gene e usada para fabricar uma proteína.
- TRNA e antícodon: molécula que transporta aminoácidos e braço de leitura que faz o encaixe com o código do RNA; a conjetura do gene com oito letras envolve um tRNA com dois braços de antícodon.
- Splicing de RNA: O recolagem de partes do RNA; a empresa descreve que células humanas parecem recolar fragmentos de RNA cortado durante resposta a vírus.
- Genome gazing: Método de dar até 64.000 letras de DNA bruto ao modelo e pedir padrões dignos de nota sem software especializado.
- Base editing: Método feito por gente para editar DNA, hoje em ensaios clínicos; algumas conjeturas sugerem que bactérias editam DNA de forma parecida de modo natural.
- Célula T matadora: Parte do sistema imune que destrói células infectadas; beija-flores podem não ter esse componente, segundo o catálogo.
- Enzima guiada por RNA: Enzima cuja orientação até um alvo no DNA ou RNA vem de um RNA; a família descrita na empresa chama-se FRIDGE.
- Receptor olfativo: Proteína que detecta moléculas de cheiro; tubarões têm apenas algumas dezenas de genes desses conhecidos.
- Anticorpo: Proteína do sistema imune que reconhece estruturas estranhas; o caso dos hipopótamos envolve sinais de anticorpos incomuns.
- Preprint: Texto científico publicado antes da conclusão da revisão por pares; disponível para inspeção, ainda sem o crivo da comunidade.
- Conector para o Claude: Forma de ligar uma base de dados externa ao Claude; a versão pública do banco de proteínas e DNA chamado mgdb foi liberada assim.
- VIA-align: Algoritmo de código aberto liberado pela empresa que compara a forma de proteínas com precisão das ferramentas lentas e velocidade próxima das rápidas.
- Mgdb: banco de dados de proteínas e DNA do time da Anthropic que permite consultar bilhões de proteínas e o DNA ao redor delas.

Fonte: <https://www.anthropic.com/conjectures>

## Para onde ir depois

- Abra o catálogo em anthropic.com/conjectures e leia uma entrada completa: alegação, evidência, por que importa e sugestões de pesquisa adicional. É o jeito mais rápido de entender o formato.
- Escolha duas ou três conjeturas do seu campo de interesse e compare o que cada uma afirma com o que você já aceita como consolidado. Anote onde a discrepância está.
- Leia o preprint com a evidência preliminar dos quatro casos testados. Ele mostra a diferença entre uma conjetura só analisada e uma com dados de laboratório.
- Se algum tema for do seu campo e você tiver acesso a bancada, procure o formulário de candidatura ao lado da conjetura e leia os termos do programa antes de qualquer decisão.
- Aplique o método no seu domínio: Um acervo que você domina, uma pergunta de padrão, e uma tarde para verificar a hipótese mais testável do que vier.
- Trate cada saída de IA como pista até que dados, critérios e revisão independente digam o contrário.

Fonte: <https://www.anthropic.com/conjectures>

## Além do vídeo

- Biólogos de fora da Anthropic leram as conjeturas e deram retorno à empresa enquanto elas eram desenvolvidas, e alguns já começaram a pesquisar temas do catálogo.
- A empresa descreve que o catálogo trata também da química do DNA e das origens de células complexas, além de doenças humanas.
- Muitas das buscas rodadas pelos agentes continuam em andamento.
- Um dos agentes coordenava o trabalho de outros, chamados brevemente para tarefas especializadas, a divisão de papéis entre agentes.
- Os modelos recentes conseguem inferir a estrutura, e às vezes a função, das proteínas codificadas por uma sequência de DNA.
- A empresa diz que pretende compartilhar mais sobre os modelos e sobre essas tarefas em breve.
- O catálogo lista cerca de 60 conjeturas adicionais sob o grupo "Nature's gene editors".
- Cada entrada do catálogo descreve a evidência que a sustenta e sugere pesquisa adicional, o que permite examinar o caso entrada por entrada.
