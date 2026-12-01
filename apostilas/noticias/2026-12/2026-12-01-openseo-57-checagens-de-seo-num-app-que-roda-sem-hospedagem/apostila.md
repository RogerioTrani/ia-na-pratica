# OpenSEO: 57 checagens de SEO num app que roda sem hospedagem

_2026-12-01 · noticia_

O OpenSEO é um checador de SEO técnico que roda no seu próprio computador, sem conta, sem telemetria e sem servidor, para Linux, Windows e macOS. Ele aplica 57 regras agrupadas em erros, avisos e notices sobre uma única página e mostra linha e coluna no código-fonte. Este material ensina o que o relatório cobre, onde instalar, como rodar a CLI, como compilar do código e quais são os limites do que ele pode dizer sobre ranking.

## O fato

O OpenSEO é um aplicativo desktop e uma ferramenta de linha de comando que checa uma única página web contra problemas técnicos e de SEO on-page. Ele roda no seu computador, sem hospedagem, sem conta e sem telemetria. O repositório oficial é github.com/TahaHachana/OpenSEO, com licença dupla Apache 2.0 ou MIT, a sua escolha.

O projeto nasceu em 2012 como um site feito em F# e WebSharper, sobre a biblioteca SEOLib. O site hospedado saiu do ar e o projeto ficou sem manutenção por anos. A reescrita atual é em Rust, como aplicativo desktop com Tauri v2, para que funcione sem hosting. As checagens começaram a partir das regras do SEOLib, com limiares atualizados e novas checagens baseadas na documentação atual dos buscadores.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Por que isso importa

O OpenSEO não promete ranking. Ele checa pré-requisitos técnicos: se a página pode ser rastreada e indexada, se metadados e markup estão em ordem e se os scripts mudam o que os rastreadores veem. Esses são pré-requisitos, não o que decide a posição nos resultados.

A vantagem de rodar localmente é o controle: o app fala só com o site analisado e com o Google, quando você roda o PageSpeed. Não há servidor do OpenSEO no caminho, então nada do seu tráfego passa por terceiros além do site e, opcionalmente, da API do Google.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Page basics: o básico da página

A primeira parte do relatório confere o básico da página: título e meta description com faixas comuns de tamanho, outline de headings, proporção entre texto e HTML e meta keywords. São checagens de regra, com linha e coluna no código-fonte.

As faixas de tamanho são aproximações: o Google trunca por largura em pixels e frequentemente reescreve títulos e snippets. Trate os avisos de tamanho como sugestão, não como regra rígida.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Indexação: meta robots, canonical e sitemaps

A checagem de indexação lê meta robots e X-Robots-Tag, a URL canônica, se o robots.txt libera o Googlebot (e qual regra decide isso) e se a página aparece nos sitemaps XML do site.

Erros como noindex ou bloqueio no robots.txt mantêm a página fora dos resultados de busca. Esse é o caso em que corrigir o problema tem efeito direto.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## As 57 checagens agrupadas

![Gravidade das checagens: erros, avisos e notices, do mais urgente ao mais leve.](figuras/05-as-57-checagens-agrupadas.png)

_Gravidade das checagens: erros, avisos e notices, do mais urgente ao mais leve._

O relatório traz 57 checagens baseadas em regras, agrupadas como erros, avisos e notices, com linha e coluna no código-fonte. Elas cobrem títulos, descrições, headings, texto alternativo e dimensões de imagens, HTTPS, conteúdo misto, HSTS, cadeias de redirect, erros de canonical e hreflang, viewport, idioma, Open Graph e Twitter cards, validade do JSON-LD, favicon e mais.

A gravidade varia: erro é o que bloqueia indexação ou quebra algo; aviso é provável problema; notice é sugestão. Alguns avisos podem ser escolhas deliberadas, então vale revisar antes de mudar.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## JavaScript e a página renderizada

![Mostra que o OpenSEO compara o HTML de origem com a página depois que os scripts rodam.](figuras/06-javascript-e-a-pagina-renderizada.png)

_Mostra que o OpenSEO compara o HTML de origem com a página depois que os scripts rodam._

Além do HTML de origem, a página é carregada num navegador oculto. O OpenSEO analisa a página renderizada e mostra o que os scripts alteram: título, descrição, canonical, robots, H1 e links adicionados ou removidos. Cada aba alterna entre o HTML de origem e a página renderizada.

A renderização espera a página parar de mudar, no máximo 20 segundos. Conteúdo que só carrega ao rolar a página é ignorado, e shadow DOM não é capturado. É possível desligar a renderização nas configurações.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Palavras-chave

Frases de uma, duas e três palavras aparecem com ocorrências e densidade. Stop words em inglês são ignoradas. A densidade é uma contagem descritiva, não uma meta a atingir.

Use essa lista para entender o que a página enfatiza, não para forçar uma porcentagem de palavras-chave.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Links internos e externos

O relatório lista links internos e externos, com follow, nofollow e texto-âncora. Serve para revisar a estrutura de links e os textos-âncora usados.

Não há medição de backlinks nem de autoridade de domínio: o OpenSEO analisa uma página por vez e não rastreia o site inteiro.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Velocidade: Lighthouse e PageSpeed Insights

A parte de velocidade reúne notas do Lighthouse, Core Web Vitals de usuários reais do Chrome (quando o Google tem dados suficientes) e dicas de melhoria, via Google PageSpeed Insights em pagespeed.web.dev.

Os dados de usuário real existem apenas para páginas com tráfego Chrome suficiente. Sem isso, o relatório mostra só as medições de laboratório.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## HTTP: status, redirect e cabeçalhos

O relatório inclui status HTTP, cadeia de redirect, tempo de resposta e cabeçalhos. É útil para detectar redirects desnecessários e respostas lentas.

Cada página é analisada como foi baixada do seu computador, num único momento. Resultados podem variar conforme rede e horário.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## O que ele não mede

O OpenSEO checa pré-requisitos técnicos. Ele não mede qualidade de conteúdo, relevância para a busca, links de outros sites, concorrência nem ranking real. Esses fatores pesam mais para a posição de uma página.

Um relatório limpo não significa que a página vai ranquear, e corrigir um aviso pode não mudar a posição. Apenas erros como noindex ou bloqueio no robots.txt mantêm a página fora dos resultados.

- Muitas checagens são regras de bolso: faixas de tamanho são aproximações, notices são sugestões e alguns avisos podem ser escolhas deliberadas.
- O OpenSEO analisa uma página por vez, como foi baixada do seu computador, num único momento.
- Não há fontes gratuitas para backlinks, autoridade de domínio, volume de busca de palavras-chave nem rankings.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Os números

Mantenha o recorte: são características do OpenSEO, não promessas de resultado.

- 57 checagens baseadas em regras, agrupadas como erros, avisos e notices.
- Até 20 sitemap files por checagem, os mais relevantes primeiro; sites muito grandes podem ser cortados e o relatório avisa.
- Renderização: espera a página parar de mudar, no máximo 20 segundos.
- Rust 1.88 ou mais novo para compilar do código.
- macOS 10.15 ou superior; Windows 10/11.
- 337 estrelas e 86 forks no GitHub no momento capturado.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Instalação

Baixe o instalador do seu sistema na página de Releases do repositório. Os builds não são assinados por código, então o sistema avisa na primeira abertura.

1. Linux: .AppImage (qualquer distribuição), .deb (Debian, Ubuntu) ou .rpm (Fedora, openSUSE).
2. Windows 10/11: .msi ou _x64-setup.exe.
3. macOS 10.15 ou superior: .dmg universal (Apple Silicon e Intel).
4. macOS: se o app aparecer como "danificado" ou "não pode ser aberto", rode xattr -cr /Applications/OpenSEO.app ou clique com o botão direito e escolha Abrir.
5. Windows: se o SmartScreen avisar, escolha Mais informações e depois Executar mesmo assim.
6. AppImage: torne executável antes (chmod +x OpenSEO_*.AppImage).

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## CLI openseo: comandos prontos

A mesma release traz arquivos openseo para Linux, Windows e macOS. Descompacte e coloque o binário no seu PATH. A CLI não renderiza JavaScript (isso precisa do motor de navegador do app desktop); todo o resto coincide com o app.

- openseo report example.com gera relatório legível por humanos.
- openseo report example.com --json retorna tudo em JSON.
- openseo report example.com -v --user-agent chrome-mobile aumenta a verbosidade e simula Chrome mobile.
- openseo speed example.com --strategy desktop --api-key "$KEY" roda o PageSpeed.
- openseo report --help lista todas as opções.

```
openseo report example.com                # human-readable report
openseo report example.com --json         # everything, as JSON
openseo report example.com -v --user-agent chrome-mobile
openseo speed example.com --strategy desktop --api-key "$KEY"
```

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Fontes de dados e seus limites

O OpenSEO consulta quatro fontes, cada uma com limites próprios. Entender esses limites evita confiar em resultado parcial.

- A página em si: baixada do seu computador, com o User-Agent escolhido nas configurações (OpenSEO por padrão; Chrome desktop, Chrome mobile, Googlebot ou personalizado). Alguns sites bloqueiam bots desconhecidos: se aparecer 403, tente um preset Chrome. Sites que verificam Googlebot por IP bloqueiam um Googlebot falso.
- Página renderizada: webview oculta no seu computador (WebKitGTK no Linux, WebView2 no Windows, WebKit no macOS). Os scripts da página rodam como numa visita normal, em sessão privada descartada depois. Espera até 20 segundos. Conteúdo que só carrega ao rolar é perdido e shadow DOM não é capturado. A renderização pode ser desligada nas configurações.
- robots.txt e sitemaps: buscados no site, lidos como o Google documenta, para o token Googlebot. Até 20 arquivos de sitemap por checagem (os mais relevantes primeiro), então sites muito grandes podem ser cortados; o relatório avisa. Isso simula as regras do Google, mas não é o veredito do Google.
- PageSpeed Insights: API do Google, só quando você inicia o teste. Envia a URL da página ao Google. Precisa de chave de API gratuita na prática, porque a cota sem chave é compartilhada e costuma estar esgotada. Dados de usuário real existem só para páginas com tráfego Chrome suficiente.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Privacidade

Não há conta, telemetria nem servidor do OpenSEO. O app fala com o site analisado e com o Google apenas quando você roda um teste PageSpeed. As configurações (User-Agent, chave do PageSpeed, renderização ligada ou desligada) ficam na pasta de dados do app, em texto puro.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Compilar do código

Para compilar, você precisa do Rust 1.88 ou mais novo. No Linux, também dos pacotes de desenvolvimento do WebKitGTK. No Windows, das Microsoft C++ Build Tools (o WebView2 já vem com Windows 10/11). No macOS, das Xcode command-line tools. Veja os pré-requisitos do Tauri para detalhes.

1. Instale o Rust via rustup.rs.
2. No Linux (Debian/Ubuntu), instale as dependências do WebKitGTK.
3. Rode cargo run -p openseo-app para o app desktop.
4. Rode cargo run -p openseo-app -- example.com para analisar uma página na inicialização.
5. Rode cargo run -p openseo-cli -- report example.com para a CLI.
6. Rode cargo test --workspace para os testes (sem rede).
7. Para gerar instaladores, instale a Tauri CLI com cargo install tauri-cli --version "^2" e rode cargo tauri build dentro de app/. Os pacotes ficam em target/release/bundle/.

```
# Debian / Ubuntu
sudo apt install libwebkit2gtk-4.1-dev libsoup-3.0-dev libjavascriptcoregtk-4.1-dev \
  librsvg2-dev libayatana-appindicator3-dev build-essential
cargo run -p openseo-app                         # the desktop app
cargo run -p openseo-app -- example.com          # …analyzing a page on startup
cargo run -p openseo-cli -- report example.com   # the CLI
cargo test --workspace                           # tests (no network needed)
cargo install tauri-cli --version "^2"
cargo tauri build
```

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Estrutura do projeto

O repositório é um workspace Rust com crates separados e a interface do app.

- crates/openseo-core: biblioteca com fetching, análise de HTML, regras, robots.txt e sitemaps, PageSpeed Insights. Sem dependência de UI.
- crates/openseo-cli: a ferramenta openseo.
- app/src-tauri: app desktop em Tauri v2, com comandos, configurações e o renderizador oculto.
- app/ui: interface em HTML, CSS e JavaScript puro, sem etapa de build.
- PLAN.md contém o roadmap e as decisões de design.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## História

O OpenSEO começou em 2012 como site em F# e WebSharper, sobre o SEOLib. O site hospedado saiu do ar e o projeto ficou sem manutenção por anos. A reescrita em Rust como app desktop faz ele rodar sem hospedagem. As checagens partiram das do SEOLib, com limiares atualizados e checagens adicionadas com base na documentação atual dos buscadores. O código F# está no histórico do git. O SEOLib é github.com/TahaHachana/SEOLib.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## O que muda para você

Imagine que você mantém um site e quer saber se uma página específica está pronta para ser indexada. Você baixa o instalador do OpenSEO, abre o app, digita a URL e recebe um relatório com erros, avisos e notices, cada um com linha e coluna no código-fonte. Se aparecer noindex ou bloqueio no robots.txt, você corrige antes de pedir indexação. Se aparecer apenas avisos de tamanho de título, você decide se vale mudar, porque podem ser escolhas deliberadas.

O ganho real é ver o que os scripts mudam: a aba renderizada mostra se o JavaScript troca título, descrição, canonical, robots, H1 ou links. Sem isso, você pode estar otimizando um HTML que o crawler nunca vê.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## O que fazer hoje

![Ordem para começar: escolher a página, analisar e corrigir o que bloqueia a indexação.](figuras/21-o-que-fazer-hoje.png)

_Ordem para começar: escolher a página, analisar e corrigir o que bloqueia a indexação._

Siga estes passos para começar com um domínio seu.

1. Escolha um domínio seu e uma página representativa para analisar.
2. Baixe o instalador do seu sistema na página de Releases e instale o OpenSEO.
3. Abra o app, digite a URL e rode a análise.
4. Leia primeiro os erros, depois os avisos, depois os notices. Corrija o que bloqueia indexação.
5. Abra a aba renderizada e compare com o HTML de origem para ver o que os scripts mudam.
6. Se quiser automatizar, descompacte a CLI openseo no PATH e rode openseo report example.com --json.
7. Para velocidade, configure uma chave gratuita da API do Google e rode openseo speed example.com --strategy desktop --api-key "$KEY".
8. Comece pelos erros; aviso e notice são refinamento.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## O que conferir

Antes de confiar num relatório limpo, confira estes pontos.

- Um relatório limpo não garante ranking. Qualidade de conteúdo, relevância, backlinks, concorrência e ranking real não são medidos.
- Faixas de tamanho de título e descrição são aproximações: o Google trunca por pixel e reescreve títulos e snippets.
- Notices são sugestões; alguns avisos podem ser escolhas deliberadas.
- A análise cobre uma página por vez, como foi baixada do seu computador, num único momento.
- Conteúdo que só carrega ao rolar é ignorado, e shadow DOM não é capturado.
- Sites muito grandes podem ter sitemaps cortados (até 20 arquivos); o relatório avisa.
- Dados de usuário real do PageSpeed existem só para páginas com tráfego Chrome suficiente.
- Sites que verificam Googlebot por IP bloqueiam um Googlebot falso; se aparecer 403, tente um preset Chrome.
- A cota sem chave de API do PageSpeed é compartilhada e costuma estar esgotada; use chave gratuita.
- Os builds não são assinados: siga os avisos de segurança na primeira abertura (xattr no macOS, SmartScreen no Windows, chmod no AppImage).

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Glossário

- Canonical (URL canônica): a URL que o site declara como a versão principal de uma página, usada para evitar conteúdo duplicado.
- Core Web Vitals: métricas de experiência do usuário (carregamento, interatividade, estabilidade visual) medidas pelo Chrome.
- HSTS: cabeçalho que força o navegador a usar HTTPS.
- hreflang: atributo que indica a versão linguística ou regional de uma página.
- JSON-LD: formato de dados estruturados em JavaScript embutido no HTML.
- Lighthouse: ferramenta do Google que audita performance, acessibilidade, SEO e boas práticas.
- Meta robots / X-Robots-Tag: instruções que dizem aos rastreadores se podem indexar a página.
- Open Graph: tags de metadados usadas por redes sociais para pré-visualizar links.
- PageSpeed Insights: serviço do Google que mede velocidade e Core Web Vitals.
- robots.txt: arquivo que diz aos rastreadores quais partes do site podem acessar.
- Shadow DOM: árvore de DOM encapsulada, usada por componentes web, não capturada pelo OpenSEO.
- Sitemap XML: arquivo que lista as URLs do site para os buscadores.
- Tauri: framework para criar apps desktop com backend em Rust e interface web.
- User-Agent: identificação que o cliente envia ao servidor ao pedir uma página.
- Viewport: meta tag que define como a página se ajusta a telas móveis.

## Para onde ir depois

Próximos passos sugeridos.

- Repositório oficial: https://github.com/TahaHachana/OpenSEO
- README (instalação e CLI): https://github.com/TahaHachana/OpenSEO/blob/master/README.md
- Página de Releases: https://github.com/TahaHachana/OpenSEO/releases
- Tauri: https://tauri.app
- Rust: https://www.rust-lang.org
- Google PageSpeed Insights: https://pagespeed.web.dev
- Pré-requisitos do Tauri: https://v2.tauri.app/start/prerequisites/
- Chave de API do PageSpeed: https://developers.google.com/speed/docs/insights/v5/get-started
- SEOLib (projeto original): https://github.com/TahaHachana/SEOLib
- Leia PLAN.md no repositório para roadmap e decisões de design.

Fonte: <https://github.com/TahaHachana/OpenSEO/blob/master/README.md>

## Além do vídeo

- Instaladores por sistema: .AppImage, .deb, .rpm, .msi, _x64-setup.exe, .dmg universal.
- Comandos da CLI openseo com flags e exemplos.
- Montagem do ambiente Rust para compilar do código, incluindo pacotes WebKitGTK no Linux.
- Avisos de segurança na primeira abertura (xattr no macOS, SmartScreen no Windows, chmod no AppImage).
- Limite de 20 arquivos de sitemap por checagem.
- Renderização com espera de até 20 segundos e descarte de conteúdo que exige rolagem.
- Diferença entre a CLI (sem renderização JavaScript) e o app desktop.
- Configurações em texto puro na pasta de dados do app.
- Estrutura de crates do projeto e PLAN.md.
- Licenciamento duplo Apache 2.0 ou MIT.
- Dados de usuário real do PageSpeed só para páginas com tráfego Chrome suficiente.
- Necessidade de chave de API gratuita do Google na prática.
