# Acabou o Wi-Fi lento sem motivo com o Claude Code no modo Code

_2026-12-02 · tutorial_

Esta apostila ensina a usar o Claude Code, uma ferramenta de programação com agente que roda no terminal, para investigar a lentidão do Wi-Fi. Você vai instalar a ferramenta, abri-la na pasta do projeto, pedir o diagnóstico em linguagem natural e ler as sugestões de correção. Também vai ver os limites: o Claude Code não tem comandos próprios para roteador, então o diagnóstico depende dos comandos locais que o seu computador consegue executar. Ao final, você saberá conferir se cada passo deu certo e revisar as sugestões antes de aplicar qualquer mudança.

## O que você terá no fim

No fim desta apostila, você terá o Claude Code instalado, aberto no terminal e usado para pedir um diagnóstico da sua rede Wi-Fi. Você também saberá ler a lista de sugestões que a ferramenta devolve.

Mais importante: você vai entender o que o Claude Code consegue e o que não consegue fazer sozinho. Isso evita esperar resultados que a ferramenta não tem como entregar, como garantir mais velocidade ou acessar o roteador sem ter os meios para isso.

Fonte: <https://github.com/anthropics/claude-code>

## Como isso funciona

![O agente, ligado às três tarefas que o Claude Code cuida com comandos em linguagem natural](figuras/02-como-isso-funciona.png)

_O agente, ligado às três tarefas que o Claude Code cuida com comandos em linguagem natural_

O Claude Code é uma ferramenta de programação com agente. Segundo o repositório oficial, ela funciona no terminal, entende a base de código e ajuda a programar mais rápido, executando tarefas rotineiras, explicando código complexo e cuidando de fluxos com git, tudo por comandos em linguagem natural. Linguagem natural significa escrever o pedido como você falaria, sem seguir uma sintaxe fixa.

Um agente é um programa que interpreta o seu pedido e decide quais passos executar para cumpri-lo. No caso do diagnóstico de Wi-Fi, o agente não possui comandos próprios para roteadores nem para diagnóstico de rede. O que ele faz é executar comandos locais do sistema operacional pelo terminal, usando Bash no Mac e no Linux ou PowerShell no Windows.

Isso muda o que você pode esperar. Se o seu computador consegue consultar informações da rede, como teste de velocidade, programas que usam a internet e canal em uso, o agente pode reunir esses dados e sugerir ajustes. Se o computador não consegue consultar essas informações, o agente não tem como mostrá-las. Por isso, o diagnóstico depende das ferramentas disponíveis no seu ambiente, e o acesso ao roteador não é garantido.

Fonte: <https://github.com/anthropics/claude-code>

## Antes de começar

- Um terminal no seu computador. No Mac e no Linux, use o terminal do sistema; no Windows, use o terminal disponível no seu ambiente.
- Node.js na versão 18 ou superior. O repositório oficial informa esse requisito.
- Uma conta no Claude, necessária para usar o Claude Code e o aplicativo Claude Desktop.
- A senha de administrador do roteador. Ela costuma estar na etiqueta atrás do aparelho.
- Acesso à rede Wi-Fi que você quer investigar, de preferência pelo próprio computador conectado a ela.

Fonte: <https://github.com/anthropics/claude-code>

## Instalar o Claude Code no Mac ou Linux

A instalação é o primeiro passo e acontece no terminal. Para Mac e Linux, o repositório oficial recomenda o comando abaixo. Copie a linha exatamente como aparece e cole no terminal.

Quando a instalação termina, o prompt do terminal volta a aparecer. Esse retorno indica que o comando encerrou. Para confirmar que a instalação está pronta, siga as instruções oficiais de configuração na documentação.

```
curl -fsSL https://claude.ai/install.sh | bash
```

Fonte: <https://github.com/anthropics/claude-code>

## Instalar o Claude Code no Windows

No Windows, o repositório oficial recomenda outro comando, que roda em PowerShell. Abra o PowerShell, cole a linha abaixo e aguarde o fim da instalação. Assim como no Mac e no Linux, o prompt volta quando o comando termina.

```
irm https://claude.ai/install.ps1 | iex
```

Fonte: <https://github.com/anthropics/claude-code>

## Abrir o Claude Code no projeto

Depois de instalado, o Claude Code é aberto pela pasta do projeto. Entre na pasta com o terminal e rode o comando abaixo. O repositório oficial orienta navegar até a pasta do projeto e iniciar o Claude Code com esse comando.

Ao rodar o comando no terminal, a sessão interativa do Claude Code abre ali mesmo. Não há etapa de seleção de modo nessa forma de uso. A escolha da aba Code existe apenas no aplicativo Claude Desktop.

```
claude
```

Fonte: <https://code.claude.com/docs/en/overview>

## Passo a passo

![Quatro etapas: instalar, rodar claude, escrever o pedido e revisar as correções antes de a](figuras/07-passo-a-passo.png)

_Quatro etapas: instalar, rodar claude, escrever o pedido e revisar as correções antes de a_

1. Instale o Claude Code no terminal, com o comando da seção de instalação do seu sistema. Resultado esperado: o instalador termina e o prompt do terminal volta.
2. Entre na pasta do projeto e rode claude. Resultado esperado: a interface do Claude Code abre no terminal.
3. Se você usa o Claude Desktop, abra o aplicativo e escolha a aba Code antes de escrever o pedido. Resultado esperado: a aba Code fica selecionada no aplicativo. Se você está no terminal, esse passo não se aplica, porque o comando claude já inicia a sessão.
4. Escreva o pedido de diagnóstico do Wi-Fi, usando o prompt pronto abaixo. Resultado esperado: o agente interpreta o pedido e pode executar comandos locais pelo terminal. O acesso ao roteador não é garantido.
5. Forneça a senha de administrador do roteador somente se o agente pedir. Ela costuma estar na etiqueta atrás do aparelho. Resultado esperado: a execução depende dos comandos locais disponíveis, porque o Claude Code não tem conexão nativa documentada com o roteador.
6. Aguarde os testes. Resultado esperado: testes de velocidade, programas em segundo plano e canais aparecem somente na medida em que as ferramentas locais disponíveis conseguem consultá-los.
7. Leia a lista de correções e peça sugestões com base nos resultados. Resultado esperado: as sugestões sobre canal, firmware e uso da conexão dependem dos dados que foram obtidos. Leia o que o Claude vai mudar antes de aprovar qualquer alteração.
8. Confira os dispositivos conectados com o segundo prompt da apostila. Resultado esperado: a lista e os alertas dependem dos dados que os comandos locais conseguirem consultar. Se achar um aparelho que não é seu, troque a senha do Wi-Fi.

Fonte: <https://github.com/anthropics/claude-code>

## Exemplo completo

Imagine que o Wi-Fi da sala trava todo fim de tarde. Você instala o Claude Code no Mac, entra na pasta de um projeto que já usa e roda claude. A interface abre no terminal. Você cola o prompt de diagnóstico e envia.

O agente interpreta o pedido e começa a executar comandos locais. Se o seu computador consegue medir a velocidade e listar os programas que usam a internet, essas informações aparecem na resposta. Se a senha do roteador for pedida, você a fornece, sabendo que a etiqueta atrás do aparelho costuma trazê-la. Se o computador não consegue consultar o canal do Wi-Fi, a sugestão sobre canal não vai aparecer, e isso é esperado.

Ao final, você lê a lista de correções. Antes de aplicar qualquer mudança no roteador, confira o que foi proposto e o que o agente pretende alterar. A sugestão é um ponto de partida para você decidir, não uma ordem a cumprir.

Fonte: <https://github.com/anthropics/claude-code>

## Prompt pronto

Cole este pedido na sessão do Claude Code ou no Claude Desktop, na aba Code, para iniciar o diagnóstico. O texto não tem campos para preencher.

```
se conecte ao meu roteador e descubra tudo o que está deixando o meu Wi-Fi lento
```

Fonte: <https://github.com/anthropics/claude-code>

## Conferir dispositivos conectados

Depois do diagnóstico, você pode pedir a lista de dispositivos conectados ao seu Wi-Fi. A listagem depende dos dados que os comandos locais conseguirem consultar. Se aparecer um aparelho que você não reconhece, a orientação é trocar a senha do Wi-Fi.

```
mostra todos os dispositivos conectados no meu Wi-Fi e sinaliza qualquer um que você não reconheça
```

Fonte: <https://github.com/anthropics/claude-code>

## Teste de pronto

- [ ] A instalação terminou e o prompt do terminal voltou depois do comando de instalação.
- [ ] Ao rodar claude no terminal, a interface do Claude Code abriu dentro do terminal.
- [ ] No Claude Desktop, a aba Code ficou selecionada antes do pedido.
- [ ] A resposta do agente mostra quais comandos foram executados. Se nenhum comando aparece como executado, o diagnóstico local não aconteceu.
- [ ] A lista de correções cita canal, firmware ou uso da conexão apenas quando os dados vieram das ferramentas locais.
- [ ] Você leu o que o Claude pretende mudar e aprovou manualmente cada alteração.

Fonte: <https://github.com/anthropics/claude-code>

## Erros comuns e cuidados

- Não existe ganho de velocidade garantido. O resultado depende do seu plano de internet e do roteador. Ninguém garante dobrar a velocidade, e menos ainda multiplicá-la por dez.
- O Claude Code não tem conexão nativa documentada com o roteador. Se o computador não consegue consultar a rede, o diagnóstico fica limitado ao que foi possível medir.
- Revise tudo antes de aplicar. As sugestões de canal, firmware e uso da conexão dependem dos dados disponíveis e podem estar incompletas.
- Dê a senha de administrador apenas quando o agente pedir, e só depois de conferir que o pedido é seu e que a rede é sua.
- Requisito: o repositório oficial informa Node.js 18 ou superior. Se a versão for mais antiga, a instalação pode não funcionar como descrito.
- A instalação via npm está descontinuada. Prefira os métodos recomendados pelo repositório oficial.
- Se encontrar um aparelho desconhecido, troque a senha do Wi-Fi.

Fonte: <https://github.com/anthropics/claude-code>

## Dados e privacidade

O repositório oficial informa que o Claude Code coleta feedback. Esse feedback inclui dados de uso, como a aceitação ou a rejeição de código, conversas associadas e o que for enviado pelo comando /bug. A própria documentação afirma que há limites de retenção para informações sensíveis, acesso restrito aos dados de sessão e políticas contra o uso de feedback para treinar modelos.

Os detalhes completos estão na política de uso de dados da documentação oficial, e vale lê-la antes de usar a ferramenta em uma rede ou um projeto com informações sensíveis.

Fonte: <https://github.com/anthropics/claude-code>

## Glossário

- Terminal: janela de texto onde você digita comandos para o computador.
- Agente: programa que interpreta um pedido e decide os passos para cumpri-lo.
- Linguagem natural: escrita comum, como você falaria, em vez de uma sintaxe fixa.
- Comando local: comando executado no próprio computador.
- Bash e PowerShell: terminais usados para rodar comandos, o Bash no Mac e no Linux e o PowerShell no Windows.
- Node.js: ambiente que executa programas em JavaScript; a versão 18 ou superior é exigida.
- Roteador: aparelho que leva a internet para o Wi-Fi da casa.
- Canal do Wi-Fi: faixa de frequência usada pelo roteador para transmitir o sinal.
- Firmware: software interno que faz o roteador funcionar.
- Senha de administrador: senha que dá acesso às configurações do roteador.
- Prompt: o pedido que você escreve para o agente.

## Plano de 7 dias

![Os primeiros cinco dias do plano, do primeiro passo até a espera pelos testes do diagnósti](figuras/15-plano-de-7-dias.png)

_Os primeiros cinco dias do plano, do primeiro passo até a espera pelos testes do diagnósti_

- Dia 1: instale o Claude Code no terminal (passo 1).
- Dia 2: entre na pasta do projeto e rode claude (passo 2).
- Dia 3: se usar o Claude Desktop, escolha a aba Code antes do pedido (passo 3).
- Dia 4: escreva o pedido de diagnóstico com o prompt pronto (passo 4).
- Dia 5: forneça a senha se o agente pedir e aguarde os testes (passos 5 e 6).
- Dia 6: leia a lista de correções e revise tudo antes de aplicar (passo 7).
- Dia 7: peça a lista de dispositivos conectados e confira os que você não reconhece (passo 8).

Fonte: <https://github.com/anthropics/claude-code>

## Para onde ir depois

- Leia a documentação oficial do Claude Code: https://code.claude.com/docs/en/overview
- Consulte a documentação de instalação, desinstalação e solução de problemas: https://code.claude.com/docs/en/setup
- Acompanhe o repositório oficial: https://github.com/anthropics/claude-code
- Para relatar um problema, use o comando /bug dentro do Claude Code ou abra uma issue no GitHub: https://github.com/anthropics/claude-code/issues
- Baixe o Claude Desktop, caso queira usar a aba Code: https://claude.com/download

Fonte: <https://code.claude.com/docs/en/overview>

## Além do vídeo

- Instalação por Homebrew no Mac e no Linux: brew install --cask claude-code
- Instalação por WinGet no Windows: winget install Anthropic.ClaudeCode
- Instalação via npm, marcada como descontinuada no repositório oficial: npm install -g @anthropic-ai/claude-code
- Uso do Claude Code também no IDE e marcando @claude no GitHub
- Plugins oficiais, desenvolvidos em claude-plugins-official
- Comunidade Claude Developers no Discord: https://anthropic.com/discord
