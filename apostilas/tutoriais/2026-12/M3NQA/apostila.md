# Phone Harness: seu agente mexe no iPhone sem instalar nada nele

_2026-12-13 · tutorial_

Esta apostila ensina a instalar o Phone Harness no Mac e a conectar o iPhone pelo espelhamento, para que um agente de código toque, digite e leia a tela do aparelho. Você vai conferir a ligação com phone-harness doctor, fixar o iPhone como padrão e rodar um script que abre as Notas e devolve a frase digitada como texto lido. Depois, entrega uma tarefa real ao agente e entende o limite do método: a leitura só enxerga texto escrito. Ao final, sabe o que fazer quando o espelhamento pausa ao destravar o iPhone.

## O que você terá no fim

Você vai fazer um agente de código, como o Claude Code, usar o seu iPhone de verdade: rolar a tela, tocar, digitar e ler o que aparece. Isso é feito com o Phone Harness, um projeto aberto no GitHub. Não é preciso fazer jailbreak nem usar o Xcode, e nada precisa ser instalado no iPhone.

O resultado é concreto. Você pede uma ação em linguagem natural, como abrir um app e tocar num texto, e o agente faz isso na tela do aparelho e lê a resposta depois. Isso serve para quem repete os mesmos gestos todo dia, como preencher um mesmo formulário de manhã, e para quem testa um app em aparelho físico. Também cobre fluxos que não têm API.

Se você já usa um assistente de código no terminal, metade do caminho já está andada. O que falta é ligar o celular ao Mac e conferir a ligação.

Fonte: <https://github.com/phone-harness/phone-harness>

## Como isso funciona

O Phone Harness fica entre o agente e o aparelho. O agente escreve um script ou recebe o seu pedido, e a ferramenta transforma isso em ações na tela. Essas ações são feitas por ajudantes (helpers), funções que já vêm prontas, como abrir um app, tocar num texto, digitar e ler a tela. Você não precisa importar nada antes de usá-las.

No iPhone, o caminho passa pelo Mac. A ferramenta captura a janela do iPhone Mirroring, que é o espelhamento que o próprio Mac oferece. Depois lê o texto dessa janela com o Vision OCR, o motor de leitura de texto da Apple, e devolve toques, deslizes e digitação como eventos de entrada. Por isso o iPhone precisa estar pareado e espelhado no Mac.

Há uma segunda peça, a skill. Ela é o manual que ensina o agente a usar a ferramenta. Quando você roda o prompt de instalação, o agente registra essa skill e passa a tratar o Phone Harness como mais uma ferramenta dele. Os ajudantes que o agente cria ficam salvos na pasta ~/.phone-harness/agent-workspace, e é nela que o repertório dele cresce.

A leitura é o ponto central para entender o método. A ferramenta enxerga texto, não ícone. Um botão só pode ser tocado pelo nome se o nome estiver escrito na tela. Por isso o resultado de cada comando depende do que está rotulado no app.

Fonte: <https://github.com/phone-harness/phone-harness>

## Antes de começar

Você precisa de um Mac com macOS 15 ou mais, de um iPhone com iOS 18 ou mais pareado com o espelhamento do Mac e das permissões de Acessibilidade e Gravação de Tela no Mac. Também precisa de um agente de código, como o Claude Code ou o Codex.

Para instalar o Claude Code no Mac, use o comando abaixo no Terminal. É o método recomendado para macOS e Linux na documentação do projeto. Depois, rode claude dentro da pasta do seu projeto.

Não há nada para instalar no iPhone. A linha de comando do Phone Harness e a skill são instaladas pelo próprio agente, no passo de instalação.

```
curl -fsSL https://claude.ai/install.sh | bash
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo

1. Cole o prompt de setup do repositório (github.com/phone-harness/phone-harness) no seu agente. O resultado esperado é a linha de comando instalada com Python 3.12, a skill registrada e o agente perguntando qual celular você vai usar. Se a conexão falhar no caminho, o guia install.md do repositório mostra o que refazer.
2. Rode phone-harness doctor no terminal do Mac. O resultado esperado é uma saída que mostra o que já está certo e o que ainda falta para o celular responder. Acessibilidade e Gravação de Tela são as duas permissões que o iPhone exige no Mac, e qualquer pendência deve ser resolvida antes de seguir.
3. Rode phone-harness config set platform ios no Mac. O resultado esperado é que as chamadas seguintes mirem o iPhone sem você repetir a escolha.
4. Mande o bloco de exemplo do repositório pelo phone-harness no terminal. O resultado esperado é o app Notas abrindo, uma nota nova sendo criada, a frase digitada e a lista de textos da tela voltando impressa.
5. Entregue ao agente um pedido real em linguagem natural e deixe que ele escolha onde tocar. O resultado esperado é o agente abrir o app, achar o texto na tela, tocar e reler a tela para conferir.
6. Rode só a leitura da tela, com o iPhone destravado e a nota ainda aberta. O resultado esperado é a frase digitada voltar impressa no terminal, lida direto da tela do iPhone.

Fonte: <https://github.com/phone-harness/phone-harness>

## Prompt pronto: instalação pelo agente

Esse é o prompt oficial de setup do repositório. Cole o texto inteiro no seu agente, sem editar nada. Ele pede que o agente instale ou atualize o phone-harness na versão estável mais recente, registre a skill e leia o guia de onboarding com você. Se a instalação ou a conexão falhar, o próprio prompt manda seguir o install.md.

```
Install or upgrade phone-harness to the latest stable version with uv using Python 3.12, register the skill from `phone-harness skill`, then read https://github.com/phone-harness/phone-harness/blob/main/onboarding.md and walk me through it. Follow https://github.com/phone-harness/phone-harness/blob/main/install.md if setup or connection fails.
```

Fonte: <https://github.com/phone-harness/phone-harness>

## Checar a ligação com phone-harness doctor

Antes de escrever qualquer script, rode o teste geral. O comando verifica a instalação e a configuração do ambiente de uma vez, e a saída mostra o que falta liberar. Isso economiza tempo, porque você descobre cedo as permissões pendentes.

No iPhone, as permissões que mais travam o setup são Acessibilidade e Gravação de Tela. Se alguma aparecer como pendente, libere-a nas configurações do Mac e rode o comando de novo até não restar pendência.

```
phone-harness doctor
```

Fonte: <https://github.com/phone-harness/phone-harness>

## Escolher o iPhone como padrão

Quem tem mais de um tipo de aparelho precisa dizer qual é o padrão. Cada plataforma tem um caminho próprio. No iPhone, o caminho é o espelhamento com leitura por OCR. No Android, o caminho usa o adb, que faz as capturas de tela e as entradas, e lê o texto pela árvore de acessibilidade. O comando abaixo fixa o iPhone como o aparelho padrão.

Depois de rodar o comando uma vez, os scripts seguintes passam a mirar o iPhone sem que você repita a escolha. Para trocar de padrão, rode o mesmo comando com android no lugar de ios.

```
phone-harness config set platform ios
```

Fonte: <https://github.com/phone-harness/phone-harness>

## Primeiro script no iPhone

Esse é o exemplo oficial do repositório, simples de propósito. Cada linha é uma ação: open_app abre o app pelo nome, tap_text toca no texto indicado, type_text digita a frase e a última linha imprime os dez primeiros textos que a tela mostra. O script usa as funções de ajuda que já vêm importadas, então não há nada para preparar antes.

Esse script valida o canal inteiro. A entrada, que é tocar e digitar, e a leitura, que é ver a tela de volta, precisam funcionar juntas. O agente vai usar as mesmas funções depois, quando você pedir uma tarefa em linguagem natural.

Se o texto não voltar na leitura, o motivo mais comum é um controle sem rótulo. Como a leitura só pega texto escrito, esse controle não aparece na lista. Nesse caso, a solução indicada é um print da tela enviado a um modelo de visão, que enxerga os ícones.

```
phone-harness <<'PY'
open_app("Notes")
tap_text("New Note")
type_text("hello from the harness")
print([o["text"] for o in screen()][:10])
PY
```

Fonte: <https://github.com/phone-harness/phone-harness>

## Exemplo completo: pedir uma corrida ao agente

![O agente abre o app, procura o texto na tela, toca nele e relê a tela para conferir.](figuras/09-exemplo-completo-pedir-uma-corrida-ao-ag.png)

_O agente abre o app, procura o texto na tela, toca nele e relê a tela para conferir._

O exemplo do repositório é o pedido “Buy me a Waymo to Delah Coffee from my current location.”. Você não escreve script. O agente abre o app, procura o texto certo na tela, toca nele e relê a tela para conferir o que aconteceu. A escolha de onde tocar é dele, com base no que está escrito na tela.

Esse é o ganho do método: você descreve o resultado e deixa o toque com o agente. Como o pedido age num aparelho real, confira o que ele vai fazer antes de enviar, sobretudo quando envolve compra ou chamada de serviço.

Fonte: <https://github.com/phone-harness/phone-harness>

## Teste de pronto

- [ ] Com o iPhone destravado e a nota aberta, a frase “hello from the harness” aparece na saída do comando de leitura.
- [ ] A saída traz uma lista de textos da tela, e a frase digitada está entre eles.
- [ ] Se a lista vier vazia ou sem a frase, confira primeiro se o iPhone está destravado e com a tela acesa, e depois se o controle que você quer tocar tem rótulo de texto.

```
print([o["text"] for o in screen()][:10])
```

Fonte: <https://github.com/phone-harness/phone-harness>

## Erros comuns e cuidados

- Destravar o iPhone pausa o espelhamento, e a leitura deixa de acompanhar a tela. Se isso acontecer, bloqueie o iPhone de novo e, na janela do iPhone Mirroring no Mac, clique em Connect no aviso iPhone in Use. Assim a sessão volta sem que você mexa no aparelho. O procedimento está na seção If It Fails do install.md do repositório.
- A leitura pega só texto escrito. Ícones sem rótulo não aparecem na lista, então um comando que depende deles falha. Para esses casos, use um print da tela com um modelo de visão.
- Falta de permissão de Acessibilidade ou de Gravação de Tela pode travar o setup. Resolva as pendências que o comando de checagem mostrar antes de seguir.
- Conectar o celular ao Mac é sempre tarefa sua. O agente não faz essa parte.
- O agente age num aparelho real. Antes de mandar um pedido que envolve compra, pagamento ou chamada, confira o que ele vai fazer.
- A ferramenta não cobre multi-toque, nem fluxos de câmera ou Face ID, e vídeo com proteção DRM aparece preto na leitura.
- Se a conexão falhar durante a instalação, siga o install.md do repositório, que descreve o que refazer.

Fonte: <https://github.com/phone-harness/phone-harness>

## Glossário

- Agente de código: ferramenta de IA que escreve código e usa outras ferramentas para executar tarefas, como o Claude Code ou o Codex.
- CLI: interface de linha de comando, o programa que você roda no Terminal.
- Skill: manual que ensina o agente a usar uma ferramenta.
- Helper (ajudante): função pronta do Phone Harness, como abrir um app, tocar num texto, digitar ou ler a tela.
- Espelhamento (iPhone Mirroring): recurso do Mac que mostra a tela do iPhone numa janela.
- OCR: leitura de texto a partir de imagem, que reconhece as letras que aparecem na tela.
- Vision OCR: motor de OCR da Apple, usado pelo Phone Harness para ler a janela do iPhone.
- Acessibilidade: permissão do macOS necessária para o programa enviar toques e digitação.
- Gravação de Tela: permissão do macOS necessária para o programa capturar a janela do espelhamento.
- Eventos de entrada: toques, deslizes e digitação enviados ao aparelho como se viessem de um usuário.
- adb: ferramenta de linha de comando que conversa com aparelhos Android pelo cabo USB ou pela rede Wi-Fi.
- Prompt de setup: texto que você cola no agente para ele instalar e configurar o Phone Harness.

## Plano de 7 dias

- Dia 1: envie o prompt de setup ao agente e confira se a linha de comando e a skill foram criadas.
- Dia 2: rode phone-harness doctor e resolva as pendências de permissão que aparecerem.
- Dia 3: rode phone-harness config set platform ios e confirme que o iPhone ficou como padrão.
- Dia 4: rode o primeiro script e confira se as Notas abrem e a frase volta lida.
- Dia 5: faça o teste de leitura com o iPhone destravado e a nota aberta.
- Dia 6: entregue ao agente um pedido real e confira se ele relê a tela para conferir.
- Dia 7: repita o pedido do dia 6 e compare o resultado com o que foi descrito no passo a passo.

## Para onde ir depois

- Leia o onboarding.md e o install.md do repositório, que guiam a configuração e a solução de falhas.
- Consulte o helpers.py no repositório para ver a lista completa de funções de ajuda.
- Acompanhe a pasta ~/.phone-harness/agent-workspace para ver os ajudantes que o agente cria com o tempo.
- Repita o exemplo com um app que você usa todo dia, começando pela leitura do texto da tela antes de pedir a tarefa completa.

Fonte: <https://github.com/phone-harness/phone-harness>

## Além do vídeo

- Phone Harness Cloud: aparelhos Android e iPhone hospedados, com os comandos phone-harness cloud login, phone-harness cloud ls, phone-harness cloud start e phone-harness cloud stop.
- Reserva de iPhone na nuvem, com depósito reembolsável de $20 por aparelho, pelos comandos phone-harness cloud reserve e phone-harness cloud reservations.
- Android: funcionamento com adb e depuração USB em macOS, Linux ou Windows, por cabo USB ou Wi-Fi.
- Servidor MCP em https://mcp.phone-harness.com/mcp, para clientes MCP, disponível apenas para nuvem Android e iPhone.
- Plugin para Hermes Agent, instalado com hermes plugins install phone-harness/phone-harness/integrations/hermes.
- Plugin para OpenClaw, instalado com openclaw plugins install clawhub:phone-harness.
- Atualização da linha de comando com phone-harness update, e a variável PHONE_HARNESS_NO_UPDATE_CHECK=1 para silenciar o aviso de nova versão.
- Lista de ajudantes de leitura e toque, com a descrição de cada função, no arquivo helpers.py do repositório.
