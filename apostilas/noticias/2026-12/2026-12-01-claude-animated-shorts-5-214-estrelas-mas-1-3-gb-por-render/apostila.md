# Claude Animated Shorts: 5.214 estrelas, mas 1,3 GB por render

_2026-12-01 · noticia_

O Claude Animated Shorts é uma skill do Claude Code que monta Shorts animados completos, com personagens 2D num mundo 3D colorido, sem gerador de vídeo por IA: o Claude constrói cada quadro em código. Esta apostila explica como esse processo funciona, quais quatro ferramentas precisam estar prontas antes (Remotion com @remotion/three, Node.js, Python 3 e ffmpeg) e por que o espaço em disco é o principal cuidado. Ao terminar, você sabe instalar a skill com o comando oficial, configurar a pasta temporária do render, pedir o primeiro short e conferir se a instalação funcionou.

## O fato

O Claude Animated Shorts, um repositório da conta mromidev no GitHub, já soma 5.214 estrelas em 27 de novembro de 2026. A licença é MIT. A skill monta Shorts animados completos, com história, em que personagens 2D se movimentam num mundo 3D colorido.

O ponto que a diferencia é o método. Não há um gerador de vídeo por IA produzindo imagens prontas. O Claude escreve o código de cada quadro, e o Remotion processa esse código para gerar o vídeo final.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Por que isso importa

Uma skill, no Claude Code, é um pacote de instruções e arquivos que ensina o agente a executar uma tarefa específica. Quando você instala a skill, ela fica disponível para o Claude usar quando o pedido combinar com ela. Neste caso, o pedido é fazer um short animado.

A diferença entre gerar vídeo com um modelo e montar vídeo em código é o controle. Quando o Claude monta cada cena com código, o resultado é uma sequência de instruções que pode ser lida, ajustada e rerenderizada. Um modelo de vídeo gera pixels de uma vez, e fica difícil corrigir um detalhe sem refazer tudo. A contrapartida é que o processo pesa: cada quadro vira dados que precisam ser processados e guardados.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Como o Claude monta um short, passo a passo

Quando você pede um short, o Claude segue o SKILL.md da skill. A ordem descrita no README é: primeiro o tema e os fatos, depois o roteiro, em seguida a voz, depois o plano de cenas no arquivo story.ts, depois as imagens fixas (stills) e por fim os renders.

Isso significa que o trabalho não começa pela animação. Começa pelo texto. Se o tema e os fatos estiverem errados ou mal definidos, todas as etapas seguintes herdam o problema. Por isso vale ler o roteiro antes de deixar o Claude seguir para as cenas.

- Tema e fatos: o Claude define do que o short trata e quais informações sustentam a história.
- Roteiro: o Claude escreve a sequência de falas e acontecimentos.
- Voz: o Claude gera a narração.
- Plano de cenas: o Claude organiza as cenas no arquivo story.ts.
- Stills: o Claude produz as imagens fixas de cada cena.
- Renders: o Remotion gera o vídeo final a partir do código.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Exemplo: um short do início ao fim

Exemplo: você quer um short sobre a história de um inventor que conserta relógios. Você escreve esse tema no Claude Code e pede o short. O Claude primeiro reúne o tema e os fatos que vai usar, escreve o roteiro e gera a voz. Depois monta as cenas no story.ts, cria as imagens fixas e, por fim, renderiza o vídeo.

Se a sequência chegar até o vídeo pronto, você sabe que a instalação funcionou e que o render rodou. Se parar no meio, o problema costuma estar nos pré-requisitos ou no espaço em disco, que são os dois pontos de falha que a documentação destaca.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Os números

![O repositório tinha 5.214 estrelas no GitHub em 27 de novembro de 2026.](figuras/05-os-numeros.png)

_O repositório tinha 5.214 estrelas no GitHub em 27 de novembro de 2026._

Os números abaixo ajudam a entender o projeto, mas não dizem tudo. Leia cada um com o que ele mede.

- 5.214 estrelas no GitHub, em 27/11/2026: mostra o interesse de quem marcou o repositório naquela data. Não mede se a skill funciona bem para o seu caso nem a qualidade dos shorts gerados.
- Cerca de 1,3 GB por render: é o volume de dados que cada bundle do Remotion copia da pasta public/ para a pasta temporária. Não é o tamanho do vídeo final. Ele mede o custo de espaço do processo, e esse custo se repete a cada render.
- Licença MIT: permite usar, copiar e modificar o código, dentro das condições do texto da licença. Não garante que o projeto seja mantido nem que esteja livre de erros.
- 4 pré-requisitos: Remotion com @remotion/three, Node.js, Python 3 e ffmpeg. A skill não traz nenhum deles, então o número mede o que você precisa instalar antes, não o que vem no pacote.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## O que precisa estar instalado

A skill depende de quatro ferramentas que você instala separadamente. O README do repositório lista essas dependências, e a skill não as inclui. Sem uma delas, a skill não roda, e o erro costuma aparecer só no meio do processo.

Antes de clonar o repositório, confirme que cada item está instalado. Os links abaixo levam às páginas oficiais de cada ferramenta.

- Remotion com o pacote @remotion/three: https://www.remotion.dev/docs/three/
- Node.js: https://nodejs.org/
- Python 3: https://www.python.org/
- ffmpeg: https://ffmpeg.org/

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Por que o disco pesa

![Com REMOTION_TMP, a cópia temporária sai do disco do sistema e vai para outro disco.](figuras/07-por-que-o-disco-pesa.png)

_Com REMOTION_TMP, a cópia temporária sai do disco do sistema e vai para outro disco._

O aviso sobre espaço não aparece na descrição curta do repositório, mas está nas notas do README. Cada bundle do Remotion copia a pasta public/, que tem cerca de 1,3 GB, para a pasta temporária. Como cada render faz esse bundle, o espaço usado se repete a cada vez que você gera um short.

A solução documentada é definir a variável de ambiente REMOTION_TMP apontando para uma pasta em um disco com bastante espaço. Assim, a cópia temporária deixa de ocupar o disco do sistema. Faça isso antes do primeiro render.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Passo a passo para instalar

1. Confira os quatro pré-requisitos: Remotion com @remotion/three, Node.js, Python 3 e ffmpeg. Onde: no seu computador. Resultado esperado: cada um responde no terminal ou está instalado e acessível.
2. Escolha um disco com espaço livre e defina REMOTION_TMP apontando para uma pasta nele. Onde: nas variáveis de ambiente do seu sistema. Resultado esperado: o render passa a usar essa pasta para a cópia temporária, em vez do disco do sistema.
3. Confirme que há espaço livre suficiente no disco escolhido para a cópia de cerca de 1,3 GB por render. Onde: no gerenciador de arquivos do seu sistema. Resultado esperado: o disco tem folga maior que o tamanho dessa cópia.
4. Clone o repositório direto na pasta de skills do Claude. Onde: no Terminal (Mac e Linux) ou no PowerShell. Resultado esperado: a pasta cartoon-3d-short aparece dentro de ~/.claude/skills/.

```
git clone https://github.com/mromidev/claude-animated-shorts.git ~/.claude/skills/cartoon-3d-short/
```

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Pedido de teste no Claude Code

Abra o Claude Code e envie o pedido abaixo, trocando o trecho entre colchetes pelo tema do seu short. O pedido usa o nome da skill como aparece no comando de uso.

```
Use a skill cartoon short e faça um short sobre [o seu tema].
```

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Como saber que funcionou

- [ ] O Claude começa pelo tema e pelo roteiro, antes de qualquer imagem ou render.
- [ ] Depois do roteiro, o Claude gera a voz, monta as cenas e as imagens fixas.
- [ ] Ao final, o vídeo é renderizado e o arquivo final aparece pronto para você abrir.
- [ ] Se a sequência chegar até o vídeo pronto, a instalação funcionou e o render rodou no seu computador.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## O que muda para você

Para quem cria conteúdo, a skill muda a pergunta. Em vez de procurar um gerador de vídeo que produza tudo de uma vez, você passa a decidir o tema, conferir o roteiro e deixar o Claude montar a animação em código. O trabalho de revisão continua sendo seu.

Para quem só quer assistir, o ganho é entender por que o processo pede espaço e por que ele é mais lento e mais controlado do que um gerador de vídeo comum. Isso ajuda a julgar o resultado sem esperar mágica.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Cuidados antes de rodar

O cuidado mais concreto é o espaço. Um HD cheio trava o processo no meio do render, e o trabalho feito até ali se perde. Por isso, configure REMOTION_TMP e confirme a folga antes de começar.

Confira também os quatro pré-requisitos. Sem um deles, a skill não roda, e o erro pode aparecer só depois de você já ter começado o processo.

- Fato: a skill não inclui Remotion, Node.js, Python 3 nem ffmpeg. Você precisa instalar os quatro.
- Fato: cada render copia cerca de 1,3 GB para a pasta temporária. Configure REMOTION_TMP antes do primeiro render.
- Fato: a licença é MIT e o autor no GitHub é mromidev.
- Hipótese, não fato: a contagem de estrelas mostra interesse, mas não garante que a skill seja estável ou adequada ao seu caso.
- Antes de publicar qualquer short, revise o roteiro, as falas e os fatos que o Claude usou. A geração é automática, e a checagem do conteúdo é sua.

Fonte: <https://github.com/mromidev/claude-animated-shorts>

## Glossário

- Claude Code: o agente de programação da Anthropic que executa tarefas no seu computador a partir de pedidos em texto.
- Skill: pacote de instruções e arquivos que ensina o Claude Code a executar uma tarefa específica.
- Remotion: ferramenta que gera vídeos a partir de código.
- @remotion/three: pacote do Remotion que permite incluir cenas 3D nos vídeos.
- Render: o processo de transformar o código das cenas em um arquivo de vídeo pronto.
- Bundle: pacote de arquivos que o Remotion prepara antes de renderizar.
- REMOTION_TMP: variável de ambiente que define a pasta temporária usada pelo Remotion.
- Node.js: ambiente que executa código JavaScript fora do navegador.
- Python 3: versão atual da linguagem Python, também pré-requisito da skill.
- ffmpeg: programa para processar áudio e vídeo pelo terminal.
- MIT: licença de código aberto que permite uso e modificação, conforme as condições do seu texto.
- Stills: imagens fixas de cada cena, geradas antes do vídeo final.

## Para onde ir depois

- Faça o teste com um tema curto e acompanhe cada etapa até o vídeo pronto.
- Confira o espaço usado durante o primeiro render e ajuste REMOTION_TMP se a pasta escolhida estiver perto de lotar.
- Depois do primeiro short, compare o roteiro gerado com os fatos que você queria usar e revise antes de publicar.
- Experimente um segundo tema com a mesma skill para ver se o plano de cenas se repete ou muda.

## Além do vídeo

- Line Art Animation (github.com/JDhruv14/line-art-animation): outra skill de animação, com 1.370 estrelas em 27/11/2026 e licença MIT. Desenha figuras em traço de nanquim que se movimentam, em SVG. Os exemplos do repositório pedem Node 22.18 ou mais novo.
