# FCC: 1,3 bilhão de tokens grátis no seu Claude Code

_2027-01-01 · tutorial_

A apostila monta o FCC, um proxy local, entre o teu Claude Code e 61 fornecedores de IA, com mais de 1,3 bilhão de tokens grátis por mês anunciados pelo projeto. Você instala pelo repositório oficial, sobe o servidor, cria e cola uma chave grátis da NVIDIA NIM e troca de modelo no seletor nativo do Claude Code sem trocar de conta. Depois soma o OpenRouter, organiza a fila de reserva, define modelo e esforço por família, conecta o editor, coloca um modelo local e leva o bot para o Discord ou o Telegram. Cada etapa traz o comando copiado do README, o resultado esperado na tela e o tropeço mais comum naquele ponto. Terminada a leitura, você sabe listar os modelos na porta 8082, chamar as quatro APIs direto do servidor e decidir quando abrir o acesso para outro aparelho com autenticação.

## O que você terá no fim

![A sequência da montagem: instalação, servidor, chave, modelo e redundância](figuras/01-o-que-voce-tera-no-fim.png)

_A sequência da montagem: instalação, servidor, chave, modelo e redundância_

No fim da leitura você tem um proxy local rodando na tua máquina e atendendo o Claude Code, o editor e um bot de telefone, com uma chave grátis da NVIDIA NIM na frente e uma fila de reserva atrás. O projeto atende 12 ferramentas de código e 61 fornecedores, e a página do repositório mostra 83 mil estrelas e a promessa de mais de 1,3 bilhão de tokens grátis por mês.

A montagem cabe em 13 passos, todos num terminal e num navegador. Existe instalação, servidor no ar, chave colada, modelo aplicado e, na sequência, redundância: segundo fornecedor, fila de reserva e roteamento por família de modelo.

Quem termina consegue trabalhar um dia inteiro trocando de modelo sem trocar de conta e sabe conferir o resultado na lista de modelos da porta 8082, que continua valendo para qualquer mudança feita depois. Os limites de plano viram detalhe de configuração no painel, em vez de pausa no meio da tarefa.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Como isso funciona

![O servidor local na porta 8082 recebe as chamadas das quatro interfaces aceitas pelo FCC](figuras/02-como-isso-funciona.png)

_O servidor local na porta 8082 recebe as chamadas das quatro interfaces aceitas pelo FCC_

O FCC sobe um servidor no teu computador e escuta na porta 8082. A ferramenta de código fala com esse servidor como se ele fosse o fornecedor original, e o servidor decide qual provedor atende cada chamada. No Claude Code nada muda de hábito: histórico, uso de ferramentas e raciocínio seguem os mesmos, e a troca de modelo acontece no seletor nativo durante o trabalho.

A camada de baixo aceita quatro interfaces: Anthropic Messages em `/v1/messages`, OpenAI Chat Completions em `/v1/chat/completions`, OpenAI Responses em `/v1/responses` e Gemini em `generateContent`. Todo modelo do painel funciona em qualquer endpoint, e a base para chamar direto é http://127.0.0.1:8082/v1 para clientes OpenAI e http://127.0.0.1:8082 para clientes Anthropic e Gemini. As respostas do endpoint de Responses sempre chegam em streaming; nos outros dois, o streaming entra com a flag própria do pedido, e no Gemini você chama a variante de stream com eventos enviados por servidor.

Por cima disso há três camadas de decisão. O campo `MODEL` é o plano de fundo: toda requisição sem regra própria cai nele. A fila de reserva tenta os nomes na ordem quando uma tentativa falha e vale para todos os clientes conectados, então terminal e telefone passam pela mesma sequência. O roteamento por família sobrescreve as famílias do Claude Code: `MODEL_FABLE`, `MODEL_OPUS`, `MODEL_SONNET` e `MODEL_HAIKU`.

O README descreve a manutenção dessas falhas como automáticas, e é aí que o trabalho continua rodando durante uma indisponibilidade de fornecedor.

- Novos envios automáticos quando uma chamada falha.
- Limites de taxa configuráveis no painel.
- Controle de concorrência configurável para quantas chamadas andam ao mesmo tempo.
- Reserva automática de modelo e de provedor.
- Reserva automática entre várias chaves de API do mesmo provedor.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Antes de começar

O ambiente precisa de terminal aberto, navegador aberto e Claude Code instalado. O Claude Code é a ferramenta de código da Anthropic que vive no terminal, entende o repositório onde você está e trabalha por linguagem natural; o repositório oficial traz o instalador de linha de comando para macOS e Linux, opções de instalação no Windows, atalhos por Homebrew e por WinGet, e marca como deprecated o pacote npm.

O FCC roda no macOS, no Linux e no Windows, e o servidor precisa estar no mesmo computador e no mesmo ambiente de usuário do cliente que você vai configurar. Fora o Claude Code, falta criar uma chave grátis no site da NVIDIA e deixar o navegador disponível para o painel de administração.

Instalar o Claude Code pelo caminho recomendado pelo repositório oficial: rode o comando abaixo no terminal do macOS ou do Linux e confira que o executável aparece quando você digita o nome da ferramenta. Nos outros sistemas, siga as receitas da mesma página de instalação.

- Terminal aberto no computador onde você trabalha de verdade.
- Navegador aberto para o painel local e para as páginas de criação de chave.
- Claude Code instalado e rodando antes de mexer no FCC.
- Conta criada no serviço da NVIDIA NIM, que é o fornecedor grátis do primeiro dia.

```
curl -fsSL https://claude.ai/install.sh | bash
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo

Os 13 passos abaixo vêm do README oficial e do painel do próprio FCC. As seções seguintes explicam cada um com o comando completo, o resultado esperado e o erro típico, então você pode rodar nesta ordem sem voltar atrás.

1. Copie o bloco de instalação do README de `Alishahryar1/free-claude-code` e rode no terminal: o instalador baixa os arquivos e pergunta qual agente você quer usar.
2. No prompt do instalador, marque a otimização `RTK + Headroom` nos agentes suportados: os dois componentes entram no plano de instalação do agente escolhido.
3. Suba o servidor: No Linux, mantenha `fcc-server` rodando em uma janela fixa; no macOS e no Windows, abra o atalho Free Claude Code. O servidor sobe e a Admin UI abre no navegador.
4. Gere uma chave de API em build.nvidia.com/settings/api-keys, na sua conta: a chave aparece na lista da sua conta, pronta para copiar.
5. Em Providers, abra o cartão do NVIDIA NIM, use Add key, cole o valor e clique Save: a linha da chave fica salva e numerada no cartão do provedor.
6. Deixe `MODEL` no padrão ou busque outro no menu; sem lista, digite o identificador completo; salve em Apply: o painel mostra o modelo salvo e pronto para os clientes conectados.
7. No terminal do projeto, digite `fcc-claude` e escolha um modelo do FCC no seletor nativo: a conversa abre e os modelos do FCC aparecem ali.
8. Abra o cartão do OpenRouter em Providers, crie a chave em openrouter.ai/keys e escolha `open_router/openrouter/free`: o provedor novo aparece com a chave salva e o modelo na lista.
9. Em Model Config, liste os Fallback Models na ordem e salve cada um no sinal de mais: a fila aparece ordenada e vale para todo cliente conectado.
10. Em Model Routing, preencha `MODEL_FABLE`, `MODEL_OPUS`, `MODEL_SONNET` e `MODEL_HAIKU` e o `Default Effort`: cada família responde pelo modelo escolhido, e as vazias voltam ao padrão.
11. Instale a extensão do Claude Code no marketplace do editor, deixe o FCC rodando e clique Connect no cartão da ferramenta na aba Integrations: o cartão mostra a integração conectada e o editor traz os modelos do FCC.
12. Rode o download do modelo no Ollama, suba o servidor local e clique Refresh models no Admin: o cartão mostra o endpoint verificado e o modelo local aparece no seletor.
13. Crie o bot em discord.com/developers/applications, escolha a plataforma na aba Messaging, cole o token e as conversas liberadas: o bot responde no canal liberado e a conversa chega pelo painel.
14. Confira os modelos em http://127.0.0.1:8082/v1/models?view=messages: a resposta traz a lista do FCC, inclusive o grátis e o local.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Instalação a partir do repositório oficial

Tudo começa pela página oficial, porque só ela traz o instalador válido. O README avisa que github.com/Alishahryar1/free-claude-code é o único repositório oficial do FCC e manda não instalar de repositório parecido nem executar comandos postados em comentários de issue: use apenas os comandos do próprio README.

A primeira linha do bloco abaixo é a de macOS e Linux. A segunda é a de Windows PowerShell. Cole a que corresponde ao teu sistema no terminal e deixe rodar até o fim; a tela mostra o download e, no meio do caminho, duas perguntas.

Na primeira escolha, o instalador pede ao menos um agente de código. Vale responder com calma, porque é o atalho desse agente que você vai digitar depois. Na segunda, marque a otimização `RTK + Headroom` para os agentes suportados: a redução de até 90% no uso de tokens vem dos dois trabalhando juntos, e isso pesa quando a tarefa é longa e a mesma conversa volta várias vezes ao modelo. Um agente ou outro pode seguir do jeito comum, já que a otimização vale só para os suportados.

Se a pergunta da otimização passou batida, dá para reinstalar ou acrescentar componentes depois de já estar atualizado, o que custa uma instalação a mais. Com o download concluído, o projeto está no computador e pronto para o servidor do próximo passo.

```
curl -fsSL "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.sh" | sh
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.ps1")))
```

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Subir o servidor e abrir o painel

O FCC precisa ficar de pé antes de qualquer ajuste. No Linux, o comando abaixo sobe o serviço e a janela do terminal tem de continuar aberta: fechar o terminal derruba o serviço. No macOS e no Windows, o atalho Free Claude Code sai do menu iniciar, da área de trabalho ou da pasta de aplicativos.

O painel de administração abre sozinho depois que o servidor sobe, e a URL dele aparece no log do servidor: é desse log que sai o endereço onde a configuração continua. Quem usa o ícone da bandeja, no Windows, ou o ícone da barra de menu, no macOS, encontra ali abrir o painel, reiniciar e sair.

Com o painel aberto, o estado correto é uma página local de configuração respondendo no navegador enquanto o terminal do servidor continua vivo. Falta então uma chave de fornecedor, e o próximo passo mostra onde criar uma sem pagar.

- Rode `fcc-server` e deixe essa janela aberta durante o trabalho.
- Abra a URL do painel que aparece no log do servidor.
- Use o ícone da bandeja ou da barra de menu para reiniciar o serviço sem fechar o painel.

```
fcc-server
```

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Criar e colar a chave da NVIDIA NIM

O caminho mais curto para começar sem pagar é um fornecedor grátis, e o NVIDIA NIM está entre os 61 provedores que o painel aceita. Abra build.nvidia.com/settings/api-keys, entre na sua conta e gere uma chave de API: nessa mesma página você cria a chave e vê as chaves da sua conta. Copie o valor para um lugar só seu, porque ele entra no painel logo em seguida.

A NVIDIA mantém modelos abertos no serviço dela, então a chamada sai do teu computador, é atendida no NIM e volta com a resposta. É uma escolha de fornecedor, não de ferramenta: o Claude Code continua o mesmo na tua frente.

No painel, a chave entra em um lugar só: a lista de provedores suportados. Abra o cartão do NVIDIA NIM, clique em Add key, cole o valor e clique Save. O painel guarda esse valor na pasta do FCC, aqui no teu computador, e toda chamada mandada pelo terminal passa por essa chave, então confira se a que está na frente é a nova.

Com mais de uma chave, o painel numera as linhas e usa a primeira. Dá para arrastar as linhas pelas alças para mudar essa ordem. O tropeço clássico dessa tela é colar o valor e esquecer o Save, que é o que de fato grava a chave no provedor.

- Chave criada na página de settings do NIM, visível na lista da conta.
- Cartão do NVIDIA NIM aberto em Providers, com a linha da chave salva e numerada.
- Modelo padrão do NIM já preenchido no campo `MODEL` depois de salvar a chave.

Fonte: <https://build.nvidia.com/settings/api-keys>

## Segundo fornecedor grátis, o campo MODEL e o Apply

Um fornecedor só segura o mês até a cota apertar, e o painel aceita 61 deles. Abra o cartão do OpenRouter na mesma lista onde você colou a chave da NVIDIA. A chave nova nasce na página de chaves do próprio OpenRouter, em openrouter.ai/keys, aberta no navegador; depois é o mesmo movimento de antes: Add key, colar, Save. O catálogo do projeto traz entradas gratuitas, e a que aparece na tela vem do OpenRouter: `open_router/openrouter/free`.

Uma ressalva do README precisa ficar no lugar certo. A orientação de escolher um modelo de geração de texto pertence à configuração da OpenAI API: ali a lista de modelos pode trazer IDs que não atendem pedido de código. No OpenRouter, a entrada gratuita indicada resolve.

O campo `MODEL` já vem preenchido com o padrão da documentação, `nvidia_nim/nvidia/nemotron-3.5-super-vl-120b-a12b`, e deixar assim resolve o primeiro dia de teste. Esse valor é o plano de fundo do painel: toda requisição sem regra própria cai nele. Para mudar, o menu aceita busca, então digite parte do nome e veja a lista responder; há modelos gratuitos de outros provedores nela, com IDs marcados como `open_router/openrouter/free`, `zenmux/deepseek/deepseek-v4-flash-free`, `kilo/kilo-auto/free` e `nararoute/kimi-k3-free`.

Quando o provedor não consegue listar modelos, escreva o identificador completo à mão, no formato `<provider-id>/<exact-provider-model-id>`, com o código do fornecedor antes do nome do modelo. Salve no Apply e o painel passa a mostrar esse modelo como ativo, pronto para os clientes conectados. O cliente que já estava aberto recebe a novidade quando você reinicia.

- Adicionar o OpenRouter em Providers com chave criada em openrouter.ai/keys.
- Manter ou trocar o valor de `MODEL`, digitando o identificador completo quando a lista vier vazia.
- Clicar Apply e ver o painel mostrar o modelo como ativo.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Assinatura, chave avulsa e endpoint personalizado

O painel não trata todos os provedores do mesmo jeito, e essa diferença muda o que você paga. O acesso ao OpenAI / ChatGPT usa a tua assinatura do ChatGPT em vez de chave de API: a entrada fica em Providers, na lista de provedores OAuth, e você termina o login pelo navegador. O GitHub Copilot segue o mesmo desenho, apoiado na conta GitHub já assinada, com o Copilot CLI 1.0.83 instalado no PATH; modelos e cotas ali dependem do teu plano e das políticas da organização. Depois de conectar qualquer um dos dois, reinicie o agente que já estava aberto.

Para modelos da Anthropic o FCC pede chave de API cobrada separadamente, e chaves de múltiplos workspaces exigem também o identificador do workspace. É a diferença entre o caminho grátis deste tutorial e o caminho pago, ambos atendidos pelo mesmo servidor local.

Fora do catálogo, dá para plugar qualquer endpoint compatível. Em Providers, na lista de provedores personalizados, você acrescenta um provedor com a URL base da API, chaves opcionais e o formato de API. Deixe o campo de IDs de modelo vazio para o FCC descobrir a lista sozinho, ou escreva um ID de modelo upstream por linha. Salve e escolha o modelo em Model Config.

- OAuth: ChatGPT e GitHub Copilot conectam pela lista de provedores OAuth, sem chave de API.
- Chave avulsa: NIM, OpenRouter, Groq e os demais do catálogo pedem a chave do próprio fornecedor.
- Endpoint próprio: URL base, chaves e formato de API no cartão de provedores personalizados.
- Copilot exige o CLI na versão indicada e depende das políticas da tua organização.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Rodar o Claude Code pelo FCC

Aqui o teu Claude Code deixa de falar com a Anthropic e passa a falar com o servidor local. Digite o atalho na pasta do teu projeto e a conversa abre normal, com histórico, ferramentas e raciocínio de sempre, porque o FCC preserva streaming nativo, uso de ferramenta e pensamento intercalado.

A mudança aparece no seletor de modelos nativo do Claude Code. Ali entram as opções do FCC, e você troca no meio do trabalho sem reiniciar nada. O README lista um atalho para cada uma das 12 ferramentas suportadas, entre elas o Claude Code, o Codex, o Aider e o chat do VS Code, além de clientes e SDKs que podem chamar o servidor direto.

Se o agente já estava aberto antes de conectar o provedor ou a integração, feche e abra de novo. Rodando, você trabalha com os modelos grátis, sujeitos aos limites de cada provedor.

Imagine que a tua tarefa é refatorar um módulo com testes quebrados: você abre a conversa com o atalho do FCC, começa no modelo padrão da NVIDIA e, quando a resposta demora ou falha, troca no seletor para a entrada gratuita do OpenRouter sem sair da conversa e sem tocar em chave de outro fornecedor.

```
fcc-claude
```

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Model Config: fila de reserva e modelo por nível

A fila de reserva entra aqui porque fornecedor grátis tem janela que fecha e reabre ao longo do mês. No bloco de configuração do modelo, os nomes entram na ordem em que o servidor deve tentar. Cada linha da fila recebe um nível de raciocínio próprio: você escolhe modelo, esforço e o número da chave na última linha e toca no sinal de mais.

Depois de salva, a linha aceita edição no lugar, mudança de ordem pela alça e remoção no botão de lixo. Os números de chave vêm das linhas salvas naquele provedor, e dá para repetir o mesmo modelo com outro número, o que divide o consumo entre chaves suas. A lista vale para todos os clientes conectados, então Claude Code e telefone passam pela mesma ordem, e um pedido que falha pode alcançar e gastar uso de mais de um provedor antes de concluir.

O campo geral responde por tudo, e cada família de modelo do Claude Code pode ter endereço próprio. Os quatro campos ficam no mesmo bloco de configuração: `MODEL_FABLE`, `MODEL_OPUS`, `MODEL_SONNET` e `MODEL_HAIKU`. Preencher um deles muda só aquela faixa de tarefa, o que permite deixar um modelo leve para as perguntas rápidas e guardar o pesado para o trabalho que pede mais raciocínio. Deixe a opção vazia para uma família e o campo geral assume de novo.

Em Model Routing, o `Default Effort` começa em `From client`, seguindo a decisão do teu agente, e as quatro famílias começam em `Inherit`, ou seja, seguem esse esforço padrão. As escolhas de esforço no painel são `Off`, `Low`, `Medium`, `High`, `X-High` e `Max`. Um erro comum é deixar uma família preenchida com um modelo que não aceita ferramentas e depois reclamar do agente.

- Model Config: Ordene a fila de reserva e salve cada linha no sinal de mais.
- Cada linha da fila leva modelo, esforço e número da chave.
- Model Routing: Preencha as quatro famílias e o `Default Effort`.
- Família vazia volta a obedecer ao campo `MODEL`.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Conectar editor e aplicativos

![Quatro movimentos para ligar o editor ou o aplicativo desktop ao FCC](figuras/12-conectar-editor-e-aplicativos.png)

_Quatro movimentos para ligar o editor ou o aplicativo desktop ao FCC_

Os atalhos de terminal funcionam sozinhos, porque o lançador do FCC sobe o servidor junto. Editor e aplicativo desktop pedem um passo a mais: instale a extensão ou o app, deixe o FCC rodando e abra o cartão da ferramenta na aba Integrations.

O endereço da extensão do Claude Code no VS Code é marketplace.visualstudio.com/items?itemName=anthropic.claude-code. Clique em Connect no cartão para escrever a configuração e depois recarregue o VS Code ou reinicie o app. O seletor de modelos do editor passa a mostrar as opções do FCC, e quando o cartão é o do Claude Code no VS Code o onboarding já fica concluído junto; ele também pode ser fechado à parte na aba Integrations.

No Claude Desktop, fechar a janela não é sair do programa. O app precisa estar totalmente encerrado antes do Connect e antes do Disconnect, e você reabre depois para usar os modelos do seletor do próprio aplicativo. O mesmo cartão tem o botão de desconectar, que devolve o cliente ao login normal.

A lista de integrações vai além do VS Code: tem o chat nativo do VS Code, o Codex no editor e no app, o harness desktop da DeepSeek e o Claude Code no JetBrains via ACP, que exige a IDE instalada localmente nos diretórios padrão e um reinício do FCC depois que o JetBrains atualiza o agente. Em todos eles, recarregue o cliente quando o painel avisar que a configuração mudou.

- Instale a extensão ou o app, depois inicie o FCC.
- Clique Connect no cartão da ferramenta em Integrations.
- Recarregue o VS Code ou reinicie o app; no Claude Desktop, encerre por completo antes e reabra depois.
- Conectando o Claude Code no VS Code, o onboarding do FCC fica concluído no mesmo clique.

Fonte: <https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code>

## Modelo local: Ollama, LM Studio e llama.cpp

Quem tem máquina com folga pode rodar o modelo em casa, e o painel trata isso igual à nuvem. O README lista três caminhos locais: Ollama, LM Studio e llama.cpp. No Ollama, baixe um modelo e suba o servidor com os comandos abaixo; a etiqueta que você usa no painel é o prefixo `ollama/` somado à etiqueta do modelo baixado, e a URL base padrão é http://localhost:11434.

A descoberta automática do FCC roda na partida e monta a lista de modelos sozinha. Se o servidor local abriu depois, o botão Refresh models no Admin coloca as etiquetas novas no seletor, e o cartão do provedor mostra o endpoint verificado e o tempo de resposta da última checagem. Quando o servidor não está de pé, a própria mensagem explica o que faltou; corrigido o endereço, o botão de teste atualiza a lista na hora.

Escolha um modelo que aceite ferramentas, porque agente de código vive de chamar função. O contexto também precisa dar conta do prompt de sistema somado às definições de ferramenta, e um modelo pequeno demais devolve resposta truncada nesse ponto.

No LM Studio, o servidor local tem URL padrão http://localhost:1234/v1 e o modelo entra com o prefixo `lmstudio/`. No llama.cpp, o servidor local expõe a API compatível com Chat Completions e a base padrão é http://localhost:8080/v1, com o modelo entrando pelo prefixo `llamacpp/`.

- Baixe o modelo antes de subir o servidor, para a descoberta automática encontrar alguma coisa.
- Confira no cartão do provedor se o endpoint local aparece verificado.
- Clique Refresh models quando o servidor local nascer depois do FCC.

```
ollama pull llama3.1
ollama serve
```

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Levar o FCC para o telefone

A última ponte é o telefone, e ela passa por um bot criado por você. No Discord Developer Portal, em discord.com/developers/applications, crie o bot e habilite a intenção de conteúdo de mensagem. Convide o bot com leitura, envio, histórico e gerenciamento de mensagens, porque o comando de limpar remove os teus pedidos.

No Telegram, o bot nasce do assistente oficial que cria bots, e um robô que mostra identificadores te dá o teu número de usuário. Em grupos, o bot precisa de permissão para apagar mensagens. Sem o número de usuário preenchido, ele ignora todo mundo.

Na aba Messaging do painel, escolha a plataforma, cole o token do bot, liste os canais ou usuários liberados e aponte uma pasta absoluta. Sem essa pasta, o bot não tem onde trabalhar. Aplique e reinicie o servidor quando o painel pedir; depois disso o bot responde às mensagens do telefone.

Dá para habilitar nota de voz. A transcrição pelo serviço da NVIDIA já vem em toda instalação e usa a tua chave do NIM; se você preferir não mandar áudio para fora, existe a opção de transcrição local, que pede reinstalar o FCC com a opção de voz local e reiniciar o servidor.

- /stats mostra o estado da sessão.
- /stop sozinho cancela todo o trabalho em andamento; usado como resposta, cancela só o pedido escolhido e deixa os outros da fila seguir.
- /clear sozinho limpa todas as conversas do FCC naquela conversa; usado como resposta, apaga a mensagem escolhida e as respostas a ela, mantendo as demais.

```
/stats
/stop
/clear
```

Fonte: <https://discord.com/developers/applications>

## Teste de pronto

O teste prometido no começo é direto. A lista de modelos vem de um endereço local na porta 8082 e mostra os modelos disponíveis no FCC.

- [ ] Rode o comando abaixo e veja se o teu fornecedor grátis aparece na lista; depois escolha um modelo de texto e faça um pedido real.
- [ ] Envie uma mensagem de verdade pelo cliente e veja a resposta voltar texto por texto: as quatro interfaces de API aceitam streaming, então o comportamento é o do agente.
- [ ] Depois de trocar chave, modelo ou fila, repita a mesma consulta e compare a lista com o que você esperava.
- [ ] Abra o cartão do provedor local e verifique o endpoint checado e o tempo de resposta da última conferência.
- [ ] Reinicie o agente que estava aberto antes da configuração: cliente antigo continua apontando para o endereço de sempre e não vê o modelo novo.

```
curl "http://127.0.0.1:8082/v1/models?view=messages"
```

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Manutenção da instalação

Três comandos sustentam o FCC no dia a dia. O primeiro mostra a versão instalada sem subir o serviço, o que serve para conferir se a atualização pegou antes de reclamar de um comportamento novo. O segundo instala a release mais recente, a menos que você já esteja nela, e exige parar todos os comandos do FCC que estiverem rodando. O terceiro reúne o diagnóstico que o projeto pede quando você abre um relatório de bug.

Se o `fcc-update` não existir ou falhar, tente de novo o comando de instalação, o mesmo bloco do passo oficial. Se um modelo de servidor local não aparecer no seletor, clique em Refresh models no Admin para atualizar a lista.

Para desinstalar, o README pede parar todo comando do FCC em execução e fechar os apps de editor e desktop conectados. A remoção tira o Free Claude Code, o lançador de desktop e os comandos, mantendo uv e Python, os agentes de código e os componentes RTK e Headroom.

- Rode o comando de versão para conferir o que está instalado, sem subir o servidor.
- Rode o comando de update com o servidor parado.
- Rode o comando de diagnóstico e cole a saída no relatório de bug.

```
fcc-server --version
fcc-update
fcc-doctor
```

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Erros comuns e cuidados

O único endereço oficial do FCC é o repositório Alishahryar1/free-claude-code, escrito no README. Comando copiado de repositório parecido ou de comentário em issue não entra na tua máquina: a advertência é do próprio projeto. A licença é AGPL-3.0-only, o que pesa se você for modificar e distribuir o FCC dentro de outra coisa.

A disponibilidade e os limites do plano grátis são controlados por cada provedor e podem mudar. O projeto declara seguir os termos de uso dos fornecedores e remover integrações que deixarem de ser permitidas, então uma fila de reserva montada hoje pode precisar de outro nome mês que vem. O número de 1,3 bilhão de tokens é o total anunciado pelo projeto para o mês, distribuído entre os provedores gratuitos, e não uma cota única de um fornecedor só.

A fila de reserva tem custo embutido: um pedido que falha pode alcançar e consumir uso de mais de um provedor antes de ser concluído. A redução de até 90% no consumo vem da afirmação do README sobre RTK e Headroom nos agentes suportados, e um agente pode seguir fora dela.

Por padrão o servidor só aceita conexão do próprio computador. Para usar de outro aparelho, máquina virtual ou container, abra Providers, entre em Runtime, ligue o Require API Authentication, defina um token próprio, coloque o Server Host em 0.0.0.0 e clique Apply. Sem navegador nessa máquina, inicie o servidor uma vez, pare, acrescente as linhas abaixo ao arquivo de configuração em `~/.fcc/.env`, substituindo as que já estiverem lá, e inicie de novo. A condição que vem junto é dura: quem alcançar a porta com o teu token usa as suas chaves de provedor, e o painel continua disponível só no computador que roda o FCC.

- Esquecer o Save no cartão do provedor deixa a chave fora do FCC; com várias chaves, o servidor usa a linha 1.
- Cliente aberto antes da configuração não vê o modelo novo: feche e abra de novo.
- No Linux, fechar a janela do terminal derruba o serviço.
- Provedor que não lista modelos exige o identificador completo digitado à mão.
- Na configuração da OpenAI API, a lista pode trazer IDs que não atendem pedido de código; escolha um de geração de texto.
- No Claude Desktop, fechar a janela sem encerrar o programa por completo trava o Connect.
- No Telegram, sem o número de usuário o bot ignora todo mundo.
- Escolher a chave errada na linha da fila de reserva manda o pedido para outra conta.

```
HOST = 0.0.0.0
PROXY_AUTH_ENABLED = true
ANTHROPIC_AUTH_TOKEN = <your own token>
```

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Glossário

- Proxy local: Programa que fica entre a tua ferramenta e os fornecedores, recebendo as chamadas numa porta do próprio computador.
- Harness: A ferramenta de código que conduz o trabalho, como o Claude Code, o Codex ou o Aider.
- Token: Unidade de texto que o modelo lê e escreve; o consumo do plano grátis é medido em tokens.
- Free tier: A faixa gratuita de um provedor, com limites e disponibilidade definidos por ele.
- Fallback: Modelo, provedor ou chave reserva, chamado quando a primeira tentativa falha.
- Chave de API: O valor que identifica a tua conta num provedor; o FCC guarda esse valor na pasta dele, no teu computador.
- OAuth: Entrada com a conta de um serviço, em vez de chave de API, caso do ChatGPT e do GitHub Copilot no painel.
- Effort (esforço de raciocínio): O quanto o modelo pensa antes de responder; cada família e cada linha da fila pode ter o seu.
- Streaming: Resposta que chega em pedaços, texto por texto, em vez de um bloco único.
- Admin UI: O painel local de configuração do FCC, aberto no navegador a partir do log do servidor.
- Endpoint: O endereço onde um serviço aceita chamadas, como http://localhost:11434 no Ollama local.
- NIM: O serviço de modelos da NVIDIA, usado aqui como fornecedor grátis.
- ACP: O protocolo de agente usado pela integração do Claude Code no JetBrains.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Plano de 7 dias

As sete entradas abaixo só reparte os 13 passos que já existem, um pedaço por dia, para você terminar o dia com o servidor no ar e o registro dos limites na mão.

- Dia 1: Instale pelo bloco oficial no macOS, Linux ou Windows, marque o agente escolhido e ative `RTK + Headroom`; termine com `fcc-server` rodando e o painel aberto.
- Dia 2: Crie a chave em build.nvidia.com/settings/api-keys, cole no cartão do NVIDIA NIM com Save e clique Apply no modelo padrão; confira o modelo ativo no painel.
- Dia 3: Rode `fcc-claude` no teu projeto e troque de modelo no seletor nativo durante uma tarefa real, sem reiniciar a conversa.
- Dia 4: Crie a chave em openrouter.ai/keys, salve no cartão do OpenRouter, escolha `open_router/openrouter/free` e reinicie o cliente para ele enxergar a novidade.
- Dia 5: Monte a fila de reserva em Model Config, com modelo, esforço e número de chave por linha; ajuste as quatro famílias e o `Default Effort` em Model Routing.
- Dia 6: Conecte o editor pela aba Integrations e recarregue o VS Code; na sequência, baixe um modelo no Ollama, suba o servidor local e clique Refresh models.
- Dia 7: Crie o bot em discord.com/developers/applications, preencha a aba Messaging com token, canais e pasta absoluta, e rode o teste da porta 8082; anote quantas vezes o limite apareceu no dia.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Para onde ir depois

- Leve o conjunto para a primeira tarefa chata do teu dia: migração de arquivo, teste quebrado ou relatório longo. Deixe o painel escolher o modelo por você e anote quantas vezes o limite apareceu.
- Rode a consulta da porta 8082 depois de cada mudança de chave, modelo ou fila, e trate lista vazia como sinal de provedor mal salvo.
- Abra o README oficial e teste o atalho da ferramenta de código que você usa fora do Claude Code, entre as 12 suportadas.
- Duplique uma linha de chave no mesmo provedor, arraste a ordem e confirme que a linha 1 é a que você quer que o servidor use primeiro.
- Consulte os termos de cada fornecedor grátis antes de contar com a cota dele num projeto com prazo, já que disponibilidade e limites podem mudar.
- Chame o servidor pelas quatro APIs num script teu, usando http://127.0.0.1:8082/v1 para clientes OpenAI e http://127.0.0.1:8082 para clientes Anthropic e Gemini.
- Confira a versão instalada com o comando de manutenção depois de cada atualização, antes de abrir um relatório de bug com o diagnóstico.

Fonte: <https://github.com/Alishahryar1/free-claude-code>

## Além do vídeo

- O FCC também atende pelo navegador, com sessões nativas de Code multi-harness e multi-modelo.
- Os aplicativos desktop suportados vão além do Claude Desktop: o README lista Codex App e DeepSeek Desktop, e pede abrir o app da DeepSeek uma vez antes de conectar.
- A página do repositório marca 1.345 commits, 12,8 mil forks e 537 pessoas acompanhando o projeto.
- O repositório se apresenta em Python 3.14 com uv como gerenciador de pacotes, Pytest nos testes, Ruff na formatação, Pyrefly na checagem de tipos e Loguru nos logs.
- No Vertex AI a entrada usa Application Default Credentials em vez de chave de API, com `VERTEX_PROJECT_ID` preenchido e `VERTEX_LOCATION` saindo do padrão global quando necessário.
- Chaves da Anthropic que cobrem vários workspaces pedem também `ANTHROPIC_WORKSPACE_ID`.
- No Azure OpenAI, a base espera o endpoint v1 completo do recurso e a implantação precisa aceitar Chat Completions; um nome de implantação que não apareça no menu entra como slug de modelo personalizado.
- Amazon Bedrock exige a base na mesma região da chave, Cloudflare pede token e account ID juntos, e modelos locais com gate pedem chave da Hugging Face.
- A transcrição local, no PC que roda o FCC, aceita backend CUDA 13.0 na reinstalação.
- Migrações de região no Alibaba Cloud pedem o endpoint compatível da região escolhida, e a chave precisa ser da mesma região; as chaves do Coding Plan e do Token Plan da QwenCloud não são intercambiáveis.
