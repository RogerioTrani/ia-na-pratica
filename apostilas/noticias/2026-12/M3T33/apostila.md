# Seu PC de 32 GB roda um modelo de 235 bilhões?

_2026-12-11 · noticia_

Esta apostila explica como o pesquisador independente Shriniwas Ramesh Suram rodou o Qwen3-235B-A22B, modelo da Alibaba, em um PC com 32 GB de RAM, sem aceleração por GPU, usando um SSD NVMe como apoio à memória. Você vai entender por que um modelo de 235 bilhões de parâmetros consegue funcionar com só uma parte ativa por vez, o que a conta de memória mostra e por que o resultado ainda é lento. Ao final, saberá avaliar quando esse caminho faz sentido e quando um modelo menor é a escolha mais adequada.

## O fato

O pesquisador independente Shriniwas Ramesh Suram publicou um artigo no arXiv descrevendo como rodou o Qwen3-235B-A22B, modelo de IA da Alibaba com 235 bilhões de parâmetros, em um computador com Windows 11. A máquina tem processador Intel Core i9-12900, 32 GB de memória do sistema e um SSD NVMe. A placa de vídeo NVIDIA GeForce RTX 3070 ficou completamente ociosa durante todo o experimento.

O ponto central é que o modelo funcionou sem depender da placa de vídeo e com uma memória RAM bem menor do que o tamanho dos seus arquivos. Parâmetros são os valores internos que guardam o que a IA aprendeu durante o treinamento, e quanto mais parâmetros, em geral, maior e mais pesado é o modelo.

## Por que isso importa

Modelos de linguagem grandes costumam exigir hardware caro e muita memória para rodar localmente. A memória que importa aqui é a RAM, onde o programa mantém os dados que está usando naquele momento, e a memória da placa de vídeo, a VRAM, que é mais rápida ainda e costuma ser o gargalo em máquinas com IA. Quando o modelo não cabe nessas memórias, o acesso aos dados fica muito mais lento.

Por isso o experimento chama atenção: ele mostra que a fronteira entre o que cabe em um PC comum e o que exige servidor não é tão rígida. O preço dessa flexibilidade, porém, aparece na velocidade, e é isso que determina se a solução serve para uso diário.

## O SSD como extensão da memória

![Da memória mais rápida para a mais lenta: VRAM, RAM e SSD NVMe.](figuras/03-o-ssd-como-extensao-da-memoria.png)

_Da memória mais rápida para a mais lenta: VRAM, RAM e SSD NVMe._

Em vez de carregar o modelo inteiro na RAM, a técnica usada pelo pesquisador deixa o SSD entrar no processo. O sistema busca no disco apenas as partes do modelo que são necessárias naquele momento e mantém na RAM os dados usados com mais frequência. Na prática, o SSD funciona como uma área de apoio para uma memória que não comporta tudo de uma vez.

Pense em uma biblioteca em que só cabe uma estante na mesa de trabalho. Você não leva todos os livros para a mesa; pega o volume de que precisa do depósito, usa e devolve. O SSD faz papel parecido: é mais lento que a RAM, mas tem espaço para guardar o modelo inteiro.

## Mistura de especialistas: por que só parte do modelo age

![22 bilhões de 235 bilhões de parâmetros são ativados a cada token.](figuras/04-mistura-de-especialistas-por-que-so-part.png)

_22 bilhões de 235 bilhões de parâmetros são ativados a cada token._

O Qwen3-235B-A22B usa uma arquitetura chamada mistura de especialistas, em inglês Mixture-of-Experts, abreviada como MoE. Nessa arquitetura, o modelo é dividido em blocos internos e, a cada etapa, só alguns deles são ativados. Em vez de usar todos os 235 bilhões de parâmetros ao mesmo tempo, o modelo ativa cerca de 22 bilhões para cada token que gera.

Token é a unidade de texto que o modelo produz a cada passo; pode ser uma palavra inteira, parte de uma palavra ou um sinal de pontuação. Como nem todos os parâmetros entram em ação a cada token, fica menos pesado ter o modelo disponível, porque a parte ativa é menor. Essa propriedade é o que torna possível a estratégia de carregar só o necessário a partir do SSD.

## Quantização de 4 bits: a conta dos 133 GB

Antes de rodar, o modelo passou por uma técnica chamada quantização de 4 bits. Ela reduz a precisão dos números que formam os parâmetros, para que cada um ocupe menos espaço. É uma troca: o arquivo fica menor, mas a precisão cai um pouco.

Mesmo com essa redução, os arquivos do modelo ocupavam 133 GB. Esse número mostra por que a memória do PC, de 32 GB, não bastaria para carregar tudo de uma vez, e explica a necessidade de buscar partes do modelo no disco.

## Os números

![Os arquivos do modelo quantizado em 4 bits ocupam 133 GB, acima dos 32 GB de RAM.](figuras/06-os-numeros.png)

_Os arquivos do modelo quantizado em 4 bits ocupam 133 GB, acima dos 32 GB de RAM._

Os números abaixo vêm das medições do pesquisador. Cada um só diz o que diz no contexto em que foi medido, e vale ler junto com a configuração da máquina.

- 133 GB: tamanho dos arquivos do modelo depois da quantização de 4 bits. Compare com os 32 GB de RAM da máquina: o modelo inteiro não cabe na memória.
- 16,70 GiB: pico de uso de memória do processo de IA. É a memória que o programa ocupou no momento de maior uso, e mostra que só uma parte do modelo ficou na RAM ao mesmo tempo. Não é o consumo total do computador.
- 22 bilhões de 235 bilhões: parâmetros ativados por token em relação ao total. Mostra a proporção do modelo que trabalha a cada passo de geração de texto.
- 0,38 token por segundo: a melhor velocidade de geração registrada. Como o próprio nome diz, é o melhor caso, e não a média de uso.
- Cerca de meia hora: tempo estimado para gerar uma resposta de 500 palavras nessa velocidade, sem contar o processamento inicial do pedido.
- 18,5 tokens por segundo: velocidade que a Microsoft demonstrou com o mesmo modelo Qwen3, usando vários computadores Windows conectados entre si. É outra configuração, com outra forma de dividir a memória, e não deve ser comparada diretamente com a do SSD sem esse contexto.

## Velocidade: o preço da solução

O resultado de memória é impressionante, mas a velocidade é o ponto fraco. Ao gerar texto, o modelo precisa buscar no SSD as partes que vai usar, e o SSD tem largura de banda bem menor que a da RAM e da VRAM. Cada busca lenta se acumula e derruba a velocidade de geração.

Há ainda uma dificuldade adicional: conforme o texto é gerado, as partes do modelo que são necessárias podem mudar bastante. Isso torna difícil prever quais dados carregar antes, e a máquina perde tempo esperando a leitura do disco. Por isso, o próprio pesquisador aponta que colocar esse tipo de execução em ritmo aceitável para o uso do dia a dia é um desafio à parte.

## Alternativas: rede de PCs e modelos menores

A Microsoft também demonstrou uma abordagem para rodar modelos grandes, reunindo vários computadores Windows conectados em rede. Com o mesmo Qwen3, a demonstração chegou a cerca de 18,5 tokens por segundo. A lógica é juntar a memória de várias máquinas, o que rende bem mais do que depender apenas do disco.

Para quem precisa de respostas rápidas no próprio computador, o caminho mais indicado continua sendo usar modelos menores. Um exemplo citado é o Qwen4-35B-A3B, modelo recente da Alibaba. A troca é clara: modelos menores podem ter menos capacidade, mas respondem em tempo que faz sentido para o uso no dia a dia.

## O que muda para você

Exemplo: imagine que você tem um PC com 32 GB de RAM e quer usar um modelo de IA para escrever respostas longas. Com a técnica do SSD, o modelo grande roda, mas uma resposta de 500 palavras pode levar cerca de meia hora na melhor medição registrada. Para um trabalho que pede respostas em sequência, essa espera inviabiliza o uso.

O que muda, então, é a possibilidade de rodar um modelo que antes parecia exigir servidor. O que não muda é a necessidade de memória rápida para o uso cotidiano. Para quem trabalha com IA no dia a dia, o critério continua sendo escolher modelos que caibam na memória da máquina e respondam em um tempo aceitável.

## O que conferir

Antes de tirar conclusões de um experimento como esse, confira o contexto de cada número. O melhor caso de velocidade não representa a experiência média, e o pico de memória refere-se ao processo de IA, não ao sistema inteiro.

Confira também a configuração: o teste usou um Intel Core i9-12900, 32 GB de RAM e um SSD NVMe em Windows 11, com a placa de vídeo ociosa. Outra máquina, com outro disco ou outra quantidade de memória, pode dar resultados diferentes.

Por fim, diferencie o que foi medido do que é projeção. A relação entre tokens por segundo e tempo de resposta é uma conta direta a partir da velocidade medida, mas depende do tamanho da resposta e não inclui o processamento inicial do pedido.

- Melhor caso: a velocidade de 0,38 token por segundo foi a mais alta registrada, não a média.
- Processo de IA: o pico de 16,70 GiB mede o programa, não o consumo total do PC.
- Tempo inicial: o cálculo de meia hora não inclui o processamento do pedido inicial.
- Hardware: o resultado vale para a configuração testada, com SSD NVMe e 32 GB de RAM.
- Comparações: a marca de 18,5 tokens por segundo da Microsoft vem de outra forma de execução, em rede.

## Glossário

- Parâmetros: valores internos de um modelo de IA que guardam o que ele aprendeu no treinamento.
- Token: unidade de texto que o modelo lê ou gera a cada passo, como uma palavra ou parte dela.
- Mistura de especialistas (MoE): arquitetura que divide o modelo em blocos e ativa só alguns deles a cada token.
- Quantização: técnica que reduz a precisão dos números do modelo para ocupar menos espaço.
- RAM: memória do computador onde os programas guardam os dados que usam no momento.
- VRAM: memória da placa de vídeo, em geral mais rápida que a RAM para cálculos de IA.
- SSD NVMe: tipo de disco de armazenamento de alta velocidade, mais rápido que os discos tradicionais, porém mais lento que a RAM.
- Tokens por segundo: velocidade com que o modelo gera texto; quanto maior, mais rápida a resposta.

## Para onde ir depois

Se quiser ir além, leia o artigo original do pesquisador, publicado no arXiv, onde estão os detalhes da técnica e das medições. Os materiais de apoio do trabalho também foram divulgados no GitHub.

Depois, pratique comparando na sua própria máquina o tamanho do modelo, a memória disponível e a velocidade de resposta. Assim você entende na prática quando vale a pena o caminho do SSD e quando um modelo menor entrega o que você precisa.

## Além do vídeo

- A quantização de 4 bits reduz a precisão dos números do modelo, e os arquivos continuaram com 133 GB mesmo assim.
- A placa de vídeo NVIDIA GeForce RTX 3070 ficou completamente ociosa durante todo o experimento, com o processamento feito na CPU e no SSD.
- A velocidade de 0,38 token por segundo é o melhor caso medido, e o tempo de processar o pedido inicial não entra na estimativa de meia hora.
- A largura de banda do SSD é bem menor que a da RAM e da VRAM, o que é o principal gargalo de desempenho da técnica.
- Como as partes necessárias do modelo mudam durante a geração, é difícil prever quais dados carregar antecipadamente.
- A demonstração da Microsoft usou vários computadores Windows conectados em rede para dividir a execução do mesmo modelo Qwen3.
- O artigo do pesquisador foi publicado no arXiv, e os materiais de apoio aparecem no GitHub.
- A escassez de memória no mercado atual é apontada como contexto que torna mais relevantes as alternativas de execução local.
