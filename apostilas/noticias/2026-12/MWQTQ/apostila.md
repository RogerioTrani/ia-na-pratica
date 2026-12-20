# Seu agente de código some no dia do lançamento

_2026-12-20 · noticia_

O Google Labs anunciou, em 18 de novembro de 2026, o Stitch Loop: um agente de produto que roda continuamente, se conecta ao seu repositório e às métricas reais do que já está no ar e trabalha até a meta que você definir ser atingida. Esta apostila mostra como ele recebe contexto do seu produto, como funciona cada um dos quatro passos de um loop (Suggestions, Solutions, Build e Reflect), por que nada entra no código sem a sua revisão e o que os três loops prontos, segurança, latência e acessibilidade, realmente fazem. Você vai saber o que cada número do anúncio significa, onde se cadastrar na lista de espera, como usar o comando no Slack e o que conferir antes de confiar o produto a um agente. No fim, há um passo a passo para montar seu primeiro loop hoje e um glossário dos termos técnicos.

## O fato

Em 18 de novembro de 2026, o Google Labs apresentou o Stitch Loop, descrito no anúncio oficial como "a new experiment": um agente de produto de longa duração que se conecta ao seu código e às métricas ao vivo do que você já lançou, encontra o que precisa de conserto e continua trabalhando 24/7 no produto até que as metas que você definir sejam atingidas.

O Stitch Loop não nasce do zero: Ele é apresentado como parte de uma nova direção para o Stitch, a ferramenta que milhões de designers, desenvolvedores e fundadores já usam para transformar ideias em interfaces funcionais em minutos. A promessa é que Stitch e Stitch Loop juntos cubram o caminho inteiro do produto, da ideia à otimização contínua depois que ela vai ao ar.

A entrada é por lista de espera, aberta no dia do anúncio para todos os usuários, globalmente. Quem tem Google AI Ultra elegível recebe acesso prioritário.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Por que isso importa

Agentes de código resolveram a primeira metade do problema: eles escrevem a funcionalidade rápido e entregam um pull request. Mas o trabalho deles termina no momento em que o pull request é mesclado. Quando o código chega à produção, o serviço começa: fechar vulnerabilidades, acelerar um checkout lento e descobrir por que as pessoas desistem do cadastro em algum ponto do fluxo, normalmente escondido em montes de feedback ruidoso.

Para equipes enxutas, isso é um dilema permanente: cada hora gasta mantendo o que existe é uma hora que não vai para o próximo recurso. O anúncio do Google Labs trata esse equilíbrio como um desafio constante e, ao mesmo tempo, como o que separa os produtos de maior sucesso do resto. É essa conta que o Stitch Loop assume.

A diferença de enquadramento é o ponto central: o Stitch Loop não espera um pedido. Ele roda sempre, atrás de um resultado mensurável que você definiu, e, quando a meta é batida, continua observando o dado vivo caso a métrica escorregue de volta.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Como ele conhece o seu produto

Antes de propor qualquer mudança, um agente precisa entender o produto que vai mexer. No Stitch Loop, o ponto de partida é a conexão com o GitHub, somada ao contexto do produto: logs, comportamento de usuários, feedback e outras fontes que você ligar. O anúncio fala em mais de 180 integrações disponíveis para montar esse contexto.

Existem três caminhos para alimentar esse contexto. O primeiro é usar as integrações prontas. O segundo é escrever seus próprios servidores MCP, uma forma de expor uma fonte de dados sua para que o agente consulte. O terceiro é o upload local, em que você sobe arquivos da sua máquina pelo CLI, o utilitário de linha de comando.

Na prática, isso define o quão bom o agente pode ser. Um loop ligado só ao repositório vê código; um loop ligado a logs, comportamento e feedback vê o que o produto faz de verdade. Como o Stitch Loop trabalha com evidência do próprio produto em cada sugestão, é esse contexto que sustenta as recomendações: quanto mais completo, mais apoiadas em evidência elas tendem a ser.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## O que é um loop

Um loop, no Stitch Loop, é um ciclo contínuo de melhoria apontado para um resultado mensurável que você escolhe. O anúncio descreve que o agente roda "evergreen loops", ciclos permanentes que otimizam sem parar na direção dos objetivos que importam para você, não uma tarefa única que termina quando o código é enviado.

Você recebe três loops prontos de fábrica e pode criar os seus a qualquer momento. Os três nativos cobrem segurança, latência e acessibilidade. Além deles, dá para abrir loops próprios, e o exemplo que o anúncio cita é melhorar a conversão do checkout.

Essa arquitetura é o que permite o funcionamento 24/7: cada loop tem sua meta, e o agente trabalha cada um deles continuamente, medindo o resultado e ajustando a próxima rodada.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Os quatro passos de cada loop

Cada loop, seja um dos três nativos ou um que você criar, percorre quatro passos: Suggestions, Solutions, Build e Reflect. Entender essa sequência é entender onde o humano entra e onde o agente age sozinho.

Os dois primeiros passos são de decisão: O agente mostra o que viu e oferece caminhos, e você escolhe a direção. Os dois últimos são de execução e aprendizado: o código é escrito e o resultado real volta para afinar a rodada seguinte.

- Suggestions: O Stitch Loop apresenta oportunidades de avançar na sua meta, sempre ancoradas em evidência do produto, não em suposição.
- Solutions: Cada sugestão vem com uma ou mais soluções, cada uma com trade-offs e escopo definidos, e com opções de design visual quando o caso é de interface.
- Build: Depois que você escolhe a direção, o agente escreve o código e abre um pull request no GitHub para a sua aprovação.
- Reflect: O agente monitora os dados ao vivo do produto enquanto trabalha em direção à meta, aprendendo com cada resultado positivo ou negativo para afiar a próxima rodada de insights. Quando a meta é atingida, ele continua de olho caso a métrica escorregue.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Nada entra no código sem a sua revisão

Esse é o freio do sistema. O anúncio é explícito: "Nothing merges until you review the PR", nada é mesclado até que você revise o pull request. A decisão final é sempre sua.

Quando o agente vai escrever código, ele não mexe no seu repositório diretamente. O código é escrito em um sandbox isolado na nuvem, um ambiente separado do seu produto real, e só depois chega até você como pull request no GitHub. Quando é relevante, esse pull request traz capturas de tela e vídeos do trabalho que o loop fez, o que encurta a conferência visual antes de aprovar.

Para quem já trabalha com revisão de código em equipe, o efeito é imediato: o Stitch Loop entra como mais um autor de pull request, com as mesmas regras de aprovação que você já tem. Para quem evita automação justamente por medo de mudanças não vigiadas, o sandbox e a exigência de aprovação são a resposta direta.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Segurança, latência e acessibilidade: os três loops prontos

Os três loops que vêm prontos cobrem as áreas que mais doem em produtos que lançam rápido com pouca gente: segurança, latência e acessibilidade. Isso significa que dá para começar a usar o Stitch Loop sem escrever um loop do zero, você liga o contexto do produto e o agente já tem três frentes de trabalho.

O anúncio destaca a segurança como prioridade com uma razão concreta: "Security is often the hardest gap to cover for lean teams shipping quickly", segurança é frequentemente a lacuna mais difícil de cobrir em equipes enxutas que lançam rápido. É o tipo de trabalho que sempre é adiado porque ninguém quer parar a entrega para fazê-lo, e é justamente o que vira incidente depois.

Os outros dois loops tratam de desempenho percebido e de uso por mais pessoas: latência, que afeta conversão, e acessibilidade, que afeta quem consegue usar o produto. Nenhum deles substitui a revisão humana: cada frente segue o mesmo caminho de sugestão, solução, código em sandbox e pull request.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## O loop de segurança e o que ele faz

O loop de segurança é o mais detalhado do anúncio, e a combinação é o detalhe importante: ele pareia as capacidades de cibersegurança do Gemini 4 Carbon com o CodeMender, agente autônomo do Google DeepMind que melhora a segurança de código. Um olha o problema, o outro age sobre o código.

Juntos, os dois vasculham o seu repositório em busca de vulnerabilidades antes que elas se tornem incidentes. Cada problema encontrado é sinalizado com evidência, e o Stitch Loop abre um pull request com a correção proposta para a sua revisão.

Esse formato, achado com evidência e correção proposta, é o que torna a revisão viável. Você não recebe apenas um alerta para investigar do zero: recebe o problema demonstrado e uma sugestão de mudança pronta para ser aceita, ajustada ou rejeitada por você.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Como ele se encaixa no que você já usa

![O Stitch Loop serve de camada de contexto para o Antigravity, via Stitch CLI e MCP, e apar](figuras/09-como-ele-se-encaixa-no-que-voce-ja-usa.png)

_O Stitch Loop serve de camada de contexto para o Antigravity, via Stitch CLI e MCP, e apar_

O Stitch Loop não substitui o agente de código que você já tem. Ele é oferecido como uma camada de serviço para agentes de código, como o Google Antigravity: o seu agente preferido puxa contexto persistente do produto do Stitch Loop por meio do Stitch CLI e do MCP, o que permite montar setups com modelos mistos e melhoriasfully autônomas dentro do fluxo que você já usa.

A outra frente é o chat da equipe. No Slack, o comando @stitch entrega resumos diários de insight e permite criar novos loops, ou seja, o produto aparece no lugar onde a conversa sobre o produto já acontece, sem exigir que todo mundo entre em outra ferramenta.

Essa dupla de integrações define o papel do Stitch Loop na prática: ele é a camada que conhece o produto no ar e alimenta os outros agentes com esse contexto, enquanto o agente que você já usa continua escrevendo o código que você pedir.

```
@stitch
```

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Os números

![Mais de 180 integrações para conectar o GitHub e o contexto do produto ao agente.](figuras/10-os-numeros.png)

_Mais de 180 integrações para conectar o GitHub e o contexto do produto ao agente._

- 18 de novembro de 2026: a data em que o anúncio foi publicado e a lista de espera abriu, para todos os usuários, globalmente.
- Mais de 180: O número de integrações citadas para conectar o GitHub e o contexto do produto (logs, comportamento, feedback), ao lado de servidores MCP próprios e uploads locais pelo CLI.
- 3: a quantidade de loops padrão que vêm prontos, segurança, latência e acessibilidade, antes de você criar os seus.
- 4: os passos de cada loop, nesta ordem: Suggestions, Solutions, Build e Reflect.
- 24/7: o ritmo de trabalho do agente no seu produto, continuando até as metas definidas serem atingidas e depois acompanhando caso a métrica escorregue.
- Milhões: O número de designers, desenvolvedores e fundadores que já usam o Stitch para transformar ideias em interfaces funcionais em minutos, dado sobre o Stitch, não uma medição do Stitch Loop.
- Nenhum benchmark, nota ou medição de desempenho do Stitch Loop aparece no anúncio oficial. Os números acima descrevem escopo e disponibilidade, não resultado comprovado de qualidade de código.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Como entrar

A porta de entrada é a lista de espera, aberta em 18 de novembro de 2026 para todos os usuários, globalmente. Quem tem Google AI Ultra elegível recebe acesso prioritário, quem não tem entra na fila comum, sem ordem de prioridade declarada.

O próprio anúncio convida quem entra a compartilhar feedback no Discord do Google Labs, que é o canal indicado para conversar sobre o experimento.

```
stitch.google.com/loop/waitlist
```

Fonte: <https://stitch.google.com/loop/waitlist>

## O que muda para você

Imagine que você lançou uma funcionalidade de cadastro há algumas semanas e percebeu que parte das pessoas abandona o meio do caminho, mas ninguém tem tempo para investigar. Com o Stitch Loop, esse problema vira um loop: você conecta o GitHub e o contexto do produto, define a meta de reduzir esse abandono e o agente começa a sugerir oportunidades ancoradas em evidência, com soluções e trade-offs, escrevendo o código num sandbox e devolvendo tudo como pull request para você aprovar.

O ganho está em terceirizar a insistência, e a decisão continua sendo sua. O trabalho de manter o produto saudável é repetitivo e contínuo, vigiar métrica, achar causa, escrever correção, medir de novo, e é exatamente esse tipo de trabalho que uma equipe enxuta adia. O agente assume a repetição; você continua dona do que entra no repositório.

O que não muda: Você ainda revisa cada pull request, ainda escolhe a direção em Solutions e ainda define qual é a meta. Um loop de conversão de checkout, por exemplo, é o exemplo de loop próprio que o anúncio cita, e ele só existe se você escrever a meta dele.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## O que fazer hoje

1. Liste o que você lançou no último mês e está sem dono: um erro esquecido, uma tela lenta, um número que caiu. O resultado esperado é uma lista curta de candidatos a loop, cada um com o sintoma que você observa.
2. Escolha um só item da lista e transforme-o em uma meta mensurável. O resultado esperado é uma frase do tipo "reduzir o tempo de carregamento da tela X" ou "fechar as vulnerabilidades abertas no repositório Y", que é o tipo de objetivo que o loop persegue.
3. Defina um prazo para essa meta. O resultado esperado é saber quando verificar se o número se moveu, e lembrar que, depois de batida, o agente continua de olho caso a métrica escorregue.
4. Entre na lista de espera em stitch.google.com/loop/waitlist. O resultado esperado é a confirmação de cadastro; se você tem Google AI Ultra elegível, entra com acesso prioritário.
5. Com o acesso liberado, conecte o GitHub e o contexto do produto, logs, comportamento e feedback, usando as integrações, um servidor MCP próprio ou upload local pelo CLI. O resultado esperado é o agente ter base para buscar evidência no seu produto.
6. Escolha um dos três loops prontos para começar, ou crie o seu (por exemplo, conversão de checkout). O resultado esperado é um loop ativo passando por Suggestions, Solutions, Build e Reflect.
7. Ao receber um pull request, revise as capturas de tela e os vídeos que ele traz quando relevantes e aprove ou devolva. O resultado esperado é nada ser mesclado sem a sua revisão, nada entra sozinho.
8. Se sua equipe trabalha no Slack, use o comando @stitch para receber os resumos diários de insight e criar novos loops por ali. O resultado esperado é o resumo do dia chegar no canal da equipe.
9. Compartilhe o que testou no Discord do Google Labs, o canal indicado no anúncio. O resultado esperado é seu retorno chegar à equipe do experimento.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## O que conferir

- É um experimento: O Google Labs apresenta o Stitch Loop como "a new experiment", parte de uma nova direção para o Stitch. Recursos de um experimento podem mudar, e vale acompanhar o que muda antes de dependência de produção.
- Não há medição pública de resultado: O anúncio não traz benchmark, nota nem comparativo de desempenho do Stitch Loop. Os números disponíveis descrevem escopo e disponibilidade, não eficácia comprovada. Qualquer afirmação sobre quanto ele resolve é hipótese, não dado.
- Os resumos no topo do artigo oficial são gerados por IA: a própria página marca "This content is generated by Google AI. Generative AI is experimental." Para o que o produto faz, a base é o texto do anúncio, não esses resumos.
- A segurança depende de uma combinação: O loop de segurança pareia as capacidades de cibersegurança do Gemini 4 Carbon com o CodeMender, do Google DeepMind. É esse pareamento que varre o repositório; não espere que o loop faça isso sozinho com um modelo genérico.
- O freio humano é o que garante controle, e ele é sua parte: nada é mesclado até você revisar o pull request. Approvar sem ler a evidência de cada achado devolve o risco que o loop supposed eliminar.
- Contexto incompleto limita o loop: As sugestões são ancoradas em evidência do produto, então um produto ligado só ao repositório, sem logs, comportamento e feedback, tem menos material para trabalhar do que um bem conectado.
- Prioridade não é garantia de acesso imediato: Google AI Ultra elegível tem acesso prioritário; os demais entram na fila global aberta em 18 de novembro de 2026.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Glossário

- Stitch Loop: Agente de produto de longa duração do Google Labs que conecta seu código e suas métricas ao vivo e trabalha 24/7 até a meta que você definir ser atingida.
- Loop: Ciclo contínuo de melhoria apontado para uma meta mensurável, com passos fixos de Suggestions, Solutions, Build e Reflect.
- Suggestions: Primeiro passo do loop, em que o agente apresenta oportunidades de avanço na meta, com evidência do produto.
- Solutions: Segundo passo, em que cada sugestão vem com uma ou mais soluções, com trade-offs, escopo e opções de design visual quando aplicável.
- Build: Terceiro passo, em que o agente escreve o código em um sandbox isolado na nuvem e abre um pull request no GitHub.
- Reflect: Quarto passo, em que o agente monitora os dados ao vivo e aprende com cada resultado para afiar a rodada seguinte.
- Pull request: Pedido para mesclar uma mudança de código no repositório, que a equipe revisa antes de aprovar.
- Sandbox isolado na nuvem: Ambiente separado do seu produto, onde o código do agente é escrito antes de virar pull request.
- MCP: Forma de conectar o agente a ferramentas e fontes de dados externas, incluindo servidores que você mesmo escreve.
- CLI: Utilitário de linha de comando, usado aqui para upload local de contexto a partir da sua máquina.
- Integração: Conexão pronta com uma ferramenta ou serviço que alimenta o contexto do produto.
- Logs: Registros de eventos do sistema, usados como evidência do que o produto faz.
- Loop de latência: Loop pronto focado em reduzir o tempo de resposta do produto.
- Loop de acessibilidade: Loop pronto focado em tornar o produto usável por mais pessoas.
- CodeMender: Agente autônomo do Google DeepMind que melhora a segurança de código e trabalha junto com o loop de segurança do Stitch Loop.
- Gemini 4 Carbon: Modelo cujas capacidades de cibersegurança são combinadas ao CodeMender no loop de segurança.
- Google Antigravity: Agente de código citado no anúncio como exemplo de agente que usa o Stitch Loop como camada de serviço.
- Stitch CLI: Interface de linha de comando do Stitch, usada por outros agentes para puxar contexto persistente do produto.
- Google AI Ultra: Plano com elegibilidade para acesso prioritário à lista de espera.
- Lista de espera (waitlist): Fila de acesso aberta em 18 de novembro de 2026 para todos os usuários, globalmente.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Para onde ir depois

- Entre na lista de espera em stitch.google.com/loop/waitlist e acompanhe a liberação do acesso.
- Escolha um item sem dono do seu último lançamento e escreva a meta dele, com prazo, antes de o acesso chegar, o loop só trabalha em direção a um objetivo mensurável.
- Prepare o contexto de produto que você quer ligar: liste quais integrações usam, quais logs e métricas importam e se vale escrever um servidor MCP próprio para alguma fonte que as integrações não cobrem.
- Leia o anúncio oficial para ver os detalhes de cada loop e dos quatro passos na descrição do Google Labs.
- Compartilhe o que você montar no Discord do Google Labs, o canal indicado no anúncio para feedback.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop>

## Além do vídeo

- A ambição declarada do Stitch: Criar agentes que ajudem equipes enxutas a enfrentar as partes mais difíceis de criar grandes produtos, da ideação à otimização contínua, com Stitch e Stitch Loop como etapas desse caminho.
- O Discord do Google Labs como canal para compartilhar feedback sobre o experimento.
- A descrição dos loops como "evergreen loops", ciclos permanentes que otimizam continuamente em direção aos resultados mensuráveis que você define.
- Setups com modelos mistos e melhorias totalmente autônomas no fluxo existente, habilitados pelo Stitch CLI e pelo MCP quando outros agentes puxam o contexto do Stitch Loop.
- A menção de que o feedback ruidoso é o lugar onde os abandonos de cadastro ficam escondidos, como parte do diagnóstico pós-lançamento.
- A exigência de aprovação manual de todos os pull requests como regra explícita do produto, reforçada na apresentação oficial.
