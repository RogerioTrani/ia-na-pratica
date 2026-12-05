# Uso interno da Anthropic: estimado em 1/3 do Claude no mundo

_2026-12-05 · noticia_

Esta apostila explica a estimativa de que a computação usada no uso interno do Claude pela Anthropic equivale a cerca de um terço do uso mundial. Você vai entender o que os números significam, por que dividir o consumo por pessoa muda a conversa sobre custo e por que o resultado é uma estimativa, e não uma medição. No fim, saberá montar uma comparação de consumo por pessoa no seu time e quais cuidados tomar antes de confiar no número.

## O fato

A carta Situational Awareness traz uma estimativa: a computação usada no uso interno do Claude pela Anthropic é cerca de um terço do uso de Claude no mundo inteiro. O número foi divulgado em um post publicado em 28 de novembro de 2026.

A mesma linha de cálculo traz outros dois valores. O primeiro é um gasto estimado de 26,4 milhões de dólares por funcionário por ano, em ritmo anual projetado. O segundo, que sai de premissas adotadas no cálculo, é de mais de 25 bilhões de tokens por funcionário por dia.

## Por que isso importa

Um agente de código é um programa de IA que executa várias etapas de uma tarefa de programação, muitas vezes sem que a pessoa acompanhe cada passo. Cada etapa consome tokens, que são as unidades de texto que o modelo lê e escreve. Quanto mais agentes trabalham ao mesmo tempo, maior o volume de tokens.

Por isso a computação gasta com IA em equipes de desenvolvimento deixou de ser um detalhe. Ela vira um custo que cresce com a forma como as pessoas usam a ferramenta. Entender a escala do consumo ajuda a decidir quanto investir e onde vale ajustar o uso.

## O número de um terço

A conta compara duas partes: o uso interno da Anthropic de um lado e o uso de Claude no mundo inteiro do outro. O resultado é de um terço do total mundial.

Isso significa que uma fatia grande do consumo de Claude vem de dentro da própria empresa, e não só de clientes externos. Esse dado sozinho não diz quanto cada funcionário usa, nem se o consumo interno é bom ou ruim. Ele mostra apenas o peso relativo do uso interno no total estimado.

## O gasto por funcionário

![Do gasto por funcionário à conversão em tokens, que depende de premissas do cálculo.](figuras/04-o-gasto-por-funcionario.png)

_Do gasto por funcionário à conversão em tokens, que depende de premissas do cálculo._

O ponto de partida é o gasto estimado de 26,4 milhões de dólares por funcionário por ano. Com algumas premissas, esse valor se converte em mais de 25 bilhões de tokens por funcionário por dia. Ou seja, a conversão de dólares em tokens depende de decisões feitas no cálculo, e não de uma contagem direta.

A leitura que acompanhou o número é que um volume desse tamanho só faria sentido se cada pessoa estivesse rodando vários agentes ao mesmo tempo. Essa é uma interpretação de quem divulgou o dado. Ela explica a escala, mas não é uma medição do uso de ninguém.

## Os números

- 1/3 do uso mundial: fatia estimada da computação usada no uso interno da Anthropic. Mostra o peso do consumo interno no total, não o consumo de cada pessoa.
- 26,4 milhões de dólares por funcionário por ano: gasto estimado em ritmo anual projetado. É uma projeção, não um valor realizado e medido.
- Mais de 25 bilhões de tokens por funcionário por dia: resultado da conversão com premissas. Muda quando as premissas mudam, então é uma ordem de grandeza.
- O que os números não dizem: não mostram a distribuição de uso entre as pessoas, nem o que cada uso gerou de resultado.

## Por que o total engana

Um total de tokens de um time esconde quem consome mais. Quando você divide esse total pelo número de pessoas, obtém um valor por pessoa, que pode ser comparado com o seu próprio uso. É isso que transforma um número abstrato em referência para decidir o que ajustar.

Essa média também tem limite. Ela não mostra se o consumo é concentrado em poucas pessoas. Por isso, a média serve como ponto de partida, e não como diagnóstico completo do time.

## O que muda para você

Exemplo: imagine um time em que duas pessoas rodam agentes o dia inteiro e as outras quase não usam a ferramenta. O total do time parece alto, mas a média por pessoa esconde essa diferença. Se você for o único que usa pouco, a média pode parecer que você está abaixo do esperado, quando na verdade o time inteiro tem um perfil muito desigual.

Na prática, a comparação só ajuda se você souber quem consome o quê. Antes de aumentar o número de agentes em paralelo, vale olhar o consumo de cada pessoa e não só o total.

## O que fazer hoje

![Passos para medir: total do time, média por pessoa, comparação e conferência do método.](figuras/08-o-que-fazer-hoje.png)

_Passos para medir: total do time, média por pessoa, comparação e conferência do método._

1. Meça o consumo de tokens do time. Resultado esperado: você tem um total de tokens para o período escolhido.
2. Divida o total pelo número de pessoas que usam a ferramenta. Resultado esperado: você tem um valor médio de tokens por pessoa.
3. Compare esse valor com o seu próprio uso, medido no mesmo período. Resultado esperado: você vê se está acima, abaixo ou perto da média do time.
4. Confirme que todos foram medidos do mesmo jeito. Resultado esperado: a comparação mostra diferenças reais de uso, e não diferenças de método de medição.

## O que conferir

O número de um terço é uma estimativa feita com premissas, não uma medição direta do consumo. Use-o como ordem de grandeza. Se as premissas mudarem, o resultado muda junto.

A leitura de que todos estariam rodando enxames de agentes é uma interpretação, e não um dado medido. Separe o que é cálculo do que é leitura de quem divulgou o número.

Antes de comparar valores entre pessoas ou entre equipes, confirme que o consumo foi medido com o mesmo critério. Caso contrário, a comparação mistura coisas diferentes e não indica o que ajustar.

Por fim, lembre que o consumo de tokens mede volume, não resultado. Um valor alto não significa, por si só, mais produtividade.

## Glossário

- Token: unidade de texto que o modelo lê e escreve. O consumo de IA costuma ser medido em tokens.
- Agente de código: programa de IA que executa várias etapas de uma tarefa de programação, com pouca intervenção a cada passo.
- Computação: o trabalho de processamento usado para rodar os modelos. Aparece aqui como a base da estimativa.
- Run rate: ritmo projetado para um ano, calculado a partir de um período recente. Não é um valor já realizado.
- Premissa: suposição adotada em um cálculo. Quando muda, o resultado do cálculo também muda.
- Estimativa: valor calculado com base em suposições, e não medido diretamente.

## Para onde ir depois

- Meça o consumo por pessoa no seu time e compare com a sua rotina antes de montar mais agentes em paralelo.
- Repita a medição no mesmo período e com o mesmo critério, para acompanhar a evolução do uso.
- Verifique se o aumento de uso aparece como ganho real no trabalho do time.

## Além do vídeo

- Reação pública ao post, incluindo comentário sobre a consciência da Anthropic sobre a própria situação, que não é dado técnico.
- Número de visualizações, curtidas e comentários do post, que não ajudam a explicar o cálculo.
