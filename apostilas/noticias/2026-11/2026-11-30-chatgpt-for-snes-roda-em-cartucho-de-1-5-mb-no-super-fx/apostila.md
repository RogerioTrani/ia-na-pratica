# ChatGPT for SNES roda em cartucho de 1.5 MB no Super FX

_2026-11-30 · noticia_

Um modelo de linguagem com cerca de 2,2 milhões de parâmetros roda dentro de um cartucho de Super Nintendo, no chip Super FX 2, e escreve respostas uma palavra por vez. Esta apostila explica o experimento ChatGPT for SNES, como o modelo foi treinado, o que muda na versão com livro de fatos e quais são os limites do projeto. Depois de ler, você saberá escolher entre a versão pura e a versão com livro de fatos, testar no navegador e saber o que é preciso para rodar num console de verdade.

## O contexto

ChatGPT for SNES é um experimento não oficial desenhado por Benj Edwards e codificado por agentes de IA. O resultado é um programa de chat no estilo do ChatGPT para o Super Nintendo. A página oficial é da BX Foundry. A versão descrita aqui é a 0.7, de 2 de novembro de 2026.

O projeto não foi feito nem é endossado pela OpenAI nem pela Nintendo. Super NES é marca registrada da Nintendo. O nome lembra o ChatGPT porque a ideia é a mesma de um chat, mas o modelo é outro e muito menor.

O ponto do experimento é mostrar o mecanismo de um chat funcionando com quase nenhum recurso computacional. O próprio projeto avisa que não é um assistente útil.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## O modelo e o chip

![Modelo pequeno roda no chip Super FX 2 dentro do cartucho, sem servidor.](figuras/02-o-modelo-e-o-chip.png)

_Modelo pequeno roda no chip Super FX 2 dentro do cartucho, sem servidor._

Um modelo de linguagem pequeno, com cerca de 2,2 milhões de parâmetros, roda no chip Super FX 2 do cartucho. Esse chip foi projetado pela Argonaut Software, hoje Argonaut Games. Parâmetros são os números internos que o modelo aprendeu no treino; quanto mais deles, mais o modelo consegue guardar.

O modelo escreve a resposta uma palavra por vez, como os modelos grandes fazem. Na versão principal, chamada de pura, toda palavra escrita vem do modelo de linguagem. O cálculo acontece dentro do cartucho, sem servidor.

Para comparar: o projeto diz que o modelo é milhões de vezes menor que os modelos por trás do ChatGPT. O tamanho do download da ROM é de 1,5 MB (um zip com um arquivo .sfc), e é daí que vem a ideia de que um chat cabe em 1,5 MB.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## Como o modelo aprendeu a conversar

As conversas usadas no treino foram escritas pelo gpt-oss-120b, um modelo de pesos abertos da OpenAI. Isso quer dizer que um modelo grande gerou o material de estudo e o modelo pequeno aprendeu a partir dele.

Esse uso de um modelo aberto como fonte de exemplos não dá aval da OpenAI ao projeto. A página deixa claro que o experimento não é feito nem endossado por ela.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## Os limites do modelo

O modelo conhece cerca de 8.000 palavras e erra com frequência, às vezes com confiança. Um vocabulário desse tamanho limita o que ele consegue dizer, e a página avisa que o ChatGPT for SNES pode cometer erros.

Por isso, trate o projeto como demonstração. Ele mostra o princípio de um chat, e não serve para obter respostas em que você possa confiar.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## A versão com livro de fatos

A segunda versão acrescenta um livro de fatos: as frases iniciais de 150.000 artigos da Simple English Wikipedia, guardadas no arquivo de dados MSU-1 do cartucho. Ela também usa uma calculadora.

Como numa busca na web feita pelo ChatGPT, o modelo pode decidir consultar o livro e imprimir o que ele diz. O livro também pode conter erros, então a resposta continua exigindo conferência.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## Como funciona na prática

![Da tela de título ao chat: Start, digitação, Enter e resposta palavra por palavra.](figuras/06-como-funciona-na-pratica.png)

_Da tela de título ao chat: Start, digitação, Enter e resposta palavra por palavra._

No navegador, o jogo roda no emulador Snes9x. Na primeira visita, a página carrega cerca de 4 MB na versão pura e cerca de 19 MB na versão com livro de fatos. Pressione Start (Enter) na tela de título, digite no teclado e aperte Enter para enviar.

Cada letra demora um pouco para aparecer, porque a página move o cursor no teclado na tela do próprio jogo. Imagine que você digita uma frase curta: as letras surgem uma a uma, e só depois do Enter o modelo começa a escrever a resposta palavra por palavra.

Teclas no modo de controle: setas, X = A, Z = B, A = Y e Enter = Start. No modo de digitação, Backspace apaga e Page Up e Page Down rolam a tela. Em telas de toque, o botão B apaga.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## Os números

![Tamanhos em MB: ROM v0.7, versão pura, com livro de fatos e zip do livro.](figuras/07-os-numeros.png)

_Tamanhos em MB: ROM v0.7, versão pura, com livro de fatos e zip do livro._

- 2,2 milhões de parâmetros: o tamanho aproximado do modelo. É milhões de vezes menor que os modelos por trás do ChatGPT; não dá para concluir daí a qualidade exata das respostas, só que ela é limitada.
- Cerca de 8.000 palavras: o vocabulário do modelo.
- 1,5 MB: o tamanho do zip da ROM v0.7, com um arquivo .sfc.
- Cerca de 4 MB: o que a versão pura carrega no navegador na primeira visita.
- Cerca de 19 MB: o que a versão com livro de fatos carrega no navegador.
- 17 MB: o tamanho do zip da versão com livro de fatos para console, com o arquivo .sfc e o arquivo .msu.
- 150.000 artigos: o tamanho do livro de fatos, com as frases iniciais de cada artigo da Simple English Wikipedia.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## O que você precisa para rodar num Super Nintendo de verdade

Para a versão pura, baixe a ROM v0.7 (zip de 1,5 MB com um arquivo .sfc). É preciso um cartucho flash com suporte a Super FX, como um FXPak Pro ou um sd2snes com firmware atual. Em Chip Options, deixe SuperFX speed em Normal.

A versão com livro de fatos (zip de 17 MB, com o .sfc e o arquivo .msu) exige também suporte a MSU-1. Coloque os dois arquivos na mesma pasta, sem mudar os nomes.

A página mostra o projeto rodando num Super Nintendo com TV de tubo, a partir de um cartucho flash sd2snes.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## Linha do tempo

- 2 de novembro de 2026: lançamento da versão 0.7 do ChatGPT for SNES.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## O que ainda não se sabe

- O modelo erra com frequência, às vezes com confiança. Não use as respostas como informação confiável.
- O livro de fatos também pode conter erros.
- Sem aval da OpenAI nem da Nintendo: é um experimento não oficial.
- Para console, confira se o seu cartucho flash tem suporte a Super FX e, na versão com livro, a MSU-1.
- Não altere os nomes dos arquivos .sfc e .msu da versão com livro de fatos.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## O que você pode fazer

1. Abra a página oficial do ChatGPT for SNES (bxfoundry.com/chatgpt_snes) e escolha a versão: pura (cerca de 4 MB) ou com livro de fatos (cerca de 19 MB). Resultado esperado: o emulador carrega no navegador.
2. Pressione Enter na tela de título para dar Start. Resultado esperado: o chat aparece com o teclado na tela do jogo.
3. Digite sua mensagem e aperte Enter para enviar. Resultado esperado: as letras aparecem uma a uma e o modelo responde palavra por palavra.
4. Para testar num console, baixe a ROM v0.7 e copie para o cartucho flash com suporte a Super FX. Resultado esperado: o jogo abre no Super Nintendo.
5. Na versão com livro de fatos, copie os arquivos .sfc e .msu para a mesma pasta, sem mudar os nomes, num cartucho com MSU-1.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## Glossário

- Parâmetro: número interno que o modelo ajusta no treino; o conjunto deles guarda o que o modelo aprendeu.
- Modelo de linguagem: programa que escreve texto prevendo uma palavra de cada vez.
- Super FX: chip dentro de alguns cartuchos de Super Nintendo; o Super FX 2 roda o modelo.
- Cartucho flash: cartucho regravável que carrega ROMs, como o FXPak Pro e o sd2snes.
- MSU-1: recurso que permite ao cartucho ler um arquivo de dados grande, usado aqui para o livro de fatos.
- ROM (.sfc): arquivo com o conteúdo do jogo.
- Pesos abertos: modelo cujos pesos o público pode baixar, como o gpt-oss-120b.
- Snes9x: emulador de Super Nintendo usado na página.

## Para onde ir depois

Teste as duas versões no navegador e compare como o livro de fatos muda as respostas. Se quiser ver outro caso parecido, existe o Séance, que roda um modelo de linguagem pequeno num NES de verdade.

Fonte: <https://bxfoundry.com/chatgpt_snes/>

## Além do vídeo

- Controles do teclado e do toque no navegador (setas, X, Z, A, Enter, Page Up e Page Down).
- Detalhes de MSU-1 e dos nomes de arquivo da versão com livro de fatos.
- O projeto Séance, que roda um modelo pequeno num NES.
