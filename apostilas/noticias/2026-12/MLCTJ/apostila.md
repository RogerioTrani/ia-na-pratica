# Sua tabela vira o catálogo inteiro no raea

_2026-12-31 · noticia_

O Render Anything Engine, chamado raea, produz vídeos, anúncios, gráficos de movimento e jogos na placa de vídeo do seu computador, sob orientação de um agente de IA. Ao terminar a leitura, você vai entender como uma cena escrita em código gera diferentes versões e formatos, como instalar o programa nos sistemas compatíveis e como ligá-lo ao Claude Code ou ao Codex por MCP. Também vai conseguir avaliar os ganhos de velocidade anunciados, o custo do ray tracing, a incompatibilidade da versão 0.3 com projetos antigos e os limites da licença. O trabalho segue na sua máquina, sem conta e sem cobrança, enquanto a aprovação, o compartilhamento e o envio permanecem com uma pessoa.

## O fato

O Render Anything Engine, ou raea, é um programa gratuito e aberto no GitHub que produz vídeos, anúncios, motion graphics e jogos no próprio computador. Seu repositório oficial está em github.com/shinyobjectz/raea, e o site renderanything.ai reúne instalação, guia, benchmark e releases. O projeto oferece suporte a macOS, Linux e Windows.

A edição acontece por instruções dadas a um agente de IA. Você descreve o que quer mudar e o agente altera o código da cena; o nome raea identifica tanto o motor quanto seu comando. A execução usa a placa de vídeo local e não exige conta. O código-fonte mostra um trabalho ativo, com 2.554 commits no branch main, 8,6 mil estrelas, 21 pessoas observando o repositório e 632 forks.

Fonte: <https://github.com/shinyobjectz/raea>

## Por que isso importa

Campanhas e catálogos repetem estrutura. Um anúncio pode manter as mesmas imagens e o mesmo texto-base enquanto muda a abertura, a oferta, a duração ou o tamanho. Um catálogo pode repetir o mesmo layout e variar nome, preço e dimensões. Quando cada peça precisa ser montada separadamente, qualquer correção obriga a revisar várias saídas.

O raea trata o anúncio ou filme como código. Uma cena reúne texto, imagens ou vídeo, som e objetos 3D num arquivo escrito em TypeScript, usando Solid e Three.js. A mesma cena pode alimentar diferentes versões e destinos, então uma alteração estrutural alcança as variantes que compartilham aquela parte. Isso também permite chamar o motor de dentro de outro produto por meio de raea render.

Há um limite prático nessa forma de trabalhar. Quem usa o programa precisa aceitar que a cena viva em código e que o agente seja responsável por grande parte das edições. A aprovação continua humana, o que importa especialmente quando preço, oferta, legenda ou peça publicitária podem sair com conteúdo errado.

Fonte: <https://github.com/shinyobjectz/raea>

## Uma cena escrita em código

No modelo do raea, um filme não começa como uma timeline pronta. Ele começa como código que descreve elementos, câmera, luzes, materiais e movimento. O exemplo oficial de Oranges usa useFrame para ler o frame atual e a função up = spring(frame()/30) para coordenar os movimentos da cena: a escala do objeto 3D e a opacidade do texto. Como os dois derivam do mesmo valor, permanecem sincronizados.

O arquivo de exemplo também mostra como um único código reúne geometria 3D e elementos visuais comuns à web. A esfera usa escala produzida por spring a partir do frame atual, enquanto um texto se torna visível acompanhando a mesma função. A exportação de exemplo define largura 1080, altura 1080, 30 quadros por segundo e 90 frames. Esses valores pertencem ao exemplo e não representam uma configuração obrigatória para qualquer projeto.

Para estudar a estrutura, o exemplo completo do avião está no arquivo flight.tsx do repositório. Ele desenha os elementos da cena, da cabeça do gato às nuvens. O projeto também apresenta um filme de 180 frames produzido em 0,8 segundo a partir de um único arquivo de código; esse resultado deve ser entendido como o caso exibido pela própria documentação, sem equivaler a toda cena com efeitos e resolução diferentes.

Fonte: <https://github.com/shinyobjectz/raea>

## Os três destinos e as variantes de uma cena

O comando raea render gera um arquivo de vídeo. Já raea page abre a cena no navegador e acompanha as mudanças a cada salvamento, o que serve para conferir e editar sem exportar o filme inteiro. Acrescentando site ao comando, ele constrói uma página que executa a cena diretamente no navegador. Com raea play, um arquivo de jogo abre numa janela. Para o projeto, um jogo é a mesma cena, só que sem duração fixa.

Uma versão é uma variante da peça, como outra abertura, oferta, duração ou tamanho. O comando com --all renderiza todas as versões e tamanhos definidos no projeto. Assim, uma cena pode originar formatos verticais e quadrados sem ser reconstruída manualmente para cada saída.

O exemplo oficial pede um corte de 15 segundos com legendas e três aberturas, em formatos 9:16 e 1:1. Ele mostra bem o fluxo: você descreve em linguagem comum o recorte e as variantes, e o agente transforma esse pedido em alterações na cena.

```
raea render scene.tsx ad.mp4
raea render scene.tsx ad.mp4 --all
raea page scene.tsx
raea page scene.tsx site
raea play game.tsx
```

Fonte: <https://github.com/shinyobjectz/raea>

## Revisar por versões, palavras e comentários

O comando raea serve abre o trabalho no navegador. Nesse ambiente, as variantes ficam reunidas para comparação. O próprio exemplo visual do projeto mostra 24 versões de um anúncio de uma bebida fictícia numa grade: quatro aberturas, duas durações e três formatos, com comentário ao lado de uma das peças.

A edição por palavras muda a unidade de trabalho. Em vez de o agente escolher apenas timecodes, o raea identifica quem fala o quê, e o agente seleciona falas. Quando o corte muda, as legendas acompanham a mudança. Isso reduz o descompasso entre uma nova ordem de falas e o texto exibido na tela.

Para comentar, você pausa, aponta para um ponto da imagem e escreve a observação. O agente responde com a descrição do que estava ali e do que passou a estar. O recurso See what works serve para encontrar elementos comuns aos melhores posts do seu campo e levá-los ao próximo brief. Essa análise ajuda a formular uma diretriz de produção; ela não garante o desempenho de uma peça depois de publicada.

```
raea serve
```

Fonte: <https://github.com/shinyobjectz/raea>

## Como a velocidade nasce do reaproveitamento

O benchmark de campanha compara a produção de 12 anúncios. Na imagem de resultados do projeto, o Render Anything leva 36,5 segundos, o Remotion leva 12 minutos e 8 segundos, e o HyperFrames leva 14 minutos e 22 segundos. Para mudar o preço nos 12 anúncios, os valores apresentados são 7,9 segundos, 12 minutos e 9 segundos, e 13 minutos e 33 segundos, na mesma ordem.

A explicação dada pelo raea é o reaproveitamento de partes. Uma campanha pode usar a mesma filmagem com outra abertura ou preço. O motor desenha cada parte uma vez e a emprega em todos os anúncios que a contêm, por isso produziu 2.062 das 12.084 imagens da campanha. As outras partes são reutilizadas, e a documentação diz que isso acontece sem configuração.

Cada ferramenta executou seu próprio comando de render num Mac M5 Pro. Essa condição delimita o teste: os tempos medem aquelas ferramentas, naqueles comandos e naquela máquina. O próprio projeto reconhece que um script feito sob medida para uma campanha permitiria às demais ferramentas compartilhar partes também. O benchmark oficial explica o método e informa situações em que a abordagem não ajuda, por isso o resultado não deve ser lido como uma regra geral para qualquer filme.

Fonte: <https://renderanything.ai/4k-render-benchmark>

## Catálogo, cardápio ou lista de imóveis

Para uso comercial, o recurso mais útil é a ligação entre a cena e uma tabela. O arquivo pode ler textos, preços e tamanhos dessa tabela. A parte visual fica definida uma vez e os dados variáveis entram como linhas de informação.

Exemplo: Uma loja tem uma lista de produtos com nome, preço e tamanho. Você organiza esses campos numa tabela e pede ao agente uma cena que leia esses campos. Depois de conferir a primeira peça, uma correção no layout pode alcançar as demais versões, enquanto cada produto continua tendo seus próprios dados. Ao incluir outro item, a estrutura de dados prevista na cena recebe mais uma linha.

Esse mesmo mecanismo permite incorporar o raea a um produto próprio. Nesse caso, sua aplicação chama raea render e mantém o controle sobre a tela em que o usuário revisa o resultado. A documentação estabelece que aprovar, compartilhar e enviar ficam com uma pessoa, mesmo quando a produção é chamada de outro software.

```
raea render
```

Fonte: <https://github.com/shinyobjectz/raea>

## Ray tracing para sombras e reflexos

O raea oferece ray tracing, técnica que acompanha a trajetória da luz e o modo como ela interage com as superfícies. Em vez de apenas desenhar os objetos, ela pode produzir sombras suaves, reflexos e luz que se espalha de um elemento para outro. O exemplo do avião parado mantém câmera, luzes e materiais no lugar; na segunda versão, a variável rays recebe true.

O exemplo dos comandos abaixo gera uma imagem comuns num arquivo chamado standard.png e outra com ray tracing em traced.png. Ambas são capturas no instante 0:00 e usam parked=yes. É uma comparação controlada útil para enxergar o efeito sem mudar enquadramento ou posição da câmera.

O ray tracer foi escrito uma vez em Slang. Ele aproveita hardware de ray tracing quando disponível, usando Metal no Mac e Vulkan no Windows e Linux; fora disso, usa WebGPU. Depois, uma rede do Open Image Denoise da Intel, incluída no raea e executável nesses ambientes, limpa cada frame. Esse tratamento ajuda a formação da imagem, mas não elimina o custo adicional de calcular os raios.

```
raea render flight.tsx standard.png --at 0:00 --in parked=yes
raea render flight.tsx traced.png   --at 0:00 --in parked=yes,rays=on
```

Fonte: <https://github.com/shinyobjectz/raea>

## Os números

![Tamanho do download do Mac na versão 0.3 contra o da versão anterior.](figuras/09-os-numeros.png)

_Tamanho do download do Mac na versão 0.3 contra o da versão anterior._

- 55 MB contra 328 MB: é o tamanho informado para o download do Mac na versão 0.3 comparado ao anterior. O valor descreve o pacote de instalação, não o espaço total ocupado por projetos e dependências.
- 2,1 segundos contra 5,3 segundos: é o tempo informado para produzir o mesmo anúncio de 10 segundos na 0.3 e na versão anterior. O ganho se refere àquele anúncio e não garante a mesma proporção para cenas com ray tracing, vídeo de origem ou efeitos diferentes.
- 2.062 de 12.084 frames: é o total efetivamente desenhado pelo raea no teste de campanha. Os demais quadros foram cobertos pelo reaproveitamento, e o número não significa que todas as cenas produzirão apenas uma fração semelhante dos quadros.
- 180 frames em 0,8 segundo: é a demonstração no topo do repositório, produzida a partir de um único arquivo de código. Serve como exemplo do projeto, não como tempo universal de exportação.
- A 1080p, o tempo por frame passa de 0,01 segundo no desenho normal para cerca de 0,2 segundo no M5 Pro com ray tracing, 0,5 segundo no mesmo M5 Pro usando WebGPU e vários segundos num chip Intel de servidor. O custo depende da implementação e do hardware, e por isso a documentação recomenda testar um frame antes de um filme inteiro.
- 2.554 commits, 8,6 mil estrelas, 21 watchers e 632 forks são indicadores do estado e da recepção do repositório no momento da coleta. Eles não medem desempenho, estabilidade nem adequação ao seu fluxo de trabalho.

Fonte: <https://github.com/shinyobjectz/raea>

## O que muda para você

Exemplo: Você cuida de peças para uma imobiliária. Em vez de abrir um projeto separado para cada imóvel, escolhe os campos repetidos, como nome, preço e tamanho, e monta a tabela. Pede ao agente uma cena no raea que leia esses dados e produza uma abertura e mais de um tamanho.

Durante a conferência, usa raea page com o arquivo da cena para acompanhar cada salvamento no navegador. Se quiser comparar variantes numa mesma página, abre o trabalho com raea serve. Depois de aprovadas as peças, exporta o vídeo com raea render. A aprovação e o envio continuam sob sua responsabilidade.

Na máquina certa, a exportação pode manter todo o caminho de vídeo na placa de vídeo. No Mac e no Linux com placa gráfica Intel, o vídeo permanece no chip da filmagem ao arquivo final. Nos demais sistemas, passa pelo FFmpeg e leva mais tempo. Antes de estimar prazos de produção, faça uma exportação de teste no computador que realmente será usado.

Fonte: <https://github.com/shinyobjectz/raea>

## Instalação nos sistemas suportados

1. No Mac com Apple silicon ou no Linux x86_64, execute no terminal a primeira linha do bloco abaixo. O resultado esperado é a instalação do raea 0.3 sem etapa de criação de conta.
2. No Windows 10 ou 11, abra o PowerShell e execute a segunda linha. Use o terminal indicado para o seu sistema, pois os dois comandos têm formatos diferentes.
3. No Linux, instale também as dependências indicadas na terceira linha para que o programa use o FFmpeg do sistema e suas bibliotecas de som. O resultado esperado é ter disponíveis o FFmpeg e os componentes de áudio exigidos.
4. Depois da instalação, teste um dos exemplos ou peça a um agente compatível para produzir uma peça simples. Confira o resultado gerado antes de iniciar uma campanha inteira.

```
curl -fsSL https://raea.io/install | sh
irm https://raea.io/install.ps1 | iex
sudo apt install ffmpeg libasound2t64 libpipewire-0.3-0
```

Fonte: <https://github.com/shinyobjectz/raea>

## Ligar o raea ao agente de IA

O raea vem com uma skill, um manual que ensina Claude Code, Codex e outros agentes capazes de executar comandos a usar o programa. Você pode pedir a edição em linguagem natural depois que esse manual estiver disponível para o agente.

Para agentes que usam MCP, a integração acontece por um conector que deixa a IA chamar ferramentas. Execute apenas a linha correspondente à ferramenta instalada na sua máquina.

1. Para o Claude Code, execute a primeira linha no terminal e depois faça um pedido pequeno de teste para confirmar que o agente consegue usar a integração.
2. Para o Codex, execute a segunda linha e faça um pedido de teste, como criar uma cena simples e abri-la no navegador.

```
claude mcp add raea -- raea mcp
codex mcp add raea -- raea mcp
```

Fonte: <https://github.com/shinyobjectz/raea>

## O que fazer hoje

1. Escolha uma série de peças que repete estrutura no seu trabalho, como catálogo, cardápio ou lista de imóveis, e reúna nome, preço e tamanho numa tabela. O resultado esperado é ter os dados separados da estrutura visual.
2. Instale o raea com a linha adequada ao seu sistema operacional e, no Linux, instale também o pacote de dependências de som. Confirme que os comandos do raea estão disponíveis antes de pedir uma produção longa.
3. Peça ao agente para criar uma cena a partir da tabela, mantendo nome, preço e tamanho ligados aos campos correspondentes. O resultado esperado é uma cena que gere variantes sem alterar manualmente cada item.
4. Abra a cena no navegador com raea page e revise preços, textos, proporção e cortes salvando o arquivo após cada ajuste.
5. Teste primeiro um único frame com ray tracing se quiser usar esse recurso. Só depois renderize um filme completo, considerando o aumento de tempo por frame.
6. Aprove você mesmo as peças e faça o compartilhamento e o envio. O próximo item do seu catálogo deve entrar pelos dados da tabela, mantendo a cena original como referência.

```
raea render flight.tsx cruise.mp4 --in rays=on,roll=off
```

Fonte: <https://renderanything.ai>

## O que conferir antes de adotar

- A versão 0.3 foi reescrita desde o início e não executa projetos criados na 0.2 ou em versões anteriores, que foram escritos em React. O instalador coloca a 0.3 no lugar da antiga e preserva os projetos, mas preservar os arquivos não os torna compatíveis com o novo motor.
- Para voltar à 0.2.0, use o comando abaixo. O código dessa geração também está no branch raea-0.2 do repositório.
- Ficaram somente na 0.2 o aplicativo de desktop, mover partes de uma cena 3D manualmente, a timeline de arrastar e soltar, os plugins Bevy e Blender, os exports de playable ad e a busca por imagem nas próprias pastas e no Apple Photos. Se o seu fluxo depende de qualquer desses recursos, confira o branch antigo antes de substituir a instalação.
- Fora do Mac e do Linux com gráficos Intel, a exportação passa pelo FFmpeg, que o projeto descreve como mais lento. Faça sua estimativa de tempo com uma peça real do seu fluxo.
- Não generalize o benchmark de 12 anúncios para cenas diferentes. O teste favorece campanhas com partes repetidas, e scripts específicos podem levar outras ferramentas a compartilhar partes também.
- A licença é FSL-1.1-ALv2. Ela permite usar o programa para qualquer fim, exceto criar um produto concorrente, e determina que cada versão se torne Apache 2.0 depois de dois anos. Equipes que desejam produzir, comparar e aprovar juntas na nuvem podem pedir acesso pelo site do projeto.
- Para modificar o código-fonte, o repositório declara necessidade de Bun e FFmpeg. Os comandos de verificação abaixo conferem formato, tipos e todos os testes; bun sdk/cli.mjs help mostra a ajuda do comando raea.

```
curl -fsSL https://raea.io/install | RAEA_VERSION=0.2.0 sh
bun install
bun run check
bun sdk/cli.mjs help
```

Fonte: <https://github.com/shinyobjectz/raea>

## Glossário

- Cena: Arquivo ou estrutura que reúne texto, imagens ou vídeo, som, objetos 3D, câmera e animações para gerar uma peça.
- Raea: nome do Render Anything Engine e também do seu comando de terminal.
- Agente de IA: Programa de IA que pode seguir instruções e executar ações, como editar código e rodar comandos no computador.
- Skill: Manual incluído com o raea para ensinar um agente a operar o programa.
- MCP: Conector que permite a um agente chamar ferramentas externas, como o raea.
- TypeScript: Linguagem de programação usada nos arquivos de cena do raea.
- Solid e Three.js: Bibliotecas usadas para construir os elementos visuais e 3D das cenas.
- Timecode: Referência numérica de posição no tempo de um vídeo, diferente da seleção por palavras faladas.
- Frame: Uma imagem individual de um vídeo.
- GPU ou placa de vídeo: chip que desenha os gráficos e executa a renderização na máquina local.
- Ray tracing: Técnica que calcula o comportamento da luz para produzir efeitos como reflexos e sombras suaves, com maior custo de processamento.
- WebGPU: Interface de programação que permite aproveitar recursos gráficos da máquina em diferentes ambientes.
- FFmpeg: Programa usado no Linux e no tratamento de vídeo e áudio em parte do fluxo de exportação.
- FSL-1.1-ALv2: Licença do raea que exclui produtos concorrentes e prevê conversão para Apache 2.0 após dois anos.

Fonte: <https://github.com/shinyobjectz/raea>

## Para onde ir depois

![Sequência sugerida para testar a cena flight.tsx e conferir a edição.](figuras/16-para-onde-ir-depois.png)

_Sequência sugerida para testar a cena flight.tsx e conferir a edição._

O caminho mais direto é reproduzir o exemplo flight.tsx na sua máquina e alterar um parâmetro por vez. O repositório sugere renderizar primeiro a versão original e depois uma segunda tomada com rays=on e roll=off, o que mantém a piscada e elimina o giro. Assim você verifica o efeito de uma entrada chamada --in sem mudar o restante da cena.

Depois disso, abra a mesma cena com raea page e troque a cor vermelha da pintura por #6236ff. Salve o arquivo e confira se a alteração aparece no navegador. Esse teste pequeno ensina o ciclo completo de edição: mudar o código, salvar e observar o resultado antes de exportar.

Para um primeiro projeto próprio, use uma tabela pequena e revisada por você. Separe uma semana de exploração sem cronograma de publicação, meça os tempos na sua máquina e registre quais partes realmente se repetem. O site renderanything.ai tem o guia e a página de benchmark, enquanto a seção Releases do GitHub reúne as versões publicadas.

```
raea render flight.tsx flight.mp4 --in rays=on
raea render flight.tsx cruise.mp4 --in rays=on,roll=off
```

Fonte: <https://renderanything.ai>

## Além do vídeo

- O filme de demonstração do topo do repositório tem 180 frames e foi produzido em 0,8 segundo a partir de um único arquivo de código.
- O repositório registra 2.554 commits no branch main, além de 8,6 mil estrelas, 21 watchers e 632 forks.
- O comando raea serve abre o trabalho no navegador e reúne variantes para comparação, incluindo a exibição de exemplos como 24 versões de um anúncio.
- A edição por palavras permite ao agente escolher falas em vez de timecodes, com legendas acompanhando mudanças no corte.
- O recurso de comentário permite pausar, apontar e escrever sobre a imagem, e o agente responde descrevendo o que estava ali e o que passou a estar.
- O exemplo oficial de pedido ao agente sugere cortar clips em um anúncio de 15 segundos com legendas, testar três aberturas e produzir nos formatos 9:16 e 1:1.
- No teste de campanha exibido pelo projeto, os 12 anúncios levam 36,5 segundos no Render Anything, 12 minutos e 8 segundos no Remotion e 14 minutos e 22 segundos no HyperFrames.
- Na mudança de preço desses 12 anúncios, os tempos apresentados são 7,9 segundos, 12 minutos e 9 segundos, e 13 minutos e 33 segundos, respectivamente.
- O ray tracer é escrito em Slang, usa Metal no Mac e Vulkan no Windows e Linux quando há suporte de hardware, e recorre a WebGPU nos demais casos, com limpeza de imagem pelo Open Image Denoise da Intel.
- Para desenvolver o código do próprio raea, o repositório exige Bun e FFmpeg e fornece bun install, bun run check e bun sdk/cli.mjs help.
