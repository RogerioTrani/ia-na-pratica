# AWS Quick na HPE: o chat que responde o custo de nuvem na conversa

_2026-12-30 · reportagem_

Esta apostila ensina a arquitetura que a HPE descreveu para transformar custos de vários provedores de nuvem em perguntas respondidas por linguagem natural no AWS Quick. Você vai entender como os dados chegam ao Amazon Redshift, quando usar Amazon Athena, o papel das materialized views e como Topics, sinônimos e Spaces organizam a conversa. Também vai aprender o ciclo de verificação, as condições de etiquetagem e a expansão gradual que sustentam a confiança nas respostas. Ao final, saberá separar o que é método transferível do que é resultado interno declarado pela HPE, incluindo o uso de recomendações do Cost Optimization Hub sem confundir estimativa com economia realizada.

## Como usar esta lista

Os itens a seguir são as partes de uma arquitetura interna da HPE, descrita em um post convidado no blog de Machine Learning da AWS. Siddharth Thacker e Swatishree Sahu são os autores convidados, com contribuições de Renu Bhupati, Harika Palla e Jacob Guy, todos ligados ao Cloud Strategy and Planning, dentro do Hybrid Cloud CTO Office da HPE. Os números de escala e os resultados operacionais são declarações desse time sobre a plataforma que construiu e opera; não são resultados de uma demonstração executada por quem lê esta apostila.

O ponto em comum entre as partes é transformar custo em autosserviço por linguagem natural, sem abrir mão da precisão nem da separação de acesso entre unidades de negócio. A plataforma unifica a leitura analítica do custo, não as faturas nem as contas de pagamento dos provedores. Para quem está começando, a lição principal não é reproduzir a escala da HPE, mas aplicar a sequência: consolidar dados, organizar o significado dos campos, limitar o escopo, testar e só depois ampliar o público.

A arquitetura nasceu sobre uma base que já existia. Segundo o time, o Cloud Strategy and Planning constrói e opera a plataforma há seis anos, sob liderança do CTO da HPE. Esse período diz respeito à plataforma de dados e análise de custos, não à idade do chat conversacional nem à duração de uma validação específica de Topics.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Por onde começar

1. Escolha um único dataset de custo autorizado e preferencialmente estável; o resultado esperado é um recorte pequeno, com dono e conteúdo conhecidos, em vez de uma tentativa de cobrir toda a nuvem de uma vez.
2. Crie um único Quick Topic sobre esse dataset e configure os sinônimos nos campos correspondentes; o resultado esperado é que termos do negócio apontem para as colunas certas, sem depender apenas do nome técnico.
3. Escreva antes dos testes os critérios de precisão e de segurança, a tolerância, a cobertura e quem autoriza a liberação; o resultado esperado é ter um alvo definido antes de olhar os acertos.
4. Confira respostas contra valores conhecidos, revise permissões e teste dados faltantes e custos compartilhados; o resultado esperado é uma lista de divergências corrigida antes de chamar outra equipe.
5. Expanda para uma segunda unidade somente depois da aprovação, repetindo a verificação no novo escopo; o resultado esperado é não tratar a confiança obtida em uma área como garantia automática para outra.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## O problema que levou ao chat

Uma pergunta rotineira, como quanto a empresa gastou movendo dados entre duas regiões no mês anterior, pode ser simples de formular e demorada de responder. No processo descrito pela HPE, um executivo ou engenheiro abria um ticket e esperava o time de FinOps. Conforme a operação cresceu, o gasto passou a envolver provedores diferentes, cada um com cobrança, uso e schema, o formato e a organização das colunas, próprios. Os painéis existentes continuavam úteis, mas exigiam navegar por várias abas, interpretar combinações de filtros e saber qual painel continha a resposta.

A solução original atendia uma única conta pagadora, somente com dados da AWS. A HPE declara que hoje gerencia mais de 1,5 mil contas em vários CSPs, ou cloud service providers, os provedores de nuvem. Segundo os autores, a grande maioria dessas perguntas de rotina já recebe resposta diretamente no AWS Quick, na mesma conversa. Como as demais perguntas são tratadas não é detalhado. Também não permite calcular redução de tickets, economia de horas ou aumento de velocidade, porque essas medidas não são apresentadas.

A motivação para usar linguagem natural é reduzir o custo de navegação, não eliminar a necessidade de dados bem modelados. Quando a pergunta usa palavras como "rede", "serviço" ou "região", alguém precisou ligar previamente essas expressões ao campo correto, à unidade certa e à regra de agregação adequada. Essa tradução é a camada semântica, e ela é o elo entre a facilidade da conversa e a exatidão da resposta.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## A escala declarada da plataforma

![Distribuição dos datasets: cerca de 60% em SPICE e cerca de 40% em direct query.](figuras/04-a-escala-declarada-da-plataforma.png)

_Distribuição dos datasets: cerca de 60% em SPICE e cerca de 40% em direct query._

Os números de escala ajudam a entender por que a HPE precisou de camadas adicionais, mas não devem ser lidos como metas de implementação. A plataforma cuida de mais de 700 datasets do Quick. Dataset é o conjunto de dados que a ferramenta consulta; ele não equivale, por si só, a uma tabela única nem a uma fonte de cobrança.

Desses datasets, cerca de 60% usam SPICE, o motor de cálculo em memória do Quick, Super-fast, Parallel, In-memory Calculation Engine, e cerca de 40% usam direct query. Essa composição representa dois modos de acesso com compromissos diferentes de desempenho e atualização. SPICE importa dados para processamento em memória, e seu conteúdo depende das atualizações; direct query consulta a fonte em vez de importar o dataset para SPICE. A proporção de 60% para 40% não é uma comparação de latência, e o frescor da resposta também depende da entrega dos dados pelo provedor, do ETL e do refresh das materialized views.

- Mais de 700 datasets: Volume de conjuntos consultados pela camada analítica, não quantidade de provedores nem número de faturas.
- Cerca de 60% em SPICE e 40% em direct query: distribuição declarada entre os modos de acesso, sem que ela informe tempo de resposta ou idade máxima do dado.
- Mais de 80 registered data sources: Fontes de dados cadastradas que alimentam os datasets, incluindo conexões com Amazon Redshift, conexões com Amazon Athena e exports de cobrança de outros CSPs.
- Mais de 40 views dedicadas à cobertura da AWS: visões derivadas de consultas, somando os diferentes tipos; o total não informa quantas são materialized views no Redshift nem quantas estão no Athena.
- Mais de 10 Quick Topics: Objetos da camada semântica usados na interação em linguagem natural sobre os dados.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Amazon Redshift

![O CUR chega ao Amazon S3 e o ETL normaliza e carrega os dados no Amazon Redshift.](figuras/05-amazon-redshift.png)

_O CUR chega ao Amazon S3 e o ETL normaliza e carrega os dados no Amazon Redshift._

O Amazon Redshift é a base de consolidação descrita pela HPE. Cada provedor entrega suas exportações de custo e uso no próprio formato e no próprio armazenamento. No caso da AWS, o relatório é o Cost and Usage Report, o CUR, entregue no Amazon S3. Para os demais provedores, o relato trata de seus próprios exports de cobrança; isso não implica que todos usem o mesmo formato do CUR da AWS.

Cada CSP tem um pipeline de ETL, extrair, transformar e carregar, que cura e normaliza os dados de uso e os carrega no cluster Amazon Redshift. Quando um provedor não consegue ingerir diretamente no Redshift, o Amazon S3 funciona como armazenamento intermediário antes da carga. No fim, os dados tratados chegam a uma tabela de custos dedicada por provedor, com uma tabela para cada origem descrita pela HPE.

Como tecnologia, escolha essa etapa quando o problema principal for reunir fontes heterogêneas antes de analisá-las. Para começar, identifique onde cada exportação aterrissa, defina o pipeline responsável por normalizá-la e confira em qual tabela cada provedor aterrissa no Redshift. O resultado esperado é uma origem rastreável: quando um total parecer estranho, você sabe qual provedor e qual carga alimentaram aquela tabela.

- Tecnologia: Amazon Redshift como cluster analítico; Amazon S3 como destino do CUR da AWS e intermediário opcional para provedores sem ingestão direta.
- Como começar: Mapeie formato, armazenamento e agenda de entrega de cada provedor antes de configurar sua carga no Redshift.
- Separação de escopo: Os exports de cobrança externos podem passar por ETL, armazenamento intermediário e Redshift; eles não são necessariamente conexões nativas separadas registradas no Quick.

Fonte: <https://aws.amazon.com/redshift/>

## Amazon Athena e AWS Data Exports

O Athena complementa o Redshift quando o total agregado não basta. A HPE mantém views apoiadas no Athena que dão acesso direto às linhas brutas do AWS CUR, chegando a dados entregues pelo AWS Data Exports. Esses são serviços diferentes: AWS Data Exports permite definir uma exportação com a consulta dos dados e o destino da configuração; Athena é o mecanismo de consultas SQL para analisar os dados disponibilizados.

As views no Redshift respondem pela análise do dia a dia e pelas agregações; as views no Athena funcionam como uma saída para investigação profunda, com granularidade por recurso e por uso. Dizer que o Athena "mostra de onde veio" significa permitir descer ao item de custo correspondente, não substituir a normalização do Redshift. Esse acesso granular está descrito para as linhas do CUR da AWS e não deve ser estendido automaticamente a todo dado de qualquer provedor.

Escolha essa rota quando precisar explicar a composição de um valor, investigar um item de recurso ou conferir uso em detalhe. Para começar, identifique a exportação que alimenta a análise e confirme qual view consulta esses dados brutos. O resultado esperado é uma reconciliação entre o valor resumido e os itens que o compõem, em vez de duas contas sem ligação aparente.

- Tecnologia: Amazon Athena para consultas SQL e AWS Data Exports para definição da consulta e do destino da exportação.
- Como começar: Parta de uma pergunta cuja resposta agregada já seja conhecida e use o detalhe para explicar suas linhas de origem.
- Limite: Granularidade por recurso e por uso se refere ao caminho do CUR da AWS descrito pela HPE, não a uma promessa igual para todos os CSPs.

Fonte: <https://aws.amazon.com/athena/>

## Materialized views no Amazon Redshift

Uma materialized view guarda o resultado pré-calculado de uma consulta. Na HPE, essas views se tornaram a camada primária de analytics, no lugar de apontar o Quick diretamente para tabelas do Redshift que recebem várias cargas simultâneas. O volume citado pela equipe é de vários TB, terabytes, por dia, um dado de escala interna, não requisito mínimo para usar materialized views.

O desenho responde a dois problemas. Primeiro, os painéis ficavam indisponíveis enquanto pipelines de ETL atualizavam as tabelas subjacentes. Com a view, o Redshift continua servindo a versão anterior até que o refresh termine, reduzindo essas janelas de indisponibilidade. Segundo, cada provedor tinha dados em tabelas separadas, sem uma visão unificada para análise multicloud em um único painel.

A HPE organiza as views em duas famílias. As cost views agregam custos de diferentes fontes e as normalizam em um schema comum. As purchase option views consolidam Savings Plans, Reserved Instances e outros descontos por compromisso de uso ou gasto com prazo, committed use discounts, vindos dos CSPs. Essas modalidades não devem ser descritas simplesmente como pagamento antecipado: Savings Plans na AWS, por exemplo, inclui All Upfront, Partial Upfront e No Upfront, isto é, antecipação integral, parcial e nenhuma antecipação, e as regras dos demais provedores não são necessariamente equivalentes.

Amarrar cada materialized view a uma unidade de negócio foi uma decisão de arquitetura da HPE, não uma propriedade automática do Redshift. Os ganhos de isolamento de performance e controle de acesso dependem de permissões configuradas e testadas. Também é preciso tratar o refresh: a view pode estar desatualizada até ser atualizada, e atualização automática depende do ambiente e da configuração. Menos indisponibilidade, portanto, não significa disponibilidade contínua garantida nem dado sempre em tempo real.

- Tecnologia: Materialized views no Redshift para resultados pré-calculados, com cost views e purchase option views.
- Como começar: Defina o escopo da unidade, o schema comum e a periodicidade de refresh antes de conectar a view à análise.
- Conferência operacional: Verifique a data e o estado do refresh sempre que a pergunta exigir o valor mais recente.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Normalização multicloud antes dos sinônimos

A camada semântica começa antes da configuração de palavras equivalentes. A equipe da HPE mapeou aproximadamente 50 campos entre as fontes de cobrança, incluindo a variante da região da China, que usa schema separado. Esse "cerca de 50" é a contagem do desenho dela, não um limite técnico nem um catálogo nativo do Quick.

Normalizar é fazer conceitos equivalentes chegarem à análise com o mesmo significado. Antes de escrever sinônimos, é preciso alinhar período, unidade de cobrança, moeda, alocação e regra de custo. No dataset associado ao Topic, isso pode envolver colunas, filtros, campos calculados e agregações. Em alguns casos, um campo normalizado deriva da combinação de duas ou mais colunas de origem; custos de rede são especialmente sujeitos a isso porque a transferência de dados recebe categorias diferentes em cada fatura.

A diferença entre dimensão e valor evita um erro frequente. A coluna de tipo de uso identifica a categoria do consumo; ela não é, sozinha, o valor monetário da transferência. Por isso, pedir "custo de rede" pode exigir campos calculados e filtros além de um sinônimo.

- Line_item_unblended_cost → Cost, billing cost, usage cost: custo da linha à tarifa não combinada; para outros provedores, o campo de origem varia.
- Product_region → Region, location: região do serviço; também varia conforme a origem.
- Product_product_name → Service, service name: nome do produto ou serviço.
- Line_item_usage_type → Networking, data transfer: categoria ou tipo de uso, e não um valor monetário independente.
- Em campos de rede derivados, documente quais colunas e filtros produzem o valor para que o resultado possa ser conferido sem depender apenas do nome do sinônimo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## O nome line_item_unblended_cost e suas armadilhas

- Line_item_unblended_cost significa custo da linha à tarifa não combinada, com UnblendedCost definido como UnblendedRate × UsageAmount na documentação do CUR; não o traduza mentalmente como "preço bruto sem nenhum desconto".
- Em uma linha de uso coberta por Reserved Instance, a taxa unblended pode ser zero; por isso um resultado diferente do esperado exige verificar o tipo de linha e o desconto aplicável.
- As leituras líquida, amortizada, blended e unblended são métricas distintas; escolher sinônimos como "custo" para mais de um conceito sem revisar o campo aumenta o risco de respostas plausíveis, porém calculadas com a métrica errada.
- O mapeamento de região, serviço e tipo de uso deve ser conferido por provedor, pois os nomes de coluna mudam e o mesmo sinônimo pode atrair campos diferentes se o dataset estiver mal preparado.

Fonte: <https://github.com/awsdocs/aws-cur-user-guide/blob/521f61519c8cb5c664519783f427d9db726faff5/doc_source/Lineitem-columns.md>

## Quick Topics

Quick Topics são a camada semântica que liga perguntas em linguagem comum à estrutura dos datasets. Um Topic pode associar mais de um dataset: no desenho da HPE, cada unidade de negócio tem o seu Topic, que reúne os datasets de custo dos provedores daquela unidade. Dentro dela, cada CSP fica em um dataset separado, com sua própria configuração semântica.

Os sinônimos são configurados no nível dos campos dos datasets associados. Na HPE, o campo interno norm_svc_name recebe expressões como "service" e "service type"; norm_ntwk_cost recebe "networking cost" e "data transfer cost". Assim, uma pessoa pode perguntar sobre o custo entre regiões sem conhecer o nome interno da coluna, mesmo que a estrutura física varie por baixo.

Sinônimo resolve aproximação de nome, não toda a pergunta. A consulta correta também depende de mapeamento de campos, filtros, campos calculados, agregações e da métrica escolhida. O exemplo original da HPE é uma pergunta em inglês sobre networking cost entre region X e region Y; traduzi-la para português ajuda a compreender o mecanismo, mas não constitui um teste de desempenho do produto em português.

- Tecnologia: Quick Topics associados a datasets, com sinônimos, colunas, filtros, cálculos e agregações.
- Como começar: Para cada campo essencial, registre o nome técnico, o nome de negócio, os sinônimos e a agregação esperada; depois teste frases diferentes que significam a mesma pergunta.
- Padrão de escopo: Mantenha um Topic por unidade associado aos datasets de custo autorizados daquela unidade, repetindo o controle semântico para cada provedor.

Fonte: <https://docs.aws.amazon.com/quick/latest/userguide/topics.html>

## AWS Quick Spaces

![O Space reúne o Topic da unidade, apoiado no dataset de materialized view.](figuras/11-aws-quick-spaces.png)

_O Space reúne o Topic da unidade, apoiado no dataset de materialized view._

A conversa acontece dentro de um AWS Quick Space, uma coleção de dados e recursos do Quick organizada para uma equipe ou domínio. Na arquitetura da HPE, cada Topic fica em um Space dedicado, apoiado no dataset de materialized view daquela unidade. Como o Space reúne somente o Topic da unidade nessa configuração, as perguntas ficam fundamentadas no conhecimento apresentado ali.

O Space organiza o escopo do chat, mas não substitui autorização. A fronteira de segurança continua no acesso aos dados: aplique permissões na fonte e no dataset, incluindo regras de linha e de coluna quando necessário, revise as permissões dos Topics e dos Spaces e teste com perfis segregados. A documentação do Quick reforça que recursos adicionados a um Space respeitam as permissões de acesso do usuário: quem não pode acessar um recurso fora dele também não consegue acessá-lo dentro. Há uma diferença importante para arquivos: arquivos enviados a um Space ficam disponíveis a todos que têm acesso àquele Space.

A recomendação dos autores da HPE é configurar o Space usando somente o Topic como fonte de conhecimento. Incluir dashboards e análises junto com Topics pode reduzir a precisão das respostas. Trate isso como recomendação de configuração para esse objetivo, e não como garantia de que qualquer mistura produzirá sempre um erro.

Para criar o Space pela interface, o caminho documentado começa no menu Spaces da página inicial do Quick, seguido de Create space. Em Add knowledge, selecione Topics e escolha o Topic da unidade; depois de concluir, você pode iniciar a interação pelo ícone de sparkle no canto superior esquerdo. O resultado esperado é abrir a conversa com o Topic correto visível na lista de conhecimento do Space.

- Tecnologia: AWS Quick Spaces para agrupar o contexto conversacional; permissões, regras de linha e regras de coluna nos datasets e recursos para controle de acesso.
- Como começar: Crie o Space em Spaces > Create space, adicione conhecimento por Add knowledge, escolha Topics e confira a lista exibida em Space knowledge antes de testar.
- Teste de isolamento: Entre com contas de unidades diferentes e tente perguntas que cruzam o escopo, confirmando que as permissões bloqueiam o acesso nos dados e não apenas escondem opções na interface.

Fonte: <https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html>

## Verificação e refinamento iterativo

1. Reúna perguntas conhecidas cujas respostas já foram verificadas nos painéis; o resultado esperado é um conjunto de referência com valor esperado, período, unidade de custo e fonte registrados.
2. Envie cada pergunta ao Quick por meio do Topic; o resultado esperado é observar a resposta efetivamente produzida pela camada semântica, sem corrigir a pergunta no meio do caminho para escondê-la.
3. Compare cada resposta com o valor conhecido, mantendo a mesma métrica, moeda, período e recorte; o resultado esperado é distinguir divergência de cálculo de simples diferença de período, refresh ou filtro.
4. Ajuste o mapeamento entre Topic e dataset ou os sinônimos nos pontos de discordância, e não apenas altere o texto da pergunta; o resultado esperado é corrigir a causa da interpretação errada.
5. Repita o ciclo até a precisão superar consistentemente os alvos definidos antes dos testes; como o percentual alcançado pela HPE não é informado, use o seu próprio limiar acordado e seu responsável pela aprovação.
6. Depois de ajustar, teste também perguntas novas e variações de fraseado, pedidos fora do escopo, dados faltantes e custos divididos entre áreas; o resultado esperado é verificar generalização e controle, e não apenas memorização do conjunto de referência.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Etiquetagem padronizada de recursos

A HPE padronizou as tags, ou etiquetas, dos recursos em todos os provedores antes de expor os dados ao chat. Tags são rótulos que associam recursos a dimensões como equipe, ambiente ou aplicação. Sem aplicação uniforme na origem, o modelo não tem base para responder perguntas como custo por equipe ou custo por ambiente.

O risco é a resposta incompleta parecer completa. Se parte dos recursos não tem a etiqueta, a consulta pode devolver um subtotal sem deixar evidente quantas linhas ficaram de fora. Por isso, um valor numericamente bem calculado ainda pode induzir à decisão errada. Antes de liberar análises por uma dimensão etiquetada, confira a cobertura da tag na origem e verifique o que acontece com recursos não etiquetados.

- Tecnologia: Padrões de resource tagging aplicados nos provedores e propagados pelas exportações e pipelines de custo.
- Como começar: Escolha as dimensões necessárias, equipe, ambiente ou aplicação —, defina valores permitidos e audite a presença e a consistência delas nos dados de origem.
- Critério de liberação: Não use uma dimensão etiquetada em decisões de orçamento enquanto não souber como recursos sem tag aparecem na resposta.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Implantação gradual por unidade de negócio

1. Comece pelo dataset mais estável e extenso disponível, definindo "estável" pelo comportamento conhecido de entrega, esquema e atualização; o resultado esperado é reduzir incertezas de origem durante os primeiros testes.
2. Verifique a precisão e refine Topics e sinônimos até os responsáveis considerarem o resultado confiável dentro do escopo testado; o resultado esperado é um padrão documentado de mapeamento e validação.
3. Só então expanda para outra unidade de negócio, associando os datasets e permissões próprios daquela unidade; o resultado esperado é reutilizar o método sem copiar cegamente suposições sobre campos e tags.
4. Repita a conferência em cada unidade nova, pois a confiança precisa ser construída no escopo dela e não herdada do time anterior; o resultado esperado é detectar diferenças locais antes que engenheiros dependam das respostas.
5. Use como referência a expansão descrita pela HPE, que foi de um dataset para centenas de engenheiros em várias unidades, sem converter esse relato em promessa de quantidade de usuários ou velocidade de adoção para outra empresa.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Exemplos de perguntas e perfis de uso

O post mostra quatro tipos de interação que ajudam a enxergar o que muda em relação a um painel fixo. "Show the networking costs across cloud providers for Mar 2026" devolve uma tabela filtrada e ordenada entre provedores, acompanhada de insights. "How much did we spend on AWS compute in March 2026?" devolve o valor em dólar do período e uma quebra por tipo de serviço. "What was the compute cost on March 15th specifically?" restringe a análise a um único dia. "Show cost trend between Oregon and N. Virginia regions for the past 6 months" gera uma visualização nova sobre a tendência, em vez de apenas abrir um gráfico pronto do painel, e acrescenta insights.

Os valores exibidos nas capturas do post são dados de exemplo representativos, usados para ilustração, e não custos reais da HPE. Eles demonstram formatos de resposta, tabela, total em dólar com decomposição, filtro diário e visualização de tendência —, não níveis de gasto que outra empresa deva esperar.

Os perfis de uso também mudam a pergunta. O analista financeiro alimenta previsões perguntando o custo dos últimos 5 dias de um cluster contra a média de longo prazo; a comparação ajuda a ver desvio recente, mas não determina sozinha por que o gasto mudou. O gerente de engenharia faz contas rápidas sobre rede entre duas regiões sem abrir ticket. O engenheiro compara infraestrutura de Kubernetes entre dois clusters, como cluster X e cluster Y. Em um caso à parte, equipes de produto com planos de expansão regional partem de uma lista de recursos para estimar quanto custaria em todos os provedores em uma nova geografia.

- Exemplo: Para investigar uma alta recente, comece com o valor do período e a quebra por serviço; depois desça às linhas por recurso quando o total agregado não explicar a mudança.
- Exemplo: Ao comparar dois clusters, mantenha o mesmo período, moeda e critério de alocação, pois comparar dias ou schemas diferentes produziria uma diferença que não representa a infraestrutura.

```
Show the networking costs across cloud providers for Mar 2026
How much did we spend on AWS compute in March 2026?
What was the compute cost on March 15th specifically?
Show cost trend between Oregon and N. Virginia regions for the past 6 months
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## AWS Cost Optimization Hub

Enxergar custo não reduz custo automaticamente. Para aproximar análise e otimização, a HPE usou replicação cross-account do AWS Cost Optimization Hub, que está disponível no nível da conta de gerenciamento, para trazer recomendações de rightsizing e de compra para tabelas do Redshift. Em seguida, essas recomendações aparecem nos painéis do Quick. Assim, o engenheiro pode perguntar quais são seus clusters mais caros, abrir o painel de otimização e verificar se existe uma recomendação de ajuste.

A integração não é um efeito automático de ligar o Quick ao Redshift. Ela exige habilitação, configuração e permissões entre contas, além da arquitetura de replicação e carga descrita pela equipe. O hub entrega recomendações com conta, região, recurso, tipo de ação e economia mensal estimada; ele não executa o ajuste por conta própria.

Rightsizing é sugestão de adequação de recursos, e não existe tamanho universalmente certo. A recomendação inclui valores estimados de economia mensal e custo mensal, percentual estimado de economia, data do último refresh e período analisado. Na API, esses conceitos aparecem em campos separados como estimatedMonthlySavings, estimatedMonthlyCost, estimatedSavingsPercentage, lastRefreshTimestamp e recommendationLookbackPeriodInDays. São estimativas ligadas a uma janela de análise, não ganhos financeiros já realizados.

Antes de aprovar, meça o desempenho atual, teste no seu ambiente e só então aplique. A aplicação pode exigir reinício do recurso, checagem de capacidade e autorização. Depois, observe um período comparável de gasto e separe mudanças de uso e de preço do efeito da recomendação. Uma redução de custo junto com queda de demanda, por exemplo, não prova que o tamanho novo do recurso foi responsável por toda a diferença.

- Tecnologia: AWS Cost Optimization Hub, replicação cross-account configurada, tabelas do Amazon Redshift e painéis do AWS Quick.
- Como começar: Confirme conta de gerenciamento, escopo, habilitação e permissões antes de replicar recomendações; depois relacione cada recomendação ao recurso e ao período analisado.
- Regra de decisão: Só trate economia estimada como economia realizada depois de teste, aprovação, aplicação e medição comparável.

Fonte: <https://aws.amazon.com/cost-optimization-hub/>

## Custos de tokens de LLM

A HPE também já construiu painéis de uso de tokens de modelos de linguagem, os LLMs. Token é uma unidade em que o texto e outras entradas de um modelo são processados e, em muitos modelos de cobrança, medidos. Esses painéis ajudam a enxergar unit economics: a relação entre custo e unidade de valor entregue pelo produto, em vez de olhar apenas a conta total de IA.

O que a equipe apresenta como exploração, e não como etapa já consolidada da plataforma, é colocar o Quick por cima desses painéis para simplificar consultas e acompanhar mudanças no custo de token. A intenção é reduzir a necessidade de procurar painel para acompanhar a evolução desse custo. A HPE também declara pretender adotar recursos nativos do Quick conforme forem ampliados, continuando sobre a fundação que já opera.

- Tecnologia já existente no relato: LLM token-usage dashboards para análise de unit economics.
- Em exploração: Adicionar o Quick sobre esses painéis para consulta em linguagem natural e acompanhamento das variações de custo.
- Cuidado de interpretação: Custo total de token pode subir porque o produto atendeu mais uso, não necessariamente porque ficou menos eficiente; relacione a variação à unidade de valor do produto.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Cuidados

- Atribua corretamente os resultados: A arquitetura e os números de escala são relato interno dos autores da HPE, e o uso é interno à empresa; o método é copiável, mas nenhum acerto, latência ou volume de economia da HPE é garantido para outra organização.
- Não confunda Topic ou Space com segurança completa: o isolamento efetivo exige permissões na fonte e no dataset, regras de linha e coluna quando aplicáveis, revisão das permissões de Topics e Spaces e testes com acessos segregados.
- Lembre-se de que arquivos enviados a um Space ficam disponíveis a todos com acesso a ele; não os use como substituto de um dataset protegido por regras granulares quando a informação tiver restrições diferentes por pessoa.
- Confira a data do refresh das materialized views e a agenda de entrega dos exports; direct query consulta a fonte, mas não elimina atraso de exportação, ETL ou preparação dos dados.
- Não presuma equivalência de compromissos entre provedores: Savings Plans possuem modalidades de antecipação distintas e os descontos por compromisso de outros CSPs podem seguir regras próprias.
- Antes de instalar ou habilitar qualquer componente, verifique requisitos de conta, região, permissões cross-account e configuração de destino; a documentação pública confirma conceitos e recursos do produto, mas não valida os resultados privados da HPE.

Fonte: <https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/>

## Glossário

- AWS Quick: Suíte com recursos de IA para análise e interação com dados usada na plataforma; a documentação também o apresenta como ambiente de trabalho com IA.
- CSP: Sigla de cloud service provider, um provedor de nuvem; cada um possui sua própria cobrança, uso e organização de campos.
- CUR: Cost and Usage Report da AWS, relatório detalhado de custo e uso entregue ao armazenamento configurado, como o Amazon S3.
- Schema: Estrutura e organização dos dados, incluindo nomes e tipos de colunas; schemas diferentes exigem mapeamento antes da análise unificada.
- ETL: Processo de extrair, transformar e carregar dados de uma origem para uma estrutura analítica.
- Dataset: Conjunto de dados que o Quick consulta em uma análise; pode reunir configurações de colunas, filtros, cálculos e agregações.
- DataSource: Recurso que representa uma fonte de dados cadastrada no Quick, conceito diferente de DataSet, que é o conjunto preparado para análise.
- SPICE: Motor de cálculo em memória do Quick, que importa dados para consulta rápida, sujeitos às atualizações desses dados.
- Direct query: Modo que consulta a fonte de dados no momento do pedido, em vez de importar o dataset para SPICE.
- View: Visão derivada de uma consulta, usada para apresentar ou calcular dados de uma determinada maneira.
- Materialized view: Visão que armazena resultados pré-calculados e pode ficar desatualizada até o refresh.
- Cost view: Materialized view que agrega custos de fontes e os normaliza em um schema comum.
- Purchase option view: Materialized view que consolida modalidades de compra e descontos por compromisso, como Savings Plans e Reserved Instances.
- Refresh: Atualização do conteúdo pré-calculado de uma materialized view; enquanto isso, a versão anterior pode continuar sendo servida.
- Quick Topic: Configuração da camada semântica que associa linguagem do negócio a datasets e seus campos.
- Sinônimo: Palavra ou expressão alternativa associada a um campo para ajudar o sistema a interpretar perguntas.
- Camada semântica: Conjunto de definições, mapeamentos e regras que traduz conceitos de negócio para a estrutura dos dados.
- AWS Quick Space: Espaço que reúne dados e recursos de um domínio ou equipe para fundamentar conversas e organizar conteúdo.
- RLS: Row-level security, ou segurança em nível de linha, usada para restringir quais registros um usuário pode consultar.
- Tag: Etiqueta aplicada a um recurso para classificá-lo por dimensões como equipe, ambiente ou aplicação.
- FinOps: Prática e função de acompanhar, organizar e otimizar o gasto financeiro de nuvem.
- Rightsizing: Recomendação de ajuste do tamanho ou tipo de um recurso para adequar capacidade e custo.
- Commitment discount: Desconto obtido por compromisso de uso ou gasto por um período, com regras próprias de cada modalidade e provedor.
- UnblendedCost: Métrica do CUR calculada pela taxa à tarifa não combinada multiplicada pela quantidade de uso, distinta de métricas líquidas, amortizadas ou blended.
- Unit economics: Análise do custo ou resultado por unidade entregue do produto, em vez de apenas o total da operação.
- LLM: Sigla de large language model, um modelo de linguagem capaz de processar e gerar texto.
- Token: Unidade de processamento de entrada e saída em modelos de linguagem, usada também na medição de uso e custo.

## Para onde ir depois

O próximo passo prático é escolher um caso de custo que já possa ser conferido em um painel conhecido e montar sobre ele um único Topic. Trabalhe primeiro com uma unidade autorizada, registre o dicionário de campos e sinônimos, escreva os testes antes da liberação e só expanda depois de corrigir divergências e validar permissões. Em paralelo, trate etiquetas, datas de refresh e regras de custo compartilhado como parte do produto analítico, não como tarefas posteriores.

Para aprofundar sem mudar de arquitetura, consulte a documentação de Topics e Spaces do AWS Quick, as páginas de Amazon Redshift e Amazon Athena e a documentação do AWS Cost Optimization Hub. Use o post da HPE para estudar as decisões e os limites do caso interno, e use a documentação de cada serviço para conferir configuração, permissões e comportamento técnico antes de aplicar no seu ambiente.

Fonte: <https://aws.amazon.com/quick/>
