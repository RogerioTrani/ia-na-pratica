# A IA diz ter provado que e + pi não é fração

_2026-12-22 · reportagem_

Esta apostila explica do zero o anúncio da OpenAI de sábado, 12 de dezembro de 2026: doze manuscritos abertos no GitHub, com provas escritas em Lean, alcançando a hipótese de Riemann estendida, a conjectura ABC e a conjectura de Schanuel. Você vai entender o que cada conjectura diz, por que a de Schanuel arrasta consigo a resposta sobre e mais π e por que essa resposta vem condicionada. Vai saber o que um verificador formal garante de fato, o que a conferência independente do MIT cobriu e o que ela mesma declara estar fora do alcance dela. No fim, você sai sabendo abrir o repositório, distinguir resultado com formalização em Lean de resultado ainda não formalizado e montar no seu fluxo de trabalho com IA uma checagem que quebra quando existe salto no meio.

## O contexto

Até sábado, 12 de dezembro de 2026, ninguém sabia dizer com prova na mão se a soma de e com π cabe numa fração de dois inteiros. Os dois separados já são conhecidos irracionais: nem o número de Euler nem π se escrevem como fração de inteiros, e isso está nos livros. O que nunca tinha sido provado era a soma, porque ninguém tinha um método para atacar as duas constantes juntas. A OpenAI diz ter achado essa ferramenta numa conjectura dos anos 1960 e afirma ter fechado três dossiês numa remessa só.

O que diferencia este episódio de outros anúncios de IA é a forma da entrega. O pacote veio em arquivos públicos para baixar no GitHub e veio acompanhado de código em Lean, uma linguagem de verificação formal. A discussão deixou de girar em torno de texto e passou a girar em torno de arquivo: alguém pode abrir os manuscritos, rodar as checagens e formar a própria opinião. Uma IA escreveu demonstrações que nenhum humano sabia fazer, e o pacote foi feito para a máquina ler.

Esta apostila desmonta o anúncio peça por peça. Primeiro o que cada conjectura afirma. Depois como uma delas arrasta a conclusão sobre e mais π. Em seguida como funciona a verificação formal e o que ela garante. Por fim o alcance declarado da conferência externa e o que ainda pesa antes de tratar tudo como fato consumado.

## O que a OpenAI publicou, e onde

No sábado, 12 de dezembro, a OpenAI abriu 12 manuscritos para download no repositório público da empresa no GitHub, em github.com/openai/math. GitHub é a plataforma onde times guardam e versionam código, o que importa aqui por um motivo prático: o histórico fica registrado. A entrada de 12/12/2026 no histórico do repositório registra a chegada de doze novos manuscritos.

Três nomes perseguem a matemática há gerações: a hipótese de Riemann estendida, a conjectura ABC e a conjectura de Schanuel. O título público da primeira é "The extended Riemann hypothesis for Dedekind zeta functions". Schanuel aparece em dois arquivos, "Schanuel's conjecture" e "The p-adic Schanuel conjecture", a versão p-ádica, e é dela que desce a soma de e com π. Não é resultado de rodapé: a empresa afirma ter fechado três dossiês numa remessa só.

O catálogo do repositório é bem maior que a remessa de sábado. São 752 manuscritos organizados em 380 famílias. Uma família agrupa papers relacionados, que podem incluir um resultado principal, argumentos companheiros, consequências ou provas alternativas, e cada família é classificada por disciplina matemática. Quem lê um resultado isolado sem ver a família dele ao redor lê metade do desenho.

- O repositório descreve a coleção como resultados em estágios diferentes de verificação e avisa que nem todos têm formalização em Lean acompanhando.
- Cerca de 42% dos resultados de topo têm formalização, segundo o próprio readme. Fora disso, a coleção é texto matemático, não prova conferida por máquina.
- A empresa declara que os manuscritos se entendem melhor como dado bruto de pesquisa do que como paper acadêmico acabado.
- Para quem quer conferir: Overview.pdf traz a descrição das famílias, CONTENTS.md funciona como mapa dos papers e o diretório preprints/ guarda os PDFs, os arquivos-fonte e as instruções de citação e de build de cada manuscrito.
- As atualizações do repositório ficam em history.md, o que permite reconstruir o que entrou em cada data.

Fonte: <https://github.com/openai/math>

## A conjectura de Schanuel, devagar

Conjectura é um palpite que a área inteira aceita como verdade, mas que ninguém tinha provado. A de Schanuel é uma dessas: uma afirmação sobre números, exponenciais e dependência algébrica que puxa atrás de si uma fila de consequências. A OpenAI afirma ter escrito a prova dela, e é daí que tudo o mais desce.

Uma consequência direta da conjectura de Schanuel: e e π são algebricamente independentes sobre os racionais. Traduzindo em linguagem de escola, nenhum polinômio diferente de zero, com coeficientes racionais, dá zero quando você troca as letras por e e por π. Polinômio aqui é uma expressão montada somando e multiplicando as letras por coeficientes, como X + Y − Q ou X·Y − 1. Dizer que e e π são algebricamente independentes é dizer que não existe nenhuma dessas receitas, com coeficientes fracionários, que zere no ponto (e, π).

Vale registrar o que essa frase não diz. Ela não afirma que e e π são irracionais, coisa que já se sabia cada um por si. Ela afirma algo mais forte e mais barato de usar: as duas constantes não obedecem a nenhuma equação polinomial com coeficientes racionais. E o detalhe que muda tudo é que a afirmação inteira é uma consequência da conjectura, então ela fica de pé apenas na medida em que a conjectura estiver provada.

Fonte: <https://github.com/openai/math>

## O encaixe que fecha a dúvida sobre e + π

Agora o passo que amarrou as pontas, e é um passo curto o bastante para fazer de cabeça. Supõe que e mais pi fosse uma fração, e chama essa fração de Q. Nesse caso, o polinômio X mais Y menos Q daria zero. Basta trocar X por e e Y por π: e + π − Q = 0. Só que a conjectura de Schanuel proíbe qualquer polinômio racional de zerar nesse ponto. As duas coisas não podem coexistir.

A saída é negar a suposição inicial: E mais π não é fração. Ou seja, é irracional. Guarda a estrutura do argumento, porque ela é a lição mais útil daqui. Ninguém saiu procurando direto se e + π é fração. Achou-se uma afirmação mais geral, que não fala de e + π em nenhum lugar, e da qual e + π cai como consequência. Isso era o que faltava: atacar as duas constantes juntas por cima, em vez de tentar cada uma por baixo.

A conclusão vem com trava e a trava não é detalhe de estilo: vale se a demonstração de Schanuel aguentar. A afirmação sobre e mais π é consequência condicional da conjectura, e não um resultado que a empresa tenha colocado no pacote como resultado próprio. A lógica fecha na lógica; o que ainda pesa é conferir se cada linha aguenta a leitura de um matemático.

Fonte: <https://github.com/openai/math>

## Por que a hipótese de Riemann estendida é um alvo de gerações

A hipótese de Riemann trata de onde ficam os zeros de uma função especial, a função zeta, e por esse caminho controla o quão regular é a distribuição dos números primos. É um dos maiores problemas em aberto da matemática, com mais de um século de espera: a imprensa brasileira já noticiou, em 4 de dezembro de 2026, uma demonstração da Hipótese de Riemann apresentada com apoio de inteligência artificial e do software Lean, chamando o problema de hipótese de 167 anos.

A versão estendida muda o palco sem mudar a pergunta. Em vez de uma única função zeta, entram as funções zeta de Dedekind, ligadas a estruturas algébricas mais amplas, e é exatamente isso que aparece no título do manuscrito: "The extended Riemann hypothesis for Dedekind zeta functions". É o tipo de resultado que tem consequência em cascata, porque muita coisa na teoria dos números já foi provada assumindo que ela vale.

No pacote da OpenAI, Riemann não vem sozinha. O trabalho de conferência externo citado adiante cobriu as provas em Lean da hipótese de Riemann estendida mais as de Hecke e de Artin, o que dá a dimensão do escopo: trata-se de um feixe de afirmações que se apoiam.

Fonte: <https://g1.globo.com/educacao/noticia/2026-12-04/ia-ajuda-a-provar-hipotese-de-riemann.ghtml>

## Geometria de tensores aritmética: o caminho que ninguém tinha tentado

O resultado importa, mas o caminho também é notícia. A estrada clássica para atacar Riemann é a teoria analítica dos números, o conjunto de ferramentas que estima o comportamento de funções por somas, integrais e aproximações, e o modelo não foi por ali.

Ele construiu uma ponte própria e deu a ela o nome de geometria de tensores aritmética, nome que aparece nos documentos. Depois foi buscar ideias em complexidade computacional, a área que mede quanto esforço um cálculo exige. Em termos intuitivos: em vez de tratar o problema como objeto analítico, o tratamento empacota informação em estruturas tensoriais e explora o que a dificuldade computacional de certas operações diz sobre os números.

Por que isso interessa fora da matemática pura? Porque significa que a IA não repetiu a receita humana: montou outra cozinha. Um sistema que percorre caminhos que nenhum humano tentou muda o trabalho de quem usa IA em tarefas de raciocínio. A aposta racional deixa de ser pedir a resposta e passa a ser pedir candidatos a caminho, com verificação depois.

Um ajuste honesto de escopo: A descrição desse caminho é o que consta nos arquivos e no relato do anúncio. Isso não quer dizer que o método seja melhor que os humanos, nem que sirva para outros problemas fora desses dossiês.

Fonte: <https://github.com/openai/math>

## A matemática que não parece humana

A parte mais estranha não veio do comunicado da empresa. Veio de quem abriu os arquivos e tentou seguir o raciocínio. O matemático Abhishek Saha leu a prova de Riemann e diz que ela quase não lembra a matemática feita por gente. Ele comparou o texto a um sonho psicodélico criado por uma IA sobre-humana.

Vale separar as duas camadas dessa reação. A primeira é legibilidade: texto longo, com objetos incomuns e encadeamento diferente do padrão da área, que cansa e desperta estranhamento. A segunda é correção: se cada passo se sustenta, o texto ser esquisito não o torna falso. Estranheza é reação de leitor, não medida de erro.

Para quem trabalha com IA, o recorte é diretamente aplicável. Um modelo pode entregar um caminho válido que você não reconhece, e a sua primeira impressão sobre ele é um péssimo tribunal. A pergunta útil não é "isso parece algo que a gente escreveria?", e sim "isso passa numa checagem que eu não travei?".

Fonte: <https://github.com/openai/math>

## Lean: o fiscal que não aceita salto lógico

A peça que sustenta o anúncio é outra: O trabalho chegou acompanhado de código em Lean. O Lean é uma linguagem de verificação formal, um juiz implacável. Você escreve cada passo da demonstração na sintaxe da linguagem e a máquina confere um por um. Se existir um único salto lógico na argumentação, o código não compila. Texto corrido pode esconder um erro sutil no meio; ali não.

A diferença em relação a uma revisão humana é de natureza, não de grau. Num paper comum, o leitor acompanha o argumento e confia em trechos que parecem padrão. Numa prova formal, cada inferência precisa ser reconstruída por um programa, a partir de definições e axiomas explícitos, e o verificador devolve erro na linha onde a corrente quebra. O custo é o trabalho de escrever tudo isso, que é enorme. A vantagem é que o resultado da checagem não depende de quem checou.

É isso que torna a frase do anúncio interessante: o pacote veio em código, feito para a máquina ler. Uma demonstração em Lean é um artefato verificável por terceiros, sem precisar da anuência de quem a produziu, e por isso ela funciona como contrapeso ao fato de o autor ser um modelo. No repositório, a biblioteca Lean fica em lean/README.md e o catálogo do que já foi formalizado, com as configurações de verificação de cada prova, está em lean/formalization.yaml.

O limite que você precisa ter em mente: O verificador confere a demonstração que está escrita ali, contra as definições que também estão escritas ali. Ele garante que não há salto. Ele não garante que o enunciado formalizado é o enunciado que todo mundo achava que estava sendo provado.

Fonte: <https://lean-lang.org>

## A conferência independente do MIT

Alguém foi conferir por fora. Andrew Sutherland, matemático do MIT, rodou uma bateria de verificação independente sobre as provas em Lean e publicou uma página por assunto: math.mit.edu/~drew/schanuel/, math.mit.edu/~drew/abc/ e math.mit.edu/~drew/erh/. Ele fez tudo com o Claude Code, um agente de código que percorre o repositório e executa as checagens.

Na conjectura de Schanuel eram nove desafios, e os nove passaram. Desafio, aqui, é um arquivo só com o enunciado, contra o qual a prova é comparada. Um deles trata de e + π e de e vezes π. Na conjectura ABC passaram os quatro, e na hipótese de Riemann estendida, os dois. Uma checagem extra de Schanuel, que refaz o pacote inteiro num processo só, não terminou porque a máquina ficou sem memória. A mesma checagem com outro verificador, o lean4lean, passou.

O alcance é declarado pelo próprio autor e é a informação mais importante desta seção. A conferência checa se o código em Lean prova os enunciados que a OpenAI escreveu. Ela não checa se esses enunciados dizem o que os artigos defendem. São duas perguntas diferentes. No caso de e e π há um apoio a mais: Sutherland comparou o texto, e o enunciado é igual ao da coleção pública Formal Conjectures, do Google DeepMind.

Falta a revisão por pares. Isso não derruba o resultado. Adia a palavra final de quem vai usar essas demonstrações.

- Escopo conferido: as provas em Lean de Schanuel, da ABC e da Riemann estendida, com Hecke e Artin. Não os artigos em PDF.
- Ferramenta usada para rodar as checagens: Claude Code, agente de código que percorre o repositório.
- Resultado em 19/12/2026: 9 de 9 desafios em Schanuel, 4 de 4 na ABC e 2 de 2 na Riemann estendida.
- O que a conferência cobre: se o código em Lean prova os enunciados da OpenAI.
- O que ela não cobre, segundo o próprio relatório: se os enunciados formalizados correspondem ao que os artigos afirmam.

Fonte: <https://math.mit.edu/~drew/schanuel/>

## Como os resultados foram produzidos e como navegar no repositório

A produção tem números públicos. A imensa maioria dos resultados saiu do mesmo procedimento, com um modelo interno não lançado da OpenAI, e cada resultado usou, em média, três horas de computação de raciocínio no ChatGPT Pro. Ao longo da avaliação, o modelo recebeu aproximadamente 4.000 problemas; a agregação dos outputs em famílias e manuscritos, com exigência de nível de significância adequado, produziu o catálogo atual. Dois casos ficaram fora desse procedimento fixo: o trabalho sobre uma região sem zeros para a função zeta de Riemann e a prova da conjectura de Hodge para variedades abelianas CM. A redação da região sem zeros para Re(s) > 11/12 foi editada por humano para ficar legível.

Esse último detalhe é pedagógico. Anunciar prova de IA e editar a prosa por mão humana não se contradiz, mas precisa vir escrito, porque muda o que exatamente você está auditando: a demonstração ou a apresentação dela. A empresa também soltou resumos abreviados do raciocínio do modelo para dez famílias, entre elas a 017, sobre o expoente de irracionalidade de π, e a 159, sobre limites polinomiais quase quadráticos para progressões aritméticas. É material raro: dá para ver o caminho tentado, e não só o resultado final.

Para agir, a rota de entrada é sempre a mesma. O overview descreve as famílias, o mapa de manuscritos localiza papers individuais e o diretório preprints traz os PDFs com os arquivos-fonte e as instruções de build e citação de cada um. A parte de verificação formal fica na biblioteca Lean e no catálogo de formalizações; as instruções extras de checagem estão no Comparator, que é onde se olha quando se quer reproduzir uma conferência.

- Antes de confiar em um resultado, procure a entrada dele no catálogo de formalizações para saber se há prova em Lean associada e com qual configuração de verificação.
- Use o BibTeX na pasta de cada manuscrito para citar o arquivo na versão certa, em vez de citar o anúncio.

```
overview.pdf
CONTENTS.md
preprints/
lean/README.md
lean/formalization.yaml
lean/ComparatorChallenges/README.md
history.md
```

Fonte: <https://github.com/openai/math>

## Como funciona na prática

Imagine que você é a pessoa que recebeu a notícia e quer decidir, sem torcida, se isso muda alguma coisa no seu trabalho. O caminho abaixo é o mesmo que qualquer um percorre, usando só o que o pacote entrega.

Primeiro você identifica o que está sendo afirmado. No repositório, e e π aparecem dentro da família de Schanuel: o catálogo diz que os dois são algebricamente independentes, e a biblioteca Lean tem um enunciado específico sobre e + π e e vezes π. O passo seguinte mostra por que isso encerra a dúvida da fração.

Agora o encadeamento, feito com papel e caneta. Suponha e + π = Q, com Q racional. Monte P(X, Y) = X + Y − Q. Os coeficientes de P são racionais e P não é o polinômio nulo. Trocando X por e e Y por π, P(e, π) = e + π − Q = 0. Isso é exatamente o que a independência algébrica proíbe. Então a suposição caiu: e + π é irracional. Note que a linha de chegada carrega o endereço de origem: a proibição só vale se a conjectura de Schanuel estiver provada.

A segunda parte da prática é a checagem. Abra o catálogo de formalizações e veja se a família tem prova em Lean. Se tiver, o passo seguinte é reproduzir a verificação, como fez a auditoria do MIT, aceitando que o verificador devolve erro na linha em que a corrente quebra. Se não tiver, o status é outro: o resultado existe como manuscrito, e o próprio repositório avisa que resultados não formalizados podem ter problemas.

O fecho do exemplo é o que você faz com a informação. Citar "a IA provou que e + π é irracional" sem ressalva ainda é apressado, porque a revisão por pares não saiu. A frase citável é esta: a OpenAI diz ter provado a conjectura de Schanuel, da qual segue que e + π é irracional, e a checagem em Lean feita por Andrew Sutherland, do MIT, passou.

Fonte: <https://github.com/openai/math>

## Os números

![A remessa de 12/12/2026 tem 12 manuscritos; o catálogo inteiro do repositório, 752.](figuras/12-os-numeros.png)

_A remessa de 12/12/2026 tem 12 manuscritos; o catálogo inteiro do repositório, 752._

Números de anúncio viram número de decisão quando você sabe o que cada um mede e onde ele para de dizer coisa. Abaixo, cada valor com a unidade e o comparável.

- 12 manuscritos abertos no sábado, 12/12/2026: o tamanho da remessa daquele dia, não o tamanho do catálogo.
- 752 manuscritos em 380 famílias, em meados de dezembro: o catálogo inteiro do repositório, o que mostra que a remessa de sábado é fatia pequena de um acervo maior.
- Cerca de 42% dos resultados de topo formalizados: a parcela com prova em Lean conferível por máquina. É o número que separa o que já tem fiscal do que ainda depende de leitura humana.
- 4 de 4 desafios da ABC: todos passaram na conferência de Sutherland. Em 12/12 um deles tinha sido recusado por um detalhe no arquivo do enunciado; a OpenAI ajustou esse arquivo, e a prova não mudou.
- 3 horas de computação de raciocínio por resultado, em média: custo por item produzido, medido no procedimento interno da avaliação; não é preço em reais nem tempo de resposta de um chat.
- Aproximadamente 4.000 problemas colocados ao longo da avaliação: o denominador que explica por que saíram 752 manuscritos, e não um anúncio de acerto cheio.
- 5 dias: o intervalo entre o anúncio da Anthropic sobre parte dos mesmos problemas e a remessa pública da OpenAI.
- 167 anos: a idade que a imprensa brasileira atribui à hipótese de Riemann ao noticiar, em 4 de dezembro de 2026, uma demonstração apresentada com apoio de IA e do Lean.
- 2 manuscritos sobre Schanuel: a conjectura comum e a versão p-ádica, "The p-adic Schanuel conjecture".
- 9 de 9 desafios de Schanuel: todos passaram, e um deles é sobre e + π. É o que mostra a página de Sutherland atualizada em 19/12/2026.
- 0 revisões por pares no relatório de auditoria até aqui: é o relatório do próprio autor.

Fonte: <https://github.com/openai/math>

## Linha do tempo

A sequência curta explica o tom da resposta pública: dois laboratórios, a mesma prateleira de problemas, e formatos de entrega diferentes.

- 4 de dezembro de 2026: o G1 noticia uma demonstração da Hipótese de Riemann, um dos maiores problemas em aberto da matemática, apresentada com apoio de inteligência artificial e do software Lean.
- 7 de dezembro de 2026: a Anthropic anuncia 41 resultados obtidos com o Claude, entre eles a conjectura ABC e a hipótese de Riemann estendida, e divulga só os enunciados em Lean, sem as demonstrações.
- Sábado, 12 de dezembro de 2026: A OpenAI abre 12 manuscritos para download no repositório público github.com/openai/math, com entrada correspondente no histórico do repositório, afirmando ter provado a hipótese de Riemann estendida, a conjectura ABC e a conjectura de Schanuel.
- 16 de dezembro de 2026: Andrew Sutherland, do MIT, publica no GitHub uma edição legível das provas em Lean da Anthropic, já conferidas por ele.
- 19 de dezembro de 2026: a página de Sutherland sobre Schanuel mostra os nove desafios da OpenAI aprovados, entre eles o de e + π.

## Quem ganha e quem perde

Ganha quem sabe conferir. Um pacote aberto, com PDF, arquivo-fonte e prova em Lean associado, é a primeira vez que um anúncio desse porte chega em formato auditável por qualquer pessoa com competência técnica e paciência. A verificação formal transforma disputa de autoridade em disputa de resultado: ou compila ou não compila.

Ganha também quem trabalha com verificação como ofício. A demanda por gente capaz de escrever, ler e manter provas formais aumenta, e a ferramenta deixa de ser nicho acadêmico para virar peça de infraestrutura em qualquer fluxo que dependa de saída de IA com consequência real.

Fica em desvantagem quem anuncia só o enunciado. A Anthropic chegou primeiro em parte desses problemas e, em 7 de dezembro, divulgou apenas os enunciados; as provas em código ficaram públicas dias depois. Enunciado sem demonstração não se audita, e num terreno em que a checagem ficou barata, isso pesa.

Perde o hábito de aceitar texto bonito como evidência. A reação do matemático Abhishek Saha é o melhor exemplo disso: ele comparou a prova de Riemann a um sonho psicodélico criado por uma IA sobre-humana, e mesmo assim ela passou na bateria de verificação externa. Estranheza e verdade se separaram, e quem só julga pelo estilo ficou sem régua.

Ninguém perde nada de definitivo enquanto a palavra final da comunidade não sai. A empresa deferiu à comunidade matemática as questões de crédito, precedência e trabalho concorrente, e o relatório independente delimitou o próprio alcance. O placar atual é afirmação documentada e conferência em Lean aprovada, sem revisão por pares.

## O que ainda não se sabe

Antes de tratar como fato consumado, repara no que pesa aqui. Quem afirma as provas é a OpenAI. A conclusão sobre e mais π depende de essa prova estar certa. A conferência do MIT tem alcance declarado: checa se o código em Lean prova os enunciados da empresa, não se os enunciados batem com o que os artigos defendem. Tratar a auditoria como se ela validasse o significado formal do teorema é um erro de leitura que circula muito mais rápido que o relatório.

Some a isso o estágio de verificação da coleção. O repositório diz que os resultados estão em estágios diferentes, que nem todos têm Lean, que cerca de 42% dos resultados de topo são formalizados e que alguns resultados não formalizados podem ter problemas. Também diz que vai atualizar com formalizações conforme as obtiver. Ou seja: a lista do que é conferível hoje muda com o tempo, e uma cópia da tela de hoje não vale como verificação de amanhã.

- Fato: Em 12/12/2026 a OpenAI abriu 12 manuscritos no repositório público, com entrada no histórico. Hipótese: que cada manuscrito contém demonstração correta do que o enunciado promete.
- Fato: A bateria externa rodou sobre as provas em Lean de Schanuel, da ABC e da Riemann estendida, com Hecke e Artin. Ela confere o código, não os 12 manuscritos em PDF.
- Fato: Em Schanuel, uma checagem extra do pacote inteiro não terminou por falta de memória, e a mesma checagem com o lean4lean passou. Verifique se o texto que você está citando inclui essa ressalva.
- Fato: Nas provas da ABC, os quatro desafios passaram. Não transforme 4 desafios em 12 artigos conferidos.
- Hipótese que ainda não fechou: Se o enunciado formalizado em Lean é o mesmo enunciado que os artigos defendem. Esse é exatamente o degrau que a auditoria declara não cobrir. Para e e π, o texto do enunciado é igual ao da coleção Formal Conjectures, do Google DeepMind.
- Cuidado com a procedência das reações: A comparação com um sonho psicodélico é do matemático Abhishek Saha, não do comunicado da empresa, e é opinião de leitor, não atestado de correção.
- Requisito prático antes de confiar: Abrir o catálogo de formalizações e confirmar se o resultado específico tem prova em Lean, em vez de assumir que o pacote inteiro foi formalizado.
- Revisão humana continua obrigatória: O relatório de verificação é do próprio autor e ainda não passou por revisão de pares.
- Edição humana já declarada em um caso: A redação da região sem zeros Re(s) > 11/12 foi editada por humano para legibilidade, o que importa quando você quer separar o que veio do modelo do que veio de mão humana.

Fonte: <https://math.mit.edu/~drew/schanuel/>

## O que você pode fazer

Nada aqui exige saber matemática avançada. A habilidade que este episódio treina é a mesma de qualquer fluxo com IA: transformar afirmação em artefato conferível e conferir antes de repetir.

1. Abra github.com/openai/math e leia o readme até o fim. Resultado esperado: você consegue dizer quantos manuscritos existem, quantos têm prova em Lean e o que a empresa avisa sobre estágio de verificação.
2. Abra history.md e localize a entrada de 12/12/2026. Resultado esperado: você confirma com data e registro, sem depender de print de notícia, que entraram doze novos manuscritos.
3. Abre overview.pdf para ver as famílias e depois CONTENTS.md para achar um paper específico. Resultado esperado: você chega do tema ao arquivo, com os materiais que o acompanham.
4. Abra a pasta preprints/ e localize o manuscrito que te interessa. Resultado esperado: você tem o PDF, os arquivos-fonte e as instruções de build e de citação daquele manuscrito, incluindo o bloco BibTeX.
5. Abra lean/README.md e lean/formalization.yaml. Resultado esperado: você sabe, para o resultado escolhido, se existe prova formalizada e qual configuração de verificação a acompanha.
6. Abra lean/ComparatorChallenges/README.md. Resultado esperado: você tem as instruções adicionais de checagem usadas para conferir artefatos de prova.
7. Abra math.mit.edu/~drew/schanuel/ e leia a seção de escopo. Resultado esperado: você consegue dizer em voz alta o que a auditoria cobriu e o que ela mesma exclui, principalmente a comparação entre enunciado formalizado e afirmação do artigo.
8. Leia lean-lang.org para entender o que significa "não compila" na prática. Resultado esperado: ao citar verificação formal, você distingue prova conferida por máquina de texto que parece correto.
9. No seu fluxo com IA, monte o equivalente ao Lean: uma checagem que quebra quando existe salto no meio. Resultado esperado: um teste automático que falha quando a saída perde consistência, ou uma regra que rejeita resposta sem fonte.
10. Ao citar este episódio em documento, aula ou post, escreva a ressalva junto do fato: "a OpenAI afirma", "a conferência em Lean de Andrew Sutherland passou", "a revisão por pares ainda não saiu". Resultado esperado: ninguém consegue acusar você de passar afirmação como prova.

Fonte: <https://github.com/openai/math>

## Glossário

- Número racional: O que se escreve como fração de dois inteiros, como 3/4 ou 7. O resto dos reais é irracional.
- Número irracional: Número que não cabe em nenhuma fração de inteiros. E e π são irracionais cada um por si, e é isso que se sabia antes.
- Constante: Número fixo que aparece em muitas fórmulas, como e e π.
- Hipótese de Riemann: Afirmação sobre onde ficam os zeros de uma função especial, a função zeta, com reflexo direto na distribuição dos números primos.
- Hipótese de Riemann estendida: A mesma pergunta levada para as funções zeta de Dedekind, como diz o título do manuscrito no repositório.
- Conjectura: Palpite que a área aceita como verdade, mas que ninguém tinha provado.
- Conjectura ABC: Afirmação sobre a relação entre primos de a, b e c quando a + b = c, um dos três nomes do pacote.
- Conjectura de Schanuel: Afirmação sobre independência algébrica de exponenciais; dela descem consequências sobre e e π.
- P-ádica: versão de um problema construída com outra noção de distância entre números, a distância p-ádica; no pacote existe a "The p-adic Schanuel conjecture".
- Independência algébrica sobre os racionais: nenhuma equação polinomial não nula com coeficientes racionais é satisfeita pelas constantes envolvidas.
- Polinômio com coeficientes racionais: Expressão montada somando e multiplicando letras por coeficientes fracionários, como X + Y − Q.
- Teoria analítica dos números: Estrada clássica para atacar Riemann, usando estimativas e ferramentas de análise.
- Complexidade computacional: Área que mede quanto esforço um cálculo exige; de lá o modelo importou ideias.
- Geometria de tensores aritmética: Nome que os documentos dão à ponte construída pelo modelo.
- Lean: Linguagem de verificação formal; se um passo não fecha, o código não compila.
- Verificação formal: Conferir uma demonstração passo a passo por programa, em vez de depender de leitura humana.
- Prova em Lean / formalização: Demonstração escrita na linguagem, conferível por máquina.
- Verificador: O programa que executa a checagem das inferências. No pacote, o Lean e, na bateria externa, o lean4lean ficou de fora e foi substituído por reexecução.
- Desafio: No repositório da OpenAI, arquivo em Lean só com o enunciado, contra o qual a prova é comparada.
- Agente de código: IA que percorre um repositório e executa comandos de checagem; no caso do MIT, o Claude Code.
- Claude: Modelo da Anthropic.
- Família de manuscritos: Grupo de papers relacionados, com resultado principal, argumentos companheiros, consequências ou provas alternativas.
- Região sem zeros: Faixa do plano onde se demonstra que a função não tem zeros; é o tipo de resultado parcial clássico em Riemann.
- Revisão de pares: Checagem formal por outros especialistas antes de o trabalho valer como publicado.

## Para onde ir depois

A IA achou um caminho que nenhum humano tinha tentado. Sobrou para nós a parte boa: decidir se aquilo aguenta conferência. Quem ganha é quem tem prova.

- Leia o readme de github.com/openai/math inteiro e depois o relatório de math.mit.edu/~drew/schanuel/, na ordem: afirmação primeiro, escopo da conferência depois.
- Estude o básico de Lean em lean-lang.org, começando pelo que significa um erro de compilação numa prova.
- Percorra o catálogo de formalizações em lean/formalization.yaml e escolha um resultado da sua área para tentar reproduzir a checagem.
- Reproduza o encadeamento de Schanuel até a conclusão sobre e + π por escrito, com a condição explícita na última linha, e refaça a explicação para alguém sem bagagem de teoria dos números.
- No seu trabalho, implemente hoje uma checagem que quebra quando existe salto: teste automático no fluxo que você cria com IA ou regra que rejeita resposta sem fonte.
- Acompanhe history.md do repositório: Novas versões, correções e formalizações entram lá, e a resposta sobre o que já é conferível muda com o tempo.
- Compare os formatos de entrega: Anúncios com demonstração aberta e auditável valem mais que anúncios de enunciado, e essa é a régua para julgar o próximo lançamento de laboratório.

## Além do vídeo

- A Anthropic aparece no anúncio oficial com a página "Introducing Claude Conjectures", o registro público do anúncio feito cinco dias antes.
- O repositório diz que alguns outputs constroem sobre resultados anteriores produzidos pelos próprios modelos.
- A empresa afirma que continuará atualizando o repositório com formalizações Lean conforme as obtiver.
- A OpenAI declara estar explorando repositórios hospedados pela comunidade para esse material.
- A política de versões do repositório mantém o histórico público de release: correções e revisões entram como novas versões, e as versões anteriores continuam acessíveis.
- Para citar um manuscrito individual, o readme manda usar o bloco BibTeX no diretório dele.
- As famílias são classificadas por disciplina matemática, e cada família pode trazer resultado principal, argumentos companheiros, consequências ou provas alternativas.
- Os resumos abreviados de raciocínio cobrem dez famílias listadas, entre elas 007 (correlações ordinárias de duas pontos de funções multiplicativas), 087 (conjecturas de Mahler), 102 (NP-hardness quasipolinomial), 197 (conjectura de Kaplansky em característica dois), 221 (fórmula de Mézard–Parisi), 287 (isomorfismo de fatores de grupo livre) e 362 (sistema relativístico Vlasov–Maxwell).
- O readme registra que as avaliações em problemas abertos de pesquisa foram expandidas depois que o desempenho nas avaliações matemáticas anteriores saturou.
- A empresa diz deferir completamente à comunidade de matemática as questões de crédito, precedência e trabalho concorrente.
- Fica em aberto a pergunta sobre se estamos vendo o fim das provas matemáticas feitas apenas por humanos.
