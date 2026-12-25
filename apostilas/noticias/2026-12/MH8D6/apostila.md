# Não explique o erro: circule o lugar na tela

_2026-12-25 · noticia_

O Google Antigravity é a plataforma de agentes em que o plano de implementação vem antes da execução e você coordena várias frentes trabalhando em paralelo. Nesta apostila você entende o que é um agente, como revisar e aprovar o trabalho dele e por que uma captura de tela, uma gravação e um comentário ancorado no diff funcionam como prova do que foi entregue. Você também aprende o gesto central do produto: salvar a captura de uma página e escrever dentro dela só o que precisa mudar, em vez de descrever o problema em um parágrafo. No fim, consegue aplicar o mesmo fluxo em código, em navegador e em design.

## O fato

O Google apresentou o Antigravity, a plataforma de agentes para programação e trabalho, descrita pela empresa como uma nova forma de trabalhar para esta era de inteligência agêntica e como a base ideal de desenvolvimento com agentes. A página oficial do produto é antigravity.google, e nela a promessa central é que você coordena vários agentes trabalhando em paralelo em vez de operar um agente dentro das suas ferramentas.

O agente usa o Nano Banana para produzir o mockup de uma landing page. É dele que vem o desenho da página, que você depois ajusta com comentários visuais.

O Antigravity é mais do que um editor de código. O produto nasceu de um IDE e acrescentou peças que empurram essa base para um futuro centrado em agentes, como o uso de navegador, padrões de interação assíncronos e um formato de produto próprio de agent-first.

Fonte: <https://antigravity.google>

## Por que isso importa: de quem executa para quem coordena

Um agente, nesse contexto, é a IA que executa a tarefa. A diferença que o Antigravity propõe não é dar à IA mais ferramentas, e sim inverter a relação entre você e elas: em vez de um agente que vive dentro das suas ferramentas, suas ferramentas passam a ser instrumentos de muitos agentes. Isso muda o que é o seu trabalho no dia a dia.

A consequência prática é que você é elevado a gestor de agentes. Seu foco passa a ser arquitetar a solução, não implementar cada passo. O agente começa a trabalhar de forma autônoma, cria um plano de implementação e ativa várias superfícies para completar o seu pedido, resolvendo tarefas complexas e até em paralelo.

Isso importa porque a bottleneck de trabalho com IA deixa de ser a digitação e passa a ser a clareza da sua instrução e a qualidade da sua revisão. Quem descreve mal o objetivo recebe um resultado errado rápido; quem descreve bem e revisa bem entrega mais, com menos retrabalho.

Fonte: <https://antigravity.google>

## O plano vem antes da execução

O primeiro ponto do fluxo é que o agente monta um plano de implementação antes de mexer em qualquer coisa. Esse plano é a lista do que será feito, escrita para você ler, e é ela que define o escopo do trabalho antes que qualquer arquivo ou tela seja alterado.

Depois de executar, você lê esse plano e comenta ou aprova cada parte antes que ele avance. É esse ponto de contato que mantém a coordenação do trabalho com você: o agente propõe, você decide o que entra.

Para quem chega do uso comum de assistentes de código, a mudança de hábito é sair de 'pedir e esperar' para 'propor e aprovar'. O valor do plano está em ser barato de corrigir: alterar o escopo no plano custa pouco, alterar o resultado depois que o agente já executou custa o trabalho inteiro.

Fonte: <https://antigravity.google>

## Captura e gravação como prova do trabalho

Depois de executar, o agente pode gerar uma captura da tela ou uma gravação do que fez e testou. O produto trata esses arquivos como prova do trabalho entregue: em vez de você aceitar que a correção funcionou porque o agente disse que funcionou, existe um arquivo mostrando a tela depois do passo.

Esses artefatos imediatos e verificáveis são o que sustenta a confiança para revisar e juntar o código sem horas de leitura manual. Eles existem para encurtar o caminho até a revisão, não para substituí-la: o arquivo mostra a tela depois do passo, e quem lê o resultado continua sendo você.

O ganho de tempo é real, mas ele vem de outro lugar. A captura encurta a busca, você já sabe onde olhar, e não encurta o julgamento. Ler as mudanças e rodar os testes seguem sendo etapas suas, e é essa parte que garante o que entra no ar.

Fonte: <https://antigravity.google>

## Do mockup para o site: comentário visual na tela

O Antigravity foi construído para o caso em que o agente desenha uma página e você precisa ajustar a interface. Nesse cenário, o agente produz um mockup de landing page com o Nano Banana e o Nano Banana 3 está disponível no Antigravity para contas pessoais desde 8 de dezembro.

O gesto novo é visual: Você faz comentários como um designer faria, deixando o feedback exatamente onde está o problema. Na prática, você aponta a tela, seleciona o botão desalinhado e escreve 'alinhe à esquerda'. Repare no detalhe que evita muita confusão: a marcação vale onde está o problema.

Isso resolve um problema antigo de feedback de design. Quando você descreve um ajuste em parágrafo, tem que descrever também onde ele está; quando você circula, o lugar já vem resolvido e o texto fica só com a intenção. O resultado é uma instrução menor, mais curta e menos ambígua para o agente executar.

Fonte: <https://antigravity.google>

## No código: o comentário se ancora no diff

No código a mesma lógica funciona de outra forma. O comentário se ancora em uma linha ou em um trecho do diff, que é a lista das mudanças que o agente fez. Em vez de escrever 'no arquivo X, na função Y, o tratamento do erro está errado', você aponta a própria linha alterada e diz o que mudar.

A vantagem é que a instrução nasce junto com o próprio artefato que ela descreve.

Esse é o formato que cobre a maior parte das correções de trabalho de código: o alvo é o trecho exato, e o texto é curto.

Fonte: <https://antigravity.google>

## No navegador: marcar um texto da página

Não existe regra de que captura serve só para correção de erro e de que vídeo serve só para novidade. No navegador você captura a página e ancora o comentário num texto selecionado dela mesma, conforme a superfície e a versão que você usa.

O alvo é sempre o lugar exato onde o problema aparece. Isso vale tanto para apontar um defeito visual quanto para marcar um comportamento que você observou durante o uso da página.

Em gravação de tela o vídeo pode ser reproduzido e recebe o seu feedback. Circular uma região continua sendo gesto de imagem: o que se faz com o vídeo é dar retorno sobre ele, não desenhar em cima de um frame.

Fonte: <https://antigravity.google>

## Os números

Os números que aparecem na apresentação descrevem capacidade e disponibilidade, não desempenho medido em tarefa alguma. Veja o que cada um significa e o que não dá para concluir dele.

- Nano Banana 3: A geração do modelo de imagem que o agente usa para desenhar páginas. Está no Antigravity para contas pessoais desde 8 de dezembro, isso indica disponibilidade, não qualidade ou velocidade de geração.
- 90% para 100%: o produto se apresenta como a forma de levar a solução que o agente entrega quase pronta até o resultado final, em vez de você refazer o trabalho. É a promessa de encerrar o ajuste do quase certo, não uma métrica de quantas tarefas ele resolve sozinho.
- Vários agentes em paralelo: O agente ativa múltiplas superfícies para completar o pedido e trabalha em paralelo. O número de frentes depende da tarefa, por isso não há um valor fixo para esperar em qualquer solicitação.

Fonte: <https://antigravity.google>

## Como fica o fluxo na prática

Imagine que você pediu uma landing page. O agente monta o plano de implementação, você lê e aprova as partes antes de ele avançar. Ele trabalha, ativa várias frentes ao mesmo tempo e entrega a página desenhada com o Nano Banana, junto de uma captura da tela mostrando o resultado depois do passo.

Você abre a captura, vê o botão desalinhado, seleciona esse botão e escreve 'alinhe à esquerda'. O comentário fica preso àquela região da imagem, e não perdido na conversa. Se o ajuste também mexeu no código, a mesma correção pode ser ancorada na linha do diff correspondente.

Depois você faz a sua parte: Lê as mudanças no código e roda os testes. O artefato te deu o ponto de partida; a decisão do que entra no ar continua sua.

Fonte: <https://antigravity.google>

## O que fazer hoje

O teste abaixo usa só o que o produto já oferece e serve para trocar o hábito de descrever problema pelo hábito de apontar o lugar.

1. Abra uma página qualquer no Antigravity e salve uma captura dela. Resultado esperado: você tem um artefato de imagem salvo, que é o alvo onde os comentários vão se prender.
2. Selecione na captura o elemento que está errado e escreva só o que mudar, em uma frase curta, como 'alinhe à esquerda'. Resultado esperado: o comentário aparece ancorado naquela região, e não solto na conversa.
3. Peça ao agente uma mudança na página e leia o plano de implementação antes de ele executar. Resultado esperado: você vê o escopo escrito e pode comentar ou aprovar cada parte.
4. Depois da execução, abra o diff e confira as mudanças nas linhas que o agente alterou. Resultado esperado: você consegue dizer, linha por linha, o que mudou e o que ficou de fora do plano aprovado.
5. Rode os testes do projeto antes de juntar o código. Resultado esperado: você confirma o comportamento que a captura mostrou, em vez de confiar no arquivo como prova final.
6. Em gravação de tela, reproduza o vídeo e deixe o seu feedback sobre ele. Resultado esperado: você entende a diferença entre dar retorno sobre um vídeo e circular uma região em uma imagem.

Fonte: <https://antigravity.google>

## O que conferir

Os limites do fluxo estão na revisão. Artefato dá contexto, não decide: ele serve para você chegar na revisão já sabendo onde olhar, em vez de reler tudo do zero.

- O arquivo mostra a tela depois do passo. Ler as mudanças no código e rodar os testes continuam sendo etapas suas, e é essa parte que garante o que entra no ar.
- A marcação de região vale sobre a imagem. Em gravação de tela o vídeo pode ser reproduzido e recebe o seu feedback, mas circular uma região continua sendo gesto de imagem.
- Ancorar comentário em texto da página depende da superfície e da versão que você usa, então o comportamento pode variar de um ambiente para outro.
- A promessa de levar a solução de 90% a 100% descreve o objetivo do produto. Ela não substitui a leitura do diff nem os testes: quem responde pelo que entra no ar é a sua revisão.
- O Nano Banana 3 disponível para contas pessoais é uma condição de acesso a um modelo específico. Isso não significa que todo recurso de imagem esteja liberado para qualquer tipo de conta.

Fonte: <https://antigravity.google>

## Glossário

- Agente: A IA que executa a tarefa. No Antigravity, você coordena vários deles trabalhando em paralelo.
- Plano de implementação: A lista do que será feito, escrita pelo agente antes de executar, que você lê e comenta ou aprova.
- Artefato: Arquivo gerado pelo agente que documenta o trabalho, como uma captura da tela ou uma gravação do que foi testado.
- Captura de tela: Imagem da página ou da aplicação em um momento, usada como alvo para comentários visuais.
- Diff: A lista das mudanças que o agente fez no código. É onde o comentário se ancora em uma linha ou em um trecho.
- Mockup: O desenho da página antes de existir como site real; sobre ele também se deixam comentários visuais.
- Nano Banana: O modelo de imagem que o agente usa para desenhar páginas; sua terceira geração está no Antigravity para contas pessoais.
- Agent-first: Forma de construir produto em que o agente é o ponto de partida do fluxo, e não um recurso acrescentado depois.
- Superfície: Cada ambiente em que o agente trabalha, como o código, o navegador ou a tela.

Fonte: <https://antigravity.google>

## Para onde ir depois

- Faça o teste do fluxo inteiro em uma página sua: captura salva, comentário curto ancorado na região, plano lido antes da execução e diff conferido depois.
- Pratique escrever comentários de uma linha só. Se o comentário precisa de parágrafo para fazer sentido, o alvo da marcação provavelmente está no lugar errado.
- Ao fim de cada tarefa, rotine a revisão manual: ler as mudanças no código e rodar os testes antes de juntar. É essa etapa que garante o que entra no ar.
- Use a captura para apontar o que está errado e o comentário no diff para apontar o que mudar no código. Alternar entre os dois formatos é o hábito que o produto propõe.

Fonte: <https://antigravity.google>

## Além do vídeo

- O Antigravity parte do avanço de inteligência de modelo do Gemini 3, apresentado pela empresa como o motivo para repensar como o desenvolvimento deveria ser feito.
- O produto é descrito como a base ideal de desenvolvimento agêntico: ele tem um IDE, mas também muito mais do que isso.
- Entre as peças que evoluem o IDE para um futuro agent-first estão o uso de navegador e os padrões de interação assíncronos.
- Em vez de um agente que vive dentro das suas ferramentas, suas ferramentas passam a ser instrumentos para muitos agentes.
- Você pode verificar a qualidade do código num relance antes de juntar o resultado.
- Os comentários visuais são feitos como um designer faria, com feedback deixado exatamente onde está o problema.
- A proposta inclui uma forma nova de colaborar com agentes, além das ferramentas de edição de código.
