# O clone do Skydive foi escrito pelo próprio Skydive

_2026-12-20 · noticia_

O Freefall é um agente de voz e de tela de código aberto: você segura Control + Espaço, fala o pedido, ele lê a sua tela e executa a ação no Mac. O repositório walidboulanouar/freefall foi criado em 15 de dezembro de 2026, se apresenta como a alternativa aberta número um ao Skydive da OpenAI e somava 28.038 estrelas três dias depois. Esta apostila explica o que o agente faz, como ele pensa (dois modelos e um portão de segurança), onde roda, o que exige e o que sai da sua máquina. Depois de ler, você consegue instalar em uma linha no terminal, liberar as três permissões do macOS corretamente, escolher o modelo e a chave (ou usar o modo Demo, sem chave), testar em dry-run antes de deixar o agente clicar e diagnosticar o que estiver faltando. Você também vai saber em que pé estão Windows e Linux, por que existem dois projetos chamados Freefall no GitHub e quais afirmativas são do repositório e quais são relato de quem criou.

## O fato

O Freefall é um agente de voz e de tela para Mac, Windows e Linux: você fala, ele olha o que está na sua tela e age. Abre o Gmail, escreve a resposta, clica no botão necessário. O repositório walidboulanouar/freefall se apresenta com o texto 'The #1 open-source alternative to OpenAI Skydive. Talk, it clicks.' O Skydive é o agente de tela da OpenAI; o Freefall percorre o mesmo caminho com o código aberto, publicado no GitHub para quem quiser ler linha por linha o que roda na própria máquina.

O projeto foi criado em 15 de dezembro de 2026 e, em 18 de dezembro de 2026, a contagem conferida no repositório era de 28.038 estrelas. A versão 0.3.0, de 17 de dezembro de 2026, sai para as três plataformas, mas o próprio repositório marca Windows e Linux como preview: a experiência completa hoje é a do Mac.

A origem tem uma virada que o autor do projeto conta do jeito seguinte: ele abriu o Skydive, descreveu em voz alta o clone que queria e deixou a própria ferramenta escrever o código. Foram 30 minutos. No uso, o caminho é curto: uma linha no terminal instala o app, três permissões liberam a tela, o clique e o microfone, você escolhe o modelo de IA que vai pensar e segura Control + Espaço para falar.

Fonte: <https://github.com/walidboulanouar/freefall>

## Por que isso importa

Um agente de tela é uma camada que fica entre a sua fala e o mouse. Ele não precisa que o aplicativo ofereça uma integração ou uma API: ele trabalha em cima do que aparece na tela, lendo botões, campos e janelas, e devolve cliques e teclas. Isso muda o alcance da automação pessoal, porque a maioria das tarefas repetidas do dia acontece em programas que nunca foram feitos para serem automatizados por você.

Aqui a parte aberta é o ponto central. Um agente que vê a sua tela e ouve o seu microfone é o software mais íntimo que existe na sua máquina, e a única prova concreta do que ele faz com isso é o código. No Freefall o código está inteiro no GitHub, então a conferência é possível: dá para abrir e ler o que ele captura, para onde ele manda e o que faz com a sua chave.

A escolha do modelo importa pelo mesmo motivo em que importa escolher o motor de um carro. Quando o agente aceita OpenAI, Anthropic, Google Gemini, OpenRouter ou um modelo rodando na sua própria máquina, o fornecedor deixa de ser uma condição imposta pelo produto e passa a ser uma decisão sua, trocada a qualquer momento conforme custo, privacidade ou qualidade da tarefa. O Skydive é o agente da OpenAI; o Freefall trata o modelo como peça intercambiável.

Os 30 minutos dizem outra coisa, mais ampla: uma categoria inteira de ferramenta, que até pouco tempo parecia trabalho de equipe, coube em uma sessão de conversa com um agente de programação. É sinal de como caiu o custo de construir um agente, e o Freefall é o exemplo acabado disso: um clone funcional de um produto grande, aberto, que qualquer pessoa pode inspecionar antes de instalar.

## O que ele faz na tela enquanto você fala

A entrada principal é o push to talk: você segura o atalho de falar, ⌃Space por padrão, que é o Control + Espaço, e diz o pedido. A outra entrada é clicar no ícone do app na barra de menu e digitar. O Freefall transmite a tela e a voz ao mesmo tempo e trabalha com transcrições parciais, o que significa que ele confere o que você já disse enquanto você ainda está dizendo; assim que o pedido fica completo, ele começa, antes de você terminar a frase.

Na tela aparece um companheiro que mostra onde ele está prestes a agir. Isso é o que torna o agente utilizável em vez de assustador: você vê o alvo antes do clique e pode interferir. As respostas vêm escritas na tela; falar as respostas é opcional e vem desligado, e ao ligar em Settings > Voice cada reply é dito no seu Mac, sem chave e sem rede, com uma voz da OpenAI como opção. O atalho de falar ou a tecla Esc param tudo na hora.

O app traz quatro modos de entrada, e escolher o modo certo é metade do trabalho. Eles vão do 'não toca em nada' ao 'executa por mim', com dois caminhos intermediários que resolvem a maior parte das situações do dia.

- Dry-run: ele planeja e mostra onde agiria, sem clicar em nada. É o modo de conferir o raciocínio antes de soltar o agente numa tela que importa.
- Background: o agente trabalha dentro de outro aplicativo enquanto o seu ponteiro fica parado, ou seja, você continua usando a máquina no seu espaço.
- Drive: é o modo de execução completa, em que o agente move o mouse e digita de fato.
- Guide: ele explica, aponta e desenha na tela para mostrar onde fica a coisa, mas nunca age. Serve para aprender um caminho sem deixar ninguém mexer por você.

Fonte: <https://github.com/walidboulanouar/freefall>

## Como ele pensa: dois cérebros e um portão de segurança

O desenho interno separa duas funções que costumam ser confundidas: pensar o plano e decidir o imediato. Um modelo planejador escreve o trabalho em comandos, um por linha. Um modelo de decisão rápido responde às perguntas que não podem esperar o plano inteiro, e o repositório resume essas perguntas em três: é comigo?, terminou?, é arriscado? Assim o modelo grande só planeja, e o que precisa de reflexo fica com um modelo pequeno e veloz.

Essa divisão existe por latência e por custo. Um pedido de voz exige respostas rápidas e centenas de microdecisões enquanto a tela muda; se cada uma delas esperasse o modelo caro, o agente ficaria lento e a conta do provedor subiria por coisa que não precisava de raciocínio. Separar as duas pontas deixa o plano no modelo forte e o cotidiano no modelo rápido.

Entre o plano e a sua máquina existe um portão. Cada linha escrita pelo planejador passa por uma checagem de regras, de risco e de necessidade de confirmação antes de chegar ao executor, que é quem move o mouse e digita. E o circuito é fechado: o executor age, novas telas voltam para a captura, a captura só envia o que mudou, e o plano se ajusta ao resultado real, não ao que foi previsto.

- A captura de tela entra no fluxo como stream com portão de mudança e marca de tempo: só vão os quadros que mudaram.
- A voz entra em transcrições parciais, conferidas enquanto você fala.
- O modelo de decisão responde ao imediato: é com você?, já terminou?, é arriscado?.
- O modelo planejador escreve um comando por linha, e cada linha segue assim que é escrita, sem esperar o plano inteiro.
- O portão de segurança filtra a linha por regra, risco e necessidade de confirmação.
- O executor age no seu Mac com mouse e teclado, e as telas novas voltam para o stream.
- Os dois freios são seus: Esc duas vezes para tudo, e tocar no mouse ou no teclado pausa a execução.

Fonte: <https://github.com/walidboulanouar/freefall>

## Onde roda e o que exige

A versão 0.3.0, de 17 de dezembro de 2026, é distribuída para Mac, Windows e Linux. Só que o repositório distingue os três: no Mac ele é o app completo, e Windows e Linux aparecem como preview. Na prática, quem quer o agente funcionando de ponta a ponta hoje usa Mac.

No Mac a exigência é macOS 14 ou posterior em Apple silicon, e Mac com chip Intel não é suportado. Essa é a primeira checagem antes de qualquer download: se a sua máquina é Intel, o Freefall não é para ela. As três permissões que o app vai pedir depois existem porque ele precisa ver a tela, clicar e ouvir.

No Windows, o pacote publicado é um MSI que ainda não é assinado. No Linux, o pacote é um AppImage, publicado na página de releases do repositório. O instalador de uma linha em Linux x86_64 coloca o AppImage em ~/.local/bin/freefall, e rodar o comando sem argumentos testa a conexão e sai.

Construir a partir do código é o caminho de quem quer ler e modificar: o repositório pede as Command Line Tools, instaláveis com xcode-select --install, dispensa o Xcode completo e exige Python 3.11 ou mais novo, ou o uv no lugar.

```
chmod +x Freefall-linux-x86_64.AppImage
```

Fonte: <https://github.com/walidboulanouar/freefall>

## Você escolhe o modelo, e troca quando quiser

O Freefall roda com qualquer modelo. A lista explícita do repositório cobre OpenAI, Anthropic, Google Gemini, OpenRouter e um modelo na sua própria máquina com Ollama, e o modo Demo dispensa chave. Na configuração ampliada entram ainda LM Studio, vLLM e qualquer servidor compatível com a API da OpenAI. A escolha é uma string no formato vendor:model, e o repositório registra que não usa SDK de fornecedor: cada adaptador é um cliente HTTP fino.

Existe também o caminho sem chave de API: usar o seu plano do ChatGPT pelo Codex CLI em que você já entrou. No Mac é um clique em Sign in with ChatGPT, que roda o sign-in do Codex e muda para o seu plano, com o aviso de praxe antes. Para quem não quer depender de conta nenhuma, há o modo Local com Ollama e o modo Demo, um modelo roteirizado que não precisa de chave nem de rede.

No primeiro uso, o app não te joga numa lista infinita: ele escolhe o melhor modelo funcionando a partir do benchmark público do projeto, o BENCHMARKS.md, limitando a escolha aos modelos que passaram em todas as checagens de segurança, e mantém essa escolha. Um modelo que você selecionar manualmente sempre ganha da escolha automática.

Depois de escolher o modelo, você cola a chave do fornecedor, e ela fica guardada no Keychain do seu login. Aqui mora a única coisa que custa dinheiro no conjunto: o uso pode gerar cobrança do provedor, exatamente como em qualquer chamada de API. A liberdade de trocar de cérebro é o ponto, e ela vale para os dois lados, inclusive para sair do provedor quando a tarefa é simples.

- OpenAI, Anthropic, Google Gemini e OpenRouter: modelos hospedados, com chave do fornecedor.
- Ollama: modelo rodando na sua própria máquina, no modo Local.
- LM Studio, vLLM e qualquer servidor compatível com a API da OpenAI.
- ChatGPT pelo Codex CLI, no Mac, sem chave de API.
- Demo: modelo roteirizado, sem chave e sem rede, para ver o mecanismo funcionando.

Fonte: <https://github.com/walidboulanouar/freefall>

## Instalar no Mac em uma linha

O caminho oficial em Mac tem duas portas: o instalador de uma linha ou o DMG na página de releases. O Homebrew ainda não foi publicado, então não adianta procurar por lá. O instalador faz uma coisa que vale a preferência: antes de instalar qualquer coisa ele confere o download contra o SHA256SUMS da release e, só depois disso, tira o sinal de quarentena do Freefall.app. Ele também não usa sudo.

Essa conferência é o motivo pelo qual a linha de terminal pula a etapa chata que o DMG exige. Como o app ainda não tem assinatura de Apple Developer ID, o macOS bloqueia a primeira abertura de um pacote baixado no navegador. O instalador resolve isso por fora, de forma verificada; o DMG resolve por dentro do Ajustes.

1. Abra o Terminal no Mac e cole a linha abaixo, que baixa o script e executa o instalador. Resultado esperado: o script confere o SHA-256 contra o SHA256SUMS da release, instala o Freefall.app sem pedir sudo e abre o aplicativo.
2. Espere a janela do Freefall aparecer. Resultado esperado: o macOS não bloqueia a abertura, porque o instalador já limpou a quarentena do app.
3. Se preferir o pacote pronto, baixe o DMG na página de releases, arraste o Freefall para Aplicativos e abra uma vez. Resultado esperado: o macOS diz que não pode verificar o aplicativo.
4. Nesse caso, abra Ajustes do Sistema > Privacidade e Segurança e clique em Abrir mesmo assim; no macOS 14 também funciona clicar com o botão direito no app e escolher Abrir. Resultado esperado: o app abre, e uma vez basta.
5. Para acompanhar o que o instalador está fazendo com o seu Mac antes de rodá-lo, abra o texto do script em um editor. Resultado esperado: você lê as etapas de download, conferência de hash e limpeza de quarentena antes de executar.

```
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

Fonte: <https://github.com/walidboulanouar/freefall>

## Instalar a partir do código

Compilar é o caminho de quem quer inspecionar e mexer. O comando make app monta o cérebro em Python em um ambiente .venv e gera o Freefall.app em um passo só, e o open abre exatamente o app que saiu da sua máquina, não de um servidor de terceiros. É a versão mais direta da promessa de código aberto: o binário nasce diante de você.

1. Instale as Command Line Tools com xcode-select --install e confirme que você tem Python 3.11 ou mais novo, ou o uv. Resultado esperado: o comando make encontra compilador e interpretador. O Xcode completo não é necessário.
2. Clone o repositório e entre na pasta com a primeira linha do bloco abaixo. Resultado esperado: o código-fonte aparece na sua máquina.
3. Rode make app. Resultado esperado: o cérebro Python é montado em .venv e o app aparece em app/build/Freefall.app.
4. Abra o app com a última linha do bloco. Resultado esperado: a janela do Freefall abre, partindo da primeira página de configuração.

```
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app                      # Python brain in .venv + Freefall.app, one command
open app/build/Freefall.app
```

Fonte: <https://github.com/walidboulanouar/freefall>

## As três permissões e o diagnóstico do que falta

O Freefall precisa de três permissões no macOS, e cada uma destrava uma parte do corpo do agente: gravação de tela e áudio do sistema para ele ver, acessibilidade para ele clicar e digitar, microfone para ele ouvir. Pedem as três no onboarding, e dar uma e esquecer outra é o erro mais comum: o app abre, responde, e simplesmente não age.

A armadilha que mais faz gente perder tempo tem nome: permissão dada ao terminal não serve para o app. Uma autorização concedida ao Terminal, ao iTerm, ao Ghostty, ao Cursor ou ao VS Code não faz nada pelo Freefall.app. Se você pediu a um agente de programação para instalar o Freefall, ele pode baixar e compilar, mas quem concede as permissões é você, dentro da janela do Freefall, e elas têm de ir para o Freefall.

Para saber se deu certo sem chute, o app escreve um arquivo de prontidão. O Freefall gera o readiness.json ao abrir e a cada pedido, registrando permissões, se a chave do modelo está salva e qual é o atalho de falar, e nunca grava a chave nem o seu texto. Lista de problemas vazia é sinal de pronto. No make doctor, a seção que conta é a das permissões do próprio Freefall.app, porque as que aparecem no topo são as do terminal e só interessam para o freefall run rodando ali. Quando um pedido não faz nada, o cartão de resposta diz qual permissão falta e onde ligá-la.

1. Abra Ajustes do Sistema > Privacidade e Segurança e ligue o Freefall em Screen & System Audio Recording. Resultado esperado: o macOS oferece Quit & Reopen, e ao aceitar o app reabre com a tela visível.
2. Ainda em Privacidade e Segurança, ligue o Freefall em Accessibility. Resultado esperado: o agente passa a conseguir mover o ponteiro, clicar e digitar. No macOS 27.3 em diante essa página se chama System & App Protection Override.
3. Ligue o Freefall em Microfone. Resultado esperado: o atalho de falar captura a sua voz.
4. Confira o estado real rodando o bloco abaixo, com o app aberto. Resultado esperado: uma lista de problemas vazia no readiness.json. O make doctor vale para checkout do código.

```
cat ~/Library/Application\ Support/Freefall/readiness.json   # an empty problems list when ready
make doctor                                                  # source checkout only
```

Fonte: <https://github.com/walidboulanouar/freefall>

## Testar sem chave: o dry-run e o modo Demo

Existe uma prova que não exige nada de você: nem modelo, nem chave, nem permissão. Na primeira página, o See it work first roda um 'scroll down' como dry-run, sem nada capturado e sem nada saindo do seu Mac. É a forma mais barata de entender o mecanismo antes de dar acesso à sua vida digital.

O onboarding repete a ideia em escala maior: o Freefall planeja passos sobre a sua tela real e mostra onde agiria, sem clicar em nada. E se você não quer colar chave nenhuma, o modo Demo é um modelo roteirizado que dispensa chave e dispensa rede.

No terminal, o mesmo teste funciona com dois terminais abertos e nenhum outro cérebro do Freefall rodando. O primeiro sobe o cérebro com o modelo offline; o segundo manda um pedido para um desktop simulado. É o exercício perfeito para ver o pipeline inteiro, do plano ao portão de segurança, sem tocar na sua máquina de verdade.

1. Rode a segunda linha do bloco abaixo em um primeiro terminal. Resultado esperado: aparece brain listening e a linha diz provider=fake:demo.
2. Rode a terceira linha do bloco em um segundo terminal. Resultado esperado: aparece ok=true e uma mensagem de dry-run, com o plano de passos sem clique real.
3. Encerre o cérebro com Ctrl+C no primeiro terminal. Resultado esperado: o processo para e a simulação acaba.
4. Para o script inteiro sem chave, rode a última linha do bloco. Resultado esperado: um dry-run roteirizado, sem pedir chave.

```
freefall brain --provider fake:demo --decider local
freefall client --fake --mode dry-run --text hi
make demo                     # scripted dry run, no key needed
```

Fonte: <https://github.com/walidboulanouar/freefall>

## Voz e tela: o que sai da sua máquina

A captura usa ScreenCaptureKit e é econômica por desenho: vão apenas os quadros que mudaram, reescalonados e com marca de tempo, com suporte a telas Retina e múltiplos monitores. Se há um aplicativo que você não quer mostrar de jeito nenhum, ele sai da captura com a flag --exclude-app <bundle id>. Isso é mais útil do que parece, porque a tela é justamente o canal por onde vaza o que você não pretendia enviar.

A voz tem três controles que valem a leitura. A entrada aceita microfone ao vivo ou um arquivo WAV, e as transcrições parciais são conferidas enquanto você fala. Com --stt whisper-local, o que você diz vira texto em um servidor Whisper local na máquina, em 127.0.0.1, e o app recusa outros hosts, redirecionamentos e proxies. Com --stt-language entram idiomas como es, fr, de, pt-BR, ar, hi, zh, ja, ko e ru, que orientam o reconhecimento e o planejador; os comandos internos continuam em inglês.

A saída também é local por padrão: as respostas vêm escritas na tela, e ao ligar o fala em Settings > Voice elas são ditas no seu Mac, sem chave e sem rede, com a voz da OpenAI como opcional. No Windows e no Linux há um passo a mais antes de tudo: o cliente nomeia cada serviço hospedado que vai receber a sua tela e não manda nada até você concordar.

O modo Live é o único que inverte a lógica e precisa ser ligado por você: com o gemini-live-duplex-1, da Google, o agente escuta enquanto fala, e se você falar por cima, a voz dele e as ações em execução param. Dizer 'stop' encerra o trabalho.

- --exclude-app <bundle id>: tira um aplicativo da captura de tela.
- --stt whisper-local: mantém o reconhecimento de voz na sua máquina, só em 127.0.0.1.
- --stt-language pt-BR: diz ao reconhecimento e ao planejador como ler a sua fala; os comandos seguem em inglês.
- Consentimento antes do primeiro quadro no Windows e no Linux, com a lista dos serviços que receberão a tela.

Fonte: <https://github.com/walidboulanouar/freefall>

## Existem dois Freefall no GitHub

Antes de baixar, confira o autor na URL, porque há dois projetos homônimos e eles não são a mesma coisa. O que se instala com a linha de terminal indicada é o walidboulanouar/freefall, agente de voz e tela para Mac, Windows e Linux, com Windows e Linux em preview. O endereço completo é github.com/walidboulanouar/freefall.

O outro, kendrekaran/freefall, é um projeto diferente: o README dele se apresenta como Glide, 'Open-source real-time Mac control by voice or text', só para Mac, com entrada por voz ou por texto. A lista de modelos que ele cobre é outra, incluindo Claude Code, DeepSeek, Kimi, OpenRouter, OpenAI, Gemini, Groq, MiniMax, Ollama e mais, e o atalho padrão dele é Control-Option-Space, com o build a partir de github.com/kendrekaran/glide. Comparar os dois é instrutivo, mas instalar um achando que é o outro é só dor de cabeça.

- github.com/walidboulanouar/freefall: o agente, de voz e tela, Mac com Windows e Linux em preview, atalho Control + Espaço.
- github.com/kendrekaran/freefall: o Glide, controle do Mac em tempo real por voz ou texto, só Mac, atalho Control-Option-Space.

Fonte: <https://github.com/kendrekaran/freefall>

## Os números

![28.038 estrelas em 18 de dezembro de 2026, três dias depois da criação do projeto.](figuras/13-os-numeros.png)

_28.038 estrelas em 18 de dezembro de 2026, três dias depois da criação do projeto._

Os números abaixo são os que sustentam a história do Freefall, cada um com o que ele significa e o que não se pode concluir dele. Dois deles, a contagem de estrelas e os minutos da origem, são os mais fáceis de ler errado.

- 28.038 estrelas: contagem conferida em walidboulanouar/freefall em 18 de dezembro de 2026, três dias depois da criação do projeto, em 15 de dezembro de 2026. É sinal de atenção da comunidade, não de qualidade nem de segurança auditada.
- 30 minutos: o tempo que quem criou o Freefall conta ter levado para escrever o clone usando o próprio Skydive. É relato de origem, não medida de desempenho nem promessa de que qualquer clone sai nesse prazo.
- 0.3.0, de 17 de dezembro de 2026: a versão distribuída para Mac, Windows e Linux, sendo os dois últimos em preview. Ela diz o tamanho do projeto: semanas, não anos.
- macOS 14 ou posterior em Apple silicon: a exigência no Mac, com Intel fora. Comparada ao Glide, que pede macOS 14 ou posterior em Apple Silicon ou Intel, a diferença é a ausência de suporte a Intel.
- 3 permissões no macOS: gravação de tela e áudio do sistema, acessibilidade e microfone. Sem uma delas o agente fica incompleto: sem a primeira não vê, sem a segunda não clica, sem a terceira não ouve.
- 20 tokens: o limite da checagem de acesso ao modelo. Um ping que não devolve texto dentro de 20 tokens é inconclusivo sobre o acesso e aparece como verificação falha, ou seja, falhar nesse ponto não prova que o modelo está inacessível.
- Python 3.11 ou mais novo: o mínimo para compilar a partir do código, ao lado das Command Line Tools e, no lugar do Python, o uv.
- 127.0.0.1: o endereço do Whisper local quando a voz fica na sua máquina; outros hosts, redirecionamentos e proxies são recusados.

Fonte: <https://github.com/walidboulanouar/freefall>

## O que muda para você

A mudança concreta é de categoria: automação de tarefa de tela deixa de exigir integração com cada aplicativo e passa a exigir apenas que a tarefa caiba numa frase. E o preço dessa mudança não é uma assinatura nova, é a sua chave de API de um fornecedor que você talvez já tenha, com a possibilidade de jogar o trabalho num modelo local quando a tarefa é sensível.

Exemplo: a resposta de e-mail que você escreve todo dia. Você segura Control + Espaço e pede para abrir o Gmail, escrever a resposta e clicar em enviar. O agente lê a tela, entende o contexto e executa, e começa antes de você terminar a frase. É o mesmo tipo de prova que o repositório mostra na sua abertura, com o pedido falado 'Find Jev in Directory' e o cursor indo até o campo de busca de um aplicativo de contatos.

Outra parte do trabalho nem precisa de modelo: comandos instantâneos como 'Scroll down', 'next tab', 'zoom in' e 'press cmd+t' vão direto ao executor. Isso importa porque grande fatia do que você repete é movimento simples de tela, e movimento simples não deveria custar chamada de API nem espera de raciocínio.

E há o ganho invisível de quem trabalha aprendendo: com o código aberto e o modo Guide, você pode pedir que ele explique e aponte em vez de agir, e usar isso para mapear um programa novo em vez de terceirizar o clique sem entender nada dele. Imagine que você migrou para um app de finanças desconhecido: Guide mostra onde fica cada coisa, Drive faz por você, e a diferença entre os dois é o quanto você aprendeu no processo.

Fonte: <https://github.com/walidboulanouar/freefall>

## O que fazer hoje

Antes de instalar, faça o exercício que decide se o agente vai servir a você ou virar mais uma janela abandonada na barra de menu: escolher a tarefa certa. Um agente de tela brilha em tarefa repetida, curta e visível, e fracassa em tarefa que exige julgamento que você não saberia explicar.

1. Liste as tarefas de tela que você repete todo dia e escolha uma que caiba numa frase falada. Resultado esperado: se coube numa frase, ela é candidata a comando de voz; comece pela menor delas.
2. Confira o autor antes de baixar: o endereço é github.com/walidboulanouar/freefall. Resultado esperado: você não instala o homônimo kendrekaran/freefall, que é outro projeto.
3. Rode a linha de instalação no Terminal e deixe o app abrir. Resultado esperado: o Freefall.app instalado e aberto, sem bloqueio de quarentena na primeira abertura.
4. Ligue as três permissões no Freefall, não no terminal, e use a primeira página para ver o dry-run sem chave e sem rede. Resultado esperado: o 'scroll down' de demonstração roda e nada é capturado.
5. Escolha o modelo e cole a chave do fornecedor, ou selecione Demo ou Local com Ollama. Resultado esperado: o readiness.json mostra lista de problemas vazia.
6. Refaça a sua tarefa de uma frase no modo Dry-run, confira onde ele agiria e só então passe para o Drive, medindo o tempo que sobra no seu dia. Resultado esperado: o plano aparece sem clique; depois, a execução conclui a tarefa.

Fonte: <https://github.com/walidboulanouar/freefall>

## O que conferir antes de confiar

Há aqui uma mistura de fato verificado, ressalva do próprio projeto e afirmação de marketing, e separá-las é o trabalho de quem vai instalar um agente na própria máquina. O selo de '#1' vem do texto de apresentação do repositório, não de uma comparação de terceiros. A ressalva de preview vem do próprio repositório e encolhe a promessa de 'Mac, Windows e Linux' para uma experiência completa e duas em construção.

A origem é outro ponto: a história dos 30 minutos é relato de quem criou o Freefall. O que é verificável no repositório são versão, plataformas, requisitos, atalho, modelos aceitos e o comportamento descrito no dry-run e no modo Demo.

Para checar se o acesso ao modelo funciona de verdade, existe o ping: ele manda um texto curto a cada fornecedor suportado que tenha chave configurada, pode gerar cobrança do provedor, usa o modelo configurado quando há um modelo de texto correspondente e padrões nos demais. Para testar um modelo só, use a segunda linha. Lembre do limite: resposta sem texto dentro de 20 tokens é inconclusiva e aparece como falha.

- A classificação '#1 open-source alternative to OpenAI Skydive' é afirmação do próprio repositório, retirada do seu texto de apresentação.
- No GitHub há dois projetos chamados freefall: confira o autor na URL antes de instalar.
- O app ainda não tem assinatura de Apple Developer ID, então o macOS bloqueia a primeira abertura do DMG; o instalador de uma linha pula essa etapa porque confere o SHA-256 e limpa a quarentena. O MSI do Windows também não é assinado.
- Windows e Linux estão em preview: a experiência completa, hoje, é a do Mac. Mac com Intel não é suportado.
- O uso do modelo pode gerar cobrança do provedor, porque você cola a chave do fornecedor, guardada no Keychain do login. Para custo zero, Demo e Local com Ollama.
- O Homebrew ainda não foi publicado: as portas são o instalador de uma linha e o DMG da página de releases.
- O instalador de uma linha executa um script remoto: leia o texto do script antes de rodá-lo, e confira a conferência de SHA-256 contra o SHA256SUMS da release.
- Permissão dada ao terminal, iTerm, Ghostty, Cursor ou VS Code não vale para o Freefall.app.
- O projeto tem semanas: criado em 15 de dezembro de 2026, com a 0.3.0 em 17 de dezembro de 2026. O selo de licença no repositório indica MIT, mas licenciar e auditar são coisas diferentes, e nada aqui substitui ler o código que roda na sua máquina.
- O README abre com banner de patrocinador, que é financiamento do projeto e não parte do produto.

```
freefall doctor --ping
freefall doctor --ping --ping-spec gemini:YOUR_MODEL_ID
```

Fonte: <https://github.com/walidboulanouar/freefall>

## Glossário

- Agente de tela: programa que vê o que está na sua tela e age por você, movendo o mouse e digitando, sem precisar de integração com cada aplicativo.
- Skydive: o agente de tela da OpenAI, que serve de referência ao Freefall.
- Push to talk: modo em que você segura um atalho, ⌃Space por padrão, para falar; soltou, acabou a captação do pedido.
- Dry-run: ensaio em que o plano aparece e nada é clicado.
- Planejador: o modelo que escreve o trabalho, um comando por linha.
- Modelo de decisão: o modelo rápido que responde se é com você, se terminou e se é arriscado.
- Portão de segurança: a checagem de regra, risco e confirmação por onde cada linha passa antes de virar clique.
- Executor: a parte que move mouse e digita no seu Mac.
- ScreenCaptureKit: a API do macOS usada para capturar a tela.
- Transcrição parcial: o texto da sua fala ainda incompleto, conferido enquanto você fala.
- STT: speech-to-text, o reconhecimento que transforma voz em texto.
- Whisper: modelo de reconhecimento de voz que pode rodar na sua máquina.
- Ollama: ferramenta para rodar modelos de IA localmente.
- LM Studio, vLLM e servidor compatível com OpenAI: formas de levar o Freefall a outros modelos, inclusive na própria máquina.
- OpenRouter: serviço que dá acesso a muitos modelos com uma chave.
- API key: a chave do fornecedor de modelo, colada por você e guardada no Keychain.
- Keychain: o cofre de senhas e chaves do macOS, ligado ao seu login.
- DMG: o instalador em disco do macOS.
- MSI: o instalador do Windows.
- AppImage: formato de app portátil do Linux.
- Quarentena: o aviso que o macOS cola em app baixado na internet e que trava a primeira abertura.
- Assinatura de Apple Developer ID: o carimbo de autor identificado que o app ainda não tem.
- SHA-256 e SHA256SUMS: a impressão digital do arquivo e a lista oficial dessas impressões, usadas para conferir o download.
- Benchmark: teste público comparando modelos; o do Freefall está no BENCHMARKS.md.
- Preview: versão liberada para teste, sem a completude da plataforma principal.
- MIT: a licença indicada no repositório, que autoriza usar, estudar e modificar o código.
- uv: instalador e gerenciador de ambiente de Python, alternativa aceita na compilação.
- Command Line Tools: as ferramentas de compilação do macOS, instaláveis com xcode-select --install.

## Para onde ir depois

- Leia o README do repositório walidboulanouar/freefall inteiro, começando por 'How it works' e pela lista de recursos, para ver o que ficou de fora desta apostila.
- Abra o BENCHMARKS.md e entrevista o critério de 'melhor modelo funcionando', que é o que define a escolha automática do primeiro uso.
- Leia o texto do instalador em https://walidboulanouar.github.io/freefall/install.sh antes de executá-lo: é o exercício de segurança que vale para qualquer linha com curl e sh.
- Consulte a página de releases para comparar o DMG do Mac, o MSI do Windows e o AppImage do Linux e ver o tamanho real de cada pacote.
- Clone o código e siga uma linha do planejador até o executor, para entender onde o portão de segurança decide.
- Instale o Glide, em kendrekaran/freefall, só para comparar decisões de projeto: entrada por texto, atalho próprio e uma lista de fornecedores maior.
- Pratique a escada de risco: Guide para aprender, Dry-run para conferir, Background para trabalhar junto e Drive para delegar.
- Volte à sua lista de tarefas repetidas e escreva uma frase para cada uma, marcando as que precisam de modelo e as que resolvem como comando instantâneo.

Fonte: <https://github.com/walidboulanouar/freefall>

## Além do vídeo

- A mesma prova do Demo existe em uma linha pela Python CLI: freefall run --provider fake:demo --decider local --text hi; se o clique usual do demo cair fora da captura, ele usa o centro da tela.
- No Linux x86_64, rodar o freefall sem argumentos testa a conexão e sai; com AppImage baixado à mão, o ./Freefall-linux-x86_64.AppImage substitui o comando freefall nos testes.
- O build do Glide assina com a identidade de CODESIGN_IDENTITY ou com o primeiro certificado válido da keychain; sem isso, a assinatura ad hoc faz o macOS pedir as permissões de novo a cada recompilação.
- O Glide não tem ícone no Dock: vive na barra de menu, com uma cápsula 'Ask Glide' no topo da tela que se move entre esquerda, centro e direita e pode ser minimizada.
- No Glide, a retranscrição local com Cohere Transcribe 2.0 Nano roda no Neural Engine, leva cerca de 0,2 segundo em um M5 e exige download único de cerca de 600 MB.
- A tabela de fornecedores do Glide traz modelos padrão e latências medidas, como 0,8 a 1,3 segundos do pedido à primeira ação no DeepSeek Flash pela MiniMax e 0,7 a 2 segundos por passo nos modelos gratuitos do OpenCode.
- No Glide, os cartões de confirmação nunca tomam o teclado para perguntar, e o segundo Esc que encerra a tarefa precisa vir dentro de um segundo.
- O Freefall também aceita um arquivo WAV como entrada de voz, além do microfone ao vivo.
- As respostas do Freefall podem ser lidas em voz alta no próprio Mac, sem chave e sem rede; a voz da OpenAI é opcional, e o atalho de falar ou Esc interrompem na hora.
- O diagrama de arquitetura do README está publicado em Mermaid, com o fluxo captura, decisão, planejamento, portão de segurança, executor e telas novas.
- O repositório tem selo de integração contínua no README, além dos selos de licença MIT, macOS 14+, Windows preview e Linux preview.
- O banner de patrocinador no topo do README aponta para looot, descrito como carteira de agente com mais de 4.500 APIs; é financiamento, não funcionalidade do Freefall.
