# Gemini 4 já aparece em código antes de qualquer anúncio do Google

_2026-12-08 · reportagem_

Esta apostila explica o que apareceu em 5 de dezembro de 2026: codinomes internos da próxima geração do Gemini, encontrados no código de uma extensão do VSCode antes de qualquer anúncio oficial do Google. Você vai entender o que é um codinome, o que significa cada faixa do Gemini (Flash-Lite e Pro) e o que o código mostra hoje. Também vai ver o que um codinome não garante, como data, preço ou nome final. Ao final, você sabe separar uma pista de um anúncio e como acompanhar a confirmação oficial.

## O fato

O Gemini é a família de modelos de IA do Google. Antes de cada geração ser anunciada, as versões em desenvolvimento recebem nomes internos, chamados codinomes. Eles são usados pela equipe durante o trabalho e nem sempre aparecem ao público.

No dia 5 de dezembro de 2026, codinomes de uma nova geração do Gemini apareceram no repositório github.com/mnimer/spark-designer-fork. Esse repositório é de uma extensão do VSCode, de um engenheiro do Google Cloud. Os codinomes foram vistos num arquivo do código, e não num anúncio do Google.

Por isso o caso chama atenção: a informação surgiu antes de qualquer aviso oficial da empresa.

Fonte: <https://github.com/mnimer/spark-designer-fork>

## Por que isso importa

![A família Gemini se divide em linhas, e cada linha tem modelos pensados para um tipo de us](figuras/02-por-que-isso-importa.png)

_A família Gemini se divide em linhas, e cada linha tem modelos pensados para um tipo de us_

Para entender esse achado, ajuda saber como o Gemini se organiza. A família tem linhas, que são faixas de modelos com finalidades diferentes. Duas delas aparecem nesse caso: a Flash-Lite e a Pro. Cada linha costuma ter modelos pensados para um tipo de uso, e a diferença entre elas aparece em velocidade, custo e capacidade.

Quando um codinome aparece ligado a uma linha, dá para ler a família antes do anúncio. Você sabe em qual faixa a próxima geração já está sendo preparada, mesmo sem saber o nome final de cada modelo. Essa leitura é útil para quem acompanha IA e quer entender a direção do produto.

## Gemini-4-Gluon: a linha Flash-Lite

O primeiro codinome que aparece no código é o Gemini-4-Gluon. Ele está ligado à linha Flash-Lite, uma das famílias do Gemini. Isso significa que a próxima geração já tem um nome interno para essa faixa.

Na prática, a faixa Flash-Lite é a que você deve observar se precisa de respostas rápidas em tarefas simples e repetidas. O codinome mostra que essa linha já está na próxima geração, mas não diz quando ela será lançada nem como será o nome final.

Fonte: <https://github.com/mnimer/spark-designer-fork/blob/34c3beb82c4b1e6081872fedce44265927577ec8/src/test/unit/codegen/modelDiscovery.test.ts#L109-L121>

## Gemini-4-Cobalt: a linha Pro

O primeiro codinome da linha Pro é o Gemini-4-Cobalt. Ele também aparece no código da extensão, e não num anúncio. Isso mostra que a linha Pro já tem um nome interno na próxima geração, mesmo sem data de lançamento.

A linha Pro costuma ser a escolha para tarefas mais exigentes. Ver o codinome nessa faixa indica que o Google já trabalha nela na nova geração, mas o código não diz o que o modelo vai fazer melhor nem quanto vai custar.

Fonte: <https://github.com/mnimer/spark-designer-fork/blob/34c3beb82c4b1e6081872fedce44265927577ec8/src/test/unit/codegen/modelDiscovery.test.ts#L109-L121>

## Gemini-4-Krypton: a segunda vaga da linha Pro

O segundo codinome da linha Pro é o Gemini-4-Krypton. Ele aparece na mesma faixa que o Gemini-4-Cobalt, lado a lado na lista do código. Isso indica que a linha Pro tem dois codinomes na próxima geração.

Esse detalhe mostra como o Google organiza os nomes internos: uma faixa pode ter mais de um codinome ao mesmo tempo. Não é possível concluir daí qual dos dois vai virar modelo final, nem se os dois serão lançados.

Fonte: <https://github.com/mnimer/spark-designer-fork/blob/34c3beb82c4b1e6081872fedce44265927577ec8/src/test/unit/codegen/modelDiscovery.test.ts#L109-L121>

## Os números

Os números do caso são poucos, e cada um precisa do seu contexto para não ser lido errado.

- 5 de dezembro de 2026: data em que os codinomes apareceram no repositório. Não é a data de lançamento de nenhum modelo.
- 2 faixas: Flash-Lite e Pro. São as linhas do Gemini em que os codinomes apareceram. Não indicam quantas linhas a família terá no lançamento.
- 3 codinomes: Gemini-4-Gluon na Flash-Lite, e Gemini-4-Cobalt e Gemini-4-Krypton na Pro. Mostram o que o código tem hoje, não o total de modelos que serão lançados.

## Onde está no código

A classificação dos codinomes por faixa aparece num arquivo de teste unitário do repositório, na função classifyGeminiModelTier. Pelo código, o gemini-4-gluon fica na faixa Flash-Lite, e o gemini-4-cobalt e o gemini-4-krypton ficam na faixa Pro.

Ler o arquivo mostra como a extensão associa cada codinome a uma faixa. Isso ajuda a entender a origem exata da informação, e não apenas o que foi comentado sobre ela.

Fonte: <https://github.com/mnimer/spark-designer-fork/blob/34c3beb82c4b1e6081872fedce44265927577ec8/src/test/unit/codegen/modelDiscovery.test.ts#L109-L121>

## O que muda para você

Exemplo: imagine que você mantém um aplicativo que usa a linha Pro do Gemini. Ao ver que a linha Pro já tem codinomes na próxima geração, você sabe que ela segue em desenvolvimento. Isso não significa que o modelo atual deixará de funcionar nem que o novo já pode ser usado.

Agora, imagine que você planeja trocar de modelo em um projeto por causa desse codinome. Sem data, sem preço e sem nome final, a decisão fica sem base. O correto é esperar o anúncio oficial antes de mudar qualquer coisa.

## O que fazer hoje

![Passos para tratar um codinome como pista e confirmar o nome final no anúncio oficial.](figuras/09-o-que-fazer-hoje.png)

_Passos para tratar um codinome como pista e confirmar o nome final no anúncio oficial._

1. Abra o repositório público de uma ferramenta de IA que você já usa. Resultado esperado: você consegue ver os arquivos do projeto e procurar nomes de modelos neles.
2. Quando encontrar um codinome, trate-o como pista e não como nome final. Resultado esperado: você separa o que é indício do que é anúncio oficial.
3. Confirme o nome final no anúncio oficial do Google antes de planejar um projeto em cima dele. Resultado esperado: você usa o nome que a própria empresa divulgou.

## O que conferir

Um codinome não é nome final. Os nomes internos podem mudar antes do lançamento, então o que apareceu no código é uma pista sobre a próxima geração, não uma promessa de nome.

Codinome também não traz data de lançamento nem preço. Quem constrói em cima disso não deve tomar decisão de custo ou de prazo com base só nele.

O fato verificado é que os codinomes estão no código do repositório. O que ainda não se sabe é o que a empresa vai lançar, quando e com quais nomes. Até o anúncio oficial, trate essas informações como hipótese.

- Codinome não é nome final e pode mudar antes do lançamento.
- Não há data de lançamento nem preço associados aos codinomes.
- Os codinomes estão no código; o lançamento ainda é hipótese até o anúncio oficial.

## Glossário

- Gemini: família de modelos de inteligência artificial do Google.
- Codinome: nome interno usado durante o desenvolvimento de uma versão de modelo, antes do anúncio oficial.
- Flash-Lite: linha da família Gemini voltada a respostas mais leves e rápidas.
- Pro: linha da família Gemini voltada a tarefas mais exigentes.
- Extensão do VSCode: complemento que adiciona funções ao editor de código VSCode.
- Repositório: pasta de projeto de código, em geral publicada no GitHub, com arquivos, histórico e testes.

## Para onde ir depois

- Acompanhe o anúncio oficial do Google para confirmar o nome final de cada codinome.
- Observe os repositórios das ferramentas de IA que você usa para perceber quando nomes internos aparecem.
- Depois do anúncio, compare o nome final com os codinomes desta apostila para ver o que se confirmou.

## Além do vídeo

- O arquivo de teste unitário que classifica cada codinome por faixa, com o commit 34c3beb82c4b1e6081872fedce44265927577ec8.
- Os nomes de usuários que comentaram o post original, sem relação com a classificação dos codinomes.
- A informação de que o autor do repositório é um engenheiro do Google Cloud, citada no vídeo sem o nome da pessoa.
