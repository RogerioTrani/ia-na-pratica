# Como 27 Terabytes de espionagem viraram a base de treino da IA moderna

_2026-12-03 · reportagem_

Esta apostila explica como a espionagem da NSA revelada por Edward Snowden em 2013 chegou a ter escala de dados que hoje interessa a quem constrói sistemas de IA. Você vai entender o que foi o programa Prism, o que significam os números de coleta, como uma resposta falsa no Congresso levou à saída de Snowden e por que a origem dos dados muda o resultado de qualquer modelo. No fim, você terá um roteiro de três perguntas para aplicar antes de treinar um modelo com dados de terceiros.

## O contexto

Em 2013, Edward Snowden era analista de infraestrutura da NSA, a maior agência de inteligência do mundo. Seu trabalho era olhar para sistemas de vigilância, e foi nessa função que ele viu o tamanho real do que o governo americano fazia. O caso ganhou destaque internacional e, desde então, é o principal exemplo de como a coleta em massa de dados pessoais deixou de ser hipótese e virou fato documentado.

Para quem programa, o ponto central não é a política em si, e sim a natureza dos dados. Dados coletados em massa, sem recorte claro de quem é a pessoa e com que finalidade, formam bases enormes. Quando uma base assim é usada para treinar um sistema, as escolhas de quem a montou passam a fazer parte do sistema. Entender essa origem é o primeiro passo para avaliar qualquer conjunto de dados.

Fonte: <https://g1.globo.com/mundo/noticia/2013/07/entenda-o-caso-de-edward-snowden-que-revelou-espionagem-dos-eua.html>

## O programa Prism e as empresas conectadas

O Prism era um programa de vigilância ligado diretamente aos servidores de nove empresas de tecnologia: Google, Apple, Facebook, Microsoft, Skype e YouTube, entre elas. A ligação era descrita como feita em tempo real, ou seja, a informação chegava à NSA enquanto as pessoas usavam os serviços, e não apenas depois, em arquivos antigos.

Isso importa porque muda a pergunta que um usuário deveria fazer. Não basta saber que uma empresa guarda seus dados; é preciso saber quem mais pode acessar esses dados e por qual caminho. Uma conexão direta com servidores cria um canal que não depende do que a empresa decide guardar ou divulgar.

## A escala da coleta: os números

Em março de 2013, a NSA havia coletado 97 bilhões de registros de redes de computadores ao redor do mundo. Só nos 30 dias anteriores ao relatório, foram somados mais de 181 milhões de novos registros. O número de 97 bilhões mostra o acumulado; o de 181 milhões mostra a velocidade de crescimento. São medidas diferentes e não devem ser lidas como a mesma coisa.

Outro número é o de 29 petabytes de dados de internet processados por dia pelo Prism. Um petabyte é uma unidade de armazenamento muito maior que o terabyte. Para ter uma ideia, a fonte compara um petabyte a 20 milhões de arquivadores de documentos, por dia, todos os dias. A comparação serve para visualizar o volume, mas o que importa para o leitor é que se trata de um fluxo contínuo, e não de um depósito parado.

A coleta de localização de celulares segue a mesma lógica. Eram 5 bilhões de registros de localização por dia, guardados no banco de dados Facia, que acumulou mais de 27 terabytes em apenas sete meses. Cada registro é um ponto no tempo, com um aparelho em certo lugar. O número sozinho não diz quantas pessoas foram afetadas; ele diz o volume de pontos, e não a quantidade de indivíduos.

- 97 bilhões de registros de redes de computadores coletados até março de 2013, em escala mundial.
- Mais de 181 milhões de novos registros nos 30 dias anteriores ao relatório. Mede o ritmo, não o total.
- 29 petabytes de dados de internet processados por dia pelo Prism.
- 5 bilhões de registros de localização de celulares por dia.
- Mais de 27 terabytes acumulados pelo banco Facia em sete meses.

## A resposta no Congresso

Em 12 de março de 2013, o diretor de inteligência nacional, James Clapper, foi perguntado no Congresso americano se a NSA coletava dados de cidadãos comuns. A resposta foi: « Não consistentemente ». Para quem não acompanhava o tema, a frase soa como uma negativa, mas o advérbio deixa uma brecha: admite que a coleta acontecia, apenas não de forma constante.

Snowden tinha acesso aos documentos e sabia que a resposta não correspondia ao que estava nos sistemas. Três dias depois da audiência, ele pediu demissão e começou a copiar as provas. A decisão de sair é o ponto de virada da história: a partir dali, a informação deixou de ser interna e passou a circular fora da agência.

## A saída de Snowden e a chegada à imprensa

Antes de deixar o emprego, Snowden fez arranjos que mostram que ele sabia que não voltaria. Esvaziou a conta bancária, deixou dinheiro escondido para a namorada encontrar, consertou as portas de casa e trocou as lâmpadas. Esses detalhes não mudam a análise técnica, mas explicam por que a decisão foi tratada como definitiva.

Em junho de 2013, os documentos chegaram ao jornal The Guardian e ao The Washington Post. A partir daí, o público soube que estava sendo monitorado. A divulgação trouxe revelações sobre governantes de 35 países, incluindo Angela Merkel, sobre 120 milhões de assinantes da Verizon e sobre 60 milhões de ligações apenas na Espanha em um mês.

## O impacto: saber não é agir

![Barras: 87% ouviram falar de vigilância, 25% mudaram hábitos e 34% esconderam dados.](figuras/06-o-impacto-saber-nao-e-agir.png)

_Barras: 87% ouviram falar de vigilância, 25% mudaram hábitos e 34% esconderam dados._

Depois das revelações, 87% dos americanos disseram ter ouvido falar sobre vigilância. Esse é um índice de conhecimento. Já 25% disseram ter mudado seus hábitos digitais, e 34% tomaram medidas para esconder dados do governo. São índices de ação, e eles ficam bem abaixo do primeiro.

A diferença entre saber e agir é o dado mais útil desta parte. Muita gente ouviu falar do problema e não mudou comportamento. Para quem constrói sistemas, isso mostra que a conscientização sobre origem de dados não se traduz sozinha em práticas melhores; é preciso um processo que obrigue a checar.

Outro impacto econômico: empresas de tecnologia americanas perderam até 180 bilhões de dólares em contratos internacionais. A palavra « até » indica um teto de estimativa, não um valor exato. Ela deve ser lida como o limite superior do prejuízo apontado, sem ser somada a outros números.

## Dos dados de vigilância às bases de IA

A história não terminou em 2013. A fonte liga os sistemas expostos por Snowden ao que modelos de linguagem aprendem hoje. Essa ligação é uma leitura da relação entre vigilância em massa e treinamento de IA, e não um fato documentado sobre um modelo específico. Vale tratá-la como hipótese que orienta a atenção, não como prova.

O que é fato é o tamanho da coleta. A fonte descreve a vigilância em massa como tecnicamente o maior conjunto de dados já criado sobre comportamento humano. Um conjunto assim tem valor porque é grande, mas também carrega as decisões de quem o coletou: o que entrou, o que ficou de fora e quem aparece como suspeito.

## Como funciona na prática

Exemplo: imagine que você monta uma base para treinar um classificador de mensagens. Você junta registros de várias fontes, sem anotar de onde cada um veio nem se as pessoas autorizaram o uso. O sistema aprende padrões dessa base e passa a tratar alguns grupos como mais suspeitos que outros, sem que ninguém tenha decidido isso de forma explícita.

Esse é o mesmo problema da vigilância em massa em escala pequena. Quem controla a base escolhe o que o modelo vê. Se a origem não é clara, o erro não aparece no código, aparece no comportamento do sistema, e fica muito mais difícil de corrigir depois.

## Linha do tempo

![Linha do tempo de 2013 a 2022, do início das revelações sobre Snowden até a cidadania russ](figuras/09-linha-do-tempo.png)

_Linha do tempo de 2013 a 2022, do início das revelações sobre Snowden até a cidadania russ_

- 2013: Edward Snowden, então com 29 anos, trabalha como analista de infraestrutura da NSA e descobre a extensão da vigilância.
- 12 de março de 2013: James Clapper responde no Congresso americano que a coleta não ocorria « consistentemente ».
- Três dias depois da audiência: Snowden pede demissão e começa a copiar as provas.
- Junho de 2013: os documentos chegam ao The Guardian e ao The Washington Post.
- 2020: um tribunal federal americano declara o programa ilegal.
- 2022: a Rússia concede cidadania a Snowden, que segue sem poder voltar para casa.
- 2025: o debate sobre bases de dados mestras do governo americano volta ao centro do cenário mundial.

## Quem ganha e quem perde

Quem perdeu mais diretamente foram as pessoas monitoradas, incluindo cidadãos comuns cujos registros de localização e comunicação foram coletados, e governantes de 35 países. Também perderam as empresas de tecnologia americanas, que, segundo a fonte, chegaram a perder até 180 bilhões de dólares em contratos internacionais.

Snowden pagou um preço pessoal. Trocou a vida que tinha por uma única pergunta pública e, segundo o que se sabe, não pode voltar para casa. Quem se beneficia de uma base de dados grande e pouco documentada são, em geral, quem a controla e quem a usa para treinar sistemas. Essa leitura é uma análise do caso, e não uma afirmação sobre pessoas específicas.

## O que ainda não se sabe

- A ligação entre os programas expostos por Snowden e os modelos de linguagem atuais é uma interpretação. Não há, nesta apostila, prova de que um modelo específico tenha usado esses dados.
- Os números de coleta são de um momento específico, 2013. Não servem como medida do volume atual de nenhum programa.
- A expressão « até 180 bilhões de dólares » é um teto de estimativa, não um valor fechado de perda.
- O índice de 25% que mudou hábitos digitais mede uma parte da população americana naquela pesquisa. Não deve ser generalizado para todos os países.
- Quando um dataset é grande, o volume não garante qualidade nem representatividade. Quem treina um modelo precisa verificar o que entrou na base e por quê.

## O que você pode fazer

1. Antes de treinar um modelo, liste todas as fontes de dados que você pretende usar. Resultado esperado: você tem uma lista escrita de origens, sem fontes desconhecidas.
2. Para cada fonte, identifique quem a coletou e com que finalidade. Resultado esperado: você consegue dizer, em uma frase, por que aquele dado está na base.
3. Verifique se as pessoas que aparecem nos dados autorizaram esse uso. Resultado esperado: você sabe se há autorização documentada ou se o uso depende de suposição.
4. Se a origem não estiver clara, não use o conjunto para decidir sobre pessoas até resolver a dúvida. Resultado esperado: o sistema não toma decisões sobre indivíduos com base em dados de origem incerta.

## Glossário

- NSA: Agência de Segurança Nacional dos Estados Unidos, responsável por inteligência de sinais.
- Prism: programa de vigilância que, segundo a fonte, se conectava diretamente a servidores de nove empresas de tecnologia.
- Facia: banco de dados que acumulou registros de localização de celulares coletados pela NSA.
- Dados de localização: registros que mostram um aparelho em certo lugar em determinado momento.
- Terabyte: unidade de armazenamento de dados. Um petabyte equivale a mil terabytes.
- Petabyte: unidade de armazenamento de dados muito maior que o terabyte.
- Dataset: conjunto de dados organizado para análise ou treinamento de um sistema.
- Vigilância em massa: coleta de dados de muitas pessoas, sem recorte individual de suspeita.

## Para onde ir depois

- Leia a cobertura do G1 sobre o caso Snowden para ver o contexto completo da espionagem revelada em 2013.
- Pratique a checagem de origem: escolha um dataset que você já usa e aplique as quatro perguntas deste guia a ele.
- Antes de qualquer modelo que decida sobre pessoas, registre por escrito a origem e a autorização de cada fonte.

## Além do vídeo

- O Prism estava conectado a servidores de Google, Apple, Facebook, Microsoft, Skype e YouTube, entre nove empresas no total.
- Governantes de 35 países foram alvo de monitoramento, incluindo Angela Merkel.
- Foram monitorados 120 milhões de assinantes da Verizon.
- Foram registradas 60 milhões de ligações apenas na Espanha em um mês.
- Snowden esvaziou a conta bancária e deixou dinheiro escondido para a namorada encontrar antes de deixar o emprego.
- Em 2022, a Rússia concedeu cidadania a Snowden, que ainda não pode voltar para casa.
- Empresas de tecnologia americanas perderam até 180 bilhões de dólares em contratos internacionais.
