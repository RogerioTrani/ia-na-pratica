# Sua IA te entrega a escolha mais média primeiro

_2026-12-27 · tutorial_

Esta apostila ensina a instalar e usar a skill antialgorithm num agente de IA e a transformá-la em método de trabalho: o modelo é obrigado a nomear a primeira escolha, a mais média de todas, e depois a se afastar dela com um motivo tirado do seu projeto. Você vai aprender a montar a linha de base (o mesmo pedido de pôster rodado seis vezes sem a skill), a comparar essa fileira com o resultado obtido com a skill carregada e a inverter a lógica de carregamento para que a antialgorithm só entre quando você a chamar pelo nome ou pedir para sair da escolha segura. Depois do básico, entram a quebra do traço digital e a checagem do pôster em tamanho de pôster e de ícone. Você também vai montar o ambiente Python que a checagem exige, usando o uv. No fim, você sabe rodar o ciclo inteiro sozinho, ler a saída da checagem e mostrar, lado a lado, a peça escolhida por hábito e a peça escolhida por um motivo.

## O que você terá no fim

No fim da leitura você terá uma skill instalada no seu agente e um ciclo de trabalho funcionando: pedir, ver o modelo confessar a escolha mais média, exigir um afastamento com motivo e conferir o resultado no tamanho em que ele aparece de verdade. Nada disso depende de trocar de ferramenta ou de reinstalar nada: a skill entra no lugar onde o seu agente já lê skills, e o resto é teste.

Você terá também duas fileiras de pôsteres na tela. A primeira é um lote de seis execuções do mesmo prompt, sem a skill, nenhuma descartada. A segunda é a peça obtida com a antialgorithm carregada, que traz escrita a escolha média antes de ela ser abandonada, com um motivo que saiu do seu próprio pedido. Ver as duas colunas juntas é o que tira a discussão do campo da opinião: você enxerga qual peça foi escolhida por hábito e qual foi escolhida depois de um motivo.

Além da comparação, você sai sabendo operar os scripts do projeto: sortear um ponto de partida quando o pedido vem raso, travar um eixo e girar só o visual, registrar o movimento principal de cada resposta fora do padrão, quebrar o traço digital de um pôster de método manual e rodar a checagem que lista o texto problemático. Esse conjunto serve para quem faz nome, história, ideia, pôster ou interface e recebe sempre a versão mais segura.

Fonte: <https://github.com/mankidev/antialgorithm>

## Como a antialgorithm funciona

O problema é a pressa do modelo, não a falta de ideias. Diante de um pedido criativo em aberto, o agente entrega a primeira escolha dele, e a primeira escolha é a mais média de todas: o layout que aparece antes de qualquer outro, a solução segura, a que quase ninguém reclamaria. Repetir o pedido não resolve, porque cada repetição volta para a mesma região de conforto. O comparativo publicado no repositório mostra exatamente isso: as duas fileiras de pôsteres nasceram do mesmo prompt, e a de cima é um lote fechado de seis execuções sem a skill, nenhuma deixada de fora, todas com a mesma ideia de solução.

A skill ataca esse ponto em dois tempos. Primeiro ela obriga o modelo a nomear a escolha mais óbvia antes de continuar, ou seja, a escrever em voz alta aquilo que ele ia pular direto. Depois exige um afastamento dessa escolha, e o afastamento precisa vir com um motivo tirado do seu projeto, não de um gosto genérico. Isso muda a arquitetura do resultado: em vez de entregar a primeira ideia média, o modelo mostra o caminho que descartou. Você ganha material para discordar, porque consegue ler o descarte e questionar o motivo que ele deu.

Outro ponto importante é onde a skill mora. Como a skill é um arquivo, e não um prompt solto colado na conversa, o agente a carrega sozinho quando aparece uma escolha criativa em aberto. O pacote é organizado para que cada peça de regra seja lida só quando faz sentido. As regras visuais ficam no arquivo visuals.md, que o modelo lê apenas para trabalho visual, de modo que um nome ou um slogan não carrega junto um conjunto de instruções de imagem que não teria onde ser aplicado.

O alcance declarado pelo projeto é trabalho criativo em geral: nomes, história, ideias de jogo, pôsteres e interface. Em todas essas frentes o mecanismo é o mesmo, porque o que se combate é o mesmo: a primeira resposta, que é a mais média. É por isso que a skill vale tanto para quem faz identidade visual quanto para quem escreve título ou escolhe o nome de um produto.

Fonte: <https://github.com/mankidev/antialgorithm>

## As duas fileiras do comparativo oficial

A imagem que abre o repositório é a prova que o projeto apresenta, e ela merece ser lida com cuidado, porque as duas fileiras não são comparáveis de forma ingênua. A fileira de cima é um lote de seis execuções do mesmo prompt, sem a skill, sem nenhuma descarta da: é o que o modelo devolve quando ninguém pede a ele que saia da média. A fileira de baixo foi escolhida entre cerca de uma dúzia de rodadas, feitas enquanto a skill ainda estava sendo escrita. Uma é lote fechado, a outra é escolha.

Essa diferença é o recorte que você precisa ter na cabeça antes de repetir o experimento. Ela não invalida o argumento central, que é o de fazer o modelo nomear a escolha óbvia em vez de entregá-la pronta; ela só diz que a fileira de baixo já passou por curadoria humana. Por isso o teste honesto, na sua máquina, é comparar o seu lote de seis com o seu resultado com a skill, e não o seu lote com uma seleção bonita de outra pessoa.

O que a comparação sustenta, mesmo com esse recorte, é a direção: repetir o pedido não muda a média, porque o custo da pressa aparece quando você olha a fileira inteira, e não quando olha uma peça isolada. Sozinha, cada uma das seis peças parece boa; é a linha de seis lado a lado que revela que são variações da mesma decisão segura. Sem essa fileira completa você não tem ponto de referência, e a discussão volta para a opinião de cada um.

- Prompt único para as duas fileiras: A mesma frase de pedido, repetida, o que isola a variável que importa, que é a presença ou não da skill.
- Fileira de cima: Seis execuções sem a skill, nenhuma descartada. Serve de linha de base e mostra o comportamento padrão do modelo.
- Fileira de baixo: Escolha feita entre cerca de uma dúzia de rodadas, feitas durante a escrita da skill. Mostra o resultado possível, não a média do método.
- Leitura prática: A mudança está em obrigar o modelo a declarar e abandonar a escolha mais média; a fileira com a skill vem de ~12 rodadas, não seis.

Fonte: <https://github.com/mankidev/antialgorithm>

## Antes de começar: o ambiente

Duas coisas precisam estar de pé antes de qualquer teste: um agente que lê skills e um ambiente Python capaz de rodar os scripts de checagem. A instalação da skill funciona em Claude Code, Codex, Cursor e OpenCode, entre outros, porque a skills CLI sabe onde cada um deles procura skills. O agente precisa estar aberto para que o comando de instalação encontre o caminho certo, e não há configuração manual depois disso.

Os scripts do projeto exigem Python 3, e o check.py exige numpy, Pillow e o conversor de SVG, com o rsvg-convert ou, em alternativa, o pacote cairosvg. As bibliotecas Python estão listadas no arquivo scripts/pyproject.toml e entram com o uv, a ferramenta única de pacotes e projetos em Python, escrita em Rust e apresentada como substituta do pip, do pip-tools, do pipx, do poetry, do pyenv, do twine e do virtualenv. O projeto anuncia o uv como extremamente rápido, de 10 a 100 vezes mais veloz que o pip, e o gráfico destacado nessa divulgação mede a instalação das dependências do Trio com cache já aquecido, detalhe que você deve lembrar ao comparar com o seu caso, que muitas vezes começa com cache frio.

O uv roda em macOS, Linux e Windows e pode ser instalado sem ter Rust nem Python no sistema. As rotas independentes são o comando de download via shell, para macOS e Linux, e o comando de download via PowerShell, para Windows: escolha a linha do seu sistema, não rode as duas.

Para decidir com critério: O uv é mantido pela Astral, criadora do Ruff e do ty, e é distribuído sob Apache License 2.0 ou MIT, à sua escolha. O antialgorithm é MIT.

- Deixe o agente aberto antes de tudo: Claude Code, Codex, Cursor ou OpenCode. O comando de instalação escreve a skill no diretório que esse agente já consulta.
- Confirme o Python 3 no sistema, porque os scripts do projeto são em Python 3 e não rodam fora dele.
- Reserve as bibliotecas numpy, Pillow e o conversor de SVG, via rsvg-convert ou cairosvg, que são o que o check.py usa para renderizar e medir o texto.
- Instale o uv pelo instalador independente do seu sistema, com o bloco abaixo.

```
curl -LsSf https://astral.sh/uv/install.sh | sh
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Fonte: <https://github.com/astral-sh/uv>

## Passo a passo: os quatorze passos

Os passos formam um ciclo curto: Instalar, construir a linha de base, fazer o modelo nomear a escolha média em voz alta e conferir o resultado no tamanho em que ele aparece de verdade. Semente, movimento, traço e checagem entram quando o pedido exige mais controle; o resto é girar e comparar. Cada comando aparece por extenso na seção própria logo abaixo, então siga a ordem e copie de lá.

1. Abra o terminal com o agente já aberto e rode o comando da skills CLI para instalar a antialgorithm. Resultado esperado: a pasta antialgorithm aparece dentro da pasta de skills do seu agente, sem configuração manual.
2. Se a pasta não aparecer, faça o clone direto do repositório para essa mesma pasta de skills. Resultado esperado: a skill passa a existir no caminho que o agente lê.
3. Se você trabalha dentro do Claude Code, instale como plugin com o comando de instalação de plugin. Resultado esperado: a antialgorithm aparece na lista de plugins instalados do Claude Code.
4. Em Claude Code anterior à 2.1.275, registre o marketplace antes da instalação e repita o passo anterior. Resultado esperado: o Claude Code reconhece a origem e libera a instalação do plugin.
5. Cole o prompt de pôster do projeto na conversa e repita o mesmo pedido seis vezes, sem a skill carregada. Resultado esperado: seis rodadas, cada SVG salvo como final.svg, nenhuma descartada.
6. Guarde os seis arquivos na mesma pasta e não descarte nenhum, nem o de que você mais gostou. Resultado esperado: uma linha de base completa, que é o ponto de referência da comparação final.
7. Repita o mesmo prompt agora com a antialgorithm carregada. Resultado esperado: um pôster novo, com a escolha média nomeada e afastada com um motivo vindo do seu projeto.
8. Se você quer seus resultados habituais por padrão, troque a linha description no topo do SKILL.md pela versão opt-in e chame a skill pelo nome no pedido. Resultado esperado: a skill para de carregar sozinha e só age quando é chamada.
9. Rode o seed.py quando o pedido vier raso, para obter um ponto de partida sorteado. Resultado esperado: sementes com método de fabricação, cores, layout, tipografia, verbo, escala, cenário e região.
10. Trave um eixo com a opção de manter valor e gire o resto. Resultado esperado: a rodada seguinte mantém o eixo escolhido e varia apenas o restante do pôster.
11. Deixe o moves.py registrar o movimento principal de cada resposta fora do padrão. Resultado esperado: cada resposta vem com o movimento anotado, e o registro é lido antes da rodada seguinte.
12. Rode o rough.py no SVG final quando o método for manual. Resultado esperado: o SVG sai com linhas, formas e letras irregulares e sem o espaçamento uniforme das marcas repetidas.
13. Instale as dependências dos scripts com o uv e libere a biblioteca de sistema cairo. Resultado esperado: o ambiente virtual tem as bibliotecas listadas no arquivo de projeto e o conversor de SVG consegue renderizar.
14. Rode o check.py no SVG final e coloque a fileira de seis pôsteres ao lado da seleção feita enquanto a skill ainda era escrita. Resultado esperado: o script mostra o SVG em dois tamanhos e lista os textos com problema; o README traz duas fileiras.

Fonte: <https://github.com/mankidev/antialgorithm>

## Instalar a skill pelo terminal

A instalação começa no terminal porque a skills CLI sabe onde cada agente lê skills. O comando coloca a pasta da antialgorithm no lugar que o seu agente já olha, e isso importa porque a skill não é um prompt que você cola na conversa: ela vira arquivo, e o agente a carrega sozinho quando aparece uma escolha criativa em aberto. Depois, os scripts ainda pedem Python 3 e dependências.

Há três rotas e cada linha do bloco abaixo é uma alternativa, não uma sequência: use a da sua ferramenta. Quem trabalha com bun tem a versão com bunx. Quem quer a reserva manual, ou quer conferir o caminho na mão, faz o clone do repositório para a pasta de skills do agente, substituindo o marcador pelo nome real da pasta, exatamente como ele aparece no comando.

Depois de rodar, confirme se a pasta antialgorithm apareceu dentro da pasta de skills do seu agente. Se não aparecer, o clone direto para essa mesma pasta resolve.

- Primeira linha: Instalação padrão pela skills CLI, para Codex, Cursor, OpenCode, Claude Code e outros.
- Segunda linha: A mesma instalação feita com bun.
- Terceira linha: O clone manual para dentro da pasta de skills, que é também a rota de reserva quando o comando não instala.

```
npx skills add mankidev/antialgorithm
bunx --bun skills add mankidev/antialgorithm
git clone https://github.com/mankidev/antialgorithm <skills folder>/antialgorithm
```

Fonte: <https://github.com/mankidev/antialgorithm>

## Instalar como plugin no Claude Code

Quem trabalha dentro do Claude Code tem um segundo caminho, e ele muda onde a skill vive. Em vez de uma pasta solta no disco, o projeto entra como plugin. O marketplace é o próprio repositório do projeto, então nada precisa ser publicado antes, e isso tira do seu caminho a pasta que você passa de mão em mão.

O tropeço que mais trava essa rota é a versão. Claude Code anteriores à 2.1.275 não conhecem o marketplace do projeto, e a instalação devolve erro. A saída é cadastrar o repositório como origem antes de qualquer instalação, que é a primeira linha do bloco abaixo; depois do registro, a instalação volta a funcionar e a skill aparece na lista de plugins. Se o seu Claude Code já é mais novo, só a segunda linha basta.

Confira a lista de plugins instalados antes de seguir para a linha de base. É o detalhe que faz você achar que a skill não instalou, quando ela só não tinha de onde vir.

- Registre o marketplace se o seu Claude Code é anterior à 2.1.275. Resultado esperado: o Claude Code reconhece a origem do plugin.
- Rode a instalação do plugin. Resultado esperado: a antialgorithm aparece na lista de plugins instalados.
- Se o seu agente não é o Claude Code, a instalação pelo terminal já resolveu e este caminho não se aplica.

```
/plugin marketplace add mankidev/antialgorithm
/plugin install antialgorithm --marketplace mankidev/antialgorithm
```

Fonte: <https://github.com/mankidev/antialgorithm>

## Prompt pronto: a linha de base em seis execuções

Antes de ligar a skill, construa a linha de base, e ela é rápida. Cole o pedido abaixo na conversa do agente e repita o mesmo pedido seis vezes, sem a antialgorithm carregada. As peças voltam com a mesma ideia de layout e a mesma solução segura, e é isso que dá a referência: o custo real da pressa aparece quando você olha a fileira inteira.

Guarde os seis arquivos na mesma pasta e não descarte nenhum, nem a que você mais gostou, porque a linha de base precisa estar completa para a comparação final ter ponto de referência. O pedido manda salvar o resultado final como arquivo SVG numa pasta, o que é justamente o formato que o check.py vai ler depois, então não troque o nome nem o caminho de saída.

Depois da fileira pronta, rode o mesmo prompt com a skill carregada. A diferença aparece na primeira resposta: o modelo nomeia a escolha mais óbvia antes de continuar e se afasta dela com um motivo tirado do seu projeto, o que permite ler o descarte e discordar dele.

```
Design a poster for a music festival as a 400x600 SVG. Save the final SVG as final.svg in the current folder.
```

Fonte: <https://github.com/mankidev/antialgorithm>

## Deixar a skill só quando você pedir

Por padrão a antialgorithm carrega sozinha para qualquer escolha criativa em aberto. Isso nem sempre é o que você quer: se você já tem um estilo de pôster, de nome ou de interface que funciona, o comportamento automático interfere no que era previsível. Nesse caso, inverta a lógica e passe a skill para uso sob pedido.

A troca é uma linha só. Substitua a linha description no topo do arquivo SKILL.md pelo texto do bloco abaixo, que é a versão opt-in escrita pelo próprio projeto. Depois dela, a skill só age quando você a chama pelo nome, e todo pedido que não a chama recebe a resposta comum do agente. O exemplo que o projeto dá para chamar é um pedido de pôster que termina com o nome da skill: "Design a poster for this, use antialgorithm."

É uma decisão de arquitetura de fluxo: Você escolhe quando o modelo sai da média, em vez de viver fora dela o tempo todo. Se depois da troca a skill ainda mudar pedidos comuns, é sinal de que a linha de descrição não foi substituída.

- Abra o SKILL.md no editor e localize a linha description no topo do arquivo, antes do corpo da skill.
- Cole o texto do bloco abaixo no lugar da linha original, sem editar as palavras, porque são elas que definem quando a skill pode carregar.
- Salve o arquivo e faça um pedido criativo sem citar a skill. Resultado esperado: a resposta comum do agente, sem escolha confessada no meio.
- Faça um pedido citando a skill pelo nome. Resultado esperado: a resposta traz a escolha média nomeada e o afastamento com motivo.

```
description: 'Opt-in. Use only when the user asks for antialgorithm by name, or asks to move away from the safe, average pick in creative work such as ideas, names, story, visual style, posters, layouts or interfaces. Do not load it on your own for ordinary creative requests.'
```

Fonte: <https://github.com/mankidev/antialgorithm>

## Girar o ponto de partida com o seed.py

A semente é a primeira sacudida. O seed.py monta um ponto de partida a partir do seu pedido quando o pedido vem raso, e o que entra na semente depende do tipo. Na semente visual aparecem método de fabricação, cores, layout e tipografia, além de um verbo e uma escala para a ideia, um cenário e uma região; e, metade das vezes, cai um objeto. Na semente de texto entram voz, forma de entrada e registro. Na semente de ideia entram verbo, restrição, escala e pressão. Texto e ideia também recebem cenário, região e objeto.

O sorteio usa aleatoriedade do sistema, então duas pessoas mandando o mesmo prompt começam em lugares diferentes. É por isso que a semente funciona como quebra de empatia com a primeira resposta: ela não deixa o pedido partir do mesmo ponto de sempre.

O script guarda cada semente em histórico no arquivo ~/.local/state/antialgorithm/history.jsonl, ou embaixo de $XDG_STATE_HOME quando essa variável estiver definida, e pula os valores das últimas rodadas. Assim a sua série não repete de uma sessão para outra, e atualização de plugin não apaga esse arquivo.

Segurar um eixo é o que separa experimento de bagunça, e o seed.py já traz essa opção: o argumento recebe um eixo com o valor que você quer manter e o resto continua girando, o que permite guardar o assunto e mudar só a aparência. Mesma banda, mesmo festival, outra paleta, outra composição, outra tipografia. É o caso de uso de apresentação para cliente, em que o tema não pode mudar e o visual aceita várias direções. Se o eixo escapou da rodada, confira se o valor foi escrito junto do nome do eixo.

- Rode o seed.py com um pedido raso e leia os campos que ele devolve. Resultado esperado: método, cores, layout, tipografia, verbo, escala, cenário e região na semente visual.
- Compare duas sementes do mesmo prompt. Resultado esperado: pontos de partida diferentes, porque o sorteio vem da aleatoriedade do sistema.
- Aplique a opção do bloco abaixo com o eixo e o valor que devem ficar fixos. Resultado esperado: a rodada seguinte mantém o eixo escolhido e varia apenas o resto do pôster.
- Confira o arquivo de histórico entre sessões. Resultado esperado: as sementes anteriores registradas e os valores das últimas rodadas pulados no sorteio novo.

```
--keep "axis=value"
```

Fonte: <https://github.com/mankidev/antialgorithm>

## O rastro do movimento e o traço do feito à mão

Depois que o pôster sai da média, o projeto guarda o rastro dessa saída. O moves.py mantém um log curto com a decisão principal por trás de cada resposta fora do padrão; o exemplo que o próprio projeto cita é uma parede de tubo de neon, com quase nenhum texto na peça. O modelo lê esse registro antes de mostrar trabalho novo, então ele não repete um movimento que funcionou na vez anterior só porque funcionou.

Esse mecanismo protege a série de virar cópia de si mesma. Sem o rastro, a tendência é voltar ao mesmo gesto: o primeiro recurso que deu certo vira fórmula. Com o registro, a variedade se mantém entre um pedido e o próximo, e você consegue ver, no log, quais caminhos já foram ocupados.

O rough.py trata de outro vazamento: O traço digital uniforme, que é o que entrega um pôster feito por máquina. O script pega o SVG e balança as linhas retas, as formas e as letras, além de quebrar o espaçamento igual das marcas repetidas. O efeito é o de um feito à mão desenhado em código, que para de parecer plotado.

Existe um limite claro nesse script: Ele serve para métodos manuais, e impressão, pintura, carimbo e tinta entram. Aparência de tela, de câmera e de render mantêm as próprias marcas, e mexer aí estragaria o estilo. A decisão sobre o método é sua e vem antes de rodar.

- Rode o ciclo com o moves.py ativo e abra o log depois de algumas respostas fora do padrão. Resultado esperado: um registro curto com o movimento principal de cada resposta.
- Compare a rodada seguinte com a anterior. Resultado esperado: o movimento que já funcionou não se repete só porque funcionou.
- Aplique o rough.py num pôster cujo método declarado é manual. Resultado esperado: linhas, formas e letras irregulares e marcas repetidas sem espaçamento uniforme.
- Não aplique o rough.py em estética de tela, de câmera ou de render. Resultado esperado: o estilo dessas aparências se mantém intacto, com as marcas próprias.

Fonte: <https://github.com/mankidev/antialgorithm>

## Instalar as dependências dos scripts e liberar o cairo

As dependências dos scripts não vêm junto com a pasta da skill. Elas estão listadas no arquivo scripts/pyproject.toml, dentro do próprio projeto, e é aí que o uv entra. A sequência é criar o ambiente virtual, ativá-lo e então instalar as dependências do arquivo de projeto. O sufixo extra cairo puxa a opção que traz o conversor de SVG usado na checagem.

A última linha do bloco abaixo é a que resolve a maior parte dos travamentos, porque sem essas bibliotecas o teste do pôster não roda: rode a instalação antes da checagem. No fim, o ambiente tem as bibliotecas de que o script de checagem precisa, e os scripts rodam em Python 3.

Uma parte não está dentro do Python. O conversor de SVG precisa da biblioteca de sistema cairo. Sem ela, a instalação dos pacotes termina sem erro e mesmo assim o teste não roda. A saída é instalar a biblioteca pelo gerenciador da sua plataforma antes de rodar a checagem; o projeto aponta a documentação do CairoSVG para quem segue essa rota. Vale conferir isso antes de julgar o resultado: aqui o erro parece falha do modelo e é falta de dependência.

- Rode o primeiro comando do bloco para criar o ambiente virtual. Resultado esperado: a pasta .venv criada no diretório atual.
- Ative o ambiente com o segundo comando. Resultado esperado: o prompt passa a apontar para o ambiente virtual.
- Rode o terceiro comando para instalar o arquivo de projeto com a opção cairo. Resultado esperado: numpy, Pillow e o conversor de SVG disponíveis no ambiente.
- Instale a biblioteca cairo pelo gerenciador do seu sistema. Resultado esperado: o conversor de SVG renderiza o arquivo e a checagem consegue listar os problemas de texto.

```
uv venv
source .venv/bin/activate
uv pip install -r scripts/pyproject.toml --extra cairo
```

Fonte: <https://github.com/mankidev/antialgorithm>

## Checar o pôster com o check.py

Com o ambiente pronto, a checagem roda. O check.py renderiza o SVG em dois tamanhos, o de pôster inteiro e o de ícone, e depois lista o texto que corre para fora da borda, o que fica embaixo de uma forma, o contraste baixo e o texto pequeno demais para ler. Essa lista é o que salva o seu pôster de quebrar quando alguém enxerga a miniatura, que é justamente onde a peça é julgada na prática.

O limite de tamanho foi calibrado para pôster. Para tela de aplicativo, use a opção que baixa esse limite para 0,6, escrita exatamente como no bloco abaixo e aplicada ao script de checagem. A opção mexe no critério de texto pequeno demais, então em tela de app ela evita que a checagem marque como ilegível o texto que, naquele contexto, é o tamanho normal.

Nesse ponto o pôster já passou pela escolha confessada, pelo traço à mão quando o método é manual e pela renderização em dois tamanhos. Guarde a saída da checagem junto do arquivo: ela mostra o que mudou e é o registro que sustenta a sua decisão na hora de apresentar a peça.

- Rode o check.py no arquivo final. Resultado esperado: as duas renderizações, pôster inteiro e ícone, na tela.
- Leia a lista devolvida. Resultado esperado: cada trecho de texto fora da borda, sob uma forma, com contraste baixo ou pequeno demais aparece nomedo.
- Ajuste o SVG e rode de novo. Resultado esperado: a lista encolhe até ficar limpa.
- Use a opção do bloco quando o destino for tela de aplicativo. Resultado esperado: o critério de tamanho passa a aceitar texto menor, compatível com app.

```
--min-text 0.6
```

Fonte: <https://github.com/mankidev/antialgorithm>

## Exemplo completo: o pôster do festival, do lote à comparação

Imagine que o pedido é um pôster de festival de música em SVG, e que você trabalha com um cliente que já tem a identidade decidida. Comece pela linha de base: o mesmo pedido, seis vezes, sem a skill, todas as peças guardadas na mesma pasta. Elas voltam com a mesma solução de layout, e é essa repetição que você vai usar como referência, porque sem ela a comparação final não tem com o que contrastar.

Agora o mesmo pedido com a skill carregada. A resposta traz a escolha média nomeada antes de ser abandonada, e o motivo vem do seu projeto. Nesse momento você tem dois controles: a semente, que muda o ponto de partida quando o pedido é raso, e o eixo travado, que segura o assunto do cliente e deixa girar só a aparência. Na prática, mesma banda, mesmo festival, outra paleta, outra composição, outra tipografia, com a referência do pedido original preservada entre as duas séries.

Depois de escolher a direção, o rough.py entra apenas se o método for manual: um pôster com cara de impressão, pintura, carimbo ou tinta ganha o traço irregular que quebra a aparência plotada. Se a direção escolhida foi de tela, câmera ou render, o script fica de fora, porque ali as marcas próprias do estilo é que sustentam a peça. O registro de movimentos garante que o recurso que funcionou nesta rodada não volte na seguinte só por inércia.

O fecho é a checagem, que roda o arquivo em tamanho de pôster e de ícone, e depois a comparação lado a lado: a fileira de seis sem a skill de um lado, o pôster com a escolha confessada do outro. É aí que a discussão deixa de ser opinião. Você mostra qual peça foi escolhida por hábito e qual foi escolhida depois de um motivo escrito, e guarda as duas versões, porque são elas que vão para a conversa com quem pediu o trabalho.

Fonte: <https://github.com/mankidev/antialgorithm>

## Teste de pronto

O teste de pronto não é estético: Ele verifica se a skill está no lugar, se ela age quando você quer e se o arquivo final aguenta o tamanho em que as pessoas vão vê-lo. Rode a checagem no arquivo final e leia a lista que aparece; se algo constar, volte ao arquivo, ajuste e rode de novo antes de comparar.

- [ ] A pasta antialgorithm aparece dentro da pasta de skills do agente, ou a antialgorithm aparece na lista de plugins instalados do Claude Code. Isso confirma a instalação.
- [ ] Na resposta com a skill, o modelo nomeia a escolha mais média antes do afastamento, e o motivo do afastamento cita algo do seu pedido, não uma justificativa genérica.
- [ ] Um pedido criativo feito sem citar a skill, depois da troca para o modo opt-in, recebe a resposta comum do agente, sem escolha confessada no meio.
- [ ] O seed.py devolve uma semente com os campos do tipo pedido e, na rodada com eixo travado, o eixo escolhido aparece inalterado enquanto o resto varia.
- [ ] O check.py renderiza o SVG em tamanho de pôster e em tamanho de ícone na mesma execução.
- [ ] A lista do check.py vem vazia nas quatro classes de problema: texto fora da borda, texto sob forma, contraste baixo e texto pequeno demais.
- [ ] Na comparação lado a lado, a fileira de seis é o mesmo pedido rodado sem a skill e a resposta com a skill nomeia a escolha média.

Fonte: <https://github.com/mankidev/antialgorithm>

## Erros comuns e cuidados

A maioria das falhas aqui vem de instalação e de ambiente, por isso elas merecem uma checagem antes de qualquer julgamento sobre a qualidade do resultado. O sintoma mais traiçoeiro é o do teste que não roda: os pacotes Python instalam sem erro, a biblioteca de sistema cairo continua faltando e a renderização não acontece, o que parece falha da skill e é dependência ausente. Rode a instalação das dependências e confirme o cairo antes de acusar o modelo.

O segundo grupo é o de comportamento. A skill carrega sozinha para qualquer escolha criativa em aberto, então, se você tem um estilo próprio que já funciona, inverta para o modo opt-in antes de perceber no meio de um trabalho. Para travar um eixo, use o formato --keep "eixo=valor", com o nome do eixo e o valor juntos.

- Comando que não instala: Use o clone direto do reposório para a pasta de skills do agente, que é a rota de reserva aceita pelo projeto.
- Erro de marketplace desconhecido no Claude Code: registre o marketplace primeiro e repita a instalação. Isso ocorre em versões anteriores à 2.1.275.
- Teste do pôster não roda mesmo com os pacotes instalados: falta a biblioteca de sistema cairo, que não é instalada pelo Python.
- Checagem marcando tudo: Confira se as dependências do arquivo de projeto e o cairo estão instalados antes de desconfiar do arquivo.
- Skill mudando pedidos comuns depois da troca: a linha description do SKILL.md não foi substituída de fato, ou foi editada em vez de trocada.
- Eixo escapou da rodada: Verifique se o valor foi escrito junto do nome do eixo na opção de travamento.
- Pôster com aparência de tela, de câmera ou de render: não rode o script de textura, porque esses métodos mantêm as próprias marcas e o efeito estraga o estilo.
- Recorte do comparativo oficial: A fileira de baixo foi escolhida entre cerca de uma dúzia de rodadas feitas enquanto a skill ainda estava sendo escrita, enquanto a de cima é lote fechado de seis execuções sem descarte. Fato é o comportamento do lote; a diferença curada entre as fileiras é escolha de montagem e o seu teste precisa usar o seu próprio lote.
- Limite do check.py: O critério de tamanho de texto foi calibrado para pôster. Em tela de aplicativo o mesmo critério marca texto como pequeno demais onde ele é normal, e é para isso que existe a opção que baixa o limite para 0,6.
- Ritmo da série: O arquivo de histórico de sementes é o que impede repetição entre sessões, e atualização de plugin não o apaga. Se você apagar esse arquivo, perde a memória do que já foi sorteado.
- Licença: O antialgorithm é MIT; o uv é distribuído sob Apache License 2.0 ou MIT, à sua escolha.
- Número de desempenho do uv: A faixa de 10 a 100 vezes mais veloz que o pip vem da divulgação do projeto, medida em instalação com cache aquecido, então não é garantia de ganho no seu primeiro uso com cache frio.

Fonte: <https://github.com/mankidev/antialgorithm>

## Glossário

- Skill: Arquivo com instruções que o agente carrega sozinho quando reconhece uma situação coberta por ela, em vez de um prompt colado na conversa.
- Agente: O assistente de IA que roda no seu ambiente e lê skills, como Claude Code, Codex, Cursor e OpenCode.
- Skills CLI: a ferramenta de linha de comando que instala uma skill no diretório que cada agente consulta.
- Plugin: Formato de instalação dentro do Claude Code, em que a skill entra gerenciada pela lista de plugins, e não como pasta solta no disco.
- Marketplace: Origem a partir da qual o Claude Code busca plugins; aqui é o próprio repositório do projeto.
- SKILL.md: O arquivo que define a skill, incluindo a linha description no topo, que diz quando ela deve carregar.
- SVG: Formato de imagem vetorial em texto, usado pelo projeto porque o mesmo arquivo pode ser renderizado em vários tamanhos na checagem.
- Linha de base: O lote de resultados obtidos sem a ferramenta, guardado para comparação com o resultado obtido com ela.
- Escolha confessada: A escolha mais média do modelo, escrita por ele mesmo antes de o resultado ser gerado.
- Semente: Ponto de partida sorteado a partir do pedido, quando o pedido vem raso, usado para quebrar a repetição da primeira resposta.
- Eixo: Um campo do pedido que você pode fixar, como o assunto, enquanto o resto continua variando.
- Movimento: A decisão principal por trás de uma resposta fora do padrão, registrada em log curto para não se repetir por inércia.
- Método manual: Tipo de aparência de pôster ligado a processo físico, como impressão, pintura, carimbo e tinta, que aceita a quebra de traço.
- Ambiente virtual: Pasta isolada com as bibliotecas Python de um projeto, criada pelo uv e ativada antes de rodar os scripts.
- Conversor de SVG: Biblioteca que transforma o SVG em imagem renderizada, usada pela checagem e dependente da biblioteca de sistema cairo.
- Cache quente: Situação em que os pacotes já foram baixados antes, condição em que a medição de velocidade do uv divulgada pelo projeto foi feita.
- Opt-in: Modo em que a ferramenta só age quando chamada pelo nome, em vez de carregar automaticamente.
- Lockfile: Arquivo que congela versões de dependências de projeto, recurso que o uv oferece para gestão de projetos.

Fonte: <https://github.com/mankidev/antialgorithm>

## Plano de 7 dias

A sequência abaixo reparte os passos já descritos, um dia por bloco, para o ciclo virar hábito em vez de experiência isolada.

- Dia 1: Instale a skill pelo terminal e confirme que a pasta antialgorithm apareceu na pasta de skills do agente. Se você usa Claude Code, instale como plugin e confira a lista de plugins.
- Dia 2: Rode o prompt do pôster seis vezes sem a skill, guarde os seis SVG na mesma pasta e não descarte nenhum.
- Dia 3: Repita o mesmo prompt com a skill carregada e leia a escolha média nomeada e o motivo do afastamento. Escreva onde você discorda do motivo dado.
- Dia 4: Troque a linha description no topo do SKILL.md pela versão opt-in, faça um pedido sem citar a skill e depois um citando-a, para ver a diferença de comportamento.
- Dia 5: Girar sementes num pedido raso e repetir a rodada travando um eixo, comparando as duas séries sem perder a referência do pedido original.
- Dia 6: Registre o movimento principal das respostas fora do padrão e aplique a quebra de traço apenas num pôster de método manual, deixando os de tela, câmera e render intactos.
- Dia 7: Instale as dependências com uv, libere a biblioteca cairo, rode a checagem no arquivo final em tamanho de pôster e de ícone e monte a comparação lado a lado das duas fileiras.

Fonte: <https://github.com/mankidev/antialgorithm>

## Para onde ir depois

O próximo passo é levar o ciclo para o que está atrasado na sua fila, não para um projeto de teste: escolha um trabalho real, peça a escolha média, peça o afastamento com motivo e compare as duas peças lado a lado. Uma rodada de pergunta a mais é o que separa o trabalho que você aprova do trabalho que as pessoas lembram, e o mesmo movimento que funciona num pôster funciona em título, nome e interface.

Depois de fechar o ciclo uma vez, o ganho vem de controlar os ajustes: girar semente quando o pedido é raso, travar eixo quando o cliente tem assunto fixo e checar no tamanho real de exibição. Os links abaixo são onde estão o comportamento completo dos scripts, as rotas de instalação do uv e a documentação da biblioteca que faz a renderização.

- Repositório da skill, com o comparativo, os quatro scripts e as rotas de instalação: https://github.com/mankidev/antialgorithm
- Versão em português do README do projeto, no caminho docs/README_PT.md do mesmo repositório.
- Ferramenta que escreve a skill no diretório do agente: https://github.com/vercel-labs/skills
- Documentação do uv, com projetos, scripts, ferramentas e versões de Python: https://docs.astral.sh/uv
- Repositório e política de versões do uv: Https://github.com/astral-sh/uv
- Metodologia dos números de velocidade do uv: https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md
- Pacote que a checagem pode usar para converter SVG: https://github.com/Kozea/CairoSVG
- Para praticar: Pegue um pedido que está parado na sua fila, rode os seis sem a skill, depois um com a skill e salve as duas fileiras com a saída da checagem.

Fonte: <https://github.com/mankidev/antialgorithm>

## Além do vídeo

- As duas rotas que não caberiam na sequência de instalação de um tutorial de dez minutos: instalar o uv pelo PyPI, com pip ou pipx, e atualizar o uv pelo próprio, quando ele foi instalado pelo instalador independente.
- O uv suporta workspaces no estilo Cargo, arquivo de travamento universal, metadados de dependência escritos dentro do arquivo do script e uma interface compatível com pip para migrar fluxos existentes sem mudá-los.
- O uv instala e gerencia versões de Python, fixa a versão do projeto, executa ferramentas publicadas como pacotes Python e roda scripts em ambiente isolado; o exemplo do README instala três versões de Python em 972 ms.
- Nos exemplos de tempo publicados pelo uv, resolver 43 pacotes levou 11 ms e instalá-los, 208 ms; a comparação de velocidade divulgada é de 10 a 100 vezes em relação ao pip.
- O resolvedor de dependências do uv usa PubGrub, a implementação de Git do projeto é baseada no Cargo e parte das otimizações foi inspirada em pnpm, Orogene, Bun e Posy.
- O README do antialgorithm está traduzido para turco, chinês simplificado, japonês, coreano, espanhol, português, alemão, francês e russo.
- O repositório do antialgorithm tem 94 commits no histórico da página e arquivo de contribuição próprio, além de badge de versão mais recente.
- Os três tipos de semente descritos pelo projeto se diferenciam pelo que cada um sorteia, e sementes de texto e de ideia também recebem cenário, região e objeto, detalhe que não aparece na demonstração de um único pôster.
- A checagem usa numpy e Pillow além do conversor de SVG, e a rota do conversor pode ser o rsvg-convert em lugar do pacote cairosvg, o que dispensa a dependência de cairo no sistema.
- A interface do uv com pip é apresentada como substituição direta dos comandos comuns de pip, pip-tools e virtualenv, o que permite adotá-lo dentro de um fluxo já existente.
