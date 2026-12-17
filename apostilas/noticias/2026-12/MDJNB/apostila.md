# Ele segura sua migração por mais de 24 horas sem você

_2026-12-17 · noticia_

Esta apostila explica o GPT-6.3 Astra, o novo modelo principal do ChatGPT e do Codex, lançado pela OpenAI na sexta-feira, 11 de dezembro de 2026. Você vai entender o que muda com a percepção direta de som e vídeo e com o modo persistente, que mantém o modelo trabalhando na mesma tarefa por horas, às vezes por mais de um dia. Vai ver como ficou o acesso nos planos, o que de fato cresceu no limite de uso e o que aconteceu com o preço da API. Vai ler com desconfiança saudável as comparações publicadas pela própria OpenAI e a classificação de risco do modelo, que é o que restringe o que pode ir para produção. No fim, você sai com um roteiro de teste: escolher uma tarefa longa, soltar no modo persistente, medir quanto ela aguenta e decidir a migração com dado seu, não com gráfico do fornecedor.

## O fato

A OpenAI lançou na sexta-feira, 11 de dezembro de 2026, o GPT-6.3 Astra, novo modelo principal do ChatGPT e da sua ferramenta de programação, o Codex. Duas mudanças sustentam o lançamento: o modelo passa a entender som e vídeo diretamente, e ganhou um modo persistente, no qual trabalha sozinho na mesma tarefa por horas, às vezes por mais de um dia.

A outra metade da notícia é a classificação de risco. Pelo Preparedness Framework da própria OpenAI, o Astra ficou em nível crítico para cibersegurança e em nível alto para capacidades biológicas, capacidades químicas e autoaperfeiçoamento de IA. São os mesmos níveis do GPT-6.2 Astra. Essa classificação aciona salvaguardas adicionais no uso do modelo, e são elas que definem o que quem constrói produto pode colocar em produção.

O acesso é imediato: Plus, Pro, Business, Edu e Enterprise recebem o modelo, e três desses planos passam a ter o triplo do limite de uso da versão anterior sem pagar a mais. Para empresas que consomem o modelo por API, o preço não mudou.

O lançamento vem cerca de um mês depois do GPT-6.2 Astra, versão mal recebida por usuários, com queixas de respostas confusas e de dificuldade para entender o que se pedia. O executivo-chefe da OpenAI, Sam Altman, reconheceu os problemas e disse que a empresa não apressou essa nova versão.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Por que isso importa

Um modelo principal é o padrão por baixo do produto: é ele que responde quando você não escolhe outro. Quando a OpenAI troca o modelo principal do ChatGPT e do Codex, a mudança chega para milhões de conversas e build antes de qualquer decisão sua. Por isso o nome novo não é a notícia inteira: o que muda a sua rotina é o comportamento.

A mudança de comportamento aqui é de unidade de medida. Um modelo de conversa se avalia pela qualidade de uma resposta. Um modelo com modo persistente se avalia por outra coisa: quantas etapas ele atravessa numa tarefa só antes de perder o fio. Isso desloca a conversa de benchmark para a conversa de processo. A pergunta deixa de ser o quanto o modelo acerta e passa a ser se ele chega ao fim de um trabalho longo, e o que você precisa vigiar enquanto ele trabalha sem você.

A classificação de risco entra exatamente aí. Um sistema que opera por muitas horas seguidas, com acesso a código e a ferramentas, é um sistema com mais oportunidades de errar longe do seu olho. Nível crítico em cibersegurança e alto em capacidades biológicas, químicas e de autoaperfeiçoamento não é etiqueta de marketing: é o sinal de que a empresa mediu capacidade suficiente para exigir travas extras de controle no uso. Quem constrói produto precisa ler esse número junto com o anúncio, porque ele define quais casos de uso cabem em produção e quais ficam numa prateleira com revisão humana.

Há ainda um detalhe de contexto que pesa: este lançamento vem um mês depois de uma versão criticada por responder confuso e não entender o pedido. Isso diz que a corrida entre fornecedores não está travada só em capacidade bruta, e sim em confiabilidade sustentada. Para quem depende do modelo em produção, a conclusão prática é direta: testar antes de migrar.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Entender som, vídeo e a sua tela

A OpenAI descreve o Astra como o modelo que, pela primeira vez, percebe som e movimento diretamente. A diferença em relação a um chat que aceita anexo é de caminho. No anexo tradicional, o arquivo precisa ser convertido em algo que o modelo de texto consome, e o que chega à modelagem é essa representação. Na percepção direta, o áudio e o vídeo entram como sinal, e o modelo trabalha com o que está ali, inclusive o ritmo, a entonação e o que muda ao longo do quadro.

O sistema combina três entradas para entender o pedido: o áudio, a fala e o que o usuário faz na tela do computador. A tela funciona como contexto. Apontar, rolar, clicar e editar dizem o que você está olhando no momento em que formula a frase, e isso encurta a distância entre pedir e ser entendido, principalmente em tarefas visuais e em depuração, em que o problema quase nunca está descrito por inteiro em texto.

A empresa aponta ganho em três frentes: programação, design visual e texto profissional. Não são áreas soltas: as três dependem de interpretar material que não é texto puro. Um layout, um erro aparecendo na tela, uma gravação de reunião com contexto implícito. A leitura razoável é que a OpenAI posicionou o Astra para trabalho com artefatos reais, e não só com prompts escritos.

Vale manter a marcação de origem: a descrição da capacidade e dos ganhos vem do anúncio da OpenAI. Isso não desqualifica o recurso, mas define como você o consome. Ao testar, avalie o que importa no seu caso: quantas iterações a mais o modelo precisa porque entendeu a tela ou o áudio de primeira.

Fonte: <https://chatgpt.com>

## O modo persistente, a peça que segura quem programa

Modo persistente é o modo de operação em que o modelo continua trabalhando na mesma tarefa sem que cada passo dependa de você mandar a próxima instrução. O comportamento típico de um assistente de conversa é responder e parar. Aqui, a resposta não é o fim da interação: o modelo segue lendo, editando, rodando e corrigindo dentro do mesmo trabalho.

O anúncio descreve sessões de horas, às vezes mais de um dia. E há uma distinção que precisa continuar clara: as 24 horas que circulam são o teto dos testes internos, não o limite do modo. Em outras palavras, esse é o ponto em que a OpenAI parou de medir, não uma parede garantida pelo produto. Um teste seu pode parar antes e pode ir além desse ponto, dependendo da tarefa, das ferramentas e do ambiente.

O recurso está disponível no Codex, a ferramenta de programação da OpenAI, e na interface para desenvolvedores. Quem trabalha só pelo chat do ChatGPT recebe o novo modelo principal, mas a parte de trabalho longo por conta própria é apresentada nesses dois lugares. Se o seu fluxo é terminal e CI, o ponto de entrada natural é o Codex.

A consequência prática é de agenda. Você solta um trabalho grande na mão dele e volta quando quiser. Isso muda o desenho de tarefas que hoje morrem no meio do caminho: migração de dependência, refactor amplo, portabilidade de um módulo, atualização de uma suíte de testes. A tarefa deixa de caber no tamanho de uma sessão de conversa e passa a caber no tamanho da sua paciência para revisar depois.

Um cuidado de projeto acompanha esse ganho: trabalho longo sem supervisão acumula decisões. Planeje onde entra a revisão humana antes de o resultado encontrar produção, exatamente como você faria com um colega que trabalhou um dia inteiro sozinho no seu repositório.

Fonte: <https://chatgpt.com/codex/>

## Acesso, limites e preço

O modelo foi liberado imediatamente para quem assina Plus, Pro, Business, Edu e Enterprise. Os cinco planos recebem o GPT-6.3 Astra. O crescimento de limite, porém, tem recorte mais estreito: o triplo do limite de uso em relação ao GPT-6.2 Astra vale para Plus, Pro e Business, e vem sem custo adicional. Edu e Enterprise estão na lista de quem recebe o modelo, não na lista de quem ganha limite maior.

Para quem consome o modelo por API no servidor, o preço não mudou. A combinação das duas decisões é o que dá a leitura estratégica: mais volume disponível dentro da assinatura e a mesma tabela para acesso programático. O recado é de uso intensivo. A empresa quer tarefa longa rodando, do tipo que hoje seria cortada pelo limite ou empurrada para o fim de semana, sem cobrar mais caro por isso.

Isso muda a conta de quem constrói. Um job de migração que antes estourava cota vira algo testável dentro do plano. E um workload de servidor continua com o mesmo custo unitário, então o que decide a economics não é o preço por token anunciado, e sim quanto tempo de trabalho contínuo a tarefa consome para entregar algo que você aproveita sem reescrever.

Antes de trocar qualquer coisa, confira em qual plano você está e qual limite efetivamente mudou para a sua conta. O benefício do triplo não chega igual para os cinco planos, e a decisão de migrar um agente em produção depende de cota disponível tanto quanto de qualidade de saída.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Um mês depois do GPT-6.2 Astra

Este lançamento chega cerca de um mês depois do GPT-6.2 Astra. Aquela versão foi mal recebida: muita queixa de resposta confusa e de não entender o pedido. É um intervalo curto entre o modelo principal anterior e este, curto o bastante para indicar que a correção foi prioridade, não rotina de calendário.

Sam Altman, executivo-chefe da OpenAI, admitiu os problemas publicamente e disse que a empresa não apressou essa nova versão. A combinação dos dois movimentos, admitir a falha e negar pressa, é o modo como a empresa responde a quem depende do modelo em produção e foi afetado pela versão anterior.

Para quem mantém agente rodando em produção, isso tem dois lados. O lado bom: um ciclo de correção rápido significa que a confiabilidade está sendo tratada como frente de trabalho ativa, não como detalhe. O lado de atenção: um ciclo rápido também significa que a sua base de modelo pode trocar de comportamento em semanas, com consequências silenciosas para prompts que foram ajustados na versão anterior.

Por isso o motivo a mais para testar antes de migrar. A migração não é só adotar capacidade nova; é revalidar o que já funcionava. Rode a sua bateria de casos na versão nova antes de mover tráfego, e mantenha o caminho de volta aberto até a bateria passar.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## As comparações que a OpenAI publica

A empresa afirma que o Astra supera o Claude Opus 5.5, da Anthropic, e o Gemini 4 Neon, do Google, em vários testes. A formulação importa: vários testes, não todos. Um resultado que lidera em parte da bateria é um resultado com recorte, e o recorte muda conforme a tarefa medida.

A comparação inclui também o Claude Fable 5.2, que fica à frente do Astra em pelo menos um teste, o AA Intelligence Index. Uma empresa publicar um número em que o concorrente ganha não é neutralidade, mas é um indício de que a bateria exibida é ampla o bastante para ter ponto desfavorável.

Nenhum desses resultados passou por checagem independente até agora. Isso é o que separa anúncio de evidência. Benchmark publicado pelo fornecedor mede o modelo nas condições e nos conjuntos de tarefas que o fornecedor escolheu, e a sua carga de trabalho quase nunca é a mesma.

A regra prática continua válida: você não troca um agente em produção por gráfico de fornecedor. Troca depois de rodar a sua própria bateria de tarefas difíceis, com os seus repositórios, os seus dados e os seus critérios de aceite. O anúncio serve como lista de hipóteses a testar, não como veredito.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## A classificação de risco e o que ela trava

A própria OpenAI mediu o risco do modelo e publicou o resultado no system card do GPT-6.3 Astra. O veredito interno: crítico em cibersegurança, alto em capacidades biológicas, alto em capacidades químicas e alto em autoaperfeiçoamento de IA. São os mesmos níveis registrados para o GPT-6.2 Astra.

Esses rótulos vêm do Preparedness Framework, o método com que a empresa define o que considera capacidade perigosa suficiente para exigir controle extra. Crítico é o grau mais alto da escala: a leitura é que o modelo chegou a um patamar em que a empresa considera necessário amarrar o uso com salvaguardas adicionais, travas extras de controle, em vez de tratar a capacidade como liberada.

Note o que o número não diz. Ele fala de capacidade medida pela empresa em relação a quatro eixos de risco, e não de incidente acontecido, nem de comportamento esperado na sua aplicação. Um uso legítimo e comum, como refatorar código, não deixa de ser legítimo porque a classificação em cibersegurança é crítica. O que muda é a sua responsabilidade de projeto: quanto mais o caso de uso se aproxima de sistemas abertos, ferramentas com privilégio e dados sensíveis, mais a classificação pede supervisão, permissões estreitas e registro do que foi feito.

Altman afirmou que o sistema não deve ser visto como uma máquina capaz de se aperfeiçoar sozinha, e tratou a segurança como diferencial comercial. A empresa está usando o posture de segurança como argumento de venda, num movimento que também sinaliza para clientes corporativos e para reguladores. Para você, isso significa uma coisa útil: a documentação de risco é pública e faz parte do produto. Leia antes de decidir o que colocar em produção.

Fonte: <https://deploymentsafety.openai.com/gpt-6-3-astra>

## Os números

![24 horas é o teto dos testes internos, não o limite do modo persistente.](figuras/09-os-numeros.png)

_24 horas é o teto dos testes internos, não o limite do modo persistente._

- Mais de um dia: é o tempo que o anúncio atribui ao modo persistente trabalhando sozinho na mesma tarefa. A unidade é duração de sessão de trabalho, não velocidade de resposta, e o número não garante que uma tarefa sua específica rode esse tempo inteiro.
- 24 horas: é o teto dos testes internos, não o limite do modo persistente. Serve para calibrar até onde a empresa mediu, e não como contrato de duração.
- 5 planos: Plus, Pro, Business, Edu e Enterprise recebem o modelo imediatamente. O número diz alcance do rollout, não desempenho.
- 3 vezes: é o limite de uso em relação ao GPT-6.2 Astra, e só vale para Plus, Pro e Business, sem custo adicional. Edu e Enterprise recebem o modelo, sem limite triplo anunciado.
- Preço da API: inalterado para quem consome o modelo no servidor. Isso significa custo unitário igual, não custo total igual, porque tarefa longa consome mais de uma execução.
- Cerca de 1 mês: é o intervalo entre o GPT-6.2 Astra e este lançamento. Indica ciclo de correção curto e vale como alerta de revalidação, não como promessa de estabilidade.
- 1 teste: no mínimo um, o AA Intelligence Index, em que o Claude Fable 5.2 fica à frente do Astra na comparação divulgada. Mostra que a liderança afirmada pela OpenAI é por bateria, não universal.
- 2 níveis de risco: crítico em cibersegurança e alto em capacidades biológicas, químicas e em autoaperfeiçoamento de IA, iguais aos do GPT-6.2 Astra. Medida interna da OpenAI, sem checagem independente.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## O que muda para você

Imagine que você tem uma migração de framework que nunca termina: ela morre no meio, na hora em que o contexto estoura e a conversa precisa recomeçar. Com o modo persistente, o desenho do trabalho muda. Você abre o Codex, descreve o objetivo da migração, aponta o repositório e define o critério de aceite, e deixa o modelo tocar. Vai fazer outra coisa e volta depois de algumas horas para ver onde ele parou.

Imagine agora o lado de produto. Uma tarefa de investigação visual, em que a pessoa grava a tela explicando onde o sistema falha, entra com som e imagem e o modelo interpreta a cena em vez de depender da transcrição do que a pessoa conseguiu descrever. Menos rodada de ida e volta para chegar ao problema certo.

Numa equipe pequena, o efeito é de agenda: o trabalho do modelo deixa de competir com a sua atenção durante o dia. Numa equipe maior, o efeito é de custo de oportunidade, porque o limite triplo em Plus, Pro e Business cria folga para experimentar tarefa longa dentro do que já é pago, e o preço de API parado no mesmo lugar permite prototipar no servidor sem renegociar orçamento.

O ponto de virada na sua decisão não é o nome no anúncio, é a sua medição. Escolha uma tarefa que costuma morrer no meio do caminho, solte no modo persistente, registre quantas horas ela aguenta antes de travar e o que mudou no seu fluxo. É esse número, e não o gráfico do fornecedor, que justifica mover produção.

Fonte: <https://chatgpt.com/codex/>

## O que fazer hoje

1. Confirme em qual plano você está. Plus, Pro, Business, Edu e Enterprise já têm o modelo; o triplo do limite de uso vale para Plus, Pro e Business. Resultado esperado: você sabe se a sua folga de cota cresceu ou se o ganho é só de capacidade.
2. Abra o Codex e verifique se o GPT-6.3 Astra aparece como modelo disponível na sua conta. Resultado esperado: o modelo selecionável antes de qualquer teste sério.
3. Escolha uma tarefa que costuma morrer no meio do caminho: migração de dependência, refactor amplo, portabilidade de módulo, atualização de suíte de testes. Resultado esperado: um trabalho com começo, fim e critério de aceite escritos por você.
4. Solte a tarefa no modo persistente e saia. Não conduza passo a passo. Resultado esperado: o modelo continua na mesma tarefa sem você enviar nova instrução a cada etapa.
5. Meça quanto tempo ele aguenta antes de travar e anote onde parou, comparando com o teto conhecido dos testes internos, de 24 horas. Resultado esperado: um número seu, em horas, para a sua tarefa.
6. Registre o que mudou no seu fluxo: quantas intervenções você fez, quanto tempo de revisão foi necessário e se o resultado chegou aproveitável. Resultado esperado: uma nota curta que serve de base para decidir a migração.
7. Abra o system card do GPT-6.3 Astra e leia as salvaguardas adicionais associadas aos níveis crítico em cibersegurança e alto nas demais categorias. Resultado esperado: você sabe quais travas a empresa aplica antes de expor o modelo a usuário final.
8. Rode sua própria bateria de tarefas difíceis, incluindo casos que a versão anterior resolvia bem. Resultado esperado: uma comparação local entre GPT-6.2 Astra e GPT-6.3 Astra, com as suas métricas de aceite.

Fonte: <https://deploymentsafety.openai.com/gpt-6-3-astra>

## O que conferir

Há três camadas neste lançamento, e elas não têm o mesmo peso de evidência. A descrição das capacidades e as comparações são afirmações da OpenAI sobre o próprio produto. A classificação de risco é medida interna da empresa, publicada em documento aberto. A recepção da versão anterior é o único ponto aqui que veio de fora, dos usuários. Trate cada uma pelo que é.

- Resultados de benchmark contra Claude Opus 5.5 e Gemini 4 Neon não passaram por checagem independente até agora: são números do fornecedor, com a bateria e as condições que o fornecedor escolheu.
- Mantenha o recorte das comparações: a OpenAI afirma liderança em vários testes, não em todos, e o Claude Fable 5.2 fica à frente em pelo menos um, o AA Intelligence Index.
- Mais de um dia não é garantia nem limite. O número vem do teto dos testes internos, e a sua tarefa pode parar antes.
- O triplo do limite vale para Plus, Pro e Business, medido contra o GPT-6.2 Astra. Edu e Enterprise recebem o modelo, sem limite maior anunciado. Cota é decisão de plano, não de modelo.
- Preço de API inalterado não significa custo igual: tarefa longa ocupa a janela de execução por mais tempo e faz mais trabalho por rodada.
- O modo persistente está no Codex e na interface para desenvolvedores. Se o seu time só usa o chat, a capacidade nova que você recebe no dia a dia é a do modelo principal, não a da sessão de um dia.
- Confira onde entra revisão humana: num trabalho de muitas horas sem supervisão, defina antes o ponto em que um humano aprova, porque o erro acumulado só aparece no fim.
- Revalide os seus prompts depois da troca de versão. O lançamento vem cerca de um mês depois de uma versão criticada por resposta confusa, e ajustes feitos na base anterior podem não transferir igual.
- A classificação crítica em cibersegurança pede permissão estreita e registro: revise o que o modelo pode alcançar quando roda sozinho, principalmente acesso a repositório, credenciais e sistemas externos.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Glossário

- Modelo principal: o modelo padrão de um produto, que responde quando o usuário não escolhe outro.
- Modo persistente: modo de operação em que o modelo segue trabalhando na mesma tarefa por horas, sem depender de uma nova instrução a cada passo.
- Percepção direta de som e vídeo: o modelo recebe áudio e imagem como sinal, em vez de trabalhar apenas sobre texto convertido a partir de um anexo.
- Interface para desenvolvedores: a porta de acesso ao modelo a partir de código, fora da conversa do produto.
- API: interface programática para consumir o modelo em servidor, cobrada por uso e, neste lançamento, com preço inalterado.
- Preparedness Framework: o método da OpenAI para medir capacidade de risco e definir o nível de controle exigido.
- Classificação de risco: o grau atribuído pela empresa a um eixo de capacidade, como cibersegurança ou autoaperfeiçoamento, que aciona travas de uso.
- Salvaguardas adicionais: controles extras de uso exigidos quando a capacidade medida ultrapassa o limiar de um nível de risco.
- System card: documento público em que a empresa descreve a avaliação de risco do modelo e as medidas associadas.
- Limite de uso: a cota de requisições ou de trabalho disponível no plano, que cresce três vezes em Plus, Pro e Business neste lançamento.
- Checagem independente: avaliação feita por quem não fabrica o produto, ausência que ainda vale para os números deste anúncio.
- AA Intelligence Index: índice de inteligência usado na comparação, no qual o Claude Fable 5.2 fica à frente do Astra em pelo menos um teste.
- Bateria de tarefas: conjunto de casos difíceis e reais que você mesmo roda para comparar versões antes de migrar.

Fonte: <https://deploymentsafety.openai.com/gpt-6-3-astra>

## Para onde ir depois

Depois de rodar o seu primeiro teste de tarefa longa, o caminho é fechar a ponta de segurança e a ponta de comparação. A segurança se lê no system card, que é onde a classificação crítica em cibersegurança se traduz em travas que afetam a sua arquitetura. A comparação se lê nas páginas dos modelos citados na bateria, para você entender contra quem a OpenAI está medindo e escolher o que entra na sua própria lista de tarefas difíceis.

- Leia o anúncio oficial do GPT-6.3 Astra: https://openai.com/index/introducing-gpt-6-3-astra/
- Abra o system card do GPT-6.3 Astra e localize as salvaguardas dos níveis crítico e alto: https://deploymentsafety.openai.com/gpt-6-3-astra
- Pratique no Codex, onde o modo persistente está disponível: https://chatgpt.com/codex/
- Compare o comportamento no ChatGPT com o modelo principal novo: https://chatgpt.com
- Estude o Claude Opus 5.5, um dos modelos da bateria publicada: https://www.anthropic.com/claude-opus-5-5
- Estude o Gemini 4 Neon, o outro modelo citado na comparação: https://blog.google/intl/en-in/products/introducing-gemini-4-neon/
- Pratique o que ficou: solte uma migração no modo persistente, cronometre até travar e escreva em uma página o que mudou no seu fluxo.

## Além do vídeo

- Os metadados da página, 91 visualizações, área de comentários e navegação de edição impressa, não acrescentam nada sobre o lançamento e não entraram.
- A página está datada de 12 de dezembro, um dia depois do lançamento de sexta-feira, 11; a apostila trabalha com a data do lançamento.
