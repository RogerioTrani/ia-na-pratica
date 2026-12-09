# Cadeado de 1.000 combinações sem testar uma por uma

_2026-12-09 · reportagem_

Esta apostila explica como o algoritmo de Grover encontra uma senha de cadeado de 1.000 combinações em cerca de 25 rodadas, em vez de testar as 500 tentativas que, em média, seriam necessárias. Você vai entender por que a busca em lista desordenada é o caso que mais se beneficia dele. Também vai acompanhar as três etapas do método: a onda com todas as opções, a inversão de sinal da resposta certa e a inversão em torno da média. Por fim, verá por que a conta cresce com a raiz do tamanho da busca e por que não se deve medir o estado antes do fim.

## O contexto

O algoritmo de Grover foi descrito por L. K. Grover em 1996, no artigo “A fast quantum mechanical algorithm for database search”. Ele é um algoritmo quântico criado para buscar um item dentro de uma lista quando essa lista não tem ordem que ajude a encontrá-lo.

Por que isso chama atenção de quem programa? Porque muitos problemas reais caem nesse caso, em que não existe atalho e a única saída clássica é conferir opção por opção. O Grover ataca justamente essa situação, e por isso aparece sempre que se fala de computação quântica aplicada a buscas.

## O problema: lista sem pista

Imagine um cadeado de 1.000 combinações que não avisa se você está perto da certa. Não há pista gradual, só o resultado de cada tentativa: abriu ou não abriu. Sem nenhuma informação extra, a única estratégia clássica é testar uma por uma.

Na média, você acerta só depois da metade das tentativas. Como a metade de 1.000 é 500, esse é o número que se costuma usar como referência para a busca sem atalho. É o mesmo problema de procurar um item numa lista desordenada: ninguém sabe em que ponto está, então é preciso olhar em vários lugares.

## A onda: todas as senhas entram juntas

O primeiro passo do Grover não é testar nada. O computador quântico coloca todas as combinações em um mesmo estado, uma espécie de onda espalhada, em que cada combinação tem a mesma chance de aparecer quando o resultado for lido. Esse estado é chamado de superposição.

É importante não entender isso como se o computador conferisse todas as senhas ao mesmo tempo. Ele não confere nada nesta etapa. Apenas deixa todas as opções em pé de igualdade, pronto para as rodadas seguintes trabalharem sobre elas.

## A conferência: a senha certa fica de cabeça para baixo

Em cada rodada, uma conferência reconhece a combinação certa e inverte o sinal dela, deixando-a de cabeça para baixo. As outras combinações não são alteradas nessa etapa.

Vale notar que, nesse momento, as chances de cada combinação ainda não mudaram. Por fora, tudo continua parecendo igual. A diferença está na marca invisível deixada na senha certa, e é exatamente essa marca que a próxima etapa vai explorar.

## O espelho: a média amplifica a resposta

A segunda parte de cada rodada é uma reflexão em torno da média de todos os valores. Cada valor é espelhado em relação a essa média.

Como a senha certa estava invertida, ela ficou longe da média. Ao ser espelhada, é jogada para cima, enquanto as outras combinações descem um pouco. Assim, a cada rodada a chance de a senha certa aparecer aumenta, e o processo se repete até ela dominar o resultado.

## Os números

![Para a lista de 1.000 combinações, a busca clássica precisa de cerca de 500 tentativas e o](figuras/06-os-numeros.png)

_Para a lista de 1.000 combinações, a busca clássica precisa de cerca de 500 tentativas e o_

- 1.000 combinações: o tamanho da busca neste exemplo, em número de opções possíveis para o cadeado.
- 500 tentativas: a média de uma busca clássica sem pista, porque em média você acerta depois da metade. Serve como comparação, não como o pior caso.
- ≈25 rodadas: o número aproximado de rodadas do Grover para essa mesma busca, segundo a conta (π/4)·√N, em que N é o número de combinações.
- (π/4)·√N: a fórmula do número de rodadas. Ela cresce com a raiz quadrada de N, e não com N inteiro, por isso a vantagem aumenta conforme a lista cresce.

## Como funciona na prática

Imagine que você precise achar a combinação de um cadeado de 1.000 opções. Testando uma a uma, o número esperado de tentativas é 500. Com o Grover, a conta indica cerca de 25 rodadas para chegar à combinação certa.

Repare no que muda entre os dois casos. Na busca clássica, cada tentativa elimina apenas uma opção. No Grover, cada rodada trabalha sobre todas as opções ao mesmo tempo, aumentando a chance da certa, e o número de rodadas cresce bem mais devagar que o tamanho da lista.

## O limite: olhar antes da hora estraga tudo

Dá vontade de espiar a senha no meio das rodadas, mas isso não funciona. Ler o resultado antes do fim faz a onda desabar em uma única combinação, sorteada ao acaso, e o espelho perde tudo o que tinha construído até ali.

Por isso o algoritmo roda todas as rodadas sem ler o resultado e só faz a leitura no fim, quando a senha certa já domina. A ordem das etapas não é um detalhe: é o que faz o método funcionar.

## O que a vantagem significa e não significa

- A vantagem do Grover é a raiz do tamanho da busca. Ela é grande, mas não é mágica: o número de rodadas cresce, só que devagar.
- O Grover não testa tudo de uma vez. Ele amplifica a resposta certa a cada rodada e só é lido no fim.
- O ganho vale para buscas sem ordem. Quando a lista já está organizada e permite atalhos, a comparação com a busca clássica muda.
- O número de 500 tentativas é uma média, não um teto. Na prática, uma busca clássica pode acertar antes ou depois disso.

## Glossário

- Algoritmo de Grover: método quântico que busca um item em uma lista sem ordem, com ganho de rodadas sobre a busca clássica.
- Computador quântico: máquina que usa os princípios da física quântica para processar informação.
- Superposição: estado em que todas as opções coexistem, cada uma com sua chance de aparecer na leitura final.
- Inversão de sinal: a marcação da combinação certa, que a deixa de cabeça para baixo e a torna distinta das demais.
- Inversão em torno da média: a etapa em que cada valor é espelhado em relação à média, o que aumenta a chance da combinação marcada.
- Rodada: uma repetição completa das etapas de conferência e espelho.
- Medição: a leitura do resultado. Feita antes do fim, desfaz a superposição e perde o efeito da amplificação.
- Raiz quadrada: operação que dá o número que, multiplicado por ele mesmo, resulta no valor original. Na fórmula do Grover, é ela que define o número de rodadas.

## Para onde ir depois

- Leia o artigo original de L. K. Grover, “A fast quantum mechanical algorithm for database search”, de 1996, para ver a formulação feita pelo próprio autor.
- Faça a aula “Grover's algorithm” do IBM Quantum Learning, que trata do mesmo método e da fórmula do número de rodadas.
- Refaça a conta (π/4)·√N com outros valores de N para sentir como a raiz cresce mais devagar que a lista.

## Além do vídeo

- Segundo a IBM, os criostatos dos computadores quânticos ficam abaixo de 15 milikelvin, mais de 180 vezes mais frio que o espaço.
