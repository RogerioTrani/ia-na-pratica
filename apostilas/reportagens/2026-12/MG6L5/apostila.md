# Teardown: uma frase vira máquina que gira em 3D

_2026-12-19 · reportagem_

Esta apostila ensina cinco skills do Claude que transformam texto em peça visual interativa — Teardown, Anatomy, Factory, Tiny Charts e C-Code — e explica o que é uma skill, como ela muda a forma como o modelo responde e por que isso importa quando você precisa explicar um produto técnico para quem não vai esperar a sua fala.

## Como usar esta lista

Esta lista cobre cinco skills do Claude que transformam texto em peça visual: Teardown, Anatomy, Factory, Tiny Charts e C-Code. As cinco têm a mesma lógica de trabalho: você entrega uma frase ou a descrição de um produto e recebe algo que a outra pessoa consegue olhar, girar e entender sozinha, sem narração sua por trás. Elas aparecem dentro do claude-melhores-skills, uma curadoria em português das melhores skills para o Claude, organizada em 23 frentes de trabalho, em que cada entrada diz o que instalar, para que serve e quando usar.

A lista serve para quem precisa explicar coisa técnica: quem vende produto físico e mostra o miolo na chamada, quem apresenta arquitetura ou processo, quem publica dado difícil e precisa de um visual que segure quem está rolando o feed. Para cada skill você vai ler o que ela faz, para que serve, quando escolher ela em vez da vizinha, com que tecnologia ela trabalha e como dar o primeiro passo.

Depois dos itens vêm os blocos de instalação e a matriz de compatibilidade, porque a parte que mais estraga demonstração não é o desenho: é a skill não rodar no ambiente onde você vai apresentar. E antes dos itens está a explicação do que é uma skill, que muda a leitura de tudo o que vem depois.

## O que é uma skill (e o que não é)

O Claude sozinho escreve bem sobre qualquer coisa, mas cada resposta sai de um jeito. Uma skill é um pacote de instruções que você instala dentro dele e passa a chamar: ele para de improvisar e entrega sempre no mesmo formato, com os mesmos cuidados. Na Teardown, esse formato é uma cena 3D interativa montada a partir do seu texto; em outras skills, o formato é uma planta técnica, uma esteira em miniatura ou um gráfico animado.

Existe diferença prática entre skill e plugin. A maioria das skills vem do ecossistema de instalação por linha de comando, com um comando único por skill. Plugin não é skill solta: ele instala pelo Claude Code, pelo marketplace. Isso importa porque o caminho de instalação muda e, com ele, o lugar onde a coisa vai rodar.

O repositório de curadoria é catálogo, não espelho: cada skill aponta para o repositório original de quem criou, e crédito, código e licença continuam sendo do autor. O instalador do catálogo não copia nada para dentro dele — ele chama o comando de instalação para cada fonte, o que mantém a versão sempre atual e a licença íntegra. Na prática, você instala da mão de quem fez, e a curadoria só diz o que vale a pena e por quê.

O pacote funciona em três lugares: o Claude Code, o Claude.ai, que é o Claude no navegador e nos aplicativos, e o Cowork. Não existe Claude Design como produto: os ambientes são esses três mais a API. E um ponto de atenção: não há nada instalado do lado de quem assiste quando a cena é entregue no navegador, o que é justamente o que torna essas skills úteis numa conversa com cliente.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Por onde começar

O caminho mais curto até a primeira peça não é instalar tudo: é escolher um objeto, uma frase e uma skill. Faça nesta ordem.

1. Escolha um objeto real que você explica toda semana numa chamada de venda: o produto montado, a embalagem, o aparelho que você usa todo dia. Resultado esperado: um objeto só, não uma lista de desejos.
2. Escreva uma frase descrevendo esse objeto como você falaria em voz alta. Resultado esperado: uma frase sua, que é a entrada única da Teardown.
3. Abra o catálogo e leia a entrada da skill escolhida, que diz o que instalar, para que serve e quando usar. Resultado esperado: você tem o comando de instalação exato antes de prometer qualquer coisa.
4. Confira na matriz de compatibilidade em qual dos três ambientes essa skill entra de fato. Resultado esperado: você sabe se a demonstração roda no navegador da reunião ou se precisa do Claude Code aberto na sua máquina.
5. Instale a skill, rode a cena e teste os três gestos: girar, abrir a carcaça, aproximar. Resultado esperado: você decide se a peça ensina mais que o seu slide antes de levá-la ao cliente.
6. Meça o efeito na próxima reunião: comece por um objeto só e veja quanto sobra de explicação. Resultado esperado: você sabe se a cena substituiu a sua fala ou só enfeitou.

## Teardown

A Teardown cria animações 3D interativas de máquina a partir de uma frase. Você descreve a máquina numa frase e recebe a peça montada em 3D, com movimento suave e aparência realista. O espectador gira, aproxima, abre a carcaça e olha o conjunto por dentro, e vê a engrenagem trabalhando. A entrada é uma frase sua, e só: não há modelo 3D para importar nem arquivo para entregar antes.

O detalhe que define o uso é onde ela roda: a cena roda no navegador, então ninguém do outro lado precisa instalar nada. O resultado tem cara de vídeo de desmontagem técnica de estúdio, mas sai numa janela comum de internet. É o formato certo para mostrar um produto técnico a quem não vai esperar a sua explicação, porque a pessoa explora sozinha e no ritmo dela.

Escolha a Teardown quando o argumento depende de mostrar o miolo de algo que existe: um aparelho, um mecanismo, um conjunto montado. Um vídeo é assistido parado; uma peça em que a pessoa mexe fica na memória. Se o seu objetivo é fazer o outro entender a construção interna sem depender da sua voz por uma hora, ela é a primeira escolha da lista.

- Tecnologia: cena 3D interativa, com movimento suave e aparência realista, renderizada no navegador de quem assiste.
- Entrada: uma frase sua descrevendo a máquina, como única informação de partida.
- Interação esperada do lado do espectador: girar, aproximar e abrir a carcaça para ver o conjunto por dentro.
- Quando escolher: produto técnico real, que precisa ser entendido por dentro por quem não vai ouvir a explicação inteira.
- Como começar: pegue o objeto que você mais explica numa chamada de venda, escreva uma frase sobre ele e peça a versão interativa na Teardown.
- Antes de prometer demonstração: leia a entrada da skill no catálogo, que traz o que instalar e a coluna de onde ela funciona.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Anatomy

A Anatomy faz o caminho inverso da foto bonita. Você entrega um produto, ou até uma ideia abstrata, e recebe uma planta técnica animada, funcionando peça por peça. Em vez de mostrar a casca, ela mostra o desenho de como aquilo anda: é a planta do seu produto se desenhando sozinha, sem desenhista.

Isso resolve um tipo específico de conversa, a de quem precisa entender o miolo antes de aceitar o preço. Compra técnica, aprovação de engenharia, due diligence: nessas mesas, a imagem bonita gera desconfiança, e a planta animada gera entendimento. Ela também serve para ideia que ainda não tem forma, porque a entrada pode ser abstrata.

Escolha a Anatomy quando o objeto da conversa é o funcionamento, não a aparência, e quando você tem um público que pergunta por dentro antes de perguntar por fora. É a irmã conceitual da Teardown: as duas mostram o miolo, mas a Teardown entrega um modelo que se gira e a Anatomy entrega o desenho técnico em movimento.

- Tecnologia: animação de planta técnica, com o mecanismo funcionando peça por peça.
- Entrada: um produto concreto ou uma ideia abstrata.
- Quando escolher: o interlocutor precisa entender o interior antes de discutir preço, escopo ou viabilidade.
- Ponto de atenção de ambiente: na matriz do catálogo, a linha de diagramas, onde aparece a anatomy, marca ✅ no Claude Code, ❌ no Claude.ai e.
- Como começar: descreva o produto em uma frase e peça a planta técnica animada, conferindo antes a entrada do catálogo.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Factory

A Factory é especialista em linhas de montagem 3D em miniatura. Ela mostra os gargalos reais do processo, e a escala vai de uma padaria de croissant até uma giga fábrica. A cena é pequena o suficiente para caber numa página de produto ou num post, mas carrega a informação de fluxo que um diagrama estático não carrega.

O argumento de venda dela é didático: se você precisa explicar por que a produção trava, a esteira entupindo no ponto exato ensina mais que um slide com setinha. O gargalo deixa de ser uma palavra num relatório e vira um lugar na tela, onde a peça para e acumula.

Escolha a Factory quando o assunto é processo, não objeto: throughput, fila, etapa que estrangula, dependência entre postos. É a skill certa para reunião de operação e para justificar investimento em uma etapa específica, porque ela mostra onde a linha perde tempo em vez de afirmar que perde.

- Tecnologia: linha de montagem 3D em miniatura, com gargalos visíveis no ponto do processo.
- Escala coberta: de uma padaria de croissant até uma giga fábrica.
- Formato de saída pensado para caber em página de produto ou post.
- Quando escolher: explicar por que a produção trava, onde está o gargalo e qual etapa merece investimento.
- Como começar: descreva o processo em uma frase, com a etapa que você suspeita ser o gargalo, e peça a linha em miniatura.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Tiny Charts

A Tiny Charts é a saída para quem não curte 3D. Ela entrega animação 2D de divulgação científica, com 28 estilos desenhados à mão. O traço parece feito por uma pessoa, não por um modelo pronto, o que muda a recepção do conteúdo: dado com cara de caderno é lido como explicação, não como gráfico gerado.

São 28 estilos disponíveis, e o ganho prático é poder trocar de visual sem trocar de ferramenta. Você mantém o mesmo fluxo de trabalho e muda a linguagem do desenho, o que serve para publicar o mesmo número em canais diferentes sem refazer a peça do zero.

Escolha a Tiny Charts quando o produto da conversa é um dado difícil e o público está num feed, não numa sala. Um número complexo publicado em estilo de divulgação científica segura quem está rolando a tela, enquanto o 3D interativo pede uma atenção que o feed não dá.

- Tecnologia: animação 2D de divulgação científica, com traço desenhado à mão.
- Volume de estilo: 28 visual disponíveis, trocáveis dentro da mesma ferramenta.
- Quando escolher: dado difícil para público que consome em feed, sem paciência para girar modelo.
- Como começar: leve o dado e o contexto em uma frase e escolha um estilo antes de pedir a versão final.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## C-Code

A C-Code cria análise de produto e fluxograma limpos. O ponto forte dela está na saída: o resultado já é exportado como vídeo. Quem explica fluxo de decisão ou tela de produto corta a etapa de montar animação em editor, que é normalmente o pedaço mais caro em tempo de todo esse trabalho.

O ganho é de formato, não de desenho. Fica uma peça curta e organizada no lugar daquele arquivo cheio de caixas e setas, pronta para enviar ou projetar. Isso muda a rotina de quem faz revisão de produto: o fluxograma deixa de ser rascunho interno e passa a ser entregável.

Escolha a C-Code quando o que precisa ser comunicado é sequência: telas, decisões, caminhos de usuário, etapas de um serviço. Nas outras skills desta lista a peça é interativa ou desenhada; aqui a peça é o arquivo pronto, e o destinatário não precisa fazer nada além de dar play.

- Tecnologia: análise de produto e fluxograma com exportação direta em vídeo.
- Ganho concreto: elimina a etapa de montar a animação em editor de vídeo.
- Quando escolher: fluxo de decisão, tela de produto, jornada com etapas encadeadas.
- Como começar: descreva o fluxo com os pontos de decisão e peça a saída já em vídeo.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Instalar a curadoria inteira

Se a ideia é testar mais de uma skill, o catálogo tem um instalador que faz o trabalho braçal de uma vez. Ele não copia nada para dentro do repositório: para cada skill, ele chama o comando de instalação da fonte original, o que mantém crédito, código e licença com quem criou e a versão sempre atualizada.

Rode os comandos num terminal, dentro de uma pasta vazia onde você queira o clone. O caminho muda conforme o sistema: em Mac e Linux é o script bash; no Windows, o script PowerShell.

1. Clone o repositório da curadoria. Resultado esperado: a pasta claude-melhores-skills criada no seu computador.
2. Entre na pasta. Resultado esperado: o terminal posicionado dentro do repositório.
3. Rode o instalador do seu sistema. Resultado esperado: as skills sendo instaladas direto das fontes originais, uma por vez.
4. No Claude Code, adicione o plugin de processo listado na seção seguinte. Resultado esperado: o pacote de disciplina de trabalho disponível junto das skills.

```
git clone https://github.com/aliborhothamud/claude-melhores-skills.git
cd claude-melhores-skills
bash instalar.sh          # Mac/Linux
# Windows (PowerShell):   ./instalar.ps1
```

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Instalar uma skill ou um plugin

Para montar um pacote menor e só instalar o que você vai usar de fato, o caminho é por item. A maioria das skills vem do ecossistema de instalação por comando, e o endereço é o do repositório original do autor. Plugins, como o pacote de processo, não seguem essa rota: entram pelo marketplace do Claude Code.

1. Instale uma skill avulsa informando autor, repositório e nome da skill. Resultado esperado: a skill disponível nas suas conversas.
2. Para que a skill valha em todos os projetos, adicione a opção global no mesmo comando. Resultado esperado: você não precisa reinstalar a cada repositório.
3. Instale um plugin pelo marketplace do Claude Code. Resultado esperado: o pacote completo entra como plugin, não como skill solta.
4. Confirme o nome exato da skill na entrada do catálogo antes de digitar. Resultado esperado: o slug bate com a fonte, e você não instala uma variação com nome parecido.

```
npx skills add <autor/repo@nome-da-skill>
# global (vale em todos os projetos): adicione -g
/plugin marketplace add obra/superpowers
/plugin marketplace add <marketplace>
```

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Onde cada skill roda

![A mesma skill roda em Claude Code, Claude.ai e Cowork, cada um à sua maneira.](figuras/11-onde-cada-skill-roda.png)

_A mesma skill roda em Claude Code, Claude.ai e Cowork, cada um à sua maneira._

Rodar em todo lugar não é a mesma coisa que funcionar em todo lugar. O mesmo arquivo de skill roda em Claude Code, Claude.ai (web e aplicativos) e Cowork, mas o que ele consegue fazer depende do que a skill precisa: algumas são instrução pura e funcionam em qualquer um dos três; outras exigem ambiente, dependência ou conector ligado.

Nos ambientes que não são o Claude Code, o movimento é ligar Code Execution + Skills e subir a pasta da skill, ou apontar o repositório Git dela, em Settings → Capabilities → Skills. No Claude Code a skill é nativa. A legenda da matriz do catálogo é assim: ✅ funciona, ❌ não roda,.

Leia a sua linha na tabela abaixo antes de marcar uma demonstração. As skills de visual que pedem geração de animação, diagrama ou vídeo são justamente as que mais frequentemente ficam fora do Claude.ai e aparecem como.

- Skills de processo, como o pacote superpowers: ✅ Claude Code, ✅ Claude.ai, ✅ Cowork.
- Marketing e Produto & PM: ✅ nos três ambientes.
- Dev de conhecimento, como react-expert, typescript-pro, supabase, secure-code-guardian e capacitor: ✅ nos três.
- Design de geração, como frontend-design, canvas-design e ui-ux-pro-max: ✅ nos três.
- Prompt e GSAP: ✅ nos três.
- Design com hook ou dependência, como impeccable, huashu-design e logo-generator: ✅ Code, ❌ Claude.ai,.
- Vídeo, nos conjuntos Remotion e HyperFrames: ✅ Code, ❌ Claude.ai,.
- Browser e testes, como webapp-testing: ✅ Code, ❌ Claude.ai,.
- Research local, como last30days: ✅ Code, ❌ Claude.ai,.
- Diagramas, na linha que traz diagram-design e anatomy: ✅ Code, ❌ Claude.ai,.
- Entender codebase, nas skills understand-: ✅ Code, ❌ Claude.ai,.
- Forecast com modelo local, como timesfm-forecasting: ✅ Code, ❌ Claude.ai,.
- Estatística em Python, como statsmodels: ✅ Code,.ai, ✅ Cowork.
- Economia de token de instrução pura, como caveman, help, commit e review: ✅ nos três.
- Economia de token com hook, script ou subagente, como compress, cavecrew, stats e TokenEconomizer: ✅ Code, ❌ Claude.ai,.
- MCP-backed, como skill-builder, sentry-fix, Notion e Canva: ✅ no Claude Code com a ressalva ¹,.ai com ¹, ✅ no Cowork com ¹, porque dependem do MCP ou do conector ligado.
- Resumo por símbolo na coluna Onde das tabelas do catálogo: 🟢 funciona em qualquer Claude, entre Code, Web e Cowork; 🔧 precisa de ambiente, ou seja, Code ou Cowork.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Os números que valem leitura

![274 skills, 23 frentes de trabalho e 28 estilos: tamanho de catálogo, não nota.](figuras/12-os-numeros-que-valem-leitura.png)

_274 skills, 23 frentes de trabalho e 28 estilos: tamanho de catálogo, não nota._

Os números ajudam a calibrar expectativa, desde que cada um seja lido com o recorte certo. Nenhum deles é nota de qualidade: eles dizem tamanho de catálogo e volume de opção, não desempenho no seu caso.

- Cerca de 274 é o total de skills curadas que o catálogo declara. É contagem do índice em português, o que não diz se qualquer uma delas serve ao seu trabalho nem quando foi testada.
- 23 é o número de frentes de trabalho em que essas skills estão organizadas. Serve para navegação: você entra pela frente do seu problema e não pela lista inteira.
- 28 é a quantidade de estilos desenhados à mão disponíveis na Tiny Charts. É volume de opção visual dentro de uma única ferramenta, não garantia de que um estilo específico combine com o seu dado.
- 3 é o número de ambientes onde o pacote funciona: Claude Code, Claude.ai e Cowork. Fora desses três, a referência do catálogo é a API, e isso não significa que cada skill funcione nos três.
- 5 é o número de skills desta lista que transformam frase em peça visual, dentro de um catálogo muito maior: a sua busca não para aqui.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## As frentes do catálogo

As skills não estão misturadas: o índice organiza tudo em frentes, cada uma com indicação de para quem serve. Para quem trabalha com produto e comunicação técnica, as frentes abaixo são as que mais aparecem no caminho, e vale abrir cada uma antes de montar o seu próprio pacote.

- Processo e disciplina: tornar o Claude Code mais confiável, com TDD, debugging e planos.
- Desenvolvimento: React, TypeScript, Supabase, Capacitor, segurança e performance.
- Fluxo de engenharia: workflows de desenvolvimento disciplinados, com especificação, protótipo e depuração.
- Design e UI: interface, protótipo e auditoria visual e de acessibilidade.
- Motion e animação: fazer a interface se mexer com critério, na web e em React Native.
- Taste e direções de estilo: injetar uma estética antes de construir, em vez de auditar depois.
- Diagramas e explicadores: diagrama editorial pronto para apresentar e ilustração técnica isométrica.
- Vídeo: Reels e anúncios programáticos, em React ou em HTML, e engenharia reversa de vídeo pronto.
- Produto e PM: PRD, discovery, estratégia, métricas e priorização.
- Economia de tokens: cortar custo de saída e fazer o contexto durar mais.
- QA e testes: ponteira a ponta, API, mobile, acessibilidade, teste instável e triagem de falha.
- Entender codebase: transformar um repositório em grafo navegável e tirar dúvida sobre ele.
- Dados, pesquisa e saúde: previsão, análise e gráfico em Python, pesquisa acadêmica e farmacologia.
- Engenharia reversa de software: entender como um aplicativo ou binário faz o que faz.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## O plugin do Xcode, quando o trabalho é iOS

O plugin do Xcode não é skill solta: é plugin da Apple publicado no marketplace oficial da Anthropic desde 06/11/2026. Com ele, o Claude builda, roda e testa o aplicativo iOS, dirige o simulador e o iPhone com toque, arraste e digitação, lê log de build e console, renderiza a prévia do SwiftUI e busca na documentação da Apple, sem você abrir o Xcode. Ele traz o MCP do Xcode, com 54 ferramentas no Xcode 27.2, e 16 skills da Apple, entre SwiftUI, acessibilidade, App Intents e xctrace. O código vem de dentro do próprio Xcode e atualiza junto com ele.

É um caminho limitado por design: funciona apenas no Claude Code, no Mac. Serve também a aplicativos Capacitor ou React Native depois de gerada a pasta ios/, e os casos claros de uso são build quebrado, o pedido de rodar no simulador e mostrar a tela, e a suíte de testes do Xcode. Antes de tudo, aceite a licença, instale o plugin e ligue o acesso de agentes, com a pasta dos seus projetos liberada.

1. Aceite a licença do Xcode num terminal, se ele acabou de atualizar. Resultado esperado: os comandos que passam pelo xcrun voltam a funcionar.
2. Instale o plugin pelo marketplace oficial, no Terminal, e confirme o comando xcrun que ele mostra. Resultado esperado: o plugin aparece disponível nas suas sessões do Claude Code.
3. Ligue o acesso de agentes ao Xcode. Resultado esperado: o Claude consegue dirigir simulador e aparelho.
4. Libere a pasta dos seus projetos, com a opção sempre ativa. Resultado esperado: o agente lê e roda o seu projeto sem pedir pasta por pasta.
5. Peça o primeiro teste real: rode no simulador e mostre a tela. Resultado esperado: você recebe a captura da tela e o log, sem abrir o Xcode.

```
sudo xcodebuild -license accept                      # se o Xcode acabou de atualizar
claude plugin install xcode@claude-plugins-official  # no Terminal; confirme o comando xcrun mostrado
sudo xcrun mcp-server enable                         # liga o acesso de agentes ao Xcode
sudo xcrun mcp-server allow-folder ~/seus-projetos --always
```

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Cuidados

Antes de instalar qualquer uma dessas skills, três checagens evitam a maior parte dos problemas: confirmar que a skill roda no ambiente onde você vai apresentar, confirmar que a licença do autor é compatível com o uso comercial que você pretende fazer e confirmar que a demonstração saiu como esperado na sua máquina, não só na de quem gravou o exemplo.

- Confira a matriz de compatibilidade skill por skill antes de prometer demonstração a um cliente: o alcance muda de uma para outra, e a mesma skill que roda no Claude Code pode não rodar no Claude.ai.
- . Não trate.
- ¹ na matriz significa que a skill precisa do MCP ou do conector ligado. Sem ele, o comportamento esperado não aparece.
- Catálogo é curadoria, não repositório do código: licença, crédito e manutenção são do autor original, e a instalação é feita direto da fonte. Para uso comercial, leia a licença no repositório do autor.
- Cerca de 274 skills é a contagem declarada pelo catálogo, número aproximado, que muda com o tempo. Não é nota de qualidade nem resultado de teste.
- O mesmo arquivo roda em Claude Code, Claude.ai e Cowork, mas em qualquer um deles você precisa ligar Code Execution + Skills e subir a pasta ou apontar o repositório Git da skill em Settings → Capabilities → Skills. No Claude Code é nativo.
- Não existe Claude Design como produto. Os ambientes são Claude Code, Claude.ai, Cowork e a API: se alguém prometer algo nesse nome, confirme o que está sendo vendido.
- No plugin do Xcode, o aceite é humano: o comando local de instalação só é aceito quando uma pessoa o executa num terminal, e recusado de dentro de uma sessão, mesmo com --accept-command.
- Licença do Xcode pendente quebra mais do que o próprio Xcode: /usr/bin/python3 e git passam pelo xcrun, então um hook que chame python3 pode travar o fluxo inteiro de comandos.
- Fato e hipótese: as descrições das cinco skills dizem o que cada uma entrega e em que formato. Nada aqui é medição de desempenho, custo ou tempo de renderização, e isso não deve ser apresentado como garantia em proposta.
- Teste na sua máquina antes de usar a peça em material de venda: a mesma skill pode sair diferente conforme o ambiente e a versão que você instalou.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Glossário

- Skill: pacote de instruções que você instala no Claude e passa a chamar, para que ele entregue sempre no mesmo formato, em vez de improvisar.
- Plugin: pacote que não é skill solta e se instala pelo marketplace do Claude Code, trazendo várias capacidades de uma vez.
- Claude Code: o Claude em ambiente de desenvolvimento, no terminal, onde a skill é nativa.
- Claude.ai: o Claude no navegador e nos aplicativos, também chamado de web.
- Cowork: um dos três ambientes onde as skills do catálogo funcionam.
- Matriz de compatibilidade: tabela que diz em qual ambiente cada skill funciona de fato.
- Re-host: copiar o código de uma skill para dentro de outro repositório. O catálogo evita isso e só aponta para a fonte.
- MCP: o mecanismo de conexão que liga o modelo a ferramentas externas; quando a skill é MCP-backed, ela não funciona com o conector desligado.
- Planta técnica: desenho que mostra o funcionamento interno de algo peça por peça.
- Gigafábrica: fábrica de altíssima escala, usada como referência de tamanho máximo na linha de montagem em miniatura da Factory.
- Hook: instrução que roda em resposta a um evento, como uma chamada de ferramenta, e pode travar o fluxo se falhar.
- Code Execution: capacidade que precisa estar ligada para a skill rodar fora do Claude Code.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Para onde ir depois

O objetivo depois da leitura é sair com uma peça sua funcionando e com a certeza de onde ela roda, não com uma lista de ferramentas instaladas.

- Abra o catálogo e leia as entradas das cinco skills, comparando o que instalar, para que serve e quando usar de cada uma.
- Pegue o objeto que você mais explica numa chamada de venda e faça a primeira cena na Teardown com uma frase só.
- Teste a mesma frase nas duas que mostram o miolo, Teardown e Anatomy, e decida qual formato o seu público entende melhor.
- Suba um processo travado na Factory e um dado difícil na Tiny Charts, para ter uma peça de operação e uma de comunicação prontas.
- Envie um fluxo de decisão pela C-Code e compare o vídeo gerado com o tempo que você gastaria montando animação em editor.
- Rode a demonstração no ambiente em que você vai apresentá-la, não no ambiente em que você a criou.
- Volte ao índice das frentes e monte o seu pacote pessoal, instalando uma skill por vez pelo comando individual.
- Publique a primeira peça e anote o que a audiência perguntou depois: a pergunta que sumiu é a explicação que a skill substituiu.

Fonte: <https://github.com/aliborhothamud/claude-melhores-skills>

## Além do vídeo

- Há ainda uma skill bem nichada no assunto, que cria demonstrações de experimentos reais de física e química, com citações de estudos em cada ponto da animação.
- As skills do pacote de processo superpowers: brainstorming antes de construir, writing-plans e executing-plans, test-driven-development, systematic-debugging, verification-before-completion e writing-skills.
- A frente Canva cobre editar, revisar, redimensionar e checar marca de designs no Canva.
- A frente Carrossel renderizado entrega carrossel de Instagram pronto em PNG, com o template da sua marca.
- A frente Legal & Compliance é a maior do catálogo e reúne fluxos jurídicos, a suíte oficial da Anthropic.
- A frente Notion trata de trabalhar bem dentro do workspace.
- A skill lighthouse-95 leva um site a 95+ em todas as categorias do Lighthouse, no ciclo medir, identificar a causa no JSON, corrigir e re-medir, com playbook de correções e tabela de armadilhas, sob licença MIT.
- A frente Entender codebase transforma um repositório em grafo navegável para tirar dúvida sobre ele.
- A frente Engenharia reversa de software explica como um aplicativo ou binário faz o que faz.
- A frente Economia de tokens corta custo de saída e faz o contexto durar mais; a frente Código enxuto trata de o agente escrever o mínimo que resolve e dizer o que pulou.
- A frente Taste e direções de estilo injeta uma estética antes de construir, em vez de auditar depois.
- A coluna Dev de conhecimento inclui react-expert, typescript-pro, supabase, secure-code-guardian e capacitor, todas marcadas como funcionando nos três ambientes.
