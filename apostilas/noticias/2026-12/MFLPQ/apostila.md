# Seu benchmark mostra o ritmo da IA tarde demais

_2026-12-12 · noticia_

Esta apostila explica a publicação em que a Anthropic divulgou a curva de loss de pré-treino dos seus modelos, depois de a OpenAI ter divulgado a dela. Você vai entender o que é loss, por que uma medida do treino pode indicar o ritmo da fronteira antes do placar de benchmark e o que a publicação diz sobre as vantagens e as limitações dessa medida. No fim, saberá como ler essa informação sem tirar conclusões apressadas.

## O fato

No dia 4 de dezembro de 2026, a conta oficial da Anthropic no X publicou que a OpenAI tinha compartilhado a tendência de loss do pré-treino dos seus modelos. Na sequência, a Anthropic anunciou que o seu Chief Science Officer, Jared Kaplan, faria o mesmo com a curva da empresa.

A publicação também informa que Kaplan discute as vantagens e as desvantagens do loss como medida para acompanhar o ritmo da fronteira, isto é, o avanço dos modelos de ponta. A discussão aparece em um texto publicado na seção de pesquisa do site anthropic.com.

## Por que isso importa

![Treino e benchmark são duas formas de medir: a nota só sai depois do treino.](figuras/02-por-que-isso-importa.png)

_Treino e benchmark são duas formas de medir: a nota só sai depois do treino._

Para entender a novidade, é preciso separar duas formas de medir um modelo de IA. A primeira acontece durante o treino: o modelo lê grandes volumes de texto e vai ajustando seus parâmetros para prever o que vem depois. A segunda acontece depois do treino, quando o modelo é submetido a testes padronizados, os benchmarks, e recebe uma nota.

O benchmark é o placar que o público costuma ver. Ele mostra o resultado de um modelo em uma prova específica, e só aparece depois que o modelo já foi treinado e testado. Por isso, ele revela o avanço quando o avanço já aconteceu. Uma medida tirada durante o próprio treino pode mostrar a direção do progresso antes que o resultado chegue à tabela.

## O que é loss

![A cada previsão, o afastamento do esperado é o loss, a medida de erro do treino.](figuras/03-o-que-e-loss.png)

_A cada previsão, o afastamento do esperado é o loss, a medida de erro do treino._

Loss é a medida de erro que o modelo registra enquanto aprende. A cada etapa do treino, o modelo faz uma previsão sobre o texto e o sistema calcula quanto ela se afastou do esperado. Esse afastamento é o loss.

Na prática, quanto menor o loss, menos o modelo errou durante o aprendizado. Uma curva de loss é o registro dessa medida ao longo do treino. Ao olhar a curva, quem acompanha o processo consegue ver se o treino está avançando, em que velocidade e com que tendência.

## O que cada empresa publicou

A OpenAI divulgou a tendência de loss do pré-treino dos seus próprios modelos. A Anthropic fez o movimento seguinte e publicou a curva de loss dos seus modelos, com a explicação de Jared Kaplan.

As duas publicações tratam do mesmo tipo de medida, mas cada uma mostra os modelos de uma empresa. Por isso, a leitura correta é comparar a forma como cada curva evolui e o que a empresa diz sobre ela, sem tratar as duas como se fossem a mesma série de dados.

## Vantagens e limites da medida

A publicação da Anthropic deixa claro que o loss não é apresentado como resposta pronta. Kaplan trata tanto das vantagens quanto das desvantagens do loss como medida para acompanhar o ritmo da fronteira.

A principal vantagem apontada pela publicação é que o sinal vem do próprio treino, e não de uma prova feita depois. A publicação também discute limites dessa medida. Quem quiser tirar conclusões deve ler essa parte com atenção, porque o loss sozinho não diz tudo sobre o desempenho de um modelo.

Fonte: <https://anthropic.com/research/measu>

## O que muda para você

![Quem acompanha só o benchmark vê o avanço depois; quem vê a curva, antes.](figuras/06-o-que-muda-para-voce.png)

_Quem acompanha só o benchmark vê o avanço depois; quem vê a curva, antes._

Para quem usa IA no dia a dia, a diferença está no momento em que a informação aparece. Quem só acompanha o placar de benchmark percebe o avanço quando ele já virou número na tabela. Quem acompanha também a curva de treino pode perceber que um modelo novo está avançando antes de a tabela mudar.

Exemplo: imagine que você acompanha os lançamentos de dois laboratórios. Além da tabela de benchmark, você passa a observar se cada laboratório publica a curva de loss do próprio treino. Assim, você tem duas fontes de informação e pode notar sinais de progresso antes de o placar confirmar.

## O que conferir

- Loss é uma medida de erro durante o treino. Ele não mede diretamente utilidade, segurança ou desempenho em tarefas específicas.
- A curva de loss e o benchmark respondem a perguntas diferentes. Use as duas leituras juntas, e não uma no lugar da outra.
- Cada curva pertence à empresa que a publicou e aos modelos dessa empresa. Não atribua a um modelo ou a um produto algo que a publicação não diz sobre ele.
- A própria publicação da Anthropic discute as desvantagens dessa medida. Conclusões baseadas só em uma curva ficam incompletas.

## Glossário

- Loss: medida de erro que o modelo registra durante o treino. Quanto menor, menos o modelo errou naquele ponto do aprendizado.
- Pré-treino: fase inicial do treino, em que o modelo aprende com grandes volumes de texto antes de outras etapas.
- Benchmark: teste padronizado usado para comparar modelos de IA. Ele gera uma nota ou um placar.
- Fronteira: o conjunto dos modelos de IA mais avançados em um dado momento.
- Chief Science Officer: cargo de diretor científico, o principal responsável pela pesquisa científica de uma empresa.

## Para onde ir depois

- Leia a publicação completa de Jared Kaplan no site da Anthropic para conhecer a discussão sobre vantagens e limites do loss.
- Na próxima vez que um laboratório lançar um modelo, compare o que a tabela de benchmark mostra com qualquer curva de loss que a empresa tenha publicado.
- Anote as diferenças entre as duas leituras e observe, com o tempo, se elas apontam na mesma direção.
