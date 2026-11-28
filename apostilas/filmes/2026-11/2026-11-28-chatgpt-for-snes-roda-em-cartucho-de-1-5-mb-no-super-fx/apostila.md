# ChatGPT for SNES roda em cartucho de 1.5 MB no Super FX

_2026-11-28 · filme_

Um modelo de linguagem com cerca de 2,2 milhões de parâmetros roda dentro de um cartucho de Super Nintendo, no chip Super FX 2, e escreve respostas uma palavra por vez. Esta apostila explica como o experimento ChatGPT for SNES funciona, de onde vêm o treino e o livro de fatos, o que os números de tamanho significam e quais são os limites do modelo. Você vai saber quando usar a versão pura ou a versão com livro de fatos, e o que é preciso para rodar a ROM num console de verdade.

## O contexto

ChatGPT for SNES é um experimento não oficial projetado por Benj Edwards e codificado por agentes de IA. Trata-se de um programa de chat no estilo do ChatGPT para o Super Nintendo, que roda dentro do cartucho, sem servidor externo. A versão 0.7 é de 2 de novembro de 2026 e também pode ser jogada no navegador, em um emulador Snes9x.

O projeto não é feito nem aprovado pela OpenAI e não é feito nem aprovado pela Nintendo. Super NES é marca registrada da Nintendo. A página oficial é a do BX Foundry, que reúne o emulador no navegador e o download da ROM.

O interesse do experimento é didático: mostrar o mecanismo de um chat de modelo de linguagem funcionando com quase nenhum recurso computacional. Um chat, no fundo, é um modelo que gera texto uma palavra depois da outra. Aqui isso acontece numa máquina de décadas atrás.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## O modelo de 2,2 milhões de parâmetros

Parâmetros são os números ajustados durante o treino que guardam o que o modelo aprendeu. Os modelos por trás do ChatGPT têm bilhões deles. O modelo do cartucho tem cerca de 2,2 milhões, ou seja, é milhões de vezes menor.

Esse tamanho define o que ele consegue fazer. Sobra espaço para a ideia de um chat e quase nada além disso. Ele escreve a resposta uma palavra por vez, como os modelos grandes, mas numa escala que um console antigo aguenta.

Exemplo: pense em comparar um dicionário de bolso com uma biblioteca inteira. Os dois têm palavras, mas só a biblioteca cobre quase qualquer assunto. O modelo do cartucho é o dicionário de bolso.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## O chip Super FX 2

Quem faz a conta dentro do cartucho é o Super FX 2, chip projetado pela Argonaut Software, hoje Argonaut Games. Ele calcula cada palavra da resposta no próprio cartucho.

O hardware impõe um teto: o modelo inteiro precisa caber em poucos megabytes. A ROM da versão 0.7 tem 1,5 MB em arquivo zip, com um único arquivo .sfc, e esse limite de espaço decide o resto do projeto.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## O que o modelo sabe e onde ele erra

O modelo conhece cerca de 8.000 palavras. Ele erra bastante, às vezes com total confiança. Na versão principal, toda palavra escrita vem do modelo de linguagem.

A página do projeto avisa que ele não é um assistente útil: o modelo é milhões de vezes menor que os modelos por trás do ChatGPT. A página também traz o aviso de que o ChatGPT for SNES pode cometer erros.

Na prática, trate qualquer resposta como demonstração do mecanismo, nunca como informação confiável.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## Como o modelo pequeno foi treinado

Para um modelo tão pequeno aprender a conversar, alguém precisou produzir o material de estudo. As conversas de treino foram escritas pelo gpt-oss-120b, modelo de pesos abertos da OpenAI. Pesos abertos significa que os parâmetros do modelo estão disponíveis publicamente.

O pequeno aprende imitando o grande. Mesmo com esse uso de um modelo da OpenAI, o projeto não tem aval da OpenAI.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## A versão com livro de fatos

![O modelo decide quando consultar o livro de fatos e imprime o que ele diz.](figuras/06-a-versao-com-livro-de-fatos.png)

_O modelo decide quando consultar o livro de fatos e imprime o que ele diz._

A segunda versão acrescenta um livro de fatos: as frases iniciais de 150 mil artigos da Simple English Wikipedia, guardadas no arquivo de dados MSU-1 do cartucho. Ela também usa uma calculadora.

O modelo decide quando consultar o livro, de forma parecida com o ChatGPT pesquisando na web, e imprime o que o livro diz. Nessa versão, portanto, nem toda palavra vem do modelo: parte vem do livro.

O livro de fatos também pode trazer erros. Consultar uma fonte não torna a resposta automaticamente correta.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## Os números

![Tamanhos: ROM v0.7 de 1,5 MB, versão pura de 4 MB e versão com livro de 17 a 19 MB.](figuras/07-os-numeros.png)

_Tamanhos: ROM v0.7 de 1,5 MB, versão pura de 4 MB e versão com livro de 17 a 19 MB._

- 2,2 milhões de parâmetros: o tamanho do modelo. É milhões de vezes menor que os modelos por trás do ChatGPT, que têm bilhões. Não dá para concluir daí que ele seja útil para tarefas reais.
- Cerca de 8.000 palavras: o vocabulário do modelo. Palavras fora desse conjunto ele não conhece.
- 1,5 MB: tamanho do zip da ROM v0.7, com um arquivo .sfc.
- Cerca de 4 MB: o que a versão pura carrega na primeira visita no navegador.
- Cerca de 19 MB: o que a versão com livro de fatos carrega no navegador. O download da build com livro de fatos para console é um zip de 17 MB, com o .sfc e o arquivo .msu.
- 150 mil artigos: quantos artigos da Simple English Wikipedia contribuem com suas frases iniciais para o livro de fatos.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## Como funciona na prática

No navegador, aperte Start (Enter) na tela de título, digite no teclado e aperte Enter para enviar. Cada letra demora um pouco a aparecer, porque a página move o cursor no teclado na tela do próprio jogo.

Imagine que você escolhe a versão com livro de fatos e faz uma pergunta factual. O modelo pode decidir consultar o livro e imprimir o que ele diz, em vez de escrever tudo por conta própria. Na versão pura isso não acontece: toda palavra vem do modelo.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## Quem ganha e quem perde

Ganha quem quer entender o mecanismo de um chat sem a complexidade dos modelos grandes: tudo é pequeno o bastante para ser estudado e jogado num console. Ganha também quem gosta de hardware retrô.

Perde quem espera um assistente. O modelo erra, conhece poucas palavras e, na versão com livro, ainda depende de um livro que pode conter erros.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## O que você pode fazer

1. Abra a página oficial do ChatGPT for SNES e escolha a versão: a pura (cerca de 4 MB) ou a com livro de fatos (cerca de 19 MB). Resultado esperado: o emulador carrega e mostra a tela de título.
2. Aperte Enter na tela de título. Resultado esperado: o chat abre e aceita digitação.
3. Digite no teclado e aperte Enter para enviar. Backspace apaga e Page Up e Page Down rolam o texto. Resultado esperado: as letras aparecem uma a uma e o modelo responde palavra por palavra.
4. Se preferir usar o teclado como controle, troque para o modo de controle: setas, X = A, Z = B, A = Y e Enter = Start. Resultado esperado: as teclas passam a agir como o controle do Super Nintendo.
5. Para rodar num console de verdade, baixe o zip da ROM v0.7 (1,5 MB, um arquivo .sfc) e use um cartucho flash com suporte a Super FX, como o FXPak Pro, ou um sd2snes com firmware atual. Resultado esperado: o jogo abre no console.
6. Em Chip Options, deixe SuperFX speed em Normal. Resultado esperado: o chip roda na velocidade prevista pelo projeto.
7. Para a build com livro de fatos, baixe o zip de 17 MB, que traz o .sfc e o .msu, e confirme que o seu cartucho tem suporte a MSU-1. Coloque os dois arquivos na mesma pasta, com os nomes sem alteração. Resultado esperado: o modelo consegue consultar o livro.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## O que conferir

- Não trate as respostas como confiáveis: o modelo erra, às vezes com confiança, e o livro de fatos também pode trazer erros.
- Confirme que o cartucho flash tem suporte a Super FX antes de baixar a ROM.
- Para a versão com livro de fatos, confirme o suporte a MSU-1 e mantenha o .sfc e o .msu na mesma pasta, com os nomes originais.
- Mantenha SuperFX speed em Normal em Chip Options.
- O projeto é não oficial: não é feito nem aprovado pela OpenAI nem pela Nintendo.

Fonte: <https://www.bxfoundry.com/chatgpt_snes/>

## Glossário

- Parâmetros: números ajustados no treino que guardam o que o modelo aprendeu.
- Modelo de linguagem: programa que gera texto escolhendo uma palavra depois da outra.
- Super FX: chip extra dentro de cartuchos de Super Nintendo que faz cálculos que o console sozinho não faria. Aqui, a versão Super FX 2 roda o modelo.
- Pesos abertos: modelo cujos parâmetros são publicados para qualquer pessoa baixar.
- gpt-oss-120b: modelo de pesos abertos da OpenAI que escreveu as conversas de treino.
- Livro de fatos: coleção das frases iniciais de 150 mil artigos da Simple English Wikipedia, que o modelo pode consultar.
- MSU-1: recurso que permite ao cartucho usar um arquivo de dados grande, como o .msu do livro de fatos.
- Cartucho flash: cartucho que carrega ROMs de um cartão de memória, como o FXPak Pro ou o sd2snes.
- ROM: arquivo com o conteúdo do cartucho; aqui, o arquivo .sfc.
- Snes9x: emulador de Super Nintendo usado na página para rodar o projeto no navegador.

## Para onde ir depois

Comece pelo emulador no navegador, testando as duas versões com as mesmas perguntas para ver o que muda quando o livro de fatos entra. Depois, se tiver um cartucho flash compatível, rode a ROM v0.7 no console.

Quem gostou do projeto pode conhecer o Séance, que roda um pequeno modelo de linguagem num NES de verdade. Mais informações estão na página do BX Foundry.

Fonte: <https://bxfoundry.com/>

## Além do vídeo

- O modo de digitação e o modo de controle: no navegador, o teclado pode simular o controle (setas, X = A, Z = B, A = Y, Enter = Start), e há botões de toque que também funcionam, com B apagando.
- Cada letra demora a aparecer porque a página move o cursor no teclado na tela do próprio jogo.
- O projeto traz fotos de um chat rodando num Super Nintendo real, com TV de tubo e um cartucho flash sd2snes.
- O projeto Séance, que roda um modelo de linguagem minúsculo num NES de verdade.
