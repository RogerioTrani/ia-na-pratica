# Duas pessoas digitam no mesmo Claude

_2026-12-22 · tutorial_

Ao terminar de ler, você terá uma sessão do Claude Code aberta para duas pessoas ao mesmo tempo, em dois terminais diferentes, com a sessão rodando na sua máquina e o tráfego criptografado de ponta a ponta entre vocês. Você vai saber criar o convite, fechar a conexão direta, separar a conversa de corredor do pedido que vai para a IA e retomar a mesma conversa sozinho depois. A apostila traz os comandos do pacote claude-duet prontos para copiar, a arquitetura por trás do canal P2P, os controles que mantêm o host no comando e um teste de três sinais para confirmar que a dupla está de pé. No fim, há um plano de sete dias para transformar os passos em rotina.

## O que você terá no fim

No fim da leitura você terá uma sessão do Claude Code aberta para duas pessoas ao mesmo tempo, em dois terminais diferentes, apontados para um único Claude. A sessão roda na sua máquina, com a sua chave de API, e o tráfego entre vocês dois viaja criptografado de ponta a ponta, sem servidor no meio. Você saberá criar o convite, fechar a conexão direta, separar o que é conversa de corredor do que é pedido para a IA e derrubar o parceiro quando quiser.

O pacote é o claude-duet, publicado no npm e distribuído com licença MIT. O repositório oficial traz 150 testes em 20 arquivos cobrindo o projeto, o que dá uma medida concreta do quanto a ferramenta é verificada a cada mudança. Como ela roda por npx, não é preciso instalar nada para montar a primeira dupla.

Você também sai sabendo o que a ferramenta não é: ela não faz espelhamento de tela e não grava um vídeo que ninguém assiste depois. Os dois escrevem, os dois veem a mesma resposta chegar, e a IA entra na conversa só quando alguém a chama explicitamente.

Fonte: <https://github.com/EliranG/claude-duet>

## Como isso funciona: dois terminais, um Claude

O claude-duet não cria um cérebro paralelo ao lado do Claude Code. Ele envolve o Claude Code que já existe na sua máquina, rodando em modo sem interface, a chamada headless mode. Por isso o histórico é o mesmo de antes, durante e depois da dupla: a conversa continua gravada onde sempre esteve, e você pode entrar nela com o parceiro e sair dela sozinho depois. Toda a lógica de retomada do tutorial vem desse detalhe.

O desenho tem três peças. O host roda o Claude Code na própria máquina e é dono da sessão, do contexto e dos limites. O convidado conecta um terminal diretamente ao host, por canal de dados WebRTC, com o atravessamento de NAT feito pelos dois lados e sem nenhum servidor no caminho do tráfego. Entre eles, o claude-duet cifra com NaCl secretbox e deriva a chave por scrypt. O Claude fica do lado do host, usando a chave de API do host.

Na prática, cada tecla que você digita tem um de três destinos. Texto puro é conversa entre as duas pessoas, e o Claude não lê nada desse trecho. Uma linha começada por arroba vai para o Claude, e a resposta aparece em streaming nos dois terminais. Uma linha começada por barra é comando da própria sessão, como estado, ajuda ou expulsão do convidado. Saber separar esses três destinos é o que controla custo e privacidade ao mesmo tempo.

```
┌──────────────────┐  WebRTC P2P (default)  ┌──────────────────┐
│   You (host)     │◄══════════════════════►│   Partner        │
│   Claude Code    │    E2E encrypted       │   Terminal       │
│   (headless)     │    NAT hole-punching   │   Client         │
└──────────────────┘                        └──────────────────┘
```

Fonte: <https://github.com/EliranG/claude-duet>

## Quando a dupla vale a pena

A dupla faz sentido quando duas pessoas precisam decidir juntas sobre o mesmo contexto, e não quando alguém só precisa mostrar a própria tela. Os casos abaixo são os que o repositório oficial descreve como uso típico.

- Revisar um pull request com contexto: Os dois percorrem o PR enquanto o Claude explica as mudanças em tempo real, e cada comentário já cai no histórico compartilhado.
- Mostrar o Claude Code rodando para quem decide orçamento: em vez de uma demonstração de uma hora de tela compartilhada, você manda o comando de entrada e a pessoa vê ao vivo, do terminal dela.
- Programar em par entre escritórios ou cidades diferentes: um Claude, dois ao volante, cada um no próprio terminal.
- Receber gente nova no time: A pessoa acompanha e participa enquanto o Claude monta um serviço novo, e aprende a base de código durante o processo.
- Trocar ideia no meio de uma sessão longa: Chamar alguém por cinco minutos, pensar a abordagem junto e deixar a pessoa sair, sem perder o fio do trabalho.

Fonte: <https://github.com/EliranG/claude-duet>

## Antes de começar

O requisito declarado pelo repositório é Node.js 18 ou mais novo e a CLI do Claude Code instalada na máquina do host. O Quick Start do claude-duet assume que o Claude Code já está lá, então o trabalho prévio é ter essa base funcionando e o terminal aberto na pasta do projeto, onde você rodaria o claude normalmente.

Para instalar o Claude Code, o repositório oficial lista quatro caminhos recomendados e mantém o caminho por npm marcado como depreciado. No macOS e no Linux use o script de instalação por curl ou o pacote Homebrew; no Windows use o script de instalação em PowerShell ou o WinGet. Os comandos estão no bloco abaixo, na ordem em que aparecem na documentação.

Depois de instalar, entre na pasta do seu projeto e rode o claude uma vez, para confirmar que a CLI responde antes de subir a dupla. Vale também ter alguém disponível para aceitar o convite enquanto você configura, porque o convite só fecha a conexão com os dois lados presentes.

- Node.js 18 ou mais novo na máquina do host, requisito declarado pelo repositório do claude-duet.
- A CLI do Claude Code instalada e respondendo na pasta do projeto.
- Um terminal comum, fora de qualquer conversa ativa do Claude Code: a dupla nasce dele.
- Uma pessoa disponível para aceitar o convite e devolver o código de resposta.
- O pacote roda por npx, sem instalação global, e vem com licença MIT.

```
curl -fsSL https://claude.ai/install.sh | bash
brew install --cask claude-code
irm https://claude.ai/install.ps1 | iex
winget install Anthropic.ClaudeCode
npm install -g @anthropic-ai/claude-code
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo: abrir a dupla a partir do terminal

Os sete primeiros passos levam do terminal ocupado pelo Claude Code até a conexão direta estabelecida. Rode tudo no terminal comum do seu sistema, nunca dentro de uma conversa ativa. O bloco de comandos abaixo é o conjunto completo da interface de linha de comando, copiado do repositório, para você consultar a flag exata antes de digitar.

1. Feche a sessão ativa do Claude Code digitando /exit na conversa ou pressionando Ctrl+C. Resultado esperado: a linha de comando do seu sistema volta ao prompt, limpa, sem o painel da conversa.
2. No prompt livre, rode npx claude-duet. Resultado esperado: o assistente interativo abre e pergunta se você quer host, join ou configuração, sem precisar decorar nenhuma flag nessa hora.
3. Escolha criar a sessão e suba o host com nome: npx claude-duet host --name Alice. Resultado esperado: o terminal imprime o convite com o código de oferta, pronto para copiar. O nome é o que vai aparecer do outro lado; sem ele, duas pessoas digitam no mesmo histórico e ninguém sabe quem escreveu o quê.
4. Se o trabalho já estava andado, suba a dupla com npx claude-duet host --continue em vez de criar do zero. Resultado esperado: a sessão abre com o histórico mais recente do Claude Code carregado para os dois.
5. Envie a linha completa do convite pelo canal que vocês já usam, Slack ou Discord, sem recortar pedaço. Quem entra roda npx claude-duet join <offer-code> --password abc123 no terminal dele. Resultado esperado: o terminal do convidado devolve um código de resposta para ser enviado ao host.
6. Cole o código de resposta no terminal do host e pressione Enter. Resultado esperado: os dois terminais mostram a mesma sessão aberta, ligados por WebRTC sem servidor no meio.
7. Confira a conexão com /status. Resultado esperado: a linha de estado lista os dois nomes conectados e o tempo decorrido da dupla.

```
npx claude-duet                          # Interactive wizard
npx claude-duet host                     # Start a session (P2P default)
npx claude-duet host --continue          # Resume your most recent Claude Code session
npx claude-duet host --resume <id>       # Resume a specific session
npx claude-duet host --no-approval       # Trust mode — skip prompt review
npx claude-duet host --tunnel cloudflare # Remote access via Cloudflare tunnel
npx claude-duet join <offer-code> --password <pw>           # P2P join
npx claude-duet join <session-code> --password <pw> --url <url>  # WebSocket join
```

Fonte: <https://github.com/EliranG/claude-duet>

## Passo a passo: dirigir a conversa com o parceiro

Conectados, os dois terminais viram uma linha de prompt compartilhada, e o controle sobre o que chega até a IA passa a ser seu. A regra que sustenta tudo é simples: texto puro é conversa entre vocês; a arroba é o pedido que vai para a IA. O bloco abaixo tem os comandos da sessão, na ordem em que aparecem na documentação.

1. Digite uma frase sem arroba e pressione Enter. Resultado esperado: a mensagem aparece para as duas pessoas e nenhuma resposta do Claude vem atrás, porque o Claude não lê o chat privado.
2. Use o indicador de digitação que aparece na linha do prompt para saber que o outro lado está escrevendo, evitando que os dois escrevam a mesma coisa no mesmo segundo.
3. Digite @ na linha do prompt: A sugestão fantasma oferece o resto do comando e o Tab aceita a sugestão e devolve o nome completo.
4. Mande o pedido com @claude <prompt>. Resultado esperado: os dois terminais mostram a resposta do Claude chegando em streaming, no mesmo instante.
5. Digite /h e pressione Tab. Resultado esperado: a abreviação vira /help e a lista de comandos aparece na tela; o mesmo vale para /s, que vira /status.
6. Rode /status antes de entregar trabalho de verdade. Resultado esperado: a linha de estado mostra quem está dentro e há quanto tempo a sessão está de pé, porque muita gente acha que está conectada depois que caiu fora.
7. Confira se a revisão continua sendo sua: Se aparecer um pedido de aprovação antes de o Claude responder, a revisão está ligada. Se a resposta vier direto, o modo de confiança entrou em ação.
8. Use os três controles de host quando precisar: /trust libera os prompts do convidado sem passar por você, /approval volta a revisar cada pedido e /kick desconecta o convidado na mesma hora.
9. Quando o trabalho acabar, saia da sessão com /leave.

```
/help
/status
/clear
/leave
/trust
/approval
/kick
```

Fonte: <https://github.com/EliranG/claude-duet>

## Retomar a conversa certa, e não a mais recente

A flag --continue pega a conversa mais recente, o que resolve a maioria dos casos. Quando a semana tem três frentes abertas, porém, a conversa mais nova nem sempre é a que o convidado precisa ver, e existe a retomada cirúrgica por identificador.

Antes de apontar uma conversa, veja as opções na tela: o Claude Code lista as sessões salvas quando você chama claude --resume sem argumento. O identificador dessa lista é o nome do arquivo de transcrição da conversa, gravado na pasta do projeto dentro do seu perfil, no caminho ~/.claude/projects/<projeto>/<session-id>.jsonl. Copie esse identificador e cole na flag de retomada do host.

Isso economiza reunião: Reconstruir contexto em voz alta toma tempo da dupla, e colar um identificador leva segundos. A dupla nasce dentro daquele assunto, e não na conversa mais nova. Antes de subir o host, confira a lista: apontar um identificador de outra frente é um tropeço comum, e o convidado não tem como saber que a sessão abriu no projeto errado.

```
claude --resume
npx claude-duet host --resume <id>
~/.claude/projects/<projeto>/<session-id>.jsonl
```

Fonte: <https://code.claude.com/docs/en/sessions>

## Passo a passo: configuração, túnel e volta ao modo solo

Os três passos finais tiram a dupla do modo artesanal: eles gravam o comportamento, abrem caminho quando a rede trava e devolvem o contexto para você depois do expediente a dois.

1. Consulte primeiro o que já está valendo, rodando claude-duet no terminal com o comando de configuração sem ajuste. Resultado esperado: o terminal devolve nome, modo de aprovação e modo de permissão atuais.
2. Grave a escolha recorrente em vez de repetir flags toda semana, por exemplo com claude-duet config set approvalMode false. Resultado esperado: a partir da próxima sessão o comportamento se repete sozinho, e o terminal mostra o ajuste aplicado.
3. Se a rede corporativa travar o aperto de mão direto, suba o host com npx claude-duet host --tunnel cloudflare. Resultado esperado: o convite passa a apontar para um endereço de entrada em vez da sua máquina, o tráfego continua cifrado e a dupla funciona.
4. Quando o convidado sair, encerre a sessão e reabra a conversa em modo solo com claude --continue. Resultado esperado: a mesma conversa volta para você, com o que foi decidido antes, o que a dupla produziu e o que ficou pendurado.

```
claude-duet config
npx claude-duet host --tunnel cloudflare
claude --continue
```

Fonte: <https://github.com/EliranG/claude-duet>

## Configuração: a escolha que fica e a ordem que manda

A configuração do claude-duet guarda três coisas: o nome que aparece para quem entra, o modo de aprovação e o modo de permissão. Ela existe para você parar de repetir flags a cada sessão e para que o comportamento combinado com o time seja o comportamento padrão da sua máquina.

O modo de permissão interativo faz cada uso de ferramenta pedir confirmação, o que combina com uma sessão em que outra pessoa digita no seu ambiente. Já o ajuste de aprovação é o que decide se cada prompt do convidado passa por você antes de rodar na sua máquina.

Existe uma regra de precedência que pega muita gente: o ajuste gravado no projeto, no arquivo .claude-duet.json, vence o ajuste do usuário, e a flag digitada na linha de comando vence todo o resto. Guarde essa ordem porque ela explica quando algo parece ter mudado sozinho. Antes de mexer, leia a configuração atual; depois de mexer, leia de novo e confira qual camada gravou o valor.

```
claude-duet config set approvalMode false
claude-duet config set permissionMode interactive
claude-duet config
```

Fonte: <https://github.com/EliranG/claude-duet>

## Modos de conexão: escolha pelo contexto da rede

O modo padrão resolve a maioria dos casos e é o mais simples de explicar para o jurídico: a conexão nasce entre as duas máquinas, por WebRTC, com atravessamento de NAT feito pelos dois lados e sem relé de terceiros no caminho dos dados. Quando a rede é aberta, comece por ele.

Rede corporativa fechada pode travar o aperto de mão direto. Nesse cenário, o túnel em nuvem é o caminho recomendado para acesso remoto sem servidor próprio: ele abre um endereço público, mantém o tráfego cifrado e faz o convite apontar para esse endereço de entrada. Se vocês estão no mesmo Wi-Fi ou na mesma VPN, o túnel local é a alternativa mais simples. E para quem já tem acesso SSH ao servidor, existe a ponte pela porta 3000, sem túnel externo.

Cada modo muda o endereço que você compartilha, então escolha pelo contexto da rede antes de mandar o convite, e não depois que a conexão falhou. Os comandos abaixo estão na ordem da documentação, do P2P ao Cloudflare.

- P2P, modo padrão: Serve para qualquer rede, com conexão WebRTC direta entre as duas máquinas.
- LAN: Fallback para quando vocês estão no mesmo Wi-Fi ou na mesma VPN.
- SSH Tunnel: Para acesso remoto seguro quando você já tem acesso SSH ao servidor, pela porta 3000.
- Cloudflare: Para acesso remoto sem servidor próprio, com endereço público de entrada e tráfego cifrado.

```
npx claude-duet host
npx claude-duet host --tunnel localtunnel
ssh -L 3000:localhost:3000 host
npx claude-duet host --tunnel cloudflare
```

Fonte: <https://github.com/EliranG/claude-duet>

## Segurança: o que é cifrado e quem manda na sessão

A criptografia de ponta a ponta usa NaCl secretbox, com a chave derivada por scrypt. O detalhe que importa para quem trabalha em rede corporativa é que o tráfego não passa por um relé de terceiros: ninguém externo lê o diálogo, porque não há servidor no caminho dos dados no modo P2P.

O convite com senha é a chave de entrada da sessão, e é por isso que os dois pedaços viajam juntos. Mande a linha completa pelo canal que vocês já usam; sem o bloco inteiro, com código de oferta e senha, a entrada não acontece.

O ponto mais sensível é o que a dupla entrega ao parceiro: a capacidade de rodar prompts na sua máquina por meio do Claude Code. Trate isso como entregar um terminal a alguém, porque é literalmente isso. Não compartilhe sessão com quem você não compartilharia sua senha. A revisão de prompts vem ligada por padrão justamente para você ver o formato dos pedidos antes de liberar qualquer coisa, e os controles de host são o seu limite real, já que o Claude roda na sua máquina, com a sua chave.

- Criptografia de ponta a ponta com NaCl secretbox e derivação de chave por scrypt.
- P2P direto por canal de dados WebRTC, sem servidor nem relé no caminho dos dados, no modo padrão.
- Modo de aprovação ligado por padrão: O host revisa cada prompt do convidado antes de ele rodar.
- Host controla a sessão: O Claude roda na máquina do host, com a chave de API do host.
- Convite com senha é a chave de entrada da sessão; sem a linha completa, ninguém entra.
- O projeto orienta uso responsável, em conformidade com a Política de Uso da Anthropic e com os termos da sua própria chave de API.

Fonte: <https://github.com/EliranG/claude-duet>

## Exemplo completo: uma revisão de código a dois

Imagine que você está revisando um pull request e quer uma segunda opinião sem abrir uma chamada de vídeo. Você sai do Claude Code com /exit, sobe a dupla com npx claude-duet host --name Alice e recebe no terminal o convite com o código de oferta. Manda a linha inteira para o colega no Slack, e ele roda o join no terminal dele e te devolve o código de resposta. Você cola, aperta Enter e os dois terminais mostram a mesma sessão aberta.

A partir daí a conversa tem dois canais. O colega escreve uma pergunta sobre a abordagem, você responde, e nada disso entra no contexto do Claude: o histórico da sua máquina continua limpo e o plano não é consumido. Quando vocês chegam ao ponto que precisa da IA, uma linha com @claude manda o pedido, e a resposta chega em streaming nos dois lados ao mesmo tempo.

Como a revisão está ligada, o pedido que veio do convidado aparece para você antes de rodar, e o Claude só responde depois do seu aval. A sessão dura quinze minutos: você roda /status para confirmar que os dois nomes estão lá e quanto tempo se passou, usa /kick se alguém entrou por engano, e encerra com /leave. Depois, claude --continue devolve a mesma conversa para você seguir sozinho, com tudo o que a dupla decidiu no meio.

Fonte: <https://github.com/EliranG/claude-duet>

## Prompt pronto para chamar o Claude na dupla

Na dupla, o prompt é qualquer linha começada por @claude. O prefixo é o que muda o destinatário: sem ele, a frase fica entre vocês dois; com ele, vira pedido para a IA e a resposta aparece nos dois terminais. Como o convidado também vai ler o pedido antes de a resposta chegar, vale escrever o escopo de forma explícita, com arquivo e objetivo no mesmo pedido.

Depois de preencher os colchetes, a linha fica exatamente assim, no formato do exemplo do repositório. Se o pedido vier ambíguo, o convidado percebe antes de gastar tokens, que é justamente a vantagem de revisar junto antes de chamar a IA.

- Escreva o arquivo ou o trecho em <arquivo ou trecho>, sem deixar o alvo subentendido.
- Descreva a ação esperada em <o que fazer>, uma instrução por pedido.
- Confirme que a linha começa por @claude, porque sem o prefixo a frase cai no chat privado e o Claude não vê nada.

```
@claude <prompt>
@claude look at src/auth.ts and fix the bug
```

Fonte: <https://github.com/EliranG/claude-duet>

## Teste de pronto: os três sinais

Antes de entregar trabalho de verdade para a dupla, faça o teste dos três sinais. Ele já começa pela pegadinha mais comum: se o host foi aberto dentro de uma conversa ativa do Claude Code, saia com o comando de sair da própria sessão e suba a dupla de novo, do terminal normal. Se a dupla conectar daí, você desarmou o erro que derruba a maioria das tentativas.

- [ ] Rode /status e confira se a linha de estado lista os dois nomes conectados, com o tempo decorrido da sessão.
- [ ] Envie uma linha de texto puro e confira que ela aparece para o convidado e não gera nenhuma resposta do Claude: a IA não lê a conversa de vocês, e isso é proposital.
- [ ] Envie um pedido começado por @claude e confira que a resposta chega em streaming nos dois terminais ao mesmo tempo.
- [ ] Se aparecer um pedido de aprovação antes da resposta, a revisão continua sendo sua e o modo de aprovação está ativo.
- [ ] Confira o indicador de digitação: Peça ao convidado para escrever e veja o aviso aparecer na sua linha de prompt.

```
/status
```

Fonte: <https://github.com/EliranG/claude-duet>

## Erros comuns e cuidados

O tropeço clássico de quem começa é rodar o host de dentro de uma conversa ativa. A arquitetura explica o motivo: o dueto abraça o Claude Code por fora, em modo sem interface, e precisa do prompt livre do seu terminal para funcionar. Feche a conversa antes, com /exit ou Ctrl+C, e só então chame o pacote.

O segundo erro é tratar o convite como um link qualquer. Mande a linha completa, com código de oferta e senha: a entrada espera o bloco inteiro, e recortar pedaço faz a conexão não acontecer do outro lado.

O terceiro é esquecer que o parceiro digita na sua máquina. A revisão vem ligada por padrão; se você ativar o modo de confiança sem nunca ter revisado um pedido do convidado, está pulando a etapa que protege a sua máquina e a sua chave. Confiança só depois de ver vários pedidos aprovados, sem pressa, e a porta precisa poder ser fechada com /approval e com /kick.

Um quarto ponto é a configuração que muda sozinha na aparência. O ajuste gravado no projeto vence o ajuste do usuário, e a flag digitada na linha de comando vence todo o resto. Quando algo parecer ter mudado sem que você mexesse, confira nessa ordem. E o texto puro consome zero do seu plano de IA, enquanto cada linha com @claude consome a sua chave e empurra o histórico compartilhado: discutir detalhes internos no chat privado deixa o histórico limpo.

- Host rodando dentro da conversa ativa do Claude Code: saia com /exit ou Ctrl+C e suba de novo, do terminal normal.
- Convite sem a senha ou sem o código completo: mande a linha inteira que apareceu no seu terminal.
- Modo de confiança ativado sem revisão prévia dos pedidos do convidado.
- Identificador errado no --resume: Confira a lista de sessões do claude --resume antes de subir o host.
- Retomar sempre a conversa mais recente quando o convidado precisa de outra frente de trabalho.
- Testar a retomada com conversa de exemplo: O ganho do contexto só aparece em conversa real.
- Rede corporativa fechada barrando o aperto de mão P2P: troque para o túnel em nuvem ou a ponte SSH.
- Gasto de plano: Cada pedido com @claude consome a sua chave, e a sessão roda com a sua API.
- Antes de confiar, confira se a sessão é com alguém com quem você dividiria a sua senha.

Fonte: <https://github.com/EliranG/claude-duet>

## Glossário

- Host: Quem sobe a sessão e é dono da máquina, do contexto e dos limites; o Claude roda nele, com a chave de API dele.
- Convidado (partner): Quem entra na sessão pelo comando de entrada e digita no mesmo histórico, a partir do próprio terminal.
- Headless mode: Modo sem interface do Claude Code, em que a CLI roda sem abrir o painel de conversa; é assim que o dueto envolve o Claude Code por fora.
- WebRTC: Protocolo que liga dois terminais diretamente, com o atravessamento de NAT feito pelos dois lados, sem servidor no caminho dos dados.
- E2E (criptografia de ponta a ponta): Aqui, NaCl secretbox com a chave derivada por scrypt, de modo que só os dois terminais leem o tráfego.
- NAT hole-punching: Técnica em que as duas máquinas abrem juntas o caminho através do roteador, dispensando um servidor intermediário.
- Código de oferta (offer-code): O bloco de convite que o host recebe no terminal e envia ao convidado, junto com a senha.
- Código de resposta (answer code): O código que o convidado devolve; colá-lo no terminal do host fecha a conexão.
- Modo de aprovação: A revisão de cada prompt do convidado pelo host antes da execução; vem ligada por padrão.
- Modo de confiança: O ajuste que libera os prompts do convidado sem revisão, pela flag --no-approval ou pelo /trust na sessão.
- Modo de permissão interativo: Ajuste que faz cada uso de ferramenta pedir confirmação.
- Sugestão fantasma (ghost text): O texto que aparece completando o comando enquanto você digita, aceito com a tecla Tab.
- Indicador de digitação: O aviso na linha do prompt de que o outro lado está escrevendo.
- Túnel (tunnel): Caminho de acesso remoto que faz o convite apontar para um endereço de entrada em vez da sua máquina.
- Ofuscamento (obfuscation): Troca de um número exato, como a senha do convite, por um valor de exemplo que não revela o valor real.

Fonte: <https://github.com/EliranG/claude-duet>

## Plano de 7 dias

A semana reparte os mesmos passos da apostila, começando pela dupla sozinha e terminando com o controle nas mãos. Nada aqui acrescenta etapa nova: são os passos de antes, na ordem em que fazem sentido praticar.

- Dia 1: Saia do Claude Code com /exit, rode npx claude-duet e percorra o assistente interativo até a pergunta do nome, sem subir sessão ainda.
- Dia 2: Suba o host com npx claude-duet host --name Alice, leia o convite com o código de oferta e guarde o bloco inteiro.
- Dia 3: Envie o convite para uma pessoa de confiança, receba o código de resposta, cole no seu terminal e pressione Enter para fechar a conexão.
- Dia 4: Rode o teste dos três sinais: /status com os dois nomes, uma linha de texto puro sem resposta da IA e um pedido com @claude chegando em streaming nos dois lados.
- Dia 5: Treine os controles de host, /trust, /approval e /kick, e confira o comportamento do modo de aprovação em cada estado.
- Dia 6: Leia a configuração atual com claude-duet config, grave nome e modo de aprovação e teste a retomada com npx claude-duet host --resume <id>, depois de listar as sessões com claude --resume.
- Dia 7: Encerre com /leave, reabra a conversa solo com claude --continue e faça uma dupla de quinze minutos numa revisão de código que você já faria sozinho.

Fonte: <https://github.com/EliranG/claude-duet>

## Para onde ir depois

O próximo passo concreto é escolher uma revisão de código que você já faria sozinho, convidar uma pessoa de confiança por quinze minutos e observar o que muda. A partir dessa primeira dupla você decide rápido se vale abrir mais sessões ou manter a dupla como exceção. Comece com a revisão de prompts ligada e observe o formato dos pedidos que chegam antes de pensar em qualquer liberação.

Se quiser entender o comportamento da ferramenta por fora, o repositório oficial tem a documentação de uso, o FAQ sobre segurança, acesso remoto e permissões, e o código que roda os 150 testes do projeto. O bloco abaixo é o caminho de desenvolvimento descrito no repositório, para quem quer buildar e testar localmente.

- Reler o README oficial do claude-duet para conferir comandos, modos de conexão e a seção de segurança.
- Consultar o FAQ do repositório em docs/faq.md para as dúvidas de segurança, acesso remoto e permissões.
- Comparar a configuração gravada no projeto, em .claude-duet.json, com a do usuário, para entender qual camada está valendo.
- Conferir a documentação oficial do Claude Code sobre sessões antes de usar --continue e --resume com frequência.
- Praticar o modo de permissão interativo numa sessão curta, para sentir o ritmo das confirmações antes de uma revisão longa.
- Ler a Política de Uso da Anthropic e os termos da sua chave de API antes de abrir sessões com frequência.

```
git clone https://github.com/elirang/claude-duet.git
cd claude-duet
npm install
npm run build
npm test                # 150 tests across 20 files
```

Fonte: <https://github.com/EliranG/claude-duet>

## Além do vídeo

- Os comandos /clear e /leave, que a dupla tem além de /help, /status, /trust, /approval e /kick.
- A entrada por WebSocket, com npx claude-duet join <session-code> --password <pw> --url <url>, para o caso em que o convite aponta para um endereço de entrada.
- O modo LAN com npx claude-duet host --tunnel localtunnel, indicado como fallback para quem está no mesmo Wi-Fi ou na mesma VPN.
- A flag --no-approval, que já sobe o host em modo de confiança, pulando a revisão dos prompts.
- O ajuste claude-duet config set permissionMode interactive, que faz cada uso de ferramenta pedir confirmação.
- O arquivo .claude-duet.json como lugar onde o ajuste do projeto é gravado e passa a vencer o ajuste do usuário.
- A instalação do Claude Code por script, Homebrew, PowerShell ou WinGet, e o aviso de que o caminho por npm está marcado como depreciado.
- O fluxo de construção a partir do código-fonte, com git clone, npm install, npm run build e npm test.
- O FAQ do repositório, em docs/faq.md, sobre segurança, acesso remoto e permissões.
- A nota de uso responsável, que remete à Política de Uso da Anthropic e aos termos da própria chave de API.
- O pacote publicado no npm em www.npmjs.com/package/claude-duet, citado como fonte dos requisitos.
- A descrição de programa de pareamento entre cidades diferentes, com um Claude e duas pessoas ao volante, cada uma no próprio terminal.
