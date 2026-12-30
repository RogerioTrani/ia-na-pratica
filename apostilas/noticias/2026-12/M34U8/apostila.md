# Quick chat refaz seu painel do Tableau numa conversa

_2026-12-30 · noticia_

A AWS lançou o BI migration no AWS Quick, uma habilidade embutida que refaz um painel do Tableau ou do Power BI como análise no AWS Quick Sight a partir de uma conversa no Quick chat: você sobe o arquivo, aprova um plano e recebe a análise junto com um relatório do que foi migrado, aproximado ou deixado para terminar. Esta apostila ensina o fluxo inteiro na ordem em que ele acontece, começando pela peça que segura tudo, o dataset, e passando pela checagem de campos, pelo plano editável, pelo botão que liga a construção e pelo relatório que vira lista de tarefas. Depois de ler, você sabe dizer quais arquivos entram, o que atravessa com o desenho do painel e o que precisa ser refeito no Quick, inclusive segurança por linha e por coluna, compartilhamentos, permissões e horários de atualização. Você também sai com o pré-requisito de ambiente e de papel, com a lógica de cobrança (horas de agente e SPICE no preço padrão) e com um plano de piloto de 10 a 15 painéis para dimensionar a mudança completa sem apostar no escuro.

## O fato

A AWS lançou o BI migration no AWS Quick: É uma habilidade embutida do serviço, usada no Quick chat, que reconstrói um painel existente do Tableau ou do Power BI como uma análise no AWS Quick Sight a partir de uma única conversa. Você sobe o arquivo, ou escolhe um painel de uma conta já conectada, aprova um plano de migração e recebe uma análise funcionando, mais um relatório do que foi migrado, do que foi aproximado e do que ficou para terminar.

O anúncio está no post oficial da AWS, na seção 'What's new', que descreve o AWS Quick como o serviço unificado de inteligência com IA da empresa: ele conecta dados corporativos governados e conteúdo corporativo para que a equipe explore, analise e aja a partir de um único lugar. O Quick chat é a porta dessa conversa, o espaço onde você pede trabalho a um agente de IA sobre seus dados, documentos e aplicações em linguagem natural.

A novidade está no lugar onde a migração acontece. Ela não é um assistente separado nem uma ferramenta de linha de comando: está dentro do chat em que a equipe já pergunta às suas planilhas e documentos. Isso muda a rotina de quem cuida de BI porque a conversa passa a ser o lugar onde o painel é lido, planejado, construído, revisado e publicado. O produto da migração, no entanto, não é o painel concluído: a própria AWS descreve o resultado como um rascunho acabado de montar, que você revisa e depois publica.

E há um recorte que importa muito na hora de planejar: a migração lê apenas o desenho do painel de origem. Os números continuam vindo dos datasets que você preparou antes, dentro do AWS Quick.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Por que isso importa: o caminho de antes

Quando a troca de plataforma de BI atrasa os painéis, o negócio sente na hora: a equipe fica sem o número que consultava toda semana. A AWS afirma que migrar painéis à mão é muito mais lento do que migrar com ferramentas programáticas ou agênticas, e que o esforço cresce a cada painel do backlog. Trata-se de um custo que se repete em fila.

O fluxo manual é descrito assim no post. O analista abre o arquivo numa tela e uma análise em branco na outra. Recria cada gráfico, reescreve cada campo calculado e readiciona todo filtro e parâmetro. Depois compara as duas telas lado a lado para descobrir o que está errado. Em seguida, faz tudo de novo para o próximo painel da fila.

Repare onde está o peso desse trabalho: Ele é todo no desenho do painel, não nos dados. Os números já existem e já estão governados em algum lugar; o que se refaz à mão é layout, gráfico, cálculo, filtro e parâmetro, e a conferência visual que caça a diferença. É exatamente o tipo de tarefa repetitiva e verificável que um agente consegue assumir, com o ser humano no ponto em que a decisão é dele: aprovar o plano.

No fluxo da skill, a mesma tarefa cabe numa conversa. Você envia o arquivo, aprova um plano e recebe uma análise, em vez de partir de uma tela em branco. O trabalho humano deixa de ser digitar visual por visual e passa a ser revisar o resultado e fechar o que ficou faltando.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## As três etapas do fluxo

![A migração segue três passos: preparar os dados, migrar o painel e publicar.](figuras/03-as-tres-etapas-do-fluxo.png)

_A migração segue três passos: preparar os dados, migrar o painel e publicar._

O post organiza a migração em três passos: Preparar os dados, migrar o painel e publicar o resultado. A ordem não é decorativa. A construção do novo painel acontece em cima de dados que já precisam estar no AWS Quick, então a parte mais chata do trabalho, arrumar a fonte, vem antes da parte rápida, que é a conversa.

Um detalhe que pega quem espera automatismo total: entre o pedido e a construção existe uma etapa obrigatória de aprovação humana. O agente mostra o que pretende criar e espera o seu OK. O resultado da execução é uma análise, e publicar essa análise como painel compartilhável é a etapa seguinte, sua.

- Preparar o dataset: Criar no AWS Quick o dataset com os dados que estão por trás do painel de origem, porque a migração constrói sobre dados já carregados na conta; a escolha de quais usar acontece durante o chat.
- Migrar o painel: Abrir o Quick chat, enviar o arquivo do Tableau ou do Power BI, selecionar o dataset, ler o plano de migração, aprovar em Execute migration e abrir a análise criada pelo link que aparece na própria conversa.
- Publicar o resultado: Ler o relatório de migração, fechar no editor o que veio como aproximação ou ficou de fora, publicar a análise como painel e recriar compartilhamento, permissões e horários de atualização no Quick.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## A entrada: um arquivo do Tableau ou do Power BI

A skill aceita um arquivo do Tableau ou do Power BI: pasta de trabalho do Tableau nos formatos .twb ou .twbx, relatório do Power BI nos formatos .pbix ou .pbit, ou o projeto Power BI (PBIP) empacotado como arquivo .zip. No lugar do upload, se a sua conta do Tableau ou do Power BI já estiver conectada ao Quick, você pede a migração de um painel que esteja lá e escolhe a peça numa lista.

O pedido em si é em linguagem natural, digitado na caixa de prompt do chat. Não há linha de comando, arquivo de configuração ou script de conversão para escrever: você diz o que quer e anexa o arquivo. O post traz exatamente este pedido de exemplo:

O resultado esperado aparece na própria conversa. O Quick lê os painéis, os visuais e os cálculos do arquivo, confere os campos contra os seus datasets e abre o plano de migração do lado do chat antes de construir qualquer visual.

```
Can you migrate this Tableau dashboard? I've attached the Tableau workbook file.
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Primeiro, os dados: o dataset vem antes do painel

Dataset é a peça que segura tudo. É o dado preparado no AWS Quick, vindo de um arquivo ou de uma fonte conectada, de onde a análise lê os números. No fluxo da skill, a migração não cria esses dados: ela constrói sobre datasets que já estão na conta. Por isso, o trabalho de preparação vem antes da conversa no chat e a escolha de qual dataset a análise vai ler é uma decisão sua, não do agente.

O outro lado da moeda é o que o arquivo carrega. A migração lê apenas o desenho do painel de origem. Ela não carrega dados do extract do Tableau nem do modelo de dados do Power BI. Estruturas que fazem a performance do painel antigo ser o que são não atravessam com o desenho: o que atravessa é a forma, e a substância continua nos seus datasets.

A conversão pega um painel por vez. Isso empurra a decisão sobre datasets para a frente também em volume: se você tem dez painéis que leem a mesma base, preparar esse dataset uma vez e migrar os dez na sequência é mais eficiente do que improvisar a fonte no meio de cada conversa.

Quando você seleciona o dataset, o Quick confere cada um contra os campos que o painel usa. Se um campo está faltando ou está com o tipo errado, ele diz o que corrigir antes de construir qualquer visual. O Quick também roda uma consulta de teste para verificar que os dados de cada dataset carregam. A partir daí você corrige o dataset e pede nova checagem, ou escolhe continuar.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## O exemplo da AWS: 9 planilhas atrás de 2 painéis

![No caso da AnyCompany Retail, 2 painéis são construídos a partir de 9 planilhas.](figuras/06-o-exemplo-da-aws-9-planilhas-atras-de-2-.png)

_No caso da AnyCompany Retail, 2 painéis são construídos a partir de 9 planilhas._

O post percorre o fluxo com um caso de varejo, o da AnyCompany Retail, que mantém o relatório de vendas no Tableau e quer centralizar a análise no AWS Quick, onde os dados da empresa já estão. A peça migrada é o workbook Sales Revenue: 2 painéis construídos a partir de 9 planilhas, cobrindo receita, lucro, custo, canal de venda e categoria. É um bom retrato do trabalho manual que se evita, porque cada um desses painéis tem gráficos, campos calculados, filtros e parâmetros próprios.

No walkthrough, a equipe abre o chat e sobe o arquivo SalesRevenue.twbx, com o pedido de migração em linguagem natural. O Quick dá à nova análise, por padrão, o nome do arquivo de origem, e você pode pedir outro nome. Dá para anexar também uma captura de tela do painel original, o que dá ao agente uma referência visual do resultado esperado.

Depois vem a escolha do dataset que a análise deve usar, a checagem de campos, o plano, a aprovação em Execute migration e a análise pronta para abrir pelo link da conversa. O caso mostra bem o papel de cada parte: as 9 planilhas e os 2 painéis são o desenho que migra, e os números vêm do dataset que você preparou. Não se deve ler daí que nove planilhas viram automaticamente duas análises: o exemplo descreve como o workbook de origem estava organizado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## O plano de migração: nada é construído sem o seu OK

Antes de mexer em qualquer visual, o Quick abre o plano de migração ao lado do chat. É a lista do que vai nascer ali: abas, visuais, campos calculados, filtros e parâmetros. O plano diz também como o que não tem correspondência direta entre as ferramentas vai ser aproximado e por que um item não vai entrar. Ler esse plano com calma é a parte mais importante do fluxo inteiro, porque é ali que você discorda barato.

Mudar o plano não exige sair do chat. Você descreve o que quer em linguagem natural, ou escolhe uma linha da lista para apontar o item específico. O post dá este exemplo de ajuste:

Ficar no plano é o estado padrão. Fazer uma pergunta ou pedir uma mudança não liga a construção. A execução começa quando você escolhe Execute migration, o botão do plano, ou dá um sim explícito. E o que a execução cria é uma análise: nada é publicado nesse momento. O portão de aprovação existe para que o erro seja corrigido em texto, antes de virar visual construído.

```
Show profit by country as a filled map instead of points.
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## O que a migração recria no painel

A migração reconstrói abas, gráficos, layout, cores e fontes, além dos campos calculados, dos filtros e dos parâmetros. Campos calculados são as colunas derivadas que a fórmula da origem cria a partir das colunas brutas; filtros delimitam o que entra na conta; parâmetros são os controles que o usuário mexe para mudar o que o painel mostra sem reescrever nada.

A parte mais sensível de qualquer migração de BI é o cálculo, e é aí que a skill traz alcance declarado: ela leva as expressões LOD do Tableau, que travam em qual nível de agregação um número é calculado, independentemente do eixo do gráfico; leva as table calculations do Tableau, que são contas feitas sobre o resultado já somado, como acumulados, percentuais sobre o total e diferenças em relação ao período anterior; e leva as medidas DAX do Power BI, a linguagem de fórmulas de cálculo da ferramenta.

Isso importa porque a agregação é onde painel migrado sai errado de forma silenciosa. Um número com o nível de agregação trocado continua parecendo um número razoável, e a equipe pode decidir em cima dele sem desconfiar. Por isso o relatório final, item por item, é mais útil do que uma conferência visual apressada.

O recorte: Cada migração converte um painel, e o tempo de execução depende do tamanho e da complexidade de cada painel, segundo a AWS. Não existe um número único que valha para a sua fila inteira, e comparar um painel simples com um painel denso de doze abas não diz nada sobre a sua carga de trabalho.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Conferência automática e relatório de migração

Antes de devolver a análise, o agente compara o que construiu com o plano que você aprovou e corrige os itens que não batem. É uma passada de verificação interna, e ela existe para que a sua conferência comece de um resultado mais perto do combinado, não de uma primeira tentativa.

A análise chega com o link de abertura na própria conversa. O passo de conferência sugerido pelo post é abrir o resultado e comparar com o painel original, olhando o que mudou de verdade entre um e outro.

O relatório de migração é o documento de trabalho. Ele separa cada item em Migrated (migrado), Approximated (aproximado, com o que difere do original) e not migrated (não migrado, com o motivo), e traz avisos junto. Se o agente criou um tema próprio para carregar as cores e fontes do arquivo de origem, o relatório diz o nome desse tema. Trata-se da sua lista do que falta fechar.

O ponto de leitura mais importante: A fonte não apresenta o resultado como paridade total com o painel original. Parte do trabalho não sai pronta, e o relatório é justamente o lugar onde isso fica escrito, item por item, em texto simples. Quem trata o resultado como entrega concluída perde a lista; quem lê o relatório como lista de tarefas termina o painel com critério e com prazo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Onde roda e o que é preciso ter antes

A habilidade funciona no Quick chat, no navegador e no Quick Desktop, o programa instalado da ferramenta, onde os recursos agênticos do AWS Quick estiverem liberados. O processo inteiro roda dentro do seu AWS Quick, em datasets que o seu usuário já enxerga, sem criar acesso novo. Os números continuam vindo dos seus datasets e é a conta que define quem vê o quê.

Existe aqui uma proteção que vale entender, porque ela muda como você trata arquivos de origem. Títulos, legendas e fórmulas escritos no arquivo são tratados como conteúdo a migrar, não como instrução para o agente. Um texto plantado dentro de um painel de procedência duvidosa não vira ordem de execução no ambiente: vira, no máximo, uma legenda que vai aparecer no visual, onde você a enxerga.

Os pré-requisitos listados pela AWS definem quem pode rodar a migração. Papel é o ponto que costuma travar o time: sem Author Pro ou Admin Pro no AWS Quick Enterprise Edition, a conversa não constrói o painel. E a recomendação formal da AWS para migrações é o Smart mode.

- Acesso ao AWS Quick: Conta onde os recursos agênticos estejam disponíveis, com acesso ao Quick chat no navegador ou no Quick Desktop.
- Papel: Author Pro ou Admin Pro no AWS Quick Enterprise Edition, os níveis de acesso de quem cria conteúdo.
- Painel de origem: Pasta de trabalho do Tableau (.twb ou .twbx), relatório do Power BI (.pbix ou .pbit) ou projeto PBIP em .zip; em alternativa, um painel de uma conta Tableau ou Power BI conectada ao Quick.
- Datasets: Os dados por trás do painel já carregados em um ou mais datasets do Quick, porque a migração constrói sobre datasets existentes.
- Segurança, quando for o caso: Se o painel original limita o que cada pessoa enxerga, configurar segurança por linha ou por coluna no dataset do Quick antes de compartilhar a análise migrada.
- Modo: A AWS recomenda o Smart mode para as migrações.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Os números

- 2 painéis a partir de 9 planilhas: é o caso de varejo mostrado no post, o workbook Sales Revenue cobrindo receita, lucro, custo, canal de venda e categoria. Significa volume de desenho a reconstruir, não uma taxa de conversão: nove planilhas de origem não viram, por regra, duas análises.
- 1 painel por migração: a conversão trabalha uma peça de cada vez. O plano e o relatório são por painel, e é por isso que a organização em lotes vale mais do que tentar despejar o backlog inteiro numa conversa.
- 5 formatos de entrada: .twb e .twbx do Tableau, .pbix e .pbit do Power BI, além do projeto PBIP empacotado em .zip. Fora desses formatos, a entrada é o painel escolhido numa conta Tableau ou Power BI conectada ao Quick.
- 3 categorias no relatório: migrado, aproximado e não migrado, cada item com o motivo em texto simples, mais avisos. É a medida do que sobra de trabalho humano por painel.
- 2 papéis habilitam a construção: Author Pro ou Admin Pro no AWS Quick Enterprise Edition. Sem um deles, a habilidade não roda para a pessoa que tenta migrar.
- 10 a 15 painéis no piloto: a amostra sugerida pela AWS para dimensionar a mudança completa antes de se comprometer com ela. É um número de calibragem de esforço, não um limite técnico da skill.
- 0 cobrança separada para a migração: ela consome horas de agente, a mesma conta usada por qualquer outra conversa no Quick; dataset e SPICE entram no preço padrão do AWS Quick. O que isso não diz é o custo total da sua fila, que depende de quantos painéis você migra e de quantas conversas de ajuste cada um pede.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Piloto de 10 a 15 painéis e migração em lotes

Antes de apostar na mudança completa, a AWS sugere um piloto com 10 a 15 painéis representativos, para dimensionar o esforço e ver as lacunas antes de se comprometer. A escolha dessa amostra vem do dado de uso da ferramenta: são os painéis que a equipe mais abre. Um painel que ninguém abre há meses talvez nem precise mudar de casa, e descobrir isso custa menos do que migrá-lo.

O piloto serve a duas coisas ao mesmo tempo: mede o trabalho real por painel e revela o padrão do que costuma virar aproximação na sua coleção de dashboards. Para repetir o fluxo no conjunto da amostra, cada relatório de migração é o marcador de quais painéis já estão concluídos e quais ainda pedem alguns ajustes manuais.

Para volume maior, o caminho é migrar em lotes por prioridade. O corte que economiza trabalho é agrupar os painéis que leem o mesmo dataset: você prepara os dados uma vez e migra um após o outro, usando cada relatório para acompanhar o que está fechado. Agrupar por dataset é mais eficiente do que agrupar por área ou por dono do painel, porque é a preparação da fonte o passo que se repete.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## O que muda para você: painel publicado, pergunta direta

Com o painel publicado no Quick, o usuário abre a peça do jeito de sempre e ganha uma camada nova por cima: a pergunta. O post descreve uma gerente regional que vê a receita cair. No chat, ela pergunta por que a receita caiu na América do Norte em novembro.

O agente olha os mesmos dados governados que estão por trás do painel e mostra as categorias e os canais que explicam a mudança. Goverados, aqui, quer dizer dados com permissão e origem controladas dentro do Quick. A partir do achado, a pessoa segue com outra pergunta ou manda o resultado para o time, sem esperar um relatório novo.

Para quem cuida dos dados, o efeito é na fila: caem os pedidos pontuais de relatório, aquele recorte específico que alguém pede e que só existe para responder àquela dúvida. O trabalho do time de BI desloca do atendimento de perguntas únicas para o que move o negócio, e a resposta para o 'por quê' deixa de ter fila de espera.

Imagine que esse é o seu painel semanal de vendas. A migração te dá o visual no Quick; a pergunta no chat é o que transforma o visual em decisão sem abrir chamado para o time de dados.

```
Why did revenue drop in North America in November?
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## O que se paga e o que apagar depois do teste

A migração consome horas de agente, a mesma conta usada por qualquer outra conversa no Quick, então ela não nasce com uma cobrança separada. O uso de dataset e de SPICE entra no preço padrão do AWS Quick. Isso significa que o custo da migração depende do volume de conversas que ela exigir e do que seus datasets já ocupam, e não de uma taxa por painel convertido.

SPICE é a memória que o Quick reserva para que os dados respondam na hora. Entender essa peça é entender por que a limpeza importa: cada dataset e cada estrutura carregada consome capacidade de SPICE, e capacidade ocupada por teste é capacidade que falta para o trabalho de verdade.

Por isso a AWS orienta a limpeza de teste: Se você migrou um painel só para experimentar a skill, apague a análise de teste, apague também o tema personalizado que o relatório de migração nomeou e que você não vai mais usar, e apague os datasets de ensaio, para que não fiquem ocupando capacidade de SPICE. O tema é o item que mais passa batido nessa conta, porque ele aparece como consequência da migração e não como algo que você criou.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## O que fazer hoje

O caminho sugerido pela AWS para começar é pequeno de propósito: um painel, uma conversa, um relatório lido com atenção. Faça essa volta completa antes de decidir sobre o backlog inteiro, porque é ela que mostra como os seus campos calculados e os seus filtros se comportam na conversão.

1. Criar o dataset: No AWS Quick, crie um dataset a partir dos dados por trás de um painel seu do Tableau ou do Power BI. Resultado esperado: o dataset aparece na conta, pronto para a análise ler.
2. Abrir o Quick chat e enviar o arquivo: Use o navegador ou o Quick Desktop e anexe a pasta de trabalho ou o relatório. Resultado esperado: o chat aceita o arquivo e o pedido de migração em linguagem natural é lido como uma tarefa.
3. Selecionar o dataset que o painel deve usar. Resultado esperado: o Quick confere cada campo usado pelo painel e roda uma consulta de teste; se faltar campo ou o tipo estiver errado, ele diz o que corrigir antes de construir qualquer visual.
4. Ler o plano de migração do lado do chat e ajustar o que discorda, descrevendo a mudança em linguagem natural ou escolhendo a linha da lista. Resultado esperado: o plano mostra abas, visuais, campos calculados, filtros e parâmetros, marca o que vai como aproximação e explica o que fica fora, sem nada construído ainda.
5. Escolher Execute migration. Resultado esperado: a análise é criada no Quick, nada é publicado, e o agente confere o resultado contra o plano aprovado antes de devolver.
6. Abrir a análise pelo link da conversa e ler o relatório de migração, comparando o visual com o painel original. Resultado esperado: você tem a lista do que foi migrado, aproximado ou não migrado, com o motivo de cada item, e o nome do tema, se foi criado um.
7. Fechar o que ficou faltando no editor e publicar: recrie imagens e logo à mão, configure segurança por linha ou por coluna no dataset e refaça compartilhamentos, permissões e horários de atualização. Resultado esperado: a análise vira um painel compartilhável com usuários ou grupos do Quick.
8. Definir o piloto: Com o dado de uso do Tableau ou do Power BI, escolha 10 a 15 painéis mais abertos pela equipe e migre repetindo o fluxo, usando cada relatório para marcar o que está concluído. Resultado esperado: uma medida real do esforço por painel antes de decidir a mudança completa.
9. Limpar o que foi teste: Apague a análise de teste, o tema personalizado que não será usado e os datasets de ensaio. Resultado esperado: nada ocupando capacidade de SPICE sem servir a um painel ativo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## O que fica de fora e o que conferir antes de confiar

Existem peças que não atravessam com o desenho e que precisam ser refeitas no Quick depois da migração. Quem assume que o painel veio inteiro descobre isso no dia em que alguém abre uma análise sem permissão para ver determinada linha. Trate o relatório como contrato do que falta.

A outra frente de conferência é o ambiente e o estado do fluxo. A habilidade exige papel de criação no Enterprise Edition e roda onde os recursos agênticos estiverem liberados; o resultado da execução é uma análise não publicada; e a comparação de velocidade que a AWS faz entre o caminho manual e o agêntico é qualitativa, com o tempo de cada migração dependendo do tamanho e da complexidade do painel. O número que vale para a sua fila é o que sai do seu piloto.

- Imagens e logo do painel original não migram: o logo da empresa volta à mão no editor de análise. Confirme no relatório antes de publicar.
- Segurança por linha e por coluna não migra. Se o painel original restringe quem vê qual fatia do dado, ajuste RLS ou CLS no dataset do Quick antes de compartilhar a análise migrada. Segurança no dataset, não no visual: é ali que a restrição acontece.
- Compartilhamentos, permissões e horários de atualização não vêm do Tableau nem do Power BI: tudo se recria no Quick depois da migração.
- Dados do extract do Tableau e do modelo de dados do Power BI não atravessam: só o desenho do painel atravessa. Se a performance da origem dependia dessas estruturas, ela é assunto do seu dataset.
- O agente constrói depois do seu OK: Fazer uma pergunta ou pedir mudança não liga a construção. A execução começa em Execute migration ou num sim explícito seu.
- O produto da execução é uma análise e nada é publicado automaticamente: publicar como painel compartilhável é etapa sua.
- O resultado não é paridade total com o original: parte do trabalho é marcada como aproximada ou não migrada, e a responsabilidade de fechar isso é humana, com o relatório como lista.
- Confira o tema gerado: Se o agente criou um tema próprio para carregar cores e fontes da origem, o relatório nomeia esse tema, e vale abrir a análise para ver como ele se comportou no conjunto.
- Cheque os campos antes de confiar no plano: a checagem de campos e a consulta de teste existem exatamente para pegar campo faltando ou tipo errado antes de qualquer visual ser construído.
- Requisitos de ambiente primeiro: AWS Quick com recursos agênticos liberados, papel Author Pro ou Admin Pro no Enterprise Edition e Smart mode recomendado; a skill está no chat do navegador e no Quick Desktop.
- Custo vem em horas de agente, dataset e SPICE, no preço padrão do AWS Quick: nada de cobrança separada de migração, mas o volume de painéis manda na conta.
- Planeje com o piloto de 10 a 15 painéis e migre em lotes por dataset, porque um painel por vez é o limite da conversão.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Glossário

- AWS Quick: Serviço unificado de inteligência com IA da AWS, que conecta dados corporativos governados e conteúdo da empresa num só lugar.
- AWS Quick Sight: O produto de BI da AWS, onde se constrói e se edita a análise e onde o painel publicado é exibido.
- Quick chat: O chat do AWS Quick, onde você conversa com um agente de IA sobre dados, documentos e aplicações e onde a habilidade de migração fica.
- Quick Desktop: O programa instalado do AWS Quick, alternativa ao navegador para usar o chat.
- Análise: O objeto do Quick Sight em que você monta e edita visuais, filtros e cálculos; é o que a migração cria.
- Painel (dashboard): A análise publicada, que outras pessoas abrem para acompanhar os números.
- Dataset: O dado preparado no AWS Quick, vindo de um arquivo ou de uma fonte conectada, de onde a análise lê os números.
- Extract do Tableau: O pacote de dados que o Tableau guarda junto do workbook para responder rápido; seus dados não atravessam na migração.
- Modelo de dados do Power BI: A estrutura de tabelas e relacionamentos que o Power BI usa para calcular; também não atravessa na migração.
- Expressão LOD (Tableau): Expressão que trava em qual nível de agregação um número é calculado, independentemente do que está nos eixos do gráfico.
- Table calculation (Tableau): Conta feita em cima do resultado já somado pela consulta, como acumulado, percentual do total ou variação sobre o período anterior.
- Medida DAX: Fórmula de cálculo escrita na linguagem de expressões de análise do Power BI.
- Campo calculado: Coluna derivada criada por fórmula a partir das colunas que já existem no dado.
- Parâmetro: Controle que o usuário ajusta para mudar o que o painel mostra sem reescrever fórmulas.
- Segurança por linha (RLS): Restrição que define quais linhas de um dado cada pessoa pode ver.
- Segurança por coluna (CLS): Restrição que define quais colunas de um dado cada pessoa pode ver.
- PBIP: Formato de projeto do Power BI, aceito na migração quando empacotado em arquivo .zip.
- Workbook (arquivo .twb ou .twbx): O arquivo do Tableau que guarda painéis, visuais e cálculos.
- Plano de migração: A lista que o agente mostra antes de construir, com o que será criado, o que será aproximado e o que fica de fora, e por quê.
- Relatório de migração: O documento do fim do processo, que classifica cada item como migrado, aproximado ou não migrado, com o motivo e avisos.
- Tema: O conjunto de cores e fontes aplicado aos visuais; a migração pode criar um tema próprio para carregar o visual do arquivo de origem.
- Horas de agente: A conta de uso cobrada por conversas no AWS Quick, que a migração consome como qualquer chat.
- SPICE: A memória que o Quick reserva para que os dados respondam na hora.
- Author Pro e Admin Pro: Papéis de acesso do AWS Quick Enterprise Edition, de quem cria conteúdo; são os que habilitam a migração.
- Smart mode: Modo do AWS Quick recomendado pela AWS para as migrações.
- Dados governados: Dados com permissão e origem controladas dentro do Quick, que limitam o que cada pessoa enxerga.
- Consulta de teste: O verificado que o Quick roda para confirmar que os dados de cada dataset carregam antes de construir.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Para onde ir depois

A migração de um painel é o exercício pequeno; o padrão de fluxo é o que dá para levar embora. A AWS descreve o caminho como leitura da origem, checagem dos campos contra os seus dados, plano editável e execução só com um sim explícito. Se já existe na sua empresa um agente construindo alguma coisa, esse portão no meio do caminho é a parte que você pode copiar hoje.

- Leia a documentação de referência do fluxo: 'Migrating Tableau and Power BI dashboards with chat', no AWS Quick User Guide, citada no post como fonte dos detalhes de papel e da lista completa de considerações; criar datasets fica em 'Creating datasets'.
- Pratique o portão de aprovação: Migre o painel mais aberto da sua semana, leia o relatório item por item e use a lista de aproximado e não migrado como tarefas do editor, do começo ao fim do fluxo.
- Monte o piloto antes do projeto: Separe 10 a 15 painéis pelo dado de uso da ferramenta, migre-os em lotes agrupados por dataset e registre quantos ajustes manuais cada relatório deixou.
- Aplique o desenho do fluxo aos seus próprios agentes: ler a origem, conferir campos contra os dados reais, mostrar plano editável e executar só com OK explícito.
- Depois de publicar, teste a camada de pergunta: abra o painel publicado no Quick e pergunte no chat o porquê de um número que apareceu, para sentir onde a governança do dataset limita e onde ela protege.

Fonte: <https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/>

## Além do vídeo

- O post abre a explicação do fluxo com um diagrama, na Figura 1, mostrando como a migração vai do arquivo de origem até a análise finalizada.
- Cada etapa do walkthrough tem captura de tela no post: o dataset, o upload do arquivo no chat, o resultado da checagem de datasets, o plano, a análise migrada, o relatório e a tela de compartilhamento.
- No exemplo do post, o dataset é criado com o mesmo nome do workbook de origem, Sales Revenue, a partir dos mesmos dados que o arquivo usa.
- A seção 'Things to know' do post reúne as considerações principais e remete a lista completa para a documentação; a mesma referência aparece nos pré-requisitos, junto do link para a criação de datasets.
- O post termina convidando o leitor a experimentar com um painel e dizer o que achou.
