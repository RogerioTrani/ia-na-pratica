# Bilhões escalando Transformers, e o Google sugere um atalho

_2026-12-10 · noticia_

Esta apostila explica o paper do Google sobre RNNs com memory caching, uma tentativa de tirar das redes recorrentes a amnésia que as afasta dos Transformers. Você vai entender por que contexto longo encarece a IA, o que é a complexidade quadrática e por que a arquitetura Transformer domina os modelos atuais. Também vai ver como um cache dinâmico muda a forma de lembrar do texto e o que o paper afirma sobre precisão e custo. Ao final, você saberá separar o que é resultado reportado do que ainda é hipótese.

## O fato

O Google publicou um paper sobre RNNs com memory caching, que são redes neurais recorrentes que guardam um cache da memória enquanto leem o texto. Segundo o paper, essas RNNs empatam com os Transformers em contextos gigantescos, mantendo a precisão, e reduzem o custo computacional que cresce muito com textos longos.

Por que isso chama atenção: o custo de rodar IA com texto longo é um dos principais limites de uso dessa tecnologia. Se a alternativa mantém a precisão e fica mais barata, a conta de quem usa IA com documentos grandes muda.

## A arquitetura Transformer

O Transformer é a arquitetura publicada em 2017 que está na base de ChatGPT, Claude e Gemini. Ela tem mais de nove anos, e por isso é a base de boa parte das IAs de texto que as pessoas usam hoje.

O artigo original que apresentou a arquitetura se chama Attention Is All You Need. Ler esse paper ajuda a entender de onde vem a atenção, o mecanismo que compara cada parte do texto com as outras.

Fonte: <https://arxiv.org/abs/1706.03762>

## O problema: contexto longo e complexidade quadrática

Num prompt gigante, o Transformer precisa processar cada palavra contra todas as outras. Esse modo de funcionar é o que se chama complexidade quadrática: o trabalho cresce com o quadrado do tamanho do texto. Na prática, isso quer dizer que, quando o texto dobra, o trabalho quadruplica.

Por isso o custo de processamento explode com contexto longo. A IA não fica apenas um pouco mais lenta; a conta de rodar o modelo sobe de forma acelerada, e é aí que contexto longo sai caro.

## A alternativa antiga: RNNs e a amnésia

![Uma RNN lê em sequência, guarda um resumo do passado e acaba esquecendo o começo.](figuras/04-a-alternativa-antiga-rnns-e-a-amnesia.png)

_Uma RNN lê em sequência, guarda um resumo do passado e acaba esquecendo o começo._

As redes neurais recorrentes, as RNNs, leem o texto em sequência e guardam um resumo do que já passou. Por causa disso, elas são rápidas e baratas, porque não precisam comparar cada palavra com todas as outras.

O problema é que esse resumo funciona como uma memória rígida. Num documento muito longo, a rede acaba esquecendo o começo. Essa amnésia é o motivo pelo qual as RNNs perderam espaço para os Transformers em textos grandes.

## A virada: um cache dinâmico

![Memória rígida comprime o texto num resumo; cache dinâmico guarda pontos enquanto lê.](figuras/05-a-virada-um-cache-dinamico.png)

_Memória rígida comprime o texto num resumo; cache dinâmico guarda pontos enquanto lê._

A ideia do paper é trocar a memória rígida por um cache dinâmico, montado enquanto a rede lê. Em vez de comprimir todo o texto num resumo só, a rede guarda pontos de memória pelo caminho.

Imagine um botão de salvar: você não espera o fim da partida para registrar o progresso, vai salvando pontos ao longo do jogo. Quando precisa lembrar de algo lá do começo, a rede tem onde buscar. Esse é o sentido do nome memory caching, cache de memória.

## A rede escolhe o que guardar

![A própria rede escolhe quais partes guardar e consulta só o que selecionou.](figuras/06-a-rede-escolhe-o-que-guardar.png)

_A própria rede escolhe quais partes guardar e consulta só o que selecionou._

Um ponto central do mecanismo é que ninguém define à mão o que deve ser salvo. A própria rede escolhe, de forma ativa, quais partes da memória importam mais e merecem ficar no cache.

Essa seleção traz menos desperdício. A rede não precisa carregar o texto inteiro de novo; ela consulta apenas o que selecionou. É essa escolha que diferencia o cache de uma memória fixa.

## O resultado, segundo o paper

O paper afirma que, em contextos gigantescos, essas RNNs empataram com os Transformers e mantiveram a precisão. A diferença está no custo computacional, que cai de forma relevante.

Na prática, a proposta é manter a precisão que você já conhece sem pagar o preço de comparar tudo com tudo. O resultado vale para os contextos e as condições testados no paper, e é isso que a seção de cuidados detalha.

## O que muda para você

Se a alternativa com cache se confirmar em uso real, o custo de trabalhar com texto longo pode cair. Isso afeta quem cola relatórios, contratos, livros ou históricos de conversa grandes em uma IA.

Exemplo: imagine que você cole um relatório de duzentas páginas e pergunte sobre um detalhe do primeiro capítulo. Com um modelo que esquece o começo, a resposta fica sem base. Com uma memória que guarda pontos ao longo da leitura, a IA tem onde buscar esse detalhe sem reprocessar tudo.

## O que conferir

- O empate com os Transformers é um resultado reportado pelo paper, não uma comparação feita em produtos de uso diário.
- A vantagem de custo vale em contextos gigantescos; em textos curtos, a diferença pode não aparecer.
- A precisão mantida é a afirmação do paper, e não se estende automaticamente a todas as tarefas de IA.
- Que a alternativa vira padrão nos produtos que você usa é uma hipótese, e não um fato anunciado pela notícia.
- Antes de confiar em um resultado de IA em trabalho importante, confira o conteúdo com revisão humana, qualquer que seja a arquitetura por trás.

## Glossário

- RNN: rede neural recorrente, que lê o texto em sequência e guarda um resumo do que já passou.
- Transformer: arquitetura de rede neural publicada em 2017, que compara cada parte do texto com as outras e está na base de ChatGPT, Claude e Gemini.
- Complexidade quadrática: crescimento do trabalho com o quadrado do tamanho da entrada; dobrar o texto quadruplica o trabalho.
- Memory caching: técnica de guardar pontos de memória enquanto a rede lê, em vez de comprimir tudo num resumo só.
- Cache: área de armazenamento temporário de informações, usada para consultar rapidamente o que já foi processado.
- Amnésia (em IA): perda de informações do começo de um texto longo quando a memória do modelo não as retém.
- Precisão: qualidade das respostas do modelo, medida pelo critério de cada teste.

## Para onde ir depois

- Leia o paper original do Transformer, Attention Is All You Need, para entender a atenção antes de comparar com as RNNs.
- Compare, com suas palavras, o que muda entre uma memória rígida e um cache dinâmico, usando o exemplo do relatório longo.
- Observe, nas próximas notícias, se os resultados de custo e precisão vêm com o contexto e o teste em que foram medidos.

Fonte: <https://arxiv.org/abs/1706.03762>

## Além do vídeo

- A rede define sozinha o que salvar no cache.
