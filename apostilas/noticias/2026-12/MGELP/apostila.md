# O Grok de 3,6 trilhões já está em treino, sem data

_2026-12-30 · noticia_



## O fato

A SpaceXSI fechou a escolha do modelo que vira o Grok 4.8: o de 1,8 trilhão de parâmetros treinado em loop. A razão vem em uma frase do anúncio, nas palavras da empresa, "far outperformed the 1.7T unlooped", ou seja, ele deixou para trás de longe o candidato de 1,7 trilhão sem loop. O que decidiu a escolha não foi o tamanho: foi a forma de treinar.

Junto da decisão, o anúncio informa três coisas. O 1,8 trilhão já está em RL e continua subindo de desempenho. A empresa pretende soltar pelo menos uma versão beta logo depois do Natal. E o modelo de 3,6 trilhões de parâmetros, também treinado em loop, começou a treinar, é o dobro do escolhido e ainda não tem data.

O Grok é o assistente de IA da SpaceXSI: Conversa, gera imagens, escreve código e devolve respostas com informações da web e do X. Quem usa o serviço hoje continua no Grok 4.7, no site e na API oficial, cuja lista de modelos fica em docs.grok.com. O 4.7 ficou fora dessa disputa entre candidatos.

Há ainda um detalhe que muda a leitura de tudo: os dois candidatos tinham quase o mesmo tamanho. A distância que separou os dois não veio de parâmetros, e sim de uma mudança na receita de treino.

## Por que isso importa

Durante anos, tamanho foi a manchete. Um modelo novo virava notícia pelo número de parâmetros, com a ideia implícita de que mais parâmetros significam mais capacidade, e essa ideia não é falsa, ela só deixou de ser a única variável que importa.

Quem venceu não foi o maior dos dois, e sim o que trabalha de outro jeito. A empresa escreveu o resultado comparando um modelo em loop com um modelo sem loop, e a diferença veio dessa mudança de método. Para quem acompanha IA, o recado é direto: a briga saiu da corrida de tamanho e entrou na corrida de método, como o modelo é treinado e quantas vezes ele refaz o próprio raciocínio antes de responder.

Isso importa para o seu trabalho porque método muda a qualidade da resposta em tarefas longas e cheias de detalhes, que é exatamente onde a maioria das pessoas tropeça com IA: contrato extenso, planilha grande, resumo que vai para um cliente, código que precisa de revisão, resposta de tom delicado. Nesses casos, uma passada só costuma bastar para parecer pronto e falhar no meio do caminho. Revisar o próprio raciocínio é o que pega essa falha antes de ela chegar até você.

Importa também pelo lado frio do calendário. Um modelo que começou a treinar hoje não é um produto amanhã: treino é esforço de laboratório, e esforço de laboratório não é acesso garantido. A decisão útil para você não é esperar anúncio, é chegar ao anúncio com régua montada.

## O que é um modelo em loop

Loop é o modelo refazer o próprio raciocínio mais de uma vez antes de responder. Em vez de entregar a primeira tentativa, ele percorre o caminho, revisa o que produziu e devolve o melhor final. Pense na diferença entre escrever um texto numa sentada e escrever, reler e reescrever uma vez antes de enviar: a matéria-prima é a mesma, o acabamento não é.

O ganho aparece principalmente em tarefas com várias etapas encadeadas, em que um erro pequeno no começo contamina o resto. Se o modelo confunde duas cláusulas de um contrato na primeira passada, tudo que vem depois vem torto. Numa segunda passada, a inconsistência fica visível e pode ser corrigida antes de chegar à resposta final.

Imagine que você pede o resumo de um contrato longo com três prazos diferentes. Na passada única, o modelo pode misturar os prazos e entregar um texto coerente e errado. Em loop, ele volta sobre o próprio texto, confere cada prazo contra o trecho correspondente e corrige o que não bate. É esse tipo de ganho que torna o loop interessante em trabalho profissional.

O custo também é estrutural: Refazer o raciocínio consome mais processamento por resposta do que uma passada única. É por isso que a escolha entre rodar em loop e rodar em uma passada é sempre uma decisão de projeto, e não um upgrade gratuito. Quando um laboratório decide treinar em loop, está apostando que a qualidade extra justifica o esforço extra.

Vale registrar o limite da comparação: O resultado divulgado é o do anúncio, obtido na disputa interna entre os dois candidatos. Ele diz como a SpaceXSI mediu seus próprios modelos, não como o mercado mediria um produto contra concorrentes de outra casa.

## O que é RL e por que "está subindo" muda a leitura

![O loop: o modelo percorre o caminho, revisa o que produziu e devolve o melhor final.](figuras/04-o-que-e-rl-e-por-que-esta-subindo-muda-a.png)

_O loop: o modelo percorre o caminho, revisa o que produziu e devolve o melhor final._

RL é o treino em que o modelo recebe nota pelas boas respostas e corrige o resto. Em termos simples: ele tenta, é avaliado, e o ajuste vai empurrando o comportamento na direção das respostas que deram certo. É a etapa que costuma vir depois do treino grande e que afina o modo como o modelo responde, e não apenas o que ele sabe.

O anúncio diz que o 1,8 trilhão entrou em RL e continua subindo. Isso tem uma consequência prática que muita gente perde: o modelo que está em treino hoje não é o modelo que vai chegar ao beta. A curva ainda está ando. Qualquer avaliação feita agora sobre esse candidato nasce velha, porque o alvo se move.

Para você, a leitura correta é de cronômetro, não de veredito. O momento certo para testar é quando a empresa abrir a janela, sobre a versão que ela entregar. E o critério certo não é "o anúncio disse que subiu", e sim "subiu quanto nos meus casos, comparado ao que eu já tenho no ar". É aí que a sua régua entra.

RL também explica por que o 3,6 trilhões aparece como próximo passo e não como concorrente do 1,8. Um modelo maior que acabou de começar a treinar está numa fase anterior do ciclo; comparar os dois agora é comparar estágios diferentes de um mesmo processo.

## A disputa interna: 1,8 trilhão com loop contra 1,7 trilhão sem loop

![Tamanho quase igual: o que separa os dois candidatos é o loop, não os parâmetros.](figuras/05-a-disputa-interna-1-8-trilhao-com-loop-c.png)

_Tamanho quase igual: o que separa os dois candidatos é o loop, não os parâmetros._

Os candidatos têm quase o mesmo tamanho: 1,8 trilhão contra 1,7 trilhão de parâmetros. A diferença que o anúncio nomeia é outra: um roda em loop, o outro não. No resultado divulgado, o 1,8 com loop deixou o 1,7 sem loop para trás de longe, e foi essa distância que abriu ao 1,8 o caminho do 4.8.

Esse desenho é o que torna o anúncio informativo. Quando os dois lados da comparação têm tamanho praticamente igual, o que sobra como explicação para a diferença de desempenho é o método. Se o vencedor fosse o maior, o resultado diria pouco; escolhendo o de método diferente, o resultado aponta para o método.

A disputa também não envolve o produto que está no ar. O Grok em uso hoje é o 4.7, e ele ficou fora dessa briga de candidatos. Nada no resultado autoriza ninguém a dizer que o 4.8 será melhor que o 4.7 em tarefa A ou B: o que foi medido foi a corrida interna entre o 1,8 trilhão com loop e o 1,7 trilhão sem loop.

Outro ponto de enquadramento: A briga não foi entre produtos de casas diferentes, foi entre duas formas de treinar dentro da mesma casa. Por isso o número se lê como resultado interno, e não como duelo com concorrentes.

- O que estava em jogo: Qual dos dois candidatos vira o Grok 4.8.
- O que a comparação mede: O 1,8 trilhão com loop contra o 1,7 trilhão sem loop, no resultado divulgado pela própria SpaceXSI.
- O que a comparação não mede: O Grok 4.7 em uso hoje, que ficou fora da disputa, nem qualquer produto de outra casa.
- O que ela sustenta como decisão: A escolha do 1,8 trilhão com loop como modelo do 4.8.

## Os números do anúncio

Os três números juntos contam a estratégia, então vale lê-los um por um, com a unidade clara: em todos os casos, o que se mede é parâmetro, os números ajustados no treino. Um trilhão são mil bilhões de parâmetros.

- 1,7 trilhão de parâmetros: o candidato que rodava sem loop, numa passada só. É o perdedor da disputa interna. Significa que um modelo quase do mesmo tamanho ficou para trás; não significa que modelos sem loop sejam inferiores em qualquer tarefa.
- 1,8 trilhão de parâmetros: o candidato escolhido, treinado em loop, que vai virar o Grok 4.8. É o único dos três com janela de saída prometida. A distância sobre o 1,7 é de 0,1 trilhão, o que mostra que o ganho divulgado veio de método, e não de escala.
- 3,6 trilhões de parâmetros: o dobro do escolhido, também em loop, que acabou de começar a treinar. Não tem data anunciada. Significa direção de laboratório; não significa produto, acesso nem prateleira desta semana.
- Pelo menos uma versão beta, logo depois do Natal: a promessa de janela mais próxima. Beta é o estágio mínimo anunciado, e o texto não fecha o que vem além dele.
- Grok 4.7: A versão que está no ar hoje, no site e na API. Não participou da disputa entre os candidatos do 4.8.

## Pelo menos um beta após o Natal

O anúncio fala em pelo menos uma versão beta, logo depois do Natal. Um beta é uma entrega em avaliação: a empresa libera o modelo para receber uso real. É o estágio mínimo anunciado, e o que vem além dele não está descrito.

Isso muda a expectativa de quem espera "o lançamento". Um beta serve para a empresa ver como o modelo se comporta fora do laboratório. Para quem usa, é a melhor janela de teste, porque o modelo já é real e ainda dá tempo de comparar com o que você tem hoje.

Enquanto isso, o trabalho continua no 4.7, no site e na API oficial. A preparação corre agora, não depois do convite: quem monta a régua antes consegue comparar degrau por degrau, porque tem de onde partir. Quem espera o convite para começar só tem um ponto de chegada, e um ponto isolado não mede nada.

Há um terceiro detalhe de leitura: O beta que se aproxima é do 1,8 trilhão, o modelo escolhido. O 3,6 trilhões não tem data anunciada. Planeje a semana com a primeira janela, e trate a segunda como horizonte.

## O degrau de cima: o 3,6 trilhões entrou em treino

Acima do escolhido vem o modelo de 3,6 trilhões de parâmetros, o dobro do tamanho. Sobre ele o anúncio traz um fato objetivo: o treino começou, e ele também roda em loop. A receita que venceu a disputa dos menores aparece agora no maior, é assim que se reconhece um método que a empresa considera bom o bastante para carregar adiante.

Esse movimento diz muito sobre a escada de treino. Um modelo maior não nasce de outro receit: ele repete o que funcionou em escala. Quando o loop entra no candidato de 3,6 trilhões, a leitura razoável é que a casa considera o loop parte do caminho para cima, e não um experimento isolado da disputa do 4.8.

Para o seu planejamento, no entanto, isso é sinal de direção, não prateleira desta semana. "Começou a treinar" é a primeira fase de um processo longo, e não há data anunciada para esse modelo. Quem organiza agenda em cima dele está apostando numa janela que ainda não existe.

O ponto útil é o desenho da fila: Primeiro o 1,8 trilhão, que já tem promessa de beta; depois o 3,6 trilhões, que é o esforço de laboratório em curso. Tamanho, aqui, é trabalho em andamento, não é acesso garantido para você.

## Como ler este anúncio sem se enganar

Anúncio de laboratório é material de decisão, não relatório de teste. Antes de virar o anúncio em plano de trabalho, separe o que está dito do que você está completando por conta própria, e confira na sua própria tarefa antes de mudar qualquer coisa que depende do modelo em produção.

- Resultado interno não é ranking de mercado: o número vem do anúncio e mede o 1,8 trilhão com loop contra o 1,7 trilhão sem loop. Não autoriza comparar o 4.8 com produto de outra casa.
- "Superou de longe" não diz em quê: a promessa de qualidade é geral, e o seu caso pode cair exatamente na parte que não melhorou. Só o seu teste mostra isso.
- Tamanho não é acesso: O 3,6 trilhões em treino não é produto anunciado, não tem data e não é o que vai chegar primeiro.
- "Começou a treinar" não é "está pronto": entre o começo do treino e a janela de uso existe um caminho longo, e nada no anúncio encurta esse caminho por conta própria.
- Modelo em RL é alvo que se move: O 1,8 trilhão continua subindo, então medir agora e medir no beta pode dar respostas diferentes.
- Beta não é produto inteiro: Pelo menos uma versão beta é porta de entrada parcial. Planeje testar o beta sem prometer a você mesmo que vai ver o 4.8 completo.
- O 4.7 não foi julgado nessa disputa: O anúncio não rebaixa o modelo que está no ar hoje. Ele continua sendo a sua base de comparação.
- Melhoria só vale medida na sua tarefa: O que você usa como régua é o degrau entre a sua lista de hoje e a mesma lista rodando depois, não a distância entre dois números de anúncio.

## O que muda para você

Imagine que o seu trabalho passa por contratos longos e planilhas que viram decisão. Você usa o Grok 4.7 hoje e já conhece os pontos em que ele tropeça: a cláusula que ele resume torto, a linha da planilha que ele ignora, o resumo que vem bem escrito e errado num detalhe. O anúncio diz que o modelo do 4.8 roda em loop e superou de longe o sem loop, sem dizer em quê; não promete corrigir essa lista.

Nesse exemplo, o movimento certo não é trocar nada ainda. É abrir um documento hoje e gravar cinco casos reais do seu trabalho, com a pergunta exata e a resposta que o 4.7 entregou, datados. Quando o beta abrir, você roda as mesmas cinco perguntas e compara uma a uma: onde o modelo novo acertou o que o atual erra, onde ficou igual e onde piorou.

A diferença aparece na sua prova, não no anúncio. Um caso em que a resposta certa sai de uma passada não vai distinguir os dois modelos; um contrato longo em que o detalhe errado está no meio do texto é justamente o terreno onde o loop mostra serviço. Por isso a régua precisa ser feita das suas tarefas difíceis, e não de perguntas fáceis de demonstração.

E há o efeito de médio prazo: Se o método que venceu a disputa dos menores é o mesmo que entrou no treino dos 3,6 trilhões, a direção é clara. Quem aprende a medir qualidade de raciocínio em loop hoje vai conseguir acompanhar os próximos degraus sem depender de manchete.

## Monte agora o seu plano de cinco casos

![A régua se monta antes do convite: documento novo, nome do mês e cinco tarefas.](figuras/11-monte-agora-o-seu-plano-de-cinco-casos.png)

_A régua se monta antes do convite: documento novo, nome do mês e cinco tarefas._

A régua se monta antes do convite, porque depois do convite você já não tem a linha de partida. Cinco casos bastam para cobrir os tipos de falha que importam no trabalho real.

1. Abra um documento novo e dê a ele o nome do mês e do ano, para servir de arquivo de comparação. Resultado esperado: um lugar único onde perguntas e respostas ficam juntas, sem caça a histórico.
2. Escolha cinco tarefas em que o Grok de hoje tropeça: um contrato longo, uma planilha grande, um resumo para cliente, um código com revisão e uma resposta de tom difícil. Resultado esperado: cinco casos reais do seu trabalho, nenhum de demonstração.
3. Para cada caso, cole a pergunta exatamente como você a faria e, embaixo, a resposta que o modelo entregou. Resultado esperado: par pergunta-resposta gravado, pronto para ser repetido palavra por palavra.
4. Escreva ao lado de cada caso o critério de acerto, uma frase dizendo o que tornaria aquela resposta boa: o prazo citado certo, a linha da planilha correta, o tom adequado para aquele cliente. Resultado esperado: critério declarado antes do teste, o que evita julgar no impulso.
5. Registre a data em cada caso. Resultado esperado: a garantia de que toda a régua foi tirada do mesmo modelo, o 4.7, e de nenhuma versão intermediária.
6. Quando o beta abrir, rode a mesma lista, na mesma ordem, sem mudar as perguntas, e marque degrau por degrau: melhor, igual ou pior. Resultado esperado: cinco comparações datadas, que viram a sua régua de decisão sobre adotar ou não o novo modelo.
7. Nos casos que envolvem cliente, contrato ou conteúdo publicado, mantenha a conferência humana antes de usar qualquer resposta como saída final. Resultado esperado: nenhum erro de modelo vira entrega sua.

## Onde você roda hoje: o Grok 4.7 no site e na API

Até a janela abrir, o teu trabalho é no 4.7, o Grok que está no ar hoje no site e na API oficial. A lista de modelos fica em docs.grok.com, e é ali que você confirma qual modelo está chamando em cada requisição, importante para que o seu teste de hoje seja reprodutível amanhã.

Confira na documentação oficial o identificador exato do modelo e os caminhos de API antes de escrever o código. Copie o identificador da lista de modelos, nunca de memória.

Isso significa que dá para fazer tudo o que o plano de cinco casos pede ainda hoje: rodar as perguntas pela interface do site ou por uma chamada de programa, e salvar a resposta com data. Escolha um caminho só para toda a régua, porque misturar site e API no mesmo arquivo contamina a comparação.

- Confira em docs.grok.com a lista de modelos disponíveis antes de rodar a régua.
- Registre no documento qual identificador de modelo respondeu a cada caso.
- Mantenha o mesmo caminho de acesso, site ou API, para todos os cinco casos.

Fonte: <https://x.ai/grok?q=;c.ai>

## O que conferir antes de confiar no resultado

Comparação entre versões só vale se as duas coisas que você compara são realmente versões diferentes, rodadas nas mesmas condições. Três checagens rápidas evitam a maior parte dos falsos resultados.

- Releia o anúncio como o que ele é: Decisão da SpaceXSI sobre os próprios candidatos. Fato confirmado é a escolha do 1,8 trilhão com loop, o estado de treino dos dois modelos e a promessa de pelo menos um beta logo depois do Natal.
- Hipótese é tudo o que envolve desempenho fora dessa comparação interna: como o 4.8 vai se comportar na sua tarefa, em que data a janela abre para você e o que acontecerá com o 3,6 trilhões.
- Antes de rodar o beta, confirme a versão que respondeu e se a sua régua inteira foi coletada no 4.7, com data visível no arquivo.
- Depois de rodar, abra as notas de versão do Grok para conferir o que a empresa registrou sobre a entrega, e a lista de modelos em docs.grok.com para ver o que já está disponível na API.
- Se um caso envolve dado de cliente, contrato ou conteúdo que sai da sua conta, trate a resposta do modelo como rascunho e mantenha a aprovação humana no fim da linha.

Fonte: <https://docs.grok.com/developers/models>

## Glossário

- Parâmetro: Cada número que o modelo ajusta durante o treino. Mais deles costuma dar mais capacidade, e é a unidade em que se mede o "tamanho" de um modelo.
- Um modelo de 1,8 trilhão de parâmetros tem 1,8 mil bilhões desses números ajustados.
- Loop: Forma de trabalhar em que o modelo refaz o próprio raciocínio mais de uma vez antes de responder, revisando o caminho em vez de entregar a primeira tentativa.
- RL (reinforcement learning): Etapa de treino em que o modelo recebe nota pelas boas respostas e corrige o resto, ajustando o comportamento na direção do que funcionou.
- Candidato: Versão de modelo que disputa a escolha interna do laboratório antes de virar produto. No anúncio, os candidatos foram o 1,8 trilhão com loop e o 1,7 trilhão sem loop.
- Beta: Versão liberada para uso real antes do lançamento completo, ainda em avaliação. No anúncio, é a primeira porta de entrada do 4.8.
- API: Porta de programa, o caminho pelo qual um sistema seu chama o modelo em vez de digitar na interface do site.
- ID de modelo: O nome exato escrito na chamada da API para pedir um modelo específico, como grok-4.7.
- Resultado interno: Medição que a própria empresa faz dos seus modelos e publica no anúncio, sem verificação de fora.

## Para onde ir depois

- Abra docs.grok.com/developers/models e anote, no seu arquivo de cinco casos, qual modelo está respondendo hoje às suas chamadas.
- Leia o anúncio oficial do Grok 4.7 em https://x.ai/news/grok-4-7 para ter a referência da versão que está no ar, base de toda a sua comparação.
- Fique de olho em https://grok.com/product/grok/changelog, onde a SpaceXSI registra as notas de versão do Grok, é ali que a janela do beta aparece.
- Se você quer a parte de apps e interface, comece pela visão geral em https://docs.x.ai/grok/overview.
- Para treinar o uso do produto com material da própria casa, https://learn.grok.com/ reúne cursos, artigos e webinars sobre Grok Bot e Grok Build.
- Pratique esta semana: Monte o arquivo de cinco casos com o 4.7 e deixe as respostas salvas com data. No dia em que o beta abrir, você só roda a mesma lista.
- Depois do primeiro teste, repita a régua a cada novo degrau anunciado, sempre com as mesmas perguntas, para que a comparação continue valendo.

Fonte: <https://docs.grok.com/developers/models>

## Além do vídeo

- Confira nos exemplos de requisição da página de produto quais caminhos de API o Grok aceita.
- Confira na página de produto quais identificadores aparecem nas chamadas de exemplo.
- A página de produto descreve o plano Enterprise com controles e suporte para chamar todos os modelos por uma única API.
- O Grok foi apresentado no anúncio como capaz de conversar, gerar imagens, escrever código e responder com dados da web e do X, o teste de cinco casos desta apostila cobre só parte desses usos.
