# Acabou a garimpagem manual com 5 frentes de busca por clientes

_2026-12-01 · tutorial_

Esta apostila ensina a instalar a First Customer Finder, uma skill do Claude Code que pesquisa em fontes públicas pessoas que reclamam do problema que o seu produto resolve. Você vai conferir o Node.js e o Python, instalar a skill com o npx e confirmar que ela está na lista. Depois aprende a pedir a primeira pesquisa e a abrir o relatório HTML. Por fim, sabe conferir cada possível cliente pelo link do post, pela nota e pela mensagem pronta antes de decidir o que fazer.

## O que você terá no fim

Ao final desta apostila, você terá a skill First Customer Finder instalada no Claude Code e uma primeira pesquisa de possíveis clientes para o seu produto. A pesquisa sai num relatório em HTML, que você abre no navegador.

Cada possível cliente aparece com o link do post onde a pessoa falou do problema, uma nota de 0 a 100 e uma mensagem de abordagem já escrita. Você vai saber ler esse relatório, testar se ele faz sentido e decidir o próximo passo com as suas próprias mãos.

A skill só pesquisa. Ela não manda mensagem, não comenta e não segue ninguém. Quem decide se e como falar com cada pessoa é você.

## Como isso funciona

![A skill lê o site, pesquisa em cinco frentes e abre a página original de cada sinal antes](figuras/02-como-isso-funciona.png)

_A skill lê o site, pesquisa em cinco frentes e abre a página original de cada sinal antes_

A skill é um conjunto de instruções que ensina o Claude a fazer uma pesquisa específica. Você passa o endereço do seu site e ela segue cinco etapas. Primeiro, lê o seu site e define o cliente ideal, um perfil vizinho e quem não serve para o produto. Depois, pesquisa em cinco frentes ao mesmo tempo: pedidos diretos, reclamações, gambiarras como planilhas e processos manuais, pessoas trocando de fornecedor e momentos de mudança, como contratação, lançamento ou expansão.

Em seguida, a skill abre a página original de cada sinal antes de aceitá-lo. Se o link estiver quebrado ou não disser o que parecia dizer, o caso sai da lista. Cada possível cliente recebe uma nota de 0 a 100, calculada pela dor, pelo encaixe com o produto, pelo momento, pela facilidade de contato e pela qualidade da prova. Quem fica abaixo de 50 não entra na lista. Por último, a skill sugere o canal mais natural, como responder no próprio post, usar o perfil público ou a página de contato, e escreve uma mensagem curta, com menos de 90 palavras.

A skill tem modos de pesquisa. O modo quick busca até 5 possíveis clientes. O standard, que é o padrão, busca até 10. O deep busca até 20 e ainda mapeia as dores que se repetem. Também existem os modos design-partners, para achar gente disposta a testar o produto e dar opinião; b2b, para empresas e quem decide a compra; e community, para discussões públicas e pedidos do tipo « alguém conhece uma ferramenta para... ». Para usar um modo, basta dizê-lo no pedido.

Exemplo: o site do seu produto explica o que ele faz e para quem. A skill usa essa leitura para procurar quem já escreveu sobre aquele problema. Se o site for vago, a pesquisa sai mais fraca. Por isso, quando o site não explica bem o produto, vale colar uma descrição curta no pedido.

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Antes de começar

Confira os quatro itens abaixo antes de começar. Eles são os pré-requisitos para a instalação e para a pesquisa funcionar do início ao fim.

- Claude Code instalado. É nele que a skill roda e onde você faz o pedido da pesquisa.
- Node.js na versão 22.20 ou mais nova. É ele que roda o npx, o comando que instala a skill.
- Python 3 instalado. É ele que monta o relatório em HTML no fim da pesquisa.
- O endereço do site do seu produto, ou uma boa descrição dele. Sem isso, a skill não consegue definir o cliente ideal.

## Passo a passo

Siga os passos na ordem. Em cada um, há a ação, onde fazer e o resultado esperado, para você saber se deu certo antes de seguir.

1. Passo 1, confira o Node.js. Abra o terminal do sistema: no Windows, o PowerShell; no Mac, o Terminal. Rode o comando da seção « Comando: conferir o Node.js ». Resultado esperado: aparece v22.20.0 ou um número maior. Se der erro, instale a versão LTS pelo site oficial do Node.js e abra o terminal de novo.
2. Passo 2, confira o Python. No mesmo terminal, rode o comando da seção « Comando: conferir o Python ». Resultado esperado: aparece Python 3 seguido de um número. No Mac, se esse comando não responder, use a seção « Comando alternativo para o Python no Mac ». Se o Python faltar, baixe-o pelo site oficial dele.
3. Passo 3, instale a skill. No terminal, rode o comando da seção « Comando: instalar a skill ». Na primeira vez, o npx pergunta se pode baixar o pacote skills. Responda y e Enter. Depois ele pergunta em quais agentes instalar. Marque Claude Code e confirme. Resultado esperado: a instalação termina sem erro.
4. Passo 4, escolha o alcance da instalação. Sem o -g, a skill vale só para a pasta onde você rodou o comando. Para usar em qualquer projeto, rode o comando da seção « Comando: instalar para todos os projetos ». Resultado esperado: a skill fica disponível em todos os seus projetos.
5. Passo 5, confirme a instalação. Se você usou o -g, rode o comando da seção « Comando: confirmar a instalação global ». Se instalou sem o -g, rode o comando da seção « Comando: confirmar a instalação local », dentro da mesma pasta. Resultado esperado: first-customer-finder aparece na lista.
6. Passo 6, peça a pesquisa. Abra uma conversa nova no Claude Code e cole o pedido da seção « Prompt pronto », trocando o campo pelo endereço do seu site. Se quiser o relatório em português, diga isso no mesmo pedido. Resultado esperado: o Claude explica qual é o cliente ideal do seu produto, abre várias pesquisas em paralelo e confere cada fonte.
7. Passo 7, abra o relatório. Quando a pesquisa terminar, o Claude mostra o melhor possível cliente na conversa e o caminho do relatório. Abra o arquivo HTML da pasta outputs/ do projeto no navegador. Resultado esperado: um relatório com os possíveis clientes, os padrões de dor que apareceram e um plano de sete dias para validar na mão.

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Comando: conferir o Node.js

Rode este comando no terminal. Ele mostra a versão do Node.js instalada. A versão precisa ser a 22.20.0 ou maior, porque é o npx dessa versão que instala a skill.

```
node -v
```

## Comando: conferir o Python

Rode este comando no terminal para confirmar que o Python 3 está instalado. A resposta deve começar com Python 3 seguido de um número. Sem o Python 3, o relatório HTML não é montado no fim da pesquisa.

```
python --version
```

## Comando alternativo para o Python no Mac

No Mac, o comando anterior pode não funcionar. Nesse caso, rode esta variante, que mostra a mesma informação. Se ela também falhar, o Python 3 precisa ser instalado pelo site oficial dele.

```
python3 --version
```

## Comando: instalar a skill

Este comando baixa a skill e a instala no Claude Code. Ele é o único comando de instalação que você precisa para seguir esta apostila. Rode-o no terminal, não dentro da conversa com o Claude. Quando o npx perguntar em quais agentes instalar, marque Claude Code.

```
npx skills add carolinacherry/claude-first-customer-finder-skill
```

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Comando: instalar para todos os projetos

Use este comando quando quiser que a skill valha para qualquer projeto, e não só para a pasta onde você rodou a instalação. A diferença está no -g no fim da linha. Ele deve ser rodado no terminal, da mesma forma que o comando de instalação comum.

```
npx skills add carolinacherry/claude-first-customer-finder-skill -g
```

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Comando: confirmar a instalação global

Use este comando se você instalou com o -g. Ele lista as skills instaladas para todos os projetos. A first-customer-finder precisa aparecer nessa lista. Se não aparecer, o comando de confirmação não bate com o tipo de instalação que você fez.

```
npx skills list -g
```

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Comando: confirmar a instalação local

Use este comando se você instalou sem o -g. Rode-o dentro da mesma pasta onde fez a instalação. As listas global e local são separadas, por isso o comando precisa bater com o tipo de instalação escolhido. Anote qual tipo você usou, porque a pesquisa só funciona no lugar certo.

```
npx skills list
```

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Prompt pronto

Abra uma conversa nova no Claude Code e cole o pedido abaixo. Troque o campo entre colchetes pelo endereço do seu site, por exemplo https://seusite.com.br. Se quiser o relatório em português, acrescente essa instrução no mesmo pedido.

Para escolher outro modo, diga o nome dele no pedido, como « run it in b2b mode ». Sem essa indicação, a skill usa o modo standard, com até 10 possíveis clientes.

```
Find ten potential first customers for [O ENDEREÇO DO SEU SITE, EX.: https://seusite.com.br]
```

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Exemplo completo

Exemplo: uma pessoa lançou um produto para pequenas empresas e ainda não tem os primeiros clientes. Ela abre uma conversa nova no Claude Code e cola o pedido com o endereço do seu site. O Claude explica primeiro qual é o cliente ideal, depois faz as pesquisas em paralelo e confere cada fonte.

Quando a pesquisa termina, ela abre o relatório HTML na pasta outputs/ do projeto. Encontra até 10 possíveis clientes, cada um com o link do post onde a pessoa falou do problema, a nota de 0 a 100 e a mensagem pronta. Ela clica em cada link e lê o post. Se o post confirma a dor e o encaixe faz sentido, ela usa a mensagem como rascunho, ajusta o tom e envia pelo canal que a skill sugeriu.

Esse exemplo mostra o fluxo, não um resultado garantido. Cada nome da lista é uma hipótese com prova. Quem fecha um cliente é a conversa depois do contato, e não a nota.

## Teste de pronto

Antes de confiar no relatório, confira os pontos abaixo. Se algum falhar, peça ao Claude para gerar o relatório de novo ou refaça a pesquisa com um modo menor.

- [ ] Abra o relatório HTML da pasta outputs/ no navegador e confirme que ele abre.
- [ ] Clique no link de cada possível cliente e confirme que ele leva a um post real.
- [ ] Leia o post e confirme que a pessoa fala do problema que o seu produto resolve.
- [ ] Confira se cada cliente tem uma nota de 0 a 100 e se a nota reflete dor, encaixe, momento, facilidade de contato e qualidade da prova.
- [ ] Confira se a mensagem pronta de cada cliente tem menos de 90 palavras e sugere um canal de contato.

## Erros comuns e cuidados

Os erros abaixo são os mais comuns na instalação e na primeira pesquisa. Cada um tem a causa e a solução, para você não precisar adivinhar.

Uma regra vale para toda a apostila: a lista é de hipóteses com prova, não de clientes confirmados. A skill não sabe quem quer comprar nem autoriza contato. Trate cada nome como alguém que falou publicamente de um problema e aborde com respeito.

- Se o terminal mostrar que npx não é reconhecido, o Node.js não está instalado. Instale a versão LTS pelo site oficial e abra o terminal de novo.
- Não cole comandos que começam com barra no terminal. Eles são do Claude Code e devem ser colados na conversa com ele. No terminal vai só o npx.
- Se a skill não aparecer na lista, confira se você instalou com ou sem -g e rode o comando de confirmação correspondente. Se mesmo assim o Claude não usar a skill, abra uma conversa nova e confira de novo.
- Escolha um só caminho de instalação: o npx ou o plugin do Claude Code. Usar os dois pode deixar a instalação confusa.
- Se a pesquisa estiver demorando, isso é o normal. No modo standard, o Claude Code leva de 10 a 15 minutos segundo o repositório. No Cowork, a pesquisa leva mais, de 20 a 30 minutos ou mais, porque cada site novo pede permissão. Escolher « Allow all for this website » faz cada site perguntar uma vez só.
- Para encurtar, peça o modo quick, que busca até 5 possíveis clientes. Se a pesquisa já estiver rodando, escreva que o modo rápido basta e que é para encerrar com o que já foi verificado. A skill então replaneja em vez de terminar todas as buscas.
- Se a lista vier com menos clientes do que você pediu, isso é intencional. A skill prefere entregar poucos com prova a muitos sem prova.
- Se o relatório HTML não foi gerado, confira se o Python 3 está instalado. Se estiver, peça ao Claude para gerar o relatório de novo.
- Não use a skill para encontrar dados sensíveis. Ela só usa informação pública e profissional. Não passa por login nem paywall, não busca e-mail ou telefone pessoal e não usa dados sensíveis como saúde, religião ou política.
- A skill não envia nada. Toda mensagem é um rascunho. Você decide se e como falar com cada pessoa, e deve ler o post antes de qualquer contato.

## Glossário

- Terminal: janela de texto onde você digita comandos. No Windows, use o PowerShell; no Mac, o Terminal.
- Node.js: programa que roda código JavaScript no computador. Aqui, ele roda o npx.
- npx: comando do Node.js que baixa e roda pacotes. Usado para instalar a skill.
- Python 3: linguagem de programação. A skill a usa para montar o relatório em HTML.
- Claude Code: ferramenta de código do Claude que roda no terminal e entende o projeto pelo pedido em linguagem natural.
- Skill: conjunto de instruções e scripts que ensina o Claude a fazer uma tarefa específica.
- Cliente ideal: perfil de quem mais se beneficia do produto. A skill define o seu a partir do site.
- Sinal público: post ou página pública em que alguém mostra interesse ou dor no problema que o produto resolve.
- Hipótese: possível cliente ainda sem confirmação. Só vira cliente depois de uma conversa.
- Modo: o tamanho e o tipo da pesquisa, como quick, standard, deep, b2b, community e design-partners.
- Relatório HTML: página que abre no navegador e reúne a pesquisa, os clientes, as notas e as mensagens prontas.
- Pasta outputs/: pasta do projeto onde a skill salva o relatório gerado.

## Plano de 7 dias

![O plano reparte os passos da apostila em dias, do primeiro ao quinto dia.](figuras/17-plano-de-7-dias.png)

_O plano reparte os passos da apostila em dias, do primeiro ao quinto dia._

Este plano reparte em dias os passos desta apostila. Ele não acrescenta nenhum passo novo. Se você já fez tudo em um dia, use o roteiro para conferir cada etapa.

- Dia 1: confira o Node.js e o Python com os comandos de conferência.
- Dia 2: instale a skill com o comando de instalação, escolhendo o Claude Code na lista de agentes.
- Dia 3: confirme a instalação com o comando de confirmação correspondente ao tipo que você escolheu.
- Dia 4: peça a primeira pesquisa no Claude Code, com o endereço do seu site no prompt.
- Dia 5: abra o relatório HTML na pasta outputs/ no navegador.
- Dia 6: clique em cada link, leia o post e confira a nota e a mensagem de cada possível cliente.
- Dia 7: use as mensagens prontas como rascunho, ajuste o tom e envie pelo canal sugerido.

## Para onde ir depois

- Leia o repositório oficial da First Customer Finder, onde a instalação e o uso de cada ferramenta estão descritos: github.com/carolinacherry/claude-first-customer-finder-skill.
- Consulte o repositório oficial do Claude Code, para entender melhor a ferramenta que roda a skill: github.com/anthropics/claude-code.
- Pratique com o modo quick, para ter um primeiro relatório rápido e aprender a ler os campos.
- Depois do modo quick, teste o modo standard e compare a qualidade dos sinais encontrados.
- Ao ler cada relatório, anote quais dores se repetem e em qual canal cada possível cliente respondeu.

Fonte: <https://github.com/carolinacherry/claude-first-customer-finder-skill>

## Além do vídeo

- Instalação pelo Claude desktop app ou Cowork: baixar o arquivo first-customer-finder.zip na página de versões do repositório e enviá-lo em Settings, Skills, Add, Upload a skill.
- Instalação pelo instalador em npm, que copia a skill para a pasta de skills do Claude Code, com opção para mudar esse destino.
- Instalação manual, por clonagem do repositório e cópia da pasta da skill para a pasta de skills do Claude.
- Versão original para o Codex, do projeto de Francesco Mistero, que inspirou a skill.
- Segundo o repositório, a skill está na versão 0.1.0 e tem licença MIT.
- Regras de privacidade da skill: sem login, paywall, bases de dados de contatos, busca de contato pessoal ou alvo por características sensíveis.
- Os modos design-partners, b2b e community também podem ser ativados com uma frase no pedido, como « run it in b2b mode ».
