# O GPT-4 perdeu a prova de proteína

_2026-12-18 · noticia_

Um modelo chamado ProteinChat, da Universidade da Califórnia em San Diego, superou o GPT-4 e mais quatro ferramentas na tarefa de prever a função de proteínas a partir da sequência de aminoácidos, segundo artigo publicado na Nature Structural & Molecular Biology em 17 de dezembro de 2026. Esta apostila explica o que é o ProteinChat, como ele foi treinado com mais de 1,5 milhão de triplas retiradas do Swiss-Prot, o que a comparação mediu e o que cada número significa. Você vai entender por que a resposta em texto corrido muda o trabalho de quem anota proteínas, onde o modelo ganhou e onde ele perdeu. No fim, sai daqui com um método de teste em dez casos reais que serve para qualquer área, não só para biologia.

## O fato

Um modelo chamado ProteinChat, desenvolvido na Universidade da Califórnia em San Diego, ficou à frente do GPT-4 e de mais quatro ferramentas na tarefa de prever a função de proteínas a partir da sequência de aminoácidos. O trabalho foi publicado na revista Nature Structural & Molecular Biology e leva o título Multimodal large language model enables protein function prediction. Ele foi recebido em 28 de julho de 2025, aceito em 26 de outubro de 2026 e publicado como versão de registro em 17 de dezembro de 2026.

A proposta cabe em uma frase: entra a sequência de aminoácidos, que é a ordem das peças que formam cada proteína, e sai um texto descrevendo o que aquela proteína faz. Antes desse tipo de sistema, cada tarefa de predição pedia um modelo próprio, montar esse conjunto era um processo pesado e demorado, e a resposta vinha em etiquetas fechadas, categorias prontas que não capturam os detalhes de uma função.

O ProteinChat troca a etiqueta por texto. Ele lê a sequência e descreve a função em linguagem que um pesquisador lê, e essa descrição complementa a anotação oficial em vez de substituí-la. O código e os dados do trabalho estão públicos no Zenodo, para quem trabalha com sequência.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## Por que isso importa

Proteína é a peça molecular que a célula executa, e saber o que uma proteína faz é o que transforma uma sequência longa de letras em informação útil. Prever a função de proteínas pode acelerar descoberta biológica e aplicações práticas, e é por isso que existem métodos de aprendizado profundo treinados justamente para isso. O problema é a forma da resposta.

Os métodos existentes, na avaliação do próprio artigo, preveem função como categorias discretas, ou seja, uma lista fechada de nomes possíveis. Essa forma de resposta não captura a natureza sutil e complexa das funções proteicas: duas proteínas podem compartilhar metade da descrição e divergir num detalhe que a categoria não tem como registrar. Além disso, cada tarefa de predição exigia um modelo separado, o que torna o conjunto pesado em recurso e demorado de montar.

Há também a questão da base de dados. Anotações existem porque curadores humanas e sistemas automáticos registram, em bases públicas, o que se sabe sobre cada proteína. Quando a resposta do modelo é uma etiqueta, tudo o que ela não cobre fica fora. Quando a resposta é um texto, sobra espaço para o modelo dizer algo que a etiqueta nunca guardou — e é aí que mora o ganho e o risco ao mesmo tempo.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## O que é o ProteinChat, em palavras simples

O artigo descreve o ProteinChat como um modelo de linguagem grande multimodal. Em termos práticos, é um modelo treinado para gerar texto que também recebe, como entrada, a sequência de aminoácidos da proteína. Essa sequência passa por um codificador de proteína e por um adaptador antes de chegar à parte de linguagem, e é essa combinação que permite ao modelo tratar a proteína e o texto como duas coisas que se conversam.

A saída é uma narrativa comprehensiva: um parágrafo descrevendo a função, não uma sigla. E o mesmo modelo também consegue prever função em forma de categoria específica, quando a tarefa pede isso. Ou seja, ele não é só um gerador de texto solto: o artigo o apresenta como um sistema único que cobre as duas formas de resposta.

Esse detalhe importa porque muda o número de peças do sistema. Se um modelo faz várias tarefas dentro de um mesmo formato unificado, você para de montar e manter um modelo por tarefa. O artigo afirma que o ProteinChat consegue prever uma ampla faixa de funções proteicas todas dentro de um único formato unificado, e essa afirmação é testada nas comparações a seguir.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## Como o modelo foi treinado

![O treino usou mais de 1.500.000 triplas de proteína, pergunta e resposta do Swiss-Prot.](figuras/04-como-o-modelo-foi-treinado.png)

_O treino usou mais de 1.500.000 triplas de proteína, pergunta e resposta do Swiss-Prot._

O treinamento usou mais de 1.500.000 triplas de proteína, pergunta e resposta, curadas a partir do conjunto Swiss-Prot. Cada tripla é exatamente o que o nome diz: a sequência da proteína, um enunciado perguntando algo sobre ela e a resposta esperada. Foi esse material que ensinou o modelo a descrever função, em vez de apenas apontar uma etiqueta, e o conjunto cobre funções diversas.

O Swiss-Prot é uma base pública de proteínas já estudadas, com a função anotada. O processo de curadoria descrito no artigo parte das entradas dessa base e monta as triplas; os dados suplementares mostram, em porcentagens, a proporção de entradas do Swiss-Prot que incluem palavras-chave correspondentes às categorias listadas. Isso dá a medida de quanto cada tipo de informação está disponível para treino.

Duas escolhas de arquitetura apareceram nos testes de bastidor e mudaram o resultado. A primeira é o ajuste fino por tarefa: cada tarefa ganhou duas épocas extras de treino só nela, e quatro das cinco melhoraram com isso. A segunda é a peça que traduz a sequência: usando o xTrimoPGLM como codificador de proteína, a descrição livre saiu melhor do que com o ESM-2, num teste com 700 proteínas. Mexer na entrada muda o nível da resposta.

Fonte: <https://doi.org/10.5281/zenodo.18842943>

## A comparação: cinco nomes na mesa

A avaliação de descrição de função colocou cinco nomes na mesa além do ProteinChat: GPT-4, BLASTp, Foldseek, ProtNLM e InstructProtein. Eles não competem no mesmo jogo. O BLASTp busca semelhança de sequência, comparando a proteína nova com proteínas já conhecidas. O Foldseek compara estrutura. O ProtNLM é o sistema de anotação automática da UniProt. O InstructProtein alinha linguagem humana e linguagem de proteína por meio de instrução de conhecimento. O GPT-4 entra como o modelo de linguagem geral de referência.

A avaliação teve duas frentes: julgamento de especialistas humanos e métricas automáticas. Nas duas, o ProteinChat ficou à frente de todos os cinco. A frente humana pesa porque descrever função em texto não cabe numa etiqueta só: alguém com conhecimento da área precisa ler a descrição e dizer se ela faz sentido, e é esse tipo de julgamento que as métricas automáticas não alcançam.

Os testes de descrição livre foram também repetidos em duas fatias de proteínas separadas pela data de fevereiro de 2023, com 350 proteínas em cada fatia, e o ProteinChat se manteve acima das linhas de base nas métricas automáticas nas duas. Essa separação por data existe para verificar se o modelo não está simplesmente reproduzindo o que já sabia de memória: ele foi avaliado em proteins que entraram na base antes e depois de um corte temporal.

Houve ainda uma variação na própria linha de base: o BLASTp foi comparado usando os cinco melhores resultados contra apenas o melhor resultado, em 700 proteínas de teste, tanto em métricas automáticas quanto em avaliação feita por modelo de linguagem. A conclusão prática é que a escolha de quantos resultados usar numa busca por semelhança muda a nota daquele método.

Fonte: <https://www.uniprot.org/help/ProtNLM>

## Ganhar fora do seu terreno: as categorias fechadas

Se o ProteinChat só vencesse onde gera texto, a vitória seria parcial. Por isso o artigo fez o teste seguinte: colocou o modelo para responder em categorias fechadas, as do Gene Ontology, que é o vocabulário padrão para nomear o que cada proteína faz. Ali ele encarou o DeepGOPlus e o NetGO 3.0, dois modelos treinados especificamente para essa tarefa de classificação em categorias.

Cada tarefa foi avaliada em 1.000 proteínas de teste, com o mesmo conjunto de teste usado por todos os métodos, o que elimina a desculpa de que um método teve dados mais fáceis. O ProteinChat obteve Fmax mais alto e Smin mais baixo que os dois classificadores. Em的语言 simples: Fmax é a melhor pontuação F que o método atinge, o melhor equilíbrio entre acertar sem exagerar e não deixar de acertar; Smin é uma medida de especificidade, em que valores menores são melhores.

Ganhar de modelos treinados só para isso, no terreno deles, é o achado que sustenta a ideia de formato único. Um modelo que descreve função em texto também consegue responder em categoria, e faz isso melhor que sistemas feitos exclusivamente para responder em categoria.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## Um modelo para várias tarefas ao mesmo tempo

O artigo testou duas variações de treino que mostram de onde vem a força do formato único. A primeira é o aprendizado multi-tarefa: em vez de treinar só numa tarefa, o modelo foi treinado conjuntamente em previsão de função catalítica, ligação a ligante, interação coenzima-enzima, processo biológico e componente celular, com 1.000 proteínas de teste por tarefa. A variante multi-tarefa alcançou desempenho superior ou comparável em todas as métricas, o que reflete o ganho de representações compartilhadas entre tarefas relacionadas.

A segunda variação é o ajuste fino por tarefa, aquele retoque de duas épocas extras de treino em cada tarefa isolada. Ele melhorou o desempenho em quatro das cinco tarefas, com 1.000 proteínas de teste por tarefa. Note o recorte: quatro de cinco, não cinco de cinco. Em pelo menos uma tarefa o modelo geral já estava no lugar certo e o retoque não acrescentou nada.

As duas leituras juntas dizem algo que vale fora da biologia: existe um ponto em que treinar junto ajuda, porque as tarefas se parecem e compartilham representação, e existe um ponto em que treinar separado ajuda, quando a tarefa pede um detalhe específico que o modelo geral dilui.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## O que a descrição traz que a anotação não registrava

O artigo tem uma figura inteira para isso: o ProteinChat prevê funções que vão além das anotações existentes. A anotação padrão trabalha por categoria e as métricas medem acerto de etiqueta. O ProteinChat escreve texto corrido, e nesse texto aparece papel funcional que nenhuma categoria tinha guardado. É um complemento à anotação, não uma substituição do que já foi validado.

Essa é a parte do resultado que mais muda o dia de quem trabalha com proteínas. Quem anota precisa cobrir casos raros e combinações que a lista de categorias não prevê. Um texto que descreve o papel da proteína abre essa lacuna para revisão humana, e é por isso que o artigo posiciona a saída como narrativa que complementa a anotação padrão e permite explorar papéis por diálogo.

Há um limite conhecido nessa história, e ele aparece nos dados de cauda longa. Em categorias raras, com poucos exemplos de treino, a acurácia do ProteinChat cai em relação às categorias frequentes. Mesmo assim, ele ficou acima das linhas de base nas três tarefas testadas: ligação a molibdênio, a cobalamina e a biotina, todas tratadas como classificação binária.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## Como funciona na prática: insistir na pergunta

O ProteinChat aceita diálogo com usuários humanos, e isso permite refinar a previsão em迭代 e explorar a função da proteína em profundidade. Isso muda a forma de trabalhar com o resultado: você pergunta, ele descreve a função, você aponta o que soou errado e ele refaz a leitura da mesma sequência. A ferramenta entra no chat que a gente já usa, no lugar do formulário engessado que devolve uma sigla e encerra o assunto.

Imagine que você recebe uma descrição de função para uma proteína e alguma frase soa genérica demais. No formato de etiqueta, não há o que fazer: ou a sigla está na lista ou não está. No formato de diálogo, você pede para o modelo detalhar aquela parte, e ele releitura a mesma sequência de aminoácidos. O artigo mostra esse tipo de conversa em figuras dedicadas, com interações entre o ProteinChat e usuários humanos sobre as proteínas Q9U281, Q9XZG9 e Q9LU44.

O ponto a guardar não é o detalhe da conversa, e sim o formato: quando a resposta é texto, ela pode ser questionada. Quando a resposta é uma etiqueta, ela só pode ser aceita ou rejeitada.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## Os números

- Mais de 1.500.000 triplas de proteína, pergunta e resposta curadas do Swiss-Prot: é o tamanho do material de treino e indica cobertura de funções diversas. Não há indicação de quanto peso cada função teve.
- Cinco concorrentes na comparação de descrição de função: GPT-4, BLASTp, Foldseek, ProtNLM e InstructProtein. É o recorte dessa comparação, não um ranking geral de modelos.
- Duas frentes de avaliação: julgamento de especialistas humanos e métricas automáticas. O ProteinChat ficou à frente nas duas.
- 1.000 proteínas de teste por tarefa nas categorias do Gene Ontology, com o mesmo conjunto de teste para todos os métodos. É o que permite comparar Fmax e Smin entre ProteinChat, DeepGOPlus e NetGO 3.0 sem vantagem de conjunto.
- 350 proteínas em cada fatia de teste, uma antes de fevereiro de 2023 e outra depois. Serve para ver se o resultado se mantém nas duas.
- 700 proteínas de teste nas comparações de descrição livre e no teste com a base somada. É o recorte em que o codificador xTrimoPGLM saiu melhor que o ESM-2 e em que o modelo caiu ao receber dados do TrEMBL.
- 10.000 reamostragens de bootstrap por figura: são reamostragens computacionais das proteínas de teste, com reposição, usadas para estimar dispersão. Não são replicatas biológicas nem treinos repetidos do modelo.
- Duas épocas extras de ajuste fino por tarefa, com melhora em quatro das cinco tarefas.
- Nos testes de cauda longa: 407 proteínas de teste, sendo 37 positivas e 370 negativas; 99 proteínas, com 9 positivas e 90 negativas; e 44 proteínas, com 4 positivas e 40 negativas. Números pequenos assim explicam por que a acurácia cai nessas categorias.
- Datas do artigo: recebido em 28 de julho de 2025, aceito em 26 de outubro de 2026 e publicado em 17 de dezembro de 2026.

Fonte: <https://www.nature.com/articles/s41594-026-01943-z>

## O contraponto: somar dados piorou o resultado

Aqui vem o achado contraintuitivo. A equipe juntou o TrEMBL, base maior com anotação automática, ao Swiss-Prot e retreinou o modelo. Em 700 proteínas de teste, o desempenho caiu um pouco, tanto nas métricas automáticas quanto na avaliação feita por modelo de linguagem. A explicação do artigo é o conflito entre diversidade e qualidade: o TrEMBL amplia a cobertura de sequências, mas as anotações geradas automaticamente introduzem ruído e inconsistências que enfraquecem o aprendizado das relações corretas entre proteína e função.

O mesmo teste mostrou que o efeito não é uniforme em todas as peças do sistema. Classificadores treinados com a base ampliada, Swiss-Prot somada ao TrEMBL, tiveram desempenho comparável ao dos treinados só com Swiss-Prot, em 1.000 proteínas de teste por tarefa. Dobrar o volume de dados não trouxe melhora notável ali.

A lição transferível é direta: mais dado só ajuda se o dado estiver certo. Anotação ruidosa ensina a relação errada, e o ganho de cobertura pode custar mais do que vale. Antes de aumentar o volume de um conjunto de treino, vale medir a qualidade da anotação dele.

Fonte: <https://doi.org/10.5281/zenodo.17694153>

## O que muda para você

Para quem trabalha com dados, o resultado ensina três coisas que valem em qualquer área. A primeira: um modelo específico do seu nicho pode superar um modelo geral na tarefa do seu nicho, mesmo quando o geral é muito maior. A segunda: a forma da resposta importa. Texto aberto permite revisão, questionamento e descoberta de informação que a categoria não guardava. A terceira: qualidade de dado pesa mais que volume.

O método que sai disso é simples e serve para qualquer trabalho. Não existe a melhor inteligência artificial; existe a que acerta mais no seu terreno. Então monte o seu teste: pegue dez casos reais, aqueles em que você já sabe a resposta certa, e rode neles o modelo famoso, o barato e o específico do seu nicho. Conte quem errou menos e siga com esse.

Exemplo: imagine que você escreve resumos de documentos técnicos e precisa saber se um modelo serve para o seu público. Em vez de discutir na internet qual modelo é melhor, separe dez documentos seus, escreva antes o resumo correto de cada um, e compare as três respostas com o gabarito. O que erra menos nos seus dez casos entra no seu fluxo, e essa decisão é sua, não de ninguém else.

## O que fazer hoje

1. Abra o artigo Multimodal large language model enables protein function prediction, no endereço nature.com/articles/s41594-026-01943-z. Resultado esperado: você lê o resumo e localiza as figuras que mostram a comparação com o GPT-4, as funções além das anotações e a comparação nas categorias.
2. Escolha dez casos reais do seu trabalho, aqueles em que você já sabe a resposta certa. Resultado esperado: uma lista fechada, com a resposta correta escrita ao lado de cada caso, antes de rodar qualquer modelo.
3. Rode os dez casos no modelo famoso, no modelo barato e no modelo específico do seu nicho. Resultado esperado: três respostas para cada caso, todas registradas, sem julgamento no meio do caminho.
4. Conte quantos erros cada modelo cometeu nos dez casos. Resultado esperado: um número de erro por modelo; o que erra menos no seu terreno é o que entra no seu fluxo de trabalho.
5. Antes de fechar a escolha, releia as respostas do segundo colocado nos casos em que ele quase acertou. Resultado esperado: você vê se o erro dele é do tipo que sua rotina consegue corrigir.
6. Se o seu caso de uso envolve sequências de proteína, acesse o código do ProteinChat no Zenodo, em doi.org/10.5281/zenodo.18842943, e os dados em doi.org/10.5281/zenodo.17694153. Resultado esperado: você tem em mãos o que o próprio trabalho liberou para reprodução.
7. Quando a saída parecer errada em uma ferramenta de diálogo, peça a releitura da mesma entrada em vez de descartar a resposta. Resultado esperado: uma descrição refinada, no lugar de uma etiqueta fixa.

Fonte: <https://doi.org/10.5281/zenodo.18842943>

## O que conferir

- Recorte dos números: cada resultado vale no teste em que foi feito. As comparações de descrição livre usam 700 proteínas, as fatias temporais usam 350 cada, as tarefas de categoria usam 1.000 cada. Um número não se transfere para outra tarefa.
- As reamostragens de 10.000 vezes são computacionais, feitas sobre as proteínas de teste com reposição. Elas estimam dispersão estatística; não são replicatas biológicas nem novos treinos do modelo.
- A descrição gerada complementa a anotação oficial, não substitui o que já foi validado. Em trabalho que exige registro formal de função, a anotação validada continua sendo a referência.
- Nas categorias raras, de cauda longa, a acurácia cai em relação às categorias frequentes. O modelo ainda ficou acima das linhas de base, mas com conjuntos de teste de 44 e 99 proteínas a margem é estreita.
- O ajuste fino por tarefa melhorou quatro das cinco tarefas, não todas. Retreinar cada tarefa isoladamente não é garantia de ganho.
- Mais dados não garantem ganho: a base ampliada com TrEMBL reduziu um pouco o desempenho na descrição livre e foi apenas comparável nos classificadores. Verifique a qualidade e a origem da anotação antes de aumentar volume.
- A acurácia varia com a frequência do termo nos dados de treino: uma análise com os 40 termos biológicos mais frequentes, extraídos com SciSpacy de 700 descrições reais sorteadas, mostra pontos de acurácia diferentes ao longo da frequência em escala logarítmica. Termo raro tende a sair pior.
- O texto do artigo está atrás de assinatura na Nature; o código e os dados estão no Zenodo, o que é o caminho aberto para quem quer reproduzir.

## Glossário

- Sequência de aminoácidos: a ordem das peças que formam cada proteína, escrita como uma cadeia de unidades. É a entrada do ProteinChat.
- Proteína: a molécula que a célula executa; a função dela é o que esse trabalho tenta prever.
- LLM (modelo de linguagem grande): modelo treinado em grandes volumes de texto e capaz de gerar respostas em linguagem natural.
- Multimodal: modelo que trabalha com mais de um tipo de informação ao mesmo tempo; aqui, a sequência da proteína e o texto.
- Codificador de proteína: a peça do modelo que traduz a sequência em representação interna; no teste, o xTrimoPGLM saiu melhor que o ESM-2 na descrição livre.
- Adaptador: a peça que liga a representação da proteína ao modelo de linguagem.
- Swiss-Prot: base pública de proteínas já estudadas, com a função anotada; de lá vieram mais de 1,5 milhão de triplas de treino.
- TrEMBL: base maior, com anotação automática; somada ao Swiss-Prot, reduziu um pouco o desempenho por trazer ruído e inconsistência.
- Tripla (proteína, pergunta, resposta): a unidade de treino em que cada item tem a sequência, o enunciado e a resposta esperada.
- Gene Ontology: o vocabulário padrão para nomear o que cada proteína faz; as categorias são fechadas.
- Fmax: a melhor pontuação F atingida por um método, o melhor equilíbrio entre precisão e revocação; quanto maior, melhor.
- Smin: medida de especificidade usada nesses testes; quanto menor, melhor.
- DeepGOPlus e NetGO 3.0: dois modelos treinados especificamente para prever função em categorias; encarados no teste de 1.000 proteínas por tarefa.
- BLASTp: método que busca semelhança de sequência para inferir função.
- Foldseek: método que compara estrutura proteica.
- ProtNLM: sistema de anotação automática da UniProt.
- InstructProtein: método que alinha linguagem humana e linguagem de proteína por instrução de conhecimento.
- Época de treino: uma passada completa pelo material de treino; o ajuste fino usou duas épocas extras por tarefa.
- Ajuste fino (fine-tuning): treino adicional de um modelo já treinado, agora numa tarefa específica.
- Aprendizado multi-tarefa: treinar o modelo em várias tarefas juntas, para que elas compartilhem representação.
- Cauda longa: categorias com poucos exemplos de treino, como ligação a molibdênio, cobalamina e biotina; a acurácia tende a cair nelas.
- Bootstrap: reamostragem repetida dos dados de teste, com reposição, usada para estimar a dispersão do resultado.
- t-SNE: técnica de visualização que desenha representações internas do modelo como pontos próximos quando são parecidos.
- Métrica automática: pontuação calculada por fórmula sobre a resposta do modelo, sem julgamento humano.

## Para onde ir depois

- Ler o artigo completo em nature.com/articles/s41594-026-01943-z, começando pelas figuras de comparação com o GPT-4 e pelas de função além das anotações.
- Baixar o código do trabalho no Zenodo, em doi.org/10.5281/zenodo.18842943, se você quiser ver como o modelo é montado.
- Consultar os dados no Zenodo, em doi.org/10.5281/zenodo.17694153, para entender o material de treino curado do Swiss-Prot.
- Conferir como funciona a anotação automática da UniProt no ProtNLM, em www.uniprot.org/help/ProtNLM, para comparar as duas abordagens: etiqueta automática e descrição em texto.
- Aplicar o teste dos dez casos no seu próprio terreno, com o modelo famoso, o barato e o específico do seu nicho, e guardar a contagem de erros.
- Repetir o teste a cada troca de modelo: o que vale é o acerto no seu terreno, medido nos seus casos.

## Além do vídeo

- A visualização t-SNE das representações de proteína extraídas pelo codificador e pelo adaptador do ProteinChat, que mostra como as proteínas ficam agrupadas no espaço interno do modelo.
- O processo de curadoria das triplas a partir do Swiss-Prot, com as porcentagens de entradas da base que incluem palavras-chave de cada categoria.
- O detalhe de que os demais dados que sustentam os achados do estudo estão disponíveis com o autor correspondente mediante solicitação razoável.
- O financiamento do trabalho pela National Science Foundation, com as concessões IIS2405974 e IIS2339216, e pelo National Institutes of Health, com a concessão R35GM157217.
- A informação de revisão por pares: o artigo passou pelo processo da Nature Structural & Molecular Biology e os relatórios dos revisores estão disponíveis.
- A comparação do BLASTp usando os cinco melhores resultados contra apenas o melhor resultado, avaliada tanto por métricas automáticas quanto por avaliação feita com modelo de linguagem.
- Os resultados completos das figuras, com médias e barras de desvio padrão das 10.000 reamostragens de bootstrap por teste.
