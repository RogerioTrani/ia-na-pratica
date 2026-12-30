# O módulo Umber Finch que veio dentro do app do Claude no Windows

_2026-12-29 · noticia_

A apostila explica o Umber Finch, o módulo de inspeção da máquina que já vinha dentro do Claude Desktop no Windows, guardado em arquivo criptografado e esperando a chave do servidor da Anthropic para rodar. Você aprende o que o pesquisador LiteLoaderCC mediu num Windows fora da rede, 153 consultas ao sistema e um relatório de 136 campos —, o que entrava nesse relatório e o que a Anthropic respondeu sobre o teste. Depois entra a parte de mão na massa: quais versões do app levaram o módulo, quais vieram limpas, onde o Claude Desktop guarda os registros no macOS e no Windows, o que cada arquivo de rastro quer dizer e como rodar o verificador local que não usa a rede. No fim você sabe conferir a sua versão, atualizar para uma das duas conferidas limpas, rodar o checador e interpretar os quatro níveis de resposta dele, além de entender onde o teste para e onde a conclusão não pode ir.

## O fato

A Anthropic desativou uma ferramenta de inspeção do aparelho embutida no Claude Desktop depois da reação nas redes sociais. O componente se chama Umber Finch e já vinha dentro do app do Windows, no arquivo `umber-finch.bin`, gravado em blocos criptografados: a chave chegava do servidor da Anthropic, depois do login, e aí as consultas ao sistema começavam e o resultado voltava para a empresa.

No teste conduzido fora da rede pelo pesquisador LiteLoaderCC, numa máquina Windows, uma checagem fez 153 consultas ao sistema e montou um relatório de 136 campos. Entre as consultas estavam hardware, dados de rede, portas abertas, nomes de usuário, contagem de teclas e cliques, TPM e status do Secure Boot.

Addy Osmani, Member of Technical Staff da Anthropic, escreveu no X em 27 de dezembro de 2026 que o módulo não lia as conversas e que a ideia era pegar fazendas de contas e gente que revende acesso ao Claude, o que viola a política da empresa. Ele chamou isso de teste em algumas contas do Claude Desktop, disse que o teste foi desligado e prometeu explicar mais se o recurso entrar na prevenção de abuso. A empresa não divulgou nota oficial sobre o assunto.

O pacote de 28 de dezembro saiu sem o Umber Finch e sem as ferramentas de telemetria ligadas a ele. A correção chegou como um retorno a um número antigo de versão: a 19.39161.8, no lugar do esquema 20.x.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse>

## Por que isso importa

Um app de IA que roda no seu computador conversa o tempo todo com um servidor, e parte dessa conversa é telemetria: dados sobre a máquina e sobre o uso, mandados para a empresa. Telemetria sozinha não é caso de polícia, editores, navegadores e suítes de produtividade mandam dados parecidos. O que colocou o Umber Finch no centro de uma discussão de privacidade foi a combinação de três coisas: o módulo vinha dentro do instalador sem que o usuário o tivesse pedido, ficava lacrado em blocos criptografados até receber uma chave remota, e o que ele coletava alcançava a identidade do hardware, a rede local e a contagem de teclas e cliques.

Existe um desenho técnico por trás disso. Um arquivo criptografado parado no disco é inofensivo por definição: ninguém lê o que está fechado. A chave vinda do servidor funciona como um interruptor: enquanto ela não chega, nada roda; quando chega, o módulo acorda, executa a cadeia de consultas e devolve o relatório. Isso dá à empresa o controle do momento exato em que a checagem acontece, sem precisar lançar uma versão nova do app, e é justamente o ponto que mais irritou quem acompanhou o caso: a decisão de ligar não é sua.

Para quem usa o Claude no trabalho, a leitura prática é outra. A resposta da Anthropic aponta para um problema real de negócio: credenciais roubadas que são revendidas e usadas em fazendas de conta. As checagens que o Umber Finch fazia, portas abertas, dados de proxy e host, TPM, status do Secure Boot, contagem de teclas e cliques, são o tipo de sinal que costuma aparecer quando muitas sessões rodam num mesmo aparelho ou numa máquina virtual. A descrição que a imprensa fez do caso trata disso como interpretacao provavel do conjunto, não como confirmação da empresa.

A parte que muda de verdade para o leitor é a higiene: saber qual versão do app está instalada, entender que ter a versão não significa que a checagem rodou na sua máquina e existir um verificador local que lê os registros que o próprio app deixou, sem tocar na rede.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse>

## O módulo dentro do app: arquivo, blocos e a chave do servidor

O Umber Finch morava no arquivo `umber-finch.bin`, dentro do Claude Desktop, gravado em blocos criptografados que não abrem todos juntos. Pense nesses blocos como compartimentos independentes: descriptografar um não entrega os demais, então o arquivo é um pacote fechado que não diz o que faz enquanto ninguém tem a chave.

A chave vinha do servidor da Anthropic, depois do login. Aberto um bloco, as consultas ao sistema começavam uma atrás da outra e o resultado voltava para a empresa. Em outras palavras, o ciclo tem quatro tempos: o arquivo espera, o servidor entrega a chave, o módulo roda e o relatório sobe. Um teste feito sem internet interrompe esse ciclo no meio, o que permite ver o que o módulo faz antes de o envio ao servidor esconder a lista de consultas.

Há um detalhe importante sobre o que faz o módulo começar. Na análise publicada da página do verificador, o único código que inicia o Umber Finch fica atrás da checagem pela chave do servidor: sem a chave, o caminho para cedo. Isso quer dizer que a presença do arquivo no disco não é o mesmo que a execução da checagem, são duas coisas que a discussão misturou.

Fonte: <https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md>

## O teste sem internet: 153 consultas numa só checagem

O pesquisador LiteLoaderCC desmontou o app do Claude no Windows e rodou o módulo numa máquina sem internet, fora da rede. O resultado foram 153 consultas ao sistema numa só checagem e um relatório de 136 campos.

Fora da rede é o detalhe que dá valor ao número. Numa máquina ligada, o módulo consulta o sistema e manda o resultado para o servidor quase no mesmo movimento, e o que aparece num monitoramento de rede é um pacote subindo, não a lista do que foi lido para montar aquele pacote. Com a máquina isolada, a lista aparece inteira: as consultas vêm uma por uma, e o relatório fica montado ali, localmente, para ser aberto e contado.

O que 153 consultas significam, e o que não significam. É o tamanho do trabalho feito por uma checagem, na versão examinada, num ambiente de teste. Não é o número de consultas que rodaram na sua máquina, não é quantas contas foram submetidas ao teste e não diz nada sobre o que o servidor pedia de volta em cada caso. A análise a fundo foi feita no app do Windows, então o escopo completo da telemetria das outras plataformas não foi medido do mesmo jeito.

Fonte: <https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md>

## O que ia no relatório de 136 campos

![Dados do relatório de 136 campos: hardware, rede, portas, TPM e Secure Boot.](figuras/05-o-que-ia-no-relatorio-de-136-campos.png)

_Dados do relatório de 136 campos: hardware, rede, portas, TPM e Secure Boot._

Nos campos do relatório entravam a identidade do hardware e os dados de rede. Apareciam também as portas abertas, os dados de proxy e host, os nomes de usuário e a contagem de teclas e cliques. Havia ainda o TPM, o chip de segurança da placa-mãe, e o status do Secure Boot, a checagem que valida o que carrega quando o computador liga, antes de o sistema aparecer.

Vale entender o que cada grupo entrega sobre uma máquina, porque é isso que transforma uma lista técnica em um debate de privacidade.

O primeiro grupo é o de identidade: Quem é esta máquina e onde ela está. Número de série e componentes do hardware, endereços e configuração de rede, dados de proxy e host, nomes de usuário da máquina. Combinados, eles permitem distinguir um computador de outro e reconhecer o mesmo aparelho em sessões diferentes, é o tipo de dado que uma empresa usa para dizer que dez contas saem do mesmo lugar.

O segundo grupo é o de postura de segurança: TPM e status do Secure Boot. São duas checagens de plataforma, e o que elas mostram é se o aparelho tem chip de segurança ativo e se a cadeia de inicialização está validando o que carrega. Máquinas preparadas em escala, como as de uma fazenda de contas, costumam ter um perfil diferente aí.

O terceiro é o de atividade: Portas abertas e a contagem de teclas e cliques. É o campo mais comentado, porque falar de teclado dentro de um app de IA soa a registro do que a pessoa digita.

Um relatório de 136 campos diz quanto informação saiu de uma checagem. Não diz o que a empresa fez com aquele conteúdo, se guardou, por quanto tempo, nem o que estava no relatório da sua máquina, o verificador publicado não conta o conteúdo de um relatório.

- Identidade do hardware: Dados que distinguem a máquina, usados para reconhecer o mesmo aparelho em contas e sessões diferentes.
- Dados de rede, proxy e host: Como a máquina se ligou à internet naquele momento, incluindo o caminho que o tráfego seguiu.
- Portas abertas: Serviços escutando naquele computador, sinal comum de ambiente preparado para rodar muitas sessões ao mesmo tempo.
- Nomes de usuário: Quem tem perfil na máquina, informação que ajuda a agrupar instalações sob a mesma pessoa ou o mesmo lote.
- Contagem de teclas e cliques: Atividade de entrada, e não leitura de conversas, segundo a explicação pública da Anthropic.
- TPM: O chip de segurança da placa-mãe, cuja presença e estado descrevem a plataforma.
- Status do Secure Boot: A checagem que valida o que carrega quando o computador liga, antes de o sistema aparecer.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse>

## A resposta da Anthropic

Addy Osmani, do time técnico da Anthropic, escreveu no X que o módulo não lia as conversas. A ideia, ele disse, era pegar fazendas de contas e gente que revende acesso ao Claude, prática contra a política da empresa. Chamou isso de teste em algumas contas do Claude Desktop, afirmou que o teste estava desligado e prometeu explicar mais se o recurso entrar na prevenção de abuso. A empresa não divulgou nota oficial sobre o assunto.

Duas coisas nessa resposta merecem atenção de quem vai decidir o que fazer. A primeira é o alcance: ele descreve um teste em algumas contas, então o teste não era universal, e não havia informação compartilhada sobre se houve testes reais de telemetria fora das instalações do Windows. A segunda é o tempo verbal do desligamento: o desligamento vale para as versões novas, o que não apaga o arquivo de quem ainda não atualizou.

Também não veio, na manifestação pública, um caminho de opt-out para o usuário. O controle de ligar e desligar estava do lado do servidor, e é isso que explica por que o debate foi parar na palavra spyware.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse>

## Windows, macOS e linha de comando: onde a coleta aparece

O escopo da coleta muda de instalação para instalação, e isso importa porque a pergunta "o que o Claude sabe da minha máquina" tem respostas diferentes em cada produto.

No Windows, a versão 20.3155.1 rodava a cadeia completa de checagem do aparelho. A 19.39161.4 repete esse desenho com pequenas diferenças, vista só pela abertura do pacote por fora, sem rodar o app, ou seja, o que se sabe desse desenho vem do código lido, não de uma execução observada.

No macOS, o LiteLoaderCC achou cinco caminhos de envio separados: eventos de uso, relatórios de erro e a checagem do aparelho. A versão examinada do macOS foi aberta por fora, então o alcance completo da telemetria ali não foi medido como no Windows. A relevância prática é que o Umber Finch era um desses caminhos, não o único canal de dados que sai do app.

Na linha de comando, o Claude Code não traz o Umber Finch, porque já manda o identificador do dispositivo, o contexto do Git e os dados da sessão a cada requisição. A coleta ali alcança terminal, editor e gerenciador de pacotes. Quem usa o Claude Code não tem o módulo para caçar, mas também não tem anonimato: o envio de dados de contexto é parte do funcionamento, feito abertamente a cada requisição.

Houve um relato de arquivo parecido numa versão antiga do Linux, sem confirmação da Anthropic nem do LiteLoaderCC.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse>

## As versões que levaram o módulo e as que vieram limpas

A janela foi curta: O módulo viajou nas instalações entre 15 e 28 de dezembro de 2026. As séries alcançadas são 19.28495.x, 19.39161.0 a 19.39161.7, 19.56994.x e 20.3155.0 e 20.3155.1. A correção chegou como um rollback, um retorno a um número antigo: a 19.39161.8, no lugar do esquema 20.x. O 20.3155.2 também veio limpo, no macOS e no Windows, na conferência do LiteLoaderCC. O pacote de 28 de dezembro saiu sem o Umber Finch e sem as ferramentas de telemetria ligadas a ele, e alcançou Windows, macOS e Linux.

Ter uma dessas versões não significa que a checagem rodou na sua máquina. O módulo precisava da chave do servidor para começar, e o envio da chave dependia de um interruptor remoto ligado para a conta. A lista de versões é o ponto de partida da investigação, não a conclusão.

Um detalhe que derruba a intuição mais comum: um número de versão mais alto nem sempre significa que o módulo foi embora. A versão 20.5529.0 do Windows é relatada como contendo o arquivo, num chamado aberto na página do verificador. Comparar versões por grandeza não substitui conferir a lista e rodar a checagem local.

Por fim, o desligamento vale para as versões novas, e o arquivo segue instalado em máquina que ainda não atualizou. Se a Anthropic resolver retomar o teste, a peça está lá.

- Instalações de 15 a 28 de dezembro de 2026: janela em que o módulo viajou no instalador.
- Séries alcançadas: 19.28495.x, 19.39161.0 a 19.39161.7, 19.56994.x, 20.3155.0 e 20.3155.1.
- Removido em: 19.39161.8 e 20.3155.2, as duas conferidas limpas.
- Relato de presença também na 20.5529.0 do Windows: número maior não garante que o módulo saiu.

Fonte: <https://github.com/LayoutXML/Umber-Finch-check>

## Onde olhar no disco: pastas e arquivos de rastro

Os registros estão na pasta de dados do aplicativo. No macOS é a pasta Claude dentro de Application Support. No Windows aparece Claude-Data dentro de LOCALAPPDATA, ou Claude dentro de APPDATA, dependendo da versão instalada. O rastro principal se chama `umber-finch.json` e nasce pouco antes da primeira requisição ao servidor da Anthropic.

A página do verificador cobre ainda outras pastas do Windows: as cópias que instalações da Loja podem guardar em Packages dentro de LOCALAPPDATA, o `from-old-data-folder`, onde o Claude pode colocar arquivos de um perfil antigo quando muda de lugar, e os mesmos caminhos para as versões Claude Nest. Esse escopo de pastas é o do app Claude Desktop: se você só usa o Claude Code no terminal, que guarda os arquivos em `~/.claude`, não há o que o verificador checar.

Como se sabe o que cada arquivo quer dizer: quem escreveu o verificador baixou as versões principais afetadas do macOS e leu o código dentro do `app.asar` sem rodar os apps. Os nomes dos três registros, onde ficam salvos e em que momento cada um é escrito saíram dessa leitura de código, e não de observar o app criando os arquivos.

O verificador mostra também o último valor salvo do interruptor remoto, o identificador `4002574122`, que o app guarda num arquivo chamado `fcache`. Esse valor é só informativo e não muda o resultado: o Claude regrava o arquivo, então ele mostra apenas o estado mais recente. Para saber se o interruptor estava ligado para você no passado, o checador usa o `umber-finch.json`, que o app só escreve quando o interruptor está ligado para a sua conta.

- MacOS: `~/Library/Application Support/Claude`.
- Windows: `%LOCALAPPDATA%\Claude-Data` ou `%APPDATA%\Claude`, conforme a versão instalada.
- Windows, instalações da Loja: Cópias sob `%LOCALAPPDATA%\Packages`, mais o `from-old-data-folder` e os mesmos caminhos em builds do Claude Nest.
- Somente Claude Code no terminal: Os arquivos ficam em `~/.claude` e não há registro do Umber Finch para checar.

Fonte: <https://github.com/LayoutXML/Umber-Finch-check>

## O verificador local: o que ele faz e o que ele diz

![Os quatro níveis de resposta do verificador local, do nenhum rastro ao relatório aceito.](figuras/10-o-verificador-local-o-que-ele-faz-e-o-qu.png)

_Os quatro níveis de resposta do verificador local, do nenhum rastro ao relatório aceito._

O pesquisador Rokas publicou no GitHub um verificador que lê os registros que o Claude Desktop deixa no computador e procura a linha escrita no log quando o módulo começa. A resposta vem em quatro níveis: nenhum rastro, começou, ativado ou relatório aceito pelo servidor. Aparece também a lista das versões afetadas que passaram pelos seus registros, com as datas.

A mecânica é simples de entender e é o que torna a ferramenta utilizável com segurança: o script só lê arquivos e não usa a rede. Ele abre a pasta de dados do aplicativo, procura os registros do Umber Finch e a marca no log, e cruza o que encontra com as versões que ele sabe serem afetadas. Nada é enviado para lugar nenhum durante a checagem.

Baixe o arquivo, leia o conteúdo e rode o comando da tela. É o passo que separa um script de um binário: dá para ler tudo antes de executar, e a ausência de chamadas de rede é verificável no texto.

O quadro abaixo é o que cada rastro quer dizer, com o momento em que ele é escrito.

O nível da resposta conta até onde a checagem chegou, e não o que ela levou: o verificador não é capaz de dizer o que havia num relatório.

- `umber-finch.json`: escrito pouco antes da primeira requisição ao servidor, quando a checagem está ligada para a sua conta. Leitura: começou.
- `[umber-finch] worker forked` no log: aparece quando o módulo começa, o que exige a chave vinda do servidor. Leitura: ativado.
- `umber-finch-2.json`: escrito na etapa de atestação da Apple, depois de o servidor mandar a chave, no macOS. Leitura: ativado.
- `umber-finch-3.json`: escrito depois que o servidor aceita um relatório. Leitura: relatório aceito.

```
python3 umber_finch_check.py
```

Fonte: <https://github.com/LayoutXML/Umber-Finch-check>

## O antecedente: a checagem da China e a destilação de modelos

Não é a primeira vez que a Anthropic embute uma checagem discreta assim. A empresa já usou código escondido para descobrir se a pessoa estava na China. O motivo declarado é o mesmo tipo de problema que apareceu neste caso: controle de acesso.

Lá, credenciais roubadas do Claude são revendidas por preço baixo e alimentam a destilação de modelos concorrentes, caso da DeepSeek, da Moonshot e da MiniMax. Destilação é copiar as respostas de um modelo pronto para ensinar outro.

Esse contexto explica a lógica de segurança da empresa e não justifica o método. Uma credencial roubada que vira acesso revendido permite que alguém, em outro lugar, gere respostas no seu nome e na sua conta. Quando isso acontece em escala, a saída de um modelo caro vira matéria-prima barata para um concorrente. Detectar fazendas de conta e revenda exige distinguir máquinas e padrões de uso, e é daí que vem o apetite por dados de hardware, rede e atividade.

A pergunta que o histórico deixa em pé é de processo, não de objetivo: impedir o abuso é uma meta legítima, e embutir um módulo lacrado que só abre com chave remota, sem avisar e sem opt-out, é o jeito que provocou a reação. As duas coisas podem ser verdade ao mesmo tempo, e é assim que vale ler o caso.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse>

## A repercussão: spyware na conversa, módulo no disco

No X, muita gente chamou o Umber Finch de spyware, o programa que coleta dados da máquina sem a pessoa saber. Outros falaram, no mínimo, em excesso de privacidade. A palavra spyware grudou porque o desenho tem três características que o público associa a esse tipo de programa: vem junto com um app legítimo, fica oculto até receber instruções de fora e coleta dados que ultrapassam o funcionamento aparente do produto.

O argumento da Anthropic ataca um desses pontos: não havia leitura de conversas, e a coleta tinha um objetivo de controle de abuso. Os outros dois pontos não foram resolvidos na manifestação pública, o módulo não era conhecido antes da análise e não havia como recusar.

O desfecho prático é híbrido. A peça foi desligada e saiu das versões novas, mas o arquivo segue instalado em máquina que ainda não atualizou. Enquanto o binário estiver lá e o mecanismo de entrega de chave existir, retomar o teste não exige uma novidade no instalador: exige uma decisão do servidor.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse>

## Os números

Cada número do caso mede uma coisa específica. Lidos soltos, eles viram mancha; lidos com a unidade e o recorte, eles dizem até onde vão.

- 153 consultas ao sistema: quantidade de chamadas feitas pelo módulo numa única checagem, no teste de LiteLoaderCC feito fora da rede numa máquina Windows. Não é o número de consultas na sua máquina nem a frequência com que isso rodou.
- 136 campos: o tamanho do relatório montado nessa mesma checagem offline. Campo é item de informação no documento final, e o total não informa quantos campos vieram do hardware, da rede ou da atividade.
- 27 de dezembro de 2026: data da manifestação pública de Addy Osmani no X, que descreve o módulo como teste em algumas contas do Claude Desktop e diz que o teste foi desligado.
- 15 a 28 de dezembro de 2026: janela em que o módulo viajou nas instalações do Claude Desktop.
- 19.39161.8 e 20.3155.2: versões em que o módulo foi removido, as duas conferidas limpas; a 20.3155.2 foi conferida no macOS e no Windows.
- 20.3155.1: versão do Windows em que a cadeia completa de checagem do aparelho rodava.
- 19.39161.4: versão que repete o desenho com pequenas diferenças, examinada só pela abertura do pacote por fora, sem rodar o app.
- 19.39161.7: versão do macOS examinada estaticamente, em que foram identificados cinco caminhos de envio separados: eventos de uso, relatórios de erro e a checagem do aparelho.
- 20.5529.0 do Windows: versão relatada como portadora do arquivo, o que mostra que número de versão maior não garante que o módulo saiu.
- Python 3.9 ou mais novo: Requisito para rodar o verificador local.
- `4002574122`: identificador do interruptor remoto que o app guarda no `fcache`. Vale como referência de leitura, e o valor salvo mostra só o estado mais recente, porque o Claude regrava o arquivo.
- `0b9b6cd05c500d56c5bb2ac48a2fdbd3e13206d7e8577eb3d49cef2da717bea4`: SHA-256 do instalador 20.3155.1 do macOS publicado na página do verificador, útil para conferir um download antes de abrir.

Fonte: <https://github.com/LayoutXML/Umber-Finch-check>

## O que muda para você

Imagine que você instalou o Claude Desktop no Windows num dia 17 de dezembro e não mexeu mais no app. Sua versão caiu na janela de 15 a 28 de dezembro e pode ser uma das que levaram o arquivo `umber-finch.bin`. Nesse ponto você tem duas perguntas diferentes, e confundi-las é o erro mais comum do caso: a primeira é se o módulo está no disco, a segunda é se a checagem rodou.

Abrir o app e ver uma versão da série alcançada responde à primeira pergunta e não responde à segunda. Para a segunda, existem os rastros locais: o `umber-finch.json`, que o app escreve quando a checagem está ligada para a sua conta, e a linha `[umber-finch] worker forked` no log, que aparece quando o módulo começa, o que exige a chave do servidor. Se o rastro do relatório aceito existe, o caminho foi até o fim.

Imagine agora um time que usa Claude Desktop em várias máquinas. A conversa de segurança do time não é sobre o Umber Finch e sim sobre o ponto de entrada: foi numa instalação do app que o módulo chegou, e é no mesmo lugar que ferramentas parecidas chegam. A checagem de versão e a leitura dos registros entram na rotina que já revisa extensões e permissões de acesso, e uma pessoa precisa revisar o resultado dos checadores, porque "rodei e deu nenhum rastro" é uma afirmação que depende da qualidade dos logs daquela máquina.

Para quem usa só o Claude Code no terminal, o caso se resolve diferente: o Umber Finch não está lá, e não há pasta de registros do app para o verificador ler. A conversa que importa nesse caso é outra, porque o Claude Code já envia identificador do dispositivo, contexto do Git e dados da sessão a cada requisição, e alcança terminal, editor e gerenciador de pacotes.

Fonte: <https://github.com/LayoutXML/Umber-Finch-check>

## O que fazer hoje

![A sequência de checagem do mais barato ao mais informativo: versão, arquivo, registro.](figuras/15-o-que-fazer-hoje.png)

_A sequência de checagem do mais barato ao mais informativo: versão, arquivo, registro._

A sequência abaixo vai do mais barato ao mais informativo: primeiro a versão, depois o arquivo, depois o registro local que conta até onde a checagem chegou na sua máquina.

1. Abra o Claude Desktop e confira o número da versão. Resultado esperado: você vê a versão exata instalada e consegue compará-la com a lista das séries alcançadas entre 15 e 28 de dezembro de 2026.
2. Se a sua versão está na faixa afetada, atualize para a 19.39161.8 ou para a 20.3155.2, as duas conferidas limpas. No macOS, feche as configurações e escolha Claude > Check for Updates; no Windows, feche as configurações e escolha Help > Check for Updates. Resultado esperado: a nova versão aparece no sobre o app, e, quando você está no canal mais recente, o nome Latest aparece depois do número da versão.
3. Baixe o verificador, leia o conteúdo do arquivo antes de executar e rode o comando da seção do verificador. Resultado esperado: uma resposta em quatro níveis, nenhum rastro, começou, ativado ou relatório aceito pelo servidor, mais a lista das versões afetadas que passaram pelos seus registros, com as datas.
4. Confira a pasta de dados do app na sua plataforma: no macOS, a pasta Claude dentro de Application Support; no Windows, Claude-Data dentro de LOCALAPPDATA ou Claude dentro de APPDATA. Resultado esperado: você sabe onde ficam `umber-finch.json`, `umber-finch-2.json` e `umber-finch-3.json` na sua máquina e pode checar a data de cada um.
5. Num time, inclua essa checagem na rotina que já revisa extensões e permissões de acesso, com uma pessoa responsável por ler os resultados. Resultado esperado: a revisão de versão do Claude Desktop passa a acontecer no mesmo ciclo das outras revisões, e não depois de um susto.
6. Se você usa apenas o Claude Code no terminal, registre que não há o que checar para este caso: o Claude Code não traz o Umber Finch. Resultado esperado: seu esforço vai para a revisão dos dados que já saem a cada requisição, identificador do dispositivo, contexto do Git, dados da sessão, terminal, editor e gerenciador de pacotes.

Fonte: <https://support.claude.com/en/articles/10065433-install-claude-desktop>

## O que conferir

Antes de tirar conclusão de um resultado, saiba onde a ferramenta é forte e onde ela não pode ser usada como prova.

Nada de rastro não é prova de que nada aconteceu. Os logs são rotacionados e registros podem ser apagados. O servidor também nem sempre pede os valores guardados no segundo e no terceiro arquivos, então um arquivo ausente não descarta que um relatório tenha sido enviado. O ponto mais honesto da página do verificador é esse: a ausência é fraca como evidência, e a presença é forte.

O app registra a mesma linha "worker forked" para os seus outros auxiliares. Se os seus logs cobrem uma versão afetada e mostram outros auxiliares começando nesse período, mas não este, provavelmente ele não rodou então. O script informa se os seus logs são bons o bastante para afirmar isso, e é essa resposta que você deve ler antes de qualquer conclusão.

Fato e leitura estão em camadas diferentes. Que os registros existem, onde ficam e quando são escritos vem do código lido nas versões do macOS abertas por fora, sem rodar os apps. O que o módulo consultava, no Windows, vem da execução fora da rede. Que as checagens miram atividade de máquina virtual ou fluxos simultâneos é interpretacao da imprensa sobre o conjunto dos campos, e não declaração da empresa. A ausência de nota oficial da Anthropic faz parte do registro do caso.

A página do verificador declara os próprios limites: quem escreveu não rodou o app antigo para ver os registros nascendo, rodou o checador no Mac, e leu o código das seis versões principais do macOS, builds menores como 19.28495.0, 19.39161.0 e 20.3155.0 não foram lidos. Outros usuários rodaram o script em Windows e Linux.

Se o script encontrar algo e você for relatar em público, tire o seu nome de usuário dos caminhos antes de colar a saída e não publique os arquivos de registro: eles podem conter chaves e um resumo do identificador da sua conta. Esse é o tipo de revisão que precisa de gente, não de automação.

Para baixar o app de novo, prefira o instalador do site da Anthropic e confira o SHA-256 publicado na página do verificador para a versão que você quer, como o de 20.3155.1 do macOS. A mesma página lista os hashes das outras cinco versões verificadas, e um site de downloads independentes publica os mesmos valores para 20.3155.1 e 19.39161.4.

- Ausência de rastro não prova ausência de checagem: logs giram e arquivos podem ter sido apagados.
- Arquivo ausente não descarta relatório: O servidor nem sempre pede os valores do segundo e do terceiro registros.
- Compare o período dos seus logs com as versões afetadas antes de dizer que nada rodou.
- Um número de versão maior não resolve: A 20.5529.0 do Windows é relatada com o arquivo presente.
- O interruptor no `fcache` é informativo: Mostra só o valor mais recente, porque o app regrava o arquivo.
- O verificador não diz o conteúdo de um relatório, só até onde a checagem chegou.
- O escopo é o Claude Desktop: Nada disso se aplica ao Claude Code no terminal.
- Antes de executar qualquer script de terceiros, leia o arquivo: o verificador só lê arquivos e não usa a rede.

Fonte: <https://github.com/LayoutXML/Umber-Finch-check>

## Glossário

- Umber Finch: Nome do módulo de inspeção da máquina que vinha dentro do Claude Desktop e foi desativado.
- Telemetria: Dados que um app manda para a empresa sobre a máquina e sobre o uso, sem ser o conteúdo da conversa.
- Bloco criptografado: Pedaço de arquivo fechado por cifra, que só abre com chave; blocos independentes não abrem todos juntos.
- Rollback: Correção que volta o número de versão a um valor mais antigo em vez de seguir a série nova, caso da 19.39161.8 no lugar do esquema 20.x.
- Registro (log): Arquivo de texto em que o app escreve o que aconteceu, com data e hora.
- TPM: Chip de segurança na placa-mãe que guarda chaves da máquina e ajuda a verificar a integridade da plataforma.
- Secure Boot: Checagem que valida o que carrega quando o computador liga, antes de o sistema aparecer.
- Porta aberta: Serviço no computador que está escutando conexões de rede.
- Proxy e host dados: Informações sobre o caminho que o tráfego de rede seguiu e sobre a máquina que fez o pedido.
- Fazenda de contas: Estrutura com muitas contas de um serviço funcionando juntas, normalmente para revender capacidade.
- Revenda de acesso: Vender a terceiros o uso de uma conta que não é deles, contra a política do serviço.
- Atestação da Apple (attestation): Passo em que o hardware do macOS comprova ao servidor o estado de segurança da máquina.
- Interruptor remoto: Ligador desligador de um recurso controlado pelo servidor, que o app guarda no arquivo `fcache`.
- `app.asar`: pacote de arquivo do qual um app feito em Electron é feito; abrir e ler o `app.asar` é inspeção estática, sem executar o programa.
- Inspeção estática: Ler o pacote por fora, sem rodar o app, para ver o desenho do código.
- SHA-256: Resumo criptográfico de um arquivo, usado para confirmar que o download é exatamente o que foi publicado.
- Destilação: Copiar as respostas de um modelo pronto para ensinar outro modelo.
- Spyware: Programa que coleta dados da máquina sem que a pessoa saiba.
- CLI: Interface de linha de comando, o app usado no terminal, caso do Claude Code.
- Contexto do Git: Informação sobre repositório, branch e estado do código, enviada pelo Claude Code a cada requisição.

Fonte: <https://github.com/LayoutXML/Umber-Finch-check>

## Para onde ir depois

Depois de saber o estado da sua máquina, o passo seguinte é transformar isso em hábito: conseguir dizer o que um app instalado no seu computador faz, sem depender da palavra da empresa nem esperar uma notícia.

- Rode o verificador agora e guarde a saída com a data, inclusive se o resultado for nenhum rastro: o valor do registro está em comparar um resultado com outro daqui a três meses.
- Leia o relatório público da análise do Umber Finch para entender como a cadeia de checagem foi desmontada bloco por bloco, no Windows.
- Instale ou reinstale o Claude Desktop pelo site da Anthropic e anote o número da versão que você baixou, comparando com o SHA-256 publicado.
- Monte uma rotina curta: Listar as versões dos apps de IA instalados, ler a pasta de dados de cada um e revisar permissões e extensões no mesmo ciclo.
- Pratique a leitura de código antes de executar: baixe um script, procure chamadas de rede e de escrita em disco e confirme que o que ele faz é o que a página dele promete.
- Para quem cuida de ambiente corporativo: Leve a pergunta para a política de acesso, como o time detectaria, hoje, credenciais de um serviço de IA sendo revendidas ou usadas em muitas máquinas ao mesmo tempo?

Fonte: <https://claude.com/download>

## Além do vídeo

- A página do verificador tem testes do próprio script, que rodam a partir da pasta do projeto usando arquivos fictícios; não é preciso rodá-los para usar o checador.
- No Windows, a nota do repositório sobre trocar o lançador de Python vale para o comando de testes do projeto, e não para o comando do checador apresentado aqui.
- Foram verificados e publicados os SHA-256 de mais cinco versões do macOS: 19.56994.1, 19.39161.7, 19.39161.4, 19.39161.1 e 19.28495.1, obtidos do servidor de downloads da Anthropic e de um espelho no GitHub.
- A descoberta, a descriptografia do módulo e a auditoria da telemetria reúnem trabalho de vários pesquisadores independentes, incluindo a correspondência entre o módulo do macOS e o do Windows e o rastreamento de uma liberação de 15 de dezembro.
- Relatos de usuários dizem que o verificador encontrou a checagem ativa em máquinas macOS e Windows, com horários de arquivo e de log batendo com o código; o autor declara não ter como verificar esses relatos de forma independente.
- A cobertura do caso inclui veículos de tecnologia e uma discussão longa em fórum de programação, além dos quatro comentários públicos na notícia sobre confiança no app e no uso só da linha de comando.
- A página do verificador afirma não ter qualquer vínculo com a Anthropic.
