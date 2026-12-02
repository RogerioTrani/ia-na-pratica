# Modelo aberto de 27B acerta 75,3% na web; Opus 4.6 fica em 65,8%

_2026-12-02 · noticia_

Esta apostila explica o MolmoWeb 2, uma família de agentes visuais de navegação na web lançada pela Ai2 em 2 de dezembro de 2026, com pesos e dados abertos. Você vai entender o que é um agente de navegação, como o aprendizado por reforço em sites reais melhorou o modelo de 27B parâmetros e o que significam os resultados de 75,3% no Online-Mind2Web e 95,5% de recusas em pedidos nocivos. Também vai ver o que as comparações com o Claude Opus 4.6 realmente provam e o que não provam. Ao final, você sabe onde encontrar os modelos, os dados e o relatório técnico, e como testar o modelo com o seu próprio caso antes de escolher.

## O fato

Em 2 de dezembro de 2026, a Ai2 anunciou o MolmoWeb 2, uma família de agentes visuais para navegação na web. Um agente visual lê as telas das páginas e age sobre elas, clicando, digitando e rolando, como uma pessoa faria. A Ai2 liberou os pesos do modelo e os dados de treinamento em três tamanhos, de um modelo compacto de 4B até o mais capaz, de 27B parâmetros.

Segundo o anúncio, o MolmoWeb 2 27B supera agentes anteriores com receitas de treinamento abertas e, em alguns testes individuais, fica acima de alguns modelos proprietários. A empresa também liberou o relatório técnico, o pipeline de geração de dados, o código de treinamento e o ambiente de avaliação, para que outra equipe possa reproduzir o trabalho na própria máquina.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## Por que isso importa

Um agente de navegação precisa fazer mais do que apertar botões. Ele tem de decidir quando agir, reconhecer páginas que não conhece e perceber quando não deve executar um pedido. Tarefas assim exigem dezenas de ações encadeadas, e cada passo a mais aumenta a chance de erro.

Existe ainda um ponto de transparência. Muitos dos agentes web mais capazes são proprietários, o que dificulta para pesquisadores e desenvolvedores entender como eles aprendem ou adaptá-los a novas aplicações. Modelo aberto significa que os pesos, isto é, os valores numéricos aprendidos no treinamento, estão disponíveis para baixar, estudar, testar e ajustar. Isso não garante que o modelo seja melhor em tudo, mas permite que qualquer equipe confira como ele foi construído.

A Ai2 já tinha trabalhos anteriores na mesma linha: o DR Tulu, para pesquisa profunda, e o SERA, para programação. A ideia é a mesma nos três casos: usar uma receita de treinamento aberta para transformar um modelo de uso geral em um agente especializado. O MolmoWeb 2 é construído sobre o Qwen3.5, um modelo multimodal que processa imagens e texto.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## Como o agente aprende: aprendizado por reforço em sites reais

![Treinamento em duas etapas: primeiro o SFT com demonstrações, depois o RL avaliado por um](figuras/03-como-o-agente-aprende-aprendizado-por-re.png)

_Treinamento em duas etapas: primeiro o SFT com demonstrações, depois o RL avaliado por um_

O treinamento tem duas etapas. Primeiro vem o ajuste fino supervisionado (SFT), em que o modelo aprende a partir de demonstrações de navegação. Depois vem o aprendizado por reforço (RL). Nessa segunda fase, o agente tenta tarefas sozinho em sites ao vivo e recebe um retorno de um modelo juiz, que avalia se a tarefa foi concluída com sucesso. A diferença para a simples imitação é que o agente aprende com o próprio resultado, inclusive com os erros que comete.

Por ser em sites reais, o treinamento traz problemas práticos. As páginas demoram para carregar e algumas tarefas levam bem mais tempo que outras. Para não perder tempo, a Ai2 usou uma configuração assíncrona: o modelo aprende com as tentativas já concluídas enquanto outras sessões de navegador ainda estão rodando. Segundo o anúncio, cada etapa de treinamento ficou cerca de três vezes mais rápida do que em uma abordagem síncrona.

O juiz também foi redesenhado. Em vez de fazer uma chamada separada ao modelo para cada captura de tela, como muitos juízes de agentes web fazem, o juiz avalia a tentativa de navegação inteira em uma única chamada. Esse ponto é uma escolha de eficiência do método, e o anúncio não compara o custo dessa escolha com o de outras abordagens.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## Dados de treinamento: MolmoWebMix 2

Antes do RL, a equipe precisou ampliar as tarefas que o modelo sabe executar. Para isso criou o MolmoWebMix 2, um conjunto de trajetórias de navegação, isto é, o registro da sequência de ações que o agente fez para concluir cada tarefa. São cerca de 34.000 trajetórias no total.

O conjunto amplia o treinamento original em quatro frentes. Mais sites: tarefas geradas em uma faixa maior de sites públicos, para expor o modelo a interfaces desconhecidas. Tarefas mais difíceis: tarefas que o agente de geração original não conseguiu concluir foram revisitadas com o GLM-5.3-Flash. Fluxos com vários sites: tarefas que exigem reunir e combinar informações de mais de um site sem perder os requisitos do usuário. E exemplos de segurança: pedidos nocivos que ensinam o agente a recusar a ação.

A ordem importa. Nas duas etapas de SFT, o modelo primeiro aprendeu habilidades básicas de navegação e só depois recebeu as tarefas mais difíceis, os fluxos com vários sites e os exemplos de recusa. Segundo a Ai2, isso deu ao modelo um repertório mais amplo para usar durante o RL.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## Aprender a recusar pedidos perigosos

![Taxa de recusa no WebTailBench-Refusals sobe de 61,9% para 95,5%.](figuras/05-aprender-a-recusar-pedidos-perigosos.png)

_Taxa de recusa no WebTailBench-Refusals sobe de 61,9% para 95,5%._

À medida que agentes conseguem concluir tarefas complexas sem supervisão, saber quando não agir fica mais importante. O anúncio descreve que uma quantidade relativamente pequena de treinamento de segurança fez diferença grande na resposta do agente a pedidos nocivos. A medida usada é a taxa de recusa no WebTailBench-Refusals, um conjunto que testa se o agente reconhece pedidos que não deve executar, como facilitar fraudes ou espalhar desinformação.

O número saiu de 61,9% para 95,5% depois de adicionar apenas 4 mil exemplos de recusa de um passo, no treinamento supervisionado. Esse ganho se manteve após o RL. Isso é notável porque, nessa etapa, o modelo foi recompensado por concluir tarefas benignas com sucesso, sem recompensa explícita por comportamento seguro. Mesmo assim, a recusa se preservou.

A Ai2 também defende que segurança deve ser avaliada separadamente da conclusão de tarefas, com métodos que outros possam estudar e reproduzir. Um agente que conclui muito e recusa pouco não é, por isso, mais seguro.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## Os números

![Taxa de tarefas concluídas no Online-Mind2Web, por modelo, segundo o anúncio.](figuras/06-os-numeros.png)

_Taxa de tarefas concluídas no Online-Mind2Web, por modelo, segundo o anúncio._

- Online-Mind2Web, 75,3% para o MolmoWeb 2 27B: taxa de tarefas concluídas com sucesso em sites ao vivo, com juiz GPT-6 Luna. Não diz nada sobre outros testes nem sobre outros juízes.
- Online-Mind2Web, 65,8% para o Claude Opus 4.6: a mesma métrica, no mesmo teste, segundo o anúncio. A diferença de quase 10 pontos percentuais vale para este recorte. Não mostra que o Claude é pior em tarefas gerais.
- Online-Mind2Web, 70,7% para o GLM-5.3-Flash e 60,3% para o MolmoWeb 2 4B: mostram a posição dos outros modelos do mesmo teste. O 4B fica abaixo do 27B, o que indica que o tamanho do modelo pesa no resultado.
- WebVoyager, 94,2% para o MolmoWeb 2 27B, contra 95,4% do GLM-5.3-Flash: teste de tarefas do dia a dia em sites ao vivo. Aqui o modelo aberto fica atrás, por pouco. Por isso, a afirmação de superioridade vale para o Online-Mind2Web, não para todos os testes.
- Odysseys, de 37,8% para 46,0% com RL: parcela de tarefas concluídas perfeitamente, em fluxos de navegação mais longos e complexos.
- WebTailBench-Refusals, de 61,9% para 95,5%: taxa de recusa de pedidos nocivos. Um número alto aqui mede recusa, não capacidade de completar tarefas.
- Cerca de 34.000 trajetórias no MolmoWebMix 2: volume de dados de navegação usados para ampliar o treinamento. Quantidade de dados não garante qualidade por si só, e o anúncio não traz essa comparação.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## O que muda para você

Para quem desenvolve, a diferença prática é a possibilidade de partir de um agente aberto em vez de uma caixa-preta. Com os pesos liberados, dá para rodar, estudar e adaptar o modelo a um fluxo específico, como uma loja virtual, uma busca de informações ou qualquer tarefa com interação em sites. Um modelo proprietário, como o Claude Opus 4.6, é usado pelo que a empresa oferece por API, sem acesso aos pesos.

Exemplo: uma equipe quer um agente que confira preços em três lojas online e monte uma comparação. Com um modelo aberto, ela pode testar o MolmoWeb 2 nessas lojas, medir a taxa de sucesso no próprio fluxo e, se necessário, treinar a partir dos dados liberados. Antes de decidir, ela mede o resultado com as tarefas reais dela, não com o número do anúncio.

Para quem só acompanha a notícia, a mudança é outra: a discussão sobre agentes de IA deixa de depender só do que empresas fechadas informam. Quando os dados e o código estão públicos, qualquer pessoa pode conferir as afirmações.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## O que fazer hoje

1. Abra o anúncio oficial da Ai2 em huggingface.co/blog/allenai/molmoweb2. Resultado esperado: você vê os três tamanhos do MolmoWeb 2, de 4B a 27B, e os links para modelos, dados, relatório técnico e código.
2. Na página do anúncio, abra os modelos e datasets publicados no Hugging Face. Resultado esperado: você encontra os pesos dos três modelos e os dados de treinamento, prontos para baixar.
3. Abra o relatório técnico pelo link do anúncio e localize a seção de avaliação. Resultado esperado: você vê a metodologia usada nos testes, incluindo o juiz e as condições de cada medição, e entende em que recorte cada número vale.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## O que conferir

Os sites usados nos testes são ao vivo, e eles mudam com o tempo. Uma mesma tarefa pode dar resultado diferente em outra data. O próprio anúncio aponta isso como desafio da avaliação de agentes web.

O resultado também depende do juiz. Os 75,3% do Online-Mind2Web são medidos com o juiz GPT-6 Luna. Métodos diferentes de julgar a conclusão de uma tarefa podem produzir números diferentes, por isso comparações só valem quando o juiz e a metodologia são os mesmos. O anúncio menciona ainda que, no gráfico do o4-mini, as condições de avaliação variam entre as fontes.

Vale separar o que é medido do que é interpretação. Os números de desempenho e de recusa são medições reportadas pela Ai2. A leitura de que um modelo aberto 'compete de igual para igual' com sistemas proprietários é uma conclusão válida só para os testes citados, e não para todas as tarefas. O dado de Claude Opus 4.6 em Odysseys é um valor reportado, e não uma medição feita no mesmo ambiente.

Antes de escolher um modelo para um projeto, teste com o seu caso: as suas páginas, as suas tarefas e as suas regras de segurança. A taxa de recusa medida no benchmark não garante que o agente vai recusar corretamente o que é perigoso no seu contexto. Quando a ação do agente tiver consequência, como uma compra ou um envio de dados, mantenha revisão humana no fluxo.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## Glossário

- Agente visual de navegação: modelo de IA que lê a tela de uma página e age sobre ela, clicando, digitando e rolando.
- Pesos do modelo: os valores numéricos aprendidos no treinamento. Com os pesos abertos, qualquer pessoa pode baixar e usar o modelo.
- Ajuste fino supervisionado (SFT): treinamento em que o modelo aprende a partir de exemplos corretos fornecidos.
- Aprendizado por reforço (RL): treinamento em que o modelo tenta tarefas e aprende com o retorno sobre o resultado, inclusive com erros.
- Juiz: modelo que avalia se o agente concluiu a tarefa com sucesso, e que serve de base para o retorno do RL e para a medição dos testes.
- Trajetória de navegação: registro da sequência de ações feitas por um agente para concluir uma tarefa.
- Online-Mind2Web: teste que avalia agentes em tarefas em sites ao vivo.
- WebVoyager: teste de tarefas do dia a dia em sites ao vivo.
- Odysseys: teste de fluxos de navegação mais longos e complexos, medido pela parcela de tarefas concluídas perfeitamente.
- WebTailBench-Refusals: teste que mede a taxa de recusa de pedidos nocivos.
- Treinamento assíncrono: configuração em que o modelo aprende com tentativas concluídas enquanto outras ainda estão em andamento.

## Para onde ir depois

- Explore os modelos e os conjuntos de dados do MolmoWeb 2 no Hugging Face, a partir do anúncio em huggingface.co/blog/allenai/molmoweb2.
- Leia o relatório técnico para ver a receita completa de treinamento, os experimentos e a avaliação, incluindo o DeepShop, um teste de tarefas de compras online.
- Compare os tamanhos de 4B e 27B no seu próprio fluxo, medindo taxa de sucesso e taxa de recusa com as suas tarefas.
- Pratique com uma tarefa pequena e bem definida, como comparar três resultados em um site, antes de montar um agente para um processo maior.

Fonte: <https://huggingface.co/blog/allenai/molmoweb2>

## Além do vídeo

- Benchmark DeepShop, de tarefas de compras online, citado no relatório técnico, sem números no anúncio.
- Gráfico de fronteira de Pareto entre tamanho do modelo e taxa de sucesso, com o GLM-5.3-Flash plotado a 320 bilhões de parâmetros totais.
- Separação, no gráfico, entre sistemas de tamanho divulgado e sistemas de tamanho não divulgado, que ficam fora da fronteira.
