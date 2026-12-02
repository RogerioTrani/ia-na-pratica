# Bonsai Studio gera imagem offline no iPhone 16 sem cota diária

_2026-12-02 · reportagem_

Este guia explica o Bonsai Studio, um app da PrismML que gera imagens direto no iPhone, sem internet e sem cota diária de uso. Você vai entender o que é o modelo Bonsai Image 4B, por que ele ocupa 1,21 GB em vez de 7,75 GB e quais aparelhos são recomendados. Também vai aprender a gerar uma imagem, a usar as configurações de semente e de Steps e a ler o teste de texto e reflexo feito com quatro geradores. No fim, você sabe onde o app ainda falha e para que tipo de trabalho ele serve.

## O fato

A PrismML lançou o Bonsai Studio, um app para iPhone que gera imagens offline, sem envio de dados para servidor e sem assinatura. O app roda o Bonsai Image 4B, uma versão comprimida do FLUX.2 Klein 4B, modelo de imagem da Black Forest Labs. A própria PrismML usa a mesma equipe que criou o modelo de linguagem Bonsai 27B, voltado a rodar modelos em hardware que as pessoas já têm.

Na App Store, o Bonsai Studio aparece como gratuito, sem compras internas e sem tier pago. Ele não pede login e não tem cota de geração. A única limitação prática é o espaço de memória do aparelho.

Fonte: <https://apps.apple.com/us/app/bonsai-studio-by-prismml/id6767042620>

## Por que isso importa

Os geradores de imagem mais conhecidos cobram ou limitam quem usa a versão gratuita. Muitos contam as gerações por dia, e alguns empurram para assinatura quando o período de teste acaba. Para quem precisa de uma imagem de referência de vez em quando, isso pesa, porque a conta de assinatura não se justifica por poucos usos.

Modelos locais resolvem o problema da cota, porque rodam no próprio aparelho. O custo é outro: eles exigem hardware e, em geral, instalação trabalhosa. O Bonsai Studio tenta reduzir os dois lados ao mesmo tempo, com um modelo pequeno o bastante para o celular e um app que dispensa configuração.

Fonte: <https://prismml.com/news/bonsai-image-4b>

## O Bonsai Image 4B: um modelo comprimido

![Transformador de 7,75 GB no FLUX.2 Klein 4B original e 1,21 GB no Bonsai Image 4B.](figuras/03-o-bonsai-image-4b-um-modelo-comprimido.png)

_Transformador de 7,75 GB no FLUX.2 Klein 4B original e 1,21 GB no Bonsai Image 4B._

O Bonsai Image 4B é uma versão comprimida do FLUX.2 Klein 4B. A diferença está nos pesos, que são os números que guardam o que o modelo aprendeu. No modelo original, esses números têm precisão cheia. No Bonsai Image 4B, os pesos principais assumem só três valores: -1, 0 e +1. Por isso a versão se chama ternária, do inglês ternary, que quer dizer “com três valores”.

Essa compressão faz o transformador de difusão, a parte que gera a imagem, cair de 7,75 GB para 1,21 GB. Segundo a PrismML, a redução é de 6,4 vezes em relação ao original em FP16. A PrismML também oferece uma versão de 1 bit para aparelhos com menos memória. Os pesos ternários são a base da versão que o app usa por padrão.

Fonte: <https://huggingface.co/prism-ml/bonsai-image-ternary-4B-mlx-2bit>

## Requisitos de hardware

A PrismML recomenda iPhone 15 Pro ou mais novo, com 8 GB ou mais de memória. A descrição do app na App Store traz a mesma recomendação, com a exigência de iOS 17.0 ou superior e 8 GB ou mais de memória unificada.

Um iPhone 16 base atende essa recomendação. Na prática, o aparelho precisa ter memória e espaço livre suficientes para baixar e manter o modelo. Se o celular for mais antigo ou tiver pouco espaço, o app pode não funcionar bem, e vale verificar a recomendação antes de instalar.

Fonte: <https://apps.apple.com/us/app/bonsai-studio-by-prismml/id6767042620>

## Como o app funciona

![Você digita o prompt, toca em Generate e a imagem vai para a biblioteca do app.](figuras/05-como-o-app-funciona.png)

_Você digita o prompt, toca em Generate e a imagem vai para a biblioteca do app._

O uso é quase um clique. Você digita o prompt, que é a descrição da imagem, toca em Generate e a imagem aparece na biblioteca do app. Junto com ela, ficam registrados a semente (seed) e o tempo de geração.

A semente é o ponto de partida aleatório do processo. Com a mesma semente e o mesmo prompt, o app devolve a mesma imagem. Com uma semente nova, a imagem muda, e você recebe outra versão da mesma ideia. Isso ajuda a repetir um resultado que você gostou ou a explorar alternativas.

Fonte: <https://apps.apple.com/us/app/bonsai-studio-by-prismml/id6767042620>

## O campo Steps: quantas passadas o modelo faz

Steps define quantas passadas o modelo faz para refinar a imagem. Mais passadas costumam adicionar detalhe, mas aumentam o tempo de espera. Esse é o equilíbrio que você precisa avaliar a cada geração.

O modelo foi projetado para rodar com 4 steps, segundo o model card oficial. A PrismML afirma que subir o número de steps não melhora a qualidade de forma significativa e ainda pode gerar artefatos, que são defeitos visuais na imagem. Por isso, antes de aumentar o valor, vale comparar o resultado com o padrão.

Fonte: <https://huggingface.co/prism-ml/bonsai-image-ternary-4B-mlx-2bit>

## O teste de texto e reflexo

Texto em imagem gerada costuma ser o ponto fraco dos modelos pequenos. Para medir isso, o mesmo prompt foi dado a quatro geradores: Bonsai Studio, Adobe Firefly, ChatGPT e Niji, o app móvel do Midjourney, feito com a Spellbrush. O prompt pedia um letreiro de neon escrito “OPEN LATE”, refletido em uma poça de chuva à noite. O teste exigia três coisas: texto exato, texto espelhado no reflexo e luz brilhante em cena escura.

Os quatro acertaram o texto principal, as cores e a atmosfera. A diferença apareceu no reflexo na água. O Firefly foi o único a inverter as letras como uma poça faria. O ChatGPT deixou o reflexo na posição normal, o que fica bonito mas não é como a água funciona. O Niji errou o reflexo nas quatro versões geradas.

O Bonsai Studio errou a primeira tentativa com Steps em 4, escrevendo “OPDPEIN LATE”. Com Steps em 6, o texto saiu correto, mas o reflexo continuou errado nos dois casos. Com Steps em 20, o app mostrou erro de demora, com a mensagem “taking too long”. As gerações que deram certo levaram, em alguns casos, mais de um minuto.

O melhor resultado do Bonsai veio com Steps mais altos e sem reflexo no prompt. Nessa condição, o neon vaza para o asfalto molhado como faria numa rua real, e a textura da rua tem grão de foto. Para referência visual, a imagem convence.

Fonte: <https://apps.apple.com/us/app/bonsai-studio-by-prismml/id6767042620>

## Os números

Os números abaixo valem para o modelo e para o aparelho descritos nesta página. Eles não dizem como o app vai se sair em outros modelos de iPhone nem com outros prompts.

- 7,75 GB: tamanho do transformador do FLUX.2 Klein 4B original, em FP16. É o ponto de comparação.
- 1,21 GB: tamanho do transformador ternário do Bonsai Image 4B. Equivale a uma redução de 6,4 vezes, segundo a PrismML.
- 8 GB: memória recomendada pela App Store e pela PrismML para o app, com iPhone 15 Pro ou mais novo.
- 4 steps: número de passadas para o qual o modelo foi projetado, segundo o model card. Subir além disso não melhora significativamente a qualidade, segundo a PrismML.
- Mais de 1 minuto: tempo que algumas gerações que deram certo levaram em um iPhone 16 base, no teste descrito acima. Não é um tempo garantido para todas as imagens.
- 20 steps: configuração que resultou em erro de demora no mesmo teste. Não indica um limite fixo do app, mas mostra que valores altos podem não funcionar no aparelho.

Fonte: <https://huggingface.co/prism-ml/bonsai-image-ternary-4B-mlx-2bit>

## O que muda para você

Se você precisa de uma imagem de referência de vez em quando, o Bonsai Studio muda a conta. Não há contador de uso nem assinatura para destravar a geração. Os geradores com contador de uso gratuito, como o Firefly e o Niji, limitam quem gera muitas imagens num dia. O ChatGPT é mais tolerante, mas também tem limite para o uso gratuito.

Exemplo: você quer ver como ficaria a imagem de topo de um site antes de desenhar o layout. Você digita um prompt com o clima que procura, gera algumas variações mudando a semente e escolhe a que serve de referência. Nenhum desses testes consome cota, e as imagens ficam no aparelho.

O que não muda é a qualidade para produção. Para esboço rápido de uma ideia, o app serve. Para entregar um trabalho final, a espera e as falhas de texto e reflexo pesam.

Fonte: <https://apps.apple.com/us/app/bonsai-studio-by-prismml/id6767042620>

## O que fazer hoje

1. Instale o Bonsai Studio pela App Store, no link da seção Fonte. Resultado esperado: o app aparece na tela inicial do iPhone e abre sem pedir login.
2. Abra o app e baixe o modelo pela própria tela do app. Resultado esperado: o modelo fica disponível no aparelho e o app passa a gerar imagens sem internet.
3. Digite um prompt descritivo no campo de texto. Resultado esperado: o app aceita o texto e fica pronto para gerar.
4. Toque em Generate. Resultado esperado: a imagem aparece na biblioteca, com a semente e o tempo de geração registrados.
5. Gere de novo com a mesma semente e o mesmo prompt. Resultado esperado: sai a mesma imagem, o que confirma que a semente controla o resultado.
6. Mude a semente e gere uma terceira vez. Resultado esperado: a imagem muda, com outra versão da mesma ideia.

Fonte: <https://apps.apple.com/us/app/bonsai-studio-by-prismml/id6767042620>

## O que conferir

O app é gratuito e não tem cota de geração, mas isso não quer dizer que não tenha limite. O espaço e a memória do seu iPhone continuam sendo o limite real, e o tempo de geração pode ser longo.

Antes de confiar numa imagem, confira o texto. Letreiros e palavras podem sair trocados, como aconteceu com “OPDPEIN LATE” nas configurações mais baixas. Também confira reflexos. No teste, nenhuma das configurações do Bonsai acertou o reflexo na poça.

Se o Steps estiver alto e a imagem vier com defeitos, volte para o valor padrão. A PrismML afirma que valores acima de 4 não melhoram muito e podem gerar artefatos. Se a geração demorar demais, reduza o Steps ou escolha um prompt mais simples.

Por fim, lembre que a PrismML recomenda iPhone 15 Pro ou mais novo. Em aparelhos mais antigos ou com pouca memória, o app pode não rodar bem. Confira esse requisito antes de instalar.

Fonte: <https://huggingface.co/prism-ml/bonsai-image-ternary-4B-mlx-2bit>

## Glossário

- Bonsai Image 4B: versão comprimida do FLUX.2 Klein 4B, criada pela PrismML para rodar em aparelhos com pouca memória.
- FLUX.2 Klein 4B: modelo de geração de imagens da Black Forest Labs, usado como base do Bonsai Image 4B.
- Pesos ternários: pesos que assumem só três valores, -1, 0 e +1, em vez de números de precisão cheia. Isso reduz o tamanho do modelo.
- FP16: formato de números de precisão média-alta, usado como referência no modelo original.
- Prompt: o texto que descreve a imagem que você quer gerar.
- Semente (seed): número que define o ponto de partida aleatório da geração. A mesma semente com o mesmo prompt gera a mesma imagem.
- Steps: número de passadas que o modelo faz para refinar a imagem.
- Artefato: defeito visual na imagem, como manchas, distorções ou traços que não deveriam estar lá.
- Memória unificada: memória compartilhada entre processador e placa gráfica no chip do iPhone.
- Offline e on-device: o modelo roda no próprio aparelho, sem enviar o prompt nem a imagem para um servidor.

## Para onde ir depois

- Pratique gerando três imagens com o mesmo prompt e três sementes diferentes, e compare o resultado.
- Teste o campo Steps com 4 e 6, usando um prompt com texto, e veja a diferença no letreiro.
- Leia o model card oficial da PrismML para entender as recomendações de uso e a configuração de Steps.
- Veja o código de demonstração no repositório oficial do GitHub, se quiser entender como o modelo é usado fora do app.

Fonte: <https://github.com/PrismML-Eng/Bonsai-Image-Demo>

## Além do vídeo

- Versão ternária de 1,58 bits descrita pela PrismML e a comparação de tamanho com o FP16 original em detalhe.
- Detalhes de como o autor usou ComfyUI e Upscayl no PC antes de testar o app.
- Ferramenta Artcraft e o uso dela com Claude, citada em outro conteúdo relacionado.
