# Configuração de saúde da OpenAI cobra o mesmo que o GPT-6.2 base

_2026-12-06 · noticia_

Em 24 de novembro de 2026 a OpenAI publicou no changelog da API as configurações de saúde dos seus modelos, com os identificadores gpt-6.2-astra-healthcare e gpt-6.2-sol-healthcare cobrando exatamente o preço dos modelos base nas duas bandas de contexto. O medidor ficou igual; o que mudou é o que fica em volta do modelo: um arnês para perguntas clínicas e, quando a busca web está ligada, um índice dedicado de fontes médicas. Esta apostila explica como os quatro IDs da linha de saúde se distribuem por geração, onde a tabela de preços é idêntica coluna por coluna ao base, o que é necessário para chamar e para processar dados protegidos de saúde, e por que nenhum número publicado de desempenho é da configuração em si. Depois de ler, você sabe refazer a conta de custo nas duas bandas, verificar a elegibilidade da sua organização, separar o que é resultado de modelo base do que é resultado da configuração e medir no seu próprio fluxo antes de migrar qualquer atendimento.

## O fato

No changelog da OpenAI API, uma entrada de Feature datada de 24 de novembro de 2026 libera as Healthcare model configurations para a Responses API e vincula a elas quatro identificadores de modelo. Dois são novos nesta geração: gpt-6.2-astra-healthcare e gpt-6.2-sol-healthcare.

Os dois carregam exatamente o preço de tabela dos modelos de uso geral em que foram construídos: US$ 2,00 e US$ 8,00 por milhão de tokens de entrada, US$ 10,00 e US$ 40,00 por milhão de tokens de saída. O que muda não é o medidor, e sim a estrutura em volta do modelo: um arnês voltado a perguntas clínicas e, quando o modelo usa busca web, um índice dedicado de fontes médicas.

A formulação da própria OpenAI para o produto é “healthcare model configurations”, e ela diz mais do que parece: é configuração, não modelo novo. O único lugar oficial em que esses SKUs aparecem como produto é a página de preços, em Specialized models → Healthcare model configurations. O catálogo público de modelos segue sem listar nenhum deles.

Fonte: <https://developers.openai.com/api/docs/changelog>

## Por que isso importa

Clínica e operadora de saúde que já roda IA no dia a dia costuma montar a planilha contando com um prêmio de preço embutido no token: a ideia de que um rótulo clínico justifica cobrar mais. Esse acréscimo não veio. Na banda curta e na banda longa de contexto, o valor anunciado é o mesmo do modelo geral, o que significa que quem já orçou o mês pode estar olhando para um número que não corresponde à fatura.

Importa também pelo lado inverso: preço igual não torna a configuração intercambiável com o modelo base. O arnês clínico altera a busca e o comportamento, e o checkpoint por baixo é o de sempre, com as falhas conhecidas. A decisão de compra se desloca do custo por token para duas perguntas que a tabela não responde — o que existe dentro do índice médico e o que a configuração entrega no seu fluxo real.

A leitura honesta do lançamento é estreita: a linha de saúde subiu para os checkpoints 6.2, o preço não se moveu, e quase tudo que um comprador precisaria saber antes de comprometer um fluxo clínico ainda não foi escrito. Isso não é um detalhe de marketing; é o estado do produto nesta data.

Fonte: <https://developers.openai.com/api/docs/pricing>

## O que a OpenAI lançou em 24 de novembro

O registro primário é a entrada do changelog, uma linha de Feature que casa modelos selecionados a um arnês tailorizado para perguntas clínicas e muda o comportamento da busca web. Ela é a confirmação oficial de que os identificadores existem e são chamáveis no endpoint v1/responses.

Todo o resto — a expectativa de lançamento, a descrição do produto, os números de desempenho — vem de material anterior ou de terceiros. Quando um texto de divulgação e o changelog discordarem, o changelog é o documento que descreve o que está no ar.

```
Released Healthcare model configurations for the Responses API, pairing select OpenAI models with a harness tailored to clinical questions. When the model uses web search, it searches a dedicated index of medical sources.
```

Fonte: <https://developers.openai.com/api/docs/changelog>

## Os quatro identificadores e o buraco na geração 6.1

![A faixa de saúde carregou apenas o Sol na 6.1 e retomou o Astra na 6.2, com quatro IDs ane](figuras/04-os-quatro-identificadores-e-o-buraco-na-.png)

_A faixa de saúde carregou apenas o Sol na 6.1 e retomou o Astra na 6.2, com quatro IDs ane_

A entrada do changelog anexa quatro IDs, e o conjunto não é ordenado: ele revela como a linha de saúde foi mantida ao longo das gerações. A faixa de saúde carregou apenas o Sol pela geração 6.1 e retomou o Astra na 6.2.

Existe uma consequência prática nesse formato. Um pipeline clínico que estivesse preso a um Astra de saúde não tinha parada intermediária: o único caminho de upgrade até esta semana era justamente a entrada 6.2 que acabou de aparecer. Para essas equipes, qualquer avaliação feita agora é um salto de duas gerações, não de uma — e a diferença medida não é atribuível a um único passo da linha.

Note também que os preços das gerações antigas não acompanham os da 6.2: o gpt-6-astra-healthcare custa mais que o gpt-6.2-astra-healthcare, e o gpt-6.1-sol-healthcare tem tabela própria, sem preço de escrita em cache listado.

- gpt-6-astra-healthcare — primeira entrada da linha de saúde, sobre a geração GPT-6: US$ 10,00 de entrada, US$ 50,00 de saída e US$ 1,00 de entrada em cache por milhão de tokens.
- gpt-6.1-sol-healthcare — o modelo pequeno levado à geração 6.1: US$ 2,00 de entrada e US$ 10,00 de saída por milhão de tokens, entrada em cache a US$ 0,10. Nenhum preço de escrita em cache é listado para ele.
- gpt-6.2-sol-healthcare — o modelo pequeno na geração atual: US$ 2,00 de entrada, US$ 10,00 de saída e US$ 0,10 de entrada em cache.
- gpt-6.2-astra-healthcare — o flagship na geração atual: US$ 8,00 de entrada, US$ 40,00 de saída e US$ 0,40 de entrada em cache.
- gpt-6.1-astra-healthcare não existe. A ausência é o dado: não houve checkpoint intermediário de saúde para o Astra entre a geração 6 e a 6.2.

Fonte: <https://developers.openai.com/api/docs/pricing>

## O preço: paridade coluna por coluna

As duas configurações novas são precificadas de forma idêntica aos seus modelos base, incluindo as colunas de escrita em cache, nas duas bandas de contexto. Não é coincidência de arredondamento: é a mesma tabela com outro nome de modelo.

A banda longa também casa. Acima de 272 mil tokens de entrada, o gpt-6.2-astra-healthcare lista US$ 16,00 de entrada, US$ 60,00 de saída e US$ 0,80 de entrada em cache — os mesmos números do GPT-6.2 Astra simples. O gpt-6.2-sol-healthcare lista US$ 4,00, US$ 15,00 e US$ 0,20, iguais aos do GPT-6.2 Sol simples. Quem assumiu um prêmio no invólucro clínico errou nos dois sentidos.

Uma ressalva fica do lado da saúde: a OpenAI rotula essas tarifas como promocionais. A nota de rodapé da página de preços diz que o preço promocional das quatro configurações de saúde está disponível “at least through December 31, 2026”. O “at least” é o que importa para orçamento: um plano que trata a configuração como neutra em custo deve carregar uma hipótese de vencimento em 1º de janeiro de 2027, depois da qual o que mantém a paridade é apenas a escolha comercial da OpenAI.

- Entrada do GPT-6.2 Astra: US$ 8,00 no base contra US$ 8,00 na configuração de saúde, por milhão de tokens.
- Saída do GPT-6.2 Astra: US$ 40,00 no base contra US$ 40,00 na configuração de saúde, por milhão de tokens.
- Entrada em cache do GPT-6.2 Astra: US$ 0,40 nos dois lados, por milhão de tokens.
- Entrada do GPT-6.2 Sol: US$ 2,00 no base contra US$ 2,00 na configuração de saúde, por milhão de tokens.
- Saída do GPT-6.2 Sol: US$ 10,00 no base contra US$ 10,00 na configuração de saúde, por milhão de tokens.
- Entrada em cache do GPT-6.2 Sol: US$ 0,10 nos dois lados, por milhão de tokens.
- Banda acima de 272 mil tokens de entrada: no Astra, 2 vezes o preço de entrada (US$ 16,00) e 1,5 vez o de saída (US$ 60,00); no Sol, US$ 4,00 e US$ 15,00 — nos dois casos, idêntico ao modelo base.

Fonte: <https://developers.openai.com/api/docs/pricing>

## O que é o arnês clínico

![O arnês clínico fica entre a sua requisição e o modelo: é configuração, não pesos novos.](figuras/06-o-que-e-o-arnes-clinico.png)

_O arnês clínico fica entre a sua requisição e o modelo: é configuração, não pesos novos._

Arnês clínico é a camada que fica entre a sua requisição e o modelo: um conjunto de instruções e ferramentas desenhado para perguntas clínicas. É a parte do produto que a fatura não mostra, porque é cobrada como token do mesmo jeito que qualquer chamada.

Tudo indica que não se trata de um conjunto de pesos diferente. A OpenAI chama isso de “configurations”, lista os IDs numa seção de preços ao lado de variações especializadas como o Astra for Law e precifica a partir da mesma base de tokens dos modelos-pai. Isso é consistente com um invólucro de prompt e ferramenta sobre um checkpoint existente, e inconsistente com um modelo clínico treinado à parte — e a OpenAI não disse isso com todas as letras, o que é justamente o que torna a distinção importante.

Para quem avalia segurança clínica, a conclusão é direta: você está avaliando uma configuração de prompt e ferramenta, e os modos de falha conhecidos do modelo por baixo viajam junto. A formatação melhora, o vocabulário parece mais adequado ao domínio, e mesmo assim um erro que o checkpoint comete continua disponível dentro do arnês.

O arnês aparece descrito com mais detalhe no post de saúde da OpenAI, de 16 de novembro, que trata a configuração como um conceito único de produto e não nomeia os identificadores individuais — ele é anterior à entrada de 6.2 no changelog.

Fonte: <https://developers.openai.com/api/docs/changelog>

## A busca por índice médico, e o que ela muda

A outra metade do arnês é a recuperação de informação. O changelog é explícito: dentro de uma configuração de saúde, a busca web consulta um índice dedicado de fontes médicas, e não a web aberta. Essa é a diferença substantiva em relação a chamar o GPT-6.2 Astra simples com a ferramenta de busca anexada — mesma família de identificadores, corpus diferente atrás da ferramenta e, presume-se, comportamento de citação diferente como resultado.

O lado frágil é a auditoria. A OpenAI não publicou o conteúdo do índice, sua cadência de atualização nem como ele trata retratações. Num contexto regulado, um corpus com procedência clínica documentada tem valor real; um corpus não documentado, sem cadência e sem política de retirada, é uma dependência que você não consegue auditar — e nenhum preço de token, por promocional que seja, compensa isso.

Imagine que uma diretriz de conduta é revista e parte do que estava publicado é retirada. Com busca na web aberta, você vê o texto novo circular e pode datar a mudança. Com um índice fechado cujo conteúdo não é publicado, a atualização aparece quando o índice for atualizado, e a retratação só aparece se o índice decidir carregá-la. Essa é a pergunta que vale levar para o time de contas.

Fonte: <https://developers.openai.com/api/docs/changelog>

## Quem pode chamar, e o que é preciso para dados protegidos

Para chamar, não é preciso entrar em programa nenhum. A Central de Ajuda da OpenAI afirma que as configurações de saúde estão disponíveis para organizações com acesso à OpenAI API, sem necessidade de ChatGPT for Healthcare nem de workspace ChatGPT Enterprise. Os identificadores são chamados via Responses API, no endpoint v1/responses.

Para processar dados protegidos de saúde — o PHI, sigla em inglês para Protected Health Information — a condição muda: aí a organização precisa ter um Business Associate Agreement, o BAA, assinado com a OpenAI, além de atender aos requisitos de configuração.

O post de 16 de novembro descreve a disponibilidade pelo caminho comercial: acesso via OpenAI API for Healthcare, contato de vendas para fluxos clínicos e administrativos, compra direta ou por oferta privada no AWS Marketplace. Ele não detalha quais organizações qualificam para cada modalidade, e essa é a conversa que se tem com o time de contas, não com a documentação.

- Organização com acesso à OpenAI API: pode chamar os identificadores pela Responses API, sem ChatGPT for Healthcare e sem workspace Enterprise.
- Organização que processa PHI: precisa de BAA assinado com a OpenAI e do atendimento aos requisitos de configuração.
- Caminho comercial descrito no post de 16 de novembro: OpenAI API for Healthcare, com contato de vendas e compra direta ou via AWS Marketplace private offer.

```
Healthcare model configurations are available to API organizations. You don't need a ChatGPT for Healthcare or ChatGPT Enterprise workspace to use them.
```

Fonte: <https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api>

## O que a OpenAI divulga sobre desempenho

A OpenAI mede a configuração no HealthBench Professional e reporta 74,4% para o GPT-6.2 Astra com a configuração de saúde — número que apresenta como 6,3 pontos à frente do sistema não-OpenAI de melhor pontuação. O mesmo material dá economia por resposta de US$ 1,37 contra US$ 2,90 de um sistema de comparação e tempo médio de resposta de 23 segundos contra quase três minutos.

Todos esses valores são reportados pelo fornecedor e não reproduzidos por terceiros. Devem ser lidos como descrição da intenção do produto, não como resultado auditado.

Há ainda uma sobreposição de datas que merece atenção: o 74,4% é atribuído a “GPT-6.2 Astra com a configuração de saúde” e é anterior à entrada de 24 de novembro no changelog. Não está claro que ele tenha sido rodado sobre o SKU que existe agora.

## Os benchmarks independentes medem o modelo base

Como ninguém publicou resultado de um SKU de saúde específico, os únicos números de capacidade disponíveis são dos modelos base fazendo trabalho clinicamente adjacente. O primeiro deles é o Healthcare & Medical Index da Artificial Analysis, um agregado que combina AA-Omniscience v1.1, AA-Briefcase v1.1, MLCR-AA, AutomationBench-AA e HLE-Diamond.

Na leitura atual, o GPT-6.2 Astra marca 57 no índice, com o GPT-6.2 Sol em 53, ambos no esforço máximo de raciocínio. No esforço baixo, o mesmo índice cai para 42 e 41, respectivamente. Essa segunda linha é o lembrete útil: “Astra está quatro pontos à frente do Sol” só é verdade com as duas configurações de esforço iguais.

O ponto que não pode ser perdido: nenhum dos dois números mede a configuração de saúde. Medem o modelo base, no esforço máximo, sem o arnês clínico e sem o índice médico.

- GPT-6.2 Astra no esforço máximo: 57 pontos no Healthcare & Medical Index. É a pontuação do modelo base, não da configuração de saúde.
- GPT-6.2 Sol no esforço máximo: 53 pontos no mesmo índice, também do modelo base.
- Esforço baixo: 42 (Astra) e 41 (Sol). A distância entre os dois modelos encolhe quando o orçamento de raciocínio cai, o que mostra que o esforço é variável de teste, não detalhe.

Fonte: <https://artificialanalysis.ai/indexes/healthcare-and-medical>

## O teste de tarefas longas da Surge AI

![No DAYJOB: Healthcare, Claude Opus 5.5 marca 48,3%, contra 34,4% do Astra e 17,2% do Sol.](figuras/11-o-teste-de-tarefas-longas-da-surge-ai.png)

_No DAYJOB: Healthcare, Claude Opus 5.5 marca 48,3%, contra 34,4% do Astra e 17,2% do Sol._

O retrato independente do lado de agentes é mais duro. O DAYJOB: Healthcare, da Surge AI, é um benchmark de 50 tarefas clínicas e administrativas corrigidas por especialistas, no formato de tarefa longa, com ferramentas e nota tudo-ou-nada. No lançamento dos modelos base, a Surge reportou GPT-6.2 Astra em 34,4% e GPT-6.2 Sol em 17,2%, com o Claude Opus 5.5 liderando em 48,3%.

A Surge descreveu o resultado do Sol como uma regressão de 8 pontos em relação aos 25,2% do GPT-6.1 Sol e como a maior regressão que mediu naquele dia. Espelhos de terceiros dessa mesma tabela mostram valores diferentes para configurações mais antigas, então cite os números do próprio operador ou não cite nenhum — mas a direção é consistente entre eles: o modelo barato não é o que se coloca sozinho diante de trabalho clínico.

De novo, o recorte: nenhum dos dois benchmarks — nem este, nem o índice de saúde — mediu as configurações com sufixo “-healthcare”. Os dois medem o que acontece quando o modelo base é jogado numa tarefa longa, com ferramentas e nota tudo-ou-nada. É o proxy mais próximo que existe, e não é um proxy favorável.

- 50 tarefas clínicas e administrativas corrigidas por especialistas no DAYJOB: Healthcare — o tamanho da amostra define o quanto o número pode oscilar entre execuções.
- GPT-6.2 Astra: 34,4%. GPT-6.2 Sol: 17,2%. Claude Opus 5.5: 48,3%, na liderança. Todas as três medidas são de modelos base, no esforço máximo.
- Regressão do Sol: 17,2% contra 25,2% do GPT-6.1 Sol, 8 pontos abaixo, descrita pela Surge como a maior do dia.

Fonte: <https://surgehq.ai/benchmarks/dayjob-healthcare>

## Os números

Cada valor abaixo vem de uma superfície diferente — tabela de preço, material do fornecedor ou benchmark de terceiros — e misturar as origens é o erro mais comum ao citar este assunto em uma decisão de compra.

- 24 de novembro de 2026: data da entrada de Feature no changelog da API, o registro oficial de que as configurações de saúde existem na Responses API.
- 4: quantidade de identificadores anexados à entrada do changelog, distribuídos em três gerações, sem um Astra na geração 6.1.
- US$ 8,00 / US$ 40,00: entrada e saída do gpt-6.2-astra-healthcare por milhão de tokens, na banda até 272 mil tokens de entrada — o mesmo preço do Astra base, e não um valor por hora ou por consulta.
- US$ 0,40: entrada em cache do gpt-6.2-astra-healthcare por milhão de tokens, igual ao base. Depende de acerto de cache, então não aparece numa conta feita só com entrada e saída.
- US$ 16,00 / US$ 60,00 / US$ 0,80: a mesma configuração na banda acima de 272 mil tokens de entrada — o dobro na entrada, 1,5 vez na saída. Vale para requisições individuais muito longas, não para volume acumulado no mês.
- US$ 2,00 / US$ 10,00 / US$ 0,10: entrada, saída e cache do gpt-6.2-sol-healthcare até 272 mil tokens de entrada; US$ 4,00 / US$ 15,00 / US$ 0,20 acima disso. Mesmos valores do Sol base.
- US$ 10,00 / US$ 50,00 / US$ 1,00: entrada, saída e cache do gpt-6-astra-healthcare, a entrada mais antiga da linha — é o dobro da entrada da versão 6.2, o que torna a migração da geração 6 para a 6.2 uma troca com redução de preço.
- 31 de dezembro de 2026: piso do preço promocional declarado para as quatro configurações de saúde. É uma data mínima, não um prazo firme; depois dela, a paridade com o base depende de decisão comercial.
- 74,4%: pontuação reportada pela OpenAI no HealthBench Professional para o GPT-6.2 Astra com a configuração de saúde, 6,3 pontos acima do melhor sistema não-OpenAI. É número do fornecedor, não reproduzido, e anterior à entrada do changelog.
- US$ 1,37 contra US$ 2,90 e 23 segundos contra quase três minutos: custo por resposta e tempo médio de resposta divulgados pela OpenAI contra um sistema de comparação. Só dizem respeito a esse teste do fornecedor, não ao seu fluxo.
- 57 e 53: Healthcare & Medical Index da Artificial Analysis para os modelos base GPT-6.2 Astra e GPT-6.2 Sol no esforço máximo de raciocínio; 42 e 41 no esforço baixo. Nenhum dos quatro valores é da configuração de saúde.
- 34,4% e 17,2%: DAYJOB: Healthcare, da Surge AI, com 50 tarefas clínicas corrigidas por especialistas, para os modelos base no esforço máximo, contra 48,3% do Claude Opus 5.5. Também não medem a configuração de saúde.
- 404: resposta retornada ao pedir a página de documentação individual de cada novo SKU. Não há janela de contexto, tabela de limite de taxa nem política de deprecação específicas da linha de saúde.

Fonte: <https://developers.openai.com/api/docs/pricing>

## O que muda para você

Se você já roda fluxos clínicos pela OpenAI API for Healthcare, o movimento é pequeno e vale fazer de propósito: as configurações de saúde 6.2 são as opções da geração atual, custam exatamente o que os modelos base custam nas duas bandas de contexto e herdam o arnês clínico e o índice de busca médica. A conversa com o time de contas serve para um ponto que o changelog não resolve: se uma configuração existente já resolve para os IDs 6.2 ou precisa ser reconfigurada.

Se você constrói funcionalidades clínicas com uma chave padrão da plataforma, não há nada para migrar. Os modelos base não mudaram em 24 de novembro e os IDs de saúde são uma superfície de produto separada. O que está ao seu alcance hoje é medir o modelo base nas suas próprias tarefas — e usar essa medição para decidir se a diferença de quatro pontos no índice de saúde sobrevive ao contato com os seus dados.

Se a dúvida é entre a configuração de saúde e o GPT-6.2 Astra simples com a sua própria recuperação de informação, a decisão pende sobre um único fato não publicado: o que existe dentro do índice médico.

- Exemplo: um fluxo de pré-triagem que envia uma história clínica por atendimento. Trocar o identificador do base para o da configuração de saúde, mantendo o mesmo prompt e as mesmas ferramentas, altera a origem das evidências quando a busca está ligada, e não altera o preço por token — então a comparação que precisa ser feita é de qualidade por atendimento, não de custo.
- Exemplo: um resumo de prontuário muito longo, que passa de 272 mil tokens de entrada. Aqui o valor por milhão dobra na entrada e sobe 1,5 vez na saída, e isso vale igualmente para o base e para a configuração de saúde: a paridade se mantém na banda longa, mas a sua conta não.

## O que fazer hoje

1. Abra a página de preços da OpenAI API e localize Specialized models → Healthcare model configurations. Resultado esperado: gpt-6.2-astra-healthcare e gpt-6.2-sol-healthcare aparecem listados, com colunas de entrada, saída e entrada em cache.
2. Compare linha por linha os valores da configuração com os do modelo base correspondente, nas duas bandas de contexto. Resultado esperado: as duas tabelas são idênticas, incluindo a banda acima de 272 mil tokens de entrada.
3. Refaça a projeção de custo do mês com os tokens reais que você consome e a média de tokens de entrada por requisição. Resultado esperado: você sabe se alguma requisição sua cruza a linha de 272 mil tokens e, portanto, se o dobro da banda longa vai aparecer na fatura.
4. Confirme na sua organização se existe BAA assinado com a OpenAI. Resultado esperado: uma resposta clara, porque sem BAA a configuração não pode ser usada para processar dados protegidos de saúde, mesmo sendo tecnicamente chamável por qualquer organização com acesso à API.
5. Rode um conjunto das suas próprias tarefas nos dois identificadores — base e configuração de saúde — com o mesmo prompt, as mesmas ferramentas e o mesmo esforço de raciocínio. Resultado esperado: uma diferença de qualidade e de custo por atendimento medida no seu fluxo, já que nenhum resultado publicado é da configuração.
6. Pergunte ao time de contas da OpenAI se a sua configuração atual resolve para os IDs 6.2 ou precisa ser reconfigurada, e sobre a composição, a cadência de atualização e a política de retratação do índice médico. Resultado esperado: uma resposta escrita, já que o changelog não trata de nenhum dos dois pontos.
7. Registre 31 de dezembro de 2026 no calendário do financeiro, com revisão marcada antes dessa data. Resultado esperado: a paridade de preço é promocional e vence; quem descobre isso na fatura perde o ciclo de orçamento.

Fonte: <https://developers.openai.com/api/docs/pricing>

## O que conferir

Há três tipos de afirmação misturadas neste assunto, e vale separá-las antes de citar qualquer uma. Fato confirmado é o que está no changelog e na página de preços: as datas, os identificadores, os valores e o piso do preço promocional. Número de fornecedor é o que a OpenAI reporta sobre a própria configuração, sem reprodução independente: 74,4%, US$ 1,37, 23 segundos. Hipótese é o que se infere do formato do produto e não está escrito em página nenhuma: que a configuração é o mesmo checkpoint com um invólucro em volta, e que a janela de contexto é comparável à do base.

- Preço promocional não é preço contratual: a nota oficial diz “at least through December 31, 2026”. Trate 1º de janeiro de 2027 como data de vencimento no orçamento.
- A configuração não é um modelo treinado para saúde. Ela é apresentada como configuração, precificada sobre a mesma base de tokens, e os modos de falha conhecidos do checkpoint continuam valendo.
- Nenhum resultado independente publicado é da configuração de saúde em si. Índice de saúde e tarefas clínicas mediram os modelos base, sem arnês e sem índice médico.
- Os IDs ainda não aparecem no catálogo público de modelos, e a página de documentação individual de cada um retorna 404: não há janela de contexto publicada, tabela de limite de taxa nem política de deprecação próprias da linha.
- A janela de contexto dos modelos base é documentada em 1 milhão de tokens, e a existência de uma banda acima de 272 mil tokens na tabela de saúde sugere janela comparável. É inferência de preço, não afirmação de produto.
- O índice de fontes médicas não tem conteúdo, cadência de atualização nem política de retratação publicados. É uma dependência de recuperação que você não consegue auditar hoje.
- Esforço de raciocínio muda o resultado: 57 e 53 no esforço máximo viram 42 e 41 no esforço baixo. Só compare números obtidos com esforço igual.
- O 74,4% do HealthBench Professional é anterior à entrada de 24 de novembro e se refere a “GPT-6.2 Astra com a configuração de saúde” — não está claro que tenha sido rodado sobre o SKU atual.
- Espelhos de terceiros do benchmark da Surge mostram valores diferentes para configurações antigas. Cite os números do operador ou cite nenhum.
- Em qualquer fluxo clínico real, revisão humana continua sendo a barreira: o arnês muda a origem das evidências e o formato da resposta, não a responsabilidade pelo resultado.
- O changelog não diz se uma configuração de saúde já ativa passa a resolver para os IDs 6.2. Isso é pergunta para o time de contas, não para a documentação.

Fonte: <https://developers.openai.com/api/docs/pricing>

## Glossário

- Configuração de modelo: no caso da OpenAI, um identificador próprio que chama um checkpoint existente com um arnês de prompt e ferramentas em volta, precificado a partir da mesma tabela do modelo base.
- Arnês clínico (clinical harness): camada de instruções e ferramentas desenhada para perguntas clínicas que envolve o modelo. É configuração, não pesos novos.
- Índice de fontes médicas: corpus fechado usado pela busca web dentro da configuração de saúde, em vez da web aberta.
- Responses API / v1/responses: o endpoint da OpenAI API onde os identificadores de saúde foram liberados.
- SKU / identificador: o nome exato que vai na requisição, como gpt-6.2-astra-healthcare.
- Banda de contexto: faixa de preço definida pelos tokens de entrada da requisição. Aqui a virada acontece acima de 272 mil tokens de entrada.
- Entrada em cache (cached input): preço cobrado pelos tokens de entrada que bateram no cache, muito abaixo do preço cheio de entrada.
- Escrita em cache (cache write): preço cobrado para gravar tokens no cache; listado nas tabelas comparadas, exceto na do gpt-6.1-sol-healthcare.
- PHI (Protected Health Information): dado protegido de saúde; no Brasil, a categoria equivalente é tratada pela LGPD como dado pessoal sensível.
- BAA (Business Associate Agreement): acordo assinado com a OpenAI exigido para processar PHI.
- HealthBench Professional: avaliação de qualidade em saúde usada pela OpenAI para reportar o resultado da configuração.
- Healthcare & Medical Index: índice agregado da Artificial Analysis que combina AA-Omniscience v1.1, AA-Briefcase v1.1, MLCR-AA, AutomationBench-AA e HLE-Diamond.
- DAYJOB: Healthcare: benchmark da Surge AI com 50 tarefas clínicas e administrativas corrigidas por especialistas, em formato de tarefa longa com ferramentas.
- Esforço de raciocínio (reasoning effort): quanta computação o modelo gasta antes de responder. Mudá-lo muda a pontuação.
- Checkpoint: a versão treinada do modelo que fica embaixo da configuração.

## Para onde ir depois

Três marcos dizem quando este assunto deixa de ser observação e passa a ser decisão de compra, e todos são verificáveis sem esperar por anúncio.

- Aparição dos IDs de saúde no catálogo público de modelos, acompanhada de janela de contexto e tabela de limite de taxa: sinal de que o formato da oferta parou de se mover.
- 31 de dezembro de 2026, data-limite do preço promocional declarado. Antes dela, reconfirme a tabela das duas bandas e o que consta no contrato.
- Primeira avaliação independente que cite um SKU com sufixo “-healthcare”, e não o modelo base. É esse o momento em que a configuração pode ser comparada a qualquer outra coisa com honestidade.
- Enquanto esses três não chegam, o trabalho que rende é interno: montar o seu conjunto de tarefas clínicas e rodar base e configuração sobre ele, com o mesmo prompt, as mesmas ferramentas e o mesmo esforço de raciocínio.
- Leve para a conversa com o time de contas três perguntas específicas: o conteúdo e a cadência do índice médico, a política de retratação e se a configuração atual já resolve para os IDs 6.2.

## Além do vídeo

- O post de saúde da OpenAI, de 16 de novembro, descreve a configuração como um conceito único de produto, não nomeia os identificadores individuais e é anterior à entrada de 6.2 no changelog.
- A listagem dos modelos base na mesma página de preços registra throughput de 89 tok/s para o GPT-6.2 Astra e 72 tok/s para o GPT-6.2 Sol — nenhum valor de velocidade existe para os SKUs de saúde.
- A tabela de preços comparada na página traz outros modelos do mercado na mesma época, entre eles o Claude Opus 5.5 a US$ 4,00 de entrada e US$ 20,00 de saída por milhão de tokens.
- O seletor de modelos do Playground, filtrado por “health”, exibe cinco resultados, incluindo o GPT-6 — observação feita por terceiros em captura de tela, não por página oficial.
- Não existe gpt-6.1-astra-healthcare: a linha de saúde carry só o Sol pela geração 6.1, o que obriga quem pulou essa geração a uma comparação de dois passos, não de um.
- A configuração é listada na seção de preços ao lado de outras especializadas, como o Astra for Law, o que reforça a leitura de invólucro sobre checkpoint em vez de modelo treinado à parte.
