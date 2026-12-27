# O Ultra agora entra em agente que não é do Google

_2026-12-27 · reportagem_

O Google abriu o plano Ultra para sete agentes de código que não são dele, Amp, fx (Vercel), Hermes Agent, OMP, OpenClaw, OpenCode e Pi, em um piloto de 30 dias, de 9 de dezembro de 2026 até 9 de janeiro de 2027, com uma cota mensal separada que não consome os limites do Antigravity, do app do Gemini nem do AI Studio. Esta apostila explica o que a conexão libera (quatro modelos, com funções diferentes em cada etapa do trabalho) e o que ela deliberately não libera: só permissão de inferência, sem Gmail, Drive, Chat, conversas do app, cobrança da nuvem ou suas chaves de API. Você vai saber ligar o plano na prática, pela opção oficial de cada app, entender quem pode entrar e quem fica de fora, e saber o caminho quando a cota do mês acaba. Sai daqui com um teste montado: uma tarefa semanal sua rodando nos dois lados com o mesmo pedido, e um critério próprio para decidir se o agente de fora assume parte da rotina ou se o trabalho pesado continua em casa.

## O contexto

Google AI Ultra é a assinatura pessoal que coloca o Gemini 4 no Antigravity, no app do Gemini e no AI Studio. Em 9 de dezembro de 2026, o Google anunciou um piloto que muda esse perímetro: assinantes do Ultra podem usar o próprio plano pessoal para chamar modelos Gemini 4 direto dentro de agentes de código de outras empresas, com uma cota mensal separada, até 9 de janeiro de 2027. Com o piloto, a assinatura pessoal passa a valer como credencial em ferramentas que o Google não faz.

Vale fixar o que é um agente de código, porque todo o resto depende disso. É a ferramenta que recebe uma tarefa e executa em etapas, quase sozinha: ela lê o projeto, decide qual arquivo mexer, roda comandos, corrige o próprio erro e volta com o resultado. Dentro de cada um dos sete apps da lista você troca o modelo da casa por um do Google. Nenhuma das sete ferramentas é do Google, e isso é o incômodo produtivo da notícia.

O anúncio veio com um recado grudado, e ignorá-lo leva a conclusão errada. Abrir a assinatura para fora não é mudança de casa. Para código pesado de todo dia, o Antigravity continua sendo o lugar principal do plano Ultra, com os maiores limites semanais e a integração mais profunda com o Gemini 4. O que mudou é o alcance da assinatura, não o centro de gravidade.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## O piloto: 30 dias e cota separada

A janela tem 30 dias: De 9 de dezembro de 2026 até 9 de janeiro de 2027. Dentro dela, cada mês entra com uma cota separada, criada só para rodar nas ferramentas de fora. O número que importa aqui não é um volume de requisições, e sim a natureza dessa cota: ela é paralela ao resto da assinatura, e é isso que torna o teste possível sem canibalizar o produto principal.

Para quem já paga, o alívio concreto é este: nada do uso de dentro é consumido. Os limites do Antigravity, do app do Gemini e do Google AI Studio ficam intactos. Em outras palavras, experimentar fora não rouba folga de dentro. Quem trabalha o dia inteiro no Antigravity não acorda com o teto mais baixo porque resolveu testar um concorrente no fim de semana.

O acesso não tem cobrança extra do Google durante o piloto. Cada aplicativo, porém, pode cobrar separadamente a própria hospedagem e os recursos dele. Antes de rodar um trabalho longo em qualquer um dos sete, confira na página de preços do app o que é do Google e o que é do fabricante da ferramenta.

No anúncio, a recepção do Gemini 4 Neon foi incrível, e o piloto leva o modelo a mais fluxos de trabalho. O que o Google aprender com os desenvolvedores até 9/1/2027 guia a próxima etapa, incluindo estender o piloto e chamar mais parceiros. Traduzindo: quem testar agora entra na amostra que decide o formato final do programa, e não apenas aproveita uma cortesia temporária.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Os 7 agentes de código que entraram na lista

São 7 nomes na lista de entrada, e um detalhe de atribuição costuma ser errado em resumo de terceira mão: o fx é da Vercel, enquanto o Amp é produto separado, sem vínculo com a Vercel nesse anúncio. Completam a lista Hermes Agent, OMP, OpenClaw, OpenCode e Pi. Em todas elas, o plano aparece como uma opção nativa de provedor de modelo, e não como um contorno.

A lista e o guia de uso ficam juntos em aistudio.google.com. Antes de instalar qualquer coisa, confirme ali se o app que você já usa está entre os elegíveis: pilotos mudam, e a lista oficial é o que vale, não o que circula em post de rede social. Abaixo, o endereço curto de cada um, como consta no anúncio.

- Amp: ampcode.com
- fx (Vercel): fx.sh
- Hermes Agent: Hermes-agent.nousresearch.com
- OMP: stencil.so
- OpenClaw: Openclaw.ai
- OpenCode: Opencode.ai
- Pi: pi.dev

Fonte: <https://aistudio.google.com>

## Como ligar o Ultra dentro do agente

A ligação é curta e igual nos sete apps, porque passa pelo mesmo caminho: as configurações de provedor de modelo do agente. O ponto que decide se tudo deu certo não é o clique no app, e sim o que aparece no navegador: a tela de login do Google precisa mostrar o nome do parceiro. Se o nome do app não aparece ali, você não está no fluxo oficial e deve parar.

1. Abra as configurações de provedor de modelo dentro do agente e escolha a opção do plano Ultra. Resultado esperado: a opção oficial aparece na lista de provedores, ao lado das chaves de API.
2. O navegador do sistema abre a tela de login. Marque a conta pessoal ligada ao Ultra e confirme em Connect. Resultado esperado: a tela mostra o nome do app parceiro, e a conta escolhida é a mesma que assina o plano.
3. De volta ao app, escolha um dos 4 modelos liberados. Resultado esperado: o modelo do Google passa a responder às requisições do agente, sem você colar chave de API.
4. Para sair, desconecte nas configurações do próprio app ou da sua conta Google, a qualquer hora. Resultado esperado: a conexão cai na hora, sem esperar o fim do mês e sem efeito sobre os limites do Antigravity, do app do Gemini e do AI Studio.

```
Provedor de modelo > Google AI Ultra > Connect
```

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Os 4 modelos liberados e a etapa que cada um cuida

A conexão libera 4 modelos do Google: Três da família Gemini 4 e um da linha 3.5. A lógica do recorte é de fluxo de trabalho, não de ranking. Em vez de um modelo único para tudo, cada um cobre um estágio diferente de uma tarefa agêntica, e escolher bem é metade do resultado.

Uma cautela honesta: As descrições abaixo são as do próprio Google para cada modelo, e não um benchmark independente. Elas dizem para que a ferramenta foi desenhada; não dizem que ela vence a sua tarefa específica. A comparação útil é sempre no seu terreno, com o mesmo pedido repetido.

- Gemini 4 Neon: Raciocínio fundo com resposta completa rápida de ponta a ponta, em engenharia de software, trabalho de conhecimento e ciência. É o ponto de partida natural do teste.
- Gemini 4 Carbon: O mais capaz dos 4 em raciocínio, para os projetos mais difíceis de longo curso, depuração profunda e pesquisa complexa. É o modelo de escalada, quando o Neon trava.
- Gemini 4 Hydrogen: Velocidade e eficiência para o código interativo do dia a dia e para fluxos agênticos comuns. É o mais econômico dos três da família 4 no uso contínuo.
- Gemini 3.5 Flash-Lite: Baixa latência e alta vazão, para buscas rápidas e tarefa leve em segundo plano. É o modelo de apoio, não o de decisão.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## O que a conexão não abre: só permissão de inferência

O recorte do Google foi cirúrgico. Conectar o plano libera apenas a permissão de inferência: o direito de mandar seu pedido ao modelo e receber a resposta, nada além. Inferência é isso, e só isso, nesse contexto, o agente conversa com o modelo, mas não conversa com a sua conta.

Ficam fora do alcance da conexão o Gmail, o Google Drive, o Google Chat, as conversas do app do Gemini, a cobrança da nuvem (Cloud Billing) e as suas chaves de API. São justamente as superfícies que transformariam um erro de agente em estrago real: leitura de correspondência, escrita em arquivos corporativos e gasto em fatura.

É por isso que a ferramenta de fora não vira uma cópia da sua conta. O que ainda passa pela mão do agente é o que você manda para ele: o código do projeto aberto e os pedidos que você escreve. Antes de apontar um agente para um repositório sensível, decida se aquele conteúdo pode sair da sua máquina como parte do pedido, porque é isso que a permissão de inferência faz por definição.

Um efeito colateral desejável: Se você já usou a desculpa de que o agente poderia mexer em tudo, o piloto desarma essa confusão. Acesso a arquivos e e-mails, quando existir numa ferramenta de fora, vem das credenciais que o próprio app pede, e não da assinatura do Google.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## O Antigravity continua sendo a casa do trabalho pesado

O anúncio é explícito nesse ponto, e ele deve ser lido junto com a abertura: para código pesado de todo dia, o Google Antigravity permanece a casa principal do plano Ultra. É lá que ficam os maiores limites semanais e a integração mais profunda com o Gemini 4. Limites semanais são tetos de uso ao longo da semana, e integração mais profunda se refere ao Gemini 4; o anúncio não detalha o que ela inclui.

A cota de fora é teste, não transferência. Quem lê a notícia como "o Google desistiu do Antigravity" inverte o que foi dito. A leitura correta é de perímetro: o Google quer aparecer dentro das ferramentas onde o desenvolvedor já vive, sem mover a produção pesada de lugar.

Outra peça que evita erro: Essa integração é oficialmente suportada e roda separada do Antigravity. São dois caminhos distintos, com medições distintas. O consumo que você faz num não aparece como consumo no outro, e é isso que permite experimentar sem canibalizar a rotina.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Acabou a cota do mês: entra a chave da API

Quando a mesada do mês acaba, o caminho está no anúncio: conectar uma chave da API do Gemini a qualquer hora e usar os créditos mensais de API que já vêm no Ultra pessoal. Não é preciso esperar a janela fechar, e não é preciso mudar de plano.

Chave de API é a credencial que deixa um programa chamar o modelo direto, sem passar pelo plano. A diferença prática é de contabilidade e de controle: o consumo sai dos créditos mensais, e não mais da cota do piloto, e as regras de uso são as da API. A conexão do plano não libera suas chaves de API dentro do app de fora: são duas portas separadas, e a chave você entra de propósito.

Do Google não vem cobrança extra pelo acesso durante o piloto, mas cada aplicativo pode cobrar a própria hospedagem e os recursos dele. Para trabalho ou código comercial, o caminho indicado é a chave paga da API, e não a conexão do plano pessoal. Essa distinção resolve a dúvida mais comum de quem quer testar no projeto da empresa: teste pessoal entra pelo plano, produção comercial entra pela chave.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Quem entra e quem fica de fora

A parte que pega muita gente é o recorte de elegibilidade, porque ele corta dentro da própria família Google. Entram o Ultra pessoal e quem administra o plano familiar, desde que com conta pessoal de gmail.com. O que libera a opção é a dupla Ultra e conta pessoal de gmail.com.

A disponibilidade é global, nos países e territórios onde o Ultra e a API do Gemini são suportados, com lista completa de regiões no anúncio. Quem ainda não assina o Google AI Ultra faz a inscrição pelo link do próprio anúncio. Antes de celebrar, confirme duas coisas em ordem: se o seu país está na lista e se a sua conta é do tipo que entra.

Uma armadilha silenciosa: A opção do plano pode sumir das configurações de um app sem que nada tenha sido mudado por você, se o seu tipo de conta ou o catálogo de apps foi ajustado no meio do piloto. Quando isso acontecer, confira primeiro a lista oficial em aistudio.google.com e o tipo de conta, antes de culpar a ferramenta.

- Entram: Assinantes individuais do Google AI Ultra.
- Entram: Administradores do plano familiar, com conta pessoal de gmail.com.
- Fora durante o piloto: Membros compartilhados do grupo familiar.
- Fora durante o piloto: Planos Google AI Pro e Google AI Plus.
- Fora durante o piloto: Google Workspace, Google Educação e Google AI Ultra para empresas.
- Fora do plano, dentro da API: Código de trabalho ou comercial, que segue pela chave paga da API do Gemini.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Regras da estrada: o jeito oficial e o jeito vetado

Por causa do recorte de conta, o aviso de segurança não é decorativo. Conecte o plano apenas nos apps oficialmente listados, usando a opção Google AI Ultra que cada um já traz embutida. Essa é a única forma suportada da assinatura pessoal aparecer dentro de uma ferramenta de terceiros.

A checagem que separa o caminho seguro do resto acontece no navegador: na tela de login do Google, veja se o nome do parceiro aparece ali. O nome na tela é a assinatura de que o fluxo foi montado pelo fabricante do app junto com o Google, e não por um atalho que imita a tela de login.

Reaproveitar o login do Antigravity num app de fora, ou usar plugin não oficial, continua contra os termos de serviço do Antigravity. O regulamento importa, mas o risco principal é a sua conta, com os limites semanais que você usa todo dia, em jogo por uma conveniência de cinco minutos.

Por fim, o terreno pode mexer: Apps, modelos, limites e planos elegíveis mudam no meio do caminho. O guia de uso e a lista de apps ficam em aistudio.google.com, e é essa página, e não print antigo de rede social, que define o estado atual do programa.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Como funciona na prática

Imagine que você mantém uma rotina que quebra toda semana: um script de importação que estoura quando o arquivo chega com uma coluna a mais. Essa é a tarefa ideal para o piloto, porque você já conhece a resposta certa e já sabe quanto tempo o conserto leva quando é você quem faz.

Monte o teste com o mesmo pedido nos dois lados. Abra o Antigravity e escreva a instrução do jeito que você escreveria num dia normal, sem dica extra de solução. Copie a mesma instrução, palavra por palavra, e cole no agente de fora conectado ao Ultra, escolhendo o Gemini 4 Neon como ponto de partida. Se o Neon não chegar ao fim, suba para o Gemini 4 Carbon na mesma tarefa, para ver se o gargalo era capacidade de raciocínio ou falta de integração com o ambiente.

Anota quatro coisas, sem métrica inventada: quantas etapas o agente precisou, em que ponto ele se perdeu, se você teve que intervir e se o resultado passou no teste que você já usa para validar o conserto. É aqui que o teste vira decisão, e não curiosidade.

A comparação só vale no terreno que você conhece. Testar num projeto estranho conta a história do projeto, não a da ferramenta. Se o agente de fora entregou sozinho onde você esperava ajuda, a mudança de rotina é real e o pesado continua no Antigravity só quando o trabalho exige os limites semanais maiores. Se ele se perdeu em etapas que você faz de olhos fechados, você gastou 30 dias para confirmar que a casa não mudou, informação que também tem valor.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Linha do tempo

O piloto é curto por desenho, então as datas importam mais do que num lançamento comum. Elas são o calendário do seu teste: quem começa no primeiro dia tem um mês inteiro de dado; quem entra na última semana tem uma impressão, e impressão não muda rotina.

- 9 de dezembro de 2026: o Google publica o anúncio e o piloto abre, com a conexão do Ultra já disponível nos apps elegíveis.
- 9 de dezembro de 2026 a 9 de janeiro de 2027: cada mês entra com uma cota mensal separada, exclusiva para rodar nas ferramentas de fora.
- Qualquer dia dentro da janela: Se a cota do mês acabar, você conecta uma chave da API do Gemini e segue com os créditos mensais do Ultra pessoal.
- 9 de janeiro de 2027: fim da janela anunciada para o piloto.
- Depois de 9 de janeiro de 2027: O aprendizado dos desenvolvedores guia a próxima etapa, que pode incluir estender o piloto e chamar mais parceiros.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## Quem ganha e quem perde

Ganha quem paga o Ultra pessoal e trabalha fora do Antigravity: a assinatura, que já era paga, passa a valer dentro das ferramentas onde a pessoa de fato vive, sem custo extra do Google e sem mexer nos limites de dentro. É ganho de alcance, não de volume.

Ganham os sete fabricantes da lista. Estar na lista oficial significa ter opção nativa de provedor e o próprio nome escrito na tela de login do Google, um selo de confiança que nenhum plugin não oficial consegue reproduzir. Para Amp, fx, Hermes Agent, OMP, OpenClaw, OpenCode e Pi, isso é distribuição.

Ficam de fora, durante o piloto, os assinantes de Pro e Plus, os membros compartilhados do grupo familiar, os contas de Workspace, Educação e Ultra para empresas, e todo código comercial. Para essa parcela, a porta continua sendo a chave paga da API, com custo por uso.

Não perde o Antigravity, e seria erro ler o piloto como derrota dele. Os maiores limites semanais e a integração mais profunda com o Gemini 4 seguem lá, e a cota de fora existe justamente para não encostar no uso de dentro. Perde, isso sim, quem contava com a exclusividade da assinatura para prender o desenvolvedor a um único ambiente.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## O que ainda não se sabe e o que conferir antes de confiar

Piloto é experimento com data, e o próprio anúncio trata cada peça como ajustável. A diferença entre o que é fato anunciado e o que é hipótese precisa ficar clara na hora de decidir sua rotina, porque a tentação é tratar o piloto como lançamento definitivo.

- Fato: Cota mensal separada, sem efeito nos limites do Antigravity, do app do Gemini e do AI Studio. O tamanho dessa cota aparece no consumo dentro do app: confira ali quanto você tem antes de prometer volume de trabalho a um projeto.
- Hipótese, não promessa: Estender o piloto e chamar mais parceiros estão listados como possibilidades guiadas pelo aprendizado desses 30 dias. Nenhum plano seu deve depender disso.
- Fato: Sem cobrança extra do Google pelo acesso durante o piloto. O que muda o preço final é o app, que pode cobrar hospedagem e recursos próprios, leia a página de preços do parceiro antes do primeiro rodopio longo.
- Mudou no meio do caminho: Apps, modelos, limites e planos elegíveis podem ser ajustados a qualquer momento. A lista oficial em aistudio.google.com é a fonte do estado atual.
- Segurança: Só a opção oficial Google AI Ultra dentro dos apps listados. Login do Antigravity reaproveitado ou plugin não oficial viola os termos do Antigravity e coloca sua conta em risco.
- Tela de login: O nome do parceiro precisa aparecer na página do Google. Sem o nome, você não está no fluxo suportado.
- Escopo: A conexão é de inferência. Se um app de fora pedir acesso a arquivos, e-mail ou cobrança, isso vem dele, não do plano, trate como decisão separada.
- Elegibilidade: Confirme o tipo de conta antes de testar. Conta de empresa, Pro, Plus e membro compartilhado do grupo familiar não entram no piloto.
- Comparação: As descrições de Neon, Carbon, Hydrogen e Flash-Lite são do fabricante. Só o teste com uma tarefa que você já conhece diz se o modelo entrega no seu projeto.
- Região: A disponibilidade vale onde o Google AI Ultra e a API do Gemini são suportados; confira sua lista de regiões antes de anunciar a novidade no time.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>

## O que você pode fazer

Existe uma janela de um mês para transformar essa notícia em informação própria. A sequência abaixo é curta de propósito: ela serve para você decidir com dado, e não com manchete.

1. Confira o tipo de conta que assina o Ultra: individual ou administrador do plano familiar, com conta pessoal de gmail.com. Resultado esperado: você sabe se entra no piloto, sem descobrir isso numa tela de erro.
2. Abra a lista de apps elegíveis e o guia em aistudio.google.com e marque se o agente que você já usa está entre os sete. Resultado esperado: um app de teste escolhido, sem instalar ferramenta nova só para testar.
3. Escolha uma tarefa que você entrega toda semana, um ajuste de código ou aquela rotina que quebra. Resultado esperado: uma linha de base que você reconhece, sem precisar de benchmark externo.
4. Conecte o plano pela opção oficial dentro do agente e confirme o nome do parceiro na tela de login do Google. Resultado esperado: o modelo do Google aparece disponível nas configurações do app.
5. Rode o mesmo pedido no Antigravity e no agente de fora, começando pelo Gemini 4 Neon e subindo ao Carbon se travar. Resultado esperado: duas respostas comparáveis para a mesma tarefa.
6. Anote onde o agente de fora se perde e onde ele entrega sozinho. Resultado esperado: um critério escrito, que sobrevive ao fim do piloto.
7. Se a cota do mês acabar, conecte uma chave da API do Gemini e use os créditos mensais do Ultra pessoal; para código comercial, siga pela chave paga. Resultado esperado: o teste continua sem depender da cota do piloto.
8. Antes de 9 de janeiro de 2027, decida e desconecte o que não serviu, pelo app ou pela conta Google. Resultado esperado: se o agente de fora ganhou, sua rotina muda; senão, o pesado continua em casa e você economizou o resto do mês.

Fonte: <https://aistudio.google.com>

## Glossário

- Agente de código: Ferramenta que recebe uma tarefa e executa em etapas, quase sozinha, mexendo no projeto em vez de só responder perguntas.
- Google AI Ultra: Assinatura pessoal que libera o Gemini 4 no Antigravity, no app do Gemini e no AI Studio.
- Gemini 4: A família de modelos mais nova do Google no anúncio; da conexão também participa um modelo da linha 3.5.
- Permissão de inferência: O direito de mandar um pedido ao modelo e receber a resposta, sem acesso a nada mais da conta.
- Chave de API: Credencial que deixa um programa chamar o modelo direto, sem passar pelo plano.
- Cota mensal separada: Volume de uso exclusivo das ferramentas de fora, renovado a cada mês, que não mexe nos limites de dentro.
- Google Antigravity: O ambiente do Google onde o plano Ultra tem os maiores limites semanais e a integração mais profunda com o Gemini 4.
- Google AI Studio: Produto do Google onde o plano Ultra também vale e onde ficam o guia de uso e a lista de apps elegíveis do piloto.
- Tarefa de longo curso: Trabalho que se estende por muitas etapas e muito tempo, como um projeto grande ou uma depuração difícil, onde o modelo precisa segurar o contexto inteiro.
- Baixa latência: Resposta que chega rápido, vantagem do modelo de apoio em busca e tarefa leve em segundo plano.
- Administrador do plano familiar: Dono da conta pessoal que gerencia o grupo familiar; é ele que entra no piloto, não os membros compartilhados.
- Cloud Billing: A cobrança da nuvem Google, que fica fora do alcance da conexão do plano.

## Para onde ir depois

A próxima decisão tem endereço. Comece pelo texto que criou o piloto, siga para o guia onde a lista de apps é atualizada e feche o circuito na página do agente que você vai testar, é ali que ficam os custos próprios de cada ferramenta.

Depois de ler, monte o teste. Uma tarefa semanal, o mesmo pedido nos dois lados, anotação honesta do que quebrou. Isso vale mais que qualquer comparação que outra pessoa publicar antes de 9 de janeiro de 2027.

- Anúncio oficial do piloto no blog do Google: https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/
- Guia de uso e lista de apps elegíveis: Https://aistudio.google.com
- Amp: Https://ampcode.com
- Fx (Vercel): https://fx.sh
- Hermes Agent: Https://hermes-agent.nousresearch.com
- OMP: Https://stencil.so
- OpenClaw: Https://openclaw.ai
- OpenCode: Https://opencode.ai
- Pi: https://pi.dev
- Praticar: Rodar uma tarefa sua nos dois lados e registrar onde o agente de fora se perde, antes do fim da janela.

Fonte: <https://aistudio.google.com>

## Além do vídeo

- A página do anúncio tem áudio do texto e resumo automático, com aviso de que o conteúdo gerado por IA é experimental.
- O post oficial resume o programa em uma linha: use your Google AI Ultra plan with Gemini 4 in Amp, fx from Vercel, Hermes Agent, omp, OpenClaw, OpenCode, and Pi.
- No texto em inglês do anúncio, o parceiro aparece grafado em minúsculas, omp, com o produto no endereço stencil.so.
- O anúncio lista como autores membros da equipe técnica do Google DeepMind, Seth Odoom e Evan Otero, e foi publicado em 9 de dezembro de 2026.
- A página traz links para assinar o Google AI Ultra, para a lista completa de regiões suportadas e para o guia de uso do piloto.
- O blog do Google traz a retrospectiva de 2026: avanços de pesquisa para a era agêntica.
