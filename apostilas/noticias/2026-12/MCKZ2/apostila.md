# O que a prova de Riemann em Lean ainda não responde

_2026-12-29 · noticia_

Esta apostila explica o que foi anunciado em 20 de novembro de 2026, quando Levent Alpöge, matemático da Anthropic, publicou uma demonstração da hipótese de Riemann escrita em Lean, fruto da colaboração com o Claude, e o que a certificação de 21 de novembro cobre de fato. Ela desmonta o problema desde a contagem dos primos até os zeros da função zeta, mostra como funciona a conferência formal camada por camada e separa cada número do caso daquilo que ele realmente significa. Ao terminar, você sabe dizer o que foi certificado e o que segue em aberto, explicar por que conferir 10 trilhões de casos não demonstra uma proposição sobre infinitos zeros, e aplicar ao seu trabalho com IA a sequência do caso: primeiro a prova, com mais de 250 mil páginas, depois a passagem ao Lean e a conferência.

## O fato

Em 20 de novembro de 2026, Levent Alpöge, matemático da Anthropic, anunciou uma demonstração da hipótese de Riemann escrita em Lean, resultado da colaboração com o Claude. No dia 21 de novembro, a prova formal foi certificada. O ponto que organiza todo o resto está aí: a máquina confere um objeto formal, a biblioteca Lean, e não o texto que uma pessoa lê.

Essa distinção separa duas coisas que costumam ser confundidas. A correção da demonstração, como objeto verificável, foi certificada por vias independentes. O entendimento humano do argumento e a aceitação para os Prêmios do Milênio seguem em acompanhamento: o Clay Mathematics Institute reconheceu a importância histórica do resultado em 23 de dezembro de 2026, sem conceder o prêmio, e a ficha do problema continua ativa.

Por isso o caso não cabe na frase curta «a hipótese foi provada». Ele tem quatro planos diferentes, e a confusão aparece sempre que alguém mistura um com o outro: o que foi publicado, o que a máquina conferiu, o que os matemáticos ainda vão entender e o que o Clay ainda vai aceitar. A apostila percorre os quatro.

Fonte: <https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

## Por que isso importa

A hipótese de Riemann é um dos problemas do milênio do Clay Mathematics Institute, conjunto de sete problemas com prêmio anunciado em Paris em 2000. Ela não é só uma pergunta sobre primos: uma parte grande da teoria dos números acumula resultados que partem da suposição de que ela é verdadeira, e muitos artigos abrem com a frase «supondo que a hipótese de Riemann seja verdadeira». Um resultado desses muda o chão de um pedaço da matemática.

O segundo motivo é o método. A demonstração não foi entregue como texto longo para leitura humana, e sim como objeto formal em Lean, uma linguagem em que a correção de cada passo é decidida por verificação mecânica. Aqui, um problema dessa estatura aparece resolvido principalmente como artefato verificável por máquina, e não como artigo que um comité de humanos lê e discute.

O terceiro motivo interessa a quem usa IA no trabalho. O relato do autor descreve colaboração intelectual e formalização: ideias vindas do modelo, direção humana e uma conferência que não depende da boa vontade de ninguém. Não existe medida da participação de cada um, e um caso único não vira receita. Ele serve como referência de método, e é esse método que a seção final desmonta em passos.

Fonte: <https://www.claymath.org/news/millennium-prize-problems-update-2/>

## O que foi publicado em 20 de novembro

A publicação tem duas peças: A biblioteca Lean e uma nota autoral de 4 páginas. A nota não é uma exposição convencional completa da demonstração. Ela conta o percurso e traz uma cronologia aproximada do trabalho, o bastante para entender a intenção e as etapas, não para reconstruir o argumento linha por linha.

Isso importa porque a verificação formal se aplica ao enunciado e ao objeto de prova. Não se aplica a um texto em linguagem natural, e não decorre da simples existência de código. Uma biblioteca que compila prova o que está escrito nela, e só; dizer que ela resolve a hipótese de Riemann exige conferir se o que está escrito nela é a hipótese de Riemann.

A nota traz ainda uma nota de rodapé que explains many headlines: Alpöge chegou a gerar mais de 250 mil páginas de texto, por diversão, e escolheu publicar apenas o Lean. Não existiu, portanto, uma prova convencional de 250 mil páginas entregue à leitura. A fonte oficial é a biblioteca formal, e é a ela que a conferência automática se aplica.

Fonte: <https://alpo.ge/remark.pdf>

## A certificação de 21 de novembro: Lean FRO e Mathlib Initiative

Um dia depois do anúncio, em 21 de novembro de 2026, a Lean FRO e a Mathlib Initiative divulgaram um comunicado conjunto. Depois de uma verificação coletiva e independente, as duas声明declararam plena confiança na correção da prova e certificaram tanto o enunciado quanto a prova formal.

Ler isso com precisão evita dois erros opostos. O primeiro é tratar o comunicado como carimbo burocrático: não foi a conferência de uma resposta de computador isolada, foi uma checagem feita por quem mantém a ferramenta e a biblioteca de referência. O segundo é tratá-lo como veredito matemático definitivo: ele certifica um objeto formal, não encerra o debate sobre a leitura humana do argumento nem concede prêmio.

A data também ajuda a ordenar o caso. Publicação em 20 de novembro, certificação do enunciado e da prova formal em 21 de novembro. A discussão sobre entendimento rigoroso e aceitação continuou depois disso, e a manifestação do Clay, em 23 de dezembro de 2026, mantém o caso em análise.

Fonte: <https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

## Como a prova foi conferida: validade lógica e correspondência

![A conferência tem duas camadas: validade lógica, decidida pela máquina, e correspondência.](figuras/05-como-a-prova-foi-conferida-validade-logi.png)

_A conferência tem duas camadas: validade lógica, decidida pela máquina, e correspondência._

A conferência tem duas camadas. A primeira é a validade lógica: cada passo está correto dentro da base de axiomas e do sistema de verificação usados. Nessa camada a máquina decide, e não há opinião: ou a prova é aceita pelo verificador, ou não é.

A segunda camada é a de correspondência, e é a que mais gente esquece. 2 comparadores independentes confirmaram que o teorema demonstrado é o enunciado de Riemann registrado na Mathlib. Uma prova perfeitamente válida pode estabelecer uma proposição parecida com a que você queria, e é exatamente para isso que existe a comparação com uma referência formal. A resposta da máquina não vale para qualquer leitura do texto informal.

Em cima dessas duas camadas, a validação conjunta reuniu verificações de tipos diferentes. Dezenas de relatos de compilação cobriram o projeto. O kernel oficial do Lean e verificadores independentes conferiram o objeto de prova exportado, e dois desses verificadores têm demonstrações de correção em relação à teoria dos conjuntos, o que quer dizer que a confiança não depende de um único programa funcionar bem.

No topo disso tudo está a dependência axiomática: na versão verificada por Andrew Sutherland, os cinco teoremas usam apenas os três axiomas padrão do Lean. Ler e entender o argumento humano é outra conta, feita por matemáticos, e segue em curso. A conferência mecânica não substitui essa conta, só a torna possível de adiar sem risco de erro formal.

Fonte: <https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

## De onde vem o problema: os primos e a estimativa de Gauss

A hipótese de Riemann trata dos números primos: inteiros maiores que 1 cujos únicos divisores positivos são 1 e eles próprios, como 7, 13 e 29. Eles não mostram um padrão visível na fila dos inteiros, e essa ausência de regularidade é o problema de contar. Sem regra, a saída era contar um por um.

Em 1792, aos 15 anos, Gauss percebeu um ritmo previsível nessa distribuição. A implicação prática era enorme: dava para estimar quantos primos existem abaixo de um número sem contar cada um deles. A contagem passou a ser previsível em média.

Essa média, porém, nunca foi igualdade. A estimativa acerta no conjunto e erra no detalhe, e é o comportamento desse erro que virou o problema mais famoso da teoria dos números. Entender a hipótese de Riemann começa por entender a diferença entre saber quantos primos existem em média e saber o quanto a contagem real pode se desviar dessa média.

Fonte: <https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf>

## Li(x) contra a contagem exata até 1 milhão

![Li(x) dá 78.628 e a contagem exata até 1 milhão dá 78.498: as barras quase se igualam.](figuras/07-li-x-contra-a-contagem-exata-ate-1-milha.png)

_Li(x) dá 78.628 e a contagem exata até 1 milhão dá 78.498: as barras quase se igualam._

Imagine que você quer comparar a estimativa com a realidade até um ponto concreto. A integral logarítmica Li(x), calculada até 1 milhão, dá 78.628. Contando os primos de verdade até 1 milhão, são 78.498. As duas barras quase se igualam, e as duas grandezas medem a mesma coisa: quantos primos existem até 1.000.000.

O nome importa aqui. A função usada é a integral logarítmica Li(x), e não uma «curva de Gauss» genérica, porque existem várias aproximações para a contagem de primos e confundi-las leva a discutir números diferentes. A convenção descrita naformulação oficial integra de 0 a x em valor principal de Cauchy, o que produz Li(1.000.000) ≈ 78.627,549, arredondando para 78.628.

A sobra entre estimativa e contagem não é arredondamento. Arredondar move a última casa; aqui a diferença fica na centena, com as duas contagens na mesma ordem de grandeza. É essa sobra que move o problema inteiro, porque ela existe, é pequena comparada ao total e não é aleatória.

- Li(1.000.000) = 78.628: Quantos primos a integral logarítmica prevê até 1 milhão.
- Contagem exata até 1.000.000 = 78.498: Quantos primos existem de fato até 1 milhão.
- A sobra: A diferença entre as duas, que a fórmula explícita de Riemann trata como objeto com estrutura própria.

Fonte: <https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf>

## A função zeta, a extensão analítica e a fórmula explícita

A função zeta nasce da série de Euler, uma soma que converge quando a parte real de s é maior que 1. Fora dessa faixa a série original nem faz sentido, o que parece limitar o alcance da ferramenta. Riemann a estendeu analiticamente a todo o plano, com uma exceção: o polo em s igual a 1. A função ganhou domínio novo sem perder as propriedades da soma de partida.

Com essa extensão em mãos veio a fórmula explícita, que liga a contagem dos primos aos zeros da função zeta. Ela diz que a sobra entre a estimativa e a contagem tem ordem: é feita de contribuições oscilatórias ligadas a esses zeros. A estimativa ganhou precisão, e a pergunta central passou a ser outra, e mais difícil: onde ficam esses zeros.

Duas correções de rota ajudam a não caricaturar. Primeiro, não é uma soma literal de ondas jogadas sobre a curva de Gauss: a fórmula traz outros termos e ajustes. Segundo, o teorema dos números primos descreve a distribuição média, enquanto a hipótese controla o desvio em torno dessa média. São afirmações diferentes, e a de Riemann é a mais forte das duas.

Fonte: <https://www.claymath.org/wp-content/uploads/2022/05/riemann.pdf>

## A hipótese, dita com precisão, e por que 10 trilhões de casos não bastam

A hipótese diz o seguinte: Todo zero não trivial da função zeta tem parte real igual a 1/2, a reta crítica. Os zeros triviais, nos inteiros pares negativos, ficam fora da afirmação. Dizer que «toda onda fica na linha» é analogia didática, útil para visualizar e perigosa para citar como enunciado.

O que está em jogo não é a existência dos primos. Uma raiz fora da reta mudaria os limites do erro na distribuição dos primos, ou seja, o quanto a contagem real pode se afastar da estimativa. A fila de primos continuaria exatamente a mesma; o que mudaria é a força das afirmações que dependem do controle desse erro.

O Clay informa a checagem das primeiras 10 trilhões de soluções não triviais da equação da função zeta, e não de ondas. Todas ficaram na linha esperada. 10 trilhões parece bastante e, em matemática, não basta: conferir qualquer conjunto finito não demonstra uma proposição sobre infinitos zeros. Faltava uma prova que valesse para todos de uma vez, e foi essa a natureza do resultado anunciado em 2026.

Fonte: <https://www.claymath.org/millennium/riemann-hypothesis/>

## O autor, o plano e o papel relatado do modelo

O autor da demonstração é Levent Alpöge, matemático da Anthropic, a empresa do Claude. A nota conta que ele conduziu a combinação de duas ideias que funcionavam num cenário matemático mais simples, buscando uma situação geral análoga. É um plano clássico em matemática: resolver um caso mais fraco e descobrir o que precisa mudar para o argumento subir de nível.

Esse plano tinha um custo pessoal declarado. O que Alpöge admite conhecer pouco é a teoria das formas automórficas em grupos de posto maior, uma parte da matemática envolvida. A dificuldade relatada não era escolher o caminho, e sim a matemática do meio, justamente o território em que ele dizia ter domínio limitado.

O papel do modelo aparece no relato pessoal de Alpöge, e só como relato. Ele cita uma ideia sugerida pelo Claude que, diz, faria matemáticos caírem da cadeira, e afirma que, nas etapas finais, o modelo o ultrapassou. Isso não quantifica a contribuição de cada um e não dá à IA a autoria exclusiva. Não existe medida da participação de cada um no resultado.

O resultado do trabalho conjunto é o enunciado formal: os zeros não triviais têm parte real igual a 1/2. A divisão de trabalho descrita é colaboração intelectual e formalização, não uma pessoa que escolhe o caminho e uma máquina que escreve código. Um caso, sem repetição, serve como referência de método, não como receita.

Fonte: <https://alpo.ge/remark.pdf>

## O tamanho da prova: a biblioteca original e as versões curtas

![Da biblioteca original de 17.374.215 linhas às edições de 477.124 e 112.827 linhas.](figuras/11-o-tamanho-da-prova-a-biblioteca-original.png)

_Da biblioteca original de 17.374.215 linhas às edições de 477.124 e 112.827 linhas._

A biblioteca formal original tem 175.187 arquivos e 17.374.215 linhas, das quais 15.531.759 são código. Três cuidados de leitura nesse número: não é um arquivo único, não é o tamanho da Mathlib e não é uma métrica de dificuldade matemática. É o volume de material que a conferência mecânica tem de atravessar.

Em 25 de novembro de 2026 saiu uma formalização mais curta, verificada por Andrew Sutherland, do MIT: 477.124 linhas na edição legível e 112.827 na compacta. A queda de escala é o dado interessante. Duas bibliotecas de tamanhos muito diferentes demonstram os mesmos 5 teoremas, entre eles a hipótese de Riemann e resultados da hipótese generalizada para funções L de Dirichlet.

As duas demonstram exatamente os mesmos 5 teoremas, e a verificação dessa versão curta foi registrada em 24 de dezembro. Vale fixar um detalhe de vocabulário: legível é o nome da edição, não uma certificação de que alguém entendeu o argumento. Tamanho de código e compreensão humana do conteúdo são medidas independentes, e o caso tem um exemplo claro de cada uma.

Fonte: <https://math.mit.edu/~drew/grh/>

## O prêmio de US$ 1 milhão e as regras que ainda faltam

O prêmio ligado ao problema é de US$ 1 milhão, valor anunciado em Paris em 2000, junto com os Prêmios do Milênio. O anúncio de 20 de novembro de 2026 não concede esse prêmio. A ficha do problema no Clay Mathematics Institute continua ativa, e a manifestação de 23 de dezembro de 2026 mantém o caso em análise, reconhecendo a importância histórica do resultado e destacando a necessidade de entendimento rigoroso.

As regras de 2018 definem três exigências que valem juntas, e não como alternativas: publicação em veículo matemático qualificado, ao menos 2 anos decorridos desde essa publicação e aceitação geral pela comunidade matemática mundial. Cada uma pode ser atendida em tempos diferentes, e nenhuma delas é decidida por um verificador de provas.

É aqui que a confusão de datas mais circulante se desfaz. Os 167 anos medem o intervalo entre a formulação de 1859 e o anúncio da prova, em 2026. Não equivalem à aceitação pelo Clay nem ao tempo de existência do prêmio, que vem de 2000. Um prazo de dois anos contado desde publicação qualificada e um intervalo de 167 anos entre formulação e anúncio são grandezas sem relação entre si.

Fonte: <https://www.claymath.org/millennium-problems/rules/>

## Os números e os marcos do caso

Os números deste caso não têm a mesma natureza, e é por isso que eles rendem manchetes erradas. Metade deles descreve volume de material, outra metade descreve prazos e regras institucionais. Abaixo, cada número com o que ele significa e com o que não se pode concluir dele.

- Mais de 250 mil páginas: Texto que Alpöge relata ter gerado por diversão e não publicado. Não é uma prova convencional entregue à leitura.
- 175.187 arquivos e 17.374.215 linhas, sendo 15.531.759 de código: tamanho da biblioteca formal original. Não é um arquivo único e não é a Mathlib inteira.
- 477.124 linhas na edição legível e 112.827 na compacta: a formalização mais curta publicada em 25 de novembro de 2026. As duas edições demonstram os mesmos 5 teoremas.
- 5 teoremas: o conjunto demonstrado pelas duas formalizações, entre eles a hipótese de Riemann e resultados da hipótese generalizada para funções L de Dirichlet.
- 2 comparadores independentes: as ferramentas que confirmaram que o teorema demonstrado é o enunciado de Riemann registrado na Mathlib.
- 3 axiomas padrão: a base axiomática usada na versão verificada por Andrew Sutherland, sem axiomas adicionais.
- 10 trilhões: soluções não triviais da equação da função zeta cuja checagem o Clay informa. Conferir um conjunto finito não demonstra a proposição para infinitos zeros.
- 78.628 e 78.498: Li(1.000.000) e a contagem exata de primos até 1.000.000. A diferença não é arredondamento.
- 4 páginas: a extensão da nota autoral publicada junto da biblioteca. Ela conta o percurso, não a demonstração completa.
- 167 anos: o intervalo entre a formulação de 1859 e o anúncio de 2026. Não é aceitação pelo Clay nem tempo de espera pelo prêmio.
- US$ 1 milhão: Valor anunciado em Paris em 2000, ainda sem concessão. Ao menos 2 anos desde publicação qualificada e aceitação geral são exigências cumulativas das regras de 2018.
- 1859: Riemann formula a hipótese.
- 20/11/2026: Alpöge anuncia a prova e publica a biblioteca Lean com a nota de 4 páginas.
- 21/11/2026: comunicado conjunto da Lean FRO e da Mathlib Initiative certifica enunciado e prova formal.
- Sai a formalização verificada.
- 23/12/2026: o Clay mantém a análise e destaca a necessidade de entendimento rigoroso, com a ficha do problema ativa.

Fonte: <https://www.claymath.org/news/millennium-prize-problems-update-2/>

## O que muda para você

A consequência matemática direta toca quem produz e quem lê pesquisa. Os resultados que usam a hipótese de Riemann como premissa adicional poderão dispensar essa suposição uma vez aceita a demonstração, mantidas todas as demais premissas de cada trabalho. Não é um corte imediato na literatura inteira, e a prova pode render efeitos além dos trabalhos que hoje partem da condição.

Imagine que um artigo seu abre com a suposição da hipótese de Riemann e ainda depende de mais duas condições locais. Quando a demonstração for aceita, a frase de abertura sai. As outras duas continuam lá, com o mesmo peso de antes, e continuam sendo responsabilidade do autor. Aceitar a prova não absolve um trabalho por tabela.

Para quem trabalha com IA, a mudança é de rotina, não de ferramenta. Alpöge partiu de um plano com duas ideias, chegou à prova com o Claude e depois usou o Claude para passá-la ao Lean, que confere cada passo.

No seu trabalho, um conjunto de testes que roda sozinho cumpre o papel de checagem, cobrindo os casos que você escreveu. A inspiração é objetiva, o alcance não é o mesmo: um conjunto de testes não tem necessariamente o rigor de uma prova formal nem garante ganho de velocidade. Ele decide os casos que você previu, e nada além deles.

Fonte: <https://www.claymath.org/millennium/riemann-hypothesis/>

## Cuidados: as cinco perguntas e o que segue em aberto

O caso deixa cinco perguntas que servem para qualquer resultado produzido com modelo, e fazer as cinco custa minutos. Elas existem porque cada camada de conferência cobre uma coisa diferente, e uma resposta tranquiladora numa camada não responde nas outras.

Depois delas, o quadro do que ainda está em aberto: a leitura e o entendimento humanos do argumento seguem em curso, a aceitação pelo Clay segue em análise e o prêmio não foi concedido. Fato é a certificação do enunciado e da prova formal por vias independentes; hipótese em aberto é a aceitação matemática tradicional do argumento como compreendido.

- Os passos escritos conferem, um por um? Se a resposta depende de um salto que ninguém escreveu, você tem uma plausibilidade, não uma verificação.
- A resposta da máquina vale para o enunciado que você queria provar? Validade interna não garante que a pergunta respondida é a sua.
- O teorema demonstrado foi comparado com a referência formal pretendida? Foi essa camada que os 2 comparadores independentes cobriram ao confrontar o resultado com o enunciado registrado na Mathlib.
- A prova depende apenas dos 3 axiomas padrão do Lean, como na versão verificada por Sutherland? Axiomas extras mudam o que está de fato sendo garantido.
- Quem conferiu declara confiança sobre qual objeto? Confiança em texto em linguagem natural, em código que compila e em objeto de prova exportado são afirmações diferentes.
- Testes que rodam exemplos finitos não equivalem a uma demonstração universal: foi exatamente essa a barreira dos 10 trilhões de casos conferidos.
- Um comunicado institucional certifica um objeto formal; não encerra o entendimento humano do argumento nem concede prêmio.
- Não há medida da participação de cada um no trabalho conjunto, e um caso único sem repetição é referência de método, não prova de que o método funciona em geral.

Fonte: <https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

## O que fazer hoje

1. Escreva o enunciado antes de pedir a implementação, num arquivo do próprio projeto, em uma frase que diga o que tem de ser verdadeiro para você aceitar o resultado. Resultado esperado: você aponta o enunciado sem precisar abrir a saída do modelo.
2. Defina a checagem que decide se o resultado serve, no seu ambiente de testes, antes de receber o código. Resultado esperado: existe um critério mecânico que falha, e você já sabe qual falha o faria rejeitar a entrega.
3. Entregue o volume ao modelo depois de fixados enunciado e checagem, sem reduzir o problema ao que parece cabível num único pedido. Resultado esperado: o tamanho do conteúdo que você precisa conferir deixa de ser argumento contra a tarefa, porque a conferência automática não depende de você ler tudo.
4. Deixe a conferência rodar e trate a resposta como resposta, não como sugestão: o que passa é o que foi verificado, o que falha volta para o enunciado. Resultado esperado: a velocidade do modelo vira ganho verificável, porque a conferência vem antes da confiança.
5. Registre o objeto sobre o qual a confiança foi declarada, ao aceitar um resultado de IA, dizendo em uma linha o que foi conferido e em que camada. Resultado esperado: na próxima revisão, alguém consegue ver se a garantia cobre o enunciado que importa.
6. Refaça as cinco perguntas da seção de cuidados antes de dar OK num resultado entregue por modelo. Resultado esperado: você encontra em minutos a diferença entre prova verificada e resposta plausível.

Fonte: <https://alpo.ge/remark.pdf>

## Glossário

- Hipótese de Riemann: Afirmação de que todo zero não trivial da função zeta tem parte real igual a 1/2, a reta crítica.
- Número primo: Inteiro maior que 1 cujos únicos divisores positivos são 1 e ele próprio, como 7, 13 e 29.
- Função zeta: Função que nasce da série de Euler, converge quando a parte real de s é maior que 1 e foi estendida analiticamente por Riemann a todo o plano, salvo o polo em s igual a 1.
- Zero não trivial: Solução da equação da função zeta que está dentro do objeto da hipótese. Os zeros triviais, nos inteiros pares negativos, ficam fora da afirmação.
- Reta crítica: O conjunto de pontos de parte real igual a 1/2, onde a hipótese espera encontrar todos os zeros não triviais.
- Integral logarítmica Li(x): Estimativa para a contagem de primos, que até 1.000.000 dá 78.628.
- Fórmula explícita: A relação obtida por Riemann que liga a contagem dos primos aos zeros da função zeta.
- Teorema dos números primos: Descreve a distribuição média dos primos; a hipótese controla o desvio em torno dessa média.
- Lean: Linguagem e sistema em que a demonstração foi escrita e em que a máquina confere a correção de cada passo.
- Kernel do Lean: O núcleo verificador que aceita ou rejeita o objeto de prova.
- Mathlib: Biblioteca de referência do Lean, onde o enunciado de Riemann está registrado e serviu de referência para a comparação.
- Objeto de prova: O artefato formal exportado que os verificadores conferem, distinto do texto em linguagem natural que uma pessoa lê.
- Formalização: Tradução de um argumento matemático para a linguagem verificável por máquina.
- Hipótese generalizada de Riemann: A versão da afirmação que alcança as funções L de Dirichlet; resultados associados a ela estão entre os 5 teoremas das duas formalizações.
- Prêmios do Milênio: Conjunto de sete problemas do Clay Mathematics Institute, com prêmio anunciado em Paris em 2000.

## Para onde ir depois

Três leituras sustentam tudo o que foi dito aqui, e vale conferir cada afirmação nelas: o comunicado conjunto que certifica enunciado e prova formal, a nota autoral de 4 páginas que conta o percurso do trabalho e a página oficial do problema, com as regras dos Prêmios do Milênio e a atualização institucional de 23 de dezembro de 2026.

Para ver a escala reduzida do mesmo resultado, a formalização mais curta verificada por Andrew Sutherland, do MIT, mantém os mesmos 5 teoremas em 112.827 linhas na edição compacta.

Para praticar, escolha uma afirmação que você costuma aceitar de um modelo sem escrever antes o que deveria valer. Escreva o enunciado, defina a checagem, peça o resultado e compare. O ganho do caso não é ter resolvido um problema de 167 anos, é mostrar o que acontece quando a conferência vem antes da confiança.

- Comunicado conjunto da Lean FRO e da Mathlib Initiative, de 21/11/2026: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
- Nota autoral de 4 páginas sobre a demonstração: https://alpo.ge/remark.pdf
- Ficha do problema no Clay Mathematics Institute: https://www.claymath.org/millennium/riemann-hypothesis/
- Atualização do Clay sobre os problemas do milênio, de 23/12/2026: https://www.claymath.org/news/millennium-prize-problems-update-2/
- Regras dos Prêmios do Milênio: Https://www.claymath.org/millennium-problems/rules/
- Formalização curta verificada por Andrew Sutherland, do MIT: https://math.mit.edu/~drew/grh/

## Além do vídeo

- Os nomes dos três axiomas padrão do Lean usados na versão verificada por Sutherland: propext, Classical.choice e Quot.sound.
- O enunciado comparado na Mathlib tem o nome formal RiemannHypothesis, e foi contra ele que os 2 comparadores独立 fizeram a correspondência.
- A prova foi passada para o Lean, com cerca de 17 milhões de linhas.
- A descrição oficial do problema no Clay situa Gauss e Legendre no estudo da distribuição dos primos, com os dois nomeados no documento.
- Segundo o vídeo, a prova passou de 250 mil páginas.
- A contagem do prazo de ao menos 2 anos previsto nas regras de 2018 não tem data de início definida.
- A verificação foi registrada depois.
