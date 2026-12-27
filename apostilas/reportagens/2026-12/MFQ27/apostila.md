# Essa skill do Claude não ensina nada novo para a IA

_2026-12-27 · reportagem_

Esta apostila ensina a preparar o ambiente e instalar as skills do Claude Code no computador, com os comandos exatos de instalação no macOS, Linux e Windows. Para cada uma das dez skills do kit, mostra como instalar, como ativar na sessão, um prompt de teste pronto para copiar, onde usar e como validar o resultado. Cobre skills de clareza e produtividade, engenharia de prompts, design de interfaces e organização de base de conhecimento em Markdown.

## 10 Skills do Claude — Guia de instalação e aplicação

Biblioteca de ferramentas / Claude Code.

Configure seu ambiente, instale as extensões e transforme cada skill em um fluxo de trabalho que você pode usar imediatamente.

Do primeiro comando à criação de suas próprias skills.

- Repositórios: 10
- Instalações: 10
- Ideias de uso: 20+

## Prepare o ambiente

A maior parte deste kit foi feita para o Claude Code no computador. Use o Terminal (macOS/Linux) ou PowerShell (Windows).

## 01 / Instale o Claude Code

Se você ainda não tem o Claude Code, abra o terminal e use o comando do seu sistema.

## 01 / Instale o Claude Code (continuação)

Terminal (macOS, Linux ou WSL)

```
curl -fsSL https://claude.ai/install.sh | bash
```

## 01 / Instale o Claude Code (continuação)

PowerShell (Windows)

```
irm https://claude.ai/install.ps1 | iex
```

## 02 / Confira e abra

Abra um novo terminal, confira a versão, entre na pasta do projeto e inicie o Claude Code. Substitua o caminho de exemplo pelo seu.

Terminal

```
claude --version
cd caminho-do-projeto
claude
```

## 03 / Dependências

Instale Git e Node.js quando a skill pedir. Para vídeos, também será necessário FFmpeg. Faça login no Claude quando solicitado.

## Como ler os blocos

Comandos /plugin e /skill vão na sessão do Claude Code. Comandos que começam com git, npx ou claude vão no terminal do sistema. Execute um comando por vez.

## Documentação de instalação do Claude Code

- Documentação de instalação do Claude Code

## Escolha sua próxima skill

De respostas mais objetivas a sistemas de memória e criação de novas capacidades.

- Nº: 01; Skill: /i-have-adhd; Uso: Respostas e próximos passos
- Nº: 02; Skill: /prompt-master; Uso: Prompts para ferramentas de IA
- Nº: 03; Skill: /unslop; Uso: Design de interfaces
- Nº: 04; Skill: /obsidian-markdown; Uso: Organização de conhecimento
- Nº: 05; Skill: /copywriting; Uso: Marketing e conversão
- Nº: 06; Skill: /brag; Uso: Vídeos de lançamento
- Nº: 07; Skill: /understand; Uso: Mapeamento de código
- Nº: 08; Skill: /planning-with-files; Uso: Planejamento persistente
- Nº: 09; Skill: /mem-search; Uso: Busca de memória entre sessões
- Nº: 10; Skill: /skill-creator; Uso: Criação e teste de skills

## Instalação sem confusão

Comece pela habilidade que resolve um problema real do seu trabalho. Depois de instalar, reinicie a sessão ou use /reload-plugins. Digite / para localizar o nome exibido da skill.

## Skill 01 de 10: /i-have-adhd

Clareza e produtividade.

Transforme respostas extensas em decisões rápidas, passos executáveis e uma conclusão que aparece antes da explicação.

- GitHub: Ayghri/i-have-adhd

## 01 / Instale a skill

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

Claude Code

```
/plugin marketplace add ayghri/i-have-adhd
/plugin install i-have-adhd@i-have-adhd
```

## 02 / Ative e experimente

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/i-have-adhd
```

## Prompt de teste — copie e adapte

```
Explique como corrigir este erro. Comece pela solução mais provável, dê no máximo cinco ações numeradas e deixe a explicação técnica para o final.
```

## 03 / Onde usar

Organizar uma lista de tarefas; entender mensagens de erro; resumir decisões de uma reunião.

## 04 / Valide o resultado

Compare a resposta com uma conversa sem a skill: procure a recomendação no início e passos concretos. Se quiser ativação contínua, consulte a opção always-on no README.

## Skill 02 de 10: /prompt-master

Engenharia de prompts.

Converta um objetivo em instruções adaptadas à ferramenta que irá executar a tarefa, com contexto, restrições e formato de saída.

- GitHub: Nidhinjs/prompt-master

## 01 / Instale a skill

No Claude Code, use o terminal no macOS/Linux. O repositório também oferece instalação por ZIP no Claude do navegador.

Terminal (macOS ou Linux)

```
mkdir -p ~/.claude/skills
git clone https://github.com/nidhinjs/prompt-master.git \
  ~/.claude/skills/prompt-master
```

## 02 / Ative e experimente

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/prompt-master
```

## Prompt de teste — copie e adapte

```
Crie um prompt para o Cursor construir uma landing page responsiva para um SaaS de gestão financeira. Inclua requisitos visuais, componentes, acessibilidade, estados de erro e critérios de aceite. Entregue apenas o prompt final.
```

## 03 / Onde usar

Prompts para imagens; especificações de desenvolvimento; roteiros de vídeo e automações.

## 04 / Valide o resultado

Leia o resultado antes de executá-lo em outra ferramenta. Verifique se contém objetivo, entradas, restrições, formato e critérios de qualidade.

## Skill 03 de 10: /unslop

Design e experiência.

Identifique padrões visuais genéricos e refine uma interface com decisões coerentes de hierarquia, tipografia, cor e composição.

- GitHub: Heydamir/unslop

## 01 / Instale a skill

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

Claude Code

```
/plugin marketplace add heydamir/unslop
/plugin install unslop@heydamir
```

## 02 / Ative e experimente

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/unslop
```

## Prompt de teste — copie e adapte

```
Analise o dashboard deste projeto. Identifique os elementos que parecem gerados por IA e proponha uma direção visual. Preserve funcionalidades e acessibilidade. Mostre a proposta antes de alterar arquivos.
```

## 03 / Onde usar

Redesenhar landing pages; refinar dashboards; padronizar um produto visualmente.

## 04 / Valide o resultado

Revise o resultado em desktop e celular. Compare capturas antes/depois. Para inspeção de sites e recursos de captura, consulte os requisitos de Playwright no repositório.

## Skill 04 de 10: /obsidian-markdown

Base de conhecimento.

Trabalhe com notas no formato Markdown do Obsidian: propriedades, links internos, incorporações e blocos de destaque.

- GitHub: Obsidianmd/obsidian-skills

## 01 / Instale a skill

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

Claude Code

```
/plugin marketplace add obsidianmd/obsidian-skills
/plugin install obsidian@obsidian-skills
```

## 02 / Ative e experimente

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/obsidian-markdown
```

## Prompt de teste — copie e adapte

```
Na pasta de notas que autorizei, organize os documentos sobre inteligência artificial por assunto. Crie um índice com wikilinks, propriedades YAML e links para notas relacionadas. Não apague nenhum arquivo.
```

## 03 / Onde usar

Montar uma wiki de estudos; organizar pesquisas; documentar processos de uma equipe.

## 04 / Valide o resultado

Abra a pasta do vault como projeto ou conceda acesso à pasta correta. Confira os links dentro do Obsidian. O pacote também inclui ferramentas para Canvas, Bases e CLI.

## MARKETING E CONVERSÃO  /copywriting

Do guia prático do Claude Code: 10 skills do Claude, skill 05 de 10, página 08 de 15.

Esta skill usa um pacote de skills especializadas para estruturar estratégias, textos de venda, análises de páginas, SEO, e-mails e precificação.

O pacote está no GitHub, em coreyhaines31/marketingskills.

## 01  /  INSTALE A SKILL

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

```
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills@marketingskills
```

## 02  /  ATIVE E EXPERIMENTE

Abra uma nova sessão e procure o comando na lista de skills (/). Execute primeiro o contexto do produto e depois a skill de copy.

```
/product-marketing  →  /copywriting
```

## PROMPT DE TESTE  /  COPIE E ADAPTE

```
Crie a copy de uma página de vendas para [produto], voltada a [público]. Use o contexto de marketing do projeto. Entregue headline, benefícios, objeções, prova necessária, oferta e chamadas à ação, sem inventar resultados.
```

## 03  /  ONDE USAR

Use a mesma linha de trabalho para auditar conversão com /cro, para analisar SEO com /seo-audit e para planejar sequência de e-mails com /emails.

## 04  /  VALIDE O RESULTADO

Antes de escrever, preencha o contexto do produto com /product-marketing. Revise afirmações, provas e diferenciais. Use o pacote completo para aproveitar as outras especialidades.

## VÍDEO E LANÇAMENTO  /brag

Do guia prático do Claude Code: 10 skills do Claude, skill 06 de 10, página 09 de 15.

A /brag transforma um produto existente em uma apresentação em vídeo, usando as características reais do projeto para construir a narrativa visual.

O repositório fica no GitHub, em latent-spaces/brag.

## 01  /  INSTALE A SKILL

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

```
/plugin marketplace add latent-spaces/brag
/plugin install brag@brag
```

## 02  /  ATIVE E EXPERIMENTE

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/brag
```

## PROMPT DE TESTE  /  COPIE E ADAPTE

```
Crie um vídeo de lançamento para este produto, com foco no problema, demonstração da funcionalidade principal e benefício final. Use uma estética minimalista, ritmo rápido e texto legível.
```

## 03  /  ONDE USAR

Serve para apresentar um SaaS, divulgar uma funcionalidade e gerar um vídeo para redes sociais.

## 04  /  VALIDE O RESULTADO

Tenha Node.js 22+, FFmpeg e Hyperframes disponíveis para o fluxo clássico. Confira com node --version, ffmpeg -version e npx hyperframes doctor. Revise o MP4 e os direitos dos ativos.

## ARQUITETURA DE SOFTWARE  /understand

Do guia prático do Claude Code: 10 skills do Claude, skill 07 de 10, página 10 de 15.

A /understand gera uma representação navegável da estrutura de um projeto, para identificar dependências, componentes, arquivos e pontos de entrada.

O projeto está no GitHub, em KnowifyLab/Understand-Anything.

## 01  /  INSTALE A SKILL

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

```
/plugin marketplace add KnowifyLab/Understand-Anything
/plugin install understand-anything
```

## 02  /  ATIVE E EXPERIMENTE

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente. O mapeamento vem primeiro e o painel navegável depois.

```
/understand  →  /understand-dashboard
```

## PROMPT DE TESTE  /  COPIE E ADAPTE

```
Mapeie este projeto e explique o caminho de uma requisição desde a interface até o banco de dados. Identifique os arquivos de autenticação, dependências externas e pontos que merecem testes.
```

## 03  /  ONDE USAR

Use para entrar em um projeto desconhecido, revisar uma arquitetura e investigar o impacto de mudanças.

## 04  /  VALIDE O RESULTADO

A primeira análise pode consumir muitos tokens em projetos grandes. Use o dashboard para explorar os nós e teste /understand-chat para perguntas sobre o código.

## EXECUÇÃO DE PROJETOS  /planning-with-files

Do guia prático do Claude Code: 10 skills do Claude, skill 08 de 10, página 11 de 15.

A /planning-with-files registra fases, descobertas e progresso em arquivos que continuam disponíveis quando a conversa é reiniciada.

O repositório é OthmanAdi/planning-with-files, no GitHub.

## 01  /  INSTALE A SKILL

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

```
/plugin marketplace add OthmanAdi/planning-with-files
/plugin install planning-with-files@planning-with-files
```

## 02  /  ATIVE E EXPERIMENTE

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/planning-with-files
```

## PROMPT DE TESTE  /  COPIE E ADAPTE

```
Planeje a implementação de um sistema de autenticação. Divida em fases com critérios de aceite, registre decisões e testes nos arquivos de planejamento, e atualize o progresso a cada etapa concluída.
```

## 03  /  ONDE USAR

Funciona para desenvolver um software em etapas, executar uma auditoria e conduzir pesquisa com várias fontes.

## 04  /  VALIDE O RESULTADO

Verifique task_plan.md, findings.md e progress.md. Depois de salvar o trabalho, abra uma nova sessão e peça para retomar o plano. Os hooks ajudam a restaurar o contexto registrado.

## MEMÓRIA ENTRE SESSÕES  /mem-search

Do guia prático do Claude Code: 10 skills do Claude, skill 09 de 10, página 12 de 15.

A /mem-search recupera decisões, observações e contexto de trabalhos anteriores, sem que você precise reconstruir manualmente toda a conversa.

A origem é thedotmack/claude-mem, no GitHub.

## 01  /  INSTALE A SKILL

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

```
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

## 02  /  ATIVE E EXPERIMENTE

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/mem-search
```

## PROMPT DE TESTE  /  COPIE E ADAPTE

```
Busque nas sessões anteriores deste projeto as decisões sobre autenticação, erros já corrigidos e motivos das escolhas técnicas. Resuma o que foi encontrado e cite as observações relevantes.
```

## 03  /  ONDE USAR

Use para retomar um projeto, localizar uma solução antiga e evitar repetir investigações.

## 04  /  VALIDE O RESULTADO

Reinicie o Claude Code após instalar. Configure o provedor de memória conforme sua preferência e confira os custos. Não registre senhas, chaves ou dados de clientes e revise as opções de privacidade.

## CRIAÇÃO DE NOVAS SKILLS  /skill-creator

Do guia prático do Claude Code: 10 skills do Claude, skill 10 de 10, página 13 de 15.

A /skill-creator converte tarefas repetitivas em instruções reutilizáveis, com gatilhos, etapas, recursos e testes, para melhorar sua consistência.

O pacote vem do GitHub, em anthropics/skills.

## 01  /  INSTALE A SKILL

Execute os comandos abaixo em uma sessão local do Claude Code, um de cada vez.

```
/plugin marketplace add anthropics/skills
/plugin install example-skills@anthropic-agent-skills
```

## 02  /  ATIVE E EXPERIMENTE

Abra uma nova sessão e procure o comando na lista de skills (/). Se o nome aparecer com prefixo de plugin, selecione a opção correspondente.

```
/skill-creator
```

## PROMPT DE TESTE  /  COPIE E ADAPTE

```
Crie uma skill chamada auditoria-landing-page. Ela deve analisar hierarquia visual, clareza da oferta, acessibilidade e conversão; entregar problemas priorizados e sugestões acionáveis; e incluir três casos de teste com critérios objetivos.
```

## 03  /  ONDE USAR

Serve para padronizar relatórios, criar um fluxo de conteúdo e automatizar uma revisão de qualidade.

## 04  /  VALIDE O RESULTADO

Peça ao Claude que gere o SKILL.md, teste a skill com exemplos representativos e refine sua descrição. Para os testes, use uma tarefa que deve ativá-la e outra que não deve.

## Combine as skills

Instalar é apenas o começo. Use duas ou mais habilidades em sequência para construir processos inteiros, com entregas claras em cada etapa.

## Crie e lance um produto digital

```
/planning-with-files → /unslop → /copywriting → /brag
```

## Crie e lance um produto digital (continuação)

Planeje o produto e seus requisitos. Refine a interface. Escreva a página com o contexto do público. Gere um vídeo de apresentação.

Entrega: Plano salvo, interface refinada, copy e vídeo.

## Assuma um projeto de software

```
/understand → /planning-with-files → /mem-search
```

## Assuma um projeto de software (continuação)

Mapeie a arquitetura, identifique riscos, documente etapas e recupere decisões de sessões anteriores.

Entrega: Mapa do código, plano de ação e histórico consultável.

## Crie uma operação de conteúdo

```
/obsidian-markdown → /prompt-master → /skill-creator
```

## Crie uma operação de conteúdo (continuação)

Organize referências e ideias; gere prompts específicos; transforme o fluxo aprovado em uma skill reutilizável.

Entrega: Base de conhecimento, biblioteca de prompts e skill própria.

## REGRA DE EXECUÇÃO

Peça uma entrega verificável em cada etapa, valide antes de passar para a próxima e preserve a versão anterior dos arquivos em Git ou backup.

## Instalou. E agora?

Use este checklist para diagnosticar as falhas mais comuns e manter o kit funcionando.

## O COMANDO NÃO APARECE

Abra uma sessão nova ou rode /reload-plugins. Digite / e busque o nome. Plugins podem usar um prefixo, como /nome-do-plugin:nome-da-skill.

## PLUGIN NÃO INSTALOU

Abra /plugin e confira se o marketplace foi adicionado e se o plugin está habilitado. Compare o comando com o README do repositório.

## ERRO DE DEPENDÊNCIA

Rode /doctor para checar Claude Code. Verifique git --version, node --version e, quando necessário, ffmpeg -version. Instale o componente ausente.

## A SKILL NÃO ATUA NO PROJETO

Inicie Claude Code na pasta certa. Confira o escopo do plugin e permissões de acesso. Skills locais precisam de uma pasta contendo SKILL.md.

## SEGURANÇA E MANUTENÇÃO

Antes de instalar, leia o README, o SKILL.md e os scripts/hooks. Não autorize acesso desnecessário a segredos. Atualize pelo menu /plugin e teste em um projeto de exemplo.

## DOCUMENTAÇÃO E DEPENDÊNCIAS

- Claude Code: Skills
- Claude Code: Plugins e marketplaces
- Git: Download
- Node.js: Download
- FFmpeg: Download
