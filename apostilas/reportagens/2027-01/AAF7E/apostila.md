# Claude e Antigravity, da Google, dividem o trabalho numa pasta só

_2027-01-02 · reportagem_

Esta apostila ensina a fazer o Claude e o Antigravity, da Google, trabalharem juntos na mesma pasta do seu computador, com o contexto do projeto guardado em arquivos locais. Você vai entender o método da pasta de projeto, a ponte por linha de comando entre os dois agentes e o T3 Code, um aplicativo gratuito de código aberto que reúne vários agentes. Depois de ler, você consegue montar a pasta, configurar os dois agentes, dividir o trabalho por consumo de tokens e rodar uma tarefa em cadeia em que um escreve e o outro confere. O Antigravity já vem incluso no Google AI Pro, então quem assina esse plano não paga mensalidade extra por ele.

## O contexto

Um agente de IA é um programa que recebe uma tarefa e trabalha dentro de uma pasta do seu computador, lendo e escrevendo os arquivos do projeto ali. Quem usa esses agentes no dia a dia esbarra num problema simples: cada pedido de trabalho feito num chat novo começa do zero, sem o contexto da tarefa anterior. As decisões, os arquivos e o histórico ficam presos na conversa que terminou.

Um redator de IA do Android Police, que divide a maior parte do trabalho entre o Claude e o Antigravity, publicou em 27 de dezembro de 2026 o método que usa para resolver isso. Ele parou de abrir um chat novo para cada demanda e passou a organizar o trabalho por pastas de projeto no próprio computador. Com o contexto guardado em arquivos, dois agentes diferentes conseguem atuar sobre o mesmo projeto e continuar de onde o outro parou.

A ideia central é tratar a pasta como o lugar onde o conhecimento do projeto mora. O modelo de IA vira uma peça substituível: quem muda é o programa que lê os arquivos, e o material de trabalho permanece no mesmo lugar.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## O método da pasta de projeto

No método descrito pelo Android Police, cada categoria de trabalho ganha uma pasta de projeto no computador. Dentro dela ficam todos os documentos e arquivos necessários para executar aquela tarefa. Os arquivos MD (textos em Markdown), as ferramentas, a memória, os benchmarks e os testes evoluem junto com o projeto, então a pasta cresce e se atualiza a cada trabalho concluído.

O contexto, assim, é construído localmente. Qualquer IA com acesso a esses arquivos consegue retomar o serviço a partir do último trabalho, porque as instruções e o histórico estão na pasta, e não dentro de uma conversa de um serviço específico. É isso que permite alternar entre o Claude e o Antigravity sem reexplicar o projeto a cada troca.

Para quem trabalha com prazos e tarefas repetidas, a consequência prática é que a configuração do projeto se paga ao longo do tempo. A pasta montada uma vez serve para o agente de hoje e para o de amanhã, mesmo que sejam de empresas diferentes.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## Por que não depender de um só modelo

Preços e termos de serviço podem mudar a qualquer momento, e ficar preso a um único provedor deixa você sem alternativa quando isso acontece. Manter o contexto em arquivos locais preserva a liberdade de trocar de modelo quando o preço subir ou as condições piorarem.

Os modelos também são treinados de jeitos diferentes, e cada um rende melhor em um tipo de tarefa. O Claude se destaca em código; o Gemini trabalha melhor montando contexto a partir do seu Google Drive. Escolher o modelo certo para cada parte do trabalho aproveita essas forças em vez de forçar um único assistente a fazer tudo.

O método de pastas não se limita aos dois agentes do relato: ele também funciona com o ChatGPT. Um exemplo do próprio redator mostra o uso combinado dos três: ele pediu ao ChatGPT, ao Gemini e ao Claude que transformassem suas metas de 2027 em um plano real, usando mais de um modelo na mesma tarefa.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## Antigravity, o agente da Google

O Antigravity é o agente de IA da Google e vem incluso no Google AI Pro. Quem já assina esse plano não paga mensalidade extra por ele, o que reduz o custo de montar um fluxo com dois agentes: a segunda peça já está dentro de uma assinatura existente.

O relato do Android Police descreve o Antigravity como capaz de fazer tudo o que o Claude faz. Essa é a avaliação de quem usa os dois no próprio trabalho, e vale como ponto de partida para os seus próprios testes, com as suas tarefas.

O site oficial do produto é antigravity.google, e é lá que fica a página de instalação usada no método de ligação com o Claude.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## A ponte por linha de comando entre o Claude e o Antigravity

![A CLI liga o Claude ao Antigravity; os papéis de delegar e revisar são intercambiáveis.](figuras/05-a-ponte-por-linha-de-comando-entre-o-cla.png)

_A CLI liga o Claude ao Antigravity; os papéis de delegar e revisar são intercambiáveis._

CLI é a sigla para interface de linha de comando: o jeito de operar um programa digitando comandos de texto no terminal, em vez de clicar numa janela. No método do relato, uma estrutura de CLI liga o Claude ao Antigravity: o Claude delega tarefas e escreve os trabalhos para a IA da Google, e depois pode conferir o resultado ou pedir que o Antigravity confira o trabalho do Claude.

Os papéis são intercambiáveis. Pode ser o Claude que delega e o Antigravity que revisa, ou o contrário. O jeito mais rápido de montar essa ligação é pedir ao próprio Claude que encontre o comando de instalação no site do Antigravity (antigravity.google). Você roda esse comando no terminal e, quando for pedido, entra na sua conta Google. Depois disso, a ligação entre os dois deve estar pronta.

O relato afirma que o método é totalmente legal em dezembro de 2026 e que o redator o usa há quase três semanas. Ainda assim, ele mantém o fluxo principal no app do Claude, porque tem vários artefatos com ferramentas visuais no trabalho. A linha de comando é uma alternativa para quem quer a delegação automática entre os dois agentes, e o app continua uma opção válida para quem depende de recursos visuais.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## T3 Code: um painel para vários agentes

Para amarrar vários agentes de uma vez, existe o T3 Code, um aplicativo gratuito e de código aberto que se descreve como um painel de controle para agentes de código, como o Claude Code e o Codex. Ele roda os agentes na sua máquina e oferece uma interface única: você começa uma conversa no computador e aprova o próximo passo pelo celular. O uso dos agentes continua pela sua assinatura existente ou por chave de API.

Segundo o relato do Android Police, o T3 Code permite encadear agentes de IA e passar tarefas de um para o outro, e funciona melhor que o método CLI para algumas pessoas. Há aplicativo de desktop para macOS, Windows e Linux em t3.codes/download, aplicativo para iPhone na App Store, para Android no Google Play e uma versão web em app.t3.codes.

A licença do repositório é MIT, mas ela cobre apenas o código-fonte. A marca, o nome T3 Code, os logos e os ícones pertencem à T3 Tools, Inc.: quem fizer um fork público ou redistribuir uma versão precisa usar identidade própria e deixar explícito que o projeto não é oficial nem afiliado à empresa.

Fonte: <https://github.com/pingdotgg/t3code>

## Instalar o T3 Code no macOS ou Linux

O repositório oficial oferece um comando de instalação pelo terminal, que instala o comando t3 na máquina. Cole a linha abaixo no terminal do macOS ou do Linux e execute; ao terminar, o comando t3 fica disponível para iniciar o aplicativo. Quem preferir uma instalação gráfica pode baixar o aplicativo de desktop em t3.codes/download; a documentação do projeto também cobre gerenciadores de pacotes, WSL e AppImage.

```
curl -fsSL https://t3.codes/install.sh | sh
```

Fonte: <https://github.com/pingdotgg/t3code>

## Instalar o T3 Code no Windows

No Windows, o repositório indica executar o comando abaixo no PowerShell. Ele faz o mesmo papel do instalador do macOS e do Linux: deixa o comando t3 pronto para uso.

```
irm https://t3.codes/install.ps1 | iex
```

Fonte: <https://github.com/pingdotgg/t3code>

## Testar o T3 Code sem instalar

Para experimentar uma única vez sem instalar nada, o repositório oferece o comando abaixo. Ele é útil para conhecer a interface antes de decidir pela instalação definitiva.

```
npx t3 @latest
```

Fonte: <https://github.com/pingdotgg/t3code>

## Iniciar o servidor e conectar seu agente

Depois de instalado, execute o comando abaixo: ele inicia o servidor do T3 Code e abre o aplicativo web. Na máquina onde está o seu código, escolha Set up na página de boas-vindas ou abra Settings → Providers para conectar um agente. Entre com a sua conta de um agente, abra uma pasta e inicie uma nova conversa. A partir daí, os agentes rodam na sua máquina e podem ser acompanhados pelo computador ou pelo celular.

```
t3
```

Fonte: <https://github.com/pingdotgg/t3code>

## Como funciona na prática

No exemplo do relato, a pasta era de um projeto de edição de vídeo, e o Claude e o Antigravity trabalhavam juntos nos arquivos dela. Uma das IAs, escolhida entre os modelos mais fortes, fez a configuração inteira: montou as ferramentas, as regras, os processos e o contexto do projeto. Em seguida, a outra IA foi apresentada à mesma pasta e recebeu o pedido de ler os arquivos para seguir o mesmo processo. Com isso, as duas passaram a trabalhar no mesmo projeto, cada uma pelo seu próprio aplicativo.

Imagine que você tem uma tarefa que repete toda semana. Você cria uma pasta só para ela, coloca ali os documentos necessários e deixa um modelo forte montar a estrutura inicial. Depois, apresenta a pasta ao segundo agente e roda uma tarefa em cadeia: um escreve e o outro confere. O resultado esperado é receber o trabalho já revisado, sem precisar reexplicar o contexto na troca.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## Linha do tempo

- Cerca de três semanas antes da publicação do relato (dezembro de 2026): o redator passa a usar o método CLI que liga o Claude ao Antigravity no próprio trabalho.
- Dezembro de 2026: O método de ligação por CLI é descrito como totalmente legal nessa data, segundo o relato.
- 27 de dezembro de 2026: o Android Police publica o relato com o método de pastas de projeto e a ponte entre o Claude e o Antigravity.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## Quem ganha e quem perde

Quem já assina o Google AI Pro larga na frente: o Antigravity está incluso no plano, então montar o fluxo com dois agentes não acrescenta uma mensalidade. Quem guarda o contexto em arquivos locais também ganha, porque pode trocar de modelo quando quiser e até migrar para um modelo local no futuro, possibility que o próprio redator cita como razão para manter os backups.

Do outro lado, quem depende de um único modelo fica exposto a mudanças de preço e de termos de serviço sem ter para onde ir. E quem tem um fluxo cheio de artefatos com ferramentas visuais perde conforto ao migrar tudo para a linha de comando; foi por isso que o redator manteve o trabalho principal no app do Claude.

No caso do T3 Code, a ferramenta em si é gratuita e de código aberto, e aproveita a assinatura de agente que você já tem. O custo do uso dos modelos continua existindo, pela assinatura ou pela chave de API; o que o aplicativo elimina é pagar por mais uma camada de software para controlá-los.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## O que ainda não se sabe

- A descrição de que o Antigravity faz tudo o que o Claude faz é a avaliação de quem escreveu o relato; teste com as suas próprias tarefas antes de transferir todo o seu trabalho.
- A vantagem do T3 Code sobre o método CLI vale para algumas pessoas, segundo o relato; o melhor caminho depende do seu fluxo, sobretudo se você usa artefatos com ferramentas visuais.
- A legalidade do método CLI é afirmada para dezembro de 2026. Preços e termos de serviço podem mudar a qualquer momento, então releia os termos dos serviços antes de montar o fluxo.
- Não entregue a mesma tarefa aos dois agentes ao mesmo tempo. Defina uma hierarquia entre dois ou três modelos e divida o trabalho pelo consumo de tokens.
- O fluxo exige um PC sempre ligado, ou pelo menos conectado à internet quando estiver ligado; sem isso, os agentes não conseguem trabalhar na pasta.
- Faça backup semanal dos projetos, como o redator faz no NAS e no Google Drive, para não perder o contexto construído nas pastas.
- Antes de confiar o trabalho inteiro à cadeia, rode uma tarefa de teste em que um agente escreve e o outro confere, e leia o resultado revisado com atenção.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## O que você pode fazer

![Os passos para montar a pasta de projeto e dar aos dois agentes acesso a ela.](figuras/15-o-que-voce-pode-fazer.png)

_Os passos para montar a pasta de projeto e dar aos dois agentes acesso a ela._

1. Escolha uma tarefa que você repete toda semana e crie uma pasta de projeto só para ela no seu computador, com os documentos e arquivos necessários; o resultado é um lugar único onde o contexto daquela tarefa fica guardado.
2. Em um PC que fique sempre ligado, ou ao menos conectado à internet quando estiver ligado, instale os apps do Claude e do Antigravity no desktop e dê aos dois acesso a essa mesma pasta; a partir daí, os dois conseguem trabalhar dentro dela.
3. Peça a um dos modelos mais fortes que faça a configuração inteira da pasta, montando regras, processos e contexto do projeto; ao terminar, a pasta deve conter a estrutura que orienta o trabalho.
4. Apresente a mesma pasta à outra IA e peça que ela leia os arquivos para seguir o mesmo processo; o resultado esperado é os dois agentes aptos a trabalhar no mesmo projeto, cada um pelo seu app.
5. Defina a hierarquia entre os modelos e divida as tarefas pelo consumo de tokens, sem entregar o mesmo trabalho aos dois ao mesmo tempo.
6. Para a ponte por linha de comando, peça ao Claude que encontre o comando de instalação no site do Antigravity (antigravity.google), rode esse comando no terminal e entre com a sua conta Google quando for pedido; a ligação entre os dois deve estar pronta.
7. Rode uma tarefa em cadeia: um agente escreve e o outro confere. Se o trabalho voltar revisado, a ponte está funcionando; inverta os papéis numa segunda rodada para comparar.
8. Faça backup semanal das pastas de projeto no NAS e no Google Drive, para manter o contexto a salvo e preservar a opção de migrar para um modelo local no futuro.

Fonte: <https://www.androidpolice.com/how-i-work-between-claude-chatgpt-and-gemini-without-losing-context/>

## Glossário

- Agente de IA: Programa que recebe uma tarefa e trabalha dentro de uma pasta do computador, mexendo nos arquivos do projeto.
- CLI: Sigla para interface de linha de comando; jeito de operar um programa digitando comandos de texto no terminal.
- Tokens: As pequenas partes de texto que a IA processa; o consumo delas serve de critério para dividir o trabalho entre modelos.
- Contexto: As informações que a IA precisa para entender a tarefa; neste método, ficam guardadas nos arquivos da pasta do projeto.
- Arquivos MD: Arquivos de texto em Markdown, um formato simples de escrita com marcações leves.
- Benchmarks: Testes de referência usados para medir e comparar desempenho.
- NAS: Aparelho de armazenamento conectado à rede, usado para guardar cópias dos arquivos.
- Artefatos: Os produtos que a IA gera no trabalho, como documentos e peças com ferramentas visuais.
- Código aberto: Software cujo código-fonte é público e pode ser estudado e modificado.
- Licença MIT: Licença de código aberto que cobre o código-fonte, mas não concede direitos sobre a marca do projeto.
- Google AI Pro: Plano de assinatura da Google que inclui o Antigravity.
- Modelo local: Modelo de IA que roda no seu próprio computador, em vez de num serviço na nuvem.

## Para onde ir depois

- Comece pela tarefa semanal que você escolheu: monte a pasta, deixe um agente escrever e o outro conferir, e inverta os papéis numa segunda rodada para sentir a diferença entre os modelos.
- Se quiser controlar mais agentes num lugar só, instale o T3 Code pelo site t3.codes/download ou pelos comandos desta apostila, usando a assinatura de agente que você já tem.
- Mantenha o backup semanal das pastas e acompanhe os termos dos serviços que você usa, porque preço e condições podem mudar.
- A instalação oficial do Antigravity fica em antigravity.google, e a documentação completa do T3 Code está no repositório github.com/pingdotgg/t3code.

## Além do vídeo

- O repositório do T3 Code exige que novas funcionalidades tenham uma discussão aprovada antes de serem desenvolvidas; pedidos de recurso vão para a área Ideas das discussões do projeto.
- Segundo as regras de contribuição do T3 Code, correções pequenas e focadas têm mais chance de serem aceitas, e quem quer contribuir deve ler o CONTRIBUTING.md antes de reportar um bug ou abrir um pull request.
- O projeto mantém um servidor no Discord para ajuda entre usuários, além de documentação para contribuidores com um guia de arquitetura e um runbook de desenvolvimento.
