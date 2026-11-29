# Pare de queimar cota no Claude Code com 1 comando

_2026-11-29 · tutorial_

Cada mensagem numa sessão longa do Claude Code carrega o histórico da conversa, e esse peso gasta a cota de uso. Esta apostila ensina o hábito de zerar o contexto com /clear quando o assunto muda e de condensá-lo com /compact quando a mesma entrega continua. Você vai abrir o Claude Code no projeto, encher a sessão, aplicar os dois comandos e fazer um teste de uma pergunta que prova se a conversa antiga sumiu. Ao final, você sabe escolher entre limpar e condensar e reconhece o erro mais comum de quem confunde os dois.

## O que você terá no fim

Ao terminar esta apostila, você terá um fluxo de trabalho completo para o dia a dia no terminal: abrir o Claude Code no projeto, deixar a sessão crescer com uma tarefa, condensar a conversa quando o assunto continua, zerar o contexto quando o assunto muda e enviar a próxima tarefa com a janela limpa.

Você também terá um teste de uma pergunta que confirma se a limpeza funcionou. Em vez de torcer para que a conversa velha tenha sumido, você verifica. O fluxo serve para quem usa o Claude Code todo dia e vê a cota acabar cedo.

Nenhum passo exige configuração nova. Tudo acontece dentro do terminal, com dois comandos de barra: /clear e /compact.

Fonte: <https://code.claude.com/docs/en/commands>

## Como isso funciona

O Claude Code é uma ferramenta de programação com agente que vive no terminal, entende o seu código e executa tarefas rotineiras, explica código complexo e cuida de fluxos do git, tudo por comandos em linguagem natural. Durante uma sessão, ele mantém o contexto: a memória de trabalho da conversa, formada pelas suas mensagens, pelas respostas e pelos arquivos que ele leu.

O modelo não guarda memória entre mensagens por conta própria. A cada pergunta, o histórico da conversa viaja junto. Por isso, cada nova mensagem numa sessão longa carrega mais texto que a anterior, e esse texto pesa na sua cota mesmo quando trata de um assunto que você já abandonou. Exemplo: imagine que você pediu uma análise longa de um projeto de manhã e à tarde quer só listar os pontos de entrada. Se a análise continuar na sessão, ela vai junto em cada mensagem da tarde.

Existem dois comandos de barra para controlar isso. O /compact resume a conversa até aqui para liberar contexto: o texto bruto sai, o resumo fica, e o modelo mantém o fio da tarefa. O /clear inicia uma nova conversa com o contexto vazio dentro do mesmo projeto, e a conversa anterior continua disponível para ser retomada depois com /resume.

A regra de decisão cabe numa linha: mesma entrega pede condensar, assunto novo pede limpar. Carregar um resumo antigo para uma tarefa sem relação é custo sem retorno, porque cada mensagem nova paga de novo por texto irrelevante.

Fonte: <https://code.claude.com/docs/en/commands>

## Antes de começar

Confira os quatro requisitos abaixo antes de seguir. O repositório oficial do Claude Code traz as instruções de instalação, e a documentação de setup tem mais opções, passos de desinstalação e solução de problemas.

- Windows, macOS ou Linux, com um terminal aberto.
- Uma conta com acesso ao Claude Code.
- O Claude Code já instalado, conforme o repositório oficial em github.com/anthropics/claude-code.
- Um projeto com alguns arquivos de código. Um projeto pequeno já serve, porque a análise dele é o que vai encher a sessão no exemplo.

Fonte: <https://github.com/anthropics/claude-code>

## Instalação do Claude Code

Se ainda não instalou, o repositório oficial lista os comandos abaixo. As quatro linhas são alternativas, e você usa só a do seu sistema: a primeira é a forma recomendada para macOS e Linux, a segunda é o Homebrew para macOS e Linux, a terceira é a forma recomendada para Windows e a quarta é o WinGet para Windows.

A instalação por npm está marcada como descontinuada no repositório, então prefira uma das opções acima. A documentação de setup em code.claude.com/docs/en/setup detalha outras opções e a solução de problemas.

```
curl -fsSL https://claude.ai/install.sh | bash
brew install --cask claude-code
irm https://claude.ai/install.ps1 | iex
winget install Anthropic.ClaudeCode
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo

![Cinco etapas do fluxo: abrir, encher, condensar, zerar e enviar a tarefa leve.](figuras/05-passo-a-passo.png)

_Cinco etapas do fluxo: abrir, encher, condensar, zerar e enviar a tarefa leve._

1. Abra o Claude Code no projeto. No terminal, entre na pasta do projeto e rode o comando da seção seguinte. Resultado esperado: a interface do Claude Code abre no terminal, pronta para receber a primeira mensagem.
2. Encha a sessão com uma tarefa. Peça uma análise longa do projeto, como uma explicação detalhada da arquitetura dele. Resultado esperado: o Claude Code responde com uma explicação longa e a conversa passa a carregar esse histórico.
3. Condense a conversa com /compact, se você continua na mesma entrega. Resultado esperado: o histórico é trocado por um resumo e pelos últimos arquivos lidos. Na gravação do vídeo, as mensagens caíram de 13,5 mil para 10,1 mil tokens.
4. Zere o contexto com /clear, se o assunto mudou. Resultado esperado: a conversa é apagada da janela atual e a sessão volta limpa, dentro do mesmo projeto.
5. Envie a próxima tarefa, leve, com a janela limpa, como perguntar qual arquivo define as rotas. Resultado esperado: o Claude Code responde só sobre o projeto atual, sem referência à análise anterior.
6. Faça o teste da seção "Teste de pronto" para provar que a análise velha sumiu.

Fonte: <https://code.claude.com/docs/en/commands>

## Passo 1: abrir o Claude Code

Entre na pasta do projeto e rode o comando abaixo. A pasta importa porque o agente lê o código a partir de onde você o inicia, e esse diretório define o que cabe na conversa. Cada arquivo que ele abre vira texto dentro do contexto. Começar na raiz certa evita carregar projetos vizinhos sem necessidade.

Quando der certo, a interface abre no terminal com o cursor esperando sua primeira mensagem. Ainda não há nada acumulado: esse é o ponto zero da cota que você vai observar nos próximos passos.

```
claude
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo 2: encher a sessão

Peça uma tarefa que gere uma resposta longa, como a explicação em detalhes da arquitetura do projeto aberto. O objetivo é simular o dia a dia: a sessão acumula leituras de arquivos, respostas e ideias.

Como o histórico inteiro viaja a cada pergunta, cada nova mensagem custa mais que a anterior. Quando a resposta terminar, você terá uma explicação extensa no terminal e um contexto já pesado. Na gravação do vídeo, um projeto de 14 arquivos deixou 18,3 mil tokens na sessão, 13,5 mil deles em mensagens. O comando /context mostra essa conta a qualquer momento. Esse peso é o que os próximos passos tratam, antes que ele consuma sua cota com assunto que você não vai mais usar.

## Passo 3: condensar com /compact

Se você vai continuar na mesma entrega, rode o comando abaixo no prompt. Ele resume a conversa até aqui para liberar contexto, mantendo o fio da tarefa. É uma compressão com perda controlada: o texto bruto dá lugar a um resumo e aos últimos arquivos lidos, que o modelo ainda usa para trabalhar.

Quando funcionar, o histórico é substituído por um resumo. Na gravação do vídeo, as mensagens caíram de 13,5 mil para 10,1 mil tokens, cerca de um quarto a menos. Num ensaio com uma conversa menor, de 5,4 mil tokens, o /compact fez as mensagens subirem para 10,4 mil: em conversa curta ele não economiza. Guarde esse comando para tarefas que dependem do que veio antes, porque o resumo carrega só o essencial dessa linha de trabalho. A lista completa de comandos está em code.claude.com/docs/en/commands.

```
/compact
```

Fonte: <https://code.claude.com/docs/en/commands>

## Passo 4: zerar com /clear

![Mesma entrega pede /compact; assunto novo pede /clear.](figuras/09-passo-4-zerar-com-clear.png)

_Mesma entrega pede /compact; assunto novo pede /clear._

Terminou a tarefa e o próximo assunto não tem relação com ela? Rode o comando abaixo no prompt. Ele inicia uma nova conversa com o contexto vazio dentro do mesmo projeto, e a conversa anterior continua disponível para ser retomada depois com /resume.

Quando funcionar, a conversa volta ao estado inicial, sem a análise anterior. Na gravação do vídeo, o total caiu de 14,9 mil para 5 mil tokens: as mensagens ficaram em 130 tokens, e o que sobra é a base fixa do sistema (2,3 mil do prompt e 2,6 mil das ferramentas). Esse é o gesto que mais protege sua cota, e ele leva um segundo para fazer. A regra: assunto novo pede /clear, mesma entrega pede /compact.

```
/clear
```

Fonte: <https://code.claude.com/docs/en/commands>

## Passo 5: enviar a próxima tarefa leve

Com o contexto zerado, mande a nova tarefa de forma direta, como perguntar qual arquivo define as rotas. A resposta nasce de uma janela enxuta, então cada token trabalha só no problema atual.

Isolar tarefas em sessões curtas segue o mesmo princípio de isolar processos: estado compartilhado acumula ruído e custo. Quando der certo, a resposta aparece focada, sem reflexos da explicação anterior. O ganho vem de duas fontes: menos texto reenviado a cada mensagem e menos conteúdo antigo na conversa. Repita esse ciclo toda vez que trocar de assunto.

## Exemplo completo

Imagine que você abre o Claude Code na pasta de um projeto pequeno e pede uma explicação detalhada da arquitetura dele. A resposta vem longa, e a sessão já carrega esse texto.

Agora há dois caminhos. Se o próximo pedido continua a mesma entrega, por exemplo detalhar uma parte da arquitetura que acabou de ser explicada, você roda /compact: a conversa vira um resumo e o trabalho segue. Se o próximo pedido é outro assunto, como perguntar qual arquivo define as rotas, você roda /clear e manda o pedido na janela limpa.

Depois do /clear, você pergunta ao Claude Code o que ele explicou antes sobre o projeto. Como a análise saiu do contexto, ele só cita o que veio depois do /clear. Na gravação do vídeo, lembrou apenas da pergunta sobre as rotas e avisou que a conversa começou ali. Essa resposta é a prova de que a análise velha deixou de pesar nas suas mensagens.

Fonte: <https://code.claude.com/docs/en/commands>

## Teste de pronto

O teste funciona porque só uma sessão com histórico consegue responder a uma pergunta sobre o que foi explicado antes. Um teste de estado vale mais que a sensação de que funcionou.

- [ ] Depois de rodar /clear, pergunte ao Claude Code o que ele explicou antes sobre o projeto.
- [ ] Resultado esperado: ele só cita o que veio depois do /clear, ou diz que não há conversa anterior, e não repete a análise longa.
- [ ] Se ele ainda lembra da análise, você usou /compact no lugar de /clear. Rode /clear e repita a pergunta.
- [ ] Confirme que a análise sumiu na segunda tentativa antes de seguir para a próxima tarefa.

Fonte: <https://code.claude.com/docs/en/commands>

## Erros comuns e cuidados

O erro mais comum é confundir os dois comandos. O /compact mantém um resumo da conversa, então o modelo ainda lembra do assunto. O /clear começa sem a conversa, só com a base fixa do sistema. Se você queria esquecer a análise e usou /compact, a memória continua lá, e o teste da seção anterior mostra isso na hora.

- Use /compact só quando a tarefa seguinte depende do que veio antes, porque o resumo carrega só o essencial dessa linha de trabalho.
- Use /clear quando o assunto muda: resumo velho levado para outra tarefa é custo sem retorno.
- Lembre que /clear não perde a conversa anterior de vez: ela continua disponível para ser retomada depois com /resume.
- Abra o Claude Code na pasta certa do projeto, porque o diretório de início define o que o agente lê.
- Confirme o resultado de cada comando na tela antes de passar ao próximo passo.

Fonte: <https://code.claude.com/docs/en/commands>

## Glossário

- Contexto: a memória de trabalho da sessão, formada pelas mensagens, pelas respostas e pelos arquivos que o Claude Code leu.
- Cota: o limite de uso da sua conta, que o histórico carregado a cada mensagem ajuda a consumir.
- Token: pedaço de texto que o modelo processa; mais texto na conversa significa mais tokens por mensagem.
- Comando de barra: comando digitado no prompt do Claude Code que começa com /, como /clear e /compact.
- /compact: comando que resume a conversa até aqui para liberar contexto.
- /clear: comando que inicia uma nova conversa com o contexto vazio dentro do mesmo projeto.
- /context: comando que mostra quanto do contexto está ocupado e por qual categoria.
- /resume: comando que retoma uma conversa anterior.
- Sessão: uma conversa contínua com o Claude Code dentro de um projeto.

## Plano de 7 dias

- Dia 1: confira os requisitos e instale o Claude Code, se ainda não estiver instalado.
- Dia 2: abra o Claude Code na pasta de um projeto e peça uma análise longa para ver a sessão crescer.
- Dia 3: rode /compact no meio de uma tarefa e compare o /context antes e depois.
- Dia 4: rode /clear ao trocar de assunto e mande uma tarefa leve na janela limpa.
- Dia 5: faça o teste da pergunta sobre o que foi explicado antes e confirme que a análise sumiu.
- Dia 6: provoque o erro comum de propósito, usando /compact onde deveria usar /clear, e repita o teste para ver a diferença.
- Dia 7: trabalhe um dia inteiro aplicando a regra: assunto novo pede /clear, mesma entrega pede /compact.

## Para onde ir depois

Contexto é estado, e tudo o que fica na sessão volta a pesar a cada mensagem. Trate cada tarefa como um processo com começo, meio e fim.

- Consulte a referência de comandos em code.claude.com/docs/en/commands para conhecer os outros comandos de barra.
- Leia a documentação de setup em code.claude.com/docs/en/setup para opções de instalação e solução de problemas.
- Pratique o ciclo todos os dias até virar hábito: /clear ao trocar de assunto, /compact quando a mesma entrega ficar longa.
- Use o comando /bug dentro do Claude Code para reportar problemas, ou abra uma issue no repositório oficial.

Fonte: <https://code.claude.com/docs/en/commands>

## Além do vídeo

- O comando /resume retoma uma conversa anterior depois de um /clear.
- O repositório oficial lista instalação por Homebrew, WinGet e script, e marca a instalação por npm como descontinuada.
- O comando /bug reporta problemas diretamente de dentro do Claude Code.
- O repositório oficial tem plugins desenvolvidos em claude-plugins-official.
- A documentação de setup traz opções de instalação, passos de desinstalação e solução de problemas.
- A comunidade oficial do Claude Developers no Discord reúne quem usa o Claude Code.
- A documentação oficial explica como os dados de uso são coletados e retidos.
