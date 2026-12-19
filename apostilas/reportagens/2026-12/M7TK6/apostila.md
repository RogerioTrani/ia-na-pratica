# Exija dados mínimos antes de dizer 'está certo'

_2026-12-19 · reportagem_

A Meta migrou, sem downtime, centenas de pipelines de dados do ranking de anúncios que rodam em tempo real — e no caminho descobriu que uma checagem que compara duas caixas vazias devolve 100% de igualdade. Esta apostila explica como o sistema funciona, por que o estado saiu de um banco remoto para o disco local, como o corte entre o sistema antigo e o novo é feito pelo tempo em que o evento aconteceu e como se diz "está certo" sem exigir igualdade exata. Você vai entender as três fases da migração, a régua de 2% medida em 30 dias, as outras lentes que seguram esse número, o rollback em um comando e o que cada time ainda precisa escrever. No fim, sai com um passo a passo para colocar um piso de dados em qualquer conferência sua, incluindo validação de resposta de IA, relatório ou automação.

## O fato

São centenas de pipelines que rodam ao vivo, calculando em tempo real os sinais que os modelos de machine learning leem para decidir qual anúncio aparece para cada pessoa. O desafio declarado era mover todos eles para uma arquitetura nova sem nenhum momento de parada.

O método é o mesmo de antes: dar a cada trabalho um ciclo de migração claro, definir critérios objetivos de sucesso, testar o novo ao lado do antigo, automatizar o processo e planejar em lotes. O que mudou foi quase tudo que depende de tempo e do tipo de pipeline — porque um streaming nunca para, e um trabalho de lote tem um fim natural para comparar.

O post também traz a lição que o próprio time classificou como a mais importante: uma checagem que compara duas caixas vazias devolve 100% de igualdade. A resposta da equipe foi transformar "sem dado suficiente" em um resultado próprio, ao lado de aprovado e reprovado, e exigir uma quantidade mínima de dados antes de qualquer veredito.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Por que isso importa

Se você trabalha com dados, com automação ou com resposta de IA, este caso é sobre um erro de desenho que quase todo sistema de conferência comete: tratar a ausência de diferença como prova de correção. Duas listas vazias são idênticas. Um painel que só sabe dizer "sim" e "não" vai, em algum dia, aprovar o nada com a certeza mais limpa do mundo — e um pipeline quebrado segue em frente.

A Meta teve isso acontecendo em pipelines que decidem, a cada segundo, o que aparece na tela de bilhões de pessoas. O risco principal ali não era o serviço cair: era o dado sair sutilmente errado, sem ninguém perceber. Por isso todo julgamento veio do que cada pipeline realmente produziu, não do status do serviço.

A regra que fica é curta e serve para qualquer conferência: todo veredito precisa de um piso de dados antes de poder dizer "certo", e "sem dado suficiente" precisa ser uma saída escrita no resultado, nunca um silêncio que vira ok. Ao longo desta apostila você vê como a Meta construiu esse piso na prática — e quais números ela mediu antes de confiarem nele.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## O contexto: onde o anúncio nasce

O ranking de anúncios é como a Meta decide quais anúncios mostrar para cada pessoa. Modelos de machine learning pontuam anúncios candidatos usando sinais sobre atividade recente — por exemplo, com quais anúncios那个人 interagiu na última hora ou na última semana. Para que esses sinais continuem frescos, eles são calculados continuamente por pipelines de streaming, que processam cada evento no momento em que ele chega.

Esses pipelines rodam no XStream, a plataforma de stream processing da Meta. E muitos deles são com estado: para calcular "quantas vezes esta pessoa interagiu com este tipo de anúncio na última semana", o pipeline precisa lembrar do que já viu. Essa memória é o estado do pipeline.

Antes da mudança, esse estado morava no ZippyDB, o banco de chave e valor distribuído da empresa. Toda consulta ou atualização virava um pedido pela rede. É esse cenário — centenas de pipelines com estado, ao vivo, decidindo anúncios — que torna a migração difícil: não dá para desligar o sistema antigo e descobrir depois se os números batiam.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## O problema: estado remoto em escala

Cargas de stream processing têm alta localidade: cada pipeline lê e atualiza as mesmas chaves repetidamente, o dia inteiro. Um banco genérico, feito para servir bem muitos padrões de acesso diferentes, atende esse caso como atende qualquer outro — com um pedido pela rede para cada consulta e com capacidade reservada por fatia para o pico de carga. Essa capacidade fica mantida mesmo quando não está totalmente usada.

Na escala da Meta, e especialmente nos pipelines grandes, isso somava uma parcela significativa de overhead. E tinha um segundo efeito: cada sinal novo em tempo real ficava mais caro e mais intensivo em recursos para ser lançado. Ou seja, o problema não era só o custo de hoje, era o preço de cada ideia nova no futuro.

Imagine que você precisa conferir o saldo da sua conta dez vezes por dia. Se cada conferência exige uma viagem até o banco, o gasto é o deslocamento, não a leitura. É esse o custo que a localidade alta do stream processing tornava visível: o trabalho era local, mas a memória estava do outro lado da rede.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## A troca: estado no disco local com RocksDB

O time do XStream construiu uma alternativa: cada pipeline agora guarda o estado no disco local da máquina em que roda, usando o RocksDB, motor de armazenamento aberto, e faz backup periódico desse estado para armazenamento em nuvem. Se uma máquina falha, o pipeline restaura a partir do backup mais recente.

A mudança aproveita exatamente a localidade alta do acesso: como as mesmas chaves são relidas e reescritas o tempo todo, trazê-las para o disco da própria máquina elimina a maioria dos pedidos pela rede e reduz a quantidade de armazenamento necessária.

RocksDB é um projeto de código aberto mantido publicamente, e dá para conhecer o motor no site oficial e no repositório no GitHub, listados em "Para onde ir depois". O ponto conceitual é mais importante que o nome: nem todo estado precisa estar em um banco remoto. Quando o padrão de acesso é concentrado e previsível, o disco local pode ser a escolha certa — desde que exista um plano de recuperação, que no caso da Meta é o backup periódico na nuvem.

Fonte: <https://rocksdb.org/>

## Cinco coisas que mudaram do lote para o streaming

As duas migrações compartilham traços importantes: a saída não deve mudar, só a máquina por baixo; o risco principal não é a queda, é o dado sutilmente errado; e há jobs demais para conferir à mão. Por isso ambas precisam de checagem no nível do dado. Mas cinco diferenças tornaram o método antigo insuficiente e obrigaram a reconstruir as peças que dependem de tempo e do tipo de pipeline.

Essa lista é o coração do assunto. Ela explica por que "100% de igualdade" funcionava antes e não funciona agora, e por que cada decisão técnica adiante — corte pelo tempo do evento, faixa de tolerância, veredito de dado insuficiente — existe por causa de um item desta lista.

Perceba também o último item: a Meta roda vários tipos de pipeline que calculam e entregam resultados de formas diferentes, e uma regra única raramente serve para todos. Isso significa que, ao adaptar este método ao seu contexto, a tentação de criar uma checagem genérica é justamente a que vai falhar.

- Não há linha de chegada: um trabalho de lote produz uma tabela diária ou horária que está certa ou errada; um pipeline contínuo nunca para, então não existe um momento natural de comparação.
- Dois pipelines raramente concordam exatamente: dois streams vivos processando o mesmo fluxo costumam ficar alguns segundos separados, então os resultados mais recentes podem diferir um pouco mesmo quando os dois estão corretos.
- Pipelines novos precisam de tempo para aquecer: uma cópia que conta a última semana de atividade só fica útil depois de ter visto uma semana de dados.
- As checagens de saúde são complexas: o status de um pipeline diz se ele está rodando, não se a saída está completa e correta. Por isso todo julgamento veio dos dados que ele realmente produziu.
- Há vários tipos de pipeline: eles diferem em para onde mandam o resultado (alguns alimentam vários destinos ao mesmo tempo, e uma cópia precisa reproduzir todos), em como registram o tempo e em onde a saída aparece depois. Cada passo, de desligar a saída do original a decidir se dois resultados batem, teve de se adaptar ao tipo.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## As três fases da migração

![As três fases que cada trabalho passou: sombra, sombra reversa e limpeza.](figuras/07-as-tres-fases-da-migracao.png)

_As três fases que cada trabalho passou: sombra, sombra reversa e limpeza._

Cada trabalho passou por três fases: sombra, sombra reversa e limpeza. A ideia veio da migração anterior e foi mantida inteira; o que mudou foi como cada fase funciona, porque streaming se comporta diferente de lote. O padrão que atravessa as três é este: nada muda sem prova, e sempre dá para voltar.

Na sombra, uma cópia do pipeline roda no sistema novo lendo os mesmos dados ao vivo, enquanto o original continua servindo todo mundo. Os dois são comparados, e a cópia só avança depois de dias seguidos com as checagens limpas, sem lentidão e sem uso de recurso extra. Na sombra reversa, os papéis se trocam no corte: a cópia assume e o original continua rodando ao lado, o que permite comparar de novo e voltar sem reconstruir nada. Na limpeza, o original é aposentado — e esta é a única etapa que não pode ser desfeita.

A limpeza só chega depois que o novo pipeline serviu tráfego real sozinho, com sucesso, por uma semana. A propriedade que dá segurança ao processo todo é que o original continua rodando até o fim: antes da última etapa, desfazer uma migração não exige reconstruir nada.

Na migração anterior, a promoção de fase exigia igualdade exata com o sistema antigo. Aqui isso é impossível, então o critério passou a ser a variação normal medida entre os dois — o que é explicado adiante, em "Como dizer 'está certo' sem igualdade exata".

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Automação: cada mudança passa por uma ferramenta

A equipe já tinha aprendido, na migração anterior, que planilha não acompanha milhares de peças se mexendo ao mesmo tempo. Por isso usou de novo dois tipos de ferramenta. Uma ferramenta de linha de comando executa toda mudança de fase: ela confere primeiro se é seguro mexer e registra o que fez. Um painel mostra a fase e a saúde de cada pipeline, para que engenharia e liderança vejam a mesma foto.

Engenheiros continuam aprovando cada promoção. E iniciar um rollback é um comando só. Voltar atrás é, portanto, uma decisão documentada e executada em um passo — não uma sequência manual que depende de alguém lembrar de todas as partes.

Esse é o pedacinho do método que dá para copiar hoje, mesmo sem streaming: se a sua automação muda estado de produção, cada mudança deve passar por algo que verifique a condição de segurança, registre a ação e tenha um caminho de volta de um passo. É o rastro que você quer ter antes de precisar dele, não depois.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## O corte: cada resultado tem um dono

Com dados de lote, a troca seria fácil: o sistema antigo escreve os dados de hoje e o novo escreve os de amanhã. Um pipeline de streaming, porém, escreve resultados continuamente em um store que os modelos de ranking leem em tempo real — e dois pipelines vivos nunca estão perfeitamente sincronizados; um pode estar alguns segundos ou até minutos atrás do outro. Era preciso uma troca em que cada resultado seja escrito por um pipeline ou por outro, não importa quão atrasado esteja qualquer um dos dois.

A solução foi escolher um tempo de corte medido pelo momento em que os eventos aconteceram, e não pelo relógio da parede. Cada pipeline produz resultados para janelas de tempo e confere cada resultado contra esse corte: o original descarta qualquer resultado de janela que termine depois do corte, e o novo descarta qualquer resultado de janela que termine antes dele. Cada resultado é etiquetado com a hora em que seus eventos aconteceram, então ele cai de um lado ou do outro, e o pipeline responsável por esse lado o escreve.

A ferramenta de migração não desliga as escritas do original até o tempo de corte ter passado, então o original sempre completa o seu lado. Os dois lados se sobrepõem apenas no próprio corte: o original escreve só resultados etiquetados no corte ou antes, e o novo só os etiquetados no corte ou depois — assim, um resultado etiquetado exatamente no corte é escrito pelos dois, de propósito, como margem de segurança; ambos o calculam a partir dos mesmos eventos.

O atraso de processamento não move a fronteira. Um pipeline que roda atrás escreve seus resultados mais tarde, mas como a divisão é definida pelo momento dos eventos, a linha entre os dois fica fixa. Por isso cada resultado tem um dono, e um lado atrasado não move o limite.

Os resultados na fronteira se corrigem sozinhos. Por perto do corte, os dois pipelines podem escrever o dado do mesmo usuário, e o store guarda a escrita que chega por último, não a mais nova. Se o original está atrás, o último resultado dele antes do corte pode chegar depois do primeiro do novo e substituí-lo. Esse valor está defasado, não errado: ele estava correto no seu próprio tempo e só não traz os eventos daquele usuário no intervalo entre os dois pipelines. As checagens de atraso e de qualidade de dados que liberam o corte mantêm os dois próximos, então esse intervalo fica pequeno — e como cada atualização recalcula a janela inteira do usuário a partir dos eventos brutos, a próxima atualização, agora escrita só pelo novo, restaura o valor completo. Nenhum dado se perde.

Depois do corte, o original continua rodando em background como simulação: processa cada evento, mantém o seu estado atualizado e registra exatamente o que teria escrito, mas para de escrever no store que os modelos leem. Isso dá duas coisas: se algo der errado, voltar não exige reconstrução, porque o original está totalmente atualizado; e dá para continuar comparando o novo com o log do original mesmo depois do corte. Como cada escrita registra qual pipeline a fez, é possível conferir depois se houve lacunas ou sobreposições.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Exemplo: dois carteiros e um corte ao meio-dia

![Dois carteiros e um corte ao meio-dia: cada carta tem um único dono.](figuras/10-exemplo-dois-carteiros-e-um-corte-ao-mei.png)

_Dois carteiros e um corte ao meio-dia: cada carta tem um único dono._

Pense em dois carteiros dividindo uma rota pelo carimbo da carta. Um entrega toda carta carimbada antes de segunda-feira; o outro entrega toda carta carimbada na segunda ou depois. Como cada carta tem um único carimbo, exatamente um carteiro é responsável por ela — não importa a velocidade de nenhum dos dois. O corte aplica o mesmo princípio à saída do pipeline: cada resultado carrega a hora em que seus eventos aconteceram e por isso tem um dono.

No exemplo do post, o corte é marcado ao meio-dia, medido pelo momento dos eventos. O original escreve todos os resultados até ali e o novo escreve todos depois, então nenhum resultado é pulado. Um resultado carimbado exatamente ao meio-dia é escrito pelos dois, de propósito.

Imagine agora o carteiro atrasado. Se o original está um minuto atrás, ele entrega as cartas de segunda de manhã mais cedo — e a divisão da rota não muda, porque quem é dono de cada carta é o carimbo, não o horário da entrega. Trocando de analogia: se o seu pipeline antigo está processando com atraso, ele vai escrever resultados antigos depois de o novo já ter escrito resultados novos; o valor que sobra no store é defasado, mas não errado, e a próxima atualização daquele usuário reconstrói a janela completa.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Como dizer "está certo" sem igualdade exata

Na migração anterior, sucesso significava igualdade de 100% entre o antigo e o novo. Aqui isso é impossível, porque dois pipelines vivos raramente estão no mesmo passo. Comparar de forma ingênua faz diferenças aparecerem em todo lugar, e os bugs reais se perdem no barulho. A mudança foi mudar o que se compara.

Dois esteiras ao vivo quase nunca estão olhando para o mesmo instante, então a Meta passou a julgar valor apenas onde os dois pipelines escreveram o mesmo usuário quase no mesmo instante. Medido nos pipelines da empresa, no mesmo instante as saídas do antigo e do novo quase sempre concordam; as diferenças só crescem com o intervalo de tempo entre eles. Esse é o fundamento da regra: a tolerância existe porque o descompasso existe, não porque o sistema é impreciso.

Em cada checagem de hora, no máximo 2% dos usuários comparados podem ter valor diferente, e a hora só conta se houver um número mínimo de comparações. O número 2% foi escolhido a partir de medição: em 30 dias, 98,5% das checagens de hora em pipelines saudáveis ficaram abaixo de 2%, e 99,7% dos usuários tinham valores iguais. Esse pequeno resíduo é o que um pipeline correto produz quando os dois lados escrevem em momentos diferentes.

Um pipeline saudável pode cruzar os 2% por um instante, quando alguns usuários caem justamente na borda de tempo; ele volta ao normal em poucas checagens. Um pipeline que fica acima de 2% aponta para um problema real. No mesmo período, o pipeline com defeito verdadeiro — em que a cópia não correspondia ao original — não passou em nenhuma checagem de hora.

Todo o resto é conferido por cobertura, não por valor: cada usuário que o original escreve precisa também aparecer no novo. O verificador compara uma fatia de tempo por vez, então uma pequena folga cobre os registros cujo par caiu logo fora da fatia. Com resposta de IA, a troca é a mesma: você para de exigir texto idêntico ao esperado e passa a checar o que tinha de existir.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Os números

Cada número abaixo tem uma origem e um limite. Leia o que ele significa e o que ele não permite concluir — é assim que se usa uma faixa de tolerância sem transformá-la em regra universal.

- 2%: o máximo de usuários comparados com valor diferente em cada checagem de hora. Veio de medição, não de opinião; um pico isolado acima disso pode ser ruído de horário e cai sozinho nas checagens seguintes, mas ficar acima é problema.
- Número mínimo de comparações: condição para a hora entrar no julgamento. Sem esse piso, uma hora quase vazia poderia ser aprovada.
- 98,5%: das checagens de hora em pipelines saudáveis nos 30 dias medidos, essa parcela ficou abaixo do limite de 2%. Não é uma garantia de que todos os dias passam; é a taxa de aprovação observada.
- 99,7%: dos usuários tinham valores iguais na medição de 30 dias. É o resíduo que um pipeline correto gera quando os dois lados escrevem em instantes diferentes.
- 0%: o pipeline com defeito real não passou em nenhuma checagem de hora do período. É este número que valida a régua — ela separa o saudável do quebrado.
- 99,8% a 100%: dos milhares de usuários de um pipeline típico que recebem comparação exata de valor toda semana, essa faixa bate nos pipelines saudáveis.
- Mais de 99,7%: dos demais usuários que o original escreve, essa parcela foi conferida por presença e também aparece no novo pipeline.
- Cerca de 90 minutos: por quanto tempo o log rápido guarda detalhe completo. É a lente fresca.
- Dois dias: é quando chega a cópia completa. É a lente completa — e todo veredito é um取舍 entre frescor e completude.
- Uma semana a um mês: quanto de histórico um pipeline precisa carregar. Esse número decide o tempo de aquecimento da cópia, que começa vazia.
- Pelo menos uma semana: tempo mínimo em que o original continua rodando em background depois do corte, mantendo todo o estado no banco antigo.
- 100%: a igualdade exigida na migração anterior de ingestão — e também o resultado que duas caixas vazias devolvem quando ninguém compara nada.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## As outras lentes

Um percentual sozinho não sustenta uma decisão. Ao lado da comparação de valor, a Meta acompanha sinais mais simples: o novo está acompanhando o ritmo do original, e está escrevendo aproximadamente a mesma quantidade? O controle de volume de escrita pega a cópia que silenciosamente descarta parte da saída — uma falha que a comparação de valor sozinha poderia não ver.

Toda essa conferência briga contra o relógio. Quando um pipeline está mesmo alguns minutos atrás do outro, as bordas de cada janela de comparação cortam os registros ao meio, e um pipeline perfeitamente saudável parece estar perdendo dados. Alargar a janela não resolvia: o log rápido guarda detalhe completo por apenas cerca de 90 minutos, e a cópia completa chega dois dias depois. Cada veredito é, portanto, uma troca entre fresco e completo.

O tempo em si também não era consistente. Uma família de pipelines carimba os registros com o relógio da parede, outra com tempo lógico — uma medida da ordem dos eventos —, então a mesma regra não julga as duas. E os pipelines mais esparsos produzem tão pouco em uma hora que não há nada a julgar. Aqui entra a decisão mais importante do post, na seção seguinte.

Por fim, como cada veredito era respaldado por evidência por pipeline, era possível separar um problema da migração de um problema que já existia no original — e encaminhar cada um para o dono certo. Sem essa separação, a equipe passaria dias caçando bugs que não eram seus.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## "Sem dado suficiente" é um veredito próprio

A lição que o time colocou como a mais importante foi a mais boba: se uma checagem compara, por acidente, dois conjuntos de dados vazios, tudo corresponde — e um pipeline quebrado passa. Um verificador que chamasse silenciosamente isso de aprovação deixaria uma esteira quebrada seguir em frente com a certeza mais limpa do mundo. Por isso "dados insuficientes" teve de virar um veredito seu, ao lado de aprovado e reprovado.

Com essa regra em vigor, toda checagem agora exige uma quantidade mínima de dados antes de poder dizer sim. Quando uma hora é fina demais para julgar, a leitura desce o nível: uma checagem mais lenta lê um dia inteiro do log completo. Nos pipelines mais esparsos, ela soma os dias anteriores e julga cada dia sozinho, para que um histórico limpo nunca esconda um dia ruim.

O padrão que vale copiar é de três saídas, não de duas. Imagine um relatório que compara a resposta de um modelo com uma lista de itens obrigatórios: se a resposta veio vazia por falha de integração, o relatório atual diria "nada divergente". Com a regra da Meta, ele diria "sem dado suficiente" e ninguém confundiria ausência de evidência com evidência de qualidade.

Perceba o que isso muda no desenho: o piso de dados não é um detalhe de implementação, é parte do contrato do veredito. Quem consome o resultado precisa saber ler as três saídas e agir diferente em cada uma — aprovar, investigar ou aguardar mais dados.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Voltar atrás com segurança

Um corte só é seguro se puder ser desfeito — e num sistema de streaming isso é mais difícil do que parece: quando o problema aparece, o original já parou de escrever e o fluxo ao vivo seguiu sem ele. Então o caminho de volta é preparado antes de ser necessário.

Enquanto a cópia nova ainda está aquecendo, o original também salva a sua memória num banco de backup separado, tirado de um pool compartilhado pertencente à ferramenta de migração. A ferramenta não deixa a cópia começar a escrever resultados até que esse backup tenha sido preenchido por pelo menos uma janela inteira de histórico — uma semana, para um pipeline que conta a última semana. Assim o original sempre tem um ponto de partida completo para onde voltar. Quando a cópia começa a escrever, o backup pausa e a ferramenta registra exatamente quando.

Se algo dá errado, o rollback é um comando só, e pode mirar um pipeline ou um lote inteiro. A cópia para de escrever resultados e o original assume imediatamente: o estado dele nunca parou de atualizar, então os resultados são corretos desde a primeira escrita.

Aí vem a parte cara. A ferramenta repara o que a cópia escreveu: um trabalho temporário de backfill começa a partir do backup, repassa cada evento desde o início da escrita da cópia e reescreve esses resultados com os valores do original. Até que o resultado de um usuário seja reescrito — pelo reparo ou pela próxima atualização do original para aquele usuário — quem lê ainda vê o valor que a cópia escreveu. O backfill tem de reprocessar todos os eventos desde o momento em que a cópia começou a escrever até o rollback: quanto mais tempo a cópia escreveu, mais eventos existem, e mais demorado é o reparo. É aí que se paga por ter demorado a perceber.

Só depois que o reparo termina o backup volta a salvar. E a migração volta à primeira fase, ou seja, o sistema novo tem de merecer a promoção de novo. Voltar atrás não é um abafamento do alerta: é reiniciar o ciclo com toda a evidência que ele exige.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## O que fica no núcleo e o que cada time escreve

Colocando as duas ferramentas de migração lado a lado, a Meta viu que elas fazem quase as mesmas coisas. Ambas agrupam o trabalho em lotes, movem cada job por um conjunto fixo de fases e promovem o job só quando as checagens passam. Ambas conseguem desfazer qualquer etapa antes da última e registram cada ação, para que todos vejam o mesmo progresso. E compartilham as mesmas válvulas de segurança: uma simulação que mostra o que aconteceria sem alterar nada, e um jeito de deixar um job específico de lado enquanto alguém investiga.

Poucas partes diferem, e são justamente as que cada sistema precisa escrever para si. Cada um tem seu critério de correção: a ferramenta de ingestão espera igualdade exata na tabela de cada dia, enquanto a de streaming compara contra a variação normal. Cada uma tem seu jeito de fazer a troca do antigo para o novo. E a ferramenta de streaming aplica as mudanças de forma diferente: em vez de agir na hora, ela registra em qual fase o job deveria estar, e um processo em background faz a mudança e confirma que funcionou — o que torna seguro tentar de novo quando algo falha no meio do caminho.

Isso aponta para um framework de migração compartilhado: lotes, fases, a porta que segura o job até os critérios passarem, o rollback em um comando, o acompanhamento com painel e as válvulas de segurança, tudo no esquema de registrar e depois confirmar. Um time que começar uma migração nova escreveria só três peças: o critério de promoção (o que o job precisa passar antes de ir para a fase seguinte); como mover o job para frente, incluindo o corte; e como devolvê-lo a uma fase anterior quando algo dá errado.

A ferramenta de ingestão já tem o começo desse desenho: um executor comum de passos que faz só duas perguntas a cada sistema — "este job está pronto?" e "como eu o movo?". Antes de começar a próxima migração, vale procurar o passo comum que já existe no seu sistema: é a semente do framework.

O planejamento de capacidade segue a mesma lógica. Rodar uma cópia de cada pipeline significa manter duas versões por um tempo: a cópia precisa de computação e armazenamento próprios, e enquanto aquece o original também copia cada mudança de estado para um store de backup separado. Depois do corte, o original é projetado para continuar em background por pelo menos uma semana, ainda segurando todo o estado no banco antigo. É uma troca real: enquanto o original fica aquecido, o rollback não exige reconstrução, mas cada dia extra é um dia mantendo dois sistemas. Por isso o time agrupou os pipelines por tipo e por histórico necessário, de cerca de uma semana até um mês, começou pelos grupos com prazo mais apertado e pelos menores de cada grupo para provar o processo rápido, e dimensionou a capacidade dos grupos seguintes a partir do consumo real das cópias em execução, com folga — porque os pipelines posteriores nem sempre se pareciam com os primeiros.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## O que você pode fazer

Os passos abaixo seguem a ordem em que a Meta resolveu o problema. Eles funcionam para uma migração de pipeline, para uma conferência de saída de modelo e para qualquer automação que hoje termine em "passou".

1. Pegue um processo seu que hoje termina em "passou" e identifique o que ele compara — o resultado esperado é ter um alvo concreto para aplicar a regra, em vez de uma melhoria genérica.
2. Escreva o piso de dados desse processo: a quantidade mínima de registros ou comparações que ele precisa ver antes de poder dizer "certo" — o resultado esperado é que a checagem deixe de aprovar uma entrada vazia.
3. Transforme "sem dado suficiente" em um resultado próprio, ao lado de aprovado e reprovado, e escreva o que quem consome o veredito deve fazer em cada caso — o resultado esperado é que a ausência de evidência nunca vire ok silencioso.
4. Meça a variação normal do seu sistema antes de fixar um limite de tolerância: na Meta, o 2% saiu de 30 dias de medição, não de opinião — o resultado esperado é um número que você consegue explicar e defender.
5. Separe cobertura de valor: confira por presença tudo que o sistema antigo gravou e julgue valor só onde os dois lados escreveram quase no mesmo instante — o resultado esperado é que o barulho do descompasso não afogue o bug real.
6. Acrescente o controle de volume de escrita ao lado da comparação — o resultado esperado é pegar a saída que descarta parte do conteúdo em silêncio.
7. Se a sua janela de dados tem uma lente rápida e uma lenta, defina qual veredito usa cada uma: na Meta, o log rápido guarda detalhe por cerca de 90 minutos e a cópia completa chega dois dias depois — o resultado esperado é que cada decisão declare o que ela sacrifica.
8. Prepare o caminho de volta antes do corte: um backup completo de pelo menos uma janela inteira de histórico, e uma trava que impede o novo de escrever enquanto ele não estiver cheio — o resultado esperado é que todo passo reversível realmente possa ser desfeito.
9. Registre cada ação e mantenha um painel com a fase e a saúde de cada peça, com aprovação humana em cada promoção — o resultado esperado é que engenharia e liderança vejam a mesma foto e que voltar atrás custe um passo, não uma investigação.
10. Planeje em lotes, comece pelos menores e julgue os casos esparsos por dia, cada dia sozinho — o resultado esperado é provar o processo rápido sem que um histórico limpo esconda um dia ruim.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## O que conferir

Antes de confiar em qualquer painel, separe o que é fato medido do que é suposição. Os números abaixo vêm de um recorte específico: 30 dias de checagens em pipelines de anúncios da Meta, comparando o sistema novo com o original.

- Status não é correção: o estado de um serviço diz se ele está rodando, não se a saída está completa e correta. Julgue sempre pelo dado.
- O 2% não é uma constante universal: foi escolhido a partir da medição daquele sistema, em 30 dias. Copiar o número sem medir a sua variação normal transforma uma evidência em chute.
- Pico isolado acima do limite pode ser ruído de horário e cair sozinho nas checagens seguintes; o que indica problema real é ficar acima.
- A comparação de valor sozinha não vê tudo: o controle de volume de escrita existe porque uma cópia pode descartar parte da saída em silêncio.
- Há um取舍 permanente entre frescor e completude: com o log rápido guardando detalhe por cerca de 90 minutos e a cópia completa chegando dois dias depois, nenhuma checagem é ao mesmo tempo instantânea e completa.
- Uma regra única de tempo não serve para todos os casos: pipelines que carimbam com o relógio da parede e pipelines que usam tempo lógico precisam de critérios diferentes.
- Na borda do corte, o mesmo resultado é escrito pelos dois de propósito, e o store fica com a escrita que chega por último, não a mais nova. Um valor defasado não é um valor errado — e ele se corrige na próxima atualização do usuário.
- Manter o original aquecido tem custo: cada dia de janela de segurança é um dia mantendo dois sistemas, com computação e armazenamento próprios para a cópia.
- O reparo depois de um rollback escala com o tempo de escrita da cópia: quanto mais longo o período, mais eventos o backfill precisa reprocessar. Demorar para perceber é o que encarece a volta.
- O backup só volta a gravar depois que o reparo termina, e a migração volta à primeira fase — ou seja, o sistema novo precisa merecer a promoção de novo.
- Não confunda o defeito da migração com o defeito herdado: só a evidência por pipeline permite mandar cada um para o dono certo.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Glossário

- Streaming: processamento de dados evento a evento, no momento em que ele chega, em vez de em blocos fechados.
- Pipeline de dados: encadeamento de etapas que lê dados, calcula e escreve um resultado para outro sistema consumir.
- Estado: a memória que um guarda enquanto calcula — o que ele já viu — necessária para responder perguntas como "quantas vezes isto aconteceu na última semana".
- ZippyDB: banco de chave e valor distribuído da Meta, onde o estado desses pipelines morava antes da mudança.
- RocksDB: motor de armazenamento aberto usado para guardar o estado no disco local da máquina que roda o cálculo.
- Backup em nuvem: cópia periódica do estado para armazenamento remoto, usada para restaurar o pipeline se a máquina falhar.
- Sombra: primeira fase da migração, em que uma cópia roda no sistema novo lendo os mesmos dados ao vivo enquanto o original continua servindo.
- Sombra reversa: segunda fase, em que os papéis se trocam no corte — a cópia assume e o original segue ao lado, pronto para voltar.
- Limpeza: terceira fase, em que o original é aposentado; é a única etapa irreversível.
- Corte (cutover): o instante, medido pelo momento em que os eventos aconteceram, que divide a responsabilidade de escrita entre o sistema antigo e o novo.
- Tempo lógico: medida da ordem dos eventos, em vez do horário do relógio da parede.
- Backfill: trabalho que repassa os eventos desde um ponto no passado para reescrever resultados errados ou defasados.
- Checagem de cobertura: verificação de que tudo que o sistema antigo gravou também aparece no novo, sem exigir que os valores batam.
- Piso de dados mínimo: quantidade mínima de dados que uma checagem precisa ver antes de poder dizer "sim".
- Dry run: simulação que mostra o que aconteceria sem alterar nada.
- Promoção: a passagem de um job de uma fase para a seguinte, liberada só quando os critérios passam e aprovada por um engenheiro.

## Para onde ir depois

Este é o próximo passo natural: aplicar a regra do piso de dados em um processo seu esta semana. Escolha a checagem que hoje termina em "passou", escreva quantos dados ela precisa ver para dizer isso e faça de "sem dado suficiente" uma saída escrita no resultado. É um ajuste pequeno, e é a diferença entre um alerta e uma surpresa.

- Ler o post oficial completo da Meta Engineering, que traz a tabela lado a lado do que as duas ferramentas de migração compartilham e onde diferem — o mapa do que fica no núcleo e do que cada time escreve.
- Conhecer o RocksDB, o motor de armazenamento aberto usado no disco local, no site oficial rocksdb.org e no repositório oficial no GitHub, em https://github.com/facebook/rocksdb.
- Desenhar, antes da sua próxima mudança, as três peças que cada time precisa escrever: o critério que libera a fase seguinte, o caminho para frente (incluindo o corte) e o caminho de volta em um passo só.
- Definir a janela de histórico que o seu sistema precisa manter e o tempo que a sua cópia leva para aquecer — o mesmo raciocínio que fez a Meta agrupar os pipelines de uma semana a um mês de histórico.

Fonte: <https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>

## Além do vídeo

- O post oficial indica, como leitura de fundo sobre como a Meta roda stream processing em escala, o paper "Turbine: Facebook's Service Management Platform for Stream Processing".
- A migração do sistema de ingestão de dados, primeira aplicação do método, tem descrição própria em post anterior da Meta Engineering — foi nela que a ideia de ciclo de migração, critério objetivo de sucesso e lotes foi formulada.
- O trabalho foi feito em conjunto por times de feature engineering, stream processing, storage e capacity da Meta.
- Na ferramenta de streaming, cada mudança de fase é registrada como a fase em que o job deveria estar, e um processo em background aplica a mudança e confirma que funcionou — o esquema registrar-confirmation-depois é o que torna seguro tentar de novo quando algo falha no meio do caminho.
- As válvulas de segurança compartilhadas pelas duas ferramentas incluem a simulação que mostra o que aconteceria sem alterar nada e a possibilidade de deixar um job específico de lado enquanto alguém investiga.
