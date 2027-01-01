# Muse, da Meta, refez o Lampião em clipes animados

_2027-01-01 · noticia_

Esta apostila explica o Muse, o agente de IA da Meta, e o método de preparo que transforma uma ideia solta em um vídeo animado. O Muse executa tarefas no computador de mesa, como organizar arquivos, sempre com a permissão de quem usa, e o canal o apresenta como a inteligência artificial grátis da Meta. O ponto central é o preparo antes da geração: roteiro, personagens, cenas e prompts fechados e conferidos por um script. Depois de ler, você vai saber montar o pedido de teste com três cenas e rodar o vídeo inteiro só depois dele. O exemplo de fundo é o Lampião, gerado no Muse com imagem, movimento e narração.

## O fato

O Muse é o agente de IA da Meta, disponível como aplicativo para macOS ou Windows, no computador de mesa. Entre as tarefas que a página oficial de download descreve estão a organização de arquivos e o preenchimento de formulários, além da leitura de dados de Mensagens, Calendário e Notas. Tudo isso acontece com a autorização de quem usa.

O canal tomou como referência um short de animação que passou de quase 3 milhões de visualizações. Depois, gerou uma versão da história do Lampião no mesmo estilo, com personagem que mantém o rosto, narração, câmera em movimento e imagem animada. Os clipes saíram direto do Muse.

Fonte: <https://ai.meta.com/muse/download/>

## Por que isso importa

Um agente é um programa de IA que executa tarefas no seu computador. Um chat de IA responde em texto dentro da janela, enquanto o agente age sobre arquivos e aplicativos que você autorizou. Por isso, o pedido precisa estar claro antes de o agente começar.

No caso do vídeo, o canal descreve o que acontece quando alguém escreve uma ideia solta e espera o resultado. O personagem troca de rosto a cada cena, aparece texto torto na imagem e o vídeo perde o ritmo. O canal atribui isso à falta de preparo antes da geração, com roteiro, personagens, cenas e prompts bem feitos.

Para organizar esse preparo, o método usa uma skill. Ela é um manual de instruções que você entrega à IA uma vez, e a IA segue sempre do mesmo jeito em toda conversa. Na prática, o pacote é uma pasta compactada em zip. Dentro dela estão o arquivo principal, skill.md, com as instruções em texto, e scripts, que são programas curtos rodados pela própria IA.

## Os seis níveis, da ideia à geração

O método tem seis níveis, e cada um entrega o material para o seguinte. O primeiro é a ideia, que pode ser um pedido de uma linha com duração, formato, estilo da arte e idioma. Se algum desses itens faltar, a skill faz no máximo uma rodada de perguntas e usa o padrão para o que ficar sem resposta.

O segundo nível é o roteiro de vídeo, escrito para ser ouvido. As frases são curtas, com uma ideia por frase, e o ritmo fica em cerca de duas palavras e meia por segundo. Um vídeo de dois minutos cabe em torno de 300 palavras. A estrutura tem um gancho nos três primeiros segundos, com o momento mais forte, uma subida em que cada frase puxa a próxima, uma virada anunciada antes de acontecer e um fecho com pergunta de dois lados.

A skill também separa o que é fato do que é dramatização. Datas, nomes e números são fatos, e ela lista quais usou. As falas dos personagens são marcadas como dramatização. A violência aparece só sugerida, com clarão, fumaça e um objeto caído no chão.

Os níveis três, quatro e cinco, que são personagens, cenas e conferência, estão nas seções seguintes. O nível seis é a geração no Muse.

## Personagens e estilo fixos

Cada personagem é descrito uma única vez, em inglês, porque os geradores de imagem entendem melhor esse idioma. Nos prompts, a cena cita apenas o nome entre chaves, como lampião entre chaves. O script troca esse nome pela descrição completa, igual em todas as cenas. É esse mecanismo que impede o personagem de mudar de cara de uma cena para outra.

No exemplo do Lampião, a folha descreve um homem de cerca de 30 anos, com óculos redondos de aro fino, chapéu de couro em meia-lua cheio de estrelas, duas cartucheiras cruzadas e rifle no ombro. O caso todo teve seis personagens.

O estilo também fica fixo. Uma frase vai ao fim de todas as imagens, com animação 2D de cinema, traço de graphic novel e luz de fim de tarde. Assim, cada cena muda de conteúdo, mas a arte segue a mesma.

## Cenas e prompts

![A cena tem quatro campos: narração, imagem na tela, movimento da câmera e som.](figuras/05-cenas-e-prompts.png)

_A cena tem quatro campos: narração, imagem na tela, movimento da câmera e som._

Cada frase do roteiro de vídeo vira uma cena de dois a cinco segundos. A cena tem quatro campos: a narração, o que aparece na tela, o movimento da câmera e o som. Exemplo: para a frase sobre o cerco ao sítio, a tela mostra a volante a cavalo vindo na direção da câmera, a câmera afasta devagar e o som é de galope.

Uma regra mantém o vídeo vivo: nunca dois planos iguais seguidos. A sequência alterna aberto, médio e close.

Para cada cena saem dois prompts, em inglês. O de imagem indica o plano, quem aparece, a ação, o lugar e a luz, e nunca pede texto escrito na imagem, porque a IA costuma errar as letras. O de movimento indica o que se mexe e como a câmera anda. Em uma cena de tiro, ele descreve o clarão no cano, a fumaça branca, o coice do rifle e a câmera que se aproxima devagar.

## Conferência antes da geração

Todas as cenas vão para um arquivo chamado cenas.json. Depois disso, o script pacote.py confere cena por cena antes de qualquer geração.

Na primeira rodada, com 37 cenas, a conferência achou seis problemas. Quatro cenas tinham entre 6,8 e 8,4 segundos, longas demais para manter o ritmo. Havia um cartaz que pedia texto na imagem, e um personagem estava na folha, mas não aparecia em nenhum prompt. Depois das correções, a rodada saiu sem aviso, com 44 cenas, seis personagens e 88 prompts.

Erros graves travam a conferência. No teste do canal, um personagem inexistente e um campo vazio fizeram o script parar com dois erros antes de seguir.

## Teste de três cenas antes do vídeo inteiro

O Muse pede aprovação para acessar a web ou instalar um programa, e não faz isso sem a sua permissão. Esses pedidos costumam aparecer nos primeiros minutos da geração. Por isso, o pedido de teste, com só as três primeiras cenas, roda primeiro, e o vídeo inteiro vem depois.

O pacote completo sai com cinco arquivos: o roteiro para voz, a tabela das cenas com o tempo de cada uma, as legendas, o pedido completo para o Muse e o pedido de teste com as três primeiras cenas.

## Exemplo completo: o Lampião

No fim do processo, o caso tem 44 cenas, seis personagens e 88 prompts, com duração estimada de 2 minutos e 28 segundos. Os clipes gerados no Muse têm 10 segundos cada, na vertical, e o personagem segue igual de uma cena para outra.

O segundo script, montar.py, usa só Python e FFmpeg. Ele dá movimento de câmera às imagens paradas, alternando entre aproximar e afastar. Corta cada clipe no tempo da cena e ajusta a duração à narração, para nada sair fora de sincronia. No teste com quatro imagens, um clipe curto e 16 segundos de áudio, saiu um MP4 vertical de 1080 por 1920 com legenda.

## Os números

- 6,8 a 8,4 segundos: faixa das quatro cenas que a conferência marcou como longas. Cena longa tende a ficar parada e cansar o espectador, segundo o canal.
- 2 a 5 segundos: duração-alvo de cada cena no método.
- Cerca de 300 palavras: Roteiro de dois minutos, no ritmo de duas palavras e meia por segundo.
- 37 cenas e 6 problemas: resultado da primeira rodada. Os 6 problemas são 4 cenas longas, 1 cartaz com texto na imagem e 1 personagem fora dos prompts.
- 44 cenas, 6 personagens e 88 prompts: resultado depois das correções. Os 88 prompts são 2 por cena, um de imagem e um de movimento.
- 2 minutos e 28 segundos: duração estimada do vídeo final no caso do teste.
- Até 1 rodada de perguntas: o que a skill faz antes de usar o padrão para o que ficou sem resposta.
- 8 cenas por vez: tamanho de cada lote na opção para vídeos maiores.
- O que não dá para concluir: esses números vêm de um único caso do canal. Eles não mostram que o mesmo resultado se repete em outro tema.

## O que muda para você

Exemplo: Você quer um vídeo vertical de dois minutos. Antes de abrir o Muse, escreve a ideia, monta um roteiro de cerca de 300 palavras, cria a folha de personagens e divide o roteiro em cenas de dois a cinco segundos. Só depois disso você gera. Se pular essas etapas, o resultado tende a repetir o problema do teste sem preparo: rosto trocado e texto torto.

Na prática, o trabalho maior fica antes da geração, e a geração começa pelo teste de três cenas.

## O que fazer hoje

![Do download do Muse ao pedido de teste, em cinco etapas.](figuras/11-o-que-fazer-hoje.png)

_Do download do Muse ao pedido de teste, em cinco etapas._

1. Baixe o aplicativo em https://ai.meta.com/muse/download/, na versão para macOS ou Windows. Resultado esperado: o Muse instalado no computador de mesa.
2. Abra uma conversa nova no Muse, clique no sinal de mais, anexe o zip da skill e envie junto com o pedido da ideia. Resultado esperado: a skill lê as instruções e faz, no máximo, uma rodada de perguntas.
3. Responda as perguntas ou deixe o padrão para o que faltar. No fim, você tem o roteiro de vídeo, a folha de personagens e as cenas com seus prompts, prontos para conferência.
4. Cole no Muse o pedido de teste, com as três primeiras cenas. Resultado esperado: o Muse gera a imagem de cada cena, anima e salva tudo em ordem.
5. Aprove os pedidos do Muse, como acessar a web ou instalar um programa, quando aparecerem. Resultado esperado: a geração segue somente com a sua permissão.
6. Se o teste saiu como esperado, mande o resto em partes. Para vídeo maior, use a opção de lote com oito cenas por vez. No fim, as cenas ficam na mesma ordem do roteiro de vídeo.
7. Depois da geração, rode o montar.py para juntar imagens, clipes e narração. Resultado esperado: um MP4 vertical com legenda.

## O que conferir

- Permissões: O Muse pede aprovação para acessar a web ou instalar programas, e não faz isso sem a sua permissão.
- Plataforma: O aplicativo de computador roda em macOS ou Windows, no computador de mesa. A página oficial de download cita apenas essas duas plataformas de computador.
- Uso gratuito: O vídeo apresenta o Muse como a inteligência artificial grátis da Meta.
- Falas e fatos: As falas dos personagens são dramatização. Datas, nomes e números precisam ser conferidos na fonte antes de entrar no roteiro de vídeo.
- Teste de um caso: Os números deste texto vêm de um caso só. Não dá para concluir, a partir deles, que o mesmo resultado se repete em outro tema.
- Violência: A skill sugere violência sem mostrá-la, com recursos como clarão, fumaça e objeto no chão.

## Glossário

- Agente de IA: Programa de IA que executa tarefas no computador, com a permissão de quem usa.
- Skill: Manual de instruções que se entrega à IA uma vez e que ela segue em todas as conversas.
- Script: Programa curto que a própria IA roda sozinha.
- Prompt: Texto de pedido enviado a um gerador de imagem ou de movimento.
- Cena: Trecho de 2 a 5 segundos, com narração, imagem, movimento de câmera e som.
- Folha de personagens: Descrição fixa de cada personagem, escrita uma única vez.
- Gancho: Os três primeiros segundos do vídeo, com o momento mais forte.
- Conferência: Checagem cena por cena feita pelo script antes da geração.
- Lote: Grupo de cenas enviado ao Muse de uma vez.
- FFmpeg: Ferramenta para editar vídeo e áudio, usada pelo script montar.py.

## Para onde ir depois

- Rode o teste de três cenas com uma ideia sua, de uma linha.
- Escreva um roteiro para ouvir de dois minutos, com cerca de 300 palavras e gancho nos três primeiros segundos.
- Antes de gerar, confira se cada personagem da folha aparece em pelo menos um prompt.
- Quando o teste estiver aprovado, gere o restante do vídeo em lotes de oito cenas.

## Além do vídeo

- Instalação da skill no Claude, anexada na conversa ou enviada uma vez nas configurações de skills.
- Explicação de como o roteiro foi dividido em partes para a geração, além da tabela com o tempo de cada cena.
