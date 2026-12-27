# Celular antigo sem root vira painel de CPU, GPU e RAM do PC

_2026-12-14 · tutorial_

Esta apostila ensina a transformar um celular Android antigo em painel de mesa para o seu computador, com CPU, GPU, RAM e sessões de IA abertas no PC. Você vai instalar o agente no Windows pelo comando oficial, ativar a depuração USB, instalar o app no celular, montar uma página no editor e parear o aparelho por Wi-Fi, sem cabo. No fim, saberá responder a um pedido de permissão de uma sessão de IA direto pelo celular. Cada passo traz o resultado esperado para você confirmar se deu certo e os erros mais comuns.

## O que você terá no fim

No fim desta apostila, você terá um celular Android funcionando como painel de um computador com Windows. O painel mostra o uso de CPU, GPU e memória, além das sessões de IA abertas no PC, e a conexão pode ser feita por cabo USB ou por Wi-Fi.

O app que faz isso se chama PhoneBox. Ele é um aplicativo em tela cheia no celular que conversa com um agente instalado no computador. O agente é quem faz as medições; o celular recebe as páginas prontas e apenas as mostra.

Fonte: <https://github.com/ersinkoc/phonebox>

## Como isso funciona

![O agente lê os dados da máquina, o celular recebe e desenha o painel na tela.](figuras/02-como-isso-funciona.png)

_O agente lê os dados da máquina, o celular recebe e desenha o painel na tela._

O PhoneBox tem duas partes. A primeira é o agente, um programa pequeno que roda no computador e lê os dados da máquina. A segunda é o aplicativo Android, que recebe esses dados e desenha o painel na tela do celular. O editor de páginas abre no navegador do computador e serve para escolher e arrastar os widgets que aparecem no aparelho.

Essa divisão tem um motivo prático. O computador é quem sabe o estado real da máquina, então é ele que faz a medição. O celular só precisa ler de relance. Por isso, o painel não depende de abrir abas nem de procurar gráficos: o dado já está na tela.

A conexão pode acontecer de dois jeitos. Pelo cabo USB, com depuração USB ativada, o agente enxerga o aparelho e consegue instalar o app nele. Pelo Wi-Fi, depois do pareamento por QR code, o celular se liga ao agente sem fio. A conexão por Wi-Fi vem desligada por padrão e precisa ser ligada nas configurações do agente.

Fonte: <https://github.com/ersinkoc/phonebox>

## Antes de começar

Você precisa de um computador com Windows 10 ou Windows 11 x64, ou com Windows 11 ARM64, e de um celular Android 5 ou mais novo. O Android 6 ou mais novo é o recomendado. Para ligar o celular por cabo, use um cabo de dados USB; cabo que só carrega a bateria não serve. Para a conexão sem fio, o Wi-Fi é suficiente. Os pacotes de liberação do agente já incluem o .NET, então você não precisa instalar o runtime separadamente.

O comando de instalação do agente no Windows é este. Cole-o numa janela comum do PowerShell, não numa janela de administrador.

No Linux ou no macOS, o comando é `curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash`, rodado com o seu próprio usuário. O exemplo deste guia segue o Windows.

```
irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex
```

Fonte: <https://github.com/ersinkoc/phonebox>

## Passo a passo

![Três primeiros passos: instalar o agente, ativar a depuração USB e conectar o cabo.](figuras/04-passo-a-passo.png)

_Três primeiros passos: instalar o agente, ativar a depuração USB e conectar o cabo._

1. Passo 1, instalar o agente no computador: cole o comando da seção anterior numa janela comum do PowerShell e pressione Enter. Resultado esperado: o instalador baixa a versão mais recente, confere a soma de verificação SHA-256 do pacote, oferece as dependências que faltarem e abre a página de configuração em http://127.0.0.1:8765 no navegador. No fim, ele pergunta se o agente deve iniciar junto com o login.
2. Passo 2, ativar a depuração USB no Android: abra Developer options e ative USB debugging. Conecte o celular ao computador com o cabo de dados e aceite o pedido de autorização que aparece na tela do celular. Resultado esperado: o computador reconhece o aparelho e passa a oferecê-lo na lista de dispositivos do agente.
3. Passo 3, instalar o app no celular pelo setup: na página de configuração, vá em Settings → General → Phone connection e use a opção Install the phone app. Ela aparece quando o aparelho ainda não tem o app. Resultado esperado: a instalação roda no aparelho e o PhoneBox aparece na lista de aplicativos do Android. Se a opção sumiu do menu, o app já está instalado.
4. Passo 4, montar a primeira página no editor: no navegador do computador, abra a aba Pages, escolha um modelo, como o template System, e arraste e redimensione os widgets na grade de 12 × 6. Clique em Save. Resultado esperado: a pré-visualização mostra a edição com dados ao vivo antes de salvar, e depois de salvar o layout aparece no celular.
5. Passo 5, parear o celular sem cabo: em Settings → General → Wi-Fi & Tailscale, ative a opção Let the phone connect without the USB cable, clique em Save e depois em Restart to apply, no topo da página. Em seguida, escolha Pair a phone over Wi-Fi. Resultado esperado: o agente mostra um QR code de pareamento. Leia o código com a câmera do celular e confirme o código de verificação que aparece igual nas duas telas. A reinicialização é obrigatória, porque sem ela o QR não aparece.
6. Passo 6, testar o pedido de permissão: ative os avisos de permissão para as sessões de IA que você usa (Codex, Claude Code, OpenCode, Cursor, Pi, Gentle Shell ou WorkBuddy). Abra uma sessão de IA no computador e peça uma ação que exija permissão. Resultado esperado: o celular mostra o pedido com os botões Allow e Deny. Ao tocar em Allow, o pedido fecha e a sessão segue no computador. No OpenCode também existe o botão Always allow.

Fonte: <https://github.com/ersinkoc/phonebox>

## Exemplo completo

Imagine que você tem um notebook com Windows e um celular Android que ficou na gaveta. Você instala o agente com o comando do PowerShell e vê a página de configuração abrir em http://127.0.0.1:8765. Como o SmartScreen do Windows avisa sobre o instalador, você lê o script antes de liberar o aviso, porque o agente ainda não tem assinatura digital na liberação.

Depois, você liga a depuração USB no celular, conecta o cabo de dados e aceita a autorização no aparelho. No agente, instala o app pela opção Install the phone app. Em seguida, na aba Pages, escolhe o template System, arrasta os widgets de CPU e memória para a grade e clica em Save. A página aparece no celular.

Por fim, você liga a conexão sem cabo, salva, reinicia o agente e pareia por QR code. Com o celular pareado, abre uma sessão de IA no computador e vê a sessão na lista do celular, com modelo, tempo e tokens. Quando a sessão pede permissão para rodar algo, você toca em Allow no celular, e o trabalho continua no PC.

Fonte: <https://github.com/ersinkoc/phonebox>

## Teste de pronto

- [ ] O agente abre em http://127.0.0.1:8765 no navegador e a página de configuração carrega.
- [ ] O computador reconhece o celular na lista de dispositivos depois de ligar a depuração USB e aceitar a autorização.
- [ ] O PhoneBox aparece na lista de aplicativos do Android depois da instalação pelo setup.
- [ ] A página salva no editor aparece no celular, e a pré-visualização mostra os dados ao vivo antes de salvar.
- [ ] Depois de reiniciar o agente, o QR code de pareamento aparece, e o código de verificação é igual nas duas telas.
- [ ] Uma sessão de IA aberta no computador aparece na lista do celular, e ao tocar nela você vê o modelo, o tempo e os tokens.
- [ ] Um pedido de permissão aparece no celular com Allow e Deny, e ao tocar em Allow a sessão continua no PC.

Fonte: <https://github.com/ersinkoc/phonebox>

## Erros comuns e cuidados

O SmartScreen do Windows ou o antivírus podem bloquear o instalador, porque as liberações do agente ainda não são assinadas. A assinatura de código está em processo: o projeto informa que a SignPath Foundation aceitou o PhoneBox e que um build de teste foi assinado com sucesso, mas as liberações só são assinadas depois que o certificado de liberação for emitido. Antes de liberar o aviso, leia o script de instalação, que fica disponível no repositório oficial.

Autorize a depuração USB só em computadores de sua confiança. Depuração USB aberta dá acesso amplo a um aparelho, então não deixe o celular autorizado em máquinas que você não controla.

Se o computador não reconhece o celular, troque o cabo antes de desconfiar do resto. Cabo que só carrega a bateria não transmite dados e não aparece no agente. Use um cabo de dados e reautorize o aparelho.

Se a opção Install the phone app sumiu do menu, o app já está instalado. Se ela aparece e a instalação falha, reconecte o cabo, porque a queda no meio do caminho é uma causa comum.

Se você mudou o layout e nada aparece no celular, confirme o Save. A pré-visualização mostra o que ainda não foi salvo.

Se o QR code não aparece depois de ligar a conexão sem cabo, o Wi-Fi ainda não está aplicado. Salve, reinicie o agente com Restart to apply e tente de novo.

A conexão sem cabo deve ficar ligada só na sua rede de casa. O pareamento guarda o vínculo entre o celular e o computador. A abertura automática do painel ao conectar é descrita só para o cabo USB.

O Wi-Fi do agente usa HTTPS na porta 8766, com certificado fixado e chave pareada. As configurações e as rotas de pareamento ficam restritas ao computador, em 127.0.0.1:8765.

Fonte: <https://github.com/ersinkoc/phonebox>

## Glossário

- Agente: programa que roda no computador, faz as medições e envia as páginas ao celular.
- Depuração USB: modo do Android que permite ao computador conversar com o aparelho pelo cabo. Deve ser ativado só em computadores de confiança.
- Cabo de dados: cabo USB que transmite informação, além de carregar a bateria.
- Pareamento por QR code: processo em que o celular lê um código mostrado pelo agente para se vincular a ele, sem cabo.
- SHA-256: função que gera uma soma de verificação de um arquivo. Quando bate com a soma publicada, o arquivo não foi alterado no caminho.
- SmartScreen: filtro do Windows que alerta sobre programas que não têm assinatura digital reconhecida.
- Widget: bloco de informação ou controle que você coloca numa página do painel, como CPU, memória ou sessão de IA.
- Template: modelo pronto de página que você pode usar como ponto de partida no editor.
- Grade 12 × 6: área de montagem do editor, dividida em 12 colunas e 6 linhas, onde os widgets são encaixados.
- Allow e Deny: botões que respondem a um pedido de permissão de uma sessão de IA, para permitir ou negar a ação.
- Always allow: opção do OpenCode que aprova automaticamente pedidos futuros do mesmo tipo.
- Tokens: unidades de texto que um modelo de IA lê e gera; são a base de medição de uso.

Fonte: <https://github.com/ersinkoc/phonebox>

## Plano de 7 dias

- Dia 1: instale o agente no computador com o comando oficial e confira a página em http://127.0.0.1:8765.
- Dia 2: ative a depuração USB no Android, conecte o cabo de dados e autorize o aparelho.
- Dia 3: instale o app no celular pelo setup, em Install the phone app.
- Dia 4: monte a primeira página no editor, escolha o template System, arraste os widgets e clique em Save.
- Dia 5: ligue a conexão sem cabo, reinicie o agente e pareie o celular por QR code.
- Dia 6: ative os avisos de permissão e responda a um pedido de sessão de IA com Allow.
- Dia 7: refaça o pareamento sem cabo e confira o painel no celular, sem usar o cabo.

Fonte: <https://github.com/ersinkoc/phonebox>

## Para onde ir depois

- Leia o guia de instalação e conexões (docs/SETUP.md) para ver as opções do setup, a instalação manual e a solução de problemas.
- Leia o guia do usuário (docs/GUIDE.md) para conhecer os templates, os widgets, as integrações com IA, o editor e as regras de automação.
- Pratique trocar de página no celular com gestos, com os pontinhos de página ou com as teclas de volume.
- Explore a aparência do painel pelo guia de aparência (docs/APPEARANCE.md), que cobre fontes, tamanhos, espaçamentos e superfícies.

Fonte: <https://github.com/ersinkoc/phonebox>

## Além do vídeo

- Instalação por Scoop e winget, com os comandos de adição de bucket e de instalação, além dos manifestos em packaging/winget.
- Instalação a partir do código-fonte, com o guia de desenvolvimento e os comandos de build do APK.
- Configuração do Tailscale para acessar o painel fora da rede de casa.
- Widgets de Discord, Slack, Home Assistant, MQTT, impressoras Klipper, Bambu Lab e OctoPrint, cada um com guia próprio.
- Control Deck, com controle de áudio, mídia, OBS e atalhos, e seus requisitos específicos por plataforma.
- Integração com CodexBar, que acrescenta provedores de cota e um resumo de custo.
- Monitoramento de sites, widget Steam e integração com o Copilot CLI pelo webhook.
- Execução do agente no QNAP por Container Station e o add-on comunitário Homelab para Linux.
- Add-ons da comunidade, com a ressalva de que são mantidos pelos autores e podem alterar as configurações do PhoneBox.
- App para iPhone experimental, com o código do companion iOS em ios/PhoneBox, sem releases oficiais.
- Página de configurações e rotas de pareamento, com a política de privacidade e as conexões externas que cada widget pode fazer.
