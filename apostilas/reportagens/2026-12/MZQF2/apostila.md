# Hermes: o passo a passo fica pronto sem você explicar de novo

_2026-12-29 · reportagem_

O Hermes Agent, agente de código aberto da Nous Research, fecha um ciclo que poucos produtos de IA registram em arquivo: você pede, ele executa e ele escreve o passo a passo da própria execução, que volta ajustado na próxima vez. Esta apostila percorre as peças dessa máquina, memória com busca por texto, habilidades que se reescrevem sozinhas, agendador embutido, subagentes em paralelo, gateway de mensagens, backends de execução, instaladores, o alerta do antivírus no Windows e a importação de quem já usa outro assistente. Depois de ler, você sabe instalar o agente no Linux, no macOS, no WSL2 ou no Windows nativo, ligar um provedor de modelo, agendar uma tarefa recorrente em linguagem natural e conferir por conta própria se o binário que o antivírus marcou é o oficial. Você também sabe onde each comando é executado, qual resultado esperar e o que verificar antes de confiar no que o agente aprendeu.

## Como usar esta lista

O Hermes Agent é o agente de código aberto da Nous Research, apresentado pela empresa como um agente que cresce com o usuário: ele guarda preferências, busca nas próprias conversas antigas e transforma tarefas complexas em habilidades reutilizáveis. Um commit é uma alteração de código registrada, então o número mede esforço distribuído ao longo do projeto, não informa velocidade, preço nem qualidade do resultado que você vai obter.

A licença é MIT e qualquer pessoa pode ler as pastas. O repositório tem pastas como skills, persistence e session_rules, ao lado de interface de terminal, gateway de mensagens, provedores, ferramentas e testes. Isso importa na prática: o mecanismo que faz o agente melhorar está descrito em arquivo, e não numa caixa-preta que você precisa aceitar de boa fé.

As seções abaixo são as peças do produto, cada uma com o que faz, para que serve, quando escolher e por onde começar. Elas funcionam sozinhas, mas a ordem foi pensada para quem vai montar o ambiente do zero: memória e habilidades explicam por que o agendamento e os subagentes valem a pena, e instalação, Windows e antivírus vêm depois, quando você já decidiu experimentar.

Esta lista serve para quem tem tarefas que voltam toda semana com pequenas variações e quer reduzir o retrabalho de explicar o mesmo procedimento de novo. Ela não é um comparativo entre agentes: o que está aqui é o que a Nous Research publica sobre o Hermes, no repositório e na documentação oficial.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Por onde começar

Há três portas de entrada para o mesmo agente: o aplicativo de mesa, o terminal e os aplicativos de mensagem. Escolher a porta errada não quebra nada, mas atrasa, quem quer automação rodando sem janela aberta precisa do gateway, e quem só quer ver o agente pensando precisa do terminal.

1. Decida onde o agente vai morar: Aplicativo de mesa para macOS, Windows e Linux, ou terminal no Linux, no macOS e no WSL2. Resultado esperado: você tem um único lugar onde vai digitar os comandos desta apostila.
2. No terminal, rode o instalador de linha única que está no bloco abaixo, copiado exatamente como a documentação publica. Resultado esperado: Hermes instalado no terminal, e o comando hermes abrindo a conversa.
3. No Windows sem WSL2, use o instalador de PowerShell apresentado adiante. Resultado esperado: CLI, gateway, interface de terminal e ferramentas funcionando nativamente, sem Linux embutido.
4. Rode o assistente completo, o hermes setup, que configura tudo de uma vez. Resultado esperado: provedor e ferramentas resolvidos numa passada só, e a pergunta sobre importar dados de outro assistente aparecendo na tela.
5. Se você não quer colecionar chave de cada serviço, logo depois da instalação rode o comando que liga a assinatura da Nous Portal. Resultado esperado: login por OAuth, Nous como provedor e o portal de ferramentas ativo.
6. Termine com a checagem: O hermes doctor. Resultado esperado: a verificação roda e aponta o problema, se houver algum, antes de você culpar o modelo.

```
curl -fsSL https://hermesagent.com/install.sh | bash
```

Fonte: <https://hermesagent.com/docs/getting-started/installation>

## Memória: busca nas conversas antigas

O agente guarda o que você corrigiu e vai atrás disso na hora certa. Quando um assunto volta, ele revolve o histórico de sessões por texto usando o índice FTS5 e resume o trecho encontrado antes de responder. A consequência direta é que a pergunta de sempre não exige reexplicar contexto: o Hermes recupera o trecho certo e continua de onde parou, em vez de começar do zero e gastar janela de contexto com o que já foi dito.

Além da busca, o projeto descreve uma memória curada pelo próprio agente, com avisos periódicos para que ele registre o que aprendeu, e a modelagem dialética do usuário com Honcho, que constrói um modelo de quem usa o agente. Com isso, o modelo deixa de ser só um respondedor e passa a acumular um retrato do seu jeito de trabalhar.

Isso importa porque o custo real de usar um agente em trabalho recorrente não está na primeira tarefa, e sim em cada repetição dela. Sem memória, toda sessão recomeça do zero e você paga em tempo e em contexto o preço de explicar de novo. Com memória, o investimento da primeira conversa vira ativo.

Uma armadilha vale registrar: A busca é por texto no histórico guardado. Ela parte das palavras que efetivamente apareceram nas sessões, então um assunto nunca discutido não volta de jeito nenhum, e um assunto discutido com outra palavra pode escapar do trecho que o modelo ia resumir. A memória não é dedução, é recuperação.

- Onde ver isso funcionando: As sessões ficam na parte de persistência do projeto, a pasta persistence, separada das habilidades e das regras de sessão.
- O que conferir antes de confiar na resposta: se o trecho recuperado é da conversa certa, porque o resumo feito pelo modelo pode comprimir um detalhe que mudava a decisão.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Skills: o arquivo que se reescreve

Cada habilidade do Hermes vira um arquivo de texto que qualquer pessoa pode ler. O agente cria a habilidade sozinho depois de uma tarefa complexa, é a memória procedural do projeto, guardada em pastas que ele mesmo mantém. Procedural aqui quer dizer o como fazer: a ordem das etapas, onde entram os dados, o que precisa da sua aprovação antes de seguir. É diferente da memória de fatos, que guarda o que você prefere.

A parte que separa isso de um simples histórico é o ajuste contínuo: a habilidade se melhora durante o uso. Dá para resumir o ciclo em quatro momentos: a tarefa difícil aparece, o agente escreve o passo a passo, a próxima execução parte do arquivo, e o uso ajusta o arquivo de novo. Na semana seguinte, com a mesma tarefa voltando com uma mudança pequena, o caminho já está gravado, o ensino não fica só na conversa, fica num documento que continua lá.

Quando escolher esse caminho em vez de reaprovar tudo manualmente: quando a tarefa se repete com variação pequena e o procedimento é mais ou menos estável. Não serve para decisão que muda de critério toda vez, porque aí o arquivo registrado vira uma receita que atrapalha em vez de ajudar.

O padrão que organiza o arquivo é aberto: O Hermes é compatível com o agentskills.io, a especificação que qualquer ferramenta pode seguir. Uma skill, nesse padrão, é uma pasta com um arquivo SKILL.md contendo metadados, nome e descrição, no mínimo, e instruções de como executar a tarefa, podendo trazer junto scripts, material de referência e modelos. Isso significa que a habilidade que você acumulou não está presa a um só produto.

- Para ver o que o agente já aprendeu, use /skills; com o nome da habilidade depois da barra, você chama uma específica.
- Habilidades importadas do OpenClaw vão para uma pasta própria, ~/.hermes/skills/openclaw-imports/, separadas das criadas pelo Hermes.
- A regra de escrita das habilidades é o padrão aberto documentado em https://agentskills.io.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Cron interno: a tarefa roda no horário combinado

Além de criar habilidades, o Hermes pode rodar tarefas sozinho. Ele traz um cron interno, o agendador embutido no próprio agente, que roda a tarefa que você descreveu em linguagem natural no horário combinado e entrega o resultado no canal que você escolheu, em qualquer plataforma. Cron é o nome clássico do agendador de tarefas no Unix; aqui ele mora dentro do agente, e não no agendador do sistema operacional.

Você descreve a tarefa em frase normal, sem montar automação em tela separada, e o agente trabalha no seu lugar, sem você presente. Os exemplos que a própria documentação dá são os casos mais comuns de trabalho recorrente: relatório de manhã, cópia de segurança à noite e conferência da semana.

Por que isso muda algo para você: Automação fora de um agente exige duas coisas, a lógica da tarefa e a infraestrutura que dispara a lógica. Com o agendador embutido, a segunda parte desaparece. A tarefa que você descreve em linguagem natural é o que o cron roda no horário combinado.

O cuidado óbvio é que tarefa agendada é tarefa sem você olhando. Antes de deixar uma rotina rodando desacompanhada, confira o que ela toca, se precisa de aprovação sua em algum ponto e para qual canal ela entrega o resultado, um arquivo enviado para o canal errado é vazamento, não automação.

- O agendador aparece no repositório como a pasta cron, ao lado do gateway e das ferramentas.
- Endereço da documentação com o detalhamento do agendamento: https://hermesagent.com/docs.

Fonte: <https://hermesagent.com/docs>

## Subagentes: vários fluxos ao mesmo tempo

Quando a tarefa grande se divide, o Hermes abre subagentes: cópias isoladas dele mesmo, cada uma com seu fluxo de trabalho. Isolada quer dizer que cada subagente tem sua própria janela de contexto, então o trabalho de um não consome o espaço de atenção do outro. Eles trabalham ao mesmo tempo e trazem cada parte pronta, o que é o caminho natural quando uma tarefa tem frentes independentes, levantar dado, redigir, conferir, em vez de uma fila em que cada etapa espera a anterior.

No aplicativo de mesa, o caminho passa por Settings, Model e Subagents. Ali você escolhe provedor, modelo e limite, e fecha a rota em Apply. Essa tela é o que torna o recurso administrável: dá para colocar um modelo barato e rápido nos subagentes de busca e guardar o modelo mais caro para a etapa que decide, com limite definido antes da execução começar.

Quem escreve um pouco de Python tem outro caminho: um script chama as ferramentas do agente por RPC. RPC é a chamada de uma função que roda em outro processo, como se estivesse ali. O efeito é que cada etapa do pipeline deixa de gastar contexto, e a sequência inteira vira uma chamada só, a lógica fica no script, e o modelo entra apenas onde precisa decidir.

Escolha subagentes quando a tarefa tem partes paralelas e verificáveis, e escolha o script RPC quando a sequência é fixa e você já sabe quais ferramentas entram em cada passo. Nos dois casos, o ganho é o mesmo: menos contexto queimado com o que não exige julgamento.

- Onde configurar: No aplicativo de mesa, Settings → Model → Subagents, com Apply fechando a rota.
- Ferramenta de script: Chamadas de ferramentas por RPC a partir de Python, segundo o repositório do projeto.
- O que fica em aberto é quanto tempo se ganha de verdade: depende do limite e do modelo que você escolheu por subagente.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Gateway: um processo atende todos os canais

![Um único processo, o gateway, recebe e responde as mensagens de todas as plataformas.](figuras/07-gateway-um-processo-atende-todos-os-cana.png)

_Um único processo, o gateway, recebe e responde as mensagens de todas as plataformas._

O trabalho não fica preso numa janela do computador. O Hermes atende pelo Telegram, Discord, Slack, WhatsApp, Signal, e-mail e pelo terminal, e tudo passa por um gateway só, o processo que recebe e responde as mensagens em vez de um robô diferente por plataforma. Você começa uma análise no computador e continua do celular com a conversa no mesmo lugar, porque a continuidade é do agente, e não do aplicativo aberto.

Tem transcrição de recado de voz, então dá para ditar no caminho e conferir depois. Isso muda o formato do uso: instrução curta deixa de exigir teclado, o que é justamente o caso de quem acompanha uma rotina enquanto está fora.

Os comandos de conversa são os mesmos nas duas pontas, com algumas diferenças de entrada e saída. Em ambas, /new e /reset começam do zero, /model troca o modelo, /personality define o tom, e /compress e /usage cuidam do contexto. No terminal, você interrompe com Ctrl+C ou mandando outra mensagem; nas plataformas de mensagem, o caminho é /stop ou a própria mensagem nova.

Para colocar o agente nos aplicativos de mensagem, o ponto de partida é o hermes gateway. Para ligar um canal novo, o caminho documentado passa por hermes gateway setup e hermes gateway start, depois você manda uma mensagem para o robô e a conversa começa.

- /new ou /reset: conversa nova, nas duas pontas.
- /model [provider:model]: troca de modelo sem sair da conversa.
- /personality [name]: define o tom.
- /retry e /undo: refaz ou desfaz o último turno.
- /compress, /usage e /insights [--days N]: compacta contexto e mostra consumo.
- /skills ou /<skill-name>: lista e chama habilidades.
- /platforms no terminal e /status ou /sethome nas plataformas: estado do canal.
- Transcrição de recado de voz e continuidade de conversa entre dispositivos, conforme o repositório.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Os comandos do primeiro dia

Na tela, o mínimo para começar cabe em poucos comandos. Você digita hermes e a conversa abre no terminal. O hermes model escolhe provedor e modelo sem tocar em código, e a tela mostra qual está valendo; o hermes tools decide quais ferramentas entram. Quando algo trava, o hermes doctor roda uma checagem e aponta o problema, é o comando que evita trocar modelo por achismo quando a falha está na configuração.

O bloco abaixo é o da própria documentação, com o que cada linha faz. Copie e cole: rodar o doctor antes de reclamar do modelo costuma economizar uma tarde inteira.

Duas linhas merecem atenção extra: O hermes setup, que é o assistente completo e também o momento em que o agente pergunta se você quer importar dados de outro assistente, e o hermes update, que traz a versão mais recente.

```
hermes              # Interactive CLI — start a conversation
hermes model        # Choose your LLM provider and model
hermes tools        # Configure which tools are enabled
hermes config set   # Set individual config values
hermes config get   # Print individual config values
hermes gateway      # Start the messaging gateway (Telegram, Discord, etc.)
hermes setup        # Run the full setup wizard (configures everything at once)
hermes update       # Update to the latest version
hermes doctor       # Diagnose any issues
```

Fonte: <https://github.com/NousResearch/hermes-agent>

## Qualquer modelo, sem trocar código

![A assinatura da Nous Portal cobre 300 modelos ou mais, sem tocar em código.](figuras/09-qualquer-modelo-sem-trocar-codigo.png)

_A assinatura da Nous Portal cobre 300 modelos ou mais, sem tocar em código._

O Hermes aceita o modelo que você quiser: Nous Portal, OpenRouter, OpenAI, um endpoint seu e vários outros. Nada prende a um provedor só, e a troca de modelo é um comando, sem tocar em código. Para quem trabalha com IA, essa é a diferença entre um produto e um contrato: quando sai um modelo melhor, você aponta para ele e continua com a mesma memória, as mesmas habilidades e o mesmo gateway.

Quem não quer colecionar chave de cada serviço tem um caminho só: a assinatura da Nous Portal cobre 300 modelos ou mais e as ferramentas extras de busca, imagem, voz e navegador. São cinco contas que deixam de existir, modelo, busca web, geração de imagem, voz e navegador na nuvem, porque o portal de ferramentas roteia tudo pela mesma assinatura. Os provedores dessas ferramentas, conforme a documentação, são FAL para imagem, OpenAI para texto em voz e Browser Use para o navegador em nuvem.

O comando abaixo, rodado numa instalação recém-feita, faz três coisas de uma vez: autentica por OAuth, define a Nous como provedor e liga o portal de ferramentas. Para conferir o que foi ligado, a checagem é o hermes portal info.

Importante manter o recorte: O modelo continua sendo escolha sua. A assinatura não desliga o caminho de trazer sua própria chave por ferramenta, porque o portal é por backend, e não tudo ou nada. E o número de 300 modelos ou mais é a formulação da fonte, ela pode ser exatamente 300, então não serve como promessa de catálogo fechado.

- Trocar de provedor depois: /model [provider:model] dentro da conversa, ou hermes model fora dela.
- Escolher modelo avulso pela assinatura: /model <name>.
- Referência de integrações de provedor: Https://hermesagent.com/docs/integrations/providers.

```
hermes setup --portal
```

Fonte: <https://github.com/NousResearch/hermes-agent>

## Onde o agente mora: os seis backends de terminal

São seis backends de terminal embutidos: local, Docker, SSH, Modal, Daytona e Vercel Sandbox. Backend de terminal é o lugar onde o agente executa comandos: no disco local, num container, numa máquina remota pela rede ou num ambiente que a nuvem cria e desliga por você. Tem opção em container e opção apontando para outra máquina na rede, o que resolve dois problemas diferentes, isolar o agente do seu ambiente e dar a ele uma máquina que continua ligada quando você fecha o notebook.

Os plugins acrescentam backends, como o Singularity e o Apptainer, usados em clusters de computação científica. Isso importa quando o ambiente que você precisa já existe e não foi feito para um agente.

Daytona e Modal dão persistência serverless: o ambiente dorme quando ninguém usa e acorda na chamada, quase sem custo entre sessões. Dá para manter o agente num servidor alugado, um VPS de 5 dólares, ou num cluster de GPU. O recorte é necessário: a economia documentada é do ambiente parado, e o número de 5 dólares é o exemplo de destino citado pela fonte, não um preço do Hermes, o que você paga depende do provedor e do uso de modelo.

Existe ainda o caminho de pesquisa: A geração em lote de trajetórias e a compressão delas servem de dado para treinar a próxima geração de modelos que chamam ferramentas. Trajetória é o registro passo a passo de uma execução do agente; em lote, ele é produzido aos montes e depois comprimido para caber num conjunto de treino. O projeto se apresenta, nesse ponto, como pronto para pesquisa.

- Local: O agente executa na máquina onde está instalado.
- Docker: Execução em container.
- SSH: Execução apontando para outra máquina na rede.
- Modal e Daytona: Persistência serverless, com hibernação ociosa e despertar sob demanda.
- Vercel Sandbox: Ambiente de nuvem como backend.
- Plugins: Backends adicionais, como Singularity e Apptainer.
- Pastas do repositório que sustentam isso: Terminal_backends e docker.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Windows nativo: o instalador em PowerShell

No Windows o Hermes roda de forma nativa: CLI, gateway, interface de terminal e ferramentas funcionam sem o Linux embutido. Quem prefere o WSL2 pode usar o instalador de linha única do Linux e do macOS, que funciona lá também. A instalação nativa fica em %LOCALAPPDATA%\hermes; no WSL2, fica em ~/.hermes, como no Linux.

A instalação vem no comando de PowerShell que está no bloco abaixo. Ele deixa com o gerenciador PM a instalação de Python 3.14, Node.js, npm, pnpm, ripgrep e FFmpeg, dependências que o agente usa para rodar, executar scripts, buscar em arquivos e tratar áudio e vídeo. Se o Git não estiver no sistema, o instalador prepara o arquivo verificado do Git for Windows no depósito de ferramentas do Hermes, sem trocar o seu: nada no seu ambiente é substituído por baixo do pano.

Há um caminho separado para quem prefere pacote gerenciado: o Microsoft Store ou o arquivo .appinstaller, que instala o pacote MSIX assinado e registra a fonte de atualização, com propriedade de atualização própria. É a diferença entre o instalador de fonte, que cuida do ambiente, e o pacote, que cuida também de quem atualiza o quê.

Nas outras plataformas, o aplicativo de mesa cobre macOS, Windows e Linux. Antes de rodar qualquer instalador, confirme a versão do sistema.

- Onde rodar o comando: No PowerShell, como aparece na documentação.
- Resultado esperado: Hermes instalado, com CLI, gateway, TUI e ferramentas funcionando sem WSL.
- Dependência instalada pelo PM: Python 3.14, Node.js, npm, pnpm, ripgrep e FFmpeg.
- Sem Git no sistema: O Git verificado vai para o depósito de ferramentas do Hermes, e o seu continua intacto.
- Endereço do instalador: Https://hermesagent.com/install.ps1.

```
iex (irm https://hermesagent.com/install.ps1)
```

Fonte: <https://github.com/NousResearch/hermes-agent>

## Por que o antivírus marca o uv.exe

Nessa instalação o antivírus costuma marcar o uv.exe, o gerenciador de pacotes Python que vem junto, e a primeira reação de muita gente é apagar tudo. Vale entender o alarme antes de agir. O uv é um binário em Rust, escrito pela Astral, e ele não é assinado, é justamente esse o retrato que os motores de antivírus por aprendizado de máquina acusam: arquivo compilado, sem assinatura, que baixa e instala pacotes. A Astral não assina esse arquivo; ela publica o pacote e a attestation da release no repositório astral-sh/uv, que é a prova criptográfica de que aquele artefato saiu daquele repositório naquela execução de build.

A Nous trata o caso como alarme falso e mostra como conferir por conta própria, em vez de pedir confiança. A sequência do bloco abaixo faz o seguinte: instala o GitHub CLI, autentica, lê a versão do uv que está no seu disco, baixa o zip oficial dessa mesma versão, valida a attestation contra o repositório astral-sh/uv, descompacta e compara o hash do arquivo oficial com o hash do arquivo que o Hermes instalou.

Com Verification succeeded na checagem de attestation e True na última linha, o uv.exe do seu disco é o da release oficial. Se der diferente, o problema não é antivírus: é arquivo, e aí a saída é reinstalar e reconfira antes de criar qualquer exceção.

O bloco precisa do GitHub CLI autenticado e usa a versão do uv que está instalada para escolher o arquivo da release, então não adianta rodar a comparação com um número de versão digitado à mão, o script lê essa versão do próprio binário. Os relatórios de upstream sobre o comportamento do antivírus estão em https://github.com/astral-sh/uv/issues/13553.

```
# Install GitHub CLI if needed
winget install --id GitHub.cli

# Login to GitHub
gh auth login

# Run verification
$uv = "$env:LOCALAPPDATA\hermes\bin\uv.exe"
$ver = (& $uv --version).Split(' ')[1]
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$zip = "$env:TEMP\uv.zip"
Invoke-WebRequest "https://github.com/astral-sh/uv/releases/download/$ver/uv-x86_64-pc-windows-msvc.zip" -OutFile $zip -UseBasicParsing
gh attestation verify $zip --repo astral-sh/uv
Expand-Archive $zip "$env:TEMP\uv_x\" -Force
(Get-FileHash "$env:TEMP\uv_x\uv.exe").Hash -eq (Get-FileHash $uv).Hash

# If attestation says "Verification succeeded" and the last line prints True, you're good.
```

Fonte: <https://github.com/NousResearch/hermes-agent>

## Liberando a pasta do Hermes no antivírus

Se o arquivo foi confirmado como oficial no passo anterior, falta resolver o comportamento do antivírus, que isola o uv.exe em %LOCALAPPDATA%\hermes\bin e quebra a instalação em pedacinhos. A regra que importa aqui é uma só: a exceção é da pasta, não do hash. O Hermes atualiza o uv, o hash muda a cada versão, e uma exceção por arquivo deixa de valer: o antivírus pode voltar a isolar o uv.exe.

Por isso o caminho documentado libera a pasta bin do Hermes e nada além dela. Antes de criar a exceção, confira se o arquivo marcado está mesmo naquele diretório: alerta vindo de outro caminho é outro caso, e não se resolve com exceção.

1. Confirme antes: Rode a verificação do passo anterior e veja Verification succeeded com True na comparação de hash. Resultado esperado: o uv.exe do disco é o da release oficial.
2. No Windows Defender, abra o PowerShell como administrador e rode o comando do bloco abaixo. Resultado esperado: a pasta %LOCALAPPDATA%\hermes\bin fica fora da varredura de exclusão.
3. No Bitdefender, abra o console e crie uma exceção em Protection > Antivirus > Settings > Manage Exceptions apontando para a mesma pasta. Resultado esperado: o uv.exe para de ser movido para quarentena.
4. Rode o hermes de novo. Resultado esperado: A conversa abre, e o gerenciador de pacotes volta a funcionar.
5. Depois de uma atualização do Hermes, repita a checagem de hash. Resultado esperado: você confirma a nova versão em vez de assumir que o arquivo ainda é o de antes.

```
Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\hermes\bin"
```

Fonte: <https://github.com/NousResearch/hermes-agent>

## Importar o que você já tem

Quem já usa outro assistente pode trazer o que tem. A migração aceita OpenClaw, Claude Code, Codex CLI e Cursor. Na configuração inicial, o assistente pergunta se você quer importar e preseleciona o que encontra nas pastas conhecidas, instala o plugin agent-importers e roda a importação com prévia antes de mexer em qualquer coisa. Depois da instalação, o plugin é instalado uma vez por perfil, e a importação é um comando que você roda quando quiser.

Vêm as suas configurações, memórias e habilidades. No caso do OpenClaw, a lista publicada inclui ainda o SOUL.md como arquivo de persona, as memórias dos arquivos MEMORY.md e USER.md, os padrões de aprovação de comandos, as configurações de plataforma com usuários permitidos e diretório de trabalho, os arquivos de áudio do espaço de trabalho e as instruções do projeto AGENTS.md. Nada disso precisa ser reensinado do zero, e é aí que a importação economiza mais: ela traz o histórico que alimentaria as suas primeiras semanas de uso.

No OpenClaw, chaves de acesso só entram se você pedir, com a opção de migrar segredos, e mesmo assim dentro de uma lista permitida: Telegram, OpenRouter, OpenAI, Anthropic e ElevenLabs. A prévia existe para você ler antes de autorizar: ela mostra o que seria migrado sem tocar em nada.

O bloco abaixo é o caminho completo, copiado da documentação. A ordem correta é sempre a mesma: instalar o plugin, rodar a prévia, conferir a lista e só então importar. No OpenClaw, chaves de acesso só entram se você pedir. O mesmo caminho atende Codex e Cursor, sem a migração de chaves, que é só do OpenClaw.

- Pastas reconhecidas na configuração inicial: ~/.openclaw, ~/.claude, ~/.codex e ~/.cursor.
- As habilidades importadas do OpenClaw vão para ~/.hermes/skills/openclaw-imports/, separadas das que o Hermes cria.
- O plugin agent-importers é instalado uma vez por perfil.
- As instruções de projeto só migram com a opção de destino do espaço de trabalho.

```
hermes plugins install agent-importers
hermes import-agent openclaw --dry-run
hermes import-agent openclaw --migrate-secrets
hermes import-agent claude-code
```

Fonte: <https://github.com/NousResearch/hermes-agent>

## Um caso concreto: a conferência da semana

Imagine que toda segunda-feira você precisa conferir o que mudou no trabalho da semana, apontar o que travou e mandar um resumo para o time. Faça isso uma vez dentro do Hermes, com ele acompanhando, e a partir daí o caminho deixa de depender da sua memória: no fim da tarefa complexa, o agente escreve a habilidade em arquivo, na pasta de skills, e é ali que o passo a passo mora.

Na segunda seguinte, com uma mudança pequena no pedido, você chama a habilidade pela barra com o nome dela e o agente parte do arquivo registrado, não de uma conversa nova. Quando a sequência está estável, o cron interno assume: você descreve a tarefa em frase normal, escolhe o horário e o canal de entrega, e o relatório da semana chega sem você abrir nada. Se a conferência tem frentes independentes, o trabalho se divide em subagentes rodando ao mesmo tempo, com provedor, modelo e limites definidos antes (no Desktop, em Settings → Model → Subagents).

O ponto da história não é o agente ser autônomo, e sim o registro ficar em arquivo. A habilidade se ajusta durante o uso e cada mudança fica ali, então o que você ensinou uma vez continua válido depois de trocar de modelo, de canal e de máquina, o que está preso numa conversa desaparece com ela.

- Primeira execução: Faça a tarefa com o agente acompanhando, corrigindo no caminho. Resultado esperado: a habilidade aparece quando você roda /skills.
- Segunda execução, com variação: Chame a habilidade pelo nome depois da barra. Resultado esperado: o agente parte do arquivo e não da explicação nova.
- Terceira etapa: Descreva a tarefa e o horário em linguagem natural para o cron entregar no canal escolhido. Resultado esperado: o relatório chega sem você iniciar nada.
- Quarto passo: Revise o arquivo da habilidade e corte o trecho que já sai certo sem você apontar.
- No fim da semana, confira com /usage o que o contexto consumiu, antes de decidir se vale dividir a tarefa em subagentes.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Cuidados

Antes de instalar e principalmente antes de agendar qualquer coisa, existe uma linha que separa o que o produto documenta do que depende do que você escolheu. A lista abaixo é o que costuma aparecer tarde demais, depois de uma rotina quebrada ou de um arquivo entregue no canal errado.

- Licença: O projeto é MIT, que permite usar e copiar. Leia o arquivo LICENSE antes de embutir o Hermes num produto seu.
- Fork e redistribuição: Um fork de código aberto precisa do próprio client OAuth do Google Cloud e não pode reutilizar o Client ID da Nous Research. Sem aprovação da Google, o fork não recebe o acesso Connect with Gemini.
- Segurança: A documentação trata de três frentes antes de expor o agente, aprovação de comandos, pareamento de DM e isolamento em container. Nenhuma delas deve ficar para depois de o robô estar num canal de trabalho.
- Antivírus no Windows: O uv.exe é binário Rust não assinado. Confira attestation e hash antes de criar exceção, e libere a pasta, nunca o hash, que muda a cada versão.
- Migração de dados: Rode a prévia antes. Chaves de API só entram com a opção de migrar segredos, e só as da lista permitida.
- Custos: 300 modelos ou mais é a formulação da fonte e pode ser exatamente 300, sem compromisso de catálogo. O VPS de 5 dólares é o exemplo de destino citado na documentação, não preço do Hermes, e nada disso informa o custo das chamadas de modelo.
- Persistência serverless: A economia de Daytona e Modal vale para o ambiente entre sessões. O gasto em execução não vem indicado: confira o preço do backend escolhido e o seu uso.
- Número de commits: Ele muda a cada consulta e mede histórico de código, não resultado obtido.
- O que é fato e o que é promessa: A descrição de ciclo de aprendizado, memórias e habilidades vem do repositório e da documentação da Nous Research. Seu ganho de tempo com a sua tarefa é hipótese até você medir.
- Onde entra revisão humana: Tarefa agendada e habilidade que se autoajusta mudam sem você ver. Deixe aprovação humana nos pontos que escrevem fora, publicam ou gastam dinheiro, e revise o arquivo da habilidade depois de cada ajuste.

Fonte: <https://github.com/NousResearch/hermes-agent>

## Glossário

- Agente: Programa que recebe um objetivo, usa ferramentas, executa etapas e devolve um resultado, em vez de só responder texto.
- Attestation: Prova criptográfica publicada junto da release de um projeto, que permite verificar se o arquivo baixado foi realmente gerado naquele repositório.
- Backend de terminal: Lugar onde o agente executa comandos, o disco local, um container, uma máquina remota ou um ambiente de nuvem.
- Commit: cada alteração de código registrada no histórico de um repositório Git.
- Cron: Agendador que dispara uma tarefa no horário combinado; no Hermes, ele é interno ao agente.
- FTS5: Índice de busca por texto que permite procurar palavras dentro do histórico de sessões guardado.
- Gateway: o processo único que recebe mensagens dos aplicativos de mensagem e devolve a resposta do agente.
- Hash: impressão digital de um arquivo; dois arquivos com o mesmo hash têm o mesmo conteúdo.
- Honcho: Camada de modelagem de usuário usada pelo projeto, em que o perfil de quem usa se atualiza a cada troca com o agente.
- Memória procedural: memória de como fazer uma tarefa, guardada como procedimento, em oposição à memória de fatos e preferências.
- MCP: Padrão que permite conectar um servidor externo ao agente para ampliar as ferramentas disponíveis.
- PM: Gerenciador usado pelo instalador de fonte para cuidar de Python, Node e dependências.
- RPC: Chamada de uma função que roda em outro processo, usada por scripts que invocam as ferramentas do agente.
- Serverless: infraestrutura em que o ambiente existe sob demanda e dorme quando ninguém usa, em vez de ficar ligado o tempo todo.
- SKILL.md: Arquivo que, no padrão agentskills.io, guarda os metadados e as instruções de uma habilidade.
- Subagente: Cópia isolada do agente, com contexto, modelo e limite próprios, trabalhando em paralelo.
- Tool Gateway: Portal de ferramentas, busca web, geração de imagem, voz e navegador, atendido pela mesma assinatura.
- TUI: Interface de terminal completa, com edição multilinha, autocomplete de comandos de barra, histórico e saída de ferramenta em streaming.
- Uv: gerenciador de pacotes Python em Rust, feito pela Astral, que o Hermes traz embutido para cuidar do próprio ambiente Python.
- VPS: Servidor virtual alugado, ligado o tempo todo, onde o agente pode morar fora do seu computador.

## Para onde ir depois

O que fazer nas próximas horas depende do seu ponto de partida: quem ainda não instalou pode usar o app Desktop ou o terminal, com a primeira conversa prometida em 2 minutos; quem já tem o agente precisa escolher a tarefa certa para ensinar a ele. A sequência abaixo fecha as duas situações e termina com a prática que faz o resto funcionar.

- Abra a documentação oficial em https://hermesagent.com/docs e siga o quickstart: instalação, escolha de provedor e primeira conversa. Você sai dali com o agente respondendo.
- Rode a checagem e leia o que ela aponta, antes de discutir modelo. Resultado esperado: você sabe se o problema é ambiente.
- Escolha três tarefas que voltam toda semana com pequenas variações, ditadas no caminho ou conferidas no fim do dia.
- Escreva o procedimento de cada uma em um arquivo, com a ordem das etapas, onde entram os dados e o que precisa da sua aprovação antes de seguir.
- Use esse arquivo na próxima execução e corte o trecho que já sai certo sem você apontar. Em uma semana, os três viram padrão.
- Agende uma das três no cron interno para um horário fixo e um canal de entrega. Resultado esperado: o resultado chega até você, sem sessão aberta.
- Se você usa outro assistente, instale o importador e rode a prévia antes de qualquer migração. Resultado esperado: a lista do que mudaria, sem nada alterado.
- Leia a pasta skills no repositório e compare o formato com o padrão em https://agentskills.io, para entender o que você pode levar daqui para outro lugar.
- Volte ao repositório depois de atualizar e refaça a checagem do uv.exe. Resultado esperado: o hash do arquivo novo confirmado com a release oficial.

Fonte: <https://hermesagent.com/docs>

## Além do vídeo

- Depois de instalar, a documentação manda recarregar o perfil do terminal antes da primeira conversa, com o comando de recarregar o arquivo do bash ou do zsh.
- Além da pasta skills, a raiz do repositório traz evals, terminal_backends, plugin-catalog, optional-skills, speech, browser, providers e tests, além de Dockerfile, docker-compose e os arquivos de exemplo de configuração.
- A documentação lista mais de 40 ferramentas e um sistema de toolsets para agrupá-las, com referência completa de variáveis de ambiente.
- O projeto aceita servidores MCP externos para ampliar capacidades, com seção própria de integração na documentação.
- No momento da consulta, a página do repositório mostrava 276,2 mil estrelas, 1,0 mil pessoas acompanhando e 63,4 mil forks.
- A comunidade mantém extensões listadas no repositório: o computer-use-linux, servidor MCP de controle de desktop Linux com árvore de acessibilidade AT-SPI, entrada Wayland e X11, captura de tela e mira de janela pelo compositor, e o HermesClaw, ponte comunitária que roda Hermes Agent e OpenClaw na mesma conta de WeChat.
- O Android tem caminho próprio: Repositório APT assinado para dispositivos aarch64, com canal stable de releases marcadas e canal canary de pré-lançamento, e o pacote inclui Python, Node.js e a interface de terminal, a documentação manda usar o guia de Termux, e não o script de mesa e servidor.
- No Linux, os pacotes de mesa saem como AppImage construídos no canal canary e só entram no feed estável quando a release é cortada com a opção de Linux; sem página de download, a instalação no Linux é pelo instalador de linha única ou por build próprio.
- A conversa pelo gateway inclui atalhos que não entraram nas telas: interromper o trabalho em andamento, desfazer o último turno e ver o estado de cada plataforma.
- O repositório publica guias de contribuição em inglês, espanhol e urdu, além de README em espanhol, chinês simplificado e urdu.
- A migração de chaves atende uma lista permitida de serviços: Telegram, OpenRouter, OpenAI, Anthropic e ElevenLabs.
- O site oficial oferece download de mesa, app de iPhone e app de Android, com o Hermes Mobile servindo para continuar no celular uma conversa começada em outro lugar.
