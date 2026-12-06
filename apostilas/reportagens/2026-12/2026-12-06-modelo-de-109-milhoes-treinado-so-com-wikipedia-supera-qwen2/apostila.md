# Modelo de 109 milhões treinado só com Wikipédia supera Qwen2.5-72B

_2026-12-06 · reportagem_

O Platonic Reasoning é um método do artigo de Randall Balestriero e Yann LeCun que permite a um modelo de linguagem raciocinar sobre uma modalidade científica sem treinar nenhuma rede com pares de dados e texto. Você vai entender os quatro ingredientes, o que é a âncora e o teto de alinhamento, como a busca por visões escolhe os textos de treino e como um mapa linear liga dois espaços com 10 pares. Também vai ver os resultados em simulações físicas, os controles que mostram de onde vem o ganho e os limites do método. No fim, você sabe instalar o pacote oficial, rodar um exemplo em Python e decidir quando a ponte vale mais do que ajustar um modelo de visão e linguagem.

## O contexto

A ciência registra o mundo em muitas modalidades além da linguagem: atividade cerebral medida por EEG, campos de simulações físicas, sons de pulmão, espectros de massa e fotografias de satélite. Para cada uma existem encoders autossupervisionados, modelos que aprendem representações ricas desses dados sem rótulos humanos. O problema é fazer essa representação responder em linguagem.

O caminho habitual é treinar um modelo multimodal com muitos pares, isto é, exemplos em que o dado e o texto descrevem o mesmo objeto. Uma fotografia com sua legenda é um par. Em neurociência e física, esses pares são difíceis de obter, e muitas modalidades nunca terão texto pareado.

O artigo Platonic Reasoning propõe outro caminho. O encoder da modalidade fica congelado, um modelo de texto aprende com descrições que não têm par e poucos pares servem só para ajustar a ponte entre os dois espaços. Nessa abordagem, o treino não cria um modelo multimodal novo: ele reaproveita um encoder e um modelo de linguagem que já existem e aprende a ligação entre eles.

Fonte: <https://arxiv.org/abs/2611.41696>

## Os quatro ingredientes e a âncora

O método precisa de quatro ingredientes: um encoder congelado da modalidade, chamado âncora; texto sem par que descreve a modalidade; um modelo de linguagem generalista; e alguns pares. Congelado significa que o encoder não muda durante o processo, e ele nunca foi treinado com texto. A âncora é, portanto, a referência fixa do lado da modalidade, contra a qual o texto é alinhado.

Pela teoria do artigo, a âncora limita o quanto qualquer encoder de texto consegue se alinhar a ela. O argumento parte de um estado subjacente que os dois lados observam em comum, mas cada lado também carrega informação própria da sua modalidade, que o artigo chama de nuisance. Um texto consegue prever algumas direções da representação da âncora e não consegue prever todos os detalhes dela. O teto de alinhamento é dado pelas direções previsíveis mais fortes, e qualquer detalhe que o texto não prevê fica fora desse teto, por mais pares que se acrescentem.

Essa prova vale sob premissas declaradas no artigo, entre elas pares de visões simétricos, uma lacuna espectral, treinamento populacional exato da JEPA e encoders branqueados. O artigo mostra que toda âncora admite uma JEPA textual que alcança esse teto, treinada só com texto e com visões platônicas. Não mostra que a busca prática sempre chega até ele, como se verá adiante.

Fonte: <https://arxiv.org/abs/2611.41696>

## JEPA e visões platônicas

Uma JEPA (arquitetura preditiva de embeddings conjuntos) aprende representações fazendo entradas relacionadas ficarem próximas no espaço de embeddings. Ela não reconstrói o dado original, e o treino precisa evitar que todas as representações colapsem no mesmo ponto. Para treinar, é preciso definir o que conta como relacionado. Esses pares de entradas relacionadas são chamados de visões.

O artigo chama de visões platônicas aquelas que, segundo a teoria, levam a JEPA a aprender as direções previsíveis mais fortes da âncora. Há duas formas de gerar uma visão a partir de um texto. A corrupção edita a observação original, por exemplo trocando palavras, e pode manter exatamente o detalhe que não interessa. A outra forma imagina um novo estado a partir do antigo e descreve esse novo estado, de modo que a descrição não precisa reter o detalhe antigo.

Exemplo: para uma descrição de simulação física, uma reescrita imaginada pode manter o sistema citado e inventar detalhes que o texto não diz. Se a reescrita muda um parâmetro que a âncora codifica, como o número de Rayleigh, o alinhamento sofre. Por isso o artigo prefere reescritas imaginadas a paráfrases, porque uma paráfrase pode preservar as palavras em vez da propriedade que a âncora representa.

A JEPA treinada só com texto é chamada de Platonic JEPA. A versão do artigo tem 109 milhões de parâmetros (BERT-B) e foi treinada apenas com a Wikipédia.

Fonte: <https://arxiv.org/abs/2611.41696>

## Como a busca escolhe a visão (PVS)

![A PVS reescreve o corpus para cada candidata, treina o BERT-S e pontua por rotação.](figuras/04-como-a-busca-escolhe-a-visao-pvs.png)

_A PVS reescreve o corpus para cada candidata, treina o BERT-S e pontua por rotação._

A teoria aponta visões úteis, mas não oferece um amostrador prático. A Platonic View Search (PVS) faz as candidatas competirem. Para cada candidata, um modelo de linguagem reescreve um corpus de texto sem par, e um modelo pequeno, o BERT-S, treina sobre essas reescritas com o LeJEPA, a receita prática de JEPA usada pelo artigo.

As cinco instruções testadas pedem uma descrição imaginada, uma paráfrase, uma versão literal, um relatório ou uma legenda. Para pontuar cada candidata, a PVS ajusta uma rotação, um mapa que alinha um espaço ao outro sem mudar o tamanho das direções, usando metade dos pares de validação. Depois mede a recuperação de textos corretos na outra metade e escolhe a reescrita que recupera os textos distintos certos. A receita vencedora é então escalada para o corpus sem par.

O escore é um proxy prático e não prova que o LeJEPA escolhido alcança o teto teórico. Para evitar que a busca premie uma reescrita que apenas copia a legenda humana, o escore usa recuperação contra textos distintos, e as reescritas quase nunca duplicaram as legendas humanas.

Fonte: <https://arxiv.org/abs/2611.41696>

## A ponte: mapa e dois leitores

Depois de treinada, a JEPA textual ainda precisa de uma ponte até o espaço da âncora. A ponte pode ser uma rotação, que trata todas as direções de forma parecida, ou um mapa por mínimos quadrados, que prevê as características do texto a partir das da âncora e pode encolher direções que os pares prevêem mal. A regressão ridge acrescenta uma penalidade contra pesos grandes, o que ajuda quando há menos pares do que dimensões da representação. Em todos os casos, os pares ajustam apenas esse mapa, e nenhuma rede é treinada com eles.

O mapa alimenta dois leitores. No caminho do decodificador, um modelo treinado só com texto aprende a ler embeddings da JEPA, com ruído gaussiano, seguido de pergunta e resposta. Na inferência, a representação mapeada da âncora ocupa o lugar do embedding de texto. No caminho em contexto, o mapa recupera as cinco descrições mais próximas de um corpus sem par, as trata como hipóteses e as entrega a um modelo de linguagem junto com a pergunta. Esse modelo mantém seus pesos fixos.

Fonte: <https://arxiv.org/abs/2611.41696>

## Alinhamento sem pares: os números

A primeira medida do artigo pergunta se um texto treinado sem pares de imagem e texto consegue se alinhar a características de imagem. No WIT-1024, mediu-se o alinhamento de vizinhos mútuos entre os 10 vizinhos mais próximos, com o encoder de imagem DINOv2-g, sem nenhum mapa ajustado.

Para ler esses números é preciso saber o que a medida mede. O alinhamento de vizinhos verifica se dois espaços concordam sobre quais são os itens mais próximos de cada item. Ele não mede a capacidade geral de linguagem nem o raciocínio científico.

Entre 30 modelos de linguagem, de 0,5 bilhão a 284 bilhões de parâmetros, os modelos abertos mais recentes, como o Gemma-4-31B, ficam abaixo dos valores citados.

Fonte: <https://arxiv.org/abs/2611.41696>

## Resultado nas simulações físicas

![Leitor em contexto marca 66,2 e o VLM ajustado, 51,3, nas perguntas sobre simulações.](figuras/07-resultado-nas-simulacoes-fisicas.png)

_Leitor em contexto marca 66,2 e o VLM ajustado, 51,3, nas perguntas sobre simulações._

O resultado principal é uma avaliação de perguntas abertas e cegas sobre simulações físicas. Com um mapa ajustado em 10 pares, o leitor em contexto marca em média 66,2, em três sorteios diferentes dos pares. O melhor modelo de visão e linguagem, ajustado com os mesmos 10 pares, marca 51,3.

Duas IAs juízes, gpt-oss-120b e Qwen3.8-27B, dão a cada resposta uma nota de 0 a 10, e a pontuação relatada é a média delas multiplicada por dez. Por isso a escala vai até 100. Esse número mede a qualidade das respostas segundo esses juízes, e não uma medida absoluta de compreensão física.

O ganho vale nesse recorte: 10 pares, perguntas abertas sobre simulações e comparação com VLMs ajustados nos mesmos 10 pares.

Fonte: <https://arxiv.org/abs/2611.41696>

## Como funciona na prática

![O número de Rayleigh cai de 10⁸ para 10⁷ e os rolos ficam maiores e mais estáveis.](figuras/08-como-funciona-na-pratica.png)

_O número de Rayleigh cai de 10⁸ para 10⁷ e os rolos ficam maiores e mais estáveis._

Uma simulação de convecção de Rayleigh-Bénard é o caso ilustrado no artigo. A pergunta é o que acontece quando o número de Rayleigh cai dez vezes. A resposta de referência diz que ele cai de 10⁸ para 10⁷, com rolos de convecção maiores e mais estáveis.

O VLM ajustado dá a mudança numérica errada e recebe nota 3 de 10. Os dois caminhos do método respondem a mudança corretamente e recebem 10 de 10. Esse é um caso isolado, e serve para mostrar o mecanismo, não o resultado agregado.

No caminho em contexto, o modelo de linguagem recebe as cinco descrições escolhidas pelo mapa e responde a partir delas. No caminho do decodificador, o vetor da âncora mapeado é lido diretamente pelo modelo treinado só com texto. Nos dois casos, a informação da simulação chega pelo mapa, e o leitor não precisou ver imagens pareadas.

Fonte: <https://arxiv.org/abs/2611.41696>

## Os controles

Para saber de onde vem o ganho, o artigo troca as descrições mapeadas por cinco descrições aleatórias do corpus. A nota cai para 36,4, abaixo do leitor mapeado e abaixo do decodificador sem entrada, que marca 51,9. Ou seja, boa parte da nota depende de receber descrições corretas.

Outro controle recebe o sistema correto do teste e tem nota ainda mais alta. Isso indica que boa parte do ganho vem de reconhecer o sistema certo, e o mapa acerta esse reconhecimento na maioria das simulações de teste. O artigo também registra um sinal além da identificação do sistema, nas perguntas sobre a evolução de uma única execução, tratadas em outra seção.

O corpus é muito padronizado: 21.000 descrições se reduzem a 1.266 textos distintos, que descrevem 147 configurações. Trocando o encoder de texto da JEPA pelo gte-base, a mesma ponte chega a 69,0. O resultado mostra que uma ponte com poucos pares leva a descrições úteis, e não uma vantagem exclusiva das representações platônicas nesse caso.

Fonte: <https://arxiv.org/abs/2611.41696>

## Outros domínios

Os ganhos mudam de domínio para domínio.

Nas perguntas sobre a evolução de uma única execução de simulação, o leitor em contexto marca cerca de 44, contra cerca de 33 dos modelos ajustados. Os controles sem entrada e com descrições aleatórias ficam em 34,5 e 34,4. Na comparação com o controle de mesmo sistema, o leitor marca 26,3 contra 21,8 nessas perguntas.

Em espectros de massa, onde a âncora se alinha fracamente com o texto, as descrições mapeadas marcam cerca de 47, abaixo da pergunta sozinha, que marca 57. Em fotografias, o Qwen3.8-27B marca cerca de 82 no VQAv2, enquanto o decodificador marca cerca de 48, mesmo com todos os pares disponíveis.

Fonte: <https://arxiv.org/abs/2611.41696>

## Linha do tempo

- 30 de novembro de 2026: o artigo Platonic Reasoning: Open-World Multimodal Reasoning Without Training on Paired Data, de Randall Balestriero e Yann LeCun, entra no arXiv como versão 1 (arXiv:2611.41696).

Fonte: <https://arxiv.org/abs/2611.41696>

## Quem ganha e quem perde

Ganham as áreas que têm um bom encoder de sua modalidade e quase nenhum texto pareado, como neurociência, física e outros dados científicos. Para elas, a ponte oferece uma forma de fazer perguntas em linguagem com um número pequeno de exemplos rotulados. Quem já possui a representação de um encoder também ganha, porque não precisa montar um conjunto grande de pares para começar.

Perdem terreno os métodos que dependem de um volume grande de pares para treinar um modelo multimodal novo. Segundo o artigo, eles alcançam o método quando existem dezenas de milhares de pares. Os VLMs que já leem bem a modalidade seguem à frente em fotografias, imagens de satélite e radiografias de tórax com 10 pares, e o Qwen3-Omni-30B segue à frente em muitas tarefas de som.

Fonte: <https://arxiv.org/abs/2611.41696>

## Quando escolher cada caminho

Segundo o guia do artigo, a escolha depende do tipo de resposta e de quantos pares existem. Se um VLM já lê bem a modalidade, como fotografias, imagens de satélite, radiografias de tórax ou sons, o caminho é ajustar esse modelo.

Quando as respostas vêm de um conjunto fechado de rótulos, a busca por visões não é necessária. Basta um encoder de texto qualquer, o encoder congelado e um mapa ajustado com cerca de 10 pares. Com mais de alguns pares por rótulo, um classificador sobre o encoder congelado é melhor, segundo o artigo.

Quando as respostas são texto livre e há poucos pares, faça a busca por visões e use um decodificador treinado só com texto para respostas curtas, ou o leitor em contexto para perguntas abertas.

Fonte: <https://arxiv.org/abs/2611.41696>

## O que ainda não se sabe

- Um benchmark, um ganho modesto: a leitura de simulações físicas é uma avaliação só, e o próprio artigo fala em ganho modesto nela. Modelos já treinados para ler uma modalidade continuam na frente em vários domínios.
- A ponte não cria informação que a âncora ou o corpus de texto não tenham. Detalhes que variam dentro de um mesmo sistema, como parâmetros e condições iniciais, continuam difíceis de recuperar, e mais pares não resolvem isso por completo.
- Com 25 pares, uma visão ruim vence cerca de uma vez em dez, em média, e pode vencer até uma vez em cinco. Instruções genéricas costumam empatar dentro do ruído. A PVS precisa de uma âncora congelada e de algumas centenas de itens pareados de validação para escolher visões com segurança.
- As visões escolhidas herdam os pontos cegos da âncora e o conhecimento prévio do modelo de linguagem. Uma visão imaginada pode preencher um detalhe omitido com um estereótipo, porque o gerador nunca vê a medição ou a imagem de origem.
- As notas das perguntas abertas dependem de perguntas geradas por modelo, respostas de referência e juízes de IA. Referências podem deixar parâmetros de fora, e o decodificador pode responder a partir do conhecimento textual mesmo sem a entrada. Em perguntas sobre um sistema reconhecido, descrições aleatórias daquele sistema podem funcionar quase tão bem quanto as mapeadas.
- O modelo publicado para física, galilai-group/platonic-reasoner-physics, ajusta o mapa com 100 pares, enquanto a medição do artigo usa 10. Antes de comparar números, verifique quantos pares foram usados em cada caso.

## O que você pode fazer

1. Abra a demonstração oficial em https://huggingface.co/spaces/galilai-group/platonic-reasoning. Ela roda o leitor de física, o captioner de fotos e a busca de fotos sem instalar nada. Resultado esperado: você vê as respostas do leitor de física sobre simulações na própria página.
2. Instale o pacote a partir do repositório oficial com o comando abaixo. A instalação base calcula hipóteses e prompts a partir de features. Os extras [physics], [captioners], [decoders], [anchors] e [paper] embutem entradas brutas, executam os decodificadores e reproduzem o artigo. Resultado esperado: o pacote platonic-reasoning fica disponível para importar em Python.
3. Leia docs/USAGE.md no repositório para ver todos os modelos, incluindo a busca de fotos, que tem carregador próprio. Resultado esperado: você sabe qual identificador de modelo usar em cada tarefa.
4. Antes de usar os modelos publicados, leia a licença de cada um nos cards em release/cards/. O código é MIT, mas modelos e conjuntos de dados têm licenças próprias. Resultado esperado: você sabe se o uso pretendido é permitido.

```
pip install "platonic-reasoning @ git+https://github.com/galilai-group/platonic-reasoning"
```

Fonte: <https://github.com/galilai-group/platonic-reasoning>

## Exemplo de uso em Python

O trecho abaixo, copiado do README oficial, carrega o leitor de física, calcula cinco descrições não pareadas de uma janela de simulação e faz uma pergunta. O endpoint de linguagem pode ser qualquer um compatível com a API da OpenAI, e o comentário do exemplo cita o gpt-oss-120b. Em seguida, o mesmo padrão carrega o captioner de fotos e a JEPA treinada na Wikipédia.

```
import platonic_reasoning as pr
r = pr.from_pretrained("galilai-group/platonic-reasoner-physics")       # reasoner, captioner, decoder or JEPA, by repo id
h = r.hypotheses(r.embed(["window.npy"])[0])                            # 5 unpaired descriptions of a simulation window
print(r.ask("Which physical system is this?", hypotheses=h))            # any OpenAI-compatible endpoint (gpt-oss-120b)
pr.from_pretrained("galilai-group/platonic-captioner-photo").caption(["photo.jpg"])
pr.from_pretrained("galilai-group/platonic-jepa-wiki-bert-l").embed(["A dog runs along the beach."])
```

Fonte: <https://github.com/galilai-group/platonic-reasoning>

## Glossário

- Âncora (anchor): encoder congelado de uma modalidade, usado como referência do lado não textual.
- Encoder: rede que transforma um dado, como imagem, sinal ou texto, em um vetor de números que representa seu conteúdo.
- Encoder autossupervisionado: encoder treinado sem rótulos humanos, que aprende a partir dos próprios dados.
- Par: exemplo em que o dado e o texto descrevem o mesmo objeto, como uma fotografia e sua legenda.
- JEPA: arquitetura que aprende representações fazendo entradas relacionadas concordarem no espaço de embeddings, sem reconstruir o dado original.
- Visão: uma das entradas relacionadas que a JEPA usa como par de treino.
- Visão platônica: visão que, segundo a teoria do artigo, leva a JEPA a aprender as direções previsíveis mais fortes da âncora.
- Nuisance: detalhe próprio de uma modalidade que o outro lado não consegue prever.
- Teto de alinhamento: limite superior do alinhamento de um texto com a âncora, dado pelas direções previsíveis.
- Rotação: mapa que gira um espaço sem alterar o tamanho das direções.
- Regressão ridge: mapa linear com penalidade contra pesos grandes, útil quando há poucos pares.
- Recuperação (retrieval): busca dos textos mais próximos de um vetor.
- Alinhamento de vizinhos: medida de quanto dois espaços concordam sobre quais são os itens mais próximos de cada item.
- Leitor em contexto: modelo de linguagem com pesos fixos que recebe as descrições recuperadas junto com a pergunta.
- VLM: modelo de visão e linguagem, que recebe imagens e texto.
- LoRA: forma leve de ajuste fino, que altera uma pequena parte dos pesos de um modelo.
- Controle: teste de referência que mostra quanto da nota vem do método e quanto vem de outros fatores.

## Para onde ir depois

- Artigo completo: https://arxiv.org/abs/2611.41696
- Repositório oficial, com código, instruções de reprodução e cards: https://github.com/galilai-group/platonic-reasoning
- Coleção oficial de modelos e conjuntos de dados: https://huggingface.co/collections/galilai-group/platonic-reasoning
- Demonstração oficial: https://huggingface.co/spaces/galilai-group/platonic-reasoning
- Para praticar, repita o controle do artigo: troque as descrições mapeadas por descrições aleatórias do corpus e compare as notas do leitor em contexto.

## Além do vídeo

- O repositório oficial traz instruções de reprodução, a tabela runs.csv com a receita de cada treino do artigo e os scripts SLURM com os argumentos das execuções do artigo.
- O repositório não publica resultados: o que ele traz é o código e as instruções para reconstruir os dados, rerodar os experimentos e gerar as figuras e tabelas.
- Os modelos publicados incluem o leitor de física, o decodificador de perguntas sobre fotos, o captioner de fotos, a busca de fotos, a JEPA treinada na Wikipédia e um conjunto de 10 milhões de frases da Wikipédia, cada uma com duas visões imaginadas.
- O artigo cobre 14 modalidades, entre elas EEG, movimento de pulso, sons de pulmão, sons de animais, imagens, moléculas e simulações físicas.
- Na busca de fotos, os encoders DINOv2 e DINOv3 formam o encoder congelado usado pelo decodificador de perguntas e pelo captioner.
- Na busca de texto para foto, os encoders de texto nunca leram uma legenda escrita a partir de uma imagem.
- O artigo cita o trabalho anterior Proving and Improving the Platonic Representation Hypothesis with JEPAs, que defende que JEPAs treinadas separadamente podem alinhar quando os pares positivos são visões compartilhadas do mesmo estado do mundo.
- A licença do código é MIT. Modelos e conjuntos de dados seguem licenças próprias, descritas em seus cards e nos READMEs de cada domínio.
