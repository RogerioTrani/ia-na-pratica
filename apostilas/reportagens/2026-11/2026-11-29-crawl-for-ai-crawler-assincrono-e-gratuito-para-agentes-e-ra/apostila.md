# Crawl For AI: crawler assíncrono e gratuito para agentes e RAG

_2026-11-29 · reportagem_

Esta apostila explica dez projetos abertos que operam a web por você: agentes que agem dentro do navegador, ferramentas que convertem sites em texto limpo para IA, bibliotecas de controle de navegador, um framework de coleta em massa, um monitor de mudanças e uma extensão sem código. Você vai entender o que cada projeto faz, em que etapa de um trabalho ele entra e quando escolher cada um. Ao final, saberá onde ficam os repositórios oficiais, quais requisitos conferir antes de instalar e como começar com uma versão fixa. Também verá os cuidados de segurança e de versão que evitam problemas em uso real.

## Como usar esta lista

Os dez projetos reunidos aqui resolvem partes diferentes do mesmo problema: fazer um programa ou um agente ler, clicar e extrair dados de sites. Alguns agem dentro do navegador, como Browser Use, Skyvern, Stagehand e Automa. Outros transformam páginas em texto organizado para modelos de IA, como Firecrawl e Crawl4AI. Há ainda os controladores de navegador por código (Playwright e Puppeteer), o framework de coleta em massa (Scrapy) e o monitor de alterações (changedetection.io).

Esta lista serve para quem quer automatizar tarefas na web, montar uma base de dados para RAG ou acompanhar um site sem ficar checando manualmente. Não é preciso usar os dez. Escolha pela etapa que você tem e teste um projeto por vez.

1. identifique a etapa do seu trabalho. Resultado esperado: você sabe se precisa agir no navegador, converter páginas em texto, coletar muitas páginas ou apenas ser avisado de uma mudança.
2. abra o repositório oficial do projeto escolhido, indicado na seção dele. Resultado esperado: você confere a licença, os requisitos e a versão mais recente antes de instalar.
3. instale um projeto por vez, com a versão exata indicada quando houver. Resultado esperado: a instalação termina sem erro e o exemplo de início roda na sua máquina.

## Browser Use

![O modelo recebe uma tarefa e escreve código Python que controla a página.](figuras/02-browser-use.png)

_O modelo recebe uma tarefa e escreve código Python que controla a página._

Browser Use é um agente de IA que trabalha dentro de um navegador real. Você descreve uma tarefa, e o modelo escreve código Python para controlar a página: abre abas, clica em botões, preenche formulários e segue até concluir. Segundo o README oficial, a execução acontece em um REPL persistente, com os auxiliares do projeto e o Chrome DevTools Protocol (CDP), que é o canal de comunicação que permite a um programa controlar o Chrome. O projeto roda com qualquer LLM, localmente ou na Browser Use Cloud, e tem licença MIT.

A diferença para uma automação tradicional é quem decide os passos. Num script comum, cada clique precisa ser programado para uma página específica, e qualquer mudança no site quebra o trabalho. No Browser Use, o agente lê o estado da página a cada passo e escolhe a próxima ação. O README dá um exemplo de tarefa completa: encontrar uma vaga disponível, escolher data e horário, resolver um CAPTCHA e agendar uma prova de direção.

Você pode usar o projeto de três formas: como biblioteca Python dentro do seu código, pela linha de comando (CLI) ou pela nuvem, com navegadores e agente hospedados. Na biblioteca, o parâmetro do navegador define onde a tarefa acontece: um Chromium novo e temporário, o Chrome que você já tem aberto com seus logins, ou um navegador da nuvem.

- Tecnologia: Python, com execução em REPL e controle de navegador via CDP.
- Requisito: Python 3.11 ou mais novo.
- Como começar: instale a biblioteca com uv ou pip, sempre na versão exata 1.0.9, e faça login com browser-use login, que salva a chave.

```
uv add 'browser-use==1.0.9'
```

Fonte: <https://github.com/browser-use/browser-use>

## Firecrawl

![O modelo deixa de receber o HTML cheio de menus e recebe só o conteúdo.](figuras/03-firecrawl.png)

_O modelo deixa de receber o HTML cheio de menus e recebe só o conteúdo._

Firecrawl converte um site inteiro em markdown limpo e estruturado. Markdown é um formato de texto simples, com títulos, listas e links marcados por símbolos, que modelos de IA leem bem. Em vez de receber o HTML cheio de menus, anúncios e código, o modelo recebe só o conteúdo da página. O projeto também faz buscas na web, mapeia todas as URLs de um site e entrega resultados estruturados em JSON.

O repositório reúne três formas de uso. O Firecrawl Local roda na sua máquina como um único binário, sem banco de dados ou fila. Com o comando firecrawl-local serve, ele responde à API Firecrawl v2 na porta 3002, e o código escrito para Firecrawl funciona apontando a URL da API para localhost. O comando firecrawl-local init localiza ferramentas como Claude Code, Claude Desktop, Cursor, Windsurf, Gemini CLI e Codex e adiciona o Firecrawl Local a cada uma como servidor MCP, fazendo cópia de segurança de cada arquivo de configuração antes.

A Firecrawl Cloud roda a mesma base em escala, sem máquina para manter. Segundo o README, ela cobre 96% da web, incluindo páginas pesadas em JavaScript. O Firecrawl Keyless oferece 1.000 créditos gratuitos por mês, sem chave de API nem cadastro, para MCP, CLI e API. Para o uso que exige JSON estruturado, Interact ou Agent, o README indica a nuvem.

- Tecnologia: binário Rust instalado pelo crates.io, com servidor MCP em Node.js e SDKs para Python e Node.js.
- Requisitos para o binário: Rust e um compilador C. No macOS, o comando é xcode-select --install; no Debian ou Ubuntu, é build-essential.
- Como começar: instale com cargo, rode um scrape de teste com firecrawl-local scrape https://firecrawl.dev --markdown e confira se o markdown da página aparece no terminal.

```
cargo install firecrawl-local
```

Fonte: <https://github.com/firecrawl/firecrawl>

## Crawl4AI

Crawl4AI é um crawler assíncrono, ou seja, um programa que percorre páginas da web e extrai o conteúdo. Assíncrono quer dizer que ele pode abrir várias páginas ao mesmo tempo sem esperar uma terminar para começar a outra. O resultado sai em Markdown, pronto para alimentar agentes e pipelines de RAG, que são sistemas em que um modelo consulta uma base de textos antes de responder. O projeto também extrai dados estruturados em JSON, tem suporte a sessões, proxies, cookies e capturas de tela, e pode ser usado de graça.

O repositório é a versão aberta, sob licença Apache-2.0, do crawler que também faz parte da Crawl4AI Cloud. Na sua máquina, você instala a biblioteca Python e roda o setup, que instala o navegador. Se o setup falhar, o README indica instalar o Chromium à mão com python -m playwright install --with-deps chromium. Também há servidor Docker, que exige um token para responder, o que impede o uso por terceiros.

A nuvem oferece 1.000 créditos gratuitos por mês, sem cartão, e acrescenta buscas (/search, /serp e /answer), que não existem na versão local. Use a versão local quando quiser controle total e não se importar em manter o navegador. Use a nuvem quando as páginas exigirem muito JavaScript ou proteção contra bots, porque nela essa parte é automática.

- Tecnologia: Python, com execução assíncrona e um navegador instalado pelo próprio projeto.
- Requisito: Python e pip. Se o setup do navegador falhar, use o comando alternativo do Playwright indicado no texto.
- Como começar: instale com pip, rode crawler-setup pelo comando crawl4ai-setup e teste uma página com o exemplo de AsyncWebCrawler do README.

```
pip install -U crawl4ai
```

Fonte: <https://github.com/unclecode/crawl4ai>

## Skyvern

Skyvern automatiza fluxos em navegador usando LLMs e visão computacional. Visão computacional é a capacidade de um sistema identificar elementos numa imagem, aqui a própria tela da página. Em vez de depender de caminhos fixos como XPath ou seletores CSS, o Skyvern tenta entender a página como uma pessoa vê e mapear os elementos visuais para as ações necessárias. Por isso, segundo o README, ele consegue operar em sites que nunca viu antes e resiste a mudanças de layout.

O projeto oferece um SDK compatível com Playwright, que adiciona funções de IA sobre a automação tradicional, e um construtor de fluxos sem código, para pessoas que não programam. A mesma tarefa, descrita uma vez, pode ser aplicada a vários sites com estrutura parecida. Isso ajuda em processos repetitivos, como preencher cadastros em portais diferentes.

A escolha entre o SDK e o construtor depende de quem vai operar. Se a equipe escreve código, o SDK permite integrar o fluxo ao restante do sistema. Se a tarefa é de uma pessoa sem programação, o construtor reduz o trabalho de montagem.

- Tecnologia: LLMs, visão computacional e SDK compatível com Playwright.
- Pontos fortes: funciona em sites novos e tolera mudanças de layout, segundo o README.
- Como começar: abra o repositório oficial, onde estão o código e os links para a documentação.

Fonte: <https://github.com/Skyvern-AI/skyvern>

## Stagehand

Stagehand mistura código tradicional com comandos em linguagem natural para navegar em qualquer página. Na prática, você escreve parte do fluxo como código comum, com passos previsíveis, e descreve em português a ação que deve acontecer onde a página varia. Assim, o script não fica preso a um seletor fixo, e o controle continua no código onde ele é necessário.

A ideia separa dois extremos. Um script rígido quebra quando a página muda. Um agente que decide tudo sozinho é mais difícil de prever e de auditar. O Stagehand fica no meio: a parte estável segue determinística e a parte instável é descrita por intenção. Isso facilita revisar o que o sistema vai fazer antes de rodar em produção.

Para usar, comece pelo repositório oficial. Nele estão a descrição do projeto e os caminhos de instalação e documentação.

- Tecnologia: código tradicional combinado com comandos em linguagem natural.
- Ponto central: a intenção é escrita em português e o controle do código continua disponível.
- Como começar: abra o repositório oficial e siga a documentação indicada nele.

Fonte: <https://github.com/browserbase/stagehand>

## Playwright

Playwright é o padrão moderno da Microsoft para automatizar navegadores. Ele controla Chromium, Firefox e WebKit com a mesma interface de programação. Isso significa que uma rotina escrita uma vez pode rodar nos três motores, o que antes exigia três trabalhos separados. O projeto é rápido e confiável, e é a base de vários outros projetos desta lista, como o Skyvern.

Quando você escreve um teste ou uma automação com Playwright, o código abre o navegador, navega, espera elementos aparecerem e faz as ações. Como o comportamento é escrito por você, o resultado é previsível. A contrapartida é que, quando o site muda, o código precisa ser ajustado, algo que os agentes desta lista tentam reduzir.

Escolha o Playwright quando a tarefa é conhecida e repetível, e você quer controle total do fluxo. Para tarefas em que a página muda com frequência, avalie os agentes da lista.

- Tecnologia: automação de navegadores para Chromium, Firefox e WebKit.
- Ponto forte: a mesma rotina roda nos três motores de navegador.
- Como começar: abra o repositório oficial, que reúne a documentação e as instruções de instalação.

Fonte: <https://github.com/microsoft/playwright>

## Puppeteer

Puppeteer é a biblioteca oficial em JavaScript e TypeScript para controlar o Chrome headless. Headless quer dizer que o navegador roda sem janela visível, o que é útil em servidores e pipelines automáticos. Com ele, o seu código abre páginas, navega e executa ações, e também gera PDFs e captura telas.

Esse último ponto é o que costuma tornar o Puppeteer útil no dia a dia. Se você precisa transformar uma página em PDF para arquivar um relatório, ou tirar uma captura para checar a aparência de um site, o próprio script faz isso, sem intervenção manual.

A escolha natural é o Puppeteer quando o projeto já é feito em JavaScript ou TypeScript. Nesse caso, o navegador vira uma peça do seu código, e não um programa separado.

- Tecnologia: JavaScript e TypeScript, com o Chrome em modo headless.
- Recursos citados: controle do navegador, geração de PDFs e captura de telas.
- Como começar: abra o repositório oficial, que traz a documentação da biblioteca.

Fonte: <https://github.com/puppeteer/puppeteer>

## Scrapy

Scrapy é um framework em Python para raspar grandes volumes de páginas web. Raspar, ou scraping, é extrair dados de páginas de forma programada. Um framework dá a estrutura pronta: o programa sabe quais páginas visitar, em que ordem, como guardar o que encontrou e como lidar com as respostas. O projeto foi feito para atravessar muitos sites com alta performance.

A diferença para os projetos com navegador é o foco. Scrapy não precisa abrir uma janela para cada página, e por isso é a escolha quando o trabalho é coleta em massa, como catalogar milhares de produtos ou notícias. Quando a página depende de JavaScript para mostrar o conteúdo, outras ferramentas desta lista costumam ser mais adequadas.

Para decidir, pense no volume e na estrutura. Se você precisa visitar muitas páginas com estrutura parecida e guardar os dados, o Scrapy foi feito para isso.

- Tecnologia: Python, com framework para coleta de muitas páginas.
- Ponto forte: performance em grandes volumes.
- Como começar: abra o repositório oficial e siga a documentação do framework.

Fonte: <https://github.com/scrapy/scrapy>

## changedetection.io

![Você aponta a página, e o programa avisa no momento em que o conteúdo muda.](figuras/10-changedetection-io.png)

_Você aponta a página, e o programa avisa no momento em que o conteúdo muda._

changedetection.io monitora alterações em qualquer site ou preço e envia alertas no momento da mudança. Você aponta a página que quer acompanhar, e o programa avisa quando o conteúdo muda. Isso substitui a checagem manual repetida, como abrir a página de um produto todo dia para ver se o preço caiu.

O valor está em ficar de olho sem ficar olhando. Para preços, vagas, editais ou textos de políticas, o alerta chega quando a mudança acontece, e não horas depois. A ferramenta não interpreta o que mudou: ela detecta a alteração e avisa. Por isso, a decisão sobre o que fazer com o aviso continua com você.

Use o projeto quando a tarefa for acompanhar páginas e reagir a mudanças, e não extrair dados em massa. Para isso, o Scrapy é mais indicado.

- Tecnologia: monitoramento de páginas com envio de alertas.
- Uso típico: acompanhar preços e conteúdos que mudam.
- Como começar: abra o repositório oficial e siga as instruções de instalação e configuração.

Fonte: <https://github.com/dgtlmoon/changedetection.io>

## Automa

Automa é uma extensão visual de navegador para criar automações arrastando blocos. Cada bloco representa uma ação, como abrir uma página, clicar, preencher um campo ou repetir um passo. Você monta o fluxo na tela, sem escrever código, e o resultado roda dentro do próprio navegador.

É a porta de entrada para quem quer automatizar sem passar por um editor de código. A limitação é a mesma de qualquer automação fixa: se a página mudar, o fluxo montado pode precisar de ajuste. Para tarefas simples e repetidas no dia a dia, porém, o ganho de tempo é imediato.

Escolha o Automa quando a automação for pessoal ou de equipe pequena, e quando não houver ninguém para manter código. Para processos maiores, Playwright ou Browser Use costumam ser mais adequados.

- Tecnologia: extensão de navegador com editor visual de blocos.
- Requisito: um navegador compatível com extensões.
- Como começar: abra o repositório oficial e siga as instruções de instalação da extensão.

Fonte: <https://github.com/AutomaApp/automa>

## Cuidados

Antes de instalar qualquer projeto desta lista, confira três coisas: a versão, os requisitos e a licença. Em projetos de IA, as versões mudam rápido, e uma atualização pode quebrar um código que funcionava. Por isso, fixe a versão que você testou e atualize de forma deliberada, depois de ler as notas da versão.

Os cuidados de segurança importam mais quando o projeto controla um navegador com seus logins. Não compartilhe links de visualização ao vivo, porque, segundo o README do Browser Use, qualquer pessoa com o link pode controlar o navegador. Não use a opção de navegador local com porta de depuração em máquinas compartilhadas: no Browser Use, ela fica aberta em 127.0.0.1 sem autenticação, e outros usuários locais podem se conectar. Nesses casos, use um container ou a nuvem.

- Versão: fixe a versão exata. O README do Browser Use pede o uso de == e não de >=, porque as versões mudam rápido e podem quebrar APIs.
- Python: o Browser Use exige Python 3.11 ou mais novo.
- Rust e compilador C: o firecrawl-local precisa deles para instalar pelo cargo.
- Node.js: o servidor MCP do Firecrawl Local exige Node.js 22 ou mais novo.
- Licença: o Browser Use é MIT e o Crawl4AI é Apache-2.0. Confira a licença dos demais no repositório oficial de cada um.
- Chaves: não coloque chaves de API no código nem as envie em mensagens. O servidor Docker do Crawl4AI exige o token CRAWL4AI_API_TOKEN para responder fora do próprio contêiner.
- Dados sensíveis: no Browser Use, a opção de dados sensíveis não é uma caixa-forte. O código escrito pelo modelo pode ler o valor, e capturas de tela podem revelá-lo.
- Números de desempenho e de cobertura são afirmações dos próprios projetos. Teste num caso seu antes de decidir com base neles.

## Glossário

- Agente de IA: programa que decide os próximos passos para cumprir uma tarefa, em vez de seguir um roteiro fixo.
- API: forma de um programa pedir serviços a outro, geralmente pela internet.
- CAPTCHA: teste que pede para provar que você é humano, como identificar imagens.
- CDP (Chrome DevTools Protocol): canal que permite a um programa controlar o Chrome.
- Chromium: navegador de código aberto que serve de base para o Chrome e outros.
- Crawler: programa que percorre páginas da web seguindo links.
- Headless: modo em que o navegador roda sem janela visível.
- LLM: modelo de linguagem de grande porte, o tipo de IA que lê e escreve texto.
- Markdown: formato de texto simples que usa símbolos para títulos, listas e links.
- MCP: protocolo que permite a ferramentas de IA usar outros programas como servidores.
- Pipeline: sequência de etapas automáticas em que a saída de uma vira entrada da próxima.
- RAG: técnica em que um modelo consulta uma base de textos antes de responder.
- Scraping: extração programada de dados de páginas web.
- Seletor: forma de apontar um elemento da página por sua estrutura, como um caminho XPath ou um seletor CSS.
- Visão computacional: capacidade de identificar elementos numa imagem.
- Versão fixa (pin): instalar uma versão exata de um pacote, em vez de aceitar qualquer versão nova.
- WebKit: motor de navegador usado pelo Safari, suportado pelo Playwright.

## Para onde ir depois

- Escolha uma tarefa real sua, como acompanhar um preço ou montar uma base de páginas, e teste com um único projeto da lista.
- Compare o resultado de dois projetos da mesma etapa, como Firecrawl e Crawl4AI, na mesma página, e guarde o que cada um entregou.
- Antes de atualizar uma versão fixada, rode de novo o seu teste e confira se a saída continua a mesma.
- Ao escolher um projeto para produção, leia a licença e os requisitos no repositório oficial e registre a versão testada.

## Além do vídeo

- Browser Use: upload e download de arquivos pelo agente, com a pasta de downloads da execução.
- Browser Use: resultado estruturado com um modelo de dados, pela opção output_model_schema.
- Browser Use: login automático por código de dispositivo quando a execução é feita por SSH.
- Browser Use: preço de navegador na nuvem por hora, informado no README.
- Firecrawl: Interact e Agent, com instruções em texto para navegar e buscar dados sem URL.
- Firecrawl: busca na web e acesso a mais de 550 fontes de dados pela Firecrawl Alexandria.
- Crawl4AI: endpoints da nuvem para extração com JSON, busca e respostas diretas.
- Crawl4AI: descoberta de URLs por mapas do site e cache para não repetir requisições.
- Playwright: suporte ao SDK em diferentes linguagens e comandos de teste.
- Puppeteer: uso de capturas de tela e PDFs para arquivar páginas em rotinas automáticas.
