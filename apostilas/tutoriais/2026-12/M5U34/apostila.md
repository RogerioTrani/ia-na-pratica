# Seu agente do Gemini erra por um arquivo que falta

_2026-12-25 · tutorial_

Esta apostila monta, passo a passo, o contexto escrito dentro da pasta que faz um agente com acesso ao terminal errar menos ao usar a Gemini API, sem trocar de modelo e sem assinar serviço novo. No fim você sabe instalar o binário `gemini-api` no Mac, no Linux e no Windows, guardar a chave no cofre do sistema, simular chamadas antes de gastar cota e instalar o skill embutido nos agentes que você usa. Sabe também gerar imagem, editar essa imagem usando o caminho devolvido, criar uma locução e transformar um PDF em plano de ação salvo em arquivo, sempre capturando o que a saída imprime para encadear o passo seguinte. Por último, aprende a medir: três tarefas reais do seu projeto, rodadas com e sem o skill, com o acerto de primeira contado em número.

## O que você terá no fim

Uma pasta de projeto em que o agente consulta a própria ferramenta antes de responder. O binário `gemini-api` está no caminho do sistema, a chave mora no cofre do sistema operacional, o skill do CLI está instalado nos agentes que você escolheu e, onde skill não carrega, existe um bloco curto de regras colado no arquivo de instruções. Nada disso exige trocar de modelo, migrar de fornecedor ou assinar um serviço novo: a mudança é de contexto, não de ferramenta.

Você também terá arquivos. Uma imagem gerada dentro de `./assets/`, uma segunda versão editada dessa mesma imagem, um áudio de locução e um plano em texto extraído de um PDF. As mídias imprimem o caminho do arquivo escrito no disco; o PDF sai como texto. O agente usa esse caminho para tocar o passo seguinte sem intervenção sua.

E terá um número. Depois de montar tudo, você roda três tarefas reais do seu projeto duas vezes: uma com o skill na pasta e outra com a pasta limpa. O que sai certo de primeira em cada rodada é a prova de que a pasta trabalhou, e não a sorte ou a impressão de que a resposta veio boa.

O ganho relatado no repositório da biblioteca de skills é grande, mas é da avaliação de quem publicou os números, feita em geração de código de API seguindo boas práticas. Ele serve de bússola para decidir onde investir esforço, não como promessa para o seu repositório: quem mede melhora no seu projeto é você, com a comparação acima.

Fonte: <https://github.com/google-gemini/gemini-skills>

## Como isso funciona: o contexto escrito na pasta

Modelos de linguagem têm conhecimento fixo: foram treinados numa data. Desenvolvimento de software não espera. Bibliotecas novas aparecem toda semana e boas práticas mudam no meio do caminho, então existe um buraco entre o que o modelo aprendeu e a prática atual da ferramenta que ele usa para escrever código. O repositório de skills do Gemini descreve exatamente isso: modelos não sabem quando foram treinados e não percebem mudanças sutis de boa prática ou de SDK, porque nada disso estava no treinamento.

Um agente escrevendo código contra uma biblioteca que muda toda semana erra por informação velha, não por falta de inteligência. Por isso a primeira revisão de um produto feito com IA costuma mostrar código que veio certo por acaso: o modelo chutou um parâmetro que já mudou, e acertou no que ainda coincidia com o treinamento.

Skill é a correção. É um texto curto, guardado junto do projeto, que o agente consulta antes de responder. A técnica é leve justamente por não mexer no modelo: você escreve o contexto uma vez e qualquer agente que leia aquele arquivo passa a agir com ele. No caso do CLI, o skill do comando de linha viaja embutido dentro do próprio binário instalado, então não é preciso baixar nada separado.

O skill fecha o buraco com instruções de comportamento, não com respostas prontas. Ele manda o agente inspecionar a ajuda antes de escolher comando, olhar o esquema antes de montar o corpo do pedido, simular antes de enviar e guardar caminhos de arquivo e identificadores de interação para continuar o trabalho. Sem esse texto, o agente chuta parâmetro; com ele, consulta a própria ferramenta.

Nas avaliações publicadas no repositório da biblioteca, adicionar o skill levou a capacidade de um agente gerar código correto de API seguindo boas práticas a 87% com o Gemini 3 Flash e a 96% com o Gemini 3.1 Pro. São dois números de dois modelos diferentes, medidos na tarefa de geração de código de API: não dizem quanto o seu projeto melhora, nem valem para outros modelos, nem foram obtidos contra a sua base de código. O detalhe do teste está no post da Google que o repositório aponta, chamado Closing the knowledge gap with agent skills.

Fonte: <https://github.com/google-gemini/gemini-skills>

## Antes de começar

Três coisas bastam para seguir esta apostila inteira: um agente com acesso ao terminal, uma chave do Gemini criada no AI Studio e um editor aberto na pasta do projeto. O binário é um só e roda em macOS, Linux e Windows, e o mesmo desenho de uso vale para quem digita no shell e para quem roda em esteira de integração contínua.

Saiba o que você está instalando. O projeto se descreve como um CLI experimental e está em beta: evolui junto com a Interactions API e podem ocorrer quebras entre releases, motivo pelo qual a própria documentação recomenda fixar uma versão específica em CI e em fluxos automatizados. O software é licenciado sob a Apache License, Version 2.0 e os demais materiais sob a CC BY 4.0, com copyright 2026 Google LLC. Para compilar a versão atual da `main` é preciso Go 1.26.10 ou posterior.

Duas regras de convivência com a ferramenta economizam retrabalho. A primeira: o CLI não guarda estado de conversa local, quem retém interações e arquivos enviados é a própria API, e a Files API tem retenção de 48 horas. A segunda: o repositório não aceita pull requests externos, e os que abrem são fechados sem revisão; bug e feedback vão para as GitHub Issues do projeto.

- Agente com acesso ao terminal, para rodar comandos e ler a saída.
- Chave do Gemini criada em aistudio.google.com/api-keys.
- Editor aberto na pasta do projeto, onde os arquivos de instruções serão lidos.
- MacOS, Linux ou Windows; um único binário Go cobre os três.

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Instalar o binário e fixar a versão

A instalação é um script só, e o binário já sai pronto para qualquer agente com acesso ao shell. A ferramenta entra no caminho do sistema, e é assim que o agente encontra o comando sem configuração extra.

1. Cole a linha de instalação de github.com/google-gemini/gemini-api-cli no terminal do Mac ou do Linux e espere o caminho do executável aparecer. Resultado esperado: o script termina e o `gemini-api` fica disponível no caminho do sistema.
2. No Windows, a linha do terminal não vale: Use o script do PowerShell publicado na mesma seção do repositório. Resultado esperado: o binário instalado no caminho do sistema, sem forçar o script antigo.
3. Se você trabalha com Go e quer a release mais recente no seu ambiente, instale pelo `go install`. Resultado esperado: o executável compilado e disponível no caminho do binário do Go; para a versão de desenvolvimento, a mesma linha aceita `@main` no lugar de `@latest`.
4. Rode o comando de versão e anote o número devolvido. Resultado esperado: o terminal imprime a versão instalada, exatamente a que você vai fixar na automação.
5. Guarde o endereço das releases como referência do projeto. Resultado esperado: você tem histórico de versões e binários prontos para Mac, Linux e Windows, o ponto de partida quando um resultado muda sem você tocar em nada.

```
curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
iwr -useb https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.ps1 | iex
go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@latest
gemini-api version
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Guardar a chave no cofre e conferir a credencial ativa

A chave nasce no AI Studio e mora no cofre do seu sistema, não num arquivo perdido na pasta. O destino é o chaveiro do Mac, o serviço de segredos do Linux ou o gerenciador de credenciais do Windows; sem cofre disponível, a saída é um arquivo de configuração na pasta do usuário, em ~/.config/gemini-api/config.yaml. Faltando credencial, toda chamada esbarra na autenticação e o código de saída três aparece no terminal.

Parece detalhe, mas é no `whoami` que se descobre qual chave a ferramenta enxerga de fato. O comando lê a mesma configuração que toda chamada vai usar e mostra a configuração ativa e a origem da credencial, o que economiza horas de caça em ambiente com mais de uma chave.

Existe também o caminho de quem não quer usar o cofre: a variável de ambiente leva a chave para o shell, para o job de CI ou para o subprocesso do agente, e o comando de configuração interativa ajusta credenciais e preferências globais de uma vez.

1. Crie a chave no AI Studio e tenha o valor em mãos. Resultado esperado: uma chave de API válida para o projeto.
2. Rode o login e aceite o fluxo. Resultado esperado: a chave fica gravada no cofre do sistema e o comando confirma o acesso.
3. Se a chave já existe fora do cofre, entre com ela direto no comando, pela opção de chave ou pela de token de acesso. Resultado esperado: a credencial entra no cofre sem repetir o fluxo interativo.
4. Consulte a configuração ativa. Resultado esperado: o terminal devolve qual configuração está em uso e de onde a credencial veio.
5. Apareceu a chave errada? Rode o logout e entre de novo com a certa. Resultado esperado: a consulta seguinte mostra a credencial que você queria.
6. Na máquina de outra pessoa ou num ambiente sem cofre, prefira a variável de ambiente. Resultado esperado: a chave vale para aquele processo e nada fica gravado no cofre alheio.

```
gemini-api auth login
gemini-api auth login --api-key "SUA_CHAVE"
export GEMINI_API_KEY="YOUR_API_KEY"
gemini-api configure --interactive
gemini-api whoami
gemini-api auth logout
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Simular a chamada antes de gastar cota

A simulação é a melhor economia do lote: Valida bandeiras e corpo, e devolve a requisição HTTP montada, com as credenciais mascaradas, sem sair da rede e sem ler o cofre do sistema. Erros de digitação, parâmetros tortos e corpo errado aparecem antes de gastar cota, e a chamada não deixa credencial em máquina emprestada.

Quem delega ao agente precisa desse freio, porque a máquina tenta dez caminhos caros em segundos. Por isso a mesma pré-visualização vale para a instalação de skill e para os comandos de mídia: o agente escreve o pedido de teste, acrescenta a bandeira e lê o que seria enviado.

Para ler a simulação dentro de um script, peça a saída estruturada na mesma chamada, combinando `--dry-run` com `--output-format json`. Resultado esperado: a pré-visualização vem em JSON parseável, campo por campo.

1. Escreva o pedido de teste e acrescente a opção de simulação ao comando de geração. Resultado esperado: aparece o pedido HTTP resolvido, com as credenciais mascaradas, sem chamada de rede.
2. Acrescente a mesma opção a um comando de mídia para conferir o corpo antes de gerar arquivo. Resultado esperado: a requisição montada aparece na tela e nenhum arquivo é escrito.
3. Num script, combine simulação e formato estruturado. Resultado esperado: o script lê o pedido simulado como JSON.
4. Retire a simulação só depois que o pedido vier limpo. Resultado esperado: a chamada real passa e devolve resposta.

```
gemini-api generate "Hello from my agent" --dry-run
gemini-api image "A robot mascot" --dry-run
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## A primeira resposta e o que cada plano libera

Sem a simulação a resposta chega de verdade, e é aqui que o plano define o que você consegue rodar. A geração usa por padrão o modelo `gemini-4-neon`, e esse padrão exige chave paga. No plano gratuito, use `-m gemini-4-hydrogen` para texto; imagem, vídeo e música seguem exigindo chave paga.

A opção de modelo vem antes do texto, e é dela que depende o sucesso da chamada. A análise de documento também usa `gemini-4-neon` como padrão, então o raciocínio é o mesmo para o comando `analyze`.

O terminal devolve o texto pedaço por pedaço, sem esperar a resposta inteira. Quando você precisa do objeto completo para ler um campo, desligue o streaming e peça JSON estruturado: é isso que permite ao script tratar a resposta em vez de apenas exibi-la.

1. Repita o pedido sem simulação, apontando o modelo liberado pelo plano gratuito. Resultado esperado: o texto começa a fluir no terminal, resposta por resposta.
2. Rode o mesmo pedido sem apontar modelo, tendo só chave gratuita. Resultado esperado: a chamada é recusada por cobrança, o que indica chave paga ausente, e não erro de sintaxe.
3. Peça a resposta completa em JSON num comando de streaming. Resultado esperado: o objeto estruturado sai de uma vez, pronto para leitura de campo.
4. Quer cobrar o modelo do plano pago explicitamente? Passe o pedido sem a opção de modelo, com a chave paga no cofre. Resultado esperado: a chamada usa o padrão `gemini-4-neon`.

```
gemini-api generate -m gemini-4-hydrogen "Hello from my agent"
gemini-api generate "Hello from my agent"
gemini-api generate "Hello" --stream=false --output-format json
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Instalar o skill, escolher o alcance e pré-visualizar

A instalação do skill é o coração deste tutorial. Rode o comando de instalar skill e a ferramenta pergunta em quais agentes você quer o contexto: Antigravity, Claude Code, Codex e Cursor aparecem na lista, com a pergunta se é para este projeto ou para a pasta inicial. Nada de clonar repositório: o skill do comando de linha já vem dentro do binário instalado.

Nomear os agentes transforma a instalação em uma linha só, e é isso que você repete na equipe inteira. A opção `--agent` aceita vários nomes separados por vírgula, e a palavra `all` cobre todos de uma vez. A opção `--global` espalha o contexto além da pasta atual.

Esse alcance é decisão de arquitetura. O skill de projeto acompanha o repositório e chega em quem clonar; o global fica na sua máquina e resolve o seu dia. Os dois funcionam juntos, cada um para um público diferente. Na dúvida, comece pelo projeto: o contexto entra no repositório e a escolha fica documentada para o time.

Automação não pode depender de pergunta na tela, e a ferramenta resolve com clareza: passadas as opções, nada pergunta. O agente que roda o script não tem dedos para apertar Enter, então declare tudo na linha de comando e pré-visualize antes de escrever em disco. Se algum ponto ainda tentar abrir interface, a opção `--no-interactive` desliga prompts e formulários. Rodar às cegas na máquina de um colega é o jeito mais rápido de perder a confiança do time.

1. Rode o comando de instalar skill sem opções. Resultado esperado: a pergunta na tela lista os agentes suportados e o destino da instalação.
2. Para um agente só, neste projeto, declare o nome na opção de agente. Resultado esperado: o skill aparece no agente nomeado, na pasta atual.
3. Para a equipe inteira, liste os agentes separados por vírgula e marque a opção global. Resultado esperado: o contexto vale em todo projeto, na sua máquina.
4. Antes de deixar o agente escrever, rode o mesmo comando com simulação. Resultado esperado: a tela mostra o que seria instalado, sem escrever nada em disco.
5. Esquecer a opção global tem efeito previsível: o contexto fica só na pasta atual e o projeto seguinte começa sem ele. Resultado esperado depois de corrigir: a consulta em outra pasta já encontra o skill.

```
gemini-api install-skill
gemini-api install-skill --agent antigravity
gemini-api install-skill --agent antigravity,claude-code --global
gemini-api install-skill --agent claude-code --dry-run
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Prompt pronto: as regras no arquivo do agente

Nem todo assistente carrega skills. Para esses, existe um bloco curto de instruções para colar no arquivo que o agente lê na abertura: `AGENTS.md`, `CLAUDE.md`, `.cursorrules` ou a configuração da sua ferramenta. Cada assistente tem seu arquivo de instruções, e o mesmo bloco funciona em todos.

É a lógica do skill escrita à mão, dentro do projeto. As linhas mandam inspecionar a ajuda ou o uso antes de escolher comando, olhar o esquema antes de montar o corpo do pedido, simular antes de enviar, desligar o streaming quando for preciso ler a resposta inteira e capturar caminhos de arquivo e identificadores de interação para continuar o trabalho.

Copie o bloco como ele está publicado. Reescrevê-lo com as suas palavras é o erro clássico: a instrução de simular antes de enviar é justamente a que se perde na paraphrase, e é ela que impede o agente de gastar cota em caminho errado. O bloco abaixo é o texto oficial do repositório.

```
You have access to gemini-api through the shell.
Use it to call Gemini models, generate or edit media, analyze files, or launch managed agents.
1. Inspect --help or --usage to choose a command, and --schema when building a --body JSON payload.
2. Preview API calls with --dry-run (or --dry-run --output-format json).
3. For discrete JSON output or --jq filtering on streaming commands (generate, agent run, agent status --stream), pass --stream=false --output-format json (--background on agent run returns a single interaction without streaming unless --stream is passed).
4. Capture returned file paths (from media commands) and interaction IDs (from agent/model runs) to continue multi-step tasks.
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## A biblioteca de skills: ampliar sem entupir a janela

Uma skill não basta quando o trabalho muda de formato. A biblioteca do Gemini traz a skill de desenvolvimento, que cobre geração de texto, chat em várias voltas, streaming, chamada de função e saída estruturada, além das decisões calibradas com `gemini-decision-2`, da geração e edição de imagem com `gemini-nano-banana-3`, da música com `lyria-4`, da transcrição de áudio com `gemini-transcribe-1`, da geração de fala, do Voice Design e da Voice Replication, de agentes gerenciados, do Deep Research e dos dois conjuntos de bibliotecas mais usados, Python e TypeScript.

Há também a skill do próprio CLI, para chamar a API do shell, com geração de texto e mídia, análise de arquivo e de YouTube, transcrição, Deep Research, sandboxes do Antigravity e script com `--jq` e `--body`. Para busca semântica existe a de embeddings e RAG, com `gemini-embedding-2` e `gemini-embedding-001`, lojas vetoriais, filtros de metadados e citações. Para áudio e vídeo em tempo real existe a de Live API, que traz a voz padrão Fola, detecção de atividade de voz, reconexão e tradução ao vivo. Para vídeo generativo existe a do Omni, com transições de primeiro e último quadro e extensões de 3s a 10s por volta, até 30s no total.

E existe um caso que pega gente de surpresa: mundo tridimensional interativo em tempo real não é trabalho da skill de desenvolvimento. Para geração e simulação de mundos com o Genie 4 sobre a Live Interactions API, o caminho é o skill `genie-4-live-world`, que trata de token de autenticação efêmero, `world_setup`, controle por teclado e mudança de pedido no meio da sessão.

Abra a listagem interativa do gerenciador, veja o repositório inteiro e instale só o que o projeto pede. Encher a janela também cobra preço: cansa o agente e atrapalha a leitura, e contexto demais compete com o código que você quer que ele escreva. Uma observação prática do repositório: o skill `vertex-ai-api-dev` foi movido para another local, dentro de google/skills, então quem ainda o instala pelo caminho antigo está pegando nada.

As duas linhas abaixo vêm da seção de instalação do repositório: a primeira abre a navegação interativa, a segunda instala direto uma skill escolhida.

- Liste as skills do repositório antes de decidir. Resultado esperado: a relação completa aparece para escolha.
- Instale a skill nomeando-a na opção própria. Resultado esperado: a escolhida vai direto para o agente, sem instalar as outras.

```
npx skills add google-gemini/gemini-skills --list
npx skills add google-gemini/gemini-skills --skill gemini-api-dev
```

Fonte: <https://github.com/google-gemini/gemini-skills>

## Descoberta: o binário descreve a si mesmo

A descoberta é o que torna tudo escalável, porque a ferramenta conta o que sabe sem pedir documentação externa. Rode a opção de uso e aparece a árvore inteira: comandos, bandeiras, padrões, variáveis de ambiente e chaves de configuração, em formato de máquina, o KDL de kdl.dev, que o agente lê sem tradução. Não existe segredo de versão nem consulta a wiki: o que o agente precisa está dentro do binário instalado, então um agente que nunca viu a ferramenta aprende tudo em uma chamada de shell.

A ajuda comum continua disponível para conferir na mão, e a ajuda global lista autenticação, rede, saída e diagnóstico. Quando o corpo do pedido é próprio, a opção de esquema imprime o JSON Schema embutido daquela tarefa antes de você montar o arquivo, e o mesmo caminho serve para capturar o esquema em disco e editar a partir dele.

Há três saídas que mudam o trabalho de script. O formato estruturado entrega a resposta inteira como JSON; o filtro `--jq` extrai um campo inline, sem você parsear texto; e o modo agente coloca envelope JSON de erro no stderr e compacta a saída padrão. Combinado com os códigos de saída, isso é o que permite a um agente decidir o próximo passo em vez de pedir ajuda humana.

Um ponto de arquitetura que evita surpresa: o CLI não guarda estado de conversa local. Numa conversa de várias voltas, quem continua o fio é o identificador de interação devolvido, que você captura e reenvia no corpo do pedido seguinte. O seu workflow fica só com os IDs que quiser reaproveitar.

- Consulte a árvore de comandos em formato de máquina. Resultado esperado: comandos, opções, padrões e variáveis saem prontos para leitura do agente.
- Peça o esquema de um comando que aceita corpo. Resultado esperado: a estrutura do pedido aparece antes de você escrever o arquivo JSON.
- Extraia um campo específico sem parsear texto corrido. Resultado esperado: a saída traz apenas o valor filtrado.
- Confira as bandeiras globais de autenticação, rede, saída e diagnóstico. Resultado esperado: a lista completa aparece, e você para de decorar opção.

```
gemini-api --usage
gemini-api agent run --schema
gemini-api image --schema > image-schema.json
gemini-api --help-global
gemini-api agent list --jq '.agents[].id'
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Exemplo completo: do mascote ao plano de ação

![A lógica dos comandos de mídia é sempre a mesma: texto entra, arquivo sai, caminho volta.](figuras/12-exemplo-completo-do-mascote-ao-plano-de-.png)

_A lógica dos comandos de mídia é sempre a mesma: texto entra, arquivo sai, caminho volta._

Imagine que o projeto precisa de um mascote, de uma locução de boas-vindas e de uma decisão escrita sobre o que construir primeiro. As quatro linhas abaixo resolvem isso, e a lógica é sempre a mesma: texto entra, arquivo sai, caminho volta. A parte visual é onde o agente para de falar e começa a entregar.

O primeiro comando gera a imagem com destino explícito dentro de `./assets/` e captura a saída padrão em uma variável. Os comandos de mídia escrevem o arquivo localmente e imprimem apenas o caminho escrito no disco, e é esse encaixe que deixa o agente seguir sozinho: ele lê o caminho e usa como entrada do passo seguinte, sem intervenção. Sem a variável, o caminho se perde no histórico e a próxima etapa vira chute. Sem destino explícito, a ferramenta nomeia o arquivo pela extensão do tipo que a interface devolve, então nada se perde.

O segundo comando é o circuito fechado: O caminho que saiu agora entra como entrada e devolve uma segunda versão do mesmo personagem, salva em outro arquivo, sem sobrescrever o original. Guardar as duas peças cria histórico visual da decisão, algo que revisão de design agradece. Quando a chamada devolve várias saídas, como camadas separadas, o terminal imprime um caminho por linha e o resultado estruturado traz a lista completa, com contagem e apontamento do arquivo principal.

O terceiro gera a locução, com o mesmo desenho da imagem. Dá para escolher a voz e descrever o estilo da fala, o que economiza retrabalho de edição. Para diálogo, cada fala começa com o nome de quem diz e a correspondência vai na opção de múltiplos falantes, no formato `--multi-speaker "Alice=Kore,Bob=Puck"`: o arquivo chega pronto com as duas vozes, sem gravador e sem cabine.

O quarto transforma documento em entrega: Aponta o PDF como entrada da análise, faz a pergunta e manda a resposta para um arquivo de texto com um redirecionamento simples. É o tipo de coisa que alguém do time relerá daqui a duas semanas sem você por perto, e é o modelo padrão da análise, o mesmo da geração, que exige chave paga; a opção de modelo troca quando você quiser.

- Gere a imagem apontando o destino em ./assets/ e capture a saída em variável. Resultado esperado: o arquivo é gravado e o terminal imprime apenas o caminho escrito.
- Edite a imagem passando o caminho guardado como entrada e salvando em outro arquivo. Resultado esperado: a nova versão aparece na pasta e o caminho sai impresso.
- Gere a locução a partir do texto, com destino em ./assets/. Resultado esperado: o áudio aparece na pasta e o caminho volta na saída padrão.
- Converta o PDF em plano redirecionando a resposta para arquivo. Resultado esperado: o texto da resposta fica salvo como documento.

```
MASCOT_PATH=$(gemini-api image "A friendly robot mascot, soft studio lighting" --out ./assets/mascot.jpg)
gemini-api image "Add a winter scarf and snowy background" -i "$MASCOT_PATH" --out ./assets/mascot-winter.jpg
gemini-api tts "Welcome. Let's build something together." --out ./assets/welcome.wav
gemini-api analyze --input product-brief.pdf "What should we build first, and why?" > plan.md
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Música, vídeo e transcrição no mesmo desenho

Depois de imagem e voz, o resto do pacote de mídia segue a mesma sintaxe, o que significa que nada aqui exige aprender outra coisa. O comando de música gera trilha a partir de uma descrição e usa por padrão o modelo `lyria-4`. O de vídeo faz geração e edição conversacional com `gemini-omni-1.2-flash` e aceita trabalho assíncrono, para não deixar o terminal preso.

Transcrição fecha o ciclo de áudio e vídeo: o padrão é `gemini-transcribe-1` e a saída pode vir em Markdown, texto puro, JSON ou legenda no formato SRT, com destino apontado em arquivo. Isso é o caminho de quem recebe uma gravação e precisa de legenda pronta sem abrir editor.

Existe também comparação visual: O comando de análise aceita mais de uma entrada, então dá para jogar duas capturas de tela e pedir o que mudou entre elas. E há o comando de decisão, com `gemini-decision-2`, para perguntas de sim ou não, escolha entre opções ou avaliação, devolvendo probabilidades calibradas em vez de texto solto, útil quando o resultado alimenta uma regra e não um parágrafo.

Os comandos abaixo são transcrições das linhas de exemplo da documentação; rode primeiro com simulação, como em qualquer chamada de mídia, porque todos os três dependem de chave paga.

- Gere a trilha de fundo apontando a pasta de destino. Resultado esperado: o arquivo de áudio aparece em ./assets/ e o caminho volta na saída.
- Gere um clipe de vídeo a partir de uma descrição de movimento de câmera. Resultado esperado: o arquivo de vídeo é escrito na pasta.
- Transcreva uma gravação direto para legenda SRT. Resultado esperado: o arquivo de legenda nasce ao lado da mídia de entrada.
- Compare duas imagens pedindo um resumo das mudanças visuais. Resultado esperado: a resposta chega em texto, no terminal ou redirecionada para arquivo.

```
gemini-api music "Warm ambient music for a product walkthrough" --out ./assets/
gemini-api video "A slow camera move through a sunlit workshop" --out ./assets/
gemini-api transcribe --input interview.mp4 --format srt --out interview.srt
gemini-api analyze --input before.png --input after.png "Summarize the visual design changes"
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Teste de pronto

Feche a conta com a checagem fria e depois com o comparativo honesto. Primeiro você confirma que a máquina fez o que você pediu; depois confirma que o contexto instalado fez diferença. A ordem importa: medir sem saber se a chamada passou é medir barulho.

Os números que encerram a discussão sobre quem errou são os códigos de saída: sucesso devolve zero, falha de runtime ou da API devolve um, uso inválido devolve dois e falha de autenticação devolve três. Eles valem para script e para agente, e são a forma mais barata de descobrir se o problema era seu, da ferramenta ou do acesso.

- [ ] Os arquivos de mídia apareceram na pasta ./assets/ e cada chamada de mídia imprimiu apenas o caminho escrito no disco.
- [ ] O código de saída da última chamada é zero, o que confirma que a chamada passou.
- [ ] Uma chamada feita sem credencial devolve três, e o comando de credencial ativa mostra de onde a chave veio: se você esperava o cofre e a saída aponta outro lugar, o problema é configuração.
- [ ] Argumento ou corpo inválido devolve dois; falha da API devolve um. Reproduza um deles de propósito para ver o número aparecer, e assim você reconhece o código quando ele surgir no meio de um trabalho.
- [ ] Para tarefa de texto que falhou por cobrança, use `-m gemini-4-hydrogen`: o erro era de plano, não de comando. Imagem, vídeo e música exigem chave paga.
- [ ] Escolha três tarefas reais do seu projeto e rode cada uma duas vezes, uma com o skill instalado na pasta e outra com a pasta limpa.
- [ ] Conte o que saiu certo de primeira em cada rodada e escreva os dois números em um arquivo. Resultado esperado: a comparação existe por escrito, e não como impressão.

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Erros comuns e cuidados

Quase todo tropeço aqui é de alcance ou de plano, não de inteligência. Rodar sempre a versão mais recente na esteira é o erro mais caro: a ferramenta está em beta e podem surgir quebras entre releases, então fixe uma release específica em CI e em fluxos automatizados, e confira o número devolvido pelo comando de versão antes de automatizar qualquer coisa.

O segundo erro é assumir que o plano gratuito roda tudo. O modelo padrão da geração e da análise é o `gemini-4-neon`, e imagem, vídeo e música exigem chave paga; no plano gratuito, passe `-m gemini-4-hydrogen`. Isso muda o que você testa, mas não muda o que o skill instala: contexto serve para os dois casos.

O terceiro é de disciplina com arquivos alheios. Pré-visualize instalação de skill e chamadas de geração antes de escrever em disco, declare as opções na linha de comando para nada abrir interface e não rode às cegas na máquina de um colega. E trate o influenciador, o post ou o vídeo como ponto de partida: fato de versão, preço e modelo se conferem no repositório e na documentação da API.

- Instalação no Windows pela linha de terminal do Mac: o script correto é o do PowerShell, publicado na mesma seção do repositório.
- Clonar repositório atrás do skill do CLI: Ele já vem embutido no binário instalado, e o comando de instalar cuida do resto.
- Rodar instalação de skill sem `--agent` em script: abre pergunta na tela e trava a automação; com as opções passadas, nada pergunta, e `--no-interactive` desliga prompts e formulários.
- Esquecer `--global`: O contexto fica só na pasta atual e o projeto seguinte começa sem ele.
- Reescrever o bloco de regras com as suas palavras: as instruções de simular antes de enviar são as primeiras a se perderem.
- Não capturar o caminho impresso pela mídia em variável: a etapa seguinte perde a entrada e vira chute.
- Instalar todas as skills de uma vez: A janela de contexto enche, o agente cansa e a leitura piora. Instale só o que o projeto pede.
- Esperar histórico no CLI: Ele não guarda estado de conversa local, então o identificador de interação é seu trabalho.
- Mandar arquivo grande direto: Acima de cerca de 14 MB brutos, ou 20 MB codificados em base64, envie uma vez com a opção de espera e reutilize a URI `files/<id>` devolvida em análise, transcrição e mídia.
- Planejar reaproveitamento de arquivo enviado: a Files API tem retenção de 48 horas, então a URI não é endereço permanente.
- Abrir pull request no repositório do CLI: Contribuições externas não são aceitas; bug e feedback vão para as GitHub Issues.
- Confundir avaliação publicada com resultado seu: 87% e 96% vêm do teste da Google em geração de código de API, nos modelos citados, e não medem o seu repositório.

```
FILE_URI=$(gemini-api files upload interview.mp4 --wait --output-format json --jq '.name')
gemini-api analyze --input "$FILE_URI" "List the key action items with timestamps"
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Plano de 7 dias

O plano não acrescenta tarefa nova: Ele reparte em dias os passos desta apostila, para caber em dois fins de tarde e uma semana de uso real. Cada dia termina com um resultado verificável, para você saber se passou.

- Dia 1: Instale o binário no seu sistema com o script da seção de instalação e confirme a versão com `gemini-api version`, anotando o número. Resultado: comando respondendo no caminho do sistema e versão registrada.
- Dia 2: Crie a chave no AI Studio, rode `gemini-api auth login`, confira a credencial ativa com `gemini-api whoami` e faça uma chamada de teste simulada antes de uma chamada real no plano gratuito. Resultado: texto fluindo no terminal.
- Dia 3: Instale o skill neste projeto com `gemini-api install-skill` e faça a primeira rodada de comparação, com uma tarefa real do projeto. Resultado: uma pasta com contexto dentro do repositório e um resultado anotado.
- Dia 4: Pré-visualize a instalação para mais agentes com `--dry-run`, depois espalhe com `--agent` e `--global` onde fizer sentido, e cole o bloco de regras no arquivo de instruções dos assistentes que não carregam skills. Resultado: nenhum agente do seu time fica sem contexto.
- Dia 5: Gere a imagem do mascote com destino em ./assets/ e capture o caminho em variável. Resultado: arquivo em disco e caminho disponível para o passo seguinte.
- Dia 6: Edite a imagem usando o caminho guardado como entrada, salvando em outro arquivo, e gere a locução de boas-vindas. Resultado: duas versões da peça e o áudio na pasta, sem sobrescrever nada.
- Dia 7: Transforme um PDF do projeto em plano redirecionando a resposta para arquivo e rode a segunda metade do comparativo, com a pasta limpa. Resultado: dois números de acerto de primeira, escritos por você.

## Para onde ir depois

Depois de montar a pasta, o próximo salto é parar de decorar comando e deixar o agente consultar o binário: acostume-se a responder qualquer dúvida de sintaxe com ajuda global, árvore de uso e esquema, nessa ordem. O segundo salto é transformar a comparação em hábito de equipe, commitando o arquivo de instruções junto do código para que a escolha fique documentada para quem chega.

- Repositório do CLI, com instalação, quick start, tabela de comandos e fluxos de agente: https://github.com/google-gemini/gemini-api-cli
- Releases com histórico e binários prontos para Mac, Linux e Windows, o lugar de onde você fixa versão em CI: https://github.com/google-gemini/gemini-api-cli/releases
- Biblioteca de skills do Gemini, com a descrição de cada skill e as formas de instalação: https://github.com/google-gemini/gemini-skills
- Nota da skill de desenvolvimento sobre mundo tridimensional interativo em tempo real com Genie 4: https://github.com/google-gemini/gemini-skills/blob/main/skills/gemini-api-dev/SKILL.md
- Post que detalha a avaliação por trás de 87% e 96%: https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills/
- Criação de chave de API no AI Studio: Https://aistudio.google.com/api-keys
- Documentação de configuração de assistentes de código com MCP e skills: https://aistudio.google.com/docs/coding-agents.md
- Formato KDL usado pela saída de uso do binário: https://kdl.dev
- Gerenciador de skills usado na instalação da biblioteca: https://skills.sh

## Além do vídeo

- Instalação das skills pelo Context7, com listagem interativa e com o nome da skill escolhido direto na linha.
- Instalação pelo menu do Antigravity, em Customizations, na entrada de construir com plugins do Google, ou pelo CLI do produto apontando o endereço do repositório.
- Registro do mercado de plugins e instalação da biblioteca dentro de Claude Code, Cursor e Codex, cada um com seu próprio comando.
- Aviso do repositório de skills sobre o `vertex-ai-api-dev`, que mudou de lugar e hoje está em skills/cloud/gemini-api, no repositório google/skills.
- Explorador interativo de comandos do CLI e o catálogo offline de modelos agrupados por capacidade, além da consulta aos modelos vivos da sua chave.
- Comandos de ambiente gerenciado, incluindo ambientes self-hosted, credenciais servidor-side, webhooks com segredo de assinatura e triggers com agenda recorrentente.
- Vozes personalizadas: Desenhar, replicar, listar, inspecionar e excluir uma voz pelo CLI.
- Saída compacta no formato TOON e modo agente, que coloca envelope JSON de erro no stderr e pode ser acionado por variável de ambiente.
- Opção que devolve o envelope bruto da resposta da API em vez de gravar o arquivo local.
- Exemplo que a documentação dá de mudança sutil de boa prática que o modelo não conhece: thought circulation.
- Aviso do repositório de skills: Não é um produto oficialmente suportado do Google e não participa do programa de recompensa por vulnerabilidades.
- Endereço da licença Apache 2.0 e da CC BY 4.0 para quem precisa conferir o texto do contrato de uso.
