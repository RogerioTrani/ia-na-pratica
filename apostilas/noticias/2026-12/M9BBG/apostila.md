# Seu DeepSeek pode rodar inteiro em 2 Framework Desktop

_2026-12-29 · noticia_

A Framework apresentou em 22/12/2026 uma proposta para unir dois Framework Desktop de 192 GB por USB4 e levar os pesos principais do DeepSeek-V4.1-Flash à precisão original, sem a quantização adicional de dois bits usada em uma máquina só. Ao ler, você vai entender o que cabe em 192 GB, por que cerca de 307 GB de pesos e os cerca de 77 GB restantes não contam a história inteira e como memória unificada, KV cache, módulos auxiliares e comunicação entre máquinas afetam a montagem. Você também vai aprender o que o DeepSeek-V4.1-Flash realmente é: um modelo multimodal MoE com 552 bilhões de parâmetros no backbone e janela de até 1 milhão de tokens. Na prática, saberá montar uma comparação honesta entre um Desktop com pesos a dois bits e dois Desktops com os pesos principais na precisão original, medindo custo, latência, vazão e qualidade sem tomar cenário proposto por resultado comprovado.

## O fato

Em 22 de dezembro de 2026, a Framework publicou o anúncio "Clustering Two Framework Desktops for Local AI over USB4", cujo endereço oficial explica como reunir dois Framework Desktop de 192 GB por USB4 para rodar modelos maiores, como o DeepSeek V4.1 Flash. A proposta é distribuir os pesos principais entre duas máquinas de mesa para executar esses pesos na precisão original, sem a quantização adicional de dois bits. Não se trata de uma promessa de que todos os módulos do modelo ficam simultaneamente residentes na memória, nem de uma garantia de execução comprovada no contexto máximo de 1 milhão de tokens.

O anúncio parte de um passo anterior da própria Framework: um único Framework Desktop com Gorgon Halo e 192 GB de memória unificada já consegue rodar modelos muito grandes, incluindo o DeepSeek V4.1 Flash, descrito pela empresa como um dos modelos de pesos abertos mais capazes para programação e tarefas agênticas. A novidade é somar capacidade por meio de duas máquinas ligadas entre si, em vez de depender exclusivamente de um computador maior. Ainda assim, a expectativa de obter respostas de melhor qualidade com os pesos principais na precisão original é uma hipótese a testar, não um resultado medido na dupla.

Fonte: <https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4>

## Por que isso importa: pesos, quantização e memória unificada

![A quantização representa os pesos com menos bits e reduz a memória necessária.](figuras/02-por-que-isso-importa-pesos-quantizacao-e.png)

_A quantização representa os pesos com menos bits e reduz a memória necessária._

Pesos são os valores numéricos aprendidos durante o treinamento e usados pelo modelo para transformar entrada em saída. Quantizar é representar esses pesos com menos bits. Em vez de manter cada número no formato de precisão original, a quantização usa uma representação mais compacta, reduzindo a memória necessária. O efeito colateral possível é a perda de informação numérica: por isso, reduzir a quantização ou removê-la costuma ser apresentado como caminho para buscar mais qualidade, mas o ganho concreto depende do modelo, da tarefa e da execução.

A memória unificada é outra peça central da proposta. No Framework Desktop, a memória é compartilhada entre a CPU e a GPU integrada, em vez de ficar isolada em uma placa de vídeo separada. Para IA local, esse acréscimo permite manter modelos maiores carregados na memória de uma máquina, em vez de ler pesos de um SSD ou distribuir a execução entre vários computadores.

Mesmo com 192 GB, uma única máquina encontra um limite quando o objetivo deixa de ser comprimir os pesos principais. A Framework chama a quantização a dois bits de um bom compromisso entre qualidade e uso de memória. O convite do anúncio é justamente perguntar o que acontece quando esse compromisso deixa de ser necessário para os pesos principais.

Fonte: <https://frame.work/blog/what-192gb-changes-for-local-ai-on-the-framework-desktop>

## O que já cabe em um Desktop de 192 GB

De acordo com a Framework, os pesos principais do DeepSeek V4.1 Flash cabem nos 192 GB de memória unificada de um único Desktop quando são usados com quantização de dois bits. Essa é a afirmação central sobre o encaixe em uma máquina só: ela trata especificamente dos pesos principais, não de uma demonstração de que cada módulo auxiliar, toda estrutura de visão e todo o cache permaneçam simultaneamente alocados sem nenhuma estratégia adicional de carregamento.

A própria Framework qualifica esse arranjo como um compromisso entre qualidade e memória. O ponto importante para quem avalia IA local é não transformar esse compromisso em um placar de desempenho: o anúncio não apresenta ali uma bateria comparativa que meça quanto da resposta se perde por causa da quantização a dois bits. O que existe de concreto é o ponto de partida, uma máquina de 192 GB comporta os pesos principais comprimidos, e a motivação para abrir mão dessa compressão adicional na montagem com dois equipamentos.

A expressão precisão original também pede precisão conceitual. Aqui ela significa rodar os pesos principais sem a quantização adicional de dois bits. Ela não deve ser lida como promessa de formato inteiramente sem compressão ou de número inteiro: a implementação de referência do modelo já trabalha com tipos de tensores de precisão reduzida, e a ficha do modelo lista formatos como BF16, F32 e F8_E4M3 entre os tipos de tensor do repositório.

Fonte: <https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4>

## O modelo por trás da conta: backbone, especialistas e contexto

O DeepSeek-V4.1-Flash foi apresentado oficialmente pela DeepSeek em 10 de setembro de 2026. Sua ficha no Hugging Face o descreve como um modelo multimodal Mixture-of-Experts (MoE) com 552 bilhões de parâmetros no backbone e suporte a contextos de até 1 milhão de tokens. Ele processa nativamente imagens e texto e gera texto de forma autoregressiva, isto é, produzindo a saída token a token. Token é a unidade mínima de texto que o modelo processa; na leitura e na geração, a conversa ocupa estruturas de memória próprias, o que explica por que a conta de RAM não pode parar no tamanho dos pesos.

Backbone é o corpo principal da rede, não a soma obrigatória de todos os módulos do checkpoint publicado. Por isso, 552 bilhões não devem ser lidos como contagem completa de todos os componentes. A ficha oficial informa, por exemplo, uma memória condicional chamada Engram com 196 bilhões de parâmetros, acessada de forma esparsa por consulta baseada em tokens, além de um codificador de visão próprio, o DeepSeek-ViT, e um projetor MLP de duas camadas que converte imagens em embeddings visuais.

A arquitetura é Causal Encoder-Decoder (CED), organizada em 40 camadas de Transformer: 20 formam um codificador causal e 20 formam o decodificador. No MoE, cada camada tem 1 especialista compartilhado e 384 especialistas roteados, dos quais 6 especialistas roteados são ativados por token. Essa ativação seletiva ajuda a explicar a lógica de esparsidade: o modelo pode ter centenas de bilhões de parâmetros na estrutura principal sem usar todos eles igualmente a cada token.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Por que a memória não termina nos pesos: o papel do KV cache

KV cache é a memória que o mecanismo de atenção guarda sobre os tokens já processados para não recalcular tudo a cada novo passo. Ele é essencial para manter a coerência de respostas e conversas longas, mas cresce à medida que mais da janela de contexto é utilizada. No DeepSeek-V4.1-Flash, a janela chega a 1 milhão de tokens, e a própria Framework aponta a necessidade de espaço para o KV cache além dos cerca de 307 GB dos pesos principais.

A arquitetura do V4.1-Flash foi desenhada especificamente para reduzir essa pegada. No CED, o KV cache global do decodificador é projetado a partir dos estados ocultos finais do codificador, em vez de ser derivado separadamente dos estados de cada camada do decodificador. A técnica Compressed Sparse Attention 2 (CSA2) atribui a cada camada de atenção um de três modos estáticos, Full, Reindex ou Reuse, para compartilhar KV principal e índices entre camadas. A ficha também combina essas escolhas com KV cache principal em FP4 e com o SWA Bounded Replay, que reconstrói estados de atenção local deslizante reaplicando apenas os tokens mais recentes em vez de manter tudo persistido em SSD.

Esses mecanismos mostram por que consumo de cache não é uma constante única e não se resume à primeira conta de subtração. Eles reduzem o tamanho da representação do cache, mas não eliminam a necessidade de memória para o sistema operacional, o runtime de execução, módulos auxiliares e comunicação. Suportar uma janela de até 1 milhão de tokens é uma capacidade declarada do modelo; não comprova, por si só, que a dupla de Desktops execute bem qualquer tarefa nesse limite.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Os números

![Compara os 192 GB de cada Desktop com os cerca de 307 GB dos pesos principais.](figuras/06-os-numeros.png)

_Compara os 192 GB de cada Desktop com os cerca de 307 GB dos pesos principais._

- 192 GB: capacidade de memória unificada de cada Framework Desktop na configuração usada pela proposta; é nela que os pesos principais a dois bits já cabem segundo a Framework.
- 192 + 192 = 384 GB: soma nominal das duas memórias unificadas; são dois espaços de 192 GB pertencentes a sistemas distintos, não um único banco de memória de 384 GB.
- Cerca de 307 GB: Estimativa da Framework para os pesos principais na precisão original, sem a quantização adicional de dois bits; o valor não inclui todos os componentes do modelo, o KV cache nem as demandas de execução.
- 384 - 307 ≈ 77 GB: diferença aritmética entre a soma nominal e os pesos principais, assumindo a mesma base decimal; representa uma margem teórica de contabilidade, não memória livre e garantida para o cache.
- 552 bilhões de parâmetros: tamanho do backbone MoE do DeepSeek-V4.1-Flash; não é a contagem total de todos os módulos do checkpoint, nem significa que todos sejam ativados igualmente para cada token.
- Até 1 milhão de tokens: Capacidade máxima declarada da janela de contexto do modelo; quanto mais dela for usada, maior tende a ser a pressão sobre o cache e a memória.
- 384 especialistas roteados por camada MoE, com 6 ativados por token, mais 1 especialista compartilhado: mostra como a arquitetura distribui a computação sem acionar o conjunto inteiro de especialistas a cada passo.

Fonte: <https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4>

## O passo documentado: USB4 entre dois Desktops

A ligação por USB4 permite que os dois Desktops de 192 GB conversem entre si. Essa comunicação é o que torna possível dividir o trabalho e os pesos principais entre duas máquinas de mesa. Mas a conexão não funde os computadores: ela não transforma os dois em uma única GPU e não cria um banco único e contínuo de memória RAM. Na prática, continua havendo duas memórias locais em dois sistemas separados, e a execução precisa lidar com essa fronteira.

Há instruções na pasta de inferência para converter pesos e rodar a inferência localmente. Isso é diferente de uma certificação específica para a combinação de hardware AMD e transporte USB4 descrita pela proposta. Nada disso, sozinho, comprova uma vazão, uma latência ou uma execução integral do checkpoint com todos os tensores simultaneamente residentes na dupla.

O ponto em aberto mais importante é o runtime, ou seja, a camada de software que carrega os pesos, agenda os cálculos e coordena a comunicação. É o runtime que define como o modelo é repartido entre as máquinas e onde ficam os módulos auxiliares. Por isso, a montagem deve ser tratada como uma possibilidade concreta de configurar e avaliar, e não como receita de produção já validada de ponta a ponta.

Fonte: <https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4>

## Como os testes oficiais leem desempenho

![Resultados no Terminal-Bench 2.1: 90,6 do V4.1-Flash contra 87,9 e 82,7.](figuras/08-como-os-testes-oficiais-leem-desempenho.png)

_Resultados no Terminal-Bench 2.1: 90,6 do V4.1-Flash contra 87,9 e 82,7._

Exemplo: A ficha oficial do DeepSeek-V4.1-Flash mostra por que um número de benchmark precisa vir acompanhado de contexto. Nos resultados do modelo instruct com esforço de raciocínio máximo, o V4.1-Flash marcou 90,6 no Terminal-Bench 2.1, contra 87,9 do DeepSeek-V4-Pro e 82,7 do V4-Flash. No DeepSWE v1.1, marcou 74,2 contra 62,7 do V4-Pro e 54,4 do V4-Flash. No MathArena Apex, marcou 65,6 contra 58,6 do V4-Flash.

Esses valores medem o modelo nas condições declaradas, não uma dupla de Framework Desktop rodando na precisão original. Nos testes instruct, a DeepSeek usou esforço de raciocínio máximo, temperatura 1,0 e top_p 0,95. Para benchmarks de agentes de código, o contexto declarado foi de 1 milhão de tokens, e o resultado muda conforme o scaffold, a estrutura de agente que organiza prompts, ferramentas e passos. No próprio DeepSWE v1.1, a ficha mostra 69,8 com Claude Code e 74,2 com mini-SWE ou com o modo mínimo do DeepSeek Harness.

A leitura correta é comparar dentro do mesmo protocolo. A ficha também registra que, nos testes de modelo base feitos em seu framework interno, diferenças de até 0,3 ponto são consideradas equivalentes. E o controle do esforço de raciocínio, que vai de 1 a 100 no modelo instruct, troca custo de inferência por precisão: comparar duas execuções com esforços diferentes introduz uma variável que não tem relação com o hardware.

```
reasoning_effort=100
```

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Uma referência externa: usar pela API da DeepSeek

Para comparar a qualidade de um serviço local com um ponto de referência já operado pela DeepSeek, o modelo está disponível na API oficial sob o identificador deepseek-flash, com suporte multimodal nativo. Os modelos V4-Flash e V4-Flash-Vision-Exp foram aposentados; por compatibilidade, os identificadores antigos deepseek-v4-flash e deepseek-v4-flash-vision-exp passam temporariamente a encaminhar requisições para o V4.1-Flash. Desde as 04:00 UTC de 14 de setembro de 2026, as requisições para deepseek-v4-pro também passaram a ser encaminhadas ao V4.1-Flash com as tarifas do V4.1-Flash, até o lançamento do V4.1-Pro.

O preço da API usa esquema de horário de pico e fora de pico: a tarifa fora de pico é 50% da tarifa de pico. Os novos preços entraram em vigor às 04:00 UTC de 10 de setembro de 2026. Para cargas flexíveis, agendar execuções fora de pico é uma forma direta de reduzir custo, algo que não se aplica da mesma maneira a quem roda tudo na própria máquina, mas paga em hardware, energia e tempo de montagem.

Quem for integrar o modelo também precisa cuidar do formato do prompt. O repositório informa que não inclui um template Jinja de chat; em vez disso, oferece a implementação de referência em Python encoding.py, com testes para conversas, ferramentas, modo de pensamento e imagens. Para produção, há também a biblioteca deepseek-recipe, escrita em Rust com bindings Python, que converte requisições de APIs compatíveis para o formato do DeepSeek e faz o parse da saída. Execução do modelo, ferramentas e transporte HTTP continuam sendo responsabilidade de quem integra. Para inferência local, a pasta inference do repositório traz as instruções oficiais de conversão de pesos e execução.

```
deepseek-flash
```

Fonte: <https://www.deepseek.com/en/news/deepseek-v4-1-flash/>

## O que muda para você

Para quem quer rodar IA local, a proposta amplia o leque de configurações possíveis: em vez de esperar uma única máquina maior, você pode pensar em distribuir os pesos principais entre dois equipamentos de mesa conectados por USB4. Um Desktop de 192 GB continua sendo o ponto de entrada com os pesos a dois bits; a dupla abre espaço para testar os pesos principais sem essa compressão adicional e para explorar contextos maiores, desde que se aceite medir o resultado em vez de presumi-lo.

Exemplo: Imagine que a tarefa mais repetida da sua semana seja revisar um relatório técnico longo e apontar inconsistências. Você roda essa mesma tarefa com o cenário de um Desktop e pesos a dois bits e, depois, com o cenário de dois Desktops ligados por USB4 e pesos principais na precisão original. O que interessa avaliar não é se a primeira frase parece mais elegante, mas se a resposta longa inteira sustenta os achados, evita contradições e acerta as referências ao longo do texto. Se o custo e o tempo por resposta subirem sem ganho perceptível nessa tarefa, a compressão a dois bits pode continuar sendo a escolha mais racional para o seu uso.

Essa lógica também vale para quem não vai comprar hardware agora. Entender a diferença entre pesos, cache, módulos auxiliares e runtime evita cair em anúncios que tratam gigabytes somados como prova de que tudo funciona. O que se compra ou monta é um serviço de resposta, com custo, tempo de espera, vazão e qualidade, e não apenas um número de memória.

Fonte: <https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4>

## O que fazer hoje

A comparação proposta é serviço contra serviço entre dois cenários a montar: dois Desktops na precisão original dos pesos principais contra um Desktop só com pesos a dois bits. Os passos abaixo estruturam essa avaliação sem misturar configuração com conclusão.

1. Escolha uma tarefa real e repetitiva da sua rotina, preferencialmente uma que produza respostas longas; o resultado esperado é ter um caso concreto em que diferenças sutis de qualidade apareçam ao longo do texto.
2. Monte e execute o primeiro cenário em um Framework Desktop de 192 GB com os pesos principais quantizados a dois bits, usando o runtime e as instruções de inferência do modelo; o resultado esperado é uma resposta de referência do arranjo mais simples e com menor demanda de memória para os pesos.
3. Prepare o segundo cenário com dois Desktops de 192 GB conectados por USB4 e os pesos principais na precisão original, sem a quantização adicional de dois bits, verificando como o runtime distribui o modelo e onde aloca os módulos auxiliares; o resultado esperado é conseguir executar a mesma tarefa e registrar a configuração efetivamente usada.
4. Aplique exatamente os mesmos prompts, o mesmo tamanho de contexto, o mesmo esforço de raciocínio e os mesmos critérios de avaliação nos dois cenários, repetindo cada teste mais de uma vez; o resultado esperado é reduzir a chance de que uma resposta boa ou ruim isolada seja confundida com diferença estável.
5. Registre para cada execução a memória utilizada, a quantização, o runtime, a ligação por USB4, o contexto, o checkpoint usado e o destino dos módulos auxiliares; o resultado esperado é saber exatamente o que mudou entre uma rodada e outra.
6. Meça custo, latência, vazão e acerto na resposta longa, lendo as duas respostas inteiras; o resultado esperado é uma decisão baseada no serviço entregue, e não apenas na promessa de maior precisão numérica.

Fonte: <https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4>

## Teste de pronto: como saber se a comparação é válida

- [ ] Os dois cenários receberam os mesmos prompts e o mesmo limite de contexto, sem exemplos extras em apenas uma das execuções.
- [ ] O esforço de raciocínio foi mantido igual; se você usa o parâmetro configurável do modelo, ele está documentado e não varia entre os testes.
- [ ] Cada cenário rodou mais de uma vez com a mesma tarefa, permitindo verificar se a diferença observada se repete em vez de ser um caso isolado.
- [ ] Você anotou checkpoint, quantização, runtime, memória, configuração USB4 e alocação dos módulos auxiliares, então consegue explicar o que diferencia as duas montagens.
- [ ] Os critérios de acerto foram definidos antes de ler as respostas e aplicados ao texto completo, incluindo a parte final de respostas longas.
- [ ] A conclusão separa comparação de serviço de causa isolada: você sabe que mudar hardware, quantização e possivelmente runtime ao mesmo tempo não prova qual variável produziu o efeito.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## O que conferir antes de confiar

Os números oficiais do modelo vêm de avaliações feitas pela própria DeepSeek ou por terceiros em condições específicas, e a ficha informa os parâmetros de amostragem recomendados, como temperatura 1,0 e top_p 0,95 ou 1,0, além de max_tokens igual ou superior a 256K na configuração recomendada de inferência. Mesmo assim, benchmark de tarefas agênticas depende do scaffold, do número de passos e das ferramentas disponíveis. Nem todo benchmark coloca o V4.1-Flash na frente em todas as métricas: em GPQA Diamond com esforço máximo, por exemplo, a tabela oficial mostra 90,9 para o V4.1-Flash contra 92,4 do V4-Pro.

- 307 GB cobrem os pesos principais estimados pela Framework, não todos os módulos do checkpoint, nem o cache, nem o sistema e a comunicação.
- Os cerca de 77 GB restantes são diferença teórica entre duas memórias de máquinas separadas, e não espaço livre garantido para KV cache.
- A janela de até 1 milhão de tokens é uma capacidade do modelo, não a comprovação de que a dupla execute bem nesse limite.
- Pesos maiores na precisão original não garantem resposta mais correta em toda tarefa; a melhoria de qualidade precisa ser demonstrada na comparação.
- Comparar um Desktop a dois bits com dois Desktops na precisão original muda hardware e quantização simultaneamente, e pode mudar também o runtime; isso vale para comparar serviços, mas não isola uma causa.
- Os pesos do DeepSeek-V4.1-Flash são publicados sob licença MIT; ainda assim, confira as instruções de inferência e de formato de prompt ao integrar o modelo em produção.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Glossário

- Token: Menor peça de texto que o modelo processa na entrada e na geração.
- Backbone: Corpo principal da rede neural; não inclui necessariamente todos os módulos auxiliares do checkpoint.
- Pesos: Números aprendidos no treinamento que definem o comportamento do modelo.
- Quantização: Representação dos pesos com menos bits para reduzir o uso de memória.
- Precisão original dos pesos principais: Execução dos pesos principais sem a quantização adicional de dois bits, ainda podendo usar formatos reduzidos da implementação de referência.
- Memória unificada: Memória compartilhada entre CPU e GPU integrada dentro da mesma máquina.
- KV cache: Memória que guarda estados de atenção dos tokens processados para acelerar e sustentar a geração ao longo do contexto.
- MoE (Mixture-of-Experts): Arquitetura que divide partes da rede em especialistas e ativa apenas um subconjunto a cada token.
- Engram: Componente de memória condicional do modelo, com parâmetros acessados de forma esparsa por consulta baseada em tokens.
- Runtime: Software que carrega os pesos, executa os cálculos e coordena recursos e máquinas durante a inferência.
- Checkpoint: Conjunto publicado de arquivos com os pesos e metadados do modelo.
- USB4: Padrão de conexão usado na proposta para fazer os dois Desktops se comunicarem.
- Latência: Tempo de espera para obter a resposta ou o início dela.
- Vazão: Quantidade de trabalho ou tokens processados por unidade de tempo.
- Scaffold: Estrutura de agente que organiza prompts, ferramentas e passos ao usar um modelo em benchmarks ou tarefas práticas.

## Para onde ir depois

O próximo passo prático é partir da tarefa real escolhida e medir o serviço completo: resposta, custo e tempo. Se o seu interesse for montar a dupla, acompanhe as instruções oficiais de inferência e conversão de pesos da DeepSeek e o detalhamento do anúncio da Framework sobre clusterização via USB4, olhando com atenção para como o runtime distribui o modelo. Se a prioridade for apenas usar a capacidade do V4.1-Flash sem montar hardware, testar o identificador deepseek-flash na API, preferencialmente em horário fora de pico para cargas flexíveis, oferece um caminho direto de comparação.

- Anúncio da Framework sobre ligar dois Desktops por USB4: https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4
- Artigo anterior da Framework sobre o que 192 GB mudam na IA local: https://frame.work/blog/what-192gb-changes-for-local-ai-on-the-framework-desktop
- Página oficial do Framework Desktop: Https://frame.work/desktop
- Anúncio oficial do DeepSeek-V4.1-Flash: Https://www.deepseek.com/en/news/deepseek-v4-1-flash/
- Ficha oficial do modelo no Hugging Face, com arquitetura, avaliações e referências à pasta inference: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash

Fonte: <https://frame.work/blog/clustering-two-framework-desktops-for-local-ai-over-usb4>

## Além do vídeo

- O pré-treino do DeepSeek-V4.1-Flash usou um corpus multimodal de 45T tokens, com atenção esparsa treinada em comprimento de sequência de 64K e contexto estendido para 1M tokens em 34T tokens.
- O pós-treino segue o paradigma SFT → RL → destilação on-policy (OPD) sem mudanças algorítmicas, concentrando as alterações substanciais no pipeline de dados com síntese automatizada em grande escala de tarefas e ambientes agênticos.
- A ficha do Hugging Face registra 821.457 downloads nos últimos 30 dias e um ecossistema de derivados com 147 quantizações, 29 ajustes finos e 5 rascunhadores (drafters).
