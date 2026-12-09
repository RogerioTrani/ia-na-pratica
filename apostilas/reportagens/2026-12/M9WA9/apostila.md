# Atravesse a casa 3D cômodo por cômodo a partir de uma foto

_2026-12-09 · reportagem_

Esta apostila explica como um pedido ao Claude pode gerar um passeio em 3D pela casa a partir da foto de uma planta baixa. Você vai entender as quatro etapas do processo: a montagem da casa no Blender, o trajeto da câmera, as imagens de referência do Higgsfield e a geração do vídeo pelo Seedance 2.5. Também vai conhecer o MCP for Blender, plugin gratuito que liga o Claude ao Blender, e a alternativa blender-mcp, de carlosh7. Ao final, você saberá o que cada peça faz, o que conferir antes de confiar no resultado e por onde começar a testar.

## O contexto

![Quatro etapas encadeadas, do Blender ao vídeo final do Seedance 2.5.](figuras/01-o-contexto.png)

_Quatro etapas encadeadas, do Blender ao vídeo final do Seedance 2.5._

Um tour por dentro de uma casa em 3D costuma ser feito por estúdios de arquitetura, com equipe e tempo de produção. O caminho mostrado aqui é outro: parte de uma foto da planta baixa e chega a um passeio em vídeo, usando um pedido em texto como ponto de partida.

O processo tem quatro etapas encadeadas. O Claude controla o Blender, programa gratuito de modelagem 3D, e monta a casa. Uma linha desenhada sobre a planta define o trajeto da câmera. O Higgsfield gera uma imagem realista de cada cômodo. O Seedance 2.5, modelo de vídeo, recebe tudo e grava o passeio. Cada etapa depende da anterior, então entender a ordem é mais útil do que decorar os nomes.

Fonte: <https://github.com/ahujasid/mcp-for-blender/blob/main/addon.py>

## Por que isso importa: o protocolo MCP

A peça que faz o Claude mexer no Blender se apoia em um protocolo chamado MCP, sigla de Model Context Protocol. Um protocolo é um conjunto de regras combinadas para que um modelo de linguagem converse com ferramentas externas de forma padronizada. Pense numa tomada padrão: qualquer aparelho com o plugue certo encaixa na mesma parede, sem fio feito sob medida para cada um.

Sem um padrão, cada programa precisaria de uma integração própria com cada modelo. Com o MCP, uma ferramenta como o Blender pode ser exposta a qualquer cliente que fale o protocolo. Para o leitor, a consequência prática é que o modelo e a ferramenta podem mudar sem que o outro precise mudar junto.

## Etapa 1: o Claude monta a casa no Blender

A foto da planta entra no Claude com um pedido direto: usar o Blender. A partir dela, o Claude levanta a casa inteira, com paredes, móveis, pintura e a luz de cada ambiente. Não há modelagem manual: a imagem é o ponto de partida.

Essa casa 3D é a base de tudo o que vem depois. A geometria, isto é, a forma e a posição de paredes e objetos, fica registrada no Blender. Por isso a etapa seguinte, o caminho da câmera, funciona sobre um modelo que já existe e não sobre uma imagem solta.

## Etapa 2: uma linha define o caminho da câmera

Com a casa pronta, você desenha um traço por cima da planta. Esse traço é o trajeto da câmera, e o passeio percorre os cômodos na ordem que você escolheu.

Isso dispensa a animação quadro a quadro. Em animação tradicional, o movimento de câmera é construído posição por posição, com quadros-chave definidos à mão. Aqui, o traço sobre a planta cumpre esse papel de direção. Ainda assim, a casa 3D sozinha não parece uma filmagem real, porque é uma construção de computador. É isso que as próximas etapas resolvem.

## Etapa 3: imagens de referência do Higgsfield

Antes de gerar o vídeo, o Claude pede ao Higgsfield uma imagem realista de cada ambiente. Cada cômodo ganha, assim, uma referência visual de como deve ficar.

A referência serve para a IA de vídeo saber o visual de cada ambiente, em vez de inventá-lo. Pense no Blender como a planta estrutural, que diz onde estão as paredes, e na imagem realista como a referência de decoração, que diz como o espaço se parece. O Blender dá a forma e a imagem dá o acabamento.

## Etapa 4: o Seedance 2.5 grava o passeio

Por último, o Seedance 2.5, modelo de vídeo, recebe o conjunto. Ele segue o trajeto riscado sobre a planta e mantém a mesma luz e os mesmos materiais em todos os cômodos.

Esse é o ponto em que a coerência importa. Se a luz mudasse de um cômodo para outro, o passeio perderia credibilidade, mesmo que cada cena isolada estivesse bonita. Por isso o preparo das etapas anteriores, com geometria e referências, sustenta o resultado final.

## A peça que liga o Claude ao Blender: MCP for Blender

O MCP for Blender é um plugin gratuito e de código aberto que deixa uma IA controlar o Blender por texto. Ele é o elo entre o Claude e o programa de 3D nas etapas descritas acima. O repositório no GitHub, da conta ahujasid, o apresenta como plugin da comunidade para controlar o Blender com o modelo de linguagem que você escolher.

Um ponto evita confusão: o projeto não é afiliado à Blender Foundation. É um projeto independente que se conecta ao programa. Ao escolher essa ferramenta, trate-a como um plugin de terceiros, não como produto oficial do Blender.

Fonte: <https://github.com/ahujasid/mcp-for-blender/blob/main/addon.py>

## Alternativa: blender-mcp, de carlosh7

O blender-mcp, de carlosh7, é outro servidor MCP para o Blender. Segundo a descrição do repositório, ele reúne 223 ferramentas para agentes como Claude Code, Cursor, opencode e Antigravity. Com elas, o agente pode modelar, texturizar, iluminar, animar e renderizar cenas por linguagem natural. O repositório informa suporte a Windows, macOS e Linux.

Um servidor MCP é o lado que expõe as ferramentas do Blender ao modelo. Na prática, a diferença entre as duas opções está no conjunto de recursos e nos clientes que cada uma atende. O README do mesmo repositório apresenta o projeto com o nome blender-mcp-ultra. Se o plugin principal não atender ao seu caso, essa é a opção a comparar.

Fonte: <https://github.com/carlosh7/blender-mcp>

## Os números

![Ferramentas do blender-mcp: 223 na descrição do repositório e 248 no README.](figuras/09-os-numeros.png)

_Ferramentas do blender-mcp: 223 na descrição do repositório e 248 no README._

- 223 ferramentas: número informado na descrição do repositório carlosh7/blender-mcp. Cada ferramenta é uma ação que o agente executa no Blender, como criar um objeto ou montar uma luz. Os nomes listados no README seguem um padrão por categoria, como object.create e light.three_point.
- 248 ferramentas: número informado no README do mesmo repositório. Ele soma 7 ferramentas base e 241 do registro, incluindo orientação de fluxo de trabalho embutida. Um número maior não significa, sozinho, um resultado melhor: o que importa é se as ferramentas cobrem o que você precisa.
- Blender 4.2 ou superior: versão mínima indicada no README da alternativa para o funcionamento. O README também cita Blender 5.x como compatível.
- Python 3.10 ou superior: versão indicada para o gateway da alternativa, segundo o mesmo README.

Fonte: <https://github.com/carlosh7/blender-mcp>

## Como funciona na prática

![A câmera percorre o trajeto riscado: sala, cozinha, corredor e quarto.](figuras/10-como-funciona-na-pratica.png)

_A câmera percorre o trajeto riscado: sala, cozinha, corredor e quarto._

Exemplo: você tem a planta de um apartamento com sala, cozinha, um quarto e um banheiro. Você envia a foto ao Claude e pede que ele use o Blender. A casa 3D aparece com móveis e luz em cada ambiente.

Depois, você risca o trajeto: entra pela sala, passa pela cozinha, segue pelo corredor e termina no quarto. A câmera percorre esse caminho. Imagine que você quer ver só a cozinha: o trajeto muda, e o resto da casa fica fora do passeio.

Repare no papel de cada etapa: o Blender dá a forma, a imagem do Higgsfield dá o acabamento de cada cômodo e o Seedance 2.5 grava o movimento sobre essa base.

## O que conferir antes de confiar

- Fato: o MCP for Blender é um plugin da comunidade e não é afiliado à Blender Foundation. Trate-o como ferramenta de terceiros ao decidir o que usar.
- Fato: o Blender e o MCP for Blender são apresentados como gratuitos. A licença de cada componente deve ser lida antes do uso comercial.
- Hipótese: o resultado descrito como ultrarrealista é uma avaliação visual, não uma medida. Compare o passeio com a planta e com as imagens de referência antes de usá-lo em apresentação ou venda.
- Versão: o repositório da alternativa informa 223 ferramentas na descrição e 248 no README. Confira a versão que você vai instalar antes de planejar o uso.
- Requisitos: a alternativa exige Blender 4.2 ou superior e Python 3.10 ou superior, segundo o README.
- Segurança: a alternativa executa código Python do Blender a pedido do agente. O README descreve uma lista de bloqueio por análise de código, token de autenticação, limite de 30 requisições por minuto e conexão apenas local. Mesmo assim, rode somente agentes em que você confia.
- Revisão humana: qualquer passeio gerado deve ser visto por uma pessoa antes de virar material público, porque a IA pode errar detalhes de móveis, portas e iluminação.

Fonte: <https://github.com/carlosh7/blender-mcp>

## O que você pode fazer

1. Abra o repositório mcp-for-blender no GitHub, na conta ahujasid, e leia a descrição. Resultado esperado: você confirma que se trata de um plugin da comunidade para controlar o Blender com o modelo de linguagem de sua escolha.
2. Abra o arquivo addon.py desse repositório. Resultado esperado: você vê o código que o plugin executa dentro do Blender.
3. Abra o repositório blender-mcp, de carlosh7, e compare a lista de clientes suportados com os que você usa. Resultado esperado: você decide qual servidor MCP se encaixa no seu ambiente.
4. Instale o Blender pelo site oficial, https://www.blender.org. Resultado esperado: o programa abre e você cria uma cena vazia com a câmera e a luz padrão.
5. Envie a foto de uma planta simples ao Claude com o pedido de usar o Blender. Resultado esperado: uma casa 3D aparece no Blender, com paredes, móveis e luz em cada ambiente.

## Glossário

- MCP (Model Context Protocol): protocolo que padroniza a conexão entre modelos de linguagem e ferramentas externas.
- Servidor MCP: programa que expõe as ferramentas de um aplicativo para um modelo de IA.
- Plugin ou addon: extensão que se instala dentro de um programa para acrescentar recursos.
- Blender: programa gratuito de modelagem, animação e renderização 3D.
- Modelo de linguagem (LLM): IA treinada com texto, como o Claude, que entende e gera texto.
- Modelo de vídeo: IA que gera sequências de imagens em movimento a partir de instruções e referências.
- Código aberto: software cujo código pode ser lido e, conforme a licença, modificado.
- Imagem de referência: imagem que a IA usa como guia de aparência, em vez de inventar o visual.
- Trajeto de câmera: caminho que a câmera percorre dentro da cena.
- Renderizar: gerar a imagem final a partir da cena 3D.

## Para onde ir depois

- Leia a descrição e o código do MCP for Blender no repositório ahujasid/mcp-for-blender.
- Compare o blender-mcp, de carlosh7, com o MCP for Blender, observando o número de ferramentas, os clientes suportados e os requisitos.
- Pratique com uma cena simples no Blender antes de tentar uma casa inteira: uma sala com uma mesa e uma luz.
- Pratique a leitura do trajeto de câmera: desenhe um caminho curto sobre uma planta e descreva a ordem dos cômodos que a câmera visita.

## Além do vídeo

- A alternativa informa 479 testes aprovados, com ruff, bandit e pip-audit limpos, e roda a suíte completa no GitHub Actions em Linux, Windows e macOS.
- A alternativa lista como clientes compatíveis também Claude Desktop, Windsurf, VS Code, LM Studio e Ollama.
- A alternativa suporta provedores de modelo como OpenAI, Anthropic, Google, DeepSeek e Ollama em execução local.
- A alternativa oferece integrações com bibliotecas de ativos como PolyHaven, Sketchfab, AmbientCG e Hyper3D.
- A alternativa tem uma API REST local e um modo SSE para clientes remotos, com opção de execução em Docker.
