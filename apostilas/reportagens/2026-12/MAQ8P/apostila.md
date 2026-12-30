# Claude Code: 95% do trabalho do criador sai de uma tela de tarefas

_2026-12-30 · reportagem_

Esta apostila ensina como funciona o fluxo de uso pessoal do Claude Code descrito por Boris Cherny, com 95% do trabalho em Projects e 5% no Tag, pelo Slack. Você vai entender como Projects, threads, subagentes, sessões em nuvem, auto mode, verificação e rotinas agendadas se encaixam num mesmo processo de trabalho. Também vai aprender a diferenciar o relato pessoal do comportamento documentado da ferramenta, incluindo limites de cota, custos possíveis e regras de permissão. Ao final, saberá montar um primeiro teste de baixo risco, acompanhar as execuções e avaliar tempo, consumo e qualidade antes de ampliar a delegação.

## Como usar esta lista

Os itens desta lista são as partes do fluxo de trabalho com o Claude Code que Boris Cherny descreveu no próprio uso: coordenação por Projects, trabalho compartilhado pelo Tag no Slack, execução em nuvem, modos de permissão, verificação da aplicação, manutenção agendada, instruções de alto nível, documentos no repositório, revisão de código e artefatos para entender sistemas. O ponto em comum é delegar objetivos e acompanhar evidências, em vez de conduzir cada comando pela linha de comando.

O Claude Code é o programa que recebe uma tarefa, escreve código e executa testes; o resultado dessa execução depende do ambiente, das permissões e do acesso de cada sessão. Cherny começou a criar o assistente em 2024 e compara o modo de uso atual com o de um ano antes: antes, boa parte dos passos passava pela linha de comando; agora, no relato dele, a rotina principal acontece em Projects e no Slack.

As proporções de 95% em Projects e 5% no Tag são uso pessoal relatado por Cherny. Não são um levantamento de produtividade e não definem uma meta para outras pessoas ou equipes. Use a lista como um mapa das peças e escolha apenas as que combinam com o seu ambiente, os seus planos e o risco da tarefa.

## Por onde começar

O caminho mais seguro é testar uma delegação pequena antes de criar rotinas recorrentes ou ampliar permissões. O objetivo do primeiro teste não é provar que o Claude substitui a sua revisão, mas medir o fluxo completo numa tarefa cujo resultado você consegue conferir com facilidade.

1. Escolha uma tarefa de baixo risco e escopo claro; o resultado esperado é um pedido cujo escopo e critério de conclusão caibam em poucas frases.
2. Confira na sua conta a disponibilidade de Projects e das integrações necessárias, as permissões concedidas, o orçamento de uso e os limites de cota; o resultado esperado é saber onde o fluxo pode parar antes de iniciá-lo.
3. Entregue ao Project o objetivo, os repositórios necessários e os critérios de sucesso; o resultado esperado é uma tarefa delegada que aparece no painel com contexto suficiente para começar.
4. Acompanhe as threads delegadas no painel e responda aos pedidos de aprovação dentro da própria thread; o resultado esperado é que decisões pendentes sejam tratadas sem abandonar o histórico da sessão.
5. Antes de integrar, revise o código, os testes e as evidências entregues; o resultado esperado é uma decisão humana de integrar, pedir correção ou descartar, sem tratar execução encerrada como trabalho aprovado.
6. Compare antes e depois o tempo total, incluindo revisão e retrabalho, o consumo de uso e a qualidade do resultado; o resultado esperado é uma avaliação do fluxo com base na sua própria tarefa, e não na expectativa de ganho automático.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Projects

Projects são áreas de trabalho do Claude Code que coordenam conversas e sessões separadas. Estão em beta público nos planos Pro, Max, Ultra, Team e Enterprise, sujeitos a condições e administração da conta. Não devem ser confundidos com um simples quadro de tarefas nem com um projeto de conversa comum: nelas, a conversa coordenadora acompanha trabalhos que seguem em sessões próprias.

No painel, você vê quais trabalhos ainda estão em andamento e quais esperam decisão ou revisão. Cherny usa esse espaço para repassar tarefas grandes e deixar o Claude conduzir o caminho, devolvendo para a pessoa o que exige escolha, aprovação ou conferência. Por isso, a tela de tarefas funciona como ponto de supervisão, não como prova de que tudo continua andando sem limites.

Projects e subagentes consomem a cota do plano, e um projeto pode gastá-la mais rápido do que uma única sessão. Uma tarefa parada por limite de uso, erro ou decisão pendente não é tarefa concluída; antes de comemorar a quantidade de trabalhos simultâneos, confira o estado real de cada um.

- Tecnologia: Claude Code com Projects, em beta público nos planos Pro, Max, Ultra, Team e Enterprise, conforme as condições administrativas.
- Como começar: Abra um Project, conecte apenas os repositórios necessários, escreva o objetivo e os critérios de sucesso e acompanhe o estado das sessões no painel.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Tag no Slack

O Tag é outra experiência, voltada ao trabalho compartilhado no Slack. Na divisão pessoal relatada por Cherny, ele responde pelos 5% fora de Projects. Serve para pedidos que chegam em contexto de equipe, e não para reproduzir exatamente a coordenação de conversas e sessões de um Project.

O acesso do Tag não é indiscriminado. Ele usa permissões concedidas pela administração a canais e credenciais da equipe, enquanto conectores pessoais ficam sujeitos a aprovação. Isso importa porque um pedido feito em canal compartilhado pode depender tanto do contexto escrito na mensagem quanto da integração que a organização autorizou.

Escolha o Tag quando a conversa já está no Slack e envolve trabalho compartilhado; escolha Projects quando precisar acompanhar sessões separadas, revisar estados e responder aprovações dentro de uma coordenação de projeto. Também é possível pedir ao Claude ou ao Tag a criação de uma rotina agendada, desde que o pedido inclua os elementos necessários.

- Tecnologia: Claude Tag integrado ao Slack, com acesso administrado a canais, credenciais de equipe e conectores sujeitos a aprovação.
- Como começar: Confira com a administração quais canais e integrações estão autorizados e faça um pedido com objetivo, escopo e critério de entrega.

Fonte: <https://claude.com/docs/claude-tag/concepts/how-it-works>

## Threads e subagentes

![Hierarquia: a coordenadora abre threads (sessões), que usam subagentes.](figuras/05-threads-e-subagentes.png)

_Hierarquia: a coordenadora abre threads (sessões), que usam subagentes._

Dentro de Projects, thread é uma sessão inteira iniciada pela conversa coordenadora e que responde a ela. Subagente é diferente: é um ajudante usado por uma sessão para tocar uma etapa auxiliar em contexto separado. Misturar os dois conceitos faz parecer que todo ajudante é um projeto independente, quando o desenho descrito é de sessões coordenadas com subtarefas internas.

A coordenadora acompanha relatórios, junta as partes e chama a pessoa quando precisa de decisão. Enquanto isso, é possível revisar, interromper, corrigir o rumo e responder aprovações. Um pedido de aprovação pendente deve ser respondido na própria thread a que pertence, para que a decisão seja aplicada à execução certa.

O fluxo exige acesso legítimo aos repositórios e às ferramentas. Nas threads em nuvem, as regras de permissão gravadas em `.claude/settings.json` no repositório não são carregadas automaticamente; supervisão, aprovações e controles do ambiente continuam valendo. Por isso, não presuma que uma regra que funciona numa sessão local terá exatamente o mesmo efeito numa thread em nuvem.

- Tecnologia: Conversa coordenadora de Projects, threads como sessões completas e subagentes em contextos auxiliares separados.
- Como começar: Acompanhe as threads no painel, abra a thread correspondente antes de aprovar ou corrigir e confira separadamente as permissões efetivas do ambiente em nuvem.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Sessões em nuvem e sessões locais

Em dezembro, Cherny contou que havia levado a maior parte do próprio fluxo para a nuvem cerca de seis meses antes. É um relato pessoal sobre o fluxo dele, não uma promessa de execução contínua nem um prazo garantido de duração. Nas sessões em nuvem elegíveis, o notebook pode ficar fechado porque o trabalho não está sendo executado na máquina local desligada.

A infraestrutura da Anthropic usada nessas sessões entra na franquia do plano, sem cobrança separada pela máquina virtual. Isso não elimina os limites de uso: uma sessão pode parar no limite da cota e esperar sua renovação, além de depender de condições de acesso, ambiente, rede e permissão.

O que exige o computador de Cherny continua em sessões locais, com as pastas clonadas na máquina. Ao escolher entre nuvem e local, considere onde o ambiente necessário existe, quais credenciais e ferramentas estão disponíveis e se a tarefa pode aguardar uma renovação de cota sem bloquear outras entregas.

- Tecnologia: Sessões em nuvem na infraestrutura da Anthropic para execuções elegíveis e sessões locais com pastas clonadas no computador.
- Como começar: Identifique quais dependências da tarefa existem só na sua máquina e envie para a nuvem apenas o trabalho compatível com o ambiente remoto e com a cota da conta.

Fonte: <https://code.claude.com/docs/en/claude-code-on-the-web.md>

## Auto mode

O auto mode é o modo automático do Claude Code que reduz pedidos de aprovação. Um classificador avalia as ações que exigem controle, em vez de submeter cada passo à mesma confirmação manual. Isso diminui interrupções, mas não transforma o modo em uma liberação geral nem em uma garantia de segurança: o próprio fornecedor não oferece essa garantia.

Continuam valendo as ações sujeitas a confirmação e as regras administrativas da conta. Todos os planos podem ter o modo, mas o uso depende de conta, modelo compatível, versão, configuração e política administrativa. Nas sessões elegíveis, a revisão vem integrada aos pedidos do modelo; em sessões não elegíveis, as requisições do próprio classificador podem consumir tokens, como ocorre em determinadas ligações de API e situações de Enterprise. Não se pode concluir que a cobrança é igual para toda conta Enterprise.

O caminho indicado é revisar o que o Claude pede, manter o acesso no escopo mínimo e exigir aprovação humana nas operações sensíveis. Se o modo reduz o número de perguntas na tela, aumente a atenção às permissões concedidas e às operações irreversíveis, em vez de enfraquecer proteções para evitar interrupções.

- Tecnologia: Classificador do auto mode para avaliar ações que pedem confirmação, sujeito a configuração e política administrativa.
- Como começar: Confira compatibilidade de modelo, versão e conta, mantenha permissões de escopo mínimo e deixe operações sensíveis sob aprovação humana.

Fonte: <https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode>

## Skill de verificação e /verify

A recomendação que Cherny descreve como sua dica mais duradoura é fazer o Claude testar o próprio trabalho de ponta a ponta, como um usuário faria. Ele cita três caminhos: simulador do iOS, extensão do Chrome e Docker. Cada um serve quando a aplicação e o ambiente são compatíveis, e o resultado deve voltar para revisão em conta autorizada.

A sugestão é manter uma skill de verificação em `.claude/skills/verify/SKILL.md`, na raiz do projeto ou no pacote alterado de um monorepo. O comando `/verify` tem comportamento padrão de construir e rodar a aplicação. Quando não há uma receita salva, ele pode registrar no arquivo da skill como executá-la e o que testar; isso não significa que toda execução gravará o arquivo. Se já existir uma skill de projeto, ela pode substituir o comando padrão.

Essa verificação é uma conferência adicional, não uma garantia de que bugs e casos extremos aparecerão sozinhos. Se a aplicação não compila ou não sobe, a verificação devolve o erro em vez do resultado. Uma passagem nos testes também não autoriza ignorar revisão de código, escopo do teste e comportamento que não foi exercitado.

- Tecnologia: Skill de projeto em `.claude/skills/verify/SKILL.md`, com ambientes compatíveis como simulador do iOS, extensão do Chrome ou Docker.
- Como começar: Execute a verificação em ambiente e contas autorizados, confira se houve compilação e inicialização e leia as evidências antes de integrar.

```
/verify
```

Fonte: <https://code.claude.com/docs/en/skills.md#run-and-verify-your-app>

## Routines: rotinas agendadas

Routines são as rotinas agendadas do Claude Code que rodam na nuvem. Podem ser disparadas por horário, por chamada de API ou por evento no GitHub, em ambiente gerenciado ou em ambiente próprio já configurado. No Claude Code, o recurso está em prévia de pesquisa e vale para os planos Pro, Max, Ultra, Team e Enterprise, com condições administrativas.

No fluxo pessoal de Cherny, elas cuidam da manutenção semanal: apagar código morto, corrigir testes instáveis, acelerar o CI, reduzir o bundle e atualizar a documentação. Para criar uma rotina, ele pede ao Claude ou ao Tag, sem um prompt elaborado, mas o pedido eficaz ainda precisa delimitar objetivo, repositórios, integrações, limites de acesso e critérios de sucesso.

O resultado depende do objetivo e pode ser um relatório, uma revisão ou uma mudança para aprovar; não é necessariamente uma mudança de código nem uma publicação direta. As execuções consomem a cota da conta. Ao atingir o limite, as próximas ficam recusadas até a renovação, salvo o funcionamento dos créditos aplicáveis: créditos habilitados podem gerar excedente cobrado, o que exige acompanhar o orçamento antes de agendar tarefas frequentes.

- Tecnologia: Rotinas em nuvem com gatilho de horário, API ou evento do GitHub, em prévia de pesquisa nos planos indicados.
- apostila 8 código: /verify

Fonte: <https://code.claude.com/docs/en/routines.md>

## Prompts de alto nível com limites claros

Com os modelos atuais, Cherny recomenda instruções de alto nível, como as que uma pessoa daria a um colega, em vez de ditar cada etapa. O exemplo citado no relato é: "corrija as causas de todos os testes instáveis usando dados do CI, de forma exaustiva, semanalmente". A vantagem é definir o resultado sem engessar a sequência de investigação e correção.

Pedido curto não significa delegação sem limite. Ao transformar esse exemplo numa tarefa real, acrescente o escopo em que o Claude pode agir, os repositórios ou pacotes incluídos, o critério de sucesso e a prova exigida. No caso dos testes instáveis, a prova esperada pode ser a suíte passando e a mudança chegando para revisão, não a entrada direta na branch principal.

Exemplo: Imagine que você delega a correção de testes instáveis de um único pacote. O objetivo pode ser curto, mas o contrato da tarefa fica completo quando especifica quais arquivos ou pacotes podem ser alterados, quais dados do CI podem ser usados, que a suíte relevante precisa passar e que o resultado será entregue como proposta revisável. Quem escreve define o resultado; o Claude escolhe os caminhos dentro dos limites dados.

## PRODUCT.md, DESIGN.md e SECURITY.md

Cherny documenta princípios de produto, escolhas de design e modelos de ameaça no repositório, nos arquivos `PRODUCT.md`, `DESIGN.md` e `SECURITY.md`. Esses são nomes do processo dele: não são nomes reservados nem configurações obrigatórias carregadas automaticamente pela ferramenta. Escrever o arquivo sem referenciá-lo pode deixar justamente a orientação fora do contexto que orienta a sessão.

O caminho é referenciar explicitamente esses documentos nas instruções do Project. Cada repositório configurado entra também com o seu arquivo padrão `CLAUDE.md`, e o Project reúne arquivos e contexto compartilhados. Assim, o contexto deixa de depender apenas do que foi lembrado numa conversa e passa a estar disponível como referência durável para as tarefas.

Modelo de ameaça é a descrição do que pode dar errado, dos ativos ou operações que merecem proteção e dos controles esperados. Ele serve para explicitar risco e proteção, não para afrouxar bloqueios de segurança. Segundo o relato de Cherny, sem esses modelos o Claude fica conservador demais nas decisões; o valor do documento está em dar critérios para avaliar o risco, e não em autorizar ações que continuam bloqueadas.

- Tecnologia: Arquivos Markdown no repositório, referenciados nas instruções do Project junto com o `CLAUDE.md` de cada repositório configurado.
- Como começar: Descreva princípios, decisões de design e riscos nos documentos que o seu time realmente mantém, e inclua referências explícitas a eles nas instruções do Project.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Revisão de código, PRs e Code Review

Essa descrição é percepção sobre um fluxo específico, sem dados medidos de redução de carga ou de qualidade. Ela não deve ser transferida automaticamente para o produto Code Review nem para qualquer repositório. No produto, o Code Review gerenciado fica nos planos Team e Enterprise e publica achados, comentários e checagem no PR.

Publicar achados não é o mesmo que aprovar. O Code Review gerenciado não aprova, não bloqueia nem incorpora mudanças por conta própria; a aprovação vem de política separada. Ao desenhar o seu processo, separe claramente quem analisa e sugere, qual política permite a integração e quem responde pela decisão final.

- Tecnologia: Code Review gerenciado para Team e Enterprise, distinto da revisão iniciada pela linha de comando e das políticas de aprovação do repositório.
- Como começar: Ative a revisão disponível para o seu plano, confira as políticas de aprovação separadas e exija leitura humana dos achados antes de integrar.

Fonte: <https://code.claude.com/docs/en/code-review.md>

## Vídeos e artefatos interativos para entender código

Para entender bases de código novas ou sistemas complexos, Cherny pede ao Claude vídeos e artefatos interativos. Artefatos são peças que podem ser abertas, exploradas e manipuladas; na comparação usada no relato, funcionam como um quadro branco que ajuda a visualizar relações em vez de exigir que a pessoa monte tudo de cabeça apenas lendo arquivos soltos.

O ganho de uso aparece especialmente quando várias pessoas precisam discutir o mesmo sistema. Ele compartilha essas peças nas revisões com colegas, para que o time entre na conversa olhando o mesmo material. Um vídeo pode apresentar uma sequência de funcionamento; uma peça interativa pode permitir explorar partes e relações durante a discussão.

Essas peças servem para compreensão e alinhamento, não substituem testes, documentação do repositório nem revisão do código alterado. Ao usá-las numa revisão, trate-as como mapa explicativo e confira as afirmações importantes contra o código e o comportamento executado da aplicação.

- Tecnologia: Vídeos e artefatos interativos produzidos pelo Claude a partir do contexto fornecido sobre o código ou sistema.
- Como começar: Peça uma explicação visual do fluxo que você precisa entender, confira os pontos críticos no código e compartilhe o artefato na revisão para orientar a discussão.

## Cuidados

A maior armadilha é confundir autonomia relatada com execução sem limites. Os números e hábitos atribuídos a Cherny retratam o uso pessoal dele; disponibilidade, cota, permissões, integrações e resultados dependem da conta, do modelo, da versão, do ambiente e da tarefa de cada leitor.

- Trate 95% em Projects e 5% no Tag como proporção de uso pessoal relatada, e não como medida de produtividade ou recomendação de distribuição para o seu trabalho.
- Confira beta público de Projects, prévia de pesquisa de Routines e condições administrativas dos planos Pro, Max, Ultra, Team e Enterprise antes de prometer um fluxo a uma equipe.
- Não presuma que `.claude/settings.json` seja carregado automaticamente em threads em nuvem; confira as permissões efetivas e mantenha controles do ambiente e aprovações.
- Monitore a cota do plano: Projects e subagentes podem consumi-la mais rápido que uma sessão única, e tarefas recusadas ou interrompidas não equivalem a entregas concluídas.
- Nas rotinas, considere que créditos habilitados podem gerar excedente cobrado; nas sessões não elegíveis do auto mode, o classificador pode consumir tokens em certas conexões de API e Enterprise.
- Não trate o auto mode como garantia de segurança nem use `/verify` ou Code Review como substituto da revisão humana e das políticas de aprovação.
- Mantenha operações sensíveis sob aprovação humana, concessões de acesso no escopo mínimo e testes de ponta a ponta em ambientes e contas autorizados.
- Distinga fatos documentados, como planos e comportamento do Code Review, de percepções do relato, como revisões mais minuciosas ou conservadorismo sem modelos de ameaça.

## Glossário

- Claude Code: Assistente de programação que recebe tarefas, escreve código e executa testes dentro de um ambiente e de permissões específicos.
- Projects: Áreas de trabalho em beta público que coordenam conversas e sessões separadas e mostram estados de andamento e pendência.
- Tag: Experiência do Claude para trabalho compartilhado no Slack, com acesso organizado pela administração.
- Thread: Sessão inteira aberta pela conversa coordenadora de um Project e vinculada à conversa do projeto.
- Subagente: Ajudante acionado dentro de uma sessão para executar etapas auxiliares em contexto separado.
- Sessão em nuvem: Execução em infraestrutura remota elegível, que pode continuar com o notebook fechado e está sujeita a cota e permissões.
- Sessão local: Execução ligada ao computador do usuário, com pastas clonadas e recursos presentes nessa máquina.
- Franquia ou cota: Quantidade de uso incluída no plano, que pode ser consumida até exigir espera pela renovação ou uso de créditos aplicáveis.
- Auto mode: Modo do Claude Code que usa um classificador para reduzir pedidos de aprovação, sem garantia de segurança.
- Classificador: Componente que avalia ações sujeitas a controle para decidir quais podem seguir no modo automático.
- Skill: Conjunto de instruções reutilizáveis de projeto, armazenado em arquivo próprio para orientar uma tarefa como a verificação.
- Monorepo: Repositório que reúne vários pacotes ou aplicações, nos quais uma skill pode ficar no pacote alterado.
- CLI ou linha de comando: Interface em que a pessoa digita comandos em texto para executar programas.
- CI: Sistema de integração contínua que roda verificações e testes a cada envio de mudanças.
- Teste instável: Teste cujo resultado varia sem uma mudança correspondente e previsível no código, pedindo investigação da causa.
- Bundle: Pacote de recursos que a aplicação distribui, cuja redução é uma das tarefas de manutenção citadas.
- PR: Pedido de mudança no código que passa por análise e pelas regras de aprovação antes de ser integrado.
- Modelo de ameaça: Documento que descreve riscos possíveis, o que precisa ser protegido e quais controles são esperados.
- Code Review gerenciado: Recurso de Team e Enterprise que publica achados, comentários e checagens no PR, sem aprovar ou integrar sozinho.
- Artefato interativo: Peça explorável usada para visualizar e discutir um sistema, código ou explicação.

## Para onde ir depois

Depois do primeiro teste, escolha apenas uma expansão por vez: transformar a verificação recorrente numa skill de projeto, agendar uma rotina de manutenção de baixo risco ou organizar melhor os documentos de princípios e ameaças no repositório. Expandir várias partes ao mesmo tempo torna difícil saber o que melhorou o resultado e o que aumentou o consumo.

Pratique também a leitura crítica das entregas. Em vez de perguntar apenas se a tarefa terminou, verifique se os testes certos rodaram, se o relatório aponta limitações, se a mudança respeita o escopo e se existe evidência reproduzível para sustentar a revisão.

A meta de amadurecimento não precisa ser chegar a 95% em Projects. É descobrir, com comparação antes e depois, quais tarefas do seu contexto ganham com delegação coordenada e quais continuam melhor conduzidas localmente ou passo a passo.

- Pratique escrever objetivos curtos acompanhados de escopo, critérios de sucesso e prova esperada.
- Pratique responder aprovações dentro da thread correta e registrar por que uma operação sensível foi ou não autorizada.
- Compare o consumo de cota e o tempo de revisão e retrabalho entre uma sessão simples e uma tarefa dividida em threads.
- Revise mensalmente os documentos e a skill de verificação para retirar instruções desatualizadas e manter referências explícitas.
