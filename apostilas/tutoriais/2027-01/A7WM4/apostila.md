# Claude Code abre a fila de cortes com cache de prompt

_2027-01-02 · tutorial_

O Claude Code tem um comando que levanta o gasto com a API do Claude dentro do seu projeto e propõe os cortes um de cada vez. Esta apostila leva você da instalação até a decisão do último corte, com cada comando pronto para copiar. Você vai aprender a ler onde o gasto se concentra, pedir cache de prompt com um único pedido e avaliar se o processamento em lote cabe no seu fluxo. Cache de prompt e processamento em lote estão entre as mudanças que reduzem custo sem alterar a qualidade das respostas, segundo a documentação. Depois de ler, você consegue rodar o levantamento no seu próprio projeto e decidir, corte por corte, entre aplicar, adaptar ou adiar.

## O que você terá no fim

![Da conferência manual do gasto ao perfil e à lista de propostas de corte no projeto.](figuras/01-o-que-voce-tera-no-fim.png)

_Da conferência manual do gasto ao perfil e à lista de propostas de corte no projeto._

Ao terminar este tutorial, você terá uma sessão do Claude Code aberta dentro do projeto certo, um perfil de onde o gasto com a API se concentra e uma lista de propostas de corte com uma decisão sua para cada uma. O caminho completo vai do terminal aberto até o registro da última decisão, e cada etapa tem um resultado observável para você saber que deu certo.

Este levantamento serve para quem mantém um produto que usa a API do Claude. Conferir o gasto na mão exige abrir a conta e comparar uso trecho por trecho, um trabalho lento e fácil de abandonar. Dentro do projeto, o comando examina onde o gasto se concentra e propõe os cortes, um por vez, para que a decisão parta de uma medição em vez de um palpite.

O ganho prático é separar duas coisas que costumam se misturar: economias que não mexem na qualidade das respostas, como cache de prompt e processamento em lote, e cortes que exigem uma avaliação sua antes de entrar. Você aplica as primeiras com segurança e decide as demais com o efeito de cada uma explicado antes.

Fonte: <https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence>

## Como isso funciona

O Claude Code é uma ferramenta de código agêntica que vive no terminal e entende o código do diretório em que você a abre. Agêntica quer dizer que ela executa tarefas no próprio ambiente, alterando o projeto, em vez de apenas responder texto. Os pedidos são feitos em linguagem natural: ela executa tarefas rotineiras, explica código complexo e lida com fluxos de git. Além do terminal, também funciona numa IDE e marcando @claude no GitHub, mas o caminho deste tutorial é o terminal.

Uma skill é um conjunto de capacidades prontas para um tipo de tarefa, e a skill claude-api cobre o trabalho com a API do Claude. É dela que sai o comando /claude-api cost-optimize, que analisa o gasto com a API dentro do projeto aberto e propõe as mudanças uma de cada vez.

O resultado do comando é um perfil: ele mostra em que partes do projeto o gasto com a API acontece. Com esse perfil na mão, o corte ganha um ponto de partida concreto. As propostas vêm uma de cada vez, e seguir essa ordem mantém o efeito de cada mudança separado, em vez de misturado, o que facilita saber o que funcionou.

Fonte: <https://github.com/anthropics/claude-code>

## Dois cortes que não alteram a qualidade

![O processamento em lote, a Batch API da Anthropic, corta o custo em 50%.](figuras/03-dois-cortes-que-nao-alteram-a-qualidade.png)

_O processamento em lote, a Batch API da Anthropic, corta o custo em 50%._

Cache de prompt é o reaproveitamento de trechos do prompt que já foram processados, para que a API não reprocesse o mesmo conteúdo a cada chamada. Imagine que o seu sistema envia sempre as mesmas instruções longas junto de cada pergunta: com o cache, essa parte fixa deixa de ser cobrada como conteúdo novo a cada vez. Segundo a documentação, essa economia não muda a qualidade das respostas, e a skill claude-api adiciona cache a uma integração existente a partir de um único pedido.

O processamento em lote, a Batch API da Anthropic, corta o custo. Só a parte que roda em lote recebe esse desconto; ele não autoriza concluir que a conta inteira do projeto vai cair na mesma proporção.

O lote cabe em fluxos que podem esperar, como tarefas acumuladas que não precisam de resposta na hora. Já um sistema que responde ao usuário em tempo real não pode esperar pelo lote a cada resposta, e nesse caso o lote fica para depois. Avaliar esse encaixe antes de pedir a mudança é parte do tutorial.

Fonte: <https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence>

## Antes de começar

Você precisa de uma máquina com terminal, do projeto que usa a API do Claude acessível nessa máquina e do Claude Code instalado. O repositório oficial indica Node.js 18+ como requisito. Para o levantamento em si, nada mais precisa ser baixado: a skill claude-api já vem no Claude Code.

Se o Claude Code ainda não está instalado, use a seção do seu sistema operacional a seguir. Quem já tem a ferramenta instalada e configurada pode ir direto ao passo a passo. A documentação oficial fica em code.claude.com/docs, com páginas de overview e setup para detalhes do ambiente.

Fonte: <https://github.com/anthropics/claude-code>

## Instalação no macOS ou Linux

No terminal, rode o comando abaixo, que é o método de instalação recomendado pelo repositório oficial para macOS e Linux. Ao terminar, o Claude Code fica disponível para ser chamado com o comando claude, que aparece no passo a passo.

```
curl -fsSL https://claude.ai/install.sh | bash
```

Fonte: <https://github.com/anthropics/claude-code>

## Instalação no Windows

No PowerShell, rode o comando abaixo, o método recomendado pelo repositório oficial para Windows. Concluída a instalação, o Claude Code pode ser aberto com o comando claude dentro da pasta do projeto.

```
irm https://claude.ai/install.ps1 | iex
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo

Os passos partem do ambiente pronto: Claude Code instalado e projeto acessível. Os comandos citados aqui têm blocos próprios nas seções seguintes, prontos para copiar.

1. Abra o terminal no diretório do projeto que usa a API do Claude. O Claude Code trabalha com o código do diretório em que você o abre, então, se o gasto vem de um sistema específico, entre justamente nele. Quando o caminho mostra a pasta do seu projeto, esse passo está pronto.
2. Na pasta do projeto, rode claude, o comando da seção seguinte. A interface do Claude Code aparece no terminal, pronta para receber pedidos em linguagem natural.
3. No prompt do Claude Code, digite /claude-api cost-optimize, o comando do bloco próprio adiante. O comando começa a análise do gasto com a API no projeto aberto.
4. Na resposta do comando, veja em que partes do projeto o gasto se concentra. Você sai deste passo com o perfil do gasto na mão, o ponto de partida para os cortes.
5. Siga as propostas na ordem em que o comando as apresenta, uma mudança de cada vez, lendo o que cada uma muda no projeto antes de aplicar. Quando uma mudança estiver resolvida, passe para a próxima da lista.
6. Peça o cache de prompt com a linha /claude-api add prompt caching to this integration, no bloco próprio, e acompanhe a alteração que o Claude Code fizer no projeto. Essa economia não muda a qualidade, segundo a documentação.
7. Avalie se o processamento em lote cabe no seu fluxo. Se couber, peça ao Claude Code para aplicar; se não couber, deixe para depois.
8. Para cada corte seguinte, peça ao Claude Code que explique o efeito antes de decidir e compare o efeito com a economia prometida. Escolha uma saída, aplicar, adaptar ou adiar, e registre a decisão na conversa. O passo fecha quando toda a lista tiver um destino, mesmo que parte fique para depois.

Fonte: <https://platform.claude.com/cookbook/cost-optimization-cost-optimization>

## Abrir o Claude Code no projeto

Com o terminal já dentro da pasta do projeto, rode o comando abaixo. Ele abre a interface do Claude Code no terminal, pronta para receber pedidos em linguagem natural. É essa sessão que os passos seguintes usam.

```
claude
```

Fonte: <https://github.com/anthropics/claude-code>

## Rodar o levantamento de gasto

Digite a linha abaixo no prompt do Claude Code e deixe a ferramenta trabalhar. O comando analisa o gasto com a API dentro do projeto aberto, mostra em que partes o gasto se concentra e propõe as mudanças uma de cada vez. O autor do post recomenda rodar esse comando para cortar o gasto com a API do Claude.

```
/claude-api cost-optimize
```

Fonte: <https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence>

## Pedir o cache de prompt

Este pedido, digitado no prompt do Claude Code, faz a skill claude-api adicionar cache a uma integração existente a partir de um único pedido. Depois de enviá-lo, acompanhe a alteração que o Claude Code fizer no projeto. Para o autor do post, essa economia não altera a qualidade das respostas.

```
/claude-api add prompt caching to this integration
```

Fonte: <https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence>

## Exemplo completo

Imagine que você mantém um sistema de atendimento que responde a clientes usando a API do Claude, e quer gastar menos sem piorar as respostas. Abra o terminal na pasta desse sistema e rode claude. Com a sessão aberta, digite /claude-api cost-optimize no prompt e leia a resposta: ela mostra em que partes do projeto o gasto se concentra.

Suponha que o perfil aponte as chamadas de atendimento como a parte que mais consome. Siga as propostas uma de cada vez. Peça o cache de prompt com a linha /claude-api add prompt caching to this integration e acompanhe a alteração no projeto; essa mudança não altera a qualidade das respostas, para o autor do post.

Agora avalie o lote. Se parte do trabalho do sistema puder esperar, como tarefas acumuladas que não exigem resposta imediata, o processamento em lote cabe ali, citado pelo autor do post entre as mudanças que não mexem na qualidade. As respostas ao vivo do atendimento não podem esperar pelo lote, então essa parte fica de fora do lote. Para cada corte restante da lista, peça ao Claude Code que explique o efeito, compare com a economia prometida e registre a decisão: aplicar, adaptar ou adiar.

Fonte: <https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence>

## Teste de pronto

Antes de aplicar qualquer corte, leia o que ele muda no projeto e pergunte ao Claude Code se ele mexe na qualidade. Os itens abaixo são verificáveis na própria sessão e dizem se o tutorial chegou ao fim sem corte aplicado às cegas.

- [ ] O caminho mostrado no terminal aponta para a pasta do projeto que consome a API.
- [ ] A interface do Claude Code apareceu no terminal e aceita pedidos em linguagem natural.
- [ ] O comando de otimização rodou e a resposta mostra em que partes do projeto o gasto se concentra.
- [ ] Depois do pedido de cache, você acompanhou a alteração que o Claude Code fez no projeto.
- [ ] Antes de cada corte aplicado, você leu o que ele muda e perguntou ao Claude Code se afeta a qualidade.
- [ ] Cada proposta da lista tem uma decisão registrada na conversa: aplicar, adaptar ou adiar.

Fonte: <https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence>

## Erros comuns e cuidados

- Rodar o comando fora do projeto é o erro de partida mais fácil de cometer: a análise acontece dentro do projeto aberto, então o diretório errado leva ao código errado. Confira o caminho no terminal antes de começar.
- A instalação via npm está marcada como deprecated no repositório oficial, que avisa para usar os métodos recomendados. Se você instalou por npm no passado, prefira o método recomendado nas próximas instalações.
- O lote é uma das mudanças sem custo de qualidade apontadas pelo autor do post. Não aplique o lote a partes do sistema que precisam de resposta imediata.
- O corte de 50% vale para o processamento em lote, segundo a documentação. Ele não é uma promessa de redução sobre o total da conta, e sim sobre o que roda nesse modo.
- Aplique uma mudança de cada vez. Com várias mudanças juntas, o efeito de cada uma fica misturado e você perde a capacidade de saber o que funcionou.
- Cache de prompt e processamento em lote são as mudanças que a documentação aponta sem custo de qualidade. Para qualquer outro corte, leia o que ele altera e pergunte ao Claude Code se mexe na qualidade antes de aplicar.
- Ao usar o Claude Code, a Anthropic coleta feedback, que inclui dados de uso como aceite ou rejeição de código, dados da conversa associada e o feedback enviado pelo comando /bug. A empresa diz aplicar salvaguardas: períodos de retenção limitados para dados sensíveis e acesso restrito aos dados de sessão. Há também políticas contra o uso do feedback para treinar modelos.

Fonte: <https://github.com/anthropics/claude-code>

## Reportar problemas

Se algo falhar durante o tutorial, o comando abaixo reporta o problema diretamente dentro do Claude Code. O repositório oficial também aceita issues em https://github.com/anthropics/claude-code/issues.

```
/bug
```

Fonte: <https://github.com/anthropics/claude-code>

## Glossário

- Claude Code: Ferramenta de código agêntica da Anthropic que roda no terminal, entende o código do projeto e recebe pedidos em linguagem natural.
- Ferramenta agêntica: Programa que executa tarefas no próprio ambiente, como alterar arquivos do projeto, em vez de apenas responder texto.
- API: Interface pela qual um programa pede serviços a outro; aqui, o seu sistema envia requisições ao Claude e recebe as respostas.
- Prompt: O texto enviado ao modelo numa requisição, com as instruções e o contexto da tarefa.
- Cache de prompt: Reaproveitamento de trechos do prompt já processados, que reduz o custo sem alterar a qualidade das respostas, segundo a documentação.
- Processamento em lote (Batch API): modo da Anthropic de processar requisições em lote, sem alterar a qualidade, segundo o autor do post.
- Skill: Conjunto de capacidades prontas que o Claude Code já traz para um tipo de tarefa, como a skill claude-api para trabalhar com a API do Claude.
- Terminal: Programa onde se digitam comandos de texto; é onde o Claude Code roda neste tutorial.
- Deprecated: Prática marcada como desaconselhada por quem mantém o projeto, como a instalação via npm.

Fonte: <https://github.com/anthropics/claude-code>

## Plano de 7 dias

![O plano de 7 dias reparte os passos do tutorial em uma sessão curta por dia.](figuras/16-plano-de-7-dias.png)

_O plano de 7 dias reparte os passos do tutorial em uma sessão curta por dia._

O plano reparte os passos do tutorial em uma semana, no ritmo de uma sessão curta por dia.

- Dia 1: Confira os requisitos, Node.js 18+ e terminal, e, se o Claude Code não estiver instalado, rode o comando recomendado para o seu sistema.
- Dia 2: Abra o terminal no diretório do projeto que usa a API do Claude e rode claude para abrir a sessão.
- Dia 3: Digite /claude-api cost-optimize no prompt do Claude Code e leia em que partes do projeto o gasto se concentra.
- Dia 4: Peça o cache de prompt com a linha /claude-api add prompt caching to this integration e acompanhe a alteração no projeto.
- Dia 5: Avalie se o processamento em lote cabe no fluxo; se couber, peça ao Claude Code para aplicar, e se não couber, deixe para depois.
- Dia 6: Siga as propostas restantes uma a uma, peça ao Claude Code a explicação do efeito de cada corte e registre aplicar, adaptar ou adiar.
- Dia 7: Percorra o teste de pronto e confirme que cada corte foi lido antes de aplicar e que toda a lista tem uma decisão registrada.

Fonte: <https://platform.claude.com/cookbook/cost-optimization-cost-optimization>

## Para onde ir depois

- Rode o levantamento no projeto que mais consome API na sua rotina, antes de mexer em prompts.
- Retome as propostas que você adiou e decida cada uma com a explicação de efeito do Claude Code ao lado.
- Consulte a documentação oficial em code.claude.com/docs, com as páginas de overview e setup, para aprofundar o ambiente.
- Acompanhe o repositório oficial em https://github.com/anthropics/claude-code para novidades da ferramenta.

Fonte: <https://github.com/anthropics/claude-code>

## Além do vídeo

- Instalação alternativa via Homebrew no macOS/Linux: brew install --cask claude-code.
- Instalação alternativa via WinGet no Windows: winget install Anthropic.ClaudeCode.
- A instalação via npm (npm install -g @anthropic-ai/claude-code) segue listada no repositório, marcada como deprecated.
- Os plugins da Anthropic para o Claude Code são desenvolvidos no repositório claude-plugins-official.
- O repositório aponta as políticas de uso de dados e os termos comerciais de serviço para os detalhes completos de privacidade.
