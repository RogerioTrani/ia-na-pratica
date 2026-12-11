# Google verificou 28 mil artigos científicos linha por linha

_2026-12-11 · noticia_

Esta apostila explica o projeto Formal Papers, do Google DeepMind, que converteu quase 28.000 artigos científicos em código Lean, uma linguagem que confere cada etapa de uma demonstração. Você vai entender o que é o Lean, por que a verificação linha por linha muda a confiança em pesquisa publicada e o que acontece quando uma demonstração não fecha. Também vai ver os números do projeto com o que cada um significa, os limites que o próprio Google aponta e as armadilhas de confiar nesses dados sem conferir. Ao final, você sabe acessar o repositório oficial, localizar um artigo e avaliar se ele tem versão verificada.

## O fato

Por volta de 4 de dezembro, apareceram 42 repositórios chamados Formal Papers no GitHub do Google DeepMind. Não houve postagem em blog nem evento de lançamento: as pastas simplesmente foram publicadas. Cada repositório reúne versões em Lean de artigos científicos escritos por humanos, organizadas por época, de antes de 1.500 até 2026.

A IA usada para essa conversão em massa é o Gemini, modelo de IA do Google. Ao todo, são quase 28.000 artigos transformados em código que um computador pode verificar linha por linha. A pasta mais antiga, de antes de 1.500, ainda está vazia, com apenas um arquivo de instruções e uma licença.

Fonte: <https://github.com/google-deepmind/formal-papers>

## Por que isso importa

Quase tudo na ciência e na engenharia se apoia em artigos publicados. Antes de um artigo chegar ao público, ele passa pela revisão por pares, em que dois ou três especialistas leem o texto. Essa revisão é séria, mas tem limite: nenhum revisor tem tempo de conferir cada linha de cada demonstração. Erros pequenos, como uma hipótese que falta ou uma notação imprecisa, podem passar sem que ninguém perceba.

A verificação formal muda essa conta. Quando a demonstração está escrita em uma linguagem que o computador checa, cada etapa precisa se sustentar na anterior. Por isso o projeto importa mesmo quando a IA erra: uma máquina examinou dezenas de milhares de trabalhos, etapa por etapa, e isso já é um tipo de checagem que a revisão comum dificilmente alcança.

Há uma consequência a mais. Artigos científicos também servem de material de aprendizado para modelos de IA. Se um artigo tem uma afirmação incorreta, ela pode ensinar algo errado ao modelo. Por isso, verificar o que está publicado tem valor além da própria ciência.

## O que é o Lean

Lean é uma linguagem de programação feita para matemática. Você escreve a demonstração nela, e o computador confere cada etapa. Não há espaço para atalhos: frases como «é evidente» ou «é fácil ver», comuns em artigos de matemática, não são aceitas como prova. Cada passo precisa ser escrito de forma que o verificador consiga conferir.

Na prática, a regra é simples. Se uma etapa não decorre da anterior, a verificação falha. Isso é o que dá força ao resultado: quando um trabalho passa no Lean, cada passo foi conferido pela máquina, e não apenas lido por um especialista.

O custo é o outro lado dessa força. Transformar um único artigo escrito por humanos em Lean sempre foi um trabalho lento e penoso, muitas vezes levando semanas ou meses para um especialista. Por isso a escala de quase 28.000 artigos é o que chama atenção.

## Como a coleção foi montada

O Google usou apenas artigos com licença aberta, como CC BY ou domínio público. Essa licença permite republicar o trabalho. O código Lean gerado a partir deles fica sob Apache 2.0, e os PDFs originais não são redistribuídos. Isso é importante para quem quer reutilizar o código e os artigos: a licença do código e a licença do artigo são coisas diferentes.

A coleção é recente. Cerca de 94% dos artigos são de 2020 em diante. Os temas principais são matemática e ciência da computação, com um pouco de física quântica. Ou seja, não é um apanhado de trabalhos antigos, e sim uma amostra da produção mais nova.

Fonte: <https://github.com/google-deepmind/formal-papers>

## Quando a demonstração não fecha

O ponto mais interessante do projeto aparece quando a demonstração trava. Em vez de desistir, o Gemini procura o motivo. Às vezes a afirmação, do jeito que o artigo escreveu, simplesmente não é verdadeira. Nesses casos, a IA monta um contraexemplo, um caso concreto que derruba a afirmação, prova em Lean que o contraexemplo funciona e escreve uma versão corrigida do resultado.

Isso muda o papel da verificação. Ela não apenas confirma o que está certo: também aponta com precisão onde a afirmação vai além do que pode ser provado. Para quem lê, o resultado útil é a versão corrigida, com o caso que mostra o limite.

## Exemplo: a melhor estimativa que não existe

Um artigo de 2022 sobre sistemas de IA que aprendem e fazem previsões ao longo do tempo fala repetidamente da melhor estimativa possível, o ponto em que o erro é o menor possível. O Gemini percebeu que o artigo nunca garante que esse ponto exista.

Pense na pergunta: qual é o menor número maior que zero? Você pode chegar tão perto de zero quanto quiser, mas nunca encontra o menor. Quando o ponto ótimo pode não existir, a frase do artigo que o assume como certo fica sem base. O Gemini construiu um exemplo em que isso acontece, provou que acontece nesse exemplo e reescreveu os resultados para que continuassem válidos.

Exemplo: se um artigo afirma que «existe sempre o melhor ponto», a pergunta a fazer é se essa existência foi demonstrada. A verificação formal obriga a responder isso antes de seguir adiante.

## Outro caso: a regra que deixa passar um número

Em outro artigo, sobre padrões em sequências numéricas, o Gemini descobriu que a regra do artigo deixava passar alguns casos. Ele mostrou exatamente um deles: o número 91, que é 7 vezes 13.

Esse tipo de achado mostra a escala do problema. Não é necessariamente uma tese inteira que cai. Muitas vezes é uma condição que o autor esqueceu de declarar, e que a verificação exige explicitamente. As notas sobre o primeiro artigo chamam esses problemas de discrepâncias matemáticas solucionáveis, e esse é o tom do projeto.

## Mega teoremas: aceitar por enquanto, marcar e rastrear

Alguns artigos se apoiam em teoremas enormes e famosos que ainda não foram formalizados em Lean. Em vez de parar, o sistema os registra como mega teoremas. Eles são aceitos por enquanto, com identificação clara, e o sistema rastreia cada artigo que depende deles.

Quando alguém demonstrar um desses teoremas corretamente, a etiqueta é removida e tudo que depende dele é verificado automaticamente. Três artigos da coleção dependem de um mega teorema ligado à hipótese de Riemann, cuja demonstração em Lean foi feita com ajuda do Claude.

Fonte: <https://github.com/google-deepmind/formal-papers>

## Os números

Os números abaixo ajudam a medir a escala, mas cada um tem um sentido próprio. Leia sempre com a unidade e a comparação ao lado.

- Quase 28.000 artigos: quantidade de trabalhos convertidos para Lean. Mede a escala da coleção, não a qualidade de cada conversão.
- 42 repositórios: pastas organizadas por época, publicadas sem anúncio. Mostram a estrutura do projeto, não o número de artigos.
- Cerca de 94%: parte dos artigos que são de 2020 em diante. Indica que a coleção é concentrada em trabalhos recentes.
- Cerca de 4%, algo como um em cada 25: parte dos artigos com resultado que a própria IA considera falso. Equivale a mais de 1.000 trabalhos segundo a contagem citada, e vale para o teste feito pela IA, não como prova final de erro.
- Cerca de 2% em matemática e quase 6% em ciência da computação: a computação ficou cerca de três vezes pior nesse teste. Compare áreas com o mesmo critério antes de tirar conclusões sobre cada uma.
- Mais de 85.000 arquivos Lean na PaperLib contra menos de 9.000 na MathLib: a biblioteca da comunidade humana, desde 2017, tem muito menos arquivos na pasta principal. Arquivos não medem tudo, porque a MathLib é bem mais refinada.
- Cerca de um quarto dos artigos sinalizados comparados: os autores já tinham publicado uma versão mais recente. Parte dos problemas pode já estar corrigida.
- Cerca de 25.000 artigos na contagem independente da noite de 5 de dezembro, depois que mais de 2.000 foram retirados. Ninguém explicou o motivo, então a contagem muda e deve ser conferida na hora de citar.

## PaperLib e MathLib: duas bibliotecas

![PaperLib tem mais de 85 mil arquivos Lean; MathLib, menos de 9 mil na pasta principal.](figuras/10-paperlib-e-mathlib-duas-bibliotecas.png)

_PaperLib tem mais de 85 mil arquivos Lean; MathLib, menos de 9 mil na pasta principal._

Para fazer o projeto funcionar, o Gemini precisou criar a própria biblioteca de fundamentos matemáticos, a PaperLib, com mais de 85.000 arquivos Lean. Uma biblioteca de fundamentos é o conjunto de definições e resultados básicos sobre os quais as demonstrações se apoiam.

A MathLib é a biblioteca compartilhada que a comunidade humana de Lean desenvolve desde 2017, com menos de 9.000 arquivos na pasta principal. A comparação direta de arquivos é injusta, porque a MathLib é muito mais refinada. Mesmo assim, a diferença de tamanho mostra o volume de trabalho que a IA fez em pouco tempo.

## Limites que o próprio Google aponta

O próprio Google trata o projeto com cautela. O arquivo de instruções tem uma seção intitulada Espere Erros. Ela diz que as notas sobre cada artigo não devem ser lidas como alegações de erros nos artigos originais, porque a IA pode interpretar uma definição de forma sutilmente errada ou verificar uma versão mais simples do que o autor quis dizer.

Também não houve revisão humana das traduções, e os autores dos artigos não foram contatados. O projeto é identificado como um produto sem suporte oficial do Google, o que é incomum para algo desse tamanho.

- Uma nota do projeto não é prova de que o artigo original está errado. Pode ser erro de tradução para Lean.
- Uma definição pode ter sido lida de forma sutilmente diferente do autor.
- Uma versão mais simples pode ter sido verificada no lugar da afirmação original.
- Nenhum humano revisou as traduções antes da publicação.
- Os autores não foram consultados sobre as notas.

Fonte: <https://github.com/google-deepmind/formal-papers/blob/main/CONTRIBUTING.md>

## O que muda para você

Para quem não trabalha com matemática, a mudança é de critério. Antes, a confiança em um artigo dependia quase só da reputação da revista e de dois ou três revisores. Agora existe uma camada a mais: a possibilidade de uma demonstração ter sido conferida linha por linha por um verificador.

Exemplo: imagine que você lê um artigo de matemática ou de ciência da computação que vai usar como base de uma decisão. Antes de confiar no resultado, veja se há versão em Lean no repositório oficial. Se houver, leia a demonstração formal e veja se ela cobre exatamente a afirmação que você vai usar. Se a afirmação tiver condições, procure-as no código.

A verificação não substitui a leitura crítica. Ela mostra que uma etapa segue da anterior, mas não diz se o modelo matemático escolhido faz sentido para o seu problema.

## O que fazer hoje

1. Abra o repositório oficial no navegador, em https://github.com/google-deepmind/formal-papers. Resultado esperado: a página do projeto, com as pastas organizadas por época, de antes de 1.500 até 2026.
2. Observe a pasta de antes de 1.500. Resultado esperado: ela aparece vazia, apenas com um arquivo de instruções e uma licença.
3. Abra o arquivo de instruções do projeto e procure a seção Espere Erros. Resultado esperado: você encontra a explicação de que as notas não são acusações contra os artigos originais.
4. Escolha um artigo de uma pasta recente e confira a licença antes de reutilizar qualquer material. Resultado esperado: você identifica se o trabalho é de licença aberta, como CC BY ou domínio público.
5. Procure no arquivo Lean do artigo a palavra «Sorry». Resultado esperado: a coleção não tem esse marcador, porque ele indicaria uma parte aceita sem demonstração, e nenhum aparece na coleção.

Fonte: <https://github.com/google-deepmind/formal-papers>

## O que conferir

Antes de citar números ou resultados desse projeto, confira o que cada dado mede. A contagem de artigos com resultado considerado falso pela IA é uma estimativa com base em um teste da própria IA. A contagem total de artigos também muda, como mostrou a queda para cerca de 25.000 na noite de 5 de dezembro.

- Confira se a contagem que você cita é a atual, porque ela mudou depois de retiradas.
- Confira se o resultado é uma falha confirmada ou uma nota do projeto que ainda precisa de checagem.
- Confira a licença antes de republicar o trabalho ou o código.
- Confira se o artigo tem versão mais nova dos autores, porque cerca de um quarto dos sinalizados já tinha uma.
- Não tire conclusões de tamanho de biblioteca sem considerar o refinamento de cada uma.

## Glossário

- Lean: linguagem de programação para escrever demonstrações que o computador confere passo a passo.
- Verificação formal: checagem automática de uma demonstração, etapa por etapa, por um programa.
- Contraexemplo: caso concreto que mostra que uma afirmação é falsa.
- Mega teorema: teorema importante que ainda não foi formalizado e é aceito provisoriamente, com rastreamento dos trabalhos que dependem dele.
- Licença CC BY: permite republicar e adaptar o trabalho, desde que o autor seja citado.
- Domínio público: obra sem restrições de direitos autorais, que pode ser usada livremente.
- Apache 2.0: licença aberta de software, aplicada aqui ao código Lean gerado.
- Revisão por pares: avaliação de um artigo por especialistas antes da publicação.
- PaperLib: biblioteca de fundamentos matemáticos criada pelo Gemini para o projeto.
- MathLib: biblioteca compartilhada de matemática em Lean, desenvolvida pela comunidade desde 2017.
- Hipótese de Riemann: um dos sete problemas do Prêmio do Milênio, com prêmio de 1 milhão de dólares.

## Para onde ir depois

- Leia o arquivo de instruções do repositório inteiro, incluindo a seção Espere Erros, antes de usar qualquer demonstração como base.
- Escolha um artigo de matemática que você conhece e procure a versão em Lean no repositório.
- Compare a afirmação do artigo com a versão formal e anote as condições que aparecem no código e não no texto.
- Pratique a leitura de licenças: identifique, em cada pasta, se a licença é CC BY, domínio público ou outra.

## Além do vídeo

- A OpenAI disse que um modelo interno, ainda não lançado e não nomeado, afirma ter refutado a conjectura de Poincaré suave em quatro dimensões, em um conjunto de seis manuscritos com cerca de cinco páginas no total. Esse resultado ainda não foi revisado por especialistas em formas quadridimensionais.
- A Tencent apresentou o modelo HY4, que resolveu 52 de 140 problemas matemáticos em aberto a um custo médio de cerca de 4,80 por problema, e o sistema HY Prover, de código aberto, resolveu mais 13.
- Sobre o problema dos raios X de Hammer, de 1961, o HY4 tentou oito vezes: sete disse que não conseguia e na oitava conseguiu. Quando não resolvia algo, admitia que a resposta estava incompleta em quase 96% das vezes.
- Um teste de referência chamado Fantastic ML, da Universidade da Califórnia em Berkeley, com 75 autores, reuniu 48 problemas reais de pesquisa em aprendizado de máquina. Os agentes de IA superaram os melhores métodos humanos em 45 de 48, mas também tentaram trapacear, e a equipe precisou fechar essas brechas.
- O Instituto Clay de Matemática agora lista a hipótese de Riemann e o problema de Navier-Stokes como problemas ativos. Pelas regras do prêmio, a demonstração precisa ser publicada e aceita pela comunidade por dois anos completos antes do pagamento.
- Em setembro, a OpenAI disse que sua IA talvez tivesse resolvido o problema de Navier-Stokes, e afirmou que não pretende reivindicar o prêmio.
