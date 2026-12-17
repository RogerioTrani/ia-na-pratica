# Nemotron 3.5: a IA da NVIDIA que pontua em vez de escrever

_2026-12-17 · noticia_

A NVIDIA abriu o Nemotron 3.5 Decision, um modelo de decisão de 8 bilhões de parâmetros com pesos abertos, que não escreve resposta: você entrega situação, pergunta e opções e recebe uma probabilidade por opção. Depois de ler esta apostila você vai entender o que muda em relação a um modelo de chat, onde esse tipo de modelo encaixa num agente (filtro de segurança, escolha de ferramenta, roteamento, triagem), como ler os números de latência e de benchmarks sem se enganar, quais são os requisitos para rodar e como pós-treinar com as receitas abertas. Também ficam claros os limites — a confiança não é probabilidade calibrada de acerto, o modelo não substitui guardrails e há casos em que ele pontua baixo — e o passo a passo para testar no seu próprio fluxo.

## O fato

Em 15 de dezembro de 2026, a NVIDIA lançou o Nemotron 3.5 Decision, o primeiro modelo de decisão da empresa, disponível no Hugging Face e no NVIDIA API Catalog (build.nvidia.com). É um modelo aberto e personalizável de 8 bilhões de parâmetros — a ficha técnica registra 8,49B — com pesos liberados nos formatos NVFP4 (recomendado) e BF16.

Um modelo de decisão não escreve resposta. Você entrega uma situação, uma pergunta e uma lista de opções, e ele devolve uma probabilidade para cada opção, sem gerar nenhum texto. No exemplo que a própria NVIDIA usa, chega um ticket de uma loja em que o cliente não consegue pagar no checkout; a pergunta é se o ticket é urgente e as opções são sim e não. O modelo lê o ticket e a pergunta juntos e devolve 98% para o sim.

A licença é o OpenMDW License Agreement, versão 1.1, e a ficha técnica afirma que o modelo está pronto para uso comercial ou não comercial. A arquitetura é um Transformer denso Ministral 3 com atenção bidirecional, desenvolvido a partir do checkpoint nvidia/Nemotron-Labs-Diffusion-8B.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## Por que isso importa: as decisões pequenas de um agente

Todo passo de um agente de IA vem com pequenas decisões de julgamento: qual ferramenta usar nesta etapa, se esta ação é segura para rodar, se o trecho recuperado é realmente relevante, se o pedido deve ir para um modelo maior ou ser escalado para uma pessoa. Cada uma é uma escolha limitada, feita a partir de uma lista curta de opções, e elas se multiplicam a cada passo.

Se um modelo de linguagem grande tem que raciocinar e escrever por extenso cada uma dessas respostas, o agente fica mais lento e mais caro a cada decisão. Pedir a um modelo de chat "este ticket é urgente?" costuma devolver um parágrafo, e a sua aplicação então precisa extrair dali um sim ou um não, sem nenhum indication de quão certo o modelo estava.

Isso já deixou de ser especulação: modelos de decisão passaram de 20% de todas as requisições no OpenRouter entre meados de setembro e o fim de outubro de 2026. A categoria só tinha aparecido em meados de setembro e, em outubro, já atraía mais requisições do que qualquer outro tipo de modelo, exceto modelos de texto. O Nemotron 3.5 Decision é a resposta da NVIDIA a esse volume: chamadas de rotina, incluindo verificações de segurança antes de o agente agir, feitas rápido, com probabilidades que permitem passar as chamadas de baixa confiança para um modelo maior ou para uma pessoa.

Fonte: <https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/>

## Como funciona: estado, pergunta e opções

A requisição tem três partes. O estado é a evidência: um ticket de suporte, um documento, uma ação proposta pelo agente ou o trecho mais recente de um rastro de raciocínio; pode ser texto simples ou JSON. A pergunta é o que você quer decidido. As opções são a lista de escolhas possíveis: escolher entre uma lista, um sim ou não, ou uma nota numa rubrica ordenada.

O modelo lê tudo isso de uma vez e devolve uma probabilidade para cada opção, sem gerar texto. Na prática, a entrada é texto ou JSON e a saída é JSON com decisões, probabilidades e pontuações. Em uma única passagem por leitura, o modelo pontua as respostas candidatas em uma posição de leitura dedicada.

Imagine que você montou um agente que recebe mensagens de clientes e precisa decidir se cada uma exige atendimento humano. Em vez de pedir que um modelo grande escreva "sim" ou "não" e depois caçar essa palavra na resposta, você manda o estado (a mensagem), a pergunta ("esta mensagem deve ir para um humano?") e as opções (sim, não). O que volta é um número por opção, pronto para a sua aplicação comparar com o corte que você definir.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## Dois modos do mesmo modelo

O Nemotron 3.5 Decision responde às suas perguntas em dois modos, e você pode alternar entre eles. O modo de precisão (accuracy) é o padrão e é chamado de layout state_sees_own_question: cada leitura junta o estado com uma única pergunta da lista, então o modelo lê o estado junto com cada pergunta e consegue interpretar a evidência à luz do que está sendo perguntado. Isso compensa em entradas longas, em que o mesmo trecho pode importar de um jeito diferente conforme a pergunta.

O modo de vazão (throughput), chamado de layout state_sees_no_questions, faz o contrário: várias perguntas compartilham uma única leitura, com uma cópia do estado, e o estado attends só a si mesmo. Cada pergunta attends ao estado e ao seu próprio bloco. Como o estado é codificado uma vez, isso economiza tempo e cômputo quando você faz várias perguntas sobre a mesma entrada.

A ressalva é importante: porque o estado deixa de ver as perguntas, as previsões podem mudar e a acurácia pode cair, dependendo da tarefa. A própria ficha técnica manda comparar os dois layouts no seu workload antes de escolher. Não existe um vencedor geral aqui — existe o que funciona nas suas perguntas.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## Encaixe 1: um filtro na frente do agente

O uso mais direto é colocar o modelo na frente do seu agente. Se qualquer pessoa pode mandar um prompt para o seu sistema, a maioria é inofensiva, mas algumas são escritas para enganar o agente e fazê-lo fazer o que não deveria. O Nemotron 3.5 Decision lê cada prompt primeiro, decide se parece malicioso e segura os que parecem. Por ser pequeno e rápido, escala bem para muitos prompts.

Os usos de segurança descritos incluem verificar prompts de entrada contra tentativas de injeção e dados sensíveis, avaliar chamadas de ferramenta, mudanças de código ou saídas contra critérios definidos pela aplicação antes de rodarem, e monitorar o comportamento do agente ao longo de um fluxo.

Aqui está o limite que muda o seu critério: os julgamentos do modelo alimentam guardrails existentes, mas ele não substitui modelos dedicados de segurança ou guardrail. Quem aplica os limites e decide entre permitir, bloquear ou mandar para revisão humana é a sua aplicação, com os cortes que você definir.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## Encaixe 2: escolha de ferramenta e roteamento

Depois que o prompt passa, o agente tem dezenas de ferramentas ou ações possíveis: pesquisar na web, rodar código, consultar uma base. O modelo de decisão pode escolher a ferramenta certa em cada etapa, a partir das opções que a sua aplicação define. A aplicação é quem fornece ou gera os argumentos da ferramenta e quem executa a ação escolhida — o modelo só escolhe.

A mesma ideia vale para roteamento: enviar cada pedido a um modelo pequeno ou grande conforme a complexidade da consulta. A NVIDIA cita o NVIDIA NeMo Switchyard, que pode usar um modelo de decisão como o Nemotron 3.5 Decision como classificador que escolhe o modelo para cada tarefa.

Isso já aparece em produtos. A ServiceNow entrega essa combinação como parte do Arc, um agente pessoal seguro para empresas, construído com o ServiceNow Super Intelligence Control Tower e o NVIDIA OpenShell, casando cada tarefa com o modelo certo e roteando o trabalho para opções mais baratas em cada implantação; o Arc funciona com NVIDIA RTX Spark, usando o Switchyard para rotear tarefas para modelos locais quando possível. A Factory, que constrói agentes de código para o enterprise, testou o modelo dentro do seu agente de fronteira, o Droid, para selecionar ferramentas e skills e triar mensagens de chat de equipe.

Fonte: <https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/>

## Encaixe 3: triagem de documentos, tickets e alertas

O terceiro grande grupo de usos é a triagem: sobre o que é esta mensagem ou documento, ela segue as suas regras de negócio e para onde deve ir em seguida. É o tipo de decisão que hoje fica com gente analisando fila, e que vira número quando você escreve a regra no prompt.

O caso documentado é da SAP, que testou o modelo para decidir em um fluxo de fatura até pagamento. Com a regra de negócio escrita no prompt, ele respondeu corretamente 98,7% de 4.062 decisões retidas (held-out, ou seja, separadas para teste). Ele também detectou faturas duplicadas em quase 100% dos casos.

O que esse número significa e o que não significa: 98,7% é o acerto em um conjunto de decisões que o modelo não tinha visto durante o trabalho, com a regra dada no prompt e sem retreinar o modelo. Não é uma promessa de 98,7% em qualquer outro fluxo — o resultado depende da regra, das opções e do seu volume de casos.

Fonte: <https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/>

## O teste da Thoughtworks: segurança num fluxo de banco

![No teste da Thoughtworks, 0,48 segundo por mensagem contra 14,2 segundos do Lightning.](figuras/08-o-teste-da-thoughtworks-seguranca-num-fl.png)

_No teste da Thoughtworks, 0,48 segundo por mensagem contra 14,2 segundos do Lightning._

A Thoughtworks, consultoria global de tecnologia, rodou o modelo num benchmark de assistente bancário. Cada mensagem passou por duas caçadas: injeção de prompt escondida e dado sensível digitado pelo cliente.

O Nemotron 3.5 Decision achou mais injeções ocultas (59 de 66) e mais clientes digitando dados sensíveis (72 de 72) do que o Nemotron 3.5 Lightning raciocinando pelas mesmas verificações. No tempo, todas as verificações levaram 0,48 segundo por mensagem, contra 14,2 segundos do Lightning com raciocínio.

A comparação é direta porque os dois são modelos da mesma família NVIDIA: a pergunta não é "qual é melhor no geral", e sim "qual faz esta verificação específica mais rápido e com mais acerto". Para quem quer rodar uma checagem em cada turno de um agente, a diferença de 0,48 contra 14,2 segundos é o que torna o filtro viável em produção.

Outros testes citados no anúncio: a CrowdStrike fez fine-tune do modelo para triar detecções de cibersegurança e obteve 15% de melhora relativa de acurácia com cerca de um quinto do cômputo, em um conjunto de avaliação. A Harvey, plataforma de IA para serviços jurídicos e profissionais, testou em verificações de segurança jurídica e disse que o modelo "teve o menor número de falsos positivos entre os modelos que comparamos".

Fonte: <https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/>

## Os números

Os números abaixo vêm de duas leaderboards independentes e de benchmarks individuais. Eles usam métodos de pontuação diferentes entre si, então não devem ser comparados número a número: um diz posição em um índice, o outro diz acerto em uma tarefa específica.

- Mediana de latência do Decision Index: cerca de 18 ms por decisão em uma NVIDIA RTX PRO 6000 — a menor entre os modelos de 5 a 10 bilhões de parâmetros. Os modelos do mesmo tamanho que pontuam mais demoram mais por decisão, e os únicos mais rápidos no quadro são muito menores e pontuam bem menos.
- Decision Index 0.4.1, pontuação completa (NVFP4, modo throughput, 1 × NVIDIA RTX PRO 6000): 56,53. É a nota consolidada da leaderboard do Hugging Face para o checkpoint NVFP4 nesse modo.
- Decision Index 0.4.1, parte privada de testes das mesmas habilidades: 62,11 na escala pública, com peso de 60% na pontuação completa (valor reportado antes do reescalonamento: 62,44).
- Decision Index 0.4.1, parte privada de tarefas de domínios novos: 48,15 na escala pública, com peso de 40% (valor reportado antes do reescalonamento: 36,85). É a parte mais baixa da nota, e mede como o modelo se sair em áreas para as quais ele não foi calibrado.
- Decision Index público (índice público, sem peso na pontuação completa): 70,61.
- Artificial Analysis Decision Index v2.1 (NVFP4, modo throughput, endpoint hospedado pela DeepInfra): 66.
- Artificial Analysis, componentes do índice v2.1: When2Call 95 (95% de acurácia, Brier 0,04); EvalSafe-O*NET-AA 83 (76% de acurácia, Brier 0,14); AA-Symmetry v1.1 75 (48% de taxa de todos os acertos por permutação); AA-Paperclip 58 (40% de taxa de todos os acertos); AA-Omniscience-Decision v1.1 57 (11% de acurácia, 95% de não alucinação, Brier 0,27); HLE-MultiChoice v1.1 48 (0% de acurácia, 90% de não alucinação).
- Benchmarks individuais do índice público (valores × 100): PhishNChips 98,80 (acurácia em decisões de phishing); BFCL 98,05 (acurácia por caso exato, em ferramentas); CLINC150+OOS 96,68 (macro-F1); HellaSwag 94,51 (acurácia); BANKING77 91,53 (macro-F1); When2Call 91,48 (acurácia); MMLU-Pro 66,80 (acurácia); GPQA Diamond 46,43 (acurácia); HLE 13,17 (acurácia).
- No benchmark independente local.ai da EXO Labs, rodado em NVIDIA DGX Spark, o modelo fica na fronteira de velocidade e acurácia. O benchmark faz a média de quatro avaliações e cronometra cada tarefa de ponta a ponta no DGX Spark.
- Parceiros de acesso antecipado que pós-treinaram o modelo: Plurai subiu a própria pontuação de benchmark de decisão de 37,6% para 52,3%; a WRITER pós-treinou para criar o Palmyra Signal, seu modelo de decisão para pontuar leads e avaliar intenção, com melhora de 17 pontos na acurácia ao guiar agentes de marketing em pontuação de leads e próxima melhor ação.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## Ajuste fino: as receitas de pós-treino

Cada time desenha suas linhas de um jeito um pouco diferente: os seus rótulos, as suas rubricas, os seus cortes. Como o Nemotron 3.5 Decision é aberto, você pode pós-treinar o modelo com os seus próprios exemplos usando as receitas abertas no NVIDIA NeMo AutoModel e no PyTorch, e depois avaliar acurácia e latência nas suas tarefas.

Os ganhos documentados são de ajustes curtos, não de retreinamento longo. Na Docusign, uma execução curta de LoRA subiu o F1 de classificação de documentos de cerca de 66% para cerca de 82%. Em uma tarefa de avaliação separada, num benchmark jurídico, um fine-tune de cerca de três horas em uma GPU elevou a concordância com julgamentos de referência de cerca de 93% para cerca de 94%.

A ficha técnica descreve o caminho: carregar o checkpoint do Hugging Face com Transformers 5.23.0 ou posterior, PyTorch e uma GPU CUDA com espaço para cerca de 17 GB de pesos BF16 mais o overhead de inferência, usar o pipeline de decisão e trust_remote_code=True, e então afinar os pesos BF16 com a receita aberta de fine-tuning de decisão do NeMo AutoModel antes de avaliar no seu workload.

Fonte: <https://docs.nvidia.com/nemo/automodel/recipes-e2e-examples/nemotron-3-5-decision>

## Como começar a rodar

1. Baixar os pesos no Hugging Face, escolhendo o formato NVFP4 (recomendado) ou BF16. O resultado esperado é o checkpoint local, com cerca de 17 GB de pesos na versão BF16 mais o overhead de inferência.
2. Conferir o hardware antes de qualquer coisa: GPU NVIDIA Ampere ou mais nova, com compute capability 8.0 ou superior, e sistema operacional Linux. Sem isso, o modelo não roda.
3. Conferir o software: Transformers 5.23.0 ou posterior e PyTorch para carregar o checkpoint, usando o pipeline de decisão e trust_remote_code=True. O resultado esperado é a requisição de teste devolvendo JSON com decisões, probabilidades e pontuações.
4. Se não quiser hospedar nada, usar o modelo hospedado no OpenRouter ou no BLACKBOX.AI. O resultado esperado é chamar o modelo sem gerenciar GPU.
5. Se quiser implantar numa nuvem, as opções citadas são Amazon SageMaker JumpStart, Google Cloud (Gemini for business ou Google Kubernetes Engine) e Microsoft Foundry, além de provedores de inferência como Baseten, Crusoe, DeepInfra e Lambda.
6. Para servir em infraestrutura própria, usar NVIDIA NIM no NGC, ou executar localmente e em GPUs próprias com vLLM, SGLang ou llama.cpp. O resultado esperado é um endpoint seu, com controle sobre o modelo e os dados.
7. Definir os cortes na sua aplicação: acima de um valor o sistema age, abaixo de outro escala para um modelo maior ou para uma pessoa, e no meio vira fila. A aplicação é quem aplica os limites e quem impõe os resultados de permitir, bloquear ou revisão humana.
8. Depois de medir, decidir se vale pós-treinar com as receitas abertas do NeMo AutoModel ou do PyTorch e avaliar de novo acurácia e latência no seu workload.

Fonte: <https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/>

## Limites de entrada e o que cada runtime impõe

Os limites configurados no checkpoint são por leitura do modelo. Passar deles não gera um aviso suave: a entrada é rejeitada, não cortada. Isso importa no desenho do seu fluxo, porque um documento grande demais faz a requisição falhar em vez de perder pedaço.

Além do limite de tokens, há tetos de estrutura: até 256 opções candidatas por pergunta de escolha ou pontuação, até 1.024 opções somadas em uma leitura de estado compartilhado e até 512 perguntas por requisição. No layout padrão, cada leitura contém o estado e uma pergunta; no modo de estado compartilhado, o estado e todos os blocos de pergunta dividem uma leitura, e todos os tokens de estado, pergunta, opção e template contam contra o limite daquela leitura.

Os runtimes de inferência impõem limites menores que os do checkpoint. Nos exemplos citados na ficha técnica, o vLLM usa as flags abaixo e o SGLang usa as suas; e o atendimento HTTP do Transformers 5.23.0 limita as requisições a 26 opções por pergunta de escolha ou pontuação e 64 perguntas por requisição.

- Ativar a invariância de lote (batch invariance) no vLLM pode reduzir a vazão ou aumentar a latência, conforme GPU e carga.
- As pontuações publicadas foram medidas no checkpoint NVFP4 em modo throughput e não medem o desempenho em BF16; os resultados podem variar com a precisão e com o layout de atenção.

```
--max-model-len 32768 --max-num-batched-tokens 32768
--context-length 32768 --max-prefill-tokens 32768
```

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## O que muda para você

A mudança prática é que a decisão deixa de ser texto e passa a ser número — e número se corta. Você pega um julgamento que hoje passa por gente e escreve dois cortes. Acima de um valor o sistema age; abaixo de outro, escala para alguém. No meio, vira fila.

Imagine o fluxo de triagem de tickets de uma loja: o estado é o ticket, a pergunta é "é urgente?", as opções são sim e não. Um corte alto faz com que só tickets muito claros sejam tratados automaticamente e o resto vá para fila; um corte baixo automatiza mais e escala menos. O que você está ajustando não é o modelo, é o quanto de risco aceita deixar passar.

A recomendação de por onde começar é pela margem apertada, onde o número engana: os casos em que as duas opções ficam próximas e a confiança não distingue bem. É ali que a revisão humana precisa entrar, e é ali que você descobre se o seu corte está no lugar certo. Como os pesos são abertos, dá para testar no seu próprio fluxo antes de decidir.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## O que conferir antes de confiar

- A confiança que volta não é probabilidade calibrada de acerto: ela diz o quanto o modelo está firme na escolha, não o quanto pode estar certo. Tratar 98% como "98% de chance de acerto" é o erro mais comum com esse tipo de modelo.
- O modelo não substitui modelos dedicados de segurança ou guardrail. Os julgamentos alimentam o que você já tem; quem impõe permitir, bloquear ou revisão humana é a sua aplicação.
- Os resultados publicados foram medidos no checkpoint NVFP4 em modo throughput e não medem desempenho em BF16; podem variar com a precisão e com o layout de atenção.
- No modo de vazão, o compartilhamento do estado pode mudar as previsões e reduzir a acurácia dependendo da tarefa. Compare os dois layouts no seu workload antes de escolher.
- Os dois índices usam métodos de pontuação diferentes: o Decision Index e o Artificial Analysis Decision Index não são a mesma régua, e um número de um não se compara ao do outro.
- Os mantenedores da leaderboard excluíram um teste privado de novos domínios por evidência de sobreposição com dados de treino e reescalonaram os demais testes com os mesmos modelos de referência.
- O leaderboard sinaliza cautela em dois resultados do índice público: SGD/SGD-X inclui turnos de diálogo posteriores na entrada, e o prompt do RouterBench revela a rota preferida.
- Há tarefas em que o modelo pontua baixo no índice público: AA-Omniscience-Decision v1.1 com 11% de acurácia, AA-Paperclip com 40% de taxa de todos os acertos e HLE com 13,17 de acurácia. Ele é feito para decisões delimitadas, não para conhecimento amplo.
- A licença é o OpenMDW License Agreement, versão 1.1. Componentes citados na ficha têm licenças próprias: o checkpoint base Ministral-3-8B-Instruct-2512-BF16 é regido pela Apache License, versão 2.0, e o modelo foi desenvolvido a partir do Nemotron-Labs-Diffusion-8B, regido pela NVIDIA Nemotron Open Model License.
- Entradas acima de 131.072 tokens por leitura são rejeitadas, não cortadas: o desenho do seu fluxo tem de garantir que a entrada caiba no limite.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## Glossário

- Modelo de decisão: modelo que não gera texto; recebe uma situação, uma pergunta e uma lista de opções e devolve uma probabilidade por opção.
- Estado (state): a evidência que o modelo lê, como um ticket, um documento, uma ação proposta ou um trecho de raciocínio; pode ser texto simples ou JSON.
- Opções: a lista de escolhas possíveis de uma pergunta — escolher entre uma lista, um sim ou não, ou uma nota numa rubrica ordenada.
- Modo de precisão (accuracy mode): layout padrão em que cada leitura junta o estado com uma única pergunta, para interpretar a evidência à luz do que é perguntado.
- Modo de vazão (throughput mode): layout em que várias perguntas compartilham uma única leitura do estado, economizando tempo e cômputo.
- Atenção bidirecional: tipo de atenção em que cada posição do texto pode enxergar as posições anteriores e posteriores, em vez de só as anteriores.
- Latência mediana: o valor que fica exatamente no meio das medições, ou seja, metade das decisões é mais rápida e metade mais lenta; é menos sensível a picos do que a média.
- Compute capability: número que indica qual recurso de hardware uma GPU NVIDIA suporta; 8.0 ou superior corresponde à arquitetura Ampere e mais novas.
- NVFP4: formato de pesos comprimido, recomendado pela NVIDIA para este modelo; os benchmarks publicados foram medidos nele.
- BF16 (BFloat16): formato de 16 bits para pesos e cálculos, usado no checkpoint indicado pelo nome do arquivo na ficha técnica.
- LoRA: técnica de ajuste fino que treina um pequeno conjunto de pesos adicionais em vez de retreinar o modelo inteiro.
- F1: medida que combina precisão e revocação em uma classificação, resumida em um único número entre 0 e 1.
- Macro-F1: F1 calculado por categoria e depois promediado, dando o mesmo peso a categorias pequenas e grandes.
- Brier score: medida de quão longe as probabilidades anunciadas ficam do resultado real; quanto menor, melhor a estimativa de probabilidade.
- Decisão retida (held-out): caso separado de propósito para testar o modelo, sem ter entrado no trabalho de ajuste.
- Guardrail: camada dedicada de segurança que bloqueia ou permite ações; o modelo de decisão alimenta essa camada, mas não a substitui.
- Decision Index: leaderboard do Hugging Face que pontua modelos de decisão, com índice público, testes privados e pontuação completa.
- Pesos abertos: pesos do modelo liberados para download, o que permite rodar no seu hardware, ajustar e implantar por conta própria.

Fonte: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16>

## Para onde ir depois

O próximo passo é um, e ele cabe num fluxo pequeno: escolha um julgamento que hoje passa por gente, escreva a pergunta e as opções, e meça o que o modelo devolve antes de automatizar anything.

- Pegue um julgamento delimitado do seu dia — triar ticket, escolher ferramenta, detectar dado sensível — e escreva a pergunta e as opções exatamente como o seu processo as entende.
- Rode o modelo nesse caso com os dois layouts, o de precisão e o de vazão, e compare as previsões nas suas entradas reais antes de escolher um.
- Defina dois cortes e olhe a margem apertada, onde as opções empolam; esses são os casos que precisam de revisão humana.
- Se o resultado não bastar, faça o pós-treino com as receitas abertas do NeMo AutoModel ou do PyTorch e meça acurácia e latência de novo no seu workload.
- Leia a ficha técnica do checkpoint no Hugging Face antes de subir para produção: limites de tokens, limites de opções por pergunta e as flags que cada runtime impõe.

Fonte: <https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/>

## Além do vídeo

- Modelos de decisão já representavam mais de 20% de todas as requisições no OpenRouter entre meados de setembro e o fim de outubro de 2026, e a categoria só havia surgido em meados de setembro.
- No benchmark independente local.ai da EXO Labs, rodado em NVIDIA DGX Spark com média de quatro avaliações e cronometragem de ponta a ponta, o modelo fica na fronteira de velocidade e acurácia; o anúncio não dá valores numéricos desse teste.
- A arquitetura do modelo é um Transformer denso Ministral 3 com atenção bidirecional, com 8,49B de parâmetros, desenvolvido a partir do checkpoint nvidia/Nemotron-Labs-Diffusion-8B, e a inferência não usa decodificação iterativa por difusão.
- Detalhes dos números da Artificial Analysis Decision Index v2.1: When2Call 95 (95% de acurácia, Brier 0,04), EvalSafe-O*NET-AA 83 (76%, Brier 0,14), AA-Symmetry v1.1 75 (48% de acertos por permutação), AA-Paperclip 58 (40%), AA-Omniscience-Decision v1.1 57 (11% de acurácia, Brier 0,27) e HLE-MultiChoice v1.1 48 (0% de acurácia).
- Benchmarks individuais do índice público: PhishNChips 98,80, BFCL 98,05, CLINC150+OOS 96,68, HellaSwag 94,51, BANKING77 91,53, When2Call 91,48, MMLU-Pro 66,80, GPQA Diamond 46,43 e HLE 13,17.
- CrowdStrike fez fine-tune do modelo para triar detecções de cibersegurança e obteve 15% de melhora relativa de acurácia com cerca de um quinto do cômputo em um conjunto de avaliação.
- A Harvey, plataforma de IA para serviços jurídicos e profissionais, testou o modelo em verificações de segurança jurídica e disse que ele teve o menor número de falsos positivos entre os modelos comparados.
- Plurai pós-treinou o modelo no próprio benchmark de decisão e elevou a pontuação de 37,6% para 52,3%.
- A combinação com o NVIDIA NeMo Switchyard, que usa um modelo de decisão como classificador para escolher o modelo de cada tarefa, e a entrega disso pela ServiceNow no Arc com NVIDIA RTX Spark roteando tarefas para modelos locais quando possível.
- Os limites estruturais do checkpoint: até 256 opções por pergunta, até 1.024 opções somadas em leitura compartilhada e até 512 perguntas por requisição, além do teto do atendimento HTTP do Transformers 5.23.0 de 26 opções e 64 perguntas.
- As opções de implantação além do Hugging Face: hospedado no OpenRouter e no BLACKBOX.AI, implantação em Amazon SageMaker JumpStart, Google Cloud e Microsoft Foundry, execução em Baseten, Crusoe, DeepInfra, Lambda, servir com NVIDIA NIM no NGC ou rodar localmente com vLLM, SGLang ou llama.cpp.
- A ressalva de que ativar a invariância de lote no vLLM pode reduzir a vazão ou aumentar a latência, conforme GPU e carga, e a observação de que as pontuações publicadas não medem desempenho em BF16.
