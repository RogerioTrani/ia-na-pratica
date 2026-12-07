# Com modelo 9B, só o Hermes fechou as 3 tarefas; os outros zeraram

_2026-12-07 · reportagem_

Este material mostra como quatro agentes de programação (Claude Code, Codex CLI, OpenCode e Hermes Agent) se comportaram com modelos que rodam na sua própria máquina. Com o mesmo modelo, uma ferramenta concluiu as tarefas e as outras pararam no meio. A diferença veio do harness, o programa que organiza o agente em volta do modelo e decide quando a tarefa acabou. Você vai entender o que é um harness, por que o formato de conversa e o servidor local pesam tanto e como ler os números do teste. Ao final, saberá escolher a ferramenta conforme o modelo que sua máquina roda e conferir se uma tarefa foi feita de fato.

## O contexto

Modelos de linguagem rodando em casa já servem para trabalho de programação. Com uma placa de vídeo adequada e um servidor local, dá para pedir a um modelo que leia um repositório, edite arquivos e rode testes, como faria um agente na nuvem. O problema é que a mesma tarefa pode dar resultados muito diferentes conforme a ferramenta que fica entre você e o modelo.

Essa ferramenta se chama harness. É o programa que envia instruções ao modelo, oferece ferramentas (ler arquivo, editar, executar comando), recebe as respostas e decide quando a tarefa terminou. O modelo escreve texto e sugere ações; quem executa e interpreta o resultado é o harness. Por isso, dois harnesses com o mesmo modelo podem se comportar de formas opostas.

O teste comparou quatro harnesses: Claude Code, o Codex CLI da OpenAI, OpenCode e Hermes Agent, da Nous Research. Cada um rodou contra três modelos locais, servidos pelo Lemonade 2026.41.1, da AMD, em uma máquina Ryzen AI Halo. Foram 36 execuções. Cada uma foi avaliada por testes ocultos, e não pelo que o agente afirmou no fim.

## Como o teste foi montado

Cada execução começou de uma cópia nova de um repositório pequeno em Python, com as aprovações de ação desligadas e um limite de oito minutos. Todos tiveram a mesma janela de contexto de 65.536 tokens. Token é o pedaço de texto que o modelo lê e escreve, e a janela de contexto é a quantidade de texto que ele consegue considerar de uma vez.

Os modelos foram o Qwen3.5-9B, da Alibaba, o Qwen3-Coder-30B-A3B, também da Alibaba, e o gpt-oss-120b, da OpenAI. O número antes do B indica o tamanho do modelo em bilhões de parâmetros. Em geral, quanto maior o modelo, mais memória de placa de vídeo ele exige, e mais difícil é rodá-lo em uma máquina comum. Esse tamanho ajuda a decidir o que cabe no seu equipamento, mas não garante bom resultado.

As versões testadas foram Claude Code 2.1.336, Codex 0.174.0, OpenCode 1.19.6 e Hermes 2026.9.24. Cada agente fez três tarefas com cada modelo. A primeira era corrigir um bug de preço a partir de um relato de sintoma. A segunda, adicionar uma funcionalidade que toca três arquivos. A terceira, concluir uma auditoria de dados que revela um problema por vez. Quem passava era decidido pelos testes ocultos. Um agente que anunciasse sucesso sem fazer o trabalho ficava com zero.

## Três APIs, três jeitos de conversar com o modelo

Antes das execuções reais, cada harness foi apontado para um registrador de requisições, para ver o que enviava primeiro ao modelo. Os quatro não falam com o modelo do mesmo jeito. O Claude Code usa a Messages API, da Anthropic. O Codex só fala a Responses API, da OpenAI. O OpenCode e o Hermes usam a Chat Completions API. API é o contrato combinado entre dois programas: o formato das mensagens enviadas e o formato da resposta esperada.

O Lemonade responde às três APIs na mesma porta, e é isso que permitiu rodar os quatro harnesses no mesmo servidor. Na prática, o servidor precisa entender o formato que cada agente envia. Se um formato não for atendido, a conversa falha antes mesmo de começar.

O tamanho da primeira requisição também variou. O Claude Code enviou 21 definições de ferramentas em uma requisição de 77,7 KB, cerca de 2,6 vezes o tamanho da do OpenCode, que enviou nove ferramentas em 29,6 KB. O Hermes enviou 18 ferramentas em 43,9 KB. O Codex enviou nove ferramentas em 40,5 KB, com o prompt de sistema mais longo entre os quatro. Ou seja, cada agente começa com um pedido diferente, mesmo tendo a mesma tarefa à frente.

## Quem passou e quem não passou

![Hermes passou em 6 de 9 tarefas; Codex, em 5; Claude Code e OpenCode, em 3 cada.](figuras/04-quem-passou-e-quem-nao-passou.png)

_Hermes passou em 6 de 9 tarefas; Codex, em 5; Claude Code e OpenCode, em 3 cada._

No total, 17 das 36 execuções passaram. Nenhum harness passou com os três modelos, e o maior modelo não foi o melhor resultado. Na contagem por ferramenta, o Hermes foi o que mais passou. Os números estão abaixo, na ordem: Qwen3.5-9B, Qwen3-Coder-30B-A3B e gpt-oss-120b.

Quanto ao tempo para terminar as três tarefas, o Codex foi o mais rápido, com 6m36s. O Hermes levou 7m37s e o Claude Code, 14m59s.

- Hermes: 6 de 9 tarefas (3 com o 9B, 3 com o 30B, 0 com o 120B).
- Codex: 5 de 9 tarefas (0 com o 9B, 3 com o 30B, 2 com o 120B).
- Claude Code: 3 de 9 tarefas (0 com o 9B, 3 com o 30B, 0 com o 120B).
- OpenCode: 3 de 9 tarefas (0 com o 9B, 2 com o 30B, 1 com o 120B).

## Com o 30B, o harness quase não pesou

O Qwen3-Coder-30B-A3B foi o modelo que fez todos os harnesses trabalharem. Hermes, Codex e Claude Code passaram nas três tarefas. O OpenCode falhou em uma só: limpou o arquivo da auditoria e nunca escreveu o código pedido. Com esse modelo, a diferença entre um harness e outro ficou pequena.

A conclusão do teste resume bem o cenário: com o 30B, o harness quase não fez diferença. Com os modelos menores, ele fez a diferença entre passar e não entregar nada.

## Com o 9B, só o Hermes terminou

Com o Qwen3.5-9B, a ferramenta decidiu tudo. O Hermes passou nas três tarefas, e já tinha passado com esse modelo em todas as rodadas anteriores do teste. Os outros três zeraram, cada um de um jeito. O Codex nem começou. O Claude Code esgotou o tempo em duas tarefas e não mudou nada na terceira. O OpenCode, com o mesmo modelo, também não concluiu nenhuma.

O modelo era o mesmo para todos. A diferença estava no que cada harness fazia com as respostas dele e em como ele conversava com o servidor. Por isso, se você roda um modelo de 9B, não conclua que ele não serve sem testar pelo menos duas ferramentas.

## Codex com o 9B: a conversa nem começou

As três execuções do Codex com o Qwen3.5-9B morreram logo no início. O Codex só informou que a conexão de transmissão tinha caído. A causa real estava no log do Lemonade: o template de chat desse modelo exige que a mensagem de sistema venha em primeiro lugar, e a requisição do Codex não atende a essa regra.

Trata-se de um problema de compatibilidade, não de uma nota para um dos dois lados. O Codex passou pelo mesmo servidor com os dois modelos maiores. Existem duas saídas possíveis, em tese: carregar um template de chat substituto no llama.cpp, ou colocar um proxy no meio para reordenar as mensagens. Neste teste, nenhuma das duas foi comprovada. Com a configuração de fábrica, o par não funciona, e é isso que a maioria dos usuários vai encontrar.

## Exemplo: o mesmo modelo, dois desfechos

![O harness decide se a resposta do modelo encerra a tarefa ou se é mais um passo a executar](figuras/08-exemplo-o-mesmo-modelo-dois-desfechos.png)

_O harness decide se a resposta do modelo encerra a tarefa ou se é mais um passo a executar_

O caso que melhor mostra o efeito do harness aconteceu com o Qwen3.5-9B. O OpenCode e o Hermes usam a mesma Chat Completions API e enviaram a mesma conversa ao mesmo modelo. O Hermes chamou ferramentas, leu o código, aplicou a correção do bug e passou na tarefa.

O OpenCode recebeu do modelo um texto com o comando ls -la como resposta final. Ele aceitou esse texto como o fim do trabalho e encerrou a execução sem corrigir nada. Nada no pedido mudou; a diferença estava em o harness tratar a resposta do modelo como conclusão ou como mais um passo a executar.

## O modelo que fala e não trabalha

Entre elas estão as três falhas de template do Codex. Outras três chegaram no meio do caminho, e outras três esgotaram o tempo sem resultado aprovado.

Na maioria dos casos, o modelo disse alguma coisa, e o harness tomou essa fala como fim da tarefa. Com o gpt-oss-120b, o OpenCode e o Hermes encerraram uma tarefa com uma frase de uma linha que apenas repetia o pedido. O Claude Code, com 21 ferramentas à disposição, ofereceu orientar a mudança caso recebesse o repositório. Não dá para afirmar por que o modelo age assim. Dá para afirmar que ele agiu assim, e que o harness aceitou.

Por isso, ao fim de cada execução, olhe o código alterado, e não apenas a resposta do agente.

## Quando o servidor engana

![Trocar o backend do llama.cpp mudou o resultado do 30B de zero para 11 passes.](figuras/10-quando-o-servidor-engana.png)

_Trocar o backend do llama.cpp mudou o resultado do 30B de zero para 11 passes._

A primeira rodada completa do teste deu apenas quatro passes em 36 execuções. Os resultados do 30B pareciam ruins, mas havia algo errado no servidor. Nessa máquina, o Lemonade usava o llama.cpp empacotado no próprio sistema (build 10566), em vez de um dos backends próprios dele. O modelo respondia com texto sem sentido.

Ao trocar o teste para o backend ROCm do Lemonade, a mesma tarefa que antes saía em lixo passou. Depois, a matriz inteira foi refeita no ROCm, também com um Codex mais novo. O 30B saiu de zero passes para 11. Antes de julgar um modelo, confira qual backend do llama.cpp o servidor está usando.

## Outros problemas do ambiente

Antes da primeira matriz, a versão 11.8.1 do Lemonade, oferecida pela própria plataforma, interrompeu uma execução do OpenCode após cerca de dois minutos, com erro de tempo limite. O problema parou depois de atualizar o Lemonade e aumentar o limite de tempo.

Execuções do Hermes que estouraram o tempo deixaram processos de fundo rodando e continuando a chamar o servidor. O teste foi limpo depois disso e todas as execuções foram refeitas. Um resultado ruim pode vir do ambiente, e não do agente nem do modelo.

## Quem ganha e quem perde

O Hermes ganhou onde o teste mais apertava: com o modelo menor, foi o único a concluir as tarefas, e teve o maior total de passes (6 de 9). O Codex foi forte nos dois modelos maiores, com 3 de 3 no 30B e 2 de 3 no 120B, mas não funcionou com o 9B na configuração de fábrica. Claude Code e OpenCode ficaram com 3 de 9 cada, e o Claude Code zerou também com o 120B.

Perde mais quem tem uma máquina que roda só modelos pequenos e escolhe a ferramenta pelo gosto. Perde também quem usa um servidor com o motor de fábrica sem conferir o backend. Quem consegue rodar um modelo de 30B tem mais liberdade para escolher pela velocidade e pela preferência de uso.

## O que ainda não se sabe

O teste tem uma execução por célula da tabela. Com uma tarefa de cada tipo por modelo, qualquer resultado pode mudar com outra rodada. Esses agentes também mudam rápido, e as versões testadas podem já não ser as que você tem instaladas.

Não se sabe por que o modelo, em muitas execuções, dá a tarefa por concluída sem alterar o código. O mesmo vale para o desempenho do Hermes com o 120B, que não passou em nenhuma das três tarefas. As duas correções possíveis para o Codex com o 9B não foram comprovadas aqui.

- Confira se o servidor usa o backend certo antes de tirar conclusões sobre o modelo.
- Não trate uma resposta do agente como prova de que a tarefa foi feita. Verifique o código alterado.
- Lembre que o resultado vale para as versões de Claude Code, Codex, OpenCode, Hermes e Lemonade que foram usadas.

## O que você pode fazer

1. Escolha o modelo pelo que a sua máquina roda de verdade. Resultado esperado: você sabe se está trabalhando com um modelo de 9B, de 30B ou de 120B.
2. Teste pelo menos duas ferramentas com o mesmo modelo antes de concluir que o modelo não serve. Resultado esperado: se uma ferramenta falha e outra passa, o problema estava na ferramenta, e você sabe disso.
3. Confira qual backend do llama.cpp o seu servidor está usando. Resultado esperado: você sabe se a resposta do modelo vem de um motor adequado à sua placa.
4. Ao fim de cada tarefa, abra o código alterado, e não só a resposta do agente. Resultado esperado: você vê se algo mudou de fato no repositório.
5. Se o Codex parar no início com um modelo de 9B, leia o log do servidor. Resultado esperado: a mensagem sobre a mensagem de sistema que precisa vir primeiro aparece no log.
6. Atualize o Lemonade e confira o limite de tempo configurado. Resultado esperado: as execuções longas não são cortadas por erro de tempo limite em cerca de dois minutos.

## Glossário

- Harness: programa que organiza o agente em volta do modelo. Envia instruções, oferece ferramentas, recebe as respostas e decide quando a tarefa termina.
- API: contrato entre dois programas sobre o formato das mensagens enviadas e recebidas.
- Messages API, Responses API e Chat Completions API: três formatos de API citados no teste, cada um usado por um ou mais agentes.
- Template de chat: regra que organiza as mensagens em um texto no formato que o modelo entende.
- llama.cpp: motor que roda modelos de linguagem localmente.
- Backend: versão do motor usada pelo servidor para rodar o modelo, que pode ser mais ou menos adequada à sua placa.
- ROCm: plataforma da AMD para usar a placa de vídeo no processamento de IA.
- Parâmetros (9B, 30B, 120B): tamanho do modelo em bilhões. Quanto maior, em geral, mais memória ele exige.
- Token: pedaço de texto que o modelo lê e escreve.
- Janela de contexto: quantidade de texto que o modelo considera de uma vez.
- Teste oculto: verificação que o agente não vê, usada para decidir se a tarefa passou.
- Proxy: programa intermediário que recebe as requisições e as repassa ao servidor, podendo alterá-las.

## Para onde ir depois

- Monte uma rodada pequena: um modelo, dois harnesses e uma tarefa de correção de bug.
- Registre, em cada execução, se o código mudou no fim e se a tarefa passou nos testes.
- Ao trocar de modelo ou de servidor, refaça a checagem do backend antes de comparar resultados.

## Além do vídeo

- Um teste anterior com o Cursor, rodado sobre o mesmo modelo, em que a ferramenta também pesou mais do que se esperava.
- Um experimento anterior com o harness de agente do DeepSeek, que serviu de base para o ambiente de testes.
- A primeira rodada completa de 36 execuções, descartada depois de se descobrir o problema do backend do Lemonade.
