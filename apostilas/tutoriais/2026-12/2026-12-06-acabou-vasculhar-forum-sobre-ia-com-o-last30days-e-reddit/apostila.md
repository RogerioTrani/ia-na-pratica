# Acabou vasculhar fórum sobre IA com o last30days e Reddit

_2026-12-06 · tutorial_

Esta apostila ensina a instalar o Last 30 Days no Claude Code e a usar o plugin para pesquisar o que as pessoas disseram sobre um assunto nos últimos 30 dias. Cada item da lista traz assunto, link e data. Você vai entender o que são skill, plugin e marketplace, por que é preciso abrir uma sessão nova e como conferir se a instalação pegou. Depois, aprende a pedir a pesquisa nomeando o plugin, a escolher as fontes liberadas e a conferir links e datas antes de confiar na lista. No fim, sabe resolver os erros mais comuns da instalação.

## O que você vai ter no fim

No fim deste guia, o Last 30 Days estará instalado no Claude Code e você saberá pedir uma pesquisa sobre qualquer assunto. O resultado é uma lista em que cada item traz o assunto, o link da publicação e a data. Com isso, você acompanha a conversa de quem usa o assunto no dia a dia, sem abrir fórum por fórum e sem depender só do que a empresa divulga.

O plugin tinha mais de 72 mil estrelas no GitHub na data de referência deste guia, 23/11/2026. Estrela é o favorito do GitHub: mostra quantas pessoas marcaram o repositório, mas não garante que a ferramenta vá funcionar do jeito que você precisa.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Como isso funciona

Skill é um pacote de instruções que o Claude lê e passa a seguir quando o assunto aparece. Plugin é a mesma ideia, empacotada para instalar com uma ordem de uma linha. O marketplace é a loja de onde o plugin é baixado. Neste caso, a loja fica no repositório do próprio autor, e não na Anthropic. Por isso o Claude Code precisa primeiro cadastrar essa loja e só depois instalar o pacote que está dentro dela.

O Last 30 Days pesquisa o Reddit e o Hacker News sem nenhuma configuração. Ele junta as publicações e os comentários dessas fontes e ordena pelo que recebeu mais curtidas e comentários, não pela escolha de um editor. Depois entrega o assunto, o link e a data de cada fala. Um modelo que responde sozinho usa apenas o que aprendeu no treinamento, que pode estar desatualizado. Com a skill, a resposta vem de publicações consultadas naquele momento, e é por isso que você confere os links.

Plugin novo só entra em sessão nova. Sessão é uma conversa do Claude Code. O programa carrega a lista de plugins no começo de cada conversa, então o que foi instalado depois não existe para a conversa que já estava aberta.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Antes de começar

Você precisa de três coisas: o app do Claude com o Claude Code aberto, um plano pago do Claude (Pro, Max, Ultra, Team ou Enterprise) e uma pasta de projeto onde o Claude vai trabalhar. O Claude Code só funciona nos planos pagos. No plano grátis dá para ler e escolher, mas não dá para instalar.

O app já traz o Claude Code dentro, e isso basta para conversar com ele. Para instalar plugins de lojas de fora da Anthropic, porém, é preciso o comando claude, um programa de linha de comando que roda ordens escritas. Se o Claude disser que não encontrou esse comando, instale o Claude Code de linha de comando seguindo a página oficial code.claude.com/docs/en/setup. Depois, confira com o comando abaixo. Deu certo quando aparece um número de versão, parecido com 2.1.89 (Claude Code).

```
claude --version
```

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Passo a passo

1. Passo 1, instalar o plugin: no Claude Code, cole na caixa de mensagem as duas ordens da seção Comandos de instalação, uma por vez, e aperte Enter. Se o Claude pedir permissão, clique no botão que permite. Resultado esperado: o Claude responde confirmando que o plugin foi instalado.
2. Passo 2, abrir uma sessão nova: clique em + New na barra lateral, ou use Ctrl+N no Windows e Cmd+N no Mac. Antes de digitar, confira se o nome da pasta do projeto continua na fileira de controles embaixo da caixa. Resultado esperado: abre uma caixa de mensagem vazia com essa fileira embaixo. Se o nome da pasta sumiu, selecione a pasta de novo.
3. Passo 3, conferir o plugin na lista: clique no + ao lado da caixa de mensagem e vá em Plugins > Manage plugins. Resultado esperado: o nome do plugin aparece na lista.
4. Passo 4, pedir a pesquisa: escreva na caixa de mensagem o pedido da seção Prompt pronto, com o nome do plugin dentro, e aperte Enter. Resultado esperado: uma lista de assuntos, cada um com link de Reddit ou Hacker News e a data da publicação.
5. Passo 5, responder à configuração rápida: se o plugin oferecer a configuração rápida, de cerca de 30 segundos, decida antes de aceitar. Ela libera outras fontes, como X e YouTube. Se você quer só o que as pessoas de programação falam, responda que prefere ficar só com Reddit e Hacker News, que funcionam sem configurar nada. Resultado esperado: a pesquisa passa a trazer as fontes liberadas, ou continua só com Reddit e Hacker News.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Comandos de instalação

Estas são as duas ordens do Passo 1. Cole as duas linhas na caixa de mensagem do Claude Code, uma de cada vez, nesta ordem. A primeira cadastra a loja do autor e a segunda instala o pacote dentro dela. Não junte as duas em uma linha.

```
claude plugin marketplace add mvanhorn/last30days-skill
claude plugin install last30days@last30days-skill
```

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Forma alternativa pela barra de comandos

A documentação do repositório indica a instalação pela loja como a recomendada, porque ela recebe atualizações automáticas pelo marketplace. Também mostra a mesma instalação escrita com barra, para ser digitada direto na caixa de mensagem do Claude Code.

```
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Exemplo completo

Exemplo: você quer saber o que as pessoas disseram sobre inteligência artificial neste mês, antes de uma reunião em que o assunto deve aparecer. Você instala o plugin com as duas ordens, abre uma sessão nova e confere o nome do plugin em + > Plugins > Manage plugins.

Na caixa de mensagem, faz o pedido com o nome do plugin dentro. A resposta vem como uma lista de assuntos. Você escolhe um item, abre o link de Reddit ou Hacker News e compara a data da publicação com o período que pediu. Se a data estiver dentro do mês, a informação entra na sua preparação. Se o link não abrir ou a data estiver fora do período, você descarta aquele item e segue com os outros.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Prompt pronto

Use este pedido na caixa de mensagem de uma sessão nova, depois de confirmar o plugin na lista. Ele nomeia o plugin de propósito: assim o Claude Code entende que deve usar a skill instalada, e não responder com o que já sabe do treinamento. Para outro assunto, troque apenas o final da frase e mantenha o nome do plugin.

```
usa o last30days pra pesquisar o que as pessoas disseram este mês sobre inteligência artificial
```

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Teste de pronto

- [ ] Cada item da lista traz assunto, link e data.
- [ ] Ao abrir alguns links, eles levam a publicações reais de Reddit ou Hacker News.
- [ ] A data de cada publicação cai dentro do período que você pediu.
- [ ] O nome do plugin aparece em + > Plugins > Manage plugins.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Erros comuns e cuidados

- Erro no meio da instalação: rode o pedido de instalação outra vez e leia com calma a mensagem que apareceu. Ela diz se o problema é de rede ou de versão.
- O plugin não aparece na lista: feche o app de verdade e abra de novo. No Mac, use Cmd+Q. No Windows, feche a janela e, se o ícone do Claude continuar perto do relógio, clique nele com o botão direito e escolha Quit ou Sair. Fechar só a janela nem sempre encerra o processo. Depois, confira outra vez em + > Plugins > Manage plugins.
- A pesquisa respondeu sem citar nenhum link: repita o pedido chamando o plugin pelo nome. Sem link e sem data, a resposta não veio de uma consulta às fontes e não deve ser usada como base.
- O Claude diz que não encontrou o comando claude: instale o Claude Code de linha de comando pela página oficial code.claude.com/docs/en/setup, feche o app de verdade, abra de novo e rode claude --version.
- Aparece a mensagem de que o Claude Code não pode abrir dentro de outra sessão do Claude Code: repita o comando sem herdar a variável CLAUDECODE, colocando env -u CLAUDECODE na frente dele. Se o terminal for PowerShell, rode antes Remove-Item Env:CLAUDECODE.
- Aparece Git is required: o app usa o Git, um programa que guarda as versões dos seus arquivos. Instale-o em git-scm.com (no Windows, o Git for Windows). No instalador, avance pelas telas sem mudar nada. Depois feche o app de verdade, abra de novo e tente outra vez.
- Pesquisa com fontes liberadas diferentes do que você escolheu: confira o que foi aceito na configuração rápida e refaça a configuração se precisar. Sem isso, a lista pode vir só com Reddit e Hacker News.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Glossário

- Claude Code: modo do Claude que trabalha direto nos arquivos de uma pasta do seu computador. Só funciona nos planos pagos.
- Plugin: pacote de instruções empacotado para instalar com uma ordem de uma linha.
- Skill: pacote de instruções que o Claude lê e passa a seguir quando o assunto aparece.
- Marketplace: loja de onde o plugin é baixado.
- Sessão: uma conversa do Claude Code. Plugin novo só entra em sessão nova.
- Repositório (repo): a pasta de um projeto publicada no GitHub.
- GitHub: site onde programadores publicam código que qualquer pessoa pode baixar.
- Estrela: favorito do GitHub, marcado por quem gosta do projeto.
- Reddit: site de fóruns sobre todo tipo de assunto.
- Hacker News: fórum de programadores e de tecnologia.
- Comando claude: programa sem botões que roda ordens escritas, usado para instalar plugins de lojas de fora da Anthropic.
- Git: programa que guarda as versões dos arquivos.
- Terminal: janela onde se digitam comandos.

## Plano de 7 dias

- Dia 1: instale o plugin com as duas ordens da seção Comandos de instalação.
- Dia 2: abra uma sessão nova e confira o nome do plugin em + > Plugins > Manage plugins.
- Dia 3: faça o pedido de pesquisa, com o nome do plugin dentro do pedido.
- Dia 4: responda à configuração rápida, liberando outras fontes ou ficando só com Reddit e Hacker News.
- Dia 5: abra alguns links da lista e confira se a data de cada um está dentro do período pedido.
- Dia 6: refaça a pesquisa do Dia 3 com o mesmo pedido e compare a lista com a primeira.
- Dia 7: se algum passo falhou, volte ao erro correspondente em Erros comuns e cuidados e repita o passo com a mensagem de erro na mão.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Para onde ir depois

Troque o assunto do pedido por um tema do seu trabalho e repita o teste de links e datas. Assim você entende quanto a lista muda de um assunto para outro.

Experimente também o modo de descoberta: a documentação mostra o exemplo what's exploding in AI agents?, em que o plugin varre as listas de categorias do Reddit e as publicações mais recentes do Hacker News para achar temas em alta.

Como a instalação pela loja recebe atualizações automáticas, não precisa reinstalar a cada versão. Quando a lista começar a parecer diferente do esperado, confira primeiro se o plugin ainda aparece em Plugins > Manage plugins.

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Além do vídeo

- Outra forma de instalação: com npx skills add mvanhorn/last30days-skill -g, o mesmo repositório serve para Codex, Cursor, Copilot, Gemini CLI e outros programas que aceitam Agent Skills. O -g instala para todos os projetos do usuário.
- Fontes que aparecem conforme a configuração e os programas instalados: X, YouTube, TikTok, Instagram Reels, Threads, Bluesky e Pinterest, cada uma com o próprio requisito.
- Pesquisa sobre empresa: quando o assunto é uma empresa, o plugin pode trazer vagas de emprego e pedidos de patente. Para um relatório só com vagas, a documentação indica a opção --hiring-signals.
- Fontes para empresas de capital aberto: Yahoo Finance mostra a variação da ação no período, e StockTwits aparece quando o assunto é um ticker ou uma criptomoeda.
- Com autorização, a busca no Reddit pode usar a sua conta logada, o que traz mais conversas e pontuações atuais.
