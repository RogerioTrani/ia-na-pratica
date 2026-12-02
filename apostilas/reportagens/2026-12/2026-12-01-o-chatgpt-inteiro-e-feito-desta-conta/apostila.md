# O ChatGPT inteiro é feito desta conta

_2026-12-01 · reportagem_

Esta apostila explica como a conta de uma reta, y = ax + b, é a base de uma rede neural. Você vai entender a diferença entre regressão e classificação e ver por que uma reta sozinha não basta quando fatores se combinam. Também vai aprender o papel dos pesos, do viés, das camadas e da não linearidade. No fim, você terá um passo a passo para começar a modelar um problema com rede neural.

## O contexto: a pergunta que está por trás de toda rede neural

Todo cientista de dados que constrói uma rede neural complexa começa com a mesma pergunta: como a saída muda quando a entrada muda? A equação de uma reta, y = ax + b, responde a essa pergunta da forma mais simples possível. Quando x aumenta, y pode subir, cair ou ficar igual, e a reta não tem surpresas.

Uma rede neural profunda faz a mesma pergunta, só que de um jeito flexível. Ela consegue isso porque empilha várias contas de reta, uma sobre a outra, e acrescenta ajustes não lineares para que a rede se adapte ao resultado desejado. Entender a reta é, portanto, o primeiro passo para entender a rede.

## A reta y = ax + b, peça por peça

Uma reta significa que a saída muda de forma constante conforme a entrada muda. Na equação, y é a variável de saída, o que você quer descobrir. O x é a variável de entrada, o que você conhece. O a é a inclinação: quanto y muda para cada unidade de x. O b é o intercepto: o valor de y quando x é zero.

Para ver isso na prática, imagine uma professora de matemática, a Ms. Poly, que quer montar um plano de estudo. Ela parte de uma regra simples, com um único fator: as horas de estudo por semana. Ela supõe que todo aluno tira pelo menos 30 pontos sem estudar e que cada hora de estudo soma 3 pontos. Com isso, escreve y = 3x + 30. Nessa equação, 3 é o quanto a nota sobe por hora e 30 é a nota mínima.

## Regressão linear: prever um número a partir de dados reais

A regra de 3x + 30 era um palpite. Quando a professora aplica uma prova surpresa e coleta as horas de estudo de cada aluno, a fórmula deixa de funcionar. Sem uma equação que descreva a relação entre x e y, não há como prever a nota de um aluno novo que só informou as horas de estudo. Encontrar uma equação que se ajuste aos pontos é chamado de ajuste de curva, ou regressão.

A regressão linear busca a reta que capta a tendência dos dados existentes para prever valores de novas entradas. Não há fórmula pronta: a professora começa com um palpite, compara com a realidade e corrige. Na primeira tentativa, ela usa y = 3x + 30 e vê que a reta precisa de mais inclinação, porque os alunos ganham mais nota por hora de estudo do que o previsto. Ela muda o a para 4 e obtém y = 4x + 30. Na terceira tentativa, percebe que a reta precisa subir inteira, pois mesmo sem estudo os alunos têm nota mais alta. Ela mantém a inclinação 4 e muda o b para 40, chegando a y = 4x + 40, que cobre a maioria dos pontos.

Com essa equação, a previsão para um aluno que estudou 3,5 horas é y = 4 × 3,5 + 40 = 54 pontos. O número vem da conta, não de um chute. Ainda assim, ele é uma estimativa: a reta é a melhor aproximação encontrada para os dados, e não uma certeza sobre cada aluno.

## Classificação linear: decidir entre duas classes

Às vezes a professora não quer prever a nota, e sim saber se o aluno passa ou reprova. Nesse caso, o problema é de classificação. A reta funciona como uma fronteira que separa as classes, com cada uma de um lado.

A regra de corte é: nota de 50 ou mais é aprovação, abaixo de 50 é reprovação. Pela tabela, 3 horas de estudo correspondem a 52 pontos, então a professora escolhe x = 3 como linha de corte. Ela testa com 9 horas, que caem do lado da aprovação, e confirma a decisão.

O neurônio dessa classificação tem duas partes. Na parte de pré-ativação, calcula-se um valor intermediário: z = x - 3, em que a = 1 mostra a influência das horas de estudo e b = -3 indica o mínimo de horas para passar. Na parte de ativação, uma regra de limiar decide a classe: y = 1 (aprovado) se z >= 0, e y = 0 (reprovado) se z < 0. A reta de regressão prevê um valor; a de classificação decide um lado.

## Por que uma reta sozinha não basta

Na vida real, a nota de um aluno depende de muitos fatores ao mesmo tempo: horas de estudo, horas de sono, cansaço por excesso de estudo, dificuldade dos temas e padrão da prova. Esses fatores não agem sozinhos nem têm relação simples e linear com a nota. Uma reta só consegue descrever uma tendência única, que sempre sobe ou sempre desce.

Veja o caso do sono e do cansaço. O cansaço reduz a nota, e o sono bem dormido a aumenta. Mas o cansaço diminui quando o aluno descansa, então os dois fatores se influenciam. Para representar isso, o sistema precisa primeiro entender cada fator separadamente e depois entender como um interfere no outro. Uma única reta não faz essas duas etapas.

## Camadas: somar linhas em cadeia

![Pilha de camadas: as entradas passam pela primeira camada e depois pela camada seguinte.](figuras/06-camadas-somar-linhas-em-cadeia.png)

_Pilha de camadas: as entradas passam pela primeira camada e depois pela camada seguinte._

A solução é empilhar camadas. A primeira camada combina as entradas de forma independente, usando uma equação do tipo z = Wx + b. Aqui, W é a matriz de pesos, que mostra o impacto de cada entrada, x é o conjunto de entradas e b é o viés, que representa a suposição inicial do modelo. Essa equação lembra a da regressão, mas agora ela combina vários fatores ao mesmo tempo. No começo, W e b recebem valores aleatórios e são ajustados depois, da mesma forma que nos exemplos anteriores.

A camada seguinte olha o resultado da primeira e descobre as interações. É aqui que o sistema percebe se o sono reduz o cansaço e, por consequência, ajusta a nota final. Cada camada aplica transformação linear e não linear sobre os valores que recebe da camada anterior, e o número de camadas e neurônios depende do problema.

## Não linearidade: a curva que a reta não desenha

![Uma reta só sobe ou só desce; com a ativação, a curva sobe e depois desce.](figuras/07-nao-linearidade-a-curva-que-a-reta-nao-d.png)

_Uma reta só sobe ou só desce; com a ativação, a curva sobe e depois desce._

Estudar mais pode aumentar a nota, mas, quando o cansaço supera o efeito das horas de estudo, a nota cai. O resultado é uma curva que sobe e depois desce, e uma reta não representa isso. Por isso a rede aplica uma função de ativação sobre o valor intermediário, escrita como a = g(z), em que a é a saída da ativação e g é a função escolhida.

Um exemplo é a ReLU, que devolve z quando z é positivo e zero quando não é: y = ReLU(z) = max(0, z). Ela não tem inclinação constante e deixa o valor passar para a próxima camada só quando o efeito combinado dos fatores é maior que zero. Existem outras funções não lineares, e a escolha depende do problema.

## Como funciona na prática: a professora e a rede

Imagine que a professora quer prever se o aluno passa, usando cinco entradas: horas de estudo, horas de sono, cansaço, dificuldade dos temas e padrão da prova. Na primeira camada, ela usa dois neurônios. O primeiro dá mais peso a estudo, cansaço e descanso, e pouco peso às outras entradas. O segundo dá mais peso à dificuldade dos temas e ao padrão da prova.

Cada neurônio calcula seu z e passa o resultado pela ReLU. Se o z do primeiro neurônio for grande o bastante para influenciar a decisão, ele segue para a camada seguinte; se não, o valor é descartado. A segunda camada recebe essas saídas e cruza as informações, por exemplo, que o sono reduz o cansaço e o cansaço reduz a nota. Como a saída é aprovação ou reprovação, a última etapa aplica transformação linear e também não linear, para obter a decisão final. Se a saída fosse a nota em pontos, bastaria a transformação linear.

## O que você pode fazer: passo a passo para modelar uma rede

![Três primeiras etapas para modelar uma rede: definir o problema, a entrada e a camada ocul](figuras/09-o-que-voce-pode-fazer-passo-a-passo-para.png)

_Três primeiras etapas para modelar uma rede: definir o problema, a entrada e a camada ocul_

1. Defina o problema com clareza. Anote quais são as entradas, qual é a saída e se o problema é de regressão (prever um valor) ou de classificação (decidir uma classe). Resultado esperado: você sabe o que a rede deve prever e de que tipo é o problema.
2. Defina a camada de entrada. Liste cada fator como x1, x2, x3 e assim por diante. Nesta etapa não há cálculo. Resultado esperado: cada fator aparece numerado, pronto para entrar na rede.
3. Monte a primeira camada oculta. Use z = Wx + b para combinar as entradas, com dois neurônios para começar, e aplique a ReLU sobre cada z. Resultado esperado: duas saídas que mostram a combinação dos fatores, zeradas quando o valor é negativo.
4. Empilhe as camadas. Use a saída da primeira camada como entrada da próxima, cada uma com transformação linear e não linear. Resultado esperado: a rede passa a enxergar como os fatores interagem entre si.
5. Defina a saída. Se o objetivo é um número, aplique só a transformação linear na última camada. Se o objetivo é sim ou não, aplique também a transformação não linear. Resultado esperado: a saída tem o formato compatível com o tipo de problema.
6. Treine o modelo. Comece com pesos e vieses aleatórios, faça uma previsão, compare com o resultado esperado e corrija os pesos e vieses. Repita até o resultado melhorar. Resultado esperado: a diferença entre previsão e realidade diminui a cada rodada.
7. Use o modelo. Depois de treinado, aplique a rede a novas entradas para obter resultados. Resultado esperado: a rede devolve uma previsão ou uma decisão para um caso que ela não viu no treino.

## O que conferir antes de confiar no modelo

A reta da professora é um exemplo didático. Os números 3, 4, 30, 40 e a regra de 50 pontos foram escolhidos para ensinar o raciocínio e não representam uma escola real. Antes de usar a mesma lógica em dados reais, confira se os dados coletados cobrem a faixa de valores que você quer prever.

Uma reta prevê bem enquanto a tendência é estável. Se os fatores se combinam de forma não linear, uma reta erra, e isso pode passar despercebido se você só olhar a inclinação. Teste o modelo com casos que não usou no ajuste e compare com o resultado real.

Os pesos e vieses da rede começam aleatórios, e o resultado depende do ajuste feito no treino. Dois treinos com os mesmos dados podem dar modelos diferentes. Verifique se o erro diminui de forma consistente e se a previsão faz sentido para casos extremos.

## Glossário

- Regressão: técnica que encontra uma equação para prever um valor numérico a partir de dados.
- Classificação: técnica que decide em qual de duas ou mais classes uma entrada se encaixa.
- Ajuste de curva: processo de encontrar uma equação que se aproxima dos pontos coletados.
- Neurônio: unidade de cálculo que combina entradas com pesos e viés e produz uma saída.
- Peso (a ou W): número que mostra o quanto cada entrada influencia o resultado.
- Viés (b): valor que desloca a reta ou a conta, representando a suposição inicial do modelo.
- Pré-ativação (z): valor intermediário calculado antes da função de ativação.
- Função de ativação: regra que transforma o valor intermediário, criando a não linearidade.
- ReLU: função que devolve z quando z é positivo e zero quando não é.
- Não linearidade: característica de uma relação em que a saída não muda de forma constante com a entrada, formando uma curva.
- Camada oculta: camada entre a entrada e a saída, que combina e transforma os valores.
- Treinamento: processo de ajustar pesos e vieses comparando previsões com resultados esperados, repetidamente.

## Para onde ir depois

- Antes de modelar qualquer problema, pergunte se aumentar uma variável sempre melhora o resultado ou se existe um ponto de virada. Essa pergunta decide se uma reta basta ou se você precisa de camadas e não linearidade.
- Pratique os cinco passos com um problema seu que tenha dois fatores que se influenciam. Escreva as entradas, a saída e o tipo de problema antes de qualquer conta.
- Siga para mais resumos práticos de IA.

## Além do vídeo

- Lista de cursos recomendados de parceiros, com carga horária e avaliações, que acompanha o texto original e não ensina o assunto.
- Exemplos de problemas reais que exigem redes profundas, como classificação de imagens, tradução de textos e chatbots, citados no texto original sem desenvolvimento.
