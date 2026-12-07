# Em 1 minuto, descubra se sua suíte falha quando o código quebra

_2026-12-07 · tutorial_

Esta apostila ensina a descobrir se um teste escrito por IA realmente sabe falhar. Você vai comentar uma linha de produção que o teste diz cobrir, rodar a suíte e comparar o resultado com a execução normal. Depois vai pedir ao agente a prova de que o teste fica vermelho quando o código está errado, e guardar essa prova junto da mudança. No fim, você saberá separar um verde que comprova algo de um verde que não prova nada.

## O que você terá no fim

Ao terminar esta apostila, você terá feito uma checagem simples e decisiva em um projeto seu: comentar a linha que um teste afirma cobrir e ver se a suíte percebe a diferença. Você também terá a prova de falha de pelo menos um teste, gerada pelo agente de IA e conferida por você, e um hábito para aplicar a cada teste novo que entrar na revisão de código.

## Como isso funciona

Um teste automatizado existe para reagir quando o código muda de forma errada. Ele diz: "se esta linha deixar de funcionar, eu aviso". Mas um teste pode ser escrito de um jeito que passa sempre, independentemente do código de produção. Quando isso acontece, a suíte fica verde e dá a sensação de cobertura, sem que nenhum caminho do código esteja de fato verificado.

Modelos de IA escrevem testes com rapidez e com boa aparência. Por isso, um teste gerado por IA pode parecer correto na leitura e ainda assim não depender da linha que deveria proteger. A única forma de saber é provocar a falha de propósito e observar se a suíte reclama. Essa prática tem nome: teste de mutação, que é estragar o código de forma controlada para medir se a suíte percebe.

Nos comentários do artigo "On reviewing AI-generated code", no dev.to, um leitor relatou exatamente esse caso: a suíte continuou verde com a linha testada comentada, e ninguém tinha conferido se os testes conseguiam falhar. O ponto central é a dependência entre teste e código. Um teste confiável só passa quando a linha que ele cobre existe e funciona. Se ele passa sem ela, o verde não significa nada sobre aquela linha.

Fonte: <https://github.com/nfrankel/>

## Antes de começar

Antes de seguir os passos, confira estes três requisitos. Eles são o mínimo para repetir a checagem do começo ao fim sem improvisar.

- Um projeto com testes rodando: a suíte precisa executar do jeito que você já costuma rodar, sem configuração nova.
- Um agente de IA no terminal: ele precisa ter acesso ao projeto inteiro, para ver o código de produção e o teste ao mesmo tempo.
- Histórico de versão no projeto: ele permite guardar a conversa do agente e a mudança junto, como registro.

## Passo a passo

![Três passos: comentar a linha, rodar a suíte e comparar as duas execuções.](figuras/04-passo-a-passo.png)

_Três passos: comentar a linha, rodar a suíte e comparar as duas execuções._

Os passos abaixo seguem uma ordem fixa. Não pule a comparação entre as duas execuções: é ela que mostra se o teste depende da linha.

1. Passo 1, comentar a linha testada. Onde: no arquivo de produção, não no arquivo de teste. Ação: escolha uma linha que o teste afirma cobrir e comente só ela, deixando o resto igual. Resultado esperado: a linha sai do caminho executado e o teste continua escrito do mesmo jeito.
2. Passo 2, rodar a suíte com a linha comentada. Onde: no terminal do projeto. Ação: execute a suíte inteira do jeito de sempre, sem mexer em configuração nem no teste. Resultado esperado: você vê a saída da suíte. Se ela continua verde, o teste não exercita a linha que você comentou.
3. Passo 3, comparar as duas execuções lado a lado. Onde: na mesma janela do terminal. Ação: coloque a saída de antes do comentário ao lado da saída de agora. Resultado esperado: duas saídas com o mesmo total de casos verdes, mudando só o código por trás. Esse é o sinal de que o teste não depende da linha.
4. Passo 4, pedir ao agente a prova de falha. Onde: no agente, na mesma conversa em que o teste foi escrito, para que ele conheça o contexto do projeto. Ação: peça que ele quebre a linha que o teste cobre, rode a suíte inteira, mostre a saída vermelha, restaure a linha, rode de novo e mostre a saída verde. Resultado esperado: o agente devolve dois resultados, o da quebra e o do código restaurado. Se vier só o verde, refaça o pedido exigindo a quebra.
5. Passo 5, guardar a prova na esteira. Onde: no histórico de versão, junto da mudança. Ação: salve a conversa do agente como registro da mudança e exija a mesma evidência de falha em cada teste novo que entrar na revisão. Resultado esperado: a mudança chega à revisão com o par de saídas registrado.

## Exemplo completo

![Linha comentada, suíte verde; linha quebrada, saída vermelha e código restaurado.](figuras/05-exemplo-completo.png)

_Linha comentada, suíte verde; linha quebrada, saída vermelha e código restaurado._

Exemplo: uma suíte de testes passa a ficar verde depois que um modelo de IA escreve um conjunto de testes para uma função. Antes de aceitar a mudança, quem revisa comenta a linha que o teste diz cobrir, no arquivo de produção, e roda a suíte inteira. A saída continua verde, com os mesmos casos passando. A pessoa compara com a execução anterior e percebe que nada mudou. O teste foi escrito como se a linha existisse, mas não dependia dela.

Em seguida, ela pede ao agente que quebre a linha, rode a suíte, mostre o vermelho e restaure o código. Se o agente devolver o vermelho, o teste sabe falhar e a mudança segue com essa prova guardada. Se o agente devolver só o verde, o teste precisa ser reescrito antes de entrar na revisão. Nos dois casos, a decisão se apoia na saída que apareceu, e não na confiança no texto do modelo.

## Teste de pronto

Use estas verificações para saber se a checagem funcionou. Cada item precisa ser conferido por você, na tela, com as saídas lado a lado.

- [ ] Com a linha comentada, a suíte mostra o resultado que você registrou no passo 2.
- [ ] A comparação entre a execução de antes e a de depois mostra o mesmo total de casos verdes, mudando só o código por trás.
- [ ] A prova do agente traz duas saídas: a vermelha, com o código quebrado, e a verde, com o código restaurado.
- [ ] Depois de descomentar a linha e rodar a suíte de novo, a saída é verde com o código inteiro de volta.
- [ ] As duas saídas, a da quebra e a da versão honesta, estão guardadas junto da mudança.

## Erros comuns e cuidados

O erro mais comum é comentar mais de uma linha de uma vez. Quando isso acontece, fica difícil saber qual trecho causou a mudança na saída. Comente uma linha por vez e mantenha o resto igual.

Outro cuidado é mexer no arquivo de teste durante a checagem. O teste precisa ficar como foi escrito, porque a pergunta é se ele reage à falha no código, e não se ele foi ajustado para passar. Qualquer alteração no teste invalida a comparação.

Não aceite o verde do agente como prova. A prova é a saída vermelha da quebra, que você mesmo confere na tela. A revisão humana entra aqui: quem revisa lê as duas saídas e decide se o teste sabe falhar. O agente pode errar na descrição do que fez, por isso a saída vale mais que o texto da resposta.

Distinga fato de hipótese. O fato é a saída que apareceu na sua execução. Hipótese é achar que um teste está bom porque ele tem nome claro ou muitos casos. Um teste com muitos casos verdes pode não exercitar nada.

## Glossário

- Teste de mutação: prática de alterar o código de propósito, de forma controlada, para ver se a suíte de testes percebe a alteração.
- Suíte de testes: o conjunto de testes automatizados de um projeto, executado de uma vez.
- Saída verde: resultado em que todos os testes passam.
- Saída vermelha: resultado em que pelo menos um teste falha e a suíte reclama.
- Agente de IA: programa que usa um modelo de IA para executar tarefas no projeto, como escrever ou alterar código.
- Esteira: a sequência automática pela qual uma mudança passa antes de ser aceita, incluindo a execução dos testes.
- Teste de regressão: teste que confere se o que já funcionava continua funcionando depois de uma mudança.
- Histórico de versão: registro das mudanças feitas no código, com a possibilidade de voltar a estados anteriores.

## Plano de 7 dias

Divida a prática em sete dias, reaproveitando só os passos desta apostila.

- Dia 1: comente a linha testada no arquivo de produção, sem tocar no teste.
- Dia 2: rode a suíte inteira com a linha comentada e anote a saída.
- Dia 3: compare as duas execuções lado a lado.
- Dia 4: peça ao agente a prova de falha, com a quebra, a saída vermelha e a restauração.
- Dia 5: guarde a prova junto da mudança e exija a mesma evidência em cada teste novo.
- Dia 6: descomente a linha, rode a suíte e confirme o verde com o código inteiro de volta.
- Dia 7: refaça o caminho inteiro, do passo 1 ao 6, em outro teste do seu projeto.

## Para onde ir depois

- Repita a checagem em outro teste do projeto, começando pela linha de produção que ele afirma cobrir.
- Anexe a prova de falha à próxima mudança que entrar na revisão de código, para que a próxima pessoa veja a evidência.
- Continue exigindo a saída vermelha de cada teste gerado por IA antes de aceitar o verde.

## Além do vídeo

- Discussão no Reddit em r/ChatGPTCoding sobre como entender e revisar código gerado por IA, com relatos de quem trabalha com esse tipo de revisão.
