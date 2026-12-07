# Acabou o problema de revisar tudo de novo após delegar ao Codex

_2026-12-07 · tutorial_

Esta apostila ensina a delegar uma tarefa de código ao Codex sem revisar tudo linha por linha. Você vai abrir o projeto, ler o arquivo que será alterado e escrever um task.md com o objetivo e os critérios de aceite. Depois, aprende a rodar o Codex com esse arquivo, revisar o diff com /diff e confirmar o resultado com testes. No fim, você tem um fluxo de nove passos que pode repetir em qualquer tarefa do seu projeto.

## O que você terá no fim

Ao terminar esta apostila, você sabe escrever um pedido de tarefa para o Codex que o agente consegue executar sem ambiguidade. Você também sabe como conferir a proposta de mudança antes de aceitá-la e como provar, com testes, que o trabalho atende ao que foi pedido.

O resultado prático é um fluxo que você repete: definir o objetivo, definir os critérios de sucesso, dar o contexto, revisar a proposta, testar e registrar o commit. Com ele, a revisão deixa de ser uma leitura completa do código e passa a ser a checagem do que os critérios exigem.

## Como isso funciona

![O pedido ao Codex reúne o objetivo, o contexto e os critérios de aceite.](figuras/02-como-isso-funciona.png)

_O pedido ao Codex reúne o objetivo, o contexto e os critérios de aceite._

O Codex é um agente de código da OpenAI que roda no seu computador, no terminal. Ele lê o repositório, entende o código existente e propõe mudanças. Ele não pergunta o que você quis dizer: age com base no que está escrito no seu pedido. Por isso, a qualidade do resultado depende diretamente da clareza da tarefa.

A ideia central é separar o que você quer do que o agente faz. Você define o objetivo, que é a mudança desejada, e os critérios de aceite, que são os testes que mostram que a mudança está pronta. O contexto é o código e os arquivos que o agente precisa ver para não inventar nada. Quando essas três partes estão claras, a proposta do agente tende a ser próxima do que você imaginou.

Os critérios de aceite funcionam como um checklist e como um contrato. Eles dizem o que a função precisa fazer, por exemplo lidar com entrada vazia e com número negativo sem travar. Sem eles, você não tem como saber se o agente acertou, e acaba revisando tudo de novo.

Fonte: <https://github.com/openai/codex>

## Antes de começar

Você precisa do Codex CLI instalado e de um projeto com git. O Codex CLI pode ser instalado com npm, com Homebrew ou pelo script oficial de instalação. Depois da instalação, basta rodar codex para começar. Na primeira vez, você pode entrar com a sua conta ChatGPT, usando um plano Plus, Pro, Business, Edu ou Enterprise, ou com uma chave de API, que exige configuração adicional.

- Instalação com npm: rode o comando de instalação global do pacote @openai/codex.
- Instalação com Homebrew: use brew install --cask codex.
- Instalação pelo script oficial: use o comando curl do repositório oficial, para macOS e Linux, ou o comando powershell, para Windows.
- Depois de instalar, rode codex para começar e escolha Sign in with ChatGPT.

```
npm install -g @openai/codex
```

Fonte: <https://github.com/openai/codex>

## Passo a passo

![Os primeiros passos, do repositório aberto até os critérios de sucesso definidos.](figuras/04-passo-a-passo.png)

_Os primeiros passos, do repositório aberto até os critérios de sucesso definidos._

1. Passo 1, abra o repositório: no terminal, entre na pasta do projeto com cd. Resultado esperado: o terminal mostra o nome do diretório no prompt.
2. Passo 2, leia o arquivo que vai mudar: abra o arquivo-alvo com cat ou com o seu editor. Resultado esperado: o conteúdo aparece na tela, com as funções e variáveis.
3. Passo 3, escreva o objetivo em uma frase: crie o arquivo task.md com uma frase clara sobre o que o código deve fazer. Resultado esperado: o task.md existe com a frase escrita.
4. Passo 4, defina os critérios de sucesso: adicione ao task.md uma seção chamada Critérios, com os testes que a mudança precisa passar. Resultado esperado: o task.md tem a seção Critérios com os testes esperados.
5. Passo 5, rode o Codex com o contexto: execute o codex com a tarefa entre aspas, apontando para o task.md. Resultado esperado: o terminal mostra que o Codex está analisando o repositório e gerando uma proposta de mudança.
6. Passo 6, revise a proposta: dentro da sessão do Codex, use /diff para comparar a proposta com o código original. Resultado esperado: o Codex mostra o diff, e você aprova ou recusa a mudança.
7. Passo 7, execute os testes: rode os testes definidos nos critérios. Resultado esperado: a saída mostra todos os testes passando, com status OK.
8. Passo 8, faça o commit e envie: registre a mudança com uma mensagem que cite o task.md e envie para o remoto com git push. Resultado esperado: o commit é criado e o terminal mostra o hash e a mensagem.
9. Passo 9, repita com outra tarefa: escolha outra feature do projeto e repita o processo completo. Resultado esperado: o mesmo padrão se aplica a qualquer tarefa de código.

## Comando 1: entrar no projeto

Troque o caminho pelo diretório real do seu projeto. Antes de pedir qualquer coisa ao agente, confirme onde você está. Se o terminal mostrar o diretório errado, o Codex vai ver o código errado e a proposta vai ser genérica.

Fonte: <https://github.com/openai/codex>

## Comando 2: ler o arquivo que vai mudar

Leia o arquivo antes de escrever a tarefa. Você precisa ver as funções, os parâmetros e o que cada uma faz hoje. Esse conhecimento vira o contexto do pedido.

Fonte: <https://github.com/openai/codex>

## Comando 3: escrever o objetivo

O objetivo é a frase que diz exatamente o que o código deve fazer. O Codex segue o que está escrito e não adivinha a intenção. Seja específico e curto. Uma frase bem escrita vale mais que um parágrafo confuso. Este comando cria o task.md com a frase do objetivo.

Fonte: <https://github.com/openai/codex>

## Comando 4: definir os critérios de sucesso

Os critérios são testes simples que a mudança precisa atender. No exemplo, a função deve aceitar strings vazias e números negativos sem erro, e o log deve registrar quando a entrada for inválida. Esses critérios são o seu checklist: quando os testes passam, o trabalho está pronto para aceitação.

Fonte: <https://github.com/openai/codex>

## Comando 5: rodar o Codex com a tarefa

Com o task.md pronto, o Codex recebe a tarefa e lê o projeto. Ele vai agir com base no que você escreveu. Se o pedido for vago, a proposta será vaga. Se o pedido for específico, a proposta tende a se aproximar do que você imaginou.

O Codex também carrega automaticamente os arquivos AGENTS.md presentes no repositório como contexto persistente. Para automação, existe o modo não-interativo com codex exec, que aparece na documentação oficial.

```
codex "Leia task.md e implemente a tarefa"
```

Fonte: <https://developers.openai.com/codex/cli/reference>

## Comando 6: revisar o diff

Dentro da sessão interativa do Codex, o comando /diff mostra o git diff completo, incluindo os arquivos não rastreados. Leia com atenção, porque o agente pode alterar algo que você não pediu. Se a proposta estiver errada, recuse, ajuste o task.md e rode de novo. A aprovação é feita no prompt do Codex, quando ele exibe a opção de aprovar a ação.

Há também o comando /review, que serve para revisão, como indica a documentação de slash commands.

```
/diff
```

Fonte: <https://developers.openai.com/codex/cli/slash-commands>

## Comando 7: executar os testes

Rode os testes que você escreveu nos critérios. Se a função lida com entrada vazia e número negativo sem erro, e registra no log os casos inválidos, o agente acertou. Se algum teste falhar, leia a mensagem de erro, entenda o que faltou e ajuste a validação no código ou o critério.

## Comando 8: commit com mensagem clara

A mensagem do commit diz o que foi feito, onde foi feito e cita o task.md. Isso ajuda você e a equipe a entender o histórico. Depois do commit, envie a mudança ao repositório remoto com git push.

## Exemplo completo

Exemplo: você tem uma função chamada processar_dados que recebe uma entrada e a usa sem checar o valor. Você quer que ela aceite string vazia e número negativo sem travar e que registre no log os casos inválidos.

Primeiro, você lê o arquivo para ver como a função está escrita hoje. Depois, cria o task.md com o objetivo de adicionar validação de entrada nessa função e acrescenta a seção Critérios com os dois comportamentos esperados. Em seguida, roda o Codex com a tarefa, usa /diff para conferir se ele mexeu só na função certa e, por fim, roda pytest para checar os critérios.

Se o diff mostrar mudanças em outros arquivos que você não pediu, a proposta não está pronta. Você recusa, ajusta o task.md deixando o escopo mais claro e roda de novo.

## Teste de pronto

Use estes pontos para saber se a delegação funcionou de verdade.

- [ ] A função aceita strings vazias sem erro.
- [ ] A função aceita números negativos sem erro.
- [ ] O log registra quando a entrada for inválida.
- [ ] O /diff mostra apenas as alterações que a tarefa pedia.
- [ ] A saída do pytest mostra todos os testes com status passed.

## Erros comuns e cuidados

O erro mais comum é pedir algo genérico sem ter visto o código. Antes de escrever o task.md, leia o arquivo que será alterado. Se o caminho do projeto estiver errado, o agente trabalha no lugar errado, então confirme o diretório com cd.

Se o diff mexer em algo que não foi pedido, não aceite. Volte ao task.md, deixe o objetivo e os critérios mais específicos e rode de novo. Se o agente não entender, use um arquivo de instruções mais curto e direto, sem jargão. Se a tarefa for muito complexa, divida em subtarefas e escreva um task.md para cada uma.

Os testes precisam rodar de verdade. Um critério que ninguém executa não protege nada. Se algum teste falhar, a tarefa não está pronta para aceitação.

A política de aprovação do Codex pode ser configurada ao iniciar pela CLI, com a flag -a ou --ask-for-approval, que aceita os valores untrusted, on-request e never, ou com --full-auto. Confira a opção escolhida antes de deixar o agente agir sozinho.

Fonte: <https://developers.openai.com/codex/cli/reference>

## Glossário

- Agente de código: programa de IA que lê um projeto, propõe e aplica mudanças no código a partir de uma tarefa.
- Critérios de aceite: testes que mostram que a mudança está pronta.
- Contexto: os arquivos e o código que o agente precisa ver para entender a tarefa.
- Diff: comparação entre o código original e a proposta de mudança, mostrando o que foi acrescentado ou removido.
- Commit: registro de uma mudança no histórico do git, com uma mensagem que explica o que foi feito.
- Remoto: cópia do repositório guardada em um servidor, para onde o git push envia as mudanças.
- Terminal: janela de texto onde você digita comandos para o computador.
- Slash command: comando iniciado com barra dentro da sessão do Codex, como /diff.

## Plano de 7 dias

O plano reparte os passos do método em sete dias, sem acrescentar nenhum passo novo.

- Dia 1: abra o repositório e leia o arquivo que vai mudar (passos 1 e 2).
- Dia 2: escreva o objetivo em uma frase no task.md (passo 3).
- Dia 3: defina os critérios de sucesso na seção Critérios (passo 4).
- Dia 4: rode o Codex com o contexto (passo 5).
- Dia 5: revise a proposta com /diff e aprove ou recuse (passo 6).
- Dia 6: execute os testes e faça o commit com mensagem clara (passos 7 e 8).
- Dia 7: repita o processo com outra tarefa do projeto (passo 9).

## Para onde ir depois

Repita o processo com uma feature diferente do seu projeto, começando sempre pelo objetivo e pelos critérios. Quanto mais você pratica, mais preciso fica o seu pedido e menos revisão linha por linha você precisa fazer.

A documentação oficial reúne os comandos e as flags da CLI, os slash commands e os modos não-interativos. A OpenAI Academy também tem o evento Codex 101: Introduction to Agentic Coding, que trata de delegar tarefas, definir requisitos e critérios de sucesso e verificar mudanças antes de aceitar.

- Documentação da CLI: https://developers.openai.com/codex/cli/reference
- Slash commands: https://developers.openai.com/codex/cli/slash-commands
- Modo não-interativo (codex exec): https://developers.openai.com/codex/noninteractive
- Documentação geral do Codex: https://developers.openai.com/codex
- Repositório oficial: https://github.com/openai/codex

## Além do vídeo

- Modo não-interativo com codex exec, para automação, com o exemplo codex exec "Leia task.md e execute os testes".
- Redirecionamento do arquivo task.md pela entrada padrão com codex exec - < task.md.
- Uso de codex "$(cat task.md)" no Linux e no macOS para passar o conteúdo do arquivo como prompt.
- Arquivos AGENTS.md como contexto persistente do repositório, com a documentação em https://developers.openai.com/codex/guides/agents-md.
- Instalação pelo script oficial no Windows, com o comando powershell de instalação.
- Instalação com as binárias do GitHub Releases, com o arquivo codex-aarch64-apple-darwin.tar.gz para Mac com Apple Silicon e os demais arquivos por plataforma.
- Opção de usar o Codex no editor, no VS Code, no Cursor e no Windsurf, pela documentação de IDE.
- Aplicativo de desktop do Codex, aberto com o comando codex app.
- Codex Web, o agente em nuvem, disponível em chatgpt.com/codex.
