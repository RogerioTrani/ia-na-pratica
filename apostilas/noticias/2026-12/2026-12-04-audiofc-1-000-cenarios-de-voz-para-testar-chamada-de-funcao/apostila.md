# AudioFC: 1.000 cenários de voz para testar chamada de função

_2026-12-04 · noticia_

Esta apostila explica o AudioFC v1.0, um benchmark que mede se um modelo de voz transforma um pedido falado na chamada de função certa, com os argumentos certos. Você vai entender como cada cenário é montado, o que conta como acerto e por que o resultado por tipo de tarefa importa mais do que a média geral. Também vai aprender a ler os números divulgados, as armadilhas comuns e como testar o seu próprio caso com o conjunto de dados aberto.

## O fato

Em 2 de dezembro de 2026, a Liquid AI apresentou o AudioFC v1.0, um benchmark para avaliar chamada de função a partir de fala. São 1.000 cenários em inglês. O teste verifica se o modelo transforma pedidos falados nas chamadas de ferramenta certas, com os argumentos certos, e se reconhece quando deve fazer uma pergunta de esclarecimento ou explicar que não pode ajudar.

Segundo o anúncio, o LFM3-Audio-2B alcançou mais de 58,1% de acerto geral, com 20 ferramentas candidatas em cada cenário. Ele ficou em segundo lugar entre os nove modelos comparados, atrás apenas do Gemma 4 E4B IT (8B), que tem quatro vezes mais parâmetros.

## Por que isso importa

Chamada de função é o mecanismo em que o modelo deixa de só responder com texto e passa a escolher uma função de uma lista disponível, preenchendo os valores que ela exige. Um assistente de voz depende disso para agir: abrir um app, consultar um dado, enviar uma mensagem. Se o modelo escolhe a função errada ou inventa um valor, a ação sai errada mesmo que a frase tenha sido entendida.

Pedidos falados são diferentes de instruções escritas. A pessoa pode citar algo que disse antes, esquecer um detalhe ou mudar de ideia no meio da frase. O modelo precisa converter tudo isso na chamada certa.

Os assistentes de voz costumam rodar no próprio aparelho, o que impõe um limite de tamanho. Por isso o anúncio compara apenas modelos com menos de 11B de parâmetros no total. Nesse cenário, o equilíbrio entre tamanho e acerto é o que decide se o modelo serve para o produto.

## O que o teste exige de um modelo

Em cada cenário, o modelo recebe 20 ferramentas candidatas e precisa escolher a certa. Depois, preenche os argumentos a partir do que foi dito na conversa, sem inventar valores que o usuário não forneceu. Em alguns cenários, a resposta correta não é uma chamada: é perguntar antes de agir, pedir confirmação ou recusar o pedido.

Exemplo: imagine que o usuário diz uma frase que depende de algo mencionado duas falas antes. O modelo que apenas pega a última frase pode escolher a ferramenta certa e ainda assim errar o argumento, porque ignorou o contexto. O teste pega esse tipo de erro, que é o mais difícil de notar porque a escolha parece razoável.

## Como os cenários são construídos

Os cenários do AudioFC foram gerados a partir de definições estruturadas de ferramentas e de especificações explícitas de cada tarefa. Cada argumento esperado precisa ter base no pedido, na conversa ou em um resultado simulado de ferramenta. Ou seja, o valor que o modelo deve preencher está ancorado em algo que aparece no cenário, e não em uma suposição.

Antes de entrar no teste, os cenários passaram por verificações automáticas de esquema e de consistência, por revisões feitas com modelos e por auditorias repetidas. Esse processo existe para reduzir erros no próprio gabarito, que contaminariam a nota de todos os modelos.

## As oito tarefas e os seis domínios

![O AudioFC cobre oito tarefas, seis domínios e 181 funções diferentes.](figuras/05-as-oito-tarefas-e-os-seis-dominios.png)

_O AudioFC cobre oito tarefas, seis domínios e 181 funções diferentes._

O AudioFC cobre oito tarefas em seis domínios, com 181 funções diferentes. As tarefas incluem chamadas únicas e paralelas, feitas a partir de uma ou de várias falas do usuário; chamadas sequenciais, em que uma função usa o resultado da anterior; e pedidos que exigem esclarecimento ou confirmação.

Essa variedade é a razão de o teste não se resumir a um número. Um modelo pode se sair bem em chamadas isoladas e cair muito quando a tarefa depende de passos encadeados.

## Por que as chamadas sequenciais pesam tanto

Em uma chamada sequencial, a segunda função só pode ser montada depois que a primeira devolve um resultado. Se o modelo erra o encadeamento, a cadeia inteira falha. Por isso esse tipo de cena expõe fraquezas que a média geral esconde.

No anúncio, o LFM3-Audio-2B passa de 55% nesse tipo de cena, enquanto cinco dos outros oito modelos ficam em 4% ou menos. A diferença aparece justamente onde o encadeamento é necessário, e não em todas as cenas.

## Como um cenário passa ou falha

Um cenário só passa se todas as chamadas e respostas esperadas estiverem corretas. Não há crédito parcial por acertar só parte da sequência. Essa regra torna o teste mais rigoroso e também mais útil para o desenvolvedor, porque o erro fica localizado.

A correção é feita de duas formas. O código confere nomes de ferramenta, esquema dos argumentos, identificadores e valores numéricos. Já as partes que podem ser escritas de maneiras diferentes, como mensagens redigidas, perguntas de esclarecimento e recusas, são avaliadas por um modelo juiz, o GPT-5.4.

## Os números

![Média do LFM3-Audio-2B: mais de 58,1% de acerto geral nos 1.000 cenários em inglês.](figuras/08-os-numeros.png)

_Média do LFM3-Audio-2B: mais de 58,1% de acerto geral nos 1.000 cenários em inglês._

Os números abaixo vêm do anúncio. Cada um vale só no recorte em que foi medido, e a leitura precisa respeitar esse recorte.

- Mais de 58,1% de acerto geral: média do LFM3-Audio-2B no conjunto de 1.000 cenários em inglês, com 20 ferramentas candidatas por cenário. Não mostra o desempenho em outros idiomas nem com outro número de ferramentas.
- Segundo lugar entre nove modelos: a comparação inclui apenas modelos com menos de 11B de parâmetros no total. Quem está acima é o Gemma 4 E4B IT (8B), com quatro vezes mais parâmetros, segundo o anúncio.
- Mais de 55% em chamadas sequenciais: resultado do LFM3-Audio-2B nesse tipo de cena, que é uma parte do teste e não a média.
- Cinco de oito modelos com 4% ou menos nas chamadas sequenciais: mostra que o encadeamento é um ponto de falha para a maioria dos modelos comparados naquele teste.
- 1.000 cenários, 8 tarefas, 6 domínios e 181 funções: o tamanho e a diversidade do conjunto. Dizem o que foi coberto, não o quanto um assistente real acertaria.

## O que muda para você

Se você monta um assistente de voz, a média geral serve como primeira triagem, mas não basta para decidir. O que importa é saber em quais tipos de cena o modelo tropeça, porque é ali que o usuário vai sentir o erro.

Exemplo: imagine que você está escolhendo entre dois modelos pequenos para rodar no aparelho do cliente. Um tem acerto geral parecido com o outro, mas falha muito em pedidos que dependem de uma ação anterior. Se o seu produto faz esse tipo de encadeamento, a média esconde justamente o problema que você precisa evitar.

Para quem só acompanha IA, o ganho é entender que um resultado de benchmark tem um recorte: uma língua, um conjunto de cenários, um tamanho de modelo e um tipo de tarefa.

## O que fazer hoje

![Quatro passos para testar seu modelo no AudioFC, até comparar os erros por tipo de tarefa.](figuras/10-o-que-fazer-hoje.png)

_Quatro passos para testar seu modelo no AudioFC, até comparar os erros por tipo de tarefa._

1. Abra a página do conjunto de dados do AudioFC no Hugging Face. O resultado esperado é ver os cenários disponíveis para consulta e download.
2. Liste os pedidos falados do seu produto que dependem de mais de uma ferramenta ou de um dado mencionado antes. O resultado esperado é uma lista curta dos casos mais exigentes, para testar primeiro.
3. Rode o seu modelo nos cenários, usando o código do AudioFC no GitHub da Liquid4All. O resultado esperado é um relatório de acerto separado por tipo de tarefa, e não só uma nota geral.
4. Compare o erro do seu modelo em chamadas isoladas e em chamadas sequenciais. O resultado esperado é saber se o problema está na escolha da ferramenta, no preenchimento dos argumentos ou no encadeamento.

## O que conferir

- A média geral esconde diferenças entre os tipos de tarefa. Antes de escolher um modelo, confira o resultado de cada tipo que o seu produto usa.
- O teste é em inglês. Um resultado aqui não prova que o modelo acerta do mesmo modo em português ou em outros idiomas.
- O número de ferramentas candidatas muda a dificuldade. O resultado de 20 ferramentas por cenário não se transfere automaticamente para um catálogo maior ou menor.
- Mensagens redigidas, perguntas de esclarecimento e recusas são avaliadas por um modelo juiz. Nesses casos, vale uma revisão humana antes de tirar conclusões finas.
- Fato: os números e as afirmações acima são do anúncio da Liquid AI. Hipótese: que o seu caso real vá se comportar como o benchmark. Só um teste com os seus próprios pedidos responde essa pergunta.
- Comparações valem só entre modelos do mesmo recorte. O anúncio compara modelos com menos de 11B de parâmetros no total; um modelo maior não entra nessa mesma comparação.

## Glossário

- Benchmark: teste padronizado com um conjunto fixo de casos, usado para comparar modelos.
- Chamada de função: ação em que o modelo escolhe uma função disponível e preenche os valores que ela exige.
- Argumento: valor que é passado a uma função, como um nome, uma data ou uma quantidade.
- Ferramenta candidata: função disponível para o modelo escolher em um cenário.
- Chamada sequencial: chamada que depende do resultado de uma chamada anterior.
- Pergunta de esclarecimento: pergunta que o modelo faz antes de agir, quando o pedido está incompleto ou ambíguo.
- Parâmetros: os pesos internos de um modelo. Quanto mais parâmetros, em geral maior e mais pesado ele é.
- Modelo juiz: modelo que avalia respostas que podem ser escritas de muitas formas, como mensagens e recusas.
- On-device: modelo que roda no próprio aparelho, sem enviar o pedido para um servidor.

## Para onde ir depois

- Leia a página do blog da Liquid AI sobre o AudioFC, intitulada AudioFC: Evaluating Function Calling from Speech, para ver a descrição completa do benchmark.
- Baixe o conjunto de dados AudioFC no Hugging Face e teste um caso do seu produto.
- Estude o código do AudioFC no GitHub da Liquid4All e rode a avaliação com o seu modelo.
- Depois do primeiro teste, repita a medição com pedidos novos e compare os resultados por tipo de tarefa.
