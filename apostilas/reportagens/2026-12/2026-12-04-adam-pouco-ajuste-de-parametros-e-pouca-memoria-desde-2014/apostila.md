# Adam: pouco ajuste de parâmetros e pouca memória desde 2014

_2026-12-04 · reportagem_

Esta apostila explica o Adam, um otimizador de treino de redes neurais apresentado no artigo de 2014 de Diederik P. Kingma e Jimmy Ba, e mostra por que ele foi desenhado para exigir pouca memória e pouco ajuste manual. Você vai entender o que é um otimizador, como o Adam adapta o tamanho do passo a partir do histórico do gradiente e quais propriedades o próprio artigo declara. Também vai ver a variante AdaMax, a linha do tempo do trabalho e os cuidados antes de trocar de método. No fim, você terá um roteiro curto para medir o gargalo do seu treino antes de escolher o otimizador.

## O contexto

![O gradiente vira um passo de atualização dos parâmetros pelo otimizador.](figuras/01-o-contexto.png)

_O gradiente vira um passo de atualização dos parâmetros pelo otimizador._

Treinar um modelo grande é um processo que consome muita memória e tempo. Cada ciclo de treino calcula quanto cada parâmetro deve mudar para o modelo errar menos. Esse cálculo usa o gradiente, que indica a direção e a intensidade da mudança. O otimizador é a regra que transforma esse gradiente em um passo concreto de atualização dos parâmetros.

O problema é que vários otimizadores exigem que você calibre manualmente números que controlam o passo, e essa calibração demanda tentativas. Quando o modelo e os dados são grandes, cada tentativa custa caro. Por isso, a eficiência do otimizador deixa de ser um detalhe e passa a pesar no orçamento do projeto.

Fonte: <https://arxiv.org/abs/1412.6980>

## O que é o Adam

O Adam é um algoritmo para otimização de primeira ordem baseada em gradiente, aplicado a funções objetivo estocásticas. Primeira ordem quer dizer que ele usa apenas o gradiente, sem calcular curvaturas mais complexas. Estocástica quer dizer que o cálculo usa amostras dos dados, e não o conjunto inteiro de uma vez, o que torna cada passo mais barato e um pouco ruidoso.

O nome da proposta está na própria descrição do artigo: o método se baseia em estimativas adaptativas de momentos de ordem inferior. Em termos simples, ele guarda uma média recente do gradiente e uma média recente do tamanho quadrático desse gradiente, e usa essas duas médias para decidir o passo de cada parâmetro. Como as médias acompanham o histórico recente, o método se ajusta ao terreno à medida que o treino avança.

Fonte: <https://arxiv.org/abs/1412.6980>

## Por que o Adam importa

O resumo do artigo afirma três promessas que definem o método: ele é simples de implementar, é computacionalmente eficiente e exige pouca memória. Essas promessas miram exatamente o gargalo que aparece em treinos grandes, em que memória e tempo de calibração competem com o próprio avanço do modelo.

Para quem programa, o ganho está em não precisar reinventar a regra de atualização a cada projeto. Para quem opera o treino, o ganho está em gastar menos memória e menos ciclos de tentativa e erro. O artigo declara que o método é adequado a problemas grandes em dados e/ou em parâmetros, que é justamente o cenário em que esse custo pesa.

Fonte: <https://arxiv.org/abs/1412.6980>

## Estimativas adaptativas: como o passo se ajusta

![Com passo fixo o treino oscila ou fica lento; o Adam ajusta o passo por parâmetro.](figuras/04-estimativas-adaptativas-como-o-passo-se-.png)

_Com passo fixo o treino oscila ou fica lento; o Adam ajusta o passo por parâmetro._

Em um otimizador simples, o tamanho do passo costuma ser fixo e escolhido por você. Se ele for grande demais, o treino oscila. Se for pequeno demais, o treino fica lento. O Adam tenta resolver isso medindo o histórico recente do gradiente e adaptando o passo parâmetro a parâmetro, em vez de depender de um valor único para tudo.

Na prática, isso significa que o método reage ao comportamento observado durante o treino. Se um parâmetro recebe gradientes mais intensos e consistentes, o passo dele muda de uma forma; se os gradientes são pequenos e variam muito, muda de outra. O efeito esperado é reduzir a tentativa e erro e fazer o treino avançar mais cedo.

Fonte: <https://arxiv.org/abs/1412.6980>

## Pouca memória

O artigo diz que o método tem poucos requisitos de memória. Isso importa porque, em um treino, o otimizador guarda informação extra para cada parâmetro do modelo. Quanto mais memória essa informação consome, menos espaço sobra para o modelo crescer ou para o lote de dados processado de cada vez.

O que o artigo declara é um baixo requisito de memória para o método. Ele não diz quanto isso economiza em um caso específico, e você não deve transferir essa afirmação para o seu hardware sem medir.

Fonte: <https://arxiv.org/abs/1412.6980>

## Hiperparâmetros de leitura intuitiva

Hiperparâmetros são os números que você escolhe antes do treino e que controlam o comportamento do otimizador. O artigo afirma que os hiperparâmetros do Adam têm interpretações intuitivas e que, em geral, exigem pouco ajuste.

Isso quer dizer que a fase de calibração tende a ser mais curta: você ajusta poucos botões e observa uma resposta previsível do treino. Essa afirmação vem do próprio artigo e descreve o que os autores esperam do método. Ela não substitui a medição no seu caso.

Fonte: <https://arxiv.org/abs/1412.6980>

## Invariância à reescala diagonal

O artigo diz que o método é invariante à reescala diagonal dos gradientes. Em palavras simples, se você multiplicar o gradiente de cada parâmetro por um fator próprio desse parâmetro, o passo do Adam não muda do jeito que mudaria em um otimizador sem essa propriedade. Isso faz diferença quando diferentes partes do modelo têm escalas de gradiente muito distintas.

Essa propriedade não garante resultado melhor em qualquer caso. Ela descreve como o método se comporta frente a uma mudança de escala, e isso ajuda a entender por que ele lida bem com escalas diferentes entre parâmetros.

Fonte: <https://arxiv.org/abs/1412.6980>

## Objetivos não estacionários e gradientes ruidosos

Um objetivo não estacionário é aquele que muda ao longo do treino, porque os dados ou a própria tarefa mudam. Gradientes ruidosos são gradientes que variam muito de uma amostra para outra, e gradientes esparsos são aqueles em que muitos valores são zero na maior parte do tempo. O artigo declara que o método é apropriado para esses cenários.

Para o leitor, a leitura útil é esta: o Adam foi pensado para cenários em que o sinal do gradiente é irregular, e não apenas para problemas comportados. Ainda assim, a adequação é uma afirmação do artigo, que você deve checar no seu problema.

Fonte: <https://arxiv.org/abs/1412.6980>

## AdaMax: a variante baseada na norma do infinito

O artigo discute o AdaMax, uma variante do Adam baseada na norma do infinito. A norma do infinito mede o tamanho de um vetor pelo seu maior componente em valor absoluto. Na variante, essa medida entra no lugar da média quadrática usada pelo Adam original.

A variante pertence à mesma família e compartilha a base do método. A escolha entre Adam e AdaMax depende do comportamento do seu gradiente. Quem busca previsibilidade pode testar a variante e comparar os resultados no próprio treino.

Fonte: <https://arxiv.org/abs/1412.6980>

## Como funciona na prática

Imagine que você treina um modelo e, na primeira tentativa, o treino trava porque a memória se esgota. Com um otimizador que guarda pouca informação extra por parâmetro, o mesmo treino pode caber na máquina e deixar espaço para o modelo crescer. Esse é o ganho que o artigo descreve como baixo requisito de memória.

Imagine agora que você precisa testar várias configurações. Se o otimizador pede poucos ajustes, você gasta menos ciclos mexendo em números e mais ciclos observando o resultado do treino. A diferença não está em uma promessa mágica, e sim em quantas tentativas você precisa fazer até encontrar uma configuração que funcione.

Fonte: <https://arxiv.org/abs/1412.6980>

## Linha do tempo

![Marcos das versões do artigo sobre o Adam, de dezembro de 2014 a janeiro de 2017.](figuras/11-linha-do-tempo.png)

_Marcos das versões do artigo sobre o Adam, de dezembro de 2014 a janeiro de 2017._

O artigo tem uma história de versões. As datas abaixo seguem as declaradas na página do arXiv, para você localizar o trabalho no tempo.

- 22 de dezembro de 2014: primeira versão do artigo submetida ao arXiv.
- Janeiro de 2015: segunda versão, a primeira de uma série de revisões.
- 2015: o artigo aparece como trabalho publicado na 3ª International Conference for Learning Representations, em San Diego.
- 30 de janeiro de 2017: última revisão do artigo, na versão 9, que é a versão atual citada na página do arXiv.

Fonte: <https://arxiv.org/abs/1412.6980>

## Quem ganha e quem perde

Quem ganha com o Adam é quem treina modelos grandes e precisa de um otimizador que exija menos memória e menos calibração. Para esse público, o método reduz o custo de tentar várias configurações e facilita entrar em um treino novo sem começar do zero na escolha da regra de atualização.

Quem pode perder é quem assume que um método único resolve todo caso. O artigo mostra propriedades e resultados empíricos, mas a escolha final depende do gradiente do seu problema. Quem não mede o próprio gargalo corre o risco de trocar de método sem saber se o problema estava ali.

Fonte: <https://arxiv.org/abs/1412.6980>

## O que ainda não se sabe

Os resultados de desempenho do artigo são declarados pelos autores. O resumo afirma que os resultados empíricos mostram que o Adam funciona bem na prática e que se compara favoravelmente a outros métodos de otimização estocástica. Isso é uma conclusão do trabalho, e você deve checá-la no seu contexto.

O artigo também traz uma análise teórica da convergência e um limite de regret comparável aos melhores resultados conhecidos no framework de otimização convexa online. Essa análise descreve o comportamento do método em um quadro teórico e não garante ganho em qualquer modelo.

- Pouca memória é uma propriedade declarada, não um valor medido no seu hardware.
- Pouco ajuste é uma expectativa dos autores para os hiperparâmetros, não uma garantia.
- A escolha entre Adam e AdaMax depende do comportamento do seu gradiente.
- O consumo de memória costuma ser o limite real do treino, por isso vale medi-lo antes de decidir.

Fonte: <https://arxiv.org/abs/1412.6980>

## O que você pode fazer

1. meça o gargalo do seu treino, anotando quanto da memória disponível é usada e quanto tempo você gasta calibrando números antes de o treino render. Resultado esperado: você sabe se o limite é memória, calibração ou outra coisa.
2. só depois de medir, decida se vale trocar de método. Resultado esperado: a troca responde a um problema observado, e não a uma impressão.
3. se você busca previsibilidade, teste o AdaMax no mesmo treino e compare com o Adam. Resultado esperado: você tem duas curvas de treino lado a lado para decidir com base nos seus dados.

Fonte: <https://arxiv.org/abs/1412.6980>

## Glossário

- Otimizador: regra que transforma o gradiente em um passo de atualização dos parâmetros do modelo.
- Gradiente: indicação da direção e da intensidade em que um parâmetro deve mudar para o modelo errar menos.
- Hiperparâmetro: número escolhido antes do treino que controla o comportamento do otimizador.
- Estocástico: que usa amostras aleatórias dos dados em vez do conjunto inteiro de uma vez.
- Momentos de ordem inferior: médias simples do histórico do gradiente, usadas para estimar o passo.
- Norma do infinito: medida do tamanho de um vetor pelo seu maior componente em valor absoluto.
- Objetivo não estacionário: função a otimizar que muda ao longo do treino.
- Gradiente esparso: gradiente em que a maior parte dos valores é zero.

## Para onde ir depois

- Leia o artigo original no arXiv (https://arxiv.org/abs/1412.6980) e localize o resumo, a seção do algoritmo e a variante AdaMax.
- No seu próximo treino, faça a medição do gargalo antes de qualquer troca de método.
- Compare Adam e AdaMax no mesmo problema e registre o que mudou na memória e na estabilidade do treino.

Fonte: <https://arxiv.org/abs/1412.6980>

## Além do vídeo

- Número do DOI do artigo (10.48550/arXiv.1412.6980), que identifica a versão registrada.
- Histórico completo das nove versões do artigo, com as datas de cada revisão.
- Análise teórica de convergência do algoritmo, com o limite de regret sob o framework de otimização convexa online.
- Afirmação de que os resultados empíricos comparam favoravelmente o Adam a outros métodos de otimização estocástica.
- Relação do Adam com os algoritmos relacionados que o inspiraram, discutida no artigo.
- Possibilidade de ler o artigo em PDF ou em HTML experimental na página do arXiv.
