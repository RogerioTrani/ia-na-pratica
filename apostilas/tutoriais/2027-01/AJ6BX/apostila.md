# Claude Code: o checklist colado toda semana vira skill

_2027-01-02 · tutorial_

O checklist que você cola no chat toda semana pode virar uma skill do Claude Code: uma pasta com um arquivo de instruções que responde pelo nome. Esta apostila monta do zero a skill summarize-changes, que resume as mudanças do git ainda fora de commit e aponta riscos, com o diff real do projeto entrando no prompt antes de o Claude ler as instruções. Você vai criar a pasta pessoal, escrever o cabeçalho e as instruções, testar a chamada manual e a automática, ajustar argumentos e permissões e compartilhar a skill com o time por commit. Cada passo termina com um resultado conferível, e o erro que silencia a skill sem aviso está mapeado. Um plano de 7 dias reparte a prática, e o caminho aponta os pacotes de skills prontos para instalar.

## O que você terá no fim

Uma skill é uma pasta com um arquivo de instruções que o Claude Code carrega na hora certa. Neste tutorial você monta a skill summarize-changes, que resume as mudanças do git ainda fora de commit e aponta riscos, com o diff real do projeto entrando no prompt antes de o Claude ler as instruções.

No fim, a skill responde por /summarize-changes em qualquer projeto da sua máquina, carrega sozinha quando você pergunta o que mudou e pode ir para o repositório do time por commit. O trabalho todo é criar pasta e escrever texto; não é preciso saber programar.

Fonte: <https://code.claude.com/docs/en/skills>

## Como isso funciona

O arquivo central de uma skill é o SKILL.md, com duas partes: um cabeçalho YAML entre marcadores de três traços que diz quando usar a skill, e um corpo em Markdown com as instruções que o Claude segue. O nome da pasta vira o comando que você digita com a barra na frente, e a descrição do cabeçalho ajuda o Claude a decidir quando carregar a skill sozinho.

A diferença para um arquivo de contexto fixo como o CLAUDE.md está no carregamento: o corpo da skill só entra no contexto quando ela é usada, então material de referência longo custa quase nada até fazer falta. As descrições ficam disponíveis para o Claude saber o que existe; o conteúdo completo carrega na invocação.

Depois de carregado, o conteúdo permanece na conversa turno após turno, e cada linha a mais vira custo repetido de tokens. Por isso o corpo pede frases diretas sobre o que fazer, sem narrativa de contexto ou justificativa longa.

Há dois tipos de conteúdo: referência, como convenções e padrões que o Claude aplica junto com a conversa, e tarefa, como um deploy ou um commit, que você dispara com intenção pelo nome. Os dois modos de chamada, manual e automático, existem para atender esses dois casos.

Fonte: <https://code.claude.com/docs/en/skills>

## Antes de começar

O tutorial parte de um ambiente pronto: Claude Code instalado, terminal funcionando e um projeto com git. A instalação recomendada no macOS/Linux usa o instalador via curl; no Windows, o instalador via PowerShell. Use apenas a linha do seu sistema.

A instalação via npm está marcada como deprecated no repositório oficial, que pede os métodos recomendados. Depois de instalar, o caminho é entrar no diretório do projeto e rodar claude, como mostra o primeiro passo.

```
curl -fsSL https://claude.ai/install.sh | bash
irm https://claude.ai/install.ps1 | iex
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo a passo

![Os passos iniciais: rodar claude, escrever o propósito, criar a pasta e o SKILL.md.](figuras/04-passo-a-passo.png)

_Os passos iniciais: rodar claude, escrever o propósito, criar a pasta e o SKILL.md._

1. No terminal, entre na pasta do projeto e rode claude; o prompt do Claude Code abre pronto para receber pedidos.
2. Escolha o procedimento que você mais repete, como um checklist ou uma revisão colada no chat toda semana, e escreva-o em uma frase; esse é o propósito da skill.
3. Crie a pasta pessoal da skill com o comando mkdir da seção seguinte; a pasta summarize-changes passa a existir dentro de ~/.claude/skills/.
4. Crie o SKILL.md começando pela linha de três traços e escreva a descrição entre os marcadores; o arquivo ganha o cabeçalho que dispara a skill.
5. Escreva as instruções em Markdown abaixo do cabeçalho, incluindo a saída para o caso de diff vazio; o corpo diz o que o Claude deve fazer.
6. Adicione a linha de injeção do diff antes das instruções; ao rodar a skill, o diff atual do projeto aparece no lugar da linha.
7. Faça uma edição pequena em um arquivo e digite /summarize-changes; o Claude responde com um resumo curto da mudança e uma lista de riscos.
8. Pergunte em linguagem natural o que mudou, sem barra; a skill carrega sozinha porque a descrição cobre esse pedido.
9. Se quiser controle manual, adicione o campo que trava a ativação automática ao cabeçalho; a skill passa a rodar só quando você digita o nome.
10. Declare a dica de argumentos no cabeçalho e use o marcador $ARGUMENTS no corpo; o autocomplete mostra a dica e o texto digitado após o nome chega no lugar do marcador.
11. Adicione o campo de ferramentas permitidas ao cabeçalho; leitura de arquivos e busca rodam sem pedir permissão durante a skill.
12. Copie a pasta da skill para .claude/skills/ na raiz do repositório e faça commit; quem clonar o projeto passa a carregar a skill nas sessões dele.
13. Salve as edições no SKILL.md e, se a mudança não aparecer, rode /reload-skills; a versão nova vale ainda na sessão atual.

Fonte: <https://code.claude.com/docs/en/skills>

## Abra o Claude Code e crie a pasta da skill

Abra o terminal dentro da pasta do projeto antes de rodar claude: o agente enxerga o projeto a partir de onde a sessão começa, e abrir no lugar certo garante que ele leia os arquivos que você quer revisar. Quando o prompt aparece, a sessão está de pé.

O segundo comando cria o endereço da skill na localização pessoal, dentro da sua pasta de usuário, que vale para todos os projetos desta máquina. Uma pasta dentro de um projeto carregaria só nas sessões daquele repositório; procedimento universal fica no pessoal, rotina de um produto específico fica no projeto.

O nome da pasta vira o comando digitado depois, então escolha um nome curto, em letras minúsculas e com hífen, que descreva a ação. Criada a pasta, falta o arquivo que dá conteúdo a ela.

```
claude
mkdir -p ~/.claude/skills/summarize-changes
```

Fonte: <https://code.claude.com/docs/en/skills>

## O cabeçalho do SKILL.md

O SKILL.md começa com um cabeçalho entre dois marcadores de três traços, e a primeira linha do arquivo precisa ser o marcador de abertura. Se o cabeçalho estiver malformado ou o YAML entre os marcadores não parsear, a skill ainda carrega, só que sem campo nenhum, e isso acontece sem aviso.

A descrição é o campo que o Claude lê para decidir quando aplicar a skill sozinho: escreva o que ela faz e quando usar, com o caso principal primeiro. No exemplo, a descrição cobre pedidos como o que mudou, uma mensagem de commit ou a revisão do diff, em inglês como vem na documentação.

O texto combinado de description e when_to_use é truncado em 1.536 caracteres na listagem de skills, o que reforça começar pelo caso principal. Todos os campos do cabeçalho são opcionais; description é o recomendado, e o campo name, quando presente, define o comando mostrado no menu.

```
---
description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed, wants a commit message, or asks to review their diff.
---
```

Fonte: <https://code.claude.com/docs/en/skills>

## As instruções do corpo

Abaixo do cabeçalho, o corpo diz o que fazer em frases curtas ou lista. O exemplo pede um resumo das mudanças em dois ou três pontos e depois uma lista de riscos, como tratamento de erro faltando, valores fixos no código ou testes desatualizados.

A última frase cobre o caso de não haver mudança nenhuma: avisar que não há mudanças pendentes. Esse cuidado evita resposta inventada quando o diff vem vazio.

Mantenha o SKILL.md abaixo de 500 linhas e mova material de referência detalhado para arquivos separados na mesma pasta, como reference.md e examples.md, citados no corpo para o Claude carregar só quando precisar. Scripts na pasta são executados, não carregados no contexto.

```
## Instructions
Summarize the changes above in two or three bullet points, then list any risks you notice such as missing error handling, hardcoded values, or tests that need updating. If the diff is empty, say there are no uncommitted changes.
```

Fonte: <https://code.claude.com/docs/en/skills>

## O diff real dentro do prompt

![A injeção roda o comando e troca a linha pela saída antes de o Claude ler a skill com o di](figuras/08-o-diff-real-dentro-do-prompt.png)

_A injeção roda o comando e troca a linha pela saída antes de o Claude ler a skill com o di_

A linha especial usa injeção dinâmica de contexto: o Claude Code executa o comando e troca a linha pela saída dele antes de o Claude ler o conteúdo da skill. As instruções chegam com o diff atual já embutido, e o resumo fala do estado real do repositório, não de chute sobre arquivos abertos.

Coloque a linha acima das instruções, porque o corpo pede um resumo das mudanças logo acima. Sem ela, o Claude teria que adivinhar o que mudou a partir dos arquivos abertos.

Se a linha chegar ao Claude como texto literal, confira se o ! Está no começo da linha ou logo após um espaço. A configuração disableSkillShellExecution desliga a execução dessas linhas, inclusive nas skills que você escreve.

```
!`git diff HEAD`
```

Fonte: <https://code.claude.com/docs/en/skills>

## Chamada manual e automática

Antes da primeira chamada, faça uma edição pequena em qualquer arquivo do projeto, para o diff ter o que mostrar. Digite então a barra e o nome da pasta e envie: o Claude carrega o arquivo, executa a injeção e responde com um resumo em poucos pontos seguido dos riscos.

O teste de qualidade é simples: o resumo precisa citar a mudança que você acabou de fazer, com as palavras do seu diff. Se vier genérico, o problema costuma estar na injeção.

O segundo modo de chamada dispensa a barra: um pedido em linguagem natural que combine com a descrição faz o Claude carregar a skill sozinho. Quanto mais clara a frase sobre quando usar, mais certeira a ativação automática.

```
/summarize-changes
```

Fonte: <https://code.claude.com/docs/en/skills>

## Trave a chamada automática

Procedimentos de referência funcionam bem no automático, porque o Claude aplica o conhecimento junto com a conversa. Tarefas com efeito real, como um deploy, pedem disparo com intenção: você não quer o Claude decidindo publicar porque o código parece pronto.

Com o campo abaixo no cabeçalho, a skill sai da ativação automática e só roda quando você digita o nome; o comando continua existindo, o que muda é quem decide a hora. Há também o campo inverso, user-invocable, que com valor falso esconde a skill do menu e deixa só o Claude chamá-la, útil para conhecimento de fundo que não é uma ação do usuário.

```
disable-model-invocation: true
```

Fonte: <https://code.claude.com/docs/en/skills>

## Argumentos e ferramentas da skill

Tudo que você digita depois do nome da skill pode entrar no corpo pelo marcador $ARGUMENTS, que o Claude Code substitui pelo texto antes de o Claude ler o conteúdo. Se nenhum marcador receber o valor, o texto chega anexado ao final, rotulado como ARGUMENTS. Há ainda formas indexadas, como $0 e $1, e argumentos nomeados declarados no cabeçalho.

O campo argument-hint declara uma dica que aparece no autocomplete, mostrando o que a skill espera receber; a documentação usa como exemplo os campos [filename] [format]. Assim uma skill de resumo pode aceitar o formato da resposta e uma de revisão pode aceitar o nome de um arquivo, sem editar o arquivo a cada variação.

Sem pré-aprovação, o Claude pede permissão a cada uso de ferramenta, o que interrompe o ritmo de uma skill de leitura. O campo abaixo libera leitura de arquivos e busca enquanto a skill roda; para a skill de resumo isso basta, já que o diff chega injetado e o trabalho é analisar. A concessão é temporária e se limpa quando você envia uma mensagem depois do turno da invocação, então liste só o que o procedimento precisa.

O campo inverso, disallowed-tools, nega ferramentas específicas durante a skill, como a ferramenta de perguntas ao usuário num processo em segundo plano.

```
allowed-tools: Read Grep
```

Fonte: <https://code.claude.com/docs/en/skills>

## Compartilhe no projeto e edite ao vivo

![Quando o mesmo nome se repete, o pessoal vence o projeto; o enterprise vence as duas.](figuras/12-compartilhe-no-projeto-e-edite-ao-vivo.png)

_Quando o mesmo nome se repete, o pessoal vence o projeto; o enterprise vence as duas._

A skill pessoal vale só na sua máquina. Para levar o procedimento ao time, copie a pasta inteira para .claude/skills/ na raiz do repositório e faça commit junto com o código: toda sessão aberta naquele projeto carrega a skill, quem clonar recebe o mesmo procedimento, e cada mudança de regra fica registrada no histórico.

Quando o mesmo nome existe no pessoal e no projeto, o pessoal vence; a localização enterprise, quando existe, vence as duas. Alinhe os nomes para não mascarar a versão do time.

O Claude Code vigia as pastas de skills e percebe quando você adiciona, edita ou remove um arquivo, então a mudança vale ainda na sessão atual. Se a skill nova não aparecer no menu, o comando abaixo força a leitura. Esse ciclo de chamar, ajustar uma frase e chamar de novo serve para afinar a descrição até a ativação automática ficar certeira e o corpo até o resumo sair como você quer.

```
/reload-skills
```

Fonte: <https://code.claude.com/docs/en/skills>

## Exemplo completo

Imagine que você está num projeto git com a skill instalada e acabou de editar um arquivo qualquer, uma linha que seja. Com a sessão do Claude Code aberta na pasta do projeto, digite /summarize-changes: o diff daquela edição entra no prompt, e a resposta traz um resumo em dois ou três pontos citando a mudança, seguido da lista de riscos que as instruções pedem.

Em seguida, faça outra pequena edição e pergunte em linguagem natural, sem barra nenhuma, usando a frase abaixo. Como a descrição cobre esse pedido, o Claude carrega a skill sozinho e devolve o mesmo formato de resposta. Se não houver mudança pendente, a resposta avisa que não há mudanças pendentes, em vez de inventar um resumo.

```
What did I change?
```

Fonte: <https://code.claude.com/docs/en/skills>

## Teste de pronto

- [ ] Rode /skills no prompt do Claude Code e confirme que summarize-changes aparece listada com a descrição correta.
- [ ] Faça uma edição pequena em um arquivo do projeto e chame /summarize-changes; o resumo deve citar exatamente aquela mudança, com as palavras do diff.
- [ ] Pergunte What did I change? Sem barra e veja a skill carregar sozinha, devolvendo resumo e riscos.
- [ ] Sem nenhuma mudança pendente, a resposta deve dizer que não há mudanças pendentes.
- [ ] Se você adicionou o campo que trava a ativação automática, a pergunta em linguagem natural não dispara mais a skill; só a chamada pelo nome roda.

```
/skills
```

Fonte: <https://code.claude.com/docs/en/skills>

## Erros comuns e cuidados

- Cabeçalho fora da primeira linha ou YAML inválido faz a skill carregar sem campo nenhum, sem aviso: a chamada manual funciona, mas a ativação automática nunca dispara porque a descrição sumiu. Garanta o marcador de abertura na linha um, corrija o cabeçalho e recarregue.
- Se a linha de injeção chegar como texto literal, confira se o ! Está no começo da linha ou logo após um espaço; com a configuração disableSkillShellExecution ligada, as linhas de comando não executam.
- Resumo genérico que não cita a sua edição aponta para problema na injeção do diff; confira a linha antes das instruções.
- Skill nova que não aparece no menu pede /reload-skills para forçar a leitura na sessão atual.
- Nomes iguais no pessoal e no projeto mascaram a versão do time, porque o pessoal vence; alinhe os nomes antes de compartilhar.
- Pastas com o nome reservado synced ou anthropic-skills não carregam fora de plugins, e caracteres como espaço de largura zero ou < no nome impedem o carregamento; renomeie a pasta.
- A lista de ferramentas permitidas é uma concessão de confiança: revise o campo allowed-tools de skills commitadas num repositório antes de rodar o Claude Code lá, porque uma skill pode conceder acesso amplo a si mesma.
- Cada linha do corpo é custo repetido de tokens depois que a skill carrega; corte o que não muda o resultado e mantenha o arquivo abaixo de 500 linhas.
- A descrição combinada com when_to_use é truncada em 1.536 caracteres na listagem; escreva o caso principal primeiro para não perder o gatilho.
- Trate a lista de riscos como apoio à sua revisão: confira o diff e decida o commit você mesmo.

Fonte: <https://code.claude.com/docs/en/skills>

## Glossário

- Skill: Pasta com um arquivo de instruções que o Claude Code carrega quando o pedido combina com a descrição ou quando você chama pelo nome.
- SKILL.md: Arquivo central da skill, com cabeçalho YAML e corpo em Markdown.
- Frontmatter: Cabeçalho de campos entre marcadores de três traços no topo do arquivo, que configura quando e como a skill roda.
- YAML: Formato de texto para escrever campos e valores de configuração, usado no cabeçalho.
- Markdown: Formato de texto simples com marcações como ## para títulos, usado no corpo da skill.
- Diff: Saída do git que mostra as linhas alteradas nos arquivos em relação ao último commit.
- Commit: Registro de um conjunto de mudanças no histórico do git.
- Contexto: O texto que o modelo tem disponível para produzir a resposta naquela conversa.
- Token: Unidade em que o texto é medido dentro do contexto; cada linha carregada consome tokens.
- Injeção dinâmica de contexto: Execução de um comando pela ferramenta antes de o Claude ler a skill, com a saída substituindo a linha no prompt.
- Autocomplete: Sugestão que aparece ao digitar o comando, mostrando a dica de argumentos.
- Repositório: Pasta de projeto versionada pelo git, que pode ser clonada por outras pessoas.

## Plano de 7 dias

- Dia 1: Abra o Claude Code dentro de um projeto git e escolha o procedimento que você mais repete, escrevendo-o em uma frase.
- Dia 2: Crie a pasta pessoal da skill e escreva o cabeçalho com a descrição, conferindo o marcador na primeira linha.
- Dia 3: Escreva as instruções do corpo, incluindo a saída para diff vazio, e adicione a linha de injeção do diff antes das instruções.
- Dia 4: Faça uma edição pequena, chame pelo nome e confira se o resumo cita a mudança; depois teste a chamada automática com um pedido em linguagem natural.
- Dia 5: Ajuste o controle de invocação, a dica de argumentos e as ferramentas pré-aprovadas conforme o procedimento pedir.
- Dia 6: Copie a pasta para .claude/skills/ do repositório, alinhe os nomes com o time e faça commit.
- Dia 7: Rode /skills, repita os testes e use o ciclo de editar e recarregar para afinar a descrição e o corpo.

## Para onde ir depois

Amanhã, pegue o checklist que você mais cola no chat e transforme em skill, começando pela pasta pessoal. O critério da documentação é esse: criar uma skill quando você vive colando as mesmas instruções, checklist ou procedimento de vários passos, ou quando uma seção do CLAUDE.md cresceu até virar procedimento.

Para ir além da skill que você escreve, há pacotes prontos. O repositório aberto agent-skills reúne 26 skills de engenharia, sendo 25 de ciclo de vida mais a meta-skill using-agent-skills, com 10 comandos slash que mapeiam o ciclo de desenvolvimento. O skills CLI instala o pacote em mais de 70 agentes, entre eles Claude Code, Cursor, Codex, Copilot e Cline; no Claude Code os comandos instalam como plugin, e onde um comando embutido tem o mesmo nome usa-se a forma nomeada com o prefixo do plugin.

- Instale todas as 26 skills do pacote com o primeiro comando, ou navegue pela lista antes de instalar com o segundo.
- Para pegar uma skill individual, use o terceiro comando, que instala a skill de revisão de código antes do merge.

```
npx skills add addyosmani/agent-skills
npx skills add addyosmani/agent-skills --list
npx skills add addyosmani/agent-skills --skill code-review-and-quality
```

Fonte: <https://github.com/addyosmani/agent-skills>

## Além do vídeo

- Skills embutidas do Claude Code, como doctor, code-review, debug, batch, loop e claude-api, e o checkup de instalação que relata achados e pede confirmação antes de mudar algo.
- As skills run, verify e run-skill-generator, que lançam o app, confirmam mudanças contra o app rodando e gravam a receita de build e launch como skill do projeto.
- Sincronização de skills da conta claude.ai para sessões Cowork e na nuvem, com download para a pasta reservada synced e regras próprias de frontmatter.
- Skills aninhadas em subdiretórios de monorepos, locais enterprise e diretórios adicionados, com nomes prefixados pelo diretório quando há conflito.
- Execução de skill em subagente com context fork e os campos model, effort, agent e background do cabeçalho.
- Substituições como CLAUDE_SKILL_DIR, CLAUDE_PROJECT_DIR e CLAUDE_SESSION_ID, argumentos nomeados e o empilhamento de várias skills numa mensagem.
- Orçamentos de compactação do contexto: os primeiros 5.000 tokens de cada skill reanexada e um teto somado de 25.000 tokens.
- Fora do Claude Code, uploads para claude.ai e a Skills API aceitam só seis campos de frontmatter do padrão Agent Skills: name, description, license, compatibility, metadata e allowed-tools.
- Instalação do pacote agent-skills por marketplace de plugins, com o contorno de erro de SSH via URL HTTPS completa ou reescrita de URL no git.
- As 5 personas de revisão e os 7 checklists de referência do pacote, e o guia de adoção com rollout completo em projeto novo ou incremental em base existente.
- Coleta de dados de uso pelo Claude Code, com retenção limitada para informações sensíveis, acesso restrito a dados de sessão e política contra usar feedback para treino de modelo.
- Instalação alternativa por Homebrew e WinGet, o badge Node.js 18+ do pacote npm e o canal de feedback por issues no GitHub.
