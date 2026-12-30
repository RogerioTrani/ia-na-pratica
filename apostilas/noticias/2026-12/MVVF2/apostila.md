# Qwen-Image-3.5: 100 edições seguidas na mesma imagem

_2026-12-30 · noticia_

A Qwen lançou o Qwen-Image-3.5 com uma promessa clara: até 100 edições seguidas na mesma imagem, sem gerar outra arte do zero a cada ajuste. Esta apostila explica o que muda quando o trabalho passa da geração para a edição, por que esse número importa e como ele deve ser lido. Você vai entender o conceito de edição iterativa, aprender a testar a estabilidade da imagem com pedidos isolados e saber o que observar antes de confiar no fluxo para peças de verdade. No fim, terá um exercício de três pedidos para fazer hoje e um roteiro de conferência para acompanhar a base da arte e o tempo de cada ajuste.

## O fato

A Qwen lançou o Qwen-Image-3.5, seu lançamento voltado à edição longa de imagem. A promessa central do anúncio é permitir até 100 edições seguidas na mesma imagem: em vez de gerar uma arte nova a cada tentativa, você continua trabalhando na que já tem, ajuste após ajuste.

O anúncio foi publicado no blog oficial da Qwen, em qwen.ai/blog?id=qwen-image-3.5, com o título "Qwen-Image-3.5: From Generation to the 100th Edit", da geração à centésima edição. O próprio nome entrega o movimento do lançamento: o centro do trabalho deixa de ser a primeira imagem gerada e passa a ser a sequência de ajustes sobre ela.

Fonte: <https://qwen.ai/blog?id=qwen-image-3.5>

## Quem é a Qwen

A Qwen, também conhecida como Tongyi Qianwen, é uma família de modelos de inteligência artificial desenvolvida pela Alibaba Cloud.

Esse histórico ajuda a situar o lançamento: a Qwen não é um nome novo em IA, e o Qwen-Image-3.5 é o lançamento da família voltado à edição de imagem, com a proposta de sustainar uma sequência longa de ajustes na mesma arte.

## Por que isso importa

![Na geração, cada erro custa uma arte inteira; na edição, você ajusta a imagem que já exist](figuras/03-por-que-isso-importa.png)

_Na geração, cada erro custa uma arte inteira; na edição, você ajusta a imagem que já exist_

Para entender o peso do anúncio, vale separar dois modos de trabalhar com imagem por IA. Na geração, você escreve um pedido, o prompt, e recebe uma imagem nova. Se algo sai errado, o caminho natural é escrever outro prompt e gerar outra imagem, torcendo para que desta vez venha certa. Cada erro custa uma arte inteira, e o resultado de cada tentativa é imprevisível: você acaba escolhendo a imagem que menos errou, não a que acertou tudo.

Na edição, o ponto de partida é a imagem que já existe. Você pede um ajuste, confere o resultado e pede outro. O erro deixa de custar uma arte nova e passa a custar um pedido a mais: você corrige o que está na sua frente, em vez de recomeçar do zero. É a diferença entre comprar um bilhete de sorte a cada tentativa e trabalhar uma peça até ela ficar pronta.

É isso que o Qwen-Image-3.5 propõe com a promessa de até 100 edições seguidas: menos tentativas novas, mais ajustes na mesma imagem. A imagem vira peça de trabalho, e o acerto vem em sequência, o prazer de acertar os detalhes substitui a aposta na primeira tentativa.

Fonte: <https://qwen.ai/blog?id=qwen-image-3.5>

## Como testar: mudanças isoladas, uma por vez

Uma promessa de edição longa se verifica de um jeito simples: com mudanças isoladas. Você pega uma arte quase pronta e pede uma mudança de cada vez. Depois de cada pedido, confere se o resto da imagem continua igual. Se cada ajuste mexe só no que você pediu, a base da arte se mantém de pé ao longo da sequência.

Esse método existe porque o risco da edição longa é o efeito colateral: a imagem atender ao pedido, mas perder no caminho algo que já estava certo. Pedir uma mudança por vez torna o teste legível, se algo mudou além do pedido, você sabe exatamente qual pedido causou isso. Com vários pedidos juntos, fica difícil separar o que funcionou do que quebrou.

Dois pontos guiam a observação: A base firme fora do que você pediu e o tempo de cada ajuste. Com os dois no lugar, a mesma arte rende mais sem refazer o começo, que é, no fim, o ganho prático que o lançamento promete.

## Os números

![O anúncio do Qwen-Image-3.5 promete até 100 edições seguidas na mesma imagem.](figuras/05-os-numeros.png)

_O anúncio do Qwen-Image-3.5 promete até 100 edições seguidas na mesma imagem._

- Até 100 edições seguidas na mesma imagem: É o limite prometido pelo anúncio do Qwen-Image-3.5. É uma promessa do lançamento sobre a capacidade de edição, não uma medida de qualidade de cada ajuste, o acabamento você acompanha no uso.
- 1 mudança por pedido: é o formato do teste recomendado. Um ajuste isolado por vez permite conferir, depois de cada pedido, se o resto da arte continua igual.
- 3 pedidos seguidos: é o tamanho do exercício sugerido para hoje. Três ajustes em sequência, um de cada vez, já mostram se a base da imagem segura ou se algo se perde no caminho.

Fonte: <https://qwen.ai/blog?id=qwen-image-3.5>

## O que muda para você

Imagine que você tem uma arte quase pronta: o essencial já está acertado, mas alguns detalhes ainda incomodam. No fluxo de geração, cada detalhe errado seria motivo para um prompt novo e uma imagem nova, e a imagem nova poderia errar justamente o que a anterior tinha acertado. Você trocaria uma arte quase certa por uma aposta.

Com a proposta do Qwen-Image-3.5, o caminho é outro: você pede um ajuste na arte que já tem, confere se o resto continua igual e pede o próximo. Cada detalhe corrigido fica corrigido, e o trabalho avança em vez de reiniciar. A relação com o erro muda: errar um pedido custa um pedido a mais, não uma arte perdida.

O ganho prático é o acabamento. A mesma arte rende mais porque você não refaz o começo a cada tentativa, e é isso que o exercício de três pedidos, na próxima seção, deixa você verificar com uma peça sua.

## O que fazer hoje

![O exercício de hoje: um ajuste por vez, conferindo a base, até três pedidos seguidos.](figuras/07-o-que-fazer-hoje.png)

_O exercício de hoje: um ajuste por vez, conferindo a base, até três pedidos seguidos._

1. Escolha uma arte sua que já esteja quase pronta. O ponto de partida é uma imagem com o essencial acertado, não um pedido de geração do zero, o teste é sobre edição, não sobre a primeira imagem.
2. Faça um pedido de ajuste mudando uma coisa só. O resultado esperado é receber a mesma imagem com apenas aquela mudança aplicada.
3. Confira se o resto da imagem continua igual ao que estava antes do pedido. Se continuar, a base segurou aquele ajuste; se algo mudou além do pedido, anote o que foi.
4. Repita até completar três pedidos seguidos, um de cada vez, sempre conferindo a base depois de cada um. Ao fim, você tem três ajustes avaliados em sequência sobre a mesma arte.
5. Observe também o tempo de cada ajuste. Com a base firme e o tempo no lugar, você ganhou um jeito novo de terminar suas peças; se a base não segurou, você sabe que ainda vale comparar com gerar outra.

## O que conferir

- Promessa não é medida: As até 100 edições são o que o anúncio promete; o dia a dia você confere usando. Trate o número como capacidade anunciada e o seu teste como a evidência do acabamento.
- Base firme: Depois de cada pedido, confira se o que você não pediu para mudar continua igual. Esse é o sinal central de que a edição longa se sustenta, atender ao pedido não basta se o resto da arte se perde.
- Tempo por ajuste: Acompanhe quanto cada edição leva. O ganho de não recomeçar do zero precisa valer também no relógio, senão a vantagem prática diminui.
- Um ajuste por pedido: Concentrar várias mudanças num pedido só dificulta saber qual delas mexeu no resto da arte. Mantenha os pedidos isolados enquanto estiver avaliando o comportamento do modelo.

## Glossário

- Prompt: O pedido em texto que você escreve para a IA, descrevendo a imagem ou o ajuste que quer.
- Geração de imagem: Criar uma imagem nova do zero a partir de um prompt; cada geração produz uma arte diferente.
- Edição de imagem: Alterar uma imagem que já existe, atendendo a um pedido de ajuste sem refazer a arte inteira.
- Edição iterativa: Sequência de ajustes sobre a mesma imagem, em que cada pedido parte do resultado do anterior.
- Base da imagem: Tudo o que está na arte e que você não pediu para mudar; uma base firme é a que continua igual depois de cada ajuste.
- Pesos abertos: Modelo cujos arquivos internos são disponibilizados para download, permitindo que outras pessoas o usem e adaptem.
- Modelo de IA: O sistema treinado que recebe o pedido e produz o resultado, no caso, a imagem gerada ou editada.

## Para onde ir depois

- Leia o anúncio oficial do Qwen-Image-3.5 em https://qwen.ai/blog?id=qwen-image-3.5 para conhecer a promessa na fonte.
- Repita o exercício dos três pedidos com outras artes suas, sempre um ajuste por vez, e registre em cada uma se a base segurou e quanto cada ajuste levou.
- Acompanhe os próximos lançamentos da Qwen no site oficial, qwen.ai, para seguir a evolução da família de modelos.

## Além do vídeo

- A Qwen mantém um assistente de IA oficial aberto ao público em chat.qwen.ai, baseado nos modelos da série Qwen (https://qwen.ai/home).
