# A IA monta seu Pix. Quem autoriza?

_2026-12-25 · noticia_

O Nubank abriu a própria conta para agentes de IA: saldo, movimentações, faturas e limites podem ser consultados dentro de um chat, e o agente chega a montar carrinho e gerar QR Code de Pix para uma compra em loja. Quem manda é o cliente: o pagamento só sai depois de aprovação no app do Nubank, com a senha dele, e dá para fixar um valor máximo por pagamento e por dia e revogar o acesso. Esta apostila explica o que é o protocolo MCP, quais assistentes já podem se conectar, o que cada um pode ler e fazer, quem tem acesso agora e como entrar na lista de espera. No fim, você consegue aplicar a mesma régua, leitura livre de um lado, escrita com confirmação do outro, em qualquer agente que ligue a um dado sensível do seu negócio.

## O fato

Em 14 de dezembro de 2026, o Nubank anunciou o Nubank para IAs: um serviço que conecta a conta do banco a agentes e assistentes externos de inteligência artificial. Na prática, o extrato deixa de ser uma tela dentro do aplicativo e passa a ser assunto de conversa. O agente consegue ler dados da conta e, em uma compra, vai até a geração do QR Code de Pix, mas a ordem final de pagamento continua dentro do banco, com a pessoa da conta.

A ideia cabe numa frase: Conectar a conta ao agente de IA que você já usa. Não é um chat novo do Nubank nem um robô que decide por você. É a sua conta disponível como fonte de dados e como ponto de partida de uma compra, dentro da janela da IA que você preferir. A página oficial do serviço é nu-mcp.nubank.com.br.

A liberação não é para todos. Ela chegou por parte dos clientes Croma e Ultravioleta, com entrada por lista de espera gerenciada pelo próprio Nubank. Conectar uma IA, por sua vez, é gratuito: o que existe é controle de acesso e de limite, não cobrança pelo serviço.

Fonte: <https://nu-mcp.nubank.com.br/>

## Por que isso importa

Até agora, a inteligência artificial que você usava enxergava texto, planilha e documento que você copiou e colou para ela. Cada consulta começava com você transporte de dados para fora do sistema. O Nubank para IAs inverte o caminho: o agente se conecta à origem e consulta o que está lá, sob as regras que o cliente define. Isso muda a conversa de "me manda o extrato" para "compara minhas duas últimas faturas".

O ponto que torna o anúncio relevante para qualquer pessoa que trabalha com tecnologia não é o banco em si, e sim o desenho. Um banco grande deixou explícita uma fronteira: leitura liberada, escrita protegida. O agente consulta saldo e histórico livremente; para mexer no dinheiro, existe uma etapa que só acontece no aplicativo, com senha do titular. Essa separação é o modelo que o resto dos serviços tende a copiar, e que serve de régua para qualquer integração entre IA e dado sensível.

Também importa quem decide. O anúncio trata de a IA propor e o cliente autorizar, e não de a IA agir sozinha. Essa é a diferença entre um assistente que economiza tempo e um assistente que cria risco. Quando você ler "a IA faz o Pix", leia junto "a IA prepara o Pix e você aprova", a segunda metade é o que existe de fato no serviço.

Fonte: <https://nu-mcp.nubank.com.br/>

## O que é MCP e onde fica o servidor do Nubank

MCP significa Model Context Protocol, um protocolo usado para conectar serviços externos a ferramentas de IA. A analogia que funciona é a de uma tomada: em vez de cada serviço escrever um adapter exclusivo para cada assistente, o serviço publica um ponto de acesso padronizado e qualquer ferramenta compatível com o padrão consegue conversar com ele. A documentação oficial do protocolo está em modelcontextprotocol.io.

O Nubank publica o seu próprio servidor MCP, no endereço abaixo. É esse endpoint que o assistente usa para buscar as informações da conta. Guardar o endereço é útil porque ele mostra onde o serviço realmente mora: num servidor público com padrão aberto, ao qual diferentes assistentes se conectam, disponível para além de um único aplicativo de chat.

Entender essa camada explica duas coisas do anúncio. A primeira: por que o mesmo dado aparece na janela que você escolher, sem portal separado, o dado não pertence ao chat, ele pertence ao servidor. A segunda: por que o recurso não está preso ao ChatGPT. Qualquer IA compatível com o padrão MCP pode funcionar, incluindo Claude, Grok Bot e Cursor, como o próprio banco descreve.

- Servidor MCP do Nubank: O endereço que o agente consulta para obter os dados da conta.
- Padrão MCP: Especificação aberta que descreve como um serviço expõe suas informações a ferramentas de IA; quem fala o padrão consegue se conectar.
- Consequência prática: Trocar de assistente não significa perder o acesso à conta, porque o ponto de conexão é o mesmo.

```
mcp.nubank.com.br/mcp
```

Fonte: <https://modelcontextprotocol.io>

## Os assistentes que já podem se conectar

![Os cinco assistentes listados na página oficial se conectam ao servidor MCP do Nubank.](figuras/04-os-assistentes-que-ja-podem-se-conectar.png)

_Os cinco assistentes listados na página oficial se conectam ao servidor MCP do Nubank._

A página oficial lista os assistentes que já podem se conectar ao serviço: ChatGPT, Claude, Grok Bot, Instinct e Cursor. Cada um tem uma forma de conexão própria. No ChatGPT, o Nubank aparece como plugin. No Claude, a conexão é feita como conector personalizado. Nos demais, o caminho é a mesma lógica: apontar a ferramenta para o servidor MCP do banco.

Esse detalhe de formato importa no dia a dia. Um plugin e um conector personalizado são configurados em lugares diferentes e podem pedir passos diferentes dentro do aplicativo. Se você procurar apenas pelo nome do serviço no menu de plugins e não encontrar, a conexão pode estar sob outra categoria, como acontece no Claude.

Vale registrar o que o padrão permite e o que ele não garante. "Qualquer IA compatível com MCP pode funcionar" quer dizer que o protocolo aceita a conexão, não que o serviço foi liberado para o seu caso. A liberação continua sendo do Nubank, por nível de cliente e por lista de espera.

- ChatGPT: Conexão por plugin do Nubank.
- Claude: Conexão por conector personalizado.
- Grok Bot, Instinct e Cursor: Assistentes que a página oficial lista entre os que podem se conectar.
- Regra geral: Como o serviço fala o padrão MCP, o limite técnico é a compatibilidade da ferramenta, e o limite de uso é a liberação do banco.

Fonte: <https://nu-mcp.nubank.com.br/>

## O que o agente pode ler

O primeiro bloco do serviço é de leitura, não de gasto. Depois de conectar, o agente acompanha saldos, limites e movimentações. Ele acessa o Resumo Financeiro do Nubank na própria conversa, consegue comparar faturas e agrupar gastos por categoria. É esse bloco que responde perguntas que antes exigiam abrir o app, procurar a tela certa e depois levar o número para fora.

A segunda metade da frase é a que protege você: quem escolhe o que abre é você. Na conexão, o cliente decide quais dados ficam disponíveis, saldo, movimentações, faturas, compras e limites do cartão. O acesso é uma lista que você monta, com a parte que quiser liberar. "Movimentações" inclui entradas e saídas, por isso a escolha do que compartilhar é parte da configuração e não um detalhe de privacidade posterior.

Exemplo: Imagine que você quer usar a IA para organizar o orçamento do mês, mas não quer expor o histórico de compras. Você conecta liberando saldo e movimentações e deixa faturas e compras fora. O agente continua útil para acompanhar o fluxo do mês, e os dados que você não abriu simplesmente não entram na conversa.

- Acompanhar saldos, limites e movimentações da conta.
- Acessar o Resumo Financeiro do Nubank pela conversa com a IA.
- Comparar faturas.
- Agrupar gastos por categorias.
- Escolher, na conexão, quais dados abrem: Saldo, movimentações, faturas, compras e limites do cartão.

Fonte: <https://nu-mcp.nubank.com.br/>

## A parte que gasta dinheiro

Depois da leitura, chega a etapa que envolve pagamento. O agente pesquisa o produto, monta o carrinho e gera o QR Code de Pix para a compra na loja. Esse é o alcance da ação: pagamento por Pix de uma compra em loja online. O agente não manda Pix para qualquer pessoa, não paga com cartão e não pede empréstimo, três coisas que seria natural temer em uma IA ligada à conta e que o serviço deixa fora de cena.

A decisão final é sempre do cliente. Cada pagamento só sai depois que você aprova no app do Nubank, com a sua senha. O carrinho criado na conversa não é uma ordem executada: ele é uma proposta que espera uma confirmação humana no aplicativo. Traduzindo, o chat conversa e o banco autoriza.

Essa arquitetura tem um nome prático: A ação de alto risco acontece fora da conversa, em um ambiente onde só o titular está. É o mesmo raciocínio que você aplicaria a qualquer agente que escreva em sistemas importantes, a IA prepara, a origem confirma. Nenhuma ordem de pagamento saindo só do chat.

- Pesquisar produtos a partir da conversa.
- Montar o carrinho.
- Gerar o QR Code de Pix para pagamento da compra na loja.
- Aprovar o pagamento no app do Nubank, com a senha do titular, para que o dinheiro saia.
- Fora do alcance do agente: Pix para qualquer pessoa, pagamento com cartão e pedido de empréstimo.

Fonte: <https://nu-mcp.nubank.com.br/>

## Limite de gastos e revogação do acesso

Ao conectar, você define um valor máximo por pagamento e por dia. Os dois números cumpem papéis diferentes: o teto por pagamento limita o estrago de uma única ação errada, e o teto diário limita o somatório de várias ações em sequência. Ter os dois é mais defensável do que ter só um, porque cobre o caso em que o problema não é um erro grande, e sim muitos erros pequenos.

O limite pode ser alterado no aplicativo, e o acesso pode ser revogado a qualquer momento, também pelo app. Isso significa que a conexão não é uma porta aberta sem saída: se você desconfiar de algo ou simplesmente não quiser mais usar a IA com a sua conta, o corte é seu e imediato.

E aqui está o ponto que mais se perde na leitura do anúncio: o limite não substitui a aprovação de cada pagamento. Ele é uma segunda camada, não uma autorização automática. Mesmo com teto alto, cada pagamento continua precisando da sua confirmação no app. Um agente que respeita o limite ainda depende de você para mover dinheiro.

- Valor máximo por pagamento: Definido por você na conexão.
- Valor máximo por dia: Definido por você na conexão, cobre o somatório das ações do dia.
- Alteração do limite: Feita no aplicativo do Nubank.
- Revogação do acesso: Pode ser feita a qualquer momento no aplicativo.
- O limite é trava de magnitude, não substituto de aprovação individual.

Fonte: <https://nu-mcp.nubank.com.br/>

## Quem pode usar agora e como entra na lista de espera

O serviço começou a ser liberado de forma gradual, por parte dos clientes dos níveis Nubank Croma e Nubank Ultravioleta. "Por parte" é a expressão importante: não há confirmação de que todos os clientes desses níveis tenham acesso. Para quem está fora, o caminho é a lista de espera, e ela é do Nubank, não do ChatGPT.

Isso explica uma situação que confunde muita gente: o conector do banco já pode aparecer no seu aplicativo de chat mesmo sem nada liberado para você. A presença do conector na lista de ferramentas não é a mesma coisa que ter a conexão ativa. O que decide é a liberação do banco.

Existem dois caminhos para entrar na fila. Um é dentro do próprio aplicativo do Nubank, pelo botão de lista de espera. O outro é pela página oficial do serviço, onde você lê o QR Code com a câmera do celular, faz login e confirma. Os dois terminam no mesmo lugar: seu nome na fila de espera do Nubank.

- Abrir o aplicativo do Nubank e usar o botão "Entrar na lista de espera".
- Ou acessar a página oficial do serviço, nu-mcp.nubank.com.br.
- Na página, ler o QR Code exibido com o aplicativo do banco.
- Fazer login e confirmar a entrada na lista de espera.
- Resultado esperado: Sua solicitação registrada no Nubank; a liberação continua gradual, por parte dos clientes Croma e Ultravioleta.
- Conectar uma IA ao serviço é gratuito.

Fonte: <https://nu-mcp.nubank.com.br/>

## Os números

- 14/12/2026: data do anúncio do serviço. Serve para situar a novidade no tempo e não para estimar prazo de liberação para novos clientes.
- 15/12/2026: data em que a notícia foi publicada pela imprensa especializada. É o dia em que a informação chegou ao público, não o dia do anúncio.
- Pode ser usado em qualquer agente de IA, incluindo ChatGPT, Grok Bot e Cursor. São só exemplos, não a lista de quem já está liberado.
- 2 níveis de cliente citados na liberação inicial: Croma e Ultravioleta. E a liberação é por parte deles, não para todos os clientes desses níveis.
- 0 custo: conectar uma IA ao serviço é gratuito.
- 2 tetos de gasto configuráveis: valor máximo por pagamento e valor máximo por dia.
- 1 servidor MCP: mcp.nubank.com.br/mcp, o ponto único que os assistentes consultam.

Fonte: <https://nu-mcp.nubank.com.br/>

## O que muda para você

Muda a distância entre a pergunta e o dado. Perguntas que antes dependiam de você abrir o app, achar a tela do resumo, exportar ou copiar valores e depois levar tudo até a IA passam a ser respondidas dentro da conversa. Comparações que exigiam planilha, fatura deste mês contra a do mês passado, gasto agrupado por categoria, viram pedidos diretos ao agente, com ele buscando a origem.

Muda também onde você gasta tempo de configuração. Vale decidir antes de conectar quais dados abrem e quais tetos de gasto usar, porque essas escolhas fazem parte do valor do serviço. Uma conexão que abre compras e limites do cartão sem teto definido é uma configuração diferente de uma conexão que abre só saldo e movimentações.

Exemplo: Imagine que você precisa responder a um cliente se um pagamento caiu. Em vez de abrir o app, procurar a movimentação e digitar o valor na mensagem, você pergunta ao agente, ele consulta as movimentações que você liberou e responde na conversa. O dinheiro não se moveu em nenhum momento, o ganho foi de leitura.

Fonte: <https://nu-mcp.nubank.com.br/>

## O que fazer hoje

1. Acesse a página oficial do serviço em nu-mcp.nubank.com.br e leia o que ela descreve sobre a conexão, os assistentes compatíveis e a lista de espera. Resultado esperado: você sabe se o seu caso está na lista de liberação inicial e qual assistente usar.
2. Se quiser entrar na fila, abra o aplicativo do Nubank e toque no botão "Entrar na lista de espera", ou use o caminho da página oficial com QR Code, login e confirmação. Resultado esperado: solicitação registrada no Nubank.
3. Antes de conectar, escreva em um papel quais dados você quer abrir entre saldo, movimentações, faturas, compras e limites do cartão. Resultado esperado: uma lista decidida, para não configurar por impulso.
4. Defina os dois tetos na conexão: Valor máximo por pagamento e valor máximo por dia. Resultado esperado: limites registrados, com você sabendo onde alterá-los depois, que é no aplicativo.
5. Depois de conectado, faça primeiro perguntas de leitura, como comparar faturas ou agrupar gastos por categoria. Resultado esperado: você confirma que o agente responde com os dados que você abriu, sem nenhuma ordem de pagamento no meio.
6. Se testar uma compra, acompanhe até o fim no aplicativo e aprove ou recuse o pagamento lá. Resultado esperado: você vê com os próprios olhos que o carrinho da conversa não sai sem a sua aprovação com senha.

Fonte: <https://nu-mcp.nubank.com.br/>

## O que conferir

- Presença de conector não é liberação: O conector pode aparecer no seu aplicativo de chat sem que nada esteja liberado para você. A lista de espera é do Nubank.
- Liberação é parcial: Mesmo entre clientes Croma e Ultravioleta, a informação é de liberação por parte deles. Não dá para concluir que todo cliente de um desses níveis tem acesso.
- Não há prazo público de espera na descrição do serviço. O número de pessoas liberadas e o tempo de fila também não são dados conhecidos, não trate a existência do conector como promessa de acesso imediato.
- O alcance do pagamento é estreito: O agente gera QR Code de Pix para compra em loja. Ele não manda Pix para qualquer pessoa, não paga com cartão e não pede empréstimo.
- O limite não substitui aprovação: Mesmo com teto configurado, cada pagamento depende de você aprovar no app com a senha.
- O que abre na conexão é escolha sua: Saldo, movimentações, faturas, compras e limites do cartão. Revise essa lista antes de conectar, porque dado não aberto não entra na conversa.
- Saída existe: O acesso pode ser revogado a qualquer momento no aplicativo, e os tetos podem ser alterados por lá.
- Padrão MCP não é contrato de confiança: Falar o protocolo significa que a conexão é tecnicamente possível; a autorização continua sendo sua e do banco.
- O mesmo desenho vale para o trabalho: Se você liga um agente a um sistema que move dinheiro, apaga registro ou fala com cliente, o passo que executa precisa de confirmação na origem, com limite e com revogação previstos.

Fonte: <https://nu-mcp.nubank.com.br/>

## Glossário

- MCP (Model Context Protocol): Protocolo usado para conectar serviços externos a ferramentas de IA; funciona como uma tomada padronizada.
- Servidor MCP: Ponto de acesso que um serviço publica para que assistentes o consultem; no Nubank é mcp.nubank.com.br/mcp.
- Agente de IA: Programa que conversa e executa tarefas usando uma IA, como ChatGPT, Grok Bot e Cursor.
- Plugin: Forma de adicionar uma função externa dentro de um assistente; é assim que o Nubank aparece no ChatGPT.
- Conector personalizado: Conexão feita pelo próprio usuário com um serviço externo dentro de um assistente.
- Revogar o acesso: Cortar a conexão entre a conta e a agente de IA; no Nubank, feito no aplicativo.
- Resumo Financeiro: Visão do financeiro da conta que o agente consegue acessar dentro da conversa.
- QR Code de Pix: Código que representa o pagamento de uma compra e é lido para pagar pelo aplicativo do banco.
- Nubank Croma e Nubank Ultravioleta: Níveis de cliente citados na liberação inicial do serviço.
- Lista de espera: Fila de clientes que querem acesso, gerenciada pelo Nubank.

Fonte: <https://nu-mcp.nubank.com.br/>

## Para onde ir depois

O próximo passo é prático: Entrar na lista de espera do Nubank pela página oficial ou pelo botão no aplicativo, e enquanto espera, fazer o mapa dos seus próprios agentes. Liste o que cada um lê sozinho e o que exige confirmação de gente, isso vale para faturamento, para relatório e para a mensagem que chega no seu cliente.

Para praticar, use a régua do serviço como modelo: leitura livre de um lado, escrita com confirmação do outro, limite por ação e por dia, e acesso que você pode revogar. Um banco grande acabou de desenhar essa linha; copiar o desenho é o caminho mais curto para liberar a IA no trabalho sem perder o controle.

- Entrar na lista de espera em nu-mcp.nubank.com.br ou pelo botão no app do Nubank.
- Definir, antes de conectar, quais dados abrem e quais tetos usar.
- Mapa dos agentes: O que cada um consulta sozinho e o que precisa de aprovação humana.
- Aplicar a mesma régua aos processos que envolvem dinheiro, exclusão de registro e contato com cliente.
- Quando o acesso chegar, começar pelas consultas de leitura e deixar a primeira compra para um dia em que você possa conferir a aprovação no app.

Fonte: <https://nu-mcp.nubank.com.br/>

## Além do vídeo

- A integração apareceu inicialmente no ChatGPT; pode ser usada em qualquer agente de IA, incluindo Grok Bot e Cursor.
- O objetivo declarado do serviço é conectar as contas e trazer mais um canal para receber insights financeiros.
- O agente de IA precisa ser aprovado para funcionar, além da aprovação individual de cada carrinho.
- Confirmar transferências via Pix aparece entre as ações listadas para depois da conexão.
- No mesmo dia do anúncio, o BTG Pactual anunciou integração de IA na conta, mas apenas para consulta, segundo resumo da imprensa internacional sobre a notícia.
