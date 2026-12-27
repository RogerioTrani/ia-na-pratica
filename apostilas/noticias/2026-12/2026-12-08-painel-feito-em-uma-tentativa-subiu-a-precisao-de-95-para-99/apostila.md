# Painel feito em uma tentativa subiu a precisão de 95% para 99%

_2026-12-08 · noticia_

Esta apostila explica o caso em que um executivo da NVIDIA montou um painel de rastreamento de laptops a partir de uma descrição, usando o Perplexity Computer. Você vai entender o que é um orquestrador de modelos de IA e por que a ordem descrever o resultado, construir e depois refinar faz diferença. Também vai saber ler os números de 95% para 99% e o que eles não provam. Ao final, você consegue montar um primeiro rascunho com uma descrição clara e conferir o que a ferramenta entrega.

## O fato

Um executivo da NVIDIA contou, em post oficial da empresa, que usa o Perplexity Computer no trabalho. O caso mais concreto é um painel que acompanha os sistemas de laptop atuais e antigos do mercado, reunidos num só lugar. Ele descreveu o resultado que queria e pediu que a ferramenta construísse o painel. Segundo o relato, o painel ficou pronto em uma tentativa e foi refinado com o uso.

O mesmo executivo relata outro uso: uma keynote para executivos, preparada em cima da hora, cujos primeiros slides foram gerados pela ferramenta e depois refinados com novas perguntas e pedidos.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## Por que isso importa

Montar um painel de mercado à mão exige coletar dados, organizar, padronizar e atualizar tudo sempre que algo muda. Em qualquer área que acompanha produtos e concorrentes, esse trabalho nunca termina, porque sempre aparece um modelo novo para encaixar.

O caso mostra uma forma diferente de trabalhar. Em vez de começar por uma tela vazia ou por uma planilha, a pessoa começa por uma descrição do que quer ver pronto. A ferramenta então transforma essa descrição numa primeira versão funcional, que a pessoa corrige com o tempo.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## O caso do painel de laptops

O painel rastreia sistemas de laptop que estão no mercado e também os que já saíram de linha. Tudo fica num único lugar, o que evita manter várias fontes separadas e conferir uma por uma.

Exemplo: imagine uma lista de modelos que você acompanha, com o nome do sistema, a data de lançamento e o status atual. Em vez de preencher essa lista linha por linha, você descreve as colunas, os filtros e o que quer ver, e pede a construção. O executivo relata que foi isso que fez.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## Como funciona o orquestrador

![O orquestrador fica entre o resultado pedido e os modelos de IA que ele coordena.](figuras/04-como-funciona-o-orquestrador.png)

_O orquestrador fica entre o resultado pedido e os modelos de IA que ele coordena._

Segundo o executivo, o Perplexity Computer orquestra modelos de IA. Orquestrar, neste caso, quer dizer coordenar: em vez de você escolher um modelo para cada etapa, o sistema decide qual modelo atende melhor cada parte da tarefa.

Para o usuário, isso muda a pergunta. Em vez de saber qual modelo usar, a pessoa define o que quer como resultado. O executivo chama essa camada de botão fácil, porque ela tira da pessoa a decisão sobre qual modelo usar e a deixa com o objetivo do trabalho.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## O método: descreva o resultado e peça a construção

![Método em três passos: descrever o resultado, pedir a construção e fazer os ajustes.](figuras/05-o-metodo-descreva-o-resultado-e-peca-a-c.png)

_Método em três passos: descrever o resultado, pedir a construção e fazer os ajustes._

O executivo disse à ferramenta qual saída queria e pediu que construísse. O painel foi construído em uma tentativa, e só depois foi refinado com o uso. A ordem importa: primeiro o resultado bem descrito, depois os ajustes.

Isso significa que a primeira versão já tem valor. Ela não precisa ser perfeita. Ela serve para mostrar o que a ferramenta entendeu do seu pedido, e os ajustes corrigem o que ficou fora do esperado.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## Os números

![Precisão do mapeamento do painel: 95% antes dos ajustes e 99% depois, no caso relatado.](figuras/06-os-numeros.png)

_Precisão do mapeamento do painel: 95% antes dos ajustes e 99% depois, no caso relatado._

O caso traz uma medida de precisão e um prazo. Os dois números valem para o caso relatado, não para qualquer uso da ferramenta.

- 95%: precisão do mapeamento do painel antes dos ajustes. É a proporção de acerto medida pelo executivo sobre o próprio painel, não um índice padrão do mercado.
- 99%: precisão do mapeamento depois dos ajustes. O ganho de 4 pontos percentuais veio do ciclo de refinamento, e o relato não detalha quantos ajustes foram feitos.
- Uma tentativa: a construção inicial do painel foi feita numa única solicitação. Isso indica o ponto de partida, mas não mostra o tempo total gasto com a ferramenta.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## Da keynote de última hora ao refinamento

O segundo caso mostra o mesmo método fora de painéis. A keynote foi preparada em cima da hora. A ferramenta gerou os primeiros slides, e o executivo voltou a ela com novas perguntas e pedidos para refinar a apresentação.

Segundo o relato, o tempo que sobrou passou a ser usado para definir estratégias para atacar um mercado específico e para resolver problemas junto de parceiros. O ganho descrito é de agenda, e não uma medida financeira.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## O que muda para você

Na prática, você ganha tempo na largada, porque a primeira versão sai da descrição, não de uma tela vazia. Você ganha qualidade no acabamento, porque o tempo que antes ia para montar passa a ir para corrigir o que ficou errado.

Exemplo: você precisa de uma apresentação para amanhã. Em vez de começar pelos slides em branco, descreve a mensagem principal, o público e os pontos que não podem faltar. A ferramenta gera os primeiros slides, e você passa o tempo que sobrou revisando os argumentos e as perguntas que o público pode fazer.

## O que fazer hoje

1. Escreva em uma frase o resultado que você quer. Onde: num documento simples ou na própria ferramenta. Resultado esperado: uma descrição clara do que deve existir no fim, com os campos e o objetivo.
2. Peça à ferramenta que construa essa saída, sem montar nada antes. Onde: no Perplexity Computer. Resultado esperado: uma primeira versão funcional do que você descreveu.
3. Confira a primeira versão contra a sua descrição, item por item. Resultado esperado: uma lista do que está certo e do que falta ou está errado.
4. Peça ajustes específicos, uma rodada por vez, e acompanhe a medida que importa para você. Resultado esperado: a precisão do que você acompanha pode subir com o refinamento ao longo do tempo, como no caso relatado, de 95% para 99%.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## O que conferir

- Fato relatado: os números e o método vêm do relato do próprio executivo, sobre o próprio caso. Não são um teste independente da ferramenta.
- Recorte: o caso do painel mede precisão de mapeamento. Para outras tarefas, a medida muda e precisa ser definida antes de qualquer conta.
- Revisão humana: qualquer dado do painel ou dos slides deve ser conferido contra a fonte original antes de ser usado em decisão ou apresentação.
- Hipótese: o ganho de tempo e de estratégia é a avaliação do executivo. Ele não traz um valor medido em horas.
- Dependência: a qualidade do resultado depende da clareza da descrição. Um pedido vago tende a gerar uma primeira versão vaga.

Fonte: <https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/>

## Glossário

- Orquestrador: sistema que coordena vários modelos de IA e decide qual deles atende cada parte de uma tarefa.
- Modelo de IA: programa treinado para gerar respostas, textos, imagens ou análises a partir de instruções.
- Painel: tela ou documento que reúne dados em um só lugar para acompanhamento.
- Precisão: proporção de acertos em relação ao total analisado.
- Refinamento: ajustes feitos sobre uma primeira versão, a partir de novas perguntas e pedidos.
- Keynote: apresentação principal de um evento, feita diante de uma plateia.

## Para onde ir depois

- Pratique com um tema que você já domina: escreva o resultado esperado, peça a construção e confira a primeira versão.
- Anote a medida que importa para o seu trabalho antes de começar, para saber se os ajustes melhoram o resultado.
- Repita o ciclo de refinamento uma vez por dia durante uma semana e registre o que mudou em cada rodada.

## Além do vídeo

- O executivo diz que a maioria dos projetos em que se envolve é medida em bilhões de dólares, não em milhões.
- Ele afirma que, se souber de um anúncio de concorrente, o tempo para agir é agora, e não na sexta-feira daquela semana.
- Segundo ele, a missão da empresa é criar uma empresa inteligente que transforma intenção em resultado, com segurança e na maior velocidade possível.
- Ele diz que insiste para que todos usem IA, sem abrir mão da qualidade da resposta.
- Ele afirma que não faz sentido líderes, gestores e analistas trabalharem sem a ferramenta.
- Segundo ele, qualquer ferramenta é adotada se faz as coisas acontecerem, e isso começa pela informação mais precisa.
- Ele descreve a Perplexity como parceira, em todos os momentos.
