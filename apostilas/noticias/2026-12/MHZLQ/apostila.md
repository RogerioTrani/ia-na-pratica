# SpannerCG monta um mapa do projeto e corta até 50% dos tokens

_2026-12-30 · noticia_

O Google abriu o código do SpannerCG, uma ferramenta que muda o jeito como o agente de programação procura dentro do projeto: em vez de varrer arquivo por arquivo, ele consulta um grafo do repositório guardado no Cloud Spanner. Nos testes A/B internos do Google, em repositórios open-source, os agentes usaram até 50% menos tokens e fizeram até 65% menos chamadas de ferramentas. Nesta apostila você entende o que é esse grafo, por que a busca por código é hoje uma das partes mais caras do agente, e como o SpannerCG entra no Claude Code, no Antigravity e no Codex sem levar o seu código para fora. Depois de ler, você sabe instalar a CLI ou o plugin, conectar sua máquina a uma instância compartilhada, indexar um repositório como time de plataforma, medir o resultado no seu próprio projeto e distinguir o que é número do Google do que é número do seu repositório.

## O fato

O Google abriu o código do SpannerCG, ferramenta que muda o jeito como um agente de programação procura dentro do projeto. Em vez de varrer arquivo por arquivo até achar o trecho certo, o agente consulta um grafo do repositório: arquivo, função e dependência viram pontos ligados entre si, e a busca cai direto no lugar certo.

Nos testes A/B internos do Google, rodados em repositórios open-source, os agentes usaram até 50% menos tokens e fizeram até 65% menos chamadas de ferramentas. O alvo declarado é o aumento de custo enfrentado por empresas que rodam agentes em bases de código grandes, onde boa parte dos tokens se perde em varredura ineficiente de arquivos.

A ligação com o agente acontece por MCP (Model Context Protocol). O SpannerCG conversa com Claude Code, Google Antigravity e OpenAI Codex, e você não troca de assistente: ele entra como fonte de contexto no agente que você já usa. Os arquivos de código permanecem no ambiente do cliente; só os metadados do grafo vão para uma instância privada do Spanner, o banco de dados do Google Cloud.

Além de cortar token, o grafo muda o que o agente consegue responder: com ele, dá para pedir o trecho exato do código, os caminhos de chamada entre os símbolos e o alcance de uma mudança. O projeto é open-source, então dá para abrir e ler por dentro como o grafo é montado.

O código está no GitHub, na organização cloudspannerecosystem, no repositório spannercg, com a proposta escrita em uma linha: um grafo de código compartilhado por todo o time, servido pelo Google Cloud Spanner. O time de plataforma indexa cada repositório uma vez e publica o mapa numa instância compartilhada; o agente de cada pessoa lê esse mesmo mapa, sem indexação local e sem configuração por repositório.

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Por que isso importa

Um agente de programação não cobra só pela resposta que ele escreve. Ele cobra por tudo o que lê pelo caminho, e o caminho costuma ser longo: abrir arquivos, varrer diretórios, testar um palpite, ler mais três arquivos até encontrar a função que interessava. Em base de código pequena isso passa despercebido. Em base grande, pode pesar muito no orçamento.

O Google mediu essa fatia: Um agente gasta de 40% a 60% das interações e do orçamento de tokens apenas procurando código. Isso significa que, antes de qualquer raciocínio difícil, boa parte do dinheiro pode ir para localização, uma tarefa de busca que dispensa inteligência. É trabalho de índice, e índice é exatamente o que uma conversa com o modelo não tem.

O problema escala mal por dois motivos. Primeiro, porque o custo cresce com o tamanho do repositório, não com a dificuldade da tarefa: uma pergunta simples sobre um projeto enorme custa caro. Segundo, porque a conversa mantém estado: o que foi carregado no começo continua sendo reenviado em todos os turnos seguintes.

Existe também o lado do time. Sem um índice compartilhado, cada pessoa reindexa o próprio caminho mental e cada agente refaz a mesma varredura no mesmo repositório. O SpannerCG ataca esse ponto: o mapa é construído uma vez pelo time de plataforma e publicado numa instância que todos leem, inclusive os repositórios que ninguém clonou na máquina.

Para quem trabalha com IA aplicada, a lição é mais geral do que a ferramenta: custo de agente é, em grande parte, custo de contexto. Quem resolve o contexto com estrutura em vez de varredura compra mais tarefa pelo mesmo orçamento.

## O que é um grafo de código

Grafo é uma estrutura de dados com pontos e ligações entre eles. No SpannerCG, os pontos são as unidades do programa: arquivos, funções, classes, símbolos. As ligações são os relacionamentos entre elas: quem importa quem, quem chama quem, quem depende de quê. O repositório deixa de ser uma pilha de pastas e passa a ser um mapa navegável.

Isso muda a natureza da busca. Uma varredura por texto responde 'onde aparece essa palavra'. Um grafo responde 'onde essa função é definida, quem a chama, o que ela chama e o que quebra se eu mexer nela'. Essa diferença aparece como busca determinística: o agente chega ao símbolo pelo caminho real do código, e não por tentativa.

Um termo que vale traduzir: A documentação chama de blast radius o alcance de uma mudança, o conjunto de coisas dependentes daquele ponto. Num grafo, isso é uma pergunta barata, porque as ligações já estão prontas. Num repositório tratado como texto, é uma pergunta cara, porque exige ler meio projeto.

O SpannerCG não mexe no seu código para montar esse mapa. A construção do grafo usa artefatos SCIP, índice de símbolos gerado no build, que torna as referências exatas como as do compilador. É por isso que a recomendação do projeto é gerar o SCIP no CI e passar um artefato por toolchain na hora de indexar.

Quem usa o mapa não precisa saber como ele foi construído: a resposta chega com o trecho de origem, os caminhos de chamada entre símbolos e o que depende deles. A parte de construção, com SCIP e indexação, é trabalho de quem administra a instância.

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Dois papéis, um mapa só

O SpannerCG foi desenhado para servir um grafo compartilhado a um time inteiro, e isso divide quem usa a ferramenta em dois lados. O lado de plataforma é quem faz o mapa existir: provisiona a instância, escolhe o que entra no índice, publica e mantém fresco. O lado do engenheiro é quem consome o mapa: instala, conecta, pergunta.

Essa separação tem consequência prática. Quem só quer respostas não indexa nada, não configura nada por repositório e não paga o custo da varredura: abre o projeto no agente e pergunta. Quem administra faz o trabalho pesado uma vez, e o benefício se multiplica para todo mundo que chega depois, inclusive os agentes de cada pessoa.

O que vai para o controle de versão também reflete os dois papéis. No lado de plataforma, o repositório passa a carregar um arquivo pequeno, o spannercg.json, com o identificador do repositório e os padrões de exclusão, e nunca coordenadas de nuvem. No lado do engenheiro, nada é commitado: ele clona o que o time já preparou.

- Objetivo de cada lado: O time de plataforma faz o onboarding dos repositórios e mantém os grafos atualizados na instância compartilhada; o engenheiro quer respostas corretas no agente sobre qualquer repositório já onboarded.
- Configuração única: De um lado, setup prepara ou verifica a instância; do outro, instalar o plugin do SpannerCG (ou rodar o connect) liga a máquina à instância do time.
- Por repositório: O time roda census e depois index para publicar, e usa sync para manter fresco; o engenheiro não faz nada, abre o repo e o agente se anexa automaticamente.
- Indexação: O time indexa, com artefato SCIP para referências conferidas pelo compilador; quem consome nunca indexa, apenas lê o grafo publicado.
- O que é commitado: No lado da plataforma, um spannercg.json pequeno, com repo ID e exclude patterns, nunca coordenadas de nuvem; no lado do engenheiro, nada.
- Comandos principais: Setup, census, index, sync, repos, status --dashboard e drop-repo para quem roda o grafo; connect e depois repos para quem usa, e o resto fica com o agente.

```
setup
census
index
sync
repos
status --dashboard
drop-repo
connect
```

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Onde o agente gasta o orçamento

Boa parte do custo de um agente vem de um trabalho que ninguém percebe: procurar. O Google mediu de 40% a 60% das interações e do orçamento de tokens consumidos só por essa etapa. É uma fatia do total, não o total, e o que ela diz é que só procurar código já leva essa parcela das interações e do orçamento de tokens.

Como o agente faz isso hoje? Varrendo arquivo por arquivo no terminal, com ferramentas como grep, que busca um padrão de texto dentro dos arquivos, e find, que localiza arquivos, ou abrindo arquivos completos até achar o trecho que procurava. Cada arquivo lido é contexto pago, e o agente não sabe de antemão qual arquivo era o certo.

Imagine que a pergunta é 'onde esse campo é validado antes de virar gravação no banco'. Sem mapa, o agente procura uma palavra, abre cinco arquivos, lê cada um por inteiro, descarta quatro e só então responde. Metade dessa conversa não foi raciocínio: foi localização. O mesmo trabalho, com o grafo pronto, vira uma consulta em estrutura já resolvida.

O grafo assume exatamente esse trabalho. A busca passa a cair no trecho certo e o agente economiza as idas ao terminal, o que explica o outro número do anúncio: até 65% menos chamadas de ferramentas. Menos chamadas significa menosturnos de leitura e menostokens de contexto trafegando.

Há um efeito colateral bom, além do preço: Quando a resposta vem de um mapa com ligações reais, ela chega com o caminho de chamada e com os dependentes. O agente erra menos por não ter improvisado a arquitetura do projeto a partir de recortes de texto.

## Por que a conta não para na primeira resposta

Existe um segundo motor de custo, invisível na interface: o histórico. A conversa mantém estado, então o que foi carregado no começo continua sendo enviado de novo a cada turno e cobrado de novo a cada turno. Num caso simples, imagine 50 mil tokens de arquivos lidos no início da tarefa: esse bloco não é pago uma vez, ele é reenviado enquanto a conversa vive.

É por isso que o preço de uma tarefa longa não para na primeira resposta. Cada interação repete o contexto acumulado, e o gasto cresce ao longo da tarefa até ela acabar. Uma pergunta boba no décimo turno de uma sessão pesada custa mais do que a mesma pergunta no primeiro.

Aqui a economia do grafo se soma à do índice. Se o agente precisou abrir dez arquivos para achar uma função, esses dez arquivos ficaram no histórico e continuam sendo reenviados. Se a mesma resposta veio de uma consulta ao mapa, o histórico guarda o trecho relevante, não a varredura inteira que levou até ele.

A conclusão operacional é direta: Menosturnos de exploração significam menosreenvio. Cortar chamadas de ferramenta não economiza só o que foi chamado; economiza tudo aquilo queThose chamadas deixaram pendurado na conversa para sempre enquanto ela durar.

## MCP: como entra no agente que você já usa

MCP, o Model Context Protocol, é o padrão que conecta um agente de IA a uma fonte externa de contexto e ferramentas. A comparação que ajuda é a de uma tomada universal: o agente não precisa conhecer a sua empresa, ele precisa saber falar MCP, e qualquer servidor que fale esse idioma vira uma fonte de informação dentro da conversa.

O SpannerCG se apresenta como esse servidor. Na prática, você não troca de ferramenta nem reeduca seu fluxo: o SpannerCG conversa com o Claude Code, com o Google Antigravity e com o OpenAI Codex. Nos agentes fora dessa lista, a integração segue pela CLI, que é o caminho também para quem administra a instância.

A fronteira de dados é o ponto que mais gera dúvida, então vale dizer com precisão o que sai: só os metadados do grafo vão para uma instância privada do Spanner. Os arquivos de código permanecem no ambiente do cliente. O mapa diz como o código se conecta; ele não é uma cópia do seu repositório num servidor de terceiros.

Depois de instalado, o agente precisa ser apontado para o mapa. Na instalação como plugin, o passo final é pedir ao agente para configurar, o que verifica credenciais do Google Cloud e conecta à instância do time. Em ambientes isolados, tipo o sandbox do Codex, a documentação recomenda rodar a conexão uma vez pelo terminal.

Saber que o mapa está sendo usado importa tanto quanto instalá-lo. Se o repositório não está onboarded, o agente simplesmente volta às ferramentas embutidas. E se ele estiver no caminho certo mas usando os instrumentos genéricos, dizer 'use spannercg' uma vez basta para recolocá-lo no grafo. A verificação mais direta é listar o que a instância serve pelo comando repos.

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Requisitos e instalação da CLI

Antes de qualquer coisa, o requisito de ambiente: o SpannerCG exige Node.js 22.16 ou mais recente. Essa checagem é rápida e evita o erro mais comum, que é instalar a CLI num Node velho e passar a culpar a ferramenta.

Se a versão estiver abaixo de 22.16, o caminho sugerido é instalar o Node LTS pelo gerenciador de versão. Com Homebrew, no macOS, o equivalente é instalar ou atualizar o Node por lá.

A CLI é o caminho para o time de plataforma, que roda setup, census, index e sync, e também para quem usa agentes fora da lista de plugins. Ela é instalada globalmente pelo npm, e a confirmação de que tudo resolve é pedir a versão.

Se você não tem acesso a uma instância do Spanner, existem duas saídas: rodar localmente com Spanner Omni numa máquina única, ou pedir ao time de plataforma que prepare a instância compartilhada. Nenhuma das duas muda o requisito do Node.

Onde fazer: No terminal da sua máquina de desenvolvimento. Resultado esperado: node --version mostrando 22.16 ou superior e spannercg --version respondendo um número, o que significa que o executável está no PATH.

```
node --version
nvm install --lts && nvm use --lts
brew install node
brew upgrade node
npm i -g @google-cloud/spannercg
spannercg --version
```

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Instalar como plugin no Antigravity, no Claude Code e no Codex

Para quem só consome o mapa, o plugin é o caminho recomendado pela documentação, e exige que o time de plataforma já tenha uma instância compartilhada do SpannerCG no ar. Cada agente tem o seu comando de instalação, e todos apontam para o mesmo repositório do projeto.

Depois de instalar, abra o agente e peça para configurar o SpannerCG. No Antigravity isso corresponde ao comando /spannercg-setup; no Claude Code, ao /spannercg:spannercg-setup. Essa etapa verifica credenciais do Google Cloud e conecta a máquina à instância do time. Em ambientes isolados, como o sandbox do Codex, a recomendação é rodar a conexão uma vez pelo próprio terminal.

Um detalhe que facilita a vida de quem troca de agente no meio do dia: o SpannerCG recarrega sozinho o arquivo de configuração em ~/.config/spannercg/config.json, sem precisar reiniciar o agente para pegar a mudança.

Onde fazer: No terminal em que o agente foi instalado, e depois dentro do agente. Resultado esperado: o agente consegue listar os repositórios servidos pela instância e responde perguntas citando o código de origem, em vez de sair varrendo arquivos.

- Antigravity: O plugin é instalado a partir do diretório plugin do repositório, com o comando agy listado abaixo.
- Claude Code: Entra primeiro no marketplace a origem cloudspannerecosystem/spannercg e depois instala o spannercg@spannercg.
- Codex: O mesmo padrão, com o marketplace apontando para cloudspannerecosystem/spannercg e o plugin spannercg@spannercg em seguida.
- Depois de qualquer uma das três instalações: pedir ao agente para configurar o SpannerCG, ou chamar o comando de setup específico do agente, para verificar credenciais e conectar.

```
agy plugin install https://github.com/cloudspannerecosystem/spannercg/plugin
claude plugin marketplace add cloudspannerecosystem/spannercg
claude plugin install spannercg@spannercg
codex plugin marketplace add cloudspannerecosystem/spannercg
codex plugin add spannercg@spannercg
```

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Conectar a máquina ao mapa do time

Num time que já tem a instância, a configuração da pessoa que usa o mapa é uma sequência curta. Primeiro, autenticar no Google Cloud; depois, conectar a máquina. O time de plataforma fornece três valores: o identificador do projeto, o identificador da instância do Spanner e o nome do banco de registro, e concede o papel roles/spanner.databaseReader na instância.

O assistente de conexão pergunta justamente esses três dados, confere credenciais e acesso, e termina salvando a configuração em ~/.config/spannercg/config.json. A partir daí, repositórios que tenham um repoId commitado se conectam sozinhos, sem novo passo por repositório.

Feito o connect, o teste é listar o que a instância serve pelo comando repos. A saída de exemplo da documentação mostra cada repositório com um identificador curto de commit e as linguagens cobertas, no formato acme/payments-service com java e python, acme/checkout-web com typescript e acme/inventory com go. É essa lista que diz se você está lendo o mapa ou apenas o disco.

O ganho que mais muda o dia a dia está aqui: dá para perguntar sobre repositórios que você nunca clonou, porque o agente lê o grafo publicado na instância, e não uma cópia local. Na documentação, o exemplo é perguntar como uma reserva de estoque é liberada quando um pedido é cancelado num repositório que nunca saiu do servidor.

Para quem usa agentes fora dos três suportados por plugin, a instalação é pela CLI global, e o passo de conexão pode ser feito com o pacote via npx. O pacote é @google-cloud/spannercg nos três casos.

Onde fazer: No terminal e, em seguida, no workspace do agente. Resultado esperado: a resposta de conexão informando quantos repositórios aquela instância serve, e a lista do comando repos saindo preenchida.

- Autenticar no Google Cloud antes de qualquer conexão, porque sem credencial o passo seguinte falha.
- Rodar a conexão, respondendo projeto, instância do Spanner e banco de registro pedidos pelo assistente.
- Confirmar com a lista de repositórios da instância que o acesso foi concedido de fato.
- Abrir um repositório indexado no workspace do agente e fazer uma pergunta de fluxo, não de texto.

```
gcloud auth application-default login
spannercg connect
npx -y @google-cloud/spannercg connect
spannercg repos
```

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Indexar e manter o mapa do repositório

Do lado de quem administra, o primeiro passo é provisionar a instância compartilhada, uma vez só. O SpannerCG roda sobre uma instância Spanner Enterprise edition que autoscala entre 1 e 3 nodes. É essa instância que passa a servir o grafo para o time inteiro, e o assistente de setup salva a configuração local no mesmo arquivo usado pela conexão.

O segundo passo é delimitar o que entra no índice antes de indexar, e é aqui que muita gente erra. O comando census classifica os arquivos do repositório e exclui os fixtures de teste, que degradam a qualidade da resposta: são arquivos de amostra e dados que poluem a resolução de nomes e fazem o agente apontar para o lugar errado. A saída de exemplo da documentação separa o repositório em arquivos indexáveis, arquivos de código, fixtures e gerados, sugere o padrão de exclusão e grava esse padrão no spannercg.json, que deve ser commitado.

O terceiro passo é construir e publicar o grafo. A recomendação é usar índices SCIP gerados no build de CI, porque eles tornam as referências de símbolos exatas como as do compilador, e passar um parâmetro --scip para cada toolchain presente no projeto. No exemplo da documentação, um repositório com Java e Python recebe scip-java e scip-python na mesma chamada de index. A confirmação de que deu certo é o repoId gravado no spannercg.json e o repositório aparecendo na lista da instância.

Depois da publicação, o mapa precisa continuar verdadeiro. É para isso que existe o sync, que mantém o índice fresco conforme o código muda, e o status --dashboard, para acompanhar a saúde do que está servido, com drop-repo para retirar um repositório da instância. Um índice velho responde com confiança e erra, então manutenção não é opcional.

Quem quer instalar tudo por infraestrutura como código tem um roteiro em Terraform, em terraform/README.md, que provisiona a instância, o banco de catálogo, o IAM, o CI sem chaves e um job opcional de sincronização agendada. Quem não tem instância nenhuma e quer experimentar numa máquina única usa o Spanner Omni como backend local, no lugar do Cloud Spanner, com a opção de backend indicada na própria configuração de conexão.

Onde fazer: No terminal, dentro do repositório que será indexado, com credenciais do projeto Google Cloud correto. Resultado esperado: census devolvendo a contagem por tipo de arquivo e os excludes escritos, index publicando o repositório na instância e o repo aparecendo na lista da instância logo depois.

```
gcloud auth application-default login
spannercg setup
cd your-project
spannercg census
spannercg index --scip ci-artifacts/scip-java.scip --scip ci-artifacts/scip-python.scip
```

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Prompt pronto: deixar o agente configurar sozinho

Se o seu agente executa comandos e edita as próprias configurações, dá para entregar a instalação a ele. O texto abaixo é o prompt oficial de configuração do projeto: ele manda o agente ler o guia de instalação na fonte, reaproveitar configuração existente se já houver, instalar o plugin ou, quando o agente não suporta plugin, configurar o servidor MCP por stdio.

Ele também traz as duas travas que valem leitura atenta: pedir o identificador de projeto e o de instância em vez de adivinhar, e não criar recursos de nuvem nem indexar repositórios por conta própria. Num agente com acesso à sua conta de nuvem, essa limitação é o que impede a configuração de virar provisioning involuntário.

Por fim, o prompt encerra com verificação, que é a parte que a maioria pula: o agente deve rodar a listagem de repositórios e mostrar o resultado, e, se for preciso assinar ou abrir uma sessão nova para carregar o servidor MCP, explicar como terminar e como verificar a ferramenta spannercg_explore. Sem essa checagem final, você instala e acha que funciona.

- Cole o prompt numa conversa com o seu agente, do jeito que está, sem reescrever os identificadores por conta própria.
- Se você já instalou o plugin antes, o projeto orienta pedir apenas 'Set up SpannerCG' em vez de colar o texto completo.
- Responda ao agente com o projeto e a instância que o time de plataforma forneceu, e confira o resultado da verificação que ele mostrar.

```
Set up SpannerCG for this agent only. Read the setup guide:
https://raw.githubusercontent.com/cloudspannerecosystem/spannercg/main/using-spannercg.md

Reuse the existing SpannerCG configuration if available. For a new setup,
install the SpannerCG plugin or configure the SpannerCG MCP server over
stdio if this agent doesn't support the plugin.

If I don't have a connection yet, ask me for my Google Cloud project ID
and Spanner instance ID, then
run `npx -y @google-cloud/spannercg connect --project <PROJECT_ID> --instance <INSTANCE_ID>`
(or `setup --backend omni`). Don't create cloud resources or index repositories.

Verify the connection with `npx -y @google-cloud/spannercg repos` and show
me the result. If I need to sign in or start a new session to load the
MCP server, tell me how to finish setup and verify `spannercg_explore`.
```

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Os números

![Nos testes A/B internos do Google: até 50% menos tokens e até 65% menos chamadas de ferram](figuras/13-os-numeros.png)

_Nos testes A/B internos do Google: até 50% menos tokens e até 65% menos chamadas de ferram_

- Até 50% menos tokens: Medido pelo Google em testes A/B internos, com agentes sobre repositórios open-source. É teto, não garantia, e não permite concluir quanto você economizará no seu repositório.
- Até 65% menos chamadas de ferramentas: Mesma leva de testes internos. Menos chamadas significa menosturnos de varredura, e é o número que explica a maior parte da economia de token.
- De 40% a 60%: Fatia das interações e do orçamento de tokens que um agente gasta só procurando código, segundo a medição do Google. É uma proporção do esforço do agente, não o custo total da tarefa.
- 50 mil tokens: exemplo de contexto inicial de arquivos carregados no começo de uma conversa, que é reenviado e cobrado de novo a cada turno até a tarefa terminar. Serve para dimensionar o peso do histórico, não é um limite do SpannerCG.
- Node.js 22.16 ou mais recente: Requisito de execução da ferramenta. Abaixo disso, a instalação não é suportada e é preciso ir para o Node LTS.
- Entre 1 e 3 nodes: Faixa de autoscale da instância Spanner Enterprise edition usada pelo SpannerCG. Descreve o banco que serve o grafo, não a capacidade do seu repositório.
- 1.482 arquivos indexáveis, sendo 1.210 de código, 214 de fixtures e 58 gerados, com 1.268 arquivos indo para o índice final: saída de exemplo do census na documentação, com 861 arquivos Java e 621 Python. Mostra o tipo de decisão que o passo de delimitação toma, não um resultado médio.
- 12 repositórios servidos pela instância: número que aparece na mensagem de exemplo de uma conexão bem-sucedida na documentação, apenas para ilustrar a saída.
- 1 arquivo de configuração commitado por repositório: o spannercg.json guarda o identificador do repositório e os padrões de exclusão, e nunca coordenadas de nuvem.

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## O que muda para você

Imagine que você abre um repositório de pagamentos já indexado pelo time e pergunta como uma solicitação de pagamento chega ao banco de dados. Com o mapa ligado, a resposta vem com o trecho de origem que trata aquilo, os caminhos de chamada entre os símbolos envolvidos e o que depende deles. O formato dessa resposta é o que a documentação do SpannerCG descreve para quem usa a instância do time.

Agora imagine a mesma pergunta num repositório que você nunca clonou. Se ele está na instância, a resposta tem a mesma qualidade, porque o agente consulta o grafo publicado, não uma cópia no seu disco. É aqui que o ganho deixa de ser só preço e vira alcance: um agente consegue raciocinar sobre sistemas que não cabem na máquina de quem pergunta.

Volte ao caso sem mapa. A mesma pergunta vira uma sequência de buscas por nome, leitura de arquivos inteiros e tentativas até achar a função certa. Supondo o contexto de 50 mil tokens de arquivos carregados no início, cada turno seguinte reenvia esse bloco e paga por ele de novo, então o custo da descoberta continua subindo até a tarefa acabar.

Imagine que você tem uma tarefa por semana que custa caro justamente por isso: um refactor que exige entender dependências antes de tocar em qualquer coisa. Com o grafo, a parte de entender vem do mapa, com o alcance da mudança visível; a parte de escrever código continua onde sempre esteve. O que muda é quanto do orçamento vai para localização.

Para o time, a mesma história se repete em escala. Uma pessoa configura e indexa; cada colega e cada agente dele encontram o mapa pronto, sem indexação local e sem configuração por repositório. O índice deixa de ser propriedade de uma conversa e passa a ser infraestrutura do grupo.

Um último efeito vale notar: Num repositório que não está onboarded, nada quebra. O agente volta às ferramentas embutidas e faz o trabalho do jeito antigo. Isso torna a adoção incremental, repositório por repositório, medindo onde doeu.

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## O que fazer hoje

A sequência abaixo é o caminho mínimo para transformar essa leitura em medição, começando pela sua tarefa mais cara da semana em vez de tentar indexar o mundo. Ela serve tanto para quem vai consumir o mapa do time quanto para quem precisa montar a própria instância.

O objetivo final é medir, e não apenas instalar. O anúncio traz números internos do Google, obtidos em repositórios open-source, e o ganho varia com a estrutura do código, a linguagem e o modelo. O número que vale para a sua decisão é o que você medir no seu projeto, na sua semana.

1. Escolha a tarefa mais cara da sua semana: Aquela em que o agente revira o projeto inteiro antes de responder. Resultado esperado: você tem uma tarefa de referência para comparar antes e depois.
2. Confira o ambiente: Rode a checagem de versão do Node.js. Resultado esperado: 22.16 ou mais recente; se for menor, instale o Node LTS antes de continuar.
3. Ligue o SpannerCG no agente que você já usa hoje: instale o plugin correspondente ao seu agente, ou instale a CLI global se ele não estiver na lista de plugins. Resultado esperado: o comando de versão da ferramenta responde e o plugin aparece listado no agente.
4. Configure a conexão pedindo ao agente para configurar o SpannerCG, informando o projeto e a instância que o time de plataforma forneceu, ou rodando a conexão no terminal em ambientes isolados. Resultado esperado: a mensagem de conexão bem-sucedida informando quantos repositórios a instância serve.
5. Verifique o acesso: Rode a listagem de repositórios da instância. Resultado esperado: a lista dos repositórios indexados, ou o aviso de que a instância ainda não tem repositórios indexados.
6. Se não existe instância no seu time, decida entre experimentar localmente com o Spanner Omni ou pedir ao time de plataforma para provisionar a instância compartilhada com setup. Resultado esperado: um backend definido, local ou na nuvem, sem criação de recursos por engano.
7. Se você administra o mapa, rode o census antes de indexar e revise os excludes sugeridos. Resultado esperado: fixtures e código gerado fora do índice, com os padrões gravados no spannercg.json.
8. Rode a tarefa escolhida com o mapa ligado e compare o consumo de tokens e o número de chamadas de ferramenta com a mesma tarefa feita sem ele. Resultado esperado: um número seu, no seu repositório, para decidir a próxima rodada.

```
node --version
spannercg --version
claude plugin marketplace add cloudspannerecosystem/spannercg
claude plugin install spannercg@spannercg
npx -y @google-cloud/spannercg repos
spannercg census
```

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## O que conferir

Comece pelo estatuto dos números. Os 50% e os 65% vêm de testes A/B internos do Google em repositórios open-source e são afirmados como teto: o ganho muda com a estrutura do código, com a linguagem e com o modelo usado. Isso significa que um repositório pequeno, bem organizado ou já barato de percorrer pode render pouco, e nada autoriza prometer essa economia como resultado certo para o seu time.

A faixa de 40% a 60% é medição do Google sobre o esforço do agente, não uma fatura. Ela indica quanto do trabalho é procura, e serve de alerta, não de orçamento. Compare com os seus próprios logs antes de usar qualquer um desses valores numa decisão de custo.

Segundo ponto: Dependência de infraestrutura. O mapa mora numa instância Spanner, no caminho padrão uma Enterprise que autoscala entre 1 e 3 nodes, com autenticação via Google Cloud e papel de leitura no banco concedido pelo time de plataforma. Isso é recurso de nuvem com dono e com ciclo de manutenção, e o experimento local existe justamente para quem não quer provisionar nada agora.

Terceiro: A qualidade do grafo depende do que entrou nele. Por isso o census vem antes do index, e os fixtures são excluídos: são arquivos de amostra que envenenam a resolução de nomes e fazem a busca apontar para o lugar errado. Confira os excludes gravados no spannercg.json e trate o repoId commitado como configuração compartilhada do time, e não como arquivo pessoal seu.

Quarto: Índice velho responde com confiança e erra. O sync mantém o grafo alinhado com o código, e um mapa desatualizado pode sugerir um caminho de chamada que não existe mais. Antes de confiar numa resposta do agente sobre impacto de mudança, confirme que o repositório foi sincronizado depois do último merge relevante.

Quinto: O grafo melhora a localização, não substitui julgamento. A resposta vem com o trecho de origem, os caminhos de chamada e o alcance, mas revisão humana continua sendo o filtro para mudança em código de produção, especialmente quando o alcance da mudança toca interfaces públicas ou dados.

Sexto, e é o mais tranquilo: O projeto é open-source, então dá para abrir e ler por dentro como o grafo é montado e o que exatamente sai da sua máquina como metadado. Rodar o experimento por uma semana e medir no próprio repositório é o caminho mais honesto para quem toca base de código grande.

- Fato: Até 50% menos tokens e até 65% menos chamadas de ferramentas, em testes A/B internos do Google, em repositórios open-source, com ganho variável por estrutura de código, linguagem e modelo.
- Fato: De 40% a 60% das interações e do orçamento de tokens gastos apenas procurando código, medida do Google, incluindo varredura no terminal e leitura de arquivos inteiros.
- Fato: Os arquivos de código permanecem no ambiente do cliente e só os metadados do grafo vão para uma instância privada do Spanner.
- Hipótese a confirmar no seu caso: Que a sua economia será parecida com a anunciada, já que o resultado depende do formato do seu repositório.
- Antes de confiar: Checar se o repositório está de fato indexado na instância e se o grafo reflete o último commit indexado pela equipe de plataforma, não a sua árvore de trabalho.
- Antes de indexar: Revisar os excludes sugeridos pelo census e a lista de arquivos que entram no índice.
- Ambiente: Node.js 22.16 ou superior, credenciais do Google Cloud e papel roles/spanner.databaseReader na instância para quem consome o mapa.

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Glossário

- Agente de programação: Assistente de IA que executa tarefas num repositório, lendo arquivos, chamando ferramentas e escrevendo código, em vários turnos seguidos.
- Token: Unidade de texto que o modelo lê e escreve e que define o preço de uma chamada. Contexto enviado é token pago.
- Grafo de código: Representação do repositório em que arquivos, funções e dependências são pontos ligados entre si, permitindo navegar por relações em vez de texto.
- Blast radius: Alcance de uma mudança, ou seja, tudo que depende do ponto que você pretende alterar.
- MCP (Model Context Protocol): Padrão que conecta um agente de IA a uma fonte externa de contexto e ferramentas, funcionando como uma tomada universal.
- Servidor MCP: O programa que expõe essa fonte externa ao agente. No caso do SpannerCG, ele é carregado pelo agente e consultado nas buscas.
- Cloud Spanner: Banco de dados do Google Cloud que serve de armazenamento para o grafo, numa instância privada ao time.
- Spanner Omni: Opção para rodar o backend localmente em uma única máquina, em vez de usar uma instância do Cloud Spanner.
- SCIP: Formato de índice de símbolos que torna as referências exatas como as do compilador, gerado no build e usado na indexação.
- Onboarding (repositório onboarded): Repositório que já foi publicado no grafo da instância e, portanto, consultável pelo agente.
- Census: Etapa que classifica os arquivos do repositório e decide o que entra e o que fica fora do índice.
- Spannercg.json: arquivo pequeno commitado no repositório com o identificador e os padrões de exclusão, nunca com coordenadas de nuvem.
- Turno: Cada ida e volta da conversa com o agente. O histórico anterior é reenviado a cada turno.
- CLI: A linha de comando da ferramenta, instalada com npm e usada principalmente pelo time que administra a instância.
- Plugin: A forma de instalar o SpannerCG direto no agente, no Antigravity, no Claude Code e no Codex.

## Para onde ir depois

O repositório do projeto é o ponto de partida: ele traz o README com os dois caminhos de instalação, o guia detalhado de uso com o agente e o roteiro de implantação por Terraform. Como o projeto é aberto, ler a montagem do grafo por dentro é parte do trabalho de avaliação, não um detalhe opcional.

- Abrir o repositório cloudspannerecosystem/spannercg no GitHub e percorrer o README até a seção de documentação, para ver como o mapa é publicado na instância compartilhada.
- Ler o guia de uso com o agente, using-spannercg.md, que cobre configuração por agente, perguntas entre vários repositórios, busca de código no dashboard e solução de problemas.
- Consultar terraform/README.md se você quer provisionar instância, banco de catálogo, IAM, CI sem chaves e sincronização agendada como infraestrutura como código.
- Estudar o formato SCIP em scip-code/scip se o seu objetivo é ligar o índice ao build do CI e ganhar referências exatas de compilador.
- Praticar: Escolher um repositório médio do seu time, rodar census, revisar os excludes e indexar com o artefato SCIP de uma toolchain só, para depois comparar a resposta do agente com a mesma pergunta feita sem grafo.
- Medir: Anotar tokens consumidos e chamadas de ferramenta na mesma tarefa, com e sem SpannerCG, antes de levar qualquer número do anúncio para a sua planilha.

Fonte: <https://github.com/cloudspannerecosystem/spannercg>

## Além do vídeo

- A saída de exemplo do census na documentação, com 1.482 arquivos indexáveis, 1.210 de código, 214 de fixtures, 58 gerados e 1.268 destinados ao índice, distribuídos entre src, scripts e tools.
- É possível listar os repositórios que a instância atende.
- As perguntas de exemplo da documentação para quem consome o mapa: como uma solicitação de pagamento chega ao banco de dados e como uma reserva de estoque é liberada quando um pedido é cancelado.
- O padrão de exclusão sugerido pela documentação no exemplo de census, **/__fixtures__/, com a justificativa de que arquivos de amostra de teste prejudicam a resolução de nomes.
- A possibilidade de perguntar sobre repositórios que você nunca clonou, porque o agente lê o grafo publicado na instância em vez de uma cópia local.
- O comportamento de reserva quando o repositório não está onboarded: o agente volta às ferramentas embutidas, e Claude Code e Cursor servem como exemplos de workspace.
- O detalhe de que o SpannerCG recarrega automaticamente o ~/.config/spannercg/config.json, sem reiniciar o agente após mudar a configuração.
- O roteiro de implantação com Terraform, que provisiona instância, banco de catálogo, IAM, CI sem chaves e um job opcional de sincronização agendada.
- A menção de que o dashboard da instância cobre todos os repositórios servidos, com detalhes de cada repositório expansíveis.
- O registro de que o SpannerCG serve um grafo único para o time todo, eliminando indexação local e configuração por repositório para quem só consome.
