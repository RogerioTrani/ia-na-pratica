# Pague zero por mês e gere imagem e vídeo com Open Generative AI

_2026-12-01 · noticia_

O Open Generative AI é um estúdio gratuito e de código aberto para gerar imagem e vídeo, com licença MIT e rodando na sua própria máquina. O vídeo mostra como ele se compara a plataformas pagas e como instalar localmente, incluindo a geração de vídeo com Wan2GP. Nesta apostila você aprende o que o projeto entrega, os requisitos de hardware, o passo a passo de instalação em macOS, Windows e Linux, e as armadilhas de configuração. No fim você saberá testar a geração de imagens no seu computador sem pagar mensalidade.

## O fato

O Open Generative AI é um estúdio de geração de imagem e vídeo com código aberto e licença MIT. O projeto se apresenta como alternativa gratuita a plataformas de IA que cobram assinatura mensal, sem filtros de conteúdo e com execução local.

O repositório oficial é https://github.com/Anil-matcha/Open-Generative-AI. Existe também uma versão hospedada em https://muapi.ai/open-generative-ai, que usa APIs em nuvem e exige conta gratuita.

O projeto tem versão desktop 2.0.0 com instaladores para macOS (Apple Silicon e Intel), Windows (x64) e Linux (AppImage e .deb). A licença é MIT, o que permite uso, modificação e redistribuição.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## Por que isso importa

Plataformas de geração de imagem e vídeo por IA costumam cobrar mensalidade. Para quem testa ideias ou produz vídeos curtos, esse custo se acumula.

O Open Generative AI segue o caminho oposto: não cobra mensalidade, roda no seu computador e mantém os arquivos com você. A troca é que você assume a conta da máquina, isto é, o hardware e a configuração.

O ponto central é separar dois caminhos. Imagem roda localmente, inclusive em Macs com chip Apple. Vídeo local usa uma instalação separada, a Wan2GP, que exige placa NVIDIA ou AMD.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## O que o projeto entrega

![O estúdio se apoia em dois motores locais: sd.cpp para imagens e Wan2GP para vídeo.](figuras/03-o-que-o-projeto-entrega.png)

_O estúdio se apoia em dois motores locais: sd.cpp para imagens e Wan2GP para vídeo._

O estúdio oferece geração de texto para imagem, imagem para imagem, texto para vídeo, imagem para vídeo e lip sync com áudio. Segundo o projeto, são mais de 200 modelos e 14 estúdios, com entrada de até 14 imagens de referência em modelos compatíveis.

A interface inclui estúdios de imagem, vídeo, áudio, lip sync, cinema, marketing, workflows e outros. A versão desktop permite inferência local com dois motores independentes: sd.cpp (embutido) para imagens e Wan2GP (instalação do usuário) para vídeo e modelos grandes de imagem.

O projeto também se apresenta como sem filtros de conteúdo e sem recusa de prompt. Isso é uma afirmação do próprio projeto, e a responsabilidade pelo uso é do usuário.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## Os números

Os valores abaixo são faixas aproximadas de mercado citadas pelo projeto. Mudam com o tempo e devem ser conferidos nas páginas de preço de cada plataforma.

A tabela de hardware descreve o que cada motor local exige.

- sd.cpp roda em CPU em todas as plataformas e em GPU Metal no Apple Silicon (M1 a M4); em Linux e Windows usa CUDA, Vulkan ou ROCm.
- Wan2GP exige GPU NVIDIA ou AMD (CUDA ou ROCm) na máquina onde roda.
- Z-Image Turbo e Z-Image Base são pesados em memória; o projeto recomenda 16 GB de RAM para Z-Image.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## O que muda para você

Imagine que você produz vídeos curtos para redes sociais e hoje paga uma assinatura mensal para gerar imagens e animar cenas. Com o Open Generative AI instalado, a geração de imagens passa a rodar no seu Mac com Apple Silicon sem custo por geração, e os arquivos ficam no seu disco.

Se você tem um computador com placa NVIDIA ou AMD, o vídeo local também entra na conta, usando a Wan2GP. Se for um Mac com Apple Silicon, a geração de imagens já roda localmente sem pagar nada.

Exemplo: em um Mac M2 com 8 GB de RAM, o caminho mais seguro é usar modelos SD 1.5, que são mais leves. Z-Image pode travar a máquina nesse cenário, segundo o projeto.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## O que fazer hoje

![Os passos vão do download do instalador até a instalação da Wan2GP, se houver GPU compatív](figuras/06-o-que-fazer-hoje.png)

_Os passos vão do download do instalador até a instalação da Wan2GP, se houver GPU compatív_

Siga os passos na ordem. Cada item diz a ação e o resultado esperado.

1. Baixe o instalador da sua plataforma na página de releases (https://github.com/Anil-matcha/Open-Generative-AI/releases) ou use a versão hospedada em https://muapi.ai/open-generative-ai.
2. No macOS, monte o DMG e arraste o app para /Applications.
3. No Windows, rode o instalador; ele instala silenciosamente em %LocalAppData% e cria atalho no menu Iniciar.
4. No Linux, use o AppImage (tornando-o executável) ou o .deb em Debian/Ubuntu.
5. Para geração de vídeo local, instale a Wan2GP em uma máquina com GPU NVIDIA ou AMD: clone o repositório, entre na pasta e rode o instalador do sistema.
6. No app desktop, abra Settings, depois Local Models, aponte a pasta da Wan2GP, clique em Save e depois em Check. Os pesos dos modelos baixam sozinhos no primeiro uso.
7. Se você só quer imagens no Mac, use o motor sd.cpp embutido, que já vem com o app e não exige instalação extra.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## Comandos de instalação

Os comandos abaixo são copiados da fonte oficial. Use-os exatamente como aparecem.

- Instalação da Wan2GP (no Terminal, no macOS ou Linux):

```
git clone https://github.com/deepbeepmeep/Wan2GP
cd Wan2GP
./install.sh
```

Fonte: <https://github.com/deepbeepmeep/Wan2GP>

## Comando de instalação no Windows

No Windows, o instalador da Wan2GP é um arquivo .bat.

- Use install.bat no lugar de install.sh.

```
git clone https://github.com/deepbeepmeep/Wan2GP
cd Wan2GP
install.bat
```

Fonte: <https://github.com/deepbeepmeep/Wan2GP>

## Liberar o app no macOS

Como o app não é notarizado pela Apple, o macOS bloqueia a primeira abertura. Você pode liberar de duas formas.

Caminho sem Terminal: tente abrir o app, vá em Ajustes do Sistema, abra Privacidade e Segurança, encontre a mensagem de bloqueio do Open Generative AI e clique em Abrir Mesmo Assim, depois em Abrir.

Caminho pelo Terminal: rode o comando que remove a marca de quarentena do app. Depois de liberar uma vez, ele abre normalmente.

```
xattr -cr "/Applications/Open Generative AI.app"
```

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI/blob/main/README.md>

## SmartScreen no Windows

O Windows pode mostrar aviso do SmartScreen porque o instalador não é assinado digitalmente.

- Clique em Mais informações no diálogo do SmartScreen.
- Clique em Executar mesmo assim.
- O app instala silenciosamente em %LocalAppData% com atalho no menu Iniciar.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI/blob/main/README.md>

## Instalação no Linux

Artefatos Linux são gerados com Electron Builder. O projeto também documenta restrições no Ubuntu 24.04 e posteriores.

- AppImage: torne executável com chmod +x e rode o arquivo.
- .deb: instale com sudo apt install no arquivo .deb.
- Se o AppImage não iniciar em sistemas antigos, instale libfuse2.
- No Ubuntu 24.04+, a política AppArmor pode bloquear o sandbox do Chromium. Use o .deb, que instala um perfil AppArmor automaticamente, ou aplique a correção temporária com sysctl.

```
chmod +x "release/Open Generative AI-*.AppImage"
./release/Open\ Generative\ AI-*.AppImage
```

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI/blob/main/README.md>

## Configurar Wan2GP no app

Depois de instalar a Wan2GP, conecte-a ao app desktop.

1. Abra Settings no app desktop.
2. Vá em Local Models e depois em Wan2GP.
3. Aponte a pasta onde a Wan2GP foi instalada. O Python padrão é <pasta>/venv/bin/python.
4. Clique em Save e depois em Check. O app executa um teste (wgp.py --dry-run).
5. Os pesos dos modelos baixam automaticamente no primeiro uso; o progresso aparece na barra.
6. Uso remoto (opcional, para Mac): rode o servidor MCP em uma máquina com GPU e informe a URL no mesmo painel. O comando é python wgp.py --mcp --mcp-api-version 1 --mcp-transport streamable-http --mcp-host 0.0.0.0 --mcp-port 7866.
7. A porta do Gradio (7860) não é uma API e não pode ser usada nesse painel.

```
python wgp.py --mcp --mcp-api-version 1 --mcp-transport streamable-http --mcp-host 0.0.0.0 --mcp-port 7866
```

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI/blob/main/README.md>

## Verificar sd.cpp no Mac

Se você quer confirmar que o sd.cpp está instalado corretamente sem passar pela interface, pode rodar o binário diretamente. Este é o mesmo binário que o app usa.

- Os caminhos padrão de dados do app são: macOS ~/Library/Application Support/open-generative-ai/local-ai; Windows %APPDATA%\open-generative-ai\local-ai; Linux ~/.config/open-generative-ai/local-ai.
- Para guardar pesos em outro disco, defina OPEN_GENERATIVE_AI_LOCAL_AI_DIR antes de abrir o app.
- Um teste rápido é gerar uma imagem 512x512 com 12 passos usando Dreamshaper 8.

```
APP_DATA="${OPEN_GENERATIVE_AI_LOCAL_AI_DIR:-$HOME/Library/Application Support/open-generative-ai/local-ai}"
ls "$APP_DATA/bin"
ls "$APP_DATA/models"
```

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI/blob/main/README.md>

## Teste rápido de sd.cpp

Rode os comandos abaixo para baixar um modelo SD 1.5 e gerar uma imagem de teste.

- [ ] Baixe o modelo Dreamshaper 8 (~2 GB).
- [ ] Rode a inferência com 12 passos em 512x512.
- [ ] Uma execução saudável no Apple Silicon imprime total params memory size = 1969.78MB (VRAM 1969.78MB, RAM 0.00MB) (Metal-backed) e gera um PNG coerente.
- [ ] Se VRAM for 0.00MB, o dylib está em CPU. Verifique com otool e reinstale o motor em Settings, Local Models.

```
curl -L --fail --progress-bar \
  -o "$APP_DATA/models/DreamShaper_8_pruned.safetensors" \
  "https://huggingface.co/Lykon/DreamShaper/resolve/main/DreamShaper_8_pruned.safetensors"
DYLD_LIBRARY_PATH="$APP_DATA/bin" "$APP_DATA/bin/sd-cli" \
  -m "$APP_DATA/models/DreamShaper_8_pruned.safetensors" \
  -p "a serene mountain lake at sunrise, oil painting" \
  -o /tmp/sd15-test.png \
  --steps 12 -H 512 -W 512 --cfg-scale 7.5 --seed 42 \
  --sampling-method euler_a
```

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI/blob/main/README.md>

## O que conferir

Antes de confiar em qualquer instalação ou número, confira os pontos abaixo.

- Confira sua máquina antes de baixar: imagem roda localmente em Mac com Apple Silicon; vídeo local exige GPU NVIDIA ou AMD.
- Os preços das plataformas pagas são faixas aproximadas que mudam com o tempo. Confira a página de preços atual antes de citar valores.
- O comando xattr -cr remove a marca de quarentena do app. Use-o apenas no app instalado em /Applications.
- No Ubuntu 24.04+, o AppImage pode falhar por causa do AppArmor. Prefira o .deb.
- Z-Image em Mac com 8 GB de RAM pode travar o sistema. Use SD 1.5 nesse caso.
- O projeto afirma não ter filtros de conteúdo. Isso é uma afirmação do próprio projeto, não uma garantia técnica verificada por terceiros.
- A versão hospedada sempre usa APIs em nuvem e exige conta gratuita. Só a versão desktop oferece inferência local.
- Os links oficiais saem na descrição do vídeo. Use o repositório oficial e a página de releases.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## Glossário

- Código aberto: software cujo código-fonte está disponível para uso, modificação e redistribuição.
- Licença MIT: licença permissiva que permite uso comercial e modificação, mantendo o aviso de copyright.
- Self-hosted: software que roda na sua própria máquina, sem depender de servidor de terceiros.
- Notarização: verificação da Apple que permite que um app abra sem bloqueio no macOS.
- Gatekeeper: mecanismo do macOS que bloqueia apps não notarizados.
- SmartScreen: aviso do Windows para instaladores não assinados digitalmente.
- sd.cpp: motor C++ embutido no app para gerar imagens localmente.
- Wan2GP: instalação separada, baseada em Python e PyTorch, para gerar vídeo em GPU NVIDIA ou AMD.
- MCP: protocolo que permite ao app conversar com um servidor Wan2GP em outra máquina.
- VRAM: memória da placa de vídeo, usada para rodar modelos locais.
- AppImage: formato de aplicativo portátil no Linux.
- .deb: pacote de instalação para Debian e Ubuntu.

## Para onde ir depois

Depois de ler esta apostila, os próximos passos sugeridos são:

- Baixar o instalador da sua plataforma e testar a geração de imagens com sd.cpp.
- Se tiver GPU NVIDIA ou AMD, instalar a Wan2GP e conectar ao app.
- Conferir o repositório oficial e a página de releases para versões atualizadas.
- Explorar a versão hospedada em https://muapi.ai/open-generative-ai se não quiser instalar nada.
- Acompanhar o canal para mais resumos de IA.

Fonte: <https://github.com/Anil-matcha/Open-Generative-AI>

## Além do vídeo

- Existe uma lista de projetos relacionados, como Open Duet e Awesome Generative AI Apps.
- O README lista mais de 400 modelos em 8 categorias, além de estúdios de marketing, agentes e design.
- A arquitetura é um monorepo Next.js com pacote compartilhado packages/studio.
- A integração com a API Muapi usa envio e polling em duas etapas.
- O projeto documenta instalação com Docker e build de produção com npm run build.
- Há instruções para build do app desktop em macOS, Windows e Linux.
- O estúdio inclui Workflow Studio com templates e editor visual de pipelines.
- O projeto lista recursos como multi-image input com até 14 referências e lip sync com 9 modelos.
- Há um guia de cinema com controles de câmera, lentes, distância focal e abertura.
- O projeto tem comunidade no Discord e perfis nas redes sociais.
- A versão desktop armazena histórico e imagens enviadas em localStorage.
