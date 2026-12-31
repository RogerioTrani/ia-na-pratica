# Artefato no Claude: passou de 15 linhas, sai do chat

_2026-12-30 · tutorial_

Artefatos são a parte do trabalho que o Claude entrega fora da conversa: documento, apresentação, design, painel ou ferramenta pequena, que ganha janela própria, histórico e endereço na sua biblioteca. Ao terminar de ler, você sabe acender a chave que libera criar e editar arquivos no chat, pedir explicitamente um entregável como artefato, reencontrá-lo depois, escolher template, editar direto na peça, exportar no formato que o destino exige e publicar a saída de uma sessão do Claude Code numa página que atualiza no mesmo endereço. A apostila também cobre os limites reais: o que depende de plano, o que está em beta, o que só o administrador liga ou desliga e quanto armazenamento existe de fato.

## O que você terá no fim

No fim da leitura, você consegue produzir um entregável completo dentro do Claude sem que ele se perca na rolagem do chat: um relatório, uma apresentação, uma página, um painel ou uma ferramenta interativa pequena, editável, exportável e recuperável dias depois. Isso muda a rotina de quem entrega trabalho pronto para outra pessoa, porque a peça deixa de ser texto dentro de uma conversa e passa a ser um objeto com nome, histórico e menu próprio.

Você vai saber ligar a chave que libera criar e editar arquivos, entender a régua que faz o conteúdo ganhar janela própria, começar a partir de um template, editar direto no objeto, exportar no formato que o destino pede e reencontrar tudo na sua biblioteca. Também vai saber quando o terminal entra no jogo: publicar a saída de uma sessão do Claude Code como página, com endereço inicialmente privado que se atualiza no lugar.

Além da mão na massa, você terá o mapa das condições: o que existe em Free, Pro, Max, Ultra, Team e Enterprise, o que está em beta, o que depende do administrador, quanto de armazenamento existe por peça, quem pode ler o que você digitou e o que acontece com os detalhes do erro ao usar o 'Try fixing with Claude'. Essa parte evita o erro mais caro, que é tratar como garantido um recurso condicionado a plano, permissão ou região.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Como isso funciona: a peça separada e a régua do conteúdo

![No chat o conteúdo some de vista; como peça, continua editável e disponível.](figuras/02-como-isso-funciona-a-peca-separada-e-a-r.png)

_No chat o conteúdo some de vista; como peça, continua editável e disponível._

Um artefato é aquilo que o Claude produz e que você mostraria para outra pessoa: um design, uma apresentação, um documento, um painel ou uma ferramenta interativa pequena. A peça abre numa janela ao lado da conversa, e ali você edita, volta depois e compartilha. A lógica é separar conversa de entregável: no chat, o conteúdo se mistura às mensagens, vira rolagem e some de vista; como peça, ele continua editável e disponível. Dá para pedir um artefato em qualquer conversa, inclusive no Claude Code, ou começar a partir de um template na aba Artifacts.

A decisão de abrir a janela não depende de um contador rígido de linhas. O Claude cria um artefato quando o conteúdo atende a quatro critérios: é significativo e se basta, tipicamente acima de 15 linhas; é algo que você provavelmente vai editar, refazer ou aproveitar fora da conversa; se entende sem depender do histórico da conversa; e tem uso provável depois. O número 15 aparece como extensão típica de conteúdo autocontido, não como gatilho automático. Pedir explicitamente um artefato é possível e ajuda quando o conteúdo está no limite, mas isso não é teste de limiar rígido.

A peça pode ser documento, trecho de código, página de uma página só, imagem, diagrama, painel ou ferramenta interativa pequena. No Claude Code a régua é outra: o candidato natural é o resultado que ganha com visualização e interação, não uma contagem de linhas. Os planos Free, Pro, Max, Ultra, Team e Enterprise trazem os artefatos, e no Claude Code a peça existe em todo plano que inclui a ferramenta. Atenção à diferença de comportamento: no chat a janela abre ao lado da conversa; no terminal, o resultado publicado abre numa página privada na web, e não necessariamente ao lado do chat. Publicar a sessão tem condições próprias na documentação.

- Critério 1: Conteúdo significativo e autocontido, tipicamente acima de 15 linhas.
- Critério 2: Algo que você provavelmente vai editar, refazer ou aproveitar fora da conversa.
- Critério 3: Faz sentido sozinho, sem precisar do histórico da conversa.
- Critério 4: Tem uso provável depois, algo a que você volta.
- Web e Desktop criam, editam e compartilham artefatos e permitem começar por um template; nos apps de iOS e Android você pede design, apresentação ou documento, vê e edita o resultado na aba de artefatos, e quem precisa mudar compartilhamento usa a web ou o Desktop.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Antes de começar

Para os passos de conversa, basta a conta do Claude aberta, no navegador ou no programa de computador, com o que o seu plano prevê. O Claude Code não é pré-requisito aí: ele entra apenas no bloco do terminal. Nesse bloco, a sessão precisa estar autenticada com o comando de login da conta, a linha de comando tem de ser compatível e a organização precisa permitir os artefatos. Tenha também um texto longo em mãos, porque é o jeito mais direto de ver a régua funcionando.

O repositório oficial recomenda os métodos atuais de instalação e marca o caminho por npm como depreciado. Cada linha abaixo é uma opção separada, para um sistema específico: use apenas a do seu, não rode todas em sequência.

- Conta no Claude aberta (web ou Desktop) para os passos de conversa.
- Claude Code instalado apenas para o bloco do terminal; o repositório exibe o selo Node.js 18+ antes do badge do npm.
- Sessão do Claude Code autenticada, com CLI compatível e liberação da organização para artefatos.
- Um texto autocontido longo, para testar a régua do conteúdo que se basta.

```
curl -fsSL https://claude.ai/install.sh | bash
brew install --cask claude-code
irm https://claude.ai/install.ps1 | iex
winget install Anthropic.ClaudeCode
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo: criar e editar

1. Ligue a chave Create and edit files no menu de capacidades. Resultado: a chave aparece ligada e o chat volta a criar e editar artefatos.
2. Descreva o trabalho e peça explicitamente um artefato, com conteúdo autocontido e tipicamente acima de 15 linhas. Resultado: a janela abre ao lado quando o conteúdo atende aos quatro critérios.
3. Abra claude.ai/artifacts e localize a peça. Resultado: a lista mostra o artefato criado, com opção de abrir, organizar e começar um novo por template.
4. Na aba Artifacts, escolha um template como ponto de partida: Docs, Slides e Design; Sheets e Whiteboards podem não aparecer.
5. Na caixa de mensagem, selecione Output e então o template desejado. Resultado: o pedido sai da conversa já ancorado no tipo de entregável escolhido.
6. Num documento ou texto em Markdown, selecione o trecho e clique Edit with Claude. Resultado: o Claude aplica a mudança exatamente no trecho marcado, sem você descrever a seção.
7. Abra o artefato editável, use o ícone do Claude no canto da peça e aponte para a parte da página. Resultado: o Claude faz a edição, salva uma versão nova e o desfazer devolve o estado anterior.
8. Para experimentar outra direção, mande uma mensagem nova e peça um artefato novo, em vez de editar a mensagem antiga. Resultado: as duas versões ficam disponíveis e nada do que você já tinha muda.
9. Clique Share e depois Export, ou abra os três pontos ao lado do nome e escolha Export. Resultado: sai o arquivo nos formatos previstos para aquele tipo de peça.
10. No diretório do projeto, rode claude; para design, use /design. Resultado: a saída da sessão pode virar página interativa em endereço inicialmente privado, que atualiza no mesmo lugar.
11. Peça o dado de um app já conectado ao Claude. Resultado: a lista de apps e ferramentas aparece para aprovação antes da primeira leitura.
12. Peça um diário, rastreador ou ferramenta colaborativa, escolhendo armazenamento pessoal ou compartilhado. Resultado: as entradas ficam salvas e reaparecem depois, até 100 MB e 25.000 registros por artefato, o que vier primeiro.
13. Descreva o que a peça deve fazer para que ela chame o Claude por dentro. Resultado: o artefato responde ao que cada pessoa digita, sem pedir chave de acesso.
14. Abra Explore na web ou no Desktop e navegue pela coleção pública. Resultado: a galeria abre mesmo sem login.
15. No Claude Code, use /bug para relatar problemas diretamente na sessão ou abra uma GitHub issue.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Ligar a chave e reencontrar a peça na biblioteca

![Quem acende a chave Create and edit files e onde ela vale, por grupo de planos.](figuras/05-ligar-a-chave-e-reencontrar-a-peca-na-bi.png)

_Quem acende a chave Create and edit files e onde ela vale, por grupo de planos._

Antes do primeiro pedido, o chat precisa de uma liberação no menu de capacidades. O nome dessa liberação no layout novo é Create and edit files, e ela autoriza o Claude a produzir e mexer em artefatos dentro da conversa. Em Free, Pro, Max e Ultra, cada pessoa acende no próprio menu; em Team e Enterprise, quem é dono acende em Organization settings > Capabilities. A administração de artefatos e de templates fica num menu separado da organização, nas mãos do proprietário ou de quem tem papel autorizado.

Duas consequências merecem atenção. Com a chave ligada, pedir uma peça costuma abrir a janela ao lado, mas a chave sozinha não garante isso para toda solicitação. Sem ela, o pedido continua como texto na conversa: o que para é criar e editar ali dentro, e ainda dá para ligar artefatos e abrir projetos vindos do Claude Design.

Tudo o que você cria fica salvo numa página única, que resolve o problema de achar o trabalho duas semanas depois. Dali você abre, organiza e começa uma peça nova a partir de template. Em Free, Pro, Max e Ultra, na web e no Desktop, essa página chega com outro nome, o de biblioteca pessoal. Às vezes ela vem dividida em abas, então escolha a aba dos artefatos antes de procurar, porque a primeira tela pode mostrar outras coleções. O item fica vinculado à sua conta, e em conta de empresa o responsável pode administrar por quanto tempo esse conteúdo fica guardado.

- Cada pessoa acende a chave no próprio menu em Free, Pro, Max e Ultra.
- Em Team e Enterprise o caminho é o menu de capacidades da organização, e a liberação vale para o time.
- Se a página abrir com abas, escolha a aba dos artefatos antes de procurar a peça.
- Quem trabalha no terminal tem uma lista própria das peças publicadas na sessão, que serve para reencontrar uma delas e trazê-la de volta ao contexto.

```
Settings > Capabilities
Organization settings > Capabilities
claude.ai/artifacts
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Escolher o ponto de partida: New na aba ou Output na caixa

Template aqui quer dizer ponto de partida de peça, e não o modelo de inteligência artificial que responde. Na aba de artefatos existe o botão de novo, no canto superior direito, e ele abre os pontos de partida. Cada template cai numa tela própria, onde a edição acontece direto no objeto e o Claude continua respondendo ao lado. A escolha importa por um motivo prático: cada tipo de peça traz exportações próprias, então a barra de ferramentas e os formatos de saída mudam conforme o template.

Nem sempre vale a pena sair da conversa para escolher. Quando o seletor está disponível no seu layout, a caixa onde você escreve traz o Output, e é por ele que o template entra antes da primeira resposta. O Claude já começa com as regras daquele tipo de trabalho: a estrutura de slides, o ritmo de um documento, o sistema de design. Se a tela abrir direto na sua coleção, escolha um item ali ou use o botão de novo; no layout novo das conversas existe um botão de criar abaixo de iniciar conversa, e ele chega ao mesmo lugar. O Output seleciona o tipo de entregável, não um modelo de IA, e não está presente em todo layout ou plano.

O Docs é o caso mais colaborativo: documentos vivos que você escreve com o Claude e o time em tempo real. É o mesmo artefato que você abriria pela aba, nascido dentro da tarefa que está na sua frente. Designs e apresentações podem usar um sistema de design, e assim o trabalho novo já assume suas cores, fontes e componentes.

- Docs, Slides, Design, Sheets e Whiteboards vêm em todos os planos; Sheets e Whiteboards estão em distribuição gradual, então podem ainda não aparecer para você.
- O template Data aparece em Pro, Max, Ultra, Team e Enterprise.
- Motion fica restrito a Team e Enterprise; 3D Builds segue em beta em Pro, Max e Ultra.
- Em Team, todos os templates já vêm ligados por padrão.
- Na maioria das organizações Enterprise, Sheets, Whiteboards e Motion passam a ser padrão em 6 de janeiro de 2027, a menos que o proprietário tenha salvo outra configuração.
- Organizações com exigências reguladas podem ter restrições a alguns templates.
- Cada item diz onde clicar e o que aparece: Na aba Artifacts, o botão de novo lista os pontos de partida; na caixa de mensagem, o seletor de saída aplica o template ao pedido antes da primeira resposta.

```
New
Output
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Editar pelo Claude, direto na peça ou de dentro dela

Depois de aberto, o artefato aceita dois caminhos de mudança, e os dois valem a pena. Você pode falar com o Claude e descrever a alteração, ou trabalhar direto na peça. A edição direta vale nos artefatos nascidos de template: digitar no documento, mexer num slide, arrastar elementos da tela. Num doc ou texto em Markdown, o atalho mais fino é marcar o trecho e chamar o Claude ali: a mudança acontece onde você apontou, sem precisar explicar qual seção é qual.

Quando o Claude escreve conteúdo espalhado em vários arquivos de Markdown, como uma skill ou um plugin, dá para deixar pedidos de correção em cada arquivo antes de enviar. Cada pedido entra na sua próxima mensagem, e a lista de arquivos mostra quantos estão esperando em cada um deles. Você manda a mensagem e o Claude tenta aplicar o lote inteiro de uma vez. Isso não é editar qualquer arquivo do seu computador, e nem toda alteração sai certa, então revise o resultado antes de exportar.

Existe ainda o caminho de pedir a mudança sem voltar ao chat. Dentro de uma peça editável, o canto guarda o ícone do Claude: você abre ali, aponta para a parte da página que quer mudar e escreve o pedido. A edição entra, vira uma versão nova salva na peça, e o desfazer devolve o estado anterior. A função é beta e chega a algumas contas Pro, Max e Ultra, no navegador, no programa de computador e no navegador do celular; nos apps de iOS e Android ainda não está. Fora do alcance ficam conversa anônima, artefato público, artefato compartilhado por convite de e-mail, Docs, planilha, quadro, dados e peça que use permissões do computador. Trabalhos maiores, que pedem arquivos, busca ou conectores, seguem na conversa ao lado.

Nesse modo, o que você digita conta no limite do seu plano desde o começo da digitação. Os pedidos recentes aparecem só na aba do navegador onde você os fez, até fechar a aba ou por até um dia, e existe a opção de limpar a lista antes. A resposta pode aproveitar o que foi dito na conversa ao lado, e o que passa para ela fica lá, com a retenção de dados de sempre. Para experimentar outra direção, a regra prática é direta: uma intenção nova, um artefato novo. Mande mensagem nova e peça peça nova, porque editar uma mensagem antiga pode substituir aquela mensagem e tudo o que veio depois, e há casos em que as mensagens seguintes não voltam. O desfazer existe nas edições da beta de pedir ao Claude dentro da peça e no Claude Slides, onde a mudança feita no texto do slide pelo teclado é mantida; isso não é um histórico navegável entre todas as versões de todos os tipos de peça.

```
Edit with Claude
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Exportar no formato que o destino pede

O trabalho só acaba quando sai da ferramenta, e a lista de saídas depende do formato: nem todo tipo de peça oferece toda saída. O botão de compartilhar leva à exportação, e os três pontos ao lado do nome abrem o mesmo menu, chamado Artifact options. Esse caminho vale para os artefatos de template compatíveis. Nos artefatos antigos, os controles mudam de lugar e ficam no alto do painel, e servem para ver o código, copiar o conteúdo ou baixar a peça.

Exportar é baixar o arquivo, e isso não publica nada para fora, porque o artefato começa privado para você. Antes de usar link público, confira quem vai ver, sobretudo em conteúdo de empresa.

- Docs: Word, PDF, Markdown, HTML, texto puro, Google Docs.
- Slides: PowerPoint, PDF, Google Slides como arquivo editável.
- Design: .zip, PDF, PNG, HTML independente.
- Motion: MP4, GIF.
- Antigos: Controles no alto do painel para ver o código, copiar o conteúdo ou baixar.

```
Share > Export
Artifact options
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Publicar a sessão do Claude Code

Os artefatos existem no Claude Code em todo plano que inclui a ferramenta, mas publicar a saída da sessão tem condições próprias: planos Pro, Max, Ultra, Team e Enterprise, sessão autenticada com conta do claude.ai, provedor Anthropic e superfície compatível, caso da linha de comando, do VS Code, da nuvem e do programa de computador a partir da versão 1.13576.0. Ficam fora as sessões que usam chave de API, gateway ou credencial de nuvem, assim como organizações com chaves gerenciadas pelo cliente, configuração de saúde regulamentada ou política que desligue o recurso. Automação sem interface e uso por SDK vêm desligados por padrão.

O ponto de partida é abrir a sessão na pasta do projeto e pedir explicitamente a peça. O Claude publica a saída numa página viva, num endereço que começa privado, e manda as novas versões para o mesmo lugar conforme o progresso ou o seu pedido. Um caso típico é o painel de dados sintéticos construído com o que a sessão produziu: o endereço não muda quando você pede outra rodada. Publicar não é tornar público: a audiência continua sua.

Doc e design saem do mesmo lugar, inclusive pelo atalho de design. No terminal, o Claude entrega um link para abrir a peça no navegador; na versão para desktop, ela aparece no painel lateral. Existe uma lista das peças publicadas na sessão, que serve para reencontrar uma delas e trazê-la de volta ao contexto. As confirmações de publicação, de edição de arquivos, de conectores e de visibilidade merecem a mesma atenção que os pedidos de permissão, sem ativar nada a mais. Quando o recurso não está disponível, ele devolve um arquivo local ou diz que não pode publicar, e isso não é a régua de linhas que falhou.

- Cada linha do bloco é um comando separado, digitado um de cada vez na mesma sessão.
- Autentique a sessão com o comando de login da conta antes de pedir a publicação.
- Rode o comando da ferramenta dentro do diretório do projeto.
- Use o atalho de design quando o pedido é visual; para um documento, basta pedir.
- Use a lista de artefatos da sessão para retomar uma peça já publicada.

```
/login
claude
/design
/artifacts
```

Fonte: <https://code.claude.com/docs/en/artifacts>

## Conectar apps, guardar dados e montar um mini app

Um artefato pode ler e escrever nos apps que já estão conectados ao Claude, o que amplia o tipo de peça que dá para montar. O recurso está em Pro, Max, Ultra, Team e Enterprise, na web e no Desktop, e depende também das permissões de cada pessoa e da política da organização. A relação de apps prontos inclui Asana, Google Calendar e Slack, e entram também os conectores personalizados que você criou. Da primeira vez que a peça precisa de um app, aparece a relação do que será usado, e você aprova antes; ferramentas individuais podem ser desligadas, e a escolha continua valendo nos usos seguintes daquela peça. Se a organização exige aprovação, o pedido volta a cada uso, salvo quando existe a opção de permitir sempre. Cada pessoa conecta os próprios apps, inclusive num artefato compartilhado ou publicado. A exceção é a transmissão ao vivo: quem compartilha aprova as consultas de antemão, e quem recebe vê os resultados da conexão de quem compartilhou, não da própria. Quem administra pode desligar conectores e transmissão ao vivo, e em Enterprise a transmissão ao vivo já vem desligada. Os widgets de tela inicial, em beta nos apps móveis, também podem usar conectores.

O artefato deixa de ser um documento e passa a ser uma ferramenta quando guarda informação entre uma sessão e outra. Existem dois modos. No modo pessoal, as entradas de cada um ficam separadas: num diário, os outros não veem o que você escreveu, mas o proprietário ou quem tem acesso de edição pode modificar a peça para ler o que foi salvo. No modo compartilhado, todo mundo vê e mexe no mesmo conjunto, caso de um placar de jogo, e a escrita depende do acesso concedido. Por padrão, a peça guarda até 100 MB e 25.000 registros, o que vier primeiro, e artefato novo não precisa ser publicado para guardar.

No artefato antigo a história muda: O limite é de 20 MB por peça e só texto, sem imagem nem arquivo, a gravação só funciona depois de publicar, e desfazer a publicação remove todos os dados, sem volta. Quem faz upload de arquivos tem limites separados: 20 MB por arquivo, 2 MB para imagem SVG, até 5.000 arquivos e 1 GB no total, divididos entre quem envia, com controle por função e fora das organizações com configuração regulamentada. Nos widgets de tela inicial, o que você digita fica no próprio aparelho.

Existe ainda o tipo de artefato que chama o Claude por dentro e funciona como aplicativo pequeno. Você descreve o que quer, o Claude escreve o código, e a peça roda na infraestrutura da Anthropic. Quem usa entra com a própria conta e vê a própria instância, sem chave de acesso e sem custo para você. Se dez pessoas ou dez mil usam a mesma peça, o consumo conta no plano de cada uma. Compartilhar não gera custo extra para quem publica, e isso não significa uso ilimitado: conectores, armazenamento, permissões e política da organização continuam valendo para quem abre a peça. Um artefato é uma página, sem servidor próprio atrás dele; serviço que precisa de backend pede infraestrutura adequada. Algumas peças pedem permissão na primeira vez que chamam o modelo, e em time e empresa o dono pode desligar essa função para a organização inteira no menu de capacidades.

- Antes de exibir número de verdade, confira a audiência e o que vai aparecer, e não trabalhe com dado real sem autorização.
- Antes de digitar algo sensível, veja qual modo de armazenamento está em uso e quem pode editar, e não teste com dado confidencial.
- As páginas com mais detalhe sobre conectores e sobre administração de artefatos em Team e Enterprise ficam em https://support.claude.com/en/articles/16994751.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Explore e os artefatos antigos

A última parada da biblioteca é o Explore, página de peças públicas que dá para abrir, usar e fazer sua. Ele está em beta no navegador, no programa de computador e nas versões recentes dos apps móveis, algumas regiões veem só parte dele, ou nenhuma, e as configurações regulamentadas de saúde ficam fora. Dá para navegar a coleção pública mesmo sem login. Nesse modo, você não usa dados salvos, nem o Claude, nem apps conectados, nem funções ao vivo, e criar a sua versão pede conta autenticada. Em time e empresa, a equipe também encontra peças compartilhadas dentro da organização, se o Explore estiver ligado.

Copiar o código para uma conversa nova é o procedimento documentado para os artefatos antigos publicados em Free, Pro, Max e Ultra: você copia o código, cola numa conversa nova e descreve a mudança. A sua versão fica separada, e nada do que você faz afeta o original. A condição é de confiança: entra código e conteúdo não verificado de outra pessoa, e o criador ou outros usuários podem ver o que você envia. O tratamento adequado é o de um arquivo de remetente desconhecido, e a galeria avisa quando a peça roda código controlado por quem a criou.

Sobre os antigos, a linha do tempo é objetiva: conta como legado o que foi criado em conversa antes de 16 de setembro de 2026. Esse material continua abrindo, publicando e compartilhando, e criação nova nesse formato não entra mais. Outro caso é o artefato vivo feito no Cowork antes de 19 de agosto de 2026: ele continua funcionando, mas não aceita edição no lugar.

- A coleção pública abre mesmo sem login; criar a sua versão pede conta autenticada.
- Peças de outras pessoas trazem código de quem as criou: use e copie apenas de fonte confiável.
- No legado, a exportação e a inspeção acontecem pelos controles no alto do painel, e o armazenamento só grava depois de publicado.
- Detalhes da galeria pública estão em https://support.claude.com/en/articles/18944521.

```
Explore
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Reportar o tropeço e cuidar dos seus dados

Quando a peça quebra, existe um atalho dentro da própria ferramenta. Se o erro aparece no artefato, procure o botão de tentar corrigir com o Claude e clique nele para copiar os detalhes para uma mensagem nova e enviar; o Claude tenta o ajuste, sem garantia de resolução, e alguns erros pedem mais investigação. No Claude Code, o comando /bug registra problemas diretamente na sessão. O espaço público de problemas do projeto em https://github.com/anthropics/claude-code/issues é alternativa separada e pública, não o destino automático de cada relatório.

A parte que vale entender é o que acompanha o envio. Entram dados de uso, como a aceitação ou a rejeição de um trecho de código, a conversa associada e o comentário escrito. A política oficial informa períodos limitados de retenção para informações sensíveis, além de acesso restrito aos dados de sessão e política contra usar esse retorno para treinar modelo. Antes de colar um dado no pedido, revise e retire informação sensível, código privado e credenciais, e não se apoie em promessa genérica de sigilo.

Os detalhes completos de privacidade ficam em https://code.claude.com/docs/en/data-usage, e o repositório remete os termos comerciais e a política de privacidade da Anthropic.

- Erro na peça: O botão de corrigir copia os detalhes para uma mensagem nova; revise o resultado, porque a correção não é garantida.
- Bug do Claude Code: Registro pela própria sessão com /bug, ou GitHub issue.
- Issue pública é alternativa aberta, não o destino automático do relatório.
- Transcrições enviadas por esses caminhos ficam retidas por cinco anos, conforme a política oficial.

```
Try fixing with Claude
/bug
/feedback
```

Fonte: <https://github.com/anthropics/claude-code>

## Exemplo completo: o relatório que você refaz toda semana

![O caminho do relatório semanal: acender a chave, pedir o artefato, ajustar e exportar.](figuras/13-exemplo-completo-o-relatorio-que-voce-re.png)

_O caminho do relatório semanal: acender a chave, pedir o artefato, ajustar e exportar._

Imagine que existe um relatório semanal que você refaz do zero. Abra o menu de capacidades, acenda a chave de criar e editar arquivos e volte ao chat com o texto longo em mãos. Peça o relatório como artefato, descrevendo o que a peça deve conter. Se o conteúdo é autocontido e tipicamente passa de 15 linhas, a janela abre ao lado: ali você confere os números, ajusta o texto marcando o trecho e chamando o Claude naquele ponto, e exporta no formato que o destino pede.

Na sequência, a peça entra na sua biblioteca, e é dali que você a reencontra na semana que vem. Se quiser mudar o desenho do relatório, mande uma mensagem nova e peça um artefato novo, para ter as duas versões abertas e comparar. Se quiser que a peça guarde as entradas digitadas, peça armazenamento pessoal quando cada pessoa deve ter o seu conjunto, e compartilhado quando o time trabalha sobre os mesmos números. Antes de compartilhar, veja quem pode abrir: a peça começa privada, e exportar é baixar arquivo, não publicar.

Um ponto que costuma gerar expectativa errada: o armazenamento mantém as entradas que foram digitadas entre sessões.

O mesmo movimento de reaproveitar existe para legacy artifacts publicados de um chat, em Free, Pro, Max e Ultra: abrir a peça, copiar o código para uma conversa nova e descrever a mudança. Imagine que o artefato é um jogo de perguntas: o pedido de adaptação é uma frase que troca o tema e acrescenta um limite de tempo, como no exemplo da documentação, que está no bloco abaixo.

```
Here's the code for a quiz game. Change the questions to be about movies and add a timer.
```

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Teste de pronto

Escreva um pedido de coisa autocontida, tipicamente acima de 15 linhas, e peça que venha como artefato.

- [ ] A janela abre ao lado da conversa: A peça foi criada como objeto, não como texto na rolagem.
- [ ] O item aparece na biblioteca ao abrir a página de artefatos: você o reencontra amanhã.
- [ ] O menu de exportação entrega o arquivo no formato previsto para aquele template.
- [ ] No Claude Code, a página publicada muda no mesmo endereço quando você manda outra rodada, com dados sintéticos e publicação inicialmente privada.
- [ ] Se nada abrir ao lado, confirme a chave de capacidades, a autorização do plano e a compatibilidade do ambiente; acenda a chave e repita o pedido.
- [ ] Um caso que funciona não valida a régua de 15 linhas como regra universal, nem todos os templates, nem o Claude Code.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Erros comuns e cuidados

O erro mais frequente é tratar 15 linhas como corte automático. A régua tem quatro critérios qualitativos, e o tamanho é só a extensão típica de um conteúdo que se basta. O segundo erro é achar que a chave de capacidades é interruptor geral: sem ela o chat não cria nem edita artefato, mas projetos vindos do Claude Design seguem abrindo, e com ela ligada nem toda solicitação abre janela.

- Fato: Os planos Free, Pro, Max, Ultra, Team e Enterprise trazem os artefatos. Hipótese a evitar: supor que todo recurso ligado a artefato está disponível em todo plano.
- Sheets e Whiteboards estão em distribuição gradual e podem ainda não ter chegado à sua conta.
- Motion fica restrito a Team e Enterprise; Data a Pro, Max, Ultra, Team e Enterprise; 3D Builds segue em beta em Pro, Max e Ultra.
- Pedir de dentro do artefato é beta em algumas contas Pro, Max e Ultra, sem os apps de iOS e Android, e não roda em conversa anônima, artefato público, artefato compartilhado por convite de e-mail, Docs, planilha, quadro, dados e peça que use permissões do computador.
- Editar mensagem anterior pode substituir aquela mensagem e tudo o que vem depois, e às vezes não há volta: prefira mensagem nova com artefato novo.
- Publicar no Claude Code exige plano, login com conta do claude.ai, provedor Anthropic e superfície compatível; chave de API, gateway, credencial de nuvem, chaves gerenciadas pelo cliente, configuração regulamentada de saúde e política contrária ficam fora, e modo sem interface e SDK vêm desligados por padrão.
- Exportar é baixar arquivo e não publica nada; a peça começa privada, então confira a audiência antes de usar link público, sobretudo em conteúdo de empresa.
- Cada pessoa conecta os próprios apps, mesmo em artefato compartilhado ou publicado; na transmissão ao vivo quem recebe vê os resultados da conexão de quem compartilhou.
- No armazenamento pessoal o proprietário ou um editor pode modificar a peça para ler o que foi salvo: não trate esse modo como espaço inacessível a qualquer pessoa.
- No artefato antigo, despublicar apaga definitivamente os dados guardados, e a gravação só funciona depois de publicar.
- Peças da galeria trazem código não verificado de quem as criou, e o criador ou outros usuários podem ver o que você envia: trate como arquivo de remetente desconhecido.
- Feedback enviado pela ferramenta carrega dados de uso, conversa associada e comentário, com retenção de cinco anos das transcrições: limpe dado sensível, código privado e credencial antes de enviar.
- Instalação por npm está marcada como depreciada no repositório, que exibe o selo Node.js 18+; use um dos métodos recomendados.
- No teste do terminal, use dados sintéticos, mantenha a publicação inicialmente privada e confira o conteúdo final antes de qualquer compartilhamento com terceiros.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Glossário

- Artefato: Conteúdo que o Claude produz e que você mostraria para outra pessoa, com janela própria ao lado da conversa.
- Create and edit files: Chave do menu de capacidades que libera ao Claude criar e editar artefatos dentro do chat.
- Biblioteca (Your library): Página das peças que você criou; nome vale em Free, Pro, Max e Ultra, na web e no Desktop.
- Template: Ponto de partida de peça, como Docs, Slides, Design, Sheets, Whiteboards, Data, Motion e 3D Builds, não o modelo de IA.
- Output: Seletor da caixa de mensagem para escolher um template em qualquer conversa.
- Artefato legado (antigo): Peça criada em conversa antes de 16 de setembro de 2026; continua abrindo, publicando e compartilhando, e não aceita criação nova nesse formato.
- Artefato vivo: Peça feita no Cowork antes de 19 de agosto de 2026; continua funcionando, mas não aceita edição no lugar.
- Conector: Ligação do artefato com um app já conectado ao Claude, como Asana, Google Calendar e Slack, ou um conector personalizado.
- Transmissão ao vivo: Modo em que quem compartilha aprova as consultas antes, e quem recebe vê os resultados da conexão de quem compartilhou.
- Armazenamento pessoal: Modo em que as entradas de cada pessoa ficam separadas dentro do artefato.
- Armazenamento compartilhado: Modo em que todo mundo vê e mexe no mesmo conjunto de dados.
- Mini app: Artefato que chama o Claude por dentro e roda na infraestrutura da Anthropic, com cada usuário entrando com a própria conta.
- Surface (superfície): O lugar de onde você usa a ferramenta, como linha de comando, VS Code, nuvem ou programa de computador.
- Chaves gerenciadas pelo cliente: Esquema de criptografia em que a organização guarda as próprias chaves, condição que fica fora da publicação de sessão.
- Widgets de tela inicial: Peças em beta nos apps móveis que usam conectores e guardam no próprio aparelho o que você digita.
- Explore: Página em beta com artefatos públicos que você pode abrir, usar e copiar para criar a sua versão.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Plano de 7 dias

- Dia 1: Abra o menu de capacidades, acenda a chave de criar e editar arquivos e confirme que ela aparece ligada.
- Dia 2: Com um texto longo, peça um entregável como artefato, confira a janela ao lado, abra a página de artefatos e localize a peça.
- Dia 3: Clique New no topo da página; comece por Docs ou Slides, edite direto no objeto e exporte.
- Dia 4: Na caixa de mensagem, use Output para ancorar o pedido num template e compare a barra de ferramentas com a do dia 3.
- Dia 5: Marque um trecho e clique Edit with Claude; se disponível na sua conta, peça uma mudança de dentro da artefato e teste o desfazer.
- Dia 6: Mande mensagem nova pedindo artefato novo para outra direção e mantenha as duas versões abertas lado a lado.
- Dia 7: No diretório do projeto, rode claude, peça um painel de dados sintéticos como artefato e confirme que a página atualiza no mesmo endereço.

Fonte: <https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them>

## Para onde ir depois

Os três endereços abaixo são onde cada bloco desta apostila está documentado na origem: a peça no chat, a publicação pelo terminal e a administração em time e empresa.

- Central de Ajuda do Claude, para artefatos no chat, templates, armazenamento e galeria: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
- Documentação de artefatos no Claude Code, para publicação de sessão, disponibilidade e recuperação da peça: https://code.claude.com/docs/en/artifacts
- Visão geral do Claude Code, para o produto e seus modos de uso: https://code.claude.com/docs/en/overview
- Instalação e remoção do Claude Code, com as opções além dos comandos recomendados: https://code.claude.com/docs/en/setup
- Repositório oficial, com métodos recomendados e o caminho deprecado: https://github.com/anthropics/claude-code
- Guia de administração de artefatos em Team e Enterprise, para quem libera ou desliga recursos por organização: https://support.claude.com/en/articles/16994751
- Política de uso de dados do Claude Code, antes de enviar qualquer relatório: https://code.claude.com/docs/en/data-usage
- Prática recomendada: Escolha um entregável recorrente, transforme em artefato e teste os três pontos de controle antes de usar o recurso com dado real.

Fonte: <https://code.claude.com/docs/en/overview>

## Além do vídeo

- O editor do Claude Slides por teclado é dividido em áreas: barra de ferramentas no topo, o slide em edição, uma barra de formatação flutuante, a lista de miniaturas e o painel de propriedades, com F6 e Shift+F6 para saltar entre elas e Cmd+F6 ou Ctrl+F6 como alternativa.
- Na tabela de atalhos de edição, o Windows usa Ctrl+D para duplicar o objeto ou a slide, Ctrl+Z para desfazer, e as chaves [ e ] para trazer para frente ou enviar para trás objetos fora do layout.
- Para apresentar pelo teclado: Tab até Present, Return para abrir o menu, seta direita ou Espaço para avançar, seta esquerda para voltar e Escape para encerrar, com a foco voltando a Present no fim.
- Nas miniaturas, Delete ou Backspace apaga a slide imediatamente, o menu da slide inclui duplicar, adicionar depois, mover para a esquerda, mover para a direita, pular e apagar, e uma apresentação mantém ao menos uma slide.
- A visão Canvas, que mostra todas as slides de uma vez, não oferece nada para um leitor de tela ler; a orientação recomendada é usar a lista de miniaturas.
- Nas versões do Chrome 150 a 152, e no Claude Desktop, o VoiceOver não lê o texto ao digitar ou navegar numa caixa de texto da slide; a orientação é usar Chrome 153 ou mais recente.
- Os objetos que fazem parte do layout do slide não se movem pelas setas; a saída documentada é pedir ao Claude para mover.
- Os plugins oficiais do Claude Code são desenvolvidos no repositório claude-plugins-official.
- Há um espaço de conversa da comunidade de desenvolvedores do Claude, o Claude Developers Discord, em https://anthropic.com/discord.
- A seção de privacidade do Claude Code remete aos Commercial Terms of Service e à Privacy Policy da Anthropic.
- A orientação oficial inclui denunciar artefatos suspeitos ou que possam violar leis ou políticas.
- Em Pro, Max e Ultra, a biblioteca inclui animações interativas em beta que o Claude mostra nas conversas, e os widgets de tela inicial podem enviar o que você digitou ao Claude, a um app conectado ou a um site autorizado.
