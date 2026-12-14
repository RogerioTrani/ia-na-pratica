# Codex CLI no Windows com conta gratuita do ChatGPT

_2026-12-14 · tutorial_

O Codex criou um controle de despesas em Python, com dados de exemplo e testes, e os dois testes passaram em 59 segundos. Tudo rodou no Windows com uma conta gratuita do ChatGPT. Esta apostila reúne os comandos na ordem certa, o que você deve ver em cada passo e a saída para o erro de acesso negado no PowerShell.

## O que você precisa

O Codex vem incluído em todos os planos do ChatGPT, até o gratuito, que usa o modelo GPT-6 Luna com limite mensal. O programa é gratuito e de código aberto. O modelo roda na nuvem da OpenAI, então você não precisa de placa de vídeo.

- Windows 11 (ou Windows 10 atualizado)
- Conta do ChatGPT, pode ser a gratuita
- Node.js já instalado
- Git já instalado
- Cerca de 436 MB livres em disco

Fonte: <https://github.com/openai/codex>

## Passos 1 e 2: instalar e conferir a versão

No PowerShell, rode o comando de instalação. O npm vem junto com o Node.js. A instalação leva cerca de 10 segundos e termina sem mensagem de erro.

Depois rode codex --version. O terminal imprime o número da versão, que pode ser diferente do seu vídeo. Se aparecer um erro em vez do número, repita a instalação.

Se o PowerShell disser que a execução de scripts está desativada, rode Set-ExecutionPolicy RemoteSigned -Scope CurrentUser uma vez e tente de novo. O escopo CurrentUser libera os scripts só para o seu usuário.

Fonte: <https://github.com/openai/codex>

## Passos 3 e 4: pasta do projeto e Git

Rode os comandos um de cada vez. O mkdir cria a pasta (atalho do New-Item) e o cd entra nela. O Codex trabalha na pasta em que você o inicia, e uma pasta vazia deixa claro tudo o que ele criar.

O git init guarda versões dos arquivos. O Codex reconhece a pasta com Git e começa no modo normal de trabalho, e você pode voltar atrás se não gostar de uma mudança. Se o terminal não reconhecer o comando, instale o Git e abra o PowerShell de novo.

- Se a pasta não for encontrada, confira se o nome está igual (com o hífen) e rode o cd de novo.

Fonte: <https://git-scm.com/docs/git-init>

## Passos 5 a 7: entrar, confiar na pasta e ver o limite

Digite codex na pasta do projeto e escolha Sign in with ChatGPT. O navegador abre, você entra na conta e volta ao terminal. Sem navegador, escolha a opção de entrar com código de dispositivo. A chave de API cobra por uso, então o caminho gratuito é o login pelo ChatGPT.

Na tela Folder access, que pergunta "Trust this folder?", escolha a primeira opção, Trust and continue. A escolha fica salva e a pergunta aparece uma vez por pasta. Depois abre a tela principal, com a caixa Ask Codex to do anything.

Dentro do Codex, digite /status e aperte Enter. O painel mostra modelo, permissões, arquivo de instruções carregado e conta (free), com uma barra do limite mensal. Quando a barra chega a zero, espere o horário de renovação mostrado ao lado.

Fonte: <https://learn.chatgpt.com/docs/codex/cli>

## Passo 8: o primeiro pedido

Cole o pedido na caixa do Codex e envie com Enter. O Codex cria três arquivos, roda o programa (Food $144.45, total geral $396.50) e roda os testes. Dois passam, em cerca de 59 segundos.

Se os testes falharem na primeira rodada por permissão de pasta temporária no Windows, espere. O Codex ajusta o teste e roda de novo sozinho.

Fonte: <https://learn.chatgpt.com/docs/codex/cli>

## Passo 9 e teste: checkpoint e conferência

Rode os dois comandos, um de cada vez, na pasta do projeto. O Git confirma o registro com os arquivos criados pelo Codex. O guia da OpenAI recomenda um checkpoint no Git antes e depois de cada tarefa, para você poder desfazer o que o agente fez.

Para conferir os testes, olhe o fim da resposta do Codex. Ele deve dizer que os dois testes passaram, com Food em $144.45 e total geral de $396.50. Para repetir, peça ao Codex o texto abaixo.

Fonte: <https://git-scm.com/docs/git-commit>

## Erro de acesso negado no PowerShell

Se todos os comandos falharem com acesso negado, verifique o seu PowerShell 7. A versão empacotada, instalada por padrão pela Microsoft Store e pelo Winget, não funciona com a área protegida do Codex. O problema vem do atalho de WindowsApps que o pacote MSIX cria. A pasta C:\Program Files\PowerShell\7\pwsh.exe é a que o Codex consegue abrir.

Desinstale a versão empacotada e instale a não empacotada, pelo instalador MSI oficial ou pelo comando abaixo. Depois reinicie o Codex e o terminal. Quem nunca instalou o PowerShell 7 não vê esse erro, porque o Codex usa o PowerShell que vem com o Windows.

```
winget install Microsoft.PowerShell --installer-type wix
```

Fonte: <https://github.com/openai/codex/issues/18937>

## Além do vídeo

- O comando /permissions mostra quatro modos: Ask for approval (padrão), Approve for me, Full access e Read only.
- O comando /init gera um arquivo AGENTS.md com instruções que o Codex lê antes de cada tarefa. Um AGENTS.md pessoal pode ficar na pasta .codex do seu usuário e vale para todos os projetos.
- O comando /model permite escolher o modelo e o esforço de raciocínio (baixo, médio, alto e extra alto).
- O Codex também roda localmente com o Ollama, sem enviar nada para fora do computador. O guia do Ollama pede pelo menos 64.000 tokens de contexto.
- Três atalhos: codex exec roda uma tarefa sem a tela de chat, codex resume retoma uma conversa anterior na mesma pasta, e a atualização usa o mesmo comando da instalação.
