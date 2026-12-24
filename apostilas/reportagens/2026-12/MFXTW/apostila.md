# A loja pronta no Google AI Studio que você ainda não viu

_2026-12-24 · reportagem_

A Gallery do Google AI Studio abre com seis sites e aplicativos que já funcionam, loja, caixa de restaurante, painel de assinatura, site de restaurante, portfólio e página de evento —, e você personaliza conversando com o Gemini até publicar no ar num endereço .ai.studio. Esta apostila percorre item por item: o que cada estrutura entrega, que parte do trabalho ela resolve sozinha, quando escolher um modelo em vez de outro e como começar. Você vai saber abrir a galeria, trocar conteúdo real sem escrever código, entender o que significa cada botão da área de ferramentas, gerar a chave de API e sair da tela de teste para a primeira chamada à Gemini API. Fica claro também onde está o teto do link publicado, o que a Interactions API muda num agente com histórico e como ler os SDKs oficiais antes de levar um projeto para produção.

## Como usar esta lista

A lista reúne os seis modelos que abrem a Gallery do Google AI Studio. O que os seis têm em comum é o formato de entrada: cada um é um site ou aplicativo que já roda, e não um rascunho ou print de interface. A própria página descreve o caminho, escolher um modelo funcionando, personalizar com o Gemini e publicar no ar num endereço .ai.studio. Muda o formato da tela, não o procedimento.

Cada item abaixo diz o que a estrutura entregue faz, que parte do trabalho ela resolve sozinha, quando vale escolhê-la em vez de outra e como dar o primeiro passo. A frase em inglês dentro do bloco copiável é a descrição oficial daquele modelo na galeria, escrita como ela aparece na tela.

A lista serve para quem vende alguma coisa e precisa de uma tela funcionando rápido: produto, serviço, assinatura, cardápio, portfólio ou evento. Também serve para quem desenvolve e quer um esqueleto de interface já ligado a carrinho, controle de acesso ou agenda, em lugar de começar de uma página branca. Em ambos os casos o ganho é o mesmo: validar com conteúdo real antes de investir em construção.

O ponto de partida é escolher pelo formato da tela que o seu cliente usa, e não pelo setor em que você trabalha. Dois dos seis modelos atendem restaurante, com propostas diferentes justamente por causa disso.

Fonte: <https://aistudio.google.com>

## Por onde começar

Os passos abaixo funcionam para qualquer um dos seis modelos. Eles servem tanto para quem nunca abriu o AI Studio quanto para quem já usa o playground e nunca entrou na galeria.

1. Abra a galeria do Google AI Studio no navegador, em aistudio.google.com, e entre na área de modelos prontos. Resultado esperado: uma tela com o site ou aplicativo funcionando, e não um formulário de configuração vazio.
2. Desça até o fim da fileira e toque em 'Browse all templates' para ver que os seis modelos são o começo da lista, não o total. Resultado esperado: a noção do tamanho real do acervo antes de escolher.
3. Escolha o modelo mais perto do que você vende, mesmo que ele seja de outro ramo: vende curso, comece pela página de evento; vende serviço, comece pelo portfólio. Resultado esperado: uma estrutura com conteúdo de exemplo que já parece o seu produto.
4. Peça ao Gemini, em texto livre, a troca de foto, nome, preço, item de cardápio ou item da sua lista de serviços. Resultado esperado: o conteúdo muda e a estrutura continua de pé, vitrine, carrinho, painel ou linha do tempo intactos.
5. Publique no endereço .ai.studio que sai da própria galeria e abra esse link no celular. Resultado esperado: a página funciona fora do navegador onde você a montou, e alguém usa de verdade.
6. Mande o link para três clientes reais e registre as respostas que voltarem. Resultado esperado: a prova de que o formato serve vem deles, e não da sua intuição.
7. Se o teste agradar, gere a chave de API no painel e use o botão de código para receber o trecho na linguagem que você já usa. Resultado esperado: o projeto deixa de depender da tela do navegador.

```
Browse all templates
```

Fonte: <https://aistudio.google.com>

## O que é o Google AI Studio antes de qualquer modelo

O Google apresenta o AI Studio como a forma mais rápida de começar a construir com o Gemini, a família de modelos generativos multimodais de nova geração. Multimodal quer dizer que a mesma família lida com texto, imagem, áudio e vídeo, e não só com um deles. A página do produto divide o ambiente em duas portas: o playground, onde você conversa com o modelo, e a galeria de modelos prontos, onde um site ou aplicativo já roda.

No playground você abre o navegador, escolhe o modelo no seletor e escreve o prompt, que é o pedido em texto livre. A resposta aparece na hora. O mesmo prompt pode ser repetido em modelos diferentes antes de qualquer decisão, e é aí que a comparação vale o tempo: a diferença prática entre modelos não aparece na descrição do produto, aparece no seu texto real, com o seu assunto.

O quickstart, o guia de primeiros passos na documentação da Gemini API, está datado de 30 de julho de 2026 e descreve exatamente essa sequência: experimentar modelos, testar prompts diferentes e, quando chegar a hora de construir, sair para o código. É o documento oficial que amarra a fase de teste à fase de produto, e o motivo pelo qual vale a pena lê-lo antes de montar qualquer arquitetura própria.

Fonte: <https://ai.google.dev/aistudio>

## Ecommerce storefront

O primeiro modelo da galeria é uma loja completa: vitrine de produtos, carrinho e checkout em quatro etapas. Checkout é a sequência de telas até o cliente fechar a compra, e é também a parte que mais atrasa quem monta uma loja do zero, porque cada etapa depende das outras, preço, quantidade, resumo do pedido, confirmação. Um erro na terceira etapa derruba a conversão inteira.

Aqui as quatro etapas já existem e já estão ligadas à vitrine e ao carrinho, todas montadas pela galeria. Nenhuma delas existe porque você escreveu alguma linha de código: você aponta o que quer mudar e o Gemini refaz na sua frente. O trabalho que sobra é de conteúdo, foto, nome e preço de cada produto, além do texto que descreve o que você vende, que é a parte que ninguém automatiza bem no lugar de quem conhece o produto.

Escolha este modelo quando o objetivo é receber pedido de um catálogo que cabe numa vitrine e testar se as pessoas chegam ao fim do caminho de compra. Para catálogo com regra de preço complexa, integração com estoque próprio ou múltiplas moedas, a loja cumpre o papel de protótipo que se mostra a cliente, e não de sistema definitivo.

- Tecnologia: Site de loja montado no Google AI Studio com galeria de produtos, carrinho e checkout em quatro etapas, todos ligados entre si.
- Como começar: Abra o modelo na galeria e peça ao Gemini a troca de foto, nome e preço de um produto. A estrutura permanece igual, e só o conteúdo muda.
- Primeiro teste real: Escreva a descrição de um produto seu de verdade, publique no link .ai.studio e percorra as quatro etapas do checkout no celular antes de mandar para alguém.

```
An online store with a product gallery, cart and four-step checkout.
```

Fonte: <https://aistudio.google.com>

## Restaurant POS and kitchen display

O segundo modelo é o caixa do restaurante com a tela da cozinha, e as reservas ficam no mesmo painel. POS é o ponto de venda: o lugar onde o pedido entra e de onde ele sai para quem cozinha. É um modelo de operação, não de vitrine, a pessoa que usa é a equipe da casa, e não o cliente.

Ele importa porque separa duas telas que costumam se misturar: a de quem anota e a de quem produz. Quando as duas estão no mesmo console, o pedido muda de status uma vez, e o histórico fica inteiro num só lugar, inclusive a agenda de reservas, que normalmente mora numa planilha à parte e vive desatualizada.

Serve de molde para qualquer negócio com fila e agenda: oficina, clínica, barbearia, curso. A troca é de vocabulário, o cardápio vira a sua lista de serviços, a mesa vira o box ou a sala, a reserva vira o horário marcado, e a estrutura continua de pé. É o exemplo mais claro de por que escolher pelo formato da tela e não pelo setor.

- Tecnologia: Ponto de venda com tela de cozinha e painel de reservas em uma única interface.
- Como começar: Abra o modelo e peça ao Gemini a substituição do cardápio pela sua lista de serviços, mantendo os campos de pedido e o fluxo até a tela da cozinha.
- O que conferir na tela publicada: Se o pedido aparece na tela da cozinha depois de entrar no caixa, e se a reserva ocupa o mesmo painel ou uma área separada.

```
A restaurant point of sale with a kitchen display and bookings.
```

Fonte: <https://aistudio.google.com>

## SaaS admin dashboard

O terceiro modelo é o painel de controle de um software por assinatura, descrito como um console multi-tenant com papéis, cobrança e registro de auditoria. Multi-tenant significa várias empresas usando o mesmo sistema, cada uma com seu acesso, sem enxergar os dados das outras. Essa é a arquitetura padrão de todo produto vendido por assinatura, e é o detalhe que mais surpreende quem chega do lado do site institucional.

Dentro do console já vêm papéis de usuário, cobrança e o histórico de quem fez o quê. Em produto recorrente, o esforço técnico raramente está na tela bonita: está em permissão e fatura. Um cliente que não consegue adicionar um funcionário com acesso limitado, ou que não entende uma cobrança do mês, cancela por motivos que não aparecem no uso comum do sistema.

Por isso o modelo é útil de dois jeitos. Se você vende algo recorrente, ele é o esqueleto pronto do seu painel. Se o seu produto é de uso individual, ele funciona como mapa do custo que você ainda não tem, controle de acesso e histórico de auditoria chegam juntos no dia em que a primeira empresa contratar.

- Tecnologia: Console administrativo multi-tenant, com papéis de usuário, módulo de cobrança e registro de auditoria.
- Como começar: Abra o modelo e peça ao Gemini para renomear os papéis de usuário com os nomes do seu time, e trocar o nome das empresas de exemplo pelo do seu cliente piloto.
- O que observar: Como a tela separa os dados de uma empresa dos dados da outra, e onde o histórico de ações fica visível para quem administra.

```
A multi-tenant admin console with roles, billing and audit logs.
```

Fonte: <https://aistudio.google.com>

## Restaurant website

O quarto modelo é o site do restaurante, com cardápio sazonal, sacola de pedidos e reservas. Ele divide a lista com o caixa da cozinha porque atende outra pessoa: aqui o usuário é o cliente que escolhe o que comer do outro lado da tela, e não a equipe que recebe o pedido.

Ter dois modelos para o mesmo ramo é a melhor demonstração de que a escolha é pelo formato da tela. Um mostra o cardápio e organiza o pedido do visitante; o outro sustenta a operação da casa, do caixa até a cozinha. Dizer 'trabalho com restaurante' não decide nada; dizer 'preciso que o cliente monte o pedido sozinho' decide.

O cardápio sazonal é o detalhe que mais economiza tempo no dia a dia, porque trocar o menu a cada estação é manutenção de conteúdo, e conteúdo se troca conversando com o Gemini, sem abrir o código da página. A sacola de pedidos e a reserva existem para que a mesma tela receba a intenção do cliente em vez de devolvê-lo a uma ligação.

- Tecnologia: Site público com cardápio sazonal, sacola de pedidos e reservas.
- Como começar: Peça ao Gemini a troca dos itens do cardápio pela sua lista atual e a reescrita das descrições com o tom do seu estabelecimento, sem mexer na organização da página.
- Comparação útil: Abra este modelo ao lado do 'Restaurant POS and kitchen display' para ver, na prática, a diferença entre a tela do cliente e a tela da operação.

```
A restaurant site with a seasonal menu, order bag and reservations.
```

Fonte: <https://aistudio.google.com>

## Interior architect portfolio

O quinto modelo é o portfólio de um estúdio de arquitetura de interiores, com linha do tempo do processo e sete estudos de caso, cada um com seu projeto. Estudo de caso é um projeto contado em bloco próprio: o problema que chegou, a decisão que foi tomada e o que saiu dela.

A linha do tempo do processo é o que diferencia um portfólio de uma galeria de fotos. A galeria mostra o resultado; a linha do tempo mostra como o trabalho saiu do briefing até a entrega, e é exatamente isso que quem contrata serviço quer ver, porque é o que dá para cobrar depois. Quem presta serviço, design, consultoria, engenharia, fotografia, desenvolvimento, mostra competência no mesmo formato.

Nada aqui é exclusivo de arquiteto. A regra de uso é trocar as fotos e o texto pelos seus projetos e manter a espinha dorsal, que é provar competência sem texto de vendas: a sequência de etapas faz o argumento no lugar do adjetivo. Para quem vende curso, consultoria ou serviço técnico, é o caminho mais curto entre 'tenho trabalho' e 'o cliente consegue ver o trabalho'.

- Tecnologia: Site de portfólio com linha do tempo do processo e sete estudos de caso.
- Como começar: Peça ao Gemini a substituição das fotos e títulos pelos seus projetos e a reescrita de cada estudo de caso em três partes, problema, decisão, entrega.
- Exercício que funciona: Preencha primeiro os três estudos de caso mais fortes e deixe os quatro restantes no ar. Estrutura completa com conteúdo fraco convence menos do que estrutura parcial com conteúdo bom.

```
A studio portfolio with a process timeline and seven case studies.
```

Fonte: <https://aistudio.google.com>

## Event landing page

O sexto modelo é a página de um evento: Site de conferência com agenda, lista de palestrantes e ingressos. Landing page é a página única que recebe o público de uma campanha e leva a pessoa até o botão de compra. Ela existe para uma coisa só, e por isso converte mais do que um site institucional onde o visitante se perde.

Os três blocos que costumam travar um lançamento, agenda, palestrantes e ingresso, já existem na estrutura e já estão na mesma página. Isso significa que a discussão sobre data, formato da programação e preço do lote pode acontecer em cima de uma tela funcionando, em vez de acontecer em uma apresentação de slides.

Agenda, palestrantes e ingresso servem para congresso, workshop, aula aberta e lançamento de produto. Quem tem um produto que precisa de página rápida encontra aqui o menor caminho para testar apelo, oferta e data antes de marcar reunião com desenvolvedor. Se a sua dúvida é se o evento vale, esta é a seção da lista que responde mais barato.

- Tecnologia: Página única de evento com agenda, lista de palestrantes e ingressos.
- Como começar: Peça ao Gemini a troca da agenda pela sua programação, dos palestrantes pelo seu time ou convidados, e dos lotes pelos seus preços.
- Teste de leitura: Mostre a página publicada a alguém que não sabe o que você faz. Se a pessoa souber dizer o que é, quando é e quanto custa, a estrutura está cumprindo a função.

```
A conference site with a schedule, speakers and passes.
```

Fonte: <https://aistudio.google.com>

## Os modelos que sustentam tudo

Os seis modelos prontos rodam em cima de um cardápio de modelos que o Google mantém no mesmo lugar, junto do playground e da galeria. Entender o cardápio importa porque a escolha da tarefa define qual modelo usar, e a escolha errada produz um resultado que parece problema de inteligência quando é problema de ferramenta.

O Gemini 4 é o mais capaz em raciocínio, o que significa que serve para o que exige pensar antes de responder: resumir um contrato, comparar duas configurações, decidir uma estrutura. Nano Banana gera imagem, Veo gera vídeo, e o Omni cuida de edição e criação de vídeo de nova geração. Gemini TTS lê texto em voz alta, com controle sobre como a fala sai, e Gemini Live conversa em tempo real, ouvindo e vendo. Lyria faz música com padrão profissional.

A consequência prática para quem usa um dos seis modelos prontos é direta: a foto de produto da vitrine, o texto lido no anúncio e o vídeo do lançamento não vêm do mesmo lugar. Pedir raciocínio a um modelo de imagem ou vídeo a um modelo de voz é o erro mais comum de quem chega do prompt solto. A escolha é pela tarefa, não pela fama do nome.

- Gemini 4: O modelo mais capaz em raciocínio.
- Nano Banana: Geração de imagem de alta qualidade.
- Veo: Geração de vídeo de alta fidelidade.
- Omni: Edição e criação de vídeo de nova geração.
- Gemini TTS: Geração de fala a partir de texto, controlável.
- Gemini Live: Interação de voz e vídeo em tempo real.
- Lyria: Geração de música com padrão profissional.

Fonte: <https://aistudio.google.com>

## Ferramentas ligadas antes de rodar

![As ferramentas que você liga na tela de prompt antes de rodar o modelo.](figuras/11-ferramentas-ligadas-antes-de-rodar.png)

_As ferramentas que você liga na tela de prompt antes de rodar o modelo._

Antes de rodar, você abre a área de ferramentas da tela de prompt e liga o que o modelo pode usar. As opções apresentadas são saída estruturada, execução de código, chamada de função, 'Grounding with Google Search' e contexto de URL. A seção de ferramentas na página do produto descreve chamada de função extensível e suporte nativo a ferramentas, incluindo a ancoragem em Search e Maps.

Cada caixa resolve um modo diferente de errar. Saída estruturada faz o modelo devolver campos previsíveis em vez de texto solto, o que importa quando a resposta vai direto para uma planilha, um banco ou outro programa. Execução de código permite que o modelo rode instruções e traga o resultado calculado, em lugar de estimar de cabeça. Chamada de função é a porta para o seu próprio sistema entrar na conversa e responder o que o modelo não sabe.

'Grounding with Google Search' faz o modelo consultar a busca e devolver o que achou; contexto de URL faz o mesmo com um endereço que você cola. Juntas, essas duas caixas são o que tira a resposta da categoria de chute bem escrito: o modelo passa a ter de onde veio o dado. Na prática, você monta a configuração como monta formulário, marcando caixas, e o custo de esquecer de marcar aparece na resposta.

- Ligue 'Grounding with Google Search' quando a pergunta depende de algo que mudou: preço, disponibilidade, data, quem anunciou o quê.
- Ligue contexto de URL quando você já tem a página de referência e quer a resposta em cima dela, e não em cima da memória do modelo.
- Peça saída estruturada sempre que o resultado for consumido por um programa, e não lido por uma pessoa.
- Confira a fonte que voltou junto da resposta. Ferramenta ligada não é ferramenta correta: a qualidade do que o modelo acha é a qualidade do que a busca e a página entregam naquele momento.

Fonte: <https://ai.google.dev/aistudio>

## O limite aparece no link: .ai.studio, chave de API e painel de consumo

A galeria publica o resultado no ar, mas o endereço que nasce dali termina em .ai.studio, e não no seu domínio. Para mostrar uma proposta, rodar um teste com cliente ou validar um formato de página, isso é conveniência. Para um produto que vai receber tráfego pago com a sua marca no endereço, é um teto, e é melhor descobrir isso na segunda semana do que no dia do lançamento.

Quando o projeto sai de teste e vira produção, entra a chave de API, que libera o uso do modelo fora da tela do navegador. O botão oficial na página é 'Get an API key', e o painel correspondente reúne as chaves e o acompanhamento do uso de recursos no mesmo lugar. Um painel só para as duas coisas é proposital: quem controla acesso e consumo juntos percebe cedo o que cada real consumido está entregando.

A leitura é objetiva: Use o modelo pronto para validar com cliente de verdade antes de falar em servidor próprio. A validação é barata, rápida e publica sozinha; a produção exige chave, endereço próprio e atenção ao consumo. Nessa ordem, o projeto aprende com o mercado antes de gastar com infraestrutura.

- Antes de publicar: Decida se o link .ai.studio resolve a conversa que você vai ter, proposta, teste, aprovação de layout.
- Ao gerar a chave: Trate o valor como senha. Uma chave exposta é outra pessoa consumindo o seu recurso.
- No painel de uso: Anote o consumo da semana de teste para ter base de comparação antes de qualquer contrato de servidor.

```
Get an API key
```

Fonte: <https://ai.google.dev/aistudio>

## Do ajuste ao código: Get code e a primeira chamada em cerca de um minuto

Quando o ajuste agrada, existe um botão na interface que devolve o trecho de código pronto. O quickstart afirma que a página serve para experimentar modelos e prompts e que, quando você estiver pronto para construir, é só selecionar 'Get code' e a linguagem de programação preferida para usar a Gemini API. Você escolhe a linguagem que já usa e recebe o caminho para chamar o Gemini do seu sistema, sem depender da tela do navegador.

O guia de primeiros passos da Gemini API promete a primeira chamada em cerca de um minuto, e é por aí que você mede o tamanho real do degrau entre a galeria e o seu produto. Requisição, nesse contexto, é mandar um texto e receber a resposta do modelo pelo programa, e não pela janela de conversa: o mesmo prompt que você digitou passa a ser escrito pelo seu sistema, com o mesmo resultado.

Os SDKs oficiais cobrem Python, JavaScript, Go, Java e C++, cinco linguagens para a mesma chave. SDK é o pacote pronto da linguagem, que trata de conexão, autenticação e formatação para você não reimplementar nada disso. Escolha a linguagem que seu time já usa: trocar de linguagem hoje não traz vantagem técnica, e chave, cota e consumo são os mesmos em todas elas. A mesma conversa que montou a vitrine vira peça de produto, e ninguém precisou decorar sintaxe para chegar até aqui.

- No playground ou na galeria, finalize o prompt e a configuração de ferramentas antes de tocar no botão. O código devolve exatamente o que a tela está fazendo.
- Depois de gerar a chave, rode a primeira chamada fora do navegador e confirme que a resposta chega igual à da tela.
- Se a resposta divergir, confira se a configuração de ferramentas foi junto no trecho gerado: caixa marcada na tela não é caixa marcada no código.

```
Get code
```

Fonte: <https://ai.google.dev/gemini-api/docs/ai-studio-quickstart>

## Interactions API: agentes que lembram da conversa

Para quem quer ir além de uma resposta solta, existe a Interactions API, descrita como a forma de construir agentes com estado e múltiplos turnos, com histórico e execução de ferramentas administrada pelo próprio serviço. Traduzindo: o serviço guarda a linha da conversa e chama as ferramentas por você, em vez de receber tudo pronto a cada mensagem.

Sem isso, cada turno é uma amnésia. Você reexplica o contexto na mensagem seguinte, monta o histórico manualmente e a automação trava no meio do caminho assim que alguém muda de assunto. O esforço economizado aparece na segunda mensagem, não na primeira, é exatamente por isso que a diferença é invisível num teste rápido e decisiva num produto em uso.

A mesma página do produto descreve, na seção de ferramentas, chamada de função extensível e suporte nativo a ferramentas, incluindo a ancoragem em Search e Maps. Use a Interactions API quando o fluxo exige mais de uma rodada, atendimento, assistente interno, acompanhamento de processo, e fique na chamada direta do quickstart quando a pergunta é isolada: mais simples de manter, mais fácil de depurar.

- Sinal de que você precisa dela: O seu prompt de hoje começa copiando a conversa de ontem.
- Sinal de que você não precisa: Uma pergunta, uma resposta, nada depois.
- O que fica mais barato com ela: Estado da conversa, retomada de assunto e execução de ferramentas, tudo no serviço, e não no seu código.

Fonte: <https://ai.google.dev/aistudio>

## Três produtos que já rodam sobre a mesma API

Na seção 'How developers build with Gemini API', o Google publica três estudos de caso de times que construíram com a Gemini API: re:cap, Calm Studios e AddGlow. O valor da leitura não está no nome das empresas nem no resultado que elas obtiveram; está no desenho do caminho: produto real rodando sobre a mesma API cuja chave aparece no painel que você acabou de ver.

Para quem decide por comparação, isso reduz a dúvida de rota. Se o seu produto cabe naquele formato, você não está inventando trajeto, está entrando numa estrada que já tem trânsito, com as escolhas técnicas já tomadas por alguém que já respondeu a perguntas parecidas.

Leia cada estudo com três anotações: Que problema o produto resolve, que partes da API ele usa e qual trecho do fluxo você reconhece no seu. Essa terceira coluna é a que importa, porque é ela que transforma leitura de caso em decisão de projeto, inclusive a decisão de parar na galeria e não ir para código ainda.

- Anote o que o caso mostra como problema e o que o seu cliente reclama: a distância entre os dois é o seu escopo.
- Compare o modelo de preço do caso com a sua conta de consumo no painel antes de copiar qualquer arquitetura.

Fonte: <https://ai.google.dev/aistudio>

## Cuidados

Os seis modelos são rápidos de abrir, e é justamente aí que mora o risco: uma tela que parece pronta tende a ser prometida como pronta. Antes de mostrar qualquer um deles como entrega, confira na tela publicada o que a descrição oficial afirma.

- O endereço publicado pela galeria termina em .ai.studio, e não no seu domínio. Produção pede chave de API e endereço próprio.
- As descrições funcionais, checkout em quatro etapas, console multi-tenant com papéis, cobrança e auditoria, portfólio com sete estudos de caso, são as da galeria. Abra o modelo e confirme cada item na tela antes de citar a um cliente.
- A referência de datas é o quickstart de 30 de julho de 2026. Documentação de produto de IA muda rápido: confira a página antes de repetir número, botão ou passo para outra pessoa.
- Grounding com Google Search e contexto de URL dependem do que a busca e a página entregam naquele momento. Dado de terceiros, preço, disponibilidade, data de anúncio, só vale com a fonte aberta ao lado.
- O botão de código devolve o trecho na linguagem escolhida, mas não leva junto o seu conteúdo nem a sua regra de negócio. A integração continua sendo trabalho de quem implementa.
- A escolha do modelo do cardápio é pela tarefa: raciocínio, imagem, vídeo, voz, tempo real e música são jobs diferentes, e errar o job custa mais caro do que errar o prompt.
- Escolher o template pelo setor engana. Restaurante tem dois modelos na mesma lista; o que decide é o formato da tela e quem vai usar.
- Consumo de recurso é medido no painel onde ficam as chaves. Quem valida com cliente real antes de pensar em servidor próprio evita pagar por uma arquitetura que o teste ainda não pediu.

Fonte: <https://ai.google.dev/aistudio>

## Glossário

- Prompt: O pedido que você escreve em texto livre para o modelo responder.
- Playground: A área do AI Studio onde você conversa com o modelo e compara respostas.
- Gallery: A área do AI Studio com sites e aplicativos que já funcionam e podem ser personalizados.
- Multi-tenant: Um mesmo sistema atendendo várias empresas, cada uma com seu acesso e seus dados separados.
- Checkout: A sequência de telas entre o carrinho e a compra fechada.
- POS (ponto de venda): O terminal onde o pedido entra e segue para produção ou faturamento.
- Registro de auditoria: O histórico de quem fez o quê e quando dentro do sistema.
- Landing page: Página única feita para receber o público de uma campanha e levá-lo a uma ação.
- Estudo de caso: Um projeto contado em bloco próprio, do problema à entrega.
- Chave de API: O código que libera o uso do modelo por programa, fora da tela de conversa.
- Requisição: Mandar um texto e receber a resposta do modelo pelo programa, e não pela janela de chat.
- SDK: O pacote pronto de uma linguagem que cuida da conexão com a API para você não reimplementar nada.
- Saída estruturada: Resposta devolvida em campos previsíveis, feita para ser lida por outro sistema.
- Execução de código: O modelo roda instruções e devolve o resultado calculado, em vez de estimar.
- Chamada de função: O modelo aciona uma função externa para obter informação ou executar uma ação.
- Grounding: Ancorar a resposta em fonte consultada, como a busca no Google ou uma URL.
- Contexto de URL: Dar ao modelo um endereço que você cola para que a resposta saia daquele conteúdo.
- Interactions API: A camada que mantém histórico e executa ferramentas em agentes de vários turnos.
- TTS: Conversão de texto em fala, para o modelo ler o que foi escrito.
- Endereço .ai.studio: O link público gerado ao publicar um modelo da galeria.

Fonte: <https://ai.google.dev/aistudio>

## Para onde ir depois

O passo de amanhã é abrir a galeria do AI Studio e sair dela com um link no celular de outra pessoa. Todo o resto, chave, código, agente com histórico, vem depois da primeira prova de uso.

- Abra a Gallery em aistudio.google.com e escreva, para cada um dos seis modelos, uma frase sobre o que ele resolveria no seu negócio hoje.
- Escolha o modelo mais perto do que você vende, mesmo que seja de outro ramo, troque texto e imagem conversando com o Gemini e publique no link .ai.studio.
- Mande o link para três clientes reais e liste as três mudanças que as respostas pedirem. Essa lista é o seu plano de ajuste.
- Leia o AI Studio quickstart em ai.google.dev/gemini-api/docs/ai-studio-quickstart para experimentar modelos, comparar prompts e sair pelo botão de código.
- Gere sua chave de API no painel do AI Studio e acompanhe o uso de recursos no mesmo lugar, ainda durante a fase de teste.
- Se o próximo passo for código, instale o SDK oficial da sua linguagem entre Python, JavaScript, Go, Java e C++ e faça a primeira chamada com a sua chave.
- Quando o fluxo exigir mais de uma rodada, estude a Interactions API antes de tentar colar o histórico da conversa no prompt manualmente.
- Leia os três estudos de caso da página do produto e anote qual parte do fluxo de cada um aparece no seu.

Fonte: <https://ai.google.dev/gemini-api/docs/ai-studio-quickstart>

## Além do vídeo

- A página do AI Studio organiza a entrada por perfil de uso, com as opções 'For tinkerers', 'For builders', 'For developers' e 'For learners'.
- O menu lateral do produto traz History, My apps, Gallery, Dashboard e Documentation, além de um artigo de apoio sobre como redes neurais aprendem.
- A conversa de exemplo exibida na página pede a explicação de uma rede neural em três passos que uma criança de 12 anos entenda, e o modelo responde em chutar, comparar e ajustar.
- Abaixo da galeria aparecem três ideias de app já escritas: 'A conversational language learning app', 'An app to remove backgrounds' e 'Help me design my dream garden'.
- No seletor de modelos da tela de prompt, o Gemini aparece como 'Gemini 4 Neon', com o identificador 'gemini-4-neon'.
- Entre os atalhos da tela de prompt estão os chips 'Point and speak' e 'Link to infographic'.
- O bloco de ferramentas da página resume a capacidade externa em 'Extensible function calling and native tool support, including Search and Maps grounding'.
- A área de aprendizado da página separa 'Prompting strategies', para escrever prompts que dão respostas mais claras e confiáveis, e 'Models', que diz para que serve cada modelo e quando usar.
