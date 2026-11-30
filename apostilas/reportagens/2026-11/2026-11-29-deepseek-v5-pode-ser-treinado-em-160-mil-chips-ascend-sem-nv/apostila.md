# DeepSeek V5 pode ser treinado em 160 mil chips Ascend, sem Nvidia

_2026-11-29 · reportagem_

Esta apostila explica a notícia de que a DeepSeek poderia treinar o próximo modelo, o V5, com chips Ascend da Huawei em vez de GPUs Nvidia. Você vai entender a diferença entre treinar e rodar um modelo, por que um treino fora da Nvidia chama atenção e o que significam os números citados, como o tamanho do cluster, a meta de 2027 e as especificações da linha Ascend 950. A notícia se apoia em relatos de fontes da cadeia de suprimentos e de veículos financeiros chineses, e a apostila separa o que é relato do que é dado publicado pela Huawei. No fim, você sabe quais sinais acompanhar para ver se essa rota de hardware se confirma.

## O fato

![Linha do tempo: relatos de novembro de 2026 e a meta de lançamento do V5 em 2027.](figuras/01-o-fato.png)

_Linha do tempo: relatos de novembro de 2026 e a meta de lançamento do V5 em 2027._

Segundo relatos de novembro de 2026, a DeepSeek planeja treinar o V5 em um cluster de chips Ascend da Huawei, instalado na Mongólia Interior, no norte da China.

A informação vem de fontes da cadeia de suprimentos e de veículos financeiros chineses. Segundo esses relatos, o V5 seria pré-treinado do zero com chips Ascend 950, no lugar das GPUs Nvidia, com meta de lançamento em 2027. Trate tudo isso como relato até que a empresa ou a fabricante publiquem a confirmação.

Fonte: <https://dataconomy.com/2026/11/04/deepseek-plans-to-train-v5-using-160000-huawei-chips/>

## Por que isso importa

Um modelo de IA passa por duas fases. No treino, ele aprende com grandes volumes de dados e ajusta seus pesos, que são os números internos que guardam o que foi aprendido. Na inferência, o modelo já treinado recebe perguntas e gera respostas. O treino de modelos de fronteira, os mais avançados, costuma exigir muito mais processamento do que a inferência.

Segundo os relatos, até agora os chips Ascend eram usados sobretudo na inferência, e o pré-treino de modelos de fronteira ficava com as GPUs Nvidia. GPU é um tipo de processador feito para muitos cálculos em paralelo, como os do treino de IA. Com isso, o assunto deixa de ser apenas um modelo novo e passa a tocar no hardware usado para treinar IA de ponta.

## Um cluster com mais de 160 mil chips

Cluster é um conjunto de máquinas e chips ligados entre si para trabalhar na mesma tarefa. Num treino grande, os chips do cluster calculam juntos, e a quantidade deles influencia o ritmo das execuções.

Esse número descreve o cluster inteiro, previsto para o pré-treino do V5. Ele não indica quanto tempo o treino levaria.

Imagine duas equipes com o mesmo modelo para treinar: uma com um pequeno grupo de chips e outra com um cluster enorme. A segunda consegue dividir o trabalho em muito mais partes ao mesmo tempo, mas também precisa de software que coordene todos esses chips.

## Engenheiros da Huawei dentro da DeepSeek

Os relatos dizem que engenheiros da Huawei ficariam integrados à equipe da DeepSeek. A informação também vem de fontes da cadeia de suprimentos, então entra como relato.

Adaptar um pré-treino a um hardware diferente costuma exigir ajustes de software e de ferramentas. Quando quem fabrica o chip trabalha ao lado da equipe, muda o tipo de suporte disponível, porque a equipe pode contar com quem conhece o hardware por dentro.

## Pré-treino do zero no Ascend 950

Pré-treinar do zero significa começar o modelo sem nenhum peso prévio, de modo que todo o aprendizado acontece no cluster. Segundo os relatos, o V5 seria o primeiro grande modelo de fronteira chinês pré-treinado assim em chips Ascend 950.

Para quem escreve código de treino, o ponto central é o software. Um pré-treino desse porte depende de bibliotecas e ferramentas que rodem bem no hardware escolhido, e é isso que define se a troca de chip é viável na prática.

## Os números

- Mostra quanto hardware seria reunido, e não quanto tempo o treino levaria.
- 2027: ano da meta de lançamento citada por veículos financeiros chineses. É a data pretendida, e até o público chegar ao modelo ainda há treino, avaliação e ajustes.
- PFLOPS mede operações por segundo na escala de quatrilhões, e FP8 é um formato de número que usa 8 bits. O valor sozinho não diz a velocidade de um treino real.
- 2 TB/s de interconexão: velocidade de troca de dados entre chips, citada para a mesma linha na keynote. Em treinos com muitos chips, a velocidade de comunicação entre eles influencia o desempenho do conjunto.
- Gigabytes medem capacidade de armazenamento, e em chips de IA esse tipo de número costuma importar para o tamanho dos modelos que cabem no hardware.

Fonte: <https://www.huawei.com/en/news/2025/9/hc-xu-keynote-speech>

## O que muda para você

![Antes, um caminho só com GPU Nvidia; depois, uma segunda rota com mais alternativas.](figuras/07-o-que-muda-para-voce.png)

_Antes, um caminho só com GPU Nvidia; depois, uma segunda rota com mais alternativas._

Se você depende de GPU Nvidia para treinar ou ajustar modelos, esse caso mostra que existe outra rota de hardware para treinar modelos de ponta. Na prática, isso amplia o que entra na avaliação de fornecedores, mesmo que você não troque de fornecedor agora.

Exemplo: imagine uma empresa que avalia onde treinar um modelo próprio. Ela compara o preço de cada hardware, a disponibilidade nos fornecedores e o software disponível para aquele chip. Se surgir um segundo caminho com bom suporte, a empresa ganha alternativas na negociação e depende menos de um único fornecedor.

## O que fazer hoje

1. Acompanhe a data de lançamento e o tamanho do cluster citados nos relatos. Resultado esperado: você separa o que já foi confirmado do que ainda é meta.
2. Ao escolher onde treinar ou ajustar um modelo, compare preço e disponibilidade do hardware. Resultado esperado: a decisão se apoia em custo e acesso, e não só no hábito de usar o mesmo fornecedor.

## O que conferir

Esta notícia se apoia em relatos e em uma publicação que resume informações de terceiros. Antes de tomar decisão com base nela, separe o que é dado publicado do que é relato.

- Elas descrevem o hardware, não um resultado de treino da DeepSeek.
- Hipótese: que o V5 venha a ser treinado nesse cluster. Ela depende de confirmação de quem tem a informação.

## Glossário

- Pré-treino: fase inicial de treino, em que o modelo aprende com grandes volumes de dados partindo de pesos sem aprendizado prévio.
- Inferência: uso de um modelo já treinado para gerar respostas.
- Cluster: conjunto de chips ou máquinas ligados entre si para trabalhar na mesma tarefa.
- GPU: processador que faz muitos cálculos ao mesmo tempo, muito usado no treino de IA.
- PFLOPS: unidade que mede operações de ponto flutuante por segundo, na escala de quatrilhões.
- FP8: formato numérico de 8 bits usado em cálculos de IA.
- Interconexão: ligação de alta velocidade que permite a troca de dados entre chips.

## Para onde ir depois

- Leia a reportagem do Dataconomy sobre o plano de treino do V5, que é a origem desta notícia.
- Acompanhe a meta de lançamento de 2027 e os anúncios oficiais da DeepSeek e da Huawei.

## Além do vídeo

- Afirmação de que o V5 superaria o Opus 5.5, presente só na publicação original e sem dado que a sustente.
