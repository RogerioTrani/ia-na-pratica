# Sem protótipo físico, Cosmos treina inspeção antes da produção

_2026-12-03 · noticia_

Na fábrica de Erlangen, a Siemens passou a treinar o modelo de inspeção de qualidade antes de a produção começar, usando o NVIDIA Cosmos para gerar um protótipo virtual e dados sintéticos. Esta apostila explica o que mudou, por que isso importa para quem trabalha com qualidade e planejamento de produção e como funciona o NVIDIA Factory Operations Blueprint (FOX), a arquitetura de referência por trás dessas soluções. Ao final, você vai entender o papel de cada agente, saber quais números são resultados divulgados e quais são estimativas e saber por onde começar a estudar o tema.

## O fato

A Siemens usa o NVIDIA Cosmos para criar protótipos virtuais e treinar a inspeção de qualidade antes de fabricar uma variante nova de produto. A mudança acontece na fábrica da Siemens em Erlangen, que produz mais de mil produtos por ano. Segundo a NVIDIA, a preparação virtual da produção pode reduzir o tempo até o mercado em até 40%.

Até pouco tempo atrás, cada variante nova exigia um protótipo físico para treinar os modelos de inspeção. O modelo de controle de qualidade só recebia dados depois que a peça física existia. Agora, os agentes do Siemens Process Preparation X usam o NVIDIA Cosmos para gerar um protótipo virtual e conjuntos de dados sintéticos, que treinam e validam o modelo antes de a produção começar.

A informação foi divulgada no blog para desenvolvedores da NVIDIA, publicado em 4 de novembro de 2026, e reflete o uso descrito pela própria empresa e pela Siemens.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Por que isso importa

![Antes, a inspeção esperava a peça física; depois, o modelo é treinado antes da produção.](figuras/02-por-que-isso-importa.png)

_Antes, a inspeção esperava a peça física; depois, o modelo é treinado antes da produção._

Em uma linha de produção, a inspeção visual é a etapa que decide se uma placa ou peça segue adiante. Para inspecionar bem, o modelo precisa de exemplos da peça certa e dos defeitos que aparecem na prática. Quando o protótipo físico só fica pronto tarde, a inspeção espera por ele, e a sequência inteira espera junto, porque cada etapa depende da anterior.

O ponto central da mudança é a ordem. Ao gerar o protótipo virtual e os dados sintéticos antes da produção, a equipe consegue treinar e validar o modelo enquanto a peça real ainda não existe. Isso encurta o caminho entre o projeto e a linha, e é isso que a NVIDIA chama de redução do tempo até o mercado.

O conceito por trás é o gêmeo digital, uma réplica virtual de um processo ou equipamento usada para testar decisões antes de agir no mundo real. Na fábrica, essa réplica serve para testar o modelo de inspeção e os planos de produção antes de eles afetarem a linha.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Protótipo virtual e dados sintéticos

![Três etapas: protótipo virtual, dados sintéticos e validação do modelo antes da produção.](figuras/03-prototipo-virtual-e-dados-sinteticos.png)

_Três etapas: protótipo virtual, dados sintéticos e validação do modelo antes da produção._

O mecanismo tem três etapas. Primeiro, um agente recebe a mudança da variante e gera um protótipo virtual. Depois, o NVIDIA Cosmos produz dados sintéticos para treinar o modelo de inspeção. Por fim, o modelo é validado antes de a linha começar a produzir. Sem essa validação, não dá para saber se o modelo funciona de verdade, mesmo que tenha sido treinado.

Dados sintéticos são dados gerados por um modelo, e não coletados de peças reais. Eles servem para cobrir casos que ainda não existem na linha, como uma variante recém-projetada. O blog descreve esse uso em conjunto com o NVIDIA Omniverse, que também participa da preparação dos processos de inspeção automatizada óptica (AOI) antes da produção física.

Para quem trabalha com qualidade, a mudança significa que a validação pode começar antes da peça existir. A equipe deixa de esperar a primeira unidade física para decidir se o modelo de inspeção serve.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Ajuste rápido quando um componente muda

Nem toda mudança chega com antecedência. Quando um componente muda sem aviso, a solução não é refazer o ciclo inteiro. Um prompt simples para o agente ajusta o modelo de inspeção em minutos, usando aprendizado em contexto, ou in-context learning.

Aprendizado em contexto significa que o modelo usa exemplos e instruções dados na própria entrada, durante a inferência, sem uma etapa separada de re-treinamento. A velocidade vem do contexto fornecido ao modelo, e não de treinar tudo de novo. No FOX, esse mesmo princípio aparece no agente de inspeção visual, que recebe imagens de referência e critérios aprovados para cada projeto de placa.

Imagine que a placa recebe um componente de outro fornecedor, com aparência um pouco diferente. Em vez de esperar um novo ciclo de treino, o responsável descreve a mudança ao agente, que ajusta a inspeção na mesma semana. O ganho está na rapidez da adaptação, não em dispensar a validação.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Planos de produção para pedidos urgentes

O outro lado da mudança é o planejamento. Na operação de Erlangen, agentes criados com o FOX e com o NVIDIA Nemotron rodam simulações pelo Siemens Intelligence Center X para pedidos urgentes. As simulações equilibram custos, pedidos existentes, níveis de suprimento e preparação das linhas, sem que um planejador precise consultar cada sistema à mão.

Os agentes recomendam planos de produção em minutos. Antes de a fábrica seguir um plano, o Digital Twin Composer, com as bibliotecas do NVIDIA Omniverse, valida o plano com simulação baseada em física e dados em tempo real. Essa validação é a parte que separa uma sugestão de um plano que pode ser executado.

A economia de custos citada pela NVIDIA é potencial. Ela é uma estimativa para o sistema de ponta a ponta, e não um resultado garantido em qualquer fábrica. Por isso, o plano só deve seguir depois de passar pela validação.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## O FOX: a arquitetura por trás

O NVIDIA Factory Operations Blueprint é uma arquitetura de referência para construir um agente gerente de fábrica. Ele conecta os dados e as ferramentas que a fábrica já tem, configura agentes especializados e define quais decisões exigem revisão de um operador. Os agentes podem monitorar a operação em tempo real, identificar gargalos, investigar a causa de erros ou defeitos e coordenar frotas de robôs para reduzir paradas e melhorar o rendimento.

O agente gerente, ou Factory Manager Agent, tem três componentes principais. O LLM interpreta tarefas, conecta dados entre sistemas, elabora planos e avalia resultados. Pode ser um modelo de fronteira, como o GPT-6 Astra, ou um modelo aberto, como o NVIDIA Nemotron, conforme a exigência da implantação. O agent harness, que tem como padrão o NemoClaw, liga o gerente às ferramentas, às habilidades, à memória persistente e aos agentes especialistas. E o NVIDIA OpenShell isola o ambiente de execução e aplica políticas de acesso a arquivos, comandos e destinos de rede.

Os agentes especialistas são o terceiro bloco. Eles recebem tarefas focadas e voltam com achados que orientam o próximo passo do gerente. No caso descrito, há um agente de inspeção visual que chama o NVIDIA Cosmos, um agente de gestão de frota demonstrado com NVIDIA Isaac Sim e ROS 2, e um agente de análise de causa raiz que usa o Kumo Anomaly para analisar séries temporais. Os papéis podem ser adaptados aos processos de cada fábrica.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Como o FOX trata um defeito em uma placa SMT

![Alerta do AOI leva a segunda avaliação; defeito confirmado segue para retrabalho.](figuras/07-como-o-fox-trata-um-defeito-em-uma-placa.png)

_Alerta do AOI leva a segunda avaliação; defeito confirmado segue para retrabalho._

O blog traz um exemplo de referência para uma linha de montagem em superfície (SMT), usada na produção de placas de circuito impresso. Um alerta do AOI sinaliza uma placa. O gerente recebe o identificador da placa, o componente afetado e a imagem da inspeção, e pede uma segunda avaliação. Um alerta pode ser falso positivo, enquanto um defeito confirmado ou um teste funcional reprovado pode exigir retrabalho.

Se o agente de inspeção confirmar o defeito, o agente de frota leva a placa para o retrabalho. No ambiente de demonstração, esse transporte aparece em um gêmeo digital feito com NVIDIA Isaac Sim e ROS 2. Em uma fábrica real, é preciso integrar equipamentos específicos para manuseio de robôs e transporte com robôs móveis autônomos (AMR). Nas implantações iniciais, o blog recomenda exigir aprovação do operador antes de qualquer manuseio.

Por fim, o agente de análise de causa raiz consulta o histórico da placa, os registros de posicionamento, os testes elétricos e as medições das máquinas. Para uma suspeita de defeito de solda, ele examina as leituras do forno de refusão nos horários em que a placa entrou e saiu, analisa padrões incomuns com o Kumo Anomaly e compara com outras execuções de produção e com os manuais da máquina. O resultado é um relatório em PDF com os registros usados, as medições suspeitas, a causa provável e a ação corretiva recomendada.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Os números

Os números divulgados vêm de contextos diferentes. Cada um deve ser lido com o que mede, em que caso e o que não permite concluir.

- 40%: redução do tempo até o mercado. A NVIDIA diz que a preparação virtual da produção pode reduzir esse tempo em até 40%. O caso citado é o da fábrica de Erlangen. Não é uma média de todas as fábricas, e o número é um teto divulgado, não uma medição independente.
- 20%: economia potencial em custos. O blog fala em até 20% para o sistema de ponta a ponta de planejamento. É uma estimativa, e o próprio texto a apresenta como potencial. Ela não diz quanto cada fábrica vai economizar.
- Mais de mil produtos por ano: volume da fábrica de Erlangen. Esse número mostra por que as trocas frequentes de produto tornam o planejamento importante nesse caso específico.
- US$ 253 milhões por ano: custo estimado de paradas não planejadas para uma grande fábrica média nos setores pesquisados, segundo relatório da Siemens. É uma média de um conjunto de setores, e não o custo de uma fábrica específica.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## O que muda para você

Se você trabalha com qualidade, a mudança mais direta é a ordem das etapas. A validação do modelo de inspeção pode começar com o protótipo virtual, antes da peça física. Isso exige que a equipe pense cedo quais defeitos importam e quais critérios são aceitos, porque esses critérios são o que o agente de inspeção usa para decidir.

Se você planeja produção, a mudança está na velocidade da análise. Um pedido urgente pode ser comparado com pedidos existentes, suprimentos e preparação das linhas em minutos. Ainda assim, o plano só deve seguir depois da validação com simulação e dados em tempo real.

Exemplo: uma equipe recebe a notícia de que uma placa vai mudar de componente. Ela descreve a mudança ao agente de inspeção, que ajusta a checagem com aprendizado em contexto. Se o agente marcar a peça como inconclusiva, o caso segue para revisão humana, como o blog recomenda para avaliações sem conclusão.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## O que fazer hoje

1. Solicite acesso antecipado ao FOX Blueprint. Onde: página do NVIDIA Developer indicada na seção Próximos passos do blog. Resultado esperado: você entra na fila para começar a construir um agente gerente de fábrica.
2. Conheça o NVIDIA Agent Toolkit, usado para desenvolver agentes. Onde: página do NVIDIA Agent Toolkit linkada no blog. Resultado esperado: você entende as peças que formam um agente de longa duração, como o LLM, o harness e a política de execução.
3. Mapeie os seus dados de produção. Onde: nos sistemas que a sua fábrica já usa, como bancos de dados das máquinas, MES e ERP. Resultado esperado: uma lista de identificadores, carimbos de tempo e unidades que precisam ser alinhados para os agentes consultarem o histórico da placa.
4. Planeje os agentes especialistas com o VSS. Onde: na documentação do VSS indicada no blog. Resultado esperado: um desenho inicial de quais fluxos da fábrica ganhariam um agente especialista.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## O que conferir

- Fato ou estimativa: 40% e 20% são valores em até e potenciais, divulgados pela NVIDIA. Não os trate como garantia para a sua fábrica.
- Recorte do caso: a redução de 40% e a economia de 20% se referem a casos descritos no blog. Não se aplicam automaticamente a outras linhas, produtos ou setores.
- Revisão humana: no FOX, a revisão humana é definida na implantação. Avaliações inconclusivas vão para revisão, e as implantações iniciais pedem aprovação do operador antes do manuseio das placas.
- Privacidade: em implantação totalmente local, todos os modelos e endpoints devem ficar dentro da rede da fábrica. Se um modelo hospedado fora for usado, é preciso avaliar quais dados são enviados a ele.
- Validação antes de rodar: o plano de produção só deve seguir depois de passar pela simulação e pelos dados em tempo real.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Glossário

- Protótipo virtual: versão digital de uma peça ou produto, usada para testar antes de existir fisicamente.
- Dados sintéticos: dados gerados por um modelo, usados para treinar outro modelo quando faltam exemplos reais.
- Gêmeo digital: réplica virtual de um processo ou equipamento, usada para testar decisões antes de agir no mundo real.
- In-context learning: capacidade de um modelo se adaptar a exemplos e instruções dados na entrada, sem re-treinamento.
- AOI (inspeção óptica automatizada): equipamento que usa câmeras para checar visualmente as placas.
- SMT (montagem em superfície): método de montagem em que componentes são soldados sobre a superfície da placa de circuito impresso.
- LLM: modelo de linguagem de grande porte, que interpreta texto e gera respostas e planos.
- Agente: sistema de IA que recebe uma tarefa, usa ferramentas e toma passos para concluí-la.
- Retrabalho: correção de uma peça ou placa que apresentou defeito.
- Falso positivo: alerta que aponta um defeito que, na verdade, não existe.

## Para onde ir depois

- Leia o blog da NVIDIA na íntegra, com atenção à tabela de responsabilidades do desenvolvedor, que separa o que a plataforma oferece do que a fábrica precisa adaptar.
- Pratique a leitura de um fluxo de defeito: desenhe, em papel, a sequência do alerta do AOI até o relatório de causa raiz.
- Compare um número de caso com o seu contexto: pergunte o que o número mede, em que condição e para qual tipo de produto.

Fonte: <https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/>

## Além do vídeo

- A lista das estações de uma linha SMT: depositora de pasta de solda, pick-and-place, forno de refusão, AOI e ICT, integração de placa, estação SOP, teste funcional e embalagem.
- A tabela de capacidades do blueprint e as responsabilidades do desenvolvedor: gestão de conhecimento, especialistas, integração de equipamentos e perfis de implantação.
- O papel do Elasticsearch como base de recuperação de registros, manuais versionados e investigações anteriores.
- A descrição do NemoClaw como harness padrão e do OpenShell como isolamento de execução com políticas de acesso.
- A implantação totalmente local em NVIDIA DGX Station, com registros, imagens, prompts e resultados dentro da rede da fábrica.
- A diferença entre a referência SMT e a implementação de planejamento da Siemens: são casos separados, que usam a mesma arquitetura com dados e equipamentos diferentes.
- O vídeo da NVIDIA GTC 2026 Berlin mostrando o exemplo de planejamento de produção da Siemens.
