# Grokking: generalização depois do overfitting, estudo de 2022

_2026-12-04 · reportagem_

Esta apostila explica o grokking, fenômeno descrito no artigo de 2022 sobre redes neurais treinadas em datasets pequenos e gerados por algoritmo. Em alguns desses casos, o acerto fora do treino sai do nível de chute e chega à generalização perfeita bem depois do ponto de overfitting. Você vai entender o que é overfitting e generalização, por que o platô do treino pode enganar e o que muda quando o dataset é menor. No fim, saberá o que acompanhar no seu próprio treino para não desistir cedo demais.

## O fato

Em 6 de janeiro de 2022, cinco pesquisadores enviaram ao arXiv o artigo «Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets» (arXiv:2201.02177). Os autores são Alethea Power, Yuri Burda, Harri Edwards, Igor Babuschkin e Vedant Misra.

O artigo estuda redes neurais treinadas em datasets pequenos, gerados por algoritmo. Nesse cenário, os autores observaram que a rede passa de um acerto no nível do chute aleatório para a generalização perfeita, em algumas situações. Essa melhora pode acontecer bem depois do ponto em que o modelo já começou a decorar o treino (o overfitting). Os autores chamaram esse processo de «grokking».

Fonte: <https://arxiv.org/abs/2201.02177>

## Por que isso importa

Quando você treina uma rede neural, ela ajusta seus parâmetros para acertar os exemplos do treino. Existe uma diferença entre aprender o padrão e memorizar os exemplos. Um modelo que só memoriza acerta o que já viu e erra o que é novo. Essa segunda capacidade, acertar dados que não estavam no treino, é a generalização.

O overfitting é o momento em que o modelo passa a decorar o treino e a generalização para de melhorar, ou piora. A leitura comum é que, nesse ponto, o treino deve parar. O artigo mostra que, em certos casos, a generalização ainda pode subir depois desse ponto. Por isso o tema importa para quem treina modelos: parar cedo demais pode significar jogar fora uma melhora que ainda viria.

Fonte: <https://arxiv.org/abs/2201.02177>

## Grokking: generalizar depois de decorar

![Mostra a subida do acerto fora do treino, do nível do chute até a generalização.](figuras/03-grokking-generalizar-depois-de-decorar.png)

_Mostra a subida do acerto fora do treino, do nível do chute até a generalização._

Grokking descreve redes que melhoram a generalização de forma tardia. Nos experimentos do artigo, o acerto fora do treino começa no nível do chute aleatório. Depois de um período, ele sobe até a generalização perfeita.

O detalhe que muda a leitura é que essa subida acontece depois do ponto de overfitting. Ou seja, o modelo já estava decorando o treino, e mesmo assim a generalização ainda melhorou. O fenômeno foi observado em situações específicas, e não em qualquer rede treinada com qualquer dado.

Fonte: <https://arxiv.org/abs/2201.02177>

## Datasets pequenos e algorítmicos

Os autores estudam o fenômeno em datasets pequenos e algorítmicos, ou seja, conjuntos de exemplos gerados por uma regra definida antes do treino. Em vez de coletar dados do mundo real, o pesquisador sabe exatamente qual padrão deve ser aprendido.

Esse cenário é útil porque deixa visível o que normalmente fica escondido. Segundo o artigo, ele permite estudar em detalhe a eficiência dos dados, a memorização, a generalização e a velocidade de aprendizado. Os autores o descrevem como um terreno fértil para estudar um aspecto pouco compreendido do aprendizado profundo: a generalização de redes sobreparametrizadas para além da memorização do conjunto de treino finito.

Fonte: <https://arxiv.org/abs/2201.02177>

## O salto depois do platô

![Mostra que o treino segue no platô e que, depois dele, o acerto fora do treino sobe.](figuras/05-o-salto-depois-do-plato.png)

_Mostra que o treino segue no platô e que, depois dele, o acerto fora do treino sobe._

Na curva de acerto fora do treino, o modelo fica no nível do chute por um tempo. Esse trecho horizontal é o platô. Durante esse período, a rede continua sendo treinada, mesmo sem mostrar melhora no acerto fora do treino.

Depois do platô, o acerto sobe até a generalização perfeita. Nada novo foi adicionado aos dados nesse intervalo. O que muda é que o treino continua rodando. Quem observa só o começo do platô pode concluir que a rede travou e interromper o treino cedo demais.

Fonte: <https://arxiv.org/abs/2201.02177>

## Quanto menor o dataset, mais otimização

O artigo também estuda a generalização em função do tamanho do dataset. Ele conclui que datasets menores exigem quantidades crescentes de otimização para que a generalização aconteça. Otimização, aqui, é o processo de ajuste dos parâmetros da rede durante o treino.

Isso tem uma consequência prática: usar menos dados não significa gastar menos treino. Quanto menor o conjunto, mais tempo a rede pode precisar para sair do chute e chegar ao acerto perfeito. Dado pequeno pode exigir um treino mais longo.

Fonte: <https://arxiv.org/abs/2201.02177>

## Os números

- 6 de janeiro de 2022: data de envio da primeira versão do artigo ao arXiv. Mostra quando o trabalho ficou público, mas não diz nada sobre a qualidade dos resultados.
- Cinco autores: número de pessoas que assinam o artigo. Indica a autoria, não o alcance dos experimentos.
- arXiv:2201.02177: identificador do artigo no arXiv. Serve para localizar o trabalho exato, sem ambiguidade.
- Do acerto aleatório à generalização perfeita: é a faixa de melhora descrita pelo artigo. Os extremos são o nível do chute e a generalização perfeita, em situações específicas. O artigo não diz que todo modelo chega ao extremo.
- Tamanho do dataset: a generalização exige mais otimização quanto menor for o conjunto. A relação é de quantidade de treino, não de um valor fixo.

Fonte: <https://arxiv.org/abs/2201.02177>

## O que muda para você

Se você treina modelos, a mudança principal está em como interpretar o platô. Ele pode ser um sinal de que o modelo travou, mas também pode ser uma etapa antes de a generalização aparecer. Antes de desligar o treino, vale olhar o que a rede faz fora dos exemplos que já viu.

Exemplo: imagine que você treina uma rede com um conjunto pequeno de exemplos gerados por uma regra. A perda do treino cai, o acerto fora do treino fica parado por muito tempo e você pensa em interromper. O artigo sugere que, nesse cenário, continuar o treino pode ser o que faz a generalização aparecer.

Fonte: <https://arxiv.org/abs/2201.02177>

## O que fazer hoje

1. não encerre o treino só porque o acerto fora do treino parou de subir em um platô. Onde: na decisão de parar o treino. Resultado esperado: o treino continua até você ver se o acerto fora do treino volta a subir.
2. acompanhe o acerto fora do treino ao lado da perda do treino. Onde: no painel ou registro de métricas do seu treino. Resultado esperado: você consegue ver se a generalização aparece, algo que a perda do treino sozinha não mostra.

Fonte: <https://arxiv.org/abs/2201.02177>

## O que conferir

- O fenômeno foi observado em datasets pequenos e algorítmicos. Não é um resultado garantido para qualquer rede, qualquer dado ou qualquer tarefa.
- O artigo fala em «algumas situações». Não diga que a generalização sempre chega depois do overfitting.
- O salto depende de mais otimização em datasets menores. Se o treino ficar longo demais, o custo de computação e de tempo aumenta.
- Confirme o resultado com dados que você não usou no treino. A generalização só se mede com exemplos novos.
- O artigo tem a data de envio de 6 de janeiro de 2022. Leia a versão completa para entender os detalhes dos experimentos antes de aplicar a ideia ao seu caso.

Fonte: <https://arxiv.org/abs/2201.02177>

## Glossário

- Overfitting: quando o modelo decora os exemplos do treino e perde capacidade de acertar exemplos novos.
- Generalização: capacidade de um modelo acertar dados que não viu durante o treino.
- Memorização: guardar as respostas dos exemplos do treino, sem captar o padrão por trás deles.
- Acerto aleatório: o nível de acerto esperado por chute, sem aprendizado real.
- Platô: trecho da curva em que a métrica fica quase parada por um período.
- Dataset: conjunto de exemplos usado para treinar ou avaliar um modelo.
- Dataset algorítmico: conjunto de exemplos gerado por uma regra definida antes do treino.
- Otimização: processo de ajuste dos parâmetros da rede para reduzir o erro durante o treino.
- Sobreparametrizada: rede com mais parâmetros do que o necessário para memorizar o conjunto de treino.
- Grokking: termo do artigo para a generalização que surge bem depois do overfitting.

## Para onde ir depois

- Leia o artigo completo no arXiv (arXiv:2201.02177), em https://arxiv.org/abs/2201.02177, para ver os experimentos e as conclusões com o recorte original.
- No seu próximo treino, registre o acerto fora do treino junto com a perda e observe se há um platô seguido de subida.
- Compare o comportamento em um dataset pequeno e em um maior, observando quanto treino cada um precisou para generalizar.

Fonte: <https://arxiv.org/abs/2201.02177>

## Além do vídeo

- Os nomes dos cinco autores do artigo: Alethea Power, Yuri Burda, Harri Edwards, Igor Babuschkin e Vedant Misra.
- As perguntas que o cenário permite estudar em detalhe: eficiência dos dados, memorização, generalização e velocidade de aprendizado.
- A descrição do artigo sobre o aprendizado profundo: a generalização de redes sobreparametrizadas para além da memorização do conjunto de treino finito.
- A informação de que o código do estudo está disponível, indicada no próprio artigo.
