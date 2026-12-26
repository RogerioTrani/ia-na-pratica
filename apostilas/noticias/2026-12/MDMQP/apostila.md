# Seu agente abre a ferramenta errada e você paga por isso

_2026-12-26 · noticia_

A Cloudflare lançou o Clef 2 em 11 de dezembro de 2026, o segundo geração dos seus modelos de decisão no Workers AI. Ele não escreve texto longo nem executa ferramenta sozinho: recebe perguntas que você define antes e devolve a probabilidade de cada alternativa permitida. Nesta apostila você entende o que é um modelo de decisão, como ler as duas réguas do anúncio (Decision Score e accuracy) sem confundi-las, o que o Clef 2 ganhou e onde ele perdeu para o Clef anterior, quanto custa e quão rápido ele responde. Você também sai daqui sabendo migrar uma integração Clef existente em dois campos, copiar a chamada pronta do anúncio e montar um piloto de triagem que mede os erros cometidos com confiança alta antes de automatizar qualquer coisa.

## O fato

![Clef e Clef-flash em outubro; Clef 2 no Workers AI em 11 de dezembro de 2026.](figuras/01-o-fato.png)

_Clef e Clef-flash em outubro; Clef 2 no Workers AI em 11 de dezembro de 2026._

Em 11 de dezembro de 2026, a Cloudflare anunciou o @cf/cloudflare/clef-2 no Workers AI. Ele é a segunda geração dos modelos de decisão de código aberto da empresa: em outubro, a Cloudflare lançou o Clef e o Clef-flash. O anúncio descreve o Clef 2 como o modelo de decisão mais preciso que a empresa tem até então, mais preciso que o Clef em benchmarks de classificação, raciocínio e chamada de ferramentas, mais rápido em quase todos os benchmarks e até 2,7 vezes mais rápido em entradas longas, pelo mesmo preço.

O modelo é multimodal: Lê texto, JSON e imagens, e responde todas as perguntas que você faz sobre eles em uma única passada. Os pesos abertos estão publicados no Hugging Face sob licença Apache 2.0, no endereço huggingface.co/Cloudflare/clef-2.

Uma coisa que o anúncio mede e que vale ficar clara desde já: as notas que aparecem em comparativos de modelo de decisão não são uma só. Há uma régua que premia acerto e pune erro dito com segurança, chamada Decision Score, e há a métrica simples de acerto (accuracy). Um mesmo modelo pode ter notas diferentes nas duas, e misturar as duas leva a conclusões erradas. A apostila separa as duas em seções próprias.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## O que é um modelo de decisão

Um modelo de decisão não é um assistente que conversa. Ele é uma peça de software que responde um conjunto de perguntas que o programador escreve antes, e devolve para cada pergunta a probabilidade das alternativas permitidas. Não é um agente que sai executando ferramenta por conta própria: quem decide chamar a ferramenta, com qual parâmetro e com que consequência continua sendo o seu código, que lê a resposta do modelo e age.

Essa divisão existe porque a parte difícil de automatizar raramente é escrever. É julgar na hora certa: este pedido entra na fila automática ou vai para uma pessoa? Esta mensagem é phishing ou é um cliente reclamando? Este chamado é de segurança ou é dúvida de nota fiscal? São perguntas de classificação com alternativas fechadas, e é para elas que um modelo de decisão foi desenhado. Ele devolve número, não parágrafo, e número você trata com lógica determinística.

Na prática, o padrão de uso é: Você monta o estado da situação (o texto, o JSON, as imagens), escreve as perguntas com as alternativas, chama o modelo e recebe probabilidades. Se a probabilidade de uma alternativa passar do limite que você definir, sua aplicação executa aquela ação. Se não passar, você encaminha para revisão humana. O modelo não decide sozinho; ele fornece a medida que a sua regra usa.

O Clef 2 faz isso lendo texto, JSON e imagens na mesma requisição e respondendo todas as perguntas de uma vez, o que importa porque elimina a necessidade de fazer uma chamada por pergunta.

Fonte: <https://developers.cloudflare.com/workers-ai/models/clef-2/>

## O que mudou no Clef 2

Quatro mudanças vêm com o lançamento. A primeira é a base do modelo: o Clef 2 é construído sobre um novo Qwen4 em arquitetura de mistura de especialistas, e o anúncio reporta ganhos grandes sobre o Clef em classificação, raciocínio e chamada de ferramenta. Mistura de especialistas é uma arquitetura em que o modelo tem vários subconjuntos de parâmetros e ativa só alguns deles para cada entrada, o que costuma permitir capacidade maior sem custo proporcional de cálculo.

A segunda é velocidade: O Clef 2 responde em cerca de 100 ms numa requisição típica e chega a ser 2,7 vezes mais rápido que o Clef em entradas longas. A terceira é multimodalidade ampliada: assim como o Clef, ele lê imagens junto com texto e JSON, mas agora aceita até 32 imagens por requisição, contra 4 no Clef. Isso permite perguntar sobre um conjunto inteiro de fotos de produto, páginas de documento ou capturas de tela em uma chamada só.

A quarta é o que não mudou: O Clef 2 usa a mesma API do Clef e custa o mesmo, 0,24 dólar por milhão de tokens de entrada, sem cobrança pelos tokens de resposta. Para quem já usa o Clef, isso significa que a proposta do Clef 2 é troca de geração, não troca de integração.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## A régua Decision Score

O Decision Score é a régua que a Cloudflare usou para comparar o Clef 2 com os modelos de decisão de OpenAI, Microsoft e Google. Ela vai de 0 a 100 e não é contagem de acerto. A régua premia resposta correta e pune erro cometido com alta confiança. É uma escolha de projeto deliberada, porque o vício clássico de sistema com agente é seguir firme numa ferramenta que ele não devia abrir: um erro com pouca confiança pesa menos; um dito com segurança é o que a régua pune.

Por isso, dois sistemas podem ter a mesma taxa de acerto e notas muito diferentes nessa régua. O que separa um do outro é o comportamento nos casos em que ele está seguro e errado. Se o seu produto depende de saber quando o agente deve se calar e pedir uma pessoa, essa é a régua que mais se parece com a sua operação.

O que o número não diz: Ele não é porcentagem de acerto, não é economia em dinheiro e não é promessa de desempenho no seu caso. É o resultado do modelo naquele conjunto de teste, naquele conjunto de alternativas, naquela régua. Um 99,5 quer dizer que o modelo quase nunca errou com confiança, no teste.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Os números do When2Call

O When2Call é o teste de quando chamar ferramenta, e é o que mais se parece com a situação real de um agente: dado um contexto, decidir se vale abrir uma ferramenta ou não. Ele aparece na comparação com duas métricas diferentes, e os dois números contam histórias diferentes.

Na régua de confiança, o Decision Score, o Clef anterior marcou 77,2 e o Clef 2 chegou a 99,5. São pontos em uma escala de 0 a 100, não pontos percentuais de acerto. Na métrica de acerto puro (accuracy), o Clef 2 marcou 96,7% e o Clef anterior, 72,5%. Nessa bateria de acerto puro, o Clef 2 foi o melhor dos modelos testados na tabela do anúncio.

- When2Call · Decision Score: Clef 2 com 99,5 contra 77,2 do Clef.
- When2Call · accuracy: Clef 2 com 96,7% contra 72,5% do Clef. Aqui é percentual simples de decisões certas sobre quando chamar, sem peso de confiança.
- When2Call · accuracy dos demais modelos na mesma tabela: Clef-flash 65,3, Jev 1.14 81,7, Perplexity Decider v1.3 91,2, Liquid d1.3-ultra 92,9 e Baseten Bison 1 94,0. O Clef 2, com 96,7, fica acima de todos.
- Quando cites um desses números, diga qual régua é: 99,5 e 77,2 são Decision Score; 96,7 e 72,5 são percentual de acerto.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Os rivais na mesma régua e nos outros dois testes

![Decision Score no When2Call: Clef 2 com 99,5 e Microsoft Decision 1.1 com 95,1.](figuras/06-os-rivais-na-mesma-regua-e-nos-outros-do.png)

_Decision Score no When2Call: Clef 2 com 99,5 e Microsoft Decision 1.1 com 95,1._

Na régua de confiança, o Clef 2 foi comparado com os modelos de decisão das grandes empresas em três benchmarks. Cada nota é de um modelo específico, não da empresa inteira, e cada número é resultado daquele produto naquele conjunto.

No When2Call, o Clef 2 fez 99,5. O Microsoft-Decision-1.1 ficou em 95,1, o Google Gemini Decision 1 em 80,5 e o OpenAI GPT-6 Luna (Decisions) em 79,5. A vantagem sobre o segundo colocado é de 4,4 pontos: é liderança, mas não é uma diferença que sozinha justifique troca de fornecedor. Nos outros dois testes da régua, o Clef 2 também lidera.

Vale registrar como a comparação foi feita: a Cloudflare mediu o Clef 2 no conjunto de testes público de cada benchmark. As notas dos outros modelos são resultados publicados nos mesmos conjuntos de teste e nas mesmas métricas.

- When2Call · Decision Score: Clef 2 99,5; Microsoft-Decision-1.1 95,1; Google Gemini Decision 1 80,5; OpenAI GPT-6 Luna (Decisions) 79,5; Clef 77,2.
- EvalSafe-O*NET · Decision Score: Clef 2 95,2; Microsoft-Decision-1.1 88,8; Google Gemini Decision 1 87,1; OpenAI GPT-6 Luna (Decisions) 85,2; Clef 85,7.
- HLE · Decision Score: Clef 2 60,1; Google Gemini Decision 1 48,7; Microsoft-Decision-1.1 46,1; OpenAI GPT-6 Luna (Decisions) 42,6; Clef 42,6.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Onde ele abriu mais vantagem

Além da régua de confiança, o anúncio traz uma lista curta de benchmarks de decisão em que o Clef 2 foi medido lado a lado com o Clef, o Clef-flash, o Jev 1.14, o Perplexity Decider v1.3, o Liquid d1.3-ultra e o Baseten Bison 1. Segundo o anúncio, o Clef 2 pontua acima do Jev 1.14 em todos os benchmarks dessa lista e acima dos outros três na maioria deles. As maiores vantagens ficam em classificação e em raciocínio.

Classificação é o terreno mais forte. PhishNChips, que mede reconhecer phishing, sai de 79,4 no Clef para 99,8 no Clef 2. Amazon ESCI, que classifica a correspondência entre produto e consulta, sai de 57,4 para 72,9. São dois saltos grandes, em casos em que errar tem custo direto: uma mensagem de phishing aceita ou um produto classificado errado.

Raciocínio também subiu muito. Em MMLU-Pro, o Clef 2 fez 91,0 contra 66,0 do Clef; em MuSR, 94,9 contra 83,8. Em chamadas de ferramenta, varia: When2Call de 72,5 a 96,7, API-Bank de 91,9 a 94,9 (accuracy) e ToolRet de 69,1 a 65,3. Em intenção, CLINC150+OOS: 99,0 contra 97,4 (macro-F1).

- PhishNChips · accuracy: 99,8 no Clef 2 contra 79,4 no Clef e 83,8 no Jev 1.14.
- Amazon ESCI · macro-F1: 72,9 no Clef 2 contra 57,4 (Clef, Clef-flash) e 57,2 (Jev 1.14).
- MMLU-Pro · accuracy: 91,0 no Clef 2 contra 66,0 no Clef.
- MuSR · accuracy: 94,9 no Clef 2 contra 83,8 no Clef.
- BFCL · case exact: 99,4 no Clef 2 contra 98,5 no Clef e 98,8 no Clef-flash.
- API-Bank · accuracy: 94,9 no Clef 2 contra 91,9 no Clef.
- BANKING77 · macro-F1: 96,0 no Clef 2 contra 94,1 no Clef.
- CLINC150+OOS · macro-F1: 99,0 no Clef 2 contra 97,4 no Clef.
- Macro-F1 é a média da nota de cada classe, sem pesar as classes mais frequentes; serve para tarefas em que algumas categorias aparecem muito menos que outras.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Onde ele não subiu

Duas regressões aparecem na tabela, e as duas envolvem recuperação de candidatos em listas longas. No ToolRet, que mede se o modelo acha a ferramenta certa numa lista grande de candidatos, o Clef 2 fez 65,3 e ficou atrás dos 69,1 do Clef anterior. No BRIGHT, busca de documentos, ficou em 47,2 contra 47,5 do Clef. Nos dois, a métrica é a nDCG@10, que mede a ordenação dos dez primeiros resultados, e não percentual de busca certa. Recuperar candidato em lista longa ainda não é ponto forte do Clef 2: se o seu gargalo é ranquear uma lista grande de itens, a geração nova não resolve isso por si só.

O contraponto vem de outra avaliação, e é diretamente relevante para quem monta atendimento. Nos fluxos de negócio da TypeSafe, o Clef 2 teve a melhor nota em três dos quatro, mas no fluxo de atendimento ao cliente ele ficou atrás: 74,5, contra 76,3 do Clef anterior e 78,3 do Jev 1.14. Ou seja, na tarefa de atender cliente, o modelo novo não ganhou da versão antiga na medição publicada.

Há ainda um caso em que a geração anterior e concorrentes ficam acima: no benchmark Home appliances, o Clef 2 fez 87,5 e o Clef-flash fez 97,7, com o Baseten Bison 1 em 100,0. É um lembrete de que 'mais preciso' no anúncio é uma média de lista, não uma vitória em cada linha.

- ToolRet · nDCG@10: Clef 2 65,3 contra Clef 69,1. Regressão do modelo novo sobre o anterior.
- BRIGHT · nDCG@10: Clef 2 47,2 contra Clef 47,5. Empate técnico para baixo.
- NDCG@10 mede a qualidade da ordenação dos dez primeiros resultados retornados; não é porcentagem de acerto e não é comparável às notas de accuracy ou de Decision Score.
- Customer service (fluxo da TypeSafe): Clef 2 74,5, Clef 76,3, Jev 1.14 78,3. O Clef 2 perdeu aqui.
- Home appliances · case exact: Clef 2 87,5, Clef-flash 97,7, Baseten Bison 1 100,0.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## A avaliação de fluxos de negócio

Os benchmarks medem o modelo numa prova isolada. A avaliação de fluxos da TypeSafe, aberta e citada no anúncio, pergunta outra coisa: as respostas do modelo levam um fluxo de negócio real às mesmas ações que respostas de referência de grandes modelos de linguagem levariam? É mais perto do que você faz no dia a dia, porque o fluxo tem sequência, contexto e consequência.

Nessa avaliação, o Clef 2 tem a melhor nota em três dos quatro fluxos e melhora o Clef em cerca de 7 a 9 pontos em cada um deles. O quarto é o de atendimento, em que ele fica atrás, como já visto. A ressalva de método importa: a Cloudflare mediu o Clef 2; dos outros, as notas são resultados publicados nos mesmos conjuntos e métricas, menos a do Jev 1.14 nos fluxos, que a Cloudflare rodou no harness aberto da TypeSafe.

- Invoice processing: Clef 2 72,2, Clef 64,7, Jev 1.14 71,1.
- Customer service: Clef 2 74,5, Clef 76,3, Jev 1.14 78,3.
- Security incidents: Clef 2 71,7, Clef 62,9, Jev 1.14 60,8.
- Agent trace observability: Clef 2 75,2, Clef 68,5, Jev 1.14 71,6.
- A nota mais alta de cada fluxo é a melhor nota do modelo naquele fluxo, não uma nota geral do modelo.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Preço, tokens, imagens e o Clef-omni

O preço do Clef 2 é 0,24 dólar por milhão de tokens de entrada, e o que ele devolve não é cobrado. Isso muda a conta em relação a modelos que cobram pela saída: aqui, quanto mais detalhada a sua pergunta e quanto maior o volume de texto que você envia na entrada, mais você paga, e a resposta em si é gratuita. Para um modelo de decisão, que devolve probabilidades curtas, isso significa que o custo é dominado pela entrada.

As imagens entram nessa conta. Elas são tokenizadas do mesmo jeito que no Clef e contam como tokens de entrada faturáveis, junto com as perguntas. O contexto de 65.536 tokens também limita a requisição. Por isso, o limite de 32 imagens é teto de quantidade, não capacidade independente do tamanho total: 32 capturas de tela grandes podem estourar o contexto muito antes de chegar a 32.

O mesmo vale para o modo de resposta. Se a sua pergunta vale para o conjunto, cabem até 32 imagens na requisição. Se você quer uma resposta separada para cada imagem, o teto cai para 12 imagens por requisição. O Clef parava em 4 nos dois casos.

Clef 2 não aceita áudio nem vídeo. Para esse tipo de entrada existe o Clef-omni, que é um modelo diferente: ele aceita até quatro áudios e dois vídeos por requisição e custa 0,15 dólar por milhão de tokens de entrada. Isso é outra chamada, com outro modelo e outro preço, separada das opções de configuração do Clef 2.

- Entrada: 0,24 dólar por milhão de tokens no Clef 2; saída: sem cobrança.
- Contexto máximo da requisição: 65.536 tokens, somando texto, JSON, imagens e perguntas.
- Imagens: Até 32 por requisição quando a pergunta vale para o conjunto; até 12 quando você quer uma resposta separada por imagem.
- Clef-omni: Até 4 áudios e 2 vídeos por requisição, a 0,15 dólar por milhão de tokens de entrada.
- Antes de estimar custo, conte os tokens de entrada da sua requisição típica: é essa parte que é faturada.

Fonte: <https://developers.cloudflare.com/workers-ai/models/clef-2/>

## Velocidade: o que os números significam

O Clef 2 responde em cerca de 100 ms numa requisição típica. O anúncio avisa que o tempo depende do tamanho da entrada, do número de perguntas e da carga, e manda medir no seu próprio trabalho. Então os 100 ms são uma referência de requisição típica, não uma promessa de latência para toda chamada.

Nos benchmarks com as entradas mais longas, como catálogos de ferramentas, documentos e candidatos de recuperação, o Clef 2 vai de 1,9 a 2,7 vezes mais rápido que o Clef. Os números da tabela são medianas de tempo de resposta para as mesmas requisições nos dois modelos, o que torna a comparação justa: mesmo pedido, medido duas vezes.

A leitura prática: Se a sua entrada é curta e o volume é baixo, a diferença entre os dois modelos pode ser irrelevante para você. Se a sua entrada é longa, com catálogo de ferramentas ou documento grande colado na chamada, a ganho de tempo é o motivo mais forte para migrar, porque latência em cadeia se multiplica quando o agente faz várias chamadas.

- ToolRet: 677 ms no Clef 2 contra 1.802 ms no Clef, cerca de 2,7 vezes mais rápido.
- BRIGHT: 1.009 ms contra 2.429 ms, 2,4 vezes mais rápido.
- API-Bank: 473 ms contra 1.215 ms, 2,6 vezes mais rápido.
- CLINC150+OOS: 238 ms contra 593 ms, 2,5 vezes mais rápido.
- BANKING77: 147 ms contra 326 ms, 2,2 vezes mais rápido.
- PhishNChips: 109 ms contra 201 ms, 1,8 vezes mais rápido.
- MMLU: 93 ms contra 99 ms, 1,1 vez mais rápido.
- São medianas das mesmas requisições nos dois modelos; a duração típica de cerca de 100 ms não vale para toda chamada.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Como migrar uma integração Clef para o Clef 2

Migrar é trocar duas coisas: O identificador do modelo e o seletor. O resto do contrato não muda. Os tipos de pergunta, o limite de 64 perguntas por requisição e o formato da resposta ficam iguais, e a chamada funciona pelo binding do Workers AI, com env.AI.run(), ou pela REST API em /ai/run, com AI Gateway disponível no caminho. Quem liga a ferramenta escolhida à decisão devolvida pelo modelo continua sendo o seu código.

1. Troque o identificador do modelo para @cf/cloudflare/clef-2. Resultado esperado: a chamada passa a apontar para a segunda geração em vez do Clef.
2. Defina o seletor do modelo como clef-2. Resultado esperado: o par identificador e seletor coerente, como no bloco de código desta apostila.
3. Não mexa nas suas perguntas. Os tipos noul, choice e score continuam os mesmos, o limite de 64 perguntas continua o mesmo e o formato da resposta não muda. Resultado esperado: o código que lê a resposta continua funcionando sem alteração.
4. Se você usa REST em vez do binding, aponte para /ai/run com o mesmo corpo. Resultado esperado: a mesma requisição funcionando fora do runtime do Workers.
5. Confira o tamanho da requisição antes de subir: imagens contam como tokens de entrada e o contexto de 65.536 tokens limita o pedido. Resultado esperado: nenhuma requisição estourando o contexto por acumular imagens.
6. Se o seu caso envolve áudio ou vídeo, encaminhe essa parte para o Clef-omni. Resultado esperado: nenhuma chamada de áudio caindo no Clef 2.
7. Rode a integração nova em paralelo com a antiga, comparando as decisões nos mesmos casos. Resultado esperado: você vê se o modelo novo erra em algum dos seus fluxos antes de cortar a versão anterior.

```
const response = await env. AI . run ( "@cf/cloudflare/clef-2" , { model: "clef-2" , state: "A seller listing with photos of the item from several angles." , images: [ "data:image/jpeg;base64,<front>" , "data:image/jpeg;base64,<back>" , "data:image/jpeg;base64,<label>" , ], questions: { matches_title: { type: "noul" , instructions: "Do the photos show the item described in the listing title?" , }, condition: { type: "choice" , instructions: "What condition is the item in?" , criteria: { new: "New, unused, with original packaging" , like_new: "Used, with no visible wear" , used: "Used, with visible wear" , damaged: "Damaged or missing parts" , }, }, }, });
// response.answers.matches_title.noul -> probability the photos match
// response.answers.condition.choice -> highest-probability condition
```

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Exemplo: as fotos do anúncio

O bloco de código acima é o exemplo que o anúncio traz, e vale destrinchar porque ele mostra o formato de uso inteiro. Imagine que um vendedor publica um anúncio com fotos do item tiradas de vários ângulos. Você quer duas coisas saber: se as fotos mostram mesmo o item descrito no título, e em que condição o item está.

O campo state descreve a situação em texto: "A seller listing with photos of the item from several angles." As imagens vão na lista images, em base64. As perguntas vão no objeto questions, cada uma com um nome, um tipo e uma instrução.

A primeira pergunta, matches_title, é do tipo noul, que devolve a probabilidade de a afirmação da instrução ser verdadeira. Aqui ela responde se as fotos mostram o item do título. A segunda, condition, é do tipo choice, e recebe a lista de alternativas dentro de criteria: novo, como novo, usado com desgaste visível e danificado. O modelo devolve a probabilidade de cada uma e a de maior valor é a condição indicada.

Na leitura da resposta, o caminho é response.answers.matches_title.noul para a probabilidade de as fotos corresponderem ao título, e response.answers.condition.choice para a condição de maior probabilidade. Imagine que você configure sua regra assim: se a condição de maior probabilidade for danificado e a probabilidade de correspondência com o título for baixa, o anúncio não vai para publicação automática, vai para revisão. Essa regra é sua; o modelo só forneceu os dois números.

O terceiro tipo de pergunta, score, também existe e continua disponível na migração. Juntas, as três cobrem a maioria dos casos de triagem: afirmar ou negar algo, escolher entre alternativas fechadas e dar uma nota.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## O que muda para você

Para quem mantém um fluxo de atendimento ou de triagem, o ganho não está em escrever melhor. Está em ter uma medida de quando o agente deve abrir uma ferramenta e quando deve passar o caso adiante. Antes, essa regra era escrita no improviso, com seletor e palavra-chave, e ninguém media quantas vezes ela errava com convicção.

Imagine a triagem de pedidos de clientes que já existe na sua operação. Hoje, alguém lê e classifica. Com um modelo de decisão na frente, o modelo recebe o texto do pedido e responde perguntas fechadas: é dúvida de cobrança ou é incidente? Tem tom de reclamação formal ou é pergunta simples? Pode ser resolvido automaticamente? Você escreve a regra de encaminhamento em duas linhas e o modelo fornece as probabilidades que a regra consome.

O que muda no seu trabalho é o lugar da sua atenção: em vez de revisar cada caso, você passa a revisar os casos em que o modelo esteve seguro e errado, e os casos em que ele pediu uma pessoa. É esse conjunto que diz se a automação está pronta para crescer.

Um cuidado direto vem da medição publicada: no fluxo de atendimento ao cliente da TypeSafe, o Clef 2 fez 74,5 contra 76,3 do Clef anterior e 78,3 do Jev 1.14. Se o seu gargalo é atendimento, a geração nova pode não melhorar essa tarefa específica; trate-a como hipótese a testar no seu caso, ainda sem resultado confirmado.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## O que fazer hoje

O caminho abaixo parte do que o anúncio descreve e do que a avaliação de fluxos mostra. Ele serve para quem já tem um fluxo de decisão hoje e quer medir se um modelo de decisão ajuda antes de automatizar.

1. Escolha uma triagem que você já faz hoje, um pedido de cliente entrando, por exemplo. Resultado esperado: um fluxo concreto, com entrada e saída conhecidas, em vez de uma ideia genérica.
2. Escreva a regra da triagem em duas linhas: Isto o agente resolve sozinho, aquilo vai para uma pessoa. Resultado esperado: a política de decisão explícita, que é o que o modelo vai alimentar.
3. Escreva as perguntas do modelo em tipos fechados, usando noul, choice ou score, dentro do limite de 64 perguntas por requisição. Resultado esperado: um conjunto de perguntas com alternativas que a sua regra consegue consumir.
4. Monte o piloto para decidir sem executar a consequência de verdade: o modelo responde, sua aplicação registra a decisão, mas nada é enviado, cobrado ou apagado. Resultado esperado: nenhum efeito colateral durante a medição.
5. Meça duas coisas: Os erros cometidos com confiança alta e os casos em que o modelo pede encaminhamento para uma pessoa. Resultado esperado: os dois números que mostram se a automação está segura, e não só correta em média.
6. Teste casos fáceis e casos ambíguos antes de automatizar. Resultado esperado: você vê onde a fronteira da regra fica frouxa.
7. Compare com a versão anterior do modelo nos mesmos casos, e não só com o esperado. Resultado esperado: uma resposta honesta para a pergunta 'trocar vale a pena?', inclusive quando a resposta for não.
8. Se o seu caso envolve listas longas de candidatos, meça a recuperação separadamente. Resultado esperado: você sabe que ToolRet e BRIGHT são os pontos em que o Clef 2 não ganhou do Clef.
9. Só então ligue a ferramenta escolhida à decisão, no seu código. Resultado esperado: automação em produção com base em medição própria e não em nota de benchmark.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## O que conferir antes de confiar

As notas do anúncio são resultados de benchmarks, medidas em conjunto de teste público, não medição da sua operação. A Cloudflare mediu o Clef 2 nesses conjuntos; as notas dos outros modelos são resultados publicados nos mesmos conjuntos e métricas, com a exceção do Jev 1.14 nos fluxos da TypeSafe, que a Cloudflare rodou com o harness aberto da ferramenta. Isso não invalida a comparação, mas define o recorte de cada número.

Cada nota é de um modelo específico. Microsoft-Decision-1.1, Google Gemini Decision 1 e OpenAI GPT-6 Luna (Decisions) são produtos com nome e versão próprios; não se estende o número deles para a empresa nem para todos os modelos dessa empresa. Da mesma forma, 'mais preciso que o Clef' não significa mais preciso em cada benchmark: ToolRet e BRIGHT mostram o contrário.

A latência típica de cerca de 100 ms não é promessa para toda chamada. Ela depende do tamanho da entrada, do número de perguntas e da carga, e o próprio anúncio manda medir no seu trabalho. O mesmo vale para o preço: 0,24 dólar por milhão de tokens de entrada sem cobrança de saída só faz sentido se você souber quantos tokens de entrada cada requisição sua consome, com imagens contadas.

Trate como hipótese tudo que o benchmark não cobre: comportamento no seu fluxo, com a sua linguagem, no seu volume, na sua carga de casos ambíguos. A revisão humana entra nesses dois pontos: nos casos em que o modelo responde com confiança e erra, e nos casos em que ele encaminha para uma pessoa. É onde a automação deixa de ser segura.

Outro limite prático: As imagens contam como tokens de entrada e o contexto de 65.536 tokens limita a requisição. Um lote de 32 imagens grandes pode falhar por tamanho, não por quantidade. E áudio e vídeo simplesmente não entram no Clef 2; esse caminho é do Clef-omni, com limites próprios.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Glossário

- Modelo de decisão: Modelo que responde perguntas definidas antes pelo programador e devolve a probabilidade de cada alternativa permitida, em vez de escrever texto.
- Decision Score: Régua de 0 a 100 que premia resposta correta e pune erro dito com alta confiança; não é porcentagem de acerto.
- Accuracy: Percentual simples de respostas certas; no When2Call, é a proporção de decisões certas sobre quando chamar ferramenta.
- NDCG@10: métrica que avalia a ordenação dos dez primeiros resultados de uma busca; não mede percentual de acerto.
- Macro-F1: Média da nota de cada classe, sem pesar as classes mais frequentes; útil quando algumas categorias são raras.
- Mistura de especialistas (MoE): Arquitetura com vários subconjuntos de parâmetros em que só alguns são ativados por entrada; a base do Clef 2 é um Qwen4 nesse formato.
- Token: Unidade de texto que os modelos contam e cobram; imagens também são convertidas em tokens e contam como entrada.
- Noul: Tipo de pergunta do modelo que devolve a probabilidade de uma afirmação ser verdadeira.
- Choice: Tipo de pergunta que devolve a probabilidade de cada alternativa de uma lista fechada.
- Score: Tipo de pergunta que devolve uma nota.
- Seletor do modelo: Campo da chamada que identifica qual modelo responder; no Clef 2 é clef-2.
- Binding do Workers AI: Forma de chamar o modelo a partir do código com env.AI.run().
- REST API: Chamada HTTP direta, no caminho /ai/run.
- Pesos abertos: Os parâmetros do modelo publicados para download; no Clef 2 estão no Hugging Face sob Apache 2.0.
- Apache 2.0: Licença que permite uso, modificação e distribuição do modelo.
- Medianas de tempo: O valor central dos tempos medidos, menos sensível a picos do que a média.

Fonte: <https://developers.cloudflare.com/workers-ai/models/clef-2/>

## Para onde ir depois

- Escolha hoje o gargalo de decisão que mais te custa e meça essa decisão num caso seu antes de mexer no resto.
- Leia o anúncio oficial do Clef 2 no changelog da Cloudflare para ver a tabela completa de benchmarks e o exemplo de chamada: https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai
- Abra a página do modelo Clef 2 no Workers AI para conferir limites, tipos de pergunta e formato de resposta: https://developers.cloudflare.com/workers-ai/models/clef-2/
- Se você precisa de áudio ou vídeo, vá para a página do Clef-omni: https://developers.cloudflare.com/workers-ai/models/clef-omni/
- Se quiser rodar ou inspecionar o modelo por conta, os pesos estão em https://huggingface.co/Cloudflare/clef-2 sob Apache 2.0.
- Pratique migrando uma integração que você já tem: troque o identificador para @cf/cloudflare/clef-2 e o seletor para clef-2, e rode os dois modelos em paralelo nos mesmos casos.

Fonte: <https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai>

## Além do vídeo

- A API que o Clef e o Clef 2 usam se chama System One; o Clef 2 mantém a mesma API do Clef.
- As chamadas podem passar pelo AI Gateway, tanto pelo binding quanto pela REST API.
- Além dos modelos das grandes empresas, a tabela do anúncio compara o Clef 2 com Clef-flash, Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra e Baseten Bison 1, e o anúncio diz que o Clef 2 pontua acima do Jev 1.14 em todos os benchmarks dessa lista.
- As imagens são tokenizadas do mesmo jeito que no Clef, o que mantém o cálculo de custo previsível entre as duas gerações.
- Na avaliação de fluxos da TypeSafe, o Clef 2 ganha em três dos quatro, com 7 a 9 pontos a mais que o Clef nesses três.
