# Agent WeChat: seu WeChat no terminal, sem o app aberto

_2026-12-31 · tutorial_

Esta apostila ensina a instalar o Agent WeChat, subir seu serviço local, entrar com uma conta e enviar uma mensagem pelo terminal. Você também vai aprender a acompanhar eventos, consultar Momentos e Favoritos, preparar chamadas e conectar o plugin oficial ao OpenClaw. O percurso inclui o simulador sem conta, verificações de funcionamento e os limites que o próprio projeto declara. Antes da prática, você verá o estado de pausa do repositório, os downloads removidos e os relatos de restrição de conta associados ao uso de clientes não oficiais.

## O que você terá no fim

Você terá um cliente de linha de comando chamado wx, um serviço local capaz de conversar com os servidores do WeChat e uma sessão autenticada na sua conta. Com esse conjunto funcionando, será possível listar conversas, enviar texto, acompanhar eventos em tempo real e consultar Momentos e Favoritos sem manter o aplicativo oficial aberto. O mesmo serviço também atende à interface HTTP e ao plugin do OpenClaw.

O resultado prático mínimo é verificável: uma mensagem escrita no terminal aparece na conversa correspondente no WeChat, e uma mensagem recebida produz um evento no fluxo aberto com wx events --watch. O caminho mais seguro para aprender a interface começa no simulador local, que usa conversas e mídia sintéticas e não se conecta à sua conta. Depois, você repete as etapas com a conta real apenas nas conversas que escolher para teste.

Você também vai saber onde esse cliente se encaixa e onde ele apresenta limites. O projeto é independente, usa licença MIT e oferece controle mais direto para scripts e agentes. Ao mesmo tempo, o repositório está pausado, os downloads de release foram removidos e há relatos de restrição de contas em 27 de dezembro.

Fonte: <https://github.com/thisnick/agent-wechat>

## Como isso funciona

O Agent WeChat fala o protocolo do WeChat diretamente em Rust, com base na implementação oficial do WeChat for Linux. Essa escolha evita as automações que operam a interface gráfica por cliques simulados, leitura de acessibilidade, contêineres VNC ou hooks de DLL e memória no Windows. Essas técnicas dependem da aparência ou do comportamento interno do aplicativo e podem deixar de funcionar depois de uma atualização. Aqui, o programa conversa com os servidores do WeChat e expõe as operações por uma API local.

O serviço executado por wx serve é o centro do conjunto. A documentação descreve um daemon em Rust, associado ao wechat-hub, que trabalha com o perfil do WeChat e com o armazenamento de credenciais, tarefas e eventos. Aplicativo desktop, wx CLI, API HTTP/WebSocket e plugin OpenClaw se conectam a esse mesmo backend. Por isso, uma ação feita no terminal e uma ação feita pelo agente não constituem dois sistemas separados: ambos usam o serviço e a sessão correspondente.

Para automação, essa organização permite dois padrões. O primeiro executa comandos e lê respostas, como listar conversas ou consultar a versão em JSON. O segundo mantém um fluxo de eventos aberto e reage quando algo chega, em vez de consultar o servidor repetidamente para descobrir se há novidade. A API também prevê tokens com escopo, úteis para limitar o acesso concedido a uma integração, e chamadas de mídia headless, executadas sem uma interface gráfica de chamada.

Fonte: <https://github.com/thisnick/agent-wechat>

## Recursos, interfaces e limites declarados

O conjunto cobre mensagens individuais e grupos, texto, citações, menções, cartões, localizações, recalls e encaminhamento. A tabela de recursos também lista fotos e vídeos em resolução original, arquivos, notas de voz, Channels, stickers, contatos, Momentos e Favoritos. Há ainda acompanhamento de transferências e red packets, além de ações como aceitar ou devolver transferências pendentes. O alcance de cada operação deve ser lido dentro da sua área: uma capacidade anunciada para o aplicativo desktop não passa automaticamente a valer para o agente.

Nas chamadas, o aplicativo desktop oferece chamadas de voz e vídeo 1:1 e em grupo como preview, com recursos como PiP e split chat. O wx CLI também aparece na tabela de chamadas, e a documentação menciona sessões sintéticas ou de arquivo por wx calls session e pelo WebSocket de chamadas. No OpenClaw, as chamadas são somente de voz. Os pacotes de stickers pagos não são suportados.

O encaminhamento cobre de 1 a 100 mensagens ou históricos de conversa. As notas nativas usam o formato SILK e aceitam reprodução de trechos acima de 60 segundos. A busca consulta somente o histórico armazenado localmente, portanto uma mensagem que não está na máquina não entra nesse alcance. Para conhecer condições adicionais por recurso, a própria seção de suporte remete à documentação completa.

- Mensagens e mídia: Incluem DMs, grupos, conteúdo rico, encaminhamento, imagens e vídeos em resolução original, arquivos, cache automático de download e reprodução de notas SILK acima de 60 segundos.
- Momentos e Favoritos: Permitem consultar feeds e álbuns, publicar com controles de privacidade, curtir, comentar, responder e baixar mídia; nos Favoritos, é possível criar e editar notas ricas, gerenciar etiquetas e exportar mídia.
- Contatos e grupos: Abrangem pedidos de amizade, remarks, labels, favoritar ou bloquear, privacidade de Momentos por contato, criação e gestão de grupos, fixar, silenciar e Minimized Groups.
- Perfis oficiais do Linux: Podem ser lidos e modificados no lugar quando suportados, com um escritor por vez e o aplicativo oficial fechado; a inspeção offline do perfil dispensa daemon e rede.

Fonte: <https://github.com/thisnick/agent-wechat>

## A pausa do projeto e os downloads

O repositório oficial aparece como Paused. O aviso informa que o desenvolvimento foi pausado, que os downloads de release foram removidos e que issues e pull requests também estão pausadas. Atualizações sobre o próximo trabalho do autor são indicadas em thisnick.me/updates. Não há link oficial substituto publicado para baixar o aplicativo desktop depois da remoção dos releases.

O README anterior descrevia um instalador desktop que empacotava a interface, o wx CLI e o FFmpeg. Esse caminho não deve ser tratado como disponível agora. A issue #1610 registra um alerta crítico relacionado a varredura e risco de banimento em 27 de dezembro de 2026. O aviso do repositório também recomenda cuidado a quem ainda tem uma cópia instalada, porque usuários relataram restrições de conta em 27 de dezembro.

As rotas por gerenciador de pacotes continuam documentadas. Além de npm, o README lista pnpm, binários e Docker, e a instalação do plugin do OpenClaw tem comando próprio. Essas rotas desembocam no mesmo serviço de fundo, mas instalar o software não elimina os riscos de conta nem reativa o suporte do projeto.

Fonte: <https://github.com/thisnick/agent-wechat/issues/1610>

## Antes de começar

Prepare um terminal, Node com o gerenciador de pacotes npm funcionando, uma conta WeChat ativa e o celular usado para aprovar o login. Para voz e vídeo, instale FFmpeg e FFprobe na máquina que executa o daemon. O aplicativo desktop empacotava FFmpeg em seu instalador, mas esse pacote não substitui a preparação do host quando você trabalha diretamente com o serviço.

A instalação global do pacote @agent-wechat/cli precisa da autorização para scripts de instalação. Sem --allow-scripts=@agent-wechat/cli, o npm não conclui essa instalação conforme o caminho documentado. Digite o nome completo do pacote e aguarde a lista de pacotes adicionados. Ao terminar, o comando wx fica disponível no caminho global.

Se você não quiser instalar globalmente nem alterar o PATH, pode executar o cliente uma vez pelo npx com o pacote explicitamente indicado. Essa forma é diferente do atalho que chama apenas o nome wx pelo npx, que executa outro pacote sem relação com este cliente.

Fonte: <https://thisnick.github.io/agent-wechat/start/install/>

## Passo a passo

![Sequência de instalação, serviço ativo e autenticação aprovada no celular.](figuras/06-passo-a-passo.png)

_Sequência de instalação, serviço ativo e autenticação aprovada no celular._

Execute as etapas na ordem abaixo. O serviço precisa permanecer ativo enquanto os demais comandos falam com ele, por isso o login e as operações seguintes são feitos em outras janelas do terminal.

1. Instale o pacote do CLI com a flag de autorização e confirme que a instalação termina sem erro; o resultado esperado é o comando wx disponível.
2. Inicie o serviço local e mantenha sua janela aberta; o resultado esperado é um processo em primeiro plano atendendo à API local.
3. Abra um segundo terminal, inicie o login e aprove o acesso no celular; o resultado esperado é uma sessão ativa sem encerrar o serviço.
4. Se tiver um perfil compatível do WeChat for Linux, feche o aplicativo oficial antes de anexar esse perfil; o resultado esperado é reutilizar o perfil e o histórico sem dois programas escrevendo nele.
5. Antes de enviar mensagens, confira na documentação o que a conta e o cliente suportam; não há um comando documentado que retorne versão e capacidades em JSON.
6. Liste as conversas e copie o identificador exato da conversa escolhida; o resultado esperado é ter um CHAT_ID válido para o comando de envio.
7. Envie um texto de teste para uma conversa sua ou previamente escolhida e confira o resultado no WeChat; o resultado esperado é a mesma mensagem aparecer nos dois lados.
8. Abra o acompanhamento de eventos em outra janela e gere uma mensagem de teste; o resultado esperado é ver o evento impresso quando ele chega.
9. Só depois instale o plugin do OpenClaw e configure conta e listas de permitidos; o resultado esperado é o agente atuar apenas no escopo que você configurou.

Fonte: <https://thisnick.github.io/agent-wechat/>

## Subir e manter o serviço local

O comando abaixo inicia o servidor local em Rust. Ele expõe mensagens, mídia, eventos e chamadas no mesmo processo, que se comunica com os servidores do WeChat. A janela fica ocupada porque o serviço roda em primeiro plano. Fechar essa janela ou encerrar o processo derruba o serviço e interrompe os clientes que dependem dele.

Quando estiver usando uma interface que pede a escolha do hub no primeiro uso, a opção Use this device coloca o serviço na sua máquina, e perfil e credenciais permanecem nela. Connect to another hub aponta o aplicativo para um hub remoto. Essa segunda opção serve a quem mantém a sessão em um servidor ligado e abre o aplicativo em outro computador. A escolha determina onde estão as chaves e qual máquina atende aos comandos.

```
wx serve
```

Fonte: <https://github.com/thisnick/agent-wechat>

## Entrar com a conta e anexar o perfil oficial

Abra um segundo terminal para executar o login. O comando abre a sessão e aguarda a confirmação no telefone, seguindo o mesmo gesto de confirmação usado ao entrar com o WeChat em um computador. Aprove no aparelho e confira se o comando conclui a autenticação. Depois disso, deixe o primeiro terminal continuar executando o serviço.

Para reaproveitar um perfil do WeChat for Linux, use a variante com --official. Ela lê e escreve o perfil no lugar e aproveita o histórico existente, evitando começar uma configuração vazia. Esse perfil precisa estar fechado no aplicativo oficial e permitir apenas um escritor por vez. Não tente manter o cliente oficial e outro processo modificando o mesmo perfil simultaneamente.

Quem não usa esse caminho de anexação pode trabalhar com uma sessão independente. A leitura de perfis também pode ser feita offline para inspeção, sem daemon e sem rede, mas essa leitura não substitui o login necessário para operações na conta.

Fonte: <https://github.com/thisnick/agent-wechat>

## Conferir o estado e preparar o envio

Consulte a documentação do projeto para conhecer os comandos wx e a API HTTP disponíveis.

Depois liste as conversas. Cada item traz o identificador usado como endereço nos comandos seguintes. Copie CHAT_ID exatamente da conversa escolhida: não é o nome visível que você digita nesse espaço. O comando de envio combina o subcomando de mensagens, o identificador e o texto entre aspas.

Os comandos de Momentos e Favoritos abaixo fazem consultas limitadas a 10 entradas. Esse limite evita despejar um histórico grande na tela durante o primeiro teste. O fluxo de eventos, colocado na última linha do bloco, permanece aberto; execute-o em uma janela separada quando quiser observar mensagens chegando.

```
wx --json version
wx chats list
wx messages send CHAT_ID --text "Hello from wx"
wx moments list --limit 10
wx favorites list --limit 10
wx events --watch
```

Fonte: <https://www.npmjs.com/package/@agent-wechat/cli>

## Usar eventos, Momentos e Favoritos em rotinas

O fluxo aberto por wx events --watch imprime mensagens recebidas, mudanças de estado e outros eventos expostos pela API conforme chegam. Uma automação pode consumir esse stream para reagir a um acontecimento. Para um teste controlado, deixe o stream em uma janela separada e envie uma mensagem para você mesmo a partir de outro aparelho; a saída deve mostrar o evento correspondente sem que você precise repetir uma consulta.

Em Momentos, a listagem inicial pode ser seguida de abertura de álbuns, publicação com controles de privacidade, curtidas, comentários, respostas e download de mídia. O projeto também descreve gerenciamento da privacidade de Momentos por contato. Ajuste --limit conforme a quantidade que você pretende processar: 10 é um ponto de partida de consulta, e um valor maior aumenta o volume apresentado ou processado.

Em Favoritos, as notas ricas aceitam anexos de até 200 MiB. Esse tamanho comporta documentos, capturas de tela e clipes curtos dentro do limite informado, mas não deve ser lido como promessa sobre a velocidade ou a disponibilidade de cada arquivo. A organização por etiquetas, a edição de notas e a exportação de mídia permitem tratar a coleção como um acervo manipulável por comandos. O cache automático de download cuida dos arquivos baixados.

Fonte: <https://github.com/thisnick/agent-wechat>

## Preparar voz, vídeo e dispositivos

Para chamadas por um daemon, FFmpeg e FFprobe precisam estar instalados no host onde ele roda. Escolha abaixo somente o comando do seu sistema: apt no Linux compatível, Homebrew no macOS ou winget no Windows. Não execute as três alternativas em sequência.

Depois da instalação, confira o ambiente com os comandos de chamadas do wx (wx calls) antes de discar; as opções de cada comando aparecem na ajuda.

No Linux, só é pedido FFmpeg no host do daemon, sem garantia sobre o caminho de áudio. Por isso, a listagem bem-sucedida de dispositivos não prova que captura e reprodução funcionarão numa chamada. A etapa seguinte continua sendo testar o caminho de mídia que você realmente vai usar, lembrando que chamadas de voz e vídeo no desktop estão em preview e que o OpenClaw oferece somente chamadas de voz.

Fonte: <https://www.npmjs.com/package/@agent-wechat/cli>

## Conectar um agente pelo OpenClaw

![O agente do OpenClaw acessa ferramentas estruturadas do WeChat.](figuras/12-conectar-um-agente-pelo-openclaw.png)

_O agente do OpenClaw acessa ferramentas estruturadas do WeChat._

O plugin oficial conecta um agente do OpenClaw à conta autenticada no Agent WeChat. Ele recebe 21 ferramentas estruturadas, entre elas wechat_history, wechat_search, wechat_media, wechat_forward, wechat_contacts, wechat_official_accounts, wechat_stickers e wechat_call, além das opcionais wechat_archive_* e outras. O conjunto cobre histórico, busca, mídia, encaminhamento, contatos, contas oficiais, figurinhas e chamadas.

Na entrada multimodal, o agente pode lidar com texto, imagens para visão, notas de voz transcritas e nativas, anexos de vídeo ou arquivo, figurinhas e chamadas de voz. O controle de menção permite condicionar a resposta a situações em que alguém marca você. As ferramentas opcionais de arquivo ampliam esse conjunto, e as políticas de acesso determinam o que pode ser usado.

As allowlists de mensagens individuais e de grupos vêm desativadas por padrão. Comece configurando a conta e liberando apenas uma ou duas conversas de teste. Depois confira em que conversas o agente responde antes de ampliar a lista. Quando há várias contas, a configuração permite escolher a conta; conversas individuais são separadas por conta, canal e remetente. As credenciais ficam no diretório de estado do OpenClaw. Para adicionar outra conta ao fluxo do cliente, usa-se a mesma linha de login.

```
openclaw plugins install @agent-wechat/agent-wechat
```

Fonte: <https://docs.openclaw.ai/channels/wechat>

## Ensaiar no simulador sem conta

O simulador embutido permite abrir a interface local com conversas e mídia sintéticas. Nenhuma conta WeChat é autenticada nesse percurso, portanto uma mensagem produzida durante o ensaio não vai para um contato real. É uma rota adequada para conhecer o leiaute, testar fluxos de apresentação e avaliar como as telas se comportam antes de trabalhar com dados próprios.

Os dois comandos abaixo preparam as dependências conforme o lockfile e iniciam o cliente contra o simulador. O resultado esperado é a interface abrir com dados sintéticos. Eles não aparecerão no seu aplicativo oficial porque não pertencem à sua conta.

O projeto informa que suas enquetes de uso e configuração não enviam telemetria. Isso se refere a esse mecanismo do projeto e não muda as regras de acesso ou os riscos de conta existentes quando você usa o cliente com o WeChat real.

```
pnpm install --frozen-lockfile
pnpm client:dev
```

Fonte: <https://github.com/thisnick/agent-wechat>

## Exemplo completo

Imagine que você quer preparar uma rotina de acompanhamento sem deixar o aplicativo oficial aberto. Comece pelo simulador para conhecer a interface, depois suba o serviço local com wx serve e faça login em outra janela com wx auth login, aprovando no celular. Confira a sessão com os comandos documentados: wx auth login, wx chats list e wx events --watch, que têm saída em JSON para scripts.

Em seguida, rode wx chats list e escolha uma conversa de teste. Substitua CHAT_ID pelo identificador copiado e envie uma frase facilmente reconhecível com wx messages send CHAT_ID --text "Hello from wx", ajustando o texto se quiser. Abra o WeChat no celular e procure a mesma mensagem nessa conversa. Depois execute wx events --watch em outra janela e peça uma mensagem de teste ou envie uma para você mesmo por outro aparelho.

Se o objetivo for apenas organizar referências, consulte Momentos e Favoritos com limite de 10 itens e avalie a saída antes de criar uma rotina maior. Se o objetivo for delegar respostas a um agente, instale o plugin somente depois que o envio manual e o fluxo de eventos estiverem confirmados. Configure então as allowlists com uma ou duas conversas, e amplie somente depois de observar quais mensagens provocam resposta.

Fonte: <https://github.com/thisnick/agent-wechat>

## Teste de pronto

Faça estas verificações em ordem. Cada uma isola um estado do sistema, facilitando refazer apenas o trecho que falhou.

- [ ] O cliente instalado responde: após npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli, o CLI wx abre no terminal.
- [ ] O serviço continua ativo: A janela de wx serve não foi fechada e continua executando o processo em primeiro plano.
- [ ] A sessão está autenticada: O login terminou depois da aprovação no celular, e os comandos seguintes são executados em outro terminal.
- [ ] Confira a sessão com wx auth login, wx chats list e wx events --watch; o serviço local do wx serve responde pela API HTTP/WebSocket documentada.
- [ ] O endereço está correto: CHAT_ID foi copiado da saída de wx chats list e pertence à conversa escolhida.
- [ ] O envio chega ao destino: o texto enviado pelo terminal aparece na mesma conversa quando você abre o WeChat no celular.
- [ ] O fluxo reage a novidades: wx events --watch imprime um evento quando chega a mensagem de teste, sem precisar reexecutar o comando.
- [ ] O agente respeita o recorte: depois de configurar as allowlists, o OpenClaw responde nas conversas permitidas e não amplia o atendimento por conta própria.

Fonte: <https://thisnick.github.io/agent-wechat/start/install/>

## Erros comuns e cuidados

A instalação é um dos primeiros pontos de falha: o npm precisa autorizar o script do pacote @agent-wechat/cli. Outro erro é instalar por um atalho ambíguo e acabar executando outro pacote chamado wx. Também é comum tentar rodar login ou envio na mesma janela ocupada pelo serviço, ou abrir o fluxo de eventos e concluir que o terminal travou quando ele apenas está aguardando eventos.

Há limites operacionais que devem entrar no desenho da rotina. O perfil oficial do Linux aceita um escritor por vez e exige o aplicativo oficial fechado. A busca alcança somente o histórico local. Pacotes de stickers pagos não têm suporte. Voz e vídeo precisam de FFmpeg no host do daemon, e chamadas via OpenClaw são apenas de voz. Não transforme uma consulta de status ou uma listagem de dispositivos em prova de que todas essas funções funcionam na conta.

O risco principal é de conta e continuidade do projeto. Agent WeChat é independente, não foi feito nem endossado pela Tencent, e a licença MIT cobre o código, não o WeChat. Os termos do WeChat continuam valendo e a plataforma pode restringir contas que usam clientes não oficiais. O aviso de pausa registra relatos de restrição em 27 de dezembro, e a issue #1610 apresenta um alerta crítico de varredura e risco de banimento nessa data.

O software vem sem garantia, e os autores se isentam de responsabilidade pelos problemas decorrentes do uso. A licença MIT permite usar, modificar, compartilhar e vender, inclusive em produtos comerciais, desde que o aviso de copyright e a licença sejam mantidos. Para o agente, mantenha revisão humana sobre ampliação de allowlists, políticas de acesso e tarefas que publicam conteúdo, encaminham históricos ou alteram configurações.

Fonte: <https://github.com/thisnick/agent-wechat>

## Glossário

- Backend: O serviço de fundo que executa as operações e é compartilhado pelas interfaces do projeto.
- CLI: Interface de linha de comando; neste caso, é o programa wx executado no terminal.
- Daemon: Processo que permanece executando para atender pedidos; aqui, é o serviço iniciado por wx serve.
- Hub: Máquina onde o serviço roda e mantém o perfil e as credenciais; pode ser local ou remoto.
- Hub local: Hub executado no mesmo computador em que o aplicativo ou cliente está sendo usado.
- HTTP API: Interface pela qual programas fazem requisições ao serviço local.
- WebSocket: Conexão que permanece aberta para comunicação contínua, usada também nos recursos de chamadas.
- Event stream: Fluxo contínuo de acontecimentos entregues conforme ocorrem, usado por wx events --watch.
- JSON: Formato de dados estruturados que facilita a leitura da resposta por scripts.
- Token com escopo: Credencial de API cuja permissão pode ser limitada a determinadas operações.
- Headless: Execução sem interface gráfica aberta para a operação, como em sessões de chamada automatizadas.
- Allowlist: Lista de conversas ou origens permitidas a receber atendimento do agente.
- @mention gating: controle que condiciona a resposta do agente à ocorrência de menção.
- SILK: Formato de áudio usado nas notas de voz nativas do WeChat.
- MiB: Unidade de medida de dados; o limite informado para anexos de notas ricas é 200 MiB.
- RPA: Automação que opera interfaces por mecanismos como cliques simulados, em vez de chamar diretamente uma API ou protocolo.
- Profile: Perfil local do WeChat com dados da conta e histórico armazenado.
- MIT: Licença permissiva de software que permite amplos usos com a preservação dos avisos de copyright e licença.

Fonte: <https://github.com/thisnick/agent-wechat>

## Para onde ir depois

Escolha uma única rotina repetitiva e implemente-a em pequena escala. Uma consulta diária aos Favoritos, uma leitura limitada dos Momentos ou o acompanhamento de eventos de uma conversa oferecem pontos de verificação claros. Mantenha o envio para contatos reais fora do primeiro ensaio e registre qual estado você já confirmou antes de adicionar o OpenClaw.

A sequência abaixo reaproveita somente as etapas desta apostila e ajuda a distribuir a prática sem ampliar o risco de uma vez.

- Dia 1: Confira o estado do repositório e instale o CLI pelo caminho documentado com a flag de autorização.
- Dia 2: Execute o simulador e familiarize-se com conversas, mídia e fluxos de interface usando dados sintéticos.
- Dia 3: Suba wx serve, faça login em outro terminal, aprove no celular e confira o estado em JSON.
- Dia 4: Liste conversas, envie uma mensagem de teste e compare o resultado no terminal e no WeChat.
- Dia 5: Acompanhe wx events --watch em outra janela e teste consultas limitadas de Momentos e Favoritos.
- Dia 6: Se precisar de chamadas, instale FFmpeg e FFprobe no host e liste dispositivos sem iniciar captura.
- Dia 7: Instale o plugin OpenClaw apenas se o fluxo manual estiver estável, configure conta e allowlists e teste em uma ou duas conversas.
- Depois da prática: Consulte a documentação completa para limites por recurso, políticas de acesso do agente e opções de hospedagem do servidor.

Fonte: <https://thisnick.github.io/agent-wechat/>

## Além do vídeo

- O repositório registra 3.270 commits e mostra 4,7 mil stars, 11 watching e 2,0 mil forks; esses números descrevem atividade e adoção na página, não disponibilidade atual nem segurança da conta.
- As bibliotecas publicadas no crates.io permitem trabalhar abaixo do daemon: wechat-protocol é async, escrito em Rust puro, não usa OpenSSL, compila para wasm32-unknown-unknown e aceita transportes conectáveis.
- Wechat-profile, wechat-calls, wechat-media e wechat-platform reúnem entrada e saída de perfis oficiais do Linux, sessões de chamada com Opus/PCM e utilitários de mídia e stickers.
- Wechat-hub permite embutir o backend completo de wx serve dentro de um binário Rust próprio, e wechat-protocol pode ser usado em aplicações Node.js, WebAssembly ou nativas.
- Dois projetos listados como construídos com Agent WeChat são LiteTalk, cliente iPhone em SwiftUI que conecta diretamente ao WeChat sem hub sempre ativo, e whochats, cliente desktop leve em Rust/GPUI sobre o mesmo backend.
- A área de pagamentos permite acompanhar mudanças de estado de transferências e red packets no lugar, aceitar ou devolver transferências pendentes e inspecionar ou abrir red packets comuns.
- Entre os formatos de mensagem listados estão Official Account articles convertidos em Markdown, consulta e download de pacotes de Mini Program, mídia WeCom, Group Notes, pats, contatos e localizações.
