# Opus 5.6 no Duet: você troca e vê se vale o consumo

_2026-12-29 · reportagem_

Esta apostila ensina a escolher modelo e esforço no Claude Duet e a decidir com números da sua própria conta, em vez de adivinhar qual modelo usar. Você entende o que o agente proativo faz nos aplicativos conectados, como funciona o controle local opcional no Mac, onde a sua cota quebra e o que o anúncio de 21 de dezembro de 2026 afirma sobre o Opus 5.6 e o Sonnet 5.6. Depois da leitura, você sabe liberar o acesso com critério, ajustar o teto de créditos, rodar a mesma tarefa em duas execuções separadas, registrar os indicadores agregados antes e depois e julgar a entrega por correção, retrabalho e formato. O texto deixa o recorte de cada regra: o que depende do plano, o que depende da organização e o que continua nos padrões do Duet.

## Como usar esta lista

O Claude Duet é o agente proativo que trabalha nos seus aplicativos conectados. Ele está disponível no celular e na web, e o aplicativo para Mac traz o controle local opcional, ainda em beta. Em 21 de dezembro de 2026 a Anthropic anunciou que o Opus 5.6 e o Sonnet 5.6 estavam sendo implantados no Duet, e não que todos os assinantes já tivessem os dois modelos na conta.

O que une os itens desta lista é o tipo de decisão que cada um trata: uma alavanca que você mexe (modelo, effort, créditos, permissões) ou um limite que mexe em você (janela de cinco horas, teto semanal, padrões do Duet). Nada aqui exige instalar ferramenta nova nem escrever código. É configuração de conta e medição.

Serve para quem tem plano pago do Claude e acesso ao Duet nas regiões suportadas: Pro, Max e Ultra decidem sozinhos; em Team e Enterprise boa parte das liberações passa pelo Owner da organização. Quem usa Enterprise por assento ou por consumo tem regras de cobrança próprias, e elas aparecem nos itens.

Leia cada seção na ordem em que você agiria: primeiro o que o agente pode fazer na sua máquina, depois como escolher modelo e esforço, em seguida onde a cota quebra e, no fim, o teste que transforma tudo isso em decisão. A regra que atravessa todos os itens é a mesma: compare em tarefas equivalentes, sem efeitos reais, e trate o número agregado da conta como indício, nunca como preço por tarefa.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Por onde começar

1. Abra as Configurações do Duet e leia a lista de modelos que de fato aparece na sua conta, porque a implantação do Opus 5.6 e do Sonnet 5.6 é gradual e a lista muda conforme o plano. Resultado esperado: você sabe quais modelos pode selecionar hoje, sem assumir versão que ainda não chegou.
2. Confira se o seu plano permite escolher modelo e esforço: Pro, Max e Ultra permitem em Settings; Team e Enterprise dependem da configuração da organização. Resultado esperado: você sabe se a decisão é sua ou se precisa falar com o Owner.
3. Pergunte quem libera o computer use na sua organização antes de tentar ligar qualquer controle no Mac. Resultado esperado: em Team e Enterprise você tem a liberação ativa e não perde tempo procurando um botão que ainda não apareceu.
4. Escolha um trabalho real que volta toda semana, de preferência sem efeitos externos, para usar como base da comparação. Resultado esperado: você tem um enunciado fixo, que pode ser repetido igual em duas execuções.
5. Defina o teto de gastos em créditos antes de rodar, em vez de ajustar depois que a barra estourou. Resultado esperado: o teste acontece dentro da franquia ou do limite autorizado.
6. Registre o indicador agregado da conta imediatamente antes e imediatamente depois de cada execução. Resultado esperado: um par de leituras por execução, pronto para ser comparado com a qualidade entregue.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Controle do Mac: acesso opcional e permissões

O aplicativo para Mac leva o Duet para dentro da sua máquina, e é isso que faz o agente mexer nos aplicativos conectados em vez de só responder no chat. O controle local está em beta e vem desligado por padrão, o que é uma decisão de segurança: ninguém ativa isso por você, e nada começa a rodar sozinho na sua tela.

O requisito é hardware e sistema: Apple silicon com macOS 26.5 ou superior. Nos planos Team e Enterprise, um Owner precisa ativar o computer use na organização antes de qualquer pessoa do time conseguir ligar o controle no próprio Mac. Na prática, o pedido de liberação vem antes do clique.

No Mac, o controle é ligado nas Configurações, na área This Mac, e depois você autoriza Accessibility e Screen Recording nas Configurações do Sistema do macOS. Essas duas autorizações são o motivo de o controle funcionar mesmo quando o Duet não está em primeiro plano: Accessibility dá o comando de interface, e a gravação de tela dá ao modelo o que ver. É um caminho de permissão de sistema, não de conversa.

A arquitetura de permissão é por aplicativo, não por ação. Você libera o app e o agente trabalha nele sem supervisão contínua, sem confirmar cada clique. No controle pleno o Claude vê a tela inteira e pode alterar ou excluir arquivos pelos aplicativos liberados, e as capturas de tela ficam registradas na conversa. Quem espera confirmação passo a passo está imaginando outro desenho de produto.

O acesso a pastas selecionadas é recurso separado, de leitura, e não concede edição por si: pasta lida não é pasta escrita. Os arquivos usados são processados nos servidores da Anthropic, e o conteúdo que o agente encontra permanece na conversa mesmo depois de você revogar a pasta, então a revogação corta o acesso futuro, não o histórico.

Do celular o acesso é remoto, e por isso tem condições próprias: para usar os aplicativos do Mac a partir do celular, o Mac precisa estar acordado, com o Duet aberto e desbloqueado, e a autenticação periódica volta de tempos em tempos.planejar sem isso significa descobrir o bloqueio no meio da tarefa.

- Pré-requisito de máquina: Apple silicon com macOS 26.5 ou superior; fora disso, o controle local do Mac não aparece para ligar.
- Pré-requisito de conta: Em Team e Enterprise, um Owner ativa o computer use na organização.
- Ativação no Mac: Abra Settings, entre na área This Mac e ative o controle.
- Autorizações no macOS: Conceda Accessibility e Screen Recording em Configurações do Sistema.
- Uso pelo celular: Mantenha o Mac acordado, com o Duet aberto e desbloqueado, e espere o pedido de autenticação periódica.

Fonte: <https://support.claude.com/en/articles/18942477-install-and-use-claude-duet-for-mac>

## Modelo e esforço: duas alavancas

São duas escolhas independentes que aparecem juntas. O modelo decide quem escreve: qual família de modelo produz a entrega. O esforço orienta a quantidade de trabalho que a tarefa recebe, ou seja, o quanto o modelo vai explorar, verificar e refinar antes de responder. Confundir as duas coisas leva ao erro clássico de mudar o esforço achando que mudou de modelo.

Effort não é um orçamento de raciocínio idêntico entre modelos nem um teto fixo de tokens: é uma orientação. Por isso, dois modelos com o mesmo rótulo de esforço podem trabalhar de maneiras diferentes, e é exatamente aí que mora a armadilha do teste que vamos montar adiante.

O caminho é nas Configurações do Duet: Abra Settings e escolha o modelo e o nível de effort disponíveis para a sua conta. A documentação confirma a existência de Settings no Duet sem detalhar nomes internos de seletores, então o critério é registrar os rótulos que de fato aparecem na sua tela, não os que você espera ver.

Uma estratégia que faz sentido no dia a dia é deixar um modelo mais leve no comum e subir modelo e esforço só no trabalho que pede fôlego. Essa escolha vale para o chat e para as tarefas que você mesmo inicia; o resto continua com os padrões do Duet, independentemente do que você deixou marcado.

Um detalhe que derruba muita gente: O seletor ao lado do botão de envio do chat Claude não é o seletor do Duet. Trocar ali não muda o que o agente usa nas tarefas do Duet, e o teste sai falso sem nenhum aviso na tela.

- Onde escolher: Settings, o menu de configurações do Duet, com o modelo e o nível de effort oferecidos para o seu plano.
- O que a escolha alcança: O chat e as tarefas que você inicia.
- O que a escolha não alcança: Briefs, check-ins e tarefas agendadas, que adotam os padrões do Duet.
- O que anotar: Os rótulos de modelo e effort realmente exibidos na sua conta, porque a lista muda conforme o plano.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## A escolha não vale para tudo

A liberdade tem recorte, e conhecer o recorte é o que evita decidir com base em um caso que nunca esteve sob o seu controle. Pro, Max e Ultra permitem escolher modelo e esforço nas Configurações do Duet. Em Team e Enterprise, a disponibilidade da escolha depende da configuração da organização, então dois colegas de planos diferentes podem ver listas diferentes.

Ficam fora da sua seleção os briefs, os check-ins e as tarefas agendadas: eles seguem os padrões do Duet. Isso muda a leitura de qualquer comparação. Se você mediu o efeito de trocar de modelo observando um check-in, não mediu nada, porque aquela atividade nunca usou a sua escolha.

A própria lista de modelos muda conforme o plano. O Fable aparece em Max, em Ultra e na maioria dos assentos Team Premium, não em todos, e a lista do Duet não é necessariamente igual à da interface principal do Claude. Antes de afirmar qual modelo um colega tem, olhe a conta dele.

Consequência prática: Teste só o que você controla. Compare no chat e nas tarefas que você inicia, e escreva nos seus registros, junto do resultado, quais atividades continuam no padrão. Essa anotação é o que impede a conclusão de virar generalidade.

- Vale para: O chat do Duet e as tarefas iniciadas por você.
- Não vale para: Briefs, check-ins e tarefas agendadas, que usam os padrões do Duet.
- Depende da organização: A disponibilidade da escolha em Team e Enterprise.
- Muda por plano: A lista de modelos visível na conta.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## O Brasil está liberado

![O Brasil está entre os 153 países da lista oficial de acesso ao Duet, em 27/12/2026.](figuras/06-o-brasil-esta-liberado.png)

_O Brasil está entre os 153 países da lista oficial de acesso ao Duet, em 27/12/2026._

A lista oficial de países com acesso ao Duet inclui o Brasil entre 153 países, conferida em 27 de dezembro de 2026. O número diz o tamanho da cobertura no dia da consulta e nada além disso: países entram e saem conforme a política de disponibilidade, então a lista da sua conta é a referência viva.

A elegibilidade depende do país de cobrança do plano pago, não de onde você está fisicamente. Viajar, trabalhar de remoto em outro país ou trocar de rede não muda a regra: o que conta é a cobrança do plano. Isso explica por que duas pessoas na mesma sala podem ter resultados diferentes ao abrir o produto.

Pro, Max, Ultra e Team saíram da fila de espera nas regiões suportadas. No Team, porém, a saída da fila não basta: é preciso ativar o produto na organização, o que volta a depender do Owner. Quem usa Enterprise pode solicitar o acesso ao beta privado, sem garantia de liberação.

Para o leitor brasileiro, o efeito é direto: a escolha de modelo e esforço descrita nas outras seções está ao alcance de quem tem plano pago com cobrança no Brasil, e o trabalho passa a ser configurar, medir e decidir, não esperar acesso.

- Cobertura consultada: 153 países com acesso, incluindo o Brasil, na lista oficial conferida em 27 de dezembro de 2026.
- Critério de elegibilidade: País de cobrança do plano pago, não a localização física do usuário.
- Fora da fila: Pro, Max, Ultra e Team nas regiões suportadas, com ativação na organização no caso do Team.
- Sob solicitação: Enterprise pode pedir o beta privado, sem acesso garantido.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Opus 5.6: ganhos descritos pela Anthropic

O anúncio publicado em 21 de dezembro descreve, segundo avaliações da própria Anthropic, ganhos do Claude Opus 5.6 em código complexo, análise, visão espacial e artefatos interativos. O Claude Sonnet 5.6 é apresentado com melhora em tarefas recorrentes, relatórios, revisões e correção de bugs. São descrições da empresa sobre os seus modelos, o que importa para saber de onde veio o número quando você citar o lançamento.

Não é desempenho universal, e o Sonnet não cuida só de rotina. A divisão correta não é Opus para o difícil e Sonnet para o simples: o Sonnet 5.6 também executa código e tarefas complexas. Rotinas e trabalhos pesados são recomendações da Anthropic, não uma fronteira de capacidades exclusivas de cada família.

Os resultados variam por tarefa e por configuração, e o anúncio completo traz avaliações específicas. São números reportados pela própria Anthropic, sem medição independente e sem promessa de desempenho dentro do Duet, onde o modelo roda com os recursos e os limites do produto.

Na data do anúncio, os dois modelos estavam em implantação no Duet: o Opus 5.6 aparece na sua conta quando liberar. Confira a lista disponível antes de afirmar qual versão você está usando ou de gravar um comparativo com nome de modelo.

A página oficial confirma o preço por token inalterado em relação às versões 5.5 de cada família. Isso não significa consumo igual no Duet, porque a cota depende de outros fatores além do preço unitário, como veremos na próxima seção. Reserve o Opus para as tarefas em que ele mostrar vantagem no seu teste, e não por hábito.

- Claude Opus 5.6: Ganhos descritos em código complexo, análise, visão espacial e artefatos interativos, segundo avaliações da Anthropic.
- Claude Sonnet 5.6: Melhora descrita em tarefas recorrentes, relatórios, revisões e correção de bugs, também segundo avaliações da Anthropic.
- Disponibilidade no Duet: Os dois modelos estavam em implantação na data do anúncio, sem liberação simultânea para todos.
- Preço por token: Inalterado em relação às versões 5.5 de cada família, o que não implica consumo igual no Duet.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Modelo mais barato não sai mais barato

Com a liberdade de escolher vem a conta de verdade: modelo mais barato por token não significa tarefa mais barata. O preço por token é o valor unitário; o que consome a sua cota é o trabalho total da tarefa, e esse trabalho não é fixo.

Quatro fatores mudam o consumo da cota: O comprimento e a complexidade do que você pede, os recursos usados durante a tarefa, o modelo escolhido e o nível de effort. Cada um deles pode aumentar ou diminuir o total, e eles se somam. Uma tarefa curta em modelo caro pode gastar menos que uma tarefa longa em modelo barato com effort alto.

Por isso a escolha pode reduzir ou aumentar o uso, sem garantia de economia por tarefa. Quem troca para o modelo mais leve esperando gastar menos está apostando, não contabilizando. A economia aparece quando o modelo mais leve entrega o mesmo trabalho com menos recursos e menos volta, e isso você só sabe medindo na sua conta.

Há uma camada de dinheiro direto quando o plano estoura. Créditos de uso habilitados, acionados pelos limites, são cobrados pelas tarifas padrão da API, à parte da assinatura.

O que você observa no painel da conta é um indício: não é preço por token e não é resultado de teste controlado. Tratar a barra de uso como fatura é o erro que transforma uma boa medição em uma conclusão errada com aparência de rigor.

- Comprimento e complexidade do pedido: Quanto maior e mais denso o trabalho, maior o consumo.
- Recursos usados: Cada recurso acionado durante a tarefa entra na conta.
- Modelo: A família escolhida muda o custo unitário e o comportamento da tarefa.
- Effort: Orienta a quantidade de trabalho que a tarefa recebe.
- Créditos habilitados: Cobrados às tarifas padrão da API, separadamente da assinatura, quando os limites são atingidos.

Fonte: <https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits>

## A janela de cinco horas

A janela de cinco horas começa na primeira mensagem e reinicia cinco horas depois. Ela aparece na seção Current session, dentro de Settings, na área Usage da sua conta Claude, junto do tempo que falta para o reinício. É o relógio que manda no uso pesado do dia.

A exceção é o Ultra verificado: Ele não tem o limite de cinco horas, mas tem limite semanal. Trocar de plano não significa desaparecer com limites; significa trocar de gargalo, e o semanal continua contando.

A superfície não muda a conta: Claude, Code, Desktop e Duet consomem o mesmo teto. Fazer o trabalho no chat, no terminal ou no agente não cria uma cota paralela. Somar essas três frentes num mesmo período é a maneira mais rápida de estourar sem entender por quê.

Os limites semanais reiniciam num horário fixo da conta, e alguns planos têm limite semanal próprio do Fable. Certos planos Team têm tetos coletivos por dia e por semana: dá para atingir o teto coletivo mesmo com cota individual sobrando, e o uso seguinte depende de créditos habilitados.

O uso proativo do Duet tem endereçamento próprio: brief e check-in contam no limite semanal, não no de cinco horas. Isso tem consequência direta no teste: uma atividade agendada rodando no meio das suas execuções consome outro relógio e polui a leitura do painel agregado.

- Janela de cinco horas: Começa na primeira mensagem e reinicia cinco horas depois, visível em Current session.
- Current session: Fica em Settings, na área Usage da conta Claude, e mostra quanto foi usado e o tempo até o reinício, quando a janela se aplica.
- Ultra verificado: Sem o limite de cinco horas, com limite semanal.
- Superfícies: Claude, Code, Desktop e Duet consomem o mesmo teto.
- Proativo do Duet: Brief e check-in contam no semanal, não na janela de cinco horas.
- Team com tetos coletivos: O dia e a semana da organização podem travar mesmo com cota individual disponível.

Fonte: <https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits>

## Créditos não salvam tudo

Quando o limite bate, cada caso tem um jeito, e não existe uma chave que libera tudo. Briefs e check-ins normalmente pausam até o reset. No Team há uma saída específica: o administrador pode autorizar créditos exatamente para essas atividades, sem abrir o restante.

As demais tarefas, incluindo as rotinas, só continuam depois de atingir o limite se os créditos de uso estiverem habilitados e houver saldo ou limite autorizado. Falta qualquer uma das duas condições, a tarefa para. Habilitar crédito não garante continuidade, e ter saldo não garante autorização.

Um ponto que costuma passar despercebido no teste: não pressuponha que uma rotina use o mesmo modelo que você escolheu. Rotina segue os padrões do Duet, então comparar uma rotina com uma tarefa iniciada por você é comparar coisas diferentes, com configurações diferentes, em relógios de limite diferentes.

O desenho aqui é de freio e não de interruptor. A autorização de crédito existe para dar continuidade controlada a tipos específicos de trabalho, e é por isso que o plano de teste recomendado nesta apostila roda dentro da franquia ou do teto autorizado, sem depender de crédito para acontecer.

- Briefs e check-ins: Normalmente pausam até o reset; no Team, o administrador pode autorizar créditos para essas atividades.
- Demais tarefas e rotinas: Continuam após o limite somente com créditos habilitados e saldo ou limite autorizado.
- Modelo da rotina: Segue os padrões do Duet, não a seleção feita para o seu teste.
- Autorização de crédito: Libera um tipo de uso, não todos.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Da fila de espera à escolha do modelo

A linha do tempo explica o tamanho da mudança e por que tanta gente está descrevendo a mesma notícia de formas diferentes. O Duet abriu como research preview em outubro. A atualização de 10 de dezembro declarou a saída da preview e o fim da fila de espera para Pro, Max, Ultra e Team nos países suportados. O anúncio de 21 de dezembro é outro fato: confirma implantação gradual do Opus 5.6 e do Sonnet 5.6 no Duet, e não atualização automática em todas as contas.

Existe um detalhe que derruba quem cita versão em texto antigo. No registro de 10 de dezembro, o Duet era concebido em torno do Opus 5.5. A página atual do produto diz apenas Claude Opus como padrão, sem cravar versão. Quem grava hoje afirmando que o Duet roda em tal versão fixa está repetindo um texto de dezembro com uma certeza que a página não sustenta.

Para citar o lançamento com precisão, guarde a data do artigo primário: a página do anúncio em anthropic.com traz a linha Published Dec 21, 2026, ou seja, 21 de dezembro de 2026, e confirma a implantação no Duet. A página geral de notícias tem um cabeçalho de Latest news que mostra a data do dia em que você consulta; na consulta de 27 de dezembro ele aparece com essa data, enquanto a entrada na lista continua em 21 de dezembro. A data variável do cabeçalho não é uma segunda data do anúncio.

O procedimento que evita o erro: Registre a data do artigo primário e anote em separado a data em que você abriu a página. Errar a data do lançamento faz o texto parecer desatualizado e contamina tudo o que vem depois dele.

- Outubro de 2026: O Duet abre como research preview.
- 10 de dezembro de 2026: atualização declara a saída da preview e o fim da fila de espera para Pro, Max, Ultra e Team nos países suportados.
- 10 de dezembro de 2026: o texto histórico descreve o Duet concebido em torno do Opus 5.5; a página atual diz apenas Claude Opus como padrão, sem fixar versão.
- 21 de dezembro de 2026: anúncio do Opus 5.6 e do Sonnet 5.6, com implantação gradual no Duet.
- 27 de dezembro de 2026: data da consulta da lista oficial de países e do cabeçalho de notícias, registrada à parte da data do anúncio.

Fonte: <https://claude.com/resources/articles/claude-duet>

## Uso conta pela metade até 3 de janeiro

A janela da oferta vai de 21 de dezembro de 2026, às 16h, até 3 de janeiro de 2027, às 21h de Brasília. Dentro dela, o uso conta metade da cota depois do início, e isso não apaga o consumo que você já teve antes: a contagem anterior permanece, o que muda é o peso do uso novo. É uma janela generosa para rodar o teste desta apostila, desde que você saiba se é elegível.

A condição de elegibilidade é diferente da condição do reset de fim de ano. Aqui, a conta pessoal Pro, Max ou Ultra precisa ter sido criada antes de 21 de dezembro, às 15h de Brasília. No Team e no Enterprise por assento, valem a organização e o assento criados antes desse horário, mesmo que a assinatura entre durante a oferta. Criar conta nova em 22 de dezembro não entra.

Ficam fora da oferta a API, os créditos e os serviços via AWS, Google e Microsoft. Ficam fora também o Free, o Enterprise por consumo, o HIPAA-enabled e o Enterprise de governo, escolas e universidades públicas. No Fable, valem as condições específicas dele. E a Anthropic pode alterar ou encerrar a oferta antes do prazo, então prazo e elegibilidade se confirmam na hora de usar, não de lembrar.

A outra oferta de fim de ano era diferente e já venceu: o reset extra precisava ser utilizado até 24 de dezembro de 2026, às 23h59 PT, o que corresponde a 25 de dezembro, 4h59 de Brasília, com a condição de plano iniciado ou assento adicionado antes de 21 de dezembro, às 15h de Brasília. Ele limpava o consumo de cinco horas e o semanal, inclusive do Fable, sem mexer no calendário regular de reinício. Não misture as duas regras: prazo, horário e elegibilidade são próprios de cada benefício.

O que isso muda na sua leitura de painel: Se o teste acontecer durante uma oferta ou envolver um reset, o indicador agregado deixa de ser comparável. Registre a oferta ativa no período junto dos números, ou marque a medição como não comparável.

- Janela da oferta: 21/12/2026, 16h, até 3/1/2027, 21h, horário de Brasília.
- Efeito: O uso conta metade da cota após o início da oferta, sem apagar o consumo anterior.
- Elegibilidade individual: Conta pessoal Pro, Max ou Ultra criada antes de 21/12/2026, às 15h de Brasília.
- Elegibilidade de organização: Team ou Enterprise por assento com organização e assento criados antes desse horário, mesmo com entrada durante a oferta.
- Fora da oferta: API, créditos e serviços via AWS, Google e Microsoft; Free; Enterprise por consumo; HIPAA-enabled; Enterprise de governo, escolas e universidades públicas.
- Fable: Seguem as condições específicas do Fable.
- Risco de prazo: A oferta pode ser alterada ou encerrada antes do fim da janela.
- Reset extra, já vencido: Uso até 24/12/2026, 23h59 PT, isto é, 25/12, 4h59 de Brasília, para plano ou assento anteriores a 21/12, 15h de Brasília.

Fonte: <https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion>

## A mesma tarefa, duas execuções

O teste que decide tudo isso é simples de enunciar e fácil de fazer errado: a mesma tarefa, duas execuções, nunca tarefas diferentes. Escolha um trabalho real do seu dia, fixe o enunciado e rode duas vezes em execuções separadas, uma no modelo mais simples disponível e outra no Opus, com esforço de mesmo rótulo nas duas quando ambos os modelos oferecerem a opção. O objetivo é um só: ver se a melhora no entregue paga o consumo a mais.

A escolha confirmada é o modelo, e não o rótulo que você marcou: anote qual modelo de fato apareceu na tela. Registre também o effort exibido. Essa comparação é um procedimento manual, nosso: não existe na documentação um método oficial para travar orçamento idêntico de raciocínio entre modelos, então o resultado é orientação, não prova causal.

Depois das duas entregas, a parte de qualidade é a que ninguém automatiza por você. Três critérios: a correção do que foi entregue, quanto retrabalho a peça ainda pede e se o formato sai pronto para uso ou ainda precisa de ajuste seu. Um texto mais bonito não ganha de um texto que você não precisa reescrever. O critério final é ver se a variação nos limites agregados parece justificar a diferença de qualidade no seu teste, lembrando que pode haver melhora de qualidade sem aumento de consumo e que o painel agregado não isola o efeito do modelo.

1. Escolha um trabalho real e recorrente no seu dia, sem efeitos externos, e escreva o enunciado uma única vez. Resultado esperado: você tem um texto fixo para colar nas duas execuções.
2. Selecione o modelo mais simples disponível na sua conta, verifique o modelo e o effort efetivamente exibidos e rode a tarefa. Resultado esperado: uma entrega com a configuração da execução registrada.
3. Repita o mesmo enunciado no Opus, em execução separada, escolhendo esforço de mesmo rótulo quando os dois modelos oferecerem a opção. Resultado esperado: uma segunda entrega do mesmo trabalho, com configuração própria anotada.
4. Avalie as duas entregas por correção, retrabalho necessário e formato pronto para uso. Resultado esperado: um julgamento escrito sobre qual entrega exigiu menos trabalho seu.
5. Compare a diferença de qualidade com a variação dos indicadores agregados registrada nas duas execuções. Resultado esperado: um indício consistente de se a melhora justifica o consumo a mais, sem transformar barra em preço por tarefa.

Fonte: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>

## Registre o uso antes e depois

A medição é manual e dá um indício, não uma fatura. O painel confirmado é Settings, na área Usage da conta Claude, em claude.ai, onde a seção Current session mostra quanto foi usado e o tempo até o reinício da janela de cinco horas, quando ela se aplica. Aparecem ali também os limites semanais e o horário de reset.

Essa barra não é exclusiva do Duet nem telemetria de custo de uma tarefa: é um indicador agregado da conta, que mistura o que rodou em Claude, Code, Desktop e Duet no mesmo período. Por isso a medição só vale em condições comparáveis e com o entorno controlado. As medidas agregadas mudam conforme os recursos e as configurações que você usa.

Compare os indicadores no horário imediatamente antes e no imediatamente depois do teste, e anote junto as atividades concorrentes e o estado dos créditos. O painel serve para o indício, não para o preço exato de um único trabalho, e os créditos são contabilizados à parte.

1. Abra Settings, entre na área Usage da conta Claude em claude.ai e localize a seção Current session. Resultado esperado: leitura de uso da janela de cinco horas, quando aplicável, com o tempo até o reinício.
2. Registre os números imediatamente antes de iniciar a execução. Resultado esperado: um valor de partida para a janela de cinco horas e para o semanal.
3. Registre os mesmos indicadores imediatamente depois da execução. Resultado esperado: um par de leituras por execução, na mesma janela e sem uso concorrente no meio.
4. Anotar na mesma linha o modelo e o effort exibidos, além de promoções e resets no período. Resultado esperado: o registro explica o número em vez de só exibi-lo.
5. Marcar a execução como não comparável se houve reset, promoção ou atividade concorrente durante o teste. Resultado esperado: a sua tabela não produz conclusão a partir de dado sujo.

Fonte: <https://claude.ai/settings/usage>

## Teto de gastos antes do teste

Antes de rodar, ponha freio nos créditos. Eles precisam ser habilitados e podem ser cobrados quando os limites do plano são atingidos, então quem testa sem teto está aceitando uma conta em tarifas padrão da API que não planejou. Nos planos individuais o caminho é Settings, na área Usage, em Usage credits: você ativa só se quiser, ajusta o teto mensal em Adjust limit e confere o saldo em Buy usage credits.

A recarga automática existe apenas na web, com limiar configurável, e a conta recebe alertas ao se aproximar dos limites. Existe até a opção sem limite mensal, que não é a recomendada para um teste: o objetivo do teste é produzir indício comparável, e uma barra que cresce sem freio não produz comparação.

Em Team, um Owner ou Primary Owner usa Organization settings, na área Usage, liga o Turn on usage credits e define o limite da organização, com limites por pessoa quando disponíveis. No Enterprise por assento a administração é própria e o consumo adicional fecha na fatura mensal, o que muda a conversa de custo com o financeiro.

A recomendação é rodar o teste dentro da franquia ou do teto autorizado, sem alterar créditos automaticamente, e ter claro que as rotinas usam os padrões do Duet, não a sua seleção. Assim, qualquer número que aparecer no painel corresponde ao que você controla.

1. Plano individual Pro, Max ou Ultra: Abra Settings, depois Usage, depois Usage credits, e habilite apenas se quiser. Resultado esperado: crédito ligado por decisão sua, não por padrão esquecido.
2. Definir o teto mensal em Adjust limit. Resultado esperado: um gasto máximo conhecido antes da primeira execução.
3. Conferir o saldo em Buy usage credits. Resultado esperado: você sabe quanto tempo de crédito o teste pode consumir.
4. Revisar a recarga automática, disponível apenas na web, com limiar configurável, e manter os alertas de aproximação dos limites. Resultado esperado: recarga sem susto, com aviso antes do teto.
5. Team: Pedir ao Owner ou Primary Owner que use Organization settings, na área Usage, ligue o Turn on usage credits e defina o limite da organização e, quando disponível, por pessoa. Resultado esperado: o teste cabe no teto do time.
6. Enterprise por assento: Confirmar com a administração da conta como o consumo adicional fecha na fatura mensal. Resultado esperado: ninguém descobre o custo na fatura.

Fonte: <https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans>

## Um cenário para testar

Imagine uma esteira de conteúdo semanal: Roteiro, cortes e relatórios que se repetem, com picos de densidade quando o assunto pede mais profundidade. A hipótese de trabalho é manter o volume recorrente num modelo mais leve e subir para o Opus quando o conteúdo exige mais densidade. Não é economia comprovada: é uma hipótese que o teste das seções anteriores serve para confirmar ou derrubar.

O que a Anthropic afirma é que trabalhos maiores e mais complexos consomem mais. Nesse cenário, os relatórios curtos e as rotinas de corte são justamente o pedaço onde o modelo mais leve pode segurar a qualidade com menos consumo, enquanto o roteiro denso é onde o Opus pode mostrar vantagem que o painel agregado não explica sozinho.

Dizer que escolher um modelo específico reduz esse custo é hipótese, e ela continua hipótese até você medir. A vantagem do cenário é que ele repete toda semana, então as mesmas condições voltam: enunciado parecido, volume parecido, retrabalho observável. Repetição é o que transforma um dia atípico em indício.

O formato de registro que fecha o cenário é uma linha por execução: modelo exibido, effort exibido, leitura antes, leitura depois, correção do entregue, retrabalho estimado e sinal de invalidade se houve reset, promoção ou uso concorrente. Se a cota não permitir distinguir as condições, declare o teste inconclusivo em vez de forçar conclusão.

- Roteiro denso e artefatos interativos: Candidatos naturais ao Opus, para testar se a vantagem aparece no seu material.
- Relatórios recorrentes, revisões e correção de bugs: candidatos naturais ao Sonnet, para testar se a entrega continua pronta para uso.
- Tarefas agendadas e proativas: Fora do teste, porque seguem os padrões do Duet e contam no limite semanal.

Fonte: <https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits>

## Cuidados

A lista inteira de riscos cabe numa frase: O Duet entrega controle e não entrega isolamento. A autorização é por aplicativo, não por ação, o agente trabalha sem supervisão contínua e o que ele encontra permanece na conversa mesmo depois de você revogar o acesso a uma pasta. Antes de ligar o controle local, decida quais aplicativos você aceita deixar nas mãos dele, e teste primeiro em material fictício ou autorizado.

O segundo grupo de cuidados é de medição. Esforço nominal igual não garante o mesmo orçamento de raciocínio, então o resultado do comparativo é orientação, não prova causal. O painel de uso é agregado e não isola o efeito do modelo. Não converta barra em reais por tarefa, porque eventual consumo de créditos é medido à parte, e a Anthropic descreve fatores de consumo, não um teste que garanta economia.

- Beta e padrão desligado: O controle local no Mac está em beta e não vem ativo; nada depende de você descobrir isso depois de um incidente.
- Requisito de máquina: Apple silicon com macOS 26.5 ou superior; sem isso, o controle local não é uma opção na sua conta.
- Liberação organizacional: Em Team e Enterprise um Owner ativa o computer use antes de qualquer usuário.
- Escopo da permissão: Autorização por aplicativo admite visão de toda a tela no controle pleno e alteração ou exclusão de arquivos pelos aplicativos permitidos.
- Dados fora da máquina: Os arquivos usados são processados nos servidores da Anthropic.
- Persistência do achado: O conteúdo encontrado continua na conversa depois de revogar a pasta; revogar não apaga o histórico.
- Acesso remoto pelo celular: Exige Mac acordado, Duet aberto e desbloqueado, com autenticação periódica recorrente.
- Risco no teste: Use tarefas fictícias ou autorizadas, sem enviar nada, sem alterar registros e sem outros efeitos reais; repita em sessões comparáveis, sem outro trabalho da conta rodando junto.
- Endereçamento errado: O seletor ao lado do botão de envio do chat Claude não é o seletor do Duet.
- Alcance da escolha: Briefs, check-ins e tarefas agendadas seguem os padrões do Duet e não refletem a sua seleção de modelo.
- Fato e hipótese: Ganhos citados para o Opus 5.6 e o Sonnet 5.6 são avaliações da própria Anthropic, sem medição independente e sem promessa de desempenho no Duet.
- Preço e consumo: Preço por token inalterado frente às versões 5.5 não implica consumo igual no Duet.
- Promoção: Oferta pode ser alterada ou encerrada antes do prazo; confirme prazo, horário, elegibilidade e condições do benefício sem misturar com regras de outras ofertas.
- Revisão humana: O julgamento de correção, retrabalho e formato é seu; não automatize a parte qualitativa nem infira economia de uma barra agregada.

Fonte: <https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits>

## Glossário

- Claude Duet: Agente proativo que trabalha nos seus aplicativos conectados, disponível no celular e na web, com aplicativo para Mac e controle local opcional em beta.
- Agente proativo: Tipo de assistente que executa etapas nos aplicativos por você e inicia contatos e tarefas sem que você peça a cada passo.
- Brief: Contato proativo do Duet que resume o que está acontecendo nas suas ferramentas; segue os padrões do Duet e conta no limite semanal.
- Check-in: Contato proativo do Duet durante o dia; segue os padrões do Duet e conta no limite semanal.
- Effort: Nível que orienta a quantidade de trabalho que a tarefa recebe; não é orçamento de raciocínio idêntico entre modelos nem teto fixo.
- Computer use: Capacidade de o agente usar o computador; em Team e Enterprise precisa ser ativado por um Owner na organização.
- Controle local: Uso do Mac pelo Duet, em beta, desligado por padrão e dependente de autorização por aplicativo.
- Autorização por aplicativo: Permissão dada a um programa inteiro, e não a cada ação individual dele.
- Apple silicon: Arquitetura de processador do Mac exigida pelo controle local, junto de macOS 26.5 ou superior.
- Current session: Seção do painel Usage que mostra o uso da janela de cinco horas e o tempo até o reinício, quando a janela se aplica.
- Janela de cinco horas: Período que começa na primeira mensagem e reinicia cinco horas depois, compartilhado entre Claude, Code, Desktop e Duet.
- Créditos de uso: Camada habilitável que permite continuar após os limites do plano, cobrada às tarifas padrão da API, à parte da assinatura.
- Franquia: Consumo incluído no plano, antes de qualquer cobrança adicional.
- Enterprise por assento e por consumo: variantes de contrato com regras próprias.
- Fable: Modelo que aparece em Max, em Ultra e na maioria dos assentos Team Premium, com limites semanais e condições de oferta próprios.
- Beta privado: Acesso antecipado solicitado, sem garantia de liberação, no caso do Enterprise.
- Implantação gradual: Liberação do modelo por partes, que aparece na conta quando for ativada para ela.

Fonte: <https://support.claude.com/en/articles/8664678>

## Para onde ir depois

O que você leva dá para aplicar hoje: Pegue um trabalho que volta toda semana e compare resultados, esforço de retrabalho e indicadores agregados em tarefas equivalentes, sem efeitos reais, repetindo quando necessário. Anote o modelo e o effort que de fato apareceram e use a diferença como orientação. Se a sua cota não permitir distinguir as condições, declare o teste inconclusivo em vez de forçar uma conclusão.

O dia a dia continua no padrão do Duet, e o Opus entra onde o seu teste mostrar vantagem. Depois de rodar a primeira comparação, o caminho é ampliar o conjunto de tarefas, sempre mantendo o recorte de o que a sua escolha alcança e o que continua no padrão.

- Rode hoje a primeira comparação com a mesma tarefa em duas execuções, registrando modelo, effort e indicadores agregados antes e depois.
- Confira a lista de modelos da sua conta novamente na próxima semana, porque a implantação do Opus 5.6 e do Sonnet 5.6 é gradual.
- Alinhe com o Owner da sua organização a liberação do computer use e os limites de crédito do time, se você usa Team ou Enterprise.
- Defina o teto mensal em Adjust limit e revise a recarga automática antes de qualquer teste que possa acionar créditos.
- Monte um registro por execução com correção, retrabalho e formato, e repita o teste quando mudar o esforço, o conjunto de recursos ou o plano.
- Reler a documentação de limites e créditos antes de concluir qualquer comparação, para não tratar indicador agregado como preço por tarefa.
- Ao citar o lançamento, registre a data do anúncio em 21 de dezembro de 2026 e, em separado, a data em que você abriu a página.

Fonte: <https://claude.com/product/claude-duet>

## Além do vídeo

- A lista de notícias da Anthropic traz o anúncio do Claude Opus 5.6 e do Claude Sonnet 5.6 na categoria Announcements com a data Dec 21, 2026, e o bloco Latest news da página geral exibia December 24, 2026 sobre o mesmo anúncio, divergência que a página direta do artigo resolve.
- O anúncio descreve os ganhos dos dois modelos.
- Claude Conjectures: Os pesquisadores da Anthropic produziram dezenas de milhares de descobertas candidatas em biologia ao buscar padrões em dados científicos públicos, com catálogo aberto desde 17 de dezembro de 2026.
- A Anthropic ofereceu até US$ 100 milhões em grants para que cientistas persigam as ideias mais promissoras do catálogo do Claude Conjectures.
- No fechamento do IPO, em 20 de novembro de 2026, a Anthropic, PBC vendeu 1.127.000.000 ações de Class A common stock a US$ 83,00 por ação, incluindo o exercício integral da opção dos underwriters de comprar mais 147.000.000 ações.
- A IPO foi precificada em 18 de novembro de 2026, o roadshow começou em 10 de novembro de 2026 e o Form S-1 foi protocolado na SEC em 26 de outubro de 2026.
- Acordo com a GSA anunciado em 27 de outubro de 2026 dá 40% de desconto em Claude Enterprise, Claude for Government e Claude API para parceiros de governo.
- Mais de 70 plataformas de agentes, incluindo ChatGPT, Cursor, GitHub Copilot e VS Code, integraram o padrão Agent Skills desde a publicação em dezembro de 2025, e o padrão foi doado ao Agentic AI Foundation.
- O piloto de limite de velocidade em autoaperfeiçoamento de IA relata o que a Anthropic aprendeu ao manter um novo modelo de fronteira fora de pesquisas de capacidades por 14 dias, avaliação feita pela própria empresa.
- A Anthropic dá acesso semelhante ao de funcionário a uma equipe da METR para avaliar a segurança dos seus sistemas e está em conversas iniciais com outras organizações, incluindo a Hugging Face.
- Em 21 de dezembro de 2026 a Anthropic publicou dois relatórios técnicos sobre o próprio processo de alinhamento, um sobre métodos de treinamento e outro sobre avaliações, além de atualizar a constituição do Claude.
