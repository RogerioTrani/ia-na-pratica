# Troque o Gemini CLI por quem assume a tarefa

_2026-12-23 · noticia_

O Google escreveu na página oficial do Gemini CLI que a ferramenta está sendo substituída pelo Antigravity, e marcou o fim do atendimento ao uso gratuito individual e aos planos Google AI Pro e Ultra em 18 de junho de 2026. A apostila explica o aviso palavra por palavra, desfaz a confusão entre os três destinos que a própria página aponta, Antigravity, Google AI Studio e o pacote gemini-api, e mostra onde o Gemini CLI continua vivo, com licença corporativa e chave de API paga. Você entende o que muda quando a unidade de trabalho deixa de ser o prompt e passa a ser a tarefa entregue a agentes, com os limites de uso, o contexto de 1 milhão de tokens e o peso real de cada número. No fim, você sabe instalar o pacote que chama a API direto, sabe levar suas regras e extensões para o sucessor com o guia oficial de migração e consegue escrever o inventário do que é seu e sobrevive à troca de ferramenta.

## O fato

A página oficial do Gemini CLI, em geminicli.com, abriu o aviso no próprio título: "Gemini CLI is moving to Antigravity". O texto confirma que a ferramenta está sendo substituída, agradece a quem construiu com ela e orienta: para usar os modelos mais novos do Gemini, mude para o Antigravity ou para o Google AI Studio. A transição foi anunciada em 19 de maio de 2026 e, em 18 de junho de 2026, o uso gratuito individual e os planos Google AI Pro e Ultra pararam de ser atendidos pelo Gemini CLI.

A mesma página não aponta uma saída única, aponta três. O Google Antigravity é nomeado sucessor e recebe tarefas entregues a agentes. O Google AI Studio recebe quem quer criar um aplicativo descrevendo a ideia em linguagem simples e ajustando no navegador. E quem precisa apenas chamar a API do Gemini a partir do terminal ganha um pacote à parte, o Gemini API CLI, de nome `gemini-api`. Para empresas com Gemini Code Assist e para quem usa chave de API paga, o texto garante acesso de referência durante a janela de transição.

O Gemini CLI foi anunciado em 25 de junho de 2025 como um agente de IA de código aberto, sob licença Apache 2.0, que levava o Gemini direto para o terminal, com acesso gratuito para conta Google pessoal. Menos de um ano depois do anúncio, a ferramenta deixou de ser o caminho padrão e passou a ser mantida para um público específico: quem tem licença corporativa.

Fonte: <https://geminicli.com>

## Por que isso importa

CLI é abreviação de command line interface, a interface de linha de comando: um programa que vive no terminal, aquela tela em que você digita o comando e recebe a resposta como texto, sem botões nem janelas. Um CLI de IA colocava o modelo dentro do lugar onde o desenvolvedor já trabalha, em vez de exigir a troca para uma página. O anúncio diz que esse lugar agora tem outro dono.

Quem nunca abriu um terminal também é atingido, por outra porta. O movimento descrito na página é o mesmo que está redesenhando toda a área de IA: sair de uma ferramenta que responde ao que você pergunta para uma plataforma que recebe a tarefa inteira. Quando isso chega ao produto que você usa todo dia, a troca aparece primeiro como aviso, depois como fim do plano gratuito, exatamente como aqui.

A segunda lição é sobre dependência. O Gemini CLI tinha limite gratuito generoso, código aberto e uma comunidade grande, e nada disso impediu a substituição. Estrutura técnica boa não é contrato de permanência. O que continua seu, numa troca dessas, é o que você definiu por fora do programa: os prompts que você escreve, as regras do projeto, as integrações que montou e os scripts que chamou.

Por fim, há o efeito prático no orçamento e na agenda de quem automatiza coisa com essa ferramenta. Mudar ferramenta é meia tarde de trabalho. Reescrever um fluxo de produção que dependia dela é outra história, e é isso que o aviso de 19 de maio de 2026 obrigou muita gente a calcular.

Fonte: <https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli>

## O aviso na página oficial do Gemini CLI

O texto da página é curto e vale ler na ordem em que aparece. Primeiro vem o título de substituição. Depois, o agradecimento: "Thanks for building with us". Em seguida, a instrução de uso: para rodar os modelos mais novos do Gemini, mude para o Antigravity ou para o Google AI Studio, com um botão para cada um. Só depois entram as notas de rodapé do negócio, que é onde a maior parte das pessoas lê demais ou de menos.

A nota sobre o Antigravity diz: "The successor to Gemini CLI. Hand off tasks to agents that plan, write and verify code, wherever you work." A frase define o sucessor por comportamento, não por marca: agentes que planejam, escrevem e verificam o código, e que não ficam presos a um só lugar. A nota sobre o AI Studio diz: "Describe your idea in plain language and watch it come to life. Iterate in the browser, then share it."

O rodapé da página separa quem continua: "Looking for a CLI tool to call the Gemini API directly? Get the Gemini API CLI, gemini-api." e "Enterprise Code Assist and paid API-key users keep reference access during the transition window."

O repositório oficial foi além e publicou um bloco de advertência no topo do README, com quatro pontos. O Gemini CLI foi desenhado para licenças Gemini Code Assist Standard e Enterprise e para o Code Assist for GitHub no Google Cloud, com acesso inalterado. Não tem mais franja gratuita nem planos Google AI: o uso individual gratuito e os planos Pro e Ultra migraram para o Antigravity CLI em 18 de junho de 2026. Não está ajustado para a série Gemini 4, como o Gemini 4 Argon, nem para lançamentos futuros dessa geração. E não serve para benchmark de modelos Gemini, porque o harness não está calibrado para Gemini 4+ e produz pontuções não representativas.

Fonte: <https://github.com/google-gemini/gemini-cli>

## Os dois caminhos: Antigravity e Google AI Studio

O Google Antigravity é o sucessor declarado e o destino natural de quem trabalhava com código. A promessa da página é entregar tarefas a agentes que planejam, escrevem e verificam o código, em qualquer lugar onde você já trabalha. Isso inclui o terminal: o Antigravity CLI é apresentado como uma experiência nova de terminal e é o substituto direto de quem gostava de digitar comando. A porta de entrada é antigravity.google.

O Google AI Studio cobre o outro perfil, a pessoa que quer um aplicativo funcionando e não uma sessão de código. A descrição oficial é descrever a ideia em linguagem simples e ver o app nascer, iterando no navegador e depois compartilhando. A página aponta o endereço aistudio.google.com/build, com oferta para Web e Android. Quem nunca manteve um repositório está aqui, e não no Antigravity.

A escolha entre os dois depende do tamanho do que você entrega. Se a sua unidade de trabalho é uma tarefa completa, "conserte este teste e proponha a correção" —, o caminho é o agente. Se a sua unidade é um resultado utilizável, um app que resolve algo e que você quer ajustar olhando na tela, o caminho é o AI Studio.

Os dois caminhos atendem a mesma demanda de fundo: rodar os modelos mais novos do Gemini. É isso que a página diz ao pedir a troca. A ferramenta antiga não ficou ruim; ela deixou de ser o canal recomendado para o modelo novo.

Fonte: <https://geminicli.com>

## Do prompt ao agente: o que muda no tamanho da tarefa

O anúncio de 25 de junho de 2025 descrevia o Gemini CLI como o caminho mais direto entre o seu prompt e o modelo, um acesso leve, de ida e volta: você digita, ele responde. Mesmo assim o texto da época já o chamava de agente, e as ferramentas embutidas explicam por quê: buscar páginas e trazer contexto externo com o Google Search, estender capacidade via MCP e extensões, personalizar prompt e instruções e executar de forma não-interativa dentro de scripts.

O sucessor muda o degrau da escalada. Em vez de responder a um comando, o agente recebe uma tarefa e trabalha nela em etapas: faz um plano multi-passo, escreve a implementação, roda a verificação e só então apresenta o resultado. O anúncio do Gemini CLI já descrevia esse comportamento no Gemini Code Assist, chamando o chat de agente de raciocínio, colaborativo e em vários passos, que faz plano multi-passo, se recupera de caminhos que falharam e sugere soluções que você não tinha imaginado. A diferença é que agora isso é a porta principal, não um modo dentro de uma janela do VS Code.

Isso muda o seu trabalho, não só o trabalho da máquina. Entregar uma tarefa exige descrever o resultado esperado, o que não pode mudar e como se confirma que deu certo. Sem isso, o agente planeja com as suposições dele. Por isso a peça mais valiosa do seu kit deixa de ser o prompt esperto e passa a ser a especificação curta, com critério de aceite.

E muda o ponto de controle. Com resposta imediata, você revisa cada saída. Com tarefa entregue, você revisa plano e verificação. O ganho de tempo aparece só quando você aprende a conferir o resultado do agente em vez de reler cada linha, e o risco aparece quando você aceita sem conferir: o agente entrega com aparência de concluído, e quem responde pelo erro continua sendo você.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/>

## Linha do tempo da transição

- 25 de junho de 2025, o blog oficial do Google anuncia o Gemini CLI como agente de IA de código aberto para o terminal, em fase de preview, gratuito com conta Google pessoal.
- 19 de maio de 2026, o post da transição é publicado, comunicando que o Gemini CLI passa a ser substituído pelo Antigravity CLI. É a data do anúncio, não a data do corte.
- 18 de junho de 2026, o uso gratuito individual e os planos Google AI Pro e Ultra param de ser atendidos pelo Gemini CLI e passam ao Antigravity CLI. Quem dependia da franja gratuita teve de mudar nessa data.
- Hoje, o repositório do Gemini CLI segue mantido como agente de terminal para fluxos corporativos de Gemini Code Assist no Google Cloud, com acesso inalterado para essas licenças e para chave de API paga durante a janela de transição.

Fonte: <https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli>

## O que o Gemini CLI entregava no lançamento

A entrada era a mais barata possível: Fazer login com uma conta Google pessoal, o que gerava uma licença gratuita do Gemini Code Assist. Essa licença abria o Gemini 2.5 Pro e a janela de contexto de 1 milhão de tokens. O pacote gratuito de uso era de 60 chamadas de modelo por minuto e 1.000 por dia, e a própria página o apresentava como o maior do mercado.

O projeto nasceu aberto, sob licença Apache 2.0, com o código publicado no GitHub para que qualquer pessoa inspecionasse o funcionamento e verificasse as implicações de segurança. O anúncio esperava contribuições da comunidade, relatório de bugs, sugestão de recursos, melhoria contínua das práticas de segurança e código.

As ferramentas embutidas eram o diferencial real: basear o prompt no Google Search para trazer contexto externo em tempo real, estender o alcance com suporte nativo ao Model Context Protocol e extensões incluídas, personalizar prompt e instruções para o seu fluxo e chamar o CLI de forma não-interativa dentro de scripts para automatizar tarefas.

Havia também um casamento com o IDE. O Gemini CLI compartilhava a mesma tecnologia do Gemini Code Assist, o assistente de código do Google para estudantes, hobistas e profissionais, cobrindo terminal e VS Code. Para quem precisava de mais alcance, as saídas eram chave do Google AI Studio ou do Vertex AI em cobrança por uso, ou licença Gemini Code Assist Standard ou Enterprise. O texto de lançamento resumia o pré-requisito em uma frase: bastava um endereço de e-mail.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/>

## Os números

Cada número abaixo vem de uma das fontes oficiais e carrega um recorte: a unidade, a comparação válida e o que ele não diz. Trocar de ferramenta usando número solto é como escolher rota pelo tamanho do mapa.

As datas da transição também são números, e os mais acionáveis de todos: quem tinha fluxo gratuito em produção tinha de 19 de maio a 18 de junho de 2026 para reagir, cinco semanas entre o anúncio e o corte.

- 60 chamadas de modelo por minuto e 1.000 por dia, na franja gratuita com conta Google pessoal, anunciadas em 25 de junho de 2025: medem requisições, não tokens nem tempo de resposta. Não permitem concluir quantas linhas de código você escreve por dia, porque uma chamada pode ser curta ou carregar um arquivo inteiro.
- "The industry's largest allowance": superlativo dito pela própria Google na página do anúncio, sobre as 60 chamadas por minuto e 1.000 por dia. Serve como posicionamento de mercado da empresa, não como medição independente entre concorrentes.
- 1 milhão de tokens de janela de contexto no Gemini 2.5 Pro, liberados pela licença gratuita do Gemini Code Assist: é quanto material cabe em uma conversa com o modelo de uma vez. Não é memória permanente entre sessões e não garante que o modelo use bem tudo o que couber.
- Mais de 100 mil estrelas no GitHub, 6 mil pull requests mergeados e centenas de contribuidores, citados pelo Google no post da transição como tamanho da comunidade do Gemini CLI: é aderência de desenvolvedores, não retenção de uso nem qualidade de resultado. A página do repositório mostrava 109 mil estrelas no registro consultado.
- Licença Apache 2.0: Garante inspecionar e modificar o código-fonte publicado. Não garante continuidade do produto, o Gemini CLI era aberto e ainda assim foi substituído.
- 19 de maio de 2026, data do anúncio da transição, e 18 de junho de 2026, data em que o uso gratuito individual e os planos Google AI Pro e Ultra saíram do Gemini CLI. Entre as duas, cinco semanas de janela para migrar.
- Agent mode do Gemini Code Assist sem custo adicional para os planos free, Standard e Enterprise, disponível pelo canal Insiders, segundo o anúncio de lançamento. O benefício é do Code Assist, no VS Code, e não deve ser lido como recurso do Gemini CLI.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/>

## Quem continua com o Gemini CLI — e quem ganha o terminal

O repositório oficial é explícito sobre o novo encaixe: o Gemini CLI foi desenhado para licenças Gemini Code Assist Standard e Enterprise e para o Code Assist for GitHub no Google Cloud, com acesso inalterado nesses casos. O post da transição acrescenta que a ferramenta continuará acessível por chaves pagas do Gemini e da Gemini Enterprise Agent Platform. A página geminicli.com resume isso como acesso de referência durante a janela de transição.

Para o uso gratuito individual e para os planos Google AI Pro e Ultra, o destino é o Antigravity CLI, o comando `agy`, descrito como uma experiência nova de terminal e apresentada como substituta direta, disponível para todos desde o anúncio. Na tabela oficial de qual CLI Google você precisa, o Antigravity CLI é indicado para codificação multi-agente interativa no terminal, para a série Gemini 4 Argon em diante, para contas gratuitas e Google AI Pro e Ultra, ou para Google Cloud.

A tabela também separa os três instrumentos que as pessoas confundem. O Antigravity CLI (`agy`) é o terminal de codificação com agentes. O Gemini API CLI (`gemini-api`) é uma CLI de API sem estado, que não é um harness de codificação: dá comandos diretos para modelos Gemini, geração de mídia, análise de arquivo e agentes gerenciados, usados por agentes como o `agy`, pelo Claude Code, pelo Codex, por scripts e por CI. O Gemini CLI (`gemini`) fica para organizações com Code Assist Standard, Code Assist Enterprise ou Code Assist for GitHub no Google Cloud, mais chaves antigas pagas de API e do Vertex.

Há um efeito colateral que vale conferir antes de qualquer comparação: o aviso do repositório diz que o Gemini CLI não está ajustado para a série Gemini 4 nem para gerações futuras e que não deve ser usado para medir modelos, porque produz pontuação não representativa. Se você tem número antigo de benchmark feito com ele, o número mede o instrumento, não o modelo.

Fonte: <https://github.com/google-gemini/gemini-cli>

## Chamar a API do Gemini direto: o pacote gemini-api

Para disparar a API do Gemini pelo terminal ou por um script de forma limpa, sem precisar de um agente, o pacote indicado é o `gemini-api`, o Gemini API CLI. Ele é definido como uma CLI de API sem estado, explicitamente não um harness de codificação: você manda uma chamada, recebe a resposta, sem conversa persistida e sem plano multi-passo por trás. É a peça que serve agentes, scripts e pipelines de integração contínua, com comandos diretos para modelos Gemini, geração de mídia, análise de arquivo e agentes gerenciados.

O código está em github.com/google-gemini/gemini-api-cli, sob licença Apache 2.0, com a documentação da API em ai.google.dev/gemini-api/docs. No macOS e no Linux, o instalador é um script baixado com curl. No Windows, o equivalente roda no PowerShell com iwr e iex. Se você já tem o toolchain do Go instalado, a terceira via instala o binário pelo próprio Go.

O ponto de atenção é o desenho do comando de instalação: ele baixa um script da internet e executa na hora, sem que você abra o arquivo antes. Em máquina de trabalho ou ambiente com credenciais, vale baixar, ler e só então rodar, a URL do script está no bloco abaixo e é pública.

Teste a instalação chamando o binário que o instalador colocou no PATH. Se o comando responder, a rota está aberta, e o que muda é o que você chama a partir dela: suas chamadas passam a ser pagas por uso pela chave configurada, e não cobertas pela franja gratuita de 1.000 chamadas por dia que o Gemini CLI tinha com a conta pessoal.

```
curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
iwr -useb https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.ps1 | iex
go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@latest
```

Fonte: <https://github.com/google-gemini/gemini-api-cli>

## Instalar o Gemini CLI e rodá-lo dentro de script

Enquanto o Gemini CLI continua mantido para licenças corporativas, os comandos oficiais de instalação seguem válidos: `npx @google/gemini-cli` roda sem instalar nada, `npm install -g @google/gemini-cli` instala globalmente e `brew install gemini-cli` faz o mesmo no macOS e no Linux via Homebrew. Dentro do diretório do projeto, o comando `gemini` abre a sessão interativa.

Os dois flags que ampliam o contexto merecem atenção de quem vai trocar de ferramenta: `gemini --include-directories ../lib,../docs` traz pastas fora do diretório atual para dentro do que o modelo enxerga, e `gemini -m gemini-2.5-flash` fixa um modelo específico em vez de aceitar o padrão. Anote os dois no seu inventário, porque são exatamente as hipóteses que um ambiente novo precisa cobrir.

O modo não-interativo é a peça mais fácil de perder numa migração. `gemini -p "Explain the architecture of this codebase"` devolve uma resposta de texto simples, pensada para ser capturada por script. `gemini -p "Explain the architecture of this codebase" --output-format json` devolve saída estruturada, o caminho recomendado pelo repositório quando você precisa interpretar campos e tratar erros em vez de raspar texto.

Para operações longas, `gemini -p "Run tests and deploy" --output-format stream-json` emite eventos em JSON delimitado por nova linha, o que permite acompanhar o progresso em tempo real num monitor de CI. Se o seu script depende desse comportamento, a migração exige, além de instalar o sucessor, reimplementar três saídas diferentes, texto, JSON estruturado e streaming, e comparar o resultado de cada uma antes de desligar o fluxo antigo.

O bloco abaixo reúne os comandos exatamente como publicados no repositório oficial. Copie linha por linha e teste cada uma isoladamente, sem colar tudo de uma vez em produção.

```
# Using npx (no installation required)
npx @google/gemini-cli
npm install -g @google/gemini-cli
brew install gemini-cli
gemini
gemini --include-directories ../lib,../docs
gemini -m gemini-2.5-flash
gemini -p "Explain the architecture of this codebase"
gemini -p "Explain the architecture of this codebase" --output-format json
gemini -p "Run tests and deploy" --output-format stream-json
```

Fonte: <https://github.com/google-gemini/gemini-cli>

## As três portas de entrada: conta Google, chave de API, Vertex AI

A autenticação explica o acesso melhor que qualquer propaganda, e o repositório lista três opções. A primeira é entrar com a conta Google, por OAuth. Quando a licença vem de uma organização, é preciso apontar o projeto do Google Cloud com `export GOOGLE_CLOUD_PROJECT="YOUR_PROJECT_ID"` antes de rodar `gemini`. Sem essa variável, o comando não sabe em qual projeto cobrar e autorizar.

A segunda é a chave de API do Gemini: `export GEMINI_API_KEY="YOUR_API_KEY"` seguido de `gemini`. O repositório recomenda essa via para quem precisa controlar o modelo escolhido e subir de limite conforme o uso, com cobrança por uso. A chave é gerada no AI Studio, no endereço `https://aistudio.google.com/apikey`, indicado no próprio guia do repositório.

A terceira é o Vertex AI, com `export GOOGLE_API_KEY="YOUR_API_KEY"` e `export GOOGLE_GENAI_USE_VERTEXAI=true` antes de `gemini`. É a rota indicada para times e produção, com recursos corporativos de segurança e conformidade, limites de taxa maiores com conta de cobrança e integração à infraestrutura existente do Google Cloud.

Leia o desenho aí: A franja gratuita estava na porta 1, a conta pessoal, e foi exatamente essa porta que fechou em 18 de junho de 2026. As portas 2 e 3, de chave paga e de plataforma corporativa, continuam abertas, com acesso de referência durante a janela de transição. Se o seu fluxo é automatizado e depende de disponibilidade, a escolha de porta pesa mais que a escolha de interface.

Um cuidado operacional simples: Variável exportada no terminal morre com a sessão. Em script de CI, a chave precisa vir do gerenciador de segredos do ambiente, nunca de texto fixo no arquivo versionado.

```
export GOOGLE_CLOUD_PROJECT="YOUR_PROJECT_ID"
gemini
# Get your key from https://aistudio.google.com/apikey
export GEMINI_API_KEY="YOUR_API_KEY"
gemini
# Get your key from Google Cloud Console
export GOOGLE_API_KEY="YOUR_API_KEY"
export GOOGLE_GENAI_USE_VERTEXAI=true
gemini
```

Fonte: <https://github.com/google-gemini/gemini-cli>

## Prompt, regra e extensão: o que continua sendo seu

Olhe para o que o Gemini CLI oferecia e veja quantas partes eram o programa em si. Poucas. Ele aceitava extensões MCP, o padrão que liga a IA a outras ferramentas do seu dia; aceitava o arquivo de regras, `GEMINI.md`, onde ficam as instruções fixas do projeto, descritas pela documentação oficial como contexto persistente; e rodava de forma não-interativa dentro de scripts. Os três são artefatos seus, em arquivo, e sobrevivem a qualquer troca de fabricante.

No Antigravity, as extensões viram plugins, e existe guia oficial de migração do Gemini CLI, em antigravity.google/docs/cli/gcli-migration. O post da transição avisa que, no lançamento, não há paridade 1 a 1 de recursos. Isso não é detalhe de rodapé: significa que a migração é inventário e teste, não importação automática.

A parte prática é o inventário. Abra o `GEMINI.md` do seu projeto e classifique cada linha: regra de estilo, restrição de segurança, fato do negócio ou preferência de ferramenta. Abra a configuração de MCP e liste para que serve cada servidor. Liste os scripts que chamam `gemini -p`. Esse documento de três colunas é o que você leva, o instalador do sucessor resolve o resto.

Na configuração do repositório, os servidores MCP ficam em `~/.gemini/settings.json`, e o uso aparece como comando com marcador de servidor, no formato abaixo. Vale testar cada um deles no ambiente novo antes de confiar no fluxo: um servidor MCP que falha silenciosamente faz o agente responder como se não tivesse a ferramenta.

```
> @github List my open pull requests
> @slack Send a summary of today's commits to #dev channel
> @database Run a query to find inactive users
```

Fonte: <https://antigravity.google/docs/cli/gcli-migration>

## O que muda para você

Imagine que você mantém um script que roda toda manhã: ele chama o modelo para resumir as mudanças do repositório e escreve o resultado num arquivo, e você nunca abriu a interface do CLI, só vê a saída. Nesse caso, o que você tem é uma chamada de API com verniz de terminal. A rota do anúncio para você é o pacote `gemini-api`, que é uma CLI de API sem estado pensada justamente para script e CI, e não o Antigravity CLI, que traz agentes e plano multi-passo para uma tarefa que hoje é linear.

Imagine agora uma pessoa que usava o login gratuito da conta pessoal, 1.000 chamadas por dia, para escrever scripts pequenos e entender código alheio. A porta da conta pessoal fechou em 18 de junho de 2026, e o destino indicado é o Antigravity CLI, o `agy`, aberto a todos e ajustado para a série Gemini 4. A migração de fato exige levar o `GEMINI.md`, conferir se a regra de projeto continua sendo lida e testar uma tarefa pequena de três passos para ver onde a paridade 1 a 1 ainda não chegou.

Imagine por fim alguém que não programa, mas queria publicar um aplicativo interno simples, e usava o terminal porque era o acesso gratuito que tinha. Essa pessoa está no caminho errado por definição: a página manda para o Google AI Studio, onde se descreve a ideia em linguagem simples, se itera no navegador e se compartilha. É o caso em que o aviso do Gemini CLI melhora a vida de quem o recebe.

O que os três casos têm em comum é o método: identifique a unidade de trabalho, chamada, tarefa ou aplicativo —, escolha a rota que o anúncio associa a ela e só depois instale. Instalar primeiro e pensar depois é o erro mais caro dessa transição.

Fonte: <https://geminicli.com>

## O que fazer hoje

Cinco passos cobrem qualquer perfil, do usuário gratuito ao time com licença corporativa. Faça na ordem: o passo 2 depende do inventário do passo 1, e o teste do passo 5 é o que confirma se a escolha do passo 3 foi certa.

1. Abra geminicli.com e leia o aviso até o rodapé. Resultado esperado: você sabe qual das três rotas, Antigravity, Google AI Studio ou `gemini-api`, corresponde ao seu caso, e em qual data o seu acesso mudou.
2. Monte o inventário do que é seu: O conteúdo do `GEMINI.md`, a lista de servidores MCP configurados em `~/.gemini/settings.json` e os scripts que chamam `gemini -p`. Resultado esperado: um documento com três listas, que não depende de nenhum programa aberto.
3. Abra o guia oficial de migração em antigravity.google/docs/cli/gcli-migration e marque, item por item do inventário, o que tem equivalente no Antigravity e o que não tem. Resultado esperado: uma coluna de lacunas, já que o post da transição informa que não há paridade 1 a 1 no lançamento.
4. Instale a rota escolhida e confirme com um comando de teste. No terminal com agentes, o caminho é o Antigravity CLI, `agy`; para chamadas diretas de API, o pacote `gemini-api`, com o instalador listado acima. Resultado esperado: o binário responde no terminal e uma chamada simples volta com texto legível.
5. Rode uma tarefa real de um dia de trabalho na nova rota, com as suas regras coladas, e compare a saída com o que o fluxo antigo entregava. Resultado esperado: você consegue apontar uma diferença concreta de resultado ou afirmar que a tarefa passou sem perda, e só então mover o script de produção.
6. Se você usa licença Gemini Code Assist Standard ou Enterprise, ou chave de API paga, confirme no bloco de advertência do repositório oficial que o seu acesso está classificado como inalterado. Resultado esperado: nenhuma ação urgente, mas a consciência de que o acesso de referência está limitado à janela de transição.

Fonte: <https://antigravity.google/docs/cli/gcli-migration>

## O que conferir antes de confiar

Superlativo de fabricante não é medição. Quando a página diz que as 60 chamadas por minuto e 1.000 por dia são o maior allowance do mercado, ela está se posicionando. Compare com o seu uso real antes de tratar o número como vantagem objetiva.

Limite de requisição não é limite de tokens. Você pode esgotar as 1.000 chamadas do dia em sessões curtas e malbaratadas, ou gastar muito contexto em poucas. E o anúncio condicionava o pacote a durar "durante esta preview", o que já diz que o número tinha data de validade estrutural.

Não meça modelo com ferramenta fora de calibração. O repositório desaconselha usar o Gemini CLI para benchmark de modelos Gemini porque o harness não está ajustado para a série Gemini 4 e produz pontuação não representativa. Comparação entre ferramentas diferentes, com harness diferente, não mede o modelo.

Paridade 1 a 1 não existe no lançamento. Recurso que você usa hoje pode não ter equivalente direto no sucessor. Teste item por item do inventário em vez de supor equivalência pelo nome.

Custo muda de natureza. A conta pessoal gratuita acabou para essa ferramenta; as rotas pagas cobram por uso, com chave do AI Studio, do Vertex AI, ou por licença Code Assist Standard e Enterprise. Refaça a conta antes de migrar um fluxo de alto volume.

Segurança é trabalho contínuo, não estado final. A justificativa do código aberto é permitir inspecionar para verificar implicações de segurança, e o anúncio espera que a comunidade melhore essas práticas sem parar. Em repositório com credenciais, revise permissão de execução de comando, pastas confiáveis e modo sandbox antes de dar liberdade a um agente.

Confira a data antes de confiar no texto. Aviso de 19 de maio de 2026 e corte de 18 de junho de 2026 separam o que é orientação do que já é regra. Página de documentação desatualizada é a principal fonte de confusão numa transição em curso.

O resumo automático da página de anúncio é gerado por IA, com aviso visível de que IA generativa é experimental. Use o corpo do texto e a documentação como referência, não o resumo.

Revisão humana continua obrigatória no caminho novo: um agente entrega plano, código e verificação com aparência de concluído, e o critério de aceite que decide se está concluído é seu, não dele.

Fonte: <https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli>

## Glossário

- CLI: Interface de linha de comando, programa que você usa digitando comandos no terminal, sem janelas nem botões.
- Terminal: A tela de texto onde comandos são digitados e respostas aparecem como texto.
- Agente: Modo de IA que recebe uma tarefa inteira, faz um plano em etapas, executa e confere o resultado antes de apresentar.
- Harness: A estrutura em volta do modelo que monta o prompt, chama a API e lê a resposta. Muda o resultado medido, mesmo com o modelo igual.
- Sem estado (stateless): Chamada que não guarda conversa anterior; cada comando começa do zero, como no pacote `gemini-api`.
- API: O canal por onde seu programa conversa com o modelo, sem interface visual.
- Chave de API (API key): Credencial que autoriza e cobra chamadas de um programa à API do modelo.
- Janela de contexto: Quanto material, texto, código, arquivos, cabe em uma única conversa com o modelo. No anúncio, 1 milhão de tokens no Gemini 2.5 Pro.
- Token: A unidade com que o modelo conta texto; é o que limita a janela de contexto e costuma basear a cobrança.
- MCP (Model Context Protocol): Padrão que liga a IA a outras ferramentas e sistemas, como repositório, mensageria e banco de dados.
- Extensão / plugin: Peça que acrescenta capacidade a uma ferramenta. As extensões do Gemini CLI viram plugins no Antigravity.
- GEMINI.md: Arquivo de regras do projeto, lido como contexto persistente para orientar o modelo.
- Modo não-interativo: Chamar a ferramenta de dentro de um script, sem sessão humana na tela, com saída em texto, JSON ou eventos em streaming.
- Preview: Fase de teste anterior ao lançamento pleno; no anúncio, é o estado em que o Gemini CLI nasceu.
- Pull request: Proposta de mudança enviada a um repositório, que é revisada e integrada.
- Estrela no GitHub: Marca de interesse do público em um repositório; indica atenção da comunidade, não uso nem resultado.
- Licença Apache 2.0: Licença de código aberto que permite inspecionar, usar e modificar o código publicado.
- OAuth: Entrar com a conta Google em vez de criar senha própria para a ferramenta.
- CI (integração contínua): Pipeline que roda testes e build a cada mudança no código, ambiente comum para chamadas não-interativas.
- Vertex AI: Plataforma do Google Cloud para modelos e IA corporativa, com cobrança, limites e controles próprios.
- Rate limit: Teto de chamadas permitido por janela de tempo, como 60 por minuto.

Fonte: <https://github.com/google-gemini/gemini-cli>

## Para onde ir depois

Depois de migrar, o ganho não está em correr para a próxima interface, e sim em consolidar o que resistiu à troca. Três leituras e três práticas sustentam isso.

As leituras: A página oficial do Gemini CLI, com o aviso e as rotas; o post da transição, com as datas e o que muda para cada tipo de licença; e o guia oficial de migração, item por item, comparado ao seu inventário. Para o histórico completo do que a ferramenta prometia, o anúncio de 25 de junho de 2025 continua sendo o documento de referência, e a página do Antigravity, o do sucessor.

- Leia o aviso em geminicli.com e o post da transição antes de tocar em qualquer configuração, a ordem dos dois documentos explica qual rota é a sua.
- Abra o guia de migração em antigravity.google/docs/cli/gcli-migration com o inventário do `GEMINI.md`, dos servidores MCP e dos scripts ao lado, e escreva as lacunas de paridade que você encontrar.
- Pratique o modo não-interativo: Pegue uma tarefa que você faz na interface hoje e transforme em uma chamada com saída estruturada, usando `gemini -p "Explain the architecture of this codebase" --output-format json` como modelo de referência, e depois refaça o equivalente na rota nova.
- Reescreva uma tarefa diária como especificação curta, com resultado esperado e critério de aceite, e entregue a um agente. Compare o plano que ele fez com o que você faria.
- Consulte a lista de ferramentas do repositório oficial, sistema de arquivos, comandos de shell, busca e leitura de páginas da web, sandbox, pastas confiáveis, checkpointing e caching de tokens, e marque o que precisa existir no ambiente novo antes de desligar o antigo.
- Se o seu caso é corporativo, leia o guia empresarial da documentação oficial antes de mover time inteiro, e confirme o que muda no seu plano nos próximos anúncios.

Fonte: <https://antigravity.google/>

## Além do vídeo

- Instalação via MacPorts, com `sudo port install gemini-cli`, e via Anaconda para ambientes restritos, criando ambiente com nodejs do canal conda-forge e instalando o pacote por dentro dele.
- Canais de lançamento do pacote: Preview toda terça às 23:59 UTC, stable toda terça às 20:00 UTC com a tag `latest` e nightly todo dia às 00:00 UTC com a tag `nightly`.
- O caso de uso citado no anúncio de criar um vídeo curto sobre as aventuras de um gato malhado pela Austrália usando Veo e Imagen, como exemplo de uso além de código.
- Documentação de recursos listada no repositório e não abordada: checkpointing para salvar e retomar conversas, token caching para otimizar uso, atalhos de teclado, comandos personalizados, sandboxing, pastas confiáveis, telemetria e guia empresarial.
- O comando `/bug`, que reporta problemas no projeto direto de dentro do CLI, e o roadmap público do projeto na página de projetos do GitHub da organização.
- Os exemplos de integração com MCP citados na documentação para servidor de repositório, canal de mensagens e banco de dados como ilustração de chamada com marcador de servidor.
- A nota de que o agente do Gemini Code Assist no VS Code se recupera sozinho de caminhos de implementação que falharam e sugere soluções que o usuário não tinha imaginado.
- O link de curso gratuito sobre o Gemini CLI citado nos recursos do repositório e a página Code Wiki do repositório, gerada a partir do código.
- O pacote publicado no npm como `@google/gemini-cli`, com selo de integração contínua e de testes de ponta a ponta encadeados no repositório.
