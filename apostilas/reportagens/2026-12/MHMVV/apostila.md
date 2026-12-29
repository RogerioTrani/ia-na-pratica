# Duet: o ganho não é a hora, é quantas frentes você enxerga

_2026-12-29 · reportagem_

Esta apostila explica o que é o Claude Duet, o agente proativo que a Anthropic abriu ao público em 10 de dezembro de 2026, e o que ele muda no seu dia de trabalho. Você vai entender por que ele deixou de ser um chat, como ele se conecta a ferramentas por conectores e por navegador remoto, o que é o Morning Brief e onde ficam as tarefas. Também vê os limites reais: países atendidos, planos com acesso, cota compartilhada com a conta normal do Claude e o crédito promocional que só vale para um grupo estreito de contas. No fim, há um passo a passo para ligar o agente em duas frentes do seu trabalho sem perder o controle do que ele envia e do que ele compra.

## O contexto: o controle virou o gargalo

Até pouco tempo atrás, a preocupação de quem usava inteligência artificial era o prompt perfeito. Era possível gastar vinte minutos montando um parágrafo cheio de regras para receber em troca um texto mais ou menos, e ainda assim achar que estava na frente de todo mundo. Gostar do chat faz sentido: ali você manda em tudo, nada sai do lugar se você não apertar Enter, e a inteligência artificial fica quietinha no canto dela.

O problema é que esse controle virou o seu gargalo. Se você precisa parar o que está fazendo, explicar o contexto do zero, copiar informação de um aplicativo e colar no outro e ficar vigiando cada vírgula, você não tem um assistente: você tem um estagiário genial que te chama na mesa a cada cinco minutos. A dor está em ser o ponto único por onde tudo passa, e não em escrever o texto.

A mudança de desenho é sair dessa relação de ida e volta e colocar o agente trabalhando em paralelo, voltando até você com uma recomendação pronta. É por isso que a disputa mudou de nível: ninguém liga mais para qual IA responde melhor uma pergunta simples. Todo mundo quer virar o sistema operacional do seu trabalho. O Google aposta em estar presente em várias ferramentas, cada uma resolvendo um pedacinho, tudo amarrado no ecossistema dele. A Anthropic foi para o lado contrário: centralizar todo o contexto numa conversa única e contínua.

Fonte: <https://www.anthropic.com/claude>

## O que é o Claude Duet

O Claude Duet não é uma aba nova dentro do chat. É um aplicativo separado, feito para ser um agente proativo, que roda no iPhone, no Android, no Mac e na web. A Anthropic registrou a saída do Duet da fase de testes fechados em 10 de dezembro de 2026, com acesso sem lista de espera nos países atendidos.

"Proativo" aqui tem um significado bem concreto: o agente começa a trabalhar sem esperar a sua ordem. Ele consulta as ferramentas que você conectou, adianta rascunhos e leva a decisão e o envio para o seu ok. Um exemplo: a cena das sete da manhã, com o rascunho do e-mail já esperando a sua revisão. É ilustração de funcionamento, não promessa de que metade do trabalho fica pronta sem configuração: sem ferramentas conectadas, não há o que consultar.

A segunda peça da estrutura é que o Duet tem computador próprio e navegador próprio rodando na nuvem. Isso significa que o trabalho continua em segundo plano quando você fecha o notebook, vai almoçar ou vai dormir. O aparelho não executa a tarefa. Ela roda num ambiente dele, separado do seu, e é essa separação que permite que a coisa continue andando sem você.

Fonte: <https://claude.com/product/claude-duet>

## Onde ele roda e qual modelo está por trás

Por trás do Duet vai o Claude Opus 5.5 por padrão, o modelo mais pesado da Anthropic, escolhido para dar conta de projetos longos e complexos sem se perder no caminho. Esse padrão importa porque um agente que trabalha em segundo plano por horas precisa sustentar contexto longo, não só responder bem uma pergunta curta.

O Duet usa o Claude Opus 5.5 por padrão. Se você está avaliando o custo do plano em função do modelo, vale abrir as configurações e checar o que aparece na sua assinatura antes de decidir.

No Mac existe um requisito de plataforma que decide se você instala ou não: o aplicativo exige Apple silicon e macOS 26.5 ou mais novo. Apple silicon é a linha de processadores da Apple baseada em arquitetura ARM, presente nos Macs mais recentes; um Mac Intel mais antigo não atende. Para quem não cumpre os requisitos, a própria Anthropic orienta usar a versão web, que roda no navegador sem depender do app instalado.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Conectores: mais de 15 mil opções, e o que esse número não quer dizer

O anúncio fala em mais de 15 mil conectores e plugins somados no marketplace do Claude: e-mail, calendário, planilha, sistema interno. O número é a soma do catálogo do marketplace, e não uma lista de 15 mil serviços com suporte integral dentro do Duet. Na hora de decidir o que conectar, o que vale é conferir um a um se a ferramenta que você usa está disponível para o agente, e não confiar no total.

Um conector é o caminho oficial entre o agente e um serviço: é ele que permite que o Duet leia a sua caixa de entrada, consulte o calendário ou mexa numa planilha por meio da integração prevista para isso. É o que torna o trabalho confiável e auditável, porque a passagem passa pelo canal que o serviço expõe.

E quando não há conector para o sistema que a sua empresa usa? Aí entra a alternativa: o Duet abre o navegador remoto dele e usa o site como se fosse gente, clicando e digitando como um usuário faria. Vale entender o alcance disso: a navegação remota é um caminho quando não existe conector, não uma garantia de acesso ao sistema interno. Se o sistema velho exige autenticação corporativa específica ou bloqueia acesso automatizado, isso não fica resolvido por causa do número de conectores do marketplace.

No Mac há uma escolha de nível de acesso que muda bastante o risco. Você pode liberar só a leitura das pastas que escolher, ou permitir que o agente opere os aplicativos e veja a tela. O controle do computador está em beta, vem desligado por padrão e, em planos Team ou Enterprise, depende também da liberação pelo proprietário da organização. Ou seja: mesmo que você queira, o recurso pode não estar disponível no seu assento até o dono da organização liberar.

Fonte: <https://claude.com/marketplace/connectors-plugins>

## Morning Brief: o resumo matinal

O Morning Brief é o resumo matinal que o Duet monta com as ferramentas conectadas. Ele reúne o que rolou de madrugada, a lista de prioridades, quem aparece nas suas chamadas e o que precisa da sua leitura, e separa o que é incêndio do que pode esperar. É esse o serviço que filtrava o caos: quem já tinha secretária, analista ou chefe de gabinete recebia esse filtro pronto; o resto do dia abria abas e tentava lembrar o que prometeu mandar na terça.

O ponto importante é que o resumo só tem matéria-prima onde há conexão. Ele é montado a partir do que você ligou ao agente, então um Morning Brief pobre geralmente indica conectores faltando, não falha do produto.

Duas condições de uso merecem atenção antes de você contar com o resumo todo dia. Ele pode ser desligado, se você preferir começar o dia do seu jeito, e ele pausa quando o limite de uso é atingido. Não trate a chegada do resumo toda manhã como entrega garantida: ela depende das ferramentas conectadas e de ter cota disponível.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## O que mudou depois do teste fechado: menos aprovações e mais controle

Quando a Anthropic liberou o preview para fundadores de startup e pequenas empresas, apareceu um problema de comportamento: um assistente proativo demais vira o colega insuportável do escritório. No teste, o Duet às vezes sinalizava itens pouco relevantes e pedia aprovação mais do que devia. A correção apareceu onde mais incomodava: ele pede cerca de um terço menos aprovações antes de começar um trabalho de e-mail, calendário ou documento. Esse número é um recorte específico, não uma queda geral de todas as solicitações de permissão.

Na versão aberta, o agente pensa antes de chamar e espera uma pausa na conversa para não te atropelar. Quando precisa de você, já traz a recomendação pronta, e a sua parte é bater o martelo. Essa é a diferença prática em relação ao modo de pedir autorização a cada passo: a intervenção chega agrupada e com uma sugestão, em vez de ser uma pergunta solta no meio do trabalho.

Você também pode fixar uma permissão permanente em um canal específico. Num canal do Slack que você escolher, o Duet pode postar status sem perguntar. O recorte é esse canal, escolhido por você; não vale para qualquer publicação sua no Slack. É o tipo de exceção que agiliza a rotina de aviso, mas que precisa ser dada de forma consciente, canal por canal.

A tela de login que travava tudo no teste hoje é visível: você assiste ao navegador dele ao vivo. Se ele chega num login ou numa parte de pagamento e trava, você assume o mouse, resolve e decide se ele continua. E nada de tarefa perdida: o que está rodando ou já acabou fica na aba Tasks, uma lista compartilhada entre vocês dois, como um projeto com colega. Você também pode zerar a memória dele quando quiser, recomeçando o contexto em vez de conviver com o que ele já aprendeu.

Fonte: <https://claude.com/resources/articles/claude-duet-waitlist-lifted>

## Senha e pagamento: 1Password, Link e Shop Pay

Para logins, a Anthropic oferece dois caminhos diferentes, e confundir os dois é um erro comum. O primeiro é o formulário seguro: você digita a senha e a IA enxerga o campo, mas não vê a sua senha. O segundo é a integração com o 1Password no Duet, que vale só para os Estados Unidos e territórios e, por enquanto, exige conta pessoal ou familiar do 1Password. Ou seja, não é a conta corporativa da empresa que atende essa integração.

Nos pagamentos, os conectores são o Link, da Stripe, e o Shop Pay. O Link já está disponível no Brasil, além de Estados Unidos, Canadá, Japão, México e Singapura. O Shop Pay continua só nos Estados Unidos. As duas opções aparecem para os planos Pro, Max e Ultra, e exigem aprovação de cada compra.

Na prática, isso define o que você pode testar daqui do Brasil: o pagamento por Link funciona e vem com aprovação por transação, o Shop Pay não, e o 1Password dentro do Duet também não. Antes de montar um fluxo que dependa de senha guardada no cofre, confira se a sua conta e o seu país estão nas condições da integração.

Fonte: <https://support.claude.com/en/articles/15936181-get-started-with-1password-for-claude>

## Sessões do Claude Code e a vantagem da conta

Na prática, você não passa a tarefinha, passa o objetivo, igual faz com um colega no chat da empresa. A vantagem estrutural do Duet é que ele já nasce puxando a memória, as habilidades e os aplicativos da sua conta do Claude: o contexto que você construiu ao longo do tempo não começa do zero em cada tarefa.

Para quem mexe com tecnologia ou produto digital, há uma integração com o Claude Code. O Duet inicia e contata sessões do Claude Code, mas quem escolhe os projetos acessíveis é você, e as mensagens passam por checagem. Um pedido mais pesado ainda pode exigir a sua autorização. Esse detalhe é o que separa a方便 da experiência: o agente alcança os seus repositórios, mas a lista de projetos que ele pode tocar é a sua escolha.

O efeito prático é que um pedido que hoje tomaria duas ferramentas vira um só: você passa o objetivo, o agente puxa o contexto da conta e, quando o trabalho pede código, ele fala com o Claude Code nos projetos que você liberou.

Fonte: <https://claude.com/product/claude-code>

## Como funciona na prática

Exemplo: uma cena das sete da manhã para ilustrar. Você acorda, ainda não sentou, e o rascunho do e-mail para o cliente já está pronto esperando a sua revisão. Ele não inventou isso do nada: o agente consultou as ferramentas que você conectou, viu o que estava pendente e adiantou o rascunho. A decisão de enviar, e o envio em si, continuam com você.

Imagine que você tem uma reunião que caía em cima de um compromisso conflitante. Com o calendário conectado, o conflito é identificado e um novo horário é sugerido, para o seu ok. É o mesmo padrão em três tempos: o agente percebe, ele propõe, você aprova. O que ele não faz sozinho é a parte de decisão.

Exemplo: Você pega a transcrição de uma reunião e pede um protótipo da mudança no site. O pedido entra como objetivo, o Duet usa o contexto da sua conta e, se o trabalho pede sessão do Claude Code, ele fala com o Claude Code nos projetos que você escolheu como acessíveis. Mensagens passam por checagem, e um pedido mais pesado pode exigir autorização antes de sair.

Fonte: <https://claude.com/resources/articles/claude-duet-waitlist-lifted>

## Segurança: duas checagens, não uma

A pergunta que fica na cabeça de quem vai ligar um agente no próprio trabalho é legítima: o que impede o agente de fazer uma besteira no seu nome? A Anthropic parte do princípio de que um boleto pago errado, um contrato apagado ou um e-mail errado para o CEO enterra o produto no dia seguinte. Por isso, a proteção não é uma checagem só, e sim duas, com funções diferentes.

A primeira é um classificador, um sistema separado que revisa as mensagens redigidas antes do envio. Ele atua sobre o texto que o agente produziu, conferindo o que vai sair antes de sair.

A segunda é uma checagem diferente, baseada no modo automático do Claude Code, que avalia se as ações importantes batem com a sua intenção. Ela olha para a ação, não para o texto: se o que está prestes a ser feito corresponde ao que você pediu.

E existe a camada manual. Coisa de alto risco, do tipo pagar conta ou apagar arquivo, continua travada esperando o seu ok explícito. Some a isso o fato de que você pode apagar histórico e zerar a memória do agente quando quiser. A leitura honesta é esta: as checagens reduzem o risco de erro e de ação fora de intenção, mas a aprovação humana nas ações de alto risco é o que garante que a decisão final siga sua.

Fonte: <https://claude.com/resources/articles/claude-duet-safety-privacy-and-security>

## Quem ganha e quem perde

O depoimento publicado que resume melhor o valor do produto não é sobre horas economizadas. Curtis Salinas, Head of Business Technology da Harvey, empresa de software jurídico que usa o Duet, resumiu: é o mais perto que já tive de um chefe de gabinete que nunca bate o ponto. É a experiência de um cliente que usa a ferramenta, não uma métrica medida pela Harvey.

A leitura que dá mais trabalho é a de cobertura: acompanhar mais áreas do negócio do que uma pessoa daria conta sozinha. Economizar tempo é ótimo, mas o que muda o dia é enxergar mais frentes ao mesmo tempo. É essa a métrica que impressiona: quantas frentes você consegue olhar sem que nenhuma fique cega por falta de gente.

Os relatos publicados são concretos e têm nome. Mike Gresham, da Pave, descreveu migrar tarefas agendadas, painéis e bases para o Duet. Sidharth Uberoi, da Rillet, falou em priorizar contratos. Gazi Ruhel, da Snyk, usou o agente para identificar lacunas e redundâncias. São depoimentos de clientes, não prova de que alguém economize oito horas por dia.

Do lado de quem perde alguma coisa, o que fica exposto é o trabalho de quem só arrastava informação de um aplicativo para o outro e chamava isso de ocupação. O que não fica exposto é a decisão: o agente não substitui quem negocia, quem decide para onde o barco vai. Quem acompanha várias frentes ganha alcance; quem fazia só transporte de informação entre telas vê essa parte do cargo encolher.

Fonte: <https://claude.com/resources/articles/claude-duet-waitlist-lifted>

## Quem tem acesso, em quais países e com qual plano

A central de ajuda informa 153 países liberados, com o Brasil dentro e sem lista de espera. Dá para usar pelo aplicativo ou pela web. O detalhe que manda no acesso é o critério: vale o país de cobrança do plano, não a sua localização física. Viajar ou estar deferente não muda o que o seu plano alcança.

Ficam de fora, por enquanto, o Espaço Econômico Europeu, o Reino Unido e a Suíça. A Anthropic diz apenas que trabalha para oferecer suporte nessas regiões, sem prazo anunciado.

Não existe plano gratuito para o Duet: Entra quem paga Pro, Max, Ultra ou Team. No Team, a ativação padrão nos países atendidos começou em 17 de dezembro de 2026, para o proprietário que não optou por manter desativada. Há exceções: quem tem saída de rede desligada ou dispositivos confiáveis obrigatórios não foi ativado automaticamente. No Enterprise, o acesso é beta privado, pedido pela equipe de conta que já atende o plano ou pelo formulário de vendas da Anthropic.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Cota, limites e o crédito promocional

O primeiro ponto é o mais subestimado: O Duet gasta a mesma cota da sua conta normal do Claude. Não é um plano separado que absorve o trabalho dele. Pedir um modelo financeiro pesado ou mil tarefas em segundo plano consome a sua cota muito mais rápido do que num chat comum, porque cada tarefa em segundo plano é trabalho real rodando.

O recorte técnico desse consumo importa: O trabalho proativo, a tarefa que o agente inicia sozinho, conta no limite semanal do plano, não no limite de cinco horas. Quando um limite é atingido, o resumo e os avisos pausam, e é assim que você percebe o esgotamento. Sem os créditos de uso habilitados, não há cobrança extra automática: o agente para, em vez de te surprises com uma conta maior.

Existe um crédito promocional, e ele não serve para todo mundo. A Anthropic abriu crédito de até US$ 500 por semana, com teto de US$ 3.500 no total, para contas selecionadas dos Estados Unidos e territórios que já tinham Duet e plano pago antes de 23 de novembro de 2026. Assinando um plano no Brasil agora, não conte com esse saldo.

As regras do crédito também limitam o quanto ele ajuda: o valor semanal não acumula, a oferta termina em 8 de janeiro de 2027 às 23h59 no horário do Pacífico e o crédito não cobre as sessões do Claude Code abertas pelo Duet. O saldo aparece em Configurações > Uso, que é onde você confere quanto já foi consumido antes de pedir uma tarefa pesada.

Fonte: <https://support.claude.com/en/articles/18518702-claude-duet-promotional-credit-november-offer>

## Linha do tempo

As datas abaixo são as que decidem o que você tem acesso e quando. Elas servem para conferir o seu caso: se a sua conta está no grupo do crédito, se o seu plano Team foi ativado e até quando a promoção vale.

- 23 de novembro de 2026: data de corte para o crédito promocional, que vale para contas selecionadas dos Estados Unidos e territórios que já tinham Duet e plano pago antes dela.
- 10 de dezembro de 2026: a Anthropic registra a saída do Claude Duet da fase de testes fechados, com acesso sem lista de espera nos países atendidos.
- 17 de dezembro de 2026: começa a ativação padrão do Duet no Team, nos países atendidos, para o proprietário que não optou por manter desativada.
- 8 de janeiro de 2027, às 23h59 no horário do Pacífico: término do crédito promocional; o valor semanal não acumula e o crédito não cobre sessões do Claude Code abertas pelo Duet.

Fonte: <https://www.claude.com/resources/articles/claude-duet>

## O que ainda não se sabe e o que conferir antes de confiar

Antes de montar a sua rotina em cima do agente, separe o que é fato publicado do que é relato de cliente. A linha entre os dois é onde a maioria das decisões erradas acontece.

- Os depoimentos da Harvey, da Pave, da Rillet e da Snyk são experiências de clientes que usam a ferramenta, não métricas medidas por essas empresas nem prova de economia de horas por dia.
- O número "mais de 15 mil" é a soma de conectores e plugins do marketplace do Claude; ele não significa 15 mil serviços com suporte integral dentro do Duet.
- A navegação pelo navegador remoto é a alternativa quando não existe conector; não é garantia de acesso ao sistema interno da sua empresa, principalmente se ele exige autenticação corporativa.
- A redução de cerca de um terço se refere às solicitações de aprovação antes de iniciar trabalhos de e-mail, calendário e documento, e não a todas as aprovações do produto.
- Para o Espaço Econômico Europeu, o Reino Unido e a Suíça não há suporte nem prazo: a Anthropic diz apenas que trabalha para oferecer suporte nessas regiões.
- O controle do computador no Mac está em beta, vem desligado e, em Team ou Enterprise, depende da liberação do proprietário da organização.
- O crédito promocional de US$ 500 por semana e US$ 3.500 no total não é benefício de quem contrata um plano no Brasil ao saber da notícia.
- A integração com o 1Password no Duet se restringe aos Estados Unidos e territórios e, por enquanto, exige conta pessoal ou familiar do 1Password.
- O Morning Brief pode ser desligado e pausa quando o limite é atingido; não trate a chegada diária do resumo como entrega garantida.
- As checagens de segurança reduzem risco, mas ações de alto risco, como pagar conta ou apagar arquivo, continuam travadas esperando o seu ok manual: a revisão humana continua sendo sua.

Fonte: <https://claude.com/resources/articles/claude-duet-waitlist-lifted>

## O que você pode fazer

A sequência abaixo parte do acesso e chega até o agente trabalhando em duas frentes do seu trabalho. Cada item diz o resultado esperado, para você saber se deu certo antes de seguir.

1. Confira se o seu caso está liberado: Entre em https://claude.ai/duet e verifique o país atendido, lembrando que vale o país de cobrança do plano, não a sua localização física. Resultado esperado: o Brasil aparece como atendido, sem lista de espera.
2. Confirme o seu plano em https://claude.com/product/claude-duet. Resultado esperado: Pro, Max, Ultra ou Team dá acesso; não existe plano gratuito, e no Enterprise o acesso é beta privado, pedido pela equipe de conta ou em https://claude.com/contact-sales.
3. Se você usa Mac, confira se ele é Apple silicon com macOS 26.5 ou mais novo, conforme https://support.claude.com/en/articles/18942477-install-and-use-claude-duet-for-mac. Resultado esperado: se atender, você instala o app; se não atender, você usa a versão web.
4. Escolha e conecte as ferramentas em https://claude.com/marketplace/connectors-plugins, começando por e-mail e calendário. Resultado esperado: o agente passa a ter o que consultar, e o Morning Brief tem matéria-prima para montar o resumo.
5. Decida o nível de acesso no Mac: Leitura das pastas que você escolher ou operação dos aplicativos com a tela visível. Resultado esperado: o controle do computador, que está em beta e vem desligado, só liga se você ativar e, em Team ou Enterprise, se o proprietário da organização liberar.
6. Abra Configurações > Uso e leia o limite semanal antes de pedir qualquer tarefa pesada. Resultado esperado: você sabe quanto da sua cota já foi consumida, já que o Duet gasta a mesma cota da conta normal do Claude.
7. Defina as exceções que você quer fixar: Um canal do Slack escolhido para postar status sem perguntar, conforme https://slack.com. Resultado esperado: a permissão vale para aquele canal e não para qualquer publicação sua.
8. Escolha duas frentes que você acompanha mal por falta de gente, comece pelo trabalho chato e repetitivo e revise o que o agente traz. Resultado esperado: ele traz a recomendação pronta, você bate o martelo e acompanha tudo pela aba Tasks.
9. Se for testar pagamento com o Link, da Stripe, já disponível no Brasil, espere a aprovação de cada compra. Resultado esperado: nenhuma transação sai sem o seu ok, e o Shop Pay fica de fora por estar restrito aos Estados Unidos.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Glossário

- Agente proativo: Sistema que começa a trabalhar sem esperar a sua ordem, consultando o que está conectado e trazendo o resultado para a sua revisão.
- Conector: Integração oficial entre o agente e um serviço, como e-mail, calendário ou planilha, que permite ao Duet usar aquele serviço pelo caminho previsto.
- Navegador remoto: O navegador próprio do agente, rodando na nuvem, que ele usa para abrir sites como um usuário faria quando não existe conector disponível.
- Morning Brief: O resumo matinal montado com as ferramentas conectadas, com o que rolou de madrugada, prioridades, chamadas e o que precisa da sua leitura.
- Aba Tasks: A lista de tarefas do agente, compartilhada entre vocês dois, onde fica o que está rodando e o que já terminou.
- Classificador: Sistema separado que revisa as mensagens redigidas pelo agente antes do envio.
- Modo automático do Claude Code: Checagem que avalia se as ações importantes correspondem à intenção do usuário, usada como base da segunda verificação de segurança.
- Apple silicon: Linha de processadores da Apple baseada em arquitetura ARM, exigida pelo aplicativo do Claude Duet no Mac, junto com macOS 26.5 ou mais novo.
- Cota: O limite de uso da sua conta do Claude, compartilhado com o Duet; o trabalho proativo conta no limite semanal, não no limite de cinco horas.
- Saída de rede desligada: Configuração de organização em que o tráfego de rede é bloqueado por padrão; nesse caso, o Duet não foi ativado automaticamente no Team.
- Dispositivos confiáveis obrigatórios: Exigência de que o acesso saia apenas de aparelhos reconhecidos pela organização; também impede a ativação automática no Team.
- Permissão permanente: Autorização fixada por você para uma ação específica, como postar status num canal do Slack escolhido, sem precisar pedir de novo.

## Para onde ir depois

- Usar o Claude Duet pela web: Https://claude.ai/duet
- Ver a página do produto e os requisitos: Https://claude.com/product/claude-duet
- Ler o guia oficial para começar: Https://support.claude.com/en/articles/17631495-get-started-with-claude-duet
- Conferir os requisitos do aplicativo para Mac: https://support.claude.com/en/articles/18942477-install-and-use-claude-duet-for-mac
- Escolher conectores no marketplace: Https://claude.com/marketplace/connectors-plugins
- Ler o artigo do anúncio da saída da lista de espera: https://claude.com/resources/articles/claude-duet-waitlist-lifted
- Entender a camada de segurança e privacidade: https://claude.com/resources/articles/claude-duet-safety-privacy-and-security
- Conferir as condições do crédito promocional: https://support.claude.com/en/articles/18518702-claude-duet-promotional-credit
- Ver as condições da integração com 1Password: https://support.claude.com/en/articles/15936181-get-started-with-1password-for-claude
- Conhecer o Claude Code que o Duet pode acionar: https://claude.com/product/claude-code
- Pedir acesso Enterprise pelo formulário de vendas: https://claude.com/contact-sales

Fonte: <https://www.anthropic.com/claude>

## Além do vídeo

- O Duet pede permissão antes de aprender a imitar o seu jeito de escrever.
- O Morning Brief também resume as últimas conversas da equipe.
- O agente pega faturas de lugares diferentes e já as organiza por ordem de prioridade.
- Você pode apagar o histórico das conversas com o agente, além de zerar a memória dele.
- O Duet não mora dentro do seu e-mail: Ele consegue trabalhar com tudo isso ao mesmo tempo.
