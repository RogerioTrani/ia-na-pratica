# Possíveis ciberataques voltam a afetar freezers de supermercados europeus

_2026-12-29 · noticia_

Esta apostila explica o que se sabe e o que ainda não está confirmado sobre os suspeitos ciberataques que alteraram a temperatura de freezers de supermercados em seis países da Europa na madrugada de 2 de novembro de 2026, três semanas depois do ataque francês que teve cerca de 700 vítimas informadas pelo Ministério Público de Paris. Você vai entender como um controlador de refrigeração alcançado pela rede vira dano físico: estoque perdido, painel travado e reparo que, no relato da instaladora belga Sabcobel, começou às 1h com técnicos em campo e exigiu modificação física nas unidades afetadas. A leitura ensina a separar relato de empresa de afirmação de autoridade, número consolidado de recorte parcial e nome de fabricante citado de causa técnica comprovada. No fim, você sabe aplicar um checklist de sete pontos em quem opera refrigeração comercial: inventário de equipamentos críticos, responsáveis autorizados, segmentação da rede dos controladores, monitoramento independente de temperatura, contingência de estoque, substituição planejada de equipamento fora de suporte e rotina de segurança dos alimentos depois da falha. E tem na mão o calendário do Regulamento (UE) 2024/2847, a Lei de Resiliência Cibernética, com as datas que valem para esses produtos.

## O fato

Na madrugada de 2 de novembro de 2026, freezers e refrigeradores de supermercados em seis países da Europa tiveram a temperatura alterada por ação externa suspeita. Varejistas e fornecedores de equipamento relataram incidentes suspeitos e perda de estoque, e descreveram o episódio como ciberataque. É a segunda onda em poucas semanas: o caso vem três semanas depois do ataque francês, quando hackers comprometeram controladores remotos de refrigeração expostos na internet.

A Bélgica identificou mais de 50 estabelecimentos. Irlanda, Estônia, Países Baixos e Luxemburgo somam mais de uma dezena. A Suécia descreveu um número limitado de lojas menores. No ataque de outubro na França, o Ministério Público de Paris informou cerca de 700 vítimas.

Dois cuidados de leitura já na largada. Nesta segunda onda, a exposição dos controles à internet ainda não está confirmada em todos os países. E, até 2 de novembro de 2026, nenhuma autoridade de polícia ou órgão de governo tinha identificado os autores: nenhum grupo reivindicou o ataque de 2 de novembro nem o de outubro, e não se sabe se foram os mesmos responsáveis.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## Por que isso importa

Um controlador de refrigeração comercial é um computador embutido: ele mede a temperatura do armário, compara com o valor ajustado e decide ligar ou desligar o compressor. Quando alguém alcança esse controlador pela rede, o efeito não fica no mundo digital. O valor ajustado muda, o aparelho para de gelar e o alimento estraga. A intrusão vira dano físico e prejuízo financeiro, sem precisar de sequestro de arquivo nem de mensagem de resgate.

O caso francês deslocou a conversa de um modelo com defeito para uma família de equipamento. A ANSSI, agência francesa de cibersegurança, comunicou que os ataques alcançaram controladores remotos de marcas diferentes. Um problema compartilhado entre marcas e gerações de produto escala muito mais rápido do que a falha de um modelo isolado, porque alcança o que já está instalado.

Existe ainda o fator tempo. Equipamento de refrigeração é instalado uma vez e trabalha por anos, muitas vezes sem revisão. Quando o fabricante encerra o suporte, o aparelho continua crítico para a operação, mas deixa de receber correções. Dispositivo de longa vida, caminho de rede aberto e atualização que não chega é a combinação que transforma um incidente pontual em risco estrutural do varejo e da indústria de alimentos.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## Os países atingidos e a contagem que não fecha

Os números chegaram em recortes separados, e não há uma contagem única. Cada parte falou do que conseguia ver no próprio país, no dia 2 de novembro de 2026. Somar tudo e anunciar um total é erro de leitura: os recortes não usam o mesmo critério nem o mesmo momento, e alguns são descrição qualitativa, como o número limitado de lojas menores citado na Suécia.

O segundo ponto é a unidade de contagem. Como cada loja pode ter vários armários e gôndolas frias, estabelecimento não equivale a unidade de refrigeração. Mais de 50 estabelecimentos identificados na Bélgica não diz quantos controladores foram atingidos, e a quantidade de aparelhos atingidos não diz quanto estoque se perdeu.

Trate esses valores como piso do que foi identificado, e não como medida do estrago. O que ainda não existe é um total consolidado e a correspondência entre estabelecimentos, unidades de refrigeração e perda de estoque.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## Ajuste remoto: freezers a 50 °C

![Varejistas relataram freezers ajustados remotamente para 50 °C, com ar quente entrando](figuras/04-ajuste-remoto-freezers-a-50-c.png)

_Varejistas relataram freezers ajustados remotamente para 50 °C, com ar quente entrando_

O gerente Rickard Nilsson contou à emissora TV4 que não conseguia alterar a temperatura dos aparelhos. Ele descreveu ar quente entrando nos freezers e a perda do estoque refrigerado e congelado. Esse é o detalhe mais importante do relato: não se tratava de uma leitura errada de termômetro, e sim de perda do controle do ajuste, com o equipamento fazendo o que alguém de fora mandou.

Varejistas relataram freezers ajustados remotamente para 50 °C, como no cenário francês. Um aparelho feito para trabalhar em temperatura negativa, levado a 50 °C, descongela e depois recebe ar quente de verdade. O dano ao produto não desaparece quando o controle volta: o lote que saiu da faixa tem consequência própria, e é por isso que a recuperação de um incidente assim termina em rotina de segurança dos alimentos, não em painel religado.

Recorte obrigatório: O relato de Nilsson é de uma unidade no sul da Suécia, e não da rede inteira. As redes varejistas do país falaram em número limitado de lojas menores atingidas. O valor de 50 °C vem da descrição de ajuste remoto feita por varejistas, e não de uma contagem de unidades ou de estoque perdido.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## Quem descreve o episódio como ciberataque

A descrição de ciberataque veio de varejistas e de fornecedores de equipamento. Nenhuma autoridade de polícia ou órgão de governo tinha identificado os autores até 2 de novembro de 2026. O relato das empresas acompanha o trabalho de investigação, sem substituir a identificação oficial dos responsáveis.

Isso não torna o relato menos informativo. Uma empresa que mobiliza técnico de madrugada, descreve painel travado e armário esquentando está registrando o comportamento de um sistema que ela opera todos os dias, e esse comportamento não acontece sozinho. O que o relato não faz é dizer quem causou e por quê.

Para ler qualquer notícia de segurança, separe três camadas: o que a empresa atingida observa, o que o fabricante admite sobre seus produtos e o que uma autoridade afirma sobre autoria. As três têm pesos diferentes e se movem em ritmos diferentes. Confundi-las é a origem da maior parte do alarme desnecessário e da maior parte das decisões erradas tomadas na primeira hora.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## A onda de outubro na França

A comparação com a onda de 2 de novembro de 2026 vem de três semanas antes. Hackers comprometeram controladores remotos de refrigeração expostos na internet em centenas de supermercados franceses. O Ministério Público de Paris informou cerca de 700 vítimas no ataque de outubro, e a ANSSI comunicou que os ataques alcançaram controladores remotos de marcas diferentes.

A expressão técnica que importa aqui é "exposto na internet". Um controlador com endereço alcançável de fora não espera que alguém esteja dentro da rede da loja: ele responde a qualquer conexão que consiga chegar até ele. Esse acesso costuma existir para o suporte remoto do fornecedor, que acompanha o equipamento de longe, exatamente a função que faz a refrigeração ser operável em dezenas de lojas.

O retrato da ANSSI é de família de equipamento, não de um modelo isolado. Marcas diferentes atingidas no mesmo episódio apontam para um padrão comum de acesso remoto e de instalação na rede da loja, e não para um único aparelho com um defeito pontual. É essa leitura que manda olhar a arquitetura do acesso, em vez de só o modelo do controlador.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## Causa técnica: o que foi dito e o que foi registrado

Depois dos incidentes apareceram explicações com donos diferentes. Na Estônia, um contratante informou que os atacantes acessaram um sistema antigo da Danfoss. A emissora holandesa NOS noticiou que equipamentos da Copeland também foram alvo na Bélgica.

Depois do ataque francês, as duas empresas disseram que os aparelhos atingidos eram, em sua maior parte, produtos descontinuados e sem atualizações de segurança. A expressão "em sua maior parte" sustenta duas coisas: admite que havia equipamento com suporte entre os atingidos e não declara que todos estavam fora de suporte.

Os dois relatos não formam uma causa técnica única e não mostram equipamento fora de suporte em todos os casos. Nome de fabricante citado por um contratante ou por uma reportagem é pista, não prova de que a falha esteja naquele produto. A confirmação exige análise do equipamento e do caminho de rede usado para alcançá-lo, e é por isso que causa técnica e autoria andam em velocidades diferentes numa investigação.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## Fim de serviço: os equipamentos legados na mira

Em boletim de outubro de 2025, a Danfoss informou que aplicava fim de serviço, a "End of Service", a produtos legados. A empresa citou a legislação europeia recente de cibersegurança e disse que manter o suporte criaria novas obrigações legais de publicar atualizações de segurança. Ou seja: o encerramento do suporte foi apresentado como decisão de conformidade regulatória, e não como reconhecimento de falha.

O boletim também lembrou ataques anteriores com os controladores da fabricante. No começo da invasão russa da Ucrânia, atacantes miraram supermercados russos com esse controlador. Outras 40 lojas foram atingidas em Israel, e a Danfoss informou que faltava firewall ou VPN adequados nesses casos. Nada disso estabelece relação de autoria com os incidentes atuais; o que esses episódios mostram é que o tipo de exposição envolvida já causou problema antes.

O ponto de gestão é este: Fim de serviço não é fim de uso. O equipamento continua na parede, gelando, crítico para a operação, e quem decide a substituição é você, não o calendário do fabricante. A conta fecha por segurança e disponibilidade, não por funcionamento. Um aparelho que gela bem e não recebe correção é uma dívida operacional que alguém vai pagar num horário ruim.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## O que o CCB disse sobre IA e sobre autoria

Katrien Eggers, porta-voz do Centro para a Cibersegurança da Bélgica, o CCB, falou em 2 de novembro de 2026. Ela disse que o órgão acompanhava o caso e não podia dar mais detalhes, afirmou que não se sabe quem está por trás do ataque e que talvez nunca seja possível identificar os autores.

O CCB declarou preocupação com o aumento de incidentes ligado ao uso dirigido de inteligência artificial nos últimos seis meses, descrevendo um cenário que muda muito rápido. A agência citou alta recente no número de vulnerabilidades encontradas e exploradas com ajuda de IA. E informou que ainda não sabia se a IA fez parte desses ataques.

Aí está a distinção que vale para todo o noticiário de segurança com IA. Um fenômeno é estrutural: ferramenta de IA encurta o tempo entre existir uma falha e alguém conseguir explorá-la, porque ajuda a descobrir o ponto fraco e a escrever o código que o usa. Outro fenômeno é o caso concreto. Dizer que a IA deixou o cenário mais perigoso não é dizer que a IA atacou estes freezers, e o próprio CCB manteve as duas afirmações separadas.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## O regulamento europeu: o que muda e quando

A resposta regulatória tem nome e número: O Regulamento (UE) 2024/2847, a Lei de Resiliência Cibernética, em inglês Cyber Resilience Act. Controlador de refrigeração com acesso remoto é produto com elemento digital.

As obrigações de notificação do artigo 14 valem desde 11 de setembro de 2026. A maior parte das regras passa a se aplicar em 11 de dezembro de 2027. A partir daí, o fabricante precisa oferecer período de suporte compatível com a vida útil esperada do produto, que é exatamente a conta que faltou quando equipamentos descontinuados continuaram rodando como peça central da cadeia de frio.

Enquanto isso, não há obrigação legal de corrigir produtos mirados por esse tipo de ataque. Essa frase é o núcleo do problema prático: quem tem hoje um controlador sem suporte está exposto hoje, e a data de 11 de dezembro de 2027 não alcança automaticamente o que já foi vendido e instalado. Para quem opera loja, o calendário regulatório é insumo de planejamento de substituição, não proteção imediata.

Fonte: <https://digital-strategy.ec.europa.eu/en/policies/cra-summary>

## A resposta em campo: modificação física no aparelho

A resposta em campo foi manual. A agência Belga publicou o relato de Stephan Moelans, executivo da Sabcobel, empresa de instalação: a mobilização dos técnicos começou à 1 da madrugada, e a Sabcobel acompanhava cerca de 20 unidades afetadas entre as centenas que gerencia na Bélgica.

O detalhe decisivo é que, segundo a instaladora Sabcobel, as cerca de 20 unidades afetadas que a empresa conhecia na Bélgica precisaram de modificação física, e não só de atualização de software. Quando a correção é física, o tempo de resposta depende de gente disponível, acesso ao local, peça e procedimento aprovado. Uma atualização pode ser distribuída para centenas de unidades de uma vez; uma modificação física acontece uma unidade por vez, e é isso que coloca técnicos na estrada de madrugada.

E há duas ações que parecem a mesma e não são. Retirar o equipamento da rede de comunicação é uma coisa; desligar a refrigeração da tomada é outra. A primeira fecha o caminho por onde alguém de fora alcança o controlador e mantém o aparelho trabalhando. A segunda derruba a cadeia de frio. Confundir as duas durante uma crise troca um problema de segurança por um problema de alimento perdido, e às vezes por um problema de segurança de quem mexe no quadro.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## A leitura setorial: legado, firmware e coordenação entre fornecedor e usuário

Em outubro, na França, invasores comprometeram controladores de refrigeração expostos à internet em redes de supermercados. O Cyber Resilience Act terá exigências mais rígidas a partir de dezembro de 2027.

Nesse contexto, o boletim de outubro de 2025 da Danfoss informou a aplicação da política de fim de serviço a produtos legados e mencionou ataques anteriores que envolveram seus controladores. O conflito que produz o risco está aí: um produto pode chegar ao fim da vida suportada e continuar essencial para a operação diária. Manter em serviço o que não recebe mais atualização de segurança é decisão que sobra para quem opera.

O efeito regulatório passa pelo Cyber Resilience Act, que trata desse tipo de risco, com exigências mais rígidas a partir de dezembro de 2027. O aprendizado de fundo é que a segurança da tecnologia operacional, a rede de máquinas, deixou de ser assunto só de TI e passou a ser assunto de quem responde por estoque, por cadeia de frio e por prejuízo.

## Os números

Cada número abaixo vem de um recorte diferente e responde a uma pergunta diferente. O que não dá para concluir deles é parte do registro.

- 2 de novembro de 2026: data dos relatos da segunda onda, na madrugada de segunda-feira. Não é data de conclusão de investigação nem de identificação de autoria.
- Seis países: Bélgica, Irlanda, Estônia, Países Baixos, Luxemburgo e Suécia aparecem nos relatos iniciais. Não é uma lista de países onde a mesma causa técnica tenha sido comprovada.
- Mais de 50 estabelecimentos na Bélgica: Contagem de lojas identificadas, feita por quem informou o número. Não é quantidade de unidades de refrigeração atingidas.
- Mais de uma dezena: Soma de Irlanda, Estônia, Países Baixos e Luxemburgo, informada em conjunto, sem detalhamento país a país.
- Número limitado de lojas menores na Suécia: descrição feita pelas redes varejistas do país, sem total publicado.
- 50 °C: temperatura para a qual varejistas relataram ajuste remoto de freezers, como no cenário francês. É o valor do relato de ajuste remoto, e não contagem de unidades nem de estoque perdido.
- Cerca de 700 vítimas: Número informado pelo Ministério Público de Paris para o ataque de outubro na França. Vítima é o atingido pelo ataque, e não necessariamente uma rede varejista individual.
- 40 lojas em Israel: episódio antigo citado no boletim da Danfoss, com a informação de que faltava firewall ou VPN adequados nesses casos. Não indica autoria nos incidentes atuais.
- Cerca de 20 unidades afetadas na Sabcobel: Recorte de um instalador, dentro das centenas de unidades que a empresa gerencia na Bélgica. Não é o total belga.
- À 1 da madrugada: hora em que a Sabcobel começou a mobilizar técnicos na Bélgica, para modificação física nas unidades afetadas.
- Últimos seis meses: Período ao qual o CCB associa a mudança no cenário de incidentes ligada ao uso dirigido de inteligência artificial. Não é medição deste ataque.
- 11 de setembro de 2026: data desde a qual valem as obrigações de notificação do artigo 14 do Regulamento (UE) 2024/2847.
- 11 de dezembro de 2027: data em que a maior parte das regras do mesmo regulamento passa a se aplicar, incluindo o período de suporte compatível com a vida útil esperada do produto.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## O que muda para você

Imagine que você opera algumas lojas e recebe uma ligação de madrugada: o painel do congelador não responde, a temperatura sobe e sai ar quente do aparelho. A primeira decisão é se o equipamento é retirado da rede de comunicação, o que fecha o caminho de quem está de fora, ou desligado da tomada, o que resolve uma coisa e destrói a cadeia de frio. A resposta certa depende do aparelho e de quem está autorizado a mexer nele, e não pode ser improvisada por telefone com quem nunca viu aquele quadro.

O que determina as horas seguintes foi decidido antes da crise. Se existe inventário dos equipamentos críticos, você sabe qual é o controlador daquela loja, onde ele está na rede e quem pode operá-lo. Se existe segmentação da rede de comunicação dos controladores, o caminho usado para alcançar aquele aparelho não atravessa as outras lojas. Se existe monitoramento de temperatura independente do sistema do fabricante, você confirma a alteração por uma fonte que não é o próprio equipamento comprometido. Se existe contingência de estoque para refrigerados e congelados, o produto tem para onde ir enquanto o aparelho não volta.

Se nada disso existe, a recuperação depende de improvisar: encontrar técnico disponível, descobrir quem tem autorização para intervir e decidir no escuro entre tirar o aparelho da rede e desligar da tomada, sem registro do que aconteceu. Na Bélgica, a instaladora Sabcobel começou a mobilizar seus técnicos à 1h da madrugada.

A mudança de mentalidade cabe em uma linha do seu plano: um controlador de refrigeração é equipamento com endereço de rede e responsável definido, como qualquer servidor da operação. Ele entra no inventário, tem dono, tem condição de suporte do fabricante e tem data prevista de substituição.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## O que fazer hoje

Nenhum destes pontos é ação comprovadamente adotada nos casos relatados: são recomendações nossas para quem opera refrigeração comercial. Reserve um dia para executar os três primeiros itens e saia dele com papel preenchido.

1. Faça o inventário interno de cada equipamento crítico de refrigeração: percorra as lojas e os pontos de congelados da operação e registre todo aparelho com controlador endereçado em rede, com modelo, local exato e versão de firmware quando ela estiver visível na etiqueta ou no painel. Resultado esperado: uma lista fechada, em que nada de refrigeração crítica ficou fora.
2. Defina os responsáveis autorizados para operar e interromper cada aparelho: para cada item do inventário, escreva o nome de quem pode mexer, o nome de quem pode interromper e um contato que atende de madrugada. Resultado esperado: ninguém precisa decidir, durante a crise, se tem autorização para abrir o quadro.
3. Segmente a rede de comunicação dos controladores: coloque os controladores em rede separada da rede de caixa, de escritório e de visitante, e revise com o fornecedor quais acessos remotos continuam abertos. Resultado esperado: se um controlador for alcançado, o caminho dele não atravessa o resto da operação.
4. Instale monitoramento de temperatura independente do sistema do fabricante: meça os pontos críticos por fora do painel do aparelho, com histórico e alerta que não dependem do controlador. Resultado esperado: quando o fabricante mostrar um valor, você tem como comparar e percebe a divergência antes do prejuízo.
5. Monte a contingência de estoque para produtos refrigerados e congelados: defina para onde vai cada categoria quando a cadeia de frio falhar, quem autoriza a movimentação e onde fica a capacidade reserva. Resultado esperado: a primeira hora de crise é execução de um plano escrito, e não descoberta.
6. Planeje a substituição dos equipamentos fora de suporte: marque o que já está em fim de serviço, peça ao fabricante a condição de suporte por escrito e leve esses itens para o orçamento com data. Resultado esperado: nenhuma loja depende, no ano seguinte, de um controlador que não recebe atualização de segurança.
7. Estabeleça a rotina de segurança dos alimentos depois da falha: antes de recolocar qualquer produto à venda, registre temperatura medida, tempo fora da faixa e o critério de descarte aceito pela sua equipe técnica. Resultado esperado: decisão documentada lote por lote, em vez de julgamento pela aparência do produto.
8. Reserve o dia antes de qualquer crise: Mapeie os aparelhos críticos, confirme quem pode operar cada um e verifique se o fabricante ainda dá suporte. Resultado esperado: os três primeiros itens do checklist atualizados e uma data marcada para refazê-los.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## O que ainda não está confirmado e o que conferir antes de agir

Autoria é o ponto mais frágil do registro. Até a data da apuração, não havia confirmação de que os dois episódios tenham a mesma autoria, nenhum grupo reivindicou o ataque de 2 de novembro nem o de outubro, e nenhuma autoridade de polícia ou órgão de governo tinha identificado os responsáveis. O CCB afirmou ainda que talvez nunca seja possível identificá-los.

O uso de inteligência artificial nesses ataques também não foi confirmado: a preocupação do CCB é com a tendência geral de incidentes ligados ao uso dirigido de IA, e não com este caso. E não houve divulgação de informação sobre exfiltração de dados. Dizer que não há informação sobre roubo de dados não equivale a afirmar que nenhum dado saiu das redes. Em incidente sem laudo publicado, ausência de relato é ausência de dado, não prova de nada.

Antes de qualquer correção, preserve a operação segura, com orientação técnica local e procedimento aprovado. Intervenção em equipamento de refrigeração durante uma crise pode interromper a cadeia de frio e expor quem trabalha no quadro. Revisão humana é obrigatória nas três decisões que importam: tirar o equipamento da rede, mover estoque e descartar alimento.

- Confira se o número citado é de estabelecimentos ou de unidades de refrigeração: uma loja pode ter vários armários e gôndolas frias, e a soma entre países não foi publicada como total consolidado.
- Confira de quem é a afirmação: Relato de empresa atingida, nota de fabricante sobre seus produtos e afirmação de autoridade têm pesos diferentes e não se misturam.
- Trate nome de fabricante como hipótese de causa, não como conclusão: uma empresa prestadora de serviço na Estônia apontou um sistema antigo da Danfoss e a NOS noticiou equipamentos Copeland na Bélgica, e esses dois relatos não formam uma causa técnica única.
- Não converta "em sua maior parte, produtos descontinuados e sem atualizações de segurança" em "todos os equipamentos atingidos estavam fora de suporte".
- Não conclua que a exposição à internet explica esta segunda onda: ela está descrita no caso francês de outubro e ainda não está confirmada em todos os países atingidos agora.
- Não afirme que houve ou não houve roubo de dados: não houve divulgação de informação sobre exfiltração, e isso não encerra a questão.
- Lembre que não havia obrigação legal de corrigir produtos mirados por esse tipo de ataque antes da aplicação das regras principais do Regulamento (UE) 2024/2847, que começa em 11 de dezembro de 2027.
- Confirme por escrito com o fabricante e com o instalador o que exige modificação física: na Bélgica, a correção relatada não se resolveu só com atualização de software.
- Separe retirada da rede de comunicação de desligamento da tomada: a primeira medida não garante que a refrigeração tenha continuado nem que as perdas tenham sido evitadas, porque depende do equipamento e dos responsáveis autorizados.

Fonte: <https://therecord.media/cyberattack-grocery-freezers-europe>

## Glossário

- Controlador remoto de refrigeração: Aparelho que mede a temperatura de um armário ou gôndola, compara com o valor ajustado e liga ou desliga o compressor, permitindo ajuste e acompanhamento de longe.
- Setpoint: Temperatura que o controlador tenta manter. Mudar o setpoint muda o comportamento do equipamento, e não apenas a leitura mostrada.
- Exposto na internet: Equipamento com endereço alcançável de fora da rede local, que responde a conexões vindas da internet.
- End of Service (fim de serviço): Situação em que o fabricante encerra o suporte a um produto, incluindo as atualizações de segurança.
- Equipamento legado: Produto ainda em uso diário, geralmente descontinuado há anos, que não recebe mais correções.
- Firmware: Programa gravado no próprio equipamento, que normalmente exige procedimento específico para ser atualizado.
- Firewall: Barreira entre redes que decide quais conexões são permitidas e quais são bloqueadas.
- VPN: Acesso criptografado que atravessa uma rede pública, usado para alcançar um equipamento sem deixá-lo aberto a qualquer conexão.
- Segmentação de rede: Separar dispositivos em redes distintas, para que um equipamento comprometido não arraste os demais.
- Tecnologia operacional (OT): A rede de máquinas e processos de uma operação, como refrigeração e produção, em contraste com a rede de escritório.
- Vulnerabilidade: Falha que permite um comportamento não previsto no equipamento ou no sistema.
- Exfiltração de dados: Saída de informação de dentro de uma rede para fora dela.
- OEM: Fabricante de equipamento original, que monta o produto final usando componentes de terceiros.
- Cyber Resilience Act (Lei de Resiliência Cibernética): o Regulamento (UE) 2024/2847, que define requisitos de cibersegurança para produtos com elemento digital.
- Artigo 14: O dispositivo do regulamento europeu que trata das obrigações de notificação, em vigor desde 11 de setembro de 2026.
- ANSSI: Agência francesa de cibersegurança.
- CCB: Centro para a Cibersegurança da Bélgica.

## Para onde ir depois

O assunto continua em três frentes: O que as autoridades vão confirmar sobre os dois episódios, o que o calendário do regulamento europeu vai exigir dos fabricantes e o que você consegue executar no seu próprio inventário antes da próxima onda. Duas delas dependem de você.

- Saia do dia de mapeamento com três papéis: O inventário dos aparelhos críticos, a lista de quem pode operar e interromper cada um e a condição de suporte de cada modelo informada pelo fabricante.
- Repita o exercício a cada instalação nova: Se o equipamento tem endereço de rede, entra no inventário com responsável, data da última revisão e condição de suporte.
- Cobre do fornecedor, por escrito, duas informações que hoje decidem o seu risco: se o modelo continua recebendo atualizações de segurança e qual acesso remoto ele mantém aberto.
- Treine a resposta em duas frentes separadas: fechar o caminho de rede do controlador sem derrubar a refrigeração e mover estoque antes que a temperatura saia da faixa.
- Marque 11 de dezembro de 2027 como data de planejamento de compra, quando passa a se aplicar a maior parte das regras do Regulamento (UE) 2024/2847, incluindo o período de suporte compatível com a vida útil esperada do produto.
- Consulte o resumo oficial do Cyber Resilience Act na Comissão Europeia, em digital-strategy.ec.europa.eu/en/policies/cra-summary, e o texto integral em eur-lex.europa.eu/eli/reg/2024/2847/oj/eng.
- Acompanhe o que as autoridades confirmarem sobre os episódios de outubro e de 2 de novembro, mantendo separadas autoria, causa técnica e uso de inteligência artificial.

Fonte: <https://digital-strategy.ec.europa.eu/en/policies/cra-summary>

## Além do vídeo

- A nota da Danfoss em boletim de outubro de 2025, sobre a aplicação da política de fim de serviço a produtos legados, que também mencionou ataques anteriores envolvendo seus controladores.
- A informação de que os aparelhos afetados no ataque francês eram principalmente produtos descontinuados, sem atualizações de segurança.
- O crédito de imagem e a assinatura da matéria original, sem conteúdo didático sobre o caso.
- As manchetes de outros incidentes de segurança listadas na página da matéria, que não tratam de refrigeração comercial.
