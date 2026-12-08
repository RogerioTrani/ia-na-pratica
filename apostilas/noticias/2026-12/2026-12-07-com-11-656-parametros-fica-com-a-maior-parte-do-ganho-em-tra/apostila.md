# Com 11.656 parâmetros, fica com a maior parte do ganho em trânsito

_2026-12-07 · noticia_

Esta apostila explica o HilbNets, framework de aprendizado geométrico profundo da Sakana AI, e o teste em previsão de trânsito de Los Angeles. Você vai entender o que é uma HilbNet, por que ela alinha sinais antes de compará-los e como ler a tabela de erro em 60 minutos. Também vai ver onde o modelo ainda perde para um transformer maior, e quais cuidados tomar antes de trocar um modelo grande por uma versão menor. No fim, você terá um roteiro prático para medir esse ganho nos seus próprios dados.

## O fato

A Sakana AI lançou o HilbNets, um framework de aprendizado geométrico profundo. Segundo a empresa, o trabalho é um artigo da NeurIPS 2026 na categoria Spotlight e foi feito em parceria com pesquisadores da University of Pennsylvania, Northeastern, Harvard e Brown. O código é aberto, sob licença MIT.

O ponto central do trabalho é que cada ponto do espaço pode carregar uma função inteira, e não apenas um número. Com isso, redes de grafos, redes de sensores e outras arquiteturas passam a caber em uma mesma estrutura. Nos testes em previsão de trânsito, a versão com alinhamento aprendido reduziu o erro em relação ao modelo sem alinhamento. O modelo ainda ficou atrás de um transformer bem maior.

Fonte: <https://pub.sakana.ai/hilbnets/>

## Por que isso importa

Uma rede convolucional clássica, a CNN, assume que a grade de pixels funciona do mesmo jeito em todo lugar. Isso vale para imagens, porque um pixel vizinho do outro está sempre na mesma posição relativa. Em dados que vivem em grafos, malhas ou superfícies curvas, essa suposição não vale mais. Dois vizinhos podem estar em direções diferentes, e a conta de convolução precisa levar isso em conta.

A área de aprendizado geométrico profundo tenta estender a ideia da CNN para esses formatos. O problema é que cada tipo de domínio exigia uma teoria própria de convolução. O HilbNets tenta unificar essas teorias, usando uma mesma linguagem para todos os casos. Para quem trabalha com sensores espalhados numa cidade, isso importa porque a rede pode tratar cada sensor como um ponto que guarda a própria série temporal, e não apenas um valor isolado.

Fonte: <https://pub.sakana.ai/hilbnets/>

## O que é uma HilbNet

Uma HilbNet tem três partes. A primeira é o domínio, que é o espaço onde os dados estão, como uma malha de sensores ou um grafo. A segunda é a fibra, que é o dado guardado em cada ponto desse domínio. A terceira é a regra de transporte, que diz como informação de um ponto é levada até o vizinho.

A fibra pode ter dimensão infinita. Isso significa que o dado em um ponto pode ser uma série temporal inteira ou uma distribuição de probabilidade, e não só um vetor de poucos números. Os fibrados de Hilbert (Hilbert bundles) são a estrutura matemática que descreve essa fibra. A operação de convolução usa o laplaciano de conexão desse fibrado, que generaliza o operador de Laplace-Beltrami usado em variedades.

Fonte: <https://pub.sakana.ai/hilbnets/>

## Alinhar antes de comparar

Funções em pontos vizinhos muitas vezes não podem ser comparadas diretamente, porque cada ponto usa seu próprio referencial. Por isso, uma HilbNet primeiro leva um sinal para o referencial do vizinho e só depois compara os dois. Em geometria diferencial, esse movimento se chama transporte paralelo.

Exemplo: a equipe da Sakana AI usa um vetor de vento que é levado de Padang até Esmeraldas por dois caminhos diferentes. Os dois caminhos chegam a resultados diferentes. Logo, a regra de transporte importa, e não é um detalhe. A HilbNet aprende essa regra a partir dos dados, em vez de a receber pronta.

Fonte: <https://pub.sakana.ai/hilbnets/>

## Como a rede é construída

A construção de uma HilbNet tem três etapas. Primeiro, define-se um filtro contínuo sobre o laplaciano de conexão, valendo para todo o domínio. Depois, amostram-se n pontos para montar um laplaciano de feixe de Hilbert aproximado. Por fim, cada sinal é truncado em d coordenadas, o que dá uma rede (n, d)-HilbNet que pode ser implementada num computador.

Essa etapa de truncamento é a ponte entre a teoria e o código. Sem ela, a fibra de dimensão infinita não caberia na memória. Com ela, o modelo ganha uma forma finita, e os teoremas de convergência dizem o que acontece quando n e d mudam.

Fonte: <https://arxiv.org/abs/2605.06395>

## Quais arquiteturas já cabem no framework

Os pesquisadores mostram que várias famílias de redes são casos particulares de uma HilbNet. As GCNs, redes convolucionais em grafos, são discretizações de redes sobre variedades, pelo resultado de Belkin e Niyogi. As CNNs aparecem como GNNs numa grade uniforme, ou seja, a CNN é um caso simples de rede em grafo.

As redes de feixes (sheaf) são recuperadas quando o fibrado base é o fibrado tangente. As redes equivariantes de calibre (gauge-equivariant) são reformuladas como redes de feixes celulares, de modo que os teoremas se aplicam a elas. As GNNs espaço-temporais correspondem ao caso de fibrado trivial com conexão trivial. Na prática, isso significa que um resultado sobre o framework vale também para essas arquiteturas.

Fonte: <https://pub.sakana.ai/hilbnets/>

## O que os teoremas de convergência provam

Belkin e Niyogi (2008) mostraram que um grafo de nuvem de pontos converge para o operador de Laplace-Beltrami. O Teorema 1 do HilbNets estende esse resultado para dados que são funções. Nele, o laplaciano de feixe de Hilbert amostrado converge para o laplaciano de conexão quando n cresce.

O Teorema 2 adiciona o truncamento. Se d cresce devagar em relação a n, o laplaciano duplamente discretizado também converge. Há ainda dois corolários: a rede discretizada converge em média quadrática para a versão contínua, e duas amostragens independentes de uma mesma variedade produzem saídas compatíveis quando n cresce. Na prática, isso permite treinar com uma amostragem e usar outra na implantação.

Fonte: <https://arxiv.org/abs/2605.06395>

## O teste de previsão de trânsito

O teste controlado usa dois conjuntos de dados. O METR-LA tem 207 sensores de Los Angeles, e o PEMS-BAY tem 325 sensores da Bay Area. Cada sensor carrega uma série temporal de velocidades. Os modelos recebem 12 passos de entrada e a divisão dos dados é cronológica, em 70% para treino, 10% para validação e 20% para teste.

A métrica é o MAE, o erro médio absoluto, em milhas por hora (mph). Quanto menor o MAE, melhor a previsão. Os valores da tabela são médias sobre 5 sementes de treino e aparecem para os horizontes de 15, 30 e 60 minutos. Por isso, um número sozinho diz pouco: ele precisa ser lido junto com o horizonte e com o modelo de comparação.

Fonte: <https://arxiv.org/abs/2605.06395>

## Os números

Os números abaixo são de previsão em 60 minutos, salvo quando indicado. Leia cada um com o recorte que o acompanha.

- Identidade fixa, 5.756 parâmetros, METR-LA: MAE de 4,608 mph. É o modelo sem alinhamento, usado como referência de comparação.
- Circulante, 11.656 parâmetros, METR-LA: MAE de 4,059 mph.
- Transporte livre O(T), 119.036 parâmetros no METR-LA: MAE de 3,938 mph. A redução é de 14,5% em relação ao modelo de identidade fixa. Esse é o melhor resultado da HilbNet no METR-LA.
- PEMS-BAY, 60 minutos: identidade fixa 2,446 mph, circulante 2,211 mph e transporte livre 2,181 mph. A redução do modelo livre, em relação à identidade, é de 10,8%. No PEMS-BAY, o circulante usa 15.366 parâmetros e o livre usa 190.268.
- Linha de base MLP com fibra, 5.212 parâmetros, METR-LA: MAE de 4,690 mph em 60 minutos. Fica atrás da identidade fixa nesse horizonte.
- Linha de base espaço-temporal em grafo, 8.908 parâmetros, METR-LA: MAE de 5,277 mph em 60 minutos. É a pior das linhas de base da tabela nesse horizonte.
- STAEformer, transformer maior, METR-LA: MAE de 3,34 mph em 60 minutos. É o melhor resultado da tabela nesse horizonte. Segundo o artigo, tem cerca de 1,3 milhão de parâmetros, e o README do repositório indica cerca de 4,7 milhões.

Fonte: <https://arxiv.org/abs/2605.06395>

## Comparação com modelos relacionados

A comparação abaixo mostra como cada modelo trata o dado por ponto e o alinhamento entre vizinhos. Onde a informação não é divulgada, a célula diz isso. Use a tabela para entender a diferença de abordagem, não como ranking geral.

- HilbNets: dado por ponto pode ser uma função de dimensão possivelmente infinita. O alinhamento é um transporte paralelo aprendido. O teorema de convergência por amostragem é o Teorema 1 e o Teorema 2. No METR-LA, a 60 minutos, o MAE é 3,938 mph. Tem de 5.756 a 119.036 parâmetros no METR-LA.
- Neural Sheaf Diffusion (primeiro arXiv em 2022): dado por ponto é um vetor no talo de um feixe. O alinhamento usa mapas de restrição de feixe aprendidos. O MAE no METR-LA e o número de parâmetros não são divulgados.
- Gauge Equivariant Mesh CNN (primeiro arXiv em 2020): dado por ponto são características em um calibre local. O alinhamento é transporte paralelo ao longo das arestas da malha. O MAE no METR-LA e o número de parâmetros não são divulgados.
- STAEformer (primeiro arXiv em 2023): dado por ponto é uma série temporal de sensor. O alinhamento é feito por autoatenção. Não divulga a prova de convergência por amostragem. No METR-LA, a 60 minutos, o MAE é 3,34 mph.

Fonte: <https://arxiv.org/abs/2605.06395>

## O que muda para você

Exemplo: imagine que você precisa prever a velocidade de uma rede de sensores de trânsito para a próxima hora. Você tem duas opções: um modelo de identidade, com 5.756 parâmetros e MAE de 4,608 mph, ou uma versão circulante, com 11.656 parâmetros e MAE de 4,059 mph.

Agora compare com o transporte livre, que chega a 3,938 mph, mas com 119.036 parâmetros no METR-LA. Na prática, a versão circulante entrega a maior parte do ganho com memória e cálculo bem menores. Por isso, para quem roda previsões no dia a dia, a versão circulante é a escolha mais econômica. A decisão final depende do seu custo de computação e da precisão que você precisa.

Fonte: <https://pub.sakana.ai/hilbnets/>

## O que fazer hoje

1. Leia o blog oficial da Sakana AI em https://pub.sakana.ai/hilbnets/. Resultado esperado: você consegue nomear as três partes de uma HilbNet, que são domínio, fibra e regra de transporte.
2. Abra o artigo arXiv:2605.06395 e localize a tabela de MAE do METR-LA. Resultado esperado: você encontra 4,608, 4,059 e 3,938 mph na linha de 60 minutos e entende a diferença entre cada modelo.
3. Compare o modelo de identidade com o circulante nos seus próprios dados de série temporal, usando a mesma métrica de erro médio absoluto. Resultado esperado: você sabe quanto o alinhamento aprendido ganha no seu caso, antes de escalar para um modelo maior.

Fonte: <https://pub.sakana.ai/hilbnets/>

## O que conferir

O ganho medido vale para previsão de trânsito nos dois conjuntos citados, METR-LA e PEMS-BAY, com erro médio sobre 5 sementes. Não é uma prova geral para qualquer série temporal. Antes de adotar a abordagem, meça no seu caso.

A convergência teórica diz o que acontece quando n cresce e d cresce devagar. Ela não garante, sozinha, que o modelo vai ganhar em precisão no seu problema. O resultado prático vem dos testes, e os testes mostram que o STAEformer ainda vence no METR-LA a 60 minutos, com 3,34 mph contra 3,938 mph.

A própria evidência é preliminar, e a ideia de que transformers poderiam ser reescritos nesse framework é especulativa. Nenhum experimento testa essa hipótese ainda. Trate a ligação entre HilbNets e transformers como direção de pesquisa, não como resultado.

Para rodar o código, as versões indicadas são Python 3.11 e PyTorch 2.2.2. Confira esses requisitos antes de instalar. O número de parâmetros do STAEformer também varia entre fontes: cerca de 1,3 milhão no artigo e cerca de 4,7 milhões no README.

Fonte: <https://arxiv.org/abs/2605.06395>

## Glossário

- Framework: conjunto de ferramentas e regras que permite montar modelos de um mesmo tipo.
- Aprendizado geométrico profundo: redes que trabalham com dados em formas como grafos, malhas e superfícies, e não só em grades.
- Fibra: o dado guardado em cada ponto do domínio, que pode ser um número, um vetor ou uma função.
- Transporte paralelo: regra que leva uma informação de um ponto ao vizinho antes de comparar os dois.
- Laplaciano: operador matemático que mede a diferença entre um ponto e seus vizinhos. É a base da convolução nesses domínios.
- Fibrado de Hilbert (Hilbert bundle): estrutura que associa a cada ponto um espaço de dados, possivelmente de dimensão infinita.
- Parâmetro: número ajustado durante o treino, que mede o tamanho do modelo.
- MAE: erro médio absoluto, a média do erro sem sinal, na mesma unidade do dado.
- METR-LA e PEMS-BAY: conjuntos de dados de velocidade de trânsito com sensores em Los Angeles e na Bay Area.
- Identidade (transporte): regra que não alinha nada e compara os sinais como estão.
- Circulante: regra de alinhamento mais simples, com menos parâmetros que a versão livre.
- GCN: rede convolucional aplicada a grafos.
- Transformer: arquitetura baseada em atenção, base de muitos modelos de linguagem.

## Para onde ir depois

- Blog oficial da Sakana AI, com a explicação da empresa: https://pub.sakana.ai/hilbnets/
- Artigo científico arXiv:2605.06395 (NeurIPS 2026 Spotlight), com as tabelas e os teoremas: https://arxiv.org/abs/2605.06395
- Cobertura da MarkTechPost, para uma leitura resumida do trabalho: https://www.marktechpost.com/2026/12/05/sakana-ai-hilbnets-geometric-deep-learning-framework/
- Próximo passo: rode a comparação entre identidade e circulante nos seus dados e registre o MAE em 60 minutos para decidir se vale escalar o modelo.

Fonte: <https://pub.sakana.ai/hilbnets/>

## Além do vídeo

- Resultados do PEMS-BAY nos horizontes de 15 e 30 minutos para todos os modelos da tabela.
- Número de parâmetros do STAEformer, com a diferença entre o artigo (cerca de 1,3 milhão) e o README (cerca de 4,7 milhões).
- Requisitos de versão: Python 3.11 e PyTorch 2.2.2.
- Licença MIT do código aberto.
- Teorema 2 e os corolários de convergência em média quadrática e de compatibilidade entre amostragens independentes.
- Resultado de Belkin e Niyogi (2008) sobre grafos de nuvem de pontos e laplaciano de Laplace-Beltrami.
- Comparação de primeiro arXiv e de parâmetros entre Neural Sheaf Diffusion, Gauge Equivariant Mesh CNN e STAEformer.
- Detalhe dos cinco pares de sementes e da divisão cronológica 70/10/20 dos dados.
- Parâmetros do modelo circulante e do modelo livre no PEMS-BAY (15.366 e 190.268).
