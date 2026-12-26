# Troque o carteiro: seus projetos do Claude Code se falam

_2026-12-26 · noticia_

Este material explica, do zero, como os Projects do Claude Code passaram a trocar mensagens entre si: você indica qual projeto deve responder, o Claude mostra o conteúdo antes de enviar e a resposta volta para a mesma conversa, desde que o destinatário responda. Depois da leitura, você consegue fazer a primeira troca com um prompt pronto, entender o que fica liberado e o que continua sob sua autorização, localizar o recurso no navegador, no desktop e no app móvel, e encontrar a chave que desliga as trocas futuras. Você também aprende a pedir de um jeito que torna a resposta conferível, com arquivo e linha, e entende por que isso não é garantia de cobertura total. Por fim, o assunto envolve planos, liberação gradual, lista de espera, o recurso separado de leitura entre projetos e o consumo de franquia envolvido.

## O fato

![Antes, copiar de uma conversa e colar na outra; depois, boa parte disso vira mensagem.](figuras/01-o-fato.png)

_Antes, copiar de uma conversa e colar na outra; depois, boa parte disso vira mensagem._

Quem mantém mais de um Project no Claude Code ganhou um atalho: os seus próprios projetos agora trocam mensagens entre si, quando você pede ao Claude. Você pergunta algo que está em outro projeto, o Claude repassa a pergunta e a resposta volta para a mesma conversa, se aquele projeto responder. O anúncio dessa mudança é de 24 de dezembro.

A novidade mexe em uma etapa concreta do trabalho: o transporte manual da informação, que era copiar texto de uma conversa e colar na outra. Boa parte desse copiar e colar vira mensagem. O que não muda é a sua função no meio do caminho, porque a autorização é sua e a decisão sobre o que fazer com a resposta também.

O comportamento está documentado na página de Projects do Claude Code, que trata da mensagem para outro projeto, do controle dessa comunicação, da leitura entre projetos e do consumo envolvido.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Por que isso importa

Para entender o ganho, entenda antes o desenho. Um Project é um espaço de trabalho com material e conversa próprios: dentro dele, o Claude trabalha com aquele contexto, não com o contexto inteiro da sua conta. Enquanto os projetos não se falavam, a fronteira entre dois Projects era atravessada por você: lia uma resposta, copiava, colava na outra conversa, explicava de onde veio aquilo.

Esse transporte manual tem dois custos. O primeiro é tempo e atenção, porque cada troca virava uma ida e volta sua. O segundo é erro: texto copiado perde o caminho de origem, perde a versão do arquivo e chega na outra conversa como afirmação solta, sem evidência.

A troca de mensagens entre projetos desloca você do papel de transportador para o de autoridade. Você decide o destino, vê o conteúdo antes de sair e recebe a resposta onde já estava. Isso não exige montar uma fila de agentes nem orquestrar nada: é uma pergunta em linguagem natural, como uma mensagem para uma pessoa, feita na conversa coordenadora de um Project.

O ponto que merece atenção junto com o ganho é o alcance. Contexto próprio não significa que nada atravesse a fronteira, e liberar mensagens entre uma dupla não é a mesma coisa que autorizar que um projeto leia outro. São controles diferentes, com consequências diferentes.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## A primeira mensagem: você diz o destino e o que enviar

O começo é simples e tem uma condição obrigatória. Você indica qual Project deve responder e o que quer enviar. Antes da primeira mensagem, o Claude mostra o conteúdo e pede a sua autorização.

Nesse momento existem três saídas: Liberar só aquela mensagem, permitir as trocas futuras daquela dupla específica ou negar o envio. A diferença entre elas importa, porque a segunda cria uma permissão que vale para as trocas seguintes entre aqueles dois projetos, e a primeira morre ali.

Depois do seu sim, o Claude manda a mensagem e traz a resposta de volta para a mesma conversa, se o projeto destinatário responder. O controle do que sai do seu projeto começa exatamente aí, e é por isso que a autorização não é burocracia: ela define qual informação sua atravessa a fronteira e em qual alcance.

A pergunta é em linguagem natural, igual a uma mensagem para uma pessoa. Não há um formato obrigatório de comando de sistema nem uma janela separada para abrir: você escreve o que quer saber e para qual projeto quer perguntar.

Fonte: <https://code.claude.com/docs/en/claude-projects.md#message-another-project>

## O prompt pronto para testar

A frase que circula como exemplo do recurso pergunta ao projeto de documentação quais páginas ainda citam o endereço antigo de API. Ela serve como molde porque reúne as três partes de um bom pedido: o destino, o que procurar e o critério de comparação.

Desmontando: Meu Docs site project nomeia o destinatário, quais páginas ainda citam define a busca e o endereço antigo é o ponto de mudança que se quer rastrear. Ao adaptar, mantenha o destinatário explícito, porque é isso que evita que a pergunta fique solta na conversa atual.

Um cuidado de leitura: A resposta chega em texto e depende do que o projeto destinatário efetivamente encontrou. A busca pode não cobrir todas as ocorrências, então o resultado é um ponto de partida para conferência, não uma varredura exaustiva certificada.

```
Ask my Docs site project which pages still mention the old endpoint
```

Fonte: <https://code.claude.com/docs/en/claude-projects.md#message-another-project>

## Onde os Projects aparecem

![Navegador, app de desktop e app móvel: as três telas de acesso aos Projects.](figuras/05-onde-os-projects-aparecem.png)

_Navegador, app de desktop e app móvel: as três telas de acesso aos Projects._

O pedido é feito na conversa coordenadora de um Project, não em qualquer sessão do Claude Code. Isso muda onde você digita: existe uma conversa que administra o projeto e é ali que a pergunta para outro projeto nasce.

Você acessa os Projects pelo navegador, pelo app de desktop e pelo app móvel. Eles não estão diretos na CLI do terminal nem nas extensões do VS Code e do JetBrains. Se o seu costume é viver no terminal, planeje a troca a partir de uma dessas três telas.

Se uma thread precisar da sua máquina, ela usa o computador local via Remote Control. Outro ponto prático: você não precisa abrir a conversa do outro projeto na hora de enviar. A resposta chega se o projeto destinatário responder, e cai na mesma conversa em que você perguntou.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Contexto próprio não é isolamento

Cada Project responde pelo próprio conteúdo, e isso mantém a conversa organizada. Mas contexto próprio não quer dizer isolamento total: pelo caminho das mensagens, atravessam a sua pergunta e a resposta que volta, além do que você autorizar.

Existe um recurso separado, desligado por padrão, para leitura entre projetos. Com ele, um projeto pode ver a conversa, as threads, os arquivos e as instruções do outro. Em alguns casos, entra aí também a memória.

A distinção é prática e vale decorar. Autorizar mensagens entre uma dupla libera aquela conversa pontual entre dois projetos. Autorizar a leitura de um projeto pelos demais abre uma superfície bem maior, e vale para os seus outros projetos, não só para um par.

Confunda as duas coisas e você acaba com um alcance que não pediu. Se a dúvida for sobre o que um projeto consegue enxergar hoje, olhe as duas frentes separadamente antes de somar novas duplas de trabalho.

Fonte: <https://code.claude.com/docs/en/claude-projects.md#let-claude-read-another-project>

## Como desligar e o que isso limpa

Há uma chave nas configurações gerais do projeto para controlar as trocas futuras. Ela aparece no navegador e no app de desktop, e o efeito de desligá-la vai além de pausar: a limpeza das permissões permanentes daquele projeto acontece junto.

1. No navegador ou no app de desktop, abra o projeto cuja comunicação você quer controlar e entre em Project settings > General; o resultado esperado é encontrar a opção de mensagens entre projetos.
2. Desative a opção; o resultado esperado é que as trocas daquele projeto deixem de contar com autorização permanente e que as permissões permanentes daquele projeto sejam limpas.
3. Repita a checagem em cada projeto que você havia liberado, porque o efeito descrito é do projeto onde a chave foi mexida; o resultado esperado é ter visão dos dois lados de cada dupla.

```
Project settings > General
```

Fonte: <https://code.claude.com/docs/en/claude-projects.md#stop-messages-between-projects>

## Quem tem acesso: planos e liberação

A liberação das mensagens entre projetos cobre três planos do Claude: Pro, Max e Ultra. Ela é gradual, então o fato de o recurso existir não significa que ele já apareceu na sua conta.

Se o Projects ainda não apareceu para você, a documentação prevê lista de espera. Não há promessa de acesso imediato a todo assinante desses planos.

O Projects em si também está em beta no Team e no Enterprise. Ali, além da liberação, depende de a organização habilitar o recurso e de a sua elegibilidade. Um plano de equipe diferente não substitui a liberação nos planos individuais, e vice-versa: são condições que se somam, não a mesma porta.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Consumo, franquia e custo

Quem roda várias conversas em paralelo costuma descobrir o custo depois do entusiasmo. Projects podem gastar a franquia mais rápido que uma sessão única, e isso pesa mais no Pro, onde o teto é mais apertado.

O anúncio informa em quais planos essa troca de mensagens entre projetos fica disponível.

O ponto que mais gente erra: Evitar copiar e colar não garante economia de tokens. Você economiza etapas manuais, não necessariamente uso de modelo. Antes de somar novas duplas, limite a troca ao necessário, confira destinatário e conteúdo e acompanhe o consumo com a resposta na mão.

Fonte: <https://code.claude.com/docs/en/claude-projects.md#usage-and-cost>

## Como pedir de um jeito que a resposta valha

Peça uma coisa por vez, com o nome do que mudou e onde você espera encontrar. Um pedido amplo demais volta resumido demais, e resumo sem referência é justamente o tipo de resposta que ninguém consegue conferir.

Peça também o arquivo e a linha de cada achado, em vez de só a conclusão. A resposta volta em texto, então as referências são o que torna possível checar sem refazer a busca inteira.

Esse pedido de referência é um bom hábito, não uma garantia. A busca pode não cobrir todas as ocorrências, e o que o outro projeto enxerga é o contexto dele, não o estado final do seu repositório. Abra os arquivos atuais, confira com os seus olhos e aprove só depois de ver a evidência. Assim a resposta deixa de ser aposta e vira conferência.

Fonte: <https://code.claude.com/docs/en/claude-projects.md#message-another-project>

## Os números

- 3 planos do Claude têm as mensagens entre projetos documentadas: Pro, Max e Ultra. É o alcance do anúncio, não a constatação de que o recurso já esteja ativo em toda conta desses planos, porque a liberação é gradual.
- 24 de dezembro é a data do anúncio da mudança. Ela marca quando a novidade foi comunicada, não quando chegou a você.
- O registro do anúncio é o dia 24/12/2026, sem hora informada. Serve para ordenar a informação e não altera nada no uso.
- 3 telas dão acesso aos Projects: navegador, app de desktop e app móvel. As duas ausências importam igual: CLI do terminal e extensões de VS Code e JetBrains.
- 2 planos de equipe têm o Projects em beta: Team e Enterprise, dependendo de habilitação da organização e de elegibilidade.
- 1 recurso separado, desligado por padrão, permite a leitura de um projeto por outro. Ele não vem ligado junto com a autorização de mensagens entre uma dupla.
- 0 garantias embutidas: dispensar o copiar e colar não garante economia de tokens, e pedir arquivo e linha não garante que a busca tenha coberto todas as ocorrências.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Exemplo: o dado que mudou de versão

Imagine que você mudou um preço, rebatizou um plano ou empurrou um prazo de entrega. É um exemplo fictício, mas o movimento é real e é o tipo de situação em que a informação velha sobrevive em três lugares diferentes.

Você está no projeto onde a mudança aconteceu e quer saber onde ela ainda aparece desatualizada. O passo é nomear o outro Project e pedir para ele procurar quais documentos ainda trazem a versão anterior, com arquivo e linha de cada achado. Antes de autorizar, você confere o conteúdo que vai sair; depois da resposta, revisa os achados.

O resultado esperado é uma lista de pontos para abrir e conferir, não um lote de arquivos já corrigidos. Uma consulta por mensagem não atualiza todos os arquivos sozinha: quem decide o que muda é você.

Num fluxo assim, a troca entre projetos cobre a pergunta e a localização. A decisão sobre reescrever, manter ou marcar como histórico continua sendo sua, com a evidência aberta na frente.

Fonte: <https://code.claude.com/docs/en/claude-projects.md#message-another-project>

## O que fazer hoje

Não é preciso montar uma fila de agentes para aproveitar isso. Basta escolher dois Projects seus que vivem copiando informação um do outro e fazer a primeira pergunta, já pedindo onde conferir.

1. Abra o navegador ou o app de desktop e confirme se o Projects aparece para você; o resultado esperado é entrar na conversa coordenadora de um Project, ou constatar que o recurso ainda não chegou e usar a lista de espera prevista na documentação.
2. Escolha dois Projects que se tocam, um com a documentação e outro com o trabalho do dia; o resultado esperado é ter uma dupla clara, sem envolver todos os projetos de uma vez.
3. Faça uma pergunta curta nomeando o projeto destinatário e o que ele deve procurar, pedindo arquivo e linha de cada achado; o resultado esperado é o Claude exibir o conteúdo e pedir autorização antes de enviar.
4. Na primeira vez, libere só aquela mensagem; o resultado esperado é ver como a resposta chega sem ter deixado permissão permanente entre os dois projetos.
5. Confira a resposta contra os arquivos atuais e autorizados, abrindo cada ponto citado; o resultado esperado é aprovar com evidência, sabendo que a busca pode não ter coberto tudo.
6. Se a dupla for útil de verdade, decida então sobre as trocas futuras e conheça a chave em Project settings > General; o resultado esperado é ter controle explícito sobre o que fica liberado.
7. Acompanhe o consumo da franquia nos dias seguintes, principalmente no Pro; o resultado esperado é perceber cedo se a troca está pesando mais do que rende.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## O que conferir

Antes de confiar no resultado, vale separar o que é fato documentado do que é expectativa de uso. Fato documentado: os seus projetos próprios podem trocar mensagens após autorização; a resposta volta para a mesma conversa se o destinatário responder; há planos com liberação gradual e lista de espera; existe um recurso separado de leitura entre projetos, desligado por padrão; coordenador e threads em execução consomem a franquia.

Expectativa que o recurso não cobre: Sincronização automática entre projetos, atualização espontânea de todos os arquivos depois de uma consulta, ou certeza de que toda ocorrência antiga será localizada. Uma consulta por mensagem não atualiza todos os arquivos sozinha e evitar o copiar e colar não garante economia de tokens.

Três verificações que valem minutos: Conferir destinatário e conteúdo antes de autorizar qualquer envio; conferir a resposta contra os arquivos atuais e autorizados antes de aproveitar; e conferir, nas configurações gerais de cada projeto, o que ficou com permissão permanente.

- Se o Projects não apareceu na sua conta, a liberação ainda não chegou para você: a distribuição é gradual e há lista de espera. Não conclua que o seu plano não cobre o recurso.
- Em Team ou Enterprise, confirme se a organização habilitou e se você é elegível antes de desenhar um fluxo em cima do Projects.
- Não confunda liberar mensagens entre uma dupla com autorizar que um projeto leia os demais: a leitura entre projetos é outro recurso, desligado por padrão, e alcança conversa, threads, arquivos e instruções, além da memória em alguns casos.
- Peça referência de arquivo e linha, mas trate a referência como ponto de partida da conferência, não como prova de cobertura completa.
- Revisão humana é etapa, não opcional: A resposta chega como texto vindo do contexto do projeto destinatário, e só os arquivos atuais dizem o estado real.
- Desativar a opção de mensagens entre projetos limpa as permissões permanentes daquele projeto: se a intenção era só pausar uma dupla, o efeito é mais amplo do que parece.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Glossário

- Project: Espaço de trabalho do Claude Code com material e conversa próprios, usado para separar contextos de projetos diferentes.
- Conversa coordenadora: A conversa do Project que administra o trabalho e de onde parte o pedido para outro projeto.
- Thread: Conversa separada que roda dentro de um projeto, com consumo próprio de franquia.
- Endpoint: Caminho de API que um projeto cita na documentação; endereço antigo é o caminho que já mudou.
- Mensagens entre projetos: Troca de perguntas e respostas entre Projects seus, depois da sua autorização, com a resposta voltando para a mesma conversa.
- Leitura entre projetos: Recurso separado, desligado por padrão, que permite a um projeto ver conversa, threads, arquivos e instruções de outro, e em alguns casos a memória.
- Permissão permanente: Autorização que continua valendo para as trocas futuras, em oposição à liberação de uma única mensagem.
- Franquia: Limite de uso do plano, consumido por sessões, pelo coordenador e por threads em execução.
- Beta: Fase de testes em que o recurso existe mas depende de habilitação e elegibilidade, como no Team e no Enterprise.
- Liberação gradual: Distribuição feita por etapas, que pode deixar o recurso fora da sua conta mesmo em plano coberto.
- Lista de espera: Caminho previsto na documentação para quem ainda não vê o Projects.
- CLI: Interface de linha de comando do terminal, onde os Projects não estão diretamente.
- Remote Control: Caminho pelo qual uma thread usa o computador local quando precisa da sua máquina.
- Memória: Informação que o projeto retém entre conversas e que pode entrar no alcance da leitura entre projetos em alguns casos.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Para onde ir depois

A prática que faz diferença aqui é pequena e repetida: uma dupla, uma pergunta, uma conferência. Amplie quando a resposta vier certa.

Depois de rodar a primeira troca, vale reler a documentação em três trechos específicos: como enviar mensagem para outro projeto, como interromper as mensagens entre projetos e como funciona a leitura de outro projeto.

- Abra a documentação de Projects e leia a parte de mensagens entre projetos com o prompt do exemplo na outra janela, adaptando o destinatário para um Project seu.
- Treine o pedido com referência: Repita a mesma consulta duas vezes, uma pedindo só a conclusão e outra pedindo arquivo e linha, e compare o quanto cada resposta é conferível.
- Faça um exercício de controle: Autorize uma mensagem única, depois veja em Project settings > General o que a chave mostra sobre as trocas daquele projeto.
- Antes de adicionar novas duplas, leia a seção de uso e custo e defina como você vai acompanhar o consumo da franquia na semana.
- Se você trabalha no terminal, teste o caminho real de acesso: navegue até a conversa coordenadora pelo navegador ou pelo app de desktop em vez de tentar reproduzir o fluxo na CLI ou nas extensões.
- Pratique o fluxo de mudança de dados: Escolha um preço, nome de plano ou prazo que você alterou e peça a outro projeto onde a versão anterior ainda aparece, conferindo cada ponto citado.

Fonte: <https://code.claude.com/docs/en/claude-projects.md>

## Além do vídeo

- O anúncio traz o dia da mudança, sem hora, e o vídeo também cita apenas o dia.
- O rótulo relativo de tempo que aparece na página depende do instante em que ela foi capturada e não serve para datar o anúncio.
- O anúncio descreve o caminho: pedir ao Claude para buscar a resposta em outro projeto e receber o retorno na mesma conversa.
- Comentários da publicação pedem botão para abrir uma thread lateral sem escrever no chat principal e transferência de Projects entre contas: nada disso está descrito como disponível.
- Rotinas de teste sugeridas nos comentários, como interromper um projeto no meio do envio, alterar um contrato compartilhado sem avisar o outro lado ou reenviar uma mensagem antiga, são hipóteses de quem testa, não comportamento documentado do recurso.
- O caso de repositórios em mais de um projeto citado nos comentários não é cenário descrito na documentação e não foi tratado aqui.
