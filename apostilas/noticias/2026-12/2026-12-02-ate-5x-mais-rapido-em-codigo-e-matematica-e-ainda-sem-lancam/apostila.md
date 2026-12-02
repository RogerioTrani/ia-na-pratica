# Até 5x mais rápido em código e matemática, e ainda sem lançamento

_2026-12-02 · noticia_

Este material explica o anúncio da NVIDIA sobre o Nemotron 4 Super, o primeiro modelo da nova família Nemotron 4, previsto para o início de 2027. Você vai entender o que a empresa promete, em especial a vazão de até 5x em código, matemática e multilíngue, e por que esse número mede o modelo rodando um teste e não o tempo da sua resposta. Também vai ver os resultados que parceiros relatam com dados próprios e as outras novidades do mesmo anúncio. Ao final, saberá o que conferir antes de adotar qualquer um desses modelos.

## O fato

Em 1º de dezembro de 2026, a NVIDIA anunciou, na GTC Washington, D.C., novos modelos abertos e ferramentas para empresas e setores como serviços financeiros, robótica, veículos autônomos e saúde. A peça central do anúncio é o NVIDIA Nemotron 4 Super, o primeiro modelo a estrear na nova família Nemotron 4, que a empresa diz que chega no início de 2027.

A NVIDIA afirma que o Nemotron 4 Super gera tokens até 5x mais rápido, mantendo a precisão de fronteira em tarefas de agentes, como código e trabalho com conhecimento empresarial. Esse dado vem de testes de código, matemática e multilíngue feitos pela própria empresa, e não de uso em produção.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Por que isso importa

![Um agente recebe a tarefa, chama o modelo, acumula contexto e gera respostas a cada passo.](figuras/02-por-que-isso-importa.png)

_Um agente recebe a tarefa, chama o modelo, acumula contexto e gera respostas a cada passo._

Um agente de IA é um programa que recebe uma tarefa e executa uma sequência de passos sozinho, geralmente chamando o modelo várias vezes. Ele guarda o histórico do que já fez em uma área chamada contexto. Quanto mais contexto acumula, mais informação o modelo precisa processar a cada passo, e por isso cada resposta tende a demorar mais. Em tarefas longas de código, esse atraso se acumula e pesa tanto para quem espera o resultado quanto para quem mantém o servidor.

Por isso a promessa da NVIDIA tem como foco agentes que rodam por muito tempo. A família Nemotron 4 foi descrita pela empresa como feita para agentes de código e de trabalho com conhecimento, que cobrem planejamento complexo, fluxos especializados e tarefas rotineiras de alto volume. Segundo a NVIDIA, a família foi construída com dados, agentes de treinamento e experiência da Nemotron Coalition, que reúne parceiros como Baseten, H Company, Mistral, NAVER, Nous Research e Perplexity.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Nemotron 4 Super: o primeiro da família

A NVIDIA descreve o Nemotron 4 como uma família de modelos abertos e multimodais de fronteira, feitos para agentes de longa duração em código e trabalho com conhecimento. O Super é o primeiro a estrear, e Ultra e Lightning vêm depois, cada um dimensionado para uma faixa de precisão, desempenho e uso de computação.

A arquitetura é o que a empresa usa para explicar o ganho. Segundo o anúncio, ela foi feita para que o agente continue rápido conforme o contexto cresce, e para atender mais usuários por GPU. Na prática, isso quer dizer que a mesma máquina consegue atender mais pedidos ao mesmo tempo. O anúncio não detalha como essa arquitetura funciona por dentro, então o que se pode afirmar é o efeito declarado: manter o agente rápido com contexto grande e aumentar a capacidade por máquina.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Os números

![O anúncio cita até 5 vezes mais vazão em benchmarks de código, matemática e multilíngue.](figuras/04-os-numeros.png)

_O anúncio cita até 5 vezes mais vazão em benchmarks de código, matemática e multilíngue._

Os números do anúncio são da NVIDIA e medem situações específicas. Leia cada um com o que ele significa e o que não permite concluir.

- Até 5x de vazão: o Nemotron 4 Super atinge até 5x mais vazão em benchmarks de código, matemática e multilíngue. Vazão é o volume de tokens gerados por unidade de tempo. Esse número mede o modelo executando o teste, e não o tempo que você espera pela resposta de uma tarefa. Não dá para concluir daí que sua tarefa ficará 5x mais rápida.
- Até 60% de ganho de precisão: parceiros como CrowdStrike, Microsoft, Rockwell Automation e Salesforce relatam esse ganho depois de fazer post-training dos modelos Nemotron com os próprios dados. Ele vale para o caso de cada empresa, não para qualquer uso do modelo.
- Até 3x de inferência mais rápida: é o mesmo grupo de parceiros, com o mesmo tipo de ajuste com dados próprios. Inferência é o momento em que o modelo gera a resposta. O número depende do caso de cada empresa.
- 97% das tentativas: em avaliação de robótica do GR00T 2, um robô montou cada um de três brinquedos diferentes em pelo menos 97% das tentativas, com um agente de raciocínio. Sem esse agente, o intervalo ficou entre 71% e 84%.
- 1 bilhão para 5 bilhões de parâmetros: o CodonFM 5B é 5x maior que a versão anterior, de 1 bilhão de parâmetros. Aqui o 5x é tamanho do modelo, e não velocidade.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## A prova dos parceiros

![O ganho relatado pelos parceiros depende de post-training com dados de cada empresa.](figuras/05-a-prova-dos-parceiros.png)

_O ganho relatado pelos parceiros depende de post-training com dados de cada empresa._

A NVIDIA cita quatro parceiros que testaram a família com os próprios dados: CrowdStrike, Microsoft, Rockwell Automation e Salesforce. Eles relatam ganhos de até 60% em precisão e de até 3x em velocidade de inferência, obtidos com post-training do Nemotron usando dados de cada empresa.

Isso tem uma consequência prática. O ganho não aparece só por instalar o modelo. Ele depende de treinar o modelo com dados próprios, o que exige tempo, preparação dos dados e avaliação. Para quem quer reproduzir o resultado, o custo está nesse ajuste, não no download.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Nemotron 3.5 Decision

O Nemotron 3.5 Decision é o primeiro modelo de decisão da família Nemotron aberta. Ele é compacto, com 8 bilhões de parâmetros, e foi pensado para escolhas rápidas dentro de um conjunto definido de opções. Exemplos de decisão são classificar um documento ou um chamado, escolher qual modelo ou ferramenta usar, ou verificar se uma ação proposta atende a critérios definidos.

Ele também decide quando escalar a tarefa para um modelo maior ou para uma pessoa, quando a decisão exige raciocínio mais profundo. A NVIDIA diz que isso ajuda a manter o custo operacional baixo. Os pesos abertos permitem rodar o modelo no próprio ambiente ou na nuvem, com controle sobre versões, personalização e tratamento dos dados. Está previsto para meados de dezembro.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Model Risk Bench

O Model Risk Bench é um conjunto de avaliações lançado pela NVIDIA para ajudar setores e organizações a avaliar e tratar riscos de segurança de modelos. Ele cobre áreas como cibersegurança, proteção de dados, conteúdo, interação humano-IA e viés. A NVIDIA diz que o projeto reúne contribuições de Microsoft, de membros da Open Secure AI Alliance e do ecossistema mais amplo.

A Artificial Analysis também alinhou o seu Safety Index à Enterprise Model Risk Management Taxonomy, que está sendo apresentada no setor. Segundo o anúncio, as empresas podem aplicar mitigações, incluindo post-training quando couber, e reavaliar o comportamento do modelo depois.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## GR00T 2: robôs que aprendem com demonstrações humanas

O GR00T 2 é um modelo aberto de ação para mundos, construído sobre o NVIDIA Cosmos. Ele permite que robôs executem tarefas de manipulação complexas, com várias etapas, que podem durar vários minutos. O modelo aprende com vídeos humanos e demonstrações feitas com dispositivos de mão, e depois transfere essas habilidades para robôs que nunca treinaram aquela tarefa.

A NVIDIA também liga a manipulação a um agente de raciocínio. Esse agente divide a tarefa em passos, dirige o robô por uma interface de programação, verifica o progresso e aciona habilidades de recuperação quando um objeto cai ou o trabalho trava. Empresas como Nexuni, Foxconn e Siemens estão testando o modelo em lavanderia robotizada, automação de fábricas de servidores e casos industriais. O acesso antecipado ao GR00T 2 está previsto para breve.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Alpamayo 2 Edge: autonomia além dos carros

O Alpamayo 2 Edge leva a mobilidade autônoma para veículos industriais, humanoides, robôs móveis e quadrúpedes. É um modelo de robótica com 2 bilhões de parâmetros, que percebe o ambiente, entende instruções e raciocina sobre o próximo passo para navegar em ambientes internos e externos. Ele já está disponível, e a variante de robótica estava prevista para a mesma semana do anúncio.

Desenvolvedores podem personalizar o modelo para logística, agricultura, mineração e construção, usando receitas de post-training. A NVIDIA também apresentou uma receita de treinamento com mistura de especialistas e um roteador aprendido, que seleciona ou combina especialistas de navegação para tarefas como direção fora de estrada e estacionamento. Caterpillar, Windmill AI, Serve Robotics, PORT e Quantum Systems aparecem como parceiros em testes ou adaptações.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Kumo: modelos para dados estruturados

O Kumo é um conjunto de modelos preditivos abertos para dados estruturados, isto é, tabelas de negócio organizadas em linhas e colunas. Ele faz parte do NVIDIA Agent Knowledge Foundation. A novidade é o Kumo Transaction, um modelo de fundação com um blueprint, feito para transformar dados transacionais em inteligência proprietária da empresa.

Com o Kumo, a empresa treina modelos próprios com os próprios dados para identificar padrões suspeitos de transação, reduzir perdas por fraude, fazer recomendações personalizadas, prever risco de crédito e demanda. Segundo a NVIDIA, DoorDash, Expedia Group e PayPal usam esses modelos e ferramentas em casos como previsão de pagamentos falhos e fraude de primeira parte, recomendação de restaurantes e previsão de demanda de viagens. As bibliotecas do Kumo Engine estão disponíveis no GitHub.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## CodonFM 5B: biologia digital

O CodonFM 5B é um modelo aberto da NVIDIA BioNeMo, desenvolvido com o Arc Institute. Ele foi feito para tratar mutações silenciosas no RNA, que são mudanças sem efeito aparente na proteína mas que podem ter impacto na saúde humana e em doenças. Segundo a NVIDIA, o modelo capta informação genética sutil que modelos menores deixam passar, o que pode revelar causas de câncer que ficavam escondidas.

A NVIDIA indica uso em pesquisa científica básica, diagnósticos e desenho terapêutico, incluindo imunoterapia CAR-T, design de anticorpos, desenvolvimento de vacinas e fabricação de peptídeos. A empresa Therna Biosciences usa o CodonFM para desenhar medicamentos individualizados. O modelo está disponível agora.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## O que muda para você

Se você usa agentes de IA em tarefas longas, a mudança anunciada é a promessa de manter a velocidade com contexto crescente. Mas o anúncio não diz quanto isso vai economizar no seu caso. Para o Nemotron 4 Super, o que existe hoje são números de benchmark da NVIDIA e relatos de parceiros com dados próprios.

Exemplo: imagine um time que roda um agente de código em uma tarefa que dura horas. Hoje, a cada passo, o agente processa um histórico cada vez maior. Se o modelo mantiver a velocidade conforme esse histórico cresce, a espera do time tende a ser menor no fim da sessão. Para saber se isso vale na prática, o time precisa medir o tempo das próprias tarefas com o modelo, e não usar o 5x do anúncio como previsão.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## O que conferir

Antes de planejar qualquer adoção, separe o que foi medido do que ainda é promessa. O 5x é vazão em benchmark de código, matemática e multilíngue, medida pela NVIDIA. O ganho de até 60% em precisão e de até 3x em inferência vem de parceiros que treinaram o modelo com dados próprios, e não de um teste padrão.

Confira também a data. O Nemotron 4 Super está previsto para o início de 2027, e Ultra e Lightning chegam depois. Nenhum deles está disponível para o público no momento do anúncio, então qualquer plano precisa considerar esse prazo. O Nemotron 3.5 Decision tem previsão para meados de dezembro. Por fim, os resultados de robótica do GR00T 2 dependem de um agente de raciocínio e de tarefas específicas, e não se aplicam automaticamente a outros robôs.

- Vazão mede tokens por tempo, não o tempo de resposta de uma tarefa.
- Os ganhos de parceiros dependem de post-training com dados de cada empresa.
- Nenhum modelo da família Nemotron 4 estava disponível para o público no anúncio.
- Os resultados de GR00T 2 valem para as tarefas e o agente de raciocínio testados.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Glossário

- Agente de IA: programa que executa uma sequência de passos para cumprir uma tarefa, chamando um modelo de IA repetidamente.
- Benchmark: teste padronizado que mede o desempenho de um modelo em uma tarefa definida.
- Contexto: o histórico de informações que o modelo considera a cada passo de uma tarefa.
- GPU: processador gráfico muito usado para rodar modelos de IA.
- Inferência: o momento em que o modelo gera uma resposta a partir de uma entrada.
- Mistura de especialistas: arquitetura em que partes diferentes do modelo são ativadas conforme a tarefa.
- Parâmetro: cada um dos valores internos que o modelo aprende no treinamento; a quantidade indica o tamanho do modelo.
- Pesos abertos: modelo cujos pesos são disponibilizados para rodar, adaptar e controlar em ambiente próprio.
- Post-training: ajuste feito depois do treinamento principal, usando dados específicos de quem vai usar o modelo.
- Token: pedaço de texto que o modelo lê ou gera; a vazão é medida em tokens por tempo.
- Vazão: volume de tokens que um sistema gera por unidade de tempo.

## Para onde ir depois

- Leia o anúncio oficial da NVIDIA no newsroom, onde estão os textos completos de cada novidade citada nesta apostila.
- Quando o Nemotron 4 Super estiver disponível, meça o tempo das suas próprias tarefas antes de trocar de modelo.
- Se você pretende ajustar um modelo com dados próprios, avalie primeiro o que precisa melhorar, porque os ganhos relatados dependem desse ajuste.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Além do vídeo

- Coalizão Nemotron com contribuições de Baseten, H Company, Mistral, NAVER, Nous Research e Perplexity, além de parceiros de cibersegurança como Reversing Labs e Veracode.
- Parceiros de software e dados Applied Compute, Cartesia, Cognition, Databricks, Inferact e RadixArk, que entram na coalizão para desenvolvimento, treinamento e implantação de modelos.
- Disponibilidade dos modelos abertos da NVIDIA no Hugging Face, OpenRouter e outras plataformas.
- Modelos de decisão e de risco citados no anúncio, com contribuições de Alice, Cisco, Gray Swan, Hugging Face, MITRE, Reflection e Scale AI no Model Risk Bench.
- Implantação de modelos personalizados como microsserviços NVIDIA NIM na Red Hat AI Factory e em outras plataformas corporativas.
