# DSH Go: mude o rumo do agente por voz no meio da tarefa

_2026-12-31 · reportagem_

O DSH Go leva o DeepSeek Harness e mais oito agentes de código para o celular e para outros cinco sistemas, deixando você dirigir uma tarefa em execução por texto, ditado por voz ou chamada ao vivo. Esta apostila explica o que é um harness, como o cliente comunitário se conecta ao DSH, como o Agent Hive divide trabalho entre celular, PC com Windows, Mac e servidores Linux, e onde ficam as travas de privacidade e de custo. Você sai sabendo escolher o pacote certo por sistema, parear o computador pelo QR na rede local, entrar por SSH numa máquina sem DSH instalado e esconder os módulos que atrapalham sem apagar nada. Estão aqui os comandos exatos de instalação, as versões mínimas, os erros conhecidos de pacote e os pontos que pedem conferência antes de soltar uma rotina automática.

## O contexto: o que faz um modelo virar agente

![O harness fica entre o modelo e as ferramentas: arquivo, comando, API e resposta.](figuras/01-o-contexto-o-que-faz-um-modelo-virar-age.png)

_O harness fica entre o modelo e as ferramentas: arquivo, comando, API e resposta._

Um modelo de linguagem entrega texto. O trabalho de transformar esse texto em operação, abrir arquivo, rodar comando, consultar uma API e ler a resposta, fica com um harness: o programa que segura o diálogo com o provedor, chama as ferramentas e devolve o resultado para a conversa. O DeepSeek Harness, o DSH, é o harness aberto publicado pela DeepSeek no GitHub, organizado em torno da ideia de que tudo é plugin e construído sobre o Cordis, cuja arquitetura está descrita no artigo que o repositório linka.

O projeto está em prévia para desenvolvedores e o repositório avisa, em caixa alta, que virão mudanças que quebram compatibilidade. A instalação precisa acompanhar essa fase: quem vai usar em rotina fixa congela a versão em que测试, e o mesmo repositório manda ler o aviso de segurança, o SAFETY.md, antes de rodar. O código sai sob licença MIT, com documentação em deepseek-harness.github.io/deepseek-harness.

Rodar o DSH no computador pede o Node.js instalado. Depois é um comando só, e a interface web sobe em http://127.0.0.1:3080 por padrão, abrindo o navegador no lançamento local. Quando o comando roda por SSH, a saída mostra apenas a URL do host, porque o endereço do túnel pertence ao cliente SSH ou ao editor; --no-open serve o painel sem abrir navegador.

```
npx @deepseek-ai/dsh web
```

Fonte: <https://github.com/deepseek-ai/deepseek-harness>

## DSH Go: o cliente comunitário que cabe no bolso

O DSH Go é o cliente que a comunidade construiu sobre o DSH e sobre outros agentes de código, distribuído para 6 sistemas: Android, iOS, HarmonyOS, Windows, macOS e Linux. A proposta é tirar a conversa com o agente do terminal e colocar no telefone, mantendo a opção de continuar comandando a máquina de trabalho de longe. O aplicativo é gratuito e de código aberto, e a DeepSeek não tem vínculo nem endosso com ele.

Cada requisição de modelo vai direto para o provedor que você configurou e segue o preço daquele provedor, então o custo do uso aparece na sua conta de API, e não no app. As builds chegam em formatos diferentes por sistema: APK arm64 no Android, IPA sem assinatura no iOS, HAP sem assinatura no HarmonyOS, instalador e zip x64 no Windows, dmg no macOS para Apple silicon e Intel, AppImage e tar.gz x64 no Linux.

Na licença, o núcleo vem em AGPL-3.0, enquanto sdk/ e examples/ vêm em MIT. Nome, logotipo e os mascotes Deepy e garota-baleia ficam fora da AGPL-3.0, e quem publica build modificada precisa usar nome e arte próprios, conforme o ASSETS.md. Garpar o código para estudar ou hospedar para uso próprio é bem-vindo; antes de lançar um produto derivado, o projeto pede aviso pelos Issues e link de volta para o repositório.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## O chat nativo: mudar o rumo da tarefa sem parar a execução

![Sem o chat nativo o trabalho vira fila; com ele o recado entra na execução em curso.](figuras/03-o-chat-nativo-mudar-o-rumo-da-tarefa-sem.png)

_Sem o chat nativo o trabalho vira fila; com ele o recado entra na execução em curso._

Um agente leva minutos ou horas para varrer um repositório, organizar arquivos ou montar um relatório. Se a conversa só aceita mensagem nova quando a resposta termina, o trabalho vira fila de uma coisa por vez, e você perde o poder de corrigir o meio do caminho. O chat nativo do DSH Go resolve isso: você direciona a tarefa ou empilha mensagens na fila enquanto o agente ainda trabalha, e o recado entra na mesma execução.

A entrada pode ser texto, ditado por voz ou chamada de voz ao vivo, sem abrir sessão nova. Na mesma conversa dá para saltar da interface nativa para a interface web oficial, o que ajuda quando o resultado pede tela maior, já que o app renderiza cards interativos e mini-apps em HTML em vez de devolver só bloco de texto.

Imagine que você pede uma análise e, no meio do processamento, lembra que falta um recorte. Em vez de cancelar e recomeçar, você dita o recorte e pode colocá-lo na fila enquanto o agente trabalha.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Um app, vários agentes e várias máquinas

O DSH Go abre o próprio DSH e, na mesma interface, troca para Claude Code, Codex, Antigravity, Gemini CLI, OpenCode, Qwen Code, Goose e Pi, além de agentes ACP customizados. Agentes diferentes se saem melhor em tipos diferentes de tarefa, e o ganho de reuni-los num app só é não precisar de oito clientes abertos para comparar a mesma saída.

Os agentes ACP entram pelo Agent Client Protocol, o padrão comum de conexão documentado no pacote packages/acp do DeepSeek Harness. Separar o protocolo do agente deixa o cliente livre: enquanto o agente fala ACP, qualquer cliente que entenda o padrão consegue pilotá-lo, e isso vale também para agentes que você escrever.

No Model Channels você registra a chave de API uma vez e ela fica compartilhada entre os agentes compatíveis, o que reduz credencial espalhada e facilita auditar qual chave está em uso. A conexão remota amplia o alcance: por SSH o app alcança máquinas que nem têm o DSH instalado, o desktop expõe um gateway criptografado na rede local e o DSHarness Remote aparece como alternativa listada no repositório. Assim o celular pode ser o lugar da conversa ou apenas o controle remoto da máquina que executa.

Fonte: <https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/acp>

## Agent Hive: uma colmeia sem chefe fixo

Quando o trabalho se espalha por mais de uma máquina, o Agent Hive coloca os agentes do celular, do PC com Windows, do Mac e dos servidores Linux num mesmo mapa em forma de colmeia. Não há chefe fixo: cada agente conversa em pé de igualdade com os demais, sem um orquestrador central que manda nos outros. Na prática, isso quer dizer que os agentes do celular e dos computadores aparecem em um mesmo mapa e conversam entre si em pé de igualdade.

Ao abrir uma sala, você escolhe o modo. Em Split work, a tarefa é dividida num quadro compartilhado e cada agente pega um pedaço; em Think independently, cada agente raciocina de forma independente. As permissões são definidas por assento, então você limita o que cada poltrona pode fazer, em vez de conceder um direito único a todos os agentes do mapa.

Na base da colmeia fica a fila única de comandos que esperam a sua decisão. Comandos que aguardam sua decisão se reúnem ali, e você resolve de um lugar só, o que é mais seguro do que aprovar cada agente numa janela diferente, distraído, no meio de outra tarefa.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Plugins, MCP e conectores de trabalho

O app traz um Plugin Market embutido e gestão nativa de servidores MCP, com importação de configuração a partir do Codex e do Claude Code. MCP é o protocolo que expõe ferramentas externas ao agente, e a importação evita reescrever à mão o que você já tinha ajustado no desktop.

Entre os conectores prontos estão Feishu, WeCom, DingTalk, Notion e Linear. Isso significa que o agente pode ler o documento de requisito em uma ferramenta e registrar o andamento em outra, sem transporte manual de texto, que é onde cópia e erro costumam entrar.

O lado do harness sustenta essa lógica: a página oficial da prévia descreve plugins que se instalam ou se criam pela própria conversa, no modo Creator, e lista, ao lado de terminal, loop de agente e subagentes, módulos marcados como experimentais, entre eles revisão automática de aprovações, tarefas agendadas e times de agentes. Um módulo experimental entrega a função, e o rótulo pede teste antes de entrar na rotina crítica.

## Controle do celular, privacidade e a conta do provedor

O controle do aparelho pelo agente é opcional e usa os recursos de acessibilidade ou automação de cada sistema: Accessibility ou Shizuku no Android, CoreDevice ou XCTest no iOS, ações de sistema no HarmonyOS. Senhas e pagamentos continuam bloqueados por padrão, o que mantém longe do agente justamente os dois movimentos com dano direto na sua conta.

O tráfego dos modelos vai só para o provedor que você configurou, sem intermediário no caminho. As estatísticas anônimas agregadas podem ser desligadas a qualquer momento em Settings › Privacy and sharing, o mesmo caminho de configurações de privacidade e compartilhamento, e no HarmonyOS elas ficam sempre desligadas. O projeto declara que essas estatísticas não incluem instruções, conversas, chaves ou arquivos.

Compartilhar resultado tem caminho próprio: cartões de compartilhamento e replays web criptografados de ponta a ponta, com visualização antes do envio. Na despesa, o aplicativo não cobra nada, e as requisições ao modelo seguem os preços do provedor configurado, motivo pelo qual conferir provedor e chave antes de iniciar é parte do trabalho, não formalidade.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Companion Room, Porch, Whale Island e o Simple mode

Além do trabalho, o app carrega uma camada de companhia. A Companion Room é uma tela cheia em Live2D, animação que reage ao que acontece, e a memória dela fica no seu telefone. Você conversa por ali ou pede que ela abra uma sala do Hive no computador e avise quando terminar, o que transforma o celular em ponto de partida de um serviço que roda em outra máquina.

No Porch você visita os companheiros de outras pessoas e troca cartões-postais, e o Whale Island é um diorama 3D que você reivindica. O Tavern é compatível com o SillyTavern, formato de conversa com personagens. Na aparência há seis cores de destaque, tinta de papel de parede, quatro ícones de app e três estilos de ícone, e a interface nativa vem em inglês, chinês simplificado, japonês, russo, coreano e espanhol.

Se algum módulo atrapalha, o Simple mode resolve sem perda: em Settings › Interface › Simple mode você esconde Companion Room, Tavern, bichinhos, Whale Island e a comunidade, sem apagar nada. A tela volta a ser só trabalho, e a reabertura dos módulos é a mesma operação ao contrário, o que torna seguro experimentar o app completo e depois enxugar.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Os números

Os números abaixo ajudam a dimensionar o projeto, e cada um responde a uma pergunta diferente: quanto trabalho foi publicado, quanta atenção existe, o que está embutido no pacote e até onde vai o suporte. Nenhum deles mede qualidade de resposta do modelo nem economia de tokens.

- 5.137 commits no histórico do branch main: volume de trabalho publicado no repositório, que não informa quantas pessoas escrevem esse código nem qual a taxa de defeito das builds.
- Estrela não é instalação funcionando, e fork não é uso em produção.
- 6 sistemas suportados, Android, iOS, HarmonyOS, Windows, macOS e Linux, num único cliente: cada sistema tem pacote, versão mínima e requisitos próprios, então o suporte não é uniforme entre eles.
- DSH 0.3.0-rc.2 é a versão embutida localmente no Android (Ubuntu), no iOS (NodeMobile e Alpine Linux opcional) e no HarmonyOS (Node e Linux opcional). O sufixo rc diz que o empacotamento ainda pode mudar; o número não descreve desempenho.
- Node 22 acompanha os pacotes de Windows, macOS e Linux desktop, o que dispensa instalar Node à mão no computador. Nos celulares o runtime é outro, e essa folga não se aplica.
- Linhas mínimas por sistema: Android 8.0+ com arm64-v8a, iOS 15.0+, HarmonyOS 7.0 / API 26+ e macOS 13+, com Windows e Linux na arquitetura x64. Um Android só de 32 bits em armeabi-v7a não instala o APK.
- Zero é o preço do aplicativo, gratuito e aberto. A cobrança que existe vem do provedor de modelo, no plano configurado em Model Channels.
- 6 idiomas de interface nativa, inglês, chinês simplificado, japonês, russo, coreano e espanhol.
- 32 repositórios públicos na conta que publica o DSH Go: tamanho do portfólio de projetos ali, sem informação sobre quantas pessoas há na equipe.
- Flutter 3.47.7 é a base declarada para gerar os pacotes .dmg do desktop macOS, um por arquitetura de chip.
- 1º lugar no ranking diário de todas as linguagens do Trendshift em 30 de outubro de 2026, selo exibido no README: visibilidade naquele dia, não medida de adoção estável.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Como funciona na prática

Imagine que você precisa organizar os arquivos de um projeto e montar um relatório com o resultado. No Windows x64 você abriu o DSH Go a partir do zip descompactado, o Node 22 já estava lá, e a janela mostrou o QR de pareamento na rede local; do celular, você escaneou o código e o celular foi pareado ao computador pela rede local.

A tarefa começa no computador. Você sai de casa, abre o app no telefone e encontra a execução em andamento: o caixa de mensagem aceita recado enquanto o agente trabalha. Você dita que o relatório precisa de um resumo por pasta e coloca mais duas mensagens na fila, que entram conforme os passos liberam, sem cancelar nada.

Na volta, você alterna da interface nativa para a interface web oficial na mesma sessão para ler os cards interativos com tela maior, aprova pela fila comum os comandos que pediam decisão sua e, se o trabalho se espalhou pelo Mac e pelo servidor Linux, acompanha o andamento no mapa do Agent Hive, onde cada assento tem permissões próprias.

O teste que mostra se o fluxo serve para você: mande um ajuste por voz durante uma tarefa longa e veja se ele entra no rumo do trabalho. O app permite enviar ou enfileirar mensagens durante uma execução, mas o resultado do teste não identifica, por si só, a causa de uma falha.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Linha do tempo e versões em jogo

Poucas datas cercam esse projeto, e as que existem dizem mais sobre fase do que sobre calendário de lançamento. O ponto útil é saber qual versão está embutida no pacote que você baixa, porque é ela que define o comportamento da execução.

- 30 de outubro de 2026: o README exibe o selo de 1º lugar no ranking diário de todas as linguagens do Trendshift.
- 2026: a citação sugerida pelo repositório oficial do DeepSeek Harness registra o projeto como de 2026, e a página da empresa descreve a prévia pública mundial, aberta e com plugins composáveis.
- Fase atual do DSH: Developer preview, com aviso de mudanças que quebram compatibilidade, o que aconselha congelar a versão em rotinas que você depende.
- Versão embutida hoje no mobile: DSH 0.3.0-rc.2, empacotado localmente no Android, no iOS e no HarmonyOS.
- Release congelada no caminho Nix: o flake embrulha a release Linux v2.3.0 do app, e edições feitas no seu clone não entram naquele binário.
- Compatibilidades em vigor: Android 8.0+, iOS 15.0+, HarmonyOS 7.0 / API 26+, macOS 13+, Windows x64 e Linux x64, com Node 22 nos pacotes de desktop.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Instalar no computador

O nome do arquivo muda conforme o sistema e a arquitetura, então confira o pacote antes de baixar. O bloco abaixo reúne as linhas do Linux x64 e do caminho Nix; cada linha vale para um pacote diferente, e você roda apenas a que corresponde ao arquivo que baixou.

1. Windows x64: Baixe dsh-go-windows-x64-*.zip na aba Releases do repositório, descompacte e abra. Resultado esperado: a janela do app sobe sem você instalar Node, porque o pacote traz o Node 22 e o runtime do VC++, e mostra o QR de pareamento na rede local.
2. MacOS 13+: baixe dsh-go-macos-arm64-*.dmg para Apple silicon ou dsh-go-macos-x64-*.dmg para Intel e arraste o DSH Go para Applications. O build não é notarizado pela Apple: quando a primeira abertura for bloqueada, escolha abrir mesmo assim em Ajustes do Sistema, Privacidade e Segurança. O pacote traz Node 22 e npm e se atualiza pelo próprio app.
3. Linux x64 com pacote de arquivo único: dê permissão de execução ao dsh-go-linux-x64-*.AppImage e abra. O AppImage já carrega Node 22 e as bibliotecas de bandeja e de segredos, e dispensa o libfuse2.
4. Linux x64 com arquivo compactado: descompacte dsh-go-linux-x64-*.tar.gz e execute ./dsh_go dentro do conteúdo, com ./install-linux.sh opcional para ganhar lançador e ícone no menu.
5. NixOS ou Nix em x86_64 Linux, com flakes ativados: rode nix run .#dsh-go na raiz do repositório para subir o aplicativo, ou nix profile add .#dsh-go para instalar lançador e entrada de menu.
6. Primeira abertura: Escolha entre This phone, Remote host ou Tavern only. No modo remoto entram SSH e o gateway da rede local, e as opções remota e só-Tavern pulam o runtime local.
7. Pareamento: Escaneie do celular o QR exibido na janela do computador para parear pela rede local.
8. Antes de iniciar, confira provedor e chave de API em Model Channels, porque a cobrança segue o preço do provedor configurado.

```
chmod +x dsh-go-linux-x64-*.AppImage
./dsh_go
./install-linux.sh
nix run .#dsh-go
nix profile add .#dsh-go
```

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Instalar no celular

No telefone, o caminho depende do sistema, e dois deles entregam pacote sem assinatura: a instalação nesses casos é por sua conta. As linhas do bloco abaixo são o build do Android a partir do fonte, que roda em Linux x86_64, caminho indicado quando o APK publicado não serve para o seu aparelho; os pré-requisitos estão no CONTRIBUTING.en.md.

1. Android 8.0+: Instale o APK arm64 baixado da aba Releases ou da página de download em go.chimneys.ai, que mantém atualizações dentro do app. Resultado esperado: o DSH pode rodar localmente no celular Android.
2. Antes de baixar, confirme que o aparelho tem suporte a arm64-v8a. Um Android 32 bits-only em armeabi-v7a não instala o pacote.
3. Se o instalador devolver PackageInfo is null, verifique Android 8.0 ou mais novo e o suporte a arm64-v8a, compare o tamanho do arquivo com o APK publicado e baixe de novo se estiver incompleto. Persistindo a falha, mantenha a instalação anterior para preservar os dados locais e reporte modelo do aparelho, versão do sistema, nome do APK e print do erro.
4. IOS 15.0+: baixe *-ios-unsigned.ipa na aba Releases e assine por conta própria, ou compile do fonte seguindo o README em app/ios/README.md.
5. HarmonyOS 7.0 / API 26+: baixe *-ohos-unsigned.hap e faça sideload, com o guia de primeiro aparelho em docs/design/harmonyos/first-device.md e os passos em app/ohos/README.md.
6. Na primeira abertura, escolha This phone quando a tarefa rodar no aparelho, ou Remote host quando o computador executar; no remoto, entre por SSH ou pelo gateway da rede local, mesmo que a outra máquina não tenha DSH instalado. Resultado esperado: a interface oferece entrada por voz e chamadas de voz ao vivo.

```
git clone https://github.com/ccch1mneyyy/dsh-go.git && cd dsh-go
bash tooling/setup-toolchain.sh && source tooling/env.sh
bash runtime/build-runtime.sh arm64-v8a
bash tooling/build-apk.sh -f arm64 --no-companion
```

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Quem ganha e quem perde

Ganha quem já tem uma máquina ligada trabalhando e quer continuar dirigindo de fora: o pareamento por QR na rede local e a entrada por SSH transformam o telefone em painel de uma execução que não precisa caber na tela pequena. Quem usa mais de um agente também ganha, porque a troca entre Claude Code, Codex, Antigravity, Gemini CLI, OpenCode, Qwen Code, Goose e Pi acontece dentro do mesmo app, com a chave de API registrada uma vez no Model Channels.

Perde tempo quem esperava instalação em um toque no iPhone e no HarmonyOS: os pacotes saem sem assinatura; no iPhone, é preciso assiná-los ou compilar do código-fonte, e no HarmonyOS a orientação é baixar e instalar o HAP. No Mac, a primeira abertura exige a autorização manual em Privacidade e Segurança porque o build não é notarizado pela Apple. Um Android só de 32 bits fica de fora do APK arm64.

Fica mais exposto quem trabalha com dado sensível no aparelho, já que o controle do celular mexe em contas e arquivos reais. Aqui a conta é individual: o aplicativo é gratuito, mas a requisição vai para o seu provedor e o preço é o do plano configurado, e o projeto é fornecido como está, conforme as seções 15 a 17 da licença. Para quem depende de suporte contratual, o caminho aberto é a comunidade, com Issues para bugs e sugestões, fórum e os READMEs em seis idiomas, enquanto pull requests externos estão fechados no momento.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## O que você precisa conferir antes de confiar

Duas camadas de risco se somam aqui: a do harness em desenvolvimento e a do agente solto em dados reais. A primeira é questão de versão; a segunda é questão de guarda-corpo.

- O DSH está em prévia para desenvolvedores, com aviso de mudanças que quebram compatibilidade, e o repositório pede leitura do SAFETY.md antes de rodar. Congele a versão das suas rotinas e teste a atualização em outra máquina antes de aplicar onde o trabalho acontece.
- O DSH Go é cliente comunitário, sem vínculo e sem endosso da DeepSeek, e o projeto recebe relatos de bugs e sugestões pelos Issues e mantém um fórum comunitário.
- Baixe pacote apenas da aba Releases ou da página de download, conferindo nome do arquivo e arquitetura. No iOS e no HarmonyOS o pacote é sem assinatura, e no macOS o build não é notarizado: a procedência do binário passa a ser responsabilidade sua.
- Saída de modelo e chamada de ferramenta podem errar ou ser induzidas por páginas e arquivos não confiáveis, e comandos ou controle do celular afetam dados e contas reais. Mantenha as proteções padrão em dispositivos sensíveis, faça backup dos arquivos importantes antes de soltar uma rotina nova e confira a pré-visualização antes de compartilhar.
- As estatísticas anônimas agregadas podem ser desligadas a qualquer momento em Settings › Privacy and sharing: no HarmonyOS elas já vêm sempre desligadas, e instruções, conversas, chaves e arquivos não entram no conjunto.
- A cobrança não está no app. As requisições ao modelo vão para o provedor configurado e seguem o preço dele, então confira provedor e chave antes da primeira tarefa longa.
- O próprio projeto avisa que o motor do Flutter trata a saída do Impeller como depreciada, o que pede novo teste no aparelho depois de subir o Flutter.
- Quem publica build modificada precisa adotar nome e arte próprios, porque marca e mascotes ficam fora da AGPL-3.0, e um produto derivado pede aviso antes da publicação, com link de volta ao repositório.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## O que você pode fazer hoje

1. Escolha uma tarefa chata e demorada que você já executa, como organizar arquivos ou montar um relatório, inicie no computador e saia da frente. Resultado esperado: a execução continua andando sem a janela aberta na sua frente.
2. Mande um ajuste por voz durante essa execução, do celular. Resultado esperado: a mensagem entra na fila e aparece no rumo do trabalho, sem abrir sessão nova.
3. Registre uma chave de API no Model Channels e abra dois agentes diferentes. Se a mesma chave funcionar nos compatíveis, o compartilhamento está montado no seu ambiente.
4. Conecte por SSH uma máquina que não tem DSH instalado e rode uma tarefa a partir do telefone. Resultado esperado: a conversa remota responde sem instalação no destino.
5. Alterne da interface nativa para a interface web oficial na mesma conversa e confira se os cards interativos aparecem. É o caminho para revisar resultado longo sem apertar a tela do celular.
6. Desligue as estatísticas anônimas em Settings › Privacy and sharing e ative o Simple mode em Settings › Interface. Resultado esperado: a tela fica só com trabalho, e nenhum dado dos módulos escondidos é apagado.
7. Abra uma sala do Agent Hive com dois computadores e teste os dois modos, Split work no quadro compartilhado e Think independently. Confira as permissões por assento antes de aprovar pela fila comum, que reúne os comandos que esperam sua decisão.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Glossário

- Harness: Camada de software que liga o modelo às ferramentas, executando comandos e devolvendo o resultado à conversa.
- DSH (DeepSeek Harness): Harness aberto da DeepSeek AI, com arquitetura em que tudo é plugin, construído sobre o Cordis.
- ACP (Agent Client Protocol): Padrão de conexão entre cliente e agente, que permite pilotar agentes de fornecedores diferentes na mesma interface.
- Chave de API: Credencial que autoriza as requisições no provedor do modelo; no DSH Go ela é registrada em Model Channels e compartilhada entre os agentes compatíveis.
- MCP: Protocolo que expõe ferramentas externas ao agente, com gestão nativa no app e importação de configuração do Codex e do Claude Code.
- Agent Hive: Modo que reúne agentes de várias máquinas num mapa de colmeia, com permissões por assento e fila comum de aprovações.
- Model Channels: Tela onde a chave de API entra uma vez e passa a valer para os agentes compatíveis.
- Gateway de LAN: Ponte criptografada na rede local, exposta pelo desktop, usada para parear o celular.
- AppImage: Formato de pacote único para Linux que roda sem instalação, bastando dar permissão de execução.
- Notarização: Verificação que a Apple faz sobre um binário; sem ela, o macOS bloqueia a primeira abertura até autorização manual.
- Sideload: Instalação de pacote por fora da loja oficial, caminho indicado para o HAP no HarmonyOS.
- Self-sign: Aplicar a própria assinatura a um pacote iOS antes de instalar.
- PackageInfo is null: Mensagem de erro que pode aparecer durante a instalação de um pacote Android.
- Live2D: Técnica de animação vetorial de personagem, usada na Companion Room.
- SillyTavern: Formato de interface de conversa com personagens, compatível com o Tavern do app.
- Shizuku: Um dos mecanismos de automação no Android citados pelo app, ao lado dos serviços de acessibilidade.
- Release candidate (rc): Versão candidata, anterior ao empacotamento final e sujeita a mudanças.
- Developer preview: Estágio de projeto publicado para teste, com aviso de mudanças que quebram compatibilidade.
- AGPL-3.0: Licença do núcleo do projeto, que impõe condições de compartilhamento a quem modifica e distribui o código.
- Termux: App que oferece ambiente de terminal Linux no Android.
- Simple mode: Configuração de interface que esconde módulos extras sem apagar dados.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Para onde ir depois

- Abra a aba Releases em github.com/ccch1mneyyy/dsh-Go e compare o nome dos pacotes com a arquitetura da sua máquina antes de baixar, usando a página de download em go.chimneys.ai como alternativa ao GitHub.
- Leia o guia de usuário em docs/guide/README.md e a arquitetura em docs/architecture.md, no mesmo repositório, para entender onde cada módulo se encaixa.
- Antes de rodar o DSH, passe o olho no SAFETY.md e na documentação oficial em https://deepseek-harness.github.io/deepseek-harness/, onde a prévia também mostra tarefas prontas de trabalho comum, código e pesquisa.
- O guia de controle do celular pode ser consultado antes de ativar a automação no aparelho; etapas sensíveis, como senhas e pagamentos, ficam bloqueadas por padrão.
- Para criar ou instalar plugins, comece pelos guias de plugin e pelo SDK do projeto; no harness, a criação também acontece pela própria conversa, no modo Creator.
- Dúvidas e bugs têm caminho aberto nos Issues do repositório e no fórum em forum.chimneys.ai, com READMEs em inglês, chinês, japonês, russo, coreano e espanhol.
- O DSH-TUI, interface de terminal para o DeepSeek Harness, é o projeto companheiro indicado para quem prefere trabalhar só no teclado.
- Feche o ciclo com um teste pequeno: uma tarefa longa no desktop, um ajuste por voz do telefone e uma conexão SSH em máquina sem DSH instalado, nessa ordem.

Fonte: <https://github.com/ccch1mneyyy/dsh-Go>

## Além do vídeo

- O build do iOS em macOS com Xcode começa pelo script tooling/ios/prepare-engine.sh, com os passos seguintes no README de app/ios.
- O Windows Desktop tem seu build guiado pelo script tooling/build-desktop.ps1 e pelo documento docs/design/desktop.md.
- No macOS Desktop, o script tooling/build-desktop-macos.sh gera um arquivo .dmg por arquitetura de chip, com Flutter 3.47.7 e Xcode instalados.
- O Linux Desktop x64 pede as dependências de build de GTK3 listadas no CONTRIBUTING.en.md antes da compilação local.
- Para experimentar outro AppImage pelo Nix, o README cita nix-shell -p appimage-run e appimage-run ./dist/dsh-go-linux-x64-VERSION.AppImage, com guia de AppImage no wiki do NixOS.
- No desenvolvimento do DSH, pnpm run dev:web constrói, serve e reconstrói os bundles do cliente ao editar o código, e make help lista os alvos de Web e Desktop.
- O arquivo AGENTS.md do DeepSeek Harness traz as instruções para agentes que trabalham no próprio código do projeto.
- Repositórios de plugin ganham visibilidade ao receber o tópico dsh-plugin no GitHub.
- O projeto também lista canais de apoio em grupo de QQ 1132118290 e grupo de WeChat com código de acesso atualizado toda semana.
- As animações dos mascotes Deepy e garota-baleia têm crédito próprio no README, separado da licença do código.
