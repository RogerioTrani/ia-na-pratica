# Sua empresa pode estar 8,1 vezes atrás da de fronteira

_2026-12-18 · noticia_

A OpenAI publicou em 15 de dezembro de 2026 os números de uso empresarial de IA medidos dentro das empresas que pagam ChatGPT Enterprise, e o dado central tem nome: gap de fronteira. Em novembro de 2026, as empresas do top 10% geraram 8,1 vezes mais token de saída por usuário ativo do que as típicas, contra 4,9 vezes em maio, num movimento que a própria OpenAI atribui à virada do pedido de pergunta para delegação. Esta apostila explica como a medição é feita, o que cada número quer dizer, o que ele não mede e por que a distância não é sobre acesso a ferramenta. Você vai saber situar sua organização na curva, escolher o fluxo certo para virar agente, entender as capacidades que já existem no plano empresarial e montar governança antes de dar trabalho real a um agente persistente.

## Como usar esta lista

Todos os itens desta lista saem do mesmo lugar: o relatório do time de Economic Research da OpenAI sobre uso empresarial de IA, publicado em 15 de dezembro de 2026. É dado de telemetria de produto, não pesquisa de opinião. A unidade é token de saída por usuário ativo, medido mês a mês dentro das organizações que pagam ChatGPT Enterprise, e isso muda a forma de ler cada número: ele descreve comportamento observado, não intenção declarada.

A lista serve para quem lidera um time de produto, engenharia, operações ou áreas administrativas e precisa decidir onde colocar agente primeiro, com números para sustentar a decisão. Não serve para escolher modelo nem para comparar preço de plano.

Depois de ler, você consegue três coisas: situar sua organização na curva que a OpenAI mede, traduzir o gap em decisões concretas de delegação e montar o mínimo de governança antes de dar trabalho real a um agente persistente.

A ordem é de uso. Primeiro a medição e o que cada número significa; depois onde o agente já entrou por setor e por cargo; em seguida as capacidades subaproveitadas, os três casos concretos, a escada até 2027 e os cinco passos que a OpenAI recomenda a quem lidera.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Por onde começar

![A sequência de três movimentos antes de liberar agente em produção.](figuras/02-por-onde-comecar.png)

_A sequência de três movimentos antes de liberar agente em produção._

Os cinco movimentos abaixo vêm na ordem em que eles se pagam: primeiro você mede, depois você escolhe um fluxo estreito e só então libera execução. Começar pelo meio, montando agente sem número base, é o erro que mais caro sai no fim do trimestre.

1. Conte os seus tokens de saída por usuário ativo antes de comprar mais licença: use o painel de uso da sua conta empresarial e anote a média diária por pessoa ativa no mês. Você sai disso com um número seu, na mesma unidade da curva da OpenAI, que dá para acompanhar mês a mês.
2. Peça ao administrador da conta ChatGPT Enterprise a liberação do acesso ao Enterprise Signals, o painel onde ficam os indicadores de uso. Sem essa aprovação, o comparador com as empresas de fronteira não abre para você.
3. Entre no comparador com a sua conta do ChatGPT Enterprise pelo Sign in with ChatGPT e leia em que posição sua organização aparece nos benchmarks de uso. O resultado esperado é saber se você está no miolo da curva ou perto do top 10%.
4. Escolha um fluxo chato e recorrente, daqueles que se repetem toda semana e ninguém gosta de fazer. O resultado é um candidato claro a agente persistente, com objetivo fácil de escrever e fácil de verificar.
5. Rode o agente nesse fluxo com aprovação humana em cada passo durante uma semana, e só depois libere a execução. No fim da semana você tem separada a fronteira real entre o que é julgamento humano e o que é etapa que só atrasa.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## O que a OpenAI mediu, e com que régua

O que saiu é um relatório do time de Economic Research da OpenAI sobre o comportamento de quem paga ChatGPT Enterprise. A cada mês, as empresas elegíveis dessa base são ordenadas pelo volume de token de saída gerado por usuário ativo. A OpenAI toma como unidade a média diária de tokens de saída por usuário ativo nas empresas típicas, o que significa que tudo na curva é comparação de volume de trabalho entregue por pessoa, não de resultado de negócio.

A curva é cortada em duas pontas. Empresa típica é a que está entre o 45º e o 55º percentil de token de saída mensal por usuário ativo, a faixa da mediana. Empresa de fronteira é o top 10%, quem mais gerou no mês. Isso importa porque te coloca numa curva medida, com posição relativa verificável, em vez de numa promessa de mercado.

Para separar delegação de pergunta, a OpenAI usa o tipo de produto como proxy do comportamento real. Contam como usar agente Codex, ChatGPT Work e Dots. Conta como perguntar ou conversar o ChatGPT. Os demais produtos, que somaram 3,5% do token medido em novembro de 2026, ficam fora do cálculo. É uma escolha metodológica honesta e estreita: ela mede onde o trabalho foi entregue, não o que a pessoa respondeu em pesquisa.

- Métrica de classificação: token de saída por usuário ativo, calculado mês a mês sobre as empresas elegíveis da base de clientes empresariais.
- Empresa típica: organização cliente do ChatGPT Enterprise entre o 45º e o 55º percentil de token de saída mensal por usuário ativo.
- Empresa de fronteira: o top 10% da mesma curva, as organizações que mais geraram no mês.
- Proxy de comportamento: produto agêntico conta como delegação; ChatGPT conta como pergunta; outros produtos, 3,5% do token medido em novembro de 2026, ficam fora.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Os números do gap de fronteira

Isolado, nenhum desses números diz nada. Eles só fazem sentido contra a base que a OpenAI escolheu: a empresa típica de setembro de 2025, que vale 1. Leia cada valor como distância em relação a esse ponto de partida.

Tenha duas perguntas em mente ao ler a lista: quem andou e quem saiu da curva. As típicas mais que dobraram o próprio uso no último ano e, ainda assim, o buraco entre os dois grupos abriu quase dois terços em seis meses. Crescimento geral não explica o movimento. Quem acelerou, acelerou mais rápido do que todo mundo ao redor, e o padrão se mantém entre setores, geografias e tamanhos diferentes de empresa.

- 1×: a empresa típica em setembro de 2025, a base de tudo. É referência de comparação, não uma quantidade absoluta de tokens.
- 2,4×: já no ponto de partida da série, em setembro de 2025, a fronteira aparece a 2,4 vezes a típica. A distância não nasceu em 2026.
- 4,9×: o gap entre típicas e fronteira em maio de 2026. É o número do meio do ano, calculado com o método anterior à revisão da OpenAI.
- 8,1×: o gap em novembro de 2026, ou seja, a fronteira gerando 8,1 vezes mais token de saída por usuário ativo que a típica. Corresponde à abertura de quase dois terços em seis meses.
- 2,5×: as típicas em novembro de 2026 contra a própria base de setembro de 2025. Significa que a mediana andou, mas andou muito menos que a ponta.
- 19,9×: a fronteira em novembro de 2026 contra a típica de setembro de 2025. No texto corrido a OpenAI arredonda para 20 vezes; o gráfico traz 19,9.
- O que não dá para concluir: nada sobre receita, custo, margem ou qualidade do trabalho entregue. Token de saída mede volume de saída de IA por pessoa, não valor.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Agentes já são 76% do total de tokens

![A fatia de token de saída agêntico foi de 3% a 76% em um ano.](figuras/05-agentes-ja-sao-76-do-total-de-tokens.png)

_A fatia de token de saída agêntico foi de 3% a 76% em um ano._

O que mudou a conta foi a fatia de token de saída vindo de produto agêntico. Agêntico é a IA que executa a tarefa em vez de só responder a ela. No relatório, entram nessa conta ChatGPT Work, Codex e Dots, sendo o Dots o agente persistente, aquele que assume responsabilidade fixa no dia a dia, como um colega virtual. A OpenAI anunciou o Dots em 29 de setembro de 2026.

A trajetória dessa fatia é o dado mais informativo do relatório: um ano antes de novembro de 2026 ela era de 3%, toda do Codex; seis meses antes, 38%; no fim de novembro de 2026, chegou a 76% do token de saída empresarial. Foram seis meses para dobrar, partindo de uma base que já era relevante.

Interprete a curva pelo tipo de pedido que ela revela. Saiu pergunta, entrou delegação. Se hoje praticamente todo o uso de IA da sua empresa acontece numa janela de pergunta e resposta, você está do lado típico por definição de medição, independentemente de quantas licenças comprou.

- 3%: a fatia de token agêntico um ano antes de novembro de 2026, toda vinda do Codex.
- 38%: a fatia seis meses antes, quando o agente já era parte do uso mas ainda minoritário.
- 76%: a fatia no fim de novembro de 2026, contendo ChatGPT Work, Codex e Dots.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Setor ou cargo: onde o agente entra primeiro

![Token agêntico por setor em novembro de 2026, de 62% a 82%.](figuras/06-setor-ou-cargo-onde-o-agente-entra-prime.png)

_Token agêntico por setor em novembro de 2026, de 62% a 82%._

Ao contrário do que o senso comum de mercado sugere, agente deixou de ser nicho de tecnologia. Em novembro de 2026 os produtos agênticos geraram mais da metade do token de saída em todos os setores que a OpenAI estudou, variando de 62% em finanças e seguros a 82% em manufatura. A adoção larga é o pano de fundo do relatório: agente já é parte do trabalho, não camada experimental dele.

O dado que mais muda a decisão de onde começar é outro. Por ocupação, a fatia de token agêntico varia 43 pontos percentuais, cerca do dobro da variação observada entre setores. Em outras palavras: não é o seu mercado que decide quanto você usa agente; é o seu cargo e o seu processo.

Por cargo, a história fica clara. Em computação, matemática e engenharia o uso de agente é pesado. Já em funções de negócio, administrativas e jurídicas, quase metade do token de saída ainda vem do ChatGPT comum, aquela janela de pergunta e resposta. Esse é o degrau abaixo da engenharia, e é justamente o degrau que dá para virar mais rápido, porque o trabalho dessas áreas é feito de etapas repetíveis que não exigem criatividade a cada passo.

Imagine que a mesma pessoa trabalha num banco e numa fábrica: pelo setor, ela estaria nos dois extremos da faixa de 62% a 82%. Pelo cargo, ela pode estar no grupo que ainda manda metade do volume para o chat. Ao planejar, comece pelo cargo e pelo processo, não pelo rótulo do seu mercado.

- 62%: fatia de token agêntico em finanças e seguros, o piso entre os setores estudados em novembro de 2026.
- 82%: fatia em manufatura, o teto da mesma medição.
- 43 pontos percentuais: a variação entre ocupações, cerca do dobro da variação entre setores.
- Quase metade: a fatia de token de saída em funções de negócio, administrativas e jurídicas que ainda veio do ChatGPT.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## As capacidades que já existem no plano empresarial

Existe um degrau que quase ninguém nomeia: recursos que já estão disponíveis no plano empresarial e que a maioria das organizações não usa. Eles não dependem de modelo novo nem de contrato novo; dependem de configuração e de alguém que decida ligar. A OpenAI usa os próprios números internos para mostrar o tamanho dessa folga, lembrando que opera sob restrições diferentes das da maioria das empresas, então o percentual interno é referência do possível, não meta obrigatória.

Ferramenta de navegador e computador é o que deixa o agente clicar, navegar e operar software, inclusive sistema legado sem integração dedicada. É apontada como força particular dos modelos mais recentes. Mais de 75% do pessoal da OpenAI usa com regularidade, contra 15% nas empresas de fronteira e 2% nas típicas. Nessa modalidade de uso, agente operando site e software é 7 vezes mais comum na fronteira do que nas típicas.

Plugin é a ponte do agente com o dado e a ferramenta da empresa: sem ele, o agente só enxerga o que está na conversa. São quase 90% de uso regular dentro da OpenAI, 23% na fronteira, o que equivale a 4 vezes a taxa das típicas. Skill é instrução reutilizável que o agente executa para completar uma tarefa: quase todos na OpenAI, 42% na fronteira, 3 vezes a taxa das típicas.

O conjunto diz algo incômodo e útil ao mesmo tempo: mesmo as empresas de fronteira têm folga grande para aprofundar capacidades que já pagaram. Antes de discutir troca de modelo ou upgrade de contrato, verifique se navegador, plugin e skill estão ligados no seu ambiente.

- Ferramenta de navegador ou computador: mais de 75% na OpenAI, 15% na fronteira, 2% nas típicas.
- Plugin: quase 90% na OpenAI, 23% na fronteira, 4 vezes a taxa das típicas.
- Skill: quase todos na OpenAI, 42% na fronteira, 3 vezes a taxa das típicas.
- Dots: a maior parte dos funcionários da OpenAI usa com regularidade agentes persistentes que assumem responsabilidades contínuas.
- Uso regular de agente para navegar sites e operar software: 7 vezes mais comum na fronteira do que nas típicas.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Asana, BNY e Amplitude na prática

Os três casos publicados pela OpenAI não tratam do mesmo tipo de trabalho, e é isso que os torna didáticos: um é de engenharia, um é jurídico e um é de produto. Os três têm a mesma estrutura interna, uma tarefa que já existia, dividida em partes, entregue a agentes que trabalham ao mesmo tempo ou de forma contínua. Em todos, os números foram contados pelas próprias empresas.

Repare no mecanismo, porque ele se repete: não foi um agente mais rápido, foi paralelismo e responsabilidade fixa. Dividir a tarefa e tocar várias frentes ao mesmo tempo só aparece quando alguém delega de fato. E manter um agente cuidando de um tema para sempre, sem esperar pedido, só funciona quando o processo está documentado e o objetivo é claro.

- Asana, engenharia: um sistema de teste desatualizado tornava o código mais difícil de fazer subir. A estimativa interna, no ritmo anterior, era de cerca de cinco anos; a migração saiu em cerca de duas semanas, com até 4 agentes do Codex em paralelo, cada um num pedaço do trabalho. O número de cinco anos era a expectativa da própria Asana antes da migração.
- BNY, jurídico: um agente confere cláusula de contrato contra as políticas do banco e as exigências regulatórias que mudam o tempo todo. São mais de 3.000 acordos de fornecedor por ano e o tempo de revisão caiu 75%. O contrato não some da mesa: sai a triagem, e o advogado entra onde há julgamento, não onde há leitura repetida.
- Amplitude, produto: roda um agente que não espera pedido. Ele analisa continuamente como o cliente usa o produto, encontra oportunidade de melhoria e já propõe solução. Pela estimativa da própria empresa, uma melhoria que levava um mês sai em um ou dois dias.
- O ganho de cada caso vem de uma alavanca diferente: paralelismo na Asana, triagem automatizada no BNY, responsabilidade contínua na Amplitude. Ao olhar o seu fluxo, identifique qual das três alavancas você tem à mão.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## A escada que a OpenAI conta até 2027

A OpenAI descreve a evolução da IA como um caminho em boa parte previsível, e usa essa escada para sustentar a própria aposta: 2027 será o ano das empresas agênticas, organizações que redesenham o trabalho em volta de gente e agente atuando juntos.

Numa empresa agêntica, as pessoas definem a direção e os agentes persistentes perseguem objetivos ao longo do tempo, identificando problemas e oportunidades sem pedido explícito. A consequência para quem decide é direta: agente persistente deixa de ser experimento de equipe de inovação e vira operação padrão, com dono, orçamento e revisão de resultado.

Cada degrau da escada durou cerca de um ano, o que ajuda a dimensionar o próximo. A preparação que rende em 2027 é o processo que você documenta e o acesso que você organiza agora, porque agente sem processo é exatamente o que falta nos degraus anteriores.

- 2022: o lançamento do ChatGPT abre a era dos chatbots.
- 2024: chegam os modelos de raciocínio, capazes de resolver problemas complexos.
- 2025: o agente entra na engenharia de software.
- 2026: o agente vira mainstream.
- 2027: a aposta da OpenAI é o ano das empresas agênticas, com pessoas e agentes desenhando o trabalho juntos.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Redesenhar o trabalho em volta do agente

Primeiro passo da lista publicada pela OpenAI para líderes. A orientação é começar de um fluxo que você já conhece e perguntar como ele seria desenhado hoje, com agentes em mente, em vez de perguntar onde a IA caberia no desenho que já existe. É essa inversão que faz aparecer o que é julgamento humano, o que é execução repetível e quais etapas simplesmente podem deixar de existir.

Cola IA no processo antigo é o jeito mais comum de errar esse passo: o fluxo continua com as mesmas mãos e as mesmas esperas, agora com uma etapa a mais. Redesenha, e você descobre que metade das etapas existia só para dar confiança a alguém, função que hoje pode ser cumprida por um agente com trilha de auditoria.

Como começar: escreva o fluxo atual etapa por etapa, com quem faz e quanto tempo leva. Marque cada etapa como julgamento humano, execução repetível ou etapa que só atrasa. Transfira a execução repetível para o agente e refaça o desenho com o que sobrou. A tecnologia que sustenta o passo é produto agêntico, o grupo em que a OpenAI conta Codex, ChatGPT Work e Dots.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Agentes persistentes com objetivo claro

Segundo passo. A OpenAI sugere olhar onde agentes sempre ligados, como o Dots, podem assumir responsabilidades contínuas. O critério de escolha é atividade recorrente, algo que acontece de forma periódica e que hoje depende de alguém lembrar de fazer: acompanhar desempenho do negócio, vigiar movimentos da concorrência, monitorar fila, revisar relatório.

O desenho é em degraus. Você dá um objetivo claro e estreito, observa o resultado e amplia a responsabilidade conforme o agente prova que funciona. Isso protege você de dois modos: evita entregar escopo largo demais para algo que ainda não demonstrou confiabilidade, e cria o histórico de acertos que justifica a ampliação diante de quem aprova.

O caso da Amplitude mostra o formato acabado, um agente que investiga problema de cliente, desenvolve soluções possíveis e avalia resultado de experimento enquanto ninguém está olhando. Antes de copiar esse padrão, defina em uma frase o objetivo do agente e o que contaria como falha dele.

- Escolha uma atividade recorrente e escreva o objetivo do agente numa frase única e verificável.
- Comece com escopo pequeno e um resultado esperado por rodada, por exemplo um relatório por semana com fonte dos dados.
- Amplie a responsabilidade depois de ciclos consecutivos em que o agente acertou o critério, e registre o que foi ampliado e quando.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Equipar o agente: processo, dado e acesso

Terceiro passo, e o mais negligenciado. O teste proposto pela OpenAI é simples de aplicar: considere o que uma pessoa nova precisaria para executar aquela mesma tarefa. Documentar o processo, organizar a informação relevante e conectar o agente às ferramentas de que ele precisa. Se você não consegue escrever essa lista para um novato, não consegue equipar um agente.

É aqui que plugin e skill deixam de ser termos de marketing e viram trabalho de infraestrutura. Plugin resolve o acesso ao dado e à ferramenta interna; skill resolve o conhecimento de processo, transformando a maneira correta de fazer algo em instrução reutilizável que o agente executa. As duas são as capacidades em que a diferença entre fronteira e típicas aparece em múltiplos, o que indica que é exatamente aí que as empresas travam.

A consequência prática é que a maior parte do esforço não é prompt. É deixar sistema legado alcançável por ferramenta de navegador ou computador, arrumar a documentação que vive em cabeça de gente e escrever o procedimento que hoje só existe por hábito.

- Documente o processo da tarefa como se fosse treinar uma contratação nova, com exceções incluídas.
- Organize a informação que a tarefa consulta e defina onde ela é a fonte confiável.
- Conecte o agente às ferramentas necessárias, usando plugin para dado e sistema interno.
- Transforme os procedimentos que se repetem em skill, para que o agente os execute sem reimpressão de instrução.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Ensinar o time a delegar e revisar

Quarto passo. Aqui a OpenAI trata da capacidade das pessoas de trabalhar junto com o agente, e o ponto de partida é dar acesso às capacidades mais recentes e tempo de experimentação. Sem tempo reservado, delegação não acontece: a pessoa volta para o caminho conhecido porque ele é o único que cabe na agenda.

O segundo elemento é circulação de exemplo. Mostrar como colegas estão usando agente funciona melhor do que treinamento genérico, porque delegação é uma habilidade de julgamento: saber o que passa para a máquina exige ter visto alguém passando, e ter visto o resultado.

O terceiro é o mais difícil de implantar e o que mais protege seu resultado: orientação explícita sobre como delegar trabalho e como avaliar o que voltou. Revisar saída de agente é uma competência diferente de revisar saída de colega, porque o volume cresce e o erro fica mais fácil de passar batido. Defina o que você confere em toda entrega e o que confere por amostragem.

- Garanta acesso às capacidades liberadas no plano e blocos de tempo de teste na rotina do time.
- Circule exemplos concretos de colegas que já delegaram, com a tarefa, o resultado e o que foi revisado.
- Combine um critério de aceite por tipo de entrega e registre a taxa de correção necessária ao longo das semanas.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Governança e segurança desde o início

Quinto passo, e o que costuma chegar na conta depois. A orientação da OpenAI é definir, desde o começo, o que os agentes podem fazer sozinhos, quais ações exigem aprovação humana e quem responde pelos resultados. Os três itens precisam existir por escrito antes da primeira tarefa em produção, porque depois do primeiro incidente eles viram remendo negociado com pressão.

Depois vem o desenho de acesso. Cada agente recebe identidade distinta, em vez de emprestar a credencial de uma pessoa, e tem acesso limitado ao que a tarefa realmente exige. Identidade própria é o que torna possível atribuir ação a agente; acesso mínimo é o que limita o estrago quando o agente interpreta mal uma instrução.

Por fim, monitoramento e intervenção. As equipes precisam conseguir acompanhar a atividade do agente e interromper no meio da tarefa quando necessário. Monitorar e conseguir parar o agente não é burocracia, é o freio. Sem isso, agente em produção é estagiário sem crachá: faz o estrago e ninguém responde.

- Escreva a lista de ações que o agente executa sozinho e a lista das que exigem aprovação humana antes de rodar.
- Dê identidade separada a cada agente, sem reutilizar credencial de pessoa.
- Limite o acesso ao necessário para a tarefa e revise periodicamente o que foi ampliado.
- Nomeie um dono do resultado, que responda quando o agente erra.
- Ative o acompanhamento de atividade e teste se alguém consegue interromper o agente durante a execução.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Medir o seu gap: Sign in with ChatGPT

Para sair do achismo existe uma porta aberta agora pela primeira vez. Com a conta do ChatGPT Enterprise, o recurso Sign in with ChatGPT compara a sua organização com as empresas de fronteira em vários benchmarks de uso, na mesma régua que aparece nos números do relatório.

O acesso tem condicionante: entram clientes empresariais selecionados, e o administrador precisa aprovar o acesso ao Enterprise Signals, o painel onde esses indicadores ficam. Antes de montar agente novo, vale puxar esse número para saber em que andar do gráfico você está, porque a decisão muda conforme a distância.

1. Peça ao administrador da conta ChatGPT Enterprise a aprovação de acesso ao Enterprise Signals; sem essa liberação, o painel de indicadores não abre.
2. Entre no comparador com a sua conta do ChatGPT Enterprise pelo Sign in with ChatGPT e veja a sua organização lado a lado com as empresas de fronteira nos benchmarks de uso.
3. Confirme se a sua organização está entre os clientes empresariais selecionados para o recurso; se não estiver, o caminho é tratar a liberação com o administrador antes de qualquer leitura.
4. Anote o número obtido e repita a leitura mês a mês, comparando com o seu total de tokens de saída por usuário ativo, para ter duas referências em vez de uma.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Cuidados

Esse conjunto de números tem moldura, e conhecê-la é o que separa usar o dado de repetir o dado. As ressalvas abaixo são as que a própria OpenAI coloca no relatório, mais as que decorrem do desenho da medição.

- A OpenAI informa que revisou o cálculo do gap de fronteira com dados mais confiáveis desde a última publicação. Comparar o 8,1× atual com o número divulgado antes não é maçã com maçã.
- O tipo de produto é usado como proxy do comportamento real: agente é Codex, ChatGPT Work e Dots; perguntar é ChatGPT. Uso de agente dentro desses três produtos não aparece na coluna de chat.
- Outros produtos, que responderam por 3,5% do token de saída medido em novembro de 2026, ficam fora do cálculo.
- A base da medição são organizações que pagam ChatGPT Enterprise. O 8,1× vale dentro desse recorte e não é retrato do mercado inteiro.
- Token de saída por usuário ativo mede volume de trabalho entregue pela IA por pessoa. Não é receita, não é lucro e não é qualidade do trabalho.
- Os resultados de Asana, BNY e Amplitude são contados pelas próprias empresas. No caso da Asana, os cerca de cinco anos eram a expectativa anterior à migração, e no da Amplitude o prazo é estimativa da empresa.
- A OpenAI reconhece que opera sob restrições diferentes das da maioria das empresas, então seus percentuais internos de uso de navegador, plugin e skill são referência de até onde dá para ir, não benchmark obrigatório.
- Os cinco passos publicados são recomendação de líderes de empresa para a transição a empresas agênticas, não resultado medido de implantação.
- Governança não é etapa opcional do fim da lista: sem identidade própria, acesso mínimo, aprovação humana e monitoramento com possibilidade de intervenção, o agente opera sem dono e sem freio.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Glossário

- Token de saída: unidade de texto que a IA devolve; no relatório, é a medida de volume de trabalho entregue.
- Usuário ativo: pessoa da organização que efetivamente usou o produto no período; serve de denominador da métrica.
- Gap de fronteira: a razão entre o token de saída por usuário ativo das empresas do top 10% e o das empresas típicas.
- Empresa típica: organização cliente do ChatGPT Enterprise entre o 45º e o 55º percentil de token de saída mensal por usuário ativo, a faixa da mediana.
- Empresa de fronteira: o top 10% da mesma curva, as organizações que mais geraram no mês.
- Produto agêntico: IA que executa a tarefa em vez de só responder; no relatório inclui ChatGPT Work, Codex e Dots.
- Agente persistente: agente que assume responsabilidade contínua, trabalhando sem esperar pedido explícito; o Dots é o exemplo citado.
- Codex: produto agêntico da OpenAI voltado a trabalho de engenharia de software, citado nos casos de migração de testes.
- ChatGPT Work: produto agêntico contado na fatia de delegação do relatório.
- Dots: agente persistente com responsabilidade contínua, anunciado pela OpenAI em 29 de setembro de 2026.
- Plugin: conexão que dá ao agente acesso ao dado e às ferramentas da empresa.
- Skill: instrução reutilizável que o agente executa para completar uma tarefa.
- Ferramenta de navegador ou computador: capacidade que permite ao agente navegar em sites e operar software, incluindo sistemas legados sem integração dedicada.
- Enterprise Signals: painel de indicadores de uso empresarial da OpenAI, com acesso aprovado pelo administrador.
- Sign in with ChatGPT: porta de entrada que compara a sua organização com as empresas de fronteira em benchmarks de uso.
- Modelo de raciocínio: classe de modelo apresentada pela OpenAI em 2024, voltada a resolver problemas complexos.
- Proxy: variável usada como substituta observável de um comportamento que não dá para medir diretamente; aqui, o tipo de produto substitui a intenção de uso.
- Percentil: posição de um valor numa curva ordenada; a mediana fica entre o 45º e o 55º percentil.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Para onde ir depois

O gap não é acesso a ferramenta. É a quantidade de trabalho que a empresa tem coragem de tirar das mãos das pessoas, e coragem, na prática, se mede em número.

- Leia o relatório completo no endereço openai.com/index/enterprise-ai-in-2027, onde estão a curva, as notas de metodologia e os cinco passos na formulação original.
- Peça a liberação do Enterprise Signals ao administrador da sua conta e coloque no calendário uma leitura mensal do seu token de saída por usuário ativo.
- Pratique o primeiro passo nesta semana: pegue um fluxo chato e recorrente, redesenhe-o como se o agente estivesse ali desde o início e escreva o objetivo do agente em uma frase.
- Rode esse agente com aprovação humana em cada passo por uma semana e registre quantas aprovações você deu e quantas correções foram necessárias.
- Classifique cada etapa do seu fluxo por alavanca: triagem, como no caso do BNY; execução paralela, como na Asana; responsabilidade contínua, como na Amplitude.
- Abra a governança por escrito antes de ampliar o escopo: o que roda sozinho, o que exige aprovação, quem é o dono e como se interrompe no meio.
- Acompanhe as publicações em openai.com/news para ver o que entra no uso empresarial nos ciclos seguintes ao relatório.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Além do vídeo

- Dentro da própria OpenAI, times de finança construíram ferramentas de previsão, o suporte melhorou a forma de resolver chamados e times de produto encontraram insights enterrados no feedback de cliente.
- O relatório cita o lançamento Skydive como reforço recente da capacidade de uso de computador pelos modelos.
- A nota de rodapé que define 1× como a média diária de tokens de saída por usuário ativo nas empresas típicas em novembro de 2026.
- A publicação The judgement bubble, de 15 de dezembro de 2026, listada na seção Intelligence Age.
- A publicação Dynamic Weird Machine, de 15 de dezembro de 2026, na seção Programming Research.
- A publicação Is insurance the answer?, de 14 de dezembro de 2026, e Preserving human understanding in the age of superintelligence, de 14 de dezembro de 2026.
- Introducing GPT-6.3 Astra e a respectiva System Card, ambos de 11 de dezembro de 2026, além de Reconstructing molecular structures with AI, de 10 de dezembro de 2026.
- How much water and electricity does AI use?, de 9 de dezembro de 2026, e Millennium expands access to OpenAI models and expertise, de 8 de dezembro de 2026.
- No newsroom, aparecem Introducing Images 2.6 e GPT-6 and Intelligent UI for everyone, de 7 de outubro de 2026.
- Parcerias listadas no newsroom: OpenAI e Salesforce ampliando a parceria em 2 de dezembro de 2026 e OpenAI e AWS em 1 de dezembro de 2026, além de Le Groupe Figaro em 18 de novembro de 2026 e Astra for Law em 17 de novembro de 2026.
