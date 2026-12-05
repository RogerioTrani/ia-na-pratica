# CellGemma roda em uma GPU e testa milhares de tratamentos

_2026-12-05 · noticia_

Esta apostila explica o CellGemma, modelo aberto do Google DeepMind que prevê como células humanas reagem a medicamentos, e como a triagem virtual pode reduzir os testes que precisam ir para a bancada. Você vai entender como o modelo representa uma célula, por que ele foca só nos genes que mudam com o tratamento e o que o teste de laboratório com o gene GPNMB mostrou. Também vai ver cada número do anúncio com o que ele significa, o que conferir antes de confiar neles e como começar pelos caminhos oficiais. Ao final, você sabe dar os primeiros passos para usar o modelo e avaliar se os resultados fazem sentido.

## O fato

Em 1º de dezembro de 2026, o Google DeepMind anunciou o CellGemma, um modelo de fundação biológica aberto, de próxima geração. Ele foi feito para prever como células humanas reagem a tratamentos candidatos, para que pesquisadores testem milhares de estratégias no computador antes de levar alguma ao laboratório.

O anúncio foi publicado no blog do Google, e o modelo tem página própria no site do DeepMind. Segundo o anúncio, em colaboração com parceiros acadêmicos, as previsões do CellGemma já foram testadas em laboratório. O resultado: candidatos a medicamentos que tornam células tumorais, antes resistentes, sensíveis à imunoterapia CAR T.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/>

## Por que isso importa

Um remédio raramente faz uma coisa só dentro da célula. Ao atingir um alvo, ele pode desencadear uma reação em cadeia em várias vias conectadas. A resposta ainda depende do contexto, como o tipo específico de célula. Por isso, muitas vezes não existe um jeito confiável de escolher quais medicamentos testar ou quais genes priorizar.

Sem esse critério, a pesquisa costuma depender da intuição do cientista, que testa na bancada, uma a uma, substâncias que agem em um gene que ele já conhece bem. Esse processo de tentativa e erro físico é lento e caro, então só uma pequena fração das estratégias possíveis chega a ser testada. A triagem virtual muda essa ordem: o computador faz a primeira seleção, e a bancada recebe menos apostas, mas mais fortes.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/>

## A célula como frase de genes ativos

![Antes, o nome do gene se partia em tokens; agora cada gene é uma unidade inteira.](figuras/03-a-celula-como-frase-de-genes-ativos.png)

_Antes, o nome do gene se partia em tokens; agora cada gene é uma unidade inteira._

Modelos de linguagem comuns quebram nomes de genes desconhecidos em pedaços menores, chamados tokens. Com isso, a identidade do gene se perde. O CellGemma recebeu quase 20.000 tokens dedicados a genes humanos, então cada gene entra como uma unidade inteira. Isso preserva a identidade de cada gene e comprime os dados, o que permite ao modelo guardar sequências biológicas mais ricas na memória.

Com esse vocabulário, qualquer célula vira o que o anúncio chama de «frase celular»: uma sequência ordenada dos seus genes ativos. Exemplo: imagine uma célula com três genes ativos. Na frase celular, eles aparecem como três palavras, na ordem em que estão ativos. O modelo lê essa frase como um texto, do mesmo jeito que lê uma frase em português.

Fonte: <https://deepmind.google/models/gemma/cellgemma>

## Contexto biológico para remédios novos

Para prever a reação a um remédio que nunca foi visto, o modelo não tem histórico daquela substância. Por isso, o CellGemma junta cada frase celular a um contexto biológico. Para medicamentos químicos, ele lê a estrutura molecular da substância. Para alvos que são genes ou citocinas, ele lê as redes locais de proteínas vizinhas desse alvo.

Na prática, isso significa que o modelo usa duas informações ao mesmo tempo: o estado da célula e o que o tratamento é, em termos de molécula ou de rede de proteínas. A previsão sai dessa combinação, e não de uma lista de respostas decoradas.

Fonte: <https://deepmind.google/models/gemma/cellgemma>

## Foco na mudança que o tratamento causa

Modelos comuns desperdiçam capacidade prevendo milhares de genes de fundo, que não mudam, ou respostas genéricas de estresse celular, que parecem iguais em remédios diferentes. Essa informação não ajuda a escolher nada. O CellGemma descarta esse ruído e gera uma lista compacta, só com os genes que sobem ou descem em relação à média esperada para aquela célula.

Essa lista é o que interessa ao pesquisador. Nela aparecem as mudanças específicas de cada tratamento, como a forma como certas células resistem ao remédio ou ativam vias de sobrevivência de reserva. Exemplo: se duas substâncias causam o mesmo estresse geral, a lista curta mostra só os genes que diferem entre elas.

Fonte: <https://deepmind.google/models/gemma/cellgemma>

## Os quatro tipos de intervenção

![Os quatro tipos de intervenção biológica cuja reação celular o CellGemma prevê.](figuras/06-os-quatro-tipos-de-intervencao.png)

_Os quatro tipos de intervenção biológica cuja reação celular o CellGemma prevê._

O anúncio diz que o CellGemma prevê a reação das células a quatro grandes tipos de intervenção biológica. O primeiro são os medicamentos químicos, que são moléculas pequenas. O segundo são as citocinas, proteínas de sinalização do sistema imune. O terceiro são as perturbações genéticas feitas com CRISPR. O quarto são tratamentos reais, a partir de conjuntos de dados de tumores de pacientes.

A célula de partida também pode variar: pode ser um tumor de paciente, uma célula imune ou uma linhagem celular de laboratório. O modelo ainda pode simular combinações de mudanças genéticas ao mesmo tempo, para mostrar como vários genes trabalham juntos e como o câncer encontra vias de reserva para sobreviver ao tratamento.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/>

## Um modelo que cabe em uma GPU de estação de trabalho

O CellGemma é construído sobre a arquitetura Gemma 4 e é compacto. Esse porte pequeno cabe em uma única GPU de estação de trabalho moderna. Pela descrição oficial, isso permite que cientistas de qualquer lugar rodem triagens virtuais em grande escala de forma rápida e acessível, direto na máquina de trabalho.

Para entender o ganho, pense no que era preciso antes: grandes clusters de computação em nuvem para cargas pesadas. Com o modelo rodando localmente, um laboratório sem essa infraestrutura consegue fazer a mesma conta. O anúncio também diz que a execução local permite fazer as simulações de forma privada, sem enviar os dados para fora.

Fonte: <https://deepmind.google/models/gemma/cellgemma>

## Teste de laboratório com GPNMB e CAR T

CAR T é uma imunoterapia que modifica células de defesa para reconhecer e atacar células de câncer que exibem um alvo específico na superfície, chamado antígeno. Ela transformou o tratamento de cânceres do sangue, mas enfrenta mais dificuldades em outros tumores. Um dos problemas é que a célula tumoral pode não responder se não expressar antígeno suficiente na superfície. Por isso, há interesse crescente em direcionar células CAR T contra o antígeno GPNMB, que aparece em vários tipos de câncer.

Para achar uma forma de aumentar a expressão de GPNMB nas células tumorais, o CellGemma rodou mais de um milhão de simulações virtuais: uma varredura genômica de quase 20.000 genes humanos e uma varredura química de 15.000 medicamentos. Combinando as duas varreduras, o modelo priorizou candidatos a medicamentos que, segundo a previsão, aumentariam a expressão de GPNMB.

Guiados por essas previsões, os pesquisadores testaram os medicamentos em linhagens de câncer de tireoide com GPNMB baixo ou indetectável. Vários dos medicamentos priorizados aumentaram a proteína GPNMB na superfície das células tumorais. Ao pré-tratar essas células com os medicamentos antes de colocá-las junto com células CAR T de GPNMB humanas, o tratamento eliminou as células tumorais. Apenas as células CAR T, sem o pré-tratamento, não conseguiram isso. O anúncio apresenta o resultado como prova de conceito em laboratório, não como tratamento para pacientes.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/>

## Os números

Cada número abaixo vem do anúncio. Ele só faz sentido com a unidade e a comparação ao lado.

- 32 avaliações de referência: o CellGemma foi o único modelo do estudo a superar a média da população em todas elas. Mede a precisão da previsão de mudanças na atividade dos genes, não a eficácia de um remédio.
- Quase 20.000 tokens dedicados a genes humanos: cada gene é uma unidade inteira no vocabulário do modelo, o que preserva a identidade de cada um.
- Mais de 564 milhões de estados celulares: é o volume de dados de treinamento, medido em estados de células. Não indica quantos tipos de câncer o modelo cobre.
- Um sexto do tamanho do modelo de 27B lançado no ano anterior: o CellGemma é bem menor que o modelo anterior da mesma equipe, o que explica por que ele roda em uma GPU de estação de trabalho.
- Quase 50% a mais de sinal biológico verdadeiro que uma média estatística simples: a comparação é com uma média simples, e não com outros modelos de previsão.
- Mais de um milhão de simulações virtuais, com quase 20.000 genes e 15.000 medicamentos: é o volume de triagem usado no teste do GPNMB. Ele mostra a escala da triagem, não a taxa de acerto.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/>

## O que muda para você

Se você pesquisa biologia, bioinformática ou química medicinal, a mudança é de ordem: a triagem pode acontecer antes da bancada e em volume maior. Você leva para o laboratório as apostas mais fortes, e não todas as possibilidades. O anúncio diz que o modelo é aberto e roda local, então a conta pesada sai da nuvem e vai para a máquina do pesquisador.

Exemplo: um grupo quer comparar milhares de estratégias de tratamento contra um tumor. Em vez de testar cada uma na bancada, roda a triagem virtual, lê a lista curta de genes que sobem ou descem em cada caso e leva à bancada só os candidatos que se destacam. A previsão não substitui o teste físico: ela decide onde o teste físico vai gastar tempo.

## O que fazer hoje

1. Abra a página do modelo em deepmind.google/models/gemma/cellgemma e leia a descrição. Resultado esperado: você sabe o que o modelo prevê, para quem foi feito e qual é o recorte das avaliações.
2. Clique em Try in Google Colab na página do modelo. Resultado esperado: o notebook do CellGemma abre no navegador, pronto para ser executado.
3. Clique em Download from Hugging Face na página do modelo, ou baixe os pesos no Hugging Face. Resultado esperado: os pesos do modelo ficam disponíveis para rodar na sua própria máquina.
4. Leia o preprint «Predicting Transcriptional Responses to Diverse Perturbations with CellGemma», indicado no anúncio. Resultado esperado: você entende o método por trás das previsões e em que condições cada resultado foi medido.

Fonte: <https://deepmind.google/models/gemma/cellgemma>

## O que conferir

O resultado de laboratório foi feito em linhagens de câncer de tireoide com GPNMB baixo ou indetectável, com células CAR T de GPNMB humanas. Não foi feito em pacientes. Trate o caso como prova de conceito, que mostra um caminho de pesquisa.

As 32 avaliações medem a precisão em prever mudanças na atividade dos genes, no estudo do anúncio. Elas não medem eficácia clínica nem segurança de um medicamento. O «único» modelo a superar a média vale só para esse estudo.

Uma previsão é uma hipótese. Antes de tratar um medicamento previsto como candidato real, a confirmação precisa vir do laboratório. Os próprios autores tratam o modelo como forma de priorizar testes, não de decidir sozinhos.

A licença do CellGemma é Apache 2.0. Leia os termos dessa licença antes de usar o modelo em um projeto.

Antes de rodar, veja se a sua GPU segue o porte descrito: uma GPU de estação de trabalho moderna. Em máquinas menores, o modelo pode não rodar bem.

## Glossário

- CAR T: imunoterapia que modifica células de defesa para reconhecer e atacar células tumorais com um alvo específico na superfície.
- Citocina: proteína de sinalização do sistema imune, que transmite mensagens entre células de defesa.
- CRISPR: técnica que altera genes de forma direcionada, usada aqui para simular perturbações genéticas.
- Frase celular: representação de uma célula como sequência ordenada dos seus genes ativos.
- GPNMB: gene cuja proteína aparece na superfície de algumas células tumorais, usado como alvo no teste com CAR T.
- GPU: processador gráfico, muito usado para rodar modelos de IA de forma rápida.
- Linhagem celular: população de células de laboratório que se reproduz de forma contínua e serve de modelo para estudos.
- Modelo de fundação: modelo grande, treinado com muitos dados, que pode ser adaptado a várias tarefas.
- Token: unidade de texto que o modelo lê. Aqui, cada gene humano recebe um token próprio.
- Triagem virtual: teste feito no computador para escolher quais estratégias merecem ir para a bancada.
- Média esperada: resposta média que se espera de uma célula, usada como referência para ver o que mudou com o tratamento.

## Para onde ir depois

- Rode o CellGemma no Google Colab com uma lista pequena de medicamentos conhecidos e observe como a saída organiza os genes que sobem e descem.
- Compare a lista de genes de uma previsão com o que já se sabe sobre a via de ação do medicamento.
- Leia o preprint do estudo e anote, para cada número do anúncio, o estudo, a comparação e a unidade usados.
- Estude o que é CAR T e por que a expressão do antígeno na superfície do tumor limita o tratamento.

Fonte: <https://deepmind.google/models/gemma/cellgemma>

## Além do vídeo

- Acesso ao CellGemma também pelo Google AI Edge e pelo Google AI Studio, citados nas páginas oficiais.
- Formulário para propor casos de uso e colaboração com a equipe do Google DeepMind, aberto a um número selecionado de grupos de pesquisa.
- Comparação do CellGemma com o modelo de 27B lançado no ano anterior, citada no anúncio como base do tamanho reduzido.
- Anúncio de que a equipe pretende entregar as ferramentas diretamente à comunidade científica, com acesso aberto para pesquisadores acadêmicos e para computational biologists de empresas farmacêuticas.
- Uso previsto do modelo para priorizar alvos genéticos para o laboratório, além de explorar compostos conhecidos em novos contextos celulares.
