# Fooocus gera imagem no seu PC de graça, offline e sem mensalidade

_2026-12-31 · reportagem_

Dez repositórios abertos ocupam o lugar de ferramentas pagas do trabalho digital: baixar vídeo e áudio, rodar modelos no PC, gerar imagem, transcrever fala, medir o site, organizar documentos e projetos, desenhar interfaces, automatizar fluxos, agendar reuniões e guardar senhas. Esta apostila explica o que cada projeto faz, onde ele roda, máquina local, servidor próprio ou nuvem oficial gratuita, e qual é o recorte de cada comparação de preço. Vêm junto os comandos de instalação e uso do yt-dlp, do Ollama e do Whisper, o quadro de memória e velocidade dos modelos do Whisper e a diferença prática entre hospedar e assinar. Depois de ler, você consegue escolher a tarefa que vale trocar, instalar a ferramenta no seu equipamento e calcular o que a troca economiza de fato.

## Como usar esta lista

![As dez tarefas divididas pelo desenho: quem roda no PC, quem pede servidor e a nuvem ofici](figuras/01-como-usar-esta-lista.png)

_As dez tarefas divididas pelo desenho: quem roda no PC, quem pede servidor e a nuvem ofici_

A lista cobre dez tarefas diferentes, cada uma com sua alternativa aberta. Quatro rodam direto no computador: Ollama, Fooocus, Whisper e yt-dlp. Cinco pedem hospedagem própria na configuração gratuita comentada aqui: Plausible Analytics, AppFlowy, Penpot, n8n e Cal.diy. Uma entrega nuvem oficial sem custo e sem servidor para montar: o Bitwarden.

Essa diferença de desenho organiza a leitura. Rodar no PC significa instalar uma vez e trabalhar sem depender de rede, com o equipamento como limite. Auto-hospedar significa ter uma máquina disponível e alguém que instale, atualize, faça backup e responda quando o serviço cair. Usar a nuvem oficial significa receber a manutenção pronta, pagando em assinatura ou entrando no plano gratuito quando o projeto oferece um.

Cada item da lista traz o que a ferramenta faz, para que serve, quando escolhê-la e como começar, com o endereço do repositório oficial na seção. Os comandos aparecem escritos exatamente como constam na documentação do projeto, prontos para copiar.

O serviço pago que aparece na comparação existe para dar a ordem de grandeza do custo de licença, dentro do recorte de cada tarefa. Onde a alternativa aberta não cobre a mesma função, o limite está dito no item correspondente.

## Por onde começar

1. Abra suas faturas dos últimos três meses e anote quais dos dez serviços pagos você assina, com o valor por usuário ao mês. Resultado esperado: os números em jogo escritos num papel só, já que as mensalidades por usuário citadas na lista vão de US$ 9 a US$ 30 por mês, fora o GA4 360, que começa perto de US$ 50.000 por ano.
2. Separe o que roda no seu PC (Ollama, Fooocus, Whisper e yt-dlp) do que pede servidor (Plausible Analytics, AppFlowy, Penpot, n8n e Cal.diy) e deixe o Bitwarden na nuvem oficial. Resultado esperado: você sabe se a troca depende apenas do seu equipamento ou de uma máquina que alguém vai operar.
3. Instale o Fooocus para imagem e o Whisper para fala, as duas tarefas de maior volume numa rotina de conteúdo. Resultado esperado: thumbnail, capa e fundo de apresentação saem do seu PC, e a reunião, a aula e a entrevista longa viram texto local.
4. Passe o texto gerado pelo Whisper para o modelo que você já usa, testando antes no Ollama um modelo aberto, sem chave de API. Resultado esperado: o ciclo de transcrição e resposta se fecha dentro da sua máquina, sem enviar áudio a serviço externo.
5. Se a meta é cortar uma mensalidade, use o Bitwarden, que é grátis em dispositivos ilimitados, e mova as senhas para lá. Resultado esperado: cofre de senhas gratuito em dispositivos ilimitados.
6. Antes de hospedar Plausible Analytics, AppFlowy, Penpot, n8n ou Cal.diy, confirme quem cuida de instalação, atualização e backup na sua equipe. Resultado esperado: no lugar da mensalidade entra a responsabilidade sobre o servidor, e sem essa pessoa definida a economia não se sustenta.

## Os números da troca

![Preço de tabela por usuário ao mês e a alternativa aberta que cobre a função.](figuras/03-os-numeros-da-troca.png)

_Preço de tabela por usuário ao mês e a alternativa aberta que cobre a função._

Os valores abaixo são preço de tabela dos serviços pagos citados na comparação, quase todos por usuário ao mês. Eles dizem quanto se deixa de pagar em licença e não dizem quanto se gasta em máquina e em tempo de operação quando você hospeda.

- Cerca de US$ 9 por usuário por mês: o 1Password Business, comparado ao Bitwarden, que é grátis em dispositivos ilimitados.
- US$ 10 a mais de US$ 20 por usuário por mês: a faixa do Notion, substituído pelo AppFlowy em documentos, wikis e quadros de projeto quando você hospeda a instância.
- US$ 15,99 por mês: o YouTube Premium, cujo download sai por US$ 0 no yt-dlp. O streaming sem anúncios continua no plano pago.
- US$ 16 a US$ 20 por editor por mês: o Figma, que o Penpot substitui em design e prototipagem, inclusive rodando no seu servidor.
- Cerca de US$ 16 por usuário por mês: o Calendly Teams, no lugar do qual entra o Cal.diy, edição comunitária e gratuita do Cal.com.
- US$ 16,99 por mês: o plano Pro do Otter, cuja transcrição o Whisper faz no seu computador.
- US$ 30 por mês: O Midjourney, gerador pago que o Fooocus substitui offline, sobre o Stable Diffusion XL.
- Perto de US$ 50.000 por ano: o contrato do GA4 360, serviço comparado ao Plausible Analytics, que hospedado por você custa US$ 0. Trata-se de valor anual e corporativo, escala diferente das mensalidades por usuário.
- Sete mensalidades aparecem na lista, entre US$ 9 e US$ 30 por usuário por mês. Do número não se conclui o custo do servidor, do tempo de manutenção nem do volume de uso: ele compara só licença.

## yt-dlp

![Download no yt-dlp sai por US$ 0; streaming sem anúncios é função do plano pago.](figuras/04-yt-dlp.png)

_Download no yt-dlp sai por US$ 0; streaming sem anúncios é função do plano pago._

O yt-dlp é um baixador de áudio e vídeo de linha de comando que atende o YouTube e mais de 1.000 sites, de graça e com código aberto. O repositório oficial descreve o projeto como um fork do youtube-dl, feito a partir do youtube-dlc, hoje inativo.

A função é ter o arquivo na sua máquina: uma aula, uma palestra, uma referência que você vai editar ou assistir offline. Na comparação da lista, o YouTube Premium vai a US$ 15,99 por mês e o download no yt-dlp sai por US$ 0. O recorte está no escopo: a troca cobre o download, e o streaming sem anúncios continua função do plano pago.

Escolha o yt-dlp quando o trabalho é baixar e organizar mídia. Mantenha a assinatura quando sua rotina depende das funções que só existem dentro do serviço, como o streaming sem anúncios.

- Windows 10 ou mais recente: binário x64 autônomo em https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp.exe, que não exige Python instalado.
- Linux e BSD: Https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp, executável zipimport que precisa de Python.
- MacOS 10.15 ou mais recente: https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp_macos, executável universal.
- O pacote também está no PyPI, em https://pypi.org/project/yt-dlp, e há instruções detalhadas de instalação na wiki do projeto.
- O comando abaixo atualiza quem usa os binários de release. Quem instalou pelo pip repete o comando usado na instalação.

```
yt-dlp -U
```

Fonte: <https://github.com/yt-dlp/yt-dlp>

## Ollama

O Ollama leva modelos abertos para dentro da sua máquina e os faz rodar sem chave de API. Llama, Qwen e DeepSeek estão entre os modelos que a ferramenta coloca em uso local, privado e offline.

O efeito prático é de teste e de contenção de dados: nada do que você processa precisa sair do computador, e não existe conta em serviço externo entre a ideia e a resposta. Para comparar modelos antes de decidir onde eles vão rodar de forma permanente, é o caminho mais curto.

A instalação vem do site oficial, em um comando para cada sistema. O primeiro uso é interativo, e o mesmo programa expõe uma API REST local para que outras aplicações chamem o modelo que está rodando.

- No macOS e no Linux, o instalador é a linha com curl; no Windows, a linha com irm, executada no PowerShell. As duas estão copiadas abaixo, junto do primeiro contato com a ferramenta.
- O comando isolado abre o assistente inicial, que pergunta se você quer rodar um modelo ou conectar o Ollama a agentes e aplicações já instalados.
- A linha com run baixa e executa o Gemma 4; o catálogo completo está em ollama.com/library.
- Há integrações de lançamento para Claude Code, Codex, Copilot CLI, DeepSeek Harness, Droid e OpenCode.
- Existe imagem oficial no Docker Hub, com o nome ollama/ollama, e bibliotecas em Python e JavaScript.
- A API REST responde em http://localhost:11434/api/chat, recebendo o nome do modelo e as mensagens.
- O backend suportado é o projeto llama.cpp, que faz a inferência no hardware local.

```
curl -fsSL https://ollama.com/install.sh | sh
irm https://ollama.com/install.ps1 | iex
ollama
ollama run gemma4
```

Fonte: <https://github.com/ollama/ollama>

## Fooocus

O Fooocus gera imagem no seu PC, offline e sem mensalidade, trabalhando em cima do Stable Diffusion XL, o modelo de IA que produz as imagens.

Serve à produção visual recorrente: thumbnail, capa e fundo de apresentação. O Midjourney, serviço posto na comparação, cobra US$ 30 por mês, e o Fooocus roda sem limite de geração no seu equipamento.

A decisão pesa para dois lados. Volume alto de imagens significa instalar e esperar o modelo carregar na sua máquina, com o hardware como gargalo de tempo. Conteúdo que não pode ser enviado a um serviço externo resolve-se nesse mesmo ponto, porque nenhum arquivo sai do PC.

- Repositório oficial: Github.com/llyasviel/Fooocus.
- Modelo de base: Stable Diffusion XL, executado localmente.
- Saídas citadas na lista: Thumbnail, capa e fundo de apresentação.
- Custo de licença na configuração auto-hospedada: US$ 0, contra US$ 30 por mês do gerador pago comparado.
- A página do repositório traz a licença GPL-3.0 e o código completo do programa.

Fonte: <https://github.com/llyasviel/Fooocus>

## Whisper

O Whisper é o modelo da OpenAI que transforma fala em texto, distribuído com código aberto e capaz de trabalhar em cerca de 99 idiomas. Além da transcrição, ele traduz fala e identifica o idioma falado.

Aula, reunião e entrevista longa viram texto na sua máquina, e esse texto entra no modelo que você já usa. O plano Pro do Otter, serviço comparado na lista, custa US$ 16,99 por mês; aqui a transcrição sai do seu computador de graça.

Por dentro, é um Transformer de sequência para sequência treinado em várias tarefas de processamento de fala, todas representadas como uma sequência de tokens previstos pelo decodificador. Um modelo só cobre etapas que um cano clássico de áudio separaria em componentes diferentes, o que simplifica a instalação e reduz o número de pontos de falha.

- O código e os pesos do modelo saem sob licença MIT.
- Requisito de sistema: O ffmpeg instalado, disponível nos gerenciadores de pacote mais comuns.
- Compatibilidade esperada: Python 3.8 a 3.11 e versões recentes do PyTorch.
- A primeira linha do bloco instala a versão mais recente do pacote; a segunda instala o último commit do repositório, com as dependências.
- As linhas seguintes instalam o ffmpeg em Ubuntu ou Debian, no MacOS com Homebrew, no Windows com Chocolatey e no Windows com Scoop.
- Se o tiktoken não tiver roda pré-compilada para a sua plataforma, a instalação pode pedir Rust; o erro No module named setuptools_rust se resolve com a última linha do bloco.

```
pip install -U openai-whisper
pip install git+https://github.com/openai/whisper.git
sudo apt update && sudo apt install ffmpeg
brew install ffmpeg
choco install ffmpeg
scoop install ffmpeg
pip install setuptools-rust
```

Fonte: <https://github.com/openai/whisper>

## Transcrever o primeiro áudio no Whisper

![Do ffmpeg ao turbo: o caminho por linha de comando para a primeira transcrição.](figuras/08-transcrever-o-primeiro-audio-no-whisper.png)

_Do ffmpeg ao turbo: o caminho por linha de comando para a primeira transcrição._

Depois de instalar o pacote e o ffmpeg, o Whisper trabalha por linha de comando. A configuração padrão escolhe o modelo turbo, que funciona bem para transcrever inglês.

1. Coloque o arquivo de áudio na pasta atual e rode a primeira linha do bloco abaixo, com o modelo turbo. Resultado esperado: a fala dos arquivos é transcrita usando o turbo.
2. Para um áudio em outro idioma, informe o idioma na linha com a opção de linguagem. Resultado esperado: a transcrição sai no idioma que você declarou, em vez de depender da detecção automática.
3. Para traduzir fala não inglesa para o inglês, use um modelo multilíngue com a tarefa de tradução, como na terceira linha. Resultado esperado: o texto sai em inglês, com medium ou large dando os melhores resultados.
4. Rode a última linha para ver todas as opções disponíveis. Resultado esperado: a lista completa de flags, incluindo seleção de idioma e de tarefa.
5. Fora do terminal, a transcrição também roda dentro de Python, carregando o modelo e chamando o método de transcrição, que lê o arquivo inteiro e processa o áudio em janelas deslizantes de 30 segundos.
6. A lista de idiomas aceitos está no arquivo tokenizer.py do repositório.

```
whisper audio.flac audio.mp3 audio.wav --model turbo
whisper japanese.wav --language Japanese
whisper japanese.wav --model medium --language Japanese --task translate
whisper --help
```

Fonte: <https://github.com/openai/whisper>

## Quanta máquina o Whisper pede, modelo por modelo

Existem seis tamanhos de modelo, quatro deles com versão só para inglês, e a escolha é uma troca entre velocidade e precisão. Duas grandezas mandam na decisão: parâmetros e VRAM necessária. Parâmetros são os números ajustados durante o treino, que ficam carregados na memória; VRAM é a memória da placa de vídeo, onde eles residem durante o cálculo. Modelo maior tende a errar menos e ocupa mais espaço.

O quadro abaixo foi medido transcrevendo inglês em uma GPU A100. Ele serve para comparar modelos entre si, não para prever o tempo no seu equipamento: idioma, ritmo de fala e hardware disponíveis mudam bastante o resultado.

Os modelos terminados em .en costumam ter melhor desempenho em inglês, diferença mais sentida em tiny.en e base.en e menor em small.en e medium.en. O turbo é uma versão otimizada do large-v3: transcreve mais rápido com perda pequena de precisão.

- Tiny: 39 milhões de parâmetros, cerca de 1 GB de VRAM, velocidade relativa de ~10x, com versão tiny.en.
- Base: 74 milhões de parâmetros, cerca de 1 GB de VRAM, velocidade relativa de ~7x, com versão base.en.
- Small: 244 milhões de parâmetros, cerca de 2 GB de VRAM, velocidade relativa de ~4x, com versão small.en.
- Medium: 769 milhões de parâmetros, cerca de 5 GB de VRAM, velocidade relativa de ~2x, com versão medium.en.
- Large: 1.550 milhões de parâmetros, cerca de 10 GB de VRAM, velocidade relativa 1x, somente multilíngue.
- Turbo: 809 milhões de parâmetros, cerca de 6 GB de VRAM, velocidade relativa de ~8x, somente multilíngue.
- A leitura prática: O Whisper roda no seu computador e transcreve cerca de 99 idiomas.

Fonte: <https://github.com/openai/whisper>

## Plausible Analytics

O Plausible Analytics é uma ferramenta de análise de sites de código aberto, focada em privacidade. Ela mede tráfego sem cookies e sem usar identificadores persistentes, não guarda dados pessoais nem endereço IP, e entrega um painel de página única, sem camadas de menu e sem relatório personalizado para começar a ler os números.

O segundo ponto de arquitetura é o peso: o script é pequeno, o que ajuda o site a carregar mais rápido, e funciona com aplicações de página única, incluindo pushState e roteamento por hash. Além das visitas, o painel cobre metas, conversões, atribuição de receita e funis por eventos personalizados, com rastreamento sem código para cliques em links externos, envio de formulários, downloads de arquivo e páginas 404.

A comparação de custo colocada na lista é entre o GA4 360 do Google, perto de US$ 50.000 por ano, e o Plausible hospedado por você, por US$ 0. Na página do projeto, o modelo gratuito do Google Analytics se apoia na monetização dos dados do usuário, o que vem junto com coleta, complexidade e trabalho extra de consentimento e conformidade; o Plausible vive de assinatura e declara conformidade com GDPR, CCPA e PECR.

Quem não quiser servidor tem dois caminhos: a nuvem administrada, que leva cerca de 2 minutos para configurar, com CDN global, alta disponibilidade, backups e segurança incluídos, e dados de visitantes processados exclusivamente em infraestrutura europeia, ou a edição comunitária auto-hospedada.

- Na nuvem administrada, o projeto envia atualizações e novos recursos várias vezes por semana.
- A Community Edition é um lançamento de longo prazo, publicado duas vezes por ano, então as novidades mais recentes não chegam na hora.
- Na auto-hospedagem, instalação, manutenção, upgrades, capacidade do servidor, disponibilidade, backup, segurança e tempo de carregamento passam a ser responsabilidade sua.
- A ferramenta importa estatísticas históricas do Google Analytics, integra o Search Console para trazer dados de palavras-chave e permite exportar por API de estatísticas ou CSV, além de receber eventos direto pela API de eventos.
- Relatórios semanais ou mensais podem chegar por e-mail ou Slack, com alerta de alta e queda de tráfego, e o painel pode ser compartilhado publicamente ou por link.

Fonte: <https://github.com/plausible/analytics>

## AppFlowy

O AppFlowy ocupa o lugar dos documentos, das wikis e dos quadros de projeto que muita equipe monta no Notion. É código aberto e mantém o controle dos dados com você, o que muda onde a informação fica e quem pode acessá-la.

O Notion vai de US$ 10 a mais de US$ 20 por usuário por mês. Hospedando você mesmo, o AppFlowy fica gratuito, e a mensalidade se converte em responsabilidade sobre instalação e manutenção. Em equipe, isso significa escolher uma máquina, definir quem atualiza e decidir onde os arquivos vivem depois da migração.

A troca faz sentido para quem já tem servidor e cuida dele, e para quem tem restrição sobre onde o conteúdo da empresa é armazenado.

- Repositório oficial: Github.com/AppFlowy-IO/AppFlowy, com a sigla AGPL indicada na página do projeto.
- Escopo funcional citado na lista: documentos, wikis e quadros de projeto.
- Modelo de custo: US$ 0 auto-hospedado, contra US$ 10 a mais de US$ 20 por usuário por mês do serviço comparado.
- Antes de migrar, estime o trabalho de manter a instância no ar, porque essa é a conta que substitui a assinatura.

Fonte: <https://github.com/AppFlowy-IO/AppFlowy>

## Penpot

O Penpot cobre design e prototipagem, isto é, a criação da interface visual e das telas navegáveis de um produto antes de desenvolver o software. É a alternativa aberta ao Figma, que cobra de US$ 16 a US$ 20 por editor por mês.

O Penpot é gratuito e pode rodar no seu servidor. A conta deixa de ser apenas preço por pessoa e passa a incluir onde os arquivos ficam e quem tem acesso à máquina que os guarda.

Escolha o Penpot quando o time de produto precisa de protótipo navegável e quer os arquivos de design sob o próprio controle. A migração pesa mais em arquivos e componentes acumulados no ferramenta anterior do que no preço da licença.

- Repositório oficial: Github.com/penpot/penpot.
- Escopo: Interface visual e telas navegáveis, na etapa anterior ao desenvolvimento.
- Custo citado: Gratuito, com opção de rodar no seu servidor, contra US$ 16 a US$ 20 por editor por mês do serviço comparado.
- Pontos a decidir antes de adotar: onde os arquivos serão hospedados e como componentes e bibliotecas existentes entram no novo ambiente.

Fonte: <https://github.com/penpot/penpot>

## n8n

O n8n é uma plataforma de automação de fluxos que conecta etapas de um trabalho para que uma tarefa dispare a seguinte. A página do projeto a descreve como uma ferramenta que dá a times técnicos a flexibilidade de código com a velocidade de no-code, com mais de 400 integrações e recursos nativos de IA.

Os nós de IA são blocos prontos dentro do fluxo que chamam um modelo para executar uma etapa do trabalho, como classificar um texto recebido ou gerar uma resposta. É assim que automação e modelo de linguagem se encontram sem escrever um serviço novo.

O código está disponível e o uso é gratuito quando você hospeda, por US$ 0. A licença é fair-code, categoria que abre o código com condições comerciais e que não equivale a open source em sentido estrito. A comparação feita na lista é com o Zapier, cujo preço sobe rápido conforme o volume de execuções cresce.

O custo real do n8n se desloca da mensalidade para o servidor e para a pessoa que mantém o serviço, e é aí que a economia precisa ser conferida.

- Repositório oficial: Github.com/n8n-io/n8n.
- Volume de conexões citadas: Mais de 400 integrações.
- Recursos de IA: Nós nativos dentro do fluxo de automação.
- Licença: Fair-code, com o código disponível e uso gratuito na auto-hospedagem, por US$ 0.
- Antes de adotar em empresa, leia as condições comerciais da licença fair-code, que tratam de revenda e uso em serviço para terceiros.

Fonte: <https://github.com/n8n-io/n8n>

## Cal.diy

O Cal.diy é o agendamento aberto, colocado no lugar do Calendly Teams, de cerca de US$ 16 por usuário por mês. Trata-se da edição comunitária, gratuita e de código completamente aberto do Cal.com, sob licença MIT.

O corte feito no fork importa: o código empresarial e comercial do Cal.com fica fora. A agenda roda no seu servidor, você opera o sistema e não paga licença.

Faz sentido para quem quer controlar a agenda sem pagar por usuário e aceita a parte de operação, incluindo servidor, atualizações e backups. Quem depende de recursos dos pacotes empresariais precisa verificar se eles existem na edição comunitária antes de migrar a rotina da equipe.

- Repositório oficial: Github.com/calcom/cal.diy.
- Origem: Fork do Cal.com com o código empresarial e comercial removido.
- Licença: MIT, uma licença permissiva.
- Custo: US$ 0 em licença na auto-hospedagem, contra cerca de US$ 16 por usuário por mês do serviço comparado.

Fonte: <https://github.com/calcom/cal.diy>

## Bitwarden

O Bitwarden é um gerenciador de senhas de código aberto, com auditoria independente, a verificação de segurança feita por examinador externo ao projeto. Ele é gratuito em dispositivos ilimitados, para sempre, na nuvem oficial, sem montar servidor nenhum.

O 1Password Business fica em cerca de US$ 9 por usuário por mês, valor citado como comparação. Quem preferir hospedar o próprio servidor também pode, o que muda o local de guarda do cofre e mantém a chave com você.

É o item mais direto da lista para quem quer resultado sem operação: a nuvem oficial já resolve disponibilidade, sincronização entre aparelhos e atualização, e o custo de licença não aparece no plano gratuito.

- Repositório oficial dos clientes: Github.com/bitwarden/clients.
- Alcance do plano gratuito citado: dispositivos ilimitados, sem prazo, na nuvem oficial.
- Auditoria independente de segurança declarada pelo projeto.
- Custo comparado: Cerca de US$ 9 por usuário por mês no serviço concorrente.
- A página do repositório indica a licença GPL-3.0.

Fonte: <https://github.com/bitwarden/clients>

## Cuidados

Trocar um serviço assinado por um projeto auto-hospedado desloca despesa para trabalho. Os pontos abaixo são os que costumam aparecer depois da primeira semana de uso.

- Nas cinco alternativas que pedem servidor, a mensalidade some e entram instalação, atualização, backup e disponibilidade. O Plausible descreve exatamente essa lista de responsabilidades ao comparar sua nuvem administrada com a Community Edition.
- O Plausible Community Edition é um lançamento de longo prazo, publicado duas vezes por ano. Recursos que a nuvem administrada recebe várias vezes por semana chegam depois, ou não chegam, na edição que você hospeda.
- A licença do n8n é fair-code, com condições comerciais, e não é open source em sentido estrito. Se a política de software da sua empresa só aceita licenças aprovadas como abertas, esse é o item a verificar antes de adotar.
- O Cal.diy remove todo o código empresarial e comercial do Cal.com. Funcionalidade que depende desses pacotes não aparece na edição comunitária, mesmo no seu servidor.
- As licenças citadas na lista: Whisper com código e pesos do modelo em MIT, Cal.diy em MIT, AppFlowy com AGPL indicada na página do projeto, Fooocus e Bitwarden com GPL-3.0, e o repositório do yt-dlp em Unlicense. Os executáveis do yt-dlp empacotados com PyInstaller incluem código GPLv3+, o que faz o pacote combinado sair como GPLv3+; o repositório git e os pacotes do PyPI contêm apenas código Unlicense. Em uso corporativo, licença copyleft pede leitura atenta.
- No yt-dlp, o canal padrão de binários, o stable, publica releases em ritmo quase mensal, e o próprio projeto avisa que a versão mais recente costuma ficar defasada quando os sites mudam por dentro. Download que parou de funcionar costuma ser isso.
- O Whisper exige ffmpeg no sistema e pode exigir Rust quando o tiktoken não tem roda pré-compilada para a sua plataforma. Instale o ffmpeg antes de rodar o primeiro áudio.
- O modelo turbo do Whisper não foi treinado para tradução. Mesmo com a tarefa de tradução informada, ele devolve o texto no idioma original; use medium ou large quando o objetivo for traduzir para o inglês.
- As velocidades relativas do Whisper foram medidas transcrevendo fala em inglês em uma A100. Rodar o mesmo modelo em outro idioma e em outra placa muda o tempo.
- Preço de tabela não é custo total. Os valores de US$ 9 a US$ 30 por usuário por mês comparam licença, e o contrato do GA4 360, perto de US$ 50.000 por ano, é de outra escala. Antes de contar a economia, confira na página oficial de cada serviço o preço vigente do plano que você pretende substituir.
- Fato e hipótese na lista: o código aberto, os preços e as licenças citados vêm das páginas dos projetos e dos serviços comparados. O tempo que cada alternativa vai levar na sua máquina depende do seu hardware e do seu volume de uso, e só aparece quando você roda.

## Glossário

- Auto-hospedagem: Instalar e manter um programa em servidor que você controla, em vez de usar a nuvem do fabricante.
- Community Edition: Edição comunitária de um projeto, gratuita e feita para quem hospeda por conta própria.
- Fair-code: tipo de licença que deixa o código visível e utilizável com condições comerciais, sem equivaler a open source em sentido estrito.
- MIT: Licença permissiva, que permite uso, modificação e redistribuição com poucas obrigações. É a licença do Cal.diy e do Whisper.
- AGPL: Licença copyleft que alcança também quem oferece o programa como serviço pela rede.
- GPL-3.0: Licença copyleft que obriga a distribuir o código de obras derivadas sob as mesmas condições.
- Stable Diffusion XL: Modelo de geração de imagem em que o Fooocus se apoia.
- Modelo aberto: Modelo de IA que pode ser baixado e executado localmente, como Llama, Qwen e DeepSeek.
- API: Interface pela qual um programa chama outro. Chave de API é a credencial que autoriza chamadas a um serviço externo.
- API REST local: Serviço que escuta numa porta da própria máquina. No Ollama, o endereço é http://localhost:11434/api/chat.
- Nó de IA: Bloco pronto num fluxo de automação do n8n que chama um modelo para executar uma etapa.
- Reconhecimento de fala: Tarefa de converter áudio em texto, que o Whisper também faz junto com tradução de fala e identificação de idioma.
- Transformer de sequência para sequência: arquitetura que lê uma sequência de entrada, como áudio, e produz outra sequência, como texto.
- Parâmetros: Números ajustados durante o treino de um modelo, carregados na memória durante o uso.
- VRAM: Memória da placa de vídeo, onde o modelo fica durante o cálculo.
- Ffmpeg: ferramenta de linha de comando para manipular áudio e vídeo, requisito do Whisper.
- Auditoria independente: Verificação de segurança feita por examinador externo ao projeto.
- Zipimport: formato de executável do yt-dlp para Linux e BSD, que depende de Python instalado.
- GDPR, CCPA e PECR: regulações de privacidade citadas pelo Plausible como conformidade obtida por não usar cookies nem guardar dados pessoais.

## Para onde ir depois

- Transcreva uma reunião real no Whisper e marque onde o texto erra: nomes próprios e termos técnicos do seu domínio são os pontos que pedem revisão humana antes de usar a transcrição.
- Gere no Fooocus as peças visuais da semana e anote o tempo de geração no seu equipamento. Esse número é seu, porque depende da máquina, e ele é o que diz se o fluxo local aguenta o seu volume.
- Compare dois modelos abertos no Ollama com o mesmo texto de entrada e decida qual deles você manteria rodando no seu hardware.
- Meça um site que você controla com o Plausible Analytics e confira quantos dos indicadores que você consultava no Google Analytics aparecem no painel, antes de desligar o serviço atual.
- Monte um fluxo no n8n que pegue o texto gerado pelo Whisper e o entregue em algum lugar fixo, usando as integrações disponíveis na plataforma.
- Resolva primeiro o cadastro no Bitwarden, na nuvem oficial: é a troca que não exige servidor e libera tempo para testar as demais.
- No yt-dlp, rode o comando de atualização quando um download parar de funcionar, antes de assumir que o site foi bloqueado.

## Além do vídeo

- O yt-dlp mantém três canais de binários, stable, nightly e master, e o próprio projeto recomenda o nightly para quem usa a ferramenta regularmente.
- Os arquivos de release do yt-dlp vêm com somas SHA2-256 e SHA2-512 e com assinatura GPG, cuja chave pública está no repositório.
- Manual de opções, arquivos de autocomplete de shell e documentos semelhantes do yt-dlp vêm dentro do tarball-fonte.
- Há binários alternativos do yt-dlp para Linux com glibc e musl, arquiteturas x86_64, aarch64 e armv7l, e Windows em 32 bits e ARM64, além dos pacotes sem autoatualização.
- A página de download do Ollama oferece instaladores manuais, Ollama.dmg no MacOS e OllamaSetup.exe no Windows, e o Linux tem instruções de instalação manual na documentação.
- O catálogo oficial do Ollama cita Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen e Gemma entre os modelos disponíveis.
- O repositório do Whisper informa que o modelo foi treinado e testado com Python 3.9.9 e PyTorch 1.10.1.
- O Whisper tem blog, artigo (paper) e model card publicados, e foi treinado com 680 mil horas de dados de áudio.
- O Plausible mantém uma demonstração pública do painel em plausible.io/plausible.io e a documentação completa em plausible.io/docs.
- A página do Penpot mostra comunidade ativa, com fórum em torno de 18 mil posts, guia de usuário e central de aprendizado.
