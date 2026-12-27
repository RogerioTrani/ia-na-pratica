# Devs preferiram painéis do MAI Code 2 às cegas

_2026-12-12 · noticia_

Esta apostila explica o MAI Code 2, modelo de IA da Microsoft voltado para programação, apresentado em 18 de novembro de 2026. Você vai entender o que o modelo faz e como ele se compara ao GPT-6.1 Sol e ao Claude Opus 5.5 em desempenho e em custo. Também vai ver por que o preço atual depende de um desconto com prazo, onde o modelo está disponível, quais são os seus limites e o que a versão Flash oferece. Ao final, você sabe como testar o MAI Code 2 no seu trabalho antes de decidir.

## O fato

Em 18 de novembro de 2026, a Microsoft apresentou o MAI Code 2, um novo modelo de IA voltado para programação. Segundo a empresa, em qualidade de geração de código ele se aproxima das principais soluções da OpenAI e da Anthropic, mas custa muito menos.

Junto com a versão padrão veio o MAI Code 2 Flash, uma versão compacta. Os dois modelos já estão integrados ao GitHub Copilot, disponíveis para assinantes dos planos pagos.

## Por que isso importa

Um modelo de IA é um programa treinado para ler e produzir texto. Na programação, isso significa ler código e sugerir, corrigir ou escrever trechos de programa a pedido de quem desenvolve.

Ao comparar modelos, duas perguntas pesam: quão bem ele resolve as tarefas e quanto custa cada tarefa. A Microsoft diz que não aposta na liderança absoluta em testes, e sim na relação entre desempenho e preço. Para quem usa IA no trabalho diário, um modelo quase tão bom e bem mais barato pode compensar mais, desde que funcione no tipo de tarefa que você faz.

## Para que o MAI Code 2 foi feito

A Microsoft diz que o MAI Code 2 foi projetado para o desenvolvimento corporativo do dia a dia. As tarefas citadas são: depuração aprofundada, que é encontrar e corrigir erros no código; edição simultânea de vários arquivos; análise de grandes repositórios, que são projetos com muito código reunido em um só lugar; e criação de interfaces de usuário, as telas com que a pessoa interage.

Imagine que um erro aparece em uma tela, mas a causa está em outro arquivo. Editar vários arquivos juntos é o recurso que permite ajustar os dois na mesma tarefa, em vez de corrigir um por um.

## Desempenho nos testes

![Média de desempenho em quatro testes: 63,2% (MAI Code 2), 64,1% (GPT-6.1 Sol) e 65,3% (Cla](figuras/04-desempenho-nos-testes.png)

_Média de desempenho em quatro testes: 63,2% (MAI Code 2), 64,1% (GPT-6.1 Sol) e 65,3% (Cla_

Nas avaliações internas da Microsoft, o MAI Code 2 teve média de 63,2% em quatro testes de programação: DeepSWE 1.1, Terminal-Bench 2.1, SWE-Atlas e FrontierCode v1.1. O GPT-6.1 Sol ficou em 64,1% e o Claude Opus 5.5 em 65,3%. A diferença é pequena.

Em termos percentuais, a Microsoft afirma que o novo modelo oferece cerca de 98% do desempenho da solução da OpenAI e 96% das capacidades do modelo da Anthropic. Esse número é uma média de quatro testes, e não o resultado de uma tarefa específica.

## Custo por tarefa

![Custo médio por tarefa: $0,309 (MAI Code 2), $0,761 (GPT-6.1 Sol) e $6,306 (Claude Opus 5.](figuras/05-custo-por-tarefa.png)

_Custo médio por tarefa: $0,309 (MAI Code 2), $0,761 (GPT-6.1 Sol) e $6,306 (Claude Opus 5._

O principal argumento da Microsoft é o custo de uso. Em uma tarefa típica, o MAI Code 2 custa, em média, $0,309. O GPT-6.1 Sol custa $0,761 na mesma comparação; o da Microsoft sai cerca de 60% mais barato.

Frente ao Claude Opus 5.5, a diferença chega a vinte vezes: $6,306 por tarefa, contra $0,309 do MAI Code 2, que fica em cerca de 5% desse custo. Para estimar o gasto de um time, é preciso saber quantas tarefas ele executa. O valor por tarefa, sozinho, não diz esse total.

## Preço com prazo

![Com o fim do desconto de 50%, as tarifas básicas dobram após 17 de maio de 2027.](figuras/06-preco-com-prazo.png)

_Com o fim do desconto de 50%, as tarifas básicas dobram após 17 de maio de 2027._

Os preços informados já têm um desconto temporário de 50%, válido até 17 de maio de 2027. Depois desse prazo, as tarifas básicas dobram: $1 por milhão de tokens de entrada e $5 por milhão de tokens de saída.

Token é o pedaço de texto que o modelo lê e escreve, e é por tokens que se cobra. Entrada é o que você envia ao modelo; saída é o que ele devolve. Mesmo com o dobro das tarifas, a Microsoft afirma que o MAI Code 2 continuaria custando cerca de dez vezes menos que o Claude Opus 5.5.

## Interface: o teste cego de front-end

Em um teste cego de tarefas de front-end, desenvolvedores preferiram, em 64% a 68% dos casos, os painéis de controle e as visualizações gerados pelo MAI Code 2 aos resultados gerados pelo GPT-6 Sol. Front-end é a parte de um sistema que o usuário vê e usa, como telas e painéis.

Teste cego quer dizer que quem avalia não sabe qual modelo gerou cada resultado. Esse formato reduz a influência da marca na escolha. Quem perde horas ajustando painel ou visualização é o público mais diretamente ligado a esse resultado.

## Versão Flash

Junto com o modelo padrão veio o MAI Code 2 Flash, uma versão compacta voltada a pequenas correções rápidas e à explicação de trechos de código. Exemplo: uma dúvida sobre o que faz uma função curta, ou um ajuste pontual em um arquivo.

O Flash concorre com o GPT-6 Luna e com o Claude Haiku 5.5, com custos equivalentes a 65% e 20% dos preços deles, respectivamente. Ou seja, o Flash custa 65% do preço do GPT-6 Luna e 20% do preço do Claude Haiku 5.5.

## Onde usar

Os dois modelos já estão integrados ao GitHub Copilot e disponíveis para assinantes dos planos pagos. Quem já usa o Copilot tem o modelo dentro da ferramenta que já usa.

A versão Flash também pode ser testada em prévia na plataforma Microsoft Foundry.

## Limites do modelo

A própria Microsoft reconhece limites. O MAI Code 2 não foi otimizado para pesquisas científicas fundamentais, e também não foi feito para agentes de IA autônomos complexos, com longo horizonte de planejamento. Agente é um programa que executa etapas sozinho para cumprir um objetivo.

Nesses casos, o Claude Opus 5.5 mantém a liderança. No teste SWE-Atlas, o modelo da Anthropic supera o da Microsoft em 14,4 pontos percentuais. Ponto percentual é a diferença entre duas porcentagens, e não a porcentagem da diferença.

## Os números

- 63,2%: média do MAI Code 2 nos quatro testes internos da Microsoft. Mede desempenho em programação, e não a nota de uma tarefa só.
- 64,1% (GPT-6.1 Sol) e 65,3% (Claude Opus 5.5): médias dos mesmos quatro testes para cada modelo.
- 98% e 96%: parte do desempenho da OpenAI e da Anthropic que o MAI Code 2 oferece, segundo a Microsoft.
- $0,309: custo médio por tarefa típica do MAI Code 2, com o desconto de 50%.
- $0,761 (GPT-6.1 Sol) e $6,306 (Claude Opus 5.5): custo médio por tarefa típica desses modelos na mesma comparação. A diferença é de cerca de 60% e de vinte vezes.
- 50% e 17 de maio de 2027: tamanho do desconto temporário e data em que ele termina.
- $1 e $5 por milhão de tokens: tarifas básicas de entrada e saída depois do fim do desconto.
- 64% a 68%: preferência em teste cego de front-end, contra o GPT-6 Sol.
- 65% e 20%: custo do Flash em relação ao GPT-6 Luna e ao Claude Haiku 5.5, respectivamente.
- 14,4 pontos percentuais: vantagem do Claude Opus 5.5 no teste SWE-Atlas.

## O que muda para você

Se você já usa o GitHub Copilot em plano pago, o MAI Code 2 está disponível dentro da ferramenta que você usa. Exemplo: quem passa horas ajustando um painel de controle pode pedir a mesma tarefa ao MAI Code 2 e ao modelo que usa hoje, e comparar o resultado com calma.

Se o seu trabalho envolve pesquisa científica fundamental ou agentes que rodam sozinhos por longos períodos, a própria Microsoft diz que o modelo não foi feito para isso. Nesse caso, a decisão depende do seu tipo de tarefa, e não só do preço. Se você faz muitas tarefas, considere também o prazo do desconto, que termina em 17 de maio de 2027.

## O que fazer hoje

1. Confirme se você usa o GitHub Copilot em plano pago. Resultado esperado: você sabe se tem acesso aos dois modelos pela ferramenta.
2. Escolha uma tarefa real de painel ou visualização do seu projeto. Resultado esperado: você tem um caso concreto para comparar, e não um exemplo genérico.
3. Faça a mesma tarefa com o MAI Code 2 e com o modelo que você usa hoje. Resultado esperado: duas soluções lado a lado, para comparar o resultado e o tempo de ajuste.
4. Anote a data de 17 de maio de 2027 e o valor das tarifas depois dela. Resultado esperado: você sabe quando o preço com desconto termina antes de planejar o uso.

## O que conferir

Fato é o que a Microsoft informou sobre desempenho, custo e disponibilidade. Hipótese é achar que o mesmo resultado vale no seu projeto. Só o teste no seu caso confirma a hipótese.

- Os números de desempenho e custo vêm de avaliações internas da Microsoft. Teste no seu caso antes de confiar neles.
- As comparações usam nomes diferentes: o desempenho compara com o GPT-6.1 Sol, e o teste de interface compara com o GPT-6 Sol. Não some um resultado no outro.
- O custo é por tarefa típica. O valor depende do que a tarefa exige e não serve para calcular o gasto total de um time.
- O preço de $0,309 vale com o desconto de 50%, até 17 de maio de 2027. Depois, a tarifa básica dobra.
- A preferência em teste cego vale para tarefas de front-end, com painéis e visualizações. Não vale para todas as tarefas de programação.
- Pesquisa científica fundamental e agentes autônomos de longo horizonte ficam fora do que o modelo foi feito. Nesses casos, o Claude Opus 5.5 segue na frente.
- Revisão humana: todo código gerado por IA deve passar pela revisão de quem vai usá-lo, principalmente antes de ir para produção.

## Glossário

- Token: pedaço de texto que o modelo lê e escreve. A cobrança do uso é feita por tokens.
- Entrada: o texto que você envia ao modelo.
- Saída: o texto que o modelo devolve como resposta.
- Benchmark: conjunto padronizado de tarefas usado para comparar modelos.
- Teste cego: avaliação em que quem avalia não sabe qual modelo gerou cada resultado.
- Front-end: a parte de um sistema que o usuário vê e usa, como telas e painéis.
- Agente de IA: programa que executa etapas sozinho para cumprir um objetivo.
- Ponto percentual: diferença entre duas porcentagens. Ir de 60% para 65% são 5 pontos percentuais.
- Desconto temporário: redução de preço que vale até uma data definida.
- GitHub Copilot: assistente de programação com IA da GitHub.

## Para onde ir depois

- Teste o MAI Code 2 em uma tarefa real de painel ou visualização e compare com o modelo que você usa hoje.
- Se o seu trabalho passa por pesquisa científica ou agentes autônomos, avalie outros modelos para esse caso, já que o MAI Code 2 não foi feito para ele.
- Acompanhe o prazo de 17 de maio de 2027 e refaça a conta de custo quando ele se aproximar.
