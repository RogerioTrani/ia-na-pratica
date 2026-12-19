# Tira a cara de robô do texto sem mudar o que ele diz

_2026-12-19 · reportagem_

Dez projetos públicos no GitHub resolvem os pontos onde o texto e a tela de IA entregam a própria assinatura: elogio exagerado, frase de efeito, o gradiente roxo de sempre e respostas longas demais. Nesta apostila você entende o que é cada um, qual problema ele resolve e o que muda no seu dia depois de ler. Você também aprende a preparar o Claude Code, instalar cada plugin ou skill com as ordens copiadas aqui e conferir se deu certo. No fim encontra os cuidados de licença, requisito e versão, o que fazer quando a instalação trava e um glossário para os termos técnicos.

## Como usar esta lista

Esta apostila reúne dez projetos gratuitos publicados no GitHub que atacam os vícios que fazem um texto ou uma tela parecerem faits de máquina. O que todos têm em comum é o jeito de entrar no seu trabalho: você pede a instalação em uma frase ou em uma ordem escrita, e o Claude faz o resto. Cada seção diz o que o projeto faz, quando escolhê-lo, a licença, o tamanho da plateia e o pedido de teste com o resultado esperado.

Três palavras aparecem em tudo. GitHub é o site onde programadores publicam código que qualquer um pode baixar, e cada projeto ocupa uma pasta chamada repositório, ou repo. Na entrada do repo fica o README, a página de explicação do projeto. E as 'estrelas' de cada repo são os favoritos do GitHub: contam quantas pessoas marcaram aquele projeto.

Nove dos dez itens são plugin ou skill. Skill é um pacote de instruções que o Claude lê e passa a seguir quando o assunto aparece. Plugin é a mesma ideia, empacotada para instalar com uma ordem de uma linha. O décimo, o Scrapling, é outro tipo: uma biblioteca de Python, um pacote de código pronto que outros programas usam.

Os números citados aqui foram conferidos em 23 de novembro de 2026 e mudam com o tempo. Estrela mostra plateia, licença mostra como você pode usar o código; nenhum dos dois mede qualidade.

## Por onde começar

1. Texto que a IA escreve soa como robô: instale o Humanizer. Ele reescreve o texto mantendo a informação e muda o resultado já no próximo e-mail ou post.
2. As telas que a IA faz parecem todas iguais: comece pelo unslop, que limpa a cara de IA de uma página pronta, e depois escolha o UI/UX Pro Max, que define estilo, paleta e fontes antes de a tela nascer.
3. Precisa de um diagrama para apresentar uma ideia: o Diagram Design transforma a sua descrição em palavras num arquivo .html com as etapas ligadas por setas.
4. Quer saber o que as pessoas estão falando sobre um assunto: o Last 30 Days pesquisa Reddit, Hacker News, X e outras fontes dos últimos 30 dias e ordena pelo que as pessoas curtem e comentam.
5. Vai construir algo maior e quer menos retrabalho: o Superpowers faz perguntas antes de escrever código e divide o trabalho em tarefas que são inspecionadas e revisadas.
6. Você já mexe com código: o Scrapling lê sites que bloqueiam robô e o Ponytail escreve menos código para o mesmo trabalho.
7. Os dois itens de caso específico ficam para o fim: o Caveman vale quando o limite de mensagens do seu plano começar a apertar, e o book-to-skill serve para quem quer consultar um livro técnico.

## O que precisa existir antes de instalar

Os repositórios são gratuitos, mas a instalação deles passa pelo Claude Code, o modo do Claude que trabalha direto nos arquivos de uma pasta do seu computador. Ele pede conta Pro, Max, Ultra, Team, Enterprise ou Console. No plano gratuito do claude.ai dá para ler, escolher e copiar o pedido de instalação, mas não dá para instalar.

O app do Claude já traz o Claude Code dentro dele, e para conversar com ele isso basta. Para instalar os plugins e as skills destes projetos falta um programa extra, o comando claude, tratado na seção seguinte. Só dois itens pedem também um programa próprio: o Scrapling, que precisa de Python, e o book-to-skill, que precisa de Node.js.

Duas manias do app fazem diferença na prática. Fechar e abrir de verdade: no Mac, aperte Cmd+Q; no Windows, feche a janela e, se o ícone do Claude continuar perto do relógio — às vezes escondido atrás da setinha ^ —, clique nele com o botão direito e escolha Quit (ou Sair). E sessão nova: uma sessão é uma conversa do Claude Code; clique em + New na barra lateral ou aperte Ctrl+N no Windows e Cmd+N no Mac, e confira se o nome da pasta continua escrito na fileira embaixo da caixa de mensagem.

## Preparar o app e a pasta do projeto

1. Baixe o app do seu sistema em claude.com/download, abra o arquivo que fica na pasta Downloads e instale. No Mac, arraste o ícone do Claude para a pasta Aplicativos. Resultado esperado: o app abre e você entra com a sua conta.
2. Abra o Claude (pelo menu Iniciar no Windows ou pela pasta Aplicativos no Mac) e clique na aba Code, no alto da barra lateral; se a barra mostrar só ícones, passe o mouse em cima de cada um para ver o nome. Resultado esperado: uma caixa de mensagem com uma fileira de controles embaixo dela.
3. Crie a pasta onde o Claude vai trabalhar: no Explorador de Arquivos (Windows) ou no Finder (Mac), entre em Documentos, clique com o botão direito em um espaço vazio, escolha Novo > Pasta (no Mac, Nova Pasta) e dê o nome meu-projeto. Resultado esperado: a pasta aparece na janela.
4. Volte ao Claude, na aba Code, e clique no primeiro controle da fileira embaixo da caixa de mensagem, o seletor de onde o Claude trabalha; escolha a primeira opção do grupo Local, que quer dizer no seu computador. Resultado esperado: a opção Local marcada nesse seletor.
5. Clique no controle da pasta, ao lado do seletor, escolha Open folder… (no app em português o nome pode ser parecido) e selecione a pasta meu-projeto. Resultado esperado: o nome meu-projeto aparece escrito na fileira. Se aparecer "Git is required", instale o Git em git-scm.com e repita o passo.
6. Cada instalação de plugin pede uma sessão nova e, algumas vezes, fechar e abrir o app de verdade. Repita esses dois gestos sempre que um passo pedir.

## Um programa extra, só uma vez: o comando claude

Os plugins e as skills destes projetos ficam em lojas de fora da Anthropic, a empresa que faz o Claude, e o app não sabe abrir essas lojas sozinho. Quem sabe é o comando claude: um programa sem botões, que funciona com ordens escritas, instalado uma única vez. A instalação é uma linha e essa linha muda conforme o sistema.

Use o bloco abaixo com a linha do seu sistema: a primeira é para macOS, Linux e WSL; a segunda, para Windows PowerShell; a terceira é o nome do programa, digitado depois de abrir o terminal na pasta do projeto.

1. Rode a linha de instalação do seu sistema no terminal. Resultado esperado: o terminal conclui a instalação sem mensagem de erro.
2. Abra o terminal na pasta do meu-projeto e digite claude. Resultado esperado: o programa responde dentro do terminal, usando a pasta do projeto.
3. Para conferir, peça claude --version. Resultado esperado: aparece um número de versão, parecido com 2.1.89 (Claude Code).
4. Depois de instalar, feche o app de verdade, abra de novo, entre na aba Code e escolha a pasta meu-projeto. Resultado esperado: o app volta com a pasta aberta e os plugins conseguem ser instalados.
5. Quem já usa o Claude Code no terminal (a janela onde se digitam comandos) pode pular este passo.

```
curl -fsSL https://claude.ai/install.sh | bash
irm https://claude.ai/install.ps1 | iex
claude
```

Fonte: <https://code.claude.com/docs/en/setup>

## Alternativa: deixar o Claude instalar sozinho

Se você não quiser digitar comandos no terminal, pode deixar o Claude fazer a instalação por você. Cole o pedido abaixo na caixa de mensagem do Claude Code e aperte Enter. O Claude vai pedir permissão algumas vezes, numa caixa com botões: clique no botão que permite, algo como Allow ou Permitir, todas as vezes.

```
Instala o Claude Code como programa de linha de comando no meu computador, seguindo a página oficial code.claude.com/docs/en/setup. No fim, roda claude --version e me mostra o resultado.
```

## unslop

O vício de 'cara de IA' não para no texto: a tela também entrega. O unslop é uma skill criada por Damir Sokolovsky que primeiro acha o que faz uma página parecer feita por IA — gradiente roxo (um fundo que vai mudando de um tom de roxo para outro), brilho, emoji no rótulo, texto gritando e espaçamento desigual — e depois escolhe um estilo que combina com o seu produto e refaz a tela por etapas, como um designer revisando.

Ela serve tanto para páginas que já estão prontas quanto para páginas que o Claude vai criar agora. A escolha certa é quando o problema é visual e a página já tem forma: é ela que tira aquele fundo roxo que se repete em todo site de IA.

- Tecnologia: plugin instalado a partir do repositório github.com/heydamir/unslop.
- Licença: Creative Commons CC BY 4.0, que deixa usar de graça desde que você dê o crédito ao autor.
- Plateia: mais de 20 mil estrelas no GitHub (a conferência de 23/11/2026 contou cerca de 27 mil). Estrela é favorito, ou seja, mostra quantas pessoas marcaram o projeto.
- Instalação: uma ordem só, que já aponta a loja e o nome da skill.
- Testar: em uma sessão nova, peça "cria uma página de apresentação pra uma clínica de dentista e depois usa o unslop pra tirar a cara de IA dela". Resultado esperado: o Claude diz que criou um arquivo terminado em .html e lista o que mudou, como cores, fontes e espaçamento.
- Ver a página: peça "abre esse arquivo no meu navegador" ou abra a pasta meu-projeto no Explorador ou no Finder e clique duas vezes no arquivo com o ícone do navegador.

```
claude plugin install unslop --marketplace heydamir/unslop
```

Fonte: <https://github.com/heydamir/unslop>

## UI/UX Pro Max

Se o problema é a decisão de visual e não a limpeza de uma tela pronta, o caminho é escolher estilo antes de a página nascer. O UI/UX Pro Max escolhe o estilo, a paleta de cores e as fontes que combinam com o seu tipo de negócio, antes de o Claude montar a tela.

São 194 paletas, uma para cada tipo de produto, e 74 combinações de fontes. Na prática, isso significa que você não aceita o roxo padrão por acidente: pede o estilo de um segmento e recebe uma paleta e um par de fontes escolhidos para aquele contexto.

A instalação são duas ordens com barra, coladas na caixa de conversa do Claude Code: primeiro a loja, depois o plugin.

- Tecnologia: plugin instalado a partir do repositório github.com/nextlevelbuilder/ui-ux-pro-max-skill.
- Licença: MIT, que deixa usar em projeto pago.
- Plateia: mais de 152 mil estrelas no GitHub (a conferência de 23/11/2026 contou cerca de 160 mil).
- Como começar: em uma sessão nova, peça "usa o ui-ux-pro-max pra escolher o estilo e a paleta de um site pra uma clínica de dentista". Resultado esperado: ele responde com um estilo, uma lista de cores e um par de fontes para a clínica.

```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

Fonte: <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill>

## Diagram Design

O diagrama costuma ser a etapa que trava quem precisa apresentar uma ideia. O Diagram Design transforma o que você descreve em palavras num diagrama: segundo o README, ele escolhe entre 52 tipos de diagrama e escreve um único arquivo .html, na cor da sua marca.

Esse arquivo é uma página que abre no navegador com duplo clique, então você vê o resultado sem instalar nada além do plugin. O item faz sentido quando a explicação que você tem é verbal — um caminho de cliente, um fluxo de atendimento — e quem lê precisa enxergar as etapas ligadas.

- Tecnologia: plugin instalado a partir do repositório github.com/cathrynlavery/diagram-design.
- Licença: MIT, que deixa usar em projeto pago.
- Plateia: mais de 70 mil estrelas no GitHub.
- Como começar: em uma sessão nova, peça "usa o diagram-design pra desenhar o caminho de um cliente, do anúncio até a compra".
- Resultado esperado: abre um diagrama no navegador com as etapas ligadas por setas. Para abrir, peça "abre esse arquivo no meu navegador" ou clique duas vezes no arquivo novo com o ícone do navegador.

```
claude plugin marketplace add cathrynlavery/diagram-design
claude plugin install diagram-design@diagram-design
```

Fonte: <https://github.com/cathrynlavery/diagram-design>

## Humanizer

O Humanizer é o item que muda o resultado mais rápido no seu dia: ele reescreve um texto de IA para soar como uma pessoa escreveu, sem mudar o que ele diz. Ele é baseado no guia da Wikipédia que lista os sinais de texto escrito por IA, o guia "Wikipedia:Signs of AI writing", em https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing. Entre esses sinais, os dois que mais estragam um e-mail de trabalho são o elogio exagerado e a frase de efeito.

Pense nele como corretor de mania, não de conteúdo: bateu num desses padrões, o plugin reescreve só aquela frase e mantém a mesma informação. Ele também não entra em ação sozinho — é preciso chamar pelo nome no pedido, como "usa o humanizer nesse texto".

As duas ordens com barra do README oficial vão na caixa de conversa do Claude Code, não no terminal: a primeira adiciona a loja do repositório, a segunda instala o Humanizer vindo dessa loja.

- Tecnologia: plugin instalado a partir do repositório github.com/blader/humanizer.
- Licença: MIT, que deixa usar de graça até em projeto pago.
- Plateia: mais de 72 mil estrelas no GitHub (a conferência de 23/11/2026 contou cerca de 79 mil).
- Requisito: o plugin pede uma versão recente do Claude Code; se o Claude reclamar da sua, escreva "roda claude update" e depois atualize o app.
- Como começar: em uma sessão nova, cole um texto que a IA escreveu para você e peça "usa o humanizer nesse texto". Resultado esperado: ele devolve o mesmo texto reescrito, sem frases de efeito nem elogio exagerado.

```
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```

Fonte: <https://github.com/blader/humanizer>

## Last 30 Days

Pesquisar um assunto quase sempre começa numa lista de artigos escolhida por alguém. O Last 30 Days faz diferente: ele pesquisa o que pessoas de verdade falaram sobre um assunto nos últimos 30 dias, no Reddit (um site de fóruns sobre todo assunto), no Hacker News (um fórum de programadores), no X (o antigo Twitter) e em mais fontes, e ordena pelo que as pessoas curtem e comentam, não pela escolha de um editor.

Isso importa porque a ordenação vem da reação do público: você vê o que teve tração naquele mês e consegue acompanhar a conversa por links e datas, em vez de receber um resumo sem origem.

Reddit e Hacker News funcionam sem configurar nada. Na primeira vez, ele pode oferecer uma configuração rápida — cerca de 30 segundos, segundo o README — para liberar outras fontes, como X e YouTube. Se não quiser configurar, responda que prefere usar só Reddit e Hacker News.

- Tecnologia: plugin instalado a partir do repositório github.com/mvanhorn/last30days-skill.
- Licença: MIT.
- Plateia: mais de 72 mil estrelas no GitHub.
- Como começar: em uma sessão nova, peça "usa o last30days pra pesquisar o que as pessoas disseram este mês sobre inteligência artificial". Resultado esperado: uma lista de assuntos com links de Reddit e Hacker News e a data de cada um.

```
claude plugin marketplace add mvanhorn/last30days-skill
claude plugin install last30days@last30days-skill
```

Fonte: <https://github.com/mvanhorn/last30days-skill>

## Scrapling

Alguns sites respondem "confirme que você não é um robô" e impedem a leitura do conteúdo. O Scrapling é uma biblioteca de Python — uma caixa de ferramentas para programas que leem sites — e, segundo o README, ela lida com o bloqueio da Cloudflare (o aviso de "verificando se você é humano") e consegue juntar o conteúdo de um site em texto limpo.

Não é um plugin: é código pronto que outros programas usam, e por isso o item serve melhor para quem já mexe com código. Ele precisa do Python 3.10 ou mais novo, uma linguagem de programação instalada no computador, e baixa navegadores próprios que ele usa por dentro — você não vê nenhuma janela — o que demora alguns minutos.

- Tecnologia: biblioteca Python, instalada com o comando pip.
- Licença: BSD-3, que deixa usar em projeto pago.
- Plateia: mais de 105 mil estrelas no GitHub.
- O pedido de instalação abaixo pede para o Claude conferir o Python e, se faltar, explicar como instalar em python.org sem instalar mais nada. Se você instalar o Python agora, no Windows, marque a caixa "Add python.exe to PATH" antes de instalar, se ela aparecer.
- Depois de instalar, feche o app de verdade, abra de novo, escolha a pasta meu-projeto e cole o pedido outra vez. Resultado esperado: o Claude diz que a instalação e o download dos navegadores terminaram sem erro.
- Como testar: peça "usa o Scrapling pra abrir example.com (um site de teste que existe de verdade, digita exatamente assim) e me devolver o texto da página". Resultado esperado: ele responde com o texto da página de exemplo.

```
pip install "scrapling[fetchers]"
scrapling install
```

Fonte: <https://github.com/D4Vinci/Scrapling>

## Ponytail

![Seletor de data no teste do README: 335 linhas sem o Ponytail, 10 linhas com ele.](figuras/13-ponytail.png)

_Seletor de data no teste do README: 335 linhas sem o Ponytail, 10 linhas com ele._

O Ponytail faz o Claude pensar como um programador experiente e preguiçoso: o melhor código é o que nunca precisou ser escrito. Antes de criar algo, ele olha o que já existe no projeto.

No exemplo do README, pedir um seletor de data (o campo onde você clica e escolhe o dia num calendário) virou 335 linhas sem o Ponytail e 10 linhas com ele: o projeto já tinha um campo de texto pronto e todo navegador já traz um seletor de data, então ele juntou os dois. Os números são linhas de código nesse teste do README, não uma promessa de resultado em qualquer projeto — o que eles mostram é o tipo de decisão que o plugin toma.

- Tecnologia: plugin instalado a partir do repositório github.com/DietrichGebert/ponytail.
- Licença: MIT, que deixa usar em projeto pago.
- Plateia: mais de 196 mil estrelas no GitHub.
- Como começar: em uma sessão nova, peça "cria uma página de apresentação pra uma clínica de dentista, com um botão de contato, e usa o ponytail". Resultado esperado: a resposta termina com uma ou duas linhas dizendo o que ele deixou de fora.

```
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

Fonte: <https://github.com/DietrichGebert/ponytail>

## Superpowers

O Superpowers é um método completo para o Claude programar, e por isso é o item de quem vai construir algo maior. Em vez de sair escrevendo, ele pergunta o que você quer fazer de verdade, mostra o desenho da solução aos poucos para você aprovar cada parte e escreve um plano. Depois divide o trabalho em tarefas, e agentes do Claude (o próprio Claude, cada um cuidando de uma tarefa) fazem cada uma, inspecionam e revisam o que foi feito.

O plano pede teste antes do código. O método se chama TDD: primeiro escreve o teste, um pequeno programa que confere se o código faz o que devia, e depois o código que faz o teste passar. Para quem recebe código de IA sem saber ler, isso é uma trava de qualidade embutida no fluxo, não um detalhe técnico.

Segundo o README, o Superpowers também está na loja oficial de plugins da Anthropic, então dá para instalar sem o passo do comando claude: clique no botão + ao lado da caixa de mensagem e escolha Add plugins (se o menu mostrar Plugins, escolha Plugins e depois Browse plugins); na janela que abrir, procure "superpowers", clique nele e depois no botão Install. Se perguntar onde instalar, escolha a primeira opção, a que vale em todos os seus projetos. Se ele não aparecer na busca, use os comandos abaixo.

- Tecnologia: plugin; licença MIT; mais de 324 mil estrelas no GitHub, o maior número entre os dez itens.
- Resultado esperado da instalação pela loja oficial: o nome aparece em + > Plugins > Manage plugins.
- Como começar: em uma sessão nova, peça para construir uma coisa pequena, como "uma página com a lista de preços da minha loja". Resultado esperado: ele faz perguntas antes de escrever código. Pode responder às perguntas ou parar ali: o teste já deu certo.

```
claude plugin marketplace add obra/superpowers-marketplace
claude plugin install superpowers@superpowers-marketplace
```

Fonte: <https://github.com/obra/superpowers>

## book-to-skill

O book-to-skill transforma material que você já tem em conhecimento que o Claude consulta. Ele pega um livro técnico em PDF, ou uma pasta de documentos, e cria uma skill. Depois você pergunta ao Claude e ele responde com o conteúdo das páginas certas do livro, sem inventar.

É um dos dois itens deste guia para casos mais específicos, junto com o Caveman. Ele se instala com o Node.js, um programa que roda comandos de instalação, e a ferramenta que instala as skills pede o Node.js 22.20 ou mais novo.

- Tecnologia: skill instalada por um comando do Node.js; licença MIT; mais de 38 mil estrelas no GitHub.
- Instalar o Node.js: entre em nodejs.org, clique no botão de baixar que tem LTS no nome (LTS é a versão estável) e instale. No Windows o instalador é em inglês: se o Windows perguntar se permite alterações, clique em Sim; clique em Next até o fim, marque a caixa de aceite quando aparecer a licença e, se aparecer "Automatically install the necessary tools", deixe sem marcar; no final clique em Install e depois em Finish. No Mac, clique em Continuar até o fim; se o Mac pedir senha, digite a que você usa para entrar no computador.
- Depois de instalar, feche o app de verdade e abra de novo. Para conferir, pergunte "qual versão do Node.js está instalada?". Resultado esperado: aparece v22.20 ou um número maior (v24, por exemplo).
- Testar com um livro: abra a pasta Downloads, clique no PDF, aperte Ctrl+C (Cmd+C no Mac), abra a pasta meu-projeto e aperte Ctrl+V (Cmd+V no Mac). Depois peça "usa a book-to-skill pra transformar o arquivo meu-livro.pdf numa skill", trocando meu-livro.pdf pelo nome do seu arquivo, com .pdf no fim, mesmo que o Windows não mostre.
- Resultado esperado: ele diz que criou a skill e, numa sessão nova, responde a uma pergunta sobre o livro citando o capítulo ou a página. Para conferir a instalação, pergunte "quais skills você tem instaladas?" e veja se o nome book-to-skill aparece.

```
npx -y skills add virgiliojr94/book-to-skill -g -a claude-code -y
```

## Caveman

O Caveman ataca o outro custo: o tamanho da resposta. Ele faz o Claude falar curto, "como um homem das cavernas": a mesma resposta com bem menos palavras, o que gasta menos do limite de mensagens do seu plano.

A licença é a Apache 2.0, que deixa usar em projeto pago, e o repositório tem mais de 122 mil estrelas. O item vale quando o limite de mensagens do seu plano começar a apertar, porque a economia vem de respostas mais curtas no mesmo trabalho.

- Tecnologia: plugin instalado a partir do repositório github.com/JuliusBrussee/caveman.
- Licença: Apache 2.0.
- Plateia: mais de 122 mil estrelas no GitHub.
- Como começar: em uma sessão nova, peça "usa o caveman e me explica o que é um site". Resultado esperado: a resposta vem em frases bem curtas, quase telegráficas.

```
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman
```

Fonte: <https://github.com/JuliusBrussee/caveman>

## Texto, tela e estilo: quem faz o quê

A divisão entre os três itens mais usados é simples e evita instalar a ferramenta errada. O Humanizer cuida da frase: tira a marca de IA do texto que você já escreveu, mas não mexe no que ele diz. Na tela que já está pronta, quem entra é o unslop, contra aquele fundo roxo que se repete. E antes de a tela nascer, o UI/UX Pro Max escolhe estilo, cor e fonte.

Nenhum dos três conserta um conteúdo errado: eles deixam você mais claro, não mais certo. Se a informação está errada por baixo, ela continua errada depois da passagem pelo plugin — só que bem escrita. Por isso a revisão do que o texto afirma continua sendo sua.

## Como saber se a instalação deu certo

- [ ] A resposta do Claude confirma a instalação: ele diz que o plugin foi instalado e, se mostrar o resultado do comando, aparecem as palavras "installed" ou "Successfully installed".
- [ ] Conferência visual: clique no botão + ao lado da caixa de mensagem, escolha Plugins e depois Manage plugins. O nome do plugin tem de estar na lista.
- [ ] Se não aparecer, feche o app de verdade e abra de novo, entre na aba Code e escolha a mesma pasta. No Windows, fechar a janela não basta: o ícone perto do relógio também tem de sair.
- [ ] Conferência por comando: comece uma sessão nova e peça "roda claude plugin list e me diz se o nome do plugin está na lista". Se o nome estiver, o plugin está instalado e basta chamá-lo pelo nome no pedido. Se não estiver, cole o pedido de instalação outra vez e guarde o erro que aparecer.
- [ ] Teste de uso: peça o plugin pelo nome em um pedido real, como "usa o humanizer nesse texto", e confira o resultado descrito em cada seção. Nenhum plugin ou skill entra em ação sozinho.

## Exemplo: o e-mail que soava a robô

Imagine que a IA escreveu um e-mail de trabalho para você e ele abre com um elogio exagerado e fecha com uma frase de efeito. Com o Humanizer instalado, o caminho é: abrir uma sessão nova (+ New na barra lateral, ou Ctrl+N no Windows e Cmd+N no Mac), conferir que a pasta meu-projeto continua escrita na fileira embaixo da caixa de mensagem, colar o e-mail e escrever "usa o humanizer nesse texto".

A resposta esperada é o mesmo e-mail reescrito, com a informação intacta e sem os dois padrões. Repare que o plugin não decide nada sobre o conteúdo: se um número estava errado no texto original, ele continua errado, só que escrito sem a mania de IA. É por isso que a conferência dos fatos continua com você depois da reescrita.

O mesmo treino funciona sem plugin. Pegue os três últimos e-mails ou posts que a IA escreveu para você, caça só duas coisas neles — o elogio exagerado no começo e a frase de efeito no fim — e reescreva na mão usando o guia da Wikipédia como espelho.

## Cuidados

- Licença: cada projeto tem regras próprias. MIT e Apache 2.0 deixam usar em projeto pago; BSD-3 (Scrapling) deixa usar em projeto pago; CC BY 4.0 (unslop) exige crédito ao autor. Confira a licença no repositório antes de usar em algo comercial.
- Conta: os repositórios são gratuitos, mas instalar exige Claude Code, que pede conta Pro, Max, Ultra, Team, Enterprise ou Console. No plano gratuito do claude.ai não dá para instalar.
- Versão: o Humanizer pede uma versão recente do Claude Code; se o Claude reclamar da sua, peça "roda claude update" e atualize o app depois.
- Requisitos de linguagem: o Scrapling precisa de Python 3.10 ou mais novo; o book-to-skill precisa de Node.js, e a ferramenta que instala as skills pede o Node.js 22.20 ou mais novo (LTS).
- No Windows, ao instalar o Python, marque a caixa "Add python.exe to PATH" antes de instalar, se ela aparecer.
- Plugins e skills não agem sozinhos: chame pelo nome no pedido, como "usa o humanizer" ou "usa o unslop".
- Nenhum destes itens conserta conteúdo errado: eles mexem na superfície — a frase, a tela, o estilo — e deixam você mais claro, não mais certo.
- Os números de estrelas são de 23 de novembro de 2026 e mudam todo dia: mostram plateia eLicença mostra regras de uso, não qualidade medida.

## Se a instalação travar

1. O Claude diz que não achou o comando claude: refaça o passo "Um programa extra, só uma vez", feche o app de verdade, abra de novo, escolha a mesma pasta e cole o pedido outra vez. Se continuar sem achar, peça "o claude foi instalado mas não é encontrado; adiciona a pasta dele ao PATH do meu usuário e roda claude --version" (PATH é a lista de pastas onde o computador procura programas). Resultado esperado: um número de versão aparece.
2. Aparece "cannot be launched inside another Claude Code session" (ou algo parecido, dizendo que o Claude Code não pode abrir dentro de outro): peça "Roda o mesmo comando de novo sem herdar a variável CLAUDECODE: coloca env -u CLAUDECODE na frente dele". Se o terminal for PowerShell, rode antes "Remove-Item Env:CLAUDECODE". Resultado esperado: o comando executa.
3. O Claude não acha o npx ou o npm (só no book-to-skill): os dois programas vêm junto com o Node.js, ou ele não foi instalado, ou o app estava aberto durante a instalação. Instale o Node.js, feche o app de verdade, abra de novo e repita o pedido. Resultado esperado: o comando de instalação roda.
4. A instalação reclama da versão do Node.js: baixe a versão LTS atual em nodejs.org, instale por cima, feche o app de verdade e abra de novo. Resultado esperado: a instalação aceita a versão.
5. O Claude diz que "a execução de scripts foi desabilitada" (Windows): escreva "tenta de novo trocando npx por npx.cmd e npm por npm.cmd". Resultado esperado: o comando roda.
6. O Claude pede uma versão mais nova: escreva "roda claude update" e depois atualize o app — no Mac, clique em Claude na barra de menus do alto da tela e depois em Check for Updates…; no Windows, clique no menu ≡ no canto de cima à esquerda, depois em Help e em Check for Updates…. Se não achar, baixe o app de novo em claude.com/download e instale por cima. Resultado esperado: o app passa a aceitar o plugin.
7. Aparece "Git is required": o app usa o Git, um programa que guarda as versões dos seus arquivos. Instale em git-scm.com (no Windows, o "Git for Windows"): no instalador, clique em Next em todas as telas sem mudar nada, depois em Install e em Finish; feche o app de verdade, abra de novo e tente outra vez. Resultado esperado: a pasta é aceita.
8. Seus projetos não somem: o que muda é a instalação dos plugins no app, não os arquivos da pasta meu-projeto.

## Glossário

- GitHub: o site onde programadores publicam código que qualquer um pode baixar.
- Repositório (repo): a pasta de um projeto no GitHub.
- README: a página de explicação que fica na entrada de um repositório no GitHub.
- Estrelas: os favoritos do GitHub; contam quantas pessoas marcaram o projeto.
- Plugin: pacote de instruções empacotado para instalar com uma ordem de uma linha.
- Skill: pacote de instruções que o Claude lê e passa a seguir quando o assunto aparece.
- Claude Code: o modo do Claude que trabalha direto nos arquivos de uma pasta do seu computador.
- Sessão: uma conversa do Claude Code.
- Terminal: a janela onde se digitam ordens escritas, sem botões.
- Loja de plugins (marketplace): o catálogo de onde o Claude baixa um plugin; a ordem "marketplace add" aponta o Claude para essa loja.
- Licença: as regras que dizem como você pode usar o código; MIT, Apache 2.0, BSD-3 e CC BY 4.0 aparecem nestes projetos.
- PATH: a lista de pastas onde o computador procura programas.
- Git: o programa que guarda as versões dos seus arquivos.
- Python: a linguagem de programação de que o Scrapling é biblioteca.
- pip: o comando usado para instalar bibliotecas de Python.
- Node.js: o programa que roda comandos de instalação, como o npx.
- npm e npx: programas que vêm junto com o Node.js.
- LTS: a versão estável de um programa.
- TDD: escrever o teste antes do código — primeiro o teste, que confere se o código faz o que devia, depois o código que faz o teste passar.
- Agentes: o próprio Claude, cada um cuidando de uma tarefa.
- Gradiente roxo: um fundo que vai mudando de um tom de roxo para outro, um dos sinais de tela feita por IA.
- Seletor de data: o campo onde você clica e escolhe o dia num calendário.
- Cloudflare: o serviço que mostra o aviso de "verificando se você é humano".

## Para onde ir depois

- Escolha um item, instale e teste no seu trabalho de hoje. Só depois de ver o resultado, passe ao próximo.
- Comece pelo que resolve o seu dia: texto com cara de robô leva ao Humanizer; tela pronta com cara de IA leva ao unslop; decisão de estilo antes de a tela nascer leva ao UI/UX Pro Max.
- Quebre dois desses sinais hoje nos seus três últimos textos: caça o elogio exagerado no começo e a frase de efeito no fim e reescreva. Com dois padrões quebrados no primeiro texto, o resto já soa diferente.
- Se quiser profundidade em um projeto, leia o README do repositório dele: é lá que ficam o número de tipos de diagrama, a configuração rápida do Last 30 Days e a licença de cada item.

## Além do vídeo

- A lista completa dos dez repositórios e a ordem sugerida de instalação para cada tipo de problema.
- O passo a passo de preparação do app do Claude e da pasta meu-projeto, incluindo a opção Local do seletor de pasta.
- Os comandos oficiais de instalação do Claude Code para macOS, Linux, WSL e Windows PowerShell, e a alternativa de deixar o Claude instalar sozinho.
- O diagnóstico e a solução dos travamentos comuns: comando claude não achado, variável CLAUDECODE, npx e npm ausentes, versão do Node.js, execução de scripts desabilitada no Windows, Git ausente e app desatualizado.
- Sete dos dez itens não aparecem no vídeo: Diagram Design, Last 30 Days, Scrapling, Ponytail, Superpowers, book-to-skill e Caveman.
- Os requisitos de Python 3.10 ou mais novo e de Node.js 22.20 ou mais novo (LTS) para Scrapling e book-to-skill.
- As licenças BSD-3, Apache 2.0 e CC BY 4.0 e o que cada uma exige de quem usa o código.
- O glossário com os termos técnicos usados na apostila.
