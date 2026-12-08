# Don't Be Michael: sete agentes de IA para um restaurante, no seu PC

_2026-12-08 · noticia_

Esta apostila explica o Don't Be Michael, um app de código aberto que monta no seu computador um escritório de agentes de IA baseados no Claude Code. Você vai entender por que dividir o trabalho por função muda a forma de usar IA, qual é o papel do Michael como gerente que filtra decisões e como funciona o quadro Needs you. Também vê o que o projeto diz sobre a configuração de um restaurante e sobre a integração com WhatsApp Business. Ao final, você sabe baixar o instalador, montar a primeira equipe, testar o funcionamento e conferir os pontos que ainda dependem de uso real.

## O fato

Em 6 de dezembro de 2026, foi apresentado o Don't Be Michael, um app de desktop de código aberto que monta, no seu computador, um pequeno escritório de agentes de IA. Cada membro do time é um agente do Claude Code, a ferramenta de programação com IA da Anthropic, atribuído a uma função específica do negócio, como finanças, atendimento ao cliente, vendas ou marketing.

Cada agente tem uma função clara, uma pasta própria e memória própria. Quem coordena o conjunto é o Michael, descrito pelo projeto como gerente de escritório: você diz o que precisa, ele entrega o trabalho para quem é da função e traz até você apenas as decisões que exigem a sua atenção.

O app está disponível para macOS e Windows 11 e roda localmente, no plano Claude que você já tem. O código, os downloads e as issues ficam no repositório oficial no GitHub, e o site do projeto é dontbemichael.com.

Fonte: <https://github.com/agentvivekkumar/dontbemichael>

## Por que isso importa

A maioria das ferramentas de IA entrega uma caixa de conversa. Você escreve um pedido, recebe uma resposta e precisa lembrar de tudo o que ficou em aberto. Num negócio pequeno, isso cria um gargalo: o dono acumula o financeiro, o atendimento e as vendas ao mesmo tempo, e cada tarefa passa por ele.

A proposta do projeto muda o ponto de partida. Em vez de perguntar o que pedir à IA, você pergunta quem cuida de cada parte do negócio. Essa é a ideia central: a divisão por função, que já existe em qualquer empresa, vira a forma de organizar os agentes.

Para entender o que é um agente aqui, pense num funcionário com mesa, pasta e memória. A pasta guarda os arquivos daquela função, e a memória mantém o contexto que o agente acumula com o tempo. O projeto afirma que essa memória própria é o que faz de um agente de finanças algo mais do que um nome dado a um chat.

Fonte: <https://code.claude.com/docs/en/overview>

## Michael, o gerente que filtra decisões

Michael é o gerente do escritório. Pelo comportamento que o projeto declara, ele recebe o seu pedido, decide qual agente é responsável e entrega o trabalho para quem é da função.

Ele também responde sozinho às dúvidas que a equipe tem entre si e só encaminha para você as decisões que dependem de você. O projeto chama isso de filtro, e não de funil: em vez de gerar mais decisões para você tomar, a ideia é absorver as rotineiras e deixar para você o que exige a sua palavra.

Exemplo: imagine que a equipe de atendimento tem uma dúvida sobre um procedimento do restaurante. Pelo comportamento declarado, o Michael responde sem interromper você. Já se a questão for gastar mais com um fornecedor, ela sobe para o quadro Needs you, porque é uma decisão sua.

Fonte: <https://github.com/agentvivekkumar/dontbemichael>

## Um escritório que você acompanha

A interface não é um chat. Você vê um escritório, com uma baia para cada departamento, dispostas em volta da sala de vidro do Michael.

À direita fica o quadro Needs you, que lista o que está esperando por você. Em vez de procurar mensagens espalhadas, você abre o quadro e aprova ou recusa o que já chegou filtrado.

Isso importa porque a organização visual segue a forma como o trabalho se divide numa empresa. Você enxerga quem está cuidando de cada coisa, sem depender de um histórico longo de conversa.

Fonte: <https://github.com/agentvivekkumar/dontbemichael>

## Um restaurante com sete funções

Na configuração, você informa o nome do negócio e o tipo de negócio. Com base nesse tipo, o app sugere um time inicial a partir do Office Pack, o pacote de funções pronto para aquele segmento. Você escolhe quem entra e pode contratar mais depois.

Para um restaurante, o Office Pack traz sete funções: Finanças (Finance), Assistente executivo (Executive Admin), Atendimento ao cliente (Customer Support), Marketing, Controle de qualidade (Quality Control), Cadeia de suprimentos (Supply Chain) e Gestão de RH (HR Manager). Segundo o projeto, um negócio de software como serviço (SaaS) ou de consultoria recebe outra combinação de funções.

Imagine que você tem um restaurante e quer tirar da sua cabeça o controle financeiro e a compra de insumos. Ao montar o time, você mantém Finanças e Cadeia de suprimentos e deixa a função de RH para depois. Cada uma dessas funções tem a sua pasta e a sua memória, separadas das demais.

Fonte: <https://github.com/agentvivekkumar/dontbemichael>

## WhatsApp Business chega na versão 0.5.1

![O agente rascunha a resposta no quadro Needs you e só segue com a sua aprovação.](figuras/06-whatsapp-business-chega-na-versao-0-5-1.png)

_O agente rascunha a resposta no quadro Needs you e só segue com a sua aprovação._

A integração com WhatsApp Business entrou na versão 0.5.1. Ela mostra para onde o projeto quer ir: agentes ligados a canais reais de atendimento ao cliente.

Como funciona: você conecta o seu número pela sua própria conta do Bird. Um membro da equipe lê as conversas novas e sugere respostas, que aparecem no quadro Needs you.

O ponto central é o controle. Segundo o projeto, nada sai para o cliente sem a sua aprovação. O agente rascunha a resposta, e você decide se ela segue.

Fonte: <https://github.com/agentvivekkumar/dontbemichael>

## Os números

- 6 de dezembro de 2026: data em que o projeto foi apresentado. Serve para situar a novidade no tempo; não indica qual versão você vai baixar hoje.
- Sete funções: tamanho do time inicial sugerido para um restaurante. É um ponto de partida, e você pode escolher quem entra e contratar mais depois.
- Versão 0.5.1: versão em que a integração com WhatsApp Business apareceu. Indica quando o recurso entrou, não que ele esteja pronto para qualquer tipo de negócio.
- Versão 0.5.4, publicada em 7 de dezembro: é a release mais recente no GitHub até a data desta apostila. Antes de baixar, confira na página de releases qual é a versão atual.
- macOS e Windows 11: os dois sistemas com app disponível. Outros sistemas não são citados pelo projeto.

Fonte: <https://github.com/agentvivekkumar/dontbemichael/releases>

## O que muda para você

![O pedido passa pelo Michael, vai a Finanças e só chega a você se exigir decisão.](figuras/08-o-que-muda-para-voce.png)

_O pedido passa pelo Michael, vai a Finanças e só chega a você se exigir decisão._

A mudança prática é trocar o hábito de pedir tarefas numa caixa de chat pelo hábito de desenhar o time. Antes de pedir algo, você pergunta qual função deve cuidar daquilo.

Imagine que você é dono de um restaurante e precisa de um resumo financeiro do mês. Você leva o pedido ao Michael, que encaminha para Finanças. O agente trabalha com a pasta e a memória dele. Se algo exigir a sua palavra, aparece no quadro Needs you; o resto segue sem você.

Com isso, o que você acompanha muda. Em vez de seguir cada conversa, você passa a olhar o quadro de pendências e a decidir só o que chega até você.

## O que fazer hoje

1. Na página de releases do repositório oficial no GitHub (github.com/agentvivekkumar/dontbemichael/releases), baixe o instalador do seu sistema, macOS ou Windows 11. Resultado esperado: o instalador do seu sistema fica salvo no computador.
2. Abra o app e complete a configuração informando o nome e o tipo do seu negócio. Resultado esperado: o app mostra um time sugerido, tirado do Office Pack do seu tipo de negócio.
3. Na tela de configuração, revise o time sugerido e escolha quem entra. Resultado esperado: o time fica com as funções que você marcou, e você sabe que pode contratar mais depois.
4. Converse com o Michael: diga o que você precisa e deixe que ele encaminhe o trabalho. Resultado esperado: a tarefa vai para a função responsável, e o que exigir decisão sua aparece no quadro Needs you.

Fonte: <https://github.com/agentvivekkumar/dontbemichael/releases>

## O que conferir

- Versão inicial: o próprio README do projeto diz que esta é uma versão inicial. Trate o funcionamento como algo a ser testado, não como garantia.
- Filtro do Michael: o comportamento de filtrar decisões é o que o projeto declara. Se ele se sustenta no seu uso, só a prática mostra. Teste com pedidos reais de baixo risco antes de confiar nas decisões dele. Revisão humana: você decide sobre o que chega ao quadro Needs you.
- Memória ao longo do tempo: a memória própria dos agentes é uma proposta do projeto. Veja se as respostas continuam coerentes ao longo de vários dias de uso.
- Plataforma: o app está disponível para macOS e Windows 11. Confirme o seu sistema antes de baixar o instalador.
- Plano Claude: o app roda no plano Claude que você já tem, sem modelo separado para configurar. Confirme que o seu plano está ativo antes de começar.
- Fato e hipótese: que o app roda localmente e usa o seu plano Claude é o que o projeto afirma. Que o Michael roteia bem o trabalho é uma hipótese até você testar.
- WhatsApp Business: a conexão passa pela sua própria conta do Bird. Segundo o projeto, nada sai para o cliente sem aprovação; mesmo assim, revise cada sugestão antes de aprovar.
- Licença: o projeto é licenciado sob a MIT, segundo o próprio projeto.

## Glossário

- Agente de IA: programa que executa tarefas a partir de instruções e com uma função definida.
- Claude Code: ferramenta de programação com IA da Anthropic, usada como base de cada agente do projeto.
- Office Pack: pacote de funções pronto para um tipo de negócio, usado para sugerir o time inicial.
- Michael: gerente do escritório, que distribui o trabalho e encaminha para você só as decisões que exigem a sua atenção.
- Needs you: quadro à direita da interface, com o que está esperando a sua decisão ou aprovação.
- Baia (pod): espaço visual de um departamento na interface do escritório.
- Conta Bird: conta própria pela qual você conecta o seu número de WhatsApp Business ao app.
- Release: versão do app publicada para download numa página do GitHub.
- Código aberto: código disponível publicamente para ser consultado, usado e colaborado por qualquer pessoa.
- Licença MIT: licença de código aberto que define como o código pode ser usado.
- Instalador: arquivo que instala o app no sistema do seu computador.

## Para onde ir depois

- Repositório oficial no GitHub: github.com/agentvivekkumar/dontbemichael, com código, downloads e detalhes de contribuição.
- Página de releases: github.com/agentvivekkumar/dontbemichael/releases, com as versões para macOS e Windows 11.
- Site do projeto: dontbemichael.com.
- Documentação do Claude Code (Overview): code.claude.com/docs/en/overview.
- Próximo passo: monte o time de um negócio seu, mesmo que seja só para teste. Anote quais pedidos o Michael resolveu sozinho e quais chegaram ao quadro Needs you, para ver na prática como ele filtra.

## Além do vídeo

- O repositório também reúne as issues e os detalhes de contribuição para quem quer participar do projeto.
- Para desenvolvedores, o ponto técnico de interesse é a arquitetura: agentes do Claude Code com pastas isoladas e memória, orquestrados por um gerente.
- Segundo o projeto, rodar tudo no próprio computador mantém os dados sob o seu controle, sem que eles saiam dele.
- Para quem é solo ou tem uma equipe pequena sobrecarregada, o projeto é apresentado como uma forma de ver como o escritório se comporta antes de confiar nele.
