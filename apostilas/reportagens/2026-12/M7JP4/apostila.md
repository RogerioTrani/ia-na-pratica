# Lean recusa qualquer salto lógico da IA

_2026-12-15 · reportagem_

Esta apostila explica o anúncio da OpenAI de 12 manuscritos com demonstrações de três problemas abertos da matemática: a hipótese de Riemann estendida, a conjectura ABC e a conjectura de Sunwell. Você vai entender o que é uma conjectura, por que o anúncio depende de uma verificação automática e o que significa a pergunta sobre a soma de E com pi. Também vai saber ler os números divulgados, reconhecer o limite do Lean e saber o que conferir antes de aceitar uma prova feita por IA.

## O fato

No sábado, a OpenAI publicou 12 manuscritos no GitHub. Neles, a empresa afirma ter provado três problemas: a hipótese de Riemann estendida, a conjectura ABC e a conjectura de Sunwell. Cinco dias antes, a Anthropic tinha anunciado avanços nesses mesmos problemas com o modelo Claude, mas divulgou apenas os enunciados dos resultados, sem as demonstrações.

O G1 noticiou que matemáticos apresentaram uma demonstração da Hipótese de Riemann com apoio de inteligência artificial e do software Lean. A reportagem descreve a hipótese como um dos maiores problemas em aberto da matemática, e o título lembra que ela tem 167 anos.

Fonte: <https://g1.globo.com/educacao/noticia/2026/12/04/ia-ajuda-a-provar-hipotese-de-riemann.ghtml>

## Por que isso importa

Em matemática, uma prova só vale quando é verificada. Hoje, quase sempre, essa verificação é feita por especialistas que leem a argumentação linha por linha. Quando uma IA escreve uma demonstração longa, o texto pode parecer perfeito e ainda conter um erro pequeno no meio, e conferir tudo à mão leva muito tempo.

A saída que apareceu agora é outra: entregar a demonstração a um sistema que recusa qualquer passo sem justificativa. Com isso, a pergunta deixa de ser "quem confia nessa IA?" e passa a ser "a máquina aceitou?". Esse é o ponto central do anúncio.

## A conjectura de Sunwell e a soma de E com pi

Uma conjectura é uma afirmação que os matemáticos acreditam ser verdadeira, mas que ainda não foi demonstrada. A conjectura de Sunwell é relevante porque uma de suas consequências diretas responde a uma pergunta simples: a soma de E com pi é racional ou irracional?

Um número racional pode ser escrito como uma fração de dois inteiros. Um número irracional não pode. O número de Euler (E) e o número pi são irracionais quando olhados separadamente, mas ninguém tinha provado que a soma dos dois também não pode ser escrita como fração. Essa é a dúvida que a conjectura ajudaria a encerrar, se a prova estiver certa.

A conjectura diz que as constantes E e pi são algebricamente independentes sobre os racionais. Na prática, isso quer dizer que não existe nenhum polinômio não nulo, com coeficientes racionais, que dê zero quando E e pi entram no lugar das variáveis. Um polinômio é uma expressão com letras, números e somas, como X mais Y menos Q, que é de primeiro grau.

Veja o raciocínio. Se E mais pi fosse igual a uma fração Q, o polinômio X mais Y menos Q daria exatamente zero quando X recebesse E e Y recebesse pi. Como a conjectura proíbe que qualquer polinômio desse tipo zere nesse ponto, a soma não pode ser uma fração. Se a prova estiver certa, a pergunta fica respondida.

## A hipótese de Riemann e a ponte que a IA construiu

A demonstração da hipótese de Riemann não se parece com matemática escrita por humanos. Matemáticos que abriram os arquivos relataram um texto de estilo incomum. Um professor chegou a descrever a prova como um sonho psicodélico conjurado por uma inteligência sobre-humana.

Em vez de seguir o caminho clássico da teoria analítica dos números, o modelo construiu uma ponte própria, batizada nos documentos de geometria de tensores aritmética, e importou ideias da área de complexidade computacional. Para o leitor, o ponto é este: uma prova pode ser válida e, ao mesmo tempo, fugir totalmente do caminho que os humanos costumam seguir. Por isso a verificação independente importa tanto.

## A conjectura ABC

A conjectura ABC é o terceiro dos problemas citados no anúncio. A OpenAI afirma ter provado essa conjectura, junto com a hipótese de Riemann estendida e a conjectura de Sunwell, nos 12 manuscritos publicados.

Ao ser submetida à verificação independente, a conjectura ABC passou em 3 de 4 desafios estruturais. Isso significa que a maior parte da verificação foi aprovada, mas ainda existe uma parte sem confirmação. Quem lê deve tratar a conjectura ABC como mais fraca que a prova de Riemann, que passou em todos os testes automatizados.

## Lean: o juiz automático

![Demonstração em código passa pelo compilador, que aceita ou recusa cada passo.](figuras/06-lean-o-juiz-automatico.png)

_Demonstração em código passa pelo compilador, que aceita ou recusa cada passo._

Lean é uma linguagem de verificação formal. A demonstração é escrita como código, e o compilador só aceita o programa se cada passo se apoia no anterior. Um único salto lógico sem base faz o código não compilar.

Por isso a prova não depende de confiar no texto. Ela depende de a máquina aceitar. Esse método é diferente de uma revisão humana, que pode deixar passar um erro pequeno, e é justamente por isso que o anúncio ganhou atenção.

## Os números

![167 anos: idade da hipótese de Riemann, segundo o título da reportagem do G1.](figuras/07-os-numeros.png)

_167 anos: idade da hipótese de Riemann, segundo o título da reportagem do G1._

- 12 manuscritos: quantidade de textos publicados pela OpenAI no GitHub, cada um com uma demonstração. Não diz, sozinho, que as provas estão corretas; isso depende da verificação.
- 3 problemas: hipótese de Riemann estendida, conjectura ABC e conjectura de Sunwell, que a OpenAI afirma ter provado.
- 167 anos: idade da hipótese de Riemann, segundo o título da reportagem do G1. Mostra há quanto tempo o problema está em aberto.
- 3 de 4 desafios estruturais: resultado da conjectura ABC na verificação independente. Significa que uma parte ainda não foi confirmada.
- Todos os testes automatizados: resultado da prova de Riemann na mesma verificação. Mede que a prova passou nos testes, não que a comunidade matemática já a aceitou.

## O que muda para você

![Antes: o texto parece correto. Depois: uma checagem automática aponta saltos lógicos.](figuras/08-o-que-muda-para-voce.png)

_Antes: o texto parece correto. Depois: uma checagem automática aponta saltos lógicos._

Imagine que você recebe de uma IA um texto longo, com argumentos bem escritos e conclusão convincente. Antes de aceitar, a pergunta útil não é se o texto parece correto, e sim se existe uma checagem automática que aponte um salto lógico. Se o texto não puder ser verificado por máquina, a confiança precisa vir de revisão humana cuidadosa, e isso leva tempo.

Esse raciocínio vale além da matemática. Em qualquer trabalho em que uma IA entrega algo extenso, trate a saída como candidata e deixe uma verificação automática decidir o que passa.

## O que conferir

O Lean confere a demonstração contra o enunciado escrito em código. Se essa escrita não bater com a ideia original do problema, a máquina aprova uma prova de outra coisa. A verificação formal prova que o código está coerente, não que ele diz o que você quis dizer.

Por isso, antes de aceitar um resultado, leia o enunciado e confirme que ele expressa exatamente o problema. Esse passo não é feito pelo Lean.

- Confirme que o enunciado em código corresponde ao problema original.
- Separe o que foi verificado automaticamente do que ainda não foi confirmado, como a parte da conjectura ABC que ficou de fora dos 3 de 4 desafios.
- Não trate a afirmação de uma empresa como prova. Uma afirmação é diferente de uma demonstração publicada e verificada.

## Glossário

- Conjectura: afirmação matemática que se acredita verdadeira, mas que ainda não foi demonstrada.
- Número racional: número que pode ser escrito como fração de dois inteiros.
- Número irracional: número que não pode ser escrito como fração de dois inteiros.
- Polinômio: expressão feita de letras (variáveis), números (coeficientes) e somas, como X mais Y menos Q.
- Coeficiente racional: número que é fração, usado como número fixo dentro de um polinômio.
- Algebricamente independente: duas constantes que não satisfazem nenhum polinômio não nulo com coeficientes racionais.
- Lean: linguagem de verificação formal, que aceita uma demonstração somente se cada passo for justificado.
- Verificação formal: checagem feita por máquina, que segue regras lógicas exatas.
- Manuscrito: texto de uma pesquisa ainda não publicado em revista, mas disponível para leitura.

## Para onde ir depois

- Leia a reportagem do G1 sobre a hipótese de Riemann, para ver como ela foi apresentada ao público.
- Leia os manuscritos publicados pela OpenAI no GitHub e compare o enunciado de cada um com o problema original.
- Pratique a leitura crítica: para cada resultado novo, separe a afirmação, a demonstração e a verificação automática.

## Além do vídeo

- A hipótese de Riemann tem 167 anos, segundo o título da reportagem do G1, e foi tratada apenas em termos gerais.
- Os detalhes da construção da ponte entre áreas da matemática citados nos documentos, além da descrição resumida.
- A relação entre a conjectura de Sunwell e a pergunta sobre a soma de E com pi, em sua forma mais detalhada.
