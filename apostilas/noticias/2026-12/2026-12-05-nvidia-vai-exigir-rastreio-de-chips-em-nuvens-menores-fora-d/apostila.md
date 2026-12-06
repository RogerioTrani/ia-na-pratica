# Nvidia vai exigir rastreio de chips em nuvens menores fora dos EUA

_2026-12-05 · noticia_

Esta apostila explica a exigência anunciada pela Nvidia em 30 de novembro: provedores de nuvem de IA fora dos Estados Unidos passaram a ser obrigados a usar o Fleet Intelligence, ferramenta de telemetria que prova onde está cada GPU. Você vai entender o que ela faz, por que a telemetria virou instrumento de controle de exportação e o que o BIS checa numa auditoria. A apostila depois destrincha as mais de 11 horas de depoimento de Jensen Huang, sob juramento, diante de quatro deputados da Câmara, e por que eles saíram insatisfeitos. Você verá também o papel da Megaspeed, a situação do Blackwell, a taxa de 25% sobre as vendas de H200 e a doação de US$ 25 milhões aprovada pelo conselho. No fim, você sabe quais números sustentam o caso, o que é fato confirmado, o que é relato de reportagem e o que fazer se opera, compra ou vende capacidade de GPU fora dos EUA.

## O fato

Em 30 de novembro de 2026, a Nvidia tornou obrigatório o uso do Fleet Intelligence por provedores de nuvem de IA sediados fora dos Estados Unidos, as chamadas neoclouds. Trata-se de um software de telemetria que verifica a identidade e a localização das GPUs da empresa, o que permite comprovar onde o hardware está físico quando o Bureau of Industry and Security (BIS), do Departamento de Comércio dos EUA, faz uma auditoria. No mesmo anúncio, a Nvidia criou o cargo de Chief Compliance Officer, ligado ao CEO e ao Conselho, com a missão de supervisionar controles de exportação.

Um dia depois do anúncio, o CEO Jensen Huang se apresentou voluntariamente a uma sessão a portas fechadas da Câmara dos Representantes e respondeu, sob juramento, por mais de 11 horas. Diante dele, quatro deputados: Brian Mast e John Moolenaar pelos republicanos, Gregory Meeks e Ro Khanna pelos democranos. A transcrição oficial do depoimento tem 253 páginas.

O resultado público foi um grupo de parlamentares declaradamente insatisfeito. Mast, presidente da Comissão de Relações Exteriores, disse que a frase mais repetida na sala foi “não lembro” ou “não sei”. Assim, uma história que começou como escândalo pessoal virou questão oficial de segurança nacional, com consequências contratuais para quem opera nuvem fora dos Estados Unidos.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>

## Por que isso importa

Controle de exportação de semicondutores funciona de um jeito diferente do controle de qualquer mercadoria comum: a lei não proíbe apenas a venda, ela acompanha o equipamento depois da venda. Um acelerador autorizado a sair para um país pode ser revendido, realocado ou usado para treinar modelos em outro lugar. Por isso, a pergunta relevante deixa de ser “para quem foi a nota fiscal” e passa a ser “onde esta placa está rodando hoje”.

Esse é exatamente o vazio que a telemetria preenche. Enquanto não havia prova técnica de localização, a conformidade dependia de documento, contrato e da palavra do comprador. Com um software que reporta identidade e posição das GPUs, a empresa consegue apresentar ao regulador uma evidência contínua, e o auditor consegue confrontar discurso com dado de parque de máquinas. A obrigação deixa de ser confiança e passa a ser verificação.

O segundo motivo é estrutural: quem tem GPU hoje não é apenas o grande provedor de nuvem. As neoclouds são operações menores e regionais, montadas para vender capacidade de treino e inferência, justamente o tipo de fornecedor que fica mais difícil de auditar porque tem menos equipe de conformidade e mais rotatividade de contrato. É sobre essa camada que a exigência recai.

Por fim, há o peso político. Quando o presidente de uma comissão da Câmara afirma que houve “cegueira deliberada” na fronteira entre segurança nacional e os chips da empresa, e quando o presidente do comitê sobre a China diz que a credibilidade em matéria de segurança nacional de Huang sofreu um golpe sério, o tema deixa de ser disputa de bastidor e passa a virar risco regulatório e risco comercial para clientes e parceiros. Para o setor, a sinalização é que a próxima rodada de regras vem de cima, com prazo e fiscalização.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>

## O Fleet Intelligence: o que a Nvidia passou a exigir

O Fleet Intelligence é o software da Nvidia que rastreia a frota de GPUs: ele verifica a identidade de cada acelerador e a sua localização física. A empresa o tornou obrigatório, em 30 de novembro, para provedores de nuvem de IA sediados fora dos Estados Unidos. Na prática, o dado que antes vivia na planilha do cliente agora precisa sair da própria infraestrutura, de forma auditável, e sustentar a resposta a uma auditoria do BIS.

A ferramenta não é uma novidade que nasce com a exigência: ela já roda em mais de 100 mil GPUs. Isso muda o debate de “isto é viável?” para “quem ainda não adotou?”. Para uma neocloud que já usa o Fleet Intelligence, o efeito é de rotina e de contrato. Para uma que não usa, o efeito é precisar levantar inventário, expor telemetria para um fornecedor externo e aceitar que a prova de localização passa a ser parte do serviço entregue ao cliente.

Um ponto que muita leitura apressada erra: a nota pública da Nvidia descreve a exigência como algo em vigor e não fixa um prazo-limite de adequação para as neoclouds. Quem precisa se organizar tem de tirar a data do próprio contrato ou do contato com a Nvidia, e não de uma tabela de vencimento publicada. O escopo confirmado pela nota é o uso do Fleet Intelligence pelas neoclouds fora dos Estados Unidos, com auditorias do BIS e a base de mais de 100 mil GPUs já cobertas.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>

## Chief Compliance Officer e a mudança de comportamento da Nvidia

No mesmo anúncio de 30 de novembro, a Nvidia criou o cargo de Chief Compliance Officer, com reporte direto ao CEO e ao Conselho. Colocar conformidade de exportação na linha do comando e do Conselho é a forma institucional de dizer que o assunto deixou de ser problema jurídico de fim de fila: virou item de governança, com dono, com acesso ao topo e com obrigação de responder por ele.

A leitura que os próprios deputados fizeram é que a pressão já estava movendo a empresa antes do depoimento. O anúncio veio na segunda-feira, o interrogatório na terça. Isso importa para quem compra e para quem vende: quando uma exigência técnica aparece nesse intervalo, ela tende a ser tratada como resposta a um risco regulatorio concreto, e não como lançamento de produto.

Há ainda um sinal que veio da própria sala fechada. Segundo Moolenaar, Huang disse aos parlamentares que apoia projetos mais rígidos de exportação de chips que senadores querem aprovar ainda neste ano como parte da lei anual de defesa, e resumiu a posição dizendo que o setor precisa de um regime forte de controle de exportação. Ao mesmo tempo, a Nvidia já havia anunciado novos controles de exportação. Ou seja: a empresa se posiciona a favor de regra mais dura e, na mesma fala, mantém o interesse comercial de vender seu chip mais avançado para a China. Essas duas coisas convivem, e é essa convivência que os parlamentares contestam.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>

## As mais de 11 horas a portas fechadas

Huang se apresentou voluntariamente e ficou mais de 11 horas sob juramento diante de um painel de quatro deputados da Câmara, a portas fechadas, na terça-feira. Estavam na sala Brian Mast, presidente da Comissão de Relações Exteriores, e John Moolenaar, presidente do comitê seleto sobre a China, pelos republicanos, e Gregory Meeks, democrata de maior hierarquia na Comissão de Relações Exteriores, com Ro Khanna, democrata de maior hierarquia no comitê sobre a China. A transcrição oficial tem 253 páginas.

Dois detalhes dizem muito sobre o formato. Primeiro, Huang não invocou privilégio executivo nem a Quinta Emenda, o que retira a defesa clássica de quem se recusa a responder. Segundo, ele não fez nenhum comentário público aos repórteres que esperavam do lado de fora da reunião fechada, e havia oito advogados dentro da sala, com mais advogados do lado de fora — algo que Moolenaar destacou ao dizer que preferia muito mais transparência.

Foi o interrogatório mais extenso que Huang enfrentou desde o episódio de três semanas em que deixou o cargo de CEO e voltou ao comando da empresa a pedido do presidente Donald Trump. O depoimento teve também uma sequência anunciada: o diretor-geral jurídico da Nvidia, Tim Teter, foi agendado para a própria entrevista fechada com os mesmos parlamentares, na quarta-feira às 9h, e Huang deve depor publicamente no Senado na quinta-feira.

Huang deixou na mesa compromissos concretos. Segundo Meeks, ele concordou em voltar, em colocar funcionários da Nvidia à disposição e em preservar registros. Também admitiu que apaga com frequência mensagens em aplicativos de conversa, inclusive mensagens de Trump — confissão que, num caso em que se pede rastreabilidade, pesa por conta própria.

Fonte: <https://www.cbsnews.com/news/jensen-huang-nvidia-house-interview-transcript-read/>

## O que os deputados levaram da sala

A crítica central não foi uma resposta isolada, foi o padrão. Mast disse que a frase mais repetida, “over and over again”, foi “não me recordo” ou “não sei”, e resumiu sua impressão afirmando que Huang mostrou uma cegueira deliberada diante do cruzamento entre segurança nacional e os chips da empresa. Moolenaar saiu insatisfeito e disse que a credibilidade de Huang em matéria de segurança nacional sofreu um golpe sério.

Moolenaar também fez a observação mais operativa sobre como a sessão correu: na avaliação dele, Huang claramente recebia aconselhamento de oito advogados dentro da reunião e de vários outros fora dela. É uma forma de dizer que o depoente esteve blindado juridicamente o tempo todo, e que a transparência que os parlamentares queriam não era sobre vontade, era sobre memória e sobre o que a empresa sabia.

Havia ainda a questão da estrutura de decisão. Mast e Meeks relataram que Huang apontava com frequência o diretor-geral jurídico Tim Teter como o responsável por decisões em assuntos que, disse ele, não chegavam até sua mesa. Na declaração preparada que apresentou, Huang enquadrou cada negativa como crença pessoal e afirmou nunca ter recebido um briefing de inteligência defensiva sobre Alice Huang. É uma construção cuidadosa: em vez de negar o fato, ele descreve o que acreditava.

No lado comercial, a discordância foi explícita. Mast disse que Huang afirmou querer continuar vendendo o Blackwell, o chip mais avançado da Nvidia no mercado hoje, para a China — e declarou publicamente não confiar que Huang seja a pessoa certa para comandar a empresa, porque não aceita um chefe de Nvidia que diga estar confortável vendendo Blackwells para a China. Moolenaar, por sua vez, resumiu Huang como “muito ingênuo” em relação ao Partido Comunista Chinês. Meeks acrescentou que existe uma aparência de impropriedade ou favorecimento e que a comissão vai ouvir outras testemunhas e seguir os fatos.

Fonte: <https://www.bbc.co.uk/news/articles/ckqx5ywn9r5lo>

## Megaspeed e o nó do caso

A pergunta que estruturou o depoimento é se os chips mais avançados da Nvidia chegaram à China por meio da Megaspeed, entidade de Singapura previamente ligada a Alice Huang, também citada como Huang Le, e hoje investigada pelas autoridades locais. O caso começou como escândalo pessoal — o envolvimento amoroso de Huang com a empresária chinesa, sem parentesco com ele — e foi reclassificado como questão de segurança nacional, com os dois partidos envolvidos.

Os números circulam por estimativa, não por contabilidade oficial. Diversos veículos relataram que a Megaspeed acumulou US$ 13,3 bilhões em contratos por hardware da Nvidia de exportação controlada. Mast, na sala, apresentou um cálculo diferente: cerca de US$ 10 bilhões em compras ao longo de aproximadamente um ano e meio. São duas grandezas da mesma história, vindas de lugares diferentes, e usá-las como se fossem a mesma cifra é o erro mais comum ao resumir o caso.

O que a Megaspeed tem dentro da Nvidia também foi tema. Segundo Moolenaar, Huang disse aos parlamentares que em algum momento tomou conhecimento de que a Megaspeed estava numa lista interna de não vender da Nvidia — e Moolenaar respondeu que não achou isso creditável considerando o volume de vendas para a empresa e a relação pessoal. Mast foi na mesma direção: é muito difícil acreditar que ele não soubesse de muito mais sobre um cliente tão substancial. Houve ainda o relato, divulgado por veículos de imprensa, de que a Nvidia continuou trabalhando com a Megaspeed depois de incluí-la em uma block list. A Megaspeed nega irregularidade.

Sobre o reconhecimento mais citado da semana, a precisão importa. Huang admitiu, sob juramento e pela primeira vez, que chips restritos da Nvidia foram contrabandeados para a China — mudança em relação às vezes anteriores, em que minimizou as acusações. Mas Meeks observou que Huang não disse que os chips em causa eram da Nvidia. A empresa afirma que cumpre a lei, e Huang disse não saber como o contrabando ocorreu. Fica, portanto, uma admissão de que o desvio existe e uma negativa de que se saiba o caminho dele — as duas coisas juntas, não uma no lugar da outra.

Outros fios foram puxados. Meeks contou que autoridades de Singapura lhe disseram, em reunião, que o país investiga Alice Huang, e que pediram ajuda ao secretário de Comércio dos EUA, Howard Lutnick. Diversos veículos relataram que Singapura deteve Alice Huang e retenho seu passaporte. Huang também não reconheceu conhecer Kang Wei, marido de Alice Huang, que construiu data centers com apoio estatal na China. Segundo relatos de inteligência, Alice Huang teria vínculos com o serviço de espionagem chinês — relato, não conclusão oficial apresentada na sessão.

Fonte: <https://www.bbc.co.uk/news/articles/ckqx5ywn9r5lo>

## Blackwell: o chip proibido que aparece em uso na China

O Blackwell é a linha mais nova e mais avançada de aceleradores que a Nvidia tem hoje no mercado. Ele entra na discussão por um motivo simples: esses aceleradores são proibidos para venda à China e, ainda assim, aparecem em uso por empresas chinesas. É essa distância entre a regra e o que roda nos data centers que coloca o Blackwell no centro da investigação.

Mast disse que Huang afirmou querer vender o Blackwell ao mercado chinês. A frase política veio em seguida: o parlamentar declarou pessoalmente não querer à frente da Nvidia, sob qualquer nome, alguém que diga estar bem com a venda de Blackwells para a China. Note o nível da afirmação — não é que a venda tenha ocorrido; é o desejo declarado de vender que passou a ser critério de confiança para o regulador e para o Congresso.

Para quem trabalha com infraestrutura, a leitura é de risco operacional. Um produto pode ser simultaneamente o mais avançado disponível, o mais restrito para exportação e o mais disputado no mercado cinza. Isso significa contrato de cliente com cláusula de localização, auditoria, e possibilidade real de o fornecedor perder acesso ao chip conforme o clima político mudar.

Fonte: <https://www.bbc.co.uk/news/articles/ckqx5ywn9r5lo>

## A Casa Branca no meio: a taxa de 25% e a doação de US$ 25 milhões

O clima político não é uniforme. Enquanto os parlamentares das duas comissões envolvidas se disseram insatisfeitos, o presidente Donald Trump respaldou Huang ao longo de todo o escândalo e disse na terça que esperava vê-lo de volta à rotina de negócios depois das audiências da semana. Os advogados de Huang chegaram a entregar ao comitê um memorando da administração Trump orientando o executivo a depor “responsavelmente”.

Dois números vieram da própria sessão. Mast relatou que Huang contou aos parlamentares que Trump primeiro pressionou por uma fatia de 50% sobre as vendas recém-licenciadas do H200 para a China e que o valor foi negociado para baixo, até 25% — com Huang dizendo aos deputados que ele mesmo conduziu essa negociação. A taxa incide sobre chips como o H200 vendidos à China.

O outro número é a doação. Meeks disse que Huang contou que a administração pediu à Nvidia uma contribuição para o salão de festas da Casa Branca, que o conselho aprovou e que a empresa doou US$ 25 milhões. Meeks afirmou que, dentro de poucos meses após a doação, a administração liberou as vendas de H200 para a China. É exatamente esse encadeamento temporal que sustenta a fala dele sobre aparência de impropriedade ou favorecimento. Curiosamente, o tema da doação foi o ponto em que Mast disse concordar com Huang: chamou as respostas sobre o salão de festas de “fantásticas” e a doação de algo com que ele concorda.

Huang também abriu um pouco da relação pessoal com o presidente. Segundo Mast, ele disse que fala com Trump cerca de uma a duas vezes por trimestre e que não teve contato com o presidente nos dias que antecederam ou seguiram a sua reconstituição no cargo. São informações que não mudam a regra de exportação, mas mudam o julgamento político do caso — e ajudam a explicar por que a pressão sobre a empresa não vem apenas de um lado do espectro.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-02/five-takeaways-from-huang-s-11-hour-questioning-in-washington>

## Os números

Cada número abaixo vem de um lugar diferente — nota oficial da Nvidia, transcrição e relatos da sessão fechada, estimativas citadas por deputados e reportagens sobre a Megaspeed. A coluna de significado existe justamente para impedir que se compare coisa com coisa.

- 30 de novembro de 2026: data do anúncio da Nvidia tornando o Fleet Intelligence obrigatório para neoclouds fora dos EUA e criando o cargo de Chief Compliance Officer. É o único marco de tempo que a nota fixa — não há prazo-limite de adequação publicado.
- Mais de 11 horas: duração do interrogatório de Huang, sob juramento, a portas fechadas, na terça. É uma medida de extensão da sessão, não de gravidade das acusações.
- 253 páginas: tamanho da transcrição oficial do depoimento. É o documento primário: qualquer afirmação sobre o que foi dito deve ser conferida ali.
- 4 deputados na sala: Brian Mast e John Moolenaar pelos republicanos, Gregory Meeks e Ro Khanna pelos democranos. Formato bipartidário, o que reduz a leitura de caça política isolada.
- 8 advogados dentro da sala, mais advogados do lado de fora: dado citado por Moolenaar para explicar a insatisfação com o nível de transparência.
- Mais de 100 mil GPUs: base em que o Fleet Intelligence já roda. Significa que a ferramenta é infraestrutura em produção, não piloto — e não é o censo mundial de GPUs da Nvidia.
- 1 dia: intervalo entre o anúncio da Nvidia (segunda) e o depoimento (terça). Não é prazo de adequação das neoclouds.
- 25%: taxa negociada incidente sobre vendas de chips como o H200 à China, informada por Huang segundo os parlamentares. Não é preço do chip nem alíquota de imposto geral.
- 50%: valor que, segundo relato de Mast, Trump pediu inicialmente antes de a negociação chegar a 25%. Relato de parlamentar sobre fala em sessão fechada.
- US$ 25 milhões: doação aprovada pelo conselho da Nvidia à Casa Branca, pedida pela administração, destinada ao salão de festas. Doação, não multa nem receita.
- Poucos meses: intervalo relatado por Meeks entre a doação e a liberação das vendas de H200 para a China. É tempo narrado por um deputado, não calendário oficial publicado.
- US$ 13,3 bilhões: contratos de hardware de exportação controlada atribuídos à Megaspeed, segundo reportagens de diversos veículos. Valor reportado, não cifra contábil confirmada em juízo.
- Cerca de US$ 10 bilhões em aproximadamente um ano e meio: estimativa de Mast para as compras da Megaspeed. Convive com o número acima e não é a mesma medição.
- Quarta-feira às 9h: entrevista fechada prevista de Tim Teter, diretor-geral jurídico da Nvidia, com os mesmos parlamentares.
- Quinta-feira: depoimento público previsto de Huang no Senado.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>

## O que muda para você

Imagine que você opera uma nuvem de IA fora dos Estados Unidos, com um punhado de servidores GPU alugados de um parceiro e alguns nós em colocation. Até aqui, responder a um cliente que pergunta “onde estão as minhas placas?” era tarefa comercial: uma resposta escrita, um contrato, talvez uma declara­ção do fornecedor. Com o Fleet Intelligence obrigatório, essa resposta vira tarefa de engenharia. A localização sai do inventário e entra num registro contínuo, que pode ser apresentado em auditoria do BIS.

Agora imagine o outro lado da mesa: você compra capacidade de um provedor regional para treinar um modelo, e o risco regulatório é seu, porque o contrato pode ser interrompido se a prova de localização não vier. Nesse cenário, a pergunta a fazer antes de assinar deixa de ser “quantos GPUs vocês têm?” e passa a incluir quem responde pela conformidade de exportação e se a telemetria da frota está ativa. É uma cláusula nova no vocabulário de compra de compute.

Para quem trabalha com IA sem operar hardware, a mudança é de contexto de mercado. Um chip como o Blackwell, o mais avançado que a Nvidia tem no mercado e proibido para a China, aparece no centro de uma investigação sobre desvio. Isso tende a significar mais controle sobre quem compra, mais documentação e menos tolerância a revenda. Já para quem só acompanha notícias de IA, o efeito é entender por que uma decisão de infraestrutura virou tema de Congresso: a GPU deixou de ser mercadoria e passou a ser ativo rastreado.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>

## O que fazer hoje

1. Se você opera GPUs fora dos Estados Unidos, levante o inventário real da frota: modelo, número de série, endereço físico do data center e se a máquina está em manutenção, emprestada ou desligada. Resultado esperado: uma lista fechada que você consegue mostrar sem depender da memória de ninguém.
2. Verifique se o Fleet Intelligence está instalado e reportando em todos os nós, inclusive nos que entraram depois da última varredura. Resultado esperado: cada GPU da lista do passo 1 aparece como coberta pela telemetria, sem lacuna.
3. Registre por escrito quem é o responsável pela conformidade de exportação na sua operação e a quem ele responde. Resultado esperado: um nome e uma linha de reporte clara, o mesmo desenho que a Nvidia adotou ao criar um Chief Compliance Officer ligado ao CEO e ao Conselho.
4. Separe a documentação que sustenta cada máquina: contrato de compra ou de locação, nota fiscal, comprovante de entrega no site e cláusula sobre revenda ou remanejamento. Resultado esperado: para cada GPU, um pacote que liga o número de série ao endereço físico e ao papel que autorizou aquela máquina ali.
5. Se você compra capacidade, envie ao fornecedor duas perguntas objetivas: a telemetria da frota está ativa e quem responde por auditoria do BIS. Resultado esperado: resposta com nome e evidência, ou a confirmação de que o risco de conformidade ficou com você.
6. Leia a transcrição oficial do depoimento antes de confiar em qualquer resumo circulando nas redes. Resultado esperado: você identifica as afirmações pelas quais Huang de fato respondeu e as que são interpretação de parlamentar.
7. Marque na agenda os próximos compromissos: a entrevista fechada de Tim Teter com os mesmos parlamentares, na quarta-feira às 9h, e o depoimento público de Huang no Senado, na quinta-feira. Resultado esperado: você acompanha o caso pelo calendário oficial, não por rumores de bastidor.

Fonte: <https://www.cbsnews.com/news/jensen-huang-nvidia-house-interview-transcript-read/>

## O que conferir

Aqui é onde o caso costuma ser contado errado, então vale separar o que tem documento do que é relato.

Fato com documento oficial: a exigência do Fleet Intelligence para neoclouds fora dos Estados Unidos, a criação do cargo de Chief Compliance Officer ligado ao CEO e ao Conselho e o anúncio de novos controles de exportação. Para isso, a referência é a nota da Nvidia.

Fato com registro público: que houve mais de 11 horas de interrogatório sob juramento, a portas fechadas, com quatro deputados, e que a transcrição tem 253 páginas. O conteúdo exato das respostas só pode ser confirmado lendo a transcrição.

Relato de parlamentar sobre fala em sessão fechada: a vontade de vender Blackwell à China, a negociação pessoal da taxa de 25%, o pedido inicial de 50%, a doação de US$ 25 milhões para o salão de festas e a afirmação de que a liberação das vendas de H200 veio poucos meses depois. Isso é o que os deputados disseram que Huang disse. É forte, mas não é veredito.

Estimativa, não contabilidade: US$ 13,3 bilhões em contratos atribuídos à Megaspeed, citados por diversos veículos, e cerca de US$ 10 bilhões em um ano e meio, número de Mast. Diferentemente da base de mais de 100 mil GPUs onde a ferramenta roda, esses valores não são uma medição técnica verificável na nota oficial.

Suspensão de leitura mais importante: não existe prazo de adequação publicado. A nota pública da Nvidia não fixa uma data-limite para as neoclouds, então qualquer calendário de “adequação até” que você vir por aí é inferência de outra pessoa. Descreva a exigência como em vigor e confirme obrigações contratuais no seu próprio acordo.

Cuidado com a qualidade da descrição sobre a Megaspeed. A formulação precisa é entidade de Singapura previamente ligada a Alice Huang, hoje investigada pelas autoridades locais. Dizer que ela é dirigida por Alice Huang hoje é uma afirmação sem confirmação, e a própria Megaspeed nega irregularidade.

Igual cuidado com a admissão de Huang: ele reconheceu que chips restritos foram contrabandeados para a China, mas disse não saber como o contrabando ocorreu, afirmou que a empresa cumpre a lei e, segundo Meeks, não disse que os chips em causa eram da Nvidia. Admitir que existe desvio não é admitir responsabilidade da empresa pelo desvio.

Regra de ouro antes de confiar num resumo: verifique se o número que você está repetindo vem da nota oficial, da transcrição, de uma estimativa de deputado ou de uma reportagem sobre a Megaspeed. As quatro fontes têm pesos completamente diferentes.

- Confirme na transcrição oficial, e não em postagens, o que Huang respondeu sobre a Megaspeed.
- Confirme na nota oficial da Nvidia o escopo da exigência do Fleet Intelligence: neoclouds fora dos EUA, prova de identidade e localização das GPUs, auditorias do BIS.
- Não trate a ausência de data-limite na nota como liberdade de prazo: trate como obrigação em vigor com adequação definida contrato a contrato.
- Distingua H200, Blackwell e a base de GPUs sob telemetria: são recortes diferentes e não se somam.
- Lembre que depoimento a portas fechadas não tem contraditório público na hora: a interpretação é dos parlamentares presentes.
- Trate como relato de imprensa os itens sobre continuísmo de trabalho com a Megaspeed após inclusão em block list e sobre detenção e retenção de passaporte em Singapura.
- Trate como hipótese, não como fato, a suspeita relatada por autoridades de inteligência sobre vínculos de Alice Huang com o serviço de espionagem chinês.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-02/five-takeaways-from-huang-s-11-hour-questioning-in-washington>

## Glossário

- Neocloud: provedor de nuvem de IA menor e mais recente que os grandes hyperscalers, focado em alugar capacidade de GPU para treino e inferência.
- GPU: unidade de processamento gráfico, o tipo de acelerador usado para treinar e rodar modelos de IA.
- Fleet Intelligence: software da Nvidia que faz telemetria da frota de GPUs, verificando identidade e localização de cada acelerador.
- Telemetria: coleta automática de dados vinda do próprio equipamento, enviada de forma contínua para quem administra a infraestrutura.
- BIS: Bureau of Industry and Security, o órgão do Departamento de Comércio dos EUA que administra e fiscaliza controles de exportação.
- Controle de exportação: regra que restringe a venda e o envio de tecnologia sensível para certos países, e que acompanha o equipamento depois da venda.
- Block list: lista de entidades que ficam proibidas ou restritas de comprar determinado produto ou tecnologia.
- Lista interna de não vender (do-not-sell): relação própria de uma empresa de clientes com quem ela decidiu não fechar negócio, independentemente da obrigação legal.
- Chief Compliance Officer: executivo responsável por garantir que a empresa cumpra as regras aplicáveis ao seu negócio, com reporte ao comando e ao conselho.
- H200 e Blackwell: famílias de aceleradores da Nvidia. O Blackwell é o mais avançado no mercado hoje e é proibido para venda à China; a taxa negociada de 25% incide sobre vendas como as do H200 à China.
- Privilégio executivo: argumento de que comunicações internas do Executivo não precisam ser reveladas ao Congresso.
- Quinta Emenda: trecho da Constituição dos EUA que protege a pessoa de ser obrigada a produzir prova contra si mesma.
- Depoimento sob juramento: fala formal em que a pessoa promete dizer a verdade e pode responder por falsidade depois.
- Transcrição oficial: registro palavra por palavra da sessão, o documento primário para conferir o que foi dito.

Fonte: <https://www.cbsnews.com/news/jensen-huang-nvidia-house-interview-transcript-read/>

## Para onde ir depois

- Leia a transcrição oficial das mais de 11 horas de depoimento de Jensen Huang nos comitês da Câmara, que tem 253 páginas, em https://www.cbsnews.com/news/jensen-huang-nvidia-house-interview-transcript-read/.
- Consulte o comunicado oficial da Nvidia sobre os programas de segurança nacional e controles de exportação, em https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs.
- Acompanhe a cobertura do depoimento, da Megaspeed, de Alice Huang e dos chips Blackwell na BBC News, em https://www.bbc.co.uk/news/articles/ckqx5ywn9r5lo.
- Compare as cinco conclusões do questionamento em Washington, incluindo a taxa de 25% e a doação de US$ 25 milhões, na Bloomberg, em https://www.bloomberg.com/news/articles/2026-12-02/five-takeaways-from-huang-s-11-hour-questioning-in-washington.
- Siga os dois compromissos marcados: a entrevista fechada do diretor-geral jurídico da Nvidia, Tim Teter, com os mesmos parlamentares na quarta-feira às 9h, e o depoimento público de Huang no Senado na quinta-feira.
- Pratique a parte de infraestrutura: monte hoje o inventário da sua frota de GPUs com endereço físico e modelo, e teste se você consegue provar a localização de cada máquina em menos de uma hora.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>

## Além do vídeo

- Ro Khanna, democrata de maior hierarquia no comitê seleto sobre a China, disse pela manhã, ao entrar para a entrevista, que queria saber “o que Jensen sabia, o que o conselho sabia e por que isso aconteceu”.
- Huang relatou a Mast que fala com Trump cerca de uma a duas vezes por trimestre e que não teve contato com o presidente nos dias antes ou depois de sua volta ao cargo.
- Os advogados de Huang entregaram ao comitê um memorando da administração Trump orientando o executivo a depor “responsavelmente”, segundo Meeks.
- Mast disse que seus dispositivos, de Huang, ficaram por vezes sozinhos com Alice Huang.
- Moolenaar disse que Huang foi “muito ingênuo” em relação ao Partido Comunista Chinês.
- Na declaração preparada, Huang tratou cada negativa como crença pessoal e afirmou nunca ter recebido briefing de inteligência defensiva sobre Alice Huang.
- Meeks afirmou que houve aparência de impropriedade ou favorecimento e que a comissão vai ouvir outras testemunhas e seguir os fatos.
- Mast disse que concordou com Huang no tema do salão de festas: chamou as respostas de “fantásticas” e a doação de algo com que concorda.
- O episódio de três semanas em que Huang renunciou ao cargo de CEO e voltou ao comando a pedido de Trump foi o pano de fundo que torna este o interrogatório mais extenso desde então.
- Huang apontou repetidamente o diretor-geral jurídico Tim Teter como decisor em assuntos que, disse ele, não chegavam à sua mesa.
- Diversos veículos relataram que Singapura deteve Alice Huang e reteve seu passaporte, e que autoridades de Singapura dizem investigar o caso — ela foi descrita como empresária chinesa sem parentesco com Jensen Huang.
- Meeks disse que Singapura procurou o secretário de Comércio dos EUA, Howard Lutnick, para pedir ajuda na investigação sobre Alice Huang.
