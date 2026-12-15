# Semanas esperando um mapa 3D de proteína? Horas

_2026-12-15 · noticia_

Esta apostila explica o anúncio da OpenAI sobre o GPT-6.2 Astra, um modelo de IA que analisou imagens brutas de criomicroscopia eletrônica e montou um mapa 3D de proteína em horas, etapa que costuma levar semanas. Você vai entender o que é a criomicroscopia, o que a IA fez sozinha, como ler os números divulgados e por que o resultado ainda não é um fato fechado. Ao final, saberá avaliar um resultado desse tipo sem tomá-lo como definitivo.

## O fato

Em 10 de dezembro de 2026, a OpenAI publicou uma pesquisa com o título Reconstructing molecular structures with AI. Segundo a empresa, um benchmark (um teste padronizado para medir desempenho) sugere que o GPT-6.2 Astra consegue reconstruir estruturas moleculares a partir de dados reais de criomicroscopia eletrônica, com resultados comparáveis aos de especialistas.

O trabalho é um preprint, ou seja, um estudo que ainda não passou por revisão por pares. Isso significa que os resultados foram divulgados pela própria OpenAI e ainda não foram avaliados por outros pesquisadores independentes antes da publicação.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## Por que isso importa

Entender uma proteína exige saber a forma da molécula, porque é a forma que define como ela funciona e como um remédio pode se prender a ela. Os cientistas usam a criomicroscopia eletrônica para visualizar estruturas moleculares grandes em condições próximas às naturais.

O gargalo não está só na foto. Transformar os dados do microscópio em uma estrutura exige muito cálculo e muito julgamento de especialista. Por isso a análise pode levar semanas, e isso limita a velocidade com que a pesquisa transforma dados experimentais em conhecimento biológico.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## Como funciona a criomicroscopia eletrônica

![Partículas congeladas geram imagens 2D ruidosas, combinadas num mapa de densidade.](figuras/03-como-funciona-a-criomicroscopia-eletroni.png)

_Partículas congeladas geram imagens 2D ruidosas, combinadas num mapa de densidade._

Na criomicroscopia eletrônica, as partículas da molécula ficam congeladas em uma camada fina de gelo. O microscópio grava imagens bidimensionais, com ruído, das partículas em orientações diferentes. Cada imagem sozinha mostra pouco; o trabalho é combinar milhares delas.

Para montar um mapa de densidade, o cientista precisa recuperar a estrutura da molécula a partir de terabytes de imagens ruidosas. Ele inspeciona resultados intermediários o tempo todo e decide quais partículas manter, quais simetrias aplicar e se mais um refinamento melhora o mapa. Quando o mapa está detalhado o suficiente, ele constrói o modelo atômico, que descreve a posição de cada átomo dentro do complexo molecular.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## A IA escreveu o próprio software

O ponto central do anúncio é que o GPT-6.2 Astra não ficou apenas analisando as imagens. Em vez de depender de programas estabelecidos da área, como RELION ou Coot, ele desenvolveu os próprios métodos computacionais, escreveu código e usou os resultados intermediários para guiar a análise.

Segundo a OpenAI, o Astra processou milhares de filmes brutos do microscópio, fez a correção de movimento, escolheu e classificou partículas e refinou as densidades e os modelos atômicos. Em alguns conjuntos de dados, completou as análises em poucas horas. Em execuções sem pacotes especializados como o RELION, ele escreveu o software necessário para correção de movimento, classificação e reconstrução.

Exemplo: imagine um laboratório que hoje precisa de uma semana para processar um conjunto de imagens. Se a ferramenta que resolve a etapa lenta é escrita pela própria IA, a pergunta deixa de ser só o que a IA analisa e passa a ser também o que ela consegue construir para análise.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## Do filme ao modelo atômico

![Do filme bruto ao mapa de densidade e, depois, ao modelo atômico da proteína.](figuras/05-do-filme-ao-modelo-atomico.png)

_Do filme bruto ao mapa de densidade e, depois, ao modelo atômico da proteína._

O anúncio mostra dois usos do Astra. No primeiro, ele reconstrói mapas de densidade a partir de filmes brutos do microscópio. No segundo, recebe o mapa e a sequência da proteína e constrói o modelo atômico, posicionando as cadeias de proteína dentro da densidade e verificando a geometria delas.

Um exemplo citado pela OpenAI é a trajetória do proteassoma 20S: a partir dos filmes brutos, o Astra chegou a um mapa de 2,2 Å, com resolução equivalente à dos especialistas. Segundo a empresa, a reconstrução de ponta a ponta foi feita em horas, com o Astra escrevendo o código de cada etapa.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## O benchmark CryoAnalysisBench

![Distribuição das 100 tarefas do CryoAnalysisBench por tipo: 50, 30, 10 e 10.](figuras/06-o-benchmark-cryoanalysisbench.png)

_Distribuição das 100 tarefas do CryoAnalysisBench por tipo: 50, 30, 10 e 10._

Para medir essas capacidades de forma sistemática, a OpenAI criou o CryoAnalysisBench em parceria com a Ligo Biosciences. O teste tem 100 tarefas que cobrem reconstrução de mapas, construção de modelos atômicos e melhoria da resolução local. Os resultados dos agentes são comparados com estruturas produzidas por especialistas.

As 100 tarefas se dividem em 50 de reconstrução de mapa, 30 de construção de modelo a partir de mapa de densidade, 10 do fluxo completo, de filmes brutos até o modelo atômico, e 10 de melhoria da resolução local. Os complexos vão de 40 kDa a 3,4 MDa, incluindo uma partícula inteira de adenovírus, membranas, vírus, ribossomos e fibrilas amiloides. Cada agente roda em um contêiner isolado, sem acesso à internet, e executa a tarefa de forma autônoma.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## Os resultados divulgados

Nos três espécimes padronizados, a resolução corrigida dos meios-mapas do Astra ficou a menos de 0,1 Å das resoluções depositadas. Nos alvos mais difíceis, a OpenAI reporta 3,17 Å para o trímero de hemaglutinina da influenza, de 150 kDa, e 3,09 Å para a nitrito redutase, de 110 kDa.

Na construção de modelos, a empresa afirma que o Astra acompanha bem o esqueleto da cadeia e a posição dos resíduos, inclusive em conjuntos grandes como a cabeça catalítica da ATP sintase, de 360 kDa, sem acesso a ferramentas como Coot. Em mais de 80% dos complexos, o esqueleto ficou próximo da estrutura depositada. Na reconstrução de mapas, o tempo médio foi cerca de metade quando o agente não tinha acesso a ferramentas especializadas.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## Os números

Os números abaixo vêm da própria OpenAI. Leia cada um junto do que ele mede, porque o valor sozinho não diz muito.

- 1,50 Å na apoferritina, 1,76 Å na beta-galactosidase e 2,03 Å no proteassoma 20S: resoluções de três espécimes padronizados. Å é ångström, unidade de comprimento de 0,1 nm. Quanto menor o número, mais detalhe o mapa mostra, e aqui a comparação é com as resoluções depositadas desses mesmos espécimes.
- 3,17 Å e 3,09 Å em alvos mais difíceis, de 150 kDa e 110 kDa: mostram que o desempenho cai em moléculas maiores ou mais complicadas, o que a própria OpenAI reconhece.
- Mais de 80% dos complexos com Cα lDDT de pelo menos 0,85: indica que o esqueleto do modelo ficou próximo do deposto. Cα lDDT é uma medida de proximidade entre a estrutura construída e a de referência; não mede tudo sobre o modelo.
- Cerca de metade do tempo médio na reconstrução de mapas sem ferramentas especializadas: é uma média do benchmark, não um tempo fixo para qualquer proteína.
- 100 tarefas, divididas em 50, 30, 10 e 10: o tamanho do teste e a distribuição entre tipos de tarefa. Um número alto de tarefas não garante que um resultado vale para qualquer tipo de molécula.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## O que muda para você

Se você não trabalha com estrutura de proteína, o efeito direto é indireto. A etapa de análise de dados de criomicroscopia, que costumava travar a pesquisa, pode passar a ser feita por agentes de IA. Com isso, mais tempo do cientista vai para interpretar o resultado e menos para montar a ferramenta de cada etapa.

Exemplo: uma equipe que estuda como um remédio se prende a uma proteína precisa de um mapa com detalhes finos. Se a análise que levava semanas sai em horas, a equipe pode testar mais hipóteses no mesmo período. O ganho depende de a IA entregar um resultado confiável, e por isso a checagem continua sendo parte do trabalho.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## O que fazer hoje

1. Abra o anúncio oficial em openai.com/index/reconstructing-molecular-structures-with-ai. Resultado esperado: você vê o resumo do benchmark e o link para o preprint.
2. Leia a seção sobre o CryoAnalysisBench. Resultado esperado: você entende as 100 tarefas, os tipos de complexo e como o agente é avaliado contra uma estrutura feita por especialistas.
3. Compare as resoluções da seção Os números. Resultado esperado: você consegue dizer por que 2,03 Å indica mais detalhe do que 3,17 Å, e por que a comparação vale só dentro do mesmo tipo de espécime.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## O que conferir

Antes de tomar o resultado como definitivo, confira o que é fato e o que é alegação. Os números de resolução e de tempo são resultados divulgados pela OpenAI em um benchmark criado pela própria empresa. A comparação com especialistas é uma afirmação da empresa, ainda sem revisão por pares.

O desempenho também tem recorte. Segundo a OpenAI, o Astra fez análises de nível especialista principalmente em complexos mais fáceis, e em alguns casos as decisões iniciais dele prejudicaram o restante da análise. Além disso, o ganho de tempo em poucas horas vale para alguns conjuntos de dados, não para todos.

- O resultado é um preprint, sem revisão por pares até o momento da publicação.
- Os números valem para os espécimes e tarefas do benchmark, não para qualquer proteína.
- A OpenAI afirma que o desempenho cai em complexos maiores ou mais heterogêneos.
- Em casos menos bem-sucedidos, decisões iniciais do agente afetaram a análise inteira, e a empresa aponta a avaliação de resultados intermediários como ponto a melhorar.
- A análise continua dependendo de julgamento de especialista, e a checagem humana segue necessária.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## Glossário

- Criomicroscopia eletrônica (cryo-EM): técnica que fotografa moléculas congeladas em gelo fino, com um microscópio eletrônico.
- Mapa de densidade: representação 3D da molécula, feita a partir das imagens do microscópio.
- Modelo atômico: estrutura que posiciona cada átomo dentro do mapa de densidade.
- Ångström (Å): unidade de comprimento igual a 0,1 nm. Quanto menor a resolução em Å, mais detalhe.
- Benchmark: teste padronizado usado para comparar o desempenho de sistemas.
- Preprint: estudo publicado antes da revisão por pares.
- Revisão por pares: avaliação do estudo por outros especialistas antes ou depois da publicação, conforme a revista.
- Proteassoma 20S: complexo grande de proteínas que degrada outras proteínas dentro da célula.
- Cα lDDT: medida de quão próximo o esqueleto do modelo está da estrutura de referência.

## Para onde ir depois

- Leia o preprint completo, a partir do link oficial da OpenAI, e separe o que é resultado medido do que é interpretação dos autores.
- Compare os números deste anúncio com outros trabalhos de análise de criomicroscopia que você encontrar, sempre no mesmo tipo de espécime.
- Pratique a leitura de resoluções: pegue dois valores em Å e explique, com suas palavras, qual mapa mostra mais detalhe e em que condição essa comparação vale.

Fonte: <https://openai.com/index/reconstructing-molecular-structures-with-ai/>

## Além do vídeo

- Comparação de tempo e de resolução com e sem o RELION instalado, em 30 tarefas de reconstrução de mapa.
- Ferramentas RELION e Coot, citadas como referência de software estabelecido na área.
- Verificação de geometria dos modelos de huntingtina–HAP40 e SPT–ORM1, com menos choques estéricos e melhores escores MolProbity que as estruturas depositadas.
- Filamento MAVS CARD, com mapa de 4,16 Å medido contra o mapa depositado em FSC 0,5.
- Ambiente padrão Codex, usado em todos os exemplos, sem acesso à internet e sem ferramentas especializadas.
- Crescimento anual das entradas de estruturas determinadas por criomicroscopia, de 2000 a 2025, segundo o RCSB PDB.
- Benchmark com complexos de membranas, vírus, ribossomos e fibrilas amiloides, além de todas as classes de simetria de grupo pontual.
- Outras publicações da OpenAI sobre ciência, como a medição de agentes de IA em trabalho de laboratório úmido.
