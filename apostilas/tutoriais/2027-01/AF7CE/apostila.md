# Madison vigia suas campanhas sem instalar nada

_2027-01-01 · tutorial_

Esta apostila monta o Madison, agente de IA open source sob licença Apache-2.0 com primeiro release publicado em 23 de dezembro de 2026, do comando de instalação até o alerta de custo por pedido no chat. Você percorre as rotas de instalação disponíveis, confere o que subiu no Docker e informa login da Zernio, nome da empresa e modelo de IA. Depois conecta Google Ads e Meta Ads pela Zernio Ads API, escreve a company brain, transforma um pedido em rotina agendada e trabalha a fila de mudanças que deixa cada alteração em staging até a sua decisão. A leitura de cada hora, dia e semana é o que faz o número aparecer antes do estouro de verba. No fim você sabe desinstalar sem perder dados, pausar todas as regras automáticas com um botão e verificar se a instalação prestou serviço com o teste dos dois números.

## O que você terá no fim

Uma instância self-hosted do Madison lendo suas contas de Google Ads e Meta Ads na sua máquina, com varreduras de cada hora, de cada dia e de cada semana devolvendo alerta do que precisa de uma pessoa. O repositório descreve o projeto como um agente de IA open source para anúncios no Google e na Meta, licenciado em Apache-2.0, e o primeiro release foi publicado em 23 de dezembro de 2026.

Você também terá a pasta de conhecimento da sua empresa escrita e confirmada arquivo por arquivo, uma rotina agendada que repete um pedido que você escreveu uma vez, e o hábito de aprovar ou recusar mudança de anúncio em staging em vez de descobrir tarde demais que o orçamento se mexeu sozinho.

Fonte: <https://github.com/zernio-dev/madison>

## Como o Madison funciona

![Varreduras a cada hora, dia e semana percorrem as contas e pedem decisão de uma pessoa.](figuras/02-como-o-madison-funciona.png)

_Varreduras a cada hora, dia e semana percorrem as contas e pedem decisão de uma pessoa._

O agente trabalha em ciclos de leitura. As varreduras percorrem as contas de Google Ads e Meta Ads a cada hora, a cada dia e a cada semana e escrevem no app o que pede decisão de uma pessoa. Capturar a fuga de custo no dia em que ela começa é o ganho aqui: no fechamento do mês, o número já foi gasto.

No chat você pergunta sobre as campanhas e recebe o cálculo aberto, com os números que sustentam a resposta. A base de escrita do agente é outra: o texto de anúncio e as propostas saem da pasta da empresa, onde ficam quem você é, o que vende, quem compra, as metas e a sua voz. Errada essa base, o engano vai ao ar como anúncio.

Os dados de anúncio chegam pela Zernio Ads API, descrita no README como uma API só para Google Ads, Meta Ads e outras redes de anúncio, no mesmo formato. O Madison lê as contas através da Zernio, e a conexão acontece dentro do próprio Madison.

Existem duas entradas no projeto. Na nuvem, em app.madison.sh, você faz login com a Zernio e acrescenta sua própria chave de API de Claude, OpenAI ou Gemini, sem instalar nada. No self-host, que é o caso desta apostila, as peças sobem em Docker na sua máquina e as regras continuam vivendo na sua conta Zernio.

Fonte: <https://github.com/zernio-dev/madison>

## Antes de começar

Os requisitos declarados pelo projeto: conta Zernio, chave do modelo (Claude, OpenAI ou Gemini) ou seu próprio login de Claude ou OpenAI, git, e Docker 28 ou mais novo com Compose 2.26 ou mais novo. O comando de uma linha é um pacote npm, então pede Node.js 20 ou mais novo. Quem vai gerar a brain fora do Madison ainda precisa do Claude Code no ambiente.

As plataformas cobertas são Mac, Linux e Windows em WSL. No Windows fora do WSL nada sobe. No Linux, use um usuário normal com permissão para rodar Docker, nunca o root.

Antes de qualquer instalação, confirme o id do seu usuário. A instalação de um comando só funciona no Linux para o usuário de id 1000; com outro id, o caminho é começar pelo clone.

- Rode o comando de id no Linux e leia o número que ele imprime.
- Sendo 1000, siga pela instalação de uma linha: o Madison sobe sem que você abra ou edite arquivo nenhum.
- Sendo outro número, pule para o clone, que aceita qualquer usuário normal com acesso ao Docker.
- Confira versão do Docker, versão do Compose e existência do git antes de rodar o instalador, para a falha não aparecer no meio do processo.

```
id -u
```

Fonte: <https://github.com/zernio-dev/madison>

## Passo a passo: os 15 movimentos

A sequência abaixo parte do ambiente pronto, com Docker 28, Compose 2.26 e Node.js 20 já instalados. Cada item diz a ação e o resultado que você deve ver; se o resultado não aparecer, o item seguinte não vai funcionar melhor.

1. Rode a conferência de id no Linux: o terminal imprime 1000 e você pode usar o comando de uma linha; com outro número, comece pelo clone.
2. Execute a instalação de uma linha: os serviços sobem no Docker e o Madison abre no browser.
3. Some a flag de terminal ao comando de uma linha, se preferir acompanhar tudo na linha de comando: as mesmas perguntas aparecem uma abaixo da outra.
4. Sem Node.js no ambiente, rode o script de instalação: os componentes sobem no Docker sem nenhum pacote do Node no caminho.
5. Clone o projeto pela tag v0.1.9: a pasta madison aparece no seu diretório com o código daquela versão.
6. Entre na pasta e chame o script de setup: as perguntas de configuração abrem direto no terminal.
7. Some a opção de browser ao caminho do clone: os mesmos passos de configuração aparecem na janela do navegador.
8. Confira a subida: No caminho do script, a lista de containers do Docker mostra cada serviço em estado de rodando, sem reinício em loop.
9. Informe login da Zernio ou chave, nome da empresa e modelo: o Madison confirma a configuração e mostra o endereço onde está rodando.
10. Peça o link de login ao agente, entre e escolha a conta de anúncios: as contas conectadas aparecem no Madison prontas para as varreduras.
11. Clique Build my brain na página Brain ou diga build my brain no chat: cada arquivo da pasta da empresa sai rascunhado para você confirmar um por um.
12. Para gerar a brain fora do Madison, copie a pasta de skill para as skills do Claude Code, rode a skill numa pasta vazia e importe o zip na página Brain.
13. Escreva o pedido uma vez no chat e agende como rotina: a rotina aparece listada e dispara no período escolhido, trazendo o resumo.
14. Abra a fila de mudanças e aprove ou recuse cada item no app web: um botão único pausa todas as regras automáticas de uma vez.
15. Rode o comando de desinstalação: os containers somem, os dados ficam na máquina e o comando mostra como apagá-los.

Fonte: <https://github.com/zernio-dev/madison>

## Instalar com o comando de uma linha

Este é o caminho mais curto e o default do projeto. O comando sobe todas as peças no Docker e abre o Madison no browser; depois dele, quem faz as perguntas é a janela do navegador, e não o terminal. O browser pede o login da Zernio (ou uma chave de API), o nome da empresa e o modelo que você vai usar.

Você não baixa nem edita nada antes de ver a interface funcionando. A exigência de Node.js vem do formato da entrega: o instalador é empacotado como pacote npm, então precisa de Node.js 20 ou mais novo. Sem essa versão no ambiente, a saída é o script da próxima seção.

Se algo der errado nesse caminho, a conferência é pelo status do pacote, que cobre a instalação feita por ele. O caso do script sem Node.js tem outra forma de conferência, porque ali o status do pacote não alcança os containers.

```
npx @zernio/madison
```

Fonte: <https://github.com/zernio-dev/madison>

## Levar as perguntas para a linha de comando

![Browser e terminal: onde as perguntas aparecem em cada caminho de instalação.](figuras/06-levar-as-perguntas-para-a-linha-de-coman.png)

_Browser e terminal: onde as perguntas aparecem em cada caminho de instalação._

Quem trabalha com agente de código costuma preferir ver a instalação acontecer na janela do terminal, porque o log aparece ali, na ordem em que os eventos ocorreram. A opção de terminal atende exatamente isso: some a flag ao comando de uma linha e as mesmas perguntas migram para a linha de comando.

O resultado final é igual nos dois formatos, e a escolha muda o controle que você tem do processo enquanto ele roda. Guarde também a opção inversa, que serve para o outro caminho de instalação: no clone, as perguntas saem no terminal por default e vão para o browser quando você quer.

- Rode o comando de uma linha com a flag de terminal acrescentada.
- Leia as perguntas uma abaixo da outra na sua janela e responda ali mesmo.
- Confira que o Madison está no ar: o comando abre o Madison no browser.

```
--terminal
```

Fonte: <https://github.com/zernio-dev/madison>

## Instalar sem Node.js no ambiente

A porta para quem não tem Node.js é um script de um comando só, que faz o mesmo trabalho e não coloca pacote do Node no caminho. Ele pede três ferramentas de base no sistema: bash, curl e tar. Sem elas, o script nem começa a rodar.

Copie o comando inteiro, porque o arquivo vem da página de releases do repositório, na rota de download mais recente. Depois de executar, o Madison sobe no Docker como no caminho anterior, sem edição de arquivo por você.

A diferença aparece na conferência. Nesse caso, use a lista de containers do Docker, já que o status do pacote não cobre uma instalação que não passou pelo pacote.

- Confirme bash, curl e tar disponíveis no sistema.
- Cole o comando de instalação e aguarde a subida das peças no Docker.
- Abra a conferência pela lista de containers do Docker e procure serviços em estado de rodando.

```
curl -fsSL https://github.com/zernio-dev/madison/releases/latest/download/install.sh | sh
```

Fonte: <https://github.com/zernio-dev/madison>

## Instalar pelo clone e rodar o setup

O clone é o caminho de quem quer ler o código e mexer nele, e também a saída obrigatória quando o id do usuário no Linux não é 1000. Aqui a cópia é feita por tag: o comando de instalação a partir de clone usa a tag v0.1.9. Digitada a versão sem o prefixo v, o git não encontra nada e a cópia não sai, detalhe que derruba quem digita de memória.

Depois do clone faltam dois movimentos: entrar na pasta do projeto e chamar o script de setup. É ele que prepara as peças e pergunta o que precisa saber, direto no terminal. O setup usa Docker, pedindo versão 28 ou mais novo com Compose 2.26 ou mais novo, e pode ser repetido depois sem quebrar o que você já respondeu.

Dentro da pasta clonada moram o arquivo de configuração de ambiente e a pasta de scripts. O repositório mostra 18 commits no histórico da branch main, 220 estrelas, 0 watching e 28 forks: projeto novo, ainda em construção, e isso pesa na hora de decidir se você depende dele para operar verba real. A documentação para quem quer entender as pastas, rodar as peças sem Docker e testar cada parte está no arquivo AGENTS.md.

No clone, o README traz a rota de instalação por tag mais recente que a sua; confira a tag escrita na página antes de copiar o comando, porque ela acompanha o release publicado.

- Rode o clone com a tag exata e veja a pasta madison aparecer no diretório.
- Entre na pasta e execute o setup: as perguntas de configuração abrem no terminal.
- Responda login, empresa e modelo e aguarde a subida dos containers.

```
git clone --branch v0.1.9 https://github.com/zernio-dev/madison
cd madison
scripts/setup
```

Fonte: <https://github.com/zernio-dev/madison>

## Responder no browser a partir do clone

No caminho do clone quem faz as perguntas é o terminal, porque você lê e responde onde o código está. Se preferir o formulário visual, acrescente a opção de browser e as mesmas perguntas aparecem na janela do navegador.

É o espelho do comando de uma linha: ali o browser é o default e a flag de terminal traz tudo para a linha de comando. Não existe formato certo, existe o lugar onde você percebe que uma resposta saiu errada. Escolhido o formato, o Madison monta os containers e pede suas credenciais, com resultado final igual nos dois.

- Rode o setup do clone com a opção de browser acrescentada.
- Confira que os mesmos passos de configuração apareceram na janela do navegador.
- Se a subida falhar, verifique a permissão do seu usuário no Docker: no Linux é usuário normal com acesso, não root.

```
--web
```

Fonte: <https://github.com/zernio-dev/madison>

## Conferir o que subiu

A conferência responde a pergunta que importa depois do instalador: subiu ou não subiu. No caminho do script, use a lista de containers do Docker, porque o status do pacote não alcança esse tipo de instalação.

- [ ] Cada serviço aparece listado com estado de rodando.
- [ ] Nenhum container aparece reiniciando em loop ou caindo logo depois de subir.
- [ ] O Madison devolveu o endereço onde está rodando.
- [ ] Caiu um container: Confira Docker 28 ou mais novo, Compose 2.26 ou mais novo e usuário normal com acesso ao Docker no Linux, nunca root.

```
docker compose ps
```

Fonte: <https://github.com/zernio-dev/madison>

## Configurar conta, empresa e modelo e conectar as contas de anúncio

O Madison só trabalha depois de receber três coisas: sua conta, o nome da empresa e o modelo de IA, que é quem vai interpretar cada número das campanhas. No self-host o browser pede o login da Zernio ou uma chave, o nome da empresa e o modelo. Na nuvem o login é da Zernio e você acrescenta a chave de API de Claude, OpenAI ou Gemini. Quem instala pelo agente responde a outra lista, Claude, Codex ou Gemini, porque ali a conversa é com uma ferramenta de terminal.

A regra de segredo é firme e vem da própria documentação: chave nunca vai para o comando, para o histórico do shell nem para o chat. Cada chave entra em arquivo, colocada por você. Jogar a chave na linha de comando deixa o segredo gravado no histórico do shell, onde qualquer leitura posterior do arquivo encontra.

Conectar as contas de anúncio é o que transforma o Madison em ferramenta útil. Você não entrega senha nem código da plataforma ao agente: peça o link de login, entre e escolha você mesmo a conta de anúncios que quer vigiar. Essa escolha é sua porque mais de uma conta costuma existir, com verbas que competem entre si, e errar a conta faz toda varredura ler a campanha errada. Conectadas as duas, o Madison lê o histórico das redes, e a leitura rende o alerta recorrente e a conversa livre com os números.

Fonte: <https://github.com/zernio-dev/madison>

## Montar o brain da sua empresa

![Build my brain: o agente pergunta, lê o site, rascunha cada arquivo e você confirma.](figuras/12-montar-o-brain-da-sua-empresa.png)

_Build my brain: o agente pergunta, lê o site, rascunha cada arquivo e você confirma._

A company brain é a pasta de conhecimento a partir da qual o Madison escreve e propõe: quem você é, o que vende, quem compra, as metas e a sua voz. Para montar, clique em Build my brain na página Brain ou diga a mesma frase no chat. O agente faz algumas perguntas, lê o seu site e rascunha cada arquivo para você confirmar, um por um.

A confirmação individual importa porque o texto da campanha nasce dessa base. Um dado de preço ou de público errado no rascunho confirmado sem leitura vira anúncio no ar. Sem a brain, o agente descreve qualquer coisa e chama de copy: ele não sabe o que a sua empresa vende nem para quem.

Exemplo: Imagine uma empresa com duas linhas de produto e margens bem diferentes. Na brain você separa as duas, com quem compra e a meta de cada uma, e o alerta de custo por pedido passa a fazer sentido por linha, em vez de misturar vendas que não são comparáveis.

- Abra a página Brain e clique em Build my brain, ou escreva a mesma frase no chat.
- Responda às perguntas do agente e deixe-o ler o seu site.
- Leia cada arquivo rascunhado antes de confirmar, um por um, corrigindo o que estiver errado na sua empresa.

```
build my brain
```

Fonte: <https://github.com/zernio-dev/madison>

## Gerar a brain fora do Madison

Há um caminho paralelo para quando você quer a brain montada sem deixar o Madison rodando na máquina. Copie a pasta defaults/skills/company-brain/ para dentro das skills do Claude Code, abra uma pasta vazia e rode a skill, que faz as mesmas perguntas e monta os arquivos. O resultado é um zip, que você importa na página Brain.

A pasta onde você roda a skill precisa estar vazia. Nela entram os documentos da empresa, e rodar em pasta cheia mistura documentos antigos com o seu material, produzindo uma brain com informação que não é sua.

O Claude Code é a ferramenta agêntica de código que roda no terminal, entende a base de código e trabalha por instruções em linguagem natural. A instalação recomendada no Mac e no Linux é feita por script, e há caminhos por Homebrew, por PowerShell no Windows e por WinGet. A documentação também traz o caminho via npm, marcado como depreciado frente aos recomendados.

Quem leva a brain para fora do Madison deve saber que a Anthropic declara coleta de feedback no uso do Claude Code, incluindo dados de uso como aceitação ou rejeição de código, dados de conversa associados e o conteúdo que o comando de reportar bug envia junto. Não coloque chave de API, dado de cliente ou número de campanha em conversa de ferramenta que envia feedback para fora.

- Instale o Claude Code pelo script oficial, se ele ainda não estiver no ambiente.
- Copie a pasta da skill para as skills do Claude Code.
- Abra uma pasta vazia e rode a skill, respondendo às perguntas sobre a empresa.
- Importe o zip gerado na página Brain do Madison.

```
/company-brain
```

Fonte: <https://github.com/anthropics/claude-code>

## Transformar um pedido em rotina

Rotina é a requisição que você escreve uma vez e o Madison repete sozinho no horário que você definir. Ninguém precisa abrir o app de manhã: o agente lê, compara e devolve o resumo. É o que substitui a planilha montada no fim do mês.

Existe uma trava deliberada, porque numa execução agendada ninguém está olhando a tela. A rotina só abre as páginas dos sites que ela mesma nomeia e o site informado na configuração. Se o pedido manda buscar dados em outra página, nomeie aquela página no texto da rotina antes de agendar. No self-host a rotina também não roda comando nem escreve arquivo; para ter essas duas ações é preciso rodar no Claude e liberar as duas permissões.

Exemplo: Uma rotina semanal que pede o custo por pedido das campanhas conectadas precisa dizer em que páginas esse número é lido. Escrita sem nomear as páginas, ela roda e devolve menos do que você esperava, sem erro na tela.

- Escreva o pedido completo no chat e transforme em rotina, definindo o período de execução.
- Nomeie na rotina cada site que ela deve abrir, além do site dado na configuração.
- Confira a rotina listada e espere o disparo no período escolhido, com o resumo na resposta.

Fonte: <https://github.com/zernio-dev/madison>

## Aprovar, recusar e pausar mudanças

Toda mudança criada pelo Madison entra em staging e espera o seu sim ou não no app web, menos a regra que você ligar para mudar anúncios sem pedir. Para quem opera verba: automação com freio, não robô agindo enquanto você dorme.

A única exceção declarada é a regra que você liga para alterar anúncios sem pedir. Ela existe e funciona, e um botão só pausa todas as regras automáticas de uma vez. As regras vivem na sua conta Zernio, o que tem uma consequência prática: continuam rodando mesmo com o Madison fora do ar ou desinstalado da máquina.

Ligue uma regra por vez, com valor pequeno, e leia o registro depois de cada disparo. Saber onde cada decisão mora, se na tela do Madison ou na conta Zernio, é o que separa automação de susto.

Fonte: <https://github.com/zernio-dev/madison>

## Desinstalar sabendo o que fica

Entender a saída antes da entrada faz parte de trabalhar com self-host. O comando de desinstalação remove os containers e deixa seus dados intactos, com a instrução de apagá-los escrita na própria saída.

A parte que permanece fora da máquina são as regras, que rodam na sua conta Zernio e continuam existindo depois que o app sai. Por isso o comando pergunta, antes de remover, se você pausa ou mantém uma regra de mudança sem aprovação que esteja ligada. Responder sem pensar deixa a verba mudando sozinha depois que o Madison não está mais na sua frente.

Antes de rodar a desinstalação, liste mentalmente o que fica: seus dados no volume local, a conta Zernio ativa e as regras ligadas. A regra ligada é a que tem efeito financeiro fora da sua máquina.

```
npx @zernio/madison uninstall
```

Fonte: <https://github.com/zernio-dev/madison>

## Teste de pronto

O teste fecha a instalação com um exercício que não depende de regra de cálculo escrita por você: a frase é aberta de propósito, e o trabalho do agente é chegar ao número e mostrar como chegou.

- [ ] Cole o pedido do chat no Madison e receba o custo por pedido de cada campanha conectada.
- [ ] A resposta traz o cálculo aberto, com os números usados, e não só a conclusão.
- [ ] O alerta aponta qual campanha está mais cara por pedido entre as duas.
- [ ] Se vier só o resultado final, repita o pedido exigindo que ele mostre como chegou ao número.
- [ ] Compare depois quanto sobra de cada venda: custo por pedido baixo não significa venda com lucro.
- [ ] O mesmo exercício funciona em qualquer chat de IA, em português, sem conectar conta de anúncio, o que serve para comparar a qualidade da resposta entre modelos.

Fonte: <https://github.com/zernio-dev/madison>

## Prompt pronto

O pedido abaixo é o do teste: pede o custo por pedido das campanhas e o que conferir antes de mexer na verba, sem entregar regra de cálculo. Se você operar mais de uma conta, substitua o nome das campanhas no lugar dos colchetes e mantenha o resto da frase.

```
Calcule o custo por pedido de cada campanha e diga o que preciso conferir antes de eu alterar a verba.
```

Fonte: <https://github.com/zernio-dev/madison>

## Erros comuns e cuidados

Os tropeços de instalação são conhecidos e têm causa clara. O comando de uma linha não instala para usuário de id diferente de 1000 no Linux, e a saída nesse caso é o clone. O script sem Node.js nem começa se faltarem bash, curl e tar. O Windows fora do WSL simplesmente não roda o projeto, que é suportado em Mac, Linux e Windows em WSL. E para responder no terminal com o comando de uma linha é preciso incluir a flag --terminal.

Segurança do agente merece atenção antes da primeira varredura: o Madison tem shell. Com Docker, ele roda como um usuário Linux próprio, sem as suas chaves. Sem Docker, roda como você, e a documentação manda ler o arquivo docs/user/agent-user.md antes desse modo. No Linux, use usuário normal com permissão de Docker e mantenha o root fora desse processo. Chave de API entra em arquivo, nunca em comando, histórico do shell ou conversa de chat.

Automatizar tem custo e risco próprios. A regra que muda anúncio sem pedir continua valendo na conta Zernio depois de desinstalar o app, e uma resposta apressada na desinstalação deixa orçamento se mexendo sozinho. Problema de segurança não se reporta por issue nem por discussão: o caminho declarado é o SECURITY.md do repositório.

São fatos, com fonte no repositório: versão mínima de Docker e Compose, Node.js 20 para o comando npm, plataformas suportadas, periodicidade das varreduras, existência de staging, do botão único e das rotas de instalação. É hipótese, e continua com você: quanto de economia a leitura horária vai trazer para a sua conta, o que depende de histórico, de verba e de temporada, e não tem número publicado para comparar. O README lista modelos de forma inconsistente entre os caminhos: Claude, Codex ou Gemini no prompt de instalação guiada, e Claude, OpenAI ou Gemini na nuvem e nos requisitos. Na dúvida, confirme na tela qual modelo você está conectando, porque a fatura é da sua chave.

Fonte: <https://github.com/zernio-dev/madison>

## Glossário

- Self-host: Rodar o aplicativo na sua própria máquina, com os containers subidos por você, em vez de usar o serviço na nuvem do fornecedor.
- Varredura (sweep): Leitura periódica das contas de anúncio. No Madison, as varreduras rodam a cada hora, a cada dia e a cada semana.
- Staging: Fila onde cada mudança de anúncio fica aguardando sua aprovação ou recusa, em vez de ser aplicada direto na conta.
- Regra automática: Regra que você liga para alterar anúncios sem pedir aprovação; é a única exceção ao staging e pausa em bloco com um botão.
- Rotina: Pedido escrito uma vez e executado em horário definido, que abre só as páginas dos sites nomeados nele e o site informado na configuração.
- Company brain: Pasta de conhecimento da empresa, com quem você é, o que vende, quem compra, as metas e a sua voz, usada pelo agente para escrever e propor.
- Zernio Ads API: Camada que conecta o Madison às contas de anúncio, descrita como uma API só para Google Ads, Meta Ads e outras redes.
- Compose: Ferramenta que sobe e organiza os vários containers do Madison juntos, a partir do arquivo de definição do projeto.
- Tag: Marca de versão no repositório git, escrita com v na frente, como v0.1.9.
- Clone: Cópia local do repositório, usada para ler e mudar o código.
- WSL: Ambiente Linux dentro do Windows; é a única forma de rodar o Madison em Windows.
- Npx: executador de pacotes npm, que roda o instalador do Madison sem instalação global, exigindo Node.js 20 ou mais novo.

Fonte: <https://github.com/zernio-dev/madison>

## Plano de 7 dias

As sete tarefas abaixo só repartem os passos que já existem nesta apostila. Um dia por etapa, sem pular a conferência.

- Dia 1: Confira o id do usuário, valide Docker 28 com Compose 2.26 e suba o Madison pelo comando de uma linha.
- Dia 2: Rode a conferência do que subiu, no status do pacote ou na lista de containers do Docker depois do script, e informe login da Zernio, nome da empresa e modelo, com a chave em arquivo.
- Dia 3: Peça o link de login ao agente, conecte Google Ads e Meta Ads escolhendo você mesmo as contas e leia o histórico que o Madison trouxer.
- Dia 4: Monte a brain na página Brain, lendo e confirmando cada arquivo rascunhado; se preferir a porta de fora, rode a skill do Claude Code numa pasta vazia e importe o zip.
- Dia 5: Escreva o pedido de custo por pedido no chat, confira o cálculo aberto e transforme esse mesmo pedido em rotina agendada, nomeando as páginas que ela pode abrir.
- Dia 6: Trabalhe a fila de staging aprovando e recusando e, se ligar regra automática, ligue uma só, com valor pequeno, e leia o registro depois.
- Dia 7: Rode o teste dos dois números e compare as duas campanhas; se decidir sair, desinstale respondendo com atenção à pergunta sobre regra ligada.

Fonte: <https://github.com/zernio-dev/madison>

## Para onde ir depois

- Abra docs/user/self-hosting.md no repositório para o setup de Docker, atualização, backup e o que o agente pode fazer.
- Leia docs/user/check-defaults.md para conhecer cada check das varreduras, o seu valor padrão e a configuração que muda esse valor.
- Percorra o AGENTS.md para entender as pastas do projeto, rodar as peças sem Docker e testar cada parte, seja você ou um agente lendo.
- Rode hoje o teste dos dois números nas duas campanhas conectadas e anote qual delas está mais cara por pedido.
- Escolha o número das suas campanhas que você ainda descobre tarde demais, escreva a rotina que vigia esse número e deixe a aprovação das mudanças com você.

Fonte: <https://github.com/zernio-dev/madison>

## Além do vídeo

- A entrada na nuvem, em app.madison.sh, pede login com a Zernio e sua própria chave de API, com a vantagem declarada de não instalar nada.
- Os nomes Madison e Zernio e seus logos são trademarks da Zernio e ficam fora da licença Apache-2.0; o TRADEMARK.md diz o que você pode fazer com eles.
- O código de terceiros usado pelo projeto está listado no THIRD_PARTY_NOTICES.md.
- Problema de segurança não deve virar issue nem discussão no repositório: o caminho declarado é o SECURITY.md.
- Docs/user/check-defaults.md documenta cada check, o seu default e a configuração que o altera.
- A página do repositório mostra 0 watching ao lado das 220 estrelas e dos 28 forks.
- O README traz um prompt de instalação guiada por agente, para colar no Claude Code, no Codex ou no Gemini CLI, seguindo os passos do AGENTS.md.
- No Claude Code, a instalação via npm está marcada como depreciada frente aos métodos recomendados, que incluem script, Homebrew, PowerShell e WinGet.
- O Claude Code também pode ser usado na IDE ou marcando @claude no GitHub, com documentação oficial em code.claude.com.
- A Anthropic declara salvaguardas de privacidade no Claude Code: retenção limitada para dados sensíveis, acesso restrito aos dados de sessão e política contra uso do feedback para treino de modelo.
- A página de releases registra o primeiro release do projeto.
- O projeto tem site em www.madison.sh e imagem Docker pública em ghcr.io/zernio-dev/madison-web.
