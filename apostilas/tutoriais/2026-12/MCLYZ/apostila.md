# Uma hora parada no Claude Code pode custar a sessão inteira de novo

_2026-12-14 · tutorial_

Esta apostila ensina a instalar duas extensões do Claude Code que tornam visível o gasto de uma sessão longa: a barra do savvy-progress, que separa o custo do turno do total da sessão e abre o painel de subagentes, e o Cache Tax, que pausa o envio de uma mensagem com cache frio e aquece a sessão enquanto você se afasta. Você vai entender por que o cache esfria e quanto isso custa. No fim, saberá instalar cada mod, ler os dois custos, aquecer a sessão com /keepwarm e comparar uma janela quente com uma fria.

## O que você terá no fim

Ao terminar, você terá duas extensões do Claude Code instaladas no terminal. A primeira é uma barra de custo, fixa acima do prompt, que mostra quanto o último turno gastou e quanto a sessão inteira já custou. A segunda é uma trava que intercepta a mensagem antes de ela sair quando o cache está frio, mostrando quantos tokens e quantos dólares ela vai custar.

Com isso, você vê o gasto de turno e sessão e, antes de um cache frio, a estimativa de reescrita. Também aprende a abrir o painel de subagentes e a manter o cache quente por uma janela que você escolhe antes de sair da mesa.

## Como isso funciona

Enquanto você conversa com o Claude Code, a conversa fica guardada numa memória temporária chamada cache. Com o cache quente, o modelo não precisa reler a conversa inteira do zero a cada mensagem nova. Esse cache tem prazo. Quando ele expira, esfria, e a próxima mensagem obriga o modelo a reler todo o histórico. Na assinatura incluída, o prazo padrão é de uma hora. Em API, em crédito de uso ou em provedor de nuvem, o padrão é de cinco minutos, a menos que você configure outro valor.

O custo é medido em tokens. Token é cada pedaço de texto que o modelo lê e cobra. Por isso, uma frase curta enviada depois de um intervalo longo pode carregar a conversa inteira junto. O custo de uma mensagem depende do tamanho do histórico que ela arrasta, e não só do que você digitou. Esse é o gasto invisível que as duas extensões tornam visível.

Um mod é um pedaço de código que roda dentro do Claude Code e reage aos eventos da ferramenta. Um evento é um sinal que o Claude Code dispara a cada ação do agente, como ler um arquivo ou rodar um comando. O mod escuta esses sinais e responde a eles: pode mudar a tela, criar um painel ou barrar uma ação. Na maioria dos casos, a resposta é código fixo, que não chama a IA de novo e, por isso, não gasta tokens extras.

Na prática, o que muda é que o gasto deixa de ser uma surpresa. A barra mostra o custo do turno e o total da sessão. A trava avisa antes de uma mensagem cara sair. E o aquecimento mantém o cache vivo enquanto você se afasta.

## Antes de começar

Você precisa do Claude Code na versão 2.1.287 ou mais nova, aberto em um terminal, com uma sessão de trabalho em andamento. Os mods vêm ativados por padrão nessas versões.

Se você tinha definido a variável CLAUDE_CODE_ENABLE_FUNCTION_HOOKS, pode removê-la. As versões atuais do Claude Code a ignoram.

Antes de instalar a barra, confira se a versão antiga do mesmo mod, savvy-progress@claude-kit, ainda está instalada. As duas registram as mesmas ferramentas, por isso desative a antiga primeiro.

Fonte: <https://github.com/Solutionmax/savvy-progress>

## Passo 1: Instale a barra de custo

A barra fica sempre visível. Durante um turno, ela mostra o andamento, como Working 0:22. Em repouso, mostra Done, waiting for you. Os dois custos vêm com etiqueta: ↻ turn é o gasto desde a sua última mensagem, e Σ session é o total acumulado da sessão, com centavos.

1. Abra uma sessão do Claude Code no terminal. Resultado esperado: o prompt da sessão aparece.
2. No prompt da sessão, rode o comando abaixo. Resultado esperado: o Claude Code pede confirmação para adicionar o marketplace.
3. Responda y para adicionar o marketplace e escolha o escopo da instalação. Resultado esperado: o savvy-progress fica instalado.
4. Olhe a parte de cima do prompt. Resultado esperado: uma linha fixa mostra o nome Claude, a barra do turno e os dois custos ao lado.
5. Se a linha não aparecer, veja se outra versão do mesmo mod continua ativa e desative a primeira, porque as duas registram as mesmas ferramentas.

```
/plugin install savvy-progress --marketplace Solutionmax/savvy-progress
```

Fonte: <https://github.com/Solutionmax/savvy-progress>

## Passo 2: Separe o turno do total da sessão

O turno e a sessão medem coisas diferentes. Ler só um dos números engana. O turno diz o que você gastou desde a última mensagem. A sessão diz o que ela acumulou. O total vem do próprio motor do Claude Code e é consultado de novo a cada resposta concluída, não é uma estimativa.

Um subagente não abre um turno novo. A notificação dele continua o turno atual. Por isso, trabalho paralelo e sua mensagem caem no mesmo turno, e a conta de um turno pode subir sem que você tenha mandado nada novo.

1. Rode o comando abaixo no prompt. Resultado esperado: o comando mostra o total da sessão.
2. Compare esse valor com o Σ session da barra. Resultado esperado: os dois valores batem.
3. Mande uma nova mensagem e observe o ↻ turn. Resultado esperado: o contador do turno recomeça a cada mensagem nova.
4. Se a conta subir de repente, compare o ↻ turn com o Σ session. Resultado esperado: você consegue ver se o aumento veio do turno atual ou do acúmulo da sessão.

```
/cost
```

Fonte: <https://github.com/Solutionmax/savvy-progress>

## Passo 3: Abra o painel dos agentes

Cada subagente aparece como um bonequinho de caranguejo que anda enquanto trabalha. O cartão mostra o modelo, os passos, o contexto, o custo e o tempo de cada um. Quando um subagente fica três minutos ou mais sem sinal de vida, aparece a marca quiet com o tempo parado, como quiet 4m. Execuções com falha aparecem como ✗ n.

1. Em uma sessão com subagentes em uso, rode o comando abaixo. Resultado esperado: aparece um cartão para cada subagente.
2. Se o painel não desenhar, alargue a janela do terminal e rode o comando de novo. Resultado esperado: o painel aparece em qualquer largura, porque este comando abre o painel em qualquer tamanho de janela.
3. Deixe um subagente entrar em cena sem comando. Resultado esperado: o painel abre sozinho em 144 colunas ou mais.
4. Quando o último subagente terminar, o painel fecha cinco segundos depois. Se você abriu o painel com o comando com a sessão parada, ele fica aberto até você fechá-lo.

```
/agents-info
```

Fonte: <https://github.com/Solutionmax/savvy-progress>

## Passo 4: Deixe o travamento agir sozinho

![A mensagem é retida quando o contexto tem 50 mil tokens ou mais e o cache está frio.](figuras/07-passo-4-deixe-o-travamento-agir-sozinho.png)

_A mensagem é retida quando o contexto tem 50 mil tokens ou mais e o cache está frio._

O travamento fica no caminho de cada mensagem sua, antes de ela sair. A regra vale quando o contexto tem 50 mil tokens ou mais e o cache está frio. Nesse caso, a mensagem é retida, e a decisão de seguir é sua.

Este mod é instalado por outro caminho que o savvy-progress. Ele usa comandos no terminal, e não o comando de instalação dentro da sessão.

1. No terminal, rode os dois comandos abaixo, um depois do outro. O primeiro adiciona a fonte do pacote. O segundo instala o Cache Tax. Resultado esperado: os dois terminam sem erro.
2. Reinicie o Claude Code ou recarregue os plugins em uma sessão aberta. Resultado esperado: o Cache Tax passa a valer para as próximas mensagens.
3. Na próxima mensagem enviada com cache frio e 50 mil tokens ou mais de contexto, o envio para antes de sair. Resultado esperado: a tela mostra quantos tokens e quanto dinheiro aquela única mensagem custa.
4. Escolha o que fazer com a mensagem retida. Resultado esperado: ela só é reenviada se você confirmar.

```
claude plugin marketplace add karanb192/claude-code-mods
claude plugin install cache-tax@claude-code-mods
```

Fonte: <https://github.com/karanb192/cache-tax>

## Passo 5: Aqueça o cache antes de sair

O ping existe porque o cache tem prazo. Ao enviar um ping, o mod renova o cache de uma hora sem sujar o seu histórico. Assim, quando você volta, a conversa ainda está quente e você não paga a releitura inteira.

Ping custa tokens, inclusive com saída sem limite. Por isso, escolha uma janela que você espera cumprir de volta.

1. Antes de levantar da cadeira, rode o comando /keepwarm. Resultado esperado: o mod arma uma janela padrão de 6 horas.
2. Para outra duração, informe o tempo depois do comando, como /keepwarm 90m. Resultado esperado: a janela tem o tempo que você escolheu.
3. Se você não rodar nada, o modo automático arma uma janela de 3 horas depois de uma reescrita fria paga. Resultado esperado: o aquecimento começa sem comando.
4. Depois de 50 minutos ociosos, o mod dispara um ping silencioso em um fork da sessão. Resultado esperado: o cache é renovado sem alterar o histórico da conversa.
5. Para parar antes do fim, rode /keepwarm off. Quando a janela acaba, o mod também desliga sozinho. Resultado esperado: o aquecimento para.

```
/keepwarm
/keepwarm 90m
/keepwarm off
```

Fonte: <https://github.com/karanb192/cache-tax>

## Exemplo completo

![No teste de 330 mil tokens, a estimativa foi de 6,61 dólares e a escrita de cache, de 6,28](figuras/09-exemplo-completo.png)

_No teste de 330 mil tokens, a estimativa foi de 6,61 dólares e a escrita de cache, de 6,28_

Em um teste com sessão de 330 mil tokens e cache expirado, o mod barrou a primeira tentativa de envio de uma linha curta de continuação. A estimativa exibida foi de 6,61 dólares para reescrever o contexto. O processamento só aconteceu depois que o reenvio foi confirmado. Nesse momento, a escrita de cache registrou 6,28 dólares, e a janela de aquecimento automático de 3 horas ficou armada.

A conta é grande porque o histórico inteiro é relido. A frase curta quase não pesa. O que pesa é o contexto que ela arrasta junto. Por isso, a estimativa aparece antes da cobrança e você decide se reenvia.

Esses valores são calculados a preço equivalente de API. Não são cobranças extras na assinatura.

Fonte: <https://github.com/karanb192/cache-tax>

## Teste de pronto

O teste compara duas janelas do mesmo projeto, uma aquecida e outra sem aquecimento. Ele mostra, com preço, a diferença entre as duas.

- [ ] Abra duas janelas do Claude Code no mesmo projeto. Aqueça uma delas com /keepwarm antes de sair. Deixe a outra parada sem aquecimento.
- [ ] Ao voltar, mande em cada janela só uma linha curta de continuação. Na janela sem aquecimento, o envio para antes de sair, com a estimativa de tokens e de dólares na tela.
- [ ] Confirme o reenvio na janela sem aquecimento e rode /cost. Resultado esperado: o total da sessão só muda depois da confirmação.
- [ ] Rode /cost na janela aquecida e compare com a outra. Resultado esperado: os dois totais aparecem lado a lado, com a diferença em valor.

## Erros comuns e cuidados

- A barra não aparece: veja se outra versão do savvy-progress continua ativa. As duas registram as mesmas ferramentas, então apenas uma deve ficar ativa.
- O painel não desenha: o painel que o mod abre sozinho só desenha em terminal de 144 colunas ou mais, ou de 110 colunas depois que você o abriu manualmente. Abaixo disso, um aviso aparece uma vez. O comando /agents-info abre em qualquer largura.
- As figuras com ≈ na barra de agentes e no painel são estimativas, feitas a partir de contagens de tokens e de uma tabela de preços embutida. Não são fatura. Já o custo do turno e o total da sessão na primeira linha vêm do motor do Claude Code.
- O cache de uma hora é o padrão na assinatura incluída. Em API key, crédito de uso ou provedor de nuvem, o padrão é de cinco minutos. Nesses casos, defina promptCacheTtl como 1h. Sem isso, a janela de 50 minutos não protege um cache de cinco minutos.
- Ping custa tokens. Escolha uma janela que você espera cumprir de volta.
- A pausa só acontece a partir de 50 mil tokens de contexto. Abaixo disso, o envio segue sem parada.
- Se o diálogo de confirmação for fechado sem resposta, a trava recusa uma vez e o reenvio passa. Quem decide o reenvio é você, sempre que o diálogo aparecer.
- O savvy-progress é instalado dentro da sessão, com /plugin install. O Cache Tax é instalado no terminal, com os dois comandos do Passo 4. Não misture os dois caminhos.

## Glossário

- Cache: memória temporária da conversa que evita reler o histórico inteiro a cada mensagem.
- Cache quente: cache ainda válido, com a conversa pronta para ser reaproveitada.
- Cache frio: cache que expirou. A próxima mensagem obriga a reler o histórico inteiro.
- Reescrita fria: custo de gravar o cache de novo depois que ele expirou.
- Token: pedaço de texto que o modelo lê e cobra.
- Mod: código que roda dentro do Claude Code e reage aos eventos da ferramenta.
- Evento: sinal que o Claude Code dispara a cada ação do agente, como ler um arquivo ou rodar um comando.
- Subagente: trabalhador que roda em paralelo dentro da sessão.
- Turno: o trabalho de uma resposta, contado desde a sua última mensagem.
- Ping: envio silencioso que renova o cache sem alterar o histórico.
- Fork: cópia da sessão usada para enviar o ping.
- Marketplace: catálogo de onde um plugin é instalado.

## Plano de 7 dias

- Dia 1: instale a barra de custo com o comando do Passo 1.
- Dia 2: confira o total da sessão com /cost, como no Passo 2.
- Dia 3: abra o painel com /agents-info, como no Passo 3, em uma sessão com subagentes.
- Dia 4: instale o Cache Tax com os dois comandos do Passo 4.
- Dia 5: use /keepwarm antes de uma pausa, como no Passo 5.
- Dia 6: faça o teste de pronto com as duas janelas.
- Dia 7: releia os cuidados e refaça o teste em uma sessão de trabalho real.

## Para onde ir depois

- Use a barra e o /cost em uma sessão longa de trabalho real e compare o total com o que você esperava gastar.
- Antes de qualquer pausa longa, rode /keepwarm e escolha a janela pelo tempo que você espera ficar fora.
- Explore as opções de cor e de clima da barra do savvy-progress e ajuste a barra ao seu gosto.
- Sempre que o travamento aparecer, leia a estimativa antes de confirmar o reenvio.

## Além do vídeo

- Ajustes de cor, idioma e clima da barra do savvy-progress, e a previsão do tempo que ela pode mostrar.
- Opções de configuração do Cache Tax: aquecimento automático, forma de exibição, limite de gasto com pings e comportamento em execuções sem interface.
- Guarda por limite de plano do Cache Tax, que decide com base nos limites reportados pelo Claude Code em vez do preço de lista.
- Versão do Cache Tax como hook, com contagem regressiva na linha de status do terminal.
- Claude Skins (hellosverre/claude-skins): ícones, cartões e temas visuais para o Claude Code.
- Roteamento de modelo com um modelo de porteiro para escolher skills e o modelo de cada tarefa.
- Índice de mods do marketplace claude-code-mods e a página de mods com placar de classificação.
