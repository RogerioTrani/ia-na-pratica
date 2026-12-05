# Discovery Loop diz ter feito do zero o que costuma ser comprado

_2026-12-04 · noticia_

Esta apostila explica o anúncio da Discovery Loop, startup de Jeff Dean que captou uma rodada seed de 1,2 bilhão de dólares e diz ter construído do zero a própria infraestrutura com agentes de IA. Você vai entender o que é uma rodada seed, por que construir a base por dentro é diferente de comprá-la pronta e o que são as peças citadas, como controle de versão e escalonador de cluster. Também verá quais números foram divulgados, o que cada um significa e o que ainda não se sabe. No fim, terá um roteiro para testar a ideia em um módulo pequeno e uma lista de cuidados antes de acreditar nas promessas.

## O fato

![Dean saiu do Google em agosto de 2026; a rodada foi anunciada em 2 de dezembro.](figuras/01-o-fato.png)

_Dean saiu do Google em agosto de 2026; a rodada foi anunciada em 2 de dezembro._

Em 2 de dezembro de 2026, Jeff Dean anunciou que sua startup, a Discovery Loop, captou uma rodada seed de 1,2 bilhão de dólares. Dean deixou o Google em agosto daquele ano, quando lançou a empresa junto com outros pesquisadores de destaque. A rodada foi liderada pela Radical Ventures e pela Khosla Ventures.

A Discovery Loop é uma public benefit corporation. Segundo Dean, o objetivo é levar os benefícios da ciência e da tecnologia ao mundo mais rápido. A empresa não detalhou quais produtos pretende vender. A TechCrunch relata que a startup vai usar IA para conduzir experimentos de pesquisa, cujos resultados podem se transformar em produtos.

O ponto técnico do anúncio é que, segundo Dean, a equipe construiu toda a própria infraestrutura do zero, usando agentes de IA. Essa afirmação é o que torna o caso interessante para quem programa.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## Por que isso importa

Quando uma empresa de tecnologia precisa de ferramentas básicas, como sistema de versões para o código, armazenamento distribuído ou um programa que distribui tarefas entre servidores, ela costuma comprar essas peças prontas ou adaptar projetos abertos. Isso economiza tempo, mas limita o que a equipe pode mudar. A Discovery Loop afirma ter feito o caminho inverso: construir essas peças por dentro.

A diferença importa porque a infraestrutura define o ritmo de quem pesquisa. Se a equipe controla o sistema, pode alterar cada parte para rodar os experimentos do jeito que quer. Segundo Dean, a construção interna também permite melhorar os sistemas automaticamente a partir dos resultados observados.

O outro conceito central é o de agente de IA: um sistema que executa uma sequência de tarefas e toma pequenas decisões sozinho para chegar a um objetivo. No anúncio, os agentes aparecem em duas funções: construir a base e, depois, refinar as próprias ferramentas internas.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## A rodada de 1,2 bilhão de dólares

Uma rodada seed é o primeiro grande ciclo de investimento de uma startup. Neste caso, o valor anunciado foi de 1,2 bilhão de dólares, algo raro para uma empresa nesse estágio. Além de Radical Ventures e Khosla Ventures, participaram Lightspeed, Kleiner Perkins, Doerr Capital e a Alphabet, dona do Google.

A Radical Ventures é uma firma de capital de risco canadense focada em IA e foi cofundada pelos dois fundadores da Layer 6, startup de IA comprada pelo TD Bank em 2018. A rodada também reúne mais de 200 investidores-anjo, entre eles Geoffrey Hinton, Yann LeCun, John Hennessy, Jennifer Doudna, Fei-Fei Li, Raquel Urtasun e Vint Cerf. A presença desses nomes indica o interesse do setor, mas não garante resultado de produto.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## O time

A equipe atual tem 43 pessoas. Chegou a ela depois de cerca de 400 entrevistas, boa parte feita em uma cafeteria. Logo após o lançamento, o time recebeu milhares de currículos de pessoas que queriam participar do que estava sendo construído.

Três cofundadores vieram de grandes laboratórios. Sanjay Ghemawat é engenheiro sênior e fellow do Google. Quoc Le é pesquisador de IA e membro fundador do Google Brain. Oriol Vinyals é research scientist sênior do Google DeepMind. Segundo Dean, entre os primeiros contratados há medalhistas da ACM Prize in Computing e da International Olympiad in Informatics, além de ex-fundadores e líderes de equipe.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## A infraestrutura construída por dentro

Segundo Dean, a equipe construiu internamente quatro peças da base técnica. Cada uma resolve um problema diferente de quem desenvolve software e roda experimentos em escala.

Esses itens costumam ser comprados ou adaptados de projetos abertos, em vez de construídos do zero. Por isso, o anúncio chama atenção: a base foi feita pela própria equipe.

- Controle de versão escalável: registra o histórico de alterações do código e de outros arquivos, e continua funcionando quando o volume de trabalho cresce.
- Sistema de arquivos distribuído: guarda arquivos em várias máquinas e os apresenta como se estivessem em um lugar só.
- Escalonador de cluster: decide em qual servidor cada tarefa vai rodar dentro de um conjunto de máquinas.
- Ferramenta de codificação organizada em torno de colaboração: ambiente em que várias pessoas escrevem e revisam código juntas.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## O ciclo de melhoria com agentes

![Um experimento revela desperdício, a ferramenta é ajustada e a mudança vale na rodada segu](figuras/06-o-ciclo-de-melhoria-com-agentes.png)

_Um experimento revela desperdício, a ferramenta é ajustada e a mudança vale na rodada segu_

Além de construir a base, os agentes são usados para melhorar as próprias ferramentas internas. Segundo Dean, o ciclo parte das observações: cada resultado de experimento alimenta a melhoria dos sistemas. O anúncio cita aspectos dos modelos, da infraestrutura e de subproblemas ligados a direções futuras de pesquisa.

Exemplo: imagine uma equipe que roda um experimento, nota que o sistema de agendamento desperdiça tempo e ajusta a ferramenta para a rodada seguinte. Se a ferramenta é de terceiros, a mudança depende do fornecedor. Se é própria, a equipe muda quando quiser. Esse é o argumento de Dean para construir por dentro.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## A alegação de produtividade

Dean afirma que a equipe é pelo menos 10 vezes mais produtiva por pessoa do que o que ele viu em outros lugares, com base em várias métricas. A TechCrunch entende que isso sugere que o uso de IA ampliou a produção de engenheiros muito experientes.

Satya Nadella, CEO da Microsoft, já comentou algo próximo: o trabalho dos programadores deixa de ser construir produtos diretamente e passa a ser construir os sistemas que permitem à IA construir produtos com rapidez. A reportagem cita essa ideia como possível explicação para ganhos como o relatado por Dean.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## Resultados iniciais

Dean disse que a startup já compartilhou alguns resultados iniciais com um pequeno grupo de empresas, que demonstrou interesse no que está sendo construído. Os detalhes desses resultados não foram divulgados.

Ainda não está claro se a Discovery Loop vai vender produtos, publicar descobertas científicas ou fazer as duas coisas. Para quem desenvolve, o recado prático é que montar a base com agentes pode encurtar o caminho entre a ideia e um teste rodando.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## Os números

- 1,2 bilhão de dólares: valor da rodada seed anunciada. É o total captado de uma vez, não receita nem lucro da empresa.
- Mais de 200 investidores-anjo: pessoas que aplicam dinheiro próprio em empresas em fase inicial. Participam da rodada, mas são menos decisivas do que os fundos que a lideraram.
- 43 pessoas: tamanho atual da equipe. Não diz nada sobre a qualidade do trabalho, mas mostra que o time segue pequeno.
- Cerca de 400 entrevistas: número de conversas feitas para montar a equipe atual. Indica o rigor da seleção, sem medir resultado.
- Milhares de currículos: quantidade recebida logo após o lançamento. Mede interesse, não contratações.
- 10 vezes: alegação de produtividade por pessoa, comparada ao que Dean viu em outros lugares. Não é uma medida padronizada e Dean não diz quais métricas usou.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## O que muda para você

Para quem programa, o caso mostra uma escolha de arquitetura. Comprar ou adaptar peças prontas é mais rápido no início e entrega boa parte do trabalho. Construir por dentro dá mais controle sobre cada experimento, mas exige manter tudo funcionando.

Exemplo: imagine uma equipe pequena que precisa de controle de versão. Ela pode assinar um serviço pronto, adaptar um projeto aberto ou construir o próprio sistema. Quanto mais peças internas, mais liberdade para mudar a ferramenta quando um experimento pedir, e mais trabalho para mantê-la.

## O que fazer hoje

1. Liste as peças da infraestrutura do seu projeto e marque cada uma como comprada, adaptada de projeto aberto ou construída por você. Resultado esperado: um mapa claro de onde está a dependência de terceiros.
2. Escolha um módulo pequeno, com começo e fim claros, para testar a ideia de montar parte da base com agentes. Resultado esperado: um teste rodando de ponta a ponta antes de comprometer toda a infraestrutura.
3. Anote o que você mediu no teste, com a métrica e a unidade usadas. Resultado esperado: um número que você consegue explicar, em vez de uma impressão sobre ganho de produtividade.

## O que conferir

A rodada é um fato divulgado pela empresa e relatado pela TechCrunch. O que a Discovery Loop vai vender ainda não foi revelado, e a própria reportagem diz que só o tempo mostrará se a empresa vai vender produtos, descobertas ou ambos.

A alegação de 10 vezes mais produtividade é de Dean. Ela não vem com as métricas usadas nem com resultados publicados. Trate como afirmação do fundador, não como medida comprovada.

A comparação com Nadella é uma conjectura, não uma informação sobre a empresa. A previsão de que captar mais dinheiro no futuro não deve ser problema também é opinião da TechCrunch, não fato.

Construir por dentro não é gratuito. Pode dar controle, mas exige manutenção e equipe com experiência para sustentar as peças. Antes de adotar a mesma abordagem, avalie esse custo no seu contexto.

Fonte: <https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed>

## Glossário

- Rodada seed: primeiro grande ciclo de investimento de uma startup, geralmente antes de receita consistente.
- Investidor-anjo: pessoa que aplica dinheiro próprio em uma startup em fase inicial.
- Public benefit corporation: tipo de empresa que declara um objetivo de benefício público além do lucro.
- Agente de IA: sistema que executa uma sequência de tarefas e toma pequenas decisões sozinho para chegar a um objetivo.
- Infraestrutura: as bases técnicas, como armazenamento, processamento e ferramentas, sobre as quais um produto roda.
- Controle de versão: sistema que registra o histórico de alterações de arquivos, como o código.
- Sistema de arquivos distribuído: armazenamento de arquivos espalhado por várias máquinas que aparece como se fosse um lugar só.
- Escalonador de cluster: programa que decide em qual servidor cada tarefa vai rodar dentro de um conjunto de máquinas.
- Ferramenta de codificação: ambiente que ajuda a escrever, testar e revisar código.

## Para onde ir depois

- Leia a reportagem completa da TechCrunch sobre a rodada e compare o que foi dito com o que foi comprovado.
- Acompanhe os próximos anúncios da Discovery Loop sobre produtos, resultados e métricas.
- Pratique o módulo pequeno do passo a passo e guarde as métricas de cada rodada de teste.

## Além do vídeo

- A Layer 6, startup de IA comprada pelo TD Bank em 2018 por cerca de 100 milhões de dólares, segundo a reportagem.
- A saída de Jeff Dean do Google em agosto, antes do lançamento da startup, com a repercussão no Vale do Silício.
- A comparação entre a construção interna do Google e a da Discovery Loop, e a observação de que o Google tem mais de 200.000 funcionários e forte burocracia interna.
- A ideia de que equipes pequenas, sem receita a proteger, tendem a se mover mais rápido.
- A observação de que a startup ainda não revelou produtos, mas afirma que compartilhou resultados iniciais com um grupo pequeno de empresas.
