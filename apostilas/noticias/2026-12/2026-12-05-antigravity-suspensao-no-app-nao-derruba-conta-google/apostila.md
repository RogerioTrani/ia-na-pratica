# Antigravity: suspensão no app não derruba conta Google

_2026-12-05 · noticia_

Esta apostila explica o que mudou nos termos de uso do Antigravity, a ferramenta de programação do Google, depois de um caso viral de banimento de conta. Você vai entender a diferença entre suspender o acesso ao app e suspender a conta Google inteira, e por que essa separação muda o peso do risco. Também vai ver quais formas de uso os termos permitem, quais são proibidas e o que fazer se o seu acesso for suspenso. Ao final, você consegue conferir o seu próprio uso com o texto oficial antes de depender da ferramenta.

## O fato

No fim de novembro de 2026, um desenvolvedor mostrou no X uma conta banida enquanto usava o Antigravity. O caso ganhou força e reapareceu em outros relatos de banimento pela web. Segundo o artigo que cobre o assunto, o motivo do caso específico foi isolado, mas os relatos de banimento apareceram em várias outras partes da internet.

A resposta do Google veio em duas frentes. Primeiro, o Google anunciou que vai ampliar a verificação por SMS para reduzir suspensões de contas Google. Depois, Varun Mohan anunciou que os termos de serviço do Antigravity seriam atualizados para descrever melhor o que é uso aceitável e para tratar dos banimentos de contas Google.

A versão atualizada já está no ar, no endereço https://antigravity.google/terms/. O texto novo reescreve o ponto 6, que trata de suspensão e uso aceito, e é a parte que muda a forma como o banimento atinge quem usa o Antigravity.

## Por que isso importa

![Uma conta Google dá login a vários serviços ao mesmo tempo.](figuras/02-por-que-isso-importa.png)

_Uma conta Google dá login a vários serviços ao mesmo tempo._

Uma conta Google serve de login para vários serviços do Google ao mesmo tempo, como e-mail, documentos e outros produtos. Quando a conta inteira é banida, o efeito se espalha para tudo o que depende dela, e o alcance vai muito além da ferramenta que originou a violação. Esse foi o motivo do susto com o caso viral: uma violação numa ferramenta podia travar o acesso a todo o resto.

Por isso, a atualização dos termos importa mais do que parece. Ela responde à pergunta que quem usa uma ferramenta de IA mais teme fazer: o que acontece com a minha conta se eu violar uma regra? Os termos novos separam o acesso ao app da conta Google como um todo, e é essa separação que o restante desta apostila detalha.

## Verificação por SMS

Além dos termos, o Google anunciou que vai ampliar a verificação por SMS para reduzir suspensões de contas Google. A medida é apresentada como resposta ao problema geral dos banimentos, que vai além do caso do Antigravity.

A verificação por SMS trata de reduzir suspensões em geral. Ela não muda as regras de uso do Antigravity, que continuam definidas no texto dos termos.

## Antes: a regra era ampla

Na versão anterior dos termos, a frase original dizia que violações « may be grounds for suspension or termination of your Antigravity and/or Gemini CLI accounts ». Em português, isso quer dizer que violações podiam ser motivo de suspensão ou encerramento das contas do Antigravity e/ou do Gemini CLI.

O texto não deixava claro até onde o efeito chegava. Quem usava a mesma conta Google para outros serviços não conseguia saber, só pela leitura, se uma violação ficaria restrita à ferramenta ou atingiria o login inteiro. A dúvida tinha base no próprio texto, e foi esse ponto que a atualização tratou.

Fonte: <https://antigravity.google/terms/>

## Depois: a suspensão fica no app

![A regra de violação passou de contas em geral para o acesso ao Antigravity.](figuras/05-depois-a-suspensao-fica-no-app.png)

_A regra de violação passou de contas em geral para o acesso ao Antigravity._

No texto atual, a violação pode resultar em suspensão do acesso ao Antigravity, com um caminho de recurso para reativação. O próprio texto diz que a medida não tem impacto na conta Google mais ampla. A consequência prevista pelos termos, portanto, é a perda do acesso à ferramenta, e não da conta inteira.

Essa separação muda o peso do risco. Antes, a mesma violação podia ser lida como ameaça a tudo o que estava ligado ao login. Agora, a consequência definida nos termos fica dentro do Antigravity, e quem for suspenso tem um caminho formal para pedir a reativação.

Fonte: <https://antigravity.google/terms/>

## Uso permitido

Os termos novos dizem o que pode ser feito com a ferramenta. A regra central é que o harness do Antigravity, que é o conjunto de componentes que organiza o trabalho do agente, pode rodar sem modificações por meio de interfaces suportadas. Os casos abaixo estão expressamente listados como permitidos.

- Rodar o harness sem modificações dentro de interfaces de terceiros, como uma UI que o envolve pelo agent client protocol.
- Chamar o Antigravity como ferramenta ou subagente a partir de outro harness.
- Usar a CLI do Antigravity em modo headless, sem interface gráfica.
- Configurar a ferramenta por meios de customização suportados, como agentes customizados, servidores MCP, skills, rules, hooks, plugins e extensões de prompt suportadas.

Fonte: <https://antigravity.google/terms/>

## Uso proibido

O limite começa quando alguém mexe no que roda por dentro ou leva o acesso para fora do serviço. A lista de condutas proibidas é exemplificativa: o texto diz que inclui, mas não se limita a, os três casos abaixo.

O primeiro caso é o que mais importa para quem integra ferramentas próprias. O harness pode ser chamado pelas interfaces suportadas, mas as credenciais da conta não podem ser levadas para fora do runtime oficial.

- Usar entitlements ou credenciais fornecidos pelo serviço, como tokens OAuth, dentro de software, ferramentas ou serviços de terceiros fora do runtime oficial do Antigravity.
- Modificar ou contornar o runtime do Antigravity, ou transformar o harness em proxy de modelo bruto para um agente externo ou um backend de inferência.
- Compartilhar, agrupar ou revender entitlements individuais entre vários usuários.

Fonte: <https://antigravity.google/terms/>

## Recurso e reativação

![Quem é banido vê o aviso e pode preencher um formulário para pedir a retirada.](figuras/08-recurso-e-reativacao.png)

_Quem é banido vê o aviso e pode preencher um formulário para pedir a retirada._

Quem é suspenso vê uma mensagem na interface explicando a violação identificada. Esse aviso é o ponto de partida, porque diz qual regra foi acionada. Leia com calma e siga o fluxo indicado antes de qualquer outro passo.

O anúncio oficial do fórum de desenvolvedores do Google AI, publicado em 12 de março de 2026, descreve um caminho de remediação para banimentos lançado em 27 de fevereiro. Segundo esse anúncio, o usuário banido vê a mensagem de violação e pode preencher um formulário para pedir a retirada do banimento. O mesmo anúncio diz que uma nova violação depois disso leva a banimento permanente.

Os termos usam a expressão « appeal path for re-enablement », que significa caminho de recurso para reativação. É esse o caminho formal para voltar a usar o Antigravity depois de uma suspensão.

Fonte: <https://discuss.ai.google.dev/t/update-on-antigravity-tos-ban/131424>

## O que muda para você

Para quem programa com o Antigravity, o risco de perder a conta Google inteira diminuiu, de acordo com o texto dos termos. O que continua pesando é a perda do acesso à ferramenta, e evitá-la depende de respeitar o limite entre o uso permitido e o proibido.

Imagine que um programador usa o Antigravity para escrever código e a mesma conta Google para e-mail e documentos. Se o acesso ao app for suspenso por uma violação, a regra nova prevê a suspensão apenas do Antigravity, sem efeito na conta Google mais ampla. O programador perde a ferramenta, mantém o restante e segue o caminho de recurso para voltar a usá-la.

Na prática, vale identificar, antes de instalar uma integração, se ela roda o harness como ele vem ou se usa as credenciais da conta fora dele. É essa diferença que os termos tratam, e é nela que a suspensão pode começar.

## O que fazer hoje

1. Abra https://antigravity.google/terms/ e leia o item 6, que trata de suspensão e uso aceito. Resultado esperado: você sabe quais formas de uso o texto cita como permitidas e como proibidas.
2. Liste as formas em que você usa o Antigravity, como interface de terceiros, subagente, CLI headless ou customização por agentes e servidores MCP. Resultado esperado: cada uso fica classificado como interface suportada ou como uso a revisar.
3. Verifique se alguma ferramenta sua usa tokens ou credenciais do Antigravity fora do runtime oficial. Resultado esperado: se a resposta for sim, você interrompe esse uso antes de continuar com a ferramenta.
4. Baixe ou atualize o app somente pelo site oficial, em https://antigravity.google/download/. Resultado esperado: você usa a versão distribuída pelo próprio Google.
5. Se o seu acesso estiver suspenso, leia a mensagem exibida na interface e siga o fluxo indicado nela. Resultado esperado: você sabe o próximo passo sem depender de relatos de outros usuários.

## O que conferir

Os fatos confirmados são o texto dos termos e o anúncio oficial do fórum. Tirar conclusões sobre os motivos de banimentos individuais é hipótese, e o próprio artigo que cobre o caso não sustenta essa leitura.

Confira a data de cada documento. O anúncio do fórum é de 12 de março de 2026 e trata da onda de banimentos e do caminho de remediação. A atualização dos termos que o caso viral motivou é de novembro de 2026. Os dois fazem parte da mesma história, mas tratam de momentos diferentes.

- Uso de ferramentas de terceiros com o login do Antigravity: o anúncio de 12 de março de 2026 diz que esse uso continua contra os termos. A atualização descrita nesta apostila permite interfaces suportadas, mas proíbe usar credenciais fora do runtime. Antes de usar qualquer integração de terceiros, leia o texto dos termos e confirme em qual dos dois casos ela se encaixa.
- Reincidência: segundo o anúncio do fórum, uma nova violação depois da reativação leva a banimento permanente.
- Revisão humana: se a conta estiver ligada a um trabalho de equipe ou de cliente, decida o uso da ferramenta junto de quem administra a conta, antes de instalar qualquer integração.

## Glossário

- Conta Google: login único que dá acesso a vários serviços do Google.
- Suspensão: bloqueio aplicado por violação dos termos, que pode atingir um serviço específico ou a conta inteira. Nos termos novos, atinge o acesso ao Antigravity.
- Encerramento: fim definitivo da conta ou do acesso, sem volta.
- Harness: conjunto de componentes que organiza o trabalho do agente dentro do Antigravity.
- Runtime: ambiente oficial em que o Antigravity executa o harness.
- Credencial OAuth ou token: chave emitida depois do login, usada por programas para agir em nome da conta.
- Entitlement: direito de uso ligado a um usuário, como o acesso que o serviço libera para a conta.
- Subagente: agente chamado por outro agente para executar uma tarefa específica.
- Modo headless: uso de uma ferramenta sem interface gráfica, por linha de comando ou por programas.
- Servidor MCP: programa que expõe ferramentas e dados para um agente, seguindo o protocolo MCP (Model Context Protocol).
- Agent client protocol: protocolo que liga uma interface de terceiros a um agente.
- Proxy de modelo: programa que apenas repassa pedidos ao modelo de IA, sem a lógica do agente.
- Caminho de recurso ou remediação: processo para contestar uma restrição e pedir a reativação do acesso.
- Verificação por SMS: confirmação de identidade feita com um código enviado ao telefone.

## Para onde ir depois

- Leia o anúncio oficial do fórum de desenvolvedores do Google AI sobre o banimento: https://discuss.ai.google.dev/t/update-on-antigravity-tos-ban/131424
- Acompanhe a página oficial do Antigravity: https://antigravity.google/
- Releia o item 6 dos termos em https://antigravity.google/terms/ antes de montar ou manter qualquer integração com o Antigravity.
- Pratique: liste as ferramentas que usam o Antigravity e classifique cada uma como interface suportada, configuração suportada ou uso a revisar.

Fonte: <https://antigravity.google/>

## Além do vídeo

- Varun Mohan anunciou a atualização dos termos e disse que o texto deixaria mais claro o que é uso aceitável e como os banimentos de contas Google são tratados.
- No anúncio do fórum, o Google informa que usuários afetados pela primeira onda de banimentos por ferramentas de terceiros seriam desbloqueados, como se nunca tivessem sido banidos.
- O anúncio do fórum diz que o Google terá passos claros para restaurar contas restritas no futuro.
- O texto completo dos termos, com a lista de condutas proibidas na redação original, está em https://antigravity.google/terms/ e vale ser lido na íntegra.
