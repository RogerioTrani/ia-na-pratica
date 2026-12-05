# SupGen encontra função de dobrar com 3 exemplos, sem IA

_2026-12-05 · noticia_

Esta apostila explica o SupGen, um sintetizador de programas que encontra uma função a partir de alguns pares de entrada e saída, sem usar rede neural. Você vai entender como a busca enumera funções e testa cada uma contra os exemplos, por que o resultado vale para todas as entradas e não só para as dos exemplos, e onde estão os limites: o crescimento exponencial e as restrições atuais. Também vai ver como a mesma ferramenta prova teoremas simples por indução e o que ainda está previsto para as próximas versões.

## O fato

O SupGen é um sintetizador de programas apresentado numa demonstração. Dado um conjunto pequeno de exemplos de entrada e saída, ele procura uma função que os respeite. Na demonstração, bastaram três exemplos para que a ferramenta encontrasse a função que dobra um número: F(2)=4, F(3)=6 e F(5)=10. Fora desses exemplos, a função respondeu F(6)=12, F(10)=20 e F(100)=200.

Segundo a demonstração, o método não usa rede neural. A ferramenta enumera programas em sequência e testa cada candidato contra os exemplos. Os casos mostrados foram dobrar um número, somar dois números, calcular o módulo 5 e provar um teorema sobre a inversão de bits de palavras.

## Por que isso importa

![A busca lista programas um a um, testa cada candidato e guarda só os que batem com os exem](figuras/02-por-que-isso-importa.png)

_A busca lista programas um a um, testa cada candidato e guarda só os que batem com os exem_

Existe uma forma de programar chamada síntese de programas. Em vez de escrever o código, você descreve o que a função deve fazer, geralmente com exemplos de entrada e saída, e deixa a máquina procurar a implementação. O problema é que os exemplos dizem o resultado, mas não o caminho. Muitas funções diferentes respeitam os mesmos três pares.

A abordagem do SupGen trata esse problema com uma busca exaustiva e ordenada. Ela lista os programas um a um e guarda apenas os que batem com todos os exemplos. Nada depende de adivinhar: cada candidato precisa passar pelo teste. Quando a busca acha uma função, ela já está pronta para ser copiada e testada com outras entradas.

## Como a busca enumera funções

![Para enumerar um tipo, dá-se um nome, atribui-se um tipo e envia-se ao verificador de tipo](figuras/03-como-a-busca-enumera-funcoes.png)

_Para enumerar um tipo, dá-se um nome, atribui-se um tipo e envia-se ao verificador de tipo_

Enumerar um tipo significa listar todos os seus membros, um após o outro. Para isso, basta dar um nome, atribuir um tipo e enviar ao verificador de tipos. Um tipo de número natural gera a sequência de todos os números naturais. Um loop simples faria o mesmo para esse caso, mas a demonstração destaca que todo tipo que pode ser construído também pode ser enumerado: pares de números, listas de números e combinações desses.

O ponto central é que tipos de função também podem ser enumerados. Assim, a ferramenta lista todas as funções de números naturais para números naturais, ou de listas para listas, e combinações. Segundo a demonstração, qualquer função definível aparece nessa sequência em alguma posição específica. Por isso a busca funciona como um filtro: a sequência de candidatos é gerada, e a ferramenta mantém só o que respeita as restrições impostas.

Cada candidato é testado contra todos os exemplos. Quem falha em um deles sai na hora. Sobram só as funções que respeitam tudo o que foi pedido. Quando há mais de uma sobrevivente, a primeira da lista é a que aparece primeiro na enumeração.

## Tipos dependentes: restringindo o espaço

Um tipo dependente é um tipo cujo conteúdo depende de uma condição sobre seus elementos. Na demonstração, o par dependente, também chamado de sigma, serve para restringir um espaço. Primeiro, a ferramenta enumera todas as palavras de comprimento quatro, que são meio bit. Depois, faz a mesma enumeração com um tipo sigma que aceita só as palavras com exatamente dois bits definidos.

Isso é útil porque o espaço de busca pode ser reduzido da forma que se quiser. As enumerações também são de primeira classe, ou seja, podem ser aplicadas e computadas. A demonstração mostrou uma enumeração de funções aplicada a uma sequência de números, e o resultado é a aplicação de cada função a cada número.

## Exemplo que dobra um número

O primeiro caso mostrado é a função com as restrições F(2)=4, F(3)=6 e F(5)=10. Um leitor humano consegue adivinhar que a função dobra a entrada. Ao enumerar esse espaço, a ferramenta devolve uma lista menor de funções, e todas respeitam as três restrições. A primeira solução pode ser copiada para uma nova definição.

Testada fora dos exemplos, a função devolve F(6)=12, F(10)=20 e F(100)=200. O valor 200 para a entrada 100 nunca apareceu nos exemplos. Isso mostra que a função não decorou os pares. Ela captou a regra de dobrar, e é essa regra que a máquina precisa encontrar.

## Soma recursiva a partir de três exemplos

Outro caso mostrado foi uma função de dois números para um, com três restrições. Ao listar o espaço, a maioria das funções era de sobreposição, mas as primeiras já eram implementações gerais da noção de adição. A primeira função válida apareceu em forma recursiva. Copiada e testada com 100 e 11, devolveu 111.

A demonstração também admitiu que a especificação desse exemplo tinha um erro. Mesmo assim, a busca produziu uma função de adição coerente com as restrições que foram de fato usadas. Isso reforça a ideia de que a ferramenta acha o que a especificação permite, e nada além disso.

## Por que não depende dos exemplos escolhidos

Segundo a demonstração, outras ferramentas da literatura funcionam só com exemplos bem escolhidos. Se os exemplos mudam, elas deixam de funcionar. Os autores afirmam que testaram todas elas. Com o SupGen, a escolha dos exemplos não altera o método: qualquer par serve, porque a busca não depende de quais pares foram dados.

Isso dá peso ao resultado. Quando a função achada passa nos testes, a regra vale para todas as entradas, e não só para os pares usados na busca.

## Módulo 5 e a dica de função

O caso mais difícil foi o módulo 5, com as entradas 1, 2 e 3 como exemplos. A ferramenta achou uma função mais longa, que faz a operação de módulo 5 para qualquer número. Na demonstração, a busca levou 4,5 segundos. Compilada para lambda binário, essa função ocupa 140 bits, e contar até ela levaria bilhões de vezes a idade do universo.

Há uma forma de acelerar. Se o código já tem uma função parecida com a que se procura, ela pode ser passada como dica para o sintetizador, adicionada ao contexto. Na demonstração, a busca encontrou outra implementação correta do módulo 5, com algoritmo diferente, em 0,02 segundos. A dica só ajuda se a função existente for parecida o bastante para servir de base.

## Provando um teorema com a ferramenta

A demonstração provou a tese de que, para qualquer comprimento e qualquer palavra desse comprimento, inverter todos os bits duas vezes devolve a palavra original. A prova feita à mão usa indução sobre o comprimento da lista. O caso base trata a lista vazia. No caso de passo, a palavra é separada em primeiro bit e cauda. O primeiro bit é tratado por uma função auxiliar, que mostra que a dupla negação de um booleano é ele mesmo. A cauda é menor que a lista, então a hipótese de indução se aplica a ela.

Para o sintetizador, o teorema é um tipo, e seus elementos são as provas. Em vez de criar uma definição, a ferramenta cria uma metavariável e enumera o espaço de provas. Sem a função auxiliar, o espaço veio vazio, porque a versão usada não aceita funções auxiliares no espaço de busca. Quando a função que a pessoa já tinha escrito foi dada como ajuda, a enumeração devolveu três provas. Segundo a demonstração, o tempo de processamento do arquivo foi de 0,01 segundo, e a busca em si foi instantânea.

A primeira prova encontrada foi mais simples que a escrita à mão. Ela introduz uma função lambda e termina por reflexividade, sem as correspondências de padrões que a prova manual usou. Uma prova só vale se passa pela verificação de tipos, e a demonstração fez essa verificação.

## Os números

Os números abaixo são os da demonstração. Cada um vale só para o caso em que foi medido, e a comparação com outras ferramentas vale para os testes dos autores.

- 3 exemplos: as restrições F(2)=4, F(3)=6 e F(5)=10 bastaram para achar a função que dobra. A quantidade de exemplos é pequena, e o que importa é a regra que eles revelam, não a quantidade de pares.
- 0,06 segundo: tempo para achar um programa de adição e subtração, em uma única CPU. Este é o tempo da busca, medido na demonstração, e não inclui o tempo de compilar o código.
- 1 segundo, 10 segundos, 1 hora e dias: tempos dados às outras ferramentas para achar o mesmo programa de adição e subtração. Elas estouraram o tempo limite em todos eles.
- 36 bilhões de anos: tempo estimado para contar, sem executar testes, até esse programa em lambda binário nas CPUs mais rápidas. Mostra o tamanho do espaço que a busca percorre sem se perder nele.
- 4,5 segundos: tempo para achar a função de módulo 5, de 140 bits em lambda binário. Esse caso é maior e custa mais.
- 0,02 segundo: tempo para achar o módulo 5 quando uma função parecida foi passada como dica.
- 0,01 segundo: tempo de processamento do arquivo que contém a prova do teorema. A busca pela prova foi instantânea, segundo a demonstração.

## O que muda para você

A ideia que você leva é que, com poucos exemplos, a regra importa mais que a memória das respostas. Uma função que só decorou os pares falha fora deles. Uma função que captou a regra funciona para qualquer entrada, e a ferramenta procura exatamente esse tipo de função.

Exemplo: imagine que você tem só três pares de uma função, como F(2)=4, F(3)=6 e F(5)=10. Você não precisa escolher a regra à mão. A busca lista as funções que respeitam os três pares e devolve as primeiras. Se a primeira for a regra certa, você a testa com entradas que não estavam nos exemplos, como 6, 10 ou 100. Se o resultado bater com a regra, a função está pronta para uso.

Para quem escreve código, a ideia é preencher partes específicas de um programa, aquelas que você descreve com exemplos e não quer escrever à mão. A demonstração diz que o limite está no tamanho da busca: quanto maior o programa, mais tempo ele leva.

## O que conferir

- A busca só acha o que o espaço contém. Se a função desejada não estiver na enumeração, nada aparece, e a ferramenta não diz que a função não existe.
- Passar nos exemplos não basta para afirmar que a função está certa. Teste com entradas fora dos exemplos antes de confiar, como a demonstração fez com as entradas 6, 10 e 100.
- O custo cresce de forma exponencial com o tamanho do programa. Os exemplos mostrados vão de 0,01 segundo a 4,5 segundos, e um programa maior pode levar muito mais tempo.
- Hoje a ferramenta busca só em números naturais e só encontra programas lineares. Segundo a demonstração, ambas as limitações são previstas para correção, a segunda com expansão do espaço de busca.
- A ferramenta não aprende. Não há modelo treinado: ela sintetiza a resposta do zero a cada busca.
- A dica de função acelera a busca, mas só funciona quando já existe uma função parecida para usar como ponto de partida.
- Os tempos de comparação com outras ferramentas são resultados dos autores, em testes com os limites citados. Eles não valem para outros programas nem para outros computadores sem nova medição.
- O que foi demonstrado é a capacidade de achar as funções mostradas. As expectativas sobre programação, sobre dados sintéticos para modelos de raciocínio e sobre usos em problemas maiores são apresentadas como planos, não como resultados.

## Glossário

- Síntese de programas: processo de gerar automaticamente um programa a partir de uma descrição do que ele deve fazer, como exemplos de entrada e saída.
- Enumeração: listar, um a um, os membros de um tipo ou de um espaço de busca.
- Tipo: classificação que define quais valores e operações são válidos em um trecho de código ou de prova.
- Tipo dependente: tipo cujo conteúdo depende de uma condição sobre seus elementos, usado para restringir um espaço de busca.
- Par dependente (sigma): tipo que reúne um valor e uma prova de que esse valor cumpre uma condição; aqui serve para filtrar o espaço.
- Lambda binário: representação de programas em bits, usada aqui para medir o tamanho de uma função.
- Metavariável: espaço vazio, a ser preenchido pelo sintetizador com uma prova ou um programa.
- Indução: técnica de prova que mostra um caso base e, depois, que um caso vale para o próximo tamanho usando a hipótese de que vale para o anterior.
- Reflexividade: propriedade de que todo valor é igual a si mesmo; usada para fechar provas de igualdade.
- Verificador de tipos: componente que confirma se um programa ou uma prova está correto segundo as regras do tipo.

## Para onde ir depois

- Acompanhe a versão da ferramenta com a sintaxe mais familiar que foi anunciada, planejada para uso em programação comum.
- Espere o ambiente de testes que a demonstração prometeu para breve, onde a linguagem poderá ser usada.
- Veja os planos de ampliar a busca para além dos números naturais e de programas lineares.
- Acompanhe a paralelização em cluster, que a demonstração apresentou como quase linear em ganho de velocidade.
- Observe a ideia de usar a ferramenta para gerar dados sintéticos de provas e etapas, para treinar modelos de raciocínio.
- Observe a ideia de uma versão simbólica de Transformer, que prevê o próximo token por síntese, ainda em estágio de proposta.

## Além do vídeo

- A prova de que a metade do dobro de qualquer número natural é igual a si mesmo, mostrada como outro exemplo de teorema.
- Os tipos básicos mostrados na definição: o tipo booleano, o tipo de número natural, as palavras de comprimento fixo e as funções de negação, multiplicação, adição, contagem de bits, inversão de todos os bits e divisão modular.
- Exemplos de enumeração de pares de números naturais, listas de números naturais e combinações desses tipos.
- A proposta de usar a ferramenta para apontar a localização exata de um bug quando um modelo de linguagem cria um teorema falso sobre seu próprio código, ajudando-o a sair de um loop de correção.
- A observação de que a sintaxe atual é difícil de ler e de que a versão pública terá uma sintaxe mais familiar.
- A comparação de que a enumeração compartilha cálculos entre os casos, o que torna o crescimento exponencial mais tolerável na prática.
