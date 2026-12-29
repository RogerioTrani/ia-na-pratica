# Rode agy --hub e o Antigravity abre no seu navegador

_2026-12-29 · tutorial_

Esta apostila ensina a subir a workspace visual do Antigravity a partir do terminal com `agy --hub`, sem instalar aplicativo de desktop e sem relay na nuvem. Você vai entender por que o servidor fica preso ao loopback, como o token que vem na URL autentica a aba e onde a sessão fica guardada entre execuções. O caminho completo está descrito: atualizar o binário até a 1.6.2, subir o servidor na pasta do projeto, abrir a URL com o fragmento de token, entrar com a conta Google ou o SSO corporativo e revisar o diff multi-arquivo no painel Review. Depois vêm as decisões de operação: pastas extras do workspace, modelo e permissão na conversa, porta quando a 4400 está ocupada, as flags que o modo hub recusa, o WSL2 e o túnel SSH até o host remoto. No fim você tem como conferir se a sessão pegou, como o 403 aparece quando as portas não batem, como derrubar o servidor e onde desligar o envio de dados de interações.

## O que você terá no fim

No fim da leitura, você sobe a tela do agente do Antigravity no navegador a partir do terminal que já usa hoje. Uma linha no shell, `agy --hub`, e a workspace abre em `http://localhost:4400` numa aba. Não há aplicativo de desktop para instalar, extensão de editor para ativar nem relay na nuvem para atravessar: o mesmo binário que atende o terminal vira um servidor local.

Você vai saber o que fazer antes de subir o servidor, que é ter a versão 1.6.0 ou mais nova do Antigravity CLI, de preferência a 1.6.2. Vai saber o que fazer com a URL impressa no terminal, que carrega o token da aba, como entrar com a conta Google e como revisar um diff de vários arquivos com destaque de sintaxe, comentário inline e commit num clique. Vai saber estender o workspace para outras pastas, trocar de porta quando a 4400 estiver ocupada e alcançar uma máquina remota por túnel SSH.

O outro lado do contrato também fica claro: o que o modo visual não entrega, como sidecars e navegador embutido, por que o navegador devolve 403 quando o túnel e o servidor usam números diferentes, por que aparece 401 quando você tenta abrir por IP, e onde desligar o envio de dados de interações. A base de tudo é a documentação oficial do modo Web UI, em https://antigravity.google/docs/cli/hub/.

Fonte: <https://antigravity.google/docs/cli/hub/>

## Como isso funciona: um servidor local no loopback

![O navegador é a janela: o binário do CLI serve a workspace por uma porta HTTP local.](figuras/02-como-isso-funciona-um-servidor-local-no-.png)

_O navegador é a janela: o binário do CLI serve a workspace por uma porta HTTP local._

O modo hub é um modo de partida do Antigravity CLI, não um produto separado. Em vez de abrir a interface de texto, o binário serve a workspace visual do Antigravity por uma porta HTTP local, na mesma lógica do `code serve-web` do VS Code: o binário atende a interface, o navegador é a janela. A comparação importa porque explica o comportamento: servidor local e cliente remoto não são a mesma máquina, e tudo que vem depois é consequência disso.

O servidor se prende ao loopback e confere os cabeçalhos de Host e Origin de cada requisição. Duas consequências práticas: nada fica escutando na sua rede local, e o endereço não responde por IP de rede, por hostname ou por IP de VPN. Quem precisa alcançar outra máquina usa túnel, não exposição de porta.

A autenticação da aba vem de um token que viaja no fragmento da URL, o pedaço depois da cerquilha em `http://localhost:4400/#t=<token>`. Fragmento de URL não vai em cabeçalho HTTP, e o token autentica a aba local. Depois do login o navegador limpa o fragmento e a barra mostra o endereço base na 4400. Enquanto o processo viver, você pode reabrir esse endereço numa aba nova, na mesma máquina; quando o servidor cai, o token deixa de servir. Trate a URL como privada.

A sessão OAuth fica no keyring do sistema, o mesmo keyring compartilhado com o CLI e com o aplicativo de desktop naquela máquina, e volta sozinha nas partidas seguintes. Num host sem keyring, a gravação cai num arquivo de credencial sob `~/.gemini/` e funciona do mesmo jeito. O binário nunca pede chave no terminal. No primeiro acesso a um host remoto o callback usa uma porta aleatória de loopback do lado de lá, e é isso que faz a janela parecer parada na primeira vez.

Uma decisão estrutural sustenta o resto: CLI e Antigravity 2.0 rodam sobre o mesmo núcleo de agente, então a melhoria de um chega no outro; preferências e permissões sincronizam nos dois sentidos; e existe exportação de sessão do terminal para a interface gráfica do 2.0. A engine é a mesma, então a mudança aprovada na aba continua válida no terminal. O servidor nasce lendo as customizações globais e as do workspace: `~/.gemini/config/` guarda regras, skills, agentes customizados, plugins, servidores MCP e hooks, e `<workspace>/.agents/` guarda as do projeto. O histórico do CLI fica isolado do histórico do app de desktop, em `~/.gemini/antigravity-cli/`, e o login do keyring continua um só.

Fonte: <https://antigravity.google/docs/cli/hub/>

## As janelas do Antigravity e onde cada uma serve

Escolher superfície é escolha de custo e de atenção, não de moda. A tabela do repositório oficial opõe CLI e Antigravity 2.0 no foco: velocidade, eficiência de teclado e baixo consumo de um lado; abrangência, orquestração visual e gestão de projeto do outro. A interface do CLI é um TUI, a do Antigravity 2.0 é uma aplicação gráfica completa, e os fluxos típicos diferem: sessões SSH e teclado no CLI, workspaces locais e orquestração pesada no 2.0. O que a tabela não dá como vantagem para nenhum dos dois é o motor: os dois compartilham o mesmo núcleo de agente.

O modo hub fica entre as duas coisas. Ele serve para quem quer revisão visual de diff, artefatos Markdown renderizados e várias conversas em abas sem instalar o aplicativo de desktop. Abaixo, o que cada entrada cobre, segundo a documentação.

Leia a lista como mapa, não como ranking. Se o seu trabalho é viver no teclado em sessões paralelas, o hub é uma sala de revisão, não uma substituição. Se o que você precisa de navegador embutido e automações de fundo, isso continua no aplicativo.

- Interface de texto do CLI: O agente roda na máquina local ou na sessão SSH, o caminho de rede é local ou SSH, e serve a fluxos de teclado e à revisão de diff no próprio terminal.
- Visão de agentes: Visão dividida no terminal, apoiada num servidor local compartilhado, para monitorar, buscar e triar conversas paralelas do CLI sem sair do teclado.
- Modo hub: Workspace visual em qualquer navegador, servida por máquina local, distro WSL ou host remoto, com acesso direto por localhost ou por túnel `ssh -L`, sem relay na nuvem e sem instalar o aplicativo de desktop.
- Aplicativo de desktop: Experiência completa, com navegador embutido, painéis laterais de plugin e janelas de SSH gerenciado.
- Conexão SSH: Abrir um host Linux remoto de 64 bits numa janela dedicada do aplicativo, com túnel OpenSSH gerenciado e provisionamento automático do servidor remoto, no modelo do VS Code Remote - SSH.
- Remote Control: Monitorar ou conduzir a própria máquina a partir de celular, tablet ou outro notebook, por WebRTC criptografado ou relay na nuvem.
- Agentes remotos: Tarefas de fundo em ambiente de nuvem gerenciado pela Google, que seguem rodando mesmo com a sua máquina desligada.
- Modo de impressão: Execução de prompt único, sem interação, para script e CI, que é justamente o caminho de quem não quer a tela.

Fonte: <https://antigravity.google/docs/cli/hub/>

## Antes de começar: requisitos e instalação do binário

A instalação no macOS e no Linux é uma linha no shell, e o endereço do instalador vem do repositório oficial. No Windows, o mesmo repositório publica instaladores para PowerShell e para o CMD do Windows, cada um com a sua linha de partida, e o binário que você instala no Linux é o que roda dentro da distro WSL.

O pré-requisito que mais quebra é a versão. O modo hub não existe antes da 1.6.0: numa versão anterior, a chamada cai na interface de terminal de sempre ou devolve erro de flag desconhecida. Não há auto-updater de aplicativo aqui, então a atualização sai do próprio shell, e ela é o primeiro passo de todos.

Você já tem o resto do ambiente: Terminal, Git e o projeto aberto na pasta. O navegador fica na sua estação; o agente pode ficar na máquina que compila.

1. Confira se o terminal tem Git e o checkout do projeto abertos: o servidor sobe de dentro da pasta e a pasta escolhida define o que o agente enxerga.
2. Instale o binário oficial, que é o mesmo do uso diário no terminal, e confirme que ele está no caminho do sistema.
3. Garanta Antigravity CLI 1.6.0 ou mais novo, mínimo exigido pelo modo hub e pela flag de porta; a 1.6.2 ou mais nova melhora a reconexão do WebSocket em sessão parada e em sessão SSH e a confiabilidade do login pelo navegador.
4. Tenha um navegador na máquina local; a documentação usa o Chrome no exemplo, e nenhum navegador é aberto automaticamente pelo servidor.
5. Verifique se há keyring no sistema; num host sem keyring, a sessão é gravada em arquivo de credencial sob `~/.gemini/` e o fluxo continua igual.
6. Para host remoto, tenha OpenSSH no caminho, porque a ponte é o túnel de encaminhamento de porta.
7. Em conta de empresa, espere que o onboarding peça a conexão do projeto GCP; quem usa Workforce Identity Federation entra pela opção de SSO corporativo.

```
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Fonte: <https://github.com/google-antigravity/antigravity-cli>

## Atualizar o binário a partir do próprio shell

Comece pela base. Rode a atualização na pasta de trabalho e confira a versão no mesmo terminal, antes de qualquer outra coisa, porque o modo visual existe a partir da 1.6.0 e melhora a reconexão e o login a partir da 1.6.2. O update sai do shell porque aqui não existe auto-updater de aplicativo.

CLI e Antigravity 2.0 compartilham o núcleo do agente, então a melhoria que chega num chega no outro. Se a primeira tentativa do modo hub abrir a interface de terminal de sempre, o binário ainda é anterior à 1.6.0: atualize outra vez e repita a checagem antes de subir o servidor.

1. Rode a atualização na sua pasta de trabalho; resultado esperado: o terminal mostra o progresso do update do binário.
2. Confira a versão impressa pelo próprio CLI no mesmo terminal; resultado esperado: um número igual ou acima de 1.6.0, idealmente 1.6.2 ou mais novo.
3. Se o número ainda estiver abaixo do mínimo, repita a atualização e cheque de novo; resultado esperado: a versão sobe e o modo hub passa a existir na linha de comando.
4. Se aparecer erro de flag desconhecida ao chamar o modo hub, trate isso como sintoma de binário velho, não de instalação quebrada; resultado esperado: depois do update, a mesma chamada sobe o servidor.

```
agy update
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Subir o servidor na pasta do projeto

Com a versão certa, o servidor sobe de dentro da pasta do projeto. Ele nasce lendo as customizações globais e as do workspace, então a pasta escolhida define o que o agente enxerga: é ali que API, front e contratos precisam estar presentes para entrar na conta do diff.

Leia com calma o que o terminal devolve. Saem a versão do servidor e a do CLI, a URL local com o token de abertura e o lembrete do encaminhamento por túnel. Nenhuma aba abre sozinha. O servidor se prende ao loopback e não escuta a rede local.

Num host sem interface gráfica o resultado é exatamente o mesmo. A URL impressa ali carrega a chave que autentica a aba no próximo passo, então guarde-a antes de continuar.

1. Entre no checkout do seu projeto; resultado esperado: o terminal está na pasta que você quer expor ao agente.
2. Execute `agy --hub`; resultado esperado: O processo fica em primeiro plano e o terminal imprime as versões do servidor e do CLI.
3. Copie a URL local com o token que saiu na saída; resultado esperado: você tem o endereço completo, incluindo o pedaço depois da cerquilha.
4. Não espere navegador abrindo sozinho; resultado esperado: nada abre. O servidor não lança aba e fica preso ao loopback.
5. Deixe esse terminal vivo; resultado esperado: enquanto o processo rodar, a aba funciona, e quando ele morre o token deixa de valer.

```
agy --hub
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Abrir a URL com o token no navegador

O endereço que sai no terminal não é só um link: o fragmento no fim carrega o token que abre a sessão. Cole a URL inteira e preserve o pedaço depois da cerquilha, porque ele viaja fora dos cabeçalhos HTTP e autentica a aba local.

Depois do login, o navegador limpa o fragmento e a barra mostra o endereço base na porta 4400. Enquanto o servidor estiver de pé, dá para reabrir esse endereço numa aba nova, na mesma máquina, sem novo login. Trate a URL como privada: ela vale enquanto o processo vive e deixa de servir quando o servidor cai.

1. Cole `http://localhost:4400/#t=<token>` no navegador, com o fragmento inteiro; resultado esperado: a workspace visual carrega.
2. Se o fragmento se perder no caminho, volte ao terminal e copie a URL inteira outra vez; resultado esperado: a aba chega autenticada em vez de cair sem sessão.
3. Após o login, olhe a barra do navegador; resultado esperado: endereço limpo, mostrando apenas a base na porta 4400.
4. Abra o mesmo endereço numa aba nova; resultado esperado: a workspace volta sem pedir credencial.

```
http://localhost:4400/#t=<token>
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Entrar com a conta Google ou com o SSO corporativo

Falta dar identidade à aba. O fluxo atende conta pessoal, Workspace e as contas padrão do Gemini Enterprise, pedindo plano ou projeto quando necessário, e quem usa Workforce Identity Federation entra pela opção de SSO corporativo. O navegador cuida da credencial: o binário não pede chave no terminal.

A sessão volta sozinha nas aberturas seguintes porque fica no keyring do sistema, o mesmo keyring do CLI e do aplicativo de desktop naquela máquina. Num host sem keyring, ela é gravada num arquivo de credencial na pasta de dados da ferramenta e funciona do mesmo jeito. Em conta de empresa, o onboarding pode pedir a conexão do projeto GCP.

1. Clique em `Continue with Google` na tela de entrada; resultado esperado: o navegador abre o fluxo de conta e a aba entra direto na workspace.
2. Em federação corporativa, use `Use enterprise SSO`; resultado esperado: o login sai pelo provedor da organização, sem credencial no terminal.
3. Se aparecer pedido de plano ou projeto, escolha o correto; resultado esperado: a workspace abre com o contexto de conta certo.
4. Reabra o endereço mais tarde; resultado esperado: a sessão é restaurada sem novo login, porque veio do keyring.
5. Em máquina sem keyring, aceite o arquivo de credencial sob `~/.gemini/`; resultado esperado: a sessão persiste do mesmo jeito.

```
Continue with Google
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Prompt pronto: o pedido que abre o diff no painel Review

O exemplo que a própria documentação usa para o fluxo está na tela do modo hub: um pedido de mudança de código que junta a funcionalidade e os testes na mesma alteração. Ele serve de molde porque exige diff de vários arquivos, o que é onde a janela visual ganha do texto puro do terminal.

O agente devolve o diff multi-arquivo lado a lado, com destaque de sintaxe, comentário inline e um clique para commitar. Ao lado ficam o Walkthrough e o Implementation Plan renderizados, duas vistas que mostram o raciocínio em etapas. Use essa vista para medir escopo: quais arquivos entraram e quais ficaram fora.

A edição acontece com o seu consentimento e o comando roda depois da autorização, então aprove uma mudança por vez. No mesmo espaço estão a conversa, o painel de arquivos, o terminal integrado e os plugins. A engine é a mesma do terminal, então o que você aprovar na aba continua valdo na interface de texto.

- Digite o pedido na conversa da workspace e envie; resultado esperado: o agente planeja a mudança e devolve arquivos alterados.
- Abra o painel Review; resultado esperado: Diff lado a lado, com destaque de sintaxe e botão de commit.
- Consulte Walkthrough e Implementation Plan; resultado esperado: o raciocínio aparece em etapas, separado do conteúdo dos arquivos.
- Compare os arquivos listados com os arquivos que a mudança deveria tocar; resultado esperado: você identifica o que ficou fora antes de commitar.

```
add Idempotency-Key support with unit tests
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Pastas extras, modelo, permissão e arquivo de configurações

Quando API, front-end e contratos moram em pastas separadas, a decisão de registrá-las pesa: a flag --add-dir aceita repetição, então uma única chamada cobre quantas pastas você precisar, e elas entram como raízes do workspace.

Modelo é decisão de custo e de qualidade, então escolha olhando o seletor da interface. A lista de modelos aparece na própria conversa, e o seletor da Web UI é o caminho para os modelos externos. Passar o modelo na linha de inicialização serve apenas à compatibilidade com o host.

O arquivo de configurações é validado na partida e, no modo hub, só a chave de provedor de modelo é aplicada: as outras chaves desse arquivo ficam de fora do modo visual. Ajuste também o nível de permissão da conversa antes de deixar o agente tocar nos arquivos. Depois dessa escolha, revisar o diff fica mais simples, porque você sabe qual modelo pilotou a mudança.

- Registre cada pasta extra na chamada do servidor e confirme no painel de arquivos da aba que as raízes novas apareceram.
- Prefira o seletor da conversa para modelos externos; a flag de inicialização existe por compatibilidade com o host, não para escolher modelo.
- Conte com o arquivo de configurações só para o provedor de modelo; as demais chaves não valem no modo visual.
- Ajuste permissão antes da primeira edição, e confira o controle de permissão visível na conversa.
- Use o mesmo diretório de customização do terminal: regras, skills, agentes customizados, plugins, servidores MCP e hooks continuam valendo na aba.
- Se precisar conduzir a máquina de outro dispositivo, a flag de controle remoto serve a interface local e o túnel de Remote Control no mesmo servidor, mantendo a porta padrão 4400.

```
--add-dir <path>
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Trocar a porta quando a 4400 está ocupada

Porta ocupada é um dos tropeços possíveis do modo. Se outro serviço local já segura a 4400, o CLI sai na hora com um erro pedindo outra porta, e a correção é repetir a chamada informando o número novo no mesmo comando. A 8080 do exemplo oficial funciona e qualquer porta livre serve.

Escolha um número que você lembre, porque ele reaparece no túnel SSH e no endereço do navegador. Com túnel no caminho, leve o mesmo valor para as duas pontas: sem essa coerência o servidor confere a origem da requisição e recusa a sessão. Mudou a porta, copie o endereço impresso outra vez, porque a URL muda junto.

Vale marcar também o que não entra. O modo hub recusa flag dos outros modos: opção de saída impressa, de retomada de conversa ou de sandbox faz o processo encerrar na hora, e o mesmo vale para flag de agente, de esforço, de projeto e de servidor compartilhado. Um subcomando na mesma linha, como o da visão de agentes, também derruba a chamada. As companheiras aceitas são seis: porta, pastas extras, túnel de controle remoto, arquivo de log, arquivo de configurações e modelo.

1. Rode `agy --hub --hub-port 8080` na pasta do projeto; resultado esperado: o servidor sobe na porta informada e imprime o endereço novo, já com o token.
2. Ao ver a mensagem de porta em uso, não insista na 4400; resultado esperado: a chamada com a flag de porta sobe de primeira.
3. Reabra o endereço na porta nova; resultado esperado: a workspace carrega; a 4400 continua ocupada.
4. Passe uma flag de terminal, de impressão ou um subcomando junto com o modo hub; resultado esperado: o processo encerra imediatamente com mensagem de flag inválida, e remover as opções resolve.

```
agy --hub --hub-port 8080
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Servir do WSL2, de um Linux sem interface gráfica ou de um devbox remoto

No Windows com WSL2, o túnel não é necessário. Instale o binário Linux dentro da sua distro, rode o modo hub ali e abra o endereço impresso no navegador do Windows. O endereço local da distro alcança o navegador do lado de fora, e essa é a parte que costuma complicar.

Se o nome localhost não conectar, use o endereço numérico 127.0.0.1, ajuste previsto para o encaminhamento IPv6 do Windows. O resto do fluxo repete o caminho anterior: token na URL, login e revisão do diff. Daqui, o mesmo servidor sobe em qualquer Linux sem interface gráfica ou em contêiner: o navegador fica na sua estação e o agente fica na máquina que compila.

Para um devbox remoto, o túnel substitui qualquer relay. O encaminhamento de porta local liga o seu número ao mesmo número na máquina remota, e do outro lado o servidor sobe nessa porta. Como o servidor fica preso à loopback e confere Host e Origin, ele não aparece na sua rede local nem responde por IP remoto ou de VPN. A ponte é o túnel, e só ele leva a interface até o seu navegador. O caminho funciona também sobre Tailscale SSH ou VPN corporativa, porque o que importa é o encaminhamento de porta.

1. Instale o binário Linux dentro da distro WSL; resultado esperado: o comando do CLI responde dentro da distro.
2. Rode o modo hub na pasta do projeto dentro da distro; resultado esperado: o terminal imprime a URL com o token, como em qualquer Linux.
3. Abra o endereço no navegador do Windows; resultado esperado: a workspace do agente carrega direto do binário da distro.
4. Se a conexão pelo nome localhost falhar, troque-o por 127.0.0.1 no endereço copiado; resultado esperado: a aba carrega.
5. Para o host remoto, conecte com `ssh -L 4400:localhost:4400 user@remote-host`; resultado esperado: a porta 4400 local fica ligada à 4400 da máquina remota.
6. Suba o servidor na mesma porta do outro lado e abra o endereço impresso lá; resultado esperado: o navegador local carrega a workspace servida pela máquina remota, sem nada exposto na rede.

```
ssh -L 4400:localhost:4400 user@remote-host
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Autenticar o primeiro acesso remoto pelo código de autorização

No primeiro acesso a um host remoto, o servidor standalone entra em modo de callback de loopback, que usa uma porta aleatória lá do outro lado. É isso que faz a janela parecer parada na primeira vez, e a saída está no próprio formulário de login, na opção de digitar o código de autorização.

Copie o link de entrada e abra esse link no navegador da sua estação. Complete o login ali e cole o código de uso único no campo pedido. Nenhuma porta extra precisa ser encaminhada, e o túnel continua pequeno. Depois disso a sessão fica no keyring e as aberturas seguintes voltam direto para a workspace.

1. Na tela de login da aba remota, escolha a opção de código de autorização, `Trouble signing in? Enter authorization code`; resultado esperado: o formulário mostra o caminho alternativo de entrada.
2. Use `Copy sign-in link` e abra o link no navegador da sua estação; resultado esperado: o login acontece localmente, sem depender do callback remoto.
3. Complete o login e copie o código de uso único; resultado esperado: um código pronto para colar, válido para uma única entrada.
4. Cole o código no campo de Authorization code e use `Submit code`; resultado esperado: a aba remota entra na workspace sem reencaminhar porta.
5. Se o callback devolver conexão recusada no SSH, não abra porta extra; resultado esperado: o caminho por código resolve do mesmo jeito.
6. Reabra o endereço depois; resultado esperado: a sessão volta do keyring, sem novo login.

```
Trouble signing in? Enter authorization code
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Teste de pronto

O teste de verdade começa fora do navegador. Ele confere de uma vez as três peças que sustentam o modo: o token da URL, a sessão guardada no keyring e a checagem de origem que o servidor faz em cada requisição. Fazer os três testes na mesma sessão de trabalho é o que separa uma instalação que funciona de uma que funciona às vezes.

Para encerrar, derrube o servidor no terminal onde ele foi lançado. A porta libera, o token perde a validade e nada continua escutando na sua máquina. Não existe um serviço de fundo no modo hub que religa isso no seu lugar.

- [ ] Abra uma aba nova com o mesmo endereço do terminal: a workspace volta sem pedir senha, o que mostra que a sessão ficou no keyring.
- [ ] Aponte o túnel para um número e o servidor para outro: a aba devolve 403 e a sessão não autentica, o que mostra que a checagem de origem está ativa.
- [ ] Iguale os dois números e recarregue: A mesma aba autentica de primeira.
- [ ] Tente abrir por IP de rede ou da VPN: Aparece 401 com aviso de loopback, o que confirma que o servidor só atende endereço local.
- [ ] Rode `Ctrl + C` no terminal que lançou o servidor: o endereço local para de responder, a porta libera e o token deixa de valer.
- [ ] Reabra a URL depois do encerramento: Ela não serve mais, porque o token expira junto com o processo.
- [ ] Se a aba nova pedir credencial, o token expirou ou o servidor caiu: suba de novo e copie a URL impressa.

```
Ctrl + C
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Erros comuns e cuidados

O servidor confere se a porta em que ele escuta bate com a origem da requisição, então a porta do túnel, do servidor e do endereço precisam ser idênticas. Trocar uma delas custa uma sessão rejeitada.

Trocar só um lado não adianta: Mova as duas pontas juntas. Com proxy reverso no caminho o cabeçalho de origem também muda e o resultado é o mesmo 403. E há um ponto de segurança que não é bug: o workspace aberto nesse modo entra como confiável, sem o aviso de modo restrito que existe no aplicativo de desktop, então a revisão do antes e depois é sua.

O repositório oficial é explícito sobre o risco de qualquer agente de código com IA: execução autônoma de código, exfiltração de dados, prompt injection e riscos de cadeia de suprimentos, com a recomendação de monitorar e verificar todas as ações do agente. O modo hub não muda isso; ele só muda a janela onde você verifica.

- Porta em uso na 4400: Outro serviço ou outra instância segura a porta e o CLI sai com erro; suba em outra porta e repita o número nos dois lados do túnel.
- 403 ao trocar só o lado local do túnel: o servidor confere a origem contra a porta em que escuta; suba o servidor remoto no mesmo número, como em `agy --hub --hub-port 4401`, e o 403 desaparece.
- 401 com aviso de loopback: você abriu por IP de rede, hostname ou IP de VPN; refaça pelo endereço local dentro do túnel.
- Callback de OAuth com conexão recusada no SSH: o modo standalone usa porta aleatória de loopback no host remoto; resolva pelo link copiado e pelo código de uso único, sem encaminhar porta extra.
- A sessão cai quando o SSH desconecta: o servidor roda em primeiro plano; suba dentro de tmux ou screen.
- Modo hub abrindo a interface de texto de sempre, ou erro de flag desconhecida: o binário é anterior à 1.6.0; atualize e confira a versão antes de insistir.
- Flag inválida com o modo hub: Remova as opções de terminal, de impressão e o subcomando; ficam de fora a saída impressa, a retomada de conversa, o sandbox e as flag de agente, esforço, projeto e servidor compartilhado.
- Chaves do arquivo de configurações ignoradas: no modo hub só o provedor de modelo é aplicado.
- Sidecars fora do ar: Painéis laterais de plugin e automações de fundo exigem o aplicativo de desktop e não sobem com o servidor web; trate isso como escolha de superfície, não como falha.
- Navegador embutido: Links abertos na conversa caem no seu navegador comum, e o comando de navegador do agente exige Node.js no caminho e Google Chrome 144 ou mais novo, com depuração remota habilitada, na mesma máquina onde o servidor roda; ele não atravessa o túnel para alcançar o Chrome da sua estação.
- Sem auto-updater: A atualização do binário é manual, feita do shell, e não existe serviço de fundo no modo hub para religar o processo.
- Coleta de dados: O uso do CLI vem com o envio das interações para melhorar o produto, e esse envio é desligável nas configurações a qualquer momento.
- Documentos que sustentam o consentimento: Termos de Serviço em https://antigravity.google/terms e Política de Privacidade em https://policies.google.com/privacy.
- Sem revisão humana não há aprovação: A edição acontece com o seu consentimento, então continue lendo o diff arquivo por arquivo antes de commitar.

```
agy --hub --hub-port 4401
```

Fonte: <https://antigravity.google/docs/cli/hub/>

## Glossário

- Loopback: O endereço da própria máquina; servidor preso ao loopback só responde a requisições que vêm dela mesma.
- Host e Origin: Cabeçalhos que dizem a um servidor para qual endereço e para qual origem a requisição foi feita; o modo hub confere os dois.
- Token de abertura de sessão: A chave que vai no fragmento da URL e autentica aquela aba enquanto o processo do servidor vive.
- Fragmento de URL: O pedaço depois da cerquilha; ele não viaja em cabeçalho HTTP, por isso o token fica fora dos cabeçalhos da requisição.
- Keyring: O cofre de credenciais do sistema operacional, compartilhado entre o CLI e o aplicativo de desktop na mesma máquina.
- TUI: Interface de terminal, a janela de texto do CLI.
- Workspace: O conjunto de pastas que o agente enxerga como raiz do trabalho.
- Sidecar: Painel ou serviço auxiliar que acompanha a interface, como os painéis laterais de plugin e as automações de fundo; só existem no aplicativo de desktop.
- Relay: Intermediário na nuvem que retransmite a conexão entre duas máquinas; o modo hub dispensa isso e usa túnel direto.
- Túnel SSH: Encaminhamento de porta feito pelo OpenSSH, que liga um número da sua máquina ao mesmo número da máquina remota.
- Prompt injection: Ataque em que texto encontrado pelo agente é tratado como instrução, um dos riscos que o repositório oficial lista.
- Walkthrough e Implementation Plan: As duas vistas renderizadas que mostram o raciocínio do agente em etapas, ao lado do diff.
- Provedor de modelo: A única chave do arquivo de configurações aplicada pelo modo hub.
- Headless: Máquina sem interface gráfica; o servidor sobe lá e a aba abre na sua estação.
- BYOID: Federação de identidade de força de trabalho, o caminho de quem entra pelo SSO corporativo.
- Opt out: A desativação, nas configurações, do envio das interações para melhoria do produto.

## Plano de 7 dias

- Dia 1: Atualize o binário, suba `agy --hub` na pasta de um projeto pequeno, abra a URL com o token e encerre com `Ctrl + C`; o objetivo é decorar a saída do terminal.
- Dia 2: Repita a abertura e teste a sessão: reabra o endereço numa aba nova sem digitar credencial, e confira onde a sessão ficou guardada no seu sistema.
- Dia 3: Peça uma mudança curta, abra o painel Review e leia o diff multi-arquivo inteiro antes de usar o botão de commit; escreva um comentário inline no arquivo que mais importa.
- Dia 4: Registre pastas extras na chamada do servidor e confira o painel de arquivos; escolha o modelo no seletor da conversa e ajuste o nível de permissão antes da próxima edição.
- Dia 5: Suba o servidor em outra porta, copie a URL nova e teste uma flag incompatível para ver o processo sair com erro; o objetivo é reconhecer os dois modos de recusa.
- Dia 6: Rode o servidor de dentro da distro WSL ou de um Linux sem interface gráfica e abra a aba na sua estação, trocando localhost por 127.0.0.1 se o IPv6 não conectar.
- Dia 7: Ate um devbox remoto por túnel com os dois lados no mesmo número, conclua o login pelo código de autorização, deixe o servidor numa sessão de tmux e revise nas configurações o envio de interações.

Fonte: <https://antigravity.google/docs/cli/hub/>

## Para onde ir depois

Depois de dominar o caminho local, a próxima decisão é de superfície: o que você precisa que fique vivo quando o terminal fecha e o que você quer conduzir de outro dispositivo.

Os links abaixo são os pontos de partida oficiais do produto, do modo hub e do binário.

- Releia a página do modo Web UI, que cobre flag por flag o que entra e o que sai do modo hub, em https://antigravity.google/docs/cli/hub/.
- Percorra a visão geral do Antigravity CLI na documentação, em https://antigravity.google/docs/cli/overview, para amarrar o modo hub ao resto do ferramenta.
- Abra a página do produto Antigravity CLI, em https://antigravity.google/product/antigravity-cli, para ver o posicionamento do binário.
- Consulte o repositório oficial em https://github.com/google-antigravity/antigravity-cli, onde estão a instalação, a autenticação por keyring e o aviso de riscos de agente.
- Pratique o caso de uso que a própria ideia do modo hub sugere: suba o servidor na máquina que compila devagar e revise o diff do seu notebook pelo túnel, sem instalar aplicativo e sem pôr nada na nuvem.
- Guarde os documentos que regem o consentimento de dados: https://antigravity.google/terms e https://policies.google.com/privacy.

Fonte: <https://antigravity.google/docs/cli/hub/>

## Além do vídeo

- A linha de instalação do Windows PowerShell e a linha do CMD do Windows, que o repositório oficial publica ao lado do instalador de macOS e Linux.
- A flag de porta aceita 0 como valor padrão, o que no modo hub resolve para a porta 4400.
- O `--hub` tem valor padrão false: Sem ele, o binário abre a interface de terminal.
- O comando de logout do CLI limpa as credenciais salvas.
- A exportação de sessão do terminal para a interface gráfica do Antigravity 2.0, que fecha o caminho de ida e volta entre as duas superfícies.
- As preferências e permissões sincronizam bidirecionalmente entre CLI e Antigravity 2.0.
- A sugestão oficial de corrigir 403 via proxy reverso igualando os dois lados num mesmo número, como 8080.
- Os dados, conversas e logs do CLI ficam em `~/.gemini/antigravity-cli/`, separados de `~/.gemini/antigravity/`, que é o diretório do aplicativo de desktop.
- As customizações globais compartilhadas moram em `~/.gemini/config/` e as do projeto em `<workspace>/.agents/`.
- A lista de incompatibilidades do modo hub inclui, nominalmente, formato de saída, formato de entrada, esquema JSON, tempo limite de impressão,slash commands desativados, modo, sandbox, pular permissões, agente remoto e as flag de servidor compartilhado.
- Problemas gerais de keyring, proxy e caminho do sistema têm página própria de solução de problemas do CLI.
- O Antigravity Research Kit aparece como plugin para as superfícies CLI, Desktop e IDE, descrito como sem dependência e sem chave de API, e a plataforma Scion indica começar pelo Workstation CLI ou pela interface web antes de ir a um Hub hospedado.
