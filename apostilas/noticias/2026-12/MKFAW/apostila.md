# Neste teste, o agente pediu GPUs caras

_2026-12-19 · noticia_

A AWS lançou o SageMaker AI optimizer, uma experiência agentica no SageMaker AI em que você descreve a tarefa e a meta de qualidade e um agente propõe o plano, testa modelos prontos, otimiza o prompt, faz ajuste fino e hospeda o melhor modelo. O caso demonstrado é classificar consultas de suporte em uma entre 77 intenções, e o agente começou propondo quatro modelos de GPU pesada, dois deles em instâncias de 63,296 dólares a hora. Depois de ler esta apostila você entende o fluxo completo do agente, sabe ler os números de acerto e de custo, entende por que o prompt otimizado enganou e consegue repetir o caminho na sua própria tarefa, tratando a primeira cotação como rascunho.

## O fato

A AWS anunciou o SageMaker AI optimizer, uma nova experiência agentica dentro do Amazon SageMaker AI. A proposta é simples de enxergar: você descreve a tarefa e a meta de qualidade, e um agente de IA propõe um plano, testa modelos prontos e roda experimentos que vão da otimização de prompt ao ajuste fino. Cada etapa que cria recursos ou gera custo espera a sua aprovação antes de executar.

O caso demonstrado no anúncio é classificação de intenção para atendimento: cada consulta recebida por um centro de contato precisa receber exatamente uma etiqueta entre 77 intenções predefinidas, para que a mensagem caia no time certo. O fluxo inteiro, do começo ao endpoint em produção, levou dois dias e foi feito só por conversa em linguagem natural com o agente, sem uma linha de código escrita à mão.

Duas coisas saíram dessa demonstração e merecem atenção. A primeira: o agente propôs quatro modelos de GPU pesada como primeiro plano, e dois deles exigiam máquinas de 63,296 dólares a hora. A segunda: quem decidiu o custo no fim foi a equipe, não o agente. O anúncio é explícito ao dizer que as escolhas que afetam custo, qualidade e risco ficam com você.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Por que isso importa

Customizar um modelo de linguagem para uma tarefa específica pode aumentar o desempenho, melhorar a eficiência de custo ou viabilizar casos de uso com requisitos de soberania de dados e de modelo. O obstáculo histórico é que escolher a técnica de ajuste fino certa, desenhar as métricas de avaliação, montar um conjunto de dados de referência e dimensionar a hospedagem exige conhecimento especializado e experiência. É exatamente essa camada de decisão que o agente tenta automatizar.

Um agente nesse contexto não é um chatbot que responde perguntas sobre machine learning. Ele executa: cria um projeto, gera um plano em etapas, monta mecanismos de avaliação, testa modelos, coloca os resultados numa tabela de classificação (leaderboard) e propõe o deploy. O que ele não faz é decidir por você. Essa divisão é o ponto central da ferramenta e a razão pela qual a primeira cotação de infraestrutura dela é um ponto de partida, não uma recomendação final.

Para quem trabalha com IA em produção, o valor está em encurtar o caminho entre a ideia e um endpoint funcionando, e em tornar explícitas as escolhas de custo. Para quem está começando, o valor é didático: o fluxo mostra na prática por que acerto, custo e latência são decididos juntos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## O que é o SageMaker AI optimizer e onde ele roda

O SageMaker AI optimizer é a experiência guiada por agente do Amazon SageMaker AI. Você abre uma conversa descrevendo o caso de uso, o agente faz perguntas para esclarecer e então gera um plano passo a passo para você revisar, além de criar um projeto. Um projeto reúne os conjuntos de dados e os experimentos do caso de uso, oferece uma leaderboard para classificar os modelos avaliados e inclui um repositório Git. Nesse repositório ficam arquivos Markdown (inclusive o plano gerado pelo agente), scripts, notebooks e outros artefatos.

Existem três portas de entrada. A primeira é o Amazon SageMaker Studio, onde você escolhe Optimize no menu Applications. A segunda é o SageMaker Python SDK. A terceira é via SageMaker Agent Skills em agentes de código, como Claude ou Codex. O requisito para começar é uma conta AWS com um domínio de Amazon SageMaker AI, e as permissões recomendadas para o papel do usuário estão na documentação de início do serviço.

Outro detalhe importante é a disponibilidade regional: no momento do anúncio, a experiência do AI optimizer está disponível nas regiões US East (N. Virginia) (us-east-1) e US West (Oregon) (us-west-2). Se a sua empresa tem política de residência de dados ou se o seu time trabalha em outra região, isso precisa ser conferido antes de qualquer coisa, porque muda o que dá para usar.

O fluxo de trabalho do agente, em linhas gerais, é: você descreve o caso de uso; o agente sugere métricas e limiares de avaliação e cria os avaliadores; ele analisa o conjunto de dados que você fornece ou gera um conjunto sintético se não houver dado disponível; testa modelos prontos do Amazon Bedrock e do Amazon SageMaker JumpStart para criar a base de comparação; se nenhum passar, sugere otimização de prompt; se isso não bastar, sugere técnicas de ajuste fino; e por fim identifica os melhores modelos na leaderboard, confere se atendem aos limiares e faz o deploy do modelo que você escolher num endpoint com monitoramento ligado. Se algo der errado em qualquer etapa, você e o agente podem voltar a uma etapa anterior e mudar decisões anteriores antes de continuar.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## O caso demonstrado: 77 intenções e um conjunto de dados público

![Cada consulta do Banking77 precisa receber exatamente uma etiqueta entre as 77 intenções.](figuras/04-o-caso-demonstrado-77-intencoes-e-um-con.png)

_Cada consulta do Banking77 precisa receber exatamente uma etiqueta entre as 77 intenções._

O exemplo usa o conjunto de dados público Banking77, composto por consultas de clientes de banco online, cada uma rotulada com uma de 77 intenções detalhadas. Ele serve para testar quão bem um modelo lida com classificação e também pode servir como dado de treino para ajuste fino quando um modelo pronto fica aquém. Um exemplo dado é a consulta "I am still waiting on my card?", que pertence à intenção card_arrival, enquanto outras caem sob intenções como lost_or_stolen_card ou exchange_rate.

O trabalho do modelo é devolver exatamente uma das 77 etiquetas predefinidas para cada consulta. Um modelo que coloca cada mensagem na categoria certa ajuda o time de suporte a rotear pedidos mais rápido e a trazer a resposta correta mais cedo. É um problema relativamente estruturado: o espaço de saída é fechado e conhecido, o que muda completamente o cálculo de custo e o tipo de técnica que faz sentido.

O conjunto já vem dividido em treino e teste, com cerca de 10.000 linhas no treino e 3.000 no teste. O conjunto de teste é reservado justamente para medir como o modelo se comporta em consultas que ele nunca viu. O agente aceita conjuntos de dados em formato JSONL, enviados direto ou importados do Amazon SageMaker Catalog ou do Amazon Simple Storage Service (Amazon S3); no caso demonstrado, o dado já estava no S3 e o agente foi apontado para essa localização para adicioná-lo ao projeto.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Antes das métricas: o perfil de rótulos e a escolha do avaliador

Antes de definir como medir sucesso, o anúncio recomenda rodar um trabalho de qualidade de dados para ver como os dados se parecem. O agente propôs um trabalho de perfil de rótulos que conta quantos exemplos pertencem a cada uma das 77 intenções. Isso dá a distribuição completa das etiquetas antes de você fechar as métricas, porque uma amostra pequena e aleatória pode enganar facilmente: algumas intenções aparecem muito mais que outras, e uma intenção rara que quase não aparece na amostra pode ser crítica em produção.

O perfil de rótulos serve para verificar que nenhum rótulo está sub-representado antes de avaliar modelos base ou ajustar o modelo. No caso demonstrado o conjunto estava bem equilibrado, mas o trabalho apontou duas etiquetas irregulares: enquanto todos os outros rótulos começam com letra minúscula, o rótulo Refund_not_showing_up começa com maiúscula, e reverted_card_payment? termina com um ponto de interrogação. Se o modelo limpasse qualquer uma dessas etiquetas, a comparação exata contaria como erro. É um detalhe pequeno que sozinho pode derrubar um número de acerto.

Depois disso, o agente pergunta qual método de pontuação usar: apenas verificações de código, ou verificações de código somadas a um juiz LLM. A escolha depende do conjunto de dados e do objetivo. Neste caso optou-se só por verificações de código, porque a saída deve ser exatamente uma das 77 intenções. Em um caso de sumarização, um juiz LLM ajuda a avaliar o quanto o resumo é fiel e preciso.

O agente também propôs duas métricas: acerto (accuracy) e taxa de rótulo válido (valid label rate). A segunda existe porque um modelo pode devolver uma intenção com palavras a mais ou uma etiqueta inventada. As duas foram mantidas e os limiares propostos pelo agente foram elevados um pouco, para acerto de intenção ≥ 0,93 e taxa de rótulo válido ≥ 0,95. O agente então construiu o verificador personalizado como uma função AWS Lambda.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## O primeiro plano: quatro modelos de GPU pesada

Com o objetivo e as métricas definidos, o agente selecionou candidatos do catálogo de modelos ativo da região em que você trabalha, cobrindo tanto o Amazon Bedrock quanto o Amazon SageMaker JumpStart. Você pode desmarcar qualquer modelo que não quer avaliar ou adicionar o seu próprio à lista e então confirmar a seleção. Neste primeiro plano, o agente propôs quatro modelos que precisam de GPUs de alto desempenho: o modelo Qwen3.6-35B (em ml.p5.48xlarge), o Gemma4-26B (em ml.p5en.48xlarge), o Qwen3.8-27B (em ml.p5.48xlarge) e o DeepSeek-V4-Pro (em ml.p5en.48xlarge).

Isso exigiria duas instâncias ml.p5.48xlarge e duas instâncias ml.p5en.48xlarge só para começar. O ponto não é que o agente errou: cada um desses modelos precisa da memória e do processamento de instâncias p5 ou p5en para rodar. O ponto é que nenhum desses modelos foi medido contra a sua tarefa ainda. Todos foram escolhidos como candidatos antes de qualquer medição de acerto, e em um problema estruturado com 77 rótulos fixos o tamanho do modelo raramente é a única variável que importa.

Três cuidados vêm junto dessa escolha. Precificação: no Amazon Bedrock você paga por uso, só pelas requests que executa; os modelos do SageMaker JumpStart são hospedados em instâncias na sua conta, então você paga por essas instâncias enquanto elas estão ligadas. Requisito e quota de instância: alguns modelos do SageMaker JumpStart exigem instâncias P5 ou P5en, e é preciso conferir as quotas de serviço desses tipos de instância na sua região e pedir aumento se necessário, porque a avaliação pode falhar ou travar sem capacidade suficiente. Licença: alguns modelos exigem que você aceite um acordo de licença com o usuário final (EULA) antes de usá-los, e o agente pede essa confirmação quando o modelo exige.

O agente mostra um custo estimado para cada opção — estimativas baseadas em token para o Bedrock e baseadas em instância para o SageMaker AI — para referência. Depois que os trabalhos de avaliação base terminam, os resultados aparecem na leaderboard ou você pode pedir diretamente ao agente.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Os números: quanto custa cada faixa de máquina

Os preços por hora citados no anúncio dão a escala do problema e mostram por que a decisão de instância é decisão de projeto, não padrão de catálogo. Os três valores abaixo são os mesmos que aparecem no caso demonstrado; cada um vem com o que ele significa e o que não dá para concluir dele.

- ml.p5.48xlarge, com 8 GPUs NVIDIA H100: 63,296 dólares por hora. É a faixa de topo de linha e é o que dois dos quatro modelos do primeiro plano pediam. A cada hora de uso, essa é a ordem de grandeza do custo da máquina.
- ml.g5.48xlarge, com 8 GPUs NVIDIA A10G: 20,36 dólares por hora. É a faixa intermediária, também com oito GPUs, mas de outro chip. Modelos de tamanho médio rodam nessa faixa.
- ml.g7e.2xlarge, com 1 GPU NVIDIA RTX PRO 6000 Blackwell: 4,20 dólares por hora. É a faixa de entrada, e modelos menores cabem nela com eficiência, por uma fração do custo das acima.
- Os modelos maiores precisam da memória e do processamento de instâncias p5 ou p5en, mas modelos de tamanho médio rodam em g5.48xlarge e os menores cabem em g7e.2xlarge. Ou seja: a faixa de preço acompanha o tamanho do modelo, e o tamanho só deveria ser escolhido depois de medir acerto.
- Na hospedagem final, os candidatos ficaram em outra faixa: o modelo serviu em ml.g6e.xlarge, ml.g6e.2xlarge e g6e.4xlarge, entre 2,61 e 3,76 dólares por hora. É mais barato que as faixas de avaliação, porque a escolha de instância para servir um modelo já ajustado e pequeno é outra decisão.
- Um preço por hora não diz quanto a tarefa vai custar no total: falta o tempo de uso e a vazão esperada. Antes de concluir qualquer coisa a partir desses números, multiplique pela duração estimada do seu workload e compare com a receita ou o volume do processo que o modelo atende.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## O segundo plano: modelos menores por pedido explícito da equipe

A equipe recusou o primeiro rascunho e pediu, de propósito, modelos menores e mais baratos, porque classificação de intenção é um problema relativamente estruturado. O anúncio registra essa troca como prática recomendada: o agente initially propôs modelos base maiores e mais caros, e foi pedido a ele que tentasse modelos menores e de menor custo primeiro. O agente então escolheu quatro do SageMaker JumpStart para avaliar como base: Qwen 3.1-7B, Gemma 4 E4B, GPT-OSS 20B e Qwen 3.8-27B.

Nenhum dos quatro passou nos critérios de acerto e rótulo válido do caso de uso. O modelo Qwen atingiu 0,549351 de acerto de intenção e 0,944156 de taxa de rótulo válido. O Gemma foi melhor, com 0,677273 de acerto de intenção, e atendeu o limiar de rótulo válido com 0,991883. Lendo assim: os dois modelos devolviam etiquetas válidas quase sempre, mas acertavam a intenção em só cerca de 55% (Qwen) e 68% (Gemma) das consultas. Era exatamente a distância que a equipe queria medir.

A equipe também escolheu fazer a base com modelos do Amazon Bedrock, motivada pela latência e por não precisar gerenciar infraestrutura. Com base no caso de uso e nas métricas alvo, o agente propôs avaliar os modelos Anthropic Claude Haiku 4.5 e Amazon Nova Micro 1.0. O Anthropic Claude Haiku 4.5 atingiu 0,75 de acerto, à frente do Gemma em 0,67. Em seguida, o time experimentou prompts para ver se uma formulação melhor fecharia essa distância.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## A armadilha do prompt otimizado: melhorou no treino, travou no teste

Antes de treinar qualquer coisa, o caminho barato é reescrever o prompt que acompanha cada consulta. O anúncio descreve esse passo assim: quando nenhum modelo base atende aos critérios, o agente orienta rodar um trabalho de otimização de prompt, gera novas versões do prompt original com base nos resultados do modelo base — em especial nos exemplos em que ele falhou — e avalia o modelo com prompt otimizado do mesmo jeito que avaliou a base, exibindo o resultado na leaderboard.

No caso demonstrado, o resultado engana. Na prática, o otimizador ajustou o prompt ao conjunto de consultas de prática, ou seja, adaptou o texto a exemplos específicos em vez de aprender regras que se transferem para consultas novas. Nas linhas de prática, o acerto subiu de 73,7% para 87,9%. No teste nunca visto, subiu apenas de 75,5% para 76,7%.

Essa diferença entre os dois números é a lição. Um ganho grande só no conjunto que você usou para ajustar, e quase nenhum no conjunto reservado, é sinal de que o modelo decorou exemplos, não de que aprendeu a regra. Como ler isso no seu próprio trabalho: sempre olhe os dois números lado a lado. Se o número de prática sobe muito e o de teste quase não se move, o prompt não resolveu o problema e o próximo passo é treino, mais dados ou melhor rótulo.

Imagine que você tem um classificador de tickets que erra o rótulo 'reembolso não aparece'. Se o prompt otimizado passa a citar explicitamente essa frase, ele acerta os casos iguais e continua errando os casos com outras palavras. É por isso que o conjunto de teste precisa ficar reservado desde o começo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Ajuste fino: SFT com LoRA de rank 32

Como a otimização de prompt não atendeu aos critérios, o agente propôs ajuste fino dos modelos do SageMaker JumpStart. Os modelos Gemma 4 E4B e Qwen 3.1-7B suportam supervised fine-tuning (SFT), reinforcement learning with verifiable rewards (RLVR) e reinforcement learning with AI feedback (RLAIF). O agente recomendou SFT, porque há dados de treino rotulados disponíveis e o SFT funciona bem para tarefas claras e estruturadas. Se você não domina essas técnicas, pode pedir ao agente que explique com mais detalhe por que ela recomenda uma em vez de outra.

O ajuste foi feito com SFT usando Low-Rank Adaptation (LoRA) no rank 32, sobre cerca de 10.000 linhas — que é o tamanho da base de treino, separada dos 3.000 testes reservados. O trabalho de ajuste fino roda como um pipeline que encadeia um trabalho de customização de modelo serverless do SageMaker AI e um trabalho de avaliação, assim os resultados são comparados com os modelos base. Quando o trabalho termina, o agente adiciona o modelo ajustado à leaderboard.

O ajuste fino elevou o acerto de intenção do Gemma 4 E4B de 0,68 para 0,934, ligeiramente acima do limite de 0,93, e reached 1.0 na métrica de rótulo válido, significando que toda resposta foi uma das 77 categorias. O próprio agente explica como o ajuste fino melhorou o desempenho e compara com modelos específicos, mas avisa que a margem é fina: o limiar é ≥ 0,93 e o modelo fez 0,934. Cabia então aceitar essa margem e fazer o deploy, ou gastar mais tempo revisando os resultados do trabalho.

Na interface do SageMaker AI optimizer dá para ver gráficos básicos de desempenho do trabalho de ajuste fino, como a curva de perda (loss) e a taxa de aprendizado, e mais gráficos, como métricas de GPU e memória, no MLflow. Usando MLflow com o SageMaker AI optimizer, é possível promover e implantar modelos em escala dentro de fluxos de MLOps já existentes. Na leaderboard você também pode selecionar dois modelos para compará-los e ver mais métricas.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Varredura de hiperparâmetros: quando mais teste não dá mais acerto

Neste caso, o ajuste fino com configurações padrão passou nos critérios. Se os resultados ficarem aquém, você pode pedir ao agente que ajuste os hiperparâmetros, e ele inicia vários trabalhos de ajuste em paralelo com valores diferentes para otimizar o objetivo dado. Você escolhe o número total de tentativas, quantas rodar em paralelo e a faixa de épocas. As tentativas seguintes aprendem com as anteriores e usam os valores ótimos.

Para buscar mais margem, foi rodada uma varredura de hiperparâmetros sobre taxa de aprendizado, rank de LoRA e épocas. Neste exemplo, a quinta tentativa foi a melhor, com a mesma taxa de aprendizado da segunda melhor tentativa e treinando por mais épocas. E aqui está o ponto que vale reter: o melhor modelo da varredura ainda pontuou abaixo do primeiro modelo ajustado, então o que foi para o deploy foi o Gemma 4 E4B ajustado originalmente.

A conclusão prática não é 'otimização não serve'. É que quando o primeiro resultado já passa, a varredura pode não encontrar nada melhor, e o tempo gasto nela não volta. Rode a varredura quando você precisa de margem — porque o resultado passou por pouco ou porque o volume esperado exige segurança — e não por hábito.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Hospedar o modelo: o endpoint e o que dá errado no caminho

Quando há um modelo que atende aos critérios, você pode fazer o deploy pedindo ao agente ou escolhendo Deploy na leaderboard. Como o Gemma 4 E4B foi ajustado a partir do SageMaker JumpStart, o agente propôs um endpoint em tempo real do SageMaker AI, sugere tipos de instância com base no modelo e na região, e sugere inference components — componentes de inferência que permitem que vários modelos compartilhem um endpoint e podem reduzir custos em até 50 por cento.

A primeira tentativa de deploy falhou: o container de serving não tinha FlashAttention 2 e a memória do componente estava definida alta demais. O agente verificou os logs automaticamente, sugeriu correções e repetiu o deploy depois que a equipe aprovou. O resultado foi um endpoint em tempo real do SageMaker AI ativo, servindo o modelo ajustado, pronto para receber requests de inferência, com estimativas de latência medidas contra o conjunto de avaliação e captura de rastros (trace capture) ligada para monitoramento do modelo.

Esse episódio é útil como aprendizado sobre o que verificar em qualquer deploy: capacidade de memória do componente, dependências do container de serving e aprovação humana antes de retentar. Note também que as estimativas de latência vieram medidas contra o conjunto de avaliação, não contra o tráfego real do seu negócio — são uma referência inicial, não um compromisso de desempenho.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Escolher a instância de serving medindo, em vez de chutar

Ao implantar o endpoint diretamente, o agente escolhe o tipo de instância padrão, que neste caso foi ml.g6e.xlarge. O modelo também roda em ml.g6e.xlarge, ml.g6e.2xlarge e g6e.4xlarge, entre 2,61 e 3,76 dólares por hora. Em vez de adivinhar ou aceitar o padrão, dá para usar o SageMaker Inference optimization para escolher o tipo certo de instância a partir de medições.

Essa medição responde perguntas de projeto: o processamento e a memória extras compram velocidade para o seu workload específico? Qual é a opção de custo mais baixo com desempenho igual às outras? Há capacidade suficiente do tipo de instância que você escolheu? O SageMaker AI sobe o modelo — aqui, o Gemma 4 E4B com o adaptador LoRA — em cada tipo de instância candidata, envia uma carga de trabalho com o formato da sua e mede métricas como tempo até o primeiro token, latência e vazão.

No caso demonstrado, o padrão ml.g6e.xlarge deu o melhor equilíbrio entre custo e desempenho, e o endpoint foi deixado como estava. O que importa de entender é o método: a escolha da máquina deixa de ser opinião e passa a ser resultado de uma carga parecida com a sua rodando em cada candidata. Lembre que, na publicação, a experiência do SageMaker AI optimizer estava em duas regiões: Virgínia do Norte (us-east-1) e Oregon (us-west-2).

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## O que muda para você

Se você tem um problema de classificação com rótulos fechados, o cálculo deste caso se aplica diretamente ao seu: comece pelos modelos menores e mais baratos, meça contra as suas metas e só suba de faixa quando a medição pedir. O contrário também vale — se o seu problema é aberto, gerativo e exige conhecimento amplo, modelos maiores podem ser a escolha certa e o anúncio não oferece base para dizer o contrário.

O SageMaker AI optimizer muda a quantidade de trabalho manual, não a natureza das decisões. Ele faz a parte repetitiva: monta avaliadores, roda as avaliações, encadeia o pipeline de ajuste fino, coloca tudo na leaderboard, lê logs de deploy falhado e roda a carga nas instâncias candidatas. As escolhas de custo, qualidade e risco continuam suas. E os artefatos são seus: seus conjuntos de dados, modelos e rastros ficam na sua conta AWS, todos os trabalhos rodam sob os papéis de IAM que você controla, e todos os scripts, arquivos Markdown, arquivos de configuração e manifestos de dados gerados pelo agente ficam no repositório Git do projeto. Para editá-los, você abre o repositório num espaço JupyterLab diretamente pela interface do SageMaker AI optimizer.

Imagine que a sua empresa quer classificar mensagens de um canal de atendimento em um punhado de categorias. Em vez de começar pedindo orçamento para uma máquina cara, você descreve a tarefa e as metas ao agente, deixa ele medir os modelos leves e decide a infra só depois de ver qual modelo alcança a meta. É esse caminho que economiza, e ele depende de você pedir a menor máquina que atinge o objetivo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Como reproduzir o fluxo na sua tarefa

1. Confirme os pré-requisitos: uma conta AWS com um domínio de Amazon SageMaker AI e as permissões recomendadas para o papel do usuário. Resultado esperado: você consegue abrir o SageMaker Studio e ver a opção Optimize no menu Applications.
2. Confirme a região. A experiência do AI optimizer está disponível em US East (N. Virginia) (us-east-1) e US West (Oregon) (us-west-2). Resultado esperado: o projeto é criado na região em que você pode operar.
3. Descreva o caso de uso e a meta de qualidade ao agente e responda às perguntas de esclarecimento. Resultado esperado: um plano passo a passo para revisão e um projeto criado, com leaderboard e repositório Git.
4. Entregue o conjunto de dados antes de fechar as métricas. Aceita-se JSONL, enviado direto ou importado do Amazon SageMaker Catalog ou do Amazon S3. Resultado esperado: o agente analisa os dados e propõe métricas mais ricas, porque consegue ver a distribuição e as categorias explicitamente.
5. Rode o trabalho de perfil de rótulos quando houver muitos rótulos. Resultado esperado: a contagem de exemplos por rótulo e a identificação de etiquetas irregulares, como rótulo com maiúscula inicial ou com pontuação no fim, que quebrariam a comparação exata.
6. Escolha o método de pontuação e os limiares. Quando a saída é um rótulo fechado, como aqui, verificações de código podem bastar; para texto livre, o juiz LLM ajuda. Resultado esperado: avaliadores criados — o verificador personalizado neste caso foi construído como uma função AWS Lambda — com limiares que você revise antes de aceitar.
7. Trate o primeiro plano de modelos como rascunho. Confira o custo estimado de cada opção, as quotas de serviço dos tipos de instância na sua região e os EULAs exigidos. Resultado esperado: uma lista de candidatos que cabe no orçamento e não trava por falta de capacidade.
8. Se nenhum modelo base passar, aceite a otimização de prompt e compare dois números: o ganho nas linhas de prática e o ganho no teste reservado. Resultado esperado: você distingue prompt que aprendeu a regra de prompt que decorou exemplos.
9. Se o prompt não bastar, faça o ajuste fino com a técnica que o agente recomenda para o seu caso — SFT quando há dados rotulados e a tarefa é estruturada — e confira o resultado na leaderboard contra os limiares. Resultado esperado: um modelo ajustado que passa ou não passa, com a comparação explicitada pelo próprio agente.
10. Rode a varredura de hiperparâmetros apenas se precisar de mais margem, escolhendo número total de tentativas, tentativas em paralelo e faixa de épocas. Resultado esperado: uma comparação honesta entre o primeiro ajuste e o melhor da varredura, e o deploy do que pontuou melhor.
11. Faça o deploy do modelo escolhido e deixe a captura de rastros ligada para monitoramento. Se o deploy falhar, revise as sugestões de correção do agente antes de retentar. Resultado esperado: um endpoint em tempo real ativo, com estimativas de latência medidas contra o conjunto de avaliação.
12. Rode a otimização de inferência para escolher a instância de serving por medição, comparando tempo até o primeiro token, latência e vazão nas candidatas, em vez de aceitar o padrão sem verificar. Resultado esperado: a instância com o melhor equilíbrio entre custo e desempenho para o seu workload.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## O que conferir antes de confiar nos resultados

- O fluxo agentico é não determinístico. As respostas do agente variam de uma execução para outra, e usar os mesmos prompts e o mesmo caso de uso pode dar uma experiência diferente da demonstrada. Não espere reproduzir os mesmos números.
- A margem de 0,934 contra um limiar de 0,93 é fina. O próprio agente avisa isso e oferece duas saídas: aceitar a margem e implantar, ou gastar mais tempo revisando os resultados do trabalho de ajuste. Escolher a primeira sem revisar os resultados é assumir risco.
- Preço por hora não é preço de tarefa. Bedrock cobra por uso, só pelas requests executadas; modelos do SageMaker JumpStart rodam em instâncias na sua conta, e você paga por essas instâncias enquanto estiverem ligadas. Some o tempo de uso antes de comparar opções.
- Quota de serviço é bloqueio prático. Alguns modelos do SageMaker JumpStart exigem instâncias P5 ou P5en, e a avaliação pode falhar ou travar sem capacidade suficiente na região. Confira a quota e peça aumento se for preciso.
- EULAs aparecem no meio do caminho. Alguns modelos exigem aceite de acordo de licença com o usuário final antes do uso, e o agente interrompe para pedir esse aceite.
- Rótulos irregulares quebram comparação exata. Um rótulo com maiúscula inicial ou com ponto de interrogação no fim conta como erro se o modelo o 'arrumar'. Verifique a distribuição e a escrita exata das etiquetas antes de fechar métricas.
- Custo residual continua existindo. Para evitar cobranças contínuas, delete endpoints que você não precisa mais — você pode pedir ao agente para deletá-los. Conjuntos de dados e artefatos de modelo no S3 geram custo de armazenamento, então apague os objetos que não precisa.
- A escolha da máquina é decisão de projeto, não padrão de catálogo. Escolha a instância que melhor se alinha às suas prioridades, equilibrando requisito de acerto contra custo de infraestrutura — inclusive quando você estiver avaliando modelos e não só servindo o modelo final.
- As decisões que afetam custo, qualidade e risco são suas. Peça ao agente que apresente opções e trocas diferentes, questione por que um modelo ou uma abordagem se adequa ao seu caso e use a resposta para escolher. O agente informa a decisão; ele não a toma por você.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Práticas que funcionaram no caso demonstrado

- Dê o conjunto de dados ao agente antes de escolher as métricas: as recomendações dependem do que você entrega. Começando só com o objetivo, o agente propôs métricas diferentes das que propôs quando também foi apontado para o conjunto de dados.
- Trate o fluxo proposto como ponto de partida. Você pode mudar a ordem das etapas — no caso demonstrado, os dados foram explorados antes de decidir as métricas — e pode ajustar o plano em execução. Se um modelo base quase atinge os critérios, é possível pedir otimização de prompt antes do ajuste fino, mesmo que isso não estivesse no plano original.
- Peça esclarecimentos e proponha alternativas. O agente explica cada ação que recomenda e você pode fazer perguntas de acompanhamento antes de aceitar, como pedir mais detalhe sobre por que SFT em vez de RLVR para o seu caso.
- Peça modelos menores quando o problema for estruturado. No caso de classificação de intenção, o agente propôs inicialmente modelos base maiores e mais caros; a equipe pediu que ele tentasse modelos menores e de menor custo primeiro.
- Guarde as decisões finais com você. O agente faz boa parte do trabalho pesado e propõe abordagens e métricas, mas as escolhas de custo, qualidade e risco pertencem a quem usa o sistema.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Glossário

- SageMaker AI optimizer: a experiência agentica do Amazon SageMaker AI em que você descreve a tarefa e a meta de qualidade e um agente propõe plano, testa modelos e executa experimentos de prompt a ajuste fino.
- SageMaker Studio: o ambiente de trabalho do SageMaker AI onde a experiência Optimize é acessida, junto do SageMaker Python SDK e dos SageMaker Agent Skills.
- Amazon Bedrock: serviço em que você paga por uso, só pelas requests que executa, para usar modelos prontos.
- Amazon SageMaker JumpStart: catálogo de modelos hospedados em instâncias da sua conta; você paga pelas instâncias enquanto elas estão ligadas.
- ml.p5.48xlarge: tipo de instância com 8 GPUs NVIDIA H100, a 63,296 dólares por hora.
- ml.g5.48xlarge: tipo de instância com 8 GPUs NVIDIA A10G, a 20,36 dólares por hora.
- ml.g7e.2xlarge: tipo de instância com 1 GPU NVIDIA RTX PRO 6000 Blackwell, a 4,20 dólares por hora.
- Banking77: conjunto de dados público com consultas de clientes de banco online, cada uma rotulada com uma de 77 intenções.
- Valid label rate (taxa de rótulo válido): fração das respostas que devolvem um rótulo da lista, sem palavras extras nem etiqueta inventada.
- Accuracy (acerto): fração das respostas cuja intenção corresponde ao rótulo esperado.
- Limiar (threshold): valor mínimo que uma métrica precisa atingir para o modelo ser considerado aprovado; aqui, ≥ 0,93 de acerto e ≥ 0,95 de rótulo válido.
- Leaderboard: tabela do projeto que classifica os modelos avaliados conforme as métricas definidas.
- Juiz LLM: outro modelo de IA usado para avaliar a qualidade de uma resposta quando não existe resposta única correta; em rótulos fechados, verificações de código bastam.
- SFT (supervised fine-tuning): ajuste fino supervisionado, treinando o modelo em cima de exemplos já respondidos; recomendado quando há dados rotulados e a tarefa é clara e estruturada.
- RLVR: reinforcement learning with verifiable rewards, treino por reforço com recompensas verificáveis.
- RLAIF: reinforcement learning with AI feedback, treino por reforço com feedback de IA.
- LoRA (Low-Rank Adaptation): técnica de ajuste fino que treina um adaptador de baixo custo em vez do modelo inteiro; neste caso, no rank 32.
- Hiperparâmetro: valor configurado antes do treino, como taxa de aprendizado, rank de LoRA e número de épocas.
- Varredura (sweep): execução de vários trabalhos de treino em paralelo com valores diferentes de hiperparâmetro para otimizar um objetivo.
- Época: uma passada completa pela base de treino.
- Curva de perda (loss): gráfico que mostra como o erro do modelo cai durante o treino.
- Endpoint em tempo real do SageMaker AI: o serviço gerenciado que serve o modelo para receber requests de inferência.
- Inference components: componentes que permitem que vários modelos compartilhem um endpoint e podem reduzir custos em até 50 por cento.
- SageMaker Inference optimization: recurso que sobe o modelo em cada instância candidata, envia uma carga parecida com a sua e mede tempo até o primeiro token, latência e vazão.
- Tempo até o primeiro token: quanto tempo a primeira parte da resposta leva para chegar; latência: o tempo total da resposta; vazão: quantas requests o serviço entrega no intervalo.
- MLflow: ferramenta de rastreamento de experimentos em que é possível ver métricas de GPU e memória e promover e implantar modelos em escala.
- Trace capture (captura de rastros): registro ligado no endpoint para monitorar o modelo em produção.
- FlashAttention 2: componente ausente no container de serving que fez a primeira tentativa de deploy falhar.
- EULA: acordo de licença com o usuário final que alguns modelos exigem antes do uso.
- Quota de serviço: limite de recursos da sua conta por tipo de instância e região, que precisa de aumento quando a capacidade é insuficiente.
- IAM: AWS Identity and Access Management, os papéis que controlam quais permissões cada trabalho usa.
- JSONL: formato de arquivo de texto em que cada linha é um registro, aceito pelo agente como conjunto de dados.

## Para onde ir depois

Comece pela sua própria tarefa de classificação ou geração e execute o mesmo caminho: descreva o objetivo, entregue o dado, fixe as métricas e só depois converse sobre infraestrutura. No caminho, pratique três coisas que fazem diferença: olhar sempre os dois números de acerto (prática e teste reservado) em vez de um só, pedir ao agente as opções e as trocas antes de aceitar um modelo, e medir a instância de serving em vez de aceitar o padrão.

Quando um modelo seu passar com margem apertada, use a varredura de hiperparâmetros com um objetivo claro de ganho de margem, e compare o melhor resultado da varredura com o primeiro ajuste antes de decidir o que implantar. Depois do deploy, mantenha a captura de rastros ligada e revise os endpoints e os objetos no S3 que você não usa mais, porque endpoint ligado e dado armazenado continuam gerando cobrança.

Fonte: <https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>

## Além do vídeo

- Se não houver conjunto de dados disponível, o agente pode gerar um conjunto sintético para sustentar o caso de uso.
- O verificador personalizado de pontuação foi construído pelo agente como uma função AWS Lambda.
- Os candidatos de modelos vêm do catálogo de modelos ativo da região em trabalho, cobrindo Amazon Bedrock e Amazon SageMaker JumpStart, e você pode desmarcar modelos ou adicionar o seu próprio à lista.
- Se um modelo base passar em todas as métricas, é possível pular o ajuste fino e pedir ao agente para implantá-lo e monitorá-lo em produção, ou invocar o modelo pelo Bedrock.
- Os modelos do SageMaker JumpStart usados no ajuste fino (Gemma 4 E4B e Qwen 3.1-7B) suportam SFT, RLVR e RLAIF, e o SFT foi escolhido por haver dados rotulados e por a tarefa ser estruturada.
- A varredura de hiperparâmetros cobriu taxa de aprendizado, rank de LoRA e épocas, com a quinta tentativa sendo a melhor por treinar mais épocas com a mesma taxa de aprendizado da segunda melhor.
- A primeira tentativa de deploy falhou porque o container de serving não tinha FlashAttention 2 e a memória do componente estava alta demais; o agente leu os logs, sugeriu correções e retentou após aprovação.
- Inference components permitem que vários modelos compartilhem um endpoint e podem reduzir custos em até 50 por cento.
- Os artefatos gerados pelo agente ficam num repositório Git do projeto e podem ser editados abrindo o repositório em um espaço JupyterLab pela interface do optimizer.
- Os dados, modelos e rastros ficam na sua conta AWS e cada trabalho roda sob papéis de IAM controlados por você.
- Para evitar cobranças contínuas, endpoints que não são mais necessários devem ser deletados, e objetos no S3 também geram custo de armazenamento.
- Para começar é necessário um domínio de Amazon SageMaker AI e as permissões recomendadas para o papel do usuário, além das regiões disponíveis us-east-1 e us-west-2.
