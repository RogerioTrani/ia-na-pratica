# O Duet trabalha de madrugada e gasta seu limite semanal

_2026-12-12 · noticia_

Esta apostila explica o Claude Duet, o agente de IA da Anthropic que saiu da fase experimental e passou a ser oferecido em 153 países, incluindo o Brasil, sem lista de espera para assinantes elegíveis. Você vai entender a diferença entre um agente e um chat comum, quem tem acesso e como o trabalho em segundo plano consome o limite semanal da assinatura. Também vai aprender a configurar permissões com cuidado, reconhecer o risco de injeção de prompt e saber o que continua guardado depois de desconectar um aplicativo. Ao final, você terá um roteiro de primeiros passos para começar com segurança.

## O fato

A Anthropic anunciou, nesta quinta-feira (10), a saída do Claude Duet da fase experimental. O agente passou a ser oferecido em 153 países, incluindo o Brasil, aos assinantes dos planos Pro, Max, Ultra e Team, sem lista de espera e respeitando as condições de cada modalidade.

O plano gratuito continua sem acesso ao agente. Nas organizações que usam o Claude Team, a ativação está programada para 17 de dezembro de 2026, e os responsáveis pela administração das contas podem antecipar essa liberação ou manter a ferramenta desativada.

Fonte: <https://claude.ai/duet>

## Por que isso importa

![Um chat responde e para; um agente percebe o pendente e começa o trabalho sem nova ordem.](figuras/02-por-que-isso-importa.png)

_Um chat responde e para; um agente percebe o pendente e começa o trabalho sem nova ordem._

Um chat tradicional responde ao que você pede e para. Um agente é um sistema que executa tarefas sem que você conduza cada passo. Esse é o conceito central da notícia. A diferença não está só na qualidade da resposta, mas na iniciativa: o sistema percebe o que está pendente e começa o trabalho por conta própria.

Essa mudança traz benefício e custo ao mesmo tempo. Quando o programa age sozinho, quem define o que ele pode fazer passa a ser você, pelas permissões que concede. Por isso, entender o agente exige olhar para três pontos: o que ele faz, onde ele roda e quais ações pode executar em seu nome.

## O que o Claude Duet faz

O Claude Duet foi desenvolvido para ajudar profissionais a organizar atividades que envolvem diferentes aplicativos e serviços digitais. Ele pode acompanhar informações em aplicativos conectados, identificar atividades pendentes e iniciar trabalhos sem depender de uma nova solicitação. A principal mudança está na capacidade de antecipar necessidades: em vez de esperar uma ordem específica, o agente identifica o que é relevante e prepara materiais para você avaliar depois.

Entre as possibilidades citadas estão a preparação de reuniões, a elaboração de apresentações, o acompanhamento de mensagens profissionais e a organização de informações distribuídas entre plataformas. Ele trabalha com serviços de e-mail, armazenamento de arquivos, calendários, comunicação corporativa e gerenciamento de atividades. Para páginas que não têm integração específica, pode usar um navegador executado na nuvem.

Autonomia, porém, não quer dizer que o agente execute qualquer tarefa nem que dispense supervisão humana. O resultado é um material preparado para análise, e a decisão final continua sendo sua.

- Preparação de reuniões: reúne documentos relevantes, organiza-os e produz um resumo para análise.
- Acompanhamento de mensagens profissionais: observa o que chega e sinaliza atividades pendentes.
- Organização de informações: junta dados que estão espalhados em plataformas diferentes.
- Navegador na nuvem: interage com páginas que não têm integrações específicas.

## Ambiente na nuvem: o trabalho continua sem você

![O agente executa a tarefa durante a noite e, de manhã, o resumo está pronto para você revi](figuras/04-ambiente-na-nuvem-o-trabalho-continua-se.png)

_O agente executa a tarefa durante a noite e, de manhã, o resumo está pronto para você revi_

O Claude Duet tem um ambiente computacional próprio na nuvem. Isso significa que as atividades continuam sendo executadas mesmo depois que você fecha o aplicativo ou desliga o computador. Na prática, o trabalho não depende do seu equipamento estar ligado.

Exemplo: você pede a preparação de um resumo de mensagens profissionais durante a noite. O agente executa a tarefa em segundo plano e, de manhã, o resumo já está pronto para você revisar. Esse é o ganho prático do modelo, e é justamente ele que exige atenção ao limite da assinatura, tema da próxima seção.

## Quem tem acesso

A elegibilidade depende da modalidade da assinatura e do país em que o pagamento é processado. O Brasil está entre os mercados atendidos. No Claude Pro, o acesso está incluído na assinatura. No Claude Max e no Claude Ultra, o acesso também está incluído, com opções adicionais de configuração do modelo. No Claude Team, a disponibilidade depende da ativação pela organização, que pode ser feita pelo administrador. No Claude Enterprise, o acesso ocorre mediante solicitação de participação em uma versão beta privada. No Claude Free, o agente está indisponível.

A Anthropic não exige uma assinatura adicional para usar o Claude Duet nos planos elegíveis. Isso não significa, porém, que o agente tenha processamento ilimitado ou que seja independente das demais ferramentas do Claude. Os limites da assinatura continuam valendo, como explica a próxima seção.

## Como o trabalho em segundo plano consome o limite

O agente compartilha os limites de utilização da assinatura do Claude, incluindo as restrições semanais e o limite de sessão de cinco horas, quando aplicáveis. A diferença está no tipo de atividade. As tarefas proativas executadas em segundo plano são contabilizadas no limite semanal, mas não no limite de cinco horas. Assim, você pode consumir parte da sua capacidade semanal sem estar usando o aplicativo naquele momento.

Por isso, quem usa o Duet para acompanhar mensagens, preparar resumos e monitorar compromissos pode atingir o limite mais rápido do que quem usa apenas o chat tradicional. Tarefas pesadas, como apresentações extensas ou modelos financeiros, também exigem mais recursos computacionais.

Quando o limite é alcançado, os resumos matinais e as verificações periódicas são interrompidos até a renovação da capacidade disponível. Outras atividades, como rotinas programadas, dependem da habilitação de créditos adicionais de utilização para continuar funcionando. Nos planos Team, os administradores podem autorizar o consumo desses créditos pelos resumos matinais e pelas verificações periódicas. Para evitar consumo desnecessário, você pode desativar atividades proativas específicas, cancelar rotinas que deixaram de ser úteis ou interromper temporariamente o trabalho em segundo plano.

## Permissões: quando o agente pede sua autorização

O Claude Duet foi projetado para pedir autorização antes de ações com consequências relevantes, como enviar um e-mail ou fazer um pagamento. Você também pode criar regras permanentes que permitem certas atividades sem novas solicitações. Essa possibilidade reduz interrupções em tarefas repetitivas, mas exige atenção ao alcance da permissão.

Uma autorização excessivamente abrangente pode permitir alterações que você não aprovaria em uma situação específica. Algumas atividades de menor impacto, como salvar um rascunho ou adicionar um compromisso sem convidados ao calendário, podem ser feitas sem confirmação prévia. Já transferências de dinheiro entre contas e negociações de valores mobiliários continuam restritas, e a chegada ao Brasil não libera automaticamente essas funcionalidades financeiras.

## Injeção de prompt: o risco do conteúdo de terceiros

Ao consultar mensagens, documentos e páginas da internet, o agente pode encontrar conteúdos feitos para induzi-lo a executar ações diferentes das que você pediu. Essa técnica é conhecida como injeção de prompt. Ela é o principal desafio de segurança ligado ao Claude Duet, porque o risco vem de fora da conversa, em textos que o agente lê durante o trabalho.

A própria Anthropic reconhece que nenhuma defesa contra esse tipo de ameaça é perfeita. A solicitação de autorização para ações relevantes funciona como uma camada extra de proteção, mas não elimina o risco por completo. Por isso, a proteção depende também do que você conecta e do que confere antes de aprovar. As medidas práticas estão na seção de cuidados.

## O que continua guardado depois de desconectar

Desconectar um aplicativo impede novos acessos àquele serviço. Mas as informações consultadas antes podem permanecer no histórico de conversas, nas tarefas e na memória do Claude Duet. Ou seja, revogar uma conexão não equivale, necessariamente, a excluir todos os dados relacionados a ela.

Quem quer interromper de vez o uso da ferramenta deve usar também as opções de exclusão de dados disponíveis nas configurações. Esse passo é separado da desconexão e precisa ser feito de forma deliberada.

## Os números

![O Claude Duet foi oferecido em 153 países, incluindo o Brasil.](figuras/10-os-numeros.png)

_O Claude Duet foi oferecido em 153 países, incluindo o Brasil._

- 153 países: alcance da expansão anunciada, incluindo o Brasil. O número mostra a abrangência geográfica, mas não indica que todas as condições de uso valem em todos eles.
- 17 de dezembro de 2026: data programada para a ativação do agente nas contas Team. Os administradores podem antecipar a liberação ou manter a ferramenta desativada.
- Cinco horas: duração do limite de sessão. As atividades proativas em segundo plano não entram nesse limite.
- Limite semanal: teto que as atividades em segundo plano consomem, mesmo sem você abrir o aplicativo. É ele que define quando os resumos matinais param.

## O que muda para você

Exemplo: você configura o Claude Duet para acompanhar mensagens profissionais e preparar um resumo toda manhã. Esse trabalho roda em segundo plano e conta no limite semanal, mesmo quando você não abre o aplicativo. Se o teto for atingido antes do fim da semana, os resumos matinais param até a renovação. Por isso, vale acompanhar o consumo desde a primeira semana, antes de transformar a rotina em hábito.

## O que fazer hoje

1. Entre na sua conta Claude e acesse o Claude Duet pelo navegador, em claude.ai/duet, ou pelo aplicativo para Android, iOS ou macOS. Resultado esperado: o agente abre com a sua conta de assinante elegível.
2. Confirme se o seu plano é elegível: Pro, Max, Ultra ou Team. Resultado esperado: se o plano for um desses, você consegue seguir para a configuração dos serviços. No plano gratuito, o agente não está disponível.
3. Revise as conexões que já existem na conta Claude, porque o Duet pode aproveitá-las. Resultado esperado: você sabe exatamente quais serviços o agente pode acessar.
4. Conecte apenas os serviços necessários às tarefas que pretende fazer. Resultado esperado: a lista de conexões fica reduzida ao que você realmente usa.
5. Comece por tarefas de menor impacto, como resumos e organização de compromissos. Resultado esperado: você conhece a qualidade dos resultados e acompanha o consumo do limite.
6. Só depois amplie as permissões e crie regras permanentes, e apenas para tarefas repetitivas que você já conhece. Resultado esperado: as autorizações automáticas cobrem só o que você aprovaria em qualquer situação.

## O que conferir

- Permissões amplas demais permitem alterações que você não aprovaria naquele caso. Revise o alcance de cada regra permanente.
- Rascunhos e compromissos sem convidados podem ser feitos sem confirmação. Confira o que foi criado nesses casos.
- Antes de aprovar um e-mail ou uma comunicação, confira destinatários, anexos e informações.
- Ao usar dados de mensagens, documentos ou páginas, verifique a origem das informações antes de usá-las em relatórios e decisões, porque conteúdos de terceiros podem conter instruções maliciosas.
- Conecte só o necessário e revise as permissões periodicamente. Desative as rotinas que não são mais úteis.
- Desconectar um aplicativo não apaga o que já foi consultado. Para sair de vez, use as opções de exclusão de dados nas configurações.
- Transferências entre contas e negociações de valores mobiliários seguem restritas. As integrações de pagamento Link e Shop Pay permanecem restritas a assinantes elegíveis nos Estados Unidos.
- Se sua organização usa o agente com dados pessoais, as responsabilidades previstas na Lei Geral de Proteção de Dados (LGPD) também se aplicam.

## Glossário

- Agente de IA: sistema que executa tarefas sem que o usuário conduza cada passo.
- Injeção de prompt: texto escrito para desviar um sistema de IA do que o usuário pediu.
- Segundo plano: trabalho que continua sendo executado sem que o aplicativo esteja aberto.
- Ambiente na nuvem: espaço de execução mantido em servidores remotos, e não no seu computador.
- Limite semanal: capacidade de uso da assinatura que se renova a cada semana.
- Limite de sessão de cinco horas: capacidade de uso que vale por sessão de cinco horas, quando aplicável.
- Permissão permanente: regra que autoriza uma atividade sem nova confirmação.
- LGPD: Lei Geral de Proteção de Dados, lei brasileira que regula o tratamento de dados pessoais.

## Para onde ir depois

- Acompanhe o consumo do limite semanal nas primeiras semanas e desative as atividades proativas que mais pesam.
- Revise periodicamente as conexões e as permissões concedidas ao agente.
- Teste regras permanentes primeiro em tarefas repetitivas de baixo impacto, antes de ampliar o alcance.
- Se você administra uma equipe Team, confira a data de ativação de 17 de dezembro de 2026 e as configurações de administração antes de liberar o agente.

## Além do vídeo

- A expansão faz parte de uma estratégia de transformar assistentes conversacionais em ferramentas que acompanham projetos ao longo do dia, com a proposta de integrar a IA de forma mais contínua à rotina profissional.
- Organizações do Claude Team que usam configurações específicas de segurança de rede ou dispositivos confiáveis podem ficar fora da ativação automática.
