# Sua pergunta ao ChatGPT gasta 15 segundos de TV

_2026-12-12 · reportagem_

Esta apostila explica o estudo em que a OpenAI mediu quanta energia, água e carbono gastam as consultas ao ChatGPT e ao Codex em julho de 2026. Você vai entender por que estimativas anteriores deram números tão diferentes e o que significam mediana, média e percentil 90. Também vai ver o que a medição cobre e o que deixa de fora. Ao final, consegue ler os valores e comparar uma consulta com coisas do dia a dia sem confundir as medidas.

## O fato

Em 9 de dezembro de 2026, a OpenAI divulgou uma medição do quanto custa, em energia e água, responder a uma consulta no ChatGPT e no Codex, a ferramenta da empresa para escrever código. Os dados vêm de pedidos reais feitos em julho de 2026, com registros dos data centers que atenderam esses pedidos. Data center é o prédio cheio de servidores que roda os modelos de IA.

A medição traz três grandezas: energia em watt-hora, água em mililitro e emissões de CO₂ equivalente em grama. Para cada uma, a empresa informa a mediana, a média e o percentil 90. A água para gerar eletricidade e as emissões valem só para os sites dos Estados Unidos.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Por que isso importa

Até agora, as estimativas sobre o consumo da IA se contradiziam. A própria OpenAI lembra números antigos: uma estimativa dizia que gerar um e-mail de 100 palavras usava o equivalente a uma garrafa de água, e outra dizia que criar um vídeo de cinco segundos gastava tanta eletricidade quanto um micro-ondas ligado por mais de uma hora. Empresas publicaram valores bem menores, como cinco gotas de água por pedido típico.

A explicação é que os estudos medem coisas diferentes. O consumo direto é a água e a energia gastas para rodar e resfriar o data center. O consumo indireto inclui a água que as usinas consomem para gerar a eletricidade usada. Cada estudo ainda usa premissas, locais e fontes de energia próprios. Por isso um número não desmente o outro: cada um responde a uma pergunta diferente.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Energia por consulta

![Energia por consulta: 0,33 watt-hora na mediana; 2,9 na média; 2,7 no percentil 90.](figuras/03-energia-por-consulta.png)

_Energia por consulta: 0,33 watt-hora na mediana; 2,9 na média; 2,7 no percentil 90._

Watt-hora é a quantidade de energia usada por um aparelho de 1 watt funcionando durante uma hora. A consulta mediana, a típica, gasta 0,33 watt-hora, o que equivale a uma TV ligada por cerca de 15 segundos. Metade das consultas gasta menos que isso e metade gasta mais.

A média sobe para 2,9 watt-hora. Isso acontece porque uma parte pequena de pedidos longos e pesados usa muito mais energia que a consulta típica. Um exemplo citado pela empresa é pedir ao Codex que selecione um candidato a medicamento a partir de dados de laboratório. Esses pedidos puxam a média para cima e, em alguns casos, ela fica acima do percentil 90. O percentil 90 vale 2,7 watt-hora: 90% das consultas ficam abaixo desse valor.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Água no data center

![Água no data center por consulta: 0,002 mililitro na mediana, 0,97 mililitro na média.](figuras/04-agua-no-data-center.png)

_Água no data center por consulta: 0,002 mililitro na mediana, 0,97 mililitro na média._

Dentro do data center, a mediana de água por consulta é de 0,002 mililitro, uma gota do tamanho de uma semente de gergelim. A média sobe para 0,97 mililitro, cerca de um quinto de colher de chá, e o percentil 90 fica em 1,0 mililitro, também cerca de um quinto de colher de chá.

Aqui a variação é maior que na energia. Em parte, isso acontece porque os data centers usam sistemas de resfriamento diferentes. No circuito fechado, a mesma água volta a circular, com pouco consumo contínuo. No resfriamento por evaporação, a água é consumida, mas esse método pode usar menos eletricidade. A OpenAI diz que os números refletem essa mistura de sistemas.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Água para gerar eletricidade e emissões

Além da água do data center, a medição conta a água que as usinas consomem para gerar a eletricidade usada nas consultas. Na mediana, são 0,91 mililitro. Na média e no percentil 90, são 11 mililitros, pouco mais de duas colheres de chá. Esses valores valem só para sites nos Estados Unidos.

As emissões seguem a mesma lógica. A mediana é de 0,15 grama de CO₂ equivalente, a medida que junta, numa única unidade, os gases que esquentam o planeta. Isso equivale a um carro a gás rodando cerca de 60 centímetros. Na média e no percentil 90, o valor é de 1,5 grama, perto de 6 metros de estrada. As emissões são calculadas com base na rede elétrica local, e não em compras de energia limpa, e também valem só para os Estados Unidos, porque a empresa não tinha dados comparáveis de outros países.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Os números

- Energia, mediana: 0,33 watt-hora por consulta. É a consulta típica, equivalente a uma TV ligada por cerca de 15 segundos.
- Energia, média: 2,9 watt-hora por consulta. Sobe por causa dos pedidos pesados, por isso não descreve a consulta comum.
- Energia, percentil 90: 2,7 watt-hora por consulta. Noventa por cento das consultas ficam abaixo desse valor.
- Água no data center, mediana: 0,002 mililitro. Média: 0,97 mililitro. Percentil 90: 1,0 mililitro. Mede só a água usada no próprio data center.
- Água para gerar eletricidade, só nos EUA: mediana de 0,91 mililitro; média e percentil 90 de 11 mililitros.
- Emissões, só nos EUA: mediana de 0,15 grama de CO₂ equivalente; média e percentil 90 de 1,5 grama.
- Pré-treinamento de um modelo recente: cerca de 2,43 watt-hora por consulta até agora. Esse valor não entra nos números principais, e tende a cair conforme o modelo atende mais pedidos.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Comparações do dia a dia

Watt-hora e mililitro são difíceis de imaginar. Por isso a OpenAI compara com aparelhos de casa, sempre usando a consulta mediana. Um minuto de micro-ondas de 1.000 watts equivale a 51 consultas medianas. Uma cafeteira cheia, a 364 consultas medianas. Uma carga de roupa na secadora elétrica, a cerca de 9.700 consultas medianas.

Na água, considerando só o consumo dentro do data center, uma garrafa de meio litro equivale a cerca de 250 mil consultas medianas, ou 500 consultas no percentil 90. Essas comparações mostram ordens de grandeza. Elas não dizem quanto cada pessoa gasta na sua rotina.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## O que muda para você

Exemplo: imagine duas pessoas. A primeira pede ao ChatGPT uma receita de bolo. É uma consulta típica, e a mediana de energia é de 0,33 watt-hora. A segunda pede ao Codex que reformule uma grande parte de um código. Esse pedido usa muito mais recursos, e pedidos assim são os que puxam a média para cima.

Para quem usa IA todo dia, a conclusão é direta: uma pergunta comum gasta pouco, e o que pesa no total é o volume de uso e o tipo de pedido. A própria OpenAI diz que o uso total pode crescer conforme mais pessoas usam seus produtos e pedem mais coisas.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Tendência: os números estão caindo

De março a julho de 2026, a média de energia por consulta caiu 27%, e a média de água no data center caiu 49%. A queda aconteceu mesmo com consultas que usam mais tokens. Token é o pedaço de palavra que o modelo processa, e cada pedido envolve vários deles.

Segundo a OpenAI, a maior parte dessa queda veio de melhorias no software, e não só de máquinas novas. Isso mostra que o consumo por consulta muda com o tempo e não é um valor fixo.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Uso em escala

A OpenAI faz uma conta hipotética: um bilhão de consultas, com a mesma mistura do estudo, usaria menos de 3% da eletricidade que as TVs das casas dos Estados Unidos consomem num dia médio. O cálculo mostra o tamanho do uso total, e por isso o volume importa tanto quanto o valor de cada pergunta.

Vale notar que é uma simulação, não uma medição de um bilhão de consultas reais. O estudo mede consultas reais, e a conta de escala parte delas.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## O que o estudo não mede

A medição cobre pouco mais de um quarto da capacidade de inferência da OpenAI. Inferência é o momento em que o modelo responde a um pedido. Ficam de fora o pré-treinamento, fase em que o modelo aprende com textos enormes, e a API, usada por quem integra o modelo a outros programas. Também não entram a construção de data centers e a fabricação de chips.

O estudo também não mostra a pegada total da empresa nem o efeito de cada data center sobre a água ou a rede elétrica de uma comunidade. A OpenAI aluga capacidade em vez de construir a própria, e por isso não tem esses dados. Segundo a empresa, os data centers estudados são parecidos com o restante da frota nas medidas que checou, mas podem existir diferenças em outros lugares.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Data centers e comunidades

Pelo compromisso chamado National Community Compact, a OpenAI diz que todo data center futuro que possuir e operar terá um plano de água próprio, e que vai publicar o consumo real de água. Em alguns campi, a meta é repor mais água do que consomem.

Dois exemplos citados: em Milam County, no Texas, a OpenAI e a SB Energy querem se tornar positivas em água nos cinco primeiros anos de operação, apoiando conservação e restauração hídrica local. Em Project Lighthouse, em Port Washington, Wisconsin, a Oracle e a Vantage tentam o mesmo. A empresa reconhece que resfriar sem água pode consumir mais eletricidade, o que gasta água em outro lugar. Sobre energia, diz que paga as melhorias da rede e o serviço elétrico que seus projetos exigem, sem repassar esses custos às contas de luz locais.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## O que conferir

- Mediana não é média. A mediana é o caso típico; a média sobe com os pedidos pesados. Escolha a medida que responde à sua pergunta.
- Não some as medianas. Cada uma mede uma coisa separada e não partes de uma mesma consulta, por isso não devem ser somadas.
- Água para gerar eletricidade e emissões valem só para os Estados Unidos. Não use esses valores como se fossem globais.
- Comparações de água por volume não incluem a água usada para gerar eletricidade.
- Os resultados são de julho de 2026 e vêm de uma amostra. Modelos, chips e uso mudam, e os números podem mudar com eles.
- O bilhão de consultas é uma conta hipotética. Ao comparar com outros estudos, confira se eles medem consumo direto, indireto ou os dois.
- Os números de energia por consulta são de consultas reais medidas pela empresa, não de uma estimativa de terceiros.

Fonte: <https://openai.com/index/how-much-water-and-electricity-does-ai-use>

## Glossário

- Watt-hora: unidade de energia. Equivale a um watt de potência funcionando durante uma hora.
- Mediana: valor do meio. Metade das consultas usa menos e metade usa mais.
- Média: soma de todos os valores dividida pela quantidade. Sobe quando há poucos casos muito grandes.
- Percentil 90: valor abaixo do qual ficam 90% das consultas.
- Data center: prédio cheio de servidores que roda os modelos de IA.
- Inferência: fase em que o modelo responde a um pedido.
- Pré-treinamento: fase em que o modelo aprende com grandes volumes de texto.
- API: forma de programas usarem o modelo da OpenAI dentro de outros sistemas.
- Token: pedaço de palavra que o modelo processa.
- CO₂ equivalente: medida que junta, numa única unidade, os gases que esquentam o planeta.
- Consumo direto: água e energia gastas para rodar e resfriar o data center.
- Consumo indireto: água que as usinas consomem para gerar a eletricidade usada.
- Circuito fechado: sistema de resfriamento em que a mesma água volta a circular, com pouco consumo contínuo.
- Resfriamento por evaporação: a água evapora para resfriar o equipamento. Consome água, mas pode usar menos eletricidade.
- Água positiva: meta de repor mais água do que a consumida.

## Para onde ir depois

- Leia a página oficial da OpenAI, que traz os destaques e o link para o relatório técnico completo: https://openai.com/index/how-much-water-and-electricity-does-ai-use
- Pratique a leitura dos números: escolha um valor desta apostila e explique, com suas palavras, a diferença entre mediana e média.

## Além do vídeo

- Banho de chuveiro (cerca de 60 litros): 30 milhões de consultas medianas na água do data center, ou 60 mil no percentil 90.
- Uso diário de água de um americano médio em casa (cerca de 310 litros): 155 milhões de consultas medianas, ou 310 mil no percentil 90.
- Nos sites do Google, contar a energia renovável comprada pelos fornecedores reduz as emissões em 89%, segundo a comparação citada pela OpenAI.
- Fontes das comparações: EPA para o banho, USGS para o uso doméstico de água, EIA para a secadora, FHWA para a direção diária e Wirecutter para o micro-ondas de 1.000 watts.
- Relatório técnico completo, citado como base dos dados, com o detalhamento do método de medição.
