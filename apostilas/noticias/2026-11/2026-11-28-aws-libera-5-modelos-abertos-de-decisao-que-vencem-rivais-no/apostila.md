# AWS libera 5 modelos abertos de decisão que vencem rivais no Bedrock

_2026-11-28 · noticia_

Em 23 de novembro de 2026, a AWS lançou o Strands Decider v2, uma família de cinco modelos abertos de decisão baseados no Gemma 4 e licenciados sob Apache 2.0. Esta apostila explica o que é um modelo de decisão e como ele difere de um LLM que gera texto. Também traz o que os benchmarks divulgados pela AWS mostram e o que eles não permitem concluir, e por que os pesos abertos importam mesmo com os modelos fora do Amazon Bedrock. Ao final, você saberá onde estão os pesos e o código, quais comandos usar e o que conferir antes de colocar um modelo desses num fluxo de agente.

## O fato

Em 23 de novembro de 2026, uma segunda-feira, a AWS lançou o Strands Decider v2, uma família de cinco modelos abertos de decisão. O lançamento vem sete semanas depois do primeiro Strands Decider, criado pelo Strands Labs, o braço experimental do Strands Agents SDK, o SDK de código aberto da AWS para agentes. Aquele primeiro modelo tinha 2 bilhões de parâmetros e era baseado no Qwen3.5, da Alibaba.

A versão 2 usa o Gemma 4, do Google, como base e já nasce em vários tamanhos. Eles começam em 2 bilhões de parâmetros (E2B) e vão até um modelo denso de 31 bilhões (31B). No meio ficam um modelo de 4 bilhões (E4B), um de 12 bilhões (12B) e um de mistura de especialistas chamado 26B-A4B. Todos saem sob a licença Apache 2.0.

Há um detalhe que desfaz uma suposição comum: os pesos são abertos, mas o Strands Decider ainda não está disponível no Amazon Bedrock, o serviço de inferência da AWS. Para usar os modelos hoje, você baixa os pesos e os roda por conta própria.

Fonte: <https://www.thenewstack.io/aws-launches-5-new-open-decision-models-for-ai-agents>

## Por que isso importa

Um agente de IA repete um ciclo: olha o estado da tarefa, decide o que fazer e executa. A etapa de decidir costuma ser entregue a um LLM grande, que gera texto para dizer o que escolheu. Isso funciona, mas cada decisão passa por um modelo pensado para escrever, e o custo e a espera crescem com o número de decisões.

Os modelos de decisão atacam justamente essa etapa. Eles não escrevem nada. Recebem o estado, uma pergunta e um conjunto fixo de respostas possíveis, e devolvem uma probabilidade para cada resposta. Como a saída é uma escolha entre opções conhecidas, o modelo pode ser pequeno e rápido, e a probabilidade mostra o quanto ele confia em cada opção.

Os pesos abertos mudam quem controla essa peça. Em vez de chamar um serviço hospedado a cada decisão, você pode baixar o modelo e executá-lo onde preferir. O próprio anúncio da AWS descreve os modelos como do tipo "Sistema 1", que escolhem entre até 255 opções devolvendo probabilidades calibradas em uma única passagem, sem gerar texto.

Fonte: <https://strandsagents.com/blog/introducing-strands-decider-v2/>

## Como um modelo de decisão funciona

![O modelo recebe estado, pergunta e respostas fixas e devolve uma probabilidade para cada.](figuras/03-como-um-modelo-de-decisao-funciona.png)

_O modelo recebe estado, pergunta e respostas fixas e devolve uma probabilidade para cada._

O modelo recebe três coisas: um estado (por exemplo, um ticket de suporte ou o registro de passos de um agente), uma pergunta sobre esse estado e uma lista fechada de respostas possíveis. A saída é uma probabilidade para cada resposta da lista.

Exemplo: imagine que um agente precise classificar um ticket de suporte. O estado é o texto do ticket, a pergunta é qual a categoria dele, e as respostas possíveis são as categorias que a sua equipe definiu. O modelo devolve um número para cada categoria, e o seu código escolhe a de maior probabilidade ou, se nenhuma for confiável o bastante, manda o caso para um modelo maior ou para uma pessoa.

Essa última parte é o que o AWS chama de uso em fluxos híbridos. Marc Brooker, VP e Distinguished Engineer da AWS que iniciou o projeto, descreve os decisores como uma ferramenta para montar fluxos que são em sua maioria determinísticos com uma etapa de decisão, ou em sua maioria agênticos, usando os decisores nas rotas fáceis para reduzir custo e latência.

Fonte: <https://www.thenewstack.io/aws-launches-5-new-open-decision-models-for-ai-agents>

## Os cinco modelos e onde estão

A família tem cinco tamanhos: E2B, E4B, 12B, 26B-A4B e 31B. O 31B é um modelo denso, em que todos os parâmetros trabalham em cada decisão. O 26B-A4B é de mistura de especialistas, em que só uma parte dos parâmetros é ativada por vez. Todos usam o Gemma 4 como base e a licença Apache 2.0.

Os pesos ficam na organização StrandsAgents no Hugging Face. O código e a interface de linha de comando ficam no repositório strands-labs/strands-decider, no GitHub. A documentação oficial está em strandsagents.com/decider e o anúncio da AWS está no blog do Strands Agents.

- Organização com os pesos: https://huggingface.co/StrandsAgents
- E2B: https://huggingface.co/StrandsAgents/strands-decider-E2B-gemma4-v2-2611
- E4B: https://huggingface.co/StrandsAgents/strands-decider-E4B-gemma4-v2-2611
- 12B: https://huggingface.co/StrandsAgents/strands-decider-12B-gemma4-v2-2611
- 26B-A4B: https://huggingface.co/StrandsAgents/strands-decider-26B-A4B-gemma4-v2-2611
- 31B: https://huggingface.co/StrandsAgents/strands-decider-31B-gemma4-v2-2611
- Código: https://github.com/strands-labs/strands-decider
- Documentação: https://strandsagents.com/decider/

Fonte: <https://huggingface.co/StrandsAgents>

## Atenção bidirecional: a mudança de arquitetura

A maioria dos LLMs usa atenção causal: cada token enxerga apenas os tokens que vieram antes dele. Esse formato é necessário para gerar texto, porque o modelo escreve uma palavra de cada vez. Como um modelo de decisão nunca gera texto, a equipe do Strands deixou cada token do estado enxergar o estado inteiro, nas duas direções.

Uma consequência prática é que as perguntas podem reaproveitar o estado já codificado. Segundo a reportagem, perguntar 20 coisas sobre um mesmo registro de agente custa pouco mais do que fazer uma única pergunta.

Quanto ao motivo de funcionar melhor, Brooker diz ter algumas teorias, mas não ter certeza. A equipe testou as duas abordagens em um conjunto variado de dados e uma delas ganhou. Ele sugere que a arquitetura mais tradicional do Gemma pode ter contribuído para os resultados.

Fonte: <https://www.thenewstack.io/aws-launches-5-new-open-decision-models-for-ai-agents>

## Os números dos benchmarks

![Média do 31B em seis benchmarks públicos de texto: 82,1 contra 79,4 do Gemini Decision 1.](figuras/06-os-numeros-dos-benchmarks.png)

_Média do 31B em seis benchmarks públicos de texto: 82,1 contra 79,4 do Gemini Decision 1._

Todos os números abaixo vêm de benchmarks divulgados pela AWS. Eles servem para comparar modelos entre si, mas não substituem um teste com os seus próprios dados. O próprio Brooker acha que os benchmarks estão "um pouco saturados" e servem sobretudo para decidir se um modelo de 4 bilhões de parâmetros basta para uma carga de trabalho.

- 82,1: média do 31B em seis benchmarks públicos de texto, à frente de todos os rivais testados pela AWS, incluindo o Gemini Decision 1 do Google, com 79,4. Isso vale para a média; o 31B perde em três dos seis benchmarks.
- 93,1 contra 92,2: o 31B tem a maior nota no JevBench, à frente do Gemini. Ele perde para o Perplexity Decider v1.3 no PubMedQA e no When2Call, e para o d3-ultra aberto do vLLM Semantic Router em um teste baseado em legendas de cartuns da New Yorker.
- 79,9: média do 26B-A4B, pouco acima do Gemini Decision 1. O modelo E4B foi de 62,7 na v1 para 74,4 na v2.
- 90,1 no Mind2Web Multimodal e 70,2 no Video-MME: notas do 31B em tarefas de imagem e vídeo, que a AWS não reportou para a v1. Em ambas ele fica um pouco atrás do modelo da Perplexity.
- 0,027: erro de calibração do 31B v2, contra 0,062 da v1. Calibração mede o quanto a confiança do modelo combina com a frequência real de acertos, e quanto menor, melhor. Só o Gemini Decision 1 fica melhor, com 0,025. O Jev 1.14 marca 0,062 e o Microsoft-Decision-1, 0,066.
- 71,5 contra 57,1 contra 48,8: no anúncio oficial da AWS, nos benchmarks da suíte Decision Index 0.3 e de roteamento e seleção de ferramentas, o Strands Decider v2 31B atinge 71,5 pontos de acurácia de decisão. O v2 E2B marca 57,1 e o v1 26B-A4B, 48,8. Não dá para comparar esses números com as médias de 82,1 ou 79,9, porque são suítes diferentes.
- 94% a 44%: em roteamento híbrido, o Decider v2 mantém 94% da taxa de conclusão de tarefas do Claude Sonnet com 44% do custo. É um resultado de roteamento, em que o decisor escolhe quando acionar modelos maiores. Não significa que um modelo de decisão substitui um LLM completo em todas as tarefas.

Fonte: <https://strandsagents.com/blog/introducing-strands-decider-v2/>

## Uso dentro da Amazon

![Rotulagem de tickets: tempo e custo com o Claude Sonnet 4.6 e com o E4B da v1.](figuras/07-uso-dentro-da-amazon.png)

_Rotulagem de tickets: tempo e custo com o Claude Sonnet 4.6 e com o E4B da v1._

A AWS relata um caso interno. Engenheiros de um sistema interno de tickets trocaram o Claude Sonnet 4.6 pelo modelo E4B da v1 para rotular tickets. O tempo médio por chamada caiu de 4.215 milissegundos para 897 milissegundos, e a AWS estima que o custo, a preços de lista, caiu de cerca de US$ 22.200 para cerca de US$ 500 por milhão de tickets.

O limite desse número é que a equipe não publicou dados de acurácia. Ele mostra velocidade e custo de uma tarefa de rotulagem com a v1, e não prova que a qualidade se manteve igual.

A AWS também diz que a v2 reduziu custos ao rotear pedidos entre o Claude Haiku 5.5 e o Sonnet 5.5. Isso desloca gasto de modelos da Anthropic que a própria AWS vende pelo Amazon Bedrock, o que faz do caso um exemplo do padrão de roteamento híbrido descrito antes.

Fonte: <https://www.thenewstack.io/aws-launches-5-new-open-decision-models-for-ai-agents>

## O que muda para você

A mudança mais concreta é a possibilidade de tirar a etapa de decisão do serviço hospedado e rodá-la com pesos que você controla. Com pesos abertos é possível inspecionar o modelo, rodá-lo onde preferir e, sob a licença Apache 2.0, usá-lo em projetos comerciais.

Exemplo: imagine que você tem um fluxo em que quase tudo é determinístico e só uma etapa exige julgamento, como escolher a fila de atendimento de um ticket. Nessa etapa você pode colocar um modelo Decider com a lista de filas como respostas possíveis. Se a probabilidade devolvida for baixa, o fluxo encaminha o caso a um modelo maior. É o desenho de roteamento híbrido que a AWS descreve.

Tamanho importa na escolha. Os menores (E2B e E4B) são os candidatos para latência e custo baixos, e o 31B é o que lidera a média dos benchmarks de texto. O caminho seguro é testar dois ou três tamanhos nos seus dados e comparar acurácia e calibração antes de decidir.

Fonte: <https://github.com/strands-labs/strands-decider>

## O que fazer hoje

1. Abra o repositório https://github.com/strands-labs/strands-decider e leia o README. Resultado esperado: você sabe quais são os requisitos e as opções de uso antes de instalar.
2. Instale o pacote no terminal com o comando pip install strands-decider. Resultado esperado: a instalação termina sem erros e o comando strands-decider fica disponível.
3. Peça uma decisão direto no terminal com strands-decider ask. Resultado esperado: o modelo devolve a decisão para a pergunta e as opções que você informar, conforme descrito no README.
4. Para expor o modelo a outros programas, suba um servidor HTTP local com strands-decider serve. Resultado esperado: o servidor fica em execução na sua máquina e pode ser chamado pelo seu agente.
5. Se preferir trabalhar com o código-fonte, clone o repositório com git clone https://github.com/strands-labs/strands-decider. Resultado esperado: a pasta strands-decider é criada com o código do projeto.
6. Escolha um dos pesos na organização StrandsAgents no Hugging Face e compare pelo menos dois tamanhos numa tarefa sua. Resultado esperado: você tem uma comparação própria de acurácia e velocidade, em vez de depender só dos benchmarks da AWS.

```
pip install strands-decider
strands-decider ask
strands-decider serve
git clone https://github.com/strands-labs/strands-decider
```

Fonte: <https://github.com/strands-labs/strands-decider>

## O que conferir

- Os benchmarks são divulgados pela AWS. Teste nos seus dados antes de confiar neles em produção.
- A média de 82,1 do 31B esconde derrotas: ele perde em três de seis benchmarks de texto e fica um pouco atrás do modelo da Perplexity no Mind2Web Multimodal e no Video-MME.
- O Gemini Decision 1 ainda tem o menor erro de calibração (0,025 contra 0,027 do 31B). Se a confiança do modelo for decidir quando escalar para um humano, meça a calibração no seu caso.
- O caso interno da Amazon mostra tempo e custo, mas a equipe não publicou números de acurácia.
- O número de 94% da taxa de conclusão a 44% do custo vale para roteamento híbrido com o Claude Sonnet. Não o leia como substituição de LLMs completos em todas as tarefas.
- Os modelos não estão no Amazon Bedrock por enquanto. A reportagem lembra que a conferência re:Invent da AWS acontecia uma semana depois e que novidades sobre o Bedrock podem aparecer lá, mas isso não é uma promessa da AWS.
- Use só o repositório strands-labs/strands-decider e a organização StrandsAgents como fontes de código e pesos. Endereços parecidos, como um repositório aws-strands/strands-decider-v2, não são o endereço oficial.

Fonte: <https://strandsagents.com/blog/introducing-strands-decider-v2/>

## Glossário

- Modelo de decisão: modelo que não gera texto. Recebe um estado, uma pergunta e opções fixas e devolve uma probabilidade para cada opção.
- Pesos abertos: os parâmetros treinados do modelo estão disponíveis para download, e você pode rodá-lo na sua própria infraestrutura.
- Apache 2.0: licença de código aberto sob a qual os cinco modelos são distribuídos.
- Gemma 4: família de modelos do Google usada como base do Strands Decider v2.
- Mistura de especialistas (MoE): arquitetura em que só parte dos parâmetros é ativada em cada uso. O 26B-A4B é desse tipo.
- Modelo denso: modelo em que todos os parâmetros trabalham em cada uso. O 31B é desse tipo.
- Atenção causal: cada token enxerga só os anteriores. É o padrão para gerar texto.
- Atenção bidirecional: cada token enxerga todo o estado, nas duas direções. É o que o Strands Decider v2 usa.
- Calibração: o quanto a confiança do modelo combina com a frequência real de acertos. O erro de calibração é menor quanto melhor.
- Roteamento híbrido: fluxo em que um modelo pequeno decide quando acionar um modelo maior.
- Amazon Bedrock: serviço de inferência da AWS. O Strands Decider v2 ainda não está disponível nele.
- Strands Agents SDK: SDK de código aberto da AWS para agentes, ao qual o Strands Labs está ligado.

## Para onde ir depois

O próximo passo é medir. Escolha uma decisão real do seu fluxo, como rotular tickets ou escolher uma ferramenta, defina a lista fechada de respostas e rode dois tamanhos do Strands Decider sobre os mesmos exemplos. Compare acurácia, tempo por chamada e se as probabilidades devolvidas combinam com os acertos.

Depois, leia a documentação oficial em strandsagents.com/decider e o anúncio da AWS para entender as opções de uso e os resultados que a AWS publicou. Acompanhe também as novidades sobre o Amazon Bedrock, porque a disponibilidade lá pode mudar a forma de operar esses modelos.

- Praticar: monte uma lista fechada de respostas para uma decisão do seu fluxo e teste os tamanhos E4B e 31B.
- Ler: https://strandsagents.com/decider/
- Ler: https://strandsagents.com/blog/introducing-strands-decider-v2/
- Explorar: https://github.com/strands-labs/strands-decider

Fonte: <https://strandsagents.com/decider/>

## Além do vídeo

- O primeiro Strands Decider tinha 2 bilhões de parâmetros, era baseado no Qwen3.5 e saiu sete semanas antes da v2.
- O erro de calibração do Gemini Decision 1 (0,025) continua menor que o do 31B v2 (0,027).
- O 31B perde para o Perplexity Decider v1.3 no PubMedQA e no When2Call, e para o d3-ultra do vLLM Semantic Router no teste de legendas de cartuns da New Yorker.
- Nas tarefas de imagem e vídeo (Mind2Web Multimodal 90,1 e Video-MME 70,2), o 31B fica um pouco atrás do modelo da Perplexity.
- O E4B subiu de 62,7 na v1 para 74,4 na v2, e o 26B-A4B tem média de 79,9.
- A atenção bidirecional permite reaproveitar o estado codificado, e fazer 20 perguntas sobre um mesmo registro custa pouco mais do que fazer uma.
- No caso interno da Amazon, o tempo por chamada caiu de 4.215 ms para 897 ms e o custo estimado, de cerca de US$ 22.200 para cerca de US$ 500 por milhão de tickets, sem acurácia publicada.
- A AWS reduziu custos da v2 com roteamento entre o Claude Haiku 5.5 e o Sonnet 5.5.
- A observação de Marc Brooker de que os benchmarks estão um pouco saturados e servem mais para decidir se um modelo de 4 bilhões de parâmetros basta.
- O Strands Decider ainda não está no Amazon Bedrock, e a re:Invent acontece uma semana depois do lançamento.
