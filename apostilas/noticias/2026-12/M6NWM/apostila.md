# O botão do Claude que pula a tela de cadastro

_2026-12-25 · noticia_

A Anthropic liberou, em beta, a opção de entrar em plugins com a própria conta do Claude: em vez de criar conta em cada serviço, a sua conta do Claude cria o acesso na hora em que o plugin aparece na conversa. Nesta apostila você entende o que é um plugin, onde o desenvolvedor liga esse botão, quais das 22 ferramentas já aceitam a entrada com Claude e quais planos estão cobertos pelo beta. Você também vê o limite do recurso, ele serve para criar conta e fazer login, sem créditos nem consumo do seu plano, e sai com o passo a passo para quem só quer usar e para quem constrói um plugin.

## O fato

A Anthropic passou a permitir que pessoas entrem em plugins usando a própria conta do Claude. A opção está liberada em beta, de acordo com o anúncio publicado em 16 de dezembro de 2026, e serve para duas situações: criar uma conta nova em um plugin ou conectar um plugin ao qual você já tem acesso.

Plugins são as peças que ligam o Claude a apps e ferramentas. É por eles que o Claude consegue trabalhar dentro de um sistema externo, em vez de apenas conversar. Quando o Claude sugere um plugin relevante no meio de uma conversa, uma base de pesquisa para citar fontes, por exemplo —, o usuário novo muitas vezes precisa de uma conta naquele serviço antes de continuar.

O que muda é o ponto de entrada. A sua conta do Claude cria essa conta nova ali mesmo, no momento em que a necessidade aparece, e o plugin abre sem mais um login para você guardar. O anúncio resume o ganho para quem usa em uma frase: um login a menos para administrar, seja criando conta em um app novo, seja conectando um plugin.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## Por que o cadastro era onde o teste morria

Todo teste de ferramenta nova tem um funil: você descobre o produto, sente vontade de usar, e então esbarra em um formulário. E-mail, senha, confirmação, verificação. Para muita gente, essa etapa é onde a curiosidade acaba, não porque o produto é ruim, mas porque o esforço de começar passou a valer mais que o retorno prometido.

Esse é exatamente o ponto que o anúncio mira. O texto da Anthropic diz que, quando o Claude sugere um plugin no momento em que o usuário precisa dele, o passo do cadastro é onde os potenciais novos usuários costumam desistir. Oferecer a conta do Claude como opção de entrada encurta esse trecho do caminho: em vez de dois cadastros (o do Claude e o do plugin), existe um só.

A Anthropic declara que o raciocínio é comercial, não só de conforto. Menos atrito no cadastro significa mais gente provando o produto pela primeira vez e mais gente já com conta nele conseguindo ligar essa conta à sua conta do Claude. Para quem decide se vale a pena integrar o recurso, o argumento é alcance, não estética.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## O que é um plugin e onde esse botão mora

![Do Claude ao app: a opção de entrar com a conta do Claude mora no servidor MCP.](figuras/03-o-que-e-um-plugin-e-onde-esse-botao-mora.png)

_Do Claude ao app: a opção de entrar com a conta do Claude mora no servidor MCP._

Plugin, neste contexto, é a peça que conecta o Claude a um app ou a uma ferramenta concreta. Um plugin de banco de pesquisa dá ao Claude acesso para buscar e citar fontes; um plugin de planilha dá acesso para ler e organizar linhas. Sem plugin, o Claude conversa; com plugin, ele age sobre o sistema de outra pessoa.

A decisão de existence ou não do botão de entrar com a conta do Claude acontece no servidor MCP do plugin. O servidor MCP é a ponte entre o Claude e o sistema daquele app: é ele que traduz o que o Claude quer fazer nos comandos que o app entende. Foi ali que os desenvolvedores passaram a poder adicionar o Claude como opção de entrada.

Isso tem uma consequência prática para quem usa: não existe um botão universal que abre qualquer ferramenta. Cada plugin precisa ter a opção configurada por quem o constrói. Por isso a lista de ferramentas que já aceitam a sua conta do Claude é fechada e vai crescendo, ela mostra quem já fez essa parte do trabalho.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## O que o recurso faz por quem constrói

Do lado do desenvolvedor, o anúncio lista dois efeitos diretos. O primeiro é adquirir usuários novos: tornar o cadastro mais fácil reduz a desistência e permite que pessoas que ainda nunca provaram o produto experimentem na primeira tentativa.

O segundo é conectar quem já tem conta. Usuários que já possuem uma conta no plugin podem vinculá-la à conta do Claude. Ou seja, o recurso não serve só para abrir portas novas; ele também amarra contas existentes em um só acesso, o que costuma ser o caminho mais curto para quem já usa a ferramenta e quer trazê-la para dentro do Claude.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## Além do plugin: a tela de login do app ou do site

A opção não fica presa ao ambiente do Claude. Os desenvolvedores também podem adicionar o Claude como opção de entrada na página de login do próprio app ou do próprio site, aquela tela que ainda pede e-mail e senha. É o mesmo mecanismo, aplicado ao lugar onde o seu cliente já estava travando.

Há um terceiro nível, para produtos mais corporativos. Se os clientes do desenvolvedor usam a Claude Platform, a plataforma da Anthropic para integrar o Claude ao próprio produto, o desenvolvedor pode permitir que organizações elegíveis liguem a própria fatura. Isso trata do caso em que não é uma pessoa criando conta, e sim uma empresa querendo conectar o serviço ao seu contrato.

Para quem consome tecnologia, o valor dessa camada é a previsibilidade: quanto mais cedo um fornecedor oferece a entrada com a sua conta do Claude, menos integração manual existe entre a sua equipe e a ferramenta dele.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## Entrar com Claude e auto-connect trabalham juntos

Entrar com a conta do Claude não substitui o auto-connect, e os dois recursos são apresentados como complementares. O auto-connect é o recurso que deixa administradores de plano Team e Enterprise conectarem plugins para toda a organização de uma vez. Ele resolve o caso coletivo; o entrar com a conta do Claude resolve o caso individual.

Suportar os dois aumenta o alcance do plugin, porqueindividual e organização passam a ter um caminho próprio de conexão: a pessoa entra sozinha pela sua conta do Claude, e a equipe entra conectada pelo administrador. Na prática, um mesmo plugin atende ao usuário avulso e ao time sem exigir dois fluxos diferentes.

Quem administra uma organização deve tratar o auto-connect como o caminho oficial para liberar插件 em massa, e o entrar com a conta do Claude como o atalho para quem quer experimentar por conta própria.

Fonte: <https://claude.com/docs/connectors/building/enterprise-managed-auth>

## Os números

- 22 ferramentas já aceitam a sua conta do Claude para criar acesso ou entrar. É o número de portas que hoje abrem sem cadastro novo, e também o tamanho da lista que ainda pode crescer.
- 2 ferramentas estão por chegar: HubSpot e Plaud. Elas já estão anunciadas como próximas, mas ainda não fazem parte das 22 que funcionam.
- 5 planos estão no beta: Free, Pro, Max, Ultra e Team. É a faixa de assinatura da Anthropic que já tem acesso ao recurso; planos fora dessa lista não aparecem no anúncio.
- 0 créditos e 0 consumo de plano inclusos. Entrar com a conta do Claude serve só para criar conta e fazer login: não traz créditos nem uso da sua assinatura Claude. O que você ganha é acesso rápido, não uso grátis.
- 16 de dezembro de 2026 é a data do anúncio. A partir dela, a disponibilidade é a descrita acima, em beta.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## As ferramentas que já aceitam a sua conta do Claude

A lista que acompanha o anúncio reúne serviços de naturezas bem diferentes: bases de dados, planilhas, edição de vídeo, deploy, monitoramento, automação e construção de sites. Isso importa porque mostra que o recurso não pertence a um nicho técnico, quem não escreve código esbarra nele em um site ou em um app de notas.

- Airtable, Apollo, Clerk, Consensus, Descript, do banco de dados e pesquisa com IA ao monitoramento de erros e edição de vídeo.
- Evernote, Harvest, HyperFrames, Lucid, monday.com, anotações, horas trabalhadas, diagramas e gestão de trabalho.
- Netlify, Runway, Sentry, Supabase, Supermetrics, publicação de sites, geração de vídeo, monitoramento, banco de dados e coleta de dados de marketing.
- Vercel, vidIQ, Webflow, Wix, WordPress.com, deploy, analytics de vídeo e construção de sites.
- Zapier, Zoho, automação entre apps e suíte de negócios.
- HubSpot e Plaud chegam em breve; ainda não estão entre as que já aceitam a sua conta.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## O que muda para você

Imagine que você está escrevendo um texto e precisa de fontes verificáveis. O Claude sugere, no meio da conversa, um plugin de base de pesquisa para citar as referências. No modelo anterior, você parava ali: sem conta naquele serviço, precisava se cadastrar antes de ver se o plugin servia mesmo.

Com a opção liberada, a sua conta do Claude cria o acesso ali mesmo e o plugin abre na hora, no contexto em que você precisava dele. Você testa a ferramenta com o seu trabalho na frente, em vez de abrir uma aba de cadastro sem contexto. Se o resultado for bom, você já tem uma conta ativa; se não for, você não acumulou mais uma senha para administrar.

Imagine também o lado do time: Alguém da equipe quer usar o monday.com e o Wix para uma campanha. Com os dois aceitando a entrada com a conta do Claude, a pessoa passa pelas duas ferramentas no mesmo dia, sem criar duas contas novas. Já num plano Team ou Enterprise, o administrador pode conectar os plugins para todos por auto-connect.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## O que fazer hoje, se você usa o Claude

1. Abra uma das ferramentas da lista, Airtable, Evernote, Zapier, Supabase, entre outras, e vá até a tela de login. Resultado esperado: você vê as formas de acesso que aquele serviço oferece.
2. Procure a opção de entrar com a sua conta do Claude. Resultado esperado: a opção aparece ao lado do e-mail e senha, e o login com a conta do Claude conclui a criação de conta ou a conexão de um plugin que você já tem.
3. Confirme se o seu plano está entre os cinco cobertos pelo beta: Free, Pro, Max, Ultra e Team. Resultado esperado: se estiver, o recurso está disponível para você; se não estiver, ele não aparece para a sua conta.
4. Use a opção para testar uma ferramenta que você só espiava de longe. Resultado esperado: você entra sem criar senha nova e decide depois se aquele cadastro vale a pena.
5. Separe o que o recurso entrega do que ele não entrega. Resultado esperado: você sabe que ganhou acesso rápido, e não créditos nem consumo do plano Claude, o uso dentro da ferramenta segue as regras dela.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## O que fazer hoje, se você constrói um plugin ou um app

1. Crie um app no Claude Console, no endereço platform.claude.com/customers/oauth-apps. Resultado esperado: você tem o app que representa a sua integração e serve de base para a opção de entrar com a conta do Claude.
2. Siga os passos da documentação de entrar com Claude, em platform.claude.com/docs/es/manage-claude/oauth-apps/sign-in-with-claude. Resultado esperado: a configuração da opção de entrada fica pronta conforme o fluxo descrito na documentação.
3. Adicione a opção de entrada no servidor MCP do seu plugin. Resultado esperado: quando o Claude sugerir o plugin no meio da conversa, a conta do Claude resolve o cadastro e o usuário não travou na tela de signup.
4. Ofereça também a opção na página de login do seu app ou site, se fizer sentido para o seu produto. Resultado esperado: o botão aparece onde os seus clientes já entram hoje, e não só dentro do Claude.
5. Se os seus clientes usam a Claude Platform, avalie liberar a ligação de fatura para organizações elegíveis. Resultado esperado: clientes corporativos conseguem conectar o serviço à própria fatura, em vez de criar conta uma a uma.
6. Se você atende planos Team e Enterprise, mantenha o auto-connect habilitado para os administradores da organização. Resultado esperado: a equipe inteira é conectada pelo administrador, enquanto indivíduos entram sozinhar pela conta do Claude.

Fonte: <https://platform.claude.com/docs/es/manage-claude/oauth-apps/sign-in-with-claude>

## O que conferir

- O recurso está em beta. Trate a lista de ferramentas e de planos como o retrato do momento do anúncio: HubSpot e Plaud, por exemplo, estão anunciados como próximos e ainda não estão liberados.
- Entrar com a conta do Claude não inclui créditos nem uso de plano Claude. Ele serve para criação de conta e login. Não espere que a assinatura Claude cubra o consumo dentro da ferramenta conectada.
- A opção depende do desenvolvedor ter ligado o botão no servidor MCP do plugin ou na tela de login do app. HubSpot e Plaud são as próximas ferramentas suportadas.
- O beta cobre Free, Pro, Max, Ultra e Team. O anúncio não estende essa lista a outros planos.
- Não confunda os dois caminhos de conexão: Entrar com a conta do Claude é o fluxo individual; conectar plugins para toda a organização é o auto-connect, feito por administradores de Team e Enterprise.
- A ligação de fatura é condição, não padrão: vale para organizações elegíveis e depende de os clientes do desenvolvedor usarem a Claude Platform.
- Antes de recomendar a ferramenta internamente, confirme o que o seu plano da Anthropic cobre e o que a ferramenta cobra do lado dela. O que o anúncio garante é o acesso, não o uso.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>

## Glossário

- Plugin: Peça que conecta o Claude a um app ou ferramenta, permitindo que ele atue dentro desse sistema em vez de só conversar.
- Servidor MCP: A ponte entre o Claude e o sistema de um app; é onde o desenvolvedor configura a opção de entrar com a conta do Claude.
- Claude Console: O painel onde o desenvolvedor cria o app que habilita a opção de entrar com a conta do Claude.
- Claude Platform: A plataforma da Anthropic para integrar o Claude ao próprio produto; é nela que organizações elegíveis podem ter a fatura ligada.
- Entrar com Claude (sign in with Claude): Opção que usa a conta do Claude para criar conta ou autenticar em um plugin ou app parceiro.
- Auto-connect: Recurso que deixa administradores de Team e Enterprise conectarem plugins para toda a organização de uma vez.
- Beta: A fase em que o recurso está liberado para uso, conforme o anúncio da Anthropic.
- Free, Pro, Max, Ultra e Team: Os cinco planos da Anthropic em que o beta está disponível.

## Para onde ir depois

- Teste a opção de entrar com a sua conta do Claude nas ferramentas da lista que você já consulta, comece pelas que você só espiava de longe, porque uma delas pode entrar na sua rotina ainda esta semana.
- Reveja o seu fluxo de cadastro de ferramentas novas: sempre que surgir um formulário de signup no meio de uma tarefa, procure se existe a alternativa com a conta do Claude.
- Se você trabalha em plano Team ou Enterprise, fale com quem administra sobre o auto-connect e conecte os plugins da equipe de uma vez.
- Se você constrói produto, crie o app no Claude Console e siga a documentação para ligar a opção no seu servidor MCP e na tela de login do seu app.
- Acompanhe a chegada de HubSpot e Plaud à lista, e reavalie a lista de ferramentas liberadas antes de montar um novo fluxo de trabalho.

Fonte: <https://claude.com/es/resources/articles/connect-plugins-with-claude-account>
