# Plano Lite do GLM-5.4 sai por US$ 18 por mês, sem impostos

_2026-12-07 · noticia_

Esta apostila explica quanto custa programar com IA usando o GLM-5.4, o modelo novo da Z.ai. Você vai entender a diferença entre pagar por token na API e pagar uma mensalidade num plano de código. Vai ver os preços de Lite, Pro e Max, o desconto do plano anual e o limite semanal de créditos. Ao final, saberá fazer a conta com o seu próprio uso antes de assinar.

## O fato

A Z.ai colocou o GLM-5.4 na API com a mesma tabela de preços do GLM-5.3. Na página oficial de preços da API, consultada em 07/12/2026, o GLM-5.4 aparece com US$ 1,40 na entrada, US$ 0,26 na entrada em cache e US$ 4,40 na saída, por milhão de tokens. Quem já usa o modelo anterior paga o mesmo valor pelo novo.

O GLM-5.4 também está nos planos de código da Z.ai, que têm três níveis: Lite, Pro e Max. Todos dão acesso ao mesmo modelo, e o que muda entre eles é o preço e o limite de uso. Os valores são em dólar e não incluem tributos locais: impostos como o IOF podem entrar no faturamento, conforme o país de quem compra.

Fonte: <https://docs.z.ai/guides/overview/pricing>

## Por que isso importa

![Uma chamada à API soma tokens que você envia e tokens que o modelo devolve.](figuras/02-por-que-isso-importa.png)

_Uma chamada à API soma tokens que você envia e tokens que o modelo devolve._

Existem duas formas de pagar por IA para programar. Na API, você paga pelo uso, medido em tokens. Token é um pedaço de texto que o modelo lê e escreve. Cada chamada à API soma tokens de entrada, que é o que você envia, e tokens de saída, que é o que o modelo devolve.

No plano de código, você paga uma mensalidade e usa o modelo dentro de um limite semanal, medido em créditos. Por isso a pergunta « quanto custa? » tem duas respostas: o preço da tabela e o quanto de uso cabe nesse preço.

Quando o preço do modelo novo é igual ao do anterior, a conta por token não muda. O que pesa na decisão é o plano escolhido e o limite de uso que ele oferece.

## Os três planos de código

![Preço mensal dos planos Lite, Pro e Max, em dólar, sem tributos locais.](figuras/03-os-tres-planos-de-codigo.png)

_Preço mensal dos planos Lite, Pro e Max, em dólar, sem tributos locais._

O Lite custa US$ 18 por mês, o Pro custa US$ 80 e o Max custa US$ 168, sem impostos. Os três dão acesso ao GLM-5.4. A diferença de preço acompanha a diferença de uso: o Pro fica no meio da faixa, e o Max é o mais caro e o de maior limite.

Esses valores são o ponto de partida. Antes de escolher, leia também o limite semanal de créditos de cada plano, porque é ele que mostra quanto uso cabe em uma semana.

Fonte: <https://z.ai/subscribe>

## Plano anual com 30% de desconto

No plano anual, a Z.ai oferece 30% de desconto sobre o preço mensal. Com isso, o Lite sai por US$ 12,60 por mês, o Pro por US$ 56 e o Max por US$ 117,60 por mês.

O anual é um compromisso de um ano. Para quem já usa IA todos os dias, a economia se repete em cada mês. Para quem ainda está testando a ferramenta, o compromisso pesa mais que o desconto, porque o valor fica preso por doze meses.

Fonte: <https://z.ai/subscribe>

## Preço por milhão de tokens na API

Na API, o GLM-5.4 é cobrado por milhão de tokens. A entrada custa US$ 1,40 e a saída custa US$ 4,40. Há ainda a entrada em cache, a US$ 0,26, que é o preço da parte do texto que o sistema já guardou para reaproveitar.

A saída é a parte mais cara. Em código, porém, cada chamada pode carregar muito texto, como trechos de arquivos e instruções. Por isso a entrada também pesa na conta e não deve ser ignorada ao estimar o custo.

Fonte: <https://docs.z.ai/guides/overview/pricing>

## Limite semanal em créditos

![Limite semanal de créditos dos planos Lite, Pro e Max, que mostra quanto uso cabe.](figuras/06-limite-semanal-em-creditos.png)

_Limite semanal de créditos dos planos Lite, Pro e Max, que mostra quanto uso cabe._

Os planos de código têm um limite de uso por semana, medido em créditos. O Lite tem 10.000 créditos por semana, o Pro tem 60.000 e o Max tem 140.000.

Esse limite é o que decide se o plano cabe no seu uso. Um plano barato com limite baixo pode acabar no meio da semana. Quem programa muitas horas por semana precisa olhar o Pro ou o Max antes de olhar o preço.

Fonte: <https://docs.z.ai/devpack/overview>

## Os números

- US$ 1,40 por milhão de tokens de entrada: o custo do que você envia ao modelo, como código e perguntas. Serve para comparar o custo da API, não o do plano.
- US$ 0,26 por milhão de tokens de entrada em cache: o custo da parte do texto já guardada pelo sistema para reuso. Só entra quando essa situação acontece no seu uso.
- US$ 4,40 por milhão de tokens de saída: o custo do que o modelo escreve de volta. É o valor mais alto da tabela.
- US$ 18, US$ 80 e US$ 168 por mês: preço mensal de Lite, Pro e Max, em dólar, sem tributos locais.
- US$ 12,60, US$ 56 e US$ 117,60 por mês: os mesmos planos no anual, com 30% de desconto.
- 10.000, 60.000 e 140.000 créditos por semana: limite de uso de Lite, Pro e Max. Esses números não se convertem em horas de programação com os dados disponíveis, então a melhor forma de saber o que cabe no seu caso é medir o seu próprio uso.

## O que muda para você

Exemplo: imagine que você assina o Lite. No mensal, paga US$ 18 por mês. No anual, paga US$ 12,60 por mês. Esse valor só vale se o limite de 10.000 créditos por semana cobrir o seu uso.

O exemplo mostra a lógica da conta, não um gasto real seu.

## O que fazer hoje

1. Abra a página oficial de preços da API, em docs.z.ai/guides/overview/pricing, e localize a linha do GLM-5.4. Resultado esperado: a tabela mostra US$ 1,40 de entrada, US$ 0,26 de entrada em cache e US$ 4,40 de saída, por milhão de tokens.
2. Abra z.ai/subscribe e compare os três planos. Resultado esperado: Lite a US$ 18, Pro a US$ 80 e Max a US$ 168 por mês, sem tributos locais.
3. Anote quantas horas por semana você programa com IA. Resultado esperado: um número que serve de base para a escolha do plano.
4. Compare esse uso com o limite de créditos semanal de cada plano, na documentação em docs.z.ai/devpack/overview. Resultado esperado: você identifica o menor plano cujo limite cobre a sua semana.
5. Some os impostos do seu país ao valor do plano escolhido. Resultado esperado: você sabe quanto vai pagar de fato no faturamento.

## O que conferir

- Os preços são em dólar e não incluem tributos locais. IOF e outros impostos podem entrar no faturamento, conforme a jurisdição de quem compra.
- O plano anual é um compromisso de um ano. Quem ainda testa a ferramenta deve pesar isso antes do desconto.
- Preço por token na API e preço de plano são cobranças diferentes. Não some um com o outro.
- O limite de créditos decide se o plano cabe no seu uso. Preço baixo com limite baixo pode faltar no meio da semana.
- Esta comparação cobre apenas os planos da Z.ai com o GLM-5.4. Não vale para planos de outras empresas.
- Os valores citados foram consultados nas páginas oficiais da Z.ai em 07/12/2026.

## Glossário

- Token: pedaço de texto que o modelo lê e escreve. A cobrança na API é feita por milhão de tokens.
- API: forma de usar o modelo a partir de um programa, pagando pelo uso.
- Entrada: os tokens que você envia ao modelo.
- Saída: os tokens que o modelo devolve. Costuma ser o valor mais caro.
- Entrada em cache: parte do texto que o sistema guarda para reaproveitar, com preço menor.
- Créditos: a unidade do limite de uso semanal nos planos de código.
- Plano anual: assinatura com duração de um ano e desconto sobre o preço mensal.
- IOF: Imposto sobre Operações Financeiras, que pode incidir em compras internacionais.

## Para onde ir depois

- Refaça a conta com o seu uso real: horas por semana contra o limite de créditos de cada plano.
- Se usa a API, some os tokens de entrada e de saída de um mês típico e aplique os valores por milhão de tokens.
- Pratique com um caso pequeno: calcule o custo de uma chamada usando a tabela de preços e confira se o resultado bate com a sua estimativa.

## Além do vídeo

- Datas de liberação para assinantes e para a API, citadas apenas em blogs de terceiros
- Pesos abertos do modelo
- Termos de busca do público: glm, codex ilimitado, chatgpt business, google ai pro e claude ultra
- Discussão do artigo do dev.to sobre custo e velocidade de programar com IA
