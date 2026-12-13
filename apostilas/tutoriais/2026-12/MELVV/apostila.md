# Planeje 1h30 antes e gaste menos token com a IA

_2026-12-13 · tutorial_

Esta apostila ensina a sair de uma ideia de sistema para um kanban publicado no GitHub Pages, usando um andaime de software (Urdumi) que guia o planejamento antes de qualquer código. Você vai copiar e renomear o andaime, ativar o projeto com as skills /project e /helphat, publicar a pasta app no GitHub Desktop, responder o planejador e gerar o design. Por fim, vai percorrer o teste guiado de oito etapas e saber dizer, para cada funcionalidade, se ela funcionou. A ideia central é que especificação escrita reduz o gasto de token, porque o agente deixa de adivinhar a arquitetura.

## O que você terá no fim

No fim desta apostila você terá um quadro kanban em HTML, CSS e JavaScript, publicado no GitHub Pages, com tema claro, tema escuro, cartões arrastáveis e prazo por tarefa. O quadro é o exemplo que acompanha o método. A sua ideia pode ser outra, e o caminho é o mesmo.

Você também vai entender cada etapa que chega até o quadro: a cópia do andaime, a ativação do projeto no Git, as respostas do planejador, o design gerado em ferramentas separadas, a implementação pela fila de prioridade e o teste guiado. Cada etapa deixa um resultado que você consegue conferir.

Fonte: <https://github.com/vibecodersensato/projeto-kanban>

## Como isso funciona

![O andaime é copiado e renomeado, e depois segura o esqueleto enquanto o agente constrói a](figuras/02-como-isso-funciona.png)

_O andaime é copiado e renomeado, e depois segura o esqueleto enquanto o agente constrói a_

O Urdumi é um scaffold, que em português é um andaime. Ele traz uma estrutura inicial e 25 skills. Skill é uma tarefa escrita que o agente executa quando você chama essa tarefa pelo nome. Você copia a pasta, renomeia e o andaime segura o esqueleto enquanto o agente constrói a aplicação. O que vai ao ar no GitHub é só a pasta app, sem o andaime. O scaffold ainda não é open source, por isso o acesso à pasta acontece pela plataforma de alunos do Curso em Vídeo ou pelo repositório-exemplo.

O harness é o programa onde o agente roda e enxerga os arquivos do projeto. Sem essa ligação ele trabalha às cegas. Por isso o alvo do trabalho tem de ser a cópia do projeto, aberta como projeto novo no editor. O andaime não prende você a um editor: o mesmo esqueleto funciona em mais de um, e você pode trocar de ferramenta sem refazer nada.

A ideia central é a especificação antes do código. Quando você pede algo de qualquer jeito, a IA decide a arquitetura, gasta token nessa decisão e, muitas vezes, decide errado. Quando você responde um formulário sobre o porquê do projeto, os objetivos, as prioridades e as suposições, essas respostas viram decisões que o agente não toma sozinho. Esse método se chama desenvolvimento orientado por especificações (spec-driven development). Com ele, o modelo pode ser mais leve, porque o trabalho de decidir já foi feito no formulário.

## Antes de começar

Você precisa de três coisas: o Antigravity com a conta logada, o GitHub Desktop com sessão ativa e a pasta do Urdumi no computador. Para ativar o projeto, o Git e o GitHub precisam estar configurados na máquina, com o GitHub Desktop já logado na sua conta.

Para rodar o quadro no seu computador depois, o repositório-exemplo pede Node.js v26 ou superior e um navegador moderno, como Chrome, Edge, Firefox ou Safari. O Node é usado para o servidor local de desenvolvimento e para os testes automatizados. O navegador é o que abre o quadro.

Fonte: <https://github.com/vibecodersensato/projeto-kanban>

## Passo a passo: preparar o projeto

1. Copie e renomeie o andaime. No gerenciador de arquivos, duplique a pasta do Urdumi para a pasta dos seus projetos e dê a ela o nome do sistema. Sem o ZIP, use github.com/vibecodersensato/projeto-kanban. Resultado esperado: a pasta aparece com o nome novo e todos os arquivos internos do andaime.
2. Abra a pasta como projeto novo no Antigravity. Crie um projeto novo neste computador, adicione a pasta renomeada e clique em Next. Resultado esperado: a árvore inteira do andaime aparece na lateral do editor. Se a árvore não aparecer completa, a cópia não veio inteira e o passo deve ser refeito.
3. Escolha o modelo leve no nível médio. No seletor do Antigravity, marque Hidrogênio e deixe a intensidade no médio. Hidrogênio é o mais leve dos quatro nomes que o Antigravity traz. Resultado esperado: o nome do modelo aparece na caixa de conversa antes da primeira mensagem.
4. Ative o projeto com a skill de ativação. Na conversa do projeto, rode o comando /project. Você não escreve prompt nenhum. Resultado esperado: o agente roda o teste de ambiente, a verificação inicial de segurança, organiza as pastas e cria os dois repositórios Git locais.
5. Abra a conversa do agente professor. Crie outra conversa no mesmo projeto e chame a skill de ajuda com /helphat. Resultado esperado: duas conversas ativas ao mesmo tempo, uma construindo o sistema e outra explicando o que foi feito.
6. Adicione e publique a pasta app no GitHub. No GitHub Desktop, vá em File > Add Local Repository, aponte para a pasta app do projeto e confirme em Add Repository. Na barra do repositório, clique em Publish repository e confirme na janela Publish Repository. Resultado esperado: o repositório aparece na lista do GitHub Desktop e, depois da publicação, passa a existir no seu GitHub.

## Os dois comandos da ativação

O comando /project ativa o projeto. Ele testa o ambiente, faz a verificação inicial de segurança, organiza as pastas, coloca no lugar os arquivos do esqueleto e cria dois repositórios Git locais. Um guarda o andaime, e você pode voltar atrás no esqueleto inteiro se precisar. O outro guarda só a pasta app, que é a aplicação que vai para o GitHub. Essa separação diminui o risco de subir uma chave de banco ou uma senha junto com o código público.

O comando /helphat abre o agente professor. Essa conversa não constrói nada. Ela responde o que foi feito no projeto, como cada técnica foi usada e onde aquilo está escrito, porque trabalha com o contexto que gerou o código. Mantenha as duas conversas abertas: uma escreve o sistema e a outra explica o que foi escrito.

```
/project
/helphat
```

## Passo a passo: planejar com o formulário

1. Abra o planejador e o painel. Lance as duas ferramentas do andaime. O planejador é um formulário em fases que monta o prompt por você. O painel mostra quantas tarefas já foram desenvolvidas e o tamanho da parte concluída. Resultado esperado: o planejador mostra as fases e o painel mostra o progresso.
2. Responda a fase do porquê. Comece a fase um, que pergunta por que o projeto existe. Diga qual problema existe hoje, o que muda quando ele for resolvido e quem está envolvido. Resultado esperado: as respostas ficam registradas e a próxima fase libera sozinha.
3. Defina objetivos, prioridades e prazo. Escreva os objetivos e marque cada um como alta, média ou baixa. Responda se existe prazo. Resultado esperado: a lista sai ordenada pelo peso que você deu, e o agente respeita essa ordem na implementação.
4. Registre as suposições e as dependências. Responda o bloco final: o que o projeto assume e do que ele depende, como conta, serviço externo ou dado que ainda não existe. Resultado esperado: a entrevista fecha e o prompt pronto aparece na parte de baixo da ferramenta.
5. Cole o prompt em uma conversa nova. Copie o prompt gerado pelo planejador e cole em uma conversa limpa, que você renomeia como fase de planejamento. Resultado esperado: o agente começa a perguntar o que falta para fechar as especificações.
6. Confira no painel os documentos aprovados. Quando o agente parar, volte ao painel. Resultado esperado: as especificações aparecem aceitas e a fase de design fica liberada.

## Por que o planejamento leva tempo

A fase de planejamento não é rápida. No exemplo, ela levou cerca de uma hora e meia de relógio, e nenhuma linha da aplicação foi escrita nesse tempo. O que foi produzido são documentos de especificação. Esse tempo troca a adivinhação do agente por decisões escritas, e o retrabalho por pedido mal entendido tende a cair.

As respostas do planejador viram o contrato do sistema. Guarde a conversa de planejamento com um nome claro, porque é ali que as regras ficam registradas. Antes de deixar o agente construir, leia as especificações aceitas. Essa leitura é a sua revisão humana, e nenhuma ferramenta a substitui.

## Design no formulário e nas ferramentas externas

![A revisão entrega três prompts: o das telas vai ao Stitch, o da logo ao Nano Banana e o te](figuras/08-design-no-formulario-e-nas-ferramentas-e.png)

_A revisão entrega três prompts: o das telas vai ao Stitch, o da logo ao Nano Banana e o te_

O design também entra no formulário. Na parte visual do planejador, você descreve como quer as telas, qual é a personalidade do software e como a logo deve ser. Como a especificação pediu HTML e CSS, a escolha de plataforma cai automaticamente para web. Ao fechar a fase, a revisão entrega três prompts: um para gerar as telas, um para gerar a logo e um que volta para o agente. Copie os três e deixe separados.

O primeiro prompt vai para o Stitch, a ferramenta de design do Google, em stitch.withgoogle.com. O segundo vai para o Nano Banana, o gerador de imagem documentado no AI Studio. O terceiro volta para o agente, que lê o que veio das duas ferramentas e escreve a especificação de interface: cor, tipografia, tela e comportamento. Assim, a estética do sistema vira documento e deixa de ser palpite de última hora.

Fonte: <https://stitch.withgoogle.com>

## Passo a passo: design e construção

1. Preencha a parte visual e pegue os três prompts. No planejador, abra a parte visual e descreva telas, personalidade do software e logo. Resultado esperado: a revisão entrega três prompts prontos. Copie os três e deixe separados.
2. Gere as telas no Stitch. Em stitch.withgoogle.com, abra um projeto do tipo web, cole a especificação e deixe a ferramenta construir as telas. Depois, use o zoom para encaixar todas, selecione tudo e exporte como zip. Resultado esperado: o zip chega com as telas, e a pasta com elas vai para a área de design dentro dos documentos do andaime. Se a exportação falhar, ajuste o que está marcado e exporte de novo.
3. Gere a logo no Nano Banana. Em aistudio.google.com/docs/image-generation, crie uma imagem em proporção quadrada e cole o segundo prompt. Resultado esperado: quatro versões de logo aparecem e você escolhe uma.
4. Volte ao agente com o terceiro prompt. Cole o prompt na conversa de planejamento. Resultado esperado: o agente lê o que veio do Stitch e da ferramenta de imagem e escreve a especificação de interface.
5. Implemente pela fila de prioridade. Copie o prompt de implementação no painel ou use o comando de implementação da tela. Resultado esperado: o agente implementa uma feature por vez, na ordem da fila, e a pasta app ganha a estrutura da aplicação, com assets, CSS e JavaScript. Se ele achar que algo marcado como alta é secundário, vai perguntar antes de escrever código. Confirme a média e ele reorganiza a fila.

## Rodar e testar o quadro no computador

Depois da implementação, o quadro pode ser rodado localmente com o servidor de desenvolvimento. O comando npx serve . sobe a aplicação a partir da pasta do projeto. O comando node --test roda os testes automatizados. O comando npx prettier --check . verifica se a formatação está como esperada. Os três comandos aparecem na ordem em que o repositório-exemplo os apresenta.

Esses comandos exigem Node.js v26 ou superior. Antes de rodá-los, confira a versão instalada na máquina. No teste guiado da implementação, o agente sobe a aplicação local por conta própria, então esses comandos servem para você repetir o teste depois, sem o agente.

```
npx serve .
node --test
npx prettier --check .
```

Fonte: <https://github.com/vibecodersensato/projeto-kanban>

## Exemplo completo

Exemplo: o quadro usado como caso neste método se chama Quadro Vivo. É um organizador visual de tarefas por etapa, para projetos pessoais e pedidos de clientes. Ele abre com as colunas A fazer, Fazendo e Feito, e guarda os cartões no próprio navegador, sem cadastro. Imagine que você quer o mesmo quadro para as suas tarefas. Você copia o andaime, renomeia a pasta para o nome do seu sistema e segue a ordem da seção de passos.

No planejador, a fase do porquê pede o problema em termos concretos. No exemplo, a dor é ter várias etapas e tarefas abertas ao mesmo tempo sem enxergar o que está parado. Nos objetivos, cada item recebe alta, média ou baixa. As suposições registram do que o quadro depende, e o exemplo não tem prazo obrigatório para o projeto. Quando a especificação está aceita, o design sai em telas, logo e interface, e a implementação segue a fila de prioridade.

O repositório-exemplo descreve o que o quadro publicado faz: títulos de cartão de até 100 caracteres, descrição de até 1.000 caracteres, até 5 etiquetas coloridas, até 10 quadros independentes, de 1 a 8 colunas por quadro e arquivamento de cartões concluídos. Esses números são do próprio exemplo. Não valem como regra para o seu sistema, que terá os próprios limites, definidos no planejamento.

Fonte: <https://github.com/vibecodersensato/projeto-kanban>

## Teste de pronto

O teste guiado tem oito etapas. Em cada uma, o agente pergunta se a funcionalidade funcionou, não funcionou ou não deu para testar. A sua resposta fecha o passo. Use a lista abaixo para conferir cada ponto no navegador.

- [ ] Logo: a logo escolhida aparece no quadro, no lugar em que foi especificada.
- [ ] Tema claro: o quadro abre com o tema claro e a troca funciona.
- [ ] Tema escuro: ao alternar o tema, as cores mudam para o escuro sem perder o conteúdo.
- [ ] Cartão novo: é possível criar um cartão com título e prazo, e ele aparece na coluna A fazer.
- [ ] Arrastar: um cartão muda de coluna quando você o arrasta.
- [ ] Atraso: um cartão com prazo vencido aparece destacado como Vencido.
- [ ] Prazo do dia: um cartão que vence hoje aparece destacado como Vence hoje.
- [ ] Persistência: ao voltar ao quadro em outra visita, os cartões continuam salvos no navegador.
- [ ] Publicação: antes de publicar, a verificação de vazamento roda e a publicação sai pelo GitHub Pages.

## Erros comuns e cuidados

- Trabalhe sempre na cópia. Abrir o andaime original no lugar da cópia mistura os arquivos e atrapalha o projeto.
- Publique só a pasta app. A raiz do projeto guarda o esqueleto do andaime. A publicação no GitHub Desktop é da pasta app.
- Use prioridade com critério. Marcar tudo como alta tira o sentido da fila, e o núcleo do sistema pode sair por último.
- Confira a exportação do Stitch. Nem toda seleção exporta em zip. Ajuste o que está marcado e exporte de novo.
- Responda cada teste com cuidado. Quando você diz que uma função não funcionou, a correção vai só para aquela funcionalidade, e não para o projeto inteiro.
- Trate a economia de token como hipótese até medir. O método aposta que a especificação gasta menos token do que pedir de qualquer jeito. Compare na sua própria conta antes de afirmar o ganho.
- Não suponha que o modelo leve decide melhor. Ele funciona porque a especificação já decidiu o que importa. Se a especificação estiver vaga, ele vai errar do mesmo jeito.
- Confira chaves e senhas antes de publicar. A separação entre o repositório do andaime e o da aplicação ajuda, e a verificação de vazamento roda antes da publicação. Mesmo assim, revise a pasta app antes de publicar.
- Use os nomes exatos dos comandos: /project para ativar e /helphat para o agente professor.

## Glossário

- Andaime (scaffold): estrutura inicial copiada e renomeada. Sustenta a construção e não vai ao ar.
- Skill: tarefa escrita que o agente executa quando você chama pelo nome.
- Harness: programa onde o agente roda e enxerga os arquivos do projeto.
- Especificação: documento com as regras do sistema, escrito antes do código.
- Desenvolvimento orientado por especificações (spec-driven development): método em que o código nasce de documentos aceitos.
- Vibe coding: pedir código de qualquer jeito e aceitar o palpite de volta da IA.
- Token: pedaço de texto que o modelo lê e escreve. É o que se paga em cada rodada.
- Modelo leve: versão menor de um modelo de IA, com custo menor por rodada.
- Repositório Git local: pasta com o histórico de versões guardado no seu computador.
- GitHub Desktop: aplicativo que publica repositórios no GitHub sem comandos de Git.
- GitHub Pages: hospedagem de sites estáticos a partir do GitHub.
- Kanban: quadro com colunas por etapa, em que cada tarefa é um cartão.
- Stitch: ferramenta de design do Google que gera telas a partir de texto.
- Nano Banana: gerador de imagem, documentado no AI Studio do Google, usado para a logo.

## Plano de 7 dias

- Dia 1: copie e renomeie o andaime e abra a pasta como projeto no Antigravity.
- Dia 2: escolha o modelo leve no nível médio e rode /project para ativar o projeto.
- Dia 3: chame /helphat no agente professor e publique a pasta app pelo GitHub Desktop.
- Dia 4: abra o planejador e o painel e responda a fase do porquê.
- Dia 5: defina objetivos, prioridades e prazo, e registre as suposições e dependências.
- Dia 6: cole o prompt na conversa nova e confira no painel os documentos aprovados.
- Dia 7: preencha a parte visual, gere as telas e a logo, volte ao agente, implemente e percorra o teste de pronto.

## Para onde ir depois

- Planeje uma ideia sua do porquê às suposições antes de abrir qualquer conversa de construção.
- Leia o README do repositório-exemplo projeto-kanban e rode o quadro com npx serve . no seu computador.
- Explore o repositório google-labs-code/stitch-skills para entender como skills de design são escritas e usadas.
- Acompanhe a documentação de plugins do Antigravity em antigravity.google/docs/plugins, se quiser organizar os seus plugins.
- Pratique a conversa do agente professor: pergunte por que uma decisão do projeto foi escrita daquele jeito.

## Além do vídeo

- Configuração do servidor MCP do Stitch para agentes como Antigravity, Claude Code, Codex e Cursor, descrita no repositório google-labs-code/stitch-skills.
- Compatibilidade do andaime com Cloud Code, Codex e Cursor, citada como alternativa para quem já tem créditos nessas ferramentas.
- Oferta do Gemini para estudantes universitários, com assinatura Plus, citada como forma de acesso ao Antigravity.
- Contexto histórico da técnica: análise estruturada de sistemas, desenvolvimento ágil, Scrum e Waterfall, de onde o método herda parte das ideias.
- Uso do andaime para vários projetos em paralelo, com cópias independentes, cada uma com o próprio histórico e as próprias especificações.
