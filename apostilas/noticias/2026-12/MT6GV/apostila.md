# O campo vazio é o que derruba sua IA de tabela

_2026-12-19 · noticia_

A IBM Research publicou o RAD-TFM, um jeito de adaptar o treino de modelos de base para tabelas ao dado que falta, sem pedir mais dados reais e sem mexer na arquitetura do modelo. A apostila explica o que é um modelo de base tabular, por que ele perde desempenho quando o vazio tem lógica própria de setor, e como a busca adversária por lacunas de otimalidade, presa a um alinhamento de domínio, redesenha a distribuição de tabelas sintéticas do treino. Você vai entender os números do anúncio um por um — até 10,8 pontos percentuais de AUC normalizada no TabPFN V2, 0,837 para 0,868 no TabICL V2, e a virada do Kumo Tabular de 12% para 92% de vitórias no regime de falta dependente do valor — e saber o que cada um mede, contra quem e em qual conjunto. No fim, você consegue descrever o mecanismo de falta das tabelas do seu setor, instalar um dos modelos citados e rodar uma previsão sem treinamento por tarefa, além de saber onde o método ainda é frágil.

## O fato

A IBM Research apresentou o RAD-TFM, um método de adaptação do treino de modelos de base para dados tabulares. A explicação completa foi publicada no blog da IBM Research no Hugging Face em 15 de dezembro de 2026. O artigo científico, RAD-TFM: Robust and Domain-Adapted Tabular Foundation Models, entrou no arXiv em 6 de novembro de 2026 e foi aceito na trilha principal da conferência NeurIPS 2026, com pôster e apresentação.

A promessa é estreita e mensurável: em vez de juntar mais dados reais, o método trata a distribuição de dados sintéticos usada no treino como um problema de otimização. Um adversário procura as configurações de gerador em que o modelo perde mais vantagem, e um alinhamento de domínio prende essa procura ao tipo de tabela que importa para o setor. Nada muda na arquitetura nem no jeito de usar o modelo depois.

Aplicado ao TabPFN V2, modelo de base para tabelas da Prior Labs, o ajuste rendeu até 10,8 pontos percentuais de AUC normalizada média sobre a base concorrente mais forte, em seis benchmarks, com menos de 100 mil tabelas sintéticas novas — menos de 0,1% do volume de dados do pré-treino original. O mesmo pipeline foi levado ao TabICL V2 e ao Kumo Tabular, da NVIDIA, onde a fraqueza encontrada envolvia justamente o dado que falta.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Por que isso importa

Modelos de base para tabelas prometem trocar centenas de modelos treinados um a um por um único modelo de uso geral. A IBM descreve isso como uma forma de reduzir o custo de desenvolver, ajustar e manter preditores separados para cada tarefa, em áreas como saúde, finanças e engenharia, e de tornar a previsão integrável em fluxos de trabalho existentes mesmo em times sem cientista de dados ou engenheiro de aprendizado de máquina dedicado.

O ponto frágil é o mesmo em todas as empresas que operam com planilha suja: o modelo generalista perde justo onde o dado falta do jeito típico daquele setor. Um exame que não aparece porque o resultado ficou abaixo do limite de detecção do aparelho não é a mesma coisa que um campo esquecido por engano. Nos dois casos a célula está vazia; só que um vazio carrega informação sobre a medição e o outro não passa de ruído.

Se o treino padrão não ensina o modelo a ler essa diferença, cada setor que usar o mesmo peso pré-treinado vai errar no mesmo lugar — e vai descobrir isso em produção, tarde demais. O RAD-TFM interessa porque ataca esse ponto cego sem exigir coleta de dado novo e sem reescrever a infraestrutura em volta do modelo.

Há também um argumento de método. Modelos de linguagem aprendem com texto já existente na internet; modelos de tabela não têm essa sorte, e nascem de dados sintéticos gerados em massa. Isso dá a quem desenha o treino um controle raro: dá para escolher o que o modelo vê. O trabalho da IBM transforma esse controle em instrumento de diagnóstico, não só de produção de volume.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Modelo de base para tabelas: prever sem reentrenar

Um modelo de base tabular faz previsão por aprendizado em contexto, o in-context learning. Você entrega ao modelo, de uma vez, as linhas rotuladas e as linhas cujo resultado você quer descobrir. Ele responde na hora, sem atualizar os pesos. É outra lógica em relação ao aprendizado supervisionado tradicional, no qual cada tarefa nova exige ajustar um modelo novo.

Para conseguir isso com tabelas tão diferentes entre si, o modelo não é treinado sobre as observações de um único conjunto. Ele é treinado sobre potencialmente milhões de tarefas de aprendizado distintas, cada uma dividida em amostras de contexto e amostras de consulta: o modelo aprende a prever os alvos escondidos da consulta a partir do contexto rotulado. O que se aprende é a aprender de exemplos, e não a resolver um problema específico.

Arquiteturas como o TabPFN V2 e o TabICL implementam esse processo de formas diferentes, com mecanismos distintos para representar a tabela e para atender entre as linhas, mas partilham a mesma ideia central. O salto que tornou isso possível nos dados tabulares, demonstrado pelo TabPFN em 2022, veio da geração de conjuntos sintéticos em larga escala.

Na prática, usar um modelo desses é curto: instanciar, passar as bases de treino e pedir a previsão. O ajuste acontece na primeira chamada, quando o checkpoint é baixado.

```
from tabpfn import TabPFNClassifier, TabPFNRegressor

clf = TabPFNClassifier()
clf.fit(X_train, y_train)  # downloads checkpoint on first use
predictions = clf.predict(X_test)

reg = TabPFNRegressor()
reg.fit(X_train, y_train)  # downloads checkpoint on first use
predictions = reg.predict(X_test)
```

Fonte: <https://github.com/PriorLabs/TabPFN>

## Onde o generalista quebra: cada setor deixa a tabela vazia do seu jeito

Pense numa tabela de laboratório. O exame não aparece quando o resultado fica abaixo do limite de detecção do aparelho. A célula vazia não é um buraco: é a afirmação de que a medição deu baixa. Numa base de engenharia o campo some por outra decisão, e na de genômica por outra ainda. A própria escolha de pedir ou não um exame já sinaliza o estado do paciente.

Consequência direta: um modelo treinado para uso geral enfrenta desafios muito diferentes em saúde, em genômica e em serviços financeiros. A IBM também registra que dois modelos expostos a tarefas de treino parecidas desenvolvem forças e fraquezas distintas. Não existe, portanto, um único ranking de dificuldade que sirva para todo mundo.

O treino padrão não resolve isso porque a distribuição de configurações de gerador costuma ser desenhada antes do treino e mantida fixa. Por mais diversa que ela seja, continua sendo uma aposta feita às cegas sobre quais tarefas o modelo vai encontrar na prática. E é exatamente esse prior fixo que o RAD-TFM abandona.

Imagine que, para ilustrar. Suponha que numa base clínica o hemograma só é preenchido quando o médico pede, e que ele pede com muito mais frequência em pacientes que chegam mal. Um modelo que trate o hemograma em branco como irrelevante perde o sinal de que alguém achou o caso leve o bastante para não investigar. O que o método faz é forçar o treino a encarar esse tipo de situação.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## O gerador sintético é o volante do treino

A IBM usa modelos causais estruturais, os SCMs, para gerar as tarefas de treino. A construção descrita no blog é concreta: considere um perceptron multicamada inicializado aleatoriamente, em que cada neurônio representa uma variável. Escolhe-se parte das variáveis como atributos observados e outra como alvo da previsão. Amostrando entradas repetidamente e propagando pela rede, cada passada produz uma linha da tabela sintética.

Mudar a configuração do gerador muda o que o modelo enxerga. A fonte lista os controles: a complexidade da relação entre atributos e alvo, a quantidade de ruído, os tipos de atributo e a presença de valores faltando. É por isso que o desenho do gerador tem tanto peso num modelo de tabela — ele é, ao mesmo tempo, o currículo e a prova.

O RAD-TFM tira essa configuração das mãos do projetista fixo e a coloca dentro do loop de treino. Em vez de um prior único e imóvel, passa a existir uma distribuição sobre as configurações de gerador, tratada formalmente como problema de otimização. O objetivo duplo é encontrar tarefas em que o modelo tem muito espaço para melhorar e, ao mesmo tempo, manter essas tarefas relevantes para os dados reais da aplicação.

Um detalhe de vocabulário ajuda a não se confundir: tabela sintética aqui não é uma tabela falsa para enganar ninguém. É uma base fabricada com regras conhecidas, gerada para ensinar uma habilidade específica, do mesmo modo que um simulado de trânsito ensina a dirigir antes do trânsito de verdade.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## A lacuna de otimalidade: separar tarefa difícil de oportunidade real

O caminho óbvio seria procurar os geradores que maximizam o erro do modelo. Ele falha. Considere uma tabela em que o alvo não tem relação nenhuma com as colunas de entrada: o modelo de base vai mal, mas qualquer outro preditor também vai, e treinar mais ali não ensina nada. Dificuldade alta e oportunidade de aprendizado são coisas diferentes, e misturá-las joga tempo de treino fora.

O RAD-TFM introduz então a lacuna de otimalidade, definida como o excesso de perda do modelo de base em relação ao preditor bayesiano-ótimo, aquele que comete o menor erro possível dado o problema. Como a perda ótima geralmente não é computável, a IBM estima um limite inferior dessa vantagem perdida comparando o modelo com um conjunto de algoritmos fortes de referência nas mesmas tabelas sintéticas.

Esses preditores de referência podem ser métodos convencionais, como o XGBoost, técnica clássica de árvores, ou outros modelos de base, com vieses indutivos diferentes. A lógica é dura e útil: se outro modelo consegue prever claramente melhor naquela tabela, existe ali uma oportunidade demonstrável de melhoria, e não apenas uma tarefa intrinçamente impossível.

Guarde a ressalva que a própria fonte faz sobre a ilustração: no blog, a figura que mostra a lacuna de otimalidade empírica separando tarefa difícil de oportunidade usa valores hipotéticos, apenas para explicar a ideia. O conceito é o resultado; o desenho não é medição.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## O alinhamento de domínio: prender a busca ao universo do seu setor

Caçar só a lacuna também não basta: a busca pode escapar para um canto do espaço de tabelas que não existe no seu negócio, ou superespecializar o modelo. A IBM formula o treino adversário com otimização robusta distribucional. O adversário pode deslocar a distribuição sobre os geradores para as configurações de maior lacuna, mas precisa permanecer próximo de uma distribuição de referência, que representa o tipo de conjunto de dados com o qual você se importa.

Essa referência pode ser aprendida a partir de dados reais. Dado um corpus de bases reais, o trabalho usa meta-atributos para codificar o esquema, a geometria e a aprendibilidade de cada base num espaço de representação comum. Depois, otimização bayesiana e transporte ótimo montam uma mistura de geradores sintéticos cujas inserções nesse espaço se pareçam com as das bases reais, sem precisar testar todas as combinações.

As duas peças se encaixam numa formulação compacta. Se um SCM tem probabilidade de referência p_i e lacuna de otimalidade estimada delta_i, a distribuição de amostragem adversária ótimo satisfaz uma regra de reponderação entre os dois termos, e o parâmetro eta controla a força dessa reescrita — o quanto o treino puxa para a fraqueza. O alinhamento de domínio define a referência; a lacuna decide para onde apontar dentro dela.

A consequência prática é a que mais interessa a quem opera: o modelo persegue o ponto cego sem sair do universo do setor. Nos experimentos relatados, as distribuições de geradores aprendidas para engenharia, genômica e saúde diferem bastante entre si, e combinar alinhamento de domínio com treino robusto produz a maior AUC bruta média em 5 dos 6 benchmarks, superando cada um dos componentes isolados nesses mesmos benchmarks.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## O ciclo do RAD-TFM, em ordem

Visto de cima, o método é um loop de treino contínuo que começa de um modelo de base já pré-treinado. Nenhuma etapa exige tocar na arquitetura do modelo nem no procedimento de inferência, o que significa que a integração existente continua válida depois do ajuste.

- Partir de um modelo de base tabular já pré-treinado, como o TabPFN V2 ou o TabICL V2.
- Aprender a distribuição de referência a partir de um corpus de bases reais do domínio, codificando esquema, geometria e aprendibilidade em meta-atributos.
- Gerar tabelas sintéticas a partir das configurações de modelos causais estruturais previstas pela mistura de geradores.
- Medir a lacuna de otimalidade de cada configuração, comparando o modelo de base com preditores fortes de referência nas mesmas tabelas sintéticas.
- Deslocar a distribuição de amostragem em direção às configurações de maior lacuna, mantendo-a próxima da referência, com o parâmetro eta regulando a força dessa reescrita.
- Treinar em tabelas novas amostradas dessa distribuição adversária.
- Repetir: à medida que o modelo melhora, a distribuição evolui junto com ele.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Os números do anúncio, um por um

Cada número abaixo vem de um teste específico, com uma métrica e um adversário próprios. Comparar dois deles diretamente é o erro mais comum ao ler um resultado de benchmark: a unidade, a base de comparação e o conjunto mudam de uma linha para outra.

- Até 10,8 pontos percentuais de AUC normalizada média: é o ganho do TabPFN V2 ajustado pelo RAD-TFM sobre o concorrente mais forte de cada base, medido em seis benchmarks gerais e específicos de domínio. É o pior caso favorável entre os conjuntos testados, não uma média garantida para qualquer planilha, e não diz nada sobre outras arquiteturas.
- Menos de 100 mil tabelas sintéticas adicionais: o volume de dados usado no ajuste, equivalente a menos de 0,1% do pré-treino original do TabPFN V2. O número sustenta a tese de esforço baixo, não a de eficácia; as duas coisas são medidas separadas.
- 18 contra 1 no TabPertNet: num benchmark de 70 bases, em que a meta é superar pelo menos um algoritmo convencional que antes era mais forte, o fine-tuning convencional permite isso ao TabPFN V2 em 1 base e o RAD-TFM em 18. A fonte também registra variabilidade menor de AUC normalizada entre bases, ou seja, consistência em vez de pico isolado.
- 0,837 para 0,868 de AUC normalizada média no TabICL V2, em 177 bases: é o efeito do mesmo pipeline numa arquitetura diferente. O fine-tuning convencional, com custo computacional equivalente, chegou a 0,850 no mesmo comparativo. Os três valores valem para esse conjunto e não se transferem ao TabPFN.
- 12% para 92% de configurações vencidas pelo Kumo Tabular: é a fatia das configurações sintéticas em que o Kumo supera o TabPFN-3.5 em log-loss, no regime de falta dependente do valor, antes e depois da adaptação. A comparação é contra o TabPFN-3.5, não contra qualquer outro modelo, e o resultado é de configurações novas, não vistas no treino.
- +0,022 para −0,016 de diferença média de log-loss: a distância média do Kumo em relação ao TabPFN-3.5 no mesmo regime, invertendo o sinal e, com ele, o ranking relativo entre os dois.
- 15.000 tabelas sintéticas por rodada no ajuste do Kumo, metade amostradas das configurações ligadas à falta de dado e metade de um prior amplo, para não perder o resto do que o modelo já sabia.
- 138 configurações sintéticas no diagnóstico controlado de falta de dado: a variação é de uma propriedade do dado de cada vez, com a semente fixa. Nesse desenho, removendo a dependência do valor subjacente, a diferença de desempenho desaparece mesmo com 80% da tabela faltando.
- De 30% para 60% das bases reais superando o TabPFN-3.5 em log-loss, e +1,7 ponto percentual de AUC: resultado do teste com 40 bases reais completas nas quais a IBM injetou o mecanismo de falta dependente do valor em taxas crescentes, no nível mais pesado, com 77% das células vazias.
- Essencialmente sem mudança agregada quando a falta injetada é puramente aleatória a 60%: o contraste que mostra que a intervenção ajustou a leitura do vazio, não a tolerância a ter menos informação.
- 0,703 para 0,720 de AUC no KDDCup09: a base clássica de cancelamento de clientes, avaliada entre os conjuntos com falta natural.
- Sem regressão geral num benchmark padrão de 206 bases reais: o controle de que o ganho especializado não destruiu o desempenho de uso geral do Kumo adaptado.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Kumo Tabular: o vazio que carrega informação

Depois dos experimentos da NeurIPS, a IBM Research levou o método a um modelo de fronteira: o Kumo Tabular, modelo de tabelas da NVIDIA. A pergunta mudou de escala — não era mais melhorar um modelo em geral, mas descobrir se a geração adversária de dados sintéticos consegue revelar uma fraqueza específica num modelo já forte e corrigi-la. Na busca por essa fraqueza, a régua de comparação foi o TabPFN-3.5, da Prior Labs.

A procura apontou várias configurações em que o Kumo apresentava log-loss mais alta, duas delas envolvendo dados faltantes. O diagnóstico controlado, variando uma propriedade sintética por vez com a semente de dados fixa, isolou o fenômeno: o Kumo se sai pior quando a probabilidade de um valor faltar depende fortemente do próprio valor. É o caso do exame relatado só acima do limite de detecção — a ausência diz algo sobre a medição.

A IBM treinou então o Kumo em apenas 15.000 conjuntos sintéticos por rodada, metade vinda das configurações ligadas à falta de dado e metade de um prior amplo, e avaliou em configurações novas. O Kumo pré-treinado vencia o TabPFN-3.5 em log-loss em 12% das configurações do regime de falta dependente do valor; depois da adaptação, passou a vencer em 92%. A diferença média de log-loss foi de +0,022 a −0,016, o que inverte o ranking relativo. Nos outros regimes sintéticos, o desempenho foi mantido ou melhorado.

O experimento que fecha a questão é o da eliminação do mecanismo. Quando a dependência do valor subjacente é removida, a diferença desaparece, mesmo com 80% da tabela faltando. A conclusão que a própria IBM destaca é a mais útil para quem trabalha com dado: o problema nunca foi faltar informação, e sim o motivo pelo qual ela falta.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Validação em dado real: falta injetada, sepse e cancelamento

Teste sintético mostra capacidade; o que vale em operação é o dado sujo. A IBM pegou 40 bases reais completas e injetou o mesmo mecanismo de falta dependente do valor, em taxas crescentes. No nível mais pesado, com 77% das células vazias, a fatia de bases em que o Kumo superou o TabPFN-3.5 em log-loss dobrou, de 30% para 60%, com 1,7 ponto percentual de AUC a mais. Injetar falta puramente aleatória a 60% quase não mexeu no resultado agregado. A leitura correta é estreita: a intervenção melhorou a sensibilidade à estrutura informativa da falta, não a resistência a ter menos dados.

Fora do ambiente controlado, a avaliação usou 16 conjuntos com valores faltantes que já existiam nos dados. A IBM descreve ganho médio de AUC modesto nesse grupo, com tarefas individuais se beneficiando bastante — e é justamente aí que o método pode valer mais que a média sugere.

O exemplo clínico é a previsão precoce de sepse na base PhysioNet 2019, em que o alvo é inferido a partir de resumos das primeiras 24 horas de UTI de cada paciente, com cerca de 35% das células faltando. Em dado clínico, a decisão de pedir ou não um exame pode carregar informação sobre o estado do paciente, o que torna a falta potencialmente preditiva, ainda que seu mecanismo exato seja desconhecido. O modelo adaptado superou o TabPFN-3.5 nas três divisões de avaliação, nas duas rodadas independentes de treino, sem nunca ter visto esse conjunto durante a adaptação.

No lado de serviços financeiros, a base clássica de cancelamento de clientes KDDCup09 teve AUC de 0,703 para 0,720. A IBM afirma ter validado a abordagem em casos reais de clientes no setor financeiro, além das aplicações em saúde, e descreve o caminho proposto como alternativa ao processo caro de desenvolver, ajustar e manter um modelo individual para cada tarefa — com espaço para entrar nesse jogo mesmo em times sem cientista de dados dedicado.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Uma metodologia, duas arquiteturas

![No TabICL V2, 0,837 vira 0,868 com o pipeline; o fine-tuning convencional marca 0,850.](figuras/12-uma-metodologia-duas-arquiteturas.png)

_No TabICL V2, 0,837 vira 0,868 com o pipeline; o fine-tuning convencional marca 0,850._

A robustez de uma ideia técnica se mede pela quantidade de suposições de que ela depende. O RAD-TFM é descrito como um framework adversarial agnóstico de modelo: ele atua sobre a distribuição de dados sintéticos do treino, não sobre a rede. Por isso atravessou arquiteturas distintas. O TabICL V2 tem desenho de rede diferente do TabPFN, com outros mecanismos para representar tabelas e para atender entre observações, e a mesma aplicação do pipeline subiu sua AUC normalizada média de 0,837 para 0,868 em 177 bases, contra 0,850 do fine-tuning convencional com custo de computação equivalente.

O contraste mais instructivo aparece no TabPFN V2. A IBM relata que afinar por mais tempo diretamente nas bases reais de referência pode degradar o desempenho, enquanto o treino em dados sintéticos robustos e alinhados ao domínio mantém o ganho. Isso desloca a discussão: a diferença está em quais dados entram no ajuste, não em quanto tempo de ajuste se usa.

Para quem escolhe ferramenta, a implicação é direta. Se o gargalo da sua planilha for falta de dado com lógica de setor, o desenho do ajuste pesa mais que a escolha da arquitetura. E como a adaptação não altera a arquitetura nem a inferência, o ganho não exige trocar a forma como o modelo já está embutido no seu fluxo.

O repositório oficial do TabICL, por sua vez, descreve o TabICLv2 como instalável por pip, compatível com scikit-learn e de código aberto sob licença permissiva, com pré-treino incluído. É um dado do autor do projeto, não da avaliação da IBM, e serve para saber onde encontrar a segunda arquitetura que o método usou.

Fonte: <https://github.com/soda-inria/tabicl>

## Rodando os modelos citados na sua máquina

Os dois modelos de base tabular que a IBM avaliou são instaláveis por pip. No TabPFN, o requisito declarado é Python 3.10 ou superior, com recomendação de GPU — o repositório informa que placas antigas com cerca de 8 GB de VRAM já funcionam bem, e que 16 GB são necessários para bases grandes. Em CPU, o limite prático declarado é moderado: TabPFN-3, TabPFN-3.5 e TabPFN-3.5-Fast permitem até 5000 amostras, e as versões anteriores, até 1000.

A escolha do modelo dentro do pacote é explícita. A chamada padrão usa o TabPFN-3.5; variantes menores e mais rápidas, como o TabPFN-3.5-Fast, e versões anteriores, como o TabPFN-3, são selecionadas por constante de versão no momento de criar o classificador ou o regressor. Para quem só quer ver o comportamento do modelo, o repositório mantém notebooks de demonstração, incluindo um guia interativo que percorre instalação, classificação e regressão.

Em macOS com Apple Silicon o suporte a GPU vem incluído automaticamente, com recomendação de usar PyTorch 2.13 ou mais novo. No Linux com GPU AMD, o repositório manda instalar primeiro o PyTorch com ROCm e depois o pacote; em Windows, o caminho аналогico é instalar PyTorch com CUDA para Nvidia ou com ROCm para AMD antes do TabPFN. Para treino só em CPU, instalar antes o PyTorch somente-CPU economiza espaço em disco.

Leia a licença antes de colocar em produção. No repositório do TabPFN, o código é Apache 2.0, mas os pesos são licenciados à parte: os pesos do TabPFN-2.5, TabPFN-2.6, TabPFN-3, TabPFN-3.5 e TabPFN-3.5-Fast estão sob licenças não comerciais, e os do TabPFN-2 sob a Prior Labs License. Uso comercial de produção passa pela edição corporativa, que o repositório descreve separadamente.

```
pip install tabpfn
```

Fonte: <https://github.com/PriorLabs/TabPFN>

## O que muda para você

Imagine que você trabalha com risco numa operação de clientes ou com dado clínico, e mantém uma planilha em que boa parte das células fica em branco por decisão humana: um exame que só é pedido quando o médico desconfia de algo, um campo de cadastro que só aparece em determinado canal. O cenário testado pela IBM é esse tipo de situação, e a medida usada foi a fatia de bases em que o Kumo Tabular superava o TabPFN-3.5 em log-loss, que dobrou de 30% para 60% no regime mais pesado de falta dependente do valor.

O que muda é o diagnóstico. Se hoje a sua reação a uma tabela suja é limpar, preencher mediana e torcer, a pesquisa sugere um caminho diferente: o vazio é um sinal com regras próprias, e um modelo de base pode ser ensinado a ler essas regras sem que você acumule mais dados. A alavanca deixa de ser volume e passa a ser descrição do mecanismo.

O segundo efeito é organizacional. A IBM posiciona o método como alternativa ao ciclo de desenvolver, ajustar e manter um modelo por tarefa, adaptando um modelo de base aos dados da organização em direção a uma solução preditiva unificada. Para um time pequeno, isso significa que competir com um modelo especializado de outra empresa pode exigir escrever uma página sobre as próprias tabelas, não montar um time de modelagem.

Terceiro efeito, e o menos glamouroso: os números do anúncio valem para os conjuntos e os adversários em que foram medidos. Um ganho de até 10,8 pontos percentuais no TabPFN V2 é uma propriedade daquele teste, não uma promessa sobre a sua planilha. A transferência que se pode esperar do trabalho é a do método — encontrar a fraqueza, gerar sintético parecido com o seu domínio, treinar ali — e não o tamanho do ganho.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## O que fazer hoje

A sequência abaixo reproduz, em ordem, o trabalho de preparação que a própria pesquisa descreve como essencial: primeiro entender o mecanismo da falta no seu domínio, depois comparar o modelo de base com preditores fortes nas suas tabelas, só então pensar em ajuste.

1. Escolha um setor que você conhece de perto e descreva as tabelas dele em uma página: quais colunas aparecem sempre, o que costuma faltar e por que falta quando falta. Resultado esperado: uma lista em que cada campo vazio tem um motivo nomeado, e não um rótulo genérico como dado incompleto.
2. Anote qual linha importa de verdade na sua operação e o que um campo vazio sinaliza nesse contexto. Resultado esperado: a distinção clara entre vazio que carrega informação e vazio que é só ausência de registro.
3. Instale um modelo de base tabular e rode uma previsão na sua planilha rotulada usando o padrão de contexto mais consulta, sem treinamento por tarefa. Resultado esperado: uma previsão na primeira execução, com o checkpoint baixado automaticamente, servindo de linha de base antes de qualquer ajuste.
4. Compare o resultado do modelo de base com um algoritmo convencional forte, como o XGBoost, nas mesmas tabelas. Resultado esperado: uma lista de bases ou configurações em que o método clássico ganha, que é onde existe espaço real de melhoria — a mesma lógica da lacuna de otimalidade.
5. Separe seus testes por mecanismo de falta: dependente do valor, aleatória e faltante natural, e compare o desempenho do modelo em cada grupo. Resultado esperado: saber em qual grupo a sua operação perde, já que no experimento da IBM a falta aleatória a 60% quase não mexeu no resultado agregado, enquanto a dependente do valor inverteu o ranking.
6. Refaça a comparação em pelo menos duas rodadas independentes de treino e observe a variação entre bases, não só a média. Resultado esperado: uma leitura de consistência, que é o que o TabPertNet mediu ao contar em quantas bases o modelo supera um algoritmo convencional antes mais forte.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## O que conferir antes de confiar no resultado

O trabalho é honesto sobre onde ele se apoia, e essas são as partes que podem derrubar um resultado parecido no seu caso.

Há também uma distinção de fonte que vale carregar: o ganho descrito para o TabPFN V2 é medido contra o concorrente mais forte de cada base, em AUC normalizada; o ganho do Kumo é medido em log-loss contra o TabPFN-3.5 e, no teste real, também em AUC. Números de métricas diferentes não se somam nem se comparam entre si.

- Tudo depende da família de geradores sintéticos conseguir imitar a realidade. Nos experimentos de câmbio relatados pela IBM, reponderar geradores sem estrutura temporal não compensa essa ausência; ampliar a família com mecanismos temporais melhora o alinhamento e traz algum ganho. Se o seu dado tem série temporal, esse é o ponto mais provável de falha.
- Nos 16 conjuntos com falta natural, o ganho médio de AUC é modesto, com algumas tarefas individuais se beneficiando bastante. Não generalize a média nem o caso bom.
- Os resultados apresentados vêm dos próprios autores da IBM Research, com o TabPFN-3.5 usado como modelo de referência na busca de robustez, e as figuras sinalizam origem em resultados do artigo. Os números do modelo adaptado são média de duas rodadas independentes de treino.
- A figura da lacuna de otimalidade empírica usa valores hipotéticos, apenas para ilustrar a diferença entre tarefa difícil e oportunidade de melhoria. Não trate o desenho como medição.
- A AUC normalizada mede o quão perto cada modelo chega do melhor resultado observado naquela base. Um número alto não significa que o modelo esteja perto do ótimo teórico, nem que o problema seja bem posto.
- Em dado clínico, a falta pode ser preditiva, mas o mecanismo exato continua desconhecido. Uma melhoria obtida lendo o padrão de vazio não implica que você saiba qual é a causa do vazio.
- Afinar por mais tempo diretamente nas bases reais de referência pode piorar o desempenho, no caso do TabPFN V2. Mais esforço de ajuste não é mais garantia de resultado.
- Verifique a licença dos pesos antes de qualquer uso comercial: o repositório do TabPFN separa o código, Apache 2.0, dos pesos, com licenças não comerciais para TabPFN-2.5, 2.6, 3, 3.5 e 3.5-Fast.
- Confirme o ambiente antes de rodar: Python 3.10 ou superior no TabPFN, GPU recomendada com cerca de 8 GB de VRAM, e limites de amostras em CPU que mudam conforme a versão do modelo.
- Nada no método altera a arquitetura nem o procedimento de inferência do modelo adaptado. Se um projeto promete mudança de comportamento na forma de chamar o modelo, não é o que a IBM descreve.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Glossário

- Modelo de base tabular (TFM): modelo único, pré-treinado, que prevê o resultado de tabelas que nunca viu, sem precisar ser reentrenado para cada tarefa.
- In-context learning: forma de prever em que o modelo recebe junto as linhas rotuladas e as linhas a descobrir, e responde sem atualizar os pesos.
- Fine-tuning: ajuste convencional dos pesos de um modelo já pré-treinado sobre um conjunto de dados específico.
- Modelo causal estrutural (SCM): rede que descreve relações entre variáveis; usada aqui como geradora de tabelas sintéticas, em que parte das variáveis vira coluna e outra vira alvo.
- Dados sintéticos: tabelas fabricadas por um gerador com regras conhecidas, usadas para treinar o modelo em vez de coletar dados reais.
- Missingness: o padrão de falta de dados numa tabela, ou seja, quais células estão vazias e por qual mecanismo.
- Falta dependente do valor: situação em que a chance de um campo estar vazio depende do valor que deveria estar ali; o vazio passa a carregar informação.
- AUC: área sob a curva ROC, nota que resume a capacidade de um classificador de separar as classes; vai até o máximo de 1.
- AUC normalizada: medida que mostra o quão perto cada modelo chega do melhor resultado observado naquela base, e não de um ótimo teórico.
- Log-loss: erro de previsão que penaliza confiança errada; quanto menor, melhor. Uma diferença negativa favorece o modelo comparado.
- Lacuna de otimalidade: excesso de perda do modelo de base em relação ao preditor bayesiano-ótimo; na prática, estimada comparando o modelo com preditores fortes nas mesmas tabelas.
- Preditor bayesiano-ótimo: o melhor preditor possível para um problema, dado o ruído intrínseco dos dados; seu valor geralmente não é computável.
- Otimização robusta distribucional (DRO): formulação em que o treino busca o pior caso dentro de um conjunto de distribuições próximas de uma referência, em vez de confiar numa só.
- Otimização bayesiana: técnica de busca eficiente em espaços caros de avaliar, usando um modelo do que já foi testado para escolher a próxima tentativa.
- Transporte ótimo: forma de comparar e aproximar distribuições, medindo o custo mínimo de transformar uma na outra.
- Meta-atributos: resumos descritivos de uma base de dados — esquema, geometria, aprendibilidade — usados para comparar bases entre si num espaço comum.
- XGBoost: método clássico de árvores de decisão com boosting, usado como preditor de referência nos experimentos.
- TabPertNet: benchmark citado no trabalho em que a meta é superar pelo menos um algoritmo convencional que antes era mais forte, medido em um conjunto de 70 bases.
- TabPFN V2, TabPFN-3.5, TabICL V2, Kumo Tabular: modelos de base tabular de terceiros citados no trabalho, respectivamente da Prior Labs, da Prior Labs, com implementação oficial da soda-inria, e da NVIDIA.
- NeurIPS: conferência internacional de aprendizado de máquina; o artigo do RAD-TFM foi aceito na trilha principal da edição de 2026.

Fonte: <https://huggingface.co/blog/ibm-research/rad-tfm>

## Para onde ir depois

O caminho de leitura vai do anúncio ao método e do método às ferramentas que ele usou. Comece pelo texto da IBM, siga para o artigo aceito na NeurIPS e só então desça para os repositórios dos modelos que foram adaptados.

- Ler o anúncio completo com as figuras do estudo no blog da IBM Research: https://huggingface.co/blog/ibm-research/rad-tfm
- Ler o artigo científico, com o resumo do método e a afirmação dos resultados: https://arxiv.org/abs/2611.10230
- Consultar o relatório técnico do TabPFN-3.5, modelo usado como referência na busca de robustez do Kumo: https://arxiv.org/abs/2609.17895
- Ler o artigo do TabPFN na Nature, de onde vem o esquema de comparação entre ajuste por tarefa e aprendizado em contexto: https://www.nature.com/articles/s41586-024-08328-6
- Instalar e testar o TabPFN localmente pelo repositório oficial, com os exemplos de classificação e regressão: https://github.com/PriorLabs/TabPFN
- Experimentar o TabICL V2, a segunda arquitetura em que o pipeline foi aplicado, pela implementação oficial: https://github.com/soda-inria/tabicl e https://arxiv.org/abs/2602.11139
- Conhecer o Kumo Tabular, modelo da NVIDIA que a IBM adaptou, pela página do modelo: https://huggingface.co/nvidia/kumo-tabular e pelo repositório de código e documentação: https://github.com/NVIDIA/structured-data-models
- Praticar agora: escrever a página que descreve as tabelas do seu setor, com os motivos de falta de cada campo, e rodar um modelo de base numa planilha sua contra um algoritmo clássico. Repita a descrição sempre que uma nova base aparecer — o mapa do domínio é a parte que ninguém mais pode escrever por você.

Fonte: <https://arxiv.org/abs/2611.10230>

## Além do vídeo

- O repositório do TabPFN oferece um cliente de API para inferência hospedada gratuita, alternativa ao uso local quando não há GPU.
- A extensão comunitária do TabPFN traz ferramentas de interpretabilidade com SHAP e importância de atributos, detecção de outliers e geração sintética, extração de embeddings internos e tratamento de classificação com muitas classes, acima do limite nativo de classes do modelo.
- Existe uma interface gráfica sem código do TabPFN, voltada a usuários de negócio e prototipagem, descrita no repositório oficial.
- A edição corporativa do TabPFN inclui um modo de inferência rápida que destila o modelo em um perceptron multicamada compacto ou num ensemble de árvores, apresentado como redução de latividade para aplicações em tempo real, com licença comercial.
- O relatório técnico do TabPFN-3.5 afirma que a variante TabPFN-3.5-Fast roda até 3 vezes mais rápido que o TabPFN-3 mantendo a maior parte dos ganhos de acurácia, e que o modo Thinking ficou até 12 vezes mais rápido que o TabPFN-3-Thinking.
- No repositório do TabICL, a afirmação de desempenho é que um ajuste com o XGBoost, CatBoost ou LightGBM muito calibrado é superado em cerca de 80% das bases da TabArena, sem ajuste de hiperparâmetros.
- A escalabilidade declarada do TabICL cobre de 300 a 100.000 amostras de treino e até 2.000 atributos, chegando a 500 mil amostras com descarga para CPU e disco, com possível perda de acurácia nesse caminho.
- O TabICL suporta cache de projeções de chave e valor para acelerar inferências repetidas sobre a mesma base de treino, ao custo de memória adicional, e permite salvar e carregar o modelo ajustado, inclusive dispensando os dados de treino quando o cache está salvo.
- O pacote TabICL publica dependências opcionais separadas para previsão de série temporal, explicabilidade por SHAP, ajuste numa única base e pré-treino.
- No diagnóstico controlado de falta de dado, o gráfico das 138 configurações sintéticas traz barras de erro com intervalos bootstrap de 95%, e diferença positiva de log-loss indica que o Kumo fica abaixo do TabPFN-3.5.
- A fraqueza do Kumo cresce conforme aumenta a taxa de falta dependente do valor, segundo a curva relatada no estudo.
- O blog descreve o pré-treino do TabICL como aberto, o que permite reconstruir o pipeline de geração sintética por conta própria.
