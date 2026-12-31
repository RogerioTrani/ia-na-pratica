# Git: exemplo de 10 a 3 mil PRs por dia em um repositório

_2026-12-31 · reportagem_

Esta apostila organiza os sinais que formam o cenário de IA para 2027: volume de código gerado por agentes, previsões sobre autoaperfeiçoamento, adoção no Brasil, mercado de trabalho, financiamento das empresas de IA e regulação. Você vai entender por que a revisão e a decisão sobre o que entra no código passam a ocupar o lugar da escrita como principal gargalo. Também vai separar números que medem grupos diferentes e saber o que cada um permite concluir. Ao aplicar os passos finais, conseguirá medir sua própria fila de entregas, definir critérios de aceite e revisar suas regras de uso de IA com regularidade.

## O fato

Como exemplo, o apresentador compara repositórios que recebiam de duas a dez mudanças por dia a volumes de 3.000 mudanças diárias. Em alguns casos, o volume citado chega a 4.000 ou 5.000 pedidos diários. Cada mudança ainda precisa ser aberta, lida e aprovada, de modo que aumentar a quantidade produzida não aumenta na mesma proporção a capacidade de decidir o que entra. Um agente de IA pode entregar uma função; uma pessoa continua responsável por dizer se aquela função entra no projeto.

Esse movimento aparece junto de outras mudanças. Jack Clark, cofundador da Anthropic, prevê que 2027 pareça dez vezes o que 2026 foi e fala em autoaperfeiçoamento da IA a partir do ano seguinte. Ao mesmo tempo, o AI Diffusion Report, levantamento da Microsoft, coloca a adoção de IA generativa no Brasil em 20,2% da população em idade ativa, contra 18,8% no mundo no segundo trimestre. Entre respondentes de uma pesquisa anual com quem desenvolve, 98,5% dizem usar IA no dia a dia.

O mercado e as regras acompanham esse ritmo. A Anthropic abriu capital e estreou na Nasdaq, enquanto seus contratos de infraestrutura para os próximos anos chegaram à casa dos 900 bilhões. A empresa também passou a bloquear pesquisas feitas com o Claude sobre desenvolvimento de IA, depois de já ter defendido desaceleração e de continuar pedindo algum tipo de regra. A Microsoft, por sua parte, projeta para 2027 e 2028 uma relação de tendências que inclui escala, presença da IA no trabalho, capacitação, segurança, soberania de dados e frontier firms.

## Por que isso importa

O ponto de partida para ler esses dados é separar produção de aprovação. Quando uma pessoa escreve código, parte do trabalho de entender aquela solução acontece durante a escrita. Com um agente produzindo mais entregas em paralelo, essa familiaridade pode não existir no momento em que o pedido chega à revisão. Uma fila maior exige critérios claros, porque aprovar sem ler transfere o custo do problema para depois da entrada no projeto.

A mesma lógica aparece fora do código. A capacidade de usar IA se espalha, mas adotar uma ferramenta não significa que a empresa tenha método, profissionais preparados ou retorno financeiro. O estudo da Microsoft menciona habilidade digital como questão de produtividade e empregabilidade e como prioridade para lideranças. A escassez de talentos citada por 30% dos entrevistados mostra que a dificuldade continua existindo mesmo onde o uso já se tornou comum.

Há ainda uma diferença entre previsão e medição. A previsão de Jack Clark expressa uma expectativa sobre velocidade e capacidade futura; os índices de adoção e de uso cotidiano descrevem respondentes e populações em recortes determinados. Tratá-los como a mesma classe de evidência produz conclusões frágeis. Uma leitura útil pergunta o que foi medido, em qual período e sobre quem, e só depois relaciona esse dado com o que pode acontecer em 2027.

## Do volume hipotético: a fila muda de lugar

O Git registra versões do código de um projeto e sustenta o fluxo em que mudanças são propostas, comparadas e incorporadas. O volume de 3.000 mudanças por dia expõe um limite prático desse fluxo: o sistema pode continuar recebendo registros, mas a equipe precisa dar conta da leitura, da aprovação e das consequências de cada entrada. O fato de o Git não ter sido desenhado para esse ritmo ajuda a explicar por que Anthropic e OpenAI estão criando ferramentas para atender às necessidades decorrentes da velocidade dos agentes.

A Anthropic também lançou uma linguagem própria baseada em Rust, usada para fazer esse tipo de avaliação. Rust é uma linguagem de programação associada aqui à base tecnológica dessa ferramenta; o ponto relevante para quem acompanha o mercado é que a produção em escala está pressionando também a infraestrutura ao redor do código. A mudança não se limita ao agente que escreve. Ela alcança o mecanismo que organiza, controla e avalia o que foi produzido.

Isso não significa que toda mudança gerada seja boa ou que todo repositório vá atingir o mesmo volume. O número é um exemplo hipotético, e o recorte importa. Ele serve como sinal de pressão sobre processos de revisão. Em um time menor, o mesmo problema pode aparecer com algumas dezenas de entregas por semana se ninguém tiver tempo nem critério para examiná-las.

## O autoaperfeiçoamento previsto por Jack Clark

Nesta discussão, autoaperfeiçoamento significa o modelo ajustar a si mesmo sem exigir uma etapa humana a cada volta. A previsão de Clark combina essa possibilidade com a ideia de um ano dez vezes maior que o anterior. Ela não estabelece uma taxa de crescimento medida nem garante que toda tarefa de IA fique dez vezes melhor. A interpretação segura é tratá-la como expectativa de aceleração, sujeita aos limites da capacidade prevista.

Existe uma disputa conceitual sobre até onde esse processo pode ir. De um lado, modelos podem combinar grandes quantidades de dados e testar combinações com rapidez, algo útil em campos como química e biologia, em que a verificação manual seria muito demorada. De outro, criar uma inovação completamente fora de um padrão é uma tarefa diferente de combinar e testar o que já está disponível. As duas capacidades podem coexistir, mas uma não prova automaticamente a outra.

Clark já pediu desaceleração, assim como Dario Amodei e Sam Altman. A convivência entre pedidos de freio e lançamentos sucessivos de modelos mostra uma tensão que interessa a quem constrói produtos: a orientação pública sobre segurança pode mudar mais devagar que o ciclo de lançamentos. Para quem depende de aprovação humana interna, a resposta prática é manter esse controle explícito, em vez de presumir que a velocidade do laboratório será a velocidade segura de adoção na própria empresa.

## O Claude Code e a ausência de um método fechado

O Claude Code é uma ferramenta que escreve e altera código a partir de instruções em texto. A Anthropic publicou um artigo repensando como o próprio time trabalha com ela, e essa revisão faz parte de um padrão mais amplo: a cada novo artigo sobre o uso interno de IA, partes do método anterior são substituídas. O que funcionava em uma fase deixa de ser tratado como regra permanente.

Para quem adota a ferramenta, isso muda a forma de organizar o aprendizado. Vale mais documentar o que está sendo testado e por que funcionou naquele contexto do que tentar transformar cada tutorial em procedimento definitivo. Um fluxo pode ser adequado para geração de funções pequenas e inadequado para mudanças que exigem decisão arquitetural. Sem essa distinção, a equipe alterna métodos sem saber qual parte do resultado veio da ferramenta e qual veio do processo.

A experiência dos primeiros anos também ajuda a dimensionar as promessas. Tópicos como loop engineering, graph engineering e harness circularam durante períodos intensos de experimentação; parte do que parecia exigir estudo imediato acabou tendo aplicação mais limitada. O episódio não prova que esses conceitos sejam inúteis. Ele mostra que interesse inicial, maturidade técnica e utilidade cotidiana são coisas diferentes.

## O Brasil no AI Diffusion Report e a capacitação

![Adoção de IA generativa: 20,2% no Brasil e 18,8% no índice global.](figuras/06-o-brasil-no-ai-diffusion-report-e-a-capa.png)

_Adoção de IA generativa: 20,2% no Brasil e 18,8% no índice global._

Segundo o AI Diffusion Report, a adoção de IA generativa no Brasil fecha o ano em 20,2% da população em idade ativa. O índice global de 18,8% se refere ao segundo trimestre.

O estudo trata habilidade digital como elemento de produtividade e empregabilidade, além de prioridade para as lideranças. Na pesquisa citada, 76% das organizações investem na capacitação de equipes de tecnologia da informação, responsáveis pela infraestrutura e pelas ferramentas internas. Outros 71% desenvolvem habilidades nas áreas de negócio, como produto e atendimento. Esses percentuais mostram onde as organizações pesquisadas direcionam investimento; não provam que as pessoas formadas já atendam à demanda.

A barreira aparece nos 30% dos entrevistados que consideram a escassez de talentos uma das principais barreiras à adoção. A dificuldade fica mais compreensível quando se lembra que os próprios desenvolvedores de modelos mudam seus processos com frequência. Existe também uma parcela relevante de empresas que ainda não começou a adotar IA ou começou de maneira embrionária e desorganizada. Para essas empresas, o desafio inclui escolher usos, organizar dados e demonstrar retorno, não apenas comprar assinaturas.

## Mercado de desenvolvimento: uso quase universal e instabilidade de carreira

Na pesquisa com quem desenvolve, 98,5% relatam usar IA no dia a dia para desenvolver. A pesquisa de 2027, em preparação, será a sétima edição. O índice se aproxima de 100%, mas vale apenas para os respondentes desse levantamento. Ele não mede a proporção de empresas que usam IA, nem informa qualidade, frequência de aproveitamento ou quantidade de código produzida. Sua força está em mostrar que, nesse grupo, usar a ferramenta deixou de ser comportamento raro.

O recorte de layoffs aponta na direção oposta ao entusiasmo com produtividade. Nos doze meses anteriores à resposta, 10,81% disseram ter sido impactados por layoff, enquanto 89,19% disseram que não. As respostas se concentraram mais no início de 2026, o que deixa em aberto se o percentual permaneceu igual ao longo dos meses seguintes. O índice não informa, sozinho, qualidade do mercado para quem continua empregado nem facilidade de recontratação.

As próximas perguntas pretendem investigar se quem perdeu o posto conseguiu se realocar e por qual salário, além de medir quem desistiu da área e quais ferramentas novas passou a usar. Essa distinção importa porque saída por escolha e saída por falta de oportunidade representam situações diferentes. A pesquisa também pretende abordar novas áreas de atuação e novas metodologias de desenvolvimento. Uma possível hipótese a verificar é a substituição de contratações por pessoas de nível ou salário menores; sem a nova coleta, isso permanece pergunta, não conclusão.

O fluxo de pessoas pode ocorrer nos dois sentidos. Os apresentadores preveem que profissionais de fora entrem na área, enquanto outros deixam de acompanhar o ritmo ou decidem mudar de atividade. Para a carreira individual, a consequência prática é manter uma rotina sustentável de atualização. Tentar acompanhar cada lançamento na mesma velocidade do laboratório aumenta o risco de cansaço sem garantir vantagem profissional.

## Diferencial não é só ter software

![Ter software não é o único diferencial; manter também importa.](figuras/08-diferencial-nao-e-so-ter-software.png)

_Ter software não é o único diferencial; manter também importa._

No início de 2026, agentes passaram a trabalhar de forma mais autônoma, com código de ótima qualidade, segundo um apresentador. Ter um software pronto perde parte do valor competitivo, porque outros times também conseguem gerar código rapidamente. Gerar rápido, porém, não é o mesmo que gerar de maneira adequada ao negócio. A solução ainda pode acumular problemas que aparecem depois, durante alterações e correções.

A própria IA pode corrigir alguns defeitos com custo baixo em tokens, como remover um trecho duplicado que repete uma regra. O custo de correção manual comparado ao custo automatizado explica por que a duplicação perdeu parte do peso que tinha em um fluxo totalmente artesanal. Isso não transforma duplicação em boa prática. Ela continua podendo esconder divergências entre cópias e exigir revisão para confirmar que a correção preserva o comportamento esperado.

O desenho do código ganha importância por causa do consumo de tokens, as unidades de texto que o modelo processa. Um código simples de ler exige menos texto e contexto para a IA compreender o que precisa modificar, reduzindo o consumo na manutenção. A vantagem não está em escrever menos linhas a qualquer preço; está em produzir uma estrutura que uma pessoa e um modelo consigam entender sem percorrer uma quantidade desnecessária de partes.

## As tendências da Microsoft e o que falta comprovar

A lista da Microsoft cobre 2027 e projeta também 2028. Seu primeiro eixo é a aceleração da escala. Escalar significa ampliar a aplicação de IA em atividades e operações, mas crescer em volume não garante valor. Um projeto pode executar muito mais tarefas rapidamente e, ainda assim, avançar na direção errada; nesse caso, a velocidade apenas aumenta a quantidade de retrabalho.

O segundo eixo coloca a IA mais presente no dia de trabalho, com capacitação tratada como estratégia de transformação. O uso de agentes é uma parte dessa presença, embora nem toda iniciativa com IA dê certo, inclusive entre projetos de grandes empresas. O terceiro eixo reúne segurança e soberania desde a concepção dos projetos. Soberania de dados trata do controle sobre onde a informação fica e sob qual jurisdição ou condição de uso ela circula.

A relação termina com frontier firms, empresas nas quais pessoas lideram e a IA opera o negócio ou grande parte dele. A tendência esperada é que a distância entre essas empresas e as demais aumente, porque quem já consegue evoluir com IA pode avançar mais depressa que quem ainda não estruturou sua operação. É uma projeção, não uma observação consolidada. Experiências anteriores de entregar gestão inteira a uma IA incluíram falhas, como compras desnecessárias e prejuízos em negócios pequenos, o que sustenta a cautela sobre retirar o olhar humano das decisões.

As próprias empresas de modelos oferecem um motivo adicional para cautela: a adoção de soberania e segurança nos discursos de tendências não elimina a preocupação com a quantidade de dados fornecida a esses serviços. Antes de ampliar o uso, o responsável pelo projeto precisa saber quais dados entram no fluxo e qual contrato rege esse uso.

## IPO, infraestrutura e quem paga a conta

A Anthropic abriu capital e sua cotação estreou na Nasdaq. O papel teve uma queda recente e estava acima do preço da oferta. Ao mesmo tempo, os compromissos de infraestrutura para os próximos anos chegaram à casa dos 900 bilhões. A abertura de capital permite captação, mas não elimina o peso dos compromissos operacionais de longo prazo nem demonstra que a receita atual cubra esses custos.

A OpenAI ainda não fez sua oferta, e as duas empresas disputam parte do mesmo dinheiro disponível no mercado. Mesmo uma dificuldade financeira isolada não significaria o fim da IA: a tecnologia e os usos já existem. O efeito mais direto para clientes aparece quando a falta de caixa ou a necessidade de retorno dos investidores pressiona preços, limites de uso e condições comerciais.

Assinaturas de 20 ou 100 dólares por mês já têm peso diferente para quem trabalha de forma autônoma no Brasil, por causa do câmbio. Uma elevação para valores muito acima desse patamar reduz o número de clientes para quem a conta fecha. É por isso que consumo de tokens se torna critério competitivo: uma plataforma que executa o trabalho gastando menos pode atrair usuários mesmo quando o preço nominal da assinatura parece semelhante.

## Regulação e bloqueio de pesquisas no Claude

A Anthropic passou a bloquear pesquisas feitas com o Claude sobre desenvolvimento de IA. Na prática, a restrição impede que a ferramenta seja usada nesses fluxos para ajudar a desenvolver um concorrente. A empresa apresenta também uma motivação de segurança: reduzir a possibilidade de surgirem modelos capazes de produzir dano amplo. Proteção comercial e argumento de segurança aparecem juntos nesse movimento.

Esse posicionamento coexistence com o pedido de regulação da própria Anthropic e com a opinião de que a regulação poderá avançar pelo mundo, além do Brasil. Para quem constrói produto, a incidência concreta depende das regras aplicáveis ao serviço usado e ao caso de uso. Uma função que parece legítima para a equipe pode esbarrar numa restrição específica do fornecedor.

Antes de lançar, leia as regras de uso do modelo e confira qual contrato sustenta a operação. O teste não é apenas se a função funciona tecnicamente. Ela precisa poder ser oferecida dentro das condições que você aceitou, com clareza sobre quem responde pelo uso e quais dados serão enviados.

## Os números

- 3.000 a 5.000 PRs por dia: números usados como exemplo da aceleração, comparados a duas, três ou dez PRs diárias antes; não medem aprovação ou utilidade.
- Dez vezes 2026: Tamanho relativo que Jack Clark atribui ao que 2027 pode parecer; é previsão de ritmo, não promessa de dez vezes mais produtividade para cada equipe.
- 20,2% e 18,8%: adoção de IA generativa na população em idade ativa no Brasil e índice global, respectivamente; o índice global citado é do segundo trimestre, enquanto o brasileiro é apresentado como fechamento do ano.
- 98,5%: respondentes da pesquisa com quem desenvolve que usam IA no dia a dia; não se estende automaticamente a toda a população de trabalhadores da área.
- 10,81% e 89,19%: respondentes que dizem ter sido ou não impactados por layoff nos últimos 12 meses; a concentração das respostas no início do ano limita a leitura do período seguinte.
- 76% e 71%: organizações pesquisadas que capacitam equipes de tecnologia da informação e desenvolvem habilidades nas áreas de negócio, respectivamente; capacitação oferecida não equivale a proficiência comprovada.
- 30%: entrevistados que consideram escassez de talentos uma das principais barreiras à adoção; o percentual não mede quantas vagas estão abertas.
- Cerca de 900 bilhões em contratos de infraestrutura: valor contratado para os próximos anos pela Anthropic, que representa compromisso futuro e não receita obtida.
- 20 e 100 dólares por mês: faixas de assinatura citadas entre usuários; o impacto em reais varia com o câmbio e o consumo efetivo de cada pessoa.

## O que muda para você

Se você trabalha com desenvolvimento, sua atenção precisa acompanhar a etapa que continua escassa. Imagine que sua ferramenta produza cinco propostas de alteração por dia e você só consiga revisar duas com atenção. O indicador útil não é o total de propostas abertas, mas a fila que permanece sem decisão e o número de problemas encontrados depois da aprovação. Aumentar a produção nesse cenário apenas aumenta o estoque de trabalho inacabado.

O critério de aceite deve existir antes da entrega, não como uma lista genérica de qualidades. Para uma alteração concreta, ele descreve o comportamento esperado e o que precisa ser verificado para aprová-la. Com isso, a pessoa revisa contra uma condição definida, em vez de negociar a cada rodada se aquela implementação parece boa.

O custo também entra na rotina. Ao comparar plataformas, registre o trabalho entregue junto com o consumo de tokens e o preço pago. Uma opção que consome menos tokens para a mesma tarefa reduz custo variável; para concluir que ela é melhor no seu caso, você ainda precisa verificar a qualidade da entrega e o tempo de revisão.

## O que fazer hoje

![Três ações para medir a fila, definir critérios e simplificar o código.](figuras/14-o-que-fazer-hoje.png)

_Três ações para medir a fila, definir critérios e simplificar o código._

1. Some quantas mudanças a sua IA entrega por semana e compare com quantas receberam revisão completa; o resultado esperado é enxergar se existe fila de aprovação e qual é o seu tamanho.
2. Escreva o critério de aceite de uma entrega desta semana antes de abrir a próxima e use esse critério na revisão; o resultado esperado é ter uma base explícita para aprovar, pedir correção ou rejeitar.
3. Revise o desenho de uma parte do código que costuma exigir manutenção frequente e simplifique o que dificulta sua leitura, mantendo o comportamento esperado; o resultado esperado é uma estrutura mais fácil de entender e de apresentar ao modelo sem contexto excessivo.
4. Leia as regras de uso da plataforma antes de lançar uma função de IA e confirme qual contrato sustenta a operação; o resultado esperado é identificar restrições aplicáveis ao seu caso de uso antes da oferta ao usuário.
5. Registre preço da assinatura, consumo de tokens e tempo de revisão no seu fluxo atual; o resultado esperado é ter uma referência própria para avaliar se uma mudança de plataforma ou plano realmente reduz custo.
6. Refaça essa revisão toda segunda-feira, incluindo mudanças de ferramenta, preço e regras de uso; o resultado esperado é manter o processo atualizado sem precisar reconstruir tudo a cada ciclo.

## O que conferir

- Não compare diretamente 20,2% no Brasil com 18,8% no mundo como se fossem medições simultâneas; o segundo índice é informado como do segundo trimestre.
- Não trate 98,5% como prova de que quase toda a força de trabalho de tecnologia usa IA da mesma forma; o número pertence aos respondentes da pesquisa e informa uso no dia a dia.
- Não converta os 10,81% de impacto por layoff em previsão para os próximos meses; as respostas se concentraram mais no início do ano e a realocação ainda precisa ser investigada.
- Não use a previsão de autoaperfeiçoamento como fato instalado; combineção rápida de dados e inovação fora do padrão são capacidades distintas, e o limite do processo continua em discussão.
- Não assuma que um método publicado pela Anthropic será permanente; a própria empresa revisa frequentemente sua forma de trabalhar com o Claude Code.
- Não interprete escala como valor gerado; projetos podem ampliar volume sem chegar ao objetivo e algumas empresas podem pausar iniciativas que não mostram retorno.
- Não retire revisão humana de decisões empresariais apenas porque o conceito de frontier firm prevê maior operação por IA; experiências anteriores citadas incluem falhas e prejuízos.
- Não presuma que valor de mercado ou captacao no IPO pague automaticamente os compromissos de infraestrutura; verifique a relação entre receita e custo e acompanhe possíveis repasses aos clientes.
- Não trate segurança, soberania de dados e conformidade como etapa posterior; defina o destino e o controle dos dados na concepção do projeto e confira as condições contratuais.

## Glossário

- Agente de IA: Sistema que executa tarefas com mais autonomia a partir de instruções, podendo produzir código e propor alterações.
- Critério de aceite: Condição escrita que uma entrega precisa satisfazer para ser aprovada.
- Git: Sistema que registra e organiza versões do código de um projeto.
- Repositório: Local onde ficam o código e o histórico das versões de um projeto.
- Pull request: Pedido para revisar e incorporar um conjunto de mudanças no código.
- Token: Unidade de texto processada pelo modelo; seu consumo afeta o custo de executar e manter soluções.
- Frontier firm: Empresa em que pessoas lideram e a IA opera o negócio ou grande parte dele, segundo a projeção da Microsoft.
- Soberania de dados: Controle sobre onde os dados ficam e sob quais condições de uso e jurisdição são tratados.
- Layoff: Demissão ligada a corte ou reestruturação de empregos em uma organização.
- Autoaperfeiçoamento: capacidade de uma IA melhorar a si mesma; previsão citada: isso pode ocorrer em 2027.
- IPO: Abertura de capital, quando uma empresa passa a ofertar suas ações publicamente.

## Para onde ir depois

Use esta semana para implantar uma rotina pequena e repetível: meça entregas e revisões, escreva critérios antes das próximas mudanças e registre custo junto com o resultado. Essa base permite comparar períodos com critério próprio, em vez de depender apenas da velocidade anunciada pelos fornecedores.

Depois, amplie a análise para a equipe ou empresa. Escolha um fluxo de IA, identifique quem responde pela decisão final, onde os dados circulam e qual regra de uso se aplica. Em paralelo, acompanhe as próximas edições dos levantamentos citados, especialmente os dados sobre realocação, salário, desistência da área e novas ferramentas, para substituir hipóteses por respostas medidas.

## Além do vídeo

- A previsão do ano anterior, de que seria o ano dos agentes, foi lembrada como um acerto parcialmente previsível, ao lado da expansão de temas de experimentação como loop engineering, graph engineering e harness.
- Foi mencionado um MBA em engenharia de software com IA da Full Cycle, com arquitetura de desenvolvimento com IA, engenharia de contexto, RAG, agentes, orquestração, testes e observabilidade.
- A pesquisa vai além de salários médios de júnior, pleno e sênior: reúne centenas de insights e prevê mais perguntas sobre comportamento de mercado.
- O VS Code foi citado como editor que vem perdendo relevância diante de outras ferramentas de orquestração de IA.
- Há uma referência a relatos de uma IA colocada para gerir uma cafeteria e ter faliço o negócio em duas semanas, usada como exemplo de cautela com operação autônoma.
- A comparação sobre previsões anuais lembra que parte dos acertos é normal e que previsões feitas no fim do ano podem falhar.
- Uma metáfora útil para acompanhar a IA é a de surfar uma onda: em vez de tentar vencer sua velocidade na força, o sujeito ajusta o ritmo para evitar exaustão.
