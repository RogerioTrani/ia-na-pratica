# Muse Network: você pede, os agentes se acertam

_2026-12-30 · noticia_

A Meta anunciou na segunda-feira, 21 de dezembro de 2026, o Muse Network: o recurso que põe o agente de IA de uma pessoa a conversar com o agente de outra para resolver combinados sozinhos, com troca criptografada de ponta a ponta entre as máquinas virtuais de cada usuário. Esta apostila explica o que foi anunciado, quem pode se conectar a quem, o que você controla em cada conversa e por que a Meta criou uma trava extra de permissão para esse tráfego entre agentes. Você vai entender o mecanismo do pedido ao resultado, conhecer os Shared Spaces e os miniapps editáveis em grupo, e ver onde está o risco de prompt injection que motivou um segundo modelo de IA a revisar cada mensagem antes do envio. Ao final, você saberá montar um primeiro combinado pequeno, aprovar cada interação do agente no caminho, decidir o que cada lado pode ver e encerrar a conversa quando quiser, além de conferir o que já vale no Brasil e o que ainda é anúncio.

## O fato

Na segunda-feira, 21 de dezembro de 2026, a Meta anunciou o Muse Network, um recurso do Muse, seu assistente de inteligência artificial pessoal, que permite que agentes de usuários diferentes conversem entre si e trabalhem juntos para cumprir tarefas. O anúncio foi publicado na página oficial de notícias da empresa e descreve uma mudança de comportamento: o assistente deixa de tratar só com o dono e passa a trocar mensagens com o assistente de outra pessoa.

O objetivo declarado é tirar do usuário o trabalho de negociar horário. Os agentes trocam informações, consultam as respectivas agendas e organizam compromissos sem que as pessoas precisem interagir diretamente. O exemplo que a própria Meta usa é um jantar combinado por dois agentes, cada um cuidando do lado do seu usuário.

O recurso está disponível nos mercados em que o Muse já foi lançado, o que inclui o Brasil, e a conexão depende de autorização das duas partes. O tráfego entre agentes está restrito a amigos no Facebook ou a usuários que se seguem mutuamente no Instagram, e a Meta informa que o Muse Network também chega ao WhatsApp.

No mesmo anúncio, a empresa lançou os Shared Spaces, os espaços compartilhados: um ambiente onde os miniapps criados pelo Muse podem ser divididos e editados por outras pessoas. A Meta descreve ainda um conjunto novo de proteções de privacidade, segurança e controle para essa colaboração entre agentes.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## Por que isso importa

Um assistente de IA pessoal mede sua utilidade por uma coisa simples: quanto de coordenação ele elimina para você. Enquanto ele só falava com o dono, ele resolvia a metade individual do problema, que é saber o que você pode e o que você quer. A outra metade sempre ficou fora do alcance, porque dependeria de trocar mensagens com outra pessoa até os dois lados acharem uma data. O Muse Network é justamente o ataque a essa segunda metade.

A cobertura brasileira do anúncio enquadra a novidade como uma tentativa de tornar o assistente virtual mais útil na organização de planos com outras pessoas, como viagens. É o caso mais comum e mais caro em esforço: várias agendas, vários horários disponíveis e um grupo de gente que precisa chegar ao mesmo resultado. Automatizar esse vaivém é o ganho concreto prometido.

O segundo ponto é estrutural e vale para todo o mercado: agentes que se falam precisam de identidade, canal e limite de permissão. Quando o seu agente toca só nos seus dados, a pergunta de segurança é o que ele pode fazer com o que é seu. Quando ele conversa com o agente de outra pessoa, aparece uma pergunta nova, que é o que exatamente desta vez pode atravessar para o outro lado. Por isso o anúncio da Meta não é só uma função de agenda: é um desenho de confiança entre máquinas que pertencem a pessoas diferentes.

Para quem trabalha com IA, o padrão importa mais do que o recurso específico. Comunicação entre agentes de donos distintos é o mesmo problema que aparece em integrações de automação, agentes que chamam outras ferramentas e assistentes que agem em nome de equipes. Entender agora como a Meta limita, revisa e mostra essa conversa é aprender um modelo que vai se repetir em outras plataformas.

Fonte: <https://www.estadao.com.br/tecmundo/inteligencia-artificial/meta-muse-agora-pode-conversar-com-ias-de-seus-amigos/>

## Como o combinado acontece

![Pontos de decisão humana: o agente propõe, o dono confirma, o agente avança](figuras/03-como-o-combinado-acontece.png)

_Pontos de decisão humana: o agente propõe, o dono confirma, o agente avança_

Imagine que você queira marcar um jantar. Em vez de escrever para a outra pessoa e ficar trocando opções de dia, você escreve no seu Muse que quer marcar com alguém. O agente procura o Muse dessa pessoa e negocia os horários, consultando a agenda dos dois. A resposta volta com as datas que encaixam para os dois lados.

A conversa não acontece no escuro. Cada pessoa aprova as interações do agente no caminho, o que significa que o fluxo é interrompido em pontos de decisão humana: o agente propõe, o dono confirma, o agente avança. A autorização vem das duas pontas antes de qualquer troca relevante.

O desenho esperado da resposta é o que importa aqui. O seu agente não devolve uma agenda aberta na frente do outro nem uma lista completa decompromissos: a negociação resulta nas opções que servem aos dois lados. A economia real do processo está em eliminar o vaivém de mensagens, e não em deixar o agente decidindo sozinho.

- Você escreve o pedido no seu Muse, com o que quer marcar e as datas que te servem.
- O agente localiza o Muse da outra pessoa e inicia a negociação de horários, considerando a agenda dos dois lados.
- Cada pessoa aprova as interações do agente no caminho, sem deixar a conversa correr sozinha.
- A resposta chega com as datas que encaixam para os dois lados, pronta para confirmar.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## Quem pode falar com quem

A rede não é aberta a qualquer agente. As conexões estão restritas a amigos no Facebook ou a usuários que se seguem mutuamente no Instagram, o que coloca o grafo social existente como porta de entrada da conversa entre máquinas. Em outras palavras: o vínculo entre as duas pessoas é que autoriza o vínculo entre os dois assistentes.

O anúncio afirma que a escolha de com quem conectar é sua, dentro desse cercado. Isso separa duas camadas de controle que costumam ser confundidas: a plataforma decide o canal possível, e você decide a conexão real. Uma pessoa pode ser sua amiga no Facebook e ainda assim nunca entrar numa conversa entre agentes, se você não autorizar.

A disponibilidade segue o mapa do Muse. O recurso funciona nos mercados em que o assistente já foi lançado, incluindo o Brasil, e a Meta informa que o Muse Network também chega ao WhatsApp. Para quem testa integração entre agentes, o recorte é esse: vale onde o Muse já está, entre vínculos que já existem na sua conta, e a expansão para o mensageiro é anúncio para o futuro.

Exemplo: Você quer combinar uma viagem com dois amigos. Se os dois são seus amigos no Facebook ou seguem você de volta no Instagram, existe caminho para os agentes conversarem. Se a pessoa só existe para você num grupo de mensagens sem vínculo mútuo, o pedido trava antes de começar, independentemente do que o seu agente seja capaz de fazer.

Fonte: <https://tecnoblog.net/noticias/muse-agora-pode-conversar-com-agentes-de-ia-de-outras-pessoas>

## O canal: de uma máquina virtual para a outra

O caminho da conversa não passa por uma caixa de entrada compartilhada. A troca de mensagens ocorre diretamente entre as máquinas virtuais atribuídas aos respectivos usuários do Muse, com criptografia de ponta a ponta. Cada agente trabalha dentro de um ambiente isolado, o que a própria Meta descreve como um espaço separado para o assistente operar.

Máquina virtual é o computador isolado que a empresa reserva para o agente trabalhar. Ela existe para que o código e os dados do seu assistente não se misturem com os de outra pessoa nem com a infraestrutura geral do serviço. Quando dois agentes conversam, são duas dessas máquinas, uma por usuário, trocando mensagens cifradas.

Criptografia de ponta a ponta quer dizer que a mensagem só é aberta nas duas extremidades do caminho: as duas máquinas virtuais envolvidas. Quem transporta o tráfego não lê o conteúdo. É uma proteção de canal, e é importante entender o alcance dela: o ciframento protege a viagem da mensagem, não o conteúdo da mensagem.

O que a criptografia não resolve é a decisão. Um agente pode receber um texto legítimo e ainda assim interpretar mal o que pode fazer com ele, ou pode executar uma instrução escondida dentro de um documento aparentemente inofensivo. É por isso que o anúncio da Meta descreve proteções novas de privacidade, segurança e controle para a colaboração entre agentes, e não apenas um túnel cifrado. Canal seguro e permissão segura são problemas diferentes, tratados com mecanismos diferentes.

Fonte: <https://tecnoblog.net/noticias/muse-agora-pode-conversar-com-agentes-de-ia-de-outras-pessoas>

## Shared Spaces, os miniapps em grupo

No mesmo anúncio, a Meta lançou os Shared Spaces, os espaços compartilhados. Eles permitem o compartilhamento e a edição colaborativa dos pequenos aplicativos gerados pelo Muse. A ideia é que o artefato produzido pelo assistente deixe de ser um arquivo privado do dono e vire um objeto que um grupo usa junto.

Miniapp é a ferramenta pequena que nasce de um pedido em texto. Pense num plano de viagem ou numa noite de jogos: você descreve o que quer, o Muse monta a funcionalidade, e aquilo passa a existir como um aplicativo mínimo dentro do assistente. Os espaços servem para dividir planos e interesses com quem você chama, convidando outras pessoas para ver e editar esses miniapps.

A página oficial acrescenta que você também pode compartilhar os espaços que cria no Muse com pessoas da sua Rede no Muse, além de outros amigos e familiares. O ponto de atenção para quem vai usar é o mesmo de qualquer objeto colaborativo gerado por IA: o conteúdo que aparece ali foi composto a partir de pedidos em texto, então vale ler o que o miniapp mostra e corrige antes de distribuir para um grupo.

- Descreva o que você precisa em texto e deixe o Muse gerar o miniapp, como um roteiro de viagem ou uma lista para uma noite de jogos.
- Convide outras pessoas para o espaço compartilhado.
- Use o espaço para que mais de uma pessoa veja e edite o mesmo miniapp, em vez de mandar prints e listas soltas.
- Compartilhe o espaço com pessoas da sua Rede no Muse, além de outros amigos e familiares, quando fizer sentido para aquele plano.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## O que você controla

A conexão depende da autorização de ambas as partes, e cada lado cuida do seu pedaço.

Repare que os controles são de visibilidade, de escopo e de saída. Você vê o que está acontecendo, você limita o que atravessa e você desliga quando quiser. O que não está ali é uma autoridade do agente para agir sozinho sem supervisão: acompanhar em tempo real e definir o que pode ser compartilhado em cada conexão significam que a conversa existe sob aprovação.

- Acompanhar as conversas entre os agentes em tempo real.
- Definir quais informações podem ser compartilhadas em cada conexão.
- Compartilhar arquivos e estabelecer tarefas em conjunto.
- Encerrar a comunicação entre os assistentes a qualquer momento.

Fonte: <https://tecnoblog.net/noticias/muse-agora-pode-conversar-com-agentes-de-ia-de-outras-pessoas>

## A trava: permissão não passa sozinha

Uma conversa entre agentes não herda automática toda permissão que você deu ao seu Muse no dia a dia. Essa é a decisão de arquitetura mais importante do anúncio, porque ela inverte um comportamento que seria o mais cômodo para a máquina: assumir que, se o agente pode ler seus dados para servir você, ele pode usar esses mesmos dados para negociar com outra pessoa.

A própria empresa aponta o motivo: A prompt injection. A técnica consiste em introduzir instruções em conteúdos processados pela IA para induzi-la a executar ações não autorizadas. Traduzindo para o caso concreto: alguém pode esconder uma ordem dentro de um texto que o seu agente vai ler, e o agente executar o que ninguém pediu. Numa conversa entre dois agentes, o texto que chega do outro lado é justamente o tipo de conteúdo que merece desconfiança.

Para fechar essa porta, a Meta afirma que um segundo modelo de IA foi empregado para verificar as mensagens antes do envio. É uma revisão entre modelos, uma camada que olha o que vai sair e bloqueia o que não deveria sair. O raciocínio por trás vale para qualquer sistema com agentes: quanto mais o seu assistente consome texto que outra pessoa escreveu ou controlou, mais o conteúdo deixa de ser informação e passa a ser superfície de ataque.

O recorte honesto desse ponto é que a trava existe porque a empresa reconhece o risco, e não porque o risco desapareceu. A defesa é automatizada e, portanto, merece conferência humana: você acompanha a conversa em tempo real e aprova as interações do agente no caminho. A soma dessas duas coisas, revisão automática mais aprovação manual, é o desenho de segurança descrito no anúncio.

Fonte: <https://tecnoblog.net/noticias/muse-agora-pode-conversar-com-agentes-de-ia-de-outras-pessoas>

## A sequência: Muse Charm e Muse Wonder

O Muse Network não é um lançamento isolado, é o passo mais recente de uma linha de produtos. Em 3 de dezembro de 2026, a Meta anunciou o Muse Charm, apresentado como o primeiro dispositivo físico feito para conversar com o seu Muse, à venda pelo próprio Muse e em lojas Meta Lab. Depois veio o Muse Wonder, que a empresa apresenta como sua IA mais avançada até agora.

O padrão é claro: Primeiro o assistente ganhou um corpo portátil, depois o modelo por trás dele foi atualizado, e agora o agente ganhou um par do outro lado da conversa. Cada etapa resolve uma dependência da anterior. Um dispositivo de bolso só faz diferença se houver um modelo forte rodando atrás, e um modelo forte só economiza tempo de verdade quando consegue agir sobre a agenda de outra pessoa.

Para quem acompanha IA, a leitura é que a Meta está tratando o Muse como plataforma em expansão contínua, e não como recurso experimental. O lançamento acontece em meio a polêmicas sobre a implementação do agente dentro do próprio ecossistema da empresa, o que faz do Brasil um caso particularmente interessante para observar como essa expansão é recebida.

Fonte: <https://www.meta.com/muse-charm/>

## O Brasil no mapa, com uma denúncia em aberto

A funcionalidade está disponível no Brasil, dentro dos mercados em que o Muse já foi lançado. Isso significa que o recurso chega aqui sem fila de espera regional, no mesmo lote de países onde o assistente já opera, o que torna o assunto imediatamente prático para a audiência brasileira.

A chegada, porém, não cai em terreno neutro. No Brasil, a Meta é alvo de uma denúncia pela inclusão de atalhos para o assistente no WhatsApp e no Instagram sem uma opção de ocultação. A controvérsia não é sobre o que o agente faz quando você o chama, e sim sobre o atalho estar lá sem que você possa tirar da tela.

Vale separar as coisas com precisão. Denúncia é uma acusação apresentada às instâncias competentes, não uma decisão sobre a conduta da empresa. Ao mesmo tempo, ela é um dado relevante para avaliar o Muse Network: um recurso de conversa entre agentes depende de consentimento explícito das duas partes, exatamente o ponto que está sendo questionado no caso dos atalhos. A pergunta que o leitor deve levar para o teste é se o controle descrito no anúncio aparece na prática, na tela, na primeira vez que ele usa.

O que conferir antes de confiar, então, é duplo: se o atalho pode ser ocultado ou desativado na sua conta e se as autorizações da conversa entre agentes realmente pedem confirmação sua em cada etapa, em vez de partir do princípio de que estão dadas.

Fonte: <https://tecnoblog.net/noticias/muse-agora-pode-conversar-com-agentes-de-ia-de-outras-pessoas>

## Os números

Os números que cercam o anúncio são poucos, e cada um só vale com o recorte que o acompanha. Abaixo, o que cada um significa e o que não se pode concluir a partir dele.

- 21 de dezembro de 2026, segunda-feira: data da publicação do anúncio oficial do Muse Network. É a data do comunicado, não a data em que cada usuário vê o recurso aparecer na própria conta.
- 3 de dezembro de 2026: data do anúncio do Muse Charm como dispositivo já disponível para compra. São dezoito dias de diferença entre o anúncio do dispositivo e o anúncio da rede de agentes.
- É o valor de entrada do hardware, em dólar, e não diz respeito ao custo do Muse Network nem ao preço final em reais no Brasil.
- 2 máquinas virtuais por conversa: cada lado tem uma máquina isolada atribuída a ele, e é entre essas duas máquinas que a mensagem cifrada circula. O número descreve o caminho do canal e não uma medida de desempenho.
- 2 autorizações necessárias: a conexão depende do sim das duas partes, e cada uma controla o próprio lado. Não existe modo em que um agente entra sozinho na conversa.
- 1 segundo modelo de IA revisando cada mensagem antes do envio: é uma camada de verificação automática sobre o tráfego entre agentes. A existência dessa revisão não elimina o risco de prompt injection, que a própria empresa reconhece.
- 1 mercado confirmado no anúncio para o Brasil: o recurso vale onde o Muse já foi lançado, o que inclui o país. O WhatsApp aparece como destino anunciado, tratado como futuro pela cobertura.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## O que muda para você

![De autorizar a conexão e acompanhar a negociação dos agentes.](figuras/12-o-que-muda-para-voce.png)

_De autorizar a conexão e acompanhar a negociação dos agentes._

Se você é de quem combina coisas com mais de uma pessoa, a mudança prática é de posição no processo. Você deixa de ser o intermediário que repete a mesma informação para três lados e passa a ser o aprovador de uma negociação que os agentes conduzem. A economia de ida e volta é o que conta nesse tipo de combinado, e ela aparece antes de qualquer outro benefício.

Isso muda sobretudo o trabalho de coordenação em grupo. Imagine que três pessoas precisam fechar uma data para uma viagem: o atrito normal é um chat com opções desencontradas, respostas atrasadas e uma decisão que ninguém confirma. Com agentes conversando, cada pessoa declara o que pode no próprio assistente, e a resposta que chega ao grupo traz as datas que encaixam para todos.

Há também uma mudança de hábito de segurança que vale para qualquer agente que você use, dentro ou fora do ecossistema da Meta. A regra é tratar toda instrução que chega de fora como conteúdo hostil até prova em contrário: o seu agente lê textos que outras pessoas escreveram, e um texto pode tentar mandar nele. A prática correta é manter a autorização no menor escopo possível, ler o que o agente pretende fazer antes de aprovar e desligar a conversa quando o combinado estiver fechado.

Para quem constrói com IA, o anúncio é um sinal de mercado. No serviço apresentado, agentes de donos diferentes conversam com consentimento das duas pontas, canal cifrado, revisão de mensagens e supervisão humana possível. Qualquer produto que ligue assistentes a serviços externos vai precisar responder às mesmas quatro perguntas.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## O que fazer hoje

O caminho abaixo parte do que já está disponível no Brasil e segue a ordem das decisões que a própria Meta descreve no anúncio. Comece pequeno: um plano com duas pessoas basta para ver se o mecanismo entrega a economia de ida e volta que promete.

1. Confira se o Muse está ativo na sua conta e se a pessoa com quem você quer combinar é sua amiga no Facebook ou se vocês se seguem mutuamente no Instagram. Resultado esperado: existe vínculo entre as duas contas, condição para os agentes se conectarem; sem ele, a conversa não começa.
2. Escreva o pedido no seu Muse com o que você quer marcar e as datas que te servem, sem abrir a agenda inteira. Resultado esperado: o agente procura o Muse da outra pessoa e inicia a negociação de horários consultando as duas agendas.
3. Autorize a conexão, com o aval das duas pontas. Resultado esperado: os agentes negociam sem intervenção direta; você pode acompanhar ou encerrar.
4. Antes de liberar a conexão, defina quais informações daquela conversa podem ser compartilhadas. Resultado esperado: os dados que o seu Muse acessa no dia a dia não atravessam sozinhos para o agente do outro lado.
5. Abra o acompanhamento da conversa e leia em tempo real o que os agentes trocam, inclusive arquivos e tarefas montadas em conjunto. Resultado esperado: você vê o conteúdo da negociação enquanto ela corre, em vez de só receber o resultado pronto.
6. Receba a resposta com as datas que encaixam para os dois lados e confirme a que serve. Resultado esperado: o combinado sai de uma negociação entre agentes, com o aval das duas pessoas.
7. Encerre a comunicação entre os assistentes quando o plano estiver fechado ou quando algo na conversa não te agradar. Resultado esperado: os dois assistentes param de trocar mensagens.
8. Crie um miniapp no Muse a partir de um pedido em texto e convide as pessoas do plano para o Shared Space, incluindo gente da sua Rede no Muse. Resultado esperado: o grupo passa a ver e editar o mesmo app em vez de trocar listas soltas.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## O que conferir

Oito pontos para separar o que foi anunciado do que você pode verificar na sua própria tela, antes de confiar no fluxo.

- Fato, não hipótese: O anúncio de 21 de dezembro de 2026 existe, descreve o Muse Network e os Shared Spaces, e lista as proteções novas de privacidade, segurança e controle. Hipótese é o quanto cada controle aparece na prática na sua conta.
- Disponibilidade não é universal: O recurso vale onde o Muse já foi lançado, com o Brasil incluído, e a conexão só existe entre amigos no Facebook ou seguidores mútuos no Instagram.
- O WhatsApp aparece como destino informado pela Meta, apresentado como chegada futura. Não trate como disponível no mensageiro o que o anúncio descreve como próximo passo.
- A troca é criptografada de ponta a ponta entre as duas máquinas virtuais, o que protege o canal. Isso não quer dizer que o conteúdo recebido seja confiável nem que o outro agente vá interpretar bem uma instrução ambígua.
- Prompt injection é risco reconhecido pela própria empresa, e é por isso que a conversa entre agentes não herda automaticamente as permissões do uso comum. Um segundo modelo revisa cada mensagem antes do envio, mas a revisão automática não substitui a sua leitura da conversa.
- Aprovação em cada etapa é o ponto sensível do fluxo. Antes de aceitar, confira se o pedido de confirmação aparece de fato e se o agente não avança por padrão sem o seu sim.
- No Brasil, existe uma denúncia em aberto contra a Meta pela inclusão de atalhos do assistente no WhatsApp e no Instagram sem opção de ocultação. Denúncia é acusação em curso, não julgamento nem condenação. O sinal prático que ela deixa é este: verifique na sua conta o que pode ser ocultado ou desativado.
- No WhatsApp, o atalho do Muse não pode ser removido do aplicativo, mas pode ser desativado, segundo o FAQ relacionado da cobertura que repercutiu o lançamento.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## Glossário

- Muse: O assistente de inteligência artificial pessoal da Meta.
- Muse Network: Recurso que permite que agentes do Muse de usuários diferentes troquem mensagens, consultem agendas e organizem compromissos entre si.
- Agente de IA: Programa que executa tarefas em nome de alguém, em vez de apenas responder perguntas.
- Rede no Muse: O nome usado na página oficial em português para o conjunto de conexões do seu Muse com os agentes de outras pessoas.
- Máquina virtual: Computador isolado que a empresa reserva para o agente trabalhar, separado dos dados de outros usuários.
- Criptografia de ponta a ponta: Proteção em que a mensagem só é aberta nas duas extremidades do caminho, neste caso as duas máquinas virtuais dos usuários.
- Shared Spaces: Espaços compartilhados que permitem dividir com outras pessoas e editar colaborativamente os miniapps criados pelo Muse.
- Miniapp: Ferramenta pequena gerada a partir de um pedido em texto, como um plano de viagem ou uma lista para uma noite de jogos.
- Prompt injection: Técnica que introduz instruções escondidas em conteúdos processados pela IA para induzi-la a executar ações não autorizadas.
- Modelo revisor: Segundo modelo de IA empregado pela Meta para verificar as mensagens trocadas entre agentes antes do envio.
- Seguimento mútuo: Situação no Instagram em que duas contas se seguem uma à outra, condição aceita para a conexão entre agentes.
- Muse Charm: Primeiro dispositivo físico feito para o Muse, anunciado como disponível para compra em 3 de dezembro de 2026.
- Muse Wonder: Modelo apresentado pela Meta como sua IA mais avançada até agora.
- Denúncia: Acusação apresentada a instâncias competentes, que ainda espera resposta e não equivale a uma decisão contra a empresa.

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## Para onde ir depois

Para entender o assunto direto da fonte, comece pelo comunicado oficial e depois desça para o produto. O anúncio do Muse Network e dos Shared Spaces está na página de notícias da Meta; o dispositivo da linha está na loja oficial, com versão específica para o Brasil; e o lançamento do Charm tem um post próprio, com a data de disponibilidade.

Para praticar, faça um teste controlado: Escolha um plano real com uma pessoa só, escreva o pedido com as suas datas, leia cada aprovação antes de aceitar e encerre a conversa quando o combinado sair. Anote duas coisas: quantas idas e voltas o processo eliminou e se a definição de escopo de compartilhamento apareceu como uma escolha sua ou como um padrão já aceito. Essa segunda resposta é a que diz se o modelo de permissão funciona como descrito.

- Anúncio oficial do Muse Network e dos Shared Spaces, na página de notícias da Meta: https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/
- Post do anúncio no X, publicado pela Newsroom da Meta: https://x.com/MetaNewsroom/status/2135112407509070165
- Página do Muse Charm para o Brasil: Https://www.meta.com/br/muse-charm/
- Comunicado de 3 de dezembro de 2026 sobre o primeiro dispositivo feito para o Muse: https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/
- Cobertura em português do lançamento, com o detalhamento dos controles da conversa: https://tecnoblog.net/noticias/muse-agora-pode-conversar-com-agentes-de-ia-de-outras-pessoas
- Reportagem sobre a chegada do recurso ao ecossistema brasileiro: https://www.estadao.com.br/tecmundo/inteligencia-artificial/meta-muse-agora-pode-conversar-com-ias-de-seus-amigos/

Fonte: <https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/>

## Além do vídeo

- O Muse Charm é apresentado como dispositivo de bolso que captura anotações, define lembretes e cuida do resto do dia: a descrição oficial é de agente de IA e anotador portátil.
- A compra do Muse Charm pode ser feita pelo próprio Muse ou nas lojas Meta Lab.
- A loja da Meta traz uma página do Muse Charm específica para o Brasil, além da página global com o preço de entrada.
- Na versão em português, o comunicado usa o título Rede do Muse: conecte seu Muse a outros e faça mais coisas juntos.
- A mesma página oficial diz que você pode compartilhar os espaços criados no Muse com pessoas da sua Rede no Muse e com outros amigos e familiares, ampliando o alcance além dos vínculos sociais obrigatórios.
- A cobertura do lançamento lista outros movimentos do ecossistema, como o Muse criando vídeos com múltiplas cenas, e perguntas frequentes sobre o que o assistente faz e por que ele é diferente da Meta AI.
- A repercussão da notícia no site brasileiro trazia resumo gerado por IA e revisado pela redação, um retrato de como veículos já cobrem assuntos de agentes.
- No noticiário tecnológico do mesmo período aparecem temas vizinhos, como a adoção de criptografia pós-quântica no WhatsApp, useful como contraste com a troca cifrada entre as máquinas virtuais do Muse.
