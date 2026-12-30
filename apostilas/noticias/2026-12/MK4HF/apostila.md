# O Nemotron de 2 trilhões deve ativar 5% por token

_2026-12-30 · noticia_

A NVIDIA prevê para mais adiante em 2027 um modelo Nemotron de cerca de 2 trilhões de parâmetros que ativa só 100 bilhões por token, ou 5% do total, os números são de George Grigorev, pesquisador de pré-treinamento da NVIDIA, em entrevista ao podcast MTS. Esta apostila ensina a ler essa notícia do começo ao fim: o que é parâmetro, o que é token, como a arquitetura de mistura de especialistas permite que um modelo gigante trabalhe pouco a cada passo e por que a mesma proporção de 5% já aparece no Nemotron 4 Super, anunciado em 1º de dezembro de 2026 e previsto para o início de 2027. Você vai entender as alegações de velocidade, até cinco vezes mais tokens por segundo do Super contra o Nemotron 3 Ultra Base e a meta de seis vezes ligada à plataforma Vera Rubin —, o que é a atenção esparsa e qual é o risco que ela carrega. No fim, você saberá montar a régua que importa no dia a dia: uma tabela com os modelos que usa hoje, os parâmetros ativos de cada um e os tokens por segundo que ele entrega na sua tarefa, além de saber onde testar e baixar os Nemotron abertos que já existem.

## O fato

A NVIDIA prevê para 2027 um modelo de cerca de 2 trilhões de parâmetros na família Nemotron, dos quais 100 bilhões ficam ativos a cada token, 5% do total. Quem deu os números foi George Grigorev, pesquisador de pré-treinamento da NVIDIA, em entrevista ao podcast MTS, divulgada no X: mais adiante no ano que vem, a empresa deve lançar o maior modelo da linha, com cerca de 2 trilhões de parâmetros, dos quais 100 bilhões ficam ativos. O prazo citado é mais adiante em 2027, sem mês definido.

O modelo leva o nome da Nemotron, a família de modelos abertos da NVIDIA para agentes de IA. A mesma proporção de 5% aparece no Nemotron 4 Super, o primeiro da nova linha a chegar: cerca de 400 bilhões de parâmetros, com 20 bilhões ativos em cada token. O Super foi anunciado em 1º de dezembro de 2026, e a disponibilidade está prevista para o início de 2027.

A notícia é menos sobre um recorde de tamanho e mais sobre como esse tamanho é posto para trabalhar. Quando apenas 5% do modelo entra em ação a cada token, o número anunciado deixa de ser a régua de desempenho. O que pesa na prática é a dupla parâmetros ativos e tokens por segundo: é ela que decide se um agente responde rápido e barato na tarefa que você roda.

## Por que isso importa

Parâmetro é a informação que o modelo guarda do que aprendeu no treinamento. A contagem total diz o tamanho do modelo; não diz quanto trabalho ele faz para escrever uma palavra. O trabalho por token depende de quantos desses pesos são consultados e combinados naquele passo, e é aí que a arquitetura de mistura de especialistas entra.

Num modelo assim, os parâmetros ficam organizados em grupos, os especialistas. Para cada token, o modelo escolhe quais grupos entram em ação e ignora o resto. Isso permite crescer a capacidade total sem crescer na mesma proporção o custo de gerar cada pedaço de texto. É o caminho que a NVIDIA descreve para a linha Nemotron: modelos abertos com eficiência e acurácia para construir agentes especializados.

Para quem trabalha com agentes, isso aparece no bolso e no relógio. A própria documentação da linha Nemotron liga os modelos de maior vazão a agentes que pensam mais rápido, geram respostas de acurácia mais alta e reduzem o custo de inferência. Numa tarefa de vários passos, planejar, chamar ferramentas, ler o resultado, corrigir —, a diferença de velocidade se multiplica pelo número de passos.

O recorte importa: Os números do modelo de 2 trilhões vêm de uma entrevista e ainda não viraram ficha de modelo. A lição, porém, vale hoje, porque a proporção de 5% já está no Nemotron 4 Super, o lançamento que vem antes.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## O gigante de 2 trilhões: os números da entrevista

São cerca de 2 trilhões de parâmetros, cinco vezes o total do Nemotron 4 Super. Desses, 100 bilhões ficam ativos por token. A conta fecha com a proporção citada: 5% de 2 trilhões são 100 bilhões, do mesmo jeito que 5% dos cerca de 400 bilhões do Super são os 20 bilhões ativos mencionados por Grigorev.

O prazo citado é mais adiante em 2027, sem mês nem trimestre definido. É uma previsão de rota de pré-treinamento, e não uma data de lançamento publicada em comunicado.

Um cuidado de origem que muda como se lê tudo isso: até aqui, os números do modelo de 2 trilhões existem na entrevista. A NVIDIA não publicou comunicado, ficha de modelo, licença, requisitos de hardware nem benchmarks para ele, e não há avaliação independente, sem pesos, sem teste de terceiros e sem relatório técnico. Por isso a cifra é rota, e não especificação.

Isso vale também para a palavra "aberto". A documentação descreve a linha Nemotron como família de modelos abertos, com pesos, dados de treinamento e receitas publicados; essa descrição não confirma, por si, que o modelo de 2 trilhões saia com pesos abertos ou com qual licença.

## Como a arquitetura MoE faz um modelo enorme trabalhar pouco

MoE é a mistura de especialistas (mixture of experts). Em vez de acionar toda a rede de uma vez, o modelo divide os parâmetros em grupos, os especialistas, e, a cada token, seleciona quais entram em ação. O resto fica de fora daquela conta, sem participar do cálculo daquele passo.

Token é cada pedaço de texto que o modelo lê ou escreve: pode ser uma palavra inteira ou parte dela. Como a escolha de especialistas acontece a cada token, uma mesma frase pode começar apoiada num grupo de parâmetros e terminar em outro bem diferente. É por isso que a unidade que importa não é "parâmetros do modelo" e sim "parâmetros ativos por token".

Imagine que uma biblioteca com dois milhões de livros atende um leitor por vez e chama só as cinco estantes necessárias à pergunta. A coleção inteira existe e ocupa espaço, mas o trabalho do atendimento é proporcional às estantes abertas, não ao número total de livros. O MoE faz a mesma coisa com os pesos: a memória total continua grande; o cálculo por token é pequeno.

A linha atual já trabalha nesse padrão, e os números ajudam a fixar a leitura. O Nemotron 3.5 Super VL é um MoE de 120 bilhões de parâmetros que ativa 12 bilhões por token. O Nemotron 3.5 Lightning é um MoE de 30 bilhões com 3 bilhões ativos. O Nemotron 3 Ultra aparece como 550B A55B: 550 bilhões de parâmetros no total, 55 bilhões ativos. A letra A antes do número é exatamente isso: os ativos por token.

Outra peça que aparece na descrição da linha Nemotron 3 é o híbrido Mamba-Transformer, que combina tipos diferentes de bloco de leitura de sequência num mesmo MoE, com janela de contexto de 1 milhão de tokens, voltado a aplicações agênticas de alta vazão.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## Nemotron 4 Super: o primeiro da linha a chegar

A NVIDIA anunciou o Nemotron 4 Super em 1º de dezembro de 2026, no comunicado sobre seus modelos abertos para empresas e indústrias, e prevê a disponibilidade para o início de 2027. Anúncio e lançamento são datas diferentes: em dezembro ele foi apresentado; o acesso ao modelo está marcado para depois.

Grigorev citou cerca de 400 bilhões de parâmetros, com 20 bilhões ativos em cada token, a mesma proporção de 5% do modelo gigante. Esses números da contagem não estão no comunicado escrito da NVIDIA; a leitura de ficha completa fica para quando houver relatório técnico e weights publicados.

O Nemotron 4 foi descrito como uma família de modelos de pesos abertos e multimodais para agentes longos de programação e de trabalho com conhecimento corporativo, em três níveis: o Super primeiro, previsto para o início de 2027; o Ultra, para planejamento avançado e raciocínio mais profundo, depois do Super, sem data; e o Lightning, para tarefas de rotina em alto volume, também depois do Super e sem data.

A ideia-chave apresentada para o Nemotron 4 é a atenção esparsa: em vez de ponderar toda a contexto com o mesmo peso, o modelo foca no que é relevante naquele momento. A NVIDIA alega até 90% menos demanda de computação e até cinco vezes mais vazão no Super.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## Sparse attention: o outro corte de custo do Nemotron 4

Mistura de especialistas e atenção esparsa cortam custo em dois eixos diferentes, e é comum confundi-los. O MoE decide quantos parâmetros participam do cálculo daquele token. A atenção esparsa decide qual parte do contexto aquele token vai olhar. Um modelo pode usar as duas coisas ao mesmo tempo, e é essa a dupla que aparece na descrição do Nemotron 4.

O número de 90% precisa do recorte certo: Ele se refere ao compute da atenção em comparação com a atenção densa, e vem escrito como teto ("até"), não como média de workload. Não foram publicados carga de trabalho, tamanho de contexto nem método de medição junto com a cifra, e o valor não é economia de ponta a ponta na sua fatura de inferência.

A literatura sobre atenção esparsa aponta um risco específico: poucas cabeças de atenção carregam o token decisivo, e um resumo agrupado dilui essa informação. Um estudo citado na discussão técnica encontrou recuperação de várias chaves subindo de 54,1% para 97,5% quando justamente essas cabeças voltaram a usar atenção cheia. A falha é silenciosa: se uma declaração crítica fica de fora da seleção, a consulta erra e o restante do raciocínio segue com contexto errado, sem mensagem de erro.

A pergunta que decide quanto desse risco você herda é se a esparsidade é nativa do treinamento ou encaixada depois num modelo denso, a pesquisa citada indica que a esparsidade treinada de origem preserva muito melhor a recuperação. Para o Nemotron 4, isso ainda não foi publicado. É a primeira coisa a olhar quando sair o relatório técnico.

A boa notícia para quem constrói agentes é que essa fraqueza tem contra-medida fora do modelo: uma consulta exata por símbolo, num índice ou grafo à parte, não depende do seletor de atenção. Se o seletor derruba um item, a busca exata continua respondendo.

Fonte: <https://forums.developer.nvidia.com/t/nemotron-4-persistent-memory-sparse-attention-for-focus-a-component-catalog-for-the-whole-picture/391643>

## Velocidade: o que significam os cinco vezes e os seis vezes

Grigorev citou um ganho de seis vezes e ligou esse ritmo aos servidores da plataforma Vera Rubin. A NVIDIA descreve o Vera Rubin como uma plataforma que entra em produção plena, com fabricantes de servidores montando os sistemas em escala. Seis vezes, nesse caso, é a meta associada à plataforma, não é resultado medido no modelo de 2 trilhões.

No Nemotron 4 Super, a empresa informou até cinco vezes mais tokens por segundo. A comparação é com o Nemotron 3 Ultra Base, em pontuações parecidas no MMLU-Pro e no Math-500. Ou seja: a vazão subiu mantendo o nível de acurácia desses dois conjuntos de testes, e não porque o modelo tenha ficado pior ou melhor neles.

Esse número é reportado em slides e é uma alegação de vazão, não de acurácia. A carga de trabalho exata, o tamanho de contexto usado na medição e uma medição independente por terceiros ainda não foram publicados. Isso não invalida o ganho; define até onde ele pode ser usado como promessa para a sua tarefa.

Os três números que circulam com a notícia são de naturezas diferentes e não devem ser trocados entre si: os cinco vezes são do Nemotron 4 Super contra o Nemotron 3 Ultra Base; os seis vezes são a meta ligada aos servidores Vera Rubin; e nada ainda foi medido no modelo de 2 trilhões.

Como ler qualquer promessa de velocidade, então: pergunte contra qual modelo foi medido, em qual tarefa, com qual tamanho de contexto e por quem. Se alguma dessas quatro respostas não existe, o número é indicador de direção, não resultado.

Fonte: <https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

## O que é um modelo aberto na família Nemotron

Aberto, na descrição oficial da linha, quer dizer três coisas juntas: pesos abertos, dados de treinamento abertos e receitas de treinamento publicadas. Os pesos e os dados ficam disponíveis na Hugging Face para você avaliar antes de colocar em produção, e os relatórios técnicos com os passos necessários para recriar os modelos são liberados.

Do lado dos dados, a coleção inclui mais de 12 trilhões de tokens de pré-treinamento em raciocínio, programação e segurança multilíngue, e mais de 60 milhões de amostras de pós-treinamento, cobrindo o ciclo inteiro, do modelo de base ao fluxo de agente. Nos dados multimodais, três conjuntos de visão e linguagem reúnem mais de 14 milhões de pares imagem-texto.

Isso muda o seu trabalho de duas formas. Primeiro, dá para auditar: ver os pesos, ver os dados, ler o relatório e reproduzir antes de assinar a arquitetura. Segundo, dá para customizar: a linha é descrita como treinável e ajustável para domínio específico, com receitas e dados públicos que reduzem a dependência de conjuntos opacos.

Para implantar, a documentação cita frameworks abertos, vLLM, SGLang, Ollama e llama.cpp, rodando em GPUs NVIDIA do edge ao data center, além dos endpoints empacotados como microserviços NVIDIA NIM. Também aparecem o NeMo Switchyard, biblioteca aberta de roteamento que manda cada passo de um fluxo de agente para o modelo mais capaz e eficiente, e o TensorRT-LLM, biblioteca aberta de otimização de inferência em tempo real para esses modelos.

Guardada a proporção: Nada disso é promessa sobre o modelo de 2 trilhões. É o que já vale para a linha publicada hoje, e é o chão sobre o qual você pode treinar a sua régua de comparação enquanto o gigante não chega.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## Como a linha Nemotron se divide hoje

A família não é um modelo só: Ela é organizada por papel, do laptop ao data center. Conhecer a divisão ajuda a ler qualquer notícia nova da linha, porque cada anúncio novo entra numa dessas faixas e a régua de escolha continua sendo a mesma, ativos por token e vazão na sua tarefa.

A descrição oficial separa os modelos por função e não por tamanho bruto. Isso reforça a lição central da notícia: dois modelos com o mesmo número de parâmetros totais podem servir para trabalhos completamente diferentes, dependendo de quantos parâmetros acordam a cada token.

- Bolt: Roda as tarefas agênticas do dia a dia em laptops, equilibrando velocidade e inteligência para raciocínio em vários passos, chamada de ferramentas e navegação na web.
- Nano: Prioriza custo menor com alta acurácia para subagentes especializados; a variante Nano Omni, de 30B com 3B ativos (30B A3B), entende vídeo, áudio, imagem e texto num modelo só, para fluxos como uso de computador, inteligência sobre documentos e compreensão de vídeo e áudio.
- Lightning: Eficiência máxima para tarefas especializadas de agentes sempre ligados; o Nemotron 3.5 Lightning é um MoE de 30B com 3B parâmetros ativos e se ajusta com facilidade para acurácia de domínio.
- Super: Eficiência máxima com acurácia de ponta em raciocínio, chamada de ferramentas e tarefas agênticas multimodais; o Nemotron 3.5 Super VL é um MoE de 120B com 12B ativos, combinando visão, raciocínio e uso de ferramentas num único modelo.
- Ultra: Para as aplicações que exigem a maior acurácia de raciocínio em tarefas agênticas complexas; o Nemotron 3 Ultra é um 550B A55B, voltado a fluxos multiagente de empresa, como atendimento automatizado, cadeia de suprimentos e segurança de TI.
- Fora do eixo texto, a linha tem ainda modelos de understanding visual, recuperação agêntica (Retrieval), fala (Speech) e segurança (Safety), com detecção de jailbreak, moderação de conteúdo e detecção de dados pessoais.
- No caminho de customização, a documentação cita bibliotecas abertas como NeMo para dados e treinamento, além de roteamento com NeMo Switchyard e inferência otimizada com TensorRT-LLM.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## Os números

Cada número abaixo vem com o que ele mede, contra o que foi comparado e até onde ele pode ser usado. Boa parte deles ainda é cifra de entrevista ou de slide, e o recorte é o que evita a leitura errada.

- Cerca de 2 trilhões de parâmetros: Tamanho total previsto para o maior modelo da Nemotron, citado na entrevista de George Grigorev; é cinco vezes o total do Nemotron 4 Super e corresponde a uma previsão para mais adiante em 2027, não a um modelo publicado.
- 5%: a proporção entre ativos e total, no gigante previsto e no Nemotron 4 Super; é o índice que compara modelos de tamanhos diferentes entre si.
- Cerca de 400 bilhões de parâmetros, com 20 bilhões ativos: contagem citada por Grigorev para o Nemotron 4 Super; não está publicada no comunicado escrito da NVIDIA.
- 1º de dezembro de 2026: data do anúncio do Nemotron 4 Super; não é data de disponibilidade.
- Início de 2027: Janela prevista para a chegada do Nemotron 4 Super.
- Fim de 2027: Janela prevista para o modelo de 2 trilhões, a partir da expressão "mais adiante no ano que vem" usada na entrevista.
- Até cinco vezes mais tokens por segundo: Vazão informada para o Nemotron 4 Super, medida contra o Nemotron 3 Ultra Base com pontuações parecidas no MMLU-Pro e no Math-500; é alegação de vazão, sem carga de trabalho nem medição independente publicados, e não é número do modelo de 2 trilhões.
- Seis vezes: Ganho citado por Grigorev e ligado aos servidores da plataforma Vera Rubin; é meta de ritmo associada à plataforma, não resultado medido no modelo gigante.
- Até 90% menos demanda de computação: Economia de compute da atenção esparsa em relação à atenção densa, no Nemotron 4; é teto, não média, e não é economia de ponta a ponta.
- Contexto de 1 milhão de tokens: Característica descrita para a família Nemotron 3; não há janela de contexto publicada para o Nemotron 4, então esse número não se transfere.
- 550B A55B, 120B com 12B ativos e 30B com 3B ativos: fichas resumidas de Nemotron 3 Ultra, Nemotron 3.5 Super VL e Nemotron 3.5 Lightning, hoje; mostram como se lê total e ativo lado a lado.
- Mais de 12 trilhões de tokens de pré-treinamento e mais de 60 milhões de amostras de pós-treinamento: volume de dados abertos publicados para a família, o que sustenta a promessa de auditar antes de pôr em produção.
- Mais de 14 milhões de pares imagem-texto: Soma dos três conjuntos multimodais de visão e linguagem da linha.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## O que muda para você

A mudança concreta não é esperar por 2027: É trocar a régua que você usa hoje. Imagine que você mantém um agente que lê repositório e responde perguntas sobre o código, e tem duas opções na mesa: um modelo grande, muito anunciado, e um modelo bem menor em total, mas com poucos parâmetros ativos. Sem medir, o instinto é escolher pelo tamanho. Com a tabela certa, a escolha pode sair exatamente ao contrário, um modelo com menos parâmetros ativos pode responder mais rápido que um maior.

O exemplo abaixo usa apenas as categorias que a notícia e a documentação sustentam: total, ativos por token, tokens por segundo medidos por você e qualidade na sua tarefa. Os valores são os que saem do seu teste, e não números de catálogo.

Esse exercício faz sentido porque a comparação pública já é feita assim: os cinco vezes mais tokens por segundo do Nemotron 4 Super foram informados contra o Nemotron 3 Ultra Base mantendo pontuações parecidas no MMLU-Pro e no Math-500, isto é, vazão maior sob a mesma qualidade de referência. Fazer o mesmo na sua casa significa comparar velocidade só quando a acurácia na sua tarefa está equilibrada.

Monte o seu caso em quatro colunas: O nome e a variante que você usa de fato, os parâmetros totais e os ativos por token, os tokens por segundo que aquele modelo entrega na sua tarefa medida e a nota de qualidade na mesma tarefa. Com a tabela pronta, a pergunta deixa de ser "qual é o maior?" e passa a ser "qual entrega mais tokens por segundo mantendo a qualidade que eu aceito?".

- Coluna 1, modelo e variante: Anote exatamente o que está rodando, porque base, instruções e versões quantizadas entregam vazões diferentes.
- Coluna 2, total e ativos: A ficha do modelo traz os dois números; se só aparece o total, a comparação de custo por token fica incompleta.
- Coluna 3, tokens por segundo na sua tarefa: rode uma tarefa real sua e registre quantos tokens a resposta tem e em quanto tempo ela saiu; esse é o número que o seu usuário sente.
- Coluna 4, qualidade na mesma tarefa: Anote o que você aceita sem reescrever, para não comparar velocidade de um modelo que erra contra velocidade de um que acerta.
- Leitura final: Quando o Nemotron 4 Super chegar, no início de 2027, e o modelo de 2 trilhões aparecer depois, a sua tabela já estará pronta para recebê-los na mesma régua.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## O que fazer hoje

![A rotina começa agora: planilha com os modelos usados e os parâmetros ativos copiados da f](figuras/12-o-que-fazer-hoje.png)

_A rotina começa agora: planilha com os modelos usados e os parâmetros ativos copiados da f_

Nada aqui depende do modelo de 2 trilhões existir. A rotina de comparação pode ser montada agora, com os modelos abertos que já estão publicados, e é ela que vai transformar a próxima notícia em decisão em vez de curiosidade.

1. Abra uma planilha e monte uma lista curta com os modelos que você usa hoje, um por linha, com nome e variante exatos. Resultado esperado: uma lista fechada de candidatos, sem modelos genéricos.
2. Para cada linha, preencha os parâmetros totais e os parâmetros ativos por token, copiados da ficha do modelo. Resultado esperado: a coluna de ativos preenchida, que é o número que pesa na comparação.
3. Escolha uma tarefa real e repetível do seu trabalho e rode-a em cada modelo da lista, registrando os tokens por segundo entregues. Resultado esperado: uma coluna de velocidade medida na sua máquina, e não no anúncio.
4. Anote ao lado a qualidade na mesma tarefa, marcando o que você aproveita sem reescrever. Resultado esperado: velocidade e qualidade lado a lado na mesma linha, condição para a comparação fazer sentido.
5. Compare os candidatos por ativos e tokens por segundo, e não pelo tamanho anunciado. Resultado esperado: uma decisão escrita sobre qual modelo fica para o trabalho de alto volume e qual fica para os passos difíceis.
6. Prove um Nemotron aberto onde eles estão publicados: a demo no OpenRouter, a chamada via NVIDIA NIM ou o download dos pesos na Hugging Face, com o relatório técnico junto. Resultado esperado: o mesmo teste da sua planilha rodando em um modelo da linha, com pesos e dados auditáveis.
7. Se o seu fluxo é de agentes longos, teste o caminho de implantação descrito na documentação, com vLLM, SGLang, Ollama ou llama.cpp em GPUs NVIDIA, e avalie o roteamento com NeMo Switchyard entre um modelo rápido e um modelo de fronteira. Resultado esperado: passos de alto volume indo para o modelo mais barato que os resolve, e raciocínio difícil reservado ao modelo maior.
8. Baixe também os conjuntos de dados abertos da linha, de pré e pós-treinamento, para avaliar e ajustar modelo no seu domínio. Resultado esperado: você tem como treinar ou afinar sem depender de dado opaco.
9. Mantenha a régua como constante: Um roteiro fixo de tarefas e medições, rodado do mesmo jeito a cada troca de modelo. Resultado esperado: quando o Nemotron 4 Super chegar, a comparação dele com a sua base atual leva minutos, não semanas.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## O que conferir antes de confiar

Notícia de roadmap tem uma regra de ouro: Cada número carrega a etiqueta de onde ele veio. Aqui, parte das cifras é entrevista, parte é slide e parte é comunicado escrito, e elas não valem a mesma coisa.

Os itens abaixo são a lista de checagem antes de usar qualquer um desses números numa decisão de arquitetura ou numa apresentação.

- Origem: Os números do modelo de 2 trilhões vêm de entrevista ao podcast MTS, em trecho publicado no X; a NVIDIA não publicou comunicado, ficha de modelo, licença, requisitos de hardware nem benchmarks para ele.
- Data: "mais adiante no ano que vem" é algum ponto mais à frente em 2027, sem mês; previsão não é calendário de lançamento.
- Anunciado não é disponível: O Nemotron 4 Super foi anunciado em 1º de dezembro de 2026 e tem disponibilidade prevista para o início de 2027.
- Abertura: A documentação descreve a família Nemotron como modelos abertos, com pesos, dados e receitas publicados; para o modelo de 2 trilhões não há licença publicada, então a etiqueta "aberto" ainda não se aplica a ele.
- Não herde contexto: O Nemotron 3 é descrito com janela de 1 milhão de tokens; nenhuma janela foi publicada para o Nemotron 4, e tamanho de contexto de uma geração não vale para a outra.
- Recorte dos cinco vezes: É vazão do Nemotron 4 Super contra o Nemotron 3 Ultra Base, com pontuações parecidas no MMLU-Pro e no Math-500; é alegação de throughput, não de acurácia, e não tem carga de trabalho, tamanho de contexto nem medição independente publicados.
- Recorte dos seis vezes: É o ganho de velocidade que Grigorev citou ao falar do Nemotron 4 Super, ligado à meta de processar mais tokens por segundo nos servidores Vera Rubin.
- Recorte dos 90%: É economia de compute da atenção esparsa contra a atenção densa, escrita como teto; não é economia de ponta a ponta nem custo menor garantido na sua fatura.
- Risco da atenção esparsa: Pesquisa independente sobre a técnica mostra que poucas cabeças carregam o token decisivo e que a recuperação de várias chaves subiu de 54,1% para 97,5% quando essas cabeças voltaram à atenção cheia; a falha é silenciosa, com resposta fluida sobre contexto errado. Isso é risco da técnica em geral, não medição feita no Nemotron 4.
- Pergunta em aberto sobre a esparsidade: Não foi publicado se ela é nativa de treinamento ou aplicada depois sobre um modelo denso, diferença que a literatura associa a preservar melhor a recuperação.
- Provisório: Tamanhos reportados em slides valem até a ficha de modelo sair; contagem de parâmetros, licença e janela de contexto podem mudar.
- Sem terceiros: Não existe avaliação independente do Nemotron 4 no momento, sem pesos publicados, sem benchmark de terceiros e sem relatório técnico.
- Acurácia não está na conversa: Nenhuma cifra de velocidade desta notícia vem acompanhada de resultado próprio do modelo de 2 trilhões em MMLU-Pro, Math-500 ou qualquer outro teste.
- Hipótese, não fato: A leitura de que menos parâmetros ativos por token significam menos trabalho para gerar cada pedaço de texto é o princípio da arquitetura; o ganho real depende de hardware, contexto e implementação.

Fonte: <https://forums.developer.nvidia.com/t/nemotron-4-persistent-memory-sparse-attention-for-focus-a-component-catalog-for-the-whole-picture/391643>

## Glossário

- Parâmetro: A informação que o modelo guarda do que aprendeu no treinamento; a contagem total mede o tamanho do modelo, não o trabalho dele por palavra.
- Token: Cada pedaço de texto que o modelo lê ou escreve, uma palavra inteira ou parte dela.
- Parâmetros ativos: Os grupos de parâmetros que entram em ação para gerar um token; é o número que pesa no custo e na latência.
- MoE (mistura de especialistas): Arquitetura que divide os parâmetros em grupos e escolhe, a cada token, quais entram em ação.
- A55B, A12B, A3B: Notação de ficha de modelo que indica quantos bilhões de parâmetros ficam ativos por token, ao lado do total.
- Atenção densa: Modo em que o modelo calcula pesos para todo o contexto, a cada token.
- Atenção esparsa (sparse attention): Modo em que o modelo olha só a parte do contexto considerada relevante naquele passo.
- Tokens por segundo: Medida de vazão de geração, o número que o usuário percebe como velocidade.
- Modelo base: Versão treinada sem a etapa final de ajuste para instruções; é o ponto de comparação usado nos números de velocidade.
- Model card (ficha de modelo): Página técnica que publica contagem de parâmetros, licença, janela de contexto e resultados de teste de um modelo.
- Weights abertos: Pesos do modelo publicados para download, permitindo inspecionar, avaliar e ajustar antes da produção.
- MMLU-Pro: Conjunto de testes de conhecimento e racioínio usado como referência de acurácia nas comparações citadas.
- Math-500: Conjunto de testes de matemática usado como referência de acurácia nas comparações citadas.
- Contexto (janela): Quantidade de texto que o modelo consegue considerar de uma vez; a linha Nemotron 3 é descrita com 1 milhão de tokens.
- NVIDIA NIM: Microserviços que empacotam os modelos como endpoint pronto para implantar em sistema com GPU.
- VLLM, SGLang, Ollama, llama.cpp: frameworks abertos de execução de modelos citados na documentação da linha.
- TensorRT-LLM: Biblioteca aberta da NVIDIA para otimizar inferência de grandes modelos de linguagem em GPUs NVIDIA.
- NeMo Switchyard: Biblioteca aberta de roteamento que escolhe, a cada passo de um fluxo de agente, o modelo mais capaz e eficiente.
- Vera Rubin: Plataforma de servidores da NVIDIA descrita como em produção plena, com fabricantes montando os sistemas em escala.
- Agente (workflow agêntico): Uso do modelo em várias etapas, com planejamento, chamada de ferramentas e verificação de resultado.
- Subagente: Agente especializado que resolve uma parte do fluxo, geralmente rodando num modelo menor e mais barato.
- Inferência: Fase de uso do modelo para gerar respostas, onde se medem velocidade e custo.

Fonte: <https://developer.nvidia.com/topics/ai/nemotron>

## Para onde ir depois

Acompanhar um anúncio deste tamanho é menos sobre o post do dia e mais sobre ter a régua pronta quando o modelo chegar. Os endereços abaixo são onde a ficha oficial, os pesos e as receitas aparecem primeiro.

O que praticar no intervalo: O circuito de medir tokens por segundo na sua própria tarefa, porque é ele que transforma a próxima notícia em decisão.

- Guarde a página oficial da família Nemotron para conferir modelos, conjuntos de dados, relatórios técnicos e receitas.
- Acompanhe a página da linha Nemotron na NVIDIA Developer, onde saem os guias de implantação com vLLM, SGLang e TensorRT-LLM e os starter kits de agentes.
- Siga o comunicado de 1º de dezembro de 2026 sobre os modelos abertos, que é o texto oficial por trás do Nemotron 4 Super.
- Consulte a página da plataforma Vera Rubin quando quiser entender a parte de hardware que sustenta as metas de ritmo.
- Leia a ficha do Nemotron 3 Ultra na NVIDIA Research para ver como uma geração anterior documenta total, ativos e testes, é o modelo de referência usado nos números de velocidade.
- Monte o hábito de espera ativa: Quando sair a ficha de modelo do Nemotron 4, compare janela de contexto, requisitos de GPU, relatório técnico e se a atenção esparsa é nativa de treinamento, as quatro informações que ainda não existem.
- Para treinar a mão, escolha hoje uma tarefa chata e repetitiva do seu time e rode o teste de vazão em dois modelos que você já usa; é assim que a tabela fica pronta antes do próximo anúncio.

Fonte: <https://www.nvidia.com/pt-br/ai-data-science/foundation-models/nemotron/>

## Além do vídeo

- A discussão do fórum sobre combinar a atenção esparsa do Nemotron 4 a uma camada de memória persistente com catálogo de componentes, em três andares: foco na janela, mapa sempre em contexto e consulta sob demanda.
- As recomendações de engenharia de memória citadas nesse mesmo material: manter um bloco fixo pequeno de 1 a 2 KB sempre no contexto e recuperar de 5 a 10 itens por turno, citando fonte e data.
- Os precedentes de mapa de repositório mencionados: parser com análise sintática e PageRank pessoal, grafo de código com subgrafos de vizinhança e ganho médio reportado de 32,8% em SWE-bench-Lite.
- Entre os sistemas de memória de referência estão Mem0, Zep/Graphiti, Letta/MemGPT e LangGraph/LangMem, com abordagem de memória híbrida em camadas.
- Os conjuntos de dados Nemotron Personas, sintéticos e voltados a soberania de IA, com coleções para países entre os quais o Brasil.
- As linhas Nemotron Retrieval, Nemotron Speech e Nemotron Safety, com as posições de liderança em leaderboards citadas na documentação da família.
- Os recursos de ajuste fino citados na página da linha, como o notebook e a documentação de fine-tuning com Unsloth e a customização do Nemotron 3 Nano com reforço hospedado no Prime Intellect Lab.
- O corpus sintético regional publicado com o Nemotron 3.5 Super VL: cerca de 2,83 trilhão de tokens em 22 idiomas, correalizado com o IIT Madras.
