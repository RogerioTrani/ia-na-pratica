# O que o `/FastFix Driver` acha quando o touchpad 'quebrou' do nada

_2026-12-14 · tutorial_

Este tutorial ensina a diagnosticar e reativar um touchpad que parou de responder no Windows, usando o FastFix, um conjunto de skills que roda no Claude Code. Você vai aprender a descrever a pane ao comando, a ler o resultado da varredura de dispositivos e a distinguir um aparelho desativado de um aparelho com defeito de hardware. Também vai ver como confirmar a reativação e guardar o registro com o comando de desfazer. No fim, você terá um método para checar o estado de um dispositivo antes de assumir que ele quebrou.

## O que você terá no fim

Ao final, o touchpad do seu notebook volta a responder ao dedo, sem troca de peça e sem sair do terminal. Você também terá aprendido a fazer uma checagem de dispositivo antes de dar um aparelho como quebrado.

Você vai saber interpretar a linha do touchpad na saída do diagnóstico, confirmar a reativação com segurança e localizar o registro das alterações, que contém o caminho para desfazê-las.

Fonte: <https://github.com/sandeco/fast-fix>

## Como isso funciona

![O driver fica entre o Windows e o aparelho, fazendo a comunicação entre os dois.](figuras/02-como-isso-funciona.png)

_O driver fica entre o Windows e o aparelho, fazendo a comunicação entre os dois._

Quando um mouse, um touchpad ou outro dispositivo para de responder, a causa costuma estar em configuração ou no driver. Driver é o programa que faz o Windows conversar com o aparelho. Um aparelho pode estar desativado pelo sistema, o que não é defeito físico, ou ter um driver com erro. Por isso, antes de concluir que a peça queimou, vale checar o estado dele.

O FastFix é um conjunto de skills para diagnosticar e otimizar computadores com Windows, macOS e Linux. Uma skill é um conjunto de instruções que o agente segue para executar uma tarefa específica. No Claude Code, cada skill é chamada por um comando com barra, como /fast-fix-drivers. A skill de drivers trata de dispositivo sumido ou driver com erro.

O agente primeiro só lê o computador e gera um relatório com um plano de ação. Ele altera o sistema somente depois que você aprova cada item. Antes de qualquer mudança, cria um ponto de restauração, e tudo pode ser desfeito com o comando fast-fix-undo. Essa ordem é o que torna o processo seguro: a leitura vem antes e a escrita depende da sua resposta.

Fonte: <https://github.com/sandeco/fast-fix>

## Antes de começar

Você precisa de um notebook com o Windows atualizado e do Claude Code aberto no terminal. Claude Code é uma ferramenta de programação com IA que roda no terminal, lê o código do projeto e executa tarefas por linguagem natural. Tenha também à mão um mouse USB reserva, para a parte final do teste.

Para instalar o Claude Code no Windows, use o PowerShell com o comando abaixo. Depois, navegue até a pasta do seu projeto e rode claude para abrir a ferramenta.

```
irm https://claude.ai/install.ps1 | iex
```

Fonte: <https://github.com/anthropics/claude-code>

## Instalar o FastFix

Com o Claude Code instalado, baixe o repositório do FastFix e abra o PowerShell na pasta do projeto. Rode o instalador, que copia as skills para a pasta global do Claude Code, em ~/.claude/skills/.

Depois de instalar, reinicie o Claude Code. Sem o reinício, as skills novas podem não aparecer para o agente.

```
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Fonte: <https://github.com/sandeco/fast-fix>

## Passo a passo

1. descreva a pane para o comando. Abra o Claude Code em qualquer pasta, já que o alvo é o notebook, e chame o comando de diagnóstico de drivers com a descrição do problema, dizendo se o cursor parou de vez ou só travou. Resultado esperado: o agente repete o problema relatado e começa a listar os dispositivos de entrada.
2. deixe a varredura terminar. Acompanhe a lista até a última linha, sem interromper, porque um aparelho que não foi checado pode esconder a causa. Resultado esperado: a lista sobe com cada dispositivo de entrada e o estado dele, uma linha por aparelho.
3. confirme se o aparelho está desativado ou com defeito. Leia a linha do touchpad com calma. Se ela indicar estado desativado e nenhum defeito de hardware, o problema é de configuração. Resultado esperado: a saída marca o touchpad como desativado e descarta defeito de hardware.
4. confirme a reativação. Quando o agente perguntar se deve aplicar a mudança, confira se o alvo é o touchpad e responda sim. Resultado esperado: a linha de toque volta ao estado habilitado e some da lista de problemas.
5. leia o registro com o comando de desfazer. Abra o log salvo em ~/fast-fix/logs/ e guarde-o antes de fechar a janela. Resultado esperado: aparecem o que foi alterado e a linha de desfazer no registro salvo.
6. Teste: arraste o dedo na superfície do touchpad, sem nenhum mouse USB conectado. Resultado esperado: o cursor anda junto com o dedo, e o mouse USB deixa de ser necessário.

Fonte: <https://github.com/sandeco/fast-fix>

## Comando de diagnóstico

Este é o comando que abre o diagnóstico de drivers no Claude Code. Depois dele, escreva em linguagem comum o que parou de funcionar, como nas palavras que você usaria para descrever a pane a um técnico.

Se você quiser apenas ver o relatório, sem nenhuma alteração no sistema, use a variante somente leitura, que aparece na seção de próximos passos.

```
/fast-fix-drivers
```

Fonte: <https://github.com/sandeco/fast-fix>

## Comando de desfazer

Este é o comando que desfaz as ações registradas no log. Ele só roda quando chamado pelo nome, e você deve usá-lo sempre que o dispositivo voltar a falhar e precisar de reversão.

No Codex, o mesmo comando é usado com o prefixo cifrão, como $fast-fix-undo. No Claude Code e no Antigravity, o prefixo é a barra.

```
/fast-fix-undo
```

Fonte: <https://github.com/sandeco/fast-fix>

## Onde ficam os arquivos

![As três pastas do FastFix: logs, backup e relatórios, dentro de ~/fast-fix.](figuras/08-onde-ficam-os-arquivos.png)

_As três pastas do FastFix: logs, backup e relatórios, dentro de ~/fast-fix._

O FastFix organiza o que faz em três pastas dentro da sua pasta de usuário. Em ~/fast-fix/logs/ ficam o que foi feito e o comando para desfazer. Em ~/fast-fix/backup/ ficam cópias de registro, configurações e drivers, feitas antes de qualquer mudança. Em ~/fast-fix/relatorios/ ficam os relatórios em Markdown e em HTML.

Guarde a pasta de logs. Se o problema voltar dias depois, é ali que está o registro do que foi alterado e o caminho para voltar atrás.

Fonte: <https://github.com/sandeco/fast-fix>

## Exemplo completo

Exemplo: um touchpad deixa de responder de repente, e a primeira reação seria trocar a peça. Em vez disso, você abre o Claude Code, chama o diagnóstico de drivers e descreve que o touchpad parou de funcionar e que você quer saber o que houve.

O agente repete o problema e lista os dispositivos de entrada. Você deixa a lista terminar. Na linha do touchpad, o diagnóstico marca o aparelho como desativado e descarta defeito de hardware. Então o problema é de configuração, e não há motivo para levar o notebook à assistência.

Quando o agente pergunta se pode aplicar a reativação, você confere se o alvo é o touchpad e responde sim. O toque volta, e o registro fica salvo com o comando de desfazer. Para encerrar, você passa o dedo na superfície, sem mouse externo, e o cursor segue o toque.

Fonte: <https://github.com/sandeco/fast-fix>

## Teste de pronto

- [ ] O cursor segue o dedo na superfície do touchpad com o mouse USB desconectado.
- [ ] A linha do touchpad aparece como habilitada e não está mais na lista de problemas.
- [ ] O registro existe na pasta ~/fast-fix/logs/ e mostra a linha de desfazer.

Fonte: <https://github.com/sandeco/fast-fix>

## Erros comuns e cuidados

Antes de confiar no resultado, separe o que é fato do que é hipótese. O estado desativado vem da saída do diagnóstico. Já a conclusão de que o aparelho funciona depois da reativação só se confirma com o teste no dedo.

O agente pede confirmação expressa antes de alterar o sistema. Esse é o ponto de risco do processo, e a sua resposta decide a escrita. Por isso, não responda sim sem conferir o alvo.

- Fechar a janela antes de a lista terminar: aparelhos que não foram checados podem esconder a causa. Deixe a varredura concluir.
- Reativar o dispositivo errado: se o toque não voltar, a reativação pode ter mirado outro aparelho. Peça para o comando refazer a varredura apontando o touchpad.
- Cursor que anda com o mouse USB, mas ignora o dedo: pode haver outro aparelho desativado. Rode a varredura de novo e repita a confirmação.
- Registro não salvo: sem o log, não há como desfazer de fora do processo. Peça o resumo da operação na mesma conversa antes de fechar a janela.
- Diagnóstico que não aponta desativado: leia o que a varredura sugere antes de agir. O FastFix mostra as opções antes de aplicar qualquer mudança.

Fonte: <https://github.com/sandeco/fast-fix>

## Glossário

- Touchpad: a superfície sensível no notebook que substitui o mouse e responde ao toque do dedo.
- Driver: o programa que faz o sistema operacional conversar com um aparelho, como o touchpad ou uma impressora.
- Dispositivo desativado: aparelho que o sistema desligou por configuração. Ele não tem defeito físico e pode ser reativado.
- Terminal: a janela de texto onde se digitam comandos para o computador ou para uma ferramenta, como o Claude Code.
- Claude Code: ferramenta de programação com IA que roda no terminal e executa tarefas por linguagem natural.
- Skill: conjunto de instruções que o agente segue para executar uma tarefa específica, chamada por um comando com barra.
- Log: registro salvo das alterações feitas no sistema, com o caminho para desfazê-las.
- Ponto de restauração: cópia do estado do sistema criada antes de uma mudança, usada para voltar atrás se algo der errado.

## Para onde ir depois

- Para ver o relatório sem nenhuma alteração no sistema, use /fast-fix report-only.
- Se o toque voltar a falhar depois, leia o log em ~/fast-fix/logs/ e use o comando de desfazer.
- Para outros problemas do computador, o repositório traz skills para impressora (/fast-fix-printer), rede (/fast-fix-network), energia (/fast-fix-power) e disco (/fast-fix-disk).
- Pratique o teste do cursor em outro dispositivo de entrada, sempre começando pela leitura do estado antes de qualquer reativação.

Fonte: <https://github.com/sandeco/fast-fix>

## Além do vídeo

- Diagnóstico completo com relatório e plano de ação, pelo comando /fast-fix, e a versão do mesmo conjunto para Codex e Antigravity.
- Relatórios gerados em Markdown e em HTML, guardados em ~/fast-fix/relatorios/.
