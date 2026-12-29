# Nostradamus: o truque das 942 quadras que a IA repete na sua tela

_2026-12-29 · reportagem_

Nostradamus nasceu em 1503 no sul da França, foi médico de doentes de peste e virou o profeta mais citado da história sem deixar uma única previsão com dia marcado que se sustentasse: são 942 quadras e nenhuma data antecipada antes do evento. Esta apostila percorre a história inteira, o médico, o livro de 1555, o torneio de 1559 que fez a fama, as duas ideias que explicam o fenômeno (apofenia, do lado de quem lê, e overfitting, do lado da máquina) e o limite da comparação entre o poema e a resposta de IA. Depois de ler, você sabe reconhecer quando um texto é vago de propósito, sabe explicar por que um modelo que decora o passado erra no futuro e tem em mãos o teste de duas perguntas: quais dados sustentam o número e o que teria de acontecer para a resposta estar errada. Você sai capaz de rodar esse teste numa previsão sua antes de decidir qualquer coisa com ela.

## O contexto

Michel de Nostradamus nasceu em 1503, no sul da França, e morreu como o profeta mais citado da história sem uma única previsão com dia marcado que se sustente. O acerto que as pessoas mostram como prova é sempre um texto lido depois do acontecimento, nunca um texto que tenha chegado antes dele. São 942 quadras no total, poemas de quatro versos, e nenhuma data antecipada.

Isso importa para quem usa IA todos os dias porque o truque não morreu com o autor. A diferença é papel e tinta.

O que a história dele ensina é estatística aplicada à leitura. O caso tem uma base pequena e muito bem documentada: um livro, um episódio famoso, um conceito da psiquiatria e um conceito da engenharia de machine learning que descrevem o mesmo erro visto de dois lados. Entendendo os dois, você passa a conferir qualquer resposta que a máquina te dá, inclusive as que parecem brilhantes.

A jornada que o canal propõe a partir daqui é direta: primeiro o homem e o livro, depois o caso que fez a fama, em seguida os dois nomes técnicos que explicam por que a fama cola, e no fim um teste prático de duas perguntas para rodar antes de decidir com a IA.

## O médico antes do profeta

Antes de prever qualquer coisa, Nostradamus cuidava de doentes. Nasceu em 1503 no sul da França, numa família judia; o avô dele tinha se convertido ao catolicismo cerca de meio século antes, para escapar da Inquisição. É uma trajetória que começa na margem de uma comunidade que precisou se proteger da própria época.

Na prática médica, ele fez o caminho inverso do costume. Tratava a peste com higiene e com pílulas feitas dos frutos da roseira, e se recusava a sangrar os doentes, num tempo em que quase todo paciente de peste morria. Estava quase um século à frente do procedimento padrão do seu meio, e é isso que o tornava um médico reconhecido, não a vidência.

A peste cobrou o preço dele: A doença levou a esposa e os dois filhos em 1534, provavelmente a mesma doença que ele tentava curar. Então se dedicou ao ocultismo.

Por que essa parte da história importa: A credibilidade do profeta vem da reputação do médico. Foi um homem que ganhou fama cuidando de doentes com um método mais limpo que o dos colegas que depois passou a vender texto sobre o futuro. Vale guardar esse detalhe porque ele explica como um nome sério acaba emprestando autoridade a frases que não sustentam nada.

Fonte: <https://www.history.com/articles/nostradamus>

## As Profecias: 353 quadras em 1555 e 942 só em 1568

![353 quadras na edição de 1555 e 942 na edição completa de 1568.](figuras/03-as-profecias-353-quadras-em-1555-e-942-s.png)

_353 quadras na edição de 1555 e 942 na edição completa de 1568._

Em 1555 Nostradamus publicou As Profecias, o livro que criou o mito. A primeira edição trazia 353 quadras, poemas de quatro versos, em centúrias de cem. O total só chegou a 942 na edição completa de 1568, publicada depois da morte dele.

E nem assim são mil: Uma das dez centúrias ficou incompleta. Centúria é o bloco de cem quadras; dez centúrias dariam 1.000, e o número real de 942 existe porque uma dessas pastas nunca foi fechada.

A primeira armadilha séria do caso. O número que circula como «as profecias de Nostradamus» é uma construção de edições, e boa parte do conjunto só existe em livro impresso postumamente. Uma quadra que aparece na edição de 1568 não pode ser usada como prova de que ele escreveu aquilo antes de um evento: é preciso saber em qual edição o texto aparece.

Isso muda a conversa inteira sobre acertos. Se o texto mais «preciso» do profeta só entrou no livro depois do acontecimento, ele funciona como legenda colocada depois da foto.

Fonte: <https://sf-encyclopedia.com/entry/nostradamus>

## Vago de propósito: as línguas, os anagramas e os símbolos

Nostradamus escreveu misturando francês, latim, grego, italiano e ocitano, com anagramas e símbolos. Não é descuido de redação: é o dispositivo. Num texto assim não existe frase estável, não existe referência fixa e não existe data.

O efeito disso é mecânico. Quando cada palavra admite três leituras em três línguas diferentes, quem procura encontra o que já sabe. O leitor chega com o evento na cabeça e escolhe, entre os sentidos possíveis, o que encaixa. O texto não previu nada: ele autorizou a leitura.

É essa a razão pela qual a fama atravessa séculos e idiomas. As 942 quadras acertam o passado em qualquer idioma justamente porque não prendem nenhum futuro a nada específico. Um texto que não pode estar errado não pode estar certo também, só produz a sensação de acerto.

Exemplo: Imagine uma frase sem sujeito definido e sem data, em que aparece um nome próprio incompleto e uma cidade grande. Antes do acontecimento, ela serve para vinte guerras diferentes. Depois do acontecimento, todo mundo jura que ela descrevia exatamente aquele caso. O texto é o mesmo; o que mudou foi o que o leitor sabia.

Fonte: <https://www.history.com/articles/nostradamus>

## As previsões que se dizem dele

Circulam como acertos de Nostradamus a ascensão de Hitler, a bomba atômica e o 11 de setembro. É a lista que aparece em todo vídeo de fim de ano e em toda matéria de revista sensacionalista.

Do ponto de vista dos dados, nenhum item dessa lista se sustenta como previsão. Não há, no conjunto das quadras, um texto que entregue antes do evento uma data, um nome completo e um lugar específico que correspondam ao que aconteceu depois. O encaixe é sempre feito depois, por quem já conhece o resultado.

O procedimento de montagem dessa lista é sempre o mesmo, e vale aprender a reconhecê-lo: primeiro acontece o fato; depois alguém percorre o arquivo procurando o verso que pode ser lido como aquele fato; por fim o verso é citado como profecia, sem dizer que a busca foi retroativa. Quem recebe o recorte não tem como saber que chegou depois.

Por isso o caso Nostradamus é um erro estatístico célebre e não um caso de clarividência. A cole­ção inteira funciona como um arquivo de textos genéricos esperando um evento que os justifique.

## O torneio de 1559: o caso que fez a fama

A fama explodiu por causa de um único episódio. Em 1559, o rei Henrique II morreu num torneio de justa. Um rival acertou a lança no elmo dourado, e um estilhaço entrou pelo olho. O rei agonizou dez dias e morreu aos 40.

A quadra associada a esse evento parece perfeita depois que se conhece a história do torneio. É o tipo de texto que convence qualquer pessoa numa primeira leitura.

Só tem um problema, e ele é decisivo: O poema virou previsão depois que o rei já estava morto. Antes de 1559 ninguém lia aquela quadra como um aviso sobre Henrique II. A profecia foi montada retroativamente, a partir de um texto que já existia e que admitia várias leituras.

Escolher esse caso para entender o fenômeno é esperto, porque ele é o melhor da coleção. Se o argumento mais forte falha no teste de direção, se a leitura como previsão veio antes ou depois do fato —, todos os outros falham. Não é preciso conhecer 942 quadras; basta saber que a quadra campeã só virou previsão depois.

## Apofenia: enxergar padrão no ruído

Essa mania tem nome. Quem cunhou o termo apofenia foi o psiquiatra Klaus Conrad, em 1958, num trabalho sobre os estágios iniciais da esquizofrenia. É a tendência de enxergar padrão onde só existe ruído.

O conceito descreve como o cérebro funciona, sem fazer nenhuma crítica moral à leitura. Nosso sistema visual e nosso sistema de linguagem são feitos para fechar sentido, e fecham mesmo com material insuficiente. Por isso vemos rosto na lua e lemos previsão num poema sem data.

O caso Nostradamus é o laboratório perfeito de apofenia porque o texto foi construído para isso. Vago demais, ele se encaixa em qualquer evento, mas sempre depois que o evento aconteceu. O que muda é o que o leitor já sabe quando chega ao verso.

A imagem técnica que define o problema é a de uma planilha com variáveis livres demais. Com poucas restrições, ela se ajusta a qualquer coluna de dados passados que você jogar dentro. Explica qualquer passado e não prevê nenhum futuro, e é exatamente essa combinação que entrega a sensação de acerto sem nenhum risco de erro.

Fonte: <https://graphsearch.epfl.ch/en/concept/984524>

## Overfitting: o mesmo erro do lado da máquina

Do lado da engenharia, o mesmo vício tem outro nome, e é o pesadelo número um. Em machine learning, que é treinar modelo a partir de exemplos, o nome é overfitting. O modelo decora o ruído em vez de aprender o padrão.

O sintoma é conhecido: O modelo acerta tudo que já viu e erra feio no que é novo. Ele não aprendeu uma regra geral; ele memorizou o material de treino, incluindo o acaso e o erro de medição que estavam ali. A performance alta no conhecido é, nesse caso, sinal de fraqueza, não de competência.

A comparação com as quadras é literal. As 942 quadras acertam o passado, o conjunto que a máquina já «viu», e nunca anteciparam um dia, que é o conjunto de dados novo. Uma resposta que descreve perfeitamente o que já aconteceu não é evidência de que ela descreverá o que vai acontecer.

Isso muda a leitura de qualquer resultado de IA que você veja anunciado. A pergunta certa é «o que ele faz com o que nunca viu», e não «ele acertou o que já passou». Um modelo treinado em texto até ontem é ótimo em explicar ontem. O desempenho que vale é o medido fora do que ele conhecia.

A máquina alucina padrão do mesmo jeito que a gente vê rosto na lua: recebe ruído, foi treinada para fechar sentido e entrega um padrão que parece óbvio para quem está lendo.

## O teste que separa modelo de poema

![O teste em três travas: data, nome e lugar específico antes de aceitar uma previsão.](figuras/09-o-teste-que-separa-modelo-de-poema.png)

_O teste em três travas: data, nome e lugar específico antes de aceitar uma previsão._

Aí vem o teste que vale. Modelo de verdade não explica o passado: ele antecipa o que ainda não aconteceu, com data, com nome, com lugar específico. Nostradamus nunca entregou nada disso.

As três exigências funcionam como trava. Data permite conferir depois e, principalmente, permite checar se o texto veio antes. Nome impede que o encaixe dependa de imaginação do leitor. Lugar específico reduz o mundo a um cenário só, em vez de deixar uma descrição que serve para qualquer capital.

Sem os três, você não tem uma previsão: Tem um espelho vago o bastante para refletir qualquer futuro. É o que Nostradamus construiu, em francês, latim, grego, italiano e ocitano, com anagramas e símbolos.

O teste é barato e não exige conhecimento técnico. Basta perguntar a uma resposta de IA o que ela arrisca. Se ela não arrisca um nome, um número ou uma data que possa ser contrariado, ela não previu nada, ela escreveu um poema com interface.

## Onde a analogia para

Toda comparação tem fronteira, e esta precisa dela. Nostradamus não era uma máquina: era um homem com papel e tinta. Não houve treino a partir de exemplos, não há função de perda, não há parâmetros ajustados. Comparar os dois serve para entender a leitura, não para explicar como o modelo funciona por dentro.

A segunda fronteira é a mais importante: O viés de padrão não mora só no texto, mora em quem lê a resposta. Um verso ambíguo não tem culpa de ser ambíguo; quem fecha o sentido é você. Por isso é errado colocar no poema a responsabilidade pelo engano.

Consequência prática: O teste serve para os dois lados, o poema antigo e a resposta que aparece na sua tela agora. A mesma pergunta que desmonta a quadra de Nostradamus desmonta a previsão de mercado que a IA acabou de escrever para você.

Guardada essa fronteira, a analogia continua útil por um motivo simples: ela transforma um sentimento vago, «isso parece furado», em um procedimento verificável, com duas perguntas e um critério objetivo.

## Como funciona na prática

Imagine que você pede a uma IA uma leitura sobre o mercado da sua área nos próximos meses. Ela devolve um texto bem escrito, seguro, com expressões como «transformação estrutural», «pressão sobre margens» e «reconfiguração da cadeia». Você não tem como discordar dele, e é justamente aí que está o sinal de alerta.

Ele é compatível com o cenário otimista e com o pessimista, com a sua empresa crescendo e com a sua empresa encolhendo. Um texto que aceita tudo não afirma nada.

A resposta muda quando você faz as duas perguntas do teste. Primeiro: quais dados sustentam esse número? Se vier a lista de base, o recorte e o período, você tem algo para conferir. Depois: o que teria de acontecer para essa análise estar errada? Se vier um cenário concreto, um patamar, um prazo, um evento observável —, você tem uma previsão. Se vier mais texto bonito, você tem uma quadra com interface moderna.

Resposta que serve para todo cenário é quadra de Nostradamus com interface moderna. Não aceite o texto bonito: aceite o texto que pode ser contrariado.

- Chega como poema: Afirmação sem prazo, sem número e sem lugar, compatível com qualquer desfecho, nada nela pode ser conferido depois.
- Chega como análise: Dados declarados, um recorte explícito (para qual mercado, em qual janela de tempo) e um critério que, se observado, derruba a conclusão.
- Sinal de que você está diante de um texto vago: você consegue reescrever a resposta trocando o seu setor pelo de outra pessoa e ela continua fazendo sentido.
- Sinal de que o teste funcionou: A resposta passou a indicar o que precisa acontecer para estar errada, e você sabe onde olhar para conferir.

## Linha do tempo

A sequência abaixo é o esqueleto do caso.

- Cerca de meio século antes de 1503: O avô de Nostradamus se converte ao catolicismo para escapar da Inquisição, é o pano de fundo religioso da família.
- 1503: nasce Michel de Nostradamus, no sul da França, em família judia, o ponto de partida da história, com ele como médico e não como vidente.
- 1534: a peste leva a esposa e os dois filhos dele, provavelmente da doença que ele tentava curar; depois disso ele se dedica ao ocultismo.
- 1555: ele publica As Profecias, a primeira edição, com 353 quadras em centúrias de cem, o livro que cria o mito.
- 1559: o rei Henrique II morre num torneio de justa, dez dias depois de um estilhaço entrar pelo seu olho, aos 40 anos, o episódio que vira o suposto acerto campeão, e que só foi lido como profecia depois da morte do rei.
- 1568: sai a edição completa póstuma, e o total de quadras chega a 942, com uma das centúrias incompleta, o número que você precisa citar quando alguém falar em «mil profecias».
- 1958: o psiquiatra Klaus Conrad cunha o termo apofenia, num trabalho sobre os estágios iniciais da esquizofrenia, a ciência dá nome ao vício de leitura.
- Hoje: A engenharia chama o mesmo comportamento de overfitting, e a resposta de IA que serve para qualquer cenário passa pelo mesmo teste que a quadra de 1559 não passou.

## Quem ganha e quem perde

Ganha o mito. A fama de Nostradamus é sustentada exatamente pelo que ele fez de mais deliberado: um texto vago de propósito. É isso que segura o nome dele há séculos, e é por isso que o caso é um dos maiores fenômenos de marketing da história, sem um único acerto datado no meio.

Ganha também quem vende a previsão. Uma frase que se encaixa em qualquer cenário nunca pode ser devolvida ao vendedor como erro. Não há contrato, não há prazo, não há como cobrar. É o modelo de negócio perfeito: promessa sem risco.

Perde quem paga com a própria decisão. Um texto que serve para qualquer futuro não orienta nenhum; ele só dá confiança para o que a pessoa já ia fazer. Quem troca análise por texto bonito perde a chance de agir com base em algo que poderia ser conferido.

Perde, por fim, a conversa pública sobre IA. Quando uma resposta vaga é tratada como acerto, o padrão de exigência cai para toda a audiência, inclusive para os casos em que a máquina entrega algo verificável e útil. Quem ganha de verdade é quem aprende a fazer as duas perguntas: o leitor passa a decidir com ferramenta em vez de assistir a poema.

## O que você pode fazer

O teste cabe em uma conversa de dois minutos com a IA que você já usa. Faça-o numa previsão real, sobre o seu trabalho, e não num exemplo hipotético: a resistência a abandonar um texto bonito só aparece quando ele custa algo para você.

1. Pegue uma análise que você recebeu nesta semana, de IA, de newsletter ou de um relatório, e escreva em uma frase o que ela afirma. Resultado esperado: você tem um texto isolado para testar, em vez de uma impressão geral de que «parece bom».
2. Pergunte: Quais dados sustentam esse número? Resultado esperado: a resposta aponta base, período e recorte. Se vier apenas raciocínio genérico sem fonte de número, o texto não é analisável.
3. Pergunte: O que teria de acontecer para essa resposta estar errada? Resultado esperado: aparece um cenário observável, com condição clara. Se não vier nada, a resposta não pode ser contrariada, e o que não pode ser contrariado não é previsão.
4. Cobre um dos três marcadores concretos: Data, nome ou lugar específico. Resultado esperado: você consegue dizer onde e quando conferir. Sem nenhum dos três, trate o texto como quadra.
5. Confira a direção do encaixe: O texto foi escrito antes do evento ou está sendo lido depois dele? Resultado esperado: você percebe quando está diante de apofenia, o padrão que só aparece porque alguém foi procurar depois.
6. Antes de decidir qualquer coisa com a resposta, registre o critério que a derrubaria em uma linha e guarde junto com a previsão. Resultado esperado: daqui a alguns dias existe como dizer se ela errou, que é o que separa ferramenta de poema.
7. Rode o teste hoje. Resultado esperado: Se a sua previsão passar, ela virou ferramenta de trabalho; se não passar, você parou de ser plateia de poema.

## O que ainda não se sabe

Vale separar com clareza o que é dado neste caso e o que é leitura. É dado que a primeira edição de As Profecias, de 1555, tinha 353 quadras e que o total de 942 só aparece na edição completa de 1568, publicada depois da morte de Nostradamus, com uma centúria incompleta. É dado que o termo apofenia foi cunhado por Klaus Conrad em 1958, num trabalho sobre os estágios iniciais da esquizofrenia.

É leitura, e leitura bem sustentada, mas leitura, afirmar que cada quadra citada como acerto foi escrita depois do evento. O argumento forte é o caso de 1559, que virou previsão depois da morte de Henrique II. Para as outras, o que se verifica é a ausência de data, nome e lugar no texto que permita tratá-las como previsão.

Confira antes de repetir qualquer número deste assunto: o total de quadras depende da edição consultada, e o número que aparece em capa de vídeo pode não bater com o das edições das Centúrias. Quem cita «mil profecias» está arredondando uma conta que nunca fechou.

Lembre do limite da analogia: Nostradamus era um homem com papel e tinta. A comparação com overfitting ensina a ler a resposta, não descreve o funcionamento interno de um modelo.

Por último, o viés mora em quem lê, não só no texto. Isso significa que você não está imune: quanto mais você quiser que a previsão seja verdade, melhor o texto vago vai parecer. O teste existe para trabalhar contra você mesmo.

- Antes de citar um total de quadras, verifique em qual edição você está lendo: 353 em 1555, 942 na edição completa de 1568.
- Ao ver uma quadra «confirmada», procure a data do texto e a data do evento: se o texto não é anterior, não é previsão.
- Não conclua nada de um acerto isolado: Com 942 textos de quatro versos e variáveis livres, encontros casuais são esperados.
- Não troque a métrica: Acerto no que já passou não diz nada sobre acerto no que ainda vai passar, nem para poema nem para modelo.
- Desconfie de resposta que você não consegue imaginar errada: se não existe cenário que a derrube, ela não informa nada.

## Glossário

- Apofenia: Tendência de enxergar padrão onde só existe ruído; termo cunhado em 1958 pelo psiquiatra Klaus Conrad.
- Overfitting: Erro de treino em que o modelo decora o ruído dos exemplos em vez de aprender o padrão, acertando o que já viu e errando o que é novo.
- Machine learning: Prática de treinar um modelo a partir de exemplos, em vez de escrever as regras à mão.
- Quadra: Poema de quatro versos, formato usado em As Profecias.
- Centúria: Bloco de cem quadras no livro de Nostradamus; as dez centúrias não chegam a mil porque uma delas ficou incompleta.
- Anagrama: Palavra formada pela troca de ordem das letras de outra, recurso usado nos textos para embaralhar nomes e referências.
- Justa: Torneio medieval de combate a cavalo entre dois adversários, no qual Henrique II foi atingido em 1559.
- Critério que derruba a resposta: A condição observável que, se acontecer, prova que a análise estava errada; sem ela, o texto não é prevível.

## Para onde ir depois

O assunto tem duas pernas, a histórica e a técnica, e vale caminhar nas duas. Comece pelo teste numa previsão sua desta semana; sem prática, o conceito vira mais um texto bonito na memória.

- Hoje: Escolha uma análise recebida nos últimos sete dias e rode as duas perguntas, quais dados sustentam o número e o que teria de acontecer para a resposta estar errada.
- Nesta semana: Tente escrever, para a sua área, uma previsão com data, nome e lugar. Você vai sentir na prática o quanto é difícil arriscar um número depois de ler texto vago.
- Para o detalhamento das edições e da contagem de quadras, leia o verbete Nostradamus da Science Fiction Encyclopedia, em https://sf-encyclopedia.com/entry/nostradamus.
- Para a trajetória do médico e as línguas do texto, leia a página de Nostradamus em https://www.history.com/articles/nostradamus.
- Para o conceito de apofenia e o trabalho de Klaus Conrad, consulte a ficha em https://graphsearch.epfl.ch/en/concept/984524.
- Depois: Aplique o mesmo teste a relatórios de mercado, previsões de produto e análises setoriais que chegam até você, e anote quantos deles resistem a uma única pergunta sobre o que os derrubaria.

## Além do vídeo

- No torneio de 1559, o rival que acertou a lança no elmo dourado do rei era seis anos mais novo que Henrique II.
- Circulam a expressão «6 Mil Profecias» e a definição de «erro estatístico mais famoso já cometido em série», mas o valor de 6 mil não corresponde à contagem das edições completas: são 353 quadras em 1555 e 942 em 1568.
- O caso é caracterizado como «maior fenômeno de marketing da história», descrição que se sustenta ao se observar quem ganha e quem perde com ele.
- A recusa da sangria é situada «numa época em que quase todo doente de peste morria».
