# Instruções do Copilot vão para o AWS Quick sem mudar uma palavra

_2026-12-08 · reportagem_

Esta apostila explica como levar um agente do Microsoft Copilot para o AWS Quick, a plataforma de agentes e skills da AWS. Você vai entender o que um agente do Copilot guarda, o que se copia direto (as instruções) e o que precisa ser refeito (conexões e permissões). Também vai aprender a escolher entre skill e agente, a ordem para conectar as fontes e a comparar o resultado com perguntas reais do agente original. No fim, você terá um roteiro para fazer a migração sem perder o texto que levou semanas para ajustar.

## O contexto

Quem construiu agentes no Microsoft Copilot já investiu tempo neles. Um agente do Copilot é um assistente de baixo código, configurado com nome, descrição, um bloco de instruções, uma base de conhecimento e um conjunto de ações. Quando a organização muda de plataforma, esse investimento corre o risco de ficar parado, porque o texto das instruções, ajustado com cuidado ao longo de semanas, fica preso na ferramenta de origem.

Reconstruir cada agente à mão é lento e arrisca perder justamente a redação que mais deu trabalho para acertar. O AWS Quick tenta reduzir esse problema porque skills e agentes do AWS Quick são feitos de partes parecidas: nome, descrição, instruções, fontes de informação (grounding) e ferramentas. Isso significa que o texto das instruções pode ser levado de um lado para o outro, mas as conexões e as permissões não acompanham.

## O que se copia e o que se refaz

A regra central da migração é separar duas coisas. O texto das instruções pode ser copiado palavra por palavra, sem reescrita. Esse texto é o ativo mais valioso, porque concentra o ajuste feito ao longo do tempo.

Já as conexões com as fontes (documentos, correio, sistemas) e as permissões ficam ligadas à conta de origem. Por isso, no AWS Quick, elas são configuradas de novo. Sem as conexões montadas, o agente continua funcionando, mas pode devolver respostas incompletas. Trate esse trabalho como uma etapa nova da migração, e não como um detalhe do copiar e colar.

## Escolha entre skill e agente

No AWS Quick, o resultado pode ser uma skill ou um agente. Uma skill empacota instruções reutilizáveis para uma tarefa ou fluxo de trabalho. O AWS Quick pode carregá-la sozinho quando o pedido combina com a descrição dela, ou quando você a cita no pedido. Ela pode ser publicada e compartilhada com pessoas ou grupos, que recebem as atualizações quando você publica uma nova versão.

Um agente tem nome, instruções e capacidades próprias, como skills, conectores, busca na web e espaços. Um espaço é uma coleção separada de documentos e recursos do AWS Quick, como bases de conhecimento, que o agente usa como fonte de informação. Um agente é publicado e compartilhado junto com as fontes conectadas que os destinatários precisam.

Na prática, a pergunta decisiva é quem usa o resultado e como ele é chamado. Um procedimento que se repete costuma caber em skill. Um papel dedicado, com configuração própria e base de conhecimento compartilhada, costuma caber em agente com um espaço ligado a ele. Quando a fonte é ao mesmo tempo uma persona e um procedimento, vale separar: um agente para o papel e sua base, e uma skill para o procedimento.

## Conecte as fontes antes de converter

Esta é a etapa que mais pesa. Para cada fonte que o agente usa, a ideia é referenciar o conteúdo onde ele já está, em vez de fazer uma cópia. A ferramenta tenta as opções nesta ordem e usa a primeira que servir:

- 1. Conector ao serviço onde a fonte já mora, como biblioteca de documentos, correio, chat ou sistema de chamados. Conectores também podem executar ações. Eles são adicionados e autenticados em Customize → Connectors.
- 2. Base de conhecimento, para uma biblioteca inteira ou um conjunto de conteúdo que muda com o tempo. Ela é construída sobre uma integração de acesso a dados e pode ser adicionada a um espaço ou usada diretamente com agentes.
- 3. Servidor MCP (Model Context Protocol), quando o sistema oferece um, mas não há conector embutido. O MCP é um padrão aberto para ligar IA a sistemas externos.
- 4. Recurso nativo, como navegação na web para URLs públicas ou execução de código, quando ele está habilitado para a sua conta.
- 5. Pasta local, quando os arquivos estão no seu computador ou em uma biblioteca já sincronizada com ele. Pastas locais exigem o aplicativo de desktop e são adicionadas em Customize → Knowledge → Local folders → Add folder.
- 6. Arquivo de referência empacotado com a skill, para material pequeno e estável, como um critério de avaliação ou um modelo. Copiar uma fonte é o último recurso, por três motivos: a cópia fica congelada no tempo e precisa ser atualizada à mão, ela contorna as permissões por usuário do sistema de origem e pode levar dados controlados para um lugar que não deveria.

## Capture a configuração do agente

Antes de converter, você precisa reunir a configuração do agente original. Há três formas, e a escolha depende do que você tem em mãos, não da plataforma de origem. Se o agente existe apenas na interface de criação da plataforma, como a experiência de autoria do Microsoft Copilot, a skill entrevista você campo a campo, na ordem de dependência. Se você tem uma exportação de configuração de uma ferramenta de baixo código, geralmente um arquivo JSON com uma string de instruções e listas de capacidades ou ações, use essa exportação. Se tem um arquivo de definição em Markdown, que começa com metadados estruturados seguidos de um corpo em texto corrido, use esse arquivo.

Duas práticas valem para todos os caminhos. Primeiro, capture as instruções palavra por palavra, sem resumi-las. Segundo, antes de começar a migração, rode de três a cinco perguntas representativas no agente original e salve as respostas. Essas respostas são a linha de base para avaliar o resultado depois, e o acesso ao agente original pode se perder no meio do caminho.

## Como funciona na prática

Imagine um agente de exemplo do Copilot chamado Meeting Notes Summarizer, que resume reuniões. Ele tem uma descrição, instruções com um procedimento ordenado de seis etapas, uma fonte de conhecimento (um link do SharePoint), uma capacidade de execução de código e dois prompts iniciais de exemplo.

Ao converter, as decisões saem nesta ordem. Primeiro, o destino: quatro perguntas mostram quem usa, como é chamado, se precisa de configuração própria e o que o fundamenta. No caso, o resultado é uma skill, e a escolha é confirmada a partir de uma lista nomeada. Depois, a forma: como as instruções têm um procedimento numerado, a skill ganha uma seção de passos. Em seguida, a fonte: o documento do SharePoint é um arquivo único, controlado por permissão e atualizado ao vivo, então ele vira uma referência ao conector, não uma cópia. O acesso fica registrado como pré-requisito, com a observação de que quem não tem acesso ao documento recebe resultados incompletos.

Por fim, a capacidade de execução de código vira execução de código no AWS Quick, sujeita às ferramentas e permissões ligadas à sua conta. A descrição da skill é escrita a partir do trabalho (resumir notas de reunião), e não de um prompt inicial como 'resumir', que deixaria de fora parte das tarefas. O ícone do agente original é descartado, e os prompts iniciais viram texto de exemplo dentro das instruções. Cada campo da origem termina como migrado, remapeado ou descartado, e os descartados aparecem em um relatório final.

## Escolha a identidade e crie a skill

Alguns campos não têm equivalente na configuração de origem, então são escolhidos um a um. O primeiro é o nome da nova skill, com o nome do agente original como sugestão padrão. A partir dele, o fluxo deriva campos relacionados, como o nome de exibição.

A descrição merece atenção, porque o AWS Quick a usa para reconhecer quando a skill se aplica a um pedido. Escreva-a a partir do trabalho que o agente faz, considerando a faixa completa de tarefas, e confira se ela não se sobrepõe a skills que você já usa. Ao terminar, revise as instruções geradas e o relatório de mapeamento. Depois, salve e teste o resultado. Uma forma de criar é a partir de um arquivo ou pasta, em Customize → Skills.

## Quem ganha e quem perde

Ganha quem tem instruções bem ajustadas no Copilot, porque o texto que custou mais tempo para acertar pode ser levado quase sem perda. Ganha também quem usa o AWS Quick com fontes que já vivem em serviços conectáveis, porque a referência a elas evita cópias desatualizadas.

Quem depende de conexões e permissões precisa reservar tempo para refazê-las. Quem usa fontes copiadas corre o risco de ter uma versão congelada, e quem compartilha o resultado precisa garantir que os destinatários também tenham acesso às fontes conectadas. Em todos os casos, a migração só fica pronta depois do teste com as mesmas perguntas.

## Cuidados antes de dar a migração por pronta

Confira primeiro o acesso. Você precisa ter permissão para instalar e usar skills e para criar ou usar os conectores que o agente exige. Administradores podem restringir recursos como skills, agentes de chat e espaços com permissões personalizadas, então confirme com quem administra a sua conta.

Use o aplicativo de desktop para macOS ou Windows sempre que a conversão depender de arquivos locais ou conectores locais. Nesses casos, ele precisa estar instalado e conectado durante todo o processo.

Não aceite a conversão como transferência automática. Conexões, permissões e capacidades específicas da plataforma de origem não viram sozinhas no AWS Quick. Verifique cada fonte mapeada: dono, quem pode acessá-la e como os usuários se autenticam. Se uma fonte falha, o agente pode continuar respondendo, só que de forma incompleta, e isso é fácil de deixar passar sem o teste de comparação.

Para encerrar, remova só o que você criou para o teste e confirme que nenhuma outra pessoa, agente ou skill depende dele. Se você é dono da skill, excluir a remove para todos com quem ela foi compartilhada. Se ela foi compartilhada com você, desinstalar a retira apenas da sua lista.

## O que você pode fazer

1. 1. Instale a skill Agent To Quick Skill. No app web ou desktop, abra Customize → Skills → Browse all, pesquise Agent To Quick Skill e adicione-a. Resultado esperada: ela aparece na sua lista de skills.
2. 2. Reúna a configuração do agente de origem. Copie as instruções palavra por palavra e liste as fontes e ações que ele usa. Resultado esperado: você tem o texto completo das instruções e a lista de fontes, com o acesso de cada uma anotado.
3. 3. Rode de três a cinco perguntas representativas no agente original e salve as respostas. Resultado esperado: você tem a linha de base para comparar depois.
4. 4. Conecte as fontes no AWS Quick, na ordem de preferência: conector, base de conhecimento, servidor MCP, recurso nativo, pasta local e, só por último, arquivo de referência. Resultado esperado: cada fonte aparece como conectada ou referenciada, com o acesso que os usuários precisam ter.
5. 5. Escolha entre skill e agente, respondendo quem usa, como é chamado, se precisa de configuração própria e o que o fundamenta. Resultado esperado: o destino está definido antes da conversão.
6. 6. Execute a conversão e revise as instruções geradas e o relatório de mapeamento. Resultado esperado: todo campo da origem aparece como migrado, remapeado ou descartado.
7. 7. Salve e teste a skill ou o agente com as mesmas perguntas do passo 3. Resultado esperado: as respostas batem com a linha de base em precisão, fontes usadas e formato.

## Como saber se a migração funcionou

Rode as mesmas três a cinco perguntas, com as mesmas entradas, que você usou na linha de base. Inclua uma tarefa típica, uma tarefa que depende de uma fonte de conhecimento, uma tarefa que usa uma ferramenta quando couber e um pedido ambíguo ou incompleto. As respostas não precisam ser idênticas, porque a saída do modelo varia de uma execução para outra. Avalie cada uma pelos mesmos critérios.

- [ ] Precisão e completude: a resposta está correta e cobre o que a tarefa exige.
- [ ] Fundamento: a resposta usa as fontes previstas.
- [ ] Formato: a resposta segue a estrutura que as instruções pedem.
- [ ] Ferramentas e aprovações: as ferramentas rodam como previsto, e as ações que exigem aprovação pausam para ela.
- [ ] Acesso e casos limite: a resposta respeita as restrições de acesso dos usuários e lida bem com entradas ambíguas ou incompletas.
- [ ] Se alguma resposta ficar abaixo do esperado, revise o mapeamento das fontes, a configuração das ferramentas e as instruções, corrija e rode o conjunto de testes inteiro de novo antes de compartilhar.

## Glossário

- Agente (Copilot): assistente de baixo código, configurado com nome, descrição, instruções, base de conhecimento e ações, sem programação.
- Baixo código: forma de criar aplicações configurando blocos prontos, em vez de escrever muito código.
- Conector: ligação pré-pronta com um serviço externo, como uma biblioteca de documentos ou o correio, que pode buscar informações e executar ações.
- Base de conhecimento: conjunto de conteúdo organizado para que a IA consulte como fonte, normalmente um acervo que muda com o tempo.
- Espaço (space): coleção separada de documentos e recursos do AWS Quick que um agente pode usar como fonte de informação.
- Skill: pacote de instruções reutilizáveis para uma tarefa ou fluxo de trabalho, que pode ser carregado quando um pedido combina com a descrição dela.
- MCP (Model Context Protocol): padrão aberto para ligar modelos de IA a sistemas externos.
- Fundamento (grounding): fontes de informação que sustentam as respostas do agente.
- Linha de base: respostas guardadas do agente original, usadas como referência para comparar o resultado migrado.
- Pasta local: pasta do seu computador, ou sincronizada com ele, que o AWS Quick acessa pelo aplicativo de desktop.

## Para onde ir depois

- Leia sobre Skills no AWS Quick User Guide, para publicar e compartilhar uma skill com o seu time.
- Leia sobre Agents e Spaces no AWS Quick User Guide, para montar um agente com espaço próprio.
- Leia sobre Connectors e Work with integrations no AWS Quick User Guide, para conectar as fontes do seu agente.
- Pratique: pegue um agente seu do Copilot, guarde a linha de base com três a cinco perguntas e faça a conversão seguindo a ordem desta apostila.

## Além do vídeo

- Exportação de configuração de ferramentas de baixo código, em JSON, e o arquivo de definição em Markdown como formas de entrada da conversão.
- Caminho de instalação da skill Agent To Quick Skill pelo catálogo de skills, com o passo a passo de busca e adição.
- Detalhes de configuração de pastas locais em Customize → Knowledge → Local folders → Add folder.
- Diferença entre publicar uma skill e compartilhá-la, incluindo as atualizações automáticas para quem a adiciona.
- Papel dos espaços como coleção de documentos e recursos usada por agentes, com as informações de configuração.
- Aviso de que, para pastas locais, o aplicativo de desktop precisa estar conectado durante toda a conversão.
- Relatório final de campos migrados, remapeados ou descartados, e a exigência de revisá-lo antes de salvar.
- Passo de remover recursos de teste (skill, agente, espaços e conectores) ao final do exercício.
