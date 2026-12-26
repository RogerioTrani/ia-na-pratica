# HyperFrames: escreva uma frase e o app edita o seu vídeo

_2026-12-26 · tutorial_

Aqui você vai do download do HyperFrames até o .mp4 na pasta, pelos quatro caminhos da ferramenta: o Studio no navegador, o app (Mac, Windows e Linux) sem terminal, o uso com agente de código, tipo o Claude Code, para automatizar, e o chat em beta. Você aprende a escrever a frase que vira projeto, a julgar a prévia e a pedir um ajuste por vez, título maior, corte mais rápido, outra legenda, entendendo que o projeto continua aberto depois de cada resposta. Fica clara a fronteira entre o plano grátis (que já vem com o agente) e o Pro de US$ 25 por mês (que acrescenta os modelos pagos de geração), e o que fazer se o computador não tem Node 22.20 ou FFmpeg. No fim, você sabe rodar o teste que separa instalação boa de pedido mal escrito e, se a skill não entrar em ação, citar o nome dela.

## O que você terá no fim

Você termina com duas coisas, e a segunda vale mais que a primeira: um vídeo montado e um projeto que continua aberto para ajuste. O caminho começa numa frase escrita numa caixa de texto e passa por três mudanças que quase todo vídeo precisa, o tamanho do título, a pressa do corte e a posição da legenda. Nada disso exige terminal, pasta de projeto ou conhecimento de edição.

O HyperFrames é o editor de vídeo com IA da HeyGen, aberto e gratuito, publicado pela empresa que vive de vídeo com IA. Na contagem de 25 de novembro de 2026 ele tinha passado de 89 mil favoritos no GitHub, sob licença Apache 2.0, o tipo de licença que permite usar o código inclusive em trabalho pago. O mesmo produto se apresenta por quatro entradas: o Studio no navegador, o app instalado, o uso dentro de um agente de código e uma rota de chat em fase de testes.

Depois de ler isto você sabe instalar o app e criar a conta, escrever a frase que gera a prévia, ajustar título, corte e legenda sem perder a referência do que melhorou, decidir se o Pro entra na sua conta de produção, conectar a skill ao Claude Code com o ambiente certo e reconhecer o tropeço que derruba quase todo mundo: pedir sem citar o nome da skill.

Fonte: <https://github.com/heygen-com/hyperframes>

## Como isso funciona: vídeo que é texto

Por baixo da interface, o HyperFrames é um framework aberto (Apache 2.0) que transforma HTML, CSS, JavaScript, mídia e animações buscáveis em vídeos MP4 determinísticos. Isso explica o comportamento estranho da ferramenta: cada cena é código e marcação, não pixels gravados. Um título é um elemento que pode ser medido, reposicionado e reescrito, e um corte é um intervalo num projeto. Determinístico quer dizer que, mantida a mesma entrada, a saída é sempre a mesma, o que torna repetível aquilo que em edição manual depende de humor e de tarde.

É daí que vem a virada prática: A especificação do vídeo deixa de ser a linha do tempo e passa a ser linguagem. Você escreve o que quer ver, com as palavras que usaria num pedido para um editor, e o app devolve um projeto. Pedir um título maior muda o título, não o vídeo inteiro. Pedir outro corte muda a entrada e a saída das cenas. O resultado continua editável até o último quadro, então errar custa quase zero, e é isso que permite testar três versões de legenda em vez de aceitar a primeira.

Isso muda quem consegue usar. Uma ferramenta de vídeo aberta deixava de ser coisa de quem instala pacote por linha de comando e passa a ser de qualquer pessoa que saiba descrever o que quer ver. Para quem publica toda semana, o caminho antigo era contratar edição ou perder a tarde na linha de corte; aqui o ajuste vira conversa, só o ponto que você pediu. Quem quer programar o processo tem a mesma engine por trás do agente e da linha de comando, com render na própria máquina, em nuvem com `hyperframes cloud render` ou no seu próprio AWS Lambda.

Fonte: <https://github.com/heygen-com/hyperframes>

## As quatro portas de entrada

- Studio no navegador: Para quem não escreve código e não quer instalar nada. Você descreve o vídeo ou solta a sua gravação, e o agente HyperFrames embutido monta e edita; o acesso é com uma conta grátis da HeyGen.
- App do Studio: O mesmo editor como programa no computador, para Mac, Windows e Linux. A edição acontece por digitação ou apontando na tela, com o agente embutido ou com o seu próprio Claude Code ou Codex.
- Agente de código ou CLI: Claude Code, Codex, Cursor, Gemini CLI e outros agentes que leem skills, com a conexão feita por `npx skills add heygen-com/hyperframes`, ou o uso manual da linha de comando `hyperframes`.
- Chat em fase de testes: Produzir vídeo dentro de uma conversa com Claude, ChatGPT ou Grok, sem instalar nada. No ChatGPT, isso vale para os espaços Business, Enterprise e Edu; a conexão é feita pelo conector HyperFrames by HeyGen, listado no diretório de conectores do Claude.

Fonte: <https://github.com/heygen-com/hyperframes>

## O que dá para fazer com isso

A lista abaixo vem do que a própria ferramenta descreve como trabalho acabado, e serve para você reconhecer o seu caso antes de instalar. O padrão é sempre o mesmo: entra material que você já tem (gravação, URL, documento, pull request, arquivo do Figma) e sai um projeto editável, com o vídeo renderizado.

Repare onde a ferramenta é mais forte: Revisão rápida. Edição de vídeo por conversa serve para quem precisa mudar legenda, ritmo e título no dia seguinte, sem reabrir um projeto de edição em outra máquina.

- Vídeos de UGC com a sua marca para TikTok e Instagram a partir de clipes do celular: legenda, música e gancho de texto, com revisão feita na hora, pelo app do Studio.
- Episódios de podcast em vídeo: Alinhar a gravação multicâmera, cortar para quem está falando, limpar o som e acrescentar legenda, no podcast edit do app.
- Demonstração de produto, tutorial, vídeo de lançamento e anúncio de recurso, a partir do site da empresa ou de uma gravação de tela, basta colar a URL no app ou pedir ao agente.
- Explicadores sem rosto para o YouTube, feitos do tema, do roteiro ou da locução; a skill `/style-sampling` entrega cinco estilos de série já provados: Collage Explainer, Finance Explainer, Animated Science Explainer, 3D Brand Explainer e 3D True Crime.
- Refazer um vídeo que você admirou e depois torná-lo seu, com a skill `/reverse-any-video`.
- Vídeos sociais com legenda cinética, sobreposições e música, usando a skill `/hyperframes` com o catálogo de blocos.
- Visualização de dados, chart race e animação de mapa, a partir dos blocos de catálogo de gráficos e mapas.
- Walkthrough de pull request e vídeo de changelog com diff de código animado, narração e legenda, apontando o agente para o pull request.
- Documento que vira vídeo e tour de site explicado, dando o arquivo ou o link ao agente.
- Motion graphics escritos em código em vez de After Effects, reutilizáveis em pipeline automatizado de conteúdo.
- Apresentações com modo apresentador, pela skill `/slideshow`.
- Movimento gerado a partir de um arquivo do Figma, pela skill `/figma`, e projeto do Remotion convertido, pela skill `/remotion-to-hyperframes`.

Fonte: <https://github.com/heygen-com/hyperframes>

## Quanto custa e onde fica a fronteira do pago

A fronteira não está entre editar e não editar: está entre ajustar um projeto e gerar mídia nova com os modelos premium. O plano gratuito existe tanto no navegador quanto no app, já vem com o agente HyperFrames incluído e cobre o ciclo inteiro que este material ensina, descrever, montar e ajustar. O Pro é quem acrescenta os modelos pagos de geração: vídeo, imagem, voz e música.

A resposta direta sobre dinheiro é a ordem, não o valor: assine depois de ver o primeiro vídeo pronto, não antes. Se o seu trabalho é reaproveitar gravação que já existe, o plano aberto segura por muito tempo. Se você precisa de locução e de imagem que não tem, o Pro deixa de ser assinatura de ferramenta e passa a ser conta de produção.

- US$ 25 por mês: É o preço do plano Pro, que acrescenta os modelos pagos de geração (HeyGen Video 1, Seedance 2.5, Lyria 3 Pro, entre outros). O número não diz quantos vídeos saem por mês, isso depende do consumo de créditos.
- 25.000 créditos por mês: é o volume que acompanha o Pro. É a grandeza que limita a geração, e por isso o preço sozinho não mede produtividade.
- Até 20.000 créditos, uma única vez: É o que uma conta nova criada no navegador recebe. O valor é um teto inicial e não se conclui dele que o crédito renove nem que cubra um projeto inteiro.
- Plano grátis com o agente incluído, no navegador e no app: descrever, montar e ajustar pertencem a esse plano. Usar os modelos premium de criação pertence ao pago.
- Cinco projetos grátis por espaço de trabalho no sistema de compartilhamento, igual no CLI e no desktop: o número vale para compartilhar revisão, não para o total de vídeos que você pode fazer.

Fonte: <https://hyperframes.studio/pricing>

## Antes de começar

Pelo caminho do app, o requisito é banal: Instalar o programa e criar a conta. Não há terminal, não há pasta de projeto e não há Claude Code nessa primeira parte. Pelo caminho da automação, o ambiente pesa um pouco mais: a skill exige Node.js na versão 22.19 ou mais nova e o FFmpeg, o programa que de fato corta e converte vídeo por baixo de quase todas as ferramentas de vídeo.

Vale conferir o que já está instalado antes de qualquer pedido, porque os erros que aparecem depois são exatamente de ambiente faltando, e o sintoma deles parece falha da ferramenta. Copie o bloco abaixo, cole na caixa de mensagem da aba Code e aperte Enter: ele só confere, não instala nada. O resultado esperado é uma lista em que cada programa aparece com um número de versão ou com a marcação de que não foi encontrado. Os que faltarem só precisam ser instalados quando o caminho que você escolheu os pedir.

- App instalado no seu sistema (Mac, Windows ou Linux) e conta do HyperFrames para entrar; na primeira vez, você cria direto na tela do app.
- Node 22.19 ou mais nova e FFmpeg: Só para a rota da skill no Claude Code.
- Uma gravação curta, de 20 a 60 segundos, de preferência você falando, dentro da pasta de trabalho: é nesse formato que a diferença entre o bruto e o editado aparece sem esforço.
- Paciência com o primeiro teste: Vídeo longo demais atrasa a conclusão e consome tempo de máquina.

```
Confere se estes programas estão instalados no meu computador: Git, Node.js, Python e FFmpeg. Pra cada um, roda o comando de versão (git --version, node --version, python --version, ffmpeg -version) e me mostra o resultado. Pros que faltarem, me explica em passos curtos como instalar no meu sistema e não instala nada sozinho.
```

Fonte: <https://github.com/heygen-com/hyperframes>

## Instalar o Claude Code e apontar para a pasta de trabalho

Esta seção é só para quem vai automatizar. O Claude Code é a ferramenta agêntica que vive no terminal, entende a base de código e trabalha direto nos arquivos de uma pasta do seu computador, e o HyperFrames entra nela como skill. O app do Claude é baixado em https://claude.com/download; o repositório oficial do Claude Code marca a instalação por npm como método antigo e traz as linhas abaixo, que você pode colar no terminal se preferir instalar por lá.

A parte que quase todo mundo pula é apontar a pasta. O agente só enxerga o que está no espaço de trabalho escolhido, e é por isso que o pedido de edição falha quando a pasta desapareceu da fileira abaixo da caixa de mensagem. Também saiba de antemão que instalar uma skill grava fora da pasta de trabalho, numa pasta chamada .claude dentro do seu usuário ou na pasta de programas do computador: isso é esperado.

1. Entre em https://claude.com/download e baixe o app do seu sistema. Resultado esperado: o arquivo aparece na pasta Downloads.
2. Abra o arquivo e instale; no Mac, arraste o ícone do Claude para a pasta Aplicativos. Abra o app pelo menu Iniciar (Windows) ou pela pasta Aplicativos (Mac) e entre com a sua conta. Resultado esperado: a tela inicial do Claude, com uma caixa para escrever.
3. Clique na aba Code, no alto da barra lateral; se a barra mostrar só ícones, passe o mouse sobre cada um para ver o nome. Resultado esperado: uma caixa de mensagem com uma fileira de controles embaixo.
4. Crie a pasta de trabalho: No Explorador de Arquivos ou no Finder, entre em Documentos, clique com o botão direito num espaço vazio e escolha Novo > Pasta (no Mac, Nova Pasta) com o nome meu-projeto. Resultado esperado: a pasta criada, vazia.
5. De volta à aba Code, clique no primeiro controle da fileira abaixo da caixa e escolha a primeira opção do grupo Local; depois clique no controle da pasta, escolha Open folder… e selecione meu-projeto. Resultado esperado: o nome meu-projeto escrito na fileira.
6. Se aparecer a mensagem Git is required, instale o Git e feche o app de verdade antes de continuar; no Mac, a janela de ferramentas de linha de comando resolve, no Windows o instalador está em https://git-scm.com.
7. No terminal, as linhas de instalação do Claude Code por sistema (o npm é método deprecated): veja o bloco de comandos abaixo.

```
curl -fsSL https://claude.ai/install.sh | bash
brew install --cask claude-code
irm https://claude.ai/install.ps1 | iex
winget install Anthropic.ClaudeCode
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo no app: do download à primeira prévia

Estes quatro movimentos tiram você do zero até a tela em que dá para pedir alguma coisa. O instalador entrega o pacote certo para Mac, Windows ou Linux, e o app trata vídeo como tarefa de rotina, não de configuração. A tela de entrada é a primeira pista do desenho da ferramenta, e também o lugar onde muita gente trava, porque o ícone ainda não apareceu.

1. Baixe e instale o app: Abra https://hyperframes.studio e escolha o instalador do seu sistema. Resultado esperado: o instalador aparece na pasta Downloads e o HyperFrames entra na lista de programas. Guarde o instalador num lugar que você encontre.
2. Abra o app pelo menu: No Windows, menu Iniciar; no Mac, pasta Aplicativos. Resultado esperado: o app abre na tela de entrada da conta. Se o ícone não aparecer, feche o app de verdade e abra outra vez: o instalador ainda não tinha terminado.
3. Crie a conta na primeira tela: Entre com a sua conta do HyperFrames e, na primeira vez, crie direto na tela do app, sem migrar para outro site. Resultado esperado: o app libera a tela com a caixa de texto para descrever o vídeo.
4. Descreva o vídeo em uma frase, com as palavras que você usaria num pedido para um editor: diga o assunto, o tom, o formato e o que precisa aparecer. Resultado esperado: o app mostra a prévia do vídeo na tela. Pedido vago devolve prévia genérica, e uma frase com público e objetivo já entrega muito mais que a palavra vídeo.

Fonte: <https://hyperframes.studio>

## Passo a passo no app: título, corte e legenda

Antes do primeiro pedido de mudança, assista à prévia inteira, do começo ao fim, sem pausar. É o momento de decidir se o vídeo tem cara de trabalho ou de rascunho, e a diferença entre brinquedo e projeto está aí: você não aceita a primeira resposta, você julga. Procure três coisas, o título se lê no celular?, a legenda está na posição certa?, o ritmo segura nos primeiros segundos?, e anote o que incomoda, porque cada uma dessas respostas vira um pedido.

Depois, mude um item por vez, sempre um só. O app altera exatamente o ponto que você pediu, e pedir tudo junto mexe no conjunto inteiro: você perde a referência do que melhorou e não consegue repetir o acerto.

O primeiro ajuste parece bobo e é o que mais muda o resultado. A maioria erra a escala porque o enquadramento nasce na tela do computador e a pessoa assiste em pé, no ônibus, e o título é a única parte do vídeo que alguém lê sem som: se ele não segura sozinho, o corte não salva. O ritmo é a segunda coisa que derruba vídeo gerado, porque o padrão dessas ferramentas respeita demais o tempo de cada bloco, como se houvesse medo de atropelar a informação; você conhece o seu assunto e não precisa desse medo. A legenda é o item mais negligenciado e o mais assistido: boa parte do público assiste sem áudio, e legenda coberta pela interface do player é legenda que não existe.

1. Assista à prévia inteira, sem editar nada ainda. Resultado esperado: a prévia roda na tela do app e você tem três anotações para transformar em pedido.
2. Peça um título maior. Resultado esperado: A prévia volta com o título maior. Teste no celular, não no monitor.
3. Peça um corte mais rápido entre as cenas e compare as duas prévias, a de antes e a de depois. Resultado esperado: a prévia volta com as entradas e saídas mais enxutas. Se vier duro demais, peça o contrário, o histórico continua lá.
4. Peça outra legenda, mudando texto, tamanho ou posição, quantas vezes precisar. Resultado esperado: a prévia volta com a nova legenda. A regra é que cada bloco faça sentido sozinho, como se fosse um post; se a frase quebrar no meio de uma ideia, peça para reescrever o trecho. Faça três versões e escolha com o dedo na tela.
5. Teste o ritmo em dois vídeos diferentes, porque o ritmo de anúncio não é o de aula.

```
título maior
corte mais rápido
outra legenda
```

Fonte: <https://hyperframes.studio>

## Passo a passo no Claude Code: a skill, a gravação e a sessão nova

Quem quer automatizar troca o app pelo Claude Code. A conexão é um comando só, mas ela muda a natureza do trabalho: o HyperFrames deixa de ser uma janela alimentada pedido a pedido e passa a ser uma skill que o agente usa dentro de uma pasta. No seletor que abrir, marque só o grupo Core Skills: é o conjunto que faz e edita o vídeo.

Uma sessão nova é o momento em que a skill passa a existir para o agente. E o erro clássico vem logo depois da sessão nova: um pedido genérico, como edita esse vídeo para mim, faz o agente improvisar sem nenhuma das ferramentas instaladas. Aí você jura que a instalação falhou, quando o problema foi só o nome que faltou. Cite a skill no começo de todo pedido.

1. Conecte a skill ao Claude Code: Rode `npx skills add heygen-com/hyperframes` e, no seletor, escolha o grupo Core Skills. Resultado esperado: o Claude confirma a instalação da skill e o que foi gravado no computador. Se faltar Node, ele avisa que não achou o instalador de pacotes, resolva antes de continuar.
2. Coloque a gravação na pasta de trabalho, a que fica visível para o agente: arraste um vídeo seu de 20 a 60 segundos para a pasta meu-projeto e confira o nome como ele aparece, com a terminação no fim. Resultado esperado: o arquivo aparece dentro da pasta, listado ao lado dos outros. No Windows, muita gente pede um arquivo que existe sem ver que o sistema esconde a extensão.
3. Abra uma sessão nova: Clique em + New ou use Ctrl+N no Windows e Cmd+N no Mac, e confira se a pasta continua escrita na fileira abaixo da caixa de mensagem. Resultado esperado: a caixa abre vazia, com meu-projeto indicado. Se a pasta sumiu, selecione-a outra vez antes de digitar.
4. Faça o pedido citando o nome da skill, com duração e título concretos. Resultado esperado: o agente roda a edição e entrega o clipe com o título pedido. Leia o resumo que ele devolve, com o que fez e onde guardou.
5. Abra a pasta meu-projeto e localize o arquivo. Resultado esperado: o .mp4 aparece na pasta, junto do vídeo original. Se não estiver lá, não reinstale nada, pergunte ao Claude onde ficou o arquivo, porque o agente sabe onde escreveu e quase sempre só não tinha dito. Anote o caminho que ele responder.

Fonte: <https://github.com/heygen-com/hyperframes>

## Prompt pronto

Este é o pedido de teste: Curto de propósito, porque 10 segundos bastam para provar se a rota inteira funciona. Ele cita a skill pelo nome e dá um título concreto, e título é o único elemento que você confere de longe, sem assistir ao vídeo inteiro. O exemplo oficial do repositório faz exatamente isso: chama a skill pelo nome e pede um vídeo de 10 segundos, na forma Using `/hyperframes`, create a 10-second product intro with a fade-in title, a background video, and subtle background music.

Copie o bloco e troque duas coisas: O número de segundos e o texto entre aspas simples do título. Não troque o nome da skill, e não deixe o pedido sem nome de skill, é isso que faz a ferramenta entrar em ação. Mande o pedido e deixe o agente trabalhar enquanto você faz outra coisa.

```
usa o hyperframes pra fazer um vídeo de 10 segundos com o título 'Meu primeiro vídeo'
```

Fonte: <https://github.com/heygen-com/hyperframes>

## Para quem sai do app: as skills e a linha de comando

O repositório traz 10 skills publicadas. O grupo Core Skills, aquele que o seletor mostra, é o que faz e edita o vídeo, e é o suficiente para começar: o seletor abre sem nada pré-marcado justamente para você escolher com consciência. Fora dele ficam skills que instalam sob demanda, como `/slideshow`, `/remotion-to-hyperframes`, `/figma` e `/agent-wrapped`.

Há um detalhe de versão que poupa tarde: O `skills add` resolve o pacote do registro skills.sh, que pode ficar horas atrás da linha principal do repositório, enquanto `npx hyperframes skills update` instala as skills a partir da marca de lançamento que corresponde à versão da sua linha de comando, assim skill e ferramenta conversam. Em script ou CI, sem seletor, esse mesmo comando instala exatamente o conjunto central; com `--all`, instala as 10 publicadas, incluindo as da comunidade. Instalação de projeto deve rodar da pasta do seu projeto de vídeo; de dentro de um clone do repositório, use a instalação global, porque o alvo local pode sobrepor a pasta skills/ que você está editando.

A linha de comando é o mesmo motor sem agente: criar projeto, ver em prévia ao vivo no navegador e renderizar o MP4, com Node.js 22.19 ou mais nova e FFmpeg no ambiente. Para mostrar o resultado a alguém, o compartilhamento é o mesmo no CLI e no desktop, com `share --update` quando os ajustes devem virar uma nova versão e `share --manage` para as configurações web; links publicados antigos continuam acessíveis. As skills da comunidade existem em repositório próprio, são mantidas pela comunidade e pedem leitura antes do uso.

- /hyperframes: leia primeiro para qualquer pedido de vídeo, motion graphics, legenda ou sobreposição; carrega o contrato de render e o laço de trabalho, e aponta as referências de formato, movimento, visual, legenda, filme inteiro e storyboard.
- /hyperframes-cli: a linha de comando por tarefa, gerar estrutura, conferir, olhar quadros, editar a linha do tempo, prévia, render local ou em nuvem, compartilhar e histórico do projeto, além de ler o JSON e recuperar falha de build ou de render.
- /hyperframes-registry: cerca de 450 blocos e componentes prontos instalados como fonte editável, transições, sobreposições, títulos, tipo cinético, legendas, gráficos, mapas, 3D e movimentos de câmera.
- /media-use: obter ou gerar a mídia do vídeo, música, efeito sonoro, imagem, ícone, logotipo, locução, avatar e vídeo gerado, transcrições, recortes e correção de cor, com a HeyGen ou ferramentas locais gratuitas, e mixar o áudio no lugar.
- /reverse-any-video: reconstruir qualquer arquivo de vídeo como projeto HyperFrames editável, conferindo quadro por quadro contra o original.
- /style-sampling: fazer um episódio novo sobre o seu tema em um dos cinco estilos já provados.

```
npx skills add heygen-com/hyperframes
npx hyperframes skills update
npx skills add heygen-com/hyperframes --skill <name>
npx hyperframes init my-video
cd my-video
npx hyperframes preview
npx hyperframes render
hyperframes cloud render
npx hyperframes auth login
npx hyperframes share
share --update
share --manage
```

Fonte: <https://github.com/heygen-com/hyperframes>

## Exemplo completo: uma gravação sua de 40 segundos

Imagine que você tem um vídeo de você falando para a câmera, com 40 segundos, parado na pasta Downloads há duas semanas. Pelo app, você abre o HyperFrames, cria a conta na primeira tela e escreve uma frase com assunto, tom, formato e o que precisa aparecer, não a palavra vídeo sozinha. A prévia aparece.

Você assiste inteira, sem pausar, e anota três incômodos: o título desaparece na tela do celular, a cena de abertura segura demais e a legenda cai em cima da interface do player. Manda `título maior` e recebe a prévia de volta com o título maior; só o título mudou. Manda `corte mais rápido` e compara as duas prévias, a de antes e a de depois, para sentir a cadência que funciona para o seu público, sensação que serve até para os vídeos que você edita à mão. Manda `outra legenda`, muda texto, tamanho e posição, faz três versões e escolhe uma.

Agora o mesmo material pela rota automatizada. Depois de instalar a skill com npx skills add heygen-com/hyperframes, você abre sessão nova com Ctrl+N e pede: 'usa o hyperframes pra fazer um vídeo de 10 segundos com o título Meu primeiro vídeo'. Deu certo se aparecer um arquivo .mp4 na pasta meu-projeto.

Note o que não aconteceu em nenhum dos dois caminhos: você não abriu linha de corte, não renomeou camada e não exportou um arquivo final que exige regravar tudo para mudar uma palavra. O projeto continuou aberto depois de cada resposta, e foi isso que tornou possível testar três legendas em vez de escolher a primeira.

Fonte: <https://github.com/heygen-com/hyperframes>

## Teste de pronto

O teste que desarma a pegadinha custa dois minutos e separa instalação quebrada de pedido mal escrito. Ele existe porque o sintoma mais comum é falso: quando o nome da skill falta, o agente responde com texto ou improvisa sem as ferramentas, e a leitura natural é que nada foi instalado.

Depois de ver o arquivo, abra os dois resultados e compare o vídeo gerado com o original. Se algum ponto falhar, volte no passo correspondente e repita o pedido, porque o projeto continua aberto.

- [ ] O HyperFrames aparece na lista de programas do seu sistema, o app está instalado.
- [ ] A caixa de texto do app abre depois da conta: a conta existe e segura projeto.
- [ ] Depois de escrever a frase, a prévia aparece na tela: o ciclo descrição → projeto funciona.
- [ ] O pedido `título maior` devolve a prévia com o título maior: o agente mudou só o item pedido.
- [ ] Após `npx skills add heygen-com/hyperframes`, o Claude confirma a instalação da skill e o que foi gravado no computador.
- [ ] Com o pedido sem o nome da skill, o agente responde sem editar; com o nome no começo, o arquivo aparece na pasta. Essa diferença é o teste.
- [ ] O .mp4 gerado está na pasta meu-projeto, junto do vídeo original; se não estiver, a pergunta ao agente devolve o caminho.
- [ ] No celular, o título é legível e a legenda não cobre o rosto.

Fonte: <https://github.com/heygen-com/hyperframes>

## Erros comuns e cuidados

Quase todo travamento aqui é ambiente ou hábito, não defeito da ferramenta. Os quatro primeiros itens abaixo respondem às falhas que o próprio caminho de instalação produz; os demais são hábitos de pedido que decidem se você melhora o vídeo ou só o bagunça.

Separe o que é fato do que é hipótese: Os números desta apostila vêm das páginas da HeyGen e do guia do Builders Club, e contagens de favoritos no GitHub mudam todo dia. Nada aqui mede quantas horas de edição você deixa de ter, isso só aparece no seu primeiro vídeo comparado com o anterior.

- O ícone do app não aparece: confira se o instalador terminou e abra o app pelo menu Iniciar (Windows) ou pela pasta Aplicativos (Mac).
- A execução de scripts foi desabilitada no Windows: refaça o pedido trocando npx por npx.cmd e npm por npm.cmd.
- O Claude diz que não achou o npx ou o npm: São dois programas que vêm com o Node.js. Instale pelo botão com LTS em https://nodejs.org, feche o app de verdade, abra de novo e cole o pedido outra vez.
- Aparece Git is required: No Mac, aceite a janela de ferramentas de linha de comando; no Windows, instale o Git for Windows de https://git-scm.com sem mudar nada no instalador, depois feche e reabra o app.
- A skill não entra em ação sozinha: Cite o nome dela no começo de todo pedido. Antes de reinstalar qualquer coisa, repita o pedido com o nome.
- O vídeo de teste não é encontrado: Confirme que o arquivo está dentro de meu-projeto e que o nome no pedido bate com o dele, com a terminação no fim, o Windows esconde extensão.
- Um pedido com três mudanças mexe no conjunto inteiro e apaga a referência do que melhorou. Ajuste um item por vez.
- Gravação longa demais no primeiro teste atrasa a conclusão e consome tempo de máquina: comece com 20 a 60 segundos.
- Pedido vago devolve prévia genérica: Sem público, objetivo e título, você não consegue dizer o que faltou no resultado.
- Não pague antes de ver o primeiro vídeo pronto: ajustar pertence ao plano aberto; os modelos premium de geração pertencem ao Pro.
- `npx skills add` pode instalar versão horas atrás da linha principal, porque resolve o pacote do registro; `npx hyperframes skills update` usa a marca de lançamento que casa com a sua linha de comando.
- Skills da comunidade são mantidas pela comunidade: leia antes de usar.
- A instalação pode gravar fora da pasta meu-projeto, em .claude do seu usuário ou na pasta de programas; isso é esperado. Quando a caixa de permissão pedir para apagar arquivos, negue e pergunte por quê.
- A prévia existe antes do ajuste e o arquivo existe antes da comemoração: confira os dois com os seus olhos, na pasta, em vez de confiar no resumo do agente.

Fonte: <https://github.com/heygen-com/hyperframes>

## Glossário

- HyperFrames: Editor de vídeo com IA de código aberto da HeyGen; você descreve o vídeo ou traz a sua gravação e recebe um projeto editável até o quadro.
- HyperFrames Studio: O produto com plano grátis, no navegador e em app, com o agente embutido.
- Skill: Pacote de instruções que um agente de código lê e passa a seguir quando o assunto aparece; é o modo como o HyperFrames entra no Claude Code.
- Core Skills: O grupo de skills que faz e edita o vídeo, listado no seletor de instalação; `/slideshow`, `/remotion-to-hyperframes`, `/figma` e `/agent-wrapped` instalam sob demanda.
- Claude Code: Ferramenta agêntica que vive no terminal e trabalha direto nos arquivos de uma pasta do computador, por comando em linguagem natural.
- Agente: O programa que lê o seu pedido, escolhe as ferramentas e executa passos na sua máquina até entregar um arquivo.
- CLI: Linha de comando; aqui, o pacote `hyperframes` usado por conta própria, sem agente.
- Render: Transformar o projeto (HTML, CSS, JavaScript, mídia e animação) em arquivo de vídeo MP4.
- MP4 determinístico: Vídeo cuja saída é sempre a mesma para a mesma entrada, o que torna o processo repetível.
- Animação pesquisável: Animação em que qualquer instante pode ser localizado e reescrito, o que permite mudar um quadro sem refazer o vídeo.
- Linha do tempo: Modelo antigo de edição, em que o material de vídeo é organizado em trilhos de tempo; aqui a especificação passa a ser texto.
- Prévia: Resposta do app ou do comando antes da decisão final, feita para ser julgada e não aceita.
- FFmpeg: Programa de linha de comando que corta e converte vídeo, usado por baixo de quase todas as ferramentas de vídeo.
- Node.js: Ambiente que executa JavaScript fora do navegador; vários instaladores de skill dependem dele.
- Npx e npm: dois programas que vêm junto com o Node.js; o npx roda um pacote sem instalá-lo globalmente.
- Créditos: A unidade que consome geração no Studio; o plano grátis de conta web nova recebe até 20.000, uma vez, e o Pro acrescenta 25.000 por mês.
- Apache 2.0 e MIT: Licenças de código aberto que permitem uso gratuito, inclusive em trabalho pago; o HyperFrames é Apache 2.0, e vizinhos como ffmpeg-skill e ghost-editor são MIT.
- MCP: Forma de um programa expor suas ferramentas a um agente, para que o agente as chame por nome.
- LUFS: Unidade de loudness, usada para acertar o volume do vídeo num padrão de plataforma.
- Pasta de trabalho: A pasta escolhida na aba Code, que fica visível para o agente; tudo o que ele lê e escreve sai dela.

Fonte: <https://github.com/heygen-com/hyperframes>

## Plano de 7 dias

A semana abaixo não acrescenta tarefa nova: reparte os mesmos movimentos do tutorial para que o hábito se forme antes da assinatura.

Cada dia tem um resultado observável. Se um deles não aparecer, volte ao passo correspondente em vez de avançar.

- Dia 1: Instale o app pelo site oficial, abra pelo menu e crie a conta na primeira tela. Resultado: a caixa de texto do app está aberta.
- Dia 2: Descreva o vídeo em uma frase com assunto, tom, formato e o que precisa aparecer, e assista à prévia inteira sem pausar. Resultado: três anotações de incômodo.
- Dia 3: Peça `título maior` e confira no celular. Resultado: a prévia volta com o título maior, e o resto do vídeo igual.
- Dia 4: Peça `corte mais rápido` e compare as duas prévias, a de antes e a de depois. Resultado: você sente a cadência que serve ao seu público.
- Dia 5: Peça `outra legenda` três vezes, mudando texto, tamanho e posição, e escolha uma com o dedo na tela. Resultado: cada bloco faz sentido sozinho.
- Dia 6: Conecte a skill ao Claude Code com `npx skills add heygen-com/hyperframes`, escolhendo Core Skills, e arraste uma gravação de 20 a 60 segundos para meu-projeto. Resultado: o Claude confirma a instalação e o arquivo aparece na pasta.
- Dia 7: Abra sessão nova, cite o nome da skill e gere o clipe de 10 segundos com o título 'Meu primeiro vídeo'; depois repita o pedido sem o nome para ver a diferença. Resultado: o .mp4 na pasta junto do original.

Fonte: <https://github.com/heygen-com/hyperframes>

## Para onde ir depois

O próximo movimento é o teste que transforma a ferramenta em rotina sua: pegue uma gravação que você já tem, uma só, e faça três ajustes, título maior, corte mais seco e legenda reposicionada. Vídeo deixou de ser linha do tempo e virou texto, e quem escreve bem o que quer economiza mais tarde do que quem decora atalho de editor.

Depois disso, explore as rotas vizinhas dentro do mesmo Claude Code, porque cada uma resolve uma dor diferente do mesmo material. O ffmpeg-skill é o motor local de corte, legenda, formato vertical e volume: 41 ferramentas, com um núcleo de 12 exposto por padrão ao MCP, licença MIT, exigindo Node 16 ou mais novo, Python 3.10 ou mais novo e FFmpeg, testado com FFmpeg 6.1, 7.1, 8 e 9 no CI, sem nuvem e sem chave de API; a página do projeto mostra um resultado medido de 59,98 s, 1080x1920, 30 fps e -14,0 LUFS, e o modelo de template tiktok normaliza o áudio em -14 LUFS. O ghost-editor entrega reel pronto de quem fala para a câmera, com 21 estilos nomeados na versão 0.5.0 e licença MIT, mas exige Mac com chip Apple e Claude Code em plano pago do Claude: um reel de 60 segundos leva cerca de 15 a 25 minutos de máquina num MacBook Air M3, o autor relata 21 reels em 3 h 40 min num Mac mini, com 2 erros próprios pegos antes da entrega, e pede cerca de 4 GB de disco. Para ter só o texto do que foi dito, a base de legenda é o Whisper: o reimplemento faster-whisper chega a até 4 vezes mais rápido que o openai/whisper com a mesma precisão, exige Python 3.9 ou mais novo e dispensa FFmpeg instalado no sistema, porque decodifica o áudio pela biblioteca PyAV.

Essas três são caminhos separados do HyperFrames: os números de uma não valem para a outra, e cada exigência de sistema pertence ao seu próprio repositório.

- Leia a introdução da documentação oficial para entender o modelo do projeto antes de escrever HTML: https://hyperframes.heygen.com/introduction
- Estude a página de legenda animada, o item mais negligenciado e o mais assistido do vídeo: https://hyperframes.heygen.com/tools/animated-captions
- Percorra o catálogo de blocos prontos antes de construir qualquer visual nomeado: https://hyperframes.heygen.com/catalog/blocks/data-chart
- Baixe o app para Mac, Windows e Linux: Https://hyperframes.studio/studio/download
- Compare plano grátis e Pro antes de assinar: https://hyperframes.studio/pricing
- Veja a skill no mercado de agentes e as instruções de instalação: https://skills.sh/heygen-com/hyperframes
- Repositório oficial do HyperFrames, com os exemplos de pedido: https://github.com/heygen-com/hyperframes
- Repositório do ffmpeg-skill, a rota local de corte, legenda e volume: https://github.com/kajisho5/ffmpeg-skill
- Repositório do ghost-editor, a rota de reel de talking head: https://github.com/kurbaitaev/ghost-editor
- Repositório do faster-whisper, a transcrição local que alimenta legenda: https://github.com/SYSTRAN/faster-whisper
- Repositório do Claude Code e suas formas de instalação: https://github.com/anthropics/claude-code
- Instale o Node.js pela versão com LTS: Https://nodejs.org

```
npx ffmpeg-skill setup
pip install faster-whisper
```

Fonte: <https://github.com/heygen-com/hyperframes>

## Além do vídeo

- Claude-shorts: pega um vídeo longo, transcreve, dá nota aos trechos mais fortes e devolve cortes verticais com legenda animada; mais de 500 estrelas, MIT, exige FFmpeg, jq, Python 3.10 ou mais novo e Node 18 ou mais novo, funciona em Mac e Linux e no Windows pede WSL 2.
- OpenMotion: Estúdio de motion graphics editáveis com a sua marca, exporta MP4; mais de 16 mil estrelas, Apache 2.0, funciona com 22 assistentes de IA e a conexão Cloud MCP abre login no navegador.
- Motion-skills: reúne 56 skills de animação e motion graphics em 19 pacotes, um por tipo de público, cada um instalado à parte; feito pela iArt, mais de 2 mil estrelas, MIT.
- Video-use: corta vícios de fala e pausas, ajusta cor, põe legenda e confere o próprio corte; mais de 31 mil estrelas, MIT, exige chave de API da ElevenLabs, entrega numa pasta edit e o guia oficial só traz passos de Mac e Linux.
- Whisper da OpenAI: Transforma fala em texto e traduz, base da legenda automática; mais de 113 mil estrelas, MIT, exige Python e FFmpeg, e o README cita Python entre 3.8 e 3.11.
- Yt-dlp: baixa vídeo e áudio do YouTube e de milhares de sites; mais de 210 mil estrelas, domínio público (Unlicense); ficou fora de propósito porque baixar vídeo alheio pode ferir termos de uso e direitos autorais.
- Threejs-skills: dá ao Claude Code o jeito atual de escrever código three.js para cenas 3D no navegador; mais de 4 mil estrelas, MIT.
- Ghost-editor: a lista dos 21 estilos nomeados com o que cada um entrega, os presets de uma palavra (clean, editorial, meme, cinematic, launch, kinetic, pop), o pipeline de exemplo com 33 tentativas faladas num take bruto de 2:57 virando reel de 0:30, a publicação agendada via Zernio com as duas primeiras contas grátis e o aviso de que os clipes de demonstração são do autor, assistir, não reutilizar.
- Ffmpeg-skill: a página de revisão local gerada como um arquivo HTML (show me the review page), o contrato legível por máquina via contract --json, os templates de plataforma tiktok, reels, shorts, youtube, x, linkedin, facebook e podcast, e as flags --dry-run, --plan, --overwrite e --json.
- HyperFrames: A instalação pelo marketplace de agentes, claude plugin marketplace add heygen-com/hyperframes, claude plugin install hyperframes@hyperframes e os equivalentes do Codex, e as skills comunitárias do repositório hyperframes-community-skills, como camera-3d-captions, vox-explainer, p5-paint-animation, prod-by-claude, session-story, day-in-my-life, duo e x-posting-license.
- Claude Code: O comando /bug para reportar problema de dentro da ferramenta, o aviso de que a instalação por npm está marcada como deprecated e as políticas de coleta e retenção de dados de uso publicadas pela Anthropic.
- Plano grátis do Claude: Serve para ler os repositórios e escolher, mas não para instalar, a rota de skill exige plano pago.
