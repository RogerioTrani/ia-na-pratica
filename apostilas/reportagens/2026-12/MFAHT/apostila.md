# Claude Code: 30 versões erradas custam menos que 1 briefing perfeito

_2026-12-24 · reportagem_

Um repositório no GitHub com mais de 71 mil estrelas reuniu as práticas de quem usa o Claude Code no dia a dia, e a dica central é contraintuitiva: começar no modo de plano e prototipar em vez de escrever a especificação longa, porque construir ficou barato demais para justificar descrever tudo antes. Nesta apostila você vê como funciona o método de gerar 20 a 30 versões de uma entrega pequena em vez de escrever a especificação perfeita, e quais cuidados impedem que essas versões saiam todas erradas. Você vai aprender a pedir uma entrevista antes de executar, a cortar o trabalho em fatias verticais testáveis de ponta a ponta, a controlar a janela de contexto antes que a qualidade caia, a exigir prova em vez de corrigir pedaço por pedaço e a manter o arquivo de regras curto. No fim, há um passo a passo para aplicar o método hoje em uma entrega sua, os erros mais comuns e um glossário dos termos técnicos.

## Um repositório no GitHub virou a referência de como usar o Claude Code

O Claude Code é o assistente da Anthropic que executa trabalho direto no seu computador: ele lê arquivos, roda comandos e escreve código junto com você. Um repositório no GitHub, github.com/shanraisshan/claude-code-best-practice, reúne essas práticas de uso e chegou a mais de 71,1 mil estrelas, com 7 mil forks e 3.117 commits. O subtítulo do próprio repositório resume a tese em inglês: from vibe coding to agentic engineering - practice makes claude perfect.

O ponto de partida é um comportamento que já tem nome: vibe coding, que é pedir as coisas em linguagem comum e deixar a IA escrever sozinha. A dica que o repositório traz é prototipar em vez de escrever PRDs, sempre começando pelo modo de plano. Planejar continua valendo, mas o custo de construir caiu tanto que passar uma semana só descrevendo tudo virou mau negócio.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Protótipo em vez de PRD: gere 20 a 30 versões

A regra que mais circula entre quem usa a ferramenta cabe em uma linha e está escrita assim no repositório: prototype > PRD, build 20-30 versions instead of writing specs, the cost of building is low so take many shots. PRD é o documento longo de requisitos, aquele arquivo que descreve cada tela, cada regra e cada exceção antes de qualquer linha existir.

A lógica é econômica. Escrever a especificação perfeita custa caro em tempo e, mesmo assim, erra: você descreve de cabeça o que quer e só descobre o problema quando vê o resultado. Gerar 20 a 30 versões de uma entrega pequena custa pouco e produz algo pronto para olhar. O erro deixa de ser risco e vira material de escolha.

Na prática, você pega uma entrega miúda, um relatório, uma tela, e manda gerar as variações de uma vez, em vez de gastar a semana descrevendo. Depois decide olhando o que saiu pronto. Isso só funciona se você souber escolher rápido, e é por isso que as duas seções seguintes existem: uma evita que as versões nasçam tortas, a outra ensina a compará-las.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Antes de gerar as versões, deixe a IA te entrevistar

Gerar muitas versões de uma ideia vaga não gera 30 chances: gera 30 cópias do mesmo mal-entendido. O repositório traz um movimento que fecha essa brecha antes de você mandar executar. A dica original é começar sempre no plan mode, partir de um prompt ou especificação mínima e pedir que a IA te entreviste usando a ferramenta AskUserQuestion; depois, abrir uma sessão nova para executar a especificação combinada.

A entrevista inverte o papel de quem descreve. Em vez de você adivinhar o que a ferramenta precisa saber, ela pergunta o que está faltando e você responde em duas linhas cada pergunta. O combinado que sai daí é curto, específico e substitui o documento longo.

1. Pressione Shift+Tab para alternar entre os modos Ask, Plan e Auto até chegar no modo de plano. Resultado esperado: a conversa começa sem executar nada, apenas descrevendo e combinando.
2. Escreva só o mínimo para entender a ideia, em vez de um documento de requisitos. Resultado esperado: um prompt curto, suficiente para a ferramenta saber o que ainda não sabe.
3. Peça uma entrevista usando a ferramenta AskUserQuestion. Resultado esperado: a IA devolve perguntas sobre o que falta, como para quem é a entrega, qual o formato e o que não pode falhar.
4. Responda às perguntas. Resultado esperado: o combinado está registrado na conversa, no lugar da sua suposição.
5. Abra uma sessão nova, limpa, e mande executar só com o combinado no lugar. Resultado esperado: as versões partem do mesmo ponto de partida, sem carregar o histórico da discussão.

```
Shift+Tab → Ask / Plan / Auto
```

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## O corte certo é a fatia vertical, não as camadas

Existe um erro padrão da IA que estraga todas as versões de uma vez: ela entrega em camadas. Primeiro a fase de banco de dados, depois a fase de API, por último a fase de frontend. O repositório descreve esse comportamento como o padrão e aponta o problema dele: ele atrasa o retorno de ponta a ponta até a última fase. Ou seja, você só descobre se funcionou depois de todo o trabalho pronto.

O corte recomendado é a fatia vertical, chamada de tracer bullet: um pedaço pequeno que atravessa todas as camadas, dados, serviço e tela, no mesmo bloco de trabalho. A diferença prática é o dia em que você consegue julgar. Numa fatia vertical, o resultado já pode ser testado de ponta a ponta no dia em que nasce.

Isso é o que transforma a geração de 20 a 30 versões em método e não em ruído. Se cada versão é testável de ponta a ponta, você compara versões funcionando, com opinião real. Se cada versão é uma camada pela metade, você compara descrições e continua sem saber se o conjunto fecha.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Todos os fluxos dão no mesmo desenho

A geração de muitas versões não é um caso isolado nem uma dica solta. O repositório lista os principais fluxos de trabalho da comunidade e afirma que todos convergem no mesmo padrão arquitetural: pesquisar, planejar, executar, revisar, entregar. Os repositórios dos três fluxos mais populares passam de 300 mil estrelas cada um.

Repare onde o plano aparece nessa sequência: no começo do caminho, antes de executar e revisar. Ele não morreu, mas não precisa consumir sua semana: é um degrau. E a decisão se afina olhando o resultado, não só antes dele.

A mesma lista recomenda duas práticas que reforçam esse desenho: montar um plano por fases, em cada fase com vários testes (unitários, de automação e de integração), e pedir para uma segunda instância revisar o seu plano como um engenheiro sênior faria, em vez de conferir o plano sozinho.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Os números, e o que cada um significa

Cada número abaixo vem do repositório ou das práticas que ele documenta. Vale separar o que cada um mede: alguns indicam adoção, outros são limites técnicos, outros são metas de hábito.

- 71,1 mil estrelas no repositório de práticas: mede adoção da comunidade, não garante que cada dica sirva para o seu projeto.
- 20 a 30 versões: a quantidade de variações que vale gerar para uma entrega pequena antes de escolher uma.
- 1 milhão de tokens: o tamanho da janela de contexto do modelo com 1 milhão de contexto, isto é, a quantidade de texto que a conversa consegue carregar.
- 300 mil a 400 mil tokens: onde o repositório diz que o context rot começa a agir no modelo de 1 milhão, não deixe a sessão passar desse ponto em trabalho que exige inteligência.
- Cerca de 40% da janela: O ponto em que os resultados começam a cair, descrito como o momento em que você atinge uma degradação perceptível.
- 60% da janela: o limite que quem está começando deve ter em mente para pensar em encerrar a conversa.
- Abaixo de 30%: O patamar que quem já tem experiência mantém de forma agressiva, chegando a 60% apenas em tarefas simples.
- 200 linhas: o alvo de tamanho por arquivo de CLAUDE.md.
- 60 linhas: o corte usado por um time específico (humanlayer), que a fonte marca como ainda não totalmente garantido, é referência, não regra universal.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## A conversa envelhece antes do fim

Todo esse método tem um limite: a memória da conversa, e não seu tamanho máximo. A janela é de 1 milhão de tokens, a quantidade de texto que a conversa carrega, mas a qualidade desaba muito antes desse teto. O repositório nomeia dois pontos. O primeiro é o context rot, que começa por volta de 300 mil a 400 mil tokens no modelo de 1 milhão de contexto. O segundo é a zona de queda, em torno de 40% da janela aberta, quando você chega ao ponto em que os resultados degradam.

Os perfis de uso ficam diferentes a partir daí. Quem está começando deve se esforçar para manter abaixo de 40% e, se chegar a 60%, pensar em encerrar. Quem já tem experiência segura abaixo de 30% de forma agressiva e só chega a 60% em tarefas simples. Em trabalho que exige inteligência, a recomendação é não deixar a sessão passar dos 300 mil a 400 mil tokens.

Como isso se liga à geração de versões: Cada tentativa errada, cada leitura de arquivo e cada correção ficam na memória da conversa e a envelhecem. Por isso a recomendação é dura e simples, tarefa nova pede conversa nova, e por isso voltar e re-perguntar vale mais do que corrigir por cima. Tudo aqui rende enquanto a conversa está fresca.

- Use /context para ver quanto da janela você já ocupou antes de decidir se continua na mesma conversa.
- Ao trocar de tarefa, zere com /clear ou resuma com /compact em vez de arrastar o histórico anterior.
- Se a tarefa for genuinamente nova, abra uma sessão nova em vez de aproveitar a conversa velha por conveniência.

```
/context
```

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Exigir prova antes de aceitar a entrega

Quando a resposta vem meia-boca, o impulso é corrigir pedaço por pedaço, com jeitinho. O repositório sugere o oposto: transformar a revisão em um teste que a ferramenta tem que passar. A prática documentada é desafiar o Claude pedindo que ele te interrogue sobre as mudanças e que não abra a entrega final antes de você passar no teste dele.

Isso inverte o jogo da correção. Em vez de você explicar cada defeito, ela tem que sustentar o que fez. O repositório traz também a versão curta do mesmo pedido, e a opção de mandar comparar a diferença entre a branch principal e a sua branch para provar que funciona.

- Outra frase que a mesma fonte registra: Prove to me this works, e peça para o Claude comparar (diff) entre a main e a sua branch.

```
grill me on these changes and don't make a PR until I pass your test.
```

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Quando der errado, mande refazer em vez de emendar

A segunda prática de revisão do repositório é sobre o que fazer depois de uma correção medíocre: em vez de emendar o que saiu ruim, mande refazer usando tudo o que a ferramenta já sabe naquela altura do trabalho. A frase registrada é exatamente esta, e o repositório marca essas dicas com um selo que quer dizer: não fique de babá da ferramenta.

- A mesma seção recomenda não microgerenciar: cole o bug, peça para corrigir e deixe a ferramenta resolver, porque na maior parte dos casos ela mesma corrige.

```
knowing everything you know now, scrap this and implement the elegant solution
```

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## As cinco saídas depois de cada resposta

Cada resposta da ferramenta fecha um ponto de escolha. A prática documentada é tratar cada turno como um ponto de ramificação e escolher entre cinco caminhos, dependendo de quanto do contexto atual você precisa levar adiante: continuar, voltar a um momento anterior, zerar tudo, resumir só o que importa ou delegar para um agente separado.

Voltar vale mais que corrigir. A recomendação é usar /rewind (ou dois Esc) para voltar antes da tentativa que falhou e re-perguntar com o que você aprendeu, em vez de deixar as tentativas erradas mais as correções poluindo o contexto. Antes de voltar, dá para pedir um resumo a partir dali, como um recado que a versão futura da ferramenta deixa para a versão anterior.

Entre resumir e zerar há uma diferença que muda o trabalho. O /compact perde detalhes para manter o ritmo: bom no meio da tarefa, quando detalhes imprecisos ainda servem. O /clear com um resumo curto dá mais trabalho, mas você controla exatamente o que continua, é o caminho certo quando o próximo passo é de alto risco. E o resumo automático não é neutro: ele dispara quando a conversa está no ponto mais fraco, então um /compact com pista do que manter rende mais do que deixar o automático agir.

Na hora de resumir, diga o que deve ficar. Um exemplo de pista é pedir foco na refatoração de autenticação e descartar a depuração de teste. A quinta saída é o subagente, usado como gestão de contexto: a pergunta que você deve fazer é se vai precisar daquela saída de ferramenta de novo ou só da conclusão. Vinte leituras de arquivo, doze buscas e três becos sem saída ficam no contexto do agente filho, e só o relatório final volta para a conversa principal.

Por último, o critério de separação: Tarefa nova é sessão nova. Tarefas relacionadas, como escrever a documentação do que você acabou de construir, podem reaproveitar o contexto por eficiência, mas tarefa genuinamente nova merece uma sessão fresca.

- Continue: Leve o contexto adiante quando o passo seguinte depende do que já foi feito.
- /rewind (ou dois Esc): volte antes da tentativa que falhou e re-pergunte com o que aprendeu.
- /clear: zere tudo e recomece com um resumo curto que você escreve.
- /compact: resuma o que importa, dizendo o que deve ficar e o que pode sair.
- Subagente: Delegue para manter a conversa principal limpa e focada.

```
/rewind
/clear
/compact
/compact focus on the auth refactor, drop the test debugging
```

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## O briefing fixo: CLAUDE.md e .claude/rules

O método de gerar versões precisa de um ponto fixo: o arquivo de regras que a ferramenta lê no começo de toda conversa. O CLAUDE.md é esse arquivo, e nele o tamanho manda. A recomendação é mirar abaixo de 200 linhas por arquivo, com 60 linhas no arquivo da equipe HumanLayer, número que a fonte marca como ainda não totalmente garantido.

Passou disso, dá para dividir as instruções. Os arquivos em .claude/rules/*.md carregam automaticamente em toda sessão, igual ao CLAUDE.md. Dá também para adicionar um frontmatter com paths e fazer o carregamento ser preguiçoso: a regra só entra quando a ferramenta mexe em arquivos que combinam com aquele padrão. E quando um arquivo cresce e a ferramenta começa a ignorar instruções de domínio, envolve a regra em uma tag important com um if, para reduzir a chance de ser descartada.

O teste de que o arquivo está completo é prático e binário: qualquer pessoa deve conseguir abrir o Claude, dizer run the tests e ter isso funcionando de primeira. Se não funciona, o CLAUDE.md está sem os comandos de setup, build e teste. Regra que a ferramenta ignora já virou ruído no meio do caminho.

Cuidado com o que cada arquivo deve guardar: comportamento que dá para impor de forma determinística pelo settings.json, como atribuição, permissões e modelo, não deve virar instrução escrita no CLAUDE.md.

```
CLAUDE.md
.claude/rules/*.md
```

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## O método em quatro movimentos

Juntando as partes, o método fica em quatro movimentos, e a ordem importa.

- Entrega pequena, várias versões: Escolha uma coisa miúda do seu dia e mande gerar 20 a 30 variações em vez de escrever a especificação perfeita.
- A IA entrevista antes de executar: No modo de plano, com um prompt mínimo, deixe a ferramenta perguntar o que falta e responda; depois execute numa conversa nova, só com o combinado.
- Cada fatia atravessa o sistema todo: Corte em fatia vertical, com dados, serviço e tela no mesmo pedaço, para testar de ponta a ponta no dia em que ela nasce.
- O plano vem antes, o resultado ajusta: Planejar continua no começo, antes de executar e revisar, e o protótipo evita que vire aposta às cegas.
- E o limite: Tudo isso rende enquanto a conversa está fresca, tarefa nova pede conversa nova.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Como funciona na prática

Exemplo: Imagine que toda semana você refaz o mesmo relatório. Em vez de passar a semana descrevendo como ele deveria ser, você escolhe essa entrega miúda e escreve só o mínimo que dá para entender a ideia.

Imagine que você abre no modo de plano com Shift+Tab e pede a entrevista com a ferramenta AskUserQuestion. A resposta vem com as perguntas que faltavam: para quem é o relatório, qual o formato, o que não pode falhar. Você responde em poucas linhas e abre uma sessão nova, limpa, com só o combinado no lugar.

Exemplo: Na hora de mandar executar, você pede uma fatia vertical, os dados do relatório, a regra que o calcula e a tela que o mostra no mesmo pedaço, em vez de deixar a ferramenta fazer primeiro o banco, depois a regra, depois a tela. Assim o relatório já pode ser aberto e conferido de ponta a ponta no dia em que nasce.

Imagine que você manda gerar 20 a 30 versões dessa fatia e compara olhando cada uma pronta, com o teste de ponta a ponta aprovado. Escolhe uma, e o plano do que fazer em seguida vira consequência do que você viu, não uma aposta feita antes de ver qualquer coisa. Se em algum momento a ideia estava vaga demais, você volta atrás e deixa a ferramenta te entrevistar antes de mandar executar.

Exemplo: Se a primeira versão sair meia-boca, você não emenda pedaço por pedaço, manda refazer usando tudo o que a ferramenta já sabe naquela altura do trabalho e exige prova antes de aceitar.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## O que você pode fazer

Comece com uma coisa só do seu dia: A página de vendas, o e-mail padrão, aquele relatório que se repete. O objetivo é trocar a semana descrevendo pela tarde escolhendo.

1. Escolha uma entrega miúda que você refaz com frequência. Resultado esperado: um alvo pequeno o bastante para caber em várias versões.
2. Escreva só o mínimo que dá para entender a ideia, sem documento de requisitos. Resultado esperado: um prompt curto e suficiente para a ferramenta saber o que perguntar.
3. Abra no modo de plano com Shift+Tab, alternando entre Ask, Plan e Auto. Resultado esperado: a conversa começa sem executar nada.
4. Peça a entrevista com a ferramenta AskUserQuestion e responda às perguntas. Resultado esperado: o combinado escrito no lugar das suas suposições.
5. Abra uma sessão nova e mande executar uma fatia vertical: dados, serviço e tela no mesmo pedaço. Resultado esperado: dá para testar de ponta a ponta no dia em que a fatia nasce.
6. Gere 20 a 30 versões da entrega e compare olhando cada uma pronta. Resultado esperado: você escolhe pelo que está funcionando, não pela descrição.
7. Antes de aceitar, exija prova: Peça que a ferramenta te interrogue sobre as mudanças e compare a sua branch com a main. Resultado esperado: a entrega só sai depois que você passa no teste.
8. Ao trocar de tarefa, abra conversa nova; se continuar na mesma, volte com /rewind ou resuma com /compact dizendo o que deve ficar. Resultado esperado: a janela não envelhece com tentativas erradas dentro.
9. Escreva no CLAUDE.md os comandos de setup, build e teste, mantendo cada arquivo abaixo de 200 linhas e dividindo em .claude/rules/ quando crescer. Resultado esperado: qualquer pessoa abre a ferramenta, pede para rodar os testes e funciona de primeira.
10. Confira com /context quanto da janela você já usou antes de decidir se continua na mesma conversa. Resultado esperado: você sabe se ainda está na zona em que o resultado é bom.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Erros comuns e cuidados

Quase todo fracasso nesse método tem uma causa repetida. Antes de confiar no que sai, confira estes pontos.

- Rodar a ideia vaga sem entrevista: As 30 versões saem todas tortas juntas, e o trabalho desperdiçado é o mesmo de escrever uma especificação errada.
- Deixar a IA entregar em camadas, banco, depois API, depois tela: o retorno de ponta a ponta fica adiado até a última fase e você só descobre o problema no fim.
- Arrastar as tentativas erradas na mesma conversa: voltar com /rewind e re-perguntar vale mais do que corrigir por cima, porque as tentativas falhas somadas às correções poluem o contexto.
- Confiar no resumo automático: Ele dispara quando a conversa está no ponto mais fraco, então um /compact com pista do que manter rende mais.
- Confundir /compact com /clear: o /compact perde detalhes para manter o ritmo e serve no meio da tarefa; clear com um resumo curto exige mais trabalho, mas você controla o que continua, use quando o próximo passo for de alto risco.
- Arquivo de regras longo demais: Passou disso, a IA passa a ignorar as instruções e elas viram ruído no meio do caminho.
- Tratar 60 linhas como regra universal: Esse corte é a prática de um time e a própria fonte marca como ainda não totalmente garantido; o alvo geral é abaixo de 200 linhas por arquivo.
- Colocar no CLAUDE.md o que o settings.json pode impor de forma determinística, como atribuição, permissões e modelo.
- Deixar migrações pela metade: Frameworks parcialmente migrados confundem o modelo, que pode escolher o padrão errado.
- Ler as estrelas como garantia: 71,1 mil estrelas mostram que o repositório é referência, não que cada dica se aplica ao seu projeto sem conferência.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Glossário

- Claude Code: Assistente da Anthropic que executa trabalho direto no seu computador, lendo arquivos, rodando comandos e escrevendo código.
- Vibe coding: Pedir as coisas em linguagem comum e deixar a IA escrever sozinha.
- PRD: Documento longo de requisitos que descreve o produto antes de ele ser construído.
- Protótipo: Versão construída de fato, feita para ser olhada e testada, em contraste com a descrição escrita.
- Plan mode: Modo da conversa em que se combina o que será feito antes de executar; Shift+Tab alterna entre Ask, Plan e Auto.
- AskUserQuestion: Ferramenta que faz a IA perguntar o que falta na sua ideia, em vez de você adivinhar o que ela precisa.
- Fatia vertical (tracer bullet): Pedaço pequeno de trabalho que atravessa todas as camadas, dados, serviço e tela, e pode ser testado de ponta a ponta no dia em que nasce.
- Token: Unidade de texto que a conversa carrega; a janela de contexto mede o quanto ela suporta.
- Janela de contexto: A quantidade de texto que a conversa consegue carregar, de 1 milhão de tokens no modelo de 1 milhão.
- Context rot: Degradação de resultado que começa por volta de 300 mil a 400 mil tokens no modelo de 1 milhão de contexto.
- Dumb zone: Ponto em torno de 40% da janela em que os resultados começam a cair.
- /rewind: volta a conversa para um momento anterior, antes da tentativa que falhou; dois Esc fazem o mesmo.
- /clear: zera o contexto da conversa, e você recomeça com um resumo curto que escreve.
- /compact: resume a conversa mantendo o que importa; perde detalhes para manter o ritmo.
- /context: mostra quanto da janela de contexto você já usou.
- Subagente: Instância separada que trabalha numa tarefa e devolve só o resultado final, mantendo o contexto principal limpo.
- CLAUDE.md: Arquivo de regras que a ferramenta lê no começo de toda conversa; o alvo é ficar abaixo de 200 linhas por arquivo.
- .claude/rules/*.md: arquivos de regras que carregam automaticamente em toda sessão, igual ao CLAUDE.md, e podem ser divididos para caber no tamanho.
- Frontmatter com paths: Cabeçalho que faz uma regra carregar só quando a ferramenta toca em arquivos que combinam com aquele padrão.
- Settings.json: Arquivo de configuração em que comportamento determinístico, atribuição, permissões, modelo, deve ser imposto em vez de escrito como instrução.
- PR: Pull request, a entrega de código que pede para ser incorporada ao projeto principal.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Para onde ir depois

O repositório em si orienta o uso: Leia-o como curso, não como workflow ou skill, é material de referência primeiro, e as coisas você roda depois.

- Trate o repositório como curso de referência, não como um fluxo pronto para copiar.
- Aprenda as primitivas, agentes, comandos, skills e hooks, e monte o seu próprio fluxo a partir delas.
- Rode /weather-orchestrator para ver um fluxo completo de comando → agente → skill e usar como modelo em qualquer trabalho de desenvolvimento.
- Aponte o Claude para a seção de dicas e truques dentro do seu próprio projeto e peça sugestões de edição, principalmente de como reestruturar o seu CLAUDE.md.
- Atualize o Claude Code diariamente e comece o dia lendo o changelog.
- Comece hoje com uma entrega só do seu dia: Escreva o mínimo, deixe a ferramenta te entrevistar e gere as versões de uma fatia vertical.

Fonte: <https://github.com/shanraisshan/claude-code-best-practice>

## Além do vídeo

- Usar outros modelos dentro do Claude Code, Codex, Gemini, GPT, Kimi, DeepSeek e modelos locais, por plugin, por MCP ou por router; o musistudio/claude-code-router tem 34 mil estrelas e roteia a API para qualquer provedor compatível, com escolha de modelo por tarefa.
- Onde cada primitiva mora no projeto: Subagentes em .claude/agents/<name>.md, comandos em .claude/commands/<name>.md, skills em .claude/skills/<name>/SKILL.md, hooks em .claude/hooks/.
- Comandos repetidos viram skill ou comando: Se você faz algo mais de uma vez por dia, transforme em comando, e guarde em .claude/commands/ versionado no git.
- Skills têm divulgação progressiva: Pastas com references/, scripts/ e examples/, uma seção de Gotchas registrando os pontos onde a ferramenta falha, e a descrição escrita como gatilho de disparo, não como resumo.
- Hooks por demanda: /careful bloqueia comandos destrutivos, /freeze bloqueia edições fora de um diretório, e um hook de PostToolUse formata o código para evitar falha de CI.
- Ultrareview em beta: /code-review ultra e claude ultrareview [target], com rastreamento de tarefas da revisão em andamento.
- /loop para monitoramento recorrente local e /schedule para tarefas recorrentes na nuvem que rodam com a máquina desligada.
- Dicas de Git: PRs pequenos e focados (mediana de 118 linhas em uma amostra de 141 PRs e 45 mil linhas alteradas em um dia), squash merge para histórico linear e commit ao menos uma vez por hora.
- Auto mode em vez de dangerously-skip-permissions: um classificador baseado em modelo decide se cada comando é seguro e pausa para perguntar quando é arriscado; /sandbox reduz pedidos de permissão com isolamento de arquivo e rede, com 84% de redução registrada internamente.
- /less-permission-prompts escaneia o histórico da sessão e devolve uma lista recomendada de comandos seguros para colar no settings.
- Se você estourar o limite, confira Settings → Usage → Reset for free antes de pagar: a Anthropic concede resets gratuitos ocasionalmente, e o reset feito na web também destrava o Claude Code nos planos Max ou Ultra.
- Busca agêntica com glob e grep supera RAG no Claude Code: bancos vetoriais foram testados e descartados porque o código sai de sincronismo e as permissões ficam complexas.
