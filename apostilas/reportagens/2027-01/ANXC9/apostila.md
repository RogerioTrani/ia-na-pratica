# As 53 skills de marketing começam pelo seu arquivo

_2027-01-01 · reportagem_

O marketingskills reúne 53 skills de marketing em um repositório aberto e gratuito, sob licença MIT, para agentes de IA como o Claude Code e o Codex. Cada skill começa lendo um arquivo de contexto que você escreve sobre o seu produto, e esse documento direciona todo o trabalho que sai depois. Nesta apostila você aprende a montar o contexto, escolher uma rota de instalação e acionar as skills no dia a dia. Também estão aqui a atualização da v1.x para a v2.0, as bibliotecas companheiras e os limites registrados no próprio repositório. Ao terminar, você consegue instalar o pacote no seu agente e colocar uma tarefa real de marketing para rodar com o seu posicionamento.

## Como usar esta lista

Os itens desta apostila são peças de um mesmo conjunto: um pacote aberto de 53 skills de marketing para agentes de IA, mais as rotas de instalação e as bibliotecas que se ligam a ele. Uma skill é um arquivo em markdown com instruções prontas para conduzir uma tarefa, e todas compartilham a mesma base, o documento de contexto do seu produto. O pacote foi pensado para quem trabalha com marketing técnico e para fundadores que querem usar agentes de código em conversão, texto, SEO e medição.

A ordem de leitura sugerida começa pelo contexto e segue pelas rotas de instalação; escolha a rota do agente que você já usa e ignore as outras por enquanto. As seções finais cobrem a atualização de versão e os cuidados que evitam uma instalação que parece ter funcionado mas não grava onde o agente lê.

1. Escolha um trabalho real de marketing da semana, como melhorar a conversão de uma página de preços; o resultado esperado é uma tarefa concreta para testar o pacote.
2. Crie o arquivo de contexto com a skill product-marketing, preenchendo produto, público, posicionamento, concorrente e tom de voz; o resultado esperado é o arquivo .agents/product-marketing.md dentro do projeto.
3. Instale poucas skills primeiro, como conversão e copywriting, pela rota do npx descrita adiante; o resultado esperado é a pasta de skills do seu agente preenchida.
4. Peça a tarefa em linguagem natural e confira se a resposta parte do seu contexto; o resultado esperado é uma recomendação alinhada ao seu produto e ao seu público, em vez de um texto genérico.

Fonte: <https://github.com/coreyhaines31/marketingskills>

## O pacote marketingskills

Uma skill é um arquivo em markdown, o formato de texto simples com marcação leve, que dá ao agente conhecimento especializado e um fluxo de trabalho para uma tarefa específica. Quando você adiciona essas skills ao projeto, o agente reconhece que está diante de uma tarefa de marketing e aplica os métodos descritos ali. O marketingskills reúne 53 dessas skills, com código aberto em github.com/coreyhaines31/marketingskills e site próprio em marketing-skills.com. A licença MIT permite usar e adaptar o conteúdo como quiser.

A compatibilidade cobre o Claude Code, o OpenAI Codex, o Cursor, o Windsurf e qualquer agente que suporte a Agent Skills spec, o acordo que define onde e como o agente encontra cada arquivo. É essa spec que permite instalar a mesma biblioteca em ferramentas diferentes sem reescrever nada.

O painel do repositório registra 70,4 mil estrelas, 10,5 mil forks, 421 pessoas acompanhando e 1.944 commits na branch principal. Estrelas e forks medem interesse e reuso do código pela comunidade, não resultado de marketing. Para dimensionar a plataforma onde o pacote vive, a página de login do GitHub fala em mais de 225 milhões de pessoas e mais de 800 milhões de projetos.

- Conversão e formulários: Página, cadastro, onboarding, popup e paywall.
- Conteúdo, copy e e-mail: escrita, edição, cold e-mail, sequência automática, social, imagem e vídeo.
- SEO e descoberta: Auditoria, resposta de IA, links, páginas em escala, arquitetura, comparativos e dados estruturados.
- Mídia paga e distribuição: Campanha, criativo e evento.
- Medição e teste A/B: Analytics, atribuição e rastreio de conversão.
- Retenção e churn: Cancelamento e oferta de permanência.
- Crescimento e comunidade: Co-marketing, ferramenta gratuita e indicação.
- Estratégia e monetização: Ideias de marketing, psicologia, lançamento e preço.
- Vendas e RevOps: Rota de receita, material comercial, prospecção e diretórios.

Fonte: <https://github.com/coreyhaines31/marketingskills>

## product-marketing

A product-marketing é a skill que escreve e atualiza o arquivo de contexto do produto, em .agents/product-marketing.md. Lá entram produto, público, posicionamento, concorrente e tom de voz. Toda skill do pacote checa esse documento antes de começar qualquer tarefa, e o repositório a descreve como a fundação do conjunto. Sem o arquivo, cada skill escolhe sozinha quem é o seu produto e para quem escreve; com ele, o texto que você escrever vira o padrão de tudo que sai depois.

Por isso o pacote funciona como uma corrente em que uma skill usa o resultado da outra. A copywriting conversa com a cro e com o ab-testing; a customer-research alimenta a copywriting, a cro e o trabalho sobre concorrentes; a revops se liga ao material de vendas e ao cold-email; a seo-audit conversa com a schema e com a ai-seo. Cada skill tem uma seção de skills relacionadas com o mapa completo dessas ligações.

Imagine que você vende um software de agendamento para clínicas. Se o documento de contexto diz que o público são recepcionistas sobrecarregadas e o tom é direto e sem jargão, a copywriting e a cro trabalham a partir disso. Para agências com vários clientes, cada marca ganha a própria pasta em .agents/brands/<slug>/ ou ./brands/<slug>/, no mesmo formato, junto do arquivo de checagens do cliente; basta nomear a pasta do cliente ao rodar a skill.

- Tecnologia: Arquivo markdown em .agents/product-marketing.md, lido por todas as skills antes de qualquer tarefa.
- Como começar: Peça ao agente para criar ou atualizar o documento de contexto do produto e preencha produto, público, posicionamento, concorrente e tom de voz.
- Antes de usar as outras skills, leia o documento gerado e corrija o que não representa o seu negócio; ele será a base de todas as respostas.

Fonte: <https://github.com/coreyhaines31/marketingskills>

## O uso no dia a dia

Depois de instalado, o uso é conversa normal com o agente. Um pedido como 'quero mais conversão nesta página de preços' aciona a cro; texto para a home chama a copywriting; rastreio de cadastro no GA4 chama a analytics; uma sequência de cinco e-mails de boas-vindas chama a emails. Quem já sabe o que quer chama a skill direto pela barra de comando, com os três exemplos abaixo.

Duas skills merecem atenção pelo formato. A marketing-ideas traz 140 ideias de marketing para produtos de software, úteis quando falta pauta. A customer-research organiza falas, avaliações e feedback de clientes em material de trabalho que alimenta outras skills. Para devolver melhorias ao pacote, a rota é a de sempre no GitHub: issue para problema e pull request para melhoria, com as regras no CONTRIBUTING.md.

```
/cro
/emails
/seo-audit
```

Fonte: <https://github.com/coreyhaines31/marketingskills>

## npx skills

A rota recomendada é o instalador skills, chamado por npx. Ele reconhece os agentes instalados na máquina e pergunta onde gravar: no Claude Code, as skills vão para .claude/skills/; nos agentes universais, a pasta compartilhada é .agents/skills/. O primeiro comando abaixo traz as 53 de uma vez, o segundo instala só as escolhidas e o terceiro lista o que existe.

Pedir a instalação de dentro de uma sessão de agente muda o destino: o instalador roda sem perguntas e pode gravar só em .agents/skills/, pasta que o Claude Code não lê. A saída é passar o agente explícito, como na quarta linha. Quem prefere o GitHub CLI usa a última linha, ainda em preview; sem --all ele pergunta quais skills instalar, e --agent claude-code grava em .claude/skills/.

- Tecnologia: Instalador skills via npx, com suporte a escolher skills, listar tudo e mirar um agente específico.
- Como começar: Rode o comando com --all para o pacote completo ou com --skill para um subconjunto, no terminal do projeto; o resultado esperado é a pasta de skills do agente escolhida e preenchida.

```
npx skills add coreyhaines31/marketingskills --all
npx skills add coreyhaines31/marketingskills --skill cro copywriting
npx skills add coreyhaines31/marketingskills --list
npx skills add coreyhaines31/marketingskills -a claude-code
gh skill install coreyhaines31/marketingskills --all
```

Fonte: <https://github.com/coreyhaines31/marketingskills>

## Claude Code

O Claude Code tem sistema de plugin próprio, e o pacote entra por ele em dois passos: adicionar o marketplace do repositório e instalar o marketing-skills, que traz todas as skills. Os dois primeiros comandos abaixo rodam dentro da sessão interativa.

O comando /plugin só existe na sessão interativa do CLI. No Claude Code do navegador, no GitHub Actions e em outros ambientes não interativos aparece o aviso de que /plugin não está disponível; nesses casos, use os dois comandos de terminal equivalentes, as duas últimas linhas do bloco.

- Tecnologia: Sistema de plugins do Claude Code, com marketplace apontando para o repositório.
- Como começar: Na sessão interativa, adicione o marketplace e instale o pacote com os dois primeiros comandos; o resultado esperado é o marketing-skills disponível na sessão.
- Em ambiente não interativo, rode os dois comandos claude plugin no terminal; o resultado esperado é o mesmo pacote instalado sem abrir sessão.

```
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
claude plugin marketplace add coreyhaines31/marketingskills
claude plugin install marketing-skills @marketingskills
```

Fonte: <https://github.com/coreyhaines31/marketingskills>

## OpenAI Codex

No OpenAI Codex, o marketplace entra pelo comando de terminal abaixo. Depois você abre a lista de plugins dentro da sessão com /plugins e escolhe marketing-skills para instalar tudo. Quando sair versão nova, o comando de upgrade busca as releases seguintes.

A lógica serve para quem alterna entre dois agentes no dia: a mesma lista de skills, dois caminhos de instalação. O pacote instalado é o mesmo do repositório, então o documento de contexto vale para os dois.

- Tecnologia: Sistema de plugins do Codex, com marketplace próprio.
- Como começar: Adicione o marketplace pelo terminal, abra /plugins na sessão e selecione marketing-skills; o resultado esperado são as 53 skills instaladas.
- Para atualizar depois, rode o comando de upgrade; o resultado esperado são as releases mais recentes disponíveis.

```
codex plugin marketplace add coreyhaines31/marketingskills
/plugins
codex plugin marketplace upgrade
```

Fonte: <https://github.com/coreyhaines31/marketingskills>

## SkillKit

Para quem usa vários agentes ao mesmo tempo, o SkillKit instala as skills em Claude Code, Cursor, Copilot e outros numa tacada só, aceitando as mesmas opções de escolher skills ou listar tudo.

O caminho manual dá controle total: clonar o repositório, copiar a pasta de skills para .agents/skills/ ou, em vez de copiar, fixar o pacote como submodule em .agents/marketingskills e referenciar as skills a partir de .agents/marketingskills/skills/. O submodule facilita puxar atualizações depois. Também dá para abrir um fork, editar cada skill para a sua necessidade e clonar esse fork nos projetos.

- Tecnologia: SkillKit via npx para múltiplos agentes, ou git puro para clone, cópia e submodule.
- Como começar: Rode o comando do SkillKit para espalhar as skills pelos agentes da máquina; o resultado esperado é o mesmo pacote disponível em cada um.
- No caminho manual, clone o repositório e copie ou fixe a pasta de skills no projeto; o resultado esperado são os arquivos dentro de .agents/skills/ ou .agents/marketingskills/.

```
npx skillkit install coreyhaines31/marketingskills
npx skillkit install coreyhaines31/marketingskills --skill cro copywriting
npx skillkit install coreyhaines31/marketingskills --list
git clone https://github.com/coreyhaines31/marketingskills.git
cp -r marketingskills/skills/* .agents/skills/
git submodule add https://github.com/coreyhaines31/marketingskills.git .agents/marketingskills
```

Fonte: <https://github.com/coreyhaines31/marketingskills>

## Claude Web

Quem usa o Claude pelo navegador instala pacote por pacote, sem terminal. Nos Releases do repositório há um ZIP por skill, no formato <nome>-claude-web.zip, cada um com uma única skill dentro. O pacote de web traz uma descrição revisada e mais curta, mantendo instruções e recursos.

Não suba o Source code (zip) que o GitHub anexa a todo release: ele contém o repositório inteiro, e o Claude rejeita. O manifest anexado aos ZIPs de web lista as skills cuja descrição ainda precisa de revisão, e as notas do release resumem as omissões.

- Baixe nos Releases o arquivo da skill desejada, no formato <nome>-claude-web.zip; o resultado esperado é um ZIP com uma única skill.
- Confira se as permissões da conta e a execução de código permitem skills; sem isso o envio não funciona.
- No Claude, siga Customize → Skills → + Create skill → Upload a skill e envie o arquivo; o resultado esperado é a skill disponível na conta.

Fonte: <https://github.com/coreyhaines31/marketingskills/releases>

## Perplexity Computer

Para o Perplexity Computer existem ZIPs próprios, no formato <nome>-perplexity.zip, enviados pelo menu de plugins da plataforma. Nesses pacotes o arquivo de instrução SKILL.md fica na raiz, porque essa é a exigência do Perplexity.

Os ZIPs de código-fonte e de Claude web colocam a skill dentro de uma pasta, então não sobem no Perplexity. Baixar o pacote certo para a plataforma certa evita o erro de upload.

- Baixe nos Releases o <nome>-perplexity.zip da skill desejada; o resultado esperado é um pacote com SKILL.md na raiz.
- No Perplexity Computer, siga Plugins → Add custom → Skill → Upload skill e envie o arquivo; o resultado esperado é a skill instalada na plataforma.

Fonte: <https://github.com/coreyhaines31/marketingskills/releases>

## design-skills

A design-skills é a biblioteca companheira de design: auditoria e estratégia de marca, direção criativa, logo e aplicação em web, material e motion. Ela lê exatamente o mesmo arquivo .agents/product-marketing.md para entender público, tom de voz e concorrente, e nunca escreve nele. Em troca, escreve .agents/brand.md e .agents/design.md, documentos que as skills de imagem, criativo de anúncio, vídeo, social e material de vendas leem para trabalhar com as cores, a tipografia e os arquivos de logo do projeto.

A porta de entrada é a skill brand. Com a URL do seu site, ela rastreia as páginas, segue links para redes sociais e imprensa, reúne os arquivos existentes da marca, confirma o conjunto de concorrentes com você e roda uma auditoria em nove categorias, com um veredito sobre o quanto deve mudar: Revolution, Evolution ou Optimization. A única entrada que ela não consegue inferir é o seu apetite por mudança, do refinamento incremental à transformação; informe se souber, porque isso direciona o caminho recomendado.

A biblioteca não tem dependências obrigatórias: cada skill roda como está, e os geradores de imagem conectados apenas aceleram o trabalho. Cada arquivo de skill também pode ser lido e executado à mão, sem agente.

- Tecnologia: Skills em markdown para Claude Code, Codex, Cursor e outros hosts da Agent Skills spec, sob MIT.
- Como começar: Instale com o comando abaixo e rode a skill brand com a URL do seu site; o resultado esperado é a auditoria da marca e a indicação do próximo passo.
- Sem site ainda, informe o nome e a ideia; a brand mapeia o cenário visual dos concorrentes e encaminha para a estratégia.

```
npx skills add zstvns/design-skills --all
/brand yourbrand.com
```

Fonte: <https://github.com/zstvns/design-skills>

## marketingskills-tr

A mesma arquitetura viaja para outros mercados. A marketingskills-tr é a localização turca do pacote: 55 skills sob MIT, das quais 53 vêm adaptadas do repositório original e 2 foram escritas para lá, a pazarlama-mevzuati e a pazaryeri-listeleme. Leis, meios de pagamento e plataformas locais entram no lugar dos americanos: KVKK, İYS, a Lei do Consumidor 6502, as regras do conselho de publicidade, o iyzico e a Trendyol.

O pacote entra como plugin próprio do Claude Code, com o identificador pazarlama @marketingskills-tr, e a instalação é por projeto, por um dos dois comandos abaixo. Ele exige o Claude Code e o Python 3.9 ou mais novo. Todo mês a versão confere o repositório original e abre issue quando alguma skill muda, um jeito simples de manter uma localização sem perder as atualizações de origem.

Para quem trabalha fora da Turquia, o valor está no modelo: o contexto legal e comercial de um mercado pode ser trocado sem refazer a arquitetura das skills.

- Tecnologia: Plugin do Claude Code instalado por script Python, por projeto.
- Requisitos: Claude Code e Python 3.9 ou mais novo.
- Como começar: Rode um dos comandos abaixo na pasta do projeto; o resultado esperado são as 55 skills instaladas para aquele projeto.

```
python install.py
python install.py --proje "<caminho>"
```

Fonte: <https://github.com/berkantshn/marketingskills-tr>

## Da v1.x para a v2.0

![v2.0: page-cro e form-cro viram cro; ab-test-setup passa a ser ab-testing.](figuras/13-da-v1-x-para-a-v2-0.png)

_v2.0: page-cro e form-cro viram cro; ab-test-setup passa a ser ab-testing._

A v2.0 renomeia 17 skills e junta page-cro e form-cro numa única cro. Entre as renomeações estão ab-test-setup para ab-testing, analytics-tracking para analytics, paid-ads para ads, social-content para social, email-sequence para emails, pricing-strategy para pricing, schema-markup para schema e competitor-alternatives para competitors.

Na atualização, as pastas antigas não somem sozinhas: a v2.0 instala ao lado da v1.x, e você vê skills/page-cro/ e skills/cro/ juntas no diretório de instalação. A limpeza é manual, com o bloco abaixo, rodado a partir do diretório onde as skills foram instaladas.

1. Abra o diretório de instalação, como .agents/skills/ ou .claude/skills/, e confira se há pastas com nomes antigos ao lado das novas; o resultado esperado é identificar o que sobrou da v1.x.
2. Rode o bloco abaixo a partir desse diretório para remover as pastas antigas; o resultado esperado é só as pastas da v2.0 no lugar.
3. Reinstale pelo método de instalação que você já usou, descrito nas seções anteriores; o resultado esperado é a versão atual completa no diretório.

```
rm -rf page-cro form-cro \
  ab-test-setup analytics-tracking aso-audit competitor-alternatives \
  email-sequence free-tool-strategy launch-strategy onboarding-cro \
  paid-ads paywall-upgrade-cro popup-cro pricing-strategy \
  product-marketing-context referral-program schema-markup \
  signup-flow-cro social-content
```

Fonte: <https://github.com/coreyhaines31/marketingskills>

## Migrar o arquivo de contexto

![Contexto: de .claude/product-marketing-context.md para .agents/product-marketing.md.](figuras/14-migrar-o-arquivo-de-contexto.png)

_Contexto: de .claude/product-marketing-context.md para .agents/product-marketing.md._

O arquivo de contexto mudou de endereço na v2.0: saiu de .claude/ para .agents/ e passou de product-marketing-context.md para product-marketing.md. As skills ainda procuram o caminho e o nome antigos como reserva, então nada quebra se você não migrar; mover o arquivo deixa o projeto no padrão novo.

O bloco abaixo cria a pasta .agents e tenta as duas movimentações possíveis: a primeira cobre o arquivo já com nome novo que ficou em .claude/, a segunda cobre o nome legado. O trecho 2> /dev/null silencia o erro de arquivo inexistente, então rodar as duas linhas funciona mesmo quando só uma delas se aplica.

1. Rode o bloco abaixo na raiz do projeto; o resultado esperado é a pasta .agents criada.
2. Confira o arquivo em .agents/product-marketing.md; o resultado esperado é o seu contexto de produto no caminho novo, pronto para a v2.0.

```
mkdir -p .agents
mv .claude/product-marketing.md .agents/product-marketing.md 2> /dev/null
mv .claude/product-marketing-context.md .agents/product-marketing.md 2> /dev/null
```

Fonte: <https://github.com/coreyhaines31/marketingskills>

## Quem financia a biblioteca

A biblioteca é gratuita e sob MIT, e quem financia o trabalho são as integrações de parceiros verificados. Elas são declaradas e aparecem ao lado das opções neutras; o repositório afirma que isso não muda o que as skills centrais recomendam. As regras e os limites estão em tools/PARTNERS.md.

No rastreio, a Converly faz conversão no servidor, disparada quando alguém envia um formulário, agenda uma reunião ou inicia um chat. Ela afirma passar click IDs e identificadores para o Enhanced Conversions do Google e para um match quality mais forte no Meta, cobrindo cerca de 100 ferramentas, com CLI e MCP para o agente configurar. Nos dados, a AISA se apresenta como uma chave só com pagamento por uso, no lugar de assinar cada plataforma: dados de SEO, busca, social e mercado de Similarweb, Semrush, Ahrefs, DataForSEO, Tavily, Reddit e X, por REST ou MCP, pagando só pelas chamadas feitas.

No SEO, a Manifold MCP oferece um único login de servidor MCP com dados ao vivo de busca do Google, respostas de IA, Search Console, Analytics e várias redes, sem conta em cada plataforma; o plano gratuito inclui 250 credits por mês. A AISA cobra só pelas chamadas feitas, e a escolha entre eles e as opções neutras continua sua.

Fonte: <https://github.com/coreyhaines31/marketingskills>

## Cuidados

Os pontos abaixo estão registrados no próprio repositório e mudam o resultado da instalação quando passam batido. Confira cada um antes de confiar que o pacote está pronto para uso.

- O comando /plugin existe só na sessão interativa do Claude Code CLI; no navegador e no GitHub Actions, use npx skills ou os comandos claude plugin.
- Rodar o instalador de dentro de uma sessão de agente pode gravar só em .agents/skills/, pasta que o Claude Code não lê; passe o agente explícito com -a claude-code.
- O comando gh skill install está em preview.
- Não suba o Source code (zip) anexado a cada release: ele contém o repositório inteiro e o Claude rejeita.
- Instalar por ZIP não configura CLI local, servidor MCP, credenciais nem skills relacionadas; cada integração dessas exige configuração própria.
- Na passagem da v1.x para a v2.0, as pastas com nomes antigos continuam no diretório até a limpeza manual; remova-as antes de considerar a atualização concluída.
- No Claude Web, as permissões da conta e a execução de código precisam permitir skills.
- O manifest anexado aos ZIPs de Claude web lista as skills cuja descrição ainda precisa de revisão, e as notas de release resumem omissões e limitações de cliente não verificadas.
- As integrações de parceiros são pagas e financiam o trabalho; as regras estão em tools/PARTNERS.md, e a afirmação de que elas não influenciam as recomendações centrais é do próprio repositório.

Fonte: <https://github.com/coreyhaines31/marketingskills>

## Glossário

- Skill: Arquivo de instruções em markdown que ensina o agente a conduzir uma tarefa específica.
- Markdown: Formato de texto simples com marcação leve, legível por pessoas e por máquinas.
- Agente de código: Ferramenta de IA que executa tarefas no projeto, como Claude Code e Codex.
- Agent Skills spec: Acordo que define onde e como o agente encontra e aplica os arquivos de skill.
- CLI: Programa de linha de comando, usado no terminal.
- Npx: comando que executa um pacote Node direto do registro, sem instalação prévia.
- Plugin: Pacote que adiciona funções a um agente por dentro do sistema dele.
- Marketplace: Lista de pacotes que o agente consegue instalar.
- MCP: Protocolo que conecta o agente a servidores de dados e ferramentas externas.
- Licença MIT: Licença aberta que permite usar, adaptar e redistribuir o código.
- CRO: Otimização da taxa de conversão, o trabalho de fazer mais visitantes virarem clientes.
- SEO: Otimização para mecanismos de busca.
- Teste A/B: Comparação de duas versões de uma página ou mensagem para ver qual converte mais.
- Churn: Taxa de cancelamento de clientes.
- RevOps: Operações de receita, a organização do fluxo entre marketing e vendas.
- Fork: Cópia de um repositório na sua conta, para editar à vontade.
- Submodule: Repositório fixado dentro de outro, que pode ser atualizado puxando a origem.
- Commit: Registro de uma alteração no histórico do repositório.

## Para onde ir depois

Escolha um trabalho real da semana e escreva o arquivo de contexto antes de instalar qualquer skill. O pacote entrega 53 formas de trabalhar marketing, e a direção vem do seu documento; com ele pronto, o agente trabalha no seu marketing em vez de adivinhar quem é o seu cliente.

- Escreva o arquivo de contexto com a skill product-marketing e defina uma pessoa da equipe como dona dele, com data de revisão.
- Instale só cro, copywriting e seo-audit pela rota do npx e rode a tarefa escolhida.
- Compare a saída com o seu documento: se o texto ignorar público ou posicionamento, revise o contexto antes de gerar mais.
- Se o trabalho incluir visual, instale a design-skills e rode a brand para produzir os arquivos de marca que as skills de imagem e criativo leem.
- Abra uma issue no repositório quando encontrar problema, ou um pull request com melhoria, seguindo o CONTRIBUTING.md.

Fonte: <https://github.com/coreyhaines31/marketingskills>

## Além do vídeo

- O repositório aponta o guia Coding for Marketers para quem está começando no terminal e em agentes de código.
- O fluxo guiado de conexão de ferramentas, em tools/SETUP.md, prepara credenciais com escopo e um primeiro resultado somente de leitura das contas de marketing.
- A skill marketing-council reúne pareceres de vários especialistas sobre uma decisão de marketing.
- A skill marketing-loops define trabalho recorrente de marketing que o agente roda por cadência ou gatilho.
- A skill offers trabalha a oferta em si, incluindo como adicionar urgência de forma honesta.
- A skill sms cobre marketing por SMS, MMS e WhatsApp.
- A skill public-relations cuida de imprensa e cobertura de mídia.
- A skill influencer-marketing trata de parcerias com criadores e embaixadores.
- A skill aso audita e otimiza listagens na App Store e no Google Play.
- A skill reverse-engineer-marketing faz teardowns de crescimento de outras empresas, com jogadas para copiar.
- Entre os parceiros verificados também estão AdPlug (gestão de mídia paga), Ploy (site e crescimento), Omnia (visibilidade em busca de IA), Livestorm (webinars) e AXL (vendas e marketing com MCP hospedado).
- A design-skills traz em examples/magister/ uma marca levada por todas as skills, como referência do resultado antes de começar.
