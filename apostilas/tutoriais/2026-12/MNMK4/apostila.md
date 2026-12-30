# Artefato no Claude: passou de 15 linhas, sai do chat

_2026-12-30 · tutorial_

Esta apostila ensina você a tirar o trabalho pronto da rolagem do chat e transformá-lo em artefato do Claude: uma peça separada, editável, guardada na biblioteca e exportável no formato certo. Você vai entender a régua dos quatro critérios (em que "tipicamente acima de 15 linhas" é uma extensão típica, não um gatilho automático), acender a chave Create and edit files e escolher templates sem confundi-los com modelos de IA. Também vai aprender a editar direto na peça, pedir mudanças de dentro do artefato, exportar sem publicar sem querer e publicar a saída do Claude Code numa página privada que se atualiza no mesmo endereço. Por fim, verá como conectar apps, guardar dados entre sessões, montar mini apps com Claude, usar o Explore com segurança e relatar erros sem vazar informações sensíveis.

## O que você terá no fim

Você termina este percurso sabendo transformar relatórios, apresentações, páginas, diagramas, painéis e pequenas ferramentas interativas em artefatos: objetos que abrem ao lado da conversa, continuam editáveis e ficam salvos na sua conta. Em vez de procurar o trabalho duas semanas depois rolando mensagens antigas, você abre a biblioteca, reencontra a peça, retoma o ponto exato e a exporta no formato que o destino pede.

Além do fluxo básico no navegador e no Claude Desktop, você saberá quando vale começar por um template, como preservar uma versão enquanto testa outra direção e quais formatos cada tipo de peça entrega. Se você usa o Claude Code, também entenderá o caminho paralelo: a saída da sessão publicada como uma página interativa num endereço que começa privado e recebe as novas versões no mesmo lugar.

Por último, você vai distinguir o que é recurso estável do que é beta, o que depende do plano e o que depende do proprietário da organização. Isso evita as duas frustrações mais comuns: cobrar de um botão uma abertura que ele não garante e tratar uma peça compartilhada como se suas permissões e seus dados fossem iguais para todo mundo.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Como isso funciona: a régua do conteúdo que se basta

Artefato é tudo o que o Claude produz para você e que você colocaria diante de outra pessoa: um design, uma apresentação, um documento, um painel ou uma ferramenta interativa pequena. A lógica da interface é separar conversa de entregável. No chat, o conteúdo se mistura às mensagens, vira rolagem e some de vista; na janela própria, ele continua editável e disponível depois. A Central de Ajuda informa que os artefatos estão nos planos Free, Pro, Max, Ultra, Team e Enterprise, e no Claude Code em todo plano que inclui a ferramenta.

A decisão de criar um artefato segue quatro critérios, não um corte numérico rígido. O conteúdo precisa ser significativo e autocontido, tipicamente acima de 15 linhas; algo que você provavelmente vai querer editar, iterar ou reutilizar fora da conversa; compreensível sozinho, sem depender de contexto extra do histórico; e do tipo que você provavelmente vai consultar ou usar mais tarde. As 15 linhas descrevem uma extensão típica dentro dessa lista: um texto curto e autocontido não passa a ser regra, e um texto longo não é obrigado a abrir janela só por tamanho.

Você pode pedir explicitamente um artefato em qualquer conversa, e isso ajuda quando o conteúdo está no limite dos critérios, sem transformar o pedido num teste de limiar exato. As peças podem ser documentos, trechos de código, sites de página única, imagens, diagramas e fluxogramas, painéis e ferramentas interativas pequenas. No Claude Code, o candidato a artefato é outro: um resultado que ganha com visualização e interação, como um painel da sessão ou um passo a passo de uma pull request, e não uma contagem de linhas.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## A chave Create and edit files e o papel da organização

Para criar ou editar artefatos dentro do chat, o Claude precisa da capacidade descrita em inglês como Cloud code execution and file creation, chamada Create and edit files no layout novo de configurações. Em Free, Pro, Max e Ultra, cada pessoa ajusta no próprio menu, em Settings > Capabilities. Em Team e Enterprise, o caminho é Organization settings > Capabilities, e o proprietário da organização controla essa liberação para o time.

Há três esclarecimentos que evitam diagnóstico errado. Primeiro, sem essa chave o chat não cria nem edita artefatos ali dentro, mas você ainda pode ligar os artefatos e mover e abrir projetos vindos da versão independente do Claude Design. Segundo, com a chave ligada o pedido costuma abrir a janela ao lado, mas a chave sozinha não garante esse comportamento para toda solicitação. Terceiro, ligar ou desligar artefatos e templates na organização é outra camada: em Team e Enterprise, o proprietário faz isso em Organization settings > Artifacts, separado das Capabilities.

Em contas de empresa, a retenção também pode ser administrada: o responsável pode definir por quanto tempo esse conteúdo fica guardado. Por isso, antes de concluir que "o artefato quebrou", confira quatro coisas diferentes: a chave de criação e edição de arquivos, a disponibilidade dos artefatos na organização, o plano que você usa e se o recurso específico está em beta ou em distribuição gradual para a sua conta.

```
Settings > Capabilities
Organization settings > Capabilities
Organization settings > Artifacts
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Antes de começar

Para todo o percurso de conversa, basta uma conta do Claude aberta no navegador ou no Claude Desktop, com os recursos previstos no seu plano. O Claude Code não é pré-requisito dessa parte: ele entra apenas no bloco do terminal. Separe também o que depende de você do que depende da organização: em contas corporativas, a política pode bloquear recursos mesmo com tudo certo na sua tela.

Tenha em mãos um texto longo e autocontido, como um relatório, porque é o jeito mais direto de observar a régua funcionando. Se quiser usar o bloco do terminal, o Claude Code é a ferramenta de código agêntica da Anthropic que vive no terminal, entende o código do projeto e executa tarefas por comandos em linguagem natural, podendo ser usada no terminal, no IDE ou marcando @claude no GitHub. O repositório oficial exibe o selo Node.js 18+ e marca a instalação via npm como depreciada, recomendando os métodos atuais.

No terminal, o bloco de publicação pressupõe sessão autenticada com a conta do claude.ai, linha de comando compatível e organização permitindo os artefatos. Faça o login antes de testar e guarde o endereço do repositório oficial para consultar opções atuais: github.com/anthropics/claude-code.

```
/login
```

Fonte: <https://github.com/anthropics/claude-code>

## Instalação do Claude Code para o bloco do terminal

O repositório oficial recomenda instalações diferentes por sistema. Na ordem do bloco abaixo: a primeira linha é o método recomendado para MacOS/Linux; a segunda usa Homebrew no MacOS/Linux; a terceira é o método recomendado no Windows em PowerShell; a quarta usa WinGet no Windows; e a quinta é o caminho por npm, que continua listado, porém depreciado. São alternativas, não etapas para executar em sequência: escolha apenas a linha correspondente ao seu sistema.

Depois de instalar, o uso começa entrando no diretório do projeto e rodando claude. As opções de instalação, remoção e solução de problemas estão na documentação de configuração (https://code.claude.com/docs/en/setup), e a visão geral oficial está em https://code.claude.com/docs/en/overview. Se o objetivo for apenas trabalhar com artefatos em conversa, pule esta instalação sem perda.

```
curl -fsSL https://claude.ai/install.sh | bash
brew install --cask claude-code
irm https://claude.ai/install.ps1 | iex
winget install Anthropic.ClaudeCode
npm install -g @anthropic-ai/claude-code
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo do primeiro entregável

1. Passo 1, Na web ou no Claude Desktop, abra Settings > Capabilities (ou Organization settings > Capabilities em Team e Enterprise) e ligue Create and edit files. Resultado esperado: a chave aparece ligada, liberando criar e editar artefatos no chat.
2. Passo 2, Na conversa, descreva o entregável e peça explicitamente um artefato, com conteúdo autocontido e útil fora do chat. Resultado esperado: quando o conteúdo atende aos quatro critérios e o ambiente está liberado, a peça abre numa janela ao lado da conversa.
3. Passo 3, Abra claude.ai/artifacts e, se a página tiver abas, selecione Artifacts; em Free, Pro, Max e Ultra ela pode se chamar Your library. Resultado esperado: a lista mostra o artefato criado, com opções de abrir, organizar e iniciar um novo por template.
4. Passo 4, Na aba Artifacts, clique em New no canto superior direito, ou, onde o seletor estiver disponível, escolha Output na caixa de mensagem e o template desejado. Resultado esperado: o pedido já nasce ancorado no tipo de entregável, e a barra de ferramentas corresponde àquele formato.
5. Passo 5, Para ajustar um trecho de documento ou texto em Markdown, selecione o trecho, clique em Edit with Claude e escreva a mudança. Resultado esperado: a alteração é feita onde você marcou, sem precisar descrever qual seção é qual; confira o texto antes de seguir.
6. Passo 6, Para testar uma direção diferente sem arriscar a versão boa, envie uma mensagem nova pedindo um artefato novo. Resultado esperado: as duas peças continuam disponíveis para comparação, sem depender de reverter a conversa.
7. Passo 7, Clique em Share e depois Export, ou abra Artifact options (os três pontos ao lado do nome) e escolha Export. Resultado esperado: o arquivo é baixado ou enviado ao serviço de destino no formato escolhido, e o artefato continua privado para você.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Templates são pontos de partida, não modelos de IA

Template aqui significa o ponto de partida de uma peça para compartilhar: a estrutura de slides, o ritmo de um documento ou o sistema de design. Não tem relação com escolher o modelo de linguagem que responde. Ao selecionar Output na caixa de mensagem, você escolhe o tipo do entregável antes da primeira resposta. Se a tela abrir na sua coleção em vez dos templates, escolha um item ali ou use New; no layout novo das conversas, há também o botão Create abaixo de New chat.

Os cinco templates previstos em todos os planos são Docs, Slides, Design, Sheets e Whiteboards, mas Sheets e Whiteboards estão em distribuição gradual e podem ainda não aparecer na sua conta. Docs são documentos vivos, escritos com o Claude e a equipe em tempo real, a escrita conjunta depende de acesso e permissão de edição, não de compartilhamento automático. Slides são apresentações montadas a partir das suas notas, relatórios ou do trabalho no chat, com edição direta de qualquer slide e apresentação sem sair do Claude. Design cobre visuais, mockups, protótipos, one-pagers e landing pages com o seu sistema de design; Sheets traz planilhas com fórmulas entre abas editadas por você e pelo Claude nas mesmas células; Whiteboards é um quadro compartilhado para pensar ideias com o time.

Os demais têm recorte de plano: Data aparece em Pro, Max, Ultra, Team e Enterprise e gera dashboards, histórias de dados e outros formatos a partir de plataformas de dados ou apps conectados, como Salesforce, com o Claude escrevendo as consultas e cada gráfico mostrando sua query e quando foi atualizado pela última vez; Motion fica restrito a Team e Enterprise para explicadores animados, gráficos e passo a passos exportáveis; 3D Builds está em beta em Pro, Max e Ultra e cria modelos 3D de objetos físicos que você altera, testa e exporta para impressão 3D. Em Team, todos os templates vêm ligados por padrão. Na maioria das organizações Enterprise, Docs, Slides, Design e Data já são padrão, e Sheets, Whiteboards e Motion passam a ser padrão em 6 de janeiro de 2027, salvo se um proprietário já tiver salvo outra configuração; organizações com configurações regulamentadas podem ter restrições.

```
Output
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Edite direto, pelo Claude ou de dentro do artefato

Há dois caminhos complementares: Falar com o Claude descrevendo a alteração ou trabalhar direto na peça. A edição direta vale nos artefatos nascidos de template, digitar no documento, mexer num slide, arrastar elementos no canvas de design, e atualiza ao vivo. Para cirurgia de texto, marcar o trecho e usar Edit with Claude evita descrever a localização. No Claude Slides, o desfazer também está presente e a mudança feita no texto pelo teclado é mantida.

Quando o Claude escreve conteúdo distribuído em vários arquivos Markdown, como uma skill ou um plugin, você pode deixar pedidos de correção em arquivos diferentes antes de enviar. Cada pedido entra na sua próxima mensagem, a lista de arquivos mostra quantos estão esperando em cada um, e, ao enviar, o Claude tenta aplicar o lote inteiro de uma vez. Isso não equivale a editar qualquer arquivo do seu computador e não garante que cada alteração saia correta: revise tudo antes de exportar.

A beta Ask Claude from inside an artifact dispensa voltar ao chat: abra um artefato que você possa editar, selecione o ícone do Claude no canto, aponte para o trecho da página se quiser e digite o pedido. A edição vira uma versão nova salva, e Undo reverte o estado anterior. Ela está chegando a algumas contas Pro, Max e Ultra na web, no Claude Desktop e em navegadores móveis, e ainda não está nos apps de iOS e Android. Ficam de fora conversas incógnitas, artefatos públicos ou compartilhados por convite de e-mail, Docs, Sheets, Whiteboards, Motion, Data e peças que usam permissões do computador; tarefas maiores, que exigem arquivos, busca ou conectores, seguem na conversa ao lado.

Nessa beta, o Claude pode aproveitar o que foi dito no chat ao lado, e o que passar para o chat fica lá com a retenção usual. Os pedidos contam para o limite de uso do plano desde que você começa a digitar; a lista de pedidos recentes aparece só na aba do navegador onde foi feita, até fechar a aba ou por até um dia, com o botão Clear requests para limpar antes. As edições salvas permanecem no artefato, mas seus pedidos recentes não entram nas exportações de dados.

```
Edit with Claude
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Preserve direções e exporte sem publicar sem querer

Para experimentar outra direção, envie uma mensagem nova pedindo um artefato novo. Editar uma mensagem anterior pode substituí-la e tudo o que vem depois, e há casos em que as mensagens seguintes não voltam, não se trata de reescrever apenas uma frase isolada. A regra prática é "uma intenção nova, um artefato novo": você compara as duas peças abertas e decide. Dentro da beta de edição de dentro do artefato existe Undo para as edições salvas, mas isso não é um histórico navegável entre todas as versões de todos os tipos de peça.

A exportação por menu vale para artefatos de template compatíveis. Docs sai em Word, PDF, Markdown, HTML, texto puro e Google Docs. Decks saem em PowerPoint e PDF, ou seguem direto para o Google Slides como arquivos editáveis. Designs saem em .zip, PDF, PNG ou HTML independente, ou seguem direto para outra ferramenta. Animações e peças de Motion exportam como vídeo MP4 ou GIF. Nem todo formato existe para toda peça: a lista depende do template, e por isso a escolha do ponto de partida importa desde o começo.

Exportar é baixar o arquivo ou levá-lo ao serviço de destino; isso não publica nada para fora. Os artefatos começam privados para você, e antes de usar um link público confira a audiência, sobretudo com conteúdo corporativo. Nos artefatos legados, os controles ficam no topo do painel e servem para ver o código, copiar o conteúdo ou baixar a peça. No celular (iOS e Android), você pode pedir design, apresentação ou documento e ver e editar o resultado na aba Artifacts, mas mudar configurações de compartilhamento é feito na web ou no Claude Desktop.

```
Share > Export
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Publique a sessão do Claude Code como artefato

Os artefatos existem no Claude Code em todo plano que inclui a ferramenta, mas publicar a saída da sessão tem condições próprias em https://code.claude.com/docs/en/artifacts. Exige plano Pro, Max, Ultra, Team ou Enterprise, sessão autenticada com conta do claude.ai, provedor Anthropic e superfície compatível: linha de comando, VS Code, nuvem ou programa de desktop a partir da versão 1.13576.0. Sessões que usam chave de API, gateway ou credencial de nuvem ficam fora, assim como organizações com chaves gerenciadas pelo cliente (CMEK), configurações de saúde regulamentada (HIPAA) ou política que desligue o recurso; uso por automação sem interface (headless) e por SDK vem desligado por padrão.

O ponto de partida é entrar no diretório do projeto, rodar claude e pedir explicitamente um artefato; para Claude Design, existe o atalho /design. Exemplos de peça: um passo a passo de pull request com diffs anotados, um painel construído com dados da sessão ou uma linha do tempo de investigação que se preenche enquanto o Claude trabalha. O Claude publica numa página interativa viva, com URL inicialmente privada, e envia as novas versões para o mesmo endereço conforme a sessão avança ou você pede. Publicar não é tornar público: compartilhar continua sendo uma decisão separada.

Na entrega, o terminal mostra um link para abrir a peça no navegador, e no desktop o documento aparece no painel lateral. Para reencontrar o que foi publicado na sessão e trazer de volta ao contexto, há lista própria, acessível por /artifacts ou por claude.ai/code/artifacts. Quando a publicação não está disponível, o Claude pode devolver um arquivo HTML local ou dizer que não pode publicar, isso não é falha da régua de 15 linhas. Trate os pedidos de confirmação de publicação, edição de arquivos, conectores e visibilidade com o mesmo cuidado de qualquer permissão, sem ativar nada a mais.

```
claude
/design
```

Fonte: <https://code.claude.com/docs/en/artifacts>

## Conecte seus apps ao artefato

Um artefato pode ler e escrever nos apps que você já conectou ao Claude, o que permite montar peças ligadas a ferramentas reais de trabalho. O recurso está em Pro, Max, Ultra, Team e Enterprise, na web e no Claude Desktop, e os widgets de tela inicial em beta nos apps móveis também podem usar conectores. A lista de apps prontos inclui Asana, Google Calendar e Slack, e entram também conectores personalizados que você configurou. O acesso depende das permissões individuais e da política da organização, não só do plano.

Na primeira vez que a peça precisa de um app, o Claude mostra quais apps e ferramentas serão usados e pede sua aprovação antes da leitura. Você pode desligar ferramentas individuais, e essa escolha continua valendo nos usos seguintes daquela peça. Se a organização exige aprovação para uma ferramenta, o pedido se repete a cada uso, salvo quando a opção Always allow é oferecida e escolhida.

A regra de identidade é decisiva: Cada pessoa conecta os próprios apps, mesmo usando um artefato compartilhado ou publicado. A exceção é o compartilhamento ao vivo (live sharing): quem compartilha aprova as consultas antecipadamente, e quem recebe vê os resultados vindos da conexão desse editor, não da própria. Proprietários podem desligar conectores e live sharing para a organização em Team e Enterprise, e, em Enterprise, o live sharing já começa desligado. Antes de exibir números de verdade, confira a audiência e o que será mostrado, e não trabalhe com dado real sem autorização.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Guarde dados entre sessões sem confundir com automação

Com armazenamento, o artefato deixa de ser só um documento e passa a funcionar como ferramenta persistente, como diários, rastreadores e ferramentas colaborativas. Está disponível em Pro, Max, Ultra, Team e Enterprise, na web e no Claude Desktop. Existem dois modos: no armazenamento pessoal, as entradas de cada pessoa ficam separadas, num diário, outros não veem o que você escreveu —, mas o proprietário ou alguém com papel de Editor pode modificar o artefato para ler o que foi salvo. No compartilhado, todos veem e trabalham sobre o mesmo conjunto, como o placar de um jogo, com escrita dependente do acesso concedido; artefatos legados pedem confirmação antes de alterar dados compartilhados.

Por padrão, um artefato novo guarda até 100 MB de dados e 25.000 documentos (registros salvos), o que vier primeiro, e não precisa ser publicado para gravar. Em legados, o limite é de 20 MB por artefato, somente texto, sem imagens, arquivos ou dados binários, e a gravação só funciona depois de publicar; desfazer a publicação de um legado apaga definitivamente todos os dados guardados. Nos widgets de tela inicial em beta, o que você digita fica no próprio telefone ou tablet, que pode enviá-lo ao Claude, a um app conectado ou a um site que você permitiu.

O upload de arquivos, como imagens, PDFs ou planilhas salvas em CSV, tem limites separados: até 20 MB por arquivo, 2 MB para imagens SVG, 5.000 arquivos e 1 GB no total por artefato, divididos entre todos que fazem upload. O proprietário e pessoas da sua organização que podem editar o artefato fazem upload; em Team e Enterprise, Contributors também podem se o proprietário ou um Editor pedir isso ao Claude e publicar a mudança. Esse upload não está disponível em organizações com configurações HIPAA-ready. Contributors só listam e apagam os próprios uploads, Editors podem apagar qualquer arquivo, qualquer pessoa da organização que abra o artefato pode abrir arquivos enviados por Contributors, e pessoas de fora da organização não podem.

Quem constrói o artefato decide qual dado vai para o armazenamento pessoal e qual vai para o compartilhado. Antes de digitar qualquer coisa sensível, confira o modo em uso e quem pode editar a peça, e não faça testes com dados confidenciais. Guarde também a diferença conceitual: armazenamento conserva entradas que foram salvas; ele não atualiza consultas sozinho nem gera o relatório da semana seguinte, tarefas de automação que pedem configuração própria.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Transforme o artefato em um mini app com Claude

![O mini app chama o Claude por dentro para gerar conteúdo, coaching e jogos.](figuras/13-transforme-o-artefato-em-um-mini-app-com.png)

_O mini app chama o Claude por dentro para gerar conteúdo, coaching e jogos._

Existe uma categoria de artefato que chama o Claude por dentro: a peça deixa de apenas mostrar conteúdo e passa a responder ao que cada usuário digita, gerando conteúdo, oferecendo coaching, rodando jogos ou ajudando a resolver problemas. Você descreve o que quer, o Claude escreve o código e o app roda na infraestrutura da Anthropic. Quem usa entra com a própria conta do Claude e interage com a própria instância, sem precisar de chave de API.

O ponto central é o rateio de consumo. Se a peça ajuda 10 ou 10.000 pessoas, compartilhar é gratuito para você: o uso conta nos limites do plano de cada pessoa, e não no seu. Em Team e Enterprise, pessoas da organização usam o que você compartilha sem custo adicional para você. "Sem custo para quem publica" não significa uso ilimitado nem dispensa conectores, armazenamento, permissões e políticas da organização.

Algumas peças pedem permissão na primeira vez que querem usar o Claude. Em Team e Enterprise, um proprietário pode desligar essa função para toda a organização na configuração AI-powered artifacts em Organization settings > Capabilities. Por arquitetura, um artefato é uma página sem servidor próprio atrás dele: se o serviço que você imagina precisa de backend, ele exige infraestrutura apropriada, não apenas um artefato.

```
Organization settings > Capabilities
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Explore a galeria e entenda os artefatos antigos

O Explore é uma página beta de artefatos públicos feitos com Claude que você pode abrir, usar e transformar na sua versão. Está na web, no Claude Desktop e em versões recentes dos apps móveis, e algumas regiões recebem só parte dele, ou nenhuma; configurações HIPAA-ready ficam de fora. Em Team e Enterprise, usuários também encontram peças compartilhadas dentro da organização se o Explore estiver ligado. Qualquer pessoa pode navegar pela coleção pública na web com ou sem login, mas sem login você não usa dados salvos, Claude, apps conectados nem funções ao vivo, e criar sua versão exige conta autenticada.

A condição de confiança vem antes do encanto: algumas peças públicas, como apps e jogos, exibem aviso porque rodam código controlado pelo criador, e não pela Anthropic. Esse conteúdo é gerado por usuários, não verificado, e a Anthropic não se responsabiliza por ele; o criador ou outros usuários podem ver o que você enviar. Trate essas peças como arquivo de remetente desconhecido, use apenas o que você confia e reporte artefatos suspeitos ou que possam violar leis e políticas.

Para os artefatos legados publicados a partir do chat em Free, Pro, Max e Ultra, o procedimento documentado de "Build on a published artifact" é separado da galeria: abra o artefato publicado, clique em Copy para copiar o código, inicie uma conversa nova, cole o código e descreva a mudança desejada, por exemplo, trocar as perguntas de um jogo de perguntas e respostas para outro tema e acrescentar um temporizador. Sua versão fica separada e nada do que você faz afeta o original.

Conta como legado o artefato criado em chat antes de 16 de setembro de 2026: ele continua abrindo, publicando e compartilhando, mas não é possível criar novos nesse formato. Não confunda com os live artifacts do Claude Cowork feitos antes de 19 de agosto de 2026, que continuam funcionando, mas não aceitam edição no lugar.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Exemplo completo: o relatório que você refaz toda semana

Imagine que você refaz toda sexta o mesmo relatório de acompanhamento. Com a chave Create and edit files ligada, você cola os dados sintéticos da semana no Claude na web e pede explicitamente um artefato de documento. Como o texto se explica sozinho e será reutilizado fora da conversa, ele atende aos quatro critérios, e a janela abre ao lado. Se preferir já começar na estrutura certa, selecione Output e escolha Docs antes de enviar o pedido.

Na revisão, você seleciona o parágrafo das conclusões, clica em Edit with Claude e pede para deixar a conclusão mais direta, corrigindo ali mesmo um número que você conferiu no painel original. Depois, para testar uma versão executiva mais curta sem perder a completa, manda uma mensagem nova pedindo outro artefato. Com as duas peças abertas, escolhe a que atende ao destino e usa Share > Export para baixar em PDF, que é o formato que a diretoria recebe. Como exportar não publica nada, você confere o arquivo baixado e só decide depois quem deve recebê-lo.

Se essa rotina acontece no Claude Code e seu ambiente atende aos requisitos de publicação, você roda claude na pasta do projeto e pede um painel da sessão como artefato. Ele abre num link de página privada; na rodada seguinte, com dados sintéticos, você pede a atualização e confere se a página mudou no mesmo endereço, antes de qualquer compartilhamento externo. Na semana seguinte, para o relatório de conversa, o caminho é pedir a atualização na conversa ou criar uma cópia nova com o mesmo desenho: o armazenamento, se existir na peça, apenas guarda as entradas salvas.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Teste de pronto

- [ ] Peça explicitamente um texto autocontido, tipicamente acima de 15 linhas, como artefato: a janela da peça abre ao lado da conversa no seu ambiente.
- [ ] Abra claude.ai/artifacts (ou Your library) e selecione a aba Artifacts se houver abas: o item criado aparece na lista e pode ser reaberto, provando que você o reencontra fora da rolagem do chat.
- [ ] Abra Share > Export (ou Artifact options > Export): o menu responde e oferece formatos compatíveis com o template, provando que a peça se comporta como objeto exportável e não como trecho solto de mensagem.
- [ ] Marque um trecho e use Edit with Claude: A alteração entra no trecho indicado, e a revisão visual confirma que o restante do texto foi preservado.
- [ ] Se o seu ambiente incluir a beta de pedir dentro do artefato, clique no ícone do Claude no canto, faça um pedido simples e use Undo: a versão salva muda e depois volta ao estado anterior.
- [ ] Se testar a publicação no Claude Code com dados sintéticos e publicação inicialmente privada: a página abre em URL privada, uma segunda rodada de atualização aparece no mesmo endereço, e você confere o conteúdo final sem compartilhar com terceiros.
- [ ] Se algo não abrir ao lado, volte a Settings > Capabilities, confirme Create and edit files ligada, verifique autorização da organização e compatibilidade do ambiente, e repita o pedido. Um caso positivo valida o caminho naquele ambiente, não transforma 15 linhas em lei universal nem cobre todos os templates e o Claude Code.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Quando algo quebra: corrija e relate sem vazar dados

Se o erro aparece dentro da peça, procure o botão Try fixing with Claude perto da mensagem de erro. Ele copia os detalhes do erro para uma mensagem nova e envia ao Claude para diagnosticar e sugerir a correção; a tentativa não tem sucesso garantido, e alguns erros exigem mais investigação. No Claude Code, você pode reportar problemas de dentro da ferramenta com /bug, ou usar /feedback como caminho de comentário.

A issue no GitHub (https://github.com/anthropics/claude-code/issues) é uma alternativa separada e pública, não o destino automático dos relatórios feitos por comando. Ao usar o Claude Code, são coletados dados de uso, como aceitação ou rejeição de trechos de código, dados da conversa associada e o comentário enviado por /bug. A política oficial informa prazos limitados de retenção para informações sensíveis, junto de salvaguardas como acesso restrito aos dados de sessão e política contra usar o feedback para treinar modelos.

A escolha de treino da sua conta é outra configuração, distinta desse feedback: no ambiente de consumidor a pessoa pode optar por participar, e o comercial não usa por padrão, salvo autorização. Como os caminhos envolvem transcrição da conversa, o hábito seguro é o mesmo em qualquer um deles: antes de enviar, revise a mensagem e retire informações sensíveis, código privado e credenciais. Para detalhes completos, as referências são https://code.claude.com/docs/en/data-usage, os Commercial Terms of Service e a Privacy Policy da Anthropic.

```
/bug
/feedback
```

Fonte: <https://github.com/anthropics/claude-code>

## Erros comuns e cuidados

- Não trate "mais de 15 linhas" como gatilho automático nem como régua de elegibilidade para publicação, armazenamento ou conectores: no chat é uma extensão típica entre quatro critérios, e no Claude Code importa o ganho de visualização e interação.
- Não espere que ligar Create and edit files garanta abertura de janela em todo pedido, nem que desligá-la impeça tudo: sem ela, o chat não cria nem edita artefato, mas projetos do Claude Design ainda podem ser movidos e abertos.
- Antes de planejar a entrega em cima de um template ou botão, verifique disponibilidade: Sheets e Whiteboards estão em distribuição gradual, 3D Builds está em beta, e pedir o Claude de dentro do artefato e o Explore são betas com recortes de conta, plataforma e região.
- Revise o lote de correções em vários arquivos Markdown antes de exportar: os pedidos entram na próxima mensagem e o Claude tenta aplicar tudo, sem garantir acerto e sem editar arquivos locais arbitrários.
- Não edite uma mensagem antiga só para "ajustar o rumo" se ainda precisa das respostas seguintes: ela e tudo depois dela podem ser substituídos sem possibilidade de recuperação, e o Undo confirmado cobre as edições salvas na beta de edição dentro da peça, não um histórico completo universal.
- Confira quem pode abrir antes de compartilhar: exportar baixa arquivo e não publica, artefatos começam privados, e em live sharing os destinatários veem resultados da conexão de quem compartilhou.
- Não interprete armazenamento pessoal como sigilo absoluto, proprietário e Editors podem alterar a peça para ler o que foi salvo, e lembre que despublicar um artefato legado apaga definitivamente os dados armazenados.
- Em mini apps que chamam o Claude, ausência de custo para quem publica não significa capacidade infinita, ausência de regras da organização ou existência de backend para serviços que dependem de servidor próprio.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Glossário

- Artefato: Peça produzida pelo Claude, documento, slides, design, código, página, painel ou ferramenta pequena, que abre separada da conversa e pode ser editada, reencontrada e compartilhada.
- Autocontido (self-contained): Conteúdo que se entende sozinho, sem precisar voltar ao histórico da conversa para fazer sentido.
- Template: Ponto de partida de um tipo de entregável, como Docs ou Slides; não é o modelo de inteligência artificial que responde.
- Output: Seletor da caixa de mensagem, onde disponível, que escolhe o template do entregável antes da primeira resposta.
- Create and edit files: Nome, no layout novo de configurações, da capacidade de execução de código na nuvem e criação de arquivos necessária para criar e editar artefatos no chat.
- Artifacts (Your library): Página centralizada onde ficam salvos os artefatos que você criou; em alguns planos ela aparece como Your library.
- Explore: Galeria beta de artefatos públicos que você pode abrir, usar e copiar para sua conta, respeitando o aviso de código não verificado.
- Legado (legacy artifact): Artefato criado em conversa antes de 16 de setembro de 2026; continua abrindo, publicando e compartilhando, mas não aceita criação nova nesse formato.
- Live artifact: Artefato vivo feito no Claude Cowork antes de 19 de agosto de 2026; continua funcionando, mas não aceita edição no lugar.
- Live sharing: Transmissão ao vivo de um artefato em que quem compartilha aprova as consultas antes e os destinatários veem resultados vindos da conexão dele.
- Armazenamento pessoal e compartilhado: Dois modos de guardar dados no artefato, separados por usuário, no primeiro; comuns a todos, no segundo.
- Conector: Integração que permite ao Claude e ao artefato ler e escrever em apps externos, como Asana, Google Calendar e Slack, ou conectores personalizados.
- CMEK e configurações HIPAA-ready: Configurações organizacionais, chaves gerenciadas pelo cliente e prontidão para dados de saúde regulamentados, que restringem publicação, uploads ou galeria.
- Undo: Comando de desfazer que reverte edições salvas na beta de pedir ao Claude dentro do artefato, e também aparece no Claude Slides.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Plano de 7 dias

- Dia 1: Abra Settings > Capabilities e confirme Create and edit files ligada; faça o teste pedindo um texto autocontido como artefato e verifique a janela ao lado.
- Dia 2: Abra claude.ai/artifacts, encontre a peça na biblioteca (ou Your library, aba Artifacts) e pratique começar uma segunda peça por New ou pelo seletor Output.
- Dia 3: Edite a peça de dois jeitos, direto no objeto e com Edit with Claude num trecho marcado, revisando o texto antes de exportar.
- Dia 4: Crie uma direção alternativa mandando mensagem nova e pedindo um artefato novo; compare as duas versões e use Share > Export no formato do seu destino.
- Dia 5: Se tiver Claude Code elegível e autenticado com /login, rode claude na pasta do projeto, peça um artefato de painel com dados sintéticos e confira a atualização na mesma URL privada; se não tiver, revise os formatos de exportação dos templates disponíveis para a sua conta.
- Dia 6: Experimente, apenas com dados de teste e sem dados confidenciais, as capacidades do seu plano, aprovação de apps conectados ou criação de um rastreador com armazenamento, conferindo o modo pessoal ou compartilhado e quem pode editar.
- Dia 7: Percorra o Explore na web observando os avisos de código do criador sem enviar dados pessoais e transforme o relatório semanal real em artefato, conferindo números, audiência e exportação.

```
/login
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Para onde ir depois

Pratique primeiro o ciclo completo num único entregável real e de baixo risco: criar ou abrir por template, editar num trecho marcado, guardar uma segunda direção em outro artefato e exportar no formato que o destinatário já usa. Esse ciclo é o que entrega ganho imediato, sem depender de beta.

Quando ele estiver firme, avance em camadas: primeiro conectores e armazenamento com dados de teste, sempre conferindo quem aprova, quem pode editar e qual modo de armazenamento está ativo; depois publicação no Claude Code, somente se plano, autenticação, provedor e superfície estiverem elegíveis; e por último mini apps com Claude, deixando claro a quem você compartilha como o consumo entra no plano de cada pessoa.

Mantenha à mão as referências oficiais para conferir mudanças de interface, disponibilidade e políticas: a página de artefatos na Central de Ajuda, o guia de administração para Team e Enterprise, a documentação de artefatos do Claude Code e a política de uso de dados do Claude Code.

Fonte: <https://code.claude.com/docs/en/data-usage>

## Além do vídeo

- Navegação completa do Claude Slides por teclado e leitor de tela: F6 (ou Ctrl+F6 no Windows) e Shift+F6 movem entre áreas do editor, Return/Enter entra no slide, grupo ou caixa de texto, Tab e Shift+Tab circulam entre objetos, Escape sai da edição mantendo a mudança e Delete ou Backspace numa miniatura apaga o slide na hora (Ctrl+Z desfaz).
- Atalhos de apresentação e inserção no Slides: setas, Page Up/Page Down ou Espaço avançam e voltam slides durante a apresentação (teclas 1 a 9 saltam para o slide correspondente, F alterna tela cheia e Escape encerra); fora da digitação, T insere caixa de texto e R, Shift+R, O, D inserem formas.
- Detalhes de acessibilidade e visão geral do Slides: a visão Canvas, que mostra todos os slides de uma vez, não oferece conteúdo para o leitor de tela, usa-se a lista de miniaturas; e nas versões 150 a 152 do Chrome e no Claude Desktop o VoiceOver não lê o texto enquanto você digita ou percorre uma caixa no slide, recomendando-se Chrome 153 ou posterior.
- Ao desligar Artifacts em Organization settings > Artifacts, ninguém da organização consegue abrir, editar, baixar ou compartilhar os artefatos da organização, inclusive o autor, e os links já compartilhados param de funcionar até religar, sem que nada seja apagado; artefatos legados e live artifacts e links de arquivos de chat ou Cowork seguem funcionando. Para mexer nessa configuração, é preciso ser Owner, Primary Owner ou ter papel customizado com permissões administrativas adequadas (Enterprise).
- O sistema de design pode ser usado em designs e apresentações: cores, fontes e componentes configurados uma vez são aproveitados pelo Claude em trabalhos novos de Design e Slides.
- Na biblioteca de planos Pro, Max e Ultra, também ficam reunidas animações interativas (beta) que o Claude mostra nos chats.
- Os plugins oficiais do Claude Code são desenvolvidos no repositório claude-plugins-official, separado do repositório principal da ferramenta.
