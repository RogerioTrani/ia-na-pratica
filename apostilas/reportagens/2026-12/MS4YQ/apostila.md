# Convex reúne três peças do back-end no plano grátis

_2026-12-31 · reportagem_

Um app que divide a conta pela foto da notinha precisa de cinco peças para existir: site, back-end, login, métricas e armazenamento. Esta apostila percorre uma peça de cada vez, Cloudflare Pages, Convex, BetterAuth, PostHog e Cloudflare R2, explicando o que cada serviço faz, por que ele entra naquele ponto da stack e até onde vai o plano grátis. Depois da leitura, você consegue escolher o serviço de cada função, montar a ordem de montagem e saber onde a conta começa a aparecer. Cada limite tem o seu número, e há um fluxo pronto para praticar: fazer duas telas mostrarem a mesma informação ao mesmo tempo, no plano grátis do Convex.

## Como usar esta lista

A lista cobre cinco serviços, e cada um ocupa uma função diferente de um app que já está no ar. O caso usado do começo ao fim é pequeno: um app que divide a conta pela foto da notinha e precisa mostrar a mesma divisão para todo mundo que está na mesa. Para esse app funcionar, entram um site que as pessoas abrem, um back-end que guarda os dados e avisa quando algo muda, um login que diz quem está ali, uma camada de métricas que explica como o app é usado e um lugar para guardar as fotos.

O que os cinco têm em comum é um plano grátis que cobre uma faixa de uso real de teste. Cloudflare Pages libera 500 builds por mês, Convex libera 1 milhão de chamadas de função e meio giga de dados, PostHog libera o primeiro milhão de eventos mensais e Cloudflare R2 libera 10 gigas de arquivos sem cobrar pelos downloads. O BetterAuth é o caso diferente da lista: gratuito e de código aberto, ele roda dentro do seu próprio app, então não tem plano para contratar.

Essa montagem serve para quem tem um app pronto ou quase pronto e precisa decidir onde colocar cada pedaço dele. A leitura útil é em duas passadas: numa você identifica qual função ainda está sem serviço, na outra você compara os limites e vê onde seu uso atual cabe.

Ao final da lista você sabe dizer qual serviço resolve qual função, o que cada um cobra quando o limite passa, como a sincronização entre dois celulares acontece e qual fluxo pequeno vale a pena rodar para conferir tudo isso na prática.

## As cinco peças e a ordem da montagem

![A ordem da montagem: começa pelo site e termina no lugar onde as fotos ficam guardadas.](figuras/02-as-cinco-pecas-e-a-ordem-da-montagem.png)

_A ordem da montagem: começa pelo site e termina no lugar onde as fotos ficam guardadas._

A montagem segue a ordem em que o vídeo apresenta as peças: começa pelo site e termina no armazenamento das fotos.

O site vem primeiro porque ele é o endereço que as pessoas abrem: sem página publicada, não há onde mostrar a tela que o back-end alimenta. O back-end vem em seguida porque é ele que guarda a divisão da conta e avisa os outros celulares quando ela muda. O login entra depois, quando já existe algo para proteger: sem dados próprios, identificar quem entra não muda nada. As métricas vêm a seguir, porque só fazem sentido com gente usando a tela. O armazenamento fecha o caminho, no ponto exato onde os arquivos do app são depositados.

Guardar esse mapa na cabeça ajuda em qualquer outro app, não só no da notinha. Quando algo quebra, a pergunta certa é em qual das cinco peças o problema mora, e a resposta costuma apontar o serviço onde procurar.

## Por onde começar

1. Publique primeiro o site no Cloudflare Pages, mandando o código para o GitHub. Resultado esperado: uma página no ar na rede da Cloudflare a cada mudança enviada, dentro dos 500 builds do plano grátis.
2. Em seguida, monte o back-end no Convex, que reúne servidor para as chamadas, banco de dados e sincronização da tela no mesmo serviço. Resultado esperado: a foto da notinha muda a divisão nos outros celulares na hora.
3. Depois escreva o login no seu app com o BetterAuth, cobrindo entrada por e-mail, por Google e verificação em duas etapas. Resultado esperado: os usuários ficam no seu banco de dados, e não no de outra empresa.
4. Com acesso e dados funcionando, ligue o PostHog para ver onde as pessoas desistem, assistir às sessões gravadas e receber aviso quando algo quebra. Resultado esperado: o primeiro milhão de eventos do mês cabe no plano grátis.
5. No último passo, envie as fotos para o Cloudflare R2. Resultado esperado: 10 gigas de arquivos guardados, sem cobrança pelos downloads.
6. Ao terminar os cinco, confira o limite de cada plano antes de convidar mais gente. Resultado esperado: você sabe qual peça estoura primeiro no seu uso.

## Cloudflare Pages

O Cloudflare Pages é a peça que coloca o site no ar na rede global da Cloudflare. O movimento seu acontece no GitHub: você manda o código para lá, e o Pages faz o build e publica a página. Cada build corresponde a uma mudança que entra no ar, então o ciclo de publicar e corrigir fica curto.

Ele resolve a pergunta de onde o site fica no ar, a primeira que sobra para quem acabou de criar um app.

Escolha o Pages quando o site muda com frequência, caso de app em construção, em que cada correção precisa chegar ao ar sem cerimônia. O plano grátis cobre 500 builds por mês, número que cabe em várias publicações por dia.

O limite é de builds, e não de visitas. Ele não diz nada sobre quantas pessoas abrem a página nem sobre o tamanho das páginas publicadas, e a contagem é mensal: os builds voltam a zero no mês seguinte.

- Tecnologia: Build automático a partir do código enviado ao GitHub, com publicação na rede da Cloudflare.
- Cota do plano grátis: 500 builds por mês, cada um colocando uma mudança no ar.
- Como começar: Enviar o código do site para o GitHub e deixar o Pages construir e publicar.
- Endereço: Pages.cloudflare.com

Fonte: <https://pages.cloudflare.com/>

## Convex

![O Convex reúne no mesmo serviço: servidor para as chamadas, banco de dados e sincronização](figuras/05-convex.png)

_O Convex reúne no mesmo serviço: servidor para as chamadas, banco de dados e sincronização_

O back-end guarda os dados e avisa quando algo muda. No arranjo de sempre, isso envolve três lugares separados: um servidor para as chamadas do app, um banco de dados e um serviço de sincronização. O Convex reúne as três funções no mesmo serviço.

A consequência aparece direto na tela de quem usa. Seu amigo tira a foto da notinha, o Convex recebe o registro, guarda a divisão e entrega a mudança para os outros celulares sem que ninguém recarregue a página. É isso que faz duas pessoas verem a mesma informação ao mesmo tempo.

Escolha o Convex quando o seu app precisa dessa atualização viva entre vários usuários ao mesmo tempo, porque é aí que a montagem em três serviços separados pesa: você passaria a contratar, configurar e pagar por três peças para obter um comportamento que ele entrega numa só.

O plano grátis inclui 1 milhão de chamadas de função por mês e meio giga de dados. Chamada de função é cada vez que o app aciona o back-end, e meio giga é o volume de dados que fica no serviço, 0,5 GB. Os dois números medem coisas diferentes, e nenhum dos dois informa quantos usuários cabem no app: um app com dez pessoas que atualizam a tela o tempo todo pode gastar mais chamadas que um com cem que abrem pouco.

- Tecnologia: Servidor, banco de dados e sincronização da tela reunidos em um único serviço.
- Cota do plano grátis: 1 milhão de chamadas de função por mês.
- Cota do plano grátis: Meio giga de dados.
- Como começar: Escolher um caso em que duas pessoas precisam ver a mesma informação ao mesmo tempo e rodar só esse pedaço no plano grátis.

Fonte: <https://www.convex.dev/>

## BetterAuth

O BetterAuth é um projeto gratuito e de código aberto que roda dentro do próprio app, em vez de funcionar como serviço externo. Ele cobre entrada por e-mail, por Google e verificação em duas etapas, tudo escrito no seu código.

A consequência dessa escolha é direta: os seus usuários ficam no seu banco de dados, e não no de outra empresa. Os dados de conta e acesso continuam no lugar onde seus outros dados já estão, e a relação com eles deixa de depender de um contrato de terceiro.

Escolha o BetterAuth quando você quer escrever o login no seu projeto e manter a base de usuários com você. O repositório descreve o projeto como um framework de autenticação e autorização agnóstico de framework para TypeScript, com um ecossistema de plugins para recursos avançados; entre eles, o texto cita 2FA e suporte multi-tenant.

Ser código aberto tem um efeito de leitura: dá para abrir o código-fonte e conferir o comportamento em vez de aceitar o que a interface mostra. O repositório traz o projeto sob a MIT License e orienta que vulnerabilidade de segurança seja reportada pelos Security Advisories do GitHub.

Como o BetterAuth roda dentro do seu app, o login fica no seu código, e a manutenção tende a ficar com você.

- Tecnologia: Framework de autenticação e autorização em TypeScript, agnóstico de framework, com ecossistema de plugins.
- Recursos citados: Entrada por e-mail, entrada por Google e verificação em duas etapas, no seu código.
- Requisito de linguagem: TypeScript, segundo a descrição do repositório.
- Licença: MIT.
- Como começar: Escrever o login dentro do app e manter os usuários no seu banco de dados.
- Endereços: Better-auth.com e github.com/better-auth/better-auth

Fonte: <https://github.com/better-auth/better-auth>

## PostHog

O PostHog cuida das métricas e responde a uma pergunta que nenhuma das peças anteriores responde: o que as pessoas fazem dentro do app. Ele mostra onde as pessoas desistem do caminho e grava sessões reais, o que permite ver o ponto em que alguém travou.

As gravações são registros de sessões reais de uso, e não a estatística agregada. Numa agregação você vê que muita gente parou na tela da foto; na gravação você vê a pessoa tentando, desistindo e fechando.

O serviço também envia um aviso quando algo quebra. É a peça que faz diferença quando o app já tem gente usando e você não está olhando para a tela no momento do erro.

Escolha o PostHog quando a dúvida do time deixou de ser se o app funciona e passou a ser por que as pessoas param no meio do caminho. O primeiro milhão de eventos por mês é grátis.

Evento é cada registro que o app manda, como um clique ou uma tela aberta. Um clique conta, a tela que ele abre conta, a tela seguinte conta. Um app com poucos usuários pode gerar muitos eventos, e o limite não diz quantas pessoas você pode medir.

- Tecnologia: Registro de eventos, gravação de sessões reais e aviso de quebra.
- Cota do plano grátis: O primeiro milhão de eventos por mês.
- Como começar: Ligar o registro de eventos nas telas onde você já sabe que alguém pode desistir.
- Endereço: Posthog.com

Fonte: <https://posthog.com/>

## Cloudflare R2

![O plano grátis do R2 oferece 10 gigas, e a conta fica presa ao espaço guardado.](figuras/08-cloudflare-r2.png)

_O plano grátis do R2 oferece 10 gigas, e a conta fica presa ao espaço guardado._

O Cloudflare R2 é o armazenamento de arquivos da Cloudflare, e é nele que as fotos das notinhas ficam. Cada imagem que alguém tira no app vai para lá, e os outros celulares buscam a imagem a partir desse depósito.

O plano grátis oferece 10 gigas, e o serviço não cobra pelos downloads dessas fotos. A conta, nesse desenho, fica presa ao espaço guardado, e não ao número de vezes que cada arquivo é baixado.

Essa diferença aparece justamente num app de foto. Um mesmo arquivo pode ser aberto por dez pessoas em três celulares diferentes, e cada leitura seria um download. Cobrar por download é o que costuma transformar um app pequeno em uma conta grande.

Escolha o R2 quando o volume do app está em arquivos que as pessoas baixam repetidamente, como imagens. Os 10 gigas são espaço guardado: eles não dizem quantas fotos cabem, porque isso depende do tamanho de cada arquivo.

O R2 entra nesta stack porque oferece 10 gigas grátis e não cobra pelos downloads. Tecnologia: Armazenamento de arquivos da Cloudflare, a mesma empresa que publica o site pelo Pages.

- Tecnologia: Armazenamento de arquivos da Cloudflare, a mesma empresa que publica o site pelo Pages.
- Cota do plano grátis: 10 gigas de arquivos.
- Cobrança: Downloads não são cobrados.
- Como começar: Enviar cada foto da notinha para o R2 no momento em que ela entra no app.
- Endereço: Developers.cloudflare.com/r2

Fonte: <https://developers.cloudflare.com/r2/>

## Onde cada plano para

Os cinco serviços formam uma stack que pode custar zero por mês, e cada um tem uma cota diferente. Vale guardar os números em ordem de função, porque eles respondem perguntas diferentes: o Pages fala de publicações, o Convex de chamadas e de volume guardado, o PostHog de eventos registrados e o R2 de espaço para arquivos.

Todos são planos grátis com limite, e o uso acima deles passa a ser cobrado. Nenhum dos números serve para estimar quantos usuários o app suporta: eles medem trabalho do serviço, e não gente na porta. A leitura honesta é comparar seu uso atual com a cota e descobrir qual peça fica pequena primeiro.

Um detalhe da comparação está na unidade. 500 builds é uma contagem de publicaões do site, 1 milhão de chamadas de função e 1 milhão de eventos são contagens de uso, e meio giga e 10 gigas são volume guardado. Somar essas cifras não produz nada útil, porque cada uma cresce por um motivo diferente.

- Cloudflare Pages: 500 builds por mês. Cada build é uma mudança publicada no site.
- Convex: 1 milhão de chamadas de função por mês, uma chamada para cada vez que o app aciona o back-end.
- Convex: Meio giga de dados, ou 0,5 GB guardados no serviço.
- BetterAuth: Roda dentro do seu próprio app e no seu banco de dados, portanto o consumo fica na sua infraestrutura.
- PostHog: O primeiro milhão de eventos mensais, um evento para cada registro do app.
- Cloudflare R2: 10 gigas de arquivos, com downloads não cobrados.
- Regra comum: São planos grátis com limite, e o uso acima deles passa a ser cobrado.

## Como a stack aparece num caso concreto

Imagine que a mesma montagem recebe outro caso: uma fila de pedidos de uma lanchonete, um cardápio que muda ou uma lista de mercado dividida entre duas pessoas. A lista de itens fica no Convex, o cardápio é a página publicada no Pages, o cliente da fila é o usuário do BetterAuth, o passo em que ele desiste é o evento do PostHog e a foto do cardápio riscado é o arquivo no R2.

Num cenário assim, com o app no ar e duas pessoas usando ao mesmo tempo, o caminho de uma mudança é este: a foto da notinha entra no app, vai para o Cloudflare R2 e é registrada no Convex, que recalcula a divisão; o Convex entrega a mudança para a tela de todos, e o Pages é a rede por onde cada pessoa abriu a página; o BetterAuth sabe quem está em cada sessão, e o PostHog mostra se alguém travou no caminho.

Nenhum passo dessa corrente precisa de plano pago. Cada peça está dentro da própria cota: uma foto guardada, meia dúzia de chamadas de função, alguns eventos.

O exercício que sobra é justamente o mais fácil de conferir. Coloque esse fluxo para rodar com Convex e acompanhe a atualização em outro celular, sem recarregar a tela.

## Cuidados

Antes de confiar que a stack vai custar zero, tenha claro o que é fato e o que depende do seu uso. Os números das cotas vêm dos planos e das páginas oficiais de cada serviço. A conclusão de que o app inteiro sai de graça é uma montagem: ela vale enquanto os cinco serviços estiverem dentro da cota ao mesmo tempo, e cada um tem cota própria.

Cada peça tem um tipo de limite, e o que estoura primeiro depende do comportamento do app, e não do número sozinho. Um app que muda de código todo dia consome builds do Pages; um app muito sincronizado consome chamadas de função do Convex; um app que registra tela a cada toque consome eventos do PostHog.

Fato, na lista: cada serviço cobre a função descrita e o plano grátis tem a cota indicada, com cobrança acima dela. Depende do seu caso: qual cota você atinge primeiro, quanto custa o excedente e como as peças conversam entre si.

- Cada serviço tem um tipo de limite: build no Pages, chamada de função e dados no Convex, evento no PostHog, gigas de arquivo no R2. Os números não são comparáveis entre si.
- São planos grátis com limite, e o uso acima deles passa a ser cobrado.
- Os builds do Pages (500) e os eventos do PostHog (1 milhão) são contados por mês; cada serviço tem seu próprio limite.
- No BetterAuth, o login fica no seu código: você mantém a implementação, e os usuários ficam no seu banco de dados, o que desloca para você a responsabilidade sobre essa base.
- O repositório do BetterAuth declara o projeto sob a MIT License e pede que vulnerabilidade de segurança seja reportada pelos Security Advisories do GitHub.
- O BetterAuth roda dentro do seu próprio app, e os usuários ficam no seu banco de dados.
- Os 10 gigas do R2 são espaço guardado; o número não informa quantas fotos cabem, porque cada arquivo tem um tamanho.
- As sessões gravadas do PostHog registram pessoas reais usando o app, e por isso mexem com dados de quem usa.
- Nenhum número desta lista é preço final: os preços de excedente ficam fora dela, e a stack só custa zero enquanto estiver dentro das cotas.
- Os endereços oficiais de cada serviço estão nas seções; conferir a cota na página do plano antes de montar é o único jeito de saber se o número ainda vale para você.

## Glossário

- Build: O processo de transformar o código que está no GitHub em site publicado. Cada build no Pages coloca uma mudança no ar.
- Back-end: A parte do app que trabalha atrás da tela, guardando os dados e avisando quando algo muda.
- Chamada de função: Cada vez que o app pede algo ao back-end. No Convex, é a unidade que o plano grátis limita em 1 milhão por mês.
- Sincronização da tela: O comportamento que faz a mudança feita por uma pessoa aparecer na tela das outras sem recarregar.
- Evento: Cada registro que o app manda ao PostHog, como um clique ou uma tela aberta.
- Sessão gravada: A gravação de uma sessão real de uso, que mostra onde a pessoa travou.
- Código aberto: Software cujo código-fonte pode ser lido e usado por qualquer pessoa. O BetterAuth é declarado no repositório como projeto gratuito e de código aberto.
- Verificação em duas etapas: A etapa extra de confirmação depois da senha, citada entre os recursos de login do BetterAuth.
- Multi-tenant: Arranjo em que um mesmo sistema atende vários grupos com dados separados, citado no repositório do BetterAuth como recurso possível via plugin.
- MIT License: O tipo de licença aberto sob o qual o repositório do BetterAuth declara o projeto.
- Agnóstico de framework: Qualidades de uma biblioteca que funciona com vários frameworks, em vez de exigir um só. É como o repositório descreve o BetterAuth.
- Stack: O conjunto de serviços que faz um app funcionar. Aqui, site, back-end, login, métricas e armazenamento.

## Para onde ir depois

- Escolha um caso em que duas pessoas precisam ver a mesma informação ao mesmo tempo: uma fila de pedidos, um cardápio atualizado ou uma lista de mercado dividida.
- Rode só esse pedaço no plano grátis do Convex e acompanhe a atualização em outro celular, sem recarregar a tela.
- Depois que a sincronização aparecer no segundo celular, leve o mesmo fluxo pelos outros quatro serviços: publique no Pages, escreva o login com o BetterAuth, registre os cliques no PostHog e guarde uma imagem no R2.
- Compare seu uso atual com as cinco cotas para saber qual peça fica pequena primeiro no seu caso.
- Leia a página de cada serviço antes de subir qualquer coisa, para conferir a cota no lugar onde ela é anunciada: pages.cloudflare.com, convex.dev, better-auth.com, posthog.com e developers.cloudflare.com/r2.
- Consulte o repositório github.com/better-auth/better-auth para ver o que o framework já cobre e o que sobra para você escrever.

## Além do vídeo

- A origem do app usada na abertura: ele foi criado com o Cloud antes de precisar das cinco peças.
- O cenário de dividir a conta do bar pela foto da notinha, usado no vídeo como exemplo de app.
- A régua de produto é direta: começar no plano grátis, achar quem topa pagar e então crescer.
