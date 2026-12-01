# DR Tulu 2 para quem monta pesquisa sem ler tudo sozinho

_2026-12-01 · noticia_

Esta apostila explica o DR Tulu 2, um agente aberto de pesquisa profunda da Ai2, e o DR-Anything, a estrutura que monta ambientes de treino simulados para ele. Você vai entender por que treinar agentes com buscas na web ao vivo é caro e lento, e como a simulação local tenta resolver isso. Também vai ver os números de custo, tempo e desempenho nos testes, com o recorte de cada um. Ao final, saberá o que conferir antes de confiar em uma síntese automatizada.

## O fato

Em 1º de dezembro de 2026, a Ai2 lançou o DR Tulu 2, um agente de pesquisa profunda (deep research) que ela descreve como verdadeiramente aberto. Junto com ele veio o DR-Anything, a estrutura que cria automaticamente tarefas de busca e ambientes de busca simulados para treinar esses agentes. O modelo principal, o DR-Tulu2-4B, tem 4 bilhões de parâmetros e, segundo a Ai2, não usa destilação. Ele ficou com o novo estado da arte entre agentes abertos de pesquisa profunda em 9 de 10 benchmarks difíceis.

O lançamento faz parte do evento Beyond the Model, uma semana de liberações de pesquisa totalmente abertas. O DR Tulu 2 é o segundo de quatro anúncios desse evento. A documentação oficial está no post da Ai2 no Hugging Face.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Por que isso importa

Pesquisa profunda é o trabalho de responder a uma pergunta complexa buscando, lendo e cruzando várias fontes. Um agente de pesquisa faz esse percurso sozinho: ele envia consultas, lê o que volta, decide o que buscar em seguida e, no fim, escreve uma síntese. Quanto melhor ele separa evidência de ruído, menos horas uma pessoa gasta conferindo páginas uma a uma.

O ponto central do anúncio é como esses agentes aprendem. Os agentes testados na Ai2 aprendem por aprendizado por reforço (RL): praticam tarefas de pesquisa e recebem recompensa pela qualidade das respostas. Esse treino exige três coisas: perguntas com critérios de avaliação, um ambiente de busca com documentos e um recuperador que executa as consultas do agente. Pela descrição da Ai2, o gargalo costuma estar nesse último item, e não no poder de cálculo.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Por que treinar agentes é caro

Durante o treino, a maioria dos agentes abertos de pesquisa busca na web ao vivo por meio de APIs comerciais. Uma única tentativa de tarefa de pesquisa costuma envolver mais de 100 buscas, e uma execução de treino pode gerar cerca de 10 milhões de consultas. A conta cresce rápido. No DR Tulu original, as taxas da API de busca somaram cerca de US$ 5.000 por execução de treino.

Além do preço, há os limites de requisições por segundo e a dependência de serviços de terceiros. Se a API cai ou limita o ritmo, o treino para, mesmo com computação disponível. Por isso a Ai2 diz que, em tarefas longas e complexas, essas APIs viram o gargalo, e não o treino em si.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Como o DR-Anything monta um ambiente de treino

O DR-Anything parte de uma coleção de documentos e de um conjunto de sementes (seeds), como nomes, fatos ou documentos que usuários acessaram. A partir delas, a estrutura cria três componentes. O primeiro são as perguntas de treino e seus critérios de avaliação: um agente de pesquisa pré-treinado busca fatos e documentos relacionados a cada semente e gera uma pergunta com resposta de referência, para perguntas curtas, ou com uma rubrica de avaliação, para relatórios longos.

O segundo componente é uma coleção de documentos semelhante à web. Treinar só com os documentos de apoio deixaria o agente com um ambiente limpo demais. Por isso, o DR-Anything gera possíveis consultas para cada pergunta, busca os 10 primeiros resultados de cada uma e acrescenta essas páginas à coleção antes do treino. O terceiro é o buscador. Os ambientes usam BM25, um recuperador propositalmente mais fraco e mais eficiente, o que permite aumentar o tamanho do ambiente. A Ai2 relata que treinar com um recuperador mais fraco estimula no agente uma capacidade maior de busca de informação, em comparação com um recuperador que deixa a evidência pronta.

Exemplo: a Ai2 descreve o caso da semente 'physiological parameters of capybara'. Um agente de pesquisa buscou 35 vezes numa coleção de artigos científicos, leu 17 páginas e reuniu 75 fatos de 50 documentos. Com esses fatos, escreveu uma pergunta sobre se a maior massa dos capivaras em paisagens modificadas pelo ser humano pode ser vista como vantagem nutricional, junto com 20 itens de rubrica. Depois, o DR-Anything simulou 11 consultas que um agente faria para essa pergunta e acrescentou 73 páginas encontradas na web à coleção.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Os três ambientes de treino

![O DR-Anything gera três ambientes: General Web, Finance e Science.](figuras/05-os-tres-ambientes-de-treino.png)

_O DR-Anything gera três ambientes: General Web, Finance e Science._

Com o DR-Anything, a Ai2 construiu três ambientes de busca, cada um para desenvolver um conjunto diferente de habilidades. O General Web treina a conexão de evidências entre várias fontes. O Finance treina a busca de informação em documentos financeiros longos. O Science treina a síntese de achados de pesquisa em relatórios. O mesmo processo gera os três a partir de seus documentos e sementes.

Cada ambiente dá ao agente duas ferramentas. A search devolve trechos dos 10 primeiros resultados. A webterminal busca páginas completas e permite explorar o conteúdo com utilitários de linha de comando padrão, como grep e head. O treino começou no Qwen3.5-4B e passou por RL no General Web, depois no Science e depois no Finance. A Ai2 não usou ajuste fino supervisionado com exemplos de professores, como outros agentes abertos que comparou. Foi direto ao RL, para ver que habilidades de pesquisa o agente desenvolve só com a prática.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Simulação contra web ao vivo

A pergunta do experimento era se treinar em simulação rende tanto quanto treinar com as mesmas perguntas na web ao vivo. Nos três domínios, a Ai2 comparou os dois casos nas 100 e nas 200 atualizações de treino. Após 200 atualizações, os agentes treinados em simulação tiveram resultados maiores no BrowseComp (37,3 contra 34,4), no FinSearchComp, que avalia pesquisa financeira (53,5 contra 49,1), e no FrontierScience-Research, sobre perguntas de nível de pesquisa científica (23,7 contra 22,7).

Na média dos três benchmarks, os agentes treinados em simulação fizeram 38,2 na web ao vivo, contra 35,4 dos treinados na própria web ao vivo. A Ai2 chama isso de ausência de diferença observada entre simulação e real (sim-to-real gap). Esse resultado vale para os testes descritos, com essas perguntas e esses benchmarks. A diferença de custo também é grande: a busca de simulação custou US$ 17,52, contra US$ 4.548 na web ao vivo. A simulação inclui as buscas usadas para montar o ambiente, e o treino usa busca local. Em tempo, cada rodada esperou em média 0,8 segundo pela busca, contra 186 segundos na web ao vivo.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Por que o ambiente precisa ser realista

Um ambiente de treino só ajuda se se parece com o que o agente encontra depois. A Ai2 testou três tipos de coleção de documentos. Treinar com as páginas recuperadas pelo DR-Anything levou a maior acurácia no BrowseComp do que treinar só com a Wikipedia ou só com os documentos de apoio. A razão apontada é que incluir resultados irrelevantes e possivelmente distrativos reproduz melhor as condições da web ao vivo.

Na prática, isso significa que o ambiente não deve ser limpo demais. Se todas as páginas levam à resposta, o agente aprende um percurso fácil e não aprende a descartar o que não serve. O ganho vem de treinar com ruído parecido com o real.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Mais contexto e mais chamadas de ferramenta

Agentes abertos anteriores treinavam com janelas de contexto de 16.000 a 64.000 tokens e, em alguns casos, com apenas 10 chamadas de ferramenta por tentativa. O DR-Tulu2-4B foi treinado com janela de 128.000 tokens e até 150 chamadas de ferramenta por tentativa. Isso dá ao agente mais espaço para explorar fontes, refinar buscas e seguir trilhas de evidência complexas.

Ambientes locais tornam esse treino mais longo viável. Sem custo por busca e sem limite de requisições de terceiros, o agente pode fazer muito mais tentativas antes de ser avaliado.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## O ganho vem de aprender a pesquisar

A Ai2 separou o efeito da busca do efeito do modelo base. Sem busca, o DR-Tulu2-4B fez 7,9, pouco acima do modelo inicial, o Qwen3.5-4B, com 6,9. Com busca, o DR-Tulu2-4B fez 48,8, contra 31,4 do modelo inicial. Essas são médias de nove benchmarks, sem o BrowseComp-Plus, que compartilha perguntas com o BrowseComp.

A diferença maior entre os dois casos sugere que o treino ensina o modelo a encontrar e usar informação, e não apenas a responder melhor sem apoio. A Ai2 também cita o GPT-6.1 Sol como referência, com 37,3 sem busca e 65,7 com busca, na mesma média de nove benchmarks.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Treinar em um domínio ajuda em outros

Cada etapa de treino melhorou a média de dez benchmarks. O modelo inicial fez 30,8. Após o General Web, chegou a 42,7. Após o Science, 44,3. Após o Finance, 49,3.

O dado mais notável é do Finance. O treino nesse ambiente melhorou o FinSearchComp (de 52,4 para 57,8), mas também os outros nove benchmarks, inclusive o FrontierScience-Research (de 28,8 para 39,0). A Ai2 interpreta que treinar em tarefas especializadas pode desenvolver habilidades que se transferem para outros domínios. Esse é o resultado da Ai2 para essa sequência de treino, e não uma regra geral.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Desempenho nos benchmarks

Os benchmarks cobrem desde fatos difíceis de achar e informações conflitantes até perguntas de nível especialista em ciência e classificação de produtos por código tarifário. Nove deles usam busca na web ao vivo. O BrowseComp-Plus usa uma coleção de documentos fixa. Nas avaliações ao vivo, a Ai2 excluiu o Hugging Face dos resultados de busca e das leituras de página, porque ele hospeda alguns dos próprios benchmarks.

O BrowseComp e o FinSearchComp medem acurácia. O FrontierScience-Research mede a taxa de aprovação em rubrica, média de cinco execuções. O DeepResearch Bench II avalia relatórios longos contra uma rubrica. Nesse conjunto, o DR-Tulu2-4B ficou à frente dos outros agentes abertos testados em 9 de 10 benchmarks. A exceção é o BrowseComp-Plus, em que o Tongyi DeepResearch com resumidor separado lidera por meio ponto (53,6 contra 53,1). O Tongyi-DR usa um resumidor de páginas baseado no Qwen3-30B-A3B. Em relação ao Tongyi DeepResearch com resumidor de página, o DR-Tulu2-4B ficou 9,7 pontos acima na média de dez benchmarks. Em relação a um agente construído com o Nemotron 3 Super 120B-A12B, que é bem maior, ficou mais de 8 pontos acima na média.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## O que foi liberado

A Ai2 liberou os pesos do modelo DR Tulu 2, a metodologia, a infraestrutura de treino do DR-Anything e os ambientes simulados. Com isso, pesquisadores e desenvolvedores podem reproduzir o treino, examinar os dados e criar ambientes próprios. Os três ambientes oficiais são General Web, Finance e Science.

Para quem monta sistemas de pesquisa com documentos próprios, esses recursos permitem analisar o método e ajustar o treino a um domínio específico. A ponte entre o ambiente e o uso real continua sendo a checagem: vale comparar se as fontes e os ruídos simulados se parecem com os que o agente vai encontrar.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Os números

Os números abaixo vêm todos do anúncio da Ai2. Cada um tem unidade e recorte próprios, e não devem ser comparados entre si fora do contexto em que aparecem.

- 4 bilhões de parâmetros: tamanho do DR-Tulu2-4B. Modelo menor que o Nemotron 3 Super 120B-A12B, que tem 120 bilhões de parâmetros, mas o anúncio não diz que tamanho o modelo tem para ser usado.
- 9 de 10 benchmarks: quantos benchmarks o modelo venceu entre agentes abertos de pesquisa profunda. Não é uma nota de acurácia.
- 9,7 pontos: diferença média, em dez benchmarks, para o Tongyi DeepResearch com resumidor de página.
- Mais de 8 pontos: diferença média, em dez benchmarks, para o agente construído com o Nemotron 3 Super 120B-A12B.
- US$ 5.000: taxas da API de busca em uma execução do DR Tulu original, em dólares.
- US$ 17,52 contra US$ 4.548: custo de busca na simulação e na web ao vivo, no experimento da Ai2. A simulação inclui as buscas para montar o ambiente.
- 0,8 segundo contra 186 segundos: espera média por busca em cada rollout, na simulação e na web ao vivo.
- 128.000 tokens e 150 chamadas de ferramenta: janela de contexto e número máximo de chamadas por tentativa no treino do DR-Tulu2-4B.
- 38,2 contra 35,4: média, na web ao vivo, de agentes treinados em simulação e na web ao vivo, após 200 atualizações, nos três benchmarks indicados.
- 7,9 e 48,8 (sem busca e com busca): média de nove benchmarks do DR-Tulu2-4B. O modelo inicial fez 6,9 e 31,4.
- 30,8, 42,7, 44,3 e 49,3: média de dez benchmarks após o modelo inicial e cada etapa de treino, nessa ordem.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## O que muda para você

Exemplo: imagine que você precisa escrever um relatório com base em dezenas de páginas sobre um tema técnico. Hoje, boa parte do tempo vai para abrir fontes, descartar o que não responde à pergunta e anotar onde cada afirmação aparece. Um agente de pesquisa tenta fazer esse percurso por você: ele busca, lê, cruza e devolve uma síntese.

O anúncio mostra que um agente pode aprender esse percurso com treino local, a um custo muito menor do que na web ao vivo. Mas a síntese continua precisando de conferência. Os resultados são de benchmarks, e não garantem que cada parágrafo do seu relatório esteja correto. Você ganha velocidade para chegar às fontes, e a checagem continua sendo sua.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## O que conferir

- Os 9 de 10 benchmarks são um recorte: o modelo perdeu para o Tongyi DeepResearch com resumidor separado no BrowseComp-Plus (53,6 contra 53,1).
- A ausência de diferença entre simulação e web ao vivo vale para os experimentos da Ai2, com os três benchmarks e o recorte de 200 atualizações. Não é uma garantia para qualquer tarefa.
- Os resultados de busca ao vivo excluíram o Hugging Face, porque ele hospeda alguns dos benchmarks. Isso afeta a comparação com a web sem filtro.
- O FrontierScience-Research usa taxa de aprovação em rubrica, média de cinco execuções. Não é acurácia e não deve ser lido como tal.
- Os números de nove benchmarks (sem busca e com busca) e os de dez benchmarks (por etapa de treino) são médias diferentes. Não as misture.
- O custo de US$ 17,52 inclui as buscas usadas para montar o ambiente. Compare custos com esse detalhe em mente.
- Antes de confiar numa síntese automatizada, confira cada afirmação nas fontes que o agente citou. Um agente que busca bem ainda pode citar mal.
- Ambientes simulados precisam parecer com o seu domínio. Se as fontes e os ruídos forem muito diferentes, o treino pode não transferir.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Glossário

- Agente de pesquisa profunda: sistema que busca, lê e sintetiza informações de várias fontes para responder a uma pergunta complexa.
- Aprendizado por reforço (RL): forma de treino em que o agente pratica uma tarefa e recebe recompensa pela qualidade do resultado.
- Destilação: treino em que um modelo aprende a imitar exemplos gerados por outro modelo, geralmente maior.
- Ajuste fino supervisionado (SFT): treino com exemplos de respostas corretas, como ponto de partida ou complemento ao RL.
- Benchmark: conjunto padronizado de perguntas usado para comparar modelos.
- BrowseComp: benchmark de busca de informações difíceis de achar na web.
- Recuperador (retriever): componente que encontra documentos relevantes para uma consulta.
- BM25: método clássico de recuperação de documentos por palavras, mais simples e rápido que muitos buscadores modernos.
- Rubrica: lista de critérios usada para avaliar se uma resposta longa cobre o que se espera.
- Pesos: valores numéricos aprendidos pelo modelo durante o treino. Liberá-los permite usar e reproduzir o modelo.
- Parâmetros: quantidade de pesos de um modelo, medida em bilhões no caso do DR-Tulu2-4B.
- Janela de contexto: quantidade de texto, em tokens, que o modelo consegue considerar de uma vez.
- Ambiente simulado: conjunto local de documentos e perguntas que imita a web, usado no treino sem chamar serviços reais de busca.
- Sim-to-real gap: diferença de desempenho entre o que o agente aprende na simulação e o que faz no mundo real. A Ai2 relata não ter observado essa diferença nos seus testes.

## Para onde ir depois

- Leia o post oficial da Ai2 no Hugging Face para conferir os números e o contexto do anúncio.
- Consulte o relatório técnico da Ai2, citado no post, para ver os resultados por benchmark.
- Examine os ambientes simulados e o código liberados, para entender como uma coleção de documentos vira um ambiente de treino.
- Pratique com uma pergunta cuja resposta e cujas citações você consiga conferir, e compare a síntese do agente com as fontes originais.

Fonte: <https://huggingface.co/blog/allenai/dr-tulu2>

## Além do vídeo

- Gráfico de atualizações de treino por hora conforme o número de GPUs de rollout, com a linha da web ao vivo modelada em 300 requisições por segundo.
- Curva de treino da média de quatro benchmarks dos domínios de treino e de seis fora deles, na sequência General Web, Science e Finance.
- Gráfico de acurácia do BrowseComp na web ao vivo com três coleções de documentos diferentes para o treino no General Web.
- Exclusão do Hugging Face dos resultados de busca e leitura de página nas avaliações ao vivo, por hospedar alguns benchmarks.
- Comparação de desempenho do DR-Tulu2-4B com o Tongyi DeepResearch, incluindo a exceção no BrowseComp-Plus, com o resumidor de 30 bilhões de parâmetros.
