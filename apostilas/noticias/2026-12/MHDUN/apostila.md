# Antigravity coloca seus agentes de IA na tela do celular

_2026-12-24 · noticia_

O Google lançou em 21/12/2026 o Antigravity como app nativo de Android, iPhone e iPad, levando para o celular a central de controle dos agentes de IA: construir numa máquina local ou num ambiente remoto, ver o progresso ao vivo e guiar o agente em tempo real. Esta apostila desdobra cada peça desse anúncio, painel unificado, avisos por push, modos de permissão, switcher da Home, Remote Agents, Remote Control, plugin do Google Cloud, marketplace de plugins, revisão de código e layouts de tela grande. Depois de ler, você sabe instalar com o tipo de conta certo, configurar o modo Request Review, distinguir o que roda na nuvem do que roda na estação pareada, revisar um diff e aprovar ou negar um comando de terminal pelo celular. Você também sabe onde estão os limites: notificações que dependem do sistema, versões mínimas por tipo de conta, cota de 10 apps no Cloud Run, funções remotas que só entram com liberação do administrador e o que continua exclusivo do desktop ou da CLI.

## O que foi anunciado

Em 21/12/2026 o Google passou a oferecer o Antigravity como app nativo em Android, iPhone e iPad. O anúncio oficial descreve o produto como central de controle para gerenciar agentes: construir localmente ou remotamente, acompanhar o progresso ao vivo e guiar o agente em tempo real no celular. Agente é o programa que executa uma tarefa em etapas, sozinho, enquanto você faz outra coisa.

O desenho do app se apoia em três pontos declarados no anúncio: visibilidade tranquila, decisão rápida com uma mão e revisão confortável. A promessa não é refazer o IDE no celular, e sim manter o ciclo de trabalho aberto quando você sai da mesa: ver o que cada agente fez, responder às perguntas que ele faz e dar ou negar a autorização que ele espera.

Isso muda a natureza do acompanhamento. No desktop, você vigia a execução porque está diante dela. No celular, o desenho inverte a lógica: o sistema só deve chamar sua atenção quando há algo que depende de você, e o resto fica disponível para consulta quando você abre o app.

Fonte: <https://antigravity.google/blog/antigravity-mobile/>

## Como usar esta lista

As seções a seguir são as partes do anúncio, uma por vez, com o nome que o produto usa. Elas servem tanto para quem já opera o Antigravity no desktop ou na CLI e quer continuar o trabalho de longe quanto para quem está decidindo se vale colocar agentes nessa rotina.

Cada item tem a mesma estrutura: O que é, para que serve, quando escolher e, na lista de pontos, a tecnologia envolvida e o caminho de partida. Nada aqui substitui a decisão de o que rodar: o app abre a janela e traz o resultado, mas o recorte do que é seguro automatizar continua sendo seu.

Leia na ordem se você nunca abriu o produto, porque os conceitos se acumulam: thread, corrida, painel, modo de permissão, origem da execução. Se já usa, comece por "Remote Control" e "Instalar e parear", que concentram os requisitos de versão e de conta.

Fonte: <https://antigravity.google/docs/mobile/overview/>

## Por onde começar

A sequência abaixo é a entrada mais conservadora: você reduz a autonomia do agente, aumenta a sua visibilidade e só depois solta o trabalho. Ela usa apenas o que o guia mobile descreve como configuração inicial e o que o painel oferece como filtro.

1. Ative as notificações no sistema: No primeiro acesso o guia orienta habilitar as notificações durante a configuração, ou depois, nos ajustes do aparelho. Resultado esperado: o celular passa a chamar você quando um agente trava ou termina, inclusive com a tela bloqueada.
2. Escolha o modo de permissão Request Review antes de lançar a tarefa. Resultado esperado: as ações relevantes voltam para a sua revisão antes de o agente seguir, em vez de rodar com a autonomia extra do modo Turbo.
3. Abra o painel e use os filtros do menu View options para deixar a tela só com a fila Needs you. Resultado esperado: na Home ficam apenas as corridas que aguardam uma decisão sua, e o que anda sozinho sai da frente.
4. Comece com uma tarefa pequena, num repositório de exemplo ou com dados fictícios. Resultado esperado: você inspeciona as alterações e o resultado do teste numa corrida de baixo risco, antes de autorizar comando de terminal ou publicação.

Fonte: <https://antigravity.google/docs/mobile/getting-started/>

## Painel unificado na abertura

O app abre direto num painel unificado, com as threads fixadas no topo. Thread é cada conversa de agente, com a tarefa e as respostas dentro dela; é a unidade que o painel organiza. O efeito prático é que você não navega por arquivos nem por abas ao abrir o app: navega por decisões pendentes.

O painel pode ser agrupado por Status, com os rótulos Pinned, Unread, Running e Idle, ou por Project, quando o que importa é separar por código e não por estado. A triagem descrita no anúncio é a mesma em qualquer agrupamento: o que precisa de entrada fica na frente, o que está rodando vem depois e o que terminou em segundo plano recua. Corrida pausada se destrava em segundos, o que faz do painel uma fila de trabalho e não um arquivo de log.

Um detalhe que evita confusão: Needs you e Archived são filtros do menu View options, não os únicos rótulos da interface. Quem espera sua decisão tem prioridade visual, e o que anda sozinho tem menos destaque.

- Agrupamento por Status: Pinned, Unread, Running e Idle, para triagem por estado da corrida.
- Agrupamento por Project: A mesma fila, recortada por projeto.
- Filtros do menu View options: Needs you, para isolar o que espera ação, e Archived.
- Ponto de partida: Abra o app pela Home e aplique o filtro Needs you antes de entrar em qualquer corrida.

Fonte: <https://antigravity.google/docs/mobile/overview/>

## Dentro da corrida: follow-up e modos de permissão

Quando o aviso chega, você toca nele e entra na corrida do agente. A tela traz o passo a passo já executado e as perguntas de esclarecimento que o agente fez no caminho, o que permite entender o raciocínio em vez de reagir a um pedido solto.

Dali você pode mandar um follow-up, uma instrução extra enviada com a tarefa ainda rodando, sem reiniciar a execução. Isso importa porque o agente costuma se desviar por interpretação, não por capacidade: uma frase de correção no meio do caminho economiza a corrida inteira.

As aprovações dependem do modo de permissões, e esse é o ponto que mais gera expectativa errada. No Request Review, você revisa as ações relevantes antes de o agente seguir. O padrão descrito para as execuções Remote novas é o Turbo, que concede mais autonomia ao agente. Portanto, não conte com aprovação obrigatória para toda ação importante: confira em qual modo a corrida foi lançada antes de assumir que ela vai te chamar.

- Entrada pela notificação: O alerta nativo abre direto a conversa daquela corrida.
- Seguimento: Leitura do passo a passo executado e resposta às perguntas de esclarecimento.
- Ajuste de rota: Envio de follow-up com a tarefa ainda em execução.
- Guarda: Definição do modo de permissões, Request Review para revisar antes, Turbo como padrão das novas execuções Remote.

Fonte: <https://antigravity.google/docs/mobile/getting-started/>

## Switcher da Home: All devices, Remote Agents e Remote Control

Um projeto pode estar na sua máquina ou numa máquina longe de você. O switcher no topo da Home coloca, no mesmo lugar, as máquinas pareadas e os ambientes remotos, deixando claro onde cada tarefa roda. No iPhone e no Android a troca é de um toque entre três visões: All devices, Remote Agents e Remote Control.

Vale entender o que essa unificação não é. Não existe transferência automática do processamento local para a nuvem: são execuções diferentes, com origens diferentes, e o switcher serve justamente para distingui-las. Uma corrida que começou na sua máquina continua na sua máquina, com as dependências dela.

Tratar a origem como informação visível é o que torna o resto previsível. Se a tarefa está no ambiente gerenciado, o que limita é o plano e a infraestrutura do provedor. Se ela está na estação pareada, o que limita é a sua máquina: se ela dorme, o trabalho para.

- All devices: Visão conjunta de máquinas pareadas e ambientes remotos.
- Remote Agents: Execução no ambiente isolado e gerenciado pelo Google, sem o computador local.
- Remote Control: Operação da máquina pareada, que precisa estar disponível.
- Ponto de partida: Confirme no switcher a origem da corrida antes de julgar velocidade, custo ou disponibilidade.

Fonte: <https://antigravity.google/docs/mobile/overview/>

## Remote Agents

Com o Remote Agents você não precisa do notebook aberto. A tarefa roda num ambiente isolado e gerenciado pelo Google, e o trabalho continua sem o computador local参与 participação da sua máquina. É o modo pensado para lançar antes de sair e deixar andando.

A disponibilidade vai até o plano Free pessoal e passa pelos planos Google AI Plus, Pro e Ultra, cada um com limites e acesso a modelos próprios. Em conta de trabalho elegível, o Hosted remote agents precisa ser habilitado pelo administrador e vem desligado por padrão, o que explica por que duas pessoas com o mesmo app veem coisas diferentes.

A ressalva que precisa ficar clara: Não há garantia de duração ilimitada nem de conclusão automática. O modo remove a dependência da sua máquina, não remove a necessidade de você conferir o resultado. Dentro do app aparecem o preview do aplicativo e o do browser, então dá para ver o resultado nascendo enquanto o agente trabalha, o que é a sua melhor evidência intermediária.

- Ambiente: Isolado e gerenciado pelo Google, sem uso do computador local.
- Planos: Disponível até no Free pessoal, além de Google AI Plus, Pro e Ultra, com limites e modelos conforme o plano.
- Conta de trabalho: Hosted remote agents habilitado pelo administrador, desligado por padrão.
- Evidência: Preview do aplicativo e preview do browser dentro do app.
- Ponto de partida: Lance uma tarefa curta e confirme no switcher que a origem é Remote Agents antes de fechar o app.

Fonte: <https://antigravity.google/docs/remote-agents/?tab=mobile>

## Remote Control

Quando o build é pesado, ele fica na estação de trabalho e você continua dirigindo do celular. O Remote Control pareia o app com o Antigravity desktop ou com a CLI, a versão de terminal do programa, e funciona em macOS, Windows, Linux e Googlebook. O canal é WebRTC criptografado, sempre na mesma conta Google elegível.

A condição estrutural é o host: A máquina pareada precisa ficar ligada, online e sem suspensão. Diferente do Remote Agents, aqui não há ambiente gerenciado segurando a execução: o app é uma janela de controle sobre algo que está rodando no seu hardware. O guia oficial descreve a ativação do Remote Control e o pareamento por QR.

As versões mínimas variam por tipo de conta, e é o requisito que mais derruba tentativa de pareamento. Na conta pessoal, o pedido é desktop 2.11.0+ e CLI 1.1.18+. Na conta de trabalho elegível, desktop 2.40.0+ ou CLI 1.5.28+. No Googlebook, a versão é 2026.11.30+.

- Compatibilidade: MacOS, Windows, Linux e Googlebook.
- Transporte: WebRTC criptografado, na mesma conta Google elegível.
- Pré-requisito de host: Ligado, online e sem suspensão durante a sessão.
- Mínimo em conta pessoal: Desktop 2.11.0+ e CLI 1.1.18+.
- Mínimo em conta de trabalho elegível: Desktop 2.40.0+ ou CLI 1.5.28+.
- Mínimo no Googlebook: 2026.11.30+.
- Ponto de partida: Ativar o Remote Control no host e parear por QR, conforme o guia oficial.

```
https://antigravity.google/docs/remote-control/?tab=mobile
```

Fonte: <https://antigravity.google/docs/remote-control/?tab=mobile>

## Google Cloud: Antigravity Apps plugin

O alcance dos agentes também chegou a outros aplicativos. O Google Cloud: Antigravity Apps plugin é documentado para as contas pessoais Google AI Pro e Ultra e permite publicar até 10 apps sem custo no Starter Tier do Cloud Run, com domínio .cloud.run. O ganho é tirar o ciclo de implantação do navegador e colocá-lo dentro do fluxo do agente.

O recorte importa: O número de 10 apps vale dentro dessa configuração específica, no Starter Tier, e o domínio .cloud.run é o endereço dessa faixa. Fora dela, o uso pode ter cobrança. Não é implantação ilimitada, e o texto do plugin não autoriza concluir que publicar do celular seja mais barato ou mais simples do que o fluxo normal do Cloud Run.

Quando escolher: Quando você quer que um protótipo publicado exista e possa ser visto, sem configurar projeto, serviço e domínio à mão. Antes de autorizar a implantação, confirme em qual plano está a conta que vai receber a cobrança.

- Publicação: Até 10 apps sem custo no Starter Tier do Cloud Run.
- Endereçamento: Domínio .cloud.run.
- Contas: Documentado para contas pessoais Google AI Pro e Ultra.
- Limite: Fora dessa configuração, o uso pode ter cobrança; não é implantação ilimitada.

Fonte: <https://antigravity.google/docs/plugins/?tab=mobile>

## Marketplace de plugins

O marketplace de plugins coloca o agente para trabalhar em aplicativos como Gmail, Google Docs, Sheets e Slides. A utilidade concreta é o agente sair do repositório e operar os documentos onde a informação de trabalho já mora, em vez de exigir que você copie contexto para dentro do prompt.

Cada conexão OAuth é uma autorização separada, e nos Remote Agents esses plugins OAuth são exclusivos de conta pessoal. Na prática, o agente só enxerga o que você conectou, e só nas contas onde aquele tipo de plugin existe. Isso é ao mesmo tempo o freio de segurança e a fonte da confusão mais comum: esperar que um plugin apareça numa conta de trabalho onde ele não está disponível.

Antes de confiar no resultado, releia quais conexões foram aceitas. Uma tarefa que pede um dado de planilha precisa de autorização ativa para aquele app.

- Aplicativos suportados mencionados: Gmail, Google Docs, Sheets, Slides e outros.
- Modelo de acesso: Plugins OAuth, com autorização da respectiva conexão.
- Restrição: Nos Remote Agents, os plugins OAuth são exclusivos de conta pessoal.
- Ponto de partida: Autorize uma conexão por vez e confirme que ela aparece antes de lançar a tarefa.

Fonte: <https://antigravity.google/docs/plugins/?tab=mobile>

## Revisão de código no celular

Para quem escreve código, cada corrida do agente pode ser revisada do começo ao fim. Você conecta repositórios do GitHub aos agentes remotos usando a conta Google pessoal e abre tarefas em projetos que já existem. O progresso aparece em checklist, e não em log cru, o que torna a leitura viável numa tela pequena.

A tela mostra o diff: A comparação linha a linha entre o código de antes e o de depois, com destaque de sintaxe, junto das edições de arquivo e do resultado dos testes. Plano e documento abrem em tela cheia, com marca-texto e comentário inline, o que permite anotar a revisão em vez de só aprovar. Você aprova ou nega o comando de terminal ali mesmo, inclusive o pre-push check, no Android e no iPhone.

O limite de escopo precisa estar na conta: O editor completo do IDE, a árvore de arquivos, o terminal interativo e a interface Git ficam no desktop ou na CLI. O celular é estação de decisão e revisão, não o ambiente de edição. E aprovar um comando ou o pre-push check não garante que todos os testes passaram nem que o código foi publicado: é autorização para aquele passo, não veredito sobre o resultado final.

- Conexão: Repositórios do GitHub ligados aos agentes remotos com conta Google pessoal.
- Progresso: Checklist legível no lugar de log bruto.
- Revisão: Diff linha a linha com destaque de sintaxe, edições de arquivo e resultado dos testes.
- Decisão: Aprovar ou negar comando de terminal e pre-push check no Android e no iPhone.
- Comentário: Plano e documento em tela cheia, com marca-texto e comentário inline.
- Fora do celular: Editor completo do IDE, árvore de arquivos, terminal interativo e interface Git.

Fonte: <https://antigravity.google/docs/remote-agents/?tab=mobile>

## Layout para dobrável, tablet e iPad

Em telas pequenas, o app entrega um layout de uma mão, feito para conferências rápidas, com notificações nativas que entram direto na thread quando alguém precisa responder. É o modo em que você destrava uma corrida no corredor, não o modo em que se faz revisão demorada.

Em telas maiores, o layout se expande para workspace lado a lado: a conversa acompanha a corrida, e plano, arquivo ou diff abrem ao lado, sem perder seu lugar. No Android, a demonstração oficial vai da leitura de uma mão no Pixel 11 Pro ao Pixel 11 Pro Fold aberto como workspace, com o diff de código destacado ao lado da thread ativa. No iOS e no iPadOS, a escala vai do uso de uma mão no iPhone 18 Pro às vistas divididas no iPhone Duo aberto e no iPad Pro.

Esses cinco aparelhos são exemplos da demonstração oficial: o layout em duas áreas se adapta a dobráveis abertos e tablets compatíveis, e não só a eles. O piso de compatibilidade é Android 14, ou API 34, e iOS 26 ou iPadOS 26.

- Uma mão: Layout focado do app para check-ins rápidos e notificação que abre a thread.
- Duas áreas: Conversa de um lado, plano, arquivo ou diff do outro.
- Exemplos da demonstração: Pixel 11 Pro, Pixel 11 Pro Fold, iPhone 18 Pro, iPhone Duo e iPad Pro.
- Requisito mínimo: Android 14/API 34 ou posterior.
- Requisito mínimo: IOS 26 ou iPadOS 26 ou posterior.

Fonte: <https://antigravity.google/docs/mobile/overview/>

## Os números do anúncio

Os números abaixo funcionam como contrato de uso: cada um delimita uma expectativa diferente. Nenhum deles mede qualidade de resultado nem desempenho do agente, e é errado usá-los como comparativo entre planos ou entre modos de execução.

- 21/12/2026: data do anúncio do app nativo de Android, iPhone e iPad. Não informa disponibilidade em cada aparelho nem em cada país.
- 2 motivos de aviso: o agente travou ou o agente terminou. Enquanto a tarefa anda bem, nenhum push chega, desde que as notificações estejam habilitadas no sistema.
- 4 rótulos de Status no painel: Pinned, Unread, Running e Idle. São o agrupamento por estado, não a lista completa de opções da interface.
- 3 visões no switcher da Home: All devices, Remote Agents e Remote Control, com troca de um toque no iPhone e no Android.
- Até 10 apps sem custo no Starter Tier do Cloud Run, com domínio .cloud.run, pelo Google Cloud: Antigravity Apps plugin em contas pessoais Google AI Pro e Ultra. Fora dessa configuração, pode haver cobrança.
- Versões mínimas de Remote Control: Desktop 2.11.0+ e CLI 1.1.18+ em conta pessoal; desktop 2.40.0+ ou CLI 1.5.28+ em conta de trabalho elegível; Googlebook 2026.11.30+.
- 2 pisos de sistema operacional: Android 14/API 34 e iOS 26/iPadOS 26.
- 4 faixas de plano para Remote Agents: Free pessoal, Google AI Plus, Google AI Pro e Google AI Ultra, cada uma com limites e acesso a modelos próprios.

Fonte: <https://antigravity.google/blog/antigravity-mobile/>

## Um ciclo completo na prática

Imagine que você lança, do celular, uma tarefa pequena de ajuste de documentação num repositório de exemplo, escolhendo o modo Request Review. A origem fica marcada no switcher como Remote Agents, então o notebook pode ficar fechado: a execução pertence ao ambiente isolado e gerenciado pelo Google, e você acompanha o progresso em checklist e pelos previews de aplicativo e browser.

Mais tarde chega um único push, porque o agente travou numa pergunta de esclarecimento. Você abre a corrida pela notificação, lê o passo a passo executado, responde à pergunta e manda um follow-up corrigindo o alcance da mudança. A tela mostra o diff com destaque de sintaxe e o resultado dos testes. Você nega um comando de terminal sugerido e autoriza o pre-push check.

O ponto da comparação está na economia de atenção: durante a parte que andava bem, o app não te chamou, e durante a parte que dependia de você, ele chamou com o contexto aberto. Isso é o desenho de visibilidade tranquila e decisão com uma mão funcionando, e não é garantia de execução: você ainda inspeciona as alterações e o resultado antes de autorizar qualquer publicação, e a edição fina continua no desktop ou na CLI, onde ficam o editor completo, a árvore de arquivos, o terminal interativo e a interface Git.

Fonte: <https://antigravity.google/docs/mobile/overview/>

## Instalar e parear

A entrada depende do tipo de conta e do país, e é onde mais gente para no meio do caminho. Antes de instalar, confirme qual conta você vai usar, porque as funções remotas em conta de trabalho só aparecem depois de uma liberação que vem desligada por padrão.

1. Confira a conta: Entre com conta pessoal do Google, com @gmail.com, ou com conta Workspace elegível, caso dos planos Gemini Team e do Google Workspace pay-as-you-go. A conta Gemini Enterprise fica fora do mobile. Resultado esperado: o app abre com o painel unificado.
2. Confira a região: Disponível onde o Google Antigravity é suportado, fora do EEE, do Reino Unido e da Suíça. Resultado esperado: o app aparece na loja e o login conclui.
3. Instale pela loja: Google Play no Android e App Store no iPhone e no iPad. Resultado esperado: o app nativo abre na Home com o switcher no topo.
4. Habilite as notificações: Durante a configuração, no primeiro acesso, ou depois, nos ajustes do aparelho. Resultado esperado: o alerta chega quando o agente trava ou termina, mesmo com a tela bloqueada, respeitando conectividade e permissões do aparelho.
5. Em conta de trabalho, peça a liberação: O Hosted remote agents precisa ser habilitado pelo administrador. Resultado esperado: os ambientes remotos aparecem na visão Remote Agents do switcher.
6. Para Remote Control, prepare o host: Verifique a versão mínima do desktop, da CLI ou do Googlebook, mantenha a máquina ligada, online e sem suspensão e pareie por QR. Resultado esperado: a máquina aparece na visão Remote Control do switcher.

```
https://play.google.com/store/apps/details?id=com.google.android.apps.antigravity
```

Fonte: <https://antigravity.google/docs/mobile/getting-started/>

## Cuidados

O primeiro risco é tratar o silêncio como progresso. O push dispara por dois motivos, travou ou terminou, e a chegada do alerta depende de as notificações estarem ativadas no sistema, além da conectividade e das permissões do aparelho. Um aviso bloqueado por permissão é um aviso que não aconteceu.

O segundo é confundir os modos de execução. Remote Agents roda no ambiente gerenciado pelo Google; Remote Control opera a máquina pareada, que precisa ficar ligada, online e sem suspensão. Não existe migração automática do processamento local para a nuvem, e a tarefa que morreu com o notebook dormindo é exatamente a do segundo tipo.

O terceiro é superestimar o celular. Dif, resultado de teste, plano comentado e aprovação de comando estão no app; o editor completo do IDE, a árvore de arquivos, o terminal interativo e a interface Git continuam no desktop ou na CLI. E o quarto é o mais caro: aprovar um comando ou o pre-push check não é prova de que os testes passaram nem de que a publicação ocorreu.

- Modo de permissão: O padrão descrito para as novas execuções Remote é o Turbo, com mais autonomia do agente. Antes de confiar que a corrida vai pedir revisão, confirme se ela foi lançada em Request Review.
- Revisão humana: Inspecione alterações e resultados de teste no diff antes de autorizar comando de terminal ou publicação. A aprovação é um passo, não o veredito.
- Conta e região: Gemini Enterprise não é elegível para o mobile; funções remotas em conta de trabalho dependem de habilitação do administrador, desligada por padrão; no celular ficam fora EEA, Reino Unido e Suíça.
- Versão: Remote Control tem pisos diferentes por tipo de conta, desktop 2.11.0+ e CLI 1.1.18+ na pessoal, desktop 2.40.0+ ou CLI 1.5.28+ na de trabalho elegível e 2026.11.30+ no Googlebook. Sistema operacional mínimo é Android 14/API 34 e iOS 26/iPadOS 26.
- Custo: O limite de até 10 apps no Starter Tier do Cloud Run vale para o Google Cloud: Antigravity Apps plugin em contas pessoais Google AI Pro e Ultra; fora dessa configuração o uso pode ter cobrança.
- Escopo de garantia: Remote Agents não traz duração ilimitada nem conclusão automática, e cada plano tem limites e acesso a modelos próprios.
- Autorizações: Nos Remote Agents os plugins OAuth são exclusivos de conta pessoal e dependem de autorização por conexão; o agente só usa o que foi conectado.
- Fato e hipótese: É fato o que o anúncio e a documentação descrevem sobre disponibilidade, requisitos e comportamento do app. O desempenho de um agente específico em seu projeto não está declarado e continua sendo hipótese até você medir.
- Aparelhos citados: Pixel 11 Pro, Pixel 11 Pro Fold, iPhone 18 Pro, iPhone Duo e iPad Pro são exemplos da demonstração oficial, não a lista dos aparelhos compatíveis.

Fonte: <https://antigravity.google/docs/faq/#mobile-regional-availability>

## Glossário

- Agente: Programa que executa uma tarefa em etapas, sozinho, enquanto você faz outra coisa.
- Thread: Cada conversa de agente, com a tarefa e as respostas dentro dela.
- Corrida: Uma execução de tarefa do agente, que pode estar rodando, pausada ou concluída.
- Painel unificado: Tela de abertura do app, que agrupa as threads por Status ou por Project.
- Pinned, Unread, Running, Idle: Os rótulos de agrupamento por Status no painel.
- Needs you: Filtro do menu View options que isola as corridas aguardando sua ação.
- Archived: Filtro do menu View options para o que foi arquivado.
- Push nativo: Alerta do sistema que abre direto a conversa da corrida que precisa de você.
- Follow-up: Instrução extra enviada ao agente com a tarefa ainda rodando.
- Request Review: Modo de permissões em que você revisa as ações relevantes antes de o agente seguir.
- Turbo: Modo de permissões com mais autonomia para o agente, padrão descrito para as novas execuções Remote.
- Switcher: Seletor no topo da Home que alterna entre All devices, Remote Agents e Remote Control.
- Remote Agents: Execução em ambiente isolado e gerenciado pelo Google, sem o computador local.
- Remote Control: Operação, pelo app, de uma máquina pareada que precisa estar disponível.
- Host: A máquina pareada no Remote Control, que precisa ficar ligada, online e sem suspensão.
- CLI: A versão de terminal do programa, usada no lugar do aplicativo desktop.
- WebRTC: Protocolo de conexão em tempo real; no Remote Control, o canal é criptografado.
- Diff: Comparação linha a linha entre o código de antes e o de depois.
- Destaque de sintaxe: Coloração do código por função de cada parte, que facilita a leitura do diff.
- Pre-push check: verificação solicitada antes de enviar código, que você pode aprovar ou negar pelo celular.
- OAuth: Padrão de autorização que dá acesso a um aplicativo por conexão liberada.
- Starter Tier: Faixa inicial do Cloud Run, usada pela publicação de até 10 apps do plugin.
- Google Cloud: Antigravity Apps plugin: plugin que publica e gerencia apps direto do Antigravity.
- Workspace: Família de contas de trabalho do Google; algumas são elegíveis para o mobile.
- EEA: Espaço Econômico Europeu, região de exceção no acesso pelo celular.
- Preview do aplicativo e do browser: Mostradores do resultado dentro do app enquanto o agente trabalha.

Fonte: <https://antigravity.google/docs/mobile/overview/>

## Para onde ir depois

O próximo passo é transformar a leitura em duas corridas de teste comparáveis, porque a diferença entre os modos de execução só aparece quando você vê os dois em uso.

Depois de testar, leve o hábito para o seu trabalho real numa tarefa que você já costuma vigiar na mesa, mantendo o modo Request Review e as notificações ativadas. A partir daí, a decisão útil é quais etapas você delega com confiança e quais sempre voltam para revisão.

- Abra o guia mobile em https://antigravity.google/docs/mobile/getting-started/ e refaça a configuração de notificações e o primeiro pareamento com a conta que você vai usar.
- Rode uma corrida em Remote Agents com o notebook fechado e outra em Remote Control com a estação pareada, para sentir a diferença de disponibilidade entre os dois modos.
- Consulte as documentações de Remote Agents, Remote Control e plugins nas abas mobile antes de habilitar o modo Turbo em qualquer projeto.
- Pratique a revisão pelo diff: Entre numa corrida concluída, leia o resultado dos testes e negue um comando de terminal só para ver o efeito da recusa.
- Monte sua fila: Use o filtro Needs you como tela inicial do dia e trate o painel como lista de decisões, não como arquivo.
- Resolva o que ficou no desktop: Mantenha editor completo, árvore de arquivos, terminal interativo e interface Git na estação de trabalho, e decida o que entra na rotina móvel.

Fonte: <https://antigravity.google/blog/antigravity-mobile/>

## Além do vídeo

- Post relacionado no blog oficial: "Introducing Agent View in Antigravity CLI", de 17/12/2026, com 4 min de leitura.
- Post relacionado no blog oficial: "Autonomous codebase optimization with Antigravity and Gemini", de 3/12/2026, com 13 min de leitura.
- Post relacionado no blog oficial: "Bringing MCP Apps to Antigravity", de 24/11/2026, com 5 min de leitura.
- A descrição do painel no anúncio usa a expressão em inglês "mission control" para o papel do app.
- O anúncio informa "clear statuses" cobrindo o que precisa de entrada, o que está rodando e o que terminou em segundo plano, sem vincular essas três descrições aos rótulos Pinned, Unread, Running e Idle.
- No fim do post há QR codes para instalar pelo Google Play e para abrir a App Store no iPhone e no iPad.
- O rodapé do anúncio lista as superfícies do produto: Antigravity App, Antigravity CLI, IDE extensions e Antigravity SDK, além de formulário de e-mail para atualizações.
- O texto do anúncio cita a implantação, a gestão e o escala pelo plugin com a expressão "deploy, manage, and scale straight from Antigravity", em planos pessoais elegíveis.
- A leitura estimada do post de anúncio é de 2 min.
