# Claude Code e Codex em paralelo, cada um na sua worktree

_2026-12-01 · noticia_

Esta apostila ensina a instalar o cornercase, um multiplexador de terminal feito para rodar agentes de programação em paralelo, e a usar Claude Code e Codex lado a lado, cada um na sua própria worktree do Git. Você vai criar workspaces isoladas, acompanhar pelos ícones da barra lateral quem está trabalhando, quem precisa de você e quem terminou, e revisar as mudanças ao lado de cada agente. Também vai aprender a fechar a janela sem interromper nada e a disparar os dois agentes pela linha de comando, lendo a última resposta de cada um.

## O que você terá no fim

Ao terminar esta apostila, você terá o cornercase instalado no seu sistema e dois agentes de programação trabalhando ao mesmo tempo em projetos isolados. Um deles pode ser o Claude Code e o outro o Codex, mas o cornercase também funciona com outros agentes, como Gemini, Vibe, Grok, Cursor e Copilot, além de mais nove.

Você também vai saber ler a barra lateral, revisar o que cada agente alterou sem sair do lugar e voltar à sessão depois de fechar a janela. No fim, verá como fazer tudo isso por comandos, o que serve para automatizar o fluxo.

Fonte: <https://usecornercase.dev/docs/first-steps/>

## Como isso funciona

![Cada agente ganha uma worktree, uma aba própria e aparece na barra lateral.](figuras/02-como-isso-funciona.png)

_Cada agente ganha uma worktree, uma aba própria e aparece na barra lateral._

Quando você roda vários agentes no mesmo repositório, o maior risco é dois deles editarem o mesmo arquivo ao mesmo tempo. O cornercase resolve isso dando a cada agente uma worktree. Worktree é uma pasta extra do Git, ligada a uma branch própria, criada a partir do mesmo repositório. Cada agente trabalha na sua pasta, com a sua branch, e as alterações de um não aparecem nas do outro até que você as junte.

Além da worktree, cada agente ganha uma aba própria. Você troca de aba para ver cada um sem perder o contexto do que ele está fazendo. A barra lateral mostra o estado de todas as abas de uma vez, então você sabe quem precisa de atenção sem precisar abrir cada uma.

Fonte: <https://usecornercase.dev/docs/guides/projects-workspaces-tabs/>

## Antes de começar

Confirme que o seu sistema é um dos suportados. A instalação cobre Linux e macOS em x86_64 e arm64, e Windows em x64. Algumas funções ainda não funcionam no Windows, e a lista está na documentação de limitações.

Tenha o Git instalado, porque as worktrees são criadas por ele, e um repositório do projeto em que você vai trabalhar. Os agentes que você quer usar, como claude e codex, precisam estar disponíveis no seu terminal, pois o cornercase os inicia a partir dele.

- Sistema: Linux, macOS ou Windows, na arquitetura indicada acima.
- Git instalado no sistema.
- Um repositório do projeto em que você vai trabalhar.
- Os comandos claude e codex disponíveis no terminal, para iniciar cada agente.

Fonte: <https://usecornercase.dev/docs/installation/>

## Instalar no Linux ou macOS

Para instalar no Linux ou no macOS, rode o comando oficial no terminal. Ele baixa o instalador do cornercase e o executa. Ao terminar, o comando cornercase fica disponível no terminal, e você pode confirmar isso rodando o próprio cornercase no passo seguinte.

O cornercase verifica no GitHub, a cada hora, se há uma versão nova. Quando há, aparece um botão de atualização ao lado de Settings. O comando cornercase update faz a mesma atualização pelo terminal.

```
curl -fsSL https://usecornercase.dev/install.sh | sh
```

Fonte: <https://usecornercase.dev/docs/installation/>

## Instalar com Homebrew

Se você usa o Homebrew no macOS ou no Linux, pode instalar o cornercase pelo tap oficial. O resultado é o mesmo da instalação pelo script: o comando cornercase fica disponível no terminal.

```
brew install usecornercase/tap/cornercase
```

Fonte: <https://usecornercase.dev/docs/installation/>

## Instalar no Windows

No Windows x64, rode o comando abaixo no PowerShell ou no prompt de comando. Ele baixa e executa o instalador oficial. Lembre que algumas funções ainda não funcionam nesse sistema, e a lista está em Known limitations, na documentação.

```
powershell -ExecutionPolicy Bypass -c "irm https://usecornercase.dev/install.ps1 | iex"
```

Fonte: <https://usecornercase.dev/docs/help/limitations/#on-windows>

## Passo a passo na interface

![Sequência para abrir o projeto, criar a worktree e iniciar o Claude Code na sua aba.](figuras/07-passo-a-passo-na-interface.png)

_Sequência para abrir o projeto, criar a worktree e iniciar o Claude Code na sua aba._

1. Rode cornercase no terminal. Resultado esperado: o servidor inicia e a janela do programa abre.
2. Clique em + New e depois em open project, e escolha a pasta do seu repositório. Resultado esperado: o projeto aparece na barra lateral, com uma workspace e um shell.
3. Crie a primeira worktree: clique em + New workspace e dê um nome à branch, por exemplo feat/dark-mode. Resultado esperado: uma nova aba se abre dentro dessa worktree.
4. Na aba da worktree, digite claude. Resultado esperado: o Claude Code começa a trabalhar e a aba mostra o ícone de trabalho, um meio círculo.
5. Crie a segunda worktree, por exemplo feat/gift-cards, e digite codex na aba dela. Resultado esperado: o Codex começa a trabalhar na sua própria pasta, sem tocar nos arquivos da primeira.
6. Olhe a barra lateral. Resultado esperado: um ! aparece quando um agente precisa de você, e um ✓ quando ele terminou enquanto você estava fora.
7. Abra o painel Changes. Resultado esperado: o diff da worktree aparece e se atualiza enquanto o agente escreve.
8. Clique em Quit para fechar a janela. Resultado esperado: a janela fecha, mas os agentes continuam rodando. Rode cornercase de novo para reabrir a sessão.

Fonte: <https://usecornercase.dev/docs/first-steps/>

## Também dá para começar de uma issue

Em vez de criar a worktree à mão, você pode partir de uma issue. Abra a issue no GitHub, GitLab, Linear, Jira, Plane, Asana ou Shortcut, dentro de Issues, escolha a issue e clique em start.

O cornercase cria uma worktree numa branch com o nome da issue, abre a aba nela e entrega a issue como primeiro prompt do agente. A vantagem é o histórico rastreável, já que a branch nasce com o nome da issue. A contrapartida é que o nome da branch fica preso ao da issue.

Fonte: <https://usecornercase.dev/docs/guides/issues-and-agents/>

## Rodar os dois agentes pela linha de comando

![Sequência de comandos: iniciar o agente, esperar que ele pare e ler a resposta dele.](figuras/09-rodar-os-dois-agentes-pela-linha-de-coma.png)

_Sequência de comandos: iniciar o agente, esperar que ele pare e ler a resposta dele._

Tudo o que você fez pela interface também pode ser feito por comandos. O comando cornercase start inicia um agente numa worktree e devolve o identificador do painel, que fica guardado na variável. O comando cornercase wait espera o agente parar. O comando cornercase read --last-message mostra a última resposta do agente, lida da própria transcrição dele.

As duas primeiras linhas iniciam cada agente na sua worktree. As duas últimas esperam o primeiro agente e leem a resposta dele. Copie o bloco exatamente como está, porque cada parte, como o nome da branch e o texto do prompt, precisa aparecer igual.

```
pane1=$(cornercase start claude --worktree feat/dark-mode --prompt "Implement dark mode")
pane2=$(cornercase start codex --worktree feat/gift-cards --prompt "Add gift cards to checkout")
cornercase wait --pane "$pane1" --timeout 1800
cornercase read --pane "$pane1" --last-message
```

Fonte: <https://usecornercase.dev/docs/guides/scripts-and-agents/>

## Exemplo completo

Imagine que você tem um projeto de loja online e quer, ao mesmo tempo, adicionar o modo escuro e os vales-presente no checkout. Você abre o projeto no cornercase e roda os dois comandos de início. O primeiro cria a branch feat/dark-mode e entrega ao Claude Code o prompt de implementar o modo escuro. O segundo cria a branch feat/gift-cards e entrega ao Codex o prompt de adicionar vales-presente no checkout.

Enquanto os dois trabalham, cada um escreve na sua pasta. A barra lateral mostra o estado de cada aba, e o painel Changes mostra o diff de cada worktree. Quando o Claude Code para, o comando de espera termina e o comando de leitura mostra a sua última mensagem. A branch do Codex continua rodando, e você pode acompanhá-la pela barra lateral.

Fonte: <https://usecornercase.dev/docs/guides/scripts-and-agents/>

## Teste de pronto

- [ ] A aba do agente mostra o ícone ◐ enquanto ele trabalha.
- [ ] Um ! aparece na barra lateral quando um agente precisa de você, e um ✓ quando ele terminou enquanto você estava fora.
- [ ] O painel Changes mostra o diff da worktree com as mudanças do agente, e o diff muda enquanto ele escreve.
- [ ] Depois de clicar em Quit, a janela fecha e, ao rodar cornercase de novo, a mesma sessão volta com os agentes ainda rodando.
- [ ] O comando cornercase read --pane com --last-message devolve a última mensagem do agente.

Fonte: <https://usecornercase.dev/docs/first-steps/>

## Rodar em outra máquina

Se você tem uma máquina mais potente em outro lugar, pode manter a janela no seu notebook e rodar os shells e os agentes na outra máquina. O comando remote faz isso pelo seu próprio ssh, e reconecta sozinho quando a conexão cai.

Esse modelo depende da rede. A latência entre as duas máquinas passa a fazer parte do fluxo, então um agente pode parecer mais lento do que na máquina local.

```
cornercase remote <host>
```

Fonte: <https://usecornercase.dev/docs/guides/remote/>

## Erros comuns e cuidados

- Duas abas no mesmo repositório, sem worktree, deixam dois agentes sujeitos a tocar o mesmo arquivo. Crie uma worktree para cada agente.
- No Windows, algumas funções ainda não existem. Confira a lista de limitações antes de depender de um recurso específico.
- O trabalho fica protegido porque um servidor em segundo plano mantém os shells. Se esse servidor parar, você perde o que estava rodando. Não trate o Quit como encerramento.
- O terminal completo depende do Ghostty por baixo. Quem compila a partir do código-fonte precisa da versão exata do Zig, a 0.15.2, porque o Ghostty recusa qualquer outra.
- Na compilação a partir do código-fonte, o primeiro build leva alguns minutos e precisa de rede, porque baixa os fontes do Ghostty. No macOS, é preciso ter as Xcode Command Line Tools. No Windows, o C++ workload do Visual Studio Build Tools e os caminhos longos do Git.
- A branch criada por issue já nasce com o nome da issue. Isso ajuda o rastreio, mas renomear a branch depois exige cuidado com o que já foi publicado.
- Quando um agente orquestra outros pelos comandos, você pode perder o controle do fluxo. Confira o resultado de cada etapa antes de seguir para a próxima.
- Não há atalhos de teclado obrigatórios. As teclas vão para o programa no painel ativo, e só existe uma tecla de prefixo se você configurar uma.

Fonte: <https://usecornercase.dev/docs/help/limitations/#on-windows>

## Glossário

- Worktree: uma pasta extra do Git, ligada a uma branch própria, criada a partir do mesmo repositório.
- Branch: uma linha separada de alterações no histórico do Git, usada para isolar um trabalho.
- Multiplexador de terminal: programa que divide e organiza várias sessões de terminal numa só janela.
- Agente de programação: programa de IA que lê, escreve e executa código no seu projeto a partir de instruções.
- Diff: a comparação entre o estado atual dos arquivos e o último estado salvo, mostrando o que mudou.
- Hunk: um trecho de um diff, com as linhas alteradas e o contexto ao redor.
- Stage: marcar mudanças para entrar no próximo commit.
- SSH: protocolo para acessar outra máquina pela rede, de forma segura.
- Shell: o programa de linha de comando que interpreta os comandos digitados no terminal.
- Servidor em segundo plano: processo que continua rodando depois que você fecha a janela e guarda as sessões ativas.

## Plano de 7 dias

- Dia 1: instale o cornercase pelo comando do seu sistema e rode cornercase para confirmar que a janela abre.
- Dia 2: abra um projeto com + New e open project, e crie uma workspace com + New workspace.
- Dia 3: escolha uma issue em Issues e clique em start para ver a worktree e a aba criadas a partir dela.
- Dia 4: crie duas worktrees, feat/dark-mode e feat/gift-cards, e digite claude e codex em cada aba.
- Dia 5: acompanhe os ícones da barra lateral e abra o painel Changes para revisar o diff enquanto o agente escreve.
- Dia 6: clique em Quit, depois rode cornercase para reanexar a sessão e confira que os agentes continuaram.
- Dia 7: repita o fluxo pela linha de comando com cornercase start, cornercase wait e cornercase read --last-message.

## Para onde ir depois

Depois de praticar os dois agentes em paralelo, leia a documentação de primeiros passos para conhecer o restante da interface. Em seguida, veja o guia de scripts e agentes, se você quer automatizar o fluxo com comandos.

Se você tem uma máquina remota disponível, o guia de máquinas remotas mostra como manter a janela no seu computador e rodar os agentes na outra máquina.

- Primeiros passos: https://usecornercase.dev/docs/first-steps/
- Scripts e agentes: https://usecornercase.dev/docs/guides/scripts-and-agents/
- Máquinas remotas: https://usecornercase.dev/docs/guides/remote/

Fonte: <https://usecornercase.dev/docs/first-steps/>

## Além do vídeo

- Instalação com Homebrew pelo tap oficial usecornercase/tap/cornercase.
- Atualização pelo comando cornercase update e pelo botão ao lado de Settings, com aviso de nova versão verificado a cada hora.
- Painel Files, que navega, lê e pesquisa arquivos da worktree, incluindo imagens, e transforma em link o caminho que o agente imprime.
- Painel de mudanças com diff de todos os projetos ao mesmo tempo, comparação com uma branch base e ações de stage e descarte por arquivo.
- Organização do layout em uma coluna, lado a lado ou em árvore, com grupos, ícones, cores e arraste para reordenar.
- Divisão de painéis à direita ou abaixo, redimensionamento e movimentação de um painel para outro.
- Busca por grupo, projeto, workspace ou aba, enquanto você digita.
- Lista de TODO ao lado do painel para o que vem depois.
- Painel Usage, com o trabalho dos agentes em paralelo, mapa de calor e limites de plano do Claude Code e do Codex, além de link para um cartão de estatísticas.
- Configurações salvas de imediato em ~/.config/cornercase/config.json.
- Compilação a partir do código-fonte com rustup, cargo install --path . --locked e a versão do Rust fixada em rust-toolchain.toml.
- Licença dupla, Apache-2.0 ou MIT, à escolha de quem usa.
