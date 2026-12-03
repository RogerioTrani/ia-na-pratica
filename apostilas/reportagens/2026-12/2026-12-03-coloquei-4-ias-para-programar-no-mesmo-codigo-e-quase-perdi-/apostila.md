# Coloquei 4 IAs para programar no mesmo código (e quase perdi o projeto inteiro)

_2026-12-03 · reportagem_

Esta apostila explica o GuardianContext, ferramenta da IronStack para coordenar agentes de programação que trabalham no mesmo repositório Git. Você vai entender por que várias IAs na mesma árvore podem apagar trabalho uns dos outros e como o protocolo, a busca local, a auditoria e a conciliação de instruções reduzem esse risco. Também vai aprender a instalar a ferramenta, conciliar os arquivos CLAUDE.md e AGENTS.md e medir o consumo de tokens no seu próprio repositório. Ao final, você terá um roteiro de ações para testar tudo em um projeto real.

## O fato

A IronStack apresenta o GuardianContext, uma ferramenta que mantém memória, regras e coordenação para agentes de programação que trabalham no mesmo repositório Git. A página oficial informa a versão 0.1.22 e foi atualizada em 16/10/2026. O produto reúne um protocolo que fica no próprio Git, um CLI, um Desktop, uma busca local por trechos, uma auditoria de disciplina do repositório e um hook de pre-commit.

A origem é um problema concreto. Claude Code, Codex, Cursor e Kimi comitavam na mesma árvore de trabalho. Um comando git add -A levou para um commit um arquivo que pertencia a outra sessão. Um checkout -- apagou uma edição de quem ainda não tinha comitado. O resultado foram commits perdidos e horas de diagnóstico errado em um repositório real.

O próprio fabricante deixa claro o que a ferramenta não faz. O GuardianContext não inicia sessões de agentes, não oferece transporte MCP e não troca mensagens entre agentes. Cada agente continua rodando no próprio cliente, e a ferramenta organiza o contexto que eles compartilham pelo repositório.

## Por que isso importa

Um repositório Git tem uma área de preparo (o staging) e uma árvore de trabalho. Quando você edita um arquivo e ainda não faz commit, a mudança existe só na árvore de trabalho. Se duas pessoas trabalham em um projeto, cada uma sabe o que mexeu. Com agentes de IA, esse conhecimento some: cada sessão enxerga a árvore inteira, mas não sabe quais arquivos a sessão vizinha está editando.

O comando git add -A prepara todas as mudanças da árvore, inclusive as que não são suas. Já um checkout -- em arquivos descarta as edições não comitadas desses arquivos. Nenhum dos dois comandos é raro. O risco aparece quando várias ferramentas executam essas ações sem coordenação na mesma pasta.

O segundo custo é o contexto. Um agente lê instruções, decisões e o quadro de trabalho do projeto antes de abrir qualquer arquivo de código. No repositório de origem, esse quadro chegou a 245 KB, cerca de 66 mil tokens lidos em toda sessão. Token é a unidade que o modelo usa para ler e escrever texto. Como cada modelo tem uma janela de contexto limitada, 66 mil tokens de 200 mil representam 33% da janela ocupados antes de o trabalho começar.

## Protocolo no seu Git

![O protocolo no Git reúne router, wiki por tópico, registro de decisões e quadro de trabalh](figuras/03-protocolo-no-seu-git.png)

_O protocolo no Git reúne router, wiki por tópico, registro de decisões e quadro de trabalh_

O protocolo do GuardianContext fica dentro do repositório, em arquivos markdown versionados junto com o código. Ele tem um router, uma wiki organizada por tópico, o registro de decisões e o quadro de trabalho. Como esses arquivos entram no diff do pull request, quem revisa o código também enxerga as decisões que o orientaram.

Essa escolha evita uma segunda fonte de verdade fora do repositório. As regras e o histórico de decisões seguem o mesmo caminho do código: são criados em um branch, revisados e mesclados. O protocolo funciona offline, porque os dados ficam no seu git e na sua máquina.

Na prática, isso muda a forma de trabalhar. Para saber por que uma parte do sistema foi feita de certo jeito, o agente consulta uma decisão registrada, e não a memória de uma conversa anterior que já terminou.

## Busca local por trechos

A busca local usa um índice SQLite na sua máquina. Esse índice aceita busca textual e busca semântica multilíngue. SQLite é um banco de dados em um único arquivo, que roda sem servidor. Busca semântica encontra textos pelo sentido, e não só pela palavra exata.

O ponto principal é a entrega: o agente recebe apenas os trechos que respondem à pergunta, e não o documento inteiro. Isso reduz o volume de tokens lido a cada tarefa e evita que a janela de contexto seja gasta com texto que não serve para o momento.

O limite é que o ganho depende de a base estar organizada. Se o repositório tem uma wiki bem mantida, a busca local encontra o que precisa com pouco esforço. O valor da ferramenta aparece com mais força onde essa organização não existe ou envelhece.

## Auditoria e hook de pre-commit

A auditoria mede a disciplina do repositório. Ela aponta quadro de trabalho inchado, decisões sem status e claims vencidos. Claim é uma afirmação registrada no projeto com prazo de validade; quando o prazo passa sem revisão, a afirmação deixa de ser confiável.

O hook de pre-commit é uma verificação que roda antes de cada commit. Ele recusa o git add -A numa árvore compartilhada, que é justamente o comando que trouxe arquivos alheios no incidente. O fabricante diz que o hook não atrapalha merge.

Antes de confiar no hook, confira se ele está ativo no seu repositório. A configuração é feita seguindo o manual de operação, e a ferramenta não substitui a revisão do que vai para o commit.

## Conciliação entre CLAUDE.md e AGENTS.md

![Antes, a regra de segurança ficava em um arquivo só; depois, os dois arquivos apontam para](figuras/06-conciliacao-entre-claude-md-e-agents-md.png)

_Antes, a regra de segurança ficava em um arquivo só; depois, os dois arquivos apontam para_

Cada cliente lê o próprio arquivo de regras. O Claude Code lê CLAUDE.md. O Codex, o Cursor e outras ferramentas leem AGENTS.md. Se as regras de segurança e de contratos estiverem em só um dos arquivos, a outra família de ferramentas não as vê. No repositório medido, foi exatamente isso que aconteceu.

O comando de conciliação mostra, pasta por pasta, quais regras cada ferramenta deixa de ver. Depois, concilia os dois arquivos com um ponteiro entre marcadores. O conteúdo não é copiado de um arquivo para o outro, e nenhuma ferramenta precisa ser alterada.

Exemplo: a equipe usa o Claude Code para construir e o Codex para revisar. Se as regras estiverem só no CLAUDE.md, o revisor julga o código por um padrão diferente do que o construtor seguiu. Depois de conciliar os arquivos, os dois leem o mesmo contrato.

```
guardian instrucoes sync
```

## Revisão cruzada com a Claudex Loop

A Claudex Loop é uma skill aberta em que o Claude Code e o Codex se revezam. Um modelo planeja e constrói, e o outro revisa em uma sessão nova. Quem escreveu o código nunca aprova o próprio trabalho. A Claudex Loop é um projeto independente, de código aberto, sem relação comercial com a IronStack.

O problema desse fluxo é que cada revisão começa do zero. O comando guardian brief entrega, em algumas centenas de tokens, as regras da ferramenta, os trechos que respondem à tarefa e as decisões relacionadas. O resultado é colado na seção de contexto do PLAN.md antes de cada rodada.

Use --tool agents quando o Codex revisa e --tool claude quando o Claude Code revisa. O log de rodadas do plano também entra no índice local, e o auditor avisa quando esse log cresce além do orçamento, antes de virar um custo fixo em toda sessão.

```
guardian brief "descrição da tarefa" --tool agents --saida .guardian/brief.md
```

## Biblioteca de padrões de incidentes

A biblioteca traz 45 regras curadas a partir de incidentes reais de repositórios operados por várias IAs. Os temas são git compartilhado, deploy, testes e regras de acesso ao banco de dados.

Cada regra traz o caso que a originou e o comando para conferir se aquele problema está acontecendo no seu repositório. Isso transforma a regra em uma verificação concreta, e não em um aviso genérico.

Ler a regra ajuda a entender o motivo, e o comando mostra o estado atual do projeto. Use a biblioteca como ponto de partida para revisar os riscos mais comuns antes de liberar o trabalho dos agentes.

## Os números

As medições vêm de uma simulação com quatro ferramentas de IA operando ao mesmo tempo em um monorepo real, com cerca de 690 documentos markdown. As tarefas foram escritas como um agente perguntaria, e o gabarito foi tirado do próprio repositório. As estimativas são de tokens calculados por caracteres divididos por 3,7, com leitura limitada a 2.000 linhas por arquivo.

Esses números valem para a simulação e para o cenário descrito. A própria página pondera que o resultado pode variar em outros repositórios, e que a economia não é garantida.

- 245 KB: tamanho do quadro de trabalho do repositório de origem, equivalente a cerca de 66 mil tokens lidos em cada sessão antes de abrir um arquivo de código.
- 33% de uma janela de 200 mil tokens: parte da janela ocupada só com esse carregamento inicial.
- 57.976 para 4.699 tokens por tarefa: consumo sem base de conhecimento (grep e leitura) e com o GuardianContext. Dá cerca de 12 vezes menos tokens na simulação.
- 19 vezes menos contexto na sessão simulada de referência: o quadro passa de cerca de 66 mil para cerca de 3,5 mil tokens.
- 7 vezes menos que só um grafo de código, na simulação de perguntas de processo e regra: 33.248 para 4.699 tokens. Um grafo de código foi feito para perguntas de código, e as duas ferramentas se somam.
- Achou o arquivo certo, em 12 tarefas: sem base de conhecimento, 2; só com grafo de código, 5; wiki bem mantida, 12, com 4.883 tokens; GuardianContext, 7, com 4.699 tokens.
- 690 documentos markdown: tamanho do monorepo usado na medição.

## O que muda para você

Exemplo: você tem uma pasta em que o Claude Code implementa uma funcionalidade e o Codex faz a revisão. Antes, o revisor não lia as mesmas regras do construtor. Com a conciliação feita, a regra de segurança aparece para os dois, e a revisão avalia o código pelo mesmo critério.

Exemplo: duas sessões de agentes trabalham na mesma pasta. Com o hook de pre-commit ativo, o git add -A deixa de levar os arquivos da outra sessão para o seu commit, e o trabalho de cada um fica separado no momento de comitar.

Exemplo: antes de iniciar uma tarefa, você gera o brief com o contexto relevante. A sessão nova começa com as regras e as decisões já prontas, em vez de reler o quadro inteiro.

## Instalar no Windows

Para instalar no Windows, use o comando do PowerShell oficial abaixo. O instalador instala o CLI e abre o Desktop Manager, onde você cria a conta e conecta o repositório.

O plano gratuito permite vincular um repositório por conta, sem prazo. Ele é suficiente para testar a ferramenta em um projeto real antes de decidir por um plano pago.

```
irm https://api.ironstack.dev.br/install.ps1 | iex
```

Fonte: <https://api.ironstack.dev.br/install.ps1>

## Instalar no macOS e Linux

Em macOS e Linux, use o comando de shell oficial abaixo. Ele faz a mesma coisa que o instalador do Windows: instala o CLI e abre o Desktop Manager.

Depois da instalação, o Desktop Manager pede a criação da conta e a conexão do repositório Git. Os dados do projeto continuam no seu git e na sua máquina.

```
curl -fsSL https://api.ironstack.dev.br/install.sh | sh
```

Fonte: <https://api.ironstack.dev.br/install.sh>

## Instalar pelo terminal

Se você prefere trabalhar só pelo terminal, instale o pacote com o gerenciador uv. O extra semantic habilita a busca semântica multilíngue, que é o recurso de busca por sentido descrito na ferramenta.

A instalação pelo terminal não substitui a configuração do repositório. Depois de instalar, siga o manual para inicializar o repositório e configurar os hooks nativos quando quiser.

```
uv tool install "guardiancontext[semantic]"
```

## Criar conta

Depois de instalar, crie a conta da ferramenta. A conta pode ser reutilizada em vários projetos, mas cada repositório Git é conectado separadamente.

Não copie credenciais nem a pasta .guardian de um projeto para outro. Cada repositório tem a sua configuração e os seus dados.

```
guardian signup
```

## O que fazer hoje

1. Instale o GuardianContext com o comando do seu sistema. Resultado esperado: o CLI fica disponível e o Desktop Manager se abre.
2. Crie a conta no Desktop Manager ou pelo terminal. Resultado esperado: a conta fica ativa e pronta para conectar o repositório.
3. Conecte o repositório Git no Desktop Manager. Resultado esperado: o repositório aparece vinculado à sua conta.
4. Se você usa Claude Code e Codex na mesma pasta, rode a conciliação das instruções. Resultado esperado: o CLAUDE.md e o AGENTS.md passam a apontar para as mesmas orientações, por meio de ponteiros entre marcadores.
5. Meça o consumo de tokens no seu repositório com o benchmark. Resultado esperado: você obtém a quantidade de tokens que seus agentes gastam para achar cada resposta, com e sem o GuardianContext.

## O que conferir

Os números de economia são estimativas feitas por caracteres divididos por 3,7, e não estão garantidos. Eles valem para a simulação descrita e para o repositório de referência. Meça no seu próprio projeto antes de tomar decisões com base neles.

Os cenários sem base de conhecimento e só com grafo de código simulam uma passada de busca. Eles não representam o comportamento real de um modelo. Contra uma wiki já bem mantida, o ganho do GuardianContext é pequeno. O valor aparece onde a wiki não existe ou envelhece.

O GuardianContext não inicia sessões nem oferece MCP. Os clientes externos precisam usar os arquivos de instrução e os hooks nativos. Confirme, para cada ferramenta que você usa, se ela lê o arquivo de regras certo e se o hook está ativo antes de confiar na coordenação.

Sobre o funcionamento offline: o protocolo e os dados locais continuam disponíveis sem internet. O cache de licença pode funcionar por até sete dias, limitado também ao período pago e à validade da chave. Revogações feitas enquanto você está offline só são conhecidas ao reconectar ou quando a licença expirar.

- Confirme se o hook de pre-commit está ativo antes de comitar em uma árvore compartilhada.
- Confira se CLAUDE.md e AGENTS.md mostram as mesmas regras depois da conciliação.
- Não copie credenciais nem a pasta .guardian entre projetos.
- Meça os tokens no seu repositório antes de assumir a economia da simulação.

## Glossário

- Árvore de trabalho: a pasta do projeto com os arquivos como estão agora, incluindo as edições ainda não comitadas.
- Commit: um registro salvo no Git, com as mudanças escolhidas e uma mensagem.
- Staging (área de preparo): o conjunto de mudanças que serão incluídas no próximo commit. O comando git add prepara arquivos para ele.
- Token: a unidade de texto que o modelo lê e escreve. Quanto mais tokens, mais contexto a sessão consome.
- Janela de contexto: o limite de tokens que o modelo consegue considerar de uma vez.
- Hook de pre-commit: uma verificação automática que roda antes de cada commit e pode recusá-lo.
- CLAUDE.md e AGENTS.md: arquivos de regras que o Claude Code e as outras ferramentas leem ao iniciar uma sessão.
- Ponteiro entre marcadores: uma referência em um arquivo que aponta para o conteúdo de outro, sem copiá-lo.
- SQLite: um banco de dados que fica em um único arquivo e roda sem servidor.
- Monorepo: um único repositório Git que reúne vários projetos ou pacotes.

## Para onde ir depois

O próximo passo é aplicar a ferramenta em um repositório pequeno, com um agente de construção e um de revisão. Antes de ampliar o uso, confira a conciliação das regras e o hook de pre-commit.

Depois, meça o consumo de tokens do seu projeto com o benchmark e compare com a sua base atual. Se o seu repositório já tem uma wiki bem mantida, avalie o ganho real antes de decidir.

- Aplicar o GuardianContext em um repositório pequeno, com construção e revisão feitas por ferramentas diferentes.
- Conciliar as instruções e conferir as regras vistas por cada ferramenta.
- Medir o consumo de tokens com o benchmark e comparar com a situação anterior.

## Além do vídeo

- Planos e preços: Free sem prazo, com 1 repositório e 1 usuário; Starter por R$ 19,90 por mês; Developer por R$ 49,90 por mês; Professional por R$ 199,00 por mês; Enterprise por R$ 999,00 por mês. Os valores em dólar são referência pela PTAX de 30/09/2026, e a fatura pode variar com o câmbio e o IOF.
- Telemetria: os cabeçalhos incluem um ID aleatório de instalação, a versão, o tipo de cliente, o estado de atualização automática e o idioma. Não incluem conteúdo de mensagens, caminhos nem nome do computador.
- Downloads no PyPI: mais de 1.200 downloads em 30 dias, consultados em 16/10/2026. A contagem inclui atualizações e automações.
- Perguntas frequentes sobre a conta: a conta pode ser reutilizada em vários projetos, mas cada repositório Git é conectado separadamente.
- Metodologia completa do benchmark: a página de métricas traz os cenários, a amostra e as limitações descritas pelo fabricante.
- Termos de uso: estão publicados em api.ironstack.dev.br/termos.
