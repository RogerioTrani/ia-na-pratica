# Refazer o pedido com o que faltou vence 5 mensagens de correção

_2026-11-30 · tutorial_

Esta apostila ensina a pedir ao Claude Code um trabalho que ele consegue entregar de primeira. Você vai entender por que um pedido curto e vago gera um resultado incompleto, reproduzir esse erro de propósito e reescrever o pedido com quatro partes: tarefa inteira, porquê, regras e critério de pronto. Depois aprende a reenviar em conversa nova, conferir o resultado item por item e guardar o feedback no lugar certo. No fim, você consegue corrigir uma saída sem entrar no ciclo de cinco mensagens de correção e tem um plano de sete dias para praticar.

## O que você terá no fim

Ao terminar esta apostila, você vai saber transformar um pedido vago em um pedido completo e usar esse pedido para obter um resultado correto logo na primeira tentativa. O método vale para e-mails, relatórios, propostas e outras tarefas de escrita e análise que você passa para o Claude.

Você também vai aprender a lidar com o erro quando ele acontece. Em vez de corrigir a resposta aos poucos, dentro da mesma conversa, você identifica a informação que faltou, refaz o pedido e confere o resultado com uma checagem clara.

## Como isso funciona

![Pessoa decide cerca de 70% do planejamento; o Claude, cerca de 80% da execução.](figuras/02-como-isso-funciona.png)

_Pessoa decide cerca de 70% do planejamento; o Claude, cerca de 80% da execução._

Em uma sessão típica com o Claude Code, quem decide o que fazer é a pessoa, e o Claude decide como fazer. Segundo o estudo da Anthropic sobre cerca de 400 mil sessões, em média as pessoas tomam cerca de 70% das decisões de planejamento, o que fazer, e deixam para o Claude cerca de 80% das decisões de execução, como fazer. Por isso, o pedido é a principal ferramenta de controle que você tem. O que você não escreve, o Claude preenche sozinho, muitas vezes de um jeito que você não escolheria.

Quando o pedido é vago, faltam informações como a data, o destinatário, o tom e o que conta como pronto. O Claude não tem como adivinhar essas coisas e costuma parar no meio do caminho, porque para quando acha que terminou. Por isso, o problema costuma estar no que ficou de fora do pedido, e não na capacidade do modelo.

O estudo também mostra que a experiência na tarefa pesa mais que a experiência em programação. Pessoas com mais experiência no assunto dão instruções mais precisas, pedem verificações e corrigem o Claude com mais frequência, e por isso o resultado sai melhor. Segundo o estudo, no grupo de iniciantes a sessão foi abandonada em 19% dos casos, contra 5% a 7% entre os mais experientes. Quem consegue conduzir o Claude depois de um erro chega ao resultado com mais facilidade.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Antes de começar

Prepare estes itens antes do primeiro passo. Sem eles, você consegue acompanhar a leitura, mas não consegue repetir o método no seu trabalho.

- Claude Code instalado no seu computador.
- Conta Anthropic ativa para usar o Claude.
- Um e-mail real que você precisa escrever para testar, com um cliente e um assunto de verdade.
- O arquivo CLAUDE.md do projeto, onde ficam as regras gerais que o Claude lê no começo de cada sessão. Se o projeto ainda não tem um, crie-o antes de guardar feedback.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Passo a passo

![Pedido vago, lista das lacunas e pedido refeito com as quatro partes.](figuras/04-passo-a-passo.png)

_Pedido vago, lista das lacunas e pedido refeito com as quatro partes._

1. Envie um pedido vago de propósito. Onde: no chat do Claude, com o pedido da seção “Pedido vago de teste”. Resultado esperado: um e-mail com a data em aberto e sem resumo.
2. Liste o que faltou. Onde: no seu caderno ou bloco de notas, sem escrever no chat. Compare o e-mail gerado com o que você precisava e anote cada lacuna, como data, destinatário, tom e checagem. Resultado esperado: uma lista curta de lacunas.
3. Reescreva o pedido com as quatro partes. Onde: em um documento à parte. Use o modelo da seção “Pedido com as quatro partes” e preencha a tarefa inteira, o porquê, as regras e o critério de pronto. Resultado esperado: um único pedido completo, que cabe em uma mensagem.
4. Reenvie em conversa nova. Onde: abra um chat novo e cole o pedido refeito, sem o histórico com as versões erradas. Resultado esperado: uma resposta que começa pelo resultado, sem as versões anteriores.
5. Confira item por item. Onde: na resposta recebida, usando a seção “Teste de pronto”. Resultado esperado: todos os itens marcados. Se algum falhar, volte ao pedido e refaça; não corrija em mensagens seguidas.
6. Guarde o feedback no lugar certo. Onde: no CLAUDE.md, se a regra vale para todas as tarefas, ou na skill da tarefa, se ela vale só para aquela tarefa. Quando o resultado der certo, diga isso também, para o Claude manter o formato. Resultado esperado: o próximo pedido parecido já sai com a regra aplicada.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Pedido vago de teste

Use este pedido de propósito, para ver o erro acontecer. Ele pede um e-mail para um cliente em uma frase, sem data, sem tom e sem resumo. O resultado esperado é um e-mail com a data em aberto e o resumo faltando.

Esse erro vem da falta de contexto no pedido. Reproduzi-lo ajuda você a reconhecer a causa antes de corrigir. Se o seu pedido real já vier detalhado, o erro não aparece, por isso use este pedido curto só para treinar.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Pedido com as quatro partes

![O pedido refeito tem quatro partes: tarefa, porquê, regras e critério de pronto.](figuras/06-pedido-com-as-quatro-partes.png)

_O pedido refeito tem quatro partes: tarefa, porquê, regras e critério de pronto._

O pedido refeito tem quatro partes. A primeira é a tarefa inteira, descrita de uma vez, e não um passo de cada vez. A segunda é o porquê, que ajuda o Claude a tomar as pequenas decisões no meio do caminho como você tomaria. A terceira são as regras, apenas o que ele não pode mexer nem enviar. A quarta é o critério de pronto, com a checagem que você faz antes de mandar.

Ao preencher o modelo, troque X, Y, Z, W e V pelas informações do seu caso: o destinatário, o assunto, o motivo, as regras e a condição de pronto. Se você não consegue preencher alguma parte, normalmente ainda não sabe bem o que quer, e vale definir isso antes de enviar.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Exemplo completo

Imagine que você pede um e-mail para um cliente sobre uma proposta, em uma frase só. O Claude devolve um texto com a data em aberto e sem o resumo do que foi combinado. Você sente vontade de corrigir: “coloque a data”, depois “agora inclua o resumo”, depois “diminua o tom”. Em cinco mensagens, a conversa fica cheia de versões erradas, e a última ainda pode ter um problema que ninguém viu.

Agora, em vez disso, você anota as lacunas: data, destinatário, tom e checagem. Depois reescreve o pedido com as quatro partes, abre um chat novo e cola o pedido completo. A resposta sai com a data, o resumo e a conferência item por item. Você marca cada item da checagem: data, resumo, cabe em uma página e nenhum outro cliente. Se tudo estiver marcado, o e-mail está pronto. Se algum item falhar, a correção vai para o pedido, e não para a conversa.

## Teste de pronto

- [ ] O e-mail tem a data do envio ou do encontro, como você pediu.
- [ ] O e-mail tem o resumo do que foi combinado, com as informações que você passou no pedido.
- [ ] O texto cabe em uma página.
- [ ] O e-mail não menciona nenhum outro cliente.
- [ ] A resposta começa pelo resultado e não pela narração do que o Claude fez.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Erros comuns e cuidados

- Corrigir em cinco mensagens seguidas. As versões erradas poluem a conversa e o próximo resultado pode herdar os erros. Anote as lacunas e refaça o pedido em conversa nova.
- Trocar de modelo no meio da conversa. O aplicativo relê a conversa inteira e isso consome mais do seu limite de tokens. Antes de trocar de modelo, aumente o esforço de médio para alto e refaça o pedido.
- Achar que o pedido bom sempre mostra o erro. Se o pedido já vier detalhado, o problema pode não aparecer. Use um pedido curto de propósito para treinar o diagnóstico.
- Colocar tudo no CLAUDE.md. Regras específicas de uma tarefa deixam o arquivo pesado. Feedback só daquela tarefa vai para a skill dela, que é lida apenas quando a tarefa é chamada.
- Usar caixa alta nas regras. Regras muito rígidas limitam mais o modelo do que melhoram o resultado. Escreva as regras em linguagem simples, só com o que ele não pode mexer ou enviar.
- Não saber o que quer. Se você não consegue listar as lacunas, o problema está no seu entendimento da tarefa. Antes de reenviar, defina a data, o tom e a checagem.
- Confiar sem conferir. A checagem item por item é o que confirma se o resultado está correto. Sem ela, você só sabe que a resposta parece boa.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Ajustar a saída e guardar o feedback

Quando uma resposta sai pouco clara, a correção mais útil é perguntar a si mesmo o que faltou no pedido. Se o resultado ainda não chegou ao ponto, peça três opções de uma vez. Fica mais fácil apontar a que chegou mais perto do que você queria e ajustar a partir dela.

O formato da resposta também pode ser pedido. O Claude Code tem um estilo de saída pronto, o modo conciso, que faz a resposta começar pelo resultado e evita o texto longo. Para cada tipo de projeto, vale criar um estilo próprio, com uma ordem fixa de itens, como o que você precisa de volta, se ele cumpriu, um resumo curto e o que deu errado. Com o formato sempre igual, você sabe onde olhar em cada resposta.

Guarde o feedback no lugar que faz sentido. Feedback que vale para tudo, como escrever a data sempre com o dia da semana, vai para o CLAUDE.md, que o Claude lê no começo de cada sessão. Feedback que vale só para uma tarefa vai para a skill dessa tarefa.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Além do pedido: revisão, tempo e um CLAUDE.md enxuto

Quanto melhor você usa o Claude, mais trabalho chega para revisão. No estudo da Anthropic sobre funcionários, a leitura de todo o trabalho dos agentes levaria metade da semana de trabalho, mesmo entre pessoas que não são da área técnica. Por isso, o objetivo é pedir respostas que sejam fáceis de ler e de revisar, com o resultado no começo e a checagem em lugar fixo.

Ao usar o Claude com muitas tarefas, o tempo também pede cuidado. Tarefas que se repetem toda semana, como um relatório ou um acompanhamento de propostas, podem virar uma skill e ser agendadas. Assim você revisa um rascunho em vez de conduzir cada tarefa na mão. As decisões tomadas em reunião também precisam ficar em um lugar que o Claude consiga ler, como uma pasta do projeto indicada no CLAUDE.md.

Por fim, mantenha o ambiente enxuto. Skills, conectores e regras antigas ocupam espaço em toda conversa. Em um exemplo, ferramentas, conectores, skills e instruções já ocupavam 63 mil tokens antes de qualquer pedido. Revise o que está carregado, corte o que não serve para o trabalho e mantenha no CLAUDE.md só o básico e o que o modelo não tem como saber.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Glossário

- Claude Code: versão do Claude para trabalhar com tarefas, arquivos e comandos, usada no computador.
- CLAUDE.md: arquivo com as regras gerais do projeto, que o Claude lê no começo de cada sessão.
- Skill: instrução reutilizável para uma tarefa específica, lida quando essa tarefa é chamada.
- Conversa nova: chat sem o histórico anterior, que começa com o contexto limpo.
- Critério de pronto: a condição que define quando o trabalho está terminado, do jeito que você queria.
- Token: pedaço de texto que o modelo processa; mais tokens significam mais custo e mais uso do seu limite.
- Modo conciso: estilo de saída do Claude Code que deixa a resposta mais curta e começando pelo resultado.
- Esforço médio e alto: níveis de esforço do modelo; aumentar o esforço costuma melhorar o resultado antes de trocar de modelo.

## Plano de 7 dias

- Dia 1: envie o pedido vago de teste e observe o erro.
- Dia 2: liste as lacunas do e-mail gerado, sem escrever no chat.
- Dia 3: reescreva o pedido com as quatro partes e o critério de pronto.
- Dia 4: reenvie o pedido refeito em conversa nova.
- Dia 5: confira a resposta item por item com o teste de pronto.
- Dia 6: guarde o feedback no CLAUDE.md ou na skill, conforme o alcance da regra.
- Dia 7: repita o fluxo com outro cliente e confira se a saída sai correta de primeira.

Fonte: <https://www.anthropic.com/research/claude-code-expertise>

## Para onde ir depois

- Escreva na semana seguinte um pedido real de uma tarefa sua com as quatro partes e compare o resultado com o do pedido vago.
- Quando você não souber o que quer, peça ao Claude que entreviste você antes de escrever o pedido. A skill Grilme, de Matt Pocock, faz essa entrevista e devolve o pedido pronto nas quatro partes.
- Escolha uma tarefa que se repete, como um relatório semanal, e avalie se ela pode virar uma skill agendada, com rascunho para revisão.

## Além do vídeo

- Dados do estudo sobre tipos de trabalho: cerca de 56% das sessões são de escrever, corrigir ou testar código, e 13% são de análise ou textos.
- Classificação de ocupações: o estudo mapeou os usuários em 23 grandes grupos da Bureau of Labor Statistics (SOC).
- Os cinco níveis de experiência usados pelo classificador do estudo, do iniciante ao expert, e os exemplos de cada nível.
- Dados de contratação do próprio Anthropic: a fatia de juniores em departamentos técnicos caiu de 21% para 14%, e a de contratações juniores técnicas caiu de 27% para 9%.
- Comparação entre quem adota agentes e quem não adota: o aumento de código escrito pelos engenheiros que passaram a usar agentes.
- Diferença de ações por prompt: sessões de especialistas geram cerca de 12 ações por prompt, contra cerca de 5 nas de iniciantes, com cerca de 3.200 palavras de saída contra 600.
- Estimativa de que 27% do trabalho feito com o Claude não teria sido feito sem ele, segundo pesquisa interna dos funcionários.
