# GPT-6 Luna custa $0,11 por tarefa; Devin CLI chega a $0,91

_2026-11-28 · noticia_

Este material mostra por que a escolha do harness pesa mais no custo de um agente de código do que a nota geral do modelo. A Artificial Analysis rodou GPT-6 Luna e GLM-5.3-Flash, ao máximo de raciocínio, nos mesmos 13 harnesses do Coding Agent Index v2.1 e encontrou diferenças grandes: em nove dos treze ambientes a posição dos dois modelos desliza três ou mais lugares, e nenhum harness é bom para os dois ao mesmo tempo. Ao final, você entende o que é um harness, como ler o índice de agentes, quais números importam na conta por tarefa e como decidir qual par modelo-harness usar no seu caso.

## O fato

A Artificial Analysis rodou GPT-6 Luna e GLM-5.3-Flash, ambos ao máximo de raciocínio, nos mesmos 13 harnesses do Coding Agent Index v2.1. O objetivo foi isolar a variável: o modelo ficou fixo e só o harness mudou. O resultado central é que não existe um harness único que seja ótimo para os dois modelos — em nove dos treze ambientes, a posição de cada modelo desliza três ou mais posições em relação ao outro.

Isso significa que comparar agentes apenas pelo índice composto pode enganar: o mesmo par modelo-harness produz resultados diferentes conforme o ambiente. O estudo mediu custo por tarefa, uso de tokens e nota no índice, sempre com o modelo travado dentro do mesmo harness.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## O que é um harness

![O harness é a camada externa que define ferramentas e execução ao redor do agente.](figuras/02-o-que-e-um-harness.png)

_O harness é a camada externa que define ferramentas e execução ao redor do agente._

Um harness é a camada de ferramenta e configuração em torno de um agente de código: ele define quais ferramentas o agente pode usar, como elas são chamadas e qual é o comportamento padrão da execução. No estudo da Artificial Analysis, cada harness foi tratado como um ambiente próprio — o modelo rodava nele sempre igual, mudando apenas a plataforma.

A diferença entre harnesses aparece em detalhes como o conjunto de ferramentas disponíveis (shell, leitura e escrita de arquivos, busca na web), a forma como as chamadas são agrupadas e até o estilo de raciocínio que o agente adota. Por isso dois modelos podem ter notas parecidas no índice geral e custar muito diferente dependendo do harness escolhido.

## Como funciona o Coding Agent Index

O Coding Agent Index v2.1 é um índice composto formado por três benchmarks: FrontierCode-AA 2.0, Terminal-Bench 4.1 e SWE-Atlas-QnA-AA. Cada um mede uma parte diferente do trabalho de um agente de código — entendimento de repositório, fluxos em terminal e tarefas técnicas de Q&A com correção automatizada.

O índice dá peso igual aos três componentes, então a nota final é uma média ponderada por igualdade. A leitura correta é que o índice é útil como comparação rápida, mas dois agentes com notas próximas podem ter forças bem diferentes nos três benchmarks separados.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## O que muda quando o modelo fica fixo

Quando GPT-6 Luna e GLM-5.3-Flash foram rodados com o mesmo modelo em harnesses diferentes, a diferença de custo entre eles ficou muito maior do que a diferença de nota no índice. Com GPT-6 Luna, o custo por tarefa vai de 11 centavos no Pi até 62 centavos no Muse Code; com GLM-5.3-Flash, vai de 38 centavos no Mistral Vibe até 91 centavos no Devin CLI.

Além do preço, o uso de tokens também muda conforme o harness. No Codex, por exemplo, o GLM-5.3-Flash produz cerca de 52 mil tokens de saída por tarefa; nos outros doze harnesses, entre 97 mil e 202 mil. Esse comportamento diferente mostra que o ambiente influencia não só o resultado, mas a forma como o modelo pensa.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## Os números do estudo

- Índice (nota composta): GPT-6 Luna varia de 20 a 26 nos harnesses; GLM-5.3-Flash varia de 35 a 39. Quanto maior, melhor o desempenho.
- Custo por tarefa: com GPT-6 Luna, o mais barato é o Pi a US$ 0,11; com GLM-5.3-Flash, o mais barato é o Mistral Vibe a US$ 0,38.
- Uso de tokens por tarefa: com GPT-6 Luna, vai de cerca de 5,6 milhões no Pi até 27 milhões no Muse Code; com GLM-5.3-Flash, vai de cerca de 10 milhões no Mistral Vibe até 26 milhões no Devin CLI.
- Chamadas de ferramenta por tarefa: GPT-6 Luna faz de 71 chamadas em Devin CLI a 296 em Muse Code; no Kimi Code CLI e no DeepSeek Harness, subagentes respondem por boa parte das chamadas nesses dois harnesses.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## O caso do Codex

Dentro do Codex, o GLM-5.3-Flash adota um estilo de escrita telegráfico: escreve em fragmentos curtos e diretos já a partir do primeiro passo. Nos outros doze harnesses, ele raciocina em prosa completa. O prompt do Codex não instrui esse comportamento — em reexecuções controladas da primeira etapa, 12 de 12 amostras mostram essa mudança de estilo apenas por causa do próprio harness do Codex.

O efeito prático é que o modelo gasta muito menos tokens no Codex (cerca de 52 mil de saída por tarefa), mas também entrega resultado pior nesse ambiente específico. Isso mostra que o harness não é neutro: ele molda a estratégia do agente, e a nota final reflete essa combinação.

## Quem ganha em cada harness

![Mesmo par modelo-harness pode ter notas muito diferentes conforme o ambiente.](figuras/07-quem-ganha-em-cada-harness.png)

_Mesmo par modelo-harness pode ter notas muito diferentes conforme o ambiente._

Com GPT-6 Luna, o melhor desempenho no índice é no Codex (nota 26), seguido por mini-swe-agent (25) e Pi (21). Em custo, o Pi lidera com US$ 0,11 por tarefa, seguido de mini-swe-agent a US$ 0,16 e Codex a US$ 0,19.

Com GLM-5.3-Flash, os melhores no índice são Claude Code (39), Mistral Vibe (37) e Kimi Code CLI (37). Em custo por tarefa, Mistral Vibe sai a US$ 0,38, Kimi Code CLI a US$ 0,56 e Claude Code a US$ 0,58. Nenhum harness aparece na fronteira de Pareto para os dois modelos ao mesmo tempo — ou seja, não existe uma plataforma que combine nota alta e preço baixo para ambos.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## O impacto do harness no custo

Em 11 dos 13 harnesses, GPT-6 Luna fica na faixa de nota entre 20 e 26; em 10 deles, GLM-5.3-Flash fica entre 35 e 39. Isso mostra que a dispersão de notas dentro do índice é pequena quando se olha para o conjunto, mas o custo por tarefa varia quase dez vezes entre os harnesses.

Ou seja: trocar de modelo pode não resolver se o harness estiver errado. O mesmo par modelo-harness pode custar muito mais ou menos dependendo da plataforma escolhida, e essa diferença de preço costuma ser maior do que a diferença de desempenho entre modelos dentro do mesmo ambiente.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## O que fazer hoje

1. Defina o harness antes de escolher o modelo. Se a tarefa é do tipo que exige execução em terminal, priorize harnesses como Codex ou Devin CLI; se é mais leitura e escrita de arquivos, outros harnesses podem ser melhores.
2. Rode os testes nos seus harnesses reais, não só no índice geral. O índice é uma fotografia rápida, mas o seu ambiente pode ter ferramentas, permissões e fluxos diferentes dos usados no benchmark.
3. Compare custo por tarefa, não apenas preço por segundo ou nota do modelo. Multiplique o custo médio por tarefa pelo volume esperado de execuções para ver o impacto real no orçamento.

## O que conferir antes de decidir

Confira se os preços citados são pay-per-token ou planos por assinatura. O índice usa custo médio de API pay-per-token, incluindo precificação de cache e escrita em cache; isso não representa o custo total de operar um sistema em produção.

Verifique quantas chamadas de ferramenta cada harness faz por tarefa. Harnesses que delegam muito a subagentes podem ter comportamento diferente do esperado, dependendo da sua infraestrutura.

Atenção ao estilo de raciocínio induzido pelo harness. No Codex, o GLM-5.3-Flash muda de estratégia radicalmente em relação aos outros ambientes — isso pode afetar qualidade e previsibilidade dos resultados.

## Glossário

- Harness: camada de configuração e ferramentas que envolve um agente de código; define o que ele pode fazer e como executa.
- Coding Agent Index: índice composto da Artificial Analysis que mede desempenho de agentes de código em três benchmarks, com peso igual entre eles.
- Pay-per-token: modelo de cobrança por token usado na API, em que você paga pelo input, output e tokens em cache conforme o consumo real.
- FrontierCode-AA 2.0: benchmark de implementação e correção de código em repositórios, com notas de 0 a 100%.
- Terminal-Bench 4.1: benchmark de fluxos agenticos em terminal, com tarefas pass/fail.
- SWE-Atlas-QnA-AA: benchmark de perguntas técnicas sobre software, com correção automatizada.
- Subagent: agente secundário acionado dentro de um harness para executar parte da tarefa.

## Para onde ir depois

- Monte um conjunto pequeno de tarefas reais do seu fluxo de trabalho e rode em dois ou três harnesses candidatos, mantendo o mesmo modelo.
- Registre custo por tarefa, tokens de saída e número de chamadas de ferramenta para cada combinação. Use esses números para decidir qual par modelo-harness faz sentido no seu volume.
- Acompanhe atualizações do Coding Agent Index: a versão v2.1 já incorpora FrontierCode-AA 2.0, Terminal-Bench 4.1 e SWE-Atlas-QnA-AA, e novas versões podem mudar o ranking.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## Ranking interativo dos harnesses

- Acesse artificialanalysis.ai/agents/coding-agents para ver o comparativo completo dos 13 harnesses, com notas do índice e custo por tarefa lado a lado.
- Use a aba de metodologia em artificialanalysis.ai/methodology/coding-agent-index para entender como os benchmarks foram construídos e ponderados.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## Metodologia do estudo

O estudo rodou GPT-6 Luna e GLM-5.3-Flash ao máximo de raciocínio, com o modelo fixo em cada harness. Os harnesses usaram seus configurações padrão ou as publicadas para o GLM-5.3-Flash.

Os custos refletem preços de API pay-per-token no momento do benchmark, incluindo descontos de cache e cobrança por escrita em cache. Não incluem infraestrutura, engenharia ou supervisão humana.

Fonte: <https://artificialanalysis.ai/methodology/coding-agent-index>

## Token usage e eficiência

O uso de tokens por tarefa varia bastante entre harnesses: com GPT-6 Luna, vai de cerca de 5,6 milhões no Pi a 27 milhões no Muse Code; com GLM-5.3-Flash, de cerca de 10 milhões no Mistral Vibe a 26 milhões no Devin CLI.

Essa diferença afeta diretamente o custo final, porque tokens de saída são cobrados separadamente e costumam pesar mais do que os de input. Modelos que produzem respostas longas ou raciocínio extenso pagam mais por tarefa, mesmo com preço unitário igual.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## Chamadas de ferramenta por harness

O número de chamadas de ferramenta varia muito entre harnesses. No Devin CLI, GPT-6 Luna faz de 71 a 296 chamadas dependendo do harness; no Muse Code, Kimi Code CLI e DeepSeek Harness têm subagentes responsáveis por parte relevante das chamadas.

Isso mostra que a arquitetura interna de cada harness influencia não só o resultado, mas também o esforço computacional da execução. Quanto mais delegação a subagentes, maior a complexidade do fluxo.

Fonte: <https://artificialanalysis.ai/agents/coding-agents>

## Além do vídeo

- O índice é composto por FrontierCode-AA 2.0, Terminal-Bench 4.1 e SWE-Atlas-QnA-AA, com peso igual entre os três.
- O custo medido é pay-per-token de API, incluindo precificação de cache, e não representa o custo total de operação em produção.
- No Codex, a mudança de estilo de raciocínio do GLM-5.3-Flash ocorre em 12 de 12 reexecuções da primeira etapa, sem instrução explícita no prompt.
- GPT-6 Luna tem seu pior desempenho justamente no harness do próprio criador, o Codex.
- GLM-5.3-Flash tem seu melhor custo-benefício no Mistral Vibe (US$ 0,38 por tarefa) e nota máxima de 37 nesse e no Kimi Code CLI.
- O Devin CLI é o harness mais caro do estudo: US$ 0,91 por tarefa com GLM-5.3-Flash e US$ 0,62 com GPT-6 Luna.
- Com GPT-6 Luna, o custo por tarefa varia de US$ 0,11 no Pi a US$ 0,62 no Muse Code.
- Nenhum harness está na fronteira de Pareto para os dois modelos simultaneamente — cada um tem seu conjunto ideal de pares modelo-harness.
- O uso de tokens por tarefa com GLM-5.3-Flash vai de cerca de 10 milhões no Mistral Vibe a 26 milhões no Devin CLI.
