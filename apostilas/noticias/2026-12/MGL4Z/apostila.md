# A IA que erra molécula quase de graça

_2026-12-19 · noticia_

O Google DeepMind lançou o AlphaFold Kinome, um modelo construído sobre o AlphaFold 3 que prevê como as quinases — as enzimas que ligam e desligam as ordens da célula — modificam proteínas, e mapeia a fiação interna de seis espécies. Nesta apostila você entende o que é uma quinase, por que mais de 95% dos sítios conhecidos de fosforilação ainda não tinham dono, como o modelo ranqueia candidatos e o que significam as duas notas de confiança que vêm com cada previsão. Você também vê os números do teste em células humanas e no organismo que o modelo nunca viu, onde as previsões foram confirmadas em levedura viva. No fim, sabe onde acessar as previsões sem custo para pesquisa não comercial, como usá-las no seu próprio trabalho — inclusive no caminho das enzimas que comem plástico — e o que ainda não dá para concluir delas.

## O fato

Em 10 de dezembro de 2026, o Google DeepMind apresentou o AlphaFold Kinome, um novo modelo de biologia molecular que, na descrição da própria equipe, mapeia a fiação interna da célula. O modelo revela as redes de mensagem celular: ele prevê como as enzimas de sinalização da célula, chamadas quinases e conhecidas em conjunto como kinome, acionam os interruptores moleculares que coordenam as respostas dela.

O AlphaFold Kinome é construído sobre o AlphaFold 3, a geração do AlphaFold que prevê a estrutura e as interações das moléculas da vida. Com o European Bioinformatics Institute (EMBL-EBI), a equipe lançou mais de 150 milhões de previsões de sinalização por quinases em seis espécies — o ser humano e cinco organismos modelo — na AlphaFold Database, junto com um Science Skill do AlphaFold Kinome para o Google Antigravity.

A mudança de fundo é de natureza, não só de volume: o AlphaFold clássico entregava a forma de uma proteína parada, uma fotografia. O AlphaFold Kinome entrega interação entre moléculas, ou seja, passa da estrutura estática para a biologia de rede. É esse salto que permite dizer, a partir de agora, quem conversa com quem dentro da célula — e o que acontece quando essa conversa dá errado, como em doenças como o câncer.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## Por que a fiação da célula importa

Um dos desafios fundamentais da biologia é descobrir como a célula interpreta e responde a condições externas que mudam, como temperatura e falta de comida, e a sinais internos, como estresse celular e dano no DNA. As células passam esses sinais por correntes de quinases, que ligam e desligam proteínas-alvo. Uma das formas de fazer isso é attaching chemical phosphate tags — etiquetar com fosfato — em sítios específicos da proteína-alvo.

Sem o diagrama dessa fiação não dá para rastrear como a célula coordena decisões complexas: quando crescer, quando se dividir, quando reparar o DNA danificado. Também não dá para entender como uma sinalização defeituosa leva a doenças como o câncer. E aqui está o tamanho do buraco: em mais de 95% dos sítios de fosforilação conhecidos entre as espécies, os cientistas ainda não sabem qual quinase aciona aquele interruptor.

Imagine que a célula seja um painel com milhares de interruptores, cada um etiquetado com uma função. Ter a estrutura das proteínas é ter a foto do painel com cada interruptor desenhado. Não saber quem aciona cada um é ter o painel sem o mapa dos fios. Era isso que faltava: as peças existiam em número grande, a ligação entre elas não.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## Como a ciência media isso antes

Confirmar de forma definitiva qual quinase modifica determinada proteína exige um ensaio de bancada complexo e que consome tempo. Existe um caminho mais rápido e aproximado: examinar as quinases uma a uma e testá-las contra fragmentos curtos de proteína, chamados peptídeos, a partir dos quais as interações quinase-proteína podem ser previstas. Mesmo essa pantelha de peptídeos é intensiva em tempo e cara, e não captura por completo como proteínas de tamanho inteiro se dobram e se encontram no espaço 3D.

Há ainda um viés de histórico. Pantelhas de peptídeos cobrindo o kinome inteiro consomem muitos recursos, então elas foram historicamente concentradas em quinases de humano e de camundongo. O resultado é que mapas de sinalização quase não existem para outros organismos: não é que eles não sinalizem, é que ninguém tinha um método barato o bastante para mapeá-los.

Os modelos de IA como o AlphaFold já permitiam a previsão precisa da estrutura 3D das proteínas, mas essas previsões não mostram como as proteínas interagem de forma transitória dentro dos organismos vivos. Era essa a lacuna exata que o AlphaFold Kinome cobre: interações que duram pouco e dependem de o encaixe happening no espaço, não de um fragmento curto isolado.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## O que o AlphaFold já tinha resolvido — e onde parava

Proteínas sustentam todo processo biológico em tudo que vive. Elas são feitas de cadeias longas de aminoácidos e cada uma tem uma estrutura 3D complexa e única — descobrir só uma delas pode levar vários anos e centenas de milhares de dólares. Em 2020 o AlphaFold virou a solução desse problema, prevendo estruturas de proteínas em minutos com um grau notável de precisão. No CASP14, em 30 de novembro de 2020, o AlphaFold2 venceu por larga margem e foi reconhecido pelos organizadores como solução do problema de 50 anos do dobramento de proteínas, prevendo estruturas com precisão atômica e erro mediano (RMSD_95) menor que 1 Angstrom — três vezes mais preciso que o melhor sistema seguinte e comparável a métodos experimentais.

A metodologia foi publicada na Nature em 15 de julho de 2021, com o código aberto junto com 60 páginas de informação suplementar, e o artigo já foi citado mais de 40.000 vezes em periódicos científicos. Em 28 de julho de 2022, em parceria com o EMBL-EBI, a equipe compartilhou estruturas de mais de 200 milhões de proteínas, quase todas as proteínas catalogadas conhecidas pela ciência. Em 9 de outubro de 2024, Demis Hassabis e John Jumper receberam o Prêmio Nobel de Química pelo trabalho no AlphaFold, ao lado de David Baker pelo desenho computacional de proteínas. Em novembro de 2025, a ferramenta era usada por mais de 3 milhões de pesquisadores em mais de 190 países.

A página oficial do AlphaFold traz, sobre esse ganho de tempo, a frase de John McGeehan, ex-diretor do Centre for Enzyme Innovation (CEI): o que levava meses e anos, o AlphaFold fez em um fim de semana. E é justamente aí que mora o recorte importante para entender a novidade: o que ficou de fora era a dinâmica. Conectar o genoma, as estruturas 3D estáticas e as redes de sinalização dinâmicas aproxima a biologia de uma célula virtual — um modelo preditivo de como milhares de moléculas trabalham juntas como um sistema vivo integrado.

Fonte: <https://deepmind.google/science/alphafold/>

## Como o AlphaFold Kinome funciona

O modelo aproveita o AlphaFold 3 e modela três peças juntas no espaço 3D: a quinase, a proteína-alvo de tamanho inteiro e os coatores químicos essenciais. Um coator é a molécula química que acompanha a reação. Por olhar para vários componentes como uma única unidade em interação, o modelo captura efeitos físicos que a pantelha de peptídeos perde, incluindo interações de ancoragem distante entre a quinase e o substrato proteína — situações em que a quinase se encaixa em um ponto afastado da cadeia.

Na prática, a saída é uma lista ordenada. Um único sítio de alvo pode ser regulado por uma ou mais quinases, e para cada sítio o AlphaFold Kinome ranqueia todas as quinases candidatas da mais provável para a menos provável. Como o teste foi feito onde os dados experimentais são mais ricos, o modelo foi avaliado em sítios humanos não vistos contra as 372 quinases humanas ativas de serina e treonina — as enzimas que adicionam mais de 90% das etiquetas de fosfato da célula.

Nesse teste, o AlphaFold Kinome superou tanto as pantelhas de peptídeos de bancada quanto os modelos de sequência considerados de ponta e o próprio AlphaFold 3 de uso geral. Onde a quinase conhecida apareceu no ranking: tipicamente no top 12 das previsões para os sítios testados, contra o top 33 das pantelhas de peptídeos de bancada. Isso cortaria em quase dois terços a lista curta de candidatos que um biologista precisa testar.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## As duas notas que dizem quando confiar

Assim como a AlphaFold Database, o AlphaFold Kinome acompanha cada ranking com duas notas para ajudar o biologista a julgar quando o modelo está confiante e quando deve ter cuidado. A primeira é a pairwise interaction probability: ela mede o quanto cada quinase individual combina com um sítio-alvo específico. A segunda é o site trust score: ele estima quantos parceiros verdadeiros de quinase aparecem entre as 10 quinases mais prováveis de um sítio de proteína, e organiza o sítio em cinco níveis, de Very Low a Very High. Quanto mais alto o site trust score, mais correlacionado ele está com a confiança nas previsões do modelo.

Como ler isso em números: os quatro níveis mais confiáveis do modelo contêm cerca de 80% dos sítios de proteínas humanos catalogados. No nível humano Very High, a quinase verdadeira atinge uma posição mediana de 5 no ranking — ou seja, em metade desses sítios a quinase certa aparece na quinta posição ou melhor, chegando perto da precisão do valor real conhecido.

A segunda metade da informação é a que protege o pesquisador. Nos sítios Very Low, o próprio nível de confiança sinaliza as previsões para abstenção, em vez de empurrar o cientista para confiarem em um palpite fraco. E a abstenção tem apoio experimental: em medições de espectrometria de massa em humanos, as notas de confiança baixas se correlacionaram com detecções ruidosas de laboratório. Isso significa que abster de testar um sítio de baixa confiança também poupa o pesquisador de caçar artefatos experimentais, e não só previsões fracas. O uso prático das notas é decidir em que ordem levar pares quinase-alvo para a bancada.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## O teste com um organismo que o modelo nunca viu

O AlphaFold Kinome foi treinado apenas com dados de humano e de camundongo. Ainda assim ele aprende a física 3D compartilhada de como as quinases reconhecem seus alvos, o que permite prever sinalização em espécies que nunca viu. Para demonstrar essa generalização, a equipe usou o modelo na levedura de fissão Schizosaccharomyces pombe, um organismo que se separou dos mamíferos há mais de 1 bilhão de anos e com o qual a equipe compartilha pouca semelhança de sequência de proteína.

Com zero exemplos de treino em levedura, o AlphaFold Kinome superou as previsões de pantelha de peptídeos, colocando a quinase verdadeira em posição mediana de 4 entre todas as 109 quinases ativas da levedura, com desempenho se aproximando do valor real nos sítios confiáveis. A precisão é suficiente para recuperar vias de sinalização canônicas da levedura do zero e para apontar elos faltantes em uma via conservada e essencial de divisão celular.

A validação mais forte veio de dentro de célula viva. Em colaboração com o laboratório de Sir Paul Nurse, no Francis Crick Institute, a equipe modificou levedura de fissão viva para que Ark1, uma quinase essencial da divisão celular, pudesse ser desligada rapidamente sob demanda. Minutos depois de desligar a Ark1, os alvos recém-previstos perderam suas etiquetas de fosfato. Os experimentos em célula viva confirmaram a perda rápida de etiquetas de fosfato em alvos antes não ligados, envolvidos na separação de cromossomos e no processamento de RNA nuclear, o que aponta um papel mais amplo da Ark1 durante a divisão celular e mostra que o modelo ajuda a descobrir biologia nova, não só a organizar a que já se conhece.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## Onde os dados ficam e como mexer

As previsões já calculadas do AlphaFold Kinome estão disponíveis sem custo para pesquisa não comercial dentro da AlphaFold Database, do EMBL-EBI, para o humano e cinco organismos modelo: camundongo, mosca-das-frutas, verme nematódeo, levedura de brotamento e levedura de fissão. Na base, os sítios de etiquetas de fosfato em qualquer estrutura 3D relevante agora incluem uma lista curta de quinases candidatas, ordenada e com notas de confiança — é isso que permite mapear vias de sinalização do zero em vez de recomeçar do zero.

Os outros dois pontos de entrada seguem na mesma página oficial do AlphaFold. A AlphaFold Database mostra mais de 200 milhões de previsões de estrutura de proteínas, somadas às previsões de sinalização do AlphaFold Kinome em seis espécies. O AlphaFold Server, movido pelo AlphaFold 3, prevê como as proteínas vão interagir com outras moléculas ao longo das células e foi lançado em 8 de maio de 2024 com acesso gratuito para pesquisa não comercial. O AlphaFold 3 também está disponível para download, com código e pesos do modelo para uso acadêmico.

- AlphaFold Database: entra para ver estruturas previstas e as listas de quinases candidatas por sítio de fosforilação.
- AlphaFold Server: entra para testar interações entre proteínas e outras moléculas, movido pelo AlphaFold 3.
- AlphaFold 3: baixa o código e os pesos do modelo quando o uso é acadêmico.
- AlphaFold Kinome no Google Antigravity: usa o skill de biologia estrutural para cruzar as previsões com dados celulares.

Fonte: <https://deepmind.google/science/alphafold/>

## Agentes de IA em cima das previsões

Além da base de dados, há um skill do AlphaFold Kinome no Google Antigravity, no plugin de Structural Biology. A ideia é combinar escalas: agentes de IA interpretáveis usam as previsões 3D junto com dados de expressão e localização celular e com modelos complementares, como o AlphaGenome. Isso responde a uma limitação do método: a química 3D diz se uma quinase consegue modificar um alvo, mas dentro de uma célula viva as duas proteínas também precisam se encontrar no tecido certo, no compartimento certo e no momento certo.

O announcement traz um exemplo concreto desse fluxo. Um agente Gemini dentro do Antigravity foi encarregado de combinar o AlphaFold Kinome com dados públicos de câncer, rastreando como mutações em um gene supressor de tumor se conectam, por meio da sinalização de quinases, a um regulador metabólico. O agente recuperou uma via biologicamente estabelecida cujo elo de quinase é facilmente perdido por modelos de pantelha de peptídeos — mostrando como um pesquisador pode ir rápido de uma mutação de câncer para uma hipótese concreta e testável de sinalização.

A diferença em relação a usar só a base é de pergunta: em vez de só receber uma lista de candidatos, você passa a montar uma hipótese que liga genoma, estrutura e sinalização, e leva isso para o laboratório já como teste dirigido.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## Os números

Cada número abaixo vem com o que ele significa e o que não dá para concluir dele. Ranking de quinase é posição em uma lista ordenada por probabilidade: quanto menor, melhor.

- Mais de 150 milhões de previsões de sinalização por quinases: o volume liberado na AlphaFold Database em parceria com o EMBL-EBI.
- Seis espécies: humano e cinco organismos modelo — camundongo, mosca-das-frutas, verme nematódeo, levedura de brotamento e levedura de fissão.
- Mais de 95% dos sítios de fosforilação de proteína conhecidos entre as espécies ainda não tinham quinase atribuída: era o buraco que o modelo passa a preencher.
- 372 quinases humanas ativas de serina e treonina: o conjunto completo usado na avaliação em sítios humanos não vistos.
- Mais de 90% das etiquetas de fosfato da célula são adicionadas por essas enzimas de serina e treonina: é por isso que o teste foi feito sobre elas.
- Top 12 contra top 33: posição típica da quinase conhecida no ranking do modelo, comparada ao resultado de pantelhas de peptídeos de bancada. Corta em quase dois terços a lista curta de candidatos a testar.
- Cerca de 80% dos sítios de proteínas humanos catalogados: proporção contida nos quatro níveis de confiança mais altos do modelo.
- Posição mediana 5 no nível Very High humano: metade dos sítios desse nível tem a quinase verdadeira na quinta posição ou melhor,接近 da precisão do valor real.
- 109 quinases ativas da levedura de fissão e posição mediana 4: resultado sem nenhum exemplo de levedura no treino, superando previsões de pantelha de peptídeos.
- Mais de 1 bilhão de anos: o tempo de separação evolutiva entre a levedura de fissão e os mamíferos, com pouca semelhança de sequência de proteína.
- Minutos: o tempo após desligar a quinase Ark1 em levedura viva para os alvos recém-previstos perderem as etiquetas de fosfato.
- 91% de todo plástico já produzido no mundo nunca passou por reciclagem: o número que dá contexto ao uso do AlphaFold em enzimas que degradam plástico.
- Mais de 200 milhões de estruturas de proteína na AlphaFold Database, usadas por mais de 3 milhões de pesquisadores em mais de 190 países.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## A parte do plástico: enzimas que comem lixo

Aqui é preciso separar duas coisas, porque elas se encontram no mesmo lugar. O AlphaFold Kinome trata de redes de sinalização entre quinases dentro da célula. O trabalho com plástico usa o AlphaFold, o predictor de estrutura, e a lógica é simples: enzima é proteína, e proteína só funciona com a forma certa. Aí entra o número que sustenta o interesse: 91% de todo plástico já produzido no mundo nunca passou por reciclagem. A maior parte acaba em aterros, e uma parcela significativa polui os oceanos. E mesmo quando o plástico é reciclado, o processo degrada o próprio plástico, tornando-o menos reciclável no futuro.

Pesquisadores ao redor do mundo estão usando o AlphaFold para acelerar a pesquisa de engenharia e identificação de enzimas que comem plástico. Paula Blázquez-Sánchez, da Universidade de Leipzig, na Alemanha, e César A. Ramírez-Sarmiento, da Pontificia Universidad Católica em Santiago, no Chile, são dois deles citados nesse contexto. Para esses pesquisadores, o AlphaFold foi decisivo porque permite gastar menos tempo prevendo estruturas de enzima e mais tempo trabalhando na crise da poluição por plástico.

O recorte é honesto sobre o estágio: um dia esse trabalho pode reduzir significativamente o lixo plástico no mundo, mas a pesquisa ainda está em andamento. A página oficial do AlphaFold lista, entre seus casos de estudo, a criação de enzimas que comem plástico, publicada em julho de 2022 na Science. O ganho imediato não é uma enzima pronta no dia de hoje: é a remoção da etapa lenta que ficava na frente de qualquer teste.

Fonte: <https://deepmind.google/science/alphafold/>

## O que muda para você

O padrão que aparece nesse trabalho serve para qualquer processo em que uma etapa depende de um especialista desenhar ou prever algo antes que o teste comece. A máquina rascunha em escala, entrega uma lista ordenada com nota de confiança, e a pessoa decide o que vale o custo de ir para o teste real. Errar um desenho virtual custa pouco; errar um ensaio de bancada custa tempo, dinheiro e, às vezes, meses.

Imagine que a sua equipe precise escolher entre centenas de candidatos para testar, e que cada teste leve dias. Em vez de escolher na intuição ou testar em ordem alfabética, você pede uma previsão que ranqueie os candidatos e devolva também uma nota de confiança por item. Você testa primeiro o que está no topo do ranking e em nível de confiança alto, e você não testa o que está marcado para abstenção. Na biologia, o resultado esperado é uma lista curta muito menor para a mesma chance de acertar.

O mesmo raciocínio vale para quem trabalha com software e processos. Se a sua tarefa depende de forma e encaixe — de algo que precisa se encaixar em outro antes de funcionar — essa classe de IA já entra como etapa de teste, não como decisão final. O que ela faz é encurtar o caminho até a decisão, não tomar a decisão.

## O que fazer hoje

1. Abrir a AlphaFold Database e procurar uma estrutura 3D relevante ao seu trabalho. Resultado esperado: você vê a estrutura prevista e, nos sítios de etiquetas de fosfato, uma lista curta ordenada de quinases candidatas com notas de confiança.
2. Antes de qualquer teste, ler as duas notas do item que você escolheu: a pairwise interaction probability e o site trust score. Resultado esperado: você sabe se o modelo estava confiante naquele par específico, e se o nível é Very Low, você trata como abstenção e não leva para a bancada.
3. Priorizar a lista curta pela ordem do ranking, começando pelo topo. Resultado esperado: você testa primeiro os candidatos com maior probabilidade, em vez de percorrer a lista inteira.
4. Se o seu caso é prever interação entre proteínas e outras moléculas e você não precisa dos dados do kinome, usar o AlphaFold Server. Resultado esperado: previsões de estrutura e interação sem montar nada do zero, dentro do acesso gratuito para pesquisa não comercial.
5. Se o seu trabalho é acadêmico e você precisa do modelo por conta própria, baixar o código e os pesos do AlphaFold 3. Resultado esperado: o modelo disponível para uso acadêmico, sem depender de servidor externo.
6. Se você quer cruzar as previsões com dados celulares, usar o skill do AlphaFold Kinome no Google Antigravity, no plugin de Structural Biology. Resultado esperado: um agente que combina as previsões 3D com expressão e localização celular e com modelos complementares como o AlphaGenome, saindo de uma lista para uma hipótese testável.
7. Se quiser a base científica do método, ler o artigo e o preprint do AlphaFold Kinome. Resultado esperado: você entende como o modelo trata quinase, proteína-alvo de tamanho inteiro e coatores juntos no espaço 3D.

Fonte: <https://deepmind.google/science/alphafold/>

## O que conferir

Primeiro, o estágio. Nada disso virou produto pronto. As previsões do AlphaFold Kinome estão liberadas como recurso de pesquisa; as enzimas que comem plástico aparecem como trabalho que um dia pode reduzir muito o lixo do planeta, com pesquisa ainda em andamento e sem resultado aplicado para copiar hoje. O ganho do momento é outro: o caminho até esse resultado encurtou.

Segundo, o recorte do que cada ferramenta faz. O AlphaFold Kinome prevê sinalização entre quinases e proteínas-alvo; ele não descreve uma enzima que degradaria plástico. Transferir um resultado de um para o outro é o erro mais fácil de cometer ao ler o anúncio.

Terceiro, o custo de uso tem condição. As previsões do AlphaFold Kinome na AlphaFold Database e o acesso ao AlphaFold Server valem para pesquisa não comercial. O código e os pesos do AlphaFold 3 são para uso acadêmico. Se o seu caso é comercial, esse recorte muda tudo e precisa ser verificado antes de planejar qualquer coisa.

Quarto, a previsão não substitui o contexto celular. A química 3D diz se uma quinase consegue modificar um alvo; dentro da célula viva, as duas proteínas também precisam se encontrar no tecido, no compartimento e no momento certos. Por isso os níveis de confiança vêm com sinal explícito de abstenção nos sítios Very Low.

Quinto, nem todo sítio é igualmente previsível. Em alguns, a quinase correta fica bem no topo da lista; em outros, é muito mais difícil de acertar. E o top 12 é um valor típico nos sítios testados — ele não garante que a quinase certa apareça no top 12 em qualquer sítio seu.

Sexto, o treino é limitado. O modelo foi treinado com dados de humano e camundongo e generalizou para a levedura de fissão por aprender a física 3D compartilhada. Isso foi demonstrado nesse organismo, com validação em célula viva para os alvos da Ark1; não é uma garantia de desempenho igual em qualquer outra espécie.

Por fim, a revisão humana continua no lugar. A máquina ranqueia e nota a própria confiança; a escolha de qual candidato merece o teste real, e a confirmação em bancada ou em célula viva, são trabalho de pessoa.

Fonte: <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell>

## Glossário

- Quinase: enzima de sinalização que age sobre proteínas-alvo adicionando etiquetas químicas de fosfato em sítios específicos, ligando ou desligando a atividade delas.
- Kinome: o conjunto de todas as quinases de uma célula, considerado em conjunto.
- Sítio de fosforilação: o ponto específico da proteína onde a etiqueta de fosfato é colocada pela quinase.
- Etiqueta de fosfato (phosphate tag): o grupo químico adicionado pela quinase que funciona como interruptor na proteína-alvo.
- Coator químico: molécula química essencial que acompanha a reação e que o AlphaFold Kinome inclui na modelagem 3D junto com quinase e proteína-alvo.
- Peptídeo: fragmento curto de proteína usado em testes rápidos de interação com quinases.
- Pantelha de peptídeos (peptide screening): método de examinar quinases uma a uma contra peptídeos para prever interações; mais barato que ensaio de bancada, mas intensivo em tempo e custo.
- Ensaio de bancada (wet-lab assay): experimento no laboratório, feito com material biológico real, usado para confirmar qual quinase modifica uma proteína.
- Espectrometria de massa: técnica de medição laboratorial usada aqui para comparar as notas de confiança do modelo com detecções experimentais.
- AlphaFold: ferramenta do Google DeepMind que prevê a estrutura 3D de proteínas em minutos, com alta precisão.
- AlphaFold 3: geração do AlphaFold que prevê a estrutura e as interações das moléculas da vida, com código e pesos disponíveis para uso acadêmico.
- AlphaFold Server: plataforma movida pelo AlphaFold 3 que prevê como as proteínas interagem com outras moléculas ao longo das células, com acesso gratuito para pesquisa não comercial.
- AlphaFold Database: base do EMBL-EBI com mais de 200 milhões de previsões de estrutura de proteínas, somadas às previsões de sinalização do AlphaFold Kinome em seis espécies.
- AlphaFold Kinome: o modelo que prevê como as quinases regulam proteínas e que gera listas ordenadas de quinases candidatas por sítio.
- Pairwise interaction probability: nota que mede o quanto uma quinase individual combina com um sítio-alvo específico.
- Site trust score: nota que estima quantos parceiros verdadeiros de quinase aparecem entre as 10 quinases mais prováveis do sítio, em cinco níveis de Very Low a Very High.
- Abstenção: recomendação embutida no nível de confiança de não seguir com uma previsão fraca, em vez de tratá-la como palpite válido.
- Organismo modelo: espécie usada em laboratório para estudar processos biológicos que se aplicam a outras espécies.
- Levedura de fissão (Schizosaccharomyces pombe): organismo usado no teste de generalização, separado dos mamíferos há mais de 1 bilhão de anos.
- Ark1: quinase essencial da divisão celular na levedura de fissão, desligada sob demanda nos experimentos em célula viva.
- Google Antigravity: plataforma onde está disponível o skill do AlphaFold Kinome, no plugin de Structural Biology.
- AlphaGenome: modelo complementar usado junto com as previsões 3D nos fluxos com agentes de IA.
- Célula virtual: modelo preditivo de como milhares de moléculas trabalham juntas como um sistema vivo integrado.
- Sem exemplos de treino (zero-shot): capacidade de aplicar o modelo a um organismo em que ele nunca foi treinado.

## Para onde ir depois

- Comece pela AlphaFold Database e procure um sítio de fosforilação numa estrutura que se pareça com o seu problema: é a forma mais rápida de ver na prática como a lista de quinases candidatas e as notas de confiança aparecem.
- Depois repita o exercício no AlphaFold Server para um caso seu de interação entre proteínas e outras moléculas, e compare o que o modelo propõe com o que você já sabe do seu sistema.
- Marque no seu próprio processo a etapa que espera um especialista desenhar ou prever algo antes do teste. É nessa etapa que uma previsão como essa entrega mais, porque errar um desenho virtual custa quase nada.
- Copie o caminho de quem procura enzima: a IA rascunha em escala, a pessoa usa as notas de confiança para escolher o que vai para o teste real, e o teste confirma ou derruba a previsão.
- Se o seu caso é acadêmico, baixe o código e os pesos do AlphaFold 3 e leia o artigo do AlphaFold Kinome para entender como quinase, proteína-alvo de tamanho inteiro e coatores são modelados juntos no espaço 3D.

## Além do vídeo

- 40% das colheitas mundiais são perdidas para doenças a cada ano, e o AlphaFold é apontado como caminho para insights que ajudam a manter alimentos disponíveis.
- Mais de 1 milhão de usuários da AlphaFold Database estão em países de renda baixa e média.
- Mais de 30% dos artigos que citam o AlphaFold estão relacionados ao estudo de doenças.
- Em novembro de 2020, o CASP14 mediu o erro mediano (RMSD_95) do AlphaFold2 em menos de 1 Angstrom, três vezes mais preciso que o melhor sistema seguinte e comparável a métodos experimentais.
- Em 22 de julho de 2021, a AlphaFold Protein Structure Database foi lançada com o EMBL-EBI dando acesso gratuito e aberto ao proteoma humano e a outros 20 organismos modelo, com mais de 350.000 estruturas no total.
- Os estudos de caso listados na página oficial do AlphaFold incluem parar a malária, culturas mais resistentes, uma proteína-chave de doença cardíaca, abelhas mais saudáveis, Parkinson de início precoce e o dobramento de proteínas de um pássaro extinto.
- A integração e a hospedagem das previsões do AlphaFold Kinome foram feitas pelos times da AlphaFold Database, PDBe e UniProt do EMBL-EBI.
- O trabalho em célula viva com a Ark1 teve apoio da plataforma de tecnologia científica de espectrometria de massa e proteômica do Francis Crick Institute.
