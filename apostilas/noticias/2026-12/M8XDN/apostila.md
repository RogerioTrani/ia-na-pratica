# Seus registros de decisão podem virar dados de treino

_2026-12-12 · noticia_

A Palantir e a Thinking Machines Lab anunciaram, em 10 de dezembro de 2026, uma parceria que leva os modelos Inkling e a plataforma de ajuste fino Tinker a clientes comerciais da Palantir, por meio da AIP. Nesta apostila você entende o que é ajuste fino e por que reunir dados costuma ser o gargalo. Também vê como os rastros de decisão registrados no Ontology podem virar dados de treino e como o fluxo acontece em três etapas, do Foundry ao Tinker e de volta à AIP. Ao final, você sabe quem fica com o modelo e os dados, o que conferir antes de adotar esse fluxo e como começar a identificar as decisões da sua equipe que já são registradas.

## O fato

Em 10 de dezembro de 2026, a Palantir Technologies e a Thinking Machines Lab anunciaram uma parceria. Ela leva os modelos de pesos abertos Inkling e a plataforma de ajuste fino Tinker, da Thinking Machines Lab, aos clientes comerciais da Palantir por meio da Palantir Artificial Intelligence Platform (AIP).

Segundo o comunicado oficial, Inkling 2 Small e Inkling 2 Mini já estão disponíveis na AIP. O Tinker será oferecido a clientes comerciais que optarem por ele. As duas empresas vão demonstrar o fluxo na AIPCon, a conferência de clientes da Palantir.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## Por que isso importa

![Em vez de coleta do zero, a empresa parte do que a ferramenta já registrou.](figuras/02-por-que-isso-importa.png)

_Em vez de coleta do zero, a empresa parte do que a ferramenta já registrou._

Adaptar um modelo de IA ao próprio negócio costuma exigir mais do que escolher o modelo. Segundo o comunicado, reunir dados relevantes para a tarefa é, muitas vezes, a parte mais difícil do ajuste fino. A parceria mira justamente essa etapa.

A aposta é que os clientes da Palantir já chegam com boa parte desse trabalho feito, porque a plataforma registra como pessoas e agentes de IA decidem dentro da organização. Isso muda o ponto de partida: em vez de montar uma coleta do zero, a empresa parte do que já foi registrado no próprio uso da ferramenta.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## O que é ajuste fino

Ajuste fino é pegar um modelo já treinado e continuar o treino com exemplos da sua área. O modelo base já tem muito conhecimento geral. O ajuste fino o direciona para o jeito de trabalhar de uma organização específica.

Uma comparação ajuda: é parecido com um estagiário que aprende o jeito da empresa olhando casos reais. Ele não começa do zero, mas precisa de bons exemplos para aprender a fazer do jeito certo.

Por isso, o gargalo quase nunca é o modelo em si. Ele está em reunir exemplos bons, relevantes para a tarefa e em quantidade suficiente. É esse ponto que a parceria tenta encurtar.

## Os modelos Inkling 2 Small e Inkling 2 Mini

O comunicado cita dois modelos disponíveis na AIP: Inkling 2 Small e Inkling 2 Mini. Os dois pertencem à família Inkling, de modelos de pesos abertos (open-weights), desenvolvidos pela Thinking Machines Lab.

Pesos abertos significa que os pesos do modelo, os números que definem seu comportamento, são disponibilizados. Essa característica é o que permite continuar o treino do modelo com dados da sua empresa.

Na prática, a escolha entre um e outro depende do que a tarefa pede. Modelos da mesma família não devem ser tratados como intercambiáveis sem um teste com a tarefa real.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## O Ontology e os rastros de decisão

O Ontology é a camada da Palantir que organiza os dados da empresa. Segundo o comunicado, ele registra com segurança como pessoas e agentes de IA tomam decisões dentro da organização.

Esses registros são chamados de rastros de decisão. Cada rastro mostra como alguém ou algum agente decidiu em um caso concreto. Quando esses rastros são organizados como exemplos, o modelo aprende com as decisões reais da organização, e não com um texto genérico.

Há um ponto de atenção: o rastro só existe se a decisão passa pelo sistema. Uma empresa que não registra suas decisões dentro dessa plataforma não tem, de início, esse histórico para usar no treino.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## Do registro ao modelo próprio

![Três etapas: rastros organizados no Foundry, ajuste no Tinker e execução na AIP.](figuras/06-do-registro-ao-modelo-proprio.png)

_Três etapas: rastros organizados no Foundry, ajuste no Tinker e execução na AIP._

O fluxo tem três etapas, segundo o comunicado. Primeiro, o cliente organiza os rastros de decisão em conjuntos de treino dentro do Foundry, a plataforma de dados da Palantir.

Depois, usa esses dados para ajustar um modelo Inkling no Tinker, a plataforma gerenciada de ajuste fino da Thinking Machines Lab, que trabalha com dados do próprio cliente.

Por fim, roda o modelo resultante na AIP, sob as permissões e os controles de auditoria que a empresa já tem. Assim, o modelo ajustado entra no mesmo ambiente de controle que já governa o uso da plataforma.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## Exemplo: prevenção de incêndio florestal

A demonstração na AIPCon usa um caso de prevenção de incêndio florestal. O exemplo gira em torno das decisões de uma concessionária de energia sobre desligamentos preventivos de energia por segurança pública, em regiões de risco.

Imagine que a concessionária registra cada decisão de desligar ou manter a energia em uma região. Esses registros viram o conjunto de treino. O modelo ajustado aprende o padrão dessas decisões, e a empresa roda esse modelo na AIP com as permissões que já usa.

Segundo a empresa, o mesmo fluxo vale para dezenas de outras áreas comerciais, citando operações clínicas em hospitais, alocação de materiais em cadeias de suprimento e subscrição de riscos em seguros.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## O que muda para você

Se você toma decisões que o sistema da sua empresa registra, o ponto de partida muda. Antes de pensar em comprar dados ou montar uma coleta nova, vale olhar o que a sua equipe já registra no dia a dia.

Exemplo: imagine uma equipe de seguros que analisa propostas. Se cada análise, com a decisão tomada, já fica registrada no sistema, esse histórico pode servir de base para o ajuste fino. A equipe não precisa montar uma coleta do zero para treinar o modelo.

## De quem é o modelo e os dados

![O cliente é dono dos pesos, dos dados, dos rastros de decisão e de outros ativos.](figuras/09-de-quem-e-o-modelo-e-os-dados.png)

_O cliente é dono dos pesos, dos dados, dos rastros de decisão e de outros ativos._

Segundo o comunicado, o cliente é dono dos pesos do modelo ajustado e também dos dados, dos rastros de decisão e de outros ativos. Isso separa o que fica com a empresa do que é serviço contratado.

O Tinker não é automático. Ele será oferecido a clientes comerciais que optarem por ele. Quem não adere ao Tinker continua com o modelo e os dados, mas precisa de outra forma de fazer o ajuste fino.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## O que conferir

- O Tinker é oferecido apenas a clientes comerciais que optarem por ele. O acesso aos modelos Inkling 2 Small e Inkling 2 Mini na AIP é diferente do acesso ao Tinker.
- O exemplo de incêndio florestal é uma demonstração. Os outros usos citados, como hospitais, cadeias de suprimento e seguros, são apresentados pela empresa como aplicações do mesmo fluxo, sem resultados divulgados no comunicado.
- O fluxo depende de decisões já registradas no Ontology. Sem esse registro, não há rastros para usar como treino.
- Decisões antigas podem carregar dados sensíveis ou vieses do processo original. Antes de usar um conjunto de treino, faça uma revisão humana dos exemplos escolhidos.
- As permissões e os controles de auditoria valem como estão configurados na sua organização. Defina quem pode acessar os rastros antes de montar qualquer conjunto de treino.

Fonte: <https://www.businesswire.com/news/home/20261210962984/en/>

## O que fazer hoje

1. Liste as decisões que a sua equipe toma com apoio de sistemas ou de agentes de IA. Resultado esperado: uma lista de decisões recorrentes da equipe.
2. Verifique, para cada decisão da lista, se ela fica registrada no sistema em que a equipe trabalha. Resultado esperado: duas colunas, decisões com registro e decisões sem registro.
3. Escolha uma decisão recorrente que já tenha registro completo e escreva o que seria um exemplo bom para treino. Resultado esperado: um critério escrito que a equipe consegue aplicar.
4. Veja se a sua organização já usa a AIP ou se a Palantir atende o seu caso antes de planejar qualquer treino. Resultado esperado: uma resposta clara sobre a viabilidade do fluxo no seu contexto.

## Glossário

- Ajuste fino: continuar o treino de um modelo já treinado com exemplos da sua área.
- Pesos abertos (open-weights): modelos cujos pesos são disponibilizados, o que permite ajustá-los.
- Inkling: família de modelos de pesos abertos da Thinking Machines Lab. O comunicado cita Inkling 2 Small e Inkling 2 Mini.
- Tinker: plataforma gerenciada de ajuste fino da Thinking Machines Lab, que trabalha com dados do próprio cliente e é oferecida a quem optar.
- Ontology: camada da Palantir que organiza os dados da empresa e registra como pessoas e agentes de IA decidem.
- Rastro de decisão: registro de como alguém ou um agente de IA decidiu em um caso concreto.
- Foundry: plataforma de dados da Palantir, onde se montam os conjuntos de treino.
- AIP (Palantir Artificial Intelligence Platform): plataforma da Palantir onde o modelo resultante é executado.
- AIPCon: conferência de clientes da Palantir.
- Conjunto de treino: conjunto de exemplos usado para ajustar um modelo.
- Auditoria: registro de quem acessou ou usou o quê, para conferência posterior.

## Para onde ir depois

- Leia o comunicado oficial da parceria na Business Wire: https://www.businesswire.com/news/home/20261210962984/en/
- Acesse o site da Thinking Machines Lab, com informações sobre Inkling e Tinker: https://thinkingmachines.ai
- Acesse o site da Palantir, com informações sobre AIP, Foundry e Ontology: https://www.palantir.com
- Pratique: escolha uma decisão recorrente da sua equipe e escreva, em uma página, um exemplo de treino com a situação, a decisão tomada e o que a torna um bom exemplo.

## Além do vídeo

- A Thinking Machines Lab foi fundada com a ideia de que as pessoas devem poder trabalhar com sistemas de IA que elas mesmas adaptam e possuem.
- A Thinking Machines Lab se descreve como empresa de pesquisa e produto em IA que constrói inteligência que as pessoas podem possuir.
- A Palantir se apresenta com o lema Software fundacional do amanhã. Entregue hoje.
- O comunicado inclui um aviso de declarações prospectivas, que cita riscos como a capacidade de atender às necessidades do cliente, a confiabilidade das plataformas e a possibilidade de o cliente alterar ou encerrar o contrato.
