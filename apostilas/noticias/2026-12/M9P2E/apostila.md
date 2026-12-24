# Sua comparação tripla não pede ferramenta nova

_2026-12-24 · noticia_

A Perplexity abriu no GitHub o Hydra, um sistema de pesquisa que divide uma pergunta entre vários agentes capazes de trocar mensagens e compartilhar arquivos. Esta apostila explica o que o repositório documenta, item por item: o requisito de Rust, o comando de instalação, a chave da API, os dois modos da CLI e cada flag da tabela oficial, além do que é custo e do que é risco de máquina. Você vai entender como um time de pares com um coordenador trabalha, por que um sandbox protege o computador mas não protege o bolso, e por que uma ordem escrita no prompt não é prova de verificação. No fim, você sabe instalar e rodar o exemplo das três sondas com segurança, decidir se vale a pena para o seu caso e aplicar hoje a divisão de pergunta em três blocos na IA que já usa, sem instalar nada.

## O fato

A Perplexity abriu no GitHub um repositório chamado Hydra, descrito na apresentação como um sistema assíncrono de reforço multiagente para pesquisa. O README define o objeto em uma frase: é um sistema de pesquisa para um agente ou para uma equipe de pares, e os pares podem trocar mensagens e compartilhar arquivos. A licença é a Apache License, Version 2.0.

A proposta técnica aparece no próprio nome do repositório: em vez de jogar uma pergunta grande num modelo só e aceitar a primeira resposta, o Hydra divide a tarefa entre agentes que trabalham ao mesmo tempo, cada um com um pedaço da pergunta, e devolve um resultado já montado. O exemplo que o README coloca na linha de comando é uma comparação tripla, com a ordem de verificar cada parte numa fonte primária.

O ponto honesto vem junto: O repositório se apresenta como sistema de pesquisa, não como produto assistido. Isso muda a leitura. O valor imediato para quem trabalha com IA está em instalar a ferramenta e, sobretudo, copiar o método de dividir a pergunta, e o Hydra é um caso aberto em que dá para ver o mecanismo antes das promessas.

Junto do código, a publicação liga para o guia completo, para a página do modelo perplexity/hydra-1-flash no Hugging Face e para o relatório técnico em PDF hospedado no domínio de pesquisa da Perplexity. A empresa também publicou o anúncio do Hydra no seu site.

Fonte: <https://github.com/perplexityai/hydra>

## Por que isso importa

Uma pergunta que tem três lados para comparar é o tipo de tarefa em que um agente único costuma atrapalhar-se sozinho. Ele junta tudo num texto corrido, e quando a resposta chega você não sabe qual parte foi pesada, qual foi lembrada de memória e qual foi conferida em lugar nenhum. É o caso clássico de três sondas, três concorrentes, três mercados ou três períodos.

A lógica multiagente inverte isso. Cada pedaço da pergunta vira trabalho de um agente, com sua própria caminhada até a fonte. O ganho estrutural é que a pergunta não ficou maior: você só dividiu o trabalho em três partes que podem ser conferidas uma por uma. Uma pesquisa mal feita deixa um rastro difícil de seguir, enquanto um time com tarefas separadas deixa três rastreios menores.

O segundo motivo é a abertura. Código em Apache 2.0, guia completo, exemplos e testes dentro do repositório significam que dá para ler como o sistema decide quem faz o quê, como os pares se falam e onde estão os limites de passo e de token, antes de qualquer afirmação de marketing. Para quem avalia ferramentas de IA, isso encurta a distância entre anúncio e verificação.

O terceiro motivo é prático e vale mesmo para quem não vai instalar nada: a forma como o comando de exemplo é escrito. Ele diz o que comparar, manda distribuir uma missão por trabalhador e aponta a fonte primária onde conferir. Essa moldura funciona em qualquer assistente de IA, e é a parte que você pode levar para o seu trabalho hoje.

Fonte: <https://github.com/perplexityai/hydra>

## O que é o Hydra: um agente ou uma equipe de pares

Agente, aqui, é um assistente de IA tocando uma tarefa sozinho: ele recebe um objetivo, usa ferramentas, busca informação e produz uma saída. O Hydra funciona com um agente só ou com uma equipe de pares. Par é cada membro do time que trabalha na mesma rodada de pesquisa, e o README diz que eles podem trocar mensagens e compartilhar arquivos entre si, o que faz do conjunto um time de verdade em vez de cópias isoladas do mesmo prompt.

A arquitetura tem um papel especial: O coordenador. Ele é quem divide as tarefas entre os pares e junta o resultado no fim. Isso aparece na tabela de flags do README, que define --peers como um número que inclui o coordenador. Então quatro pares são três trabalhadores e o coordenador, ou qualquer outra mistura que o caso pedir.

Assíncrono quer dizer que cada par trabalha no seu ritmo. Ninguém fica travado esperando todos passarem pela mesma etapa, o que deixa o trabalho concorrente: enquanto um par ainda está na segunda busca, outro já escreveu seu bloco num arquivo. Isso não significa que nunca exista dependência entre eles. Quando a resposta de um par precisa do arquivo que o outro produziu, a espera volta a existir, e é normal que uma pesquisa com etapas tenha dessas.

O resultado para quem usa é receber o conteúdo já montado, em vez de coletar pedaços soltos. E para quem estuda o assunto, a parte importante é o desenho: dividir a pergunta dá a você três frentes de verificação menores, cada uma com fonte própria, em vez de uma parede de texto única que ninguém consegue auditar inteira.

Fonte: <https://github.com/perplexityai/hydra>

## O exemplo do README: uma missão por trabalhador

![O comando de exemplo do README monta a ordem em três movimentos: escopo, divisão e fonte.](figuras/04-o-exemplo-do-readme-uma-missao-por-traba.png)

_O comando de exemplo do README monta a ordem em três movimentos: escopo, divisão e fonte._

O comando de exemplo do README faz exatamente a comparação tripla que a apostila recomenda como treino. Ele usa o modelo perplexity/hydra-1-flash, pede quatro pares e inclui a flag que autoriza comandos locais, porque ali a pesquisa vai mexer no ambiente. O texto da ordem é o que importa para aprender o método.

A ordem tem três movimentos. Primeiro, o escopo: comparar os lançamentos de Voyager 1, Voyager 2 e New Horizons. Segundo, a divisão: uma missão por trabalhador, o que amarra cada par a um pedaço pequeno e verificável da pergunta. Terceiro, a fonte: verificar as datas com a NASA.

Repare no que não aconteceu. A pergunta não ficou maior, não virou três mensagens nem três conversas separadas; você só repartiu o trabalho dentro de uma ordem só. É isso que torna a estrutura copiável para qualquer IA que você já usa, mesmo sem tocar no Hydra.

Uma distinção que vale ouro: A instrução de verificar está no texto do comando, e isso não é prova de que uma execução conferiu as datas de fato. Uma ordem escrita no prompt descreve o que o agente deveria fazer; conferir se ele fez é trabalho seu, abrindo os links que ele apresentar.

```
hydra run --model perplexity/hydra-1-flash --peers 4 --allow-shell \
  "Compare the Voyager 1, Voyager 2 and New Horizons launches. Assign one mission per worker and verify the dates with NASA."
```

Fonte: <https://github.com/perplexityai/hydra>

## Instalação: Rust 1.95 ou mais nova, em macOS ou Linux

A instalação é por linha de comando e o requisito é o Rust, a linguagem que compila o programa, na versão 1.95 ou mais nova, em macOS ou Linux. Rust é o detalhe que explica por que o requisito existe: o Hydra é distribuído como código-fonte compilado, então a sua máquina precisa da toolchain certa para transformar o repositório em um binário que roda no terminal.

O comando de instalação usa o cargo, o gerenciador de pacotes e build do Rust, com a flag --locked para respeitar exatamente as versões travadas no arquivo de trava do projeto e --git para puxar o código do repositório da Perplexity. O pacote instalado chama hydra-harness. É uma instalação a partir de fonte, não um binário empacotado, o que significa que o que roda na sua máquina vem direto do branch main.

Depois de rodar o comando, o resultado esperado é ter o Hydra disponível no terminal com os dois modos apresentados no README, chat e run. Se os comandos não existirem, a instalação não terminou ou o executável não está no caminho que o seu terminal procura, e o caminho mais curto para resolver é voltar ao guia completo dentro do repositório.

O README também embute um vídeo de demonstração logo abaixo da descrição, o que ajuda a entender o que aparece na tela antes de instalar. E ele recomenda rodar num sandbox Docker ou em ambiente descartável parecido: o repositório traz arquivo de configuração de container, sinal de que o caminho recomendado é testar isolado.

```
cargo install --locked --git https://github.com/perplexityai/hydra.git hydra-harness
```

Fonte: <https://github.com/perplexityai/hydra>

## A chave da API: onde gerar e o que ela libera

O Hydra precisa de uma chave da API da Perplexity para funcionar. O guia oficial de primeiros passos mostra como escolher um projeto no console e gerar a chave. Ela é o que habilita as duas capacidades que o sistema usa: inferência, ou seja, o raciocínio dos modelos, e busca na web, que é o que permite voltar às fontes.

Um detalhe que passa batido e cobra depois: a chave autoriza o acesso à API, mas não torna as chamadas gratuitas. O README avisa, com todas as letras, que as chamadas de API podem gerar cobrança. Multiagentes amplificam esse efeito, porque a despesa não vem de uma resposta só, vem do trabalho de vários pares rodando em paralelo.

Depois de gerar a chave, você a exporta no terminal como variável de ambiente. A linha do README usa reticências no lugar do valor, justamente para lembrar que a chave real não vai para o texto de nenhum tutorial, nem para print, nem para código commitado. Se a sua chave vazar, ela é sua até alguém gastar em seu nome.

O resultado esperado é simples de conferir: com a chave exportada no mesmo terminal, o Hydra passa a responder com conteúdo que cita páginas da web. Sem a chave, o sistema não tem inferência nem busca, e nada roda.

```
export PERPLEXITY_API_KEY=...
```

Fonte: <https://docs.perplexity.ai/docs/getting-started/quickstart>

## Os dois modos da CLI: conversa e ordem única

A interface de linha de comando tem dois modos, e a escolha entre eles é uma escolha de controle. O modo run recebe a ordem inteira numa linha e devolve o trabalho pronto, como no exemplo das sondas. É o caminho de quem já sabe exatamente o que quer perguntar e quer uma saída fechada.

O modo chat abre uma conversa interativa, em que você ajusta a pesquisa no meio do caminho. Numa investigação em que a terceira resposta muda a quarta pergunta, conversar é mais produtivo que reescrever uma linha de comando a cada rodada. O guia completo do repositório documenta os comandos de chat.

Os dois exemplos do README partem do mesmo ponto de configuração: o modelo perplexity/hydra-1-flash e quatro pares contando o coordenador. Isso mostra que tamanho de time e modelo são escolhas independentes do modo de uso, e você pode manter o mesmo setup trocando só a forma de interação.

Um detalhe de interface que aparece nas flags: o Hydra trabalha com uma visão dividida na tela, que dá para desligar ou trocar o fundo. Ela serve para acompanhar o time trabalhando, e não é enfeite: quem vê os pares agindo percebe mais cedo quando a pesquisa está indo para o lado errado.

```
hydra chat --model perplexity/hydra-1-flash --peers 4 --allow-shell
```

Fonte: <https://github.com/perplexityai/hydra>

## As flags documentadas no README

A tabela de flags do README é o manual de operação em miniature. Ela vale para os dois modos e é o ponto de partida para configurar qualquer execução: modelo, tamanho do time, aparência, permissão de shell e os dois limites que mais interessam, passos por par e tokens por resposta.

Duas flags merecem leitura duas vezes. --peers inclui o coordenador na contagem, então mexer nesse número altera quantos pares sobram para trabalhar de fato. --allow-shell é a que abre a porta para o agente rodar comandos no seu computador com as suas permissões, e não existe motivo para um iniciante ligá-la no primeiro teste.

As demais são controle de sessão e de escopo: --light troca o fundo da visão dividida, com padrão escuro; --plain desliga a visão dividida; --no-search desativa a busca na web, o que transforma a execução em algo baseado só no que o modelo já sabe, útil para testes e perigoso para pesquisa.

Cada flag abaixo está escrita exatamente como no README, com o significado como ele define.

- --model: Model ID
- --peers: Includes coordinator
- --light: Use a light background in split view (default: dark)
- --plain: Disable split view
- --allow-shell: Allow local commands
- --steps: Steps per peer
- --max-tokens: Tokens per response
- --no-search: Disable web search

Fonte: <https://github.com/perplexityai/hydra>

## Custo e risco são duas contas separadas

São dois avisos diferentes no README, e confundi-los é o erro mais comum de quem começa. O primeiro é financeiro: chamadas de API podem gerar cobrança, e a chave que habilita inferência e busca não é cortesia. O segundo é de segurança: o sandbox Docker, ou ambiente descartável parecido, limita a exposição da sua máquina.

O sandbox protege o computador, não o gasto. Rodar num container não faz a API cobrar menos, e também não deveria servir de desculpa para deixar o time rodar solto: o que ele faz é conter o estrago de um comando mal executado. São camadas com funções distintas, e trocar uma pela outra deixa você descoberto nas duas.

A flag --allow-shell é onde a coisa aperta. O README diz que ela permite que os agentes executem comandos com as suas permissões. Isso quer dizer que um agente que decide instalar algo, mover algo ou ler algo faz isso como você. Por isso, nada de testar com credenciais expostas nem em pastas com arquivos reais; o teste tem de acontecer num ambiente onde perder tudo custa pouco.

Para conter, existem controles documentados: --steps limita quantos passos cada par dá e --max-tokens limita tokens por resposta. Eles seguram o volume de trabalho, que é o que costuma gerar fatura, mas não definem um teto em dinheiro. O orçamento da chave é controle à parte, e ele fica na sua conta, não numa flag. Se você não conhece o preço por token do que está usando, comece pequeno e meça antes de escalar.

Fonte: <https://github.com/perplexityai/hydra>

## Onde olhar no repositório antes de confiar no anúncio

Um repositório aberto é um convite a conferir. A estrutura do Hydra está organizada de forma que as três perguntas mais importantes têm endereço: como funciona, como se usa e como foi avaliado. Ler essas pastas antes de instalar economiza expectativa frustrada.

A documentação fica em docs/, e o guia completo é o arquivo de referência citado em vários pontos do README, com seções próprias para comandos de chat, sandbox Docker e outras formas de rodar o Hydra. Em examples/ e tests/ você vê invocações reais e o que o projeto considera comportamento correto, que é a parte mais próxima de prova que um repositório oferece.

A pasta paper/ reúne os documentos técnicos dentro do repositório, e o relatório técnico da Perplexity está publicado em PDF no domínio de pesquisa da empresa, endereço que o README usa como link oficial. Para citar a fonte do método, use o PDF; a pasta não o substitui. O repositório também linka a página do modelo perplexity/hydra-1-flash no Hugging Face, o outro lado da publicação além do código.

Por fim, CONTRIBUTING.md diz como reportar problemas e abrir pull request. Em projeto novo, o histórico de issues e contribuições costuma revelar mais sobre sua confiabilidade do que qualquer texto de apresentação.

- Docs/GUIDE.md: guia completo, citado pelo README como referência de uso
- Docs/GUIDE.md#docker-sandbox: a seção que justifica a recomendação de ambiente descartável
- Docs/GUIDE.md#interactive-chat: comandos do modo de conversa
- Docs/GUIDE.md#other-ways-to-run-hydra: outras formas de rodar o Hydra
- Examples/ e tests/: invocações e comportamento esperado
- Paper/: pasta dos documentos técnicos dentro do repositório
- Crates/code-mode: componente listado na estrutura do projeto

Fonte: <https://github.com/perplexityai/hydra/tree/main/paper>

## Os números

Os números citados são de configuração e licença, não de desempenho. Eles dizem o que você precisa ter e o que pode ajustar, e não quanto o Hydra ganha de alguém. O que não tem número documentado aqui não deve ganhar um inventado.

- Rust 1.95 ou mais nova: É a versão mínima exigida pelo README para instalar a CLI, e o requisito vale em macOS ou Linux. É informação de compatibilidade de ambiente, não indício de qualidade ou velocidade.
- 4 pares no exemplo: número usado tanto no chat quanto no run, e a tabela do README diz que a contagem inclui o coordenador. Não são quatro trabalhadores além de quem organiza a tarefa.
- 3 missões no comando de exemplo: Voyager 1, Voyager 2 e New Horizons, com uma missão por trabalhador. É o tamanho da divisão que o próprio projeto escolheu para demonstrar o método.
- 2 modos de uso: hydra chat, interativo, e hydra run, para uma ordem só. A escolha é de controle durante a pesquisa, não de capacidade.
- 8 flags na tabela do README: --model, --peers, --light, --plain, --allow-shell, --steps, --max-tokens e --no-search. Elas definem o que você configura por linha de comando.
- 2 limites de contenção documentados: --steps por par e --max-tokens por resposta. São controle de volume de trabalho, não teto de gasto em dinheiro.
- Apache 2.0: A licença do repositório. Garante que você pode abrir e inspecionar o código; não é plano comercial nem garantia de suporte.
- O README afirma que chamadas de API podem gerar cobrança, e o que não está documentado aqui você não pode estimar de cabeça.

Fonte: <https://github.com/perplexityai/hydra>

## O que muda para você

Imagine que a sua próxima entrega é comparar três concorrentes num mercado novo. Em vez de escrever uma pergunta única e receber um texto corrido, você monta a ordem em três blocos na mesma mensagem, um por concorrente, e manda cada bloco trazer a fonte oficial de cada afirmação, com número e data. É a mesma moldura do comando de exemplo: escopo, divisão, fonte.

O resultado prático é que a auditoria fica possível. Você lê um bloco por vez, abre o link daquele bloco e confirma aquele número. Numa resposta única e costurada, o erro se esconde na fluência do texto; em três blocos com fonte declarada, o erro fica isolado e é seu para encontrar.

O que essa adaptação não é, e é importante dizer com precisão: dividir a pergunta no chat não cria agentes independentes e não executa o Hydra. Você continua diante de um modelo só, respondendo em partes. O que muda é a organização da pesquisa em blocos que você confere um a um, e nada no seu chat prova que cada etapa conferiu fonte antes de responder.

O ganho real vem de dois lugares diferentes. Do Hydra, fica o método de divisão e a exigência de fonte primária na ordem, coisas que você aplica hoje sem instalar nada. E se você decidir instalar, ganha a possibilidade de ver a equipe trabalhando na visão dividida, com limites de passo e de token definidos por você, o que é outra forma de chegar ao mesmo controle.

Fonte: <https://github.com/perplexityai/hydra>

## O que fazer hoje

Existem dois caminhos possíveis hoje, e o primeiro não exige instalar nada. Escolha o segundo só depois de ler o que o repositório diz sobre custo e permissão de shell.

1. Abra o README do repositório e leia as seções Install, Run CLI e a tabela de flags, mais a linha de licença. Resultado: você sabe o requisito de ambiente, os dois modos e o que cada flag faz, sem depender de resumo de terceiros.
2. Abra o relatório técnico em PDF e o anúncio oficial no site da Perplexity. Resultado: você tem a explicação do método direto da origem, em vez de uma paráfrase, e pode citar esses endereços quando usar a ideia.
3. Aplique o método no chat da IA que você já usa: escreva uma comparação tripla em três blocos, um por objeto, com a ordem de trazer a fonte oficial de cada afirmação. Resultado: três respostas menores, cada uma auditável separadamente. Lembre que isso é adaptação manual, não execução do Hydra.
4. Verifique o seu ambiente antes de pensar em instalar: sistema operacional macOS ou Linux e Rust 1.95 ou mais nova. Resultado: você sabe se o caminho existe para você, ou se precisa de outra máquina.
5. Instale a CLI com o comando de instalação do README, dentro de um terminal no macOS ou Linux. Resultado: o comando hydra existe e os modos chat e run respondem.
6. Gere a chave no guia oficial, escolhendo o projeto no console, e exporte-a no terminal com a linha do README. Resultado: inferência e busca na web liberadas, com a consciência de que a chave autoriza acesso mas não torna nada gratuito.
7. Rode a comparação das sondas com o comando de exemplo, e depois rode uma comparação sua com o mesmo formato. Resultado: você vê a divisão funcionando na tela e entende onde o método ajuda.
8. Abra cada link apresentado antes de confiar em qualquer número ou data. Resultado: o que virar relatório seu já foi verificado por você, não delegado ao agente.
9. Se for testar com shell liberado, faça isso num sandbox Docker ou ambiente descartável, sem credenciais reais e sem arquivos seus de verdade. Resultado: um erro de agente não vira erro seu.

Fonte: <https://github.com/perplexityai/hydra>

## O que conferir

Antes de usar o Hydra num trabalho sério, e antes de usar a ideia dele num chat qualquer, existem distinções que precisam estar claras na sua cabeça. Elas separam o que é fato documentado do que é inferência sua.

O README descreve o Hydra como sistema de pesquisa. Isso deve orientar a sua expectativa: adote como ferramenta de estudo e de teste de método, e não como substituto de um produto com contrato de suporte. Trate o que ele entrega como afirmação a medir no seu caso, com a sua pergunta e o seu orçamento.

O histórico público de um repositório é informação sobre adoção, não sobre acerto. Estrelas, forks e quantidade de commits não medem qualidade de pesquisa, e um projeto novo pode ser ótimo ou ruim independentemente desses contadores. O que sustenta confiança é o que está em docs, examples e tests, mais o que você mesmo rodar.

Atribua cada afirmação ao dono certo. A licença é do repositório; o aviso de custo vem do README; a descrição de um agente ou uma equipe de pares vem do README; o relatório técnico vem da Perplexity. Números de desempenho só entram no seu texto se você os tiver lido na fonte e no recorte em que eles valem.

Confira os três pontos de risco que separam um teste de um problema. Um: --allow-shell roda comandos com as suas permissões, então credencial e arquivo real ficam fora do teste. Dois: --steps e --max-tokens limitam volume, não dinheiro, e o teto de gasto é decisão sua na conta da API. Três: --no-search desliga a busca, e uma resposta gerada sem busca se baseia apenas na memória do modelo.

Por último, a verificação: Quando uma ordem diz para conferir a fonte, ela descreve o que o agente deve fazer. O que aconteceu de fato numa execução você só sabe abrindo os links apresentados. Num material que vai para alguém, a responsabilidade pela conferência continua sendo sua.

- Confirme se o seu sistema é macOS ou Linux e se o Rust instalado é 1.95 ou mais novo antes de rodar a instalação
- Confirme no README que a chave é necessária e que as chamadas podem gerar cobrança, e defina o seu teto de gasto na conta da API
- Decida se você precisa mesmo de --allow-shell; para aprender, comece sem ela
- Abra cada link citado na resposta antes de reproduzir um número ou uma data
- Use o PDF do relatório técnico como fonte do método, em vez de uma paráfrase ou da pasta paper do repositório
- Ao adaptar o método ao chat, registre que a divisão é manual e não equivale a agentes independentes

Fonte: <https://github.com/perplexityai/hydra>

## Glossário

- Agente: Assistente de IA que toca uma tarefa sozinho, usando ferramentas e buscando informação até produzir uma saída.
- Par (peer): Cada membro do time de agentes do Hydra. Os pares podem trocar mensagens e compartilhar arquivos.
- Coordenador: O par que divide as tarefas entre os demais e junta o resultado no fim; ele entra na contagem de --peers.
- Multiagente: Estrutura em que vários agentes trabalham no mesmo problema, em vez de um só responder tudo.
- Assíncrono: Trabalho em que cada par avança no seu ritmo, sem que todos precisem passar pela mesma etapa juntos; não elimina dependências entre as partes.
- Reforço multiagente (RL): Linha de treino de modelos em que agentes aprendem fazendo, recebendo reforço pelo resultado do que produziram; é como o repositório descreve o Hydra.
- CLI: Interface de linha de comando, o programa que você aciona digitando no terminal.
- Cargo: Gerenciador de pacotes e de build do Rust, usado no comando de instalação do Hydra.
- Rust: Linguagem de programação usada para compilar o Hydra na sua máquina; o requisito é a versão 1.95 ou mais nova.
- Chave de API: Código que autoriza suas chamadas a um serviço; no caso, habilita inferência e busca na web.
- Inferência: Uso do modelo para gerar resposta; é o que consome a API a cada chamada.
- Token: Unidade de texto que o modelo lê e produz; --max-tokens limita tokens por resposta.
- Sandbox: Ambiente isolado e descartável, como um container Docker, usado para conter o estrago de comandos.
- Visão dividida (split view): Disposição da tela que mostra o time trabalhando; --plain desliga e --light troca o fundo.
- README: O arquivo de apresentação de um repositório, onde ficam instalação, uso e avisos.
- Technical report: Relatório técnico publicado pela Perplexity em PDF, com a descrição do sistema.
- Apache 2.0: Licença de código aberto que permite usar, estudar e redistribuir o código sob certas condições.

Fonte: <https://github.com/perplexityai/hydra>

## Para onde ir depois

Depois de ler isto, o caminho natural é sair do texto e entrar na fonte, e depois treinar o método em algo seu, pequeno e conferível.

- Leia o README e o guia completo no repositório do Hydra, com a tabela de flags aberta ao lado do terminal.
- Abra o relatório técnico em PDF e compare o que ele descreve com o que o README mostra na prática.
- Estude o anúncio oficial da Perplexity sobre o Hydra para entender o contexto da publicação.
- Visite a página do modelo perplexity/hydra-1-flash no Hugging Face para ver o lado do modelo, além do lado do sistema.
- Passe pelo guia de primeiros passos da API e entenda como sua chave e seu projeto são criados no console.
- Pratique o método manual três vezes seguidas: uma comparação de três concorrentes, uma de três períodos e uma de três mercados, sempre em blocos separados e com fonte por afirmação.
- Monte o seu checklist de conferência: Para cada número da resposta, qual é a fonte, quem a publicou e em que recorte ela vale.
- Só então avalie instalar o Hydra, começando sem --allow-shell e num ambiente descartável.

Fonte: <https://perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research>

## Além do vídeo

- O README linka o guia completo em docs/GUIDE.md, que tem seções próprias para comandos do chat, sandbox Docker e outras formas de rodar o Hydra.
- A estrutura do repositório inclui ainda src/, assets/, scripts/, crates/code-mode e os arquivos de workflow em .github/workflows/.
- Entre os arquivos da raiz estão Dockerfile e .dockerignore, o que acompanha a recomendação de rodar em ambiente descartável, além de Cargo.toml, Cargo.lock, LICENSE e README.md.
- O repositório traz CITATION.cff, arquivo que padroniza como citar o projeto academicamente, e CODE_OF_CONDUCT.md.
- CONTRIBUTING.md explica como reportar problemas e abrir pull request no projeto.
- O README embute um vídeo de demonstração (HydraDemo.mp4) logo abaixo da descrição do sistema.
- O link do README para o Rust aponta para rustup.rs, o instalador oficial da toolchain.
- O código está publicado no branch main, detalhe relevante porque a instalação via --git puxa exatamente esse estado.
- A página do modelo perplexity/hydra-1-flash no Hugging Face é um destino separado do repositório de código, e corresponde ao outro lado da publicação: o modelo, além do sistema.
