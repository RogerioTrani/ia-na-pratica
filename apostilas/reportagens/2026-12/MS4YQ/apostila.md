# Convex reúne servidor, banco e tela no plano grátis

_2026-12-30 · reportagem_

Um aplicativo dividido em cinco peças, site, back-end, login, métricas e arquivos, pode começar sem pagar infraestrutura, porque quatro serviços oferecem franquia gratuita e uma quinta peça é uma biblioteca de código aberto que roda dentro do seu próprio projeto. Esta apostila percorre cada serviço com a cota exata do plano sem custo, a unidade em que essa cota é contada e o momento em que o excedente começa a ser cobrado. Você vai aprender a ler as tabelas de preço como um engenheiro lê: o que é build, o que é chamada, o que é evento, o que é GB-mês e por que nenhuma dessas somas aparece junto no seu painel. Sai daqui sabendo montar o protótipo, medir consumo e custo por produto desde o primeiro dia, configurar alertas e limites, testar o comportamento do app quando a franquia acaba e escolher a hora de subir de plano antes de o serviço parar.

## Como usar esta lista

Esta lista reúne os cinco blocos de um aplicativo que pode começar sem custo de infraestrutura: o site, a lógica que roda no servidor, o login, as métricas de uso e o armazenamento de arquivos. Quatro deles vêm de planos gratuitos com franquia, de três empresas diferentes, Pages e R2 são produtos da Cloudflare, e a quinta peça é uma biblioteca de código aberto que roda dentro do seu próprio projeto.

Serve para quem vai montar um protótipo e quer saber, antes de escrever a primeira linha, onde o custo aparece. Cada item diz o que o serviço faz, o que a franquia cobre, em que unidade essa cobertura é contada e a partir de onde pagar deixa de ser hipótese. As três empresas têm tabelas independentes: nada aqui se transferir de um serviço para o outro.

Uma coisa é comum a todos: Franquia não é preço zero para sempre. É uma quantidade mensal ou diária de um tipo específico de trabalho. Na prática, o que sai sem preço é o começo do projeto, não o aplicativo inteiro em produção. Executar o código de autenticação exige ambiente de execução e persistência, e serviços auxiliares podem gerar custo por fora.

## Por onde começar

1. Escolha o serviço para cada peça e escreva a cota ao lado do nome: Pages para o site, Convex para o back-end, Better Auth para o login, PostHog para as métricas, R2 para os arquivos. Resultado esperado: uma lista de cinco nomes, cada um com uma unidade de medida e um teto.
2. Coloque o código em um repositório, o GitHub é uma opção, e configure a integração no Cloudflare Pages. Resultado esperado: cada mudança no repositório dispara build e deploy, e a alteração só chega à produção quando a compilação e a publicação terminam na branch de produção.
3. Monte o protótipo com dados fictícios ou autorizados. Resultado esperado: o fluxo inteiro funciona de ponta a ponta com informação que você pode apagar sem consequence.
4. Meça consumo e custo por produto desde o primeiro dia, cada um na sua própria unidade. Resultado esperado: você sabe quantos builds, chamadas, pedidos diários, eventos e GB-mês cada serviço já consumiu no mês.
5. Configure alertas e limites de cobrança nos painéis. Resultado esperado: o aviso chega antes de você encostar na franquia, e não depois do susto.
6. Teste o comportamento do aplicativo quando a franquia acaba. Resultado esperado: você já sabe que, no Free do PostHog, os eventos extras são descartados e as feature flags devolvem a resposta padrão, e que, no Free do Convex, passar do limite por um período prolongado pode fazer o deployment responder com erros HTTP.
7. Verifique as autorizações de acesso: Quem pode ler qual conta e qual foto. Resultado esperado: o login funcionando não é tratado como se fosse controle de quem vê o quê.
8. Só então decida subir de plano. Resultado esperado: a mudança acontece quando o crescimento paga a conta, e não quando o serviço para de responder.

Fonte: <https://developers.cloudflare.com/pages/platform/limits/>

## A arquitetura do exemplo: o app da notinha

Imagine que o aplicativo divide a conta do bar. Alguém fotografa a notinha, o sistema identifica os itens, calcula quanto cada pessoa deve e mostra o resultado na tela de cada participante. Esse caso serve para exibir a arquitetura: cada peça da lista aparece fazendo exatamente uma função, e nenhuma delas faz a função das outras.

O site fica no Cloudflare Pages, que entrega a interface. O back-end fica no Convex, que reúne funções de servidor, banco de dados e assinaturas reativas, as assinaturas atualizam a tela de cada cliente sem recarregar a página. A interface continua sendo criada e hospedada por você: o Convex entrega o mecanismo de atualização, não a tela pronta. As métricas vão para o PostHog, os arquivos, as fotos, para o Cloudflare R2, e o login vem do Better Auth, biblioteca que roda dentro do seu aplicativo.

Nesse desenho, quando um amigo registra a foto, a tela de quem está conectado se atualiza. É o traço do exemplo, e não uma promessa de instantaneidade em qualquer conexão: o tempo de propagação depende da rede, do plano e do código escrito. Duas partes do fluxo não vêm de nenhum plano gratuito: ler o texto da imagem e calcular a divisão. Isso é código e serviço que você escolhe, cada um com preço e consumo próprios.

Fonte: <https://developers.cloudflare.com/pages/>

## Cada cota tem uma unidade, e elas não se somam

Quem olha só os números grandes conclui que tem muito espaço. Os números, porém, medem coisas diferentes. Build é uma execução da compilação do site. Chamada é uma vez em que o aplicativo conversa com o servidor. Pedido é uma requisição que chega à borda da rede. Evento é uma ação registrada nas métricas. GB-mês é armazenamento médio ao longo do período de cobrança. Nenhuma dessas unidades pode ser emprestada de um serviço para outro.

Duas armadilhas aparecem direto. A primeira é ler GB-mês como espaço que renova: é a média dos picos diários de armazenamento dentro do período de cobrança, não um espaço de 10 GB que volta a zero todo mês. A segunda é somar franquias no painel: Pages e R2 vêm da mesma empresa e têm tabelas separadas, e as cotas de um produto não abatem o uso do outro.

A terceira é contar pessoas em vez de medir tráfego. Um milhão de chamadas mensais não corresponde a um milhão de usuários, e um milhão de eventos não corresponde a um milhão de pessoas: a mesma sessão gera vários eventos, e os seus testes também entram nessa conta. O que mostra quão longe você está do limite é o tráfego medido, não o número de contas criadas.

Há ainda unidades que podem ficar fora da conta inicial: o I/O do banco, as horas de processamento das funções assíncronas e as operações sobre arquivo. Um único upload de foto pode gerar várias chamadas, uma para o envio, outra para o cálculo, outra para a atualização das telas.

## Cloudflare Pages

![No plano Free do Pages, 500 builds por mês; não é número de páginas nem de visitas.](figuras/05-cloudflare-pages.png)

_No plano Free do Pages, 500 builds por mês; não é número de páginas nem de visitas._

O Cloudflare Pages cuida da entrega do site. Você envia o código para um repositório, o GitHub é uma opção, e a integração configurada no Pages executa build e deploy a cada mudança. Build é o processo que compila o aplicativo e publica na rede da Cloudflare, distribuída pelo mundo. Na prática, é o serviço que transforma o que está no repositório em endereço público.

No plano Free entram 500 builds por mês, com um build simultâneo por conta e tempo máximo de 20 minutos para cada build. Isso significa que 500 não é número de páginas nem de visitas: é quantidade de vezes que a plataforma recompila o seu projeto. Um pipeline que falha e roda de novo três vezes consome três builds.

O detalhe que mais confunde é o que chega à produção. A mudança só entra quando a compilação e a publicação terminam na branch de produção, são duas etapas, e compilar não é publicar. Se a integração estiver apontando para outra branch, o build roda, aparece no painel e nada muda no site do usuário.

- O que fazer primeiro: Conectar o repositório ao Pages e definir qual branch é a de produção.
- O que observar no Free: 500 builds por mês, um build simultâneo por conta, 20 minutos de teto por build.
- O que não contar como favor do serviço: Tráfego de site estático não consome a cota de pedidos do servidor, tratada adiante em Functions e Workers.

Fonte: <https://developers.cloudflare.com/pages/platform/limits/>

## Functions e Workers

Quando a lógica roda no servidor, entram as Pages Functions e os Workers. É código executado na borda da rede, perto de quem acessa o aplicativo, em vez de rodar em uma máquina centralizada. Serve para validar entrada, reescrever resposta, chamar uma API terceira sem expor chave no navegador e proteger um trecho do site por regra própria.

A franquia do plano gratuito é de 100 mil pedidos por dia somando os dois produtos, e a contagem reinicia à meia-noite UTC, o que corresponde a 21h do dia anterior em Brasília. A franquia é compartilhada: não existem 100 mil para Pages Functions e outros 100 mil para Workers.

Dois limites acompanham a cota e costumam passar despercebidos. Cada invocação tem teto de 10 milissegundos de CPU, então a franquia diária não elimina o limite de tempo de execução de cada request. E pedido não é subpedido nem usuário: uma página que dispara cinco chamadas internas consome mais de um pedido se cada uma delas contar como request. Arquivos estáticos, como imagens e o pacote da interface, não consomem essa cota quando não chamam Functions.

- Escolha entre Pages Functions, para lógica colada ao site, e Workers, para código que precisa responder fora do site, a cota é única para os dois.
- Confira no painel quantos pedidos por dia o projeto já faz: com 100 mil por dia, o teto diário pode ser atingido muito antes do teto mensal de qualquer outro serviço.
- Meça o tempo de CPU por invocação antes de escrever laço pesado.

Fonte: <https://developers.cloudflare.com/pages/functions/pricing/>

## Convex

No back-end, o Convex reúne três peças que normalmente vêm de lugares separados: funções de servidor, banco de dados e assinaturas reativas. As assinaturas são o ponto que muda o desenho do aplicativo, elas empurram a atualização para a tela de cada cliente sem recarregar, o que dispensa manter um canal de sincronização por conta própria.

A franquia do plano Free traz 1 milhão de chamadas por mês, 0,5 GB de banco, 1 GB de arquivos, 1 GB de operações de leitura e escrita, o I/O do banco, e 20 GB-hora de processamento das actions, que são as funções executadas no servidor. Chamada é cada vez que o aplicativo conversa com o servidor: chamadas explícitas do cliente, execuções agendadas, atualizações de assinatura e acessos a arquivos entram na contagem. Uma foto enviada pode gerar mais de uma chamada, entre upload, cálculo e atualização das telas.

Um ponto que alivia o Free e o Starter: A computação de consultas e mutações é gratuita nesses dois planos, e essas operações contam como chamadas. Ou seja, o trabalho de ler e escrever dados pesa na cota de chamadas, não em uma conta separada de processamento. O que você acompanha, ainda assim, não é só o espaço armazenado: I/O e horas de action têm tetos próprios e costumam ser os primeiros a apertar em protótipo com arquivos.

O tamanho da cota não é por projeto isolado. As franquias são compartilhadas entre os projetos e as regiões da sua equipe, somando o uso de todos eles.

- Comece criando um projeto e medindo chamadas por funcionalidade, não por tela: cada assinatura ativa e cada consulta contam.
- Grave as quatro métricas do Free: 1 milhão de chamadas, 0,5 GB de banco, 1 GB de arquivos, 1 GB de I/O e 20 GB-hora de actions.
- Lembre que o consumo é medido por equipe: A cota é a soma do uso de todos os projetos da equipe, então um projeto de teste abandonado consome a franquia do projeto sério.

Fonte: <https://www.convex.dev/pricing>

## Better Auth

O Better Auth é uma biblioteca de código aberto que implementa o login dentro do seu próprio aplicativo. Em linguagem simples: é um framework de autenticação e autorização para TypeScript, independente do framework de interface que você usa, que traz um conjunto amplo de recursos prontos e um ecossistema de plugins para funções mais avançadas. Por rodar no seu código, os seus usuários ficam no seu banco de dados, não no de outra empresa.

Ela cobre entrada por e-mail, conta do Google e verificação em duas etapas, com ajuste de persistência, provedores de login externo e envio de e-mail conforme a sua configuração. Para o Convex existe um componente pronto, de nome @convex-dev/better-auth: você instala e configura. O componente integra a base do Convex, ele não publica o aplicativo nem configura a segurança por você.

A licença importa aqui. O projeto é livre e aberto, sob licença MIT, que permite usar e modificar a biblioteca respeitando os termos dela. Licença de código não é contrato de serviço: a MIT não promete infraestrutura, envio de e-mail ou serviço de identidade gratuitos. O código de autenticação precisa de onde executar e de onde guardar dados, e serviços auxiliares podem gerar custo próprio.

- Adote a biblioteca quando você quer ter a base de usuários no seu banco, em vez de depender de um serviço externo de identidade.
- Para Convex, instale e configure o componente @convex-dev/better-auth, definindo persistência, provedores externos, e-mail e verificação em duas etapa.
- Verifique sempre onde o e-mail de verificação é efetivamente enviado: a biblioteca define o fluxo, o provedor de envio é responsabilidade sua.
- Repositório oficial: Github.com/better-auth/better-auth. Componente para Convex: convex.dev/components/better-auth.

Fonte: <https://github.com/better-auth/better-auth>

## PostHog

Nas métricas, o PostHog responde em que passo as pessoas desistem do caminho. Isso é diferente de contar visitas: ele mostra o funil, quantos abriram a tela da notinha, quantos aceitaram a divisão, quantos convidaram alguém e onde a maior parte abandona. O produto também avisa quando algo quebra no aplicativo, e as métricas são opcionais: cada evento registrado mostra o uso depois que o app já funciona.

O Session Replay reconstrói a experiência registrada de quem usou, em vez de guardar a tela inteira em vídeo. Isso muda a leitura do custo e muda a leitura da privacidade: o que é capturado depende do que você instrumenta. O texto digitado nos campos sai mascarado por padrão, e logs e rede têm configurações próprias.

A franquia mensal cobre 1 milhão de eventos de analytics, 100 mil exceções, 5 mil sessões gravadas e 1 milhão de pedidos de feature flags. Exceção é o erro captado durante o uso. Feature flag é o interruptor que liga e desliga uma função do seu aplicativo. Evento é cada ação registrada, não é milhão de pessoas nem de sessões: uma mesma sessão gera vários eventos, e os seus testes contam junto.

As franquias são por produto e compartilhadas na organização, não por usuário. Passou do limite no Free, os eventos adicionais são descartados e as flags devolvem a resposta padrão. No plano por consumo, o excedente é tarifado, a menos que você configure um limite de cobrança. Depois de atingir esse limite, pode aparecer uma carência, que depende da conta e do produto, ela não é promessa de ingestão extra em qualquer Free. Se houver carência, os dados do período ficam grátis enquanto o teto não subir no ciclo; se você aumentar o teto, eles são cobrados primeiro, até o novo limite. Logs com retenção customizada ficam fora do teto de cobrança.

- Instrumente primeiro os três passos do funil que importam no seu protótipo, e não tudo o que é clicável: cada elemento extra multiplica o consumo de eventos.
- Confira as quatro cotas mensais: 1 milhão de eventos, 100 mil exceções, 5 mil sessões gravadas e 1 milhão de pedidos de flags.
- Ligue o alerta de cobrança e defina limite de gasto antes de escampar a instrumentação.
- Antes de habilitar o Session Replay, revise a configuração de mascaramento e o que a sua instrumentação envia.

Fonte: <https://posthog.com/pricing>

## Cloudflare R2

O Cloudflare R2 guarda os arquivos, e no exemplo são ali que vão as fotos da notinha. É armazenamento de objetos: cada arquivo recebe uma chave e é recuperado por ela, sem servidor de arquivos montado por você. O plano Standard oferece 10 GB-mês de armazenamento, 1 milhão de operações Classe A por mês e 10 milhões de operações Classe B mensais.

As classes dividem o trabalho pelo tipo de operação. Classe A reúne operações como escrita e listagem; Classe B reúne leitura e metadados. Isso tem consequência direta no desenho: um serviço em que toda página lê a mesma imagem dez mil vezes consome Classe B, e um serviço que regrava arquivos a cada ajuste consome Classe A. Não reduza as classes a uma função única, escrita de um lado e leitura do outro.

GB-mês é a média dos picos diários de armazenamento dentro do período de cobrança, e o uso é arredondado para cima na unidade de cobrança. E o R2 não cobra egress, o tráfego de saída para a internet, aquela taxa que outros serviços de nuvem cobram a cada download.

Isso não quer dizer que abrir a foto não gere nada. A leitura pode consumir operações Classe B e ter preço depois da cota, e um cache pode evitar uma nova chamada para cada visita. No Infrequent Access, a classe para arquivos acessados raramente, não há essa franquia de 10 GB.

- Defina a classe de armazenamento por padrão antes de subir o primeiro arquivo: a franquia de 10 GB-mês é da Standard.
- Conte operações, não gigabytes, ao planejar o armazenamento.
- Ative cache na borda para leituras repetidas do mesmo arquivo.
- Some a média dos picos diários ao estimar o GB-mês do mês, e não o volume final.

Fonte: <https://developers.cloudflare.com/r2/pricing/>

## AI Gateway

Ler o texto da imagem é OCR, e isso não exige necessariamente IA generativa. Um caminho é usar ferramenta local, que roda na sua máquina ou no seu servidor, sem chamada externa. Outro caminho é chamar um serviço externo, que tem preço e consumo próprios. No exemplo da notinha, reconhecer o texto e calcular a divisão é código e serviço que você escolhe, nenhuma das franquias desta lista cobre essa parte automaticamente.

Se a opção for o AI Gateway gerenciado pela Convex, ele não está no plano Free. Fica disponível do Starter para cima, com os preços indicados como os mesmos do OpenRouter. A cobrança depende do modelo, da modalidade e do cache, então a mesma tarefa pode ter custo muito diferente conforme o modelo escolhido e o quanto das respostas é reaproveitado.

O ponto de atenção mais caro não é o preço por token, e sim o alcance do controle de gasto. O limite de desativação de uso pode desabilitar todo o deployment, não só o gateway. Um estouro de consumo de IA pode, nesse desenho, derrubar o aplicativo inteiro e não apenas a função de leitura.

- Compare antes: Ferramenta local de OCR, serviço externo de visão ou gateway gerenciado, cada um com cota e preço próprios.
- Se usar o AI Gateway, confirme que o plano é Starter ou superior e que o gateway está habilitado.
- Configure o limite de desativação ciente de que ele pode atingir todo o deployment, e não somente o gateway.

Fonte: <https://www.convex.dev/ai-gateway>

## A mudança de preço do R2 em 2027

O preço do armazenamento Standard do R2 muda: sai de US$ 0,015 para US$ 0,0185 por GB-mês. Quem assinar ou reativar o plano por consumo a partir de 1º de janeiro de 2027 paga o valor novo. As assinaturas por consumo iniciadas antes dessa data mantêm US$ 0,015 até 15 de março de 2027 e, depois disso, passam a US$ 0,0185. Clientes com contrato mantêm o preço até a renovação.

As demais tarifas, a franquia Standard e o egress gratuito seguem iguais. Para a sua conta, o que muda é o preço do excedente, não o fim do plano grátis. Um aumento de 0,0035 por GB-mês parece irrelevante em 10 GB e deixa de parecer quando a base é de terabytes, porque incide sobre tudo o que passa da franquia, todo mês.

O efeito prático é de orçamento, não de arquitetura: nenhuma razão técnica obriga a migrar de serviço por causa disso. Vale sim conferir se o seu plano por consumo foi aberto antes ou depois de 1º de janeiro de 2027, porque a data de assinatura define qual tarifa se aplica e por quanto tempo ela é protegida.

- Anote a data de início da sua assinatura por consumo: ela decide se você mantém US$ 0,015 até 15 de março de 2027.
- Refaça a projeção de custo do excedente com US$ 0,0185 por GB-mês, mantendo a franquia de 10 GB-mês no cálculo.
- Se você tem contrato, marque a data de renovação: é ali que o preço novo entra.

Fonte: <https://developers.cloudflare.com/r2/pricing/>

## Contas, autorização e o que os dados revelam

As contas ficam no banco configurado para o Better Auth. Guardar fotos no R2 enquanto as contas ficam no Convex é uma decisão deste exemplo, não comportamento automático dos produtos: nada em um dos serviços obriga o outro a existir, e nada neles impede que você guarde tudo em um só lugar.

O ponto sério é a diferença entre autenticar e autorizar. O escopo de acesso precisa ser implementado no seu aplicativo: decidir que a pessoa A pode ver a conta X e não pode ver a conta Y. Autenticar a pessoa não garante a autorização de cada consulta nem protege a privacidade por si só. É comum que um protótipo funcione porque quem testou era o dono de todos os dados.

A instrumentação entra nessa mesma lista. Os dados de uso enviados ao PostHog podem conter informação sensível, conforme a instrumentação e o mascaramento configurados. Se você registra o conteúdo de um campo de valor de conta, é esse valor que vai para o serviço de métricas, com as consequências de armazenamento e retenção que isso traz.

Por isso, monte o protótipo com dados fictícios ou autorizados e teste as autorizações de acesso antes de convidar alguém de fora. É mais barato descobrir agora que qualquer usuário logado consegue ler a foto de outra pessoa do que descobrir depois que ela foi embora e contou por quê.

- Escreva explicitamente a regra de quem pode ler o quê em cada consulta, e teste com duas contas reais, não com a sua.
- Revise quais campos a instrumentação envia ao PostHog e confirme o mascaramento antes de habilitar gravação de sessão.
- Registre onde cada dado mora: Contas em um banco, arquivos em outro bucket, e o que isso significa se você trocar uma peça.

Fonte: <https://www.better-auth.com/docs/introduction>

## As cotas lado a lado

A tabela abaixo é o resumo verificável do que cada franquia cobre. Ela existe para ser consultada quando o serviço reclamar, não para ser memorizada. Repare que a unidade muda a cada linha e que os tetos são independentes: Pages e R2 vêm da mesma empresa, cada um com a sua tabela.

Dois avisos de leitura. GB-mês não é espaço novo todo mês, e as cotas não se somam no seu painel, cada serviço mede e cobra o próprio uso. E o que não aparece aqui é o que fica por sua conta: execução do código de autenticação, envio de e-mail, domínio, serviços auxiliares e reconhecimento de texto da imagem.

- Cloudflare Pages: 500 builds por mês, um simultâneo por conta, 20 minutos por build, developers.cloudflare.com/pages/platform/limits
- Cloudflare Workers e Pages Functions: 100 mil pedidos por dia somando os dois produtos, contagem reiniciada à meia-noite UTC, 10 milissegundos de CPU por invocação, developers.cloudflare.com/pages/functions/pricing
- Convex Free: 1 milhão de chamadas por mês, 0,5 GB de banco, 1 GB de arquivos, 1 GB de I/O e 20 GB-hora de actions, convex.dev/pricing
- Cloudflare R2 Standard: 10 GB-mês, 1 milhão de operações Classe A e 10 milhões de Classe B por mês, sem cobrança de egress, excedente a US$ 0,015 ou US$ 0,0185 por GB-mês conforme a data da assinatura, developers.cloudflare.com/r2/pricing
- PostHog: 1 milhão de eventos, 100 mil exceções, 5 mil sessões gravadas e 1 milhão de pedidos de feature flags por mês, posthog.com/pricing
- Better Auth: Biblioteca sob licença MIT, sem franquia de serviço, github.com/better-auth/better-auth
- Convex AI Gateway: Fora do Free, disponível do Starter para cima, convex.dev/ai-gateway

## Cuidados

Antes de confiar que o mês vai fechar, confira o que cada tabela esconde. Franquia compartilhada é a que mais pega: no Convex o uso é medido por equipe, somando todos os projetos e regiões; no PostHog as franquias são por produto e compartilhadas na organização, não por usuário. Testes, automações e o seu próprio uso de desenvolvedor consomem a mesma cota que o usuário final.

O comportamento ao passar do limite também é diferente em cada casa, e é fato de cada produto, não regra geral: no PostHog Free os eventos extras são descartados e as flags devolvem a resposta padrão; no Convex Free, ultrapassado o limite por período prolongado, o deployment pode responder com erros HTTP às chamadas de função, com aviso por e-mail antes. A documentação oficial do Convex registra que nenhum plano apaga um registro escrito em mutação que retornou com sucesso, o risco no Free é indisponibilidade, não perda.

Custos que continuam existindo com as franquias: execução do código de autenticação e persistência dos dados dele, envio de e-mail, domínio, serviços auxiliares e reconhecimento de texto da imagem, que não é coberto por nenhuma das cotas. Licença MIT autoriza usar e modificar o código respeitando os termos; ela não inclui infraestrutura.

Revisão humana obrigatória onde a máquina não decide: o mascaramento de dados na instrumentação, a regra de quem pode ler qual conta, a leitura de uma notinha com dados de outras pessoas e a decisão de subir de plano. Crescer em usuários não garante receita: o plano pago faz sentido quando o crescimento paga a conta, e isso é julgamento seu, não um disparo automático do painel.

- Confira se a cota é por projeto, por equipe ou por organização antes de criar o segundo ambiente.
- Separe ambiente de teste: Sem isso, suas automações comem a franquia de produção.
- Teste o que acontece no estouro: Descarte de evento, resposta padrão de flag e erro HTTP têm consequências diferentes no seu app.
- Releia a tabela de excedente antes de escalar qualquer campanha: o preço por unidade extra é o que define o teto do mês.
- Não confunda pedido com subpedido, evento com usuário, GB-mês com espaço renovável e operação com arquivo.

Fonte: <https://docs.convex.dev/production/state/limits>

## Glossário

- Build: Processo que compila o aplicativo e prepara o que vai ser publicado.
- Deploy: Publicação do resultado do build no ambiente onde o usuário acessa.
- Branch de produção: A cópia do código cuja saída publicada é o site que o público vê.
- Assinatura reativa: Mecanismo em que o servidor avisa o cliente que um dado mudou, atualizando a tela sem recarregar.
- Chamada: Cada vez que o aplicativo conversa com o servidor, incluindo consultas, mutações, execuções agendadas, atualizações de assinatura e acessos a arquivos.
- Query e mutation: Leitura e escrita de dados no banco. No Free e no Starter do Convex, a computação delas é gratuita e elas contam como chamadas.
- Action: Função executada no servidor do Convex, medida em GB-hora de processamento.
- I/O do banco: Volume de operações de leitura e escrita no banco de dados, medido em gigabytes.
- GB-mês: Média dos picos diários de armazenamento dentro do período de cobrança, com arredondamento para cima na unidade de cobrança.
- Operações Classe A e Classe B: Categorias de operações sobre arquivo no R2. Classe A reúne escrita e listagem; Classe B reúne leitura e metadados.
- Egress: Tráfego de saída para a internet, a taxa que muitos serviços de nuvem cobram a cada download.
- Evento: Ação registrada nas métricas, como abrir uma tela, aceitar uma divisão ou convidar alguém.
- Exceção: Erro captado durante o uso e enviado à ferramenta de métricas.
- Feature flag: Interruptor que liga e desliga uma função do aplicativo sem novo deploy.
- Session Replay: Reconstrução da experiência registrada de quem usou o aplicativo, em vez de gravação da tela inteira em vídeo.
- OCR: Reconhecimento óptico de texto, a leitura de caracteres dentro de uma imagem.
- Licença MIT: Licença de código aberto que permite usar e modificar o software respeitando os termos dela.
- Borda da rede: Execução de código em servidores distribuídos geograficamente, perto de quem acessa.
- UTC: Tempo universal coordenado, referência de Greenwich; meia-noite UTC equivale a 21h do dia anterior em Brasília.

## Para onde ir depois

Feche a lista com três movimentos curtos. Primeiro, abra as páginas de franquia dos serviços que você realmente vai usar e anote ao lado de cada uma a unidade de medida, isso leva cinco minutos e evita a maior parte das surpresas de cobrança. Depois, suba um projeto de teste com dados fictícios e leja os painéis de uso para saber onde a plataforma mostra chamada, evento, pedido e GB-mês antes de ter usuário real.

Por fim, defina por escrito a sua regra de subida de plano: qual métrica, em que nível, dispara a troca, e o que você quer que aconteça se a cota estourar durante a madrugada. Quem não escreve essa regra descobre a resposta quando o serviço parar.

- Leia os limites do plano Free do Pages: Developers.cloudflare.com/pages/platform/limits
- Compare a franquia diária de Functions e Workers: developers.cloudflare.com/pages/functions/pricing e developers.cloudflare.com/workers/platform/limits
- Confira planos e tetos do Convex: Convex.dev/pricing e docs.convex.dev/production/state/limits
- Estude o Session Replay antes de habilitar mascaramento: posthog.com/docs/session-replay
- Configure alertas e tetos de cobrança: Posthog.com/docs/billing/limits-alerts
- Reveja a tabela e as datas do R2: Developers.cloudflare.com/r2/pricing
- Instale e leia a introdução do Better Auth: better-auth.com/docs/introduction e o componente para Convex em convex.dev/components/better-auth
- Consulte uso e cobrança do gateway de IA: Docs.convex.dev/ai-gateway/usage-and-billing

## Além do vídeo

- Convex: o plano grátis inclui 1 milhão de chamadas de função e meio giga de dados.
- O Convex permite escolher a região dos dados já no Free; a tabela de preços usa a região US East como referência de multiplicador 1,0.
- O FAQ oficial do Convex descreve o Free como dimensionado para uma ou duas pessoas construírem um projeto pessoal com amigos ou testarem um protótipo sem se preocupar em estourar os limites, e informa envio de e-mails de aviso conforme o limite se aproxima.
- O Better Auth se apresenta como framework de autenticação e autorização agnóstico de framework para TypeScript, com ecossistema de plugins para cenários como verificação em duas etapas e suporte a múltiplos locatários.
