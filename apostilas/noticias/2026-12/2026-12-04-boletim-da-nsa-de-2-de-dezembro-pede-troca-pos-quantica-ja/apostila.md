# Boletim da NSA de 2 de dezembro pede troca pós-quântica já

_2026-12-04 · noticia_

Este material explica o que a reportagem do New York Times diz sobre o pedido da NSA para que OpenAI e Anthropic pausem a pesquisa aberta em criptografia com IA. Também explica por que a agência pede a troca imediata para criptografia pós-quântica no boletim de 2 de dezembro. Você vai entender o que são ataques teóricos contra reticulados e por que a descoberta sobre eles importa. Ao final, saberá fazer um inventário do uso de criptografia em um sistema e ordenar o planejamento da troca, com os cuidados para não confundir teoria com ataque em uso.

## O fato

O New York Times informa que a NSA, agência de inteligência dos Estados Unidos, pediu recentemente à OpenAI e à Anthropic que pausem a pesquisa aberta em criptografia com IA. Segundo a reportagem, o pedido também limita o trabalho futuro sobre o tema a uma equipe pequena, que coordena de perto com a agência. Fontes ouvidas pelo jornal dizem que a solicitação foi feita nas últimas semanas.

No mesmo período, o boletim da NSA de 2 de dezembro pede a troca imediata para criptografia pós-quântica. A reportagem liga os dois fatos: o pedido às empresas vem depois de ataques teóricos contra reticulados estruturados, descobertos com ajuda de IA e relatados em privado pelos laboratórios.

## Por que isso importa

![A pergunta muda de quando será preciso trocar para quanto antes dá para trocar.](figuras/02-por-que-isso-importa.png)

_A pergunta muda de quando será preciso trocar para quanto antes dá para trocar._

Criptografia pós-quântica é um conjunto de algoritmos pensados para continuar seguros mesmo diante de computadores quânticos capazes de quebrar a criptografia usada hoje. Ela não é um produto que se instala de uma vez. É uma troca de algoritmos em sistemas, bibliotecas e protocolos, e essa troca leva tempo.

Por isso a pergunta muda. Em vez de perguntar quando será preciso trocar, a pergunta passa a ser quanto antes dá para trocar. Um sistema que guarda dados por anos pode ser alvo de quem coleta informação criptografada hoje para tentar abri-la no futuro. O boletim pede pressa justamente por causa desse tempo de migração.

## O pedido às empresas de IA

Pela reportagem, a pausa não vale para qualquer equipe. O pedido restringe o trabalho futuro a um grupo pequeno que coordena de perto com a agência. Ou seja, a pesquisa deixa de ser aberta e passa a ser feita em um circuito controlado.

Para quem depende desses avanços para planejar a própria migração, o efeito prático é que o avanço tende a ficar concentrado em poucas mãos. Quem programa sistemas precisa levar isso em conta ao planejar prazos, porque a informação sobre a criptografia mais forte pode chegar de forma mais lenta e com menos detalhes públicos.

## Ataques teóricos contra reticulados

O motivo do pedido está em uma base matemática chamada reticulado estruturado, usada por propostas de criptografia pós-quântica. Reticulado é uma estrutura de pontos organizados em um padrão regular, e a segurança de alguns algoritmos depende de quão difícil é resolver certos problemas sobre essa estrutura.

Os laboratórios de IA encontraram, com ajuda de IA, ataques teóricos contra essa base. A descoberta foi relatada em privado, sem detalhes públicos. Um ataque teórico mostra que a base pode ter fraqueza, mas não mostra, por si só, que a fraqueza já pode ser explorada na prática. Essa diferença é o ponto mais importante para não exagerar a notícia.

## O boletim da NSA de 2 de dezembro

![A ordem da migração: levantamento, depois plano por etapas, e por fim teste antes de produ](figuras/05-o-boletim-da-nsa-de-2-de-dezembro.png)

_A ordem da migração: levantamento, depois plano por etapas, e por fim teste antes de produ_

O boletim de 2 de dezembro pede que a troca para criptografia pós-quântica comece já, sem esperar uma ameaça concreta. A mensagem é de antecipação: quem espera o alerta chega tarde, porque a migração é lenta.

Na prática, a ordem do trabalho muda. Primeiro vem o levantamento de onde a criptografia atual está em uso. Depois, o plano de substituição, feito por etapas. Por fim, a troca deve ser testada antes de entrar em produção. O teste costuma ser a parte mais lenta, então deixá-lo para o fim é o erro mais comum.

## O que muda para você

Exemplo: imagine que você mantém um sistema que recebe dados de clientes e os guarda criptografados por anos. Hoje, a criptografia desse sistema funciona. A pergunta que o boletim faz é se ela continuaria segura se esses dados fossem coletados agora e abertos mais tarde.

Com isso em mente, você não precisa trocar tudo de uma vez. Você começa mapeando os pontos do sistema que usam criptografia e separa os que guardam dados por mais tempo. Esses são os primeiros a planejar, porque a janela de proteção deles é a mais longa.

## O que fazer hoje

1. Liste onde o seu sistema usa criptografia, incluindo bibliotecas, certificados, conexões e armazenamento. Onde fazer: no código e na configuração de cada serviço. Resultado esperado: você tem uma lista completa dos pontos que dependem de criptografia atual.
2. Marque quais desses dados precisam ficar protegidos por muitos anos. Onde fazer: na lista do passo anterior. Resultado esperado: você sabe quais pontos têm prioridade.
3. Defina um plano de substituição em etapas, começando pelos pontos prioritários. Onde fazer: em um documento de planejamento da equipe. Resultado esperado: você tem uma ordem de trabalho com prazos por etapa.
4. Teste cada troca antes de colocá-la em produção. Onde fazer: em um ambiente de teste separado. Resultado esperado: você sabe se a troca funciona e quanto tempo ela leva, o que ajuda a ajustar o prazo.

## O que conferir

- Ataque teórico não é ataque em uso. A descoberta sobre reticulados é teórica, e o alcance dela na prática não está descrito na reportagem.
- A informação sobre o pedido vem de fontes ouvidas pelo jornal. Trate como relato jornalístico, não como comunicado publicado pela agência.
- Os detalhes da descoberta foram relatados em privado. Sem detalhes públicos, não dá para medir o tamanho do risco nem a urgência real para o seu caso.
- Qualquer troca de criptografia deve passar por revisão de quem conhece o sistema antes de ir para produção. Mudar algoritmo sem teste pode quebrar conexões e deixar dados sem acesso.
- O teste costuma levar mais tempo do que parece. Ao montar o prazo, reserve folga para ele.

## Glossário

- NSA: agência de inteligência dos Estados Unidos, responsável por segurança de comunicações e sistemas do governo.
- Criptografia pós-quântica: algoritmos projetados para resistir a ataques de computadores quânticos.
- Reticulado: estrutura matemática de pontos organizados em um padrão regular, usada como base de alguns algoritmos de criptografia.
- Reticulado estruturado: reticulado com regras de organização adicionais, usado em propostas pós-quânticas.
- Ataque teórico: método de quebra descrito em teoria, que ainda não foi comprovado como viável na prática.
- Migração criptográfica: processo de trocar algoritmos de criptografia em sistemas por outros mais resistentes.
- Boletim: documento oficial de orientação emitido pela agência.

## Para onde ir depois

- Faça o inventário de criptografia do seu sistema e guarde a lista para atualizar a cada mudança.
- Priorize os pontos que guardam dados por mais tempo e monte o plano de substituição por etapas.
- Pratique a troca em um ambiente de teste antes de qualquer alteração em produção.

## Além do vídeo

- Título original da reportagem do New York Times: NSA Quietly Asked OpenAI and Anthropic to Pause Cryptography Research, Route Work Through Small Agency-Coordinated Team.
