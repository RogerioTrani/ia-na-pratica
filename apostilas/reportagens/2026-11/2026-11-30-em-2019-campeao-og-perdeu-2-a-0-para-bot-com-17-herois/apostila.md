# Em 2019, campeão OG perdeu 2 a 0 para bot com 17 heróis

_2026-11-30 · reportagem_

Esta apostila explica como a OpenAI usou o Dota 2 para treinar uma IA que venceu campeões mundiais e, depois, como essa mesma linha de pesquisa chegou ao ChatGPT. Você vai entender por que o jogo foi escolhido, como o bot aprendeu sem ser ensinado, o que significa a palavra escala e por que a vitória de 2019 tinha um recorte importante. Ao final, você saberá separar o que a IA provou do que apenas parece ter provado e onde conferir cada afirmação na fonte original.

## O contexto

Em 2015, Sam Altman e Elon Musk fundaram a OpenAI. Um dos motivos da corrida era o receio de que o Google chegasse primeiro à inteligência artificial mais poderosa. O Google havia comprado a DeepMind, um laboratório de Londres, por cerca de meio bilhão de dólares. A DeepMind treinava suas máquinas em jogos.

Jogos são um ambiente ideal para treinar IA porque têm placar. A máquina joga milhões de vezes e sabe, a cada partida, se melhorou. Em 2016, o AlphaGo, da DeepMind, venceu Lee Sedol, uma lenda do Go. Com isso, a OpenAI precisava de um desafio ainda mais difícil e escolheu o Dota 2.

## Por que o Dota 2 e não o xadrez ou o Go

O Go é um jogo de tabuleiro milenar com mais posições possíveis do que átomos no universo. No xadrez e no Go, cada jogador vê o tabuleiro inteiro e joga na sua vez. Uma partida de xadrez costuma durar cerca de 40 lances.

No Dota 2 existe névoa de guerra, ou seja, parte do mapa fica oculta. Os heróis se movem ao mesmo tempo, e não há turnos. Segundo a OpenAI, o jogo traz desafios como horizontes de tempo longos, informação imperfeita e espaços contínuos de estados e ações. A OpenAI também afirma que esses desafios se tornariam cada vez mais centrais para sistemas de IA mais capazes.

Um sistema que dá conta dessa bagunça, a lógica da OpenAI era, tem chance de lidar com problemas reais bem maiores.

Fonte: <https://openai.com/index/dota-2-with-large-scale-deep-reinforcement-learning/>

## As primeiras derrotas

Em 2017, no The International, um bot venceu Dendi em um contra um com Shadow Fiend no meio. Era um sinal de que a ideia funcionava, mas em uma partida limitada.

No ano seguinte, a OpenAI Five, a versão de cinco bots que jogava em time, perdeu partidas no The International de 2018. Uma das derrotas foi para a paiN Gaming, time brasileiro. A OpenAI explicou que, naquela época, quase todo o poder de computação do projeto estava dedicado a treinar um único modelo, e por isso a equipe passou a aumentar o treino pelo tempo.

Fonte: <https://openai.com/index/openai-five-defeats-dota-2-world-champions/>

## Como o bot aprendeu sem ser ensinado

![Ciclo em que o sistema age, recebe recompensa ou punição e ajusta o comportamento.](figuras/04-como-o-bot-aprendeu-sem-ser-ensinado.png)

_Ciclo em que o sistema age, recebe recompensa ou punição e ajusta o comportamento._

Ninguém ensinou os bots a jogar. Eles jogaram contra cópias deles mesmos, um processo chamado autojogo. Matar e vencer dava pontos. Morrer tirava pontos. Com o tempo, o bot repetia o que lhe dava mais pontos. Essa forma de aprender se chama aprendizado por reforço: o sistema age, recebe recompensa ou punição e ajusta o comportamento.

Para rodar esse método em escala, a OpenAI criou um sistema chamado Rapid, que executou o algoritmo PPO em uma escala sem precedentes. Segundo a empresa, a OpenAI Five aprendia a partir de lotes de cerca de 2 milhões de frames a cada 2 segundos. A própria OpenAI reconhece que o poder atual do aprendizado por reforço exige uma enorme quantidade de experiência, o que pode ser impraticável fora de jogos ou de ambientes simulados.

Fonte: <https://openai.com/index/dota-2-with-large-scale-deep-reinforcement-learning/>

## A escala: o que mudou entre 2018 e 2019

A OpenAI diz que a diferença entre as derrotas de 2018 e as vitórias de 2019 se deve a uma mudança principal: 8 vezes mais computação de treino. Como o projeto já dedicava a maior parte do poder de computação a um único modelo, a equipe aumentou a escala do treino ao deixá-lo treinar por mais tempo.

Segundo a OpenAI, a versão final da OpenAI Five consumiu 800 petaflop/s-dias e teve cerca de 45.000 anos de autojogo em Dota em 10 meses reais, em média 250 anos de experiência simulada por dia. Na comparação, a versão do The International de 2018 tinha cerca de 10.000 anos de experiência em 1,5 mês real. Esses números mostram o tamanho da escala, mas não dizem, sozinhos, por que o bot venceu.

- Versão de 2018: cerca de 10.000 anos de experiência em 1,5 mês real.
- Versão final de 2019: cerca de 45.000 anos de experiência em 10 meses reais.
- Média na versão final: cerca de 250 anos de experiência simulada por dia.

Fonte: <https://openai.com/index/openai-five-defeats-dota-2-world-champions/>

## A vitória sobre a OG

Em 13 de abril de 2019, a OpenAI Five venceu a OG, campeã mundial, por 2 a 0. Foi a primeira vez que uma IA venceu campeões mundiais em um jogo de esports. Antes, sistemas da OpenAI e da DeepMind tinham vencido bons jogadores em partidas privadas, mas perdido partidas ao vivo.

A partida valeu, mas com regras limitadas. Foram liberados apenas 17 heróis, sem personagens de invocações e ilusões. Ficaram de fora nomes como Visage e Chen, além de Meepo e Arc Warden. A OpenAI também informou que retirou o Lich da versão final porque suas habilidades mudaram de forma relevante na versão 7.20 do jogo.

Fonte: <https://openai.com/index/openai-five-defeats-dota-2-world-champions/>

## O asterisco: o que a vitória não prova

A vitória de 2019 mostrou domínio em um ambiente controlado, e não no Dota 2 completo. A regra de 17 heróis tirou parte da complexidade do draft, a escolha dos heróis antes da partida, e de habilidades como invocações e ilusões, que costumam aparecer no jogo real.

A própria OpenAI relatou que tentou ampliar o grupo de heróis. Após semanas de treino com até 25 heróis, esses heróis chegaram a cerca de 5 mil MMR, perto do 95º percentil dos jogadores de Dota, mas ainda não aprendiam rápido o bastante para o nível profissional antes da final. A empresa afirmou que ainda não tinha investigado a causa.

Fonte: <https://openai.com/index/dota-2-with-large-scale-deep-reinforcement-learning/>

## Como funciona na prática

Exemplo: imagine um bot que escolhe, a cada instante, se avança, recua, ataca ou farma. Quando ele mata um herói inimigo, ganha pontos. Quando morre, perde pontos. Depois de milhões de partidas contra cópias de si mesmo, o bot passa a repetir as ações que levam a mais pontos, sem que alguém tenha escrito uma regra para cada situação.

O ponto para o leitor é este: o comportamento não foi programado linha por linha. Ele surgiu da repetição com recompensa. Por isso o método pode ser aplicado a outros problemas com objetivo claro e muitas tentativas, e por isso também depende de um ambiente de simulação onde as tentativas sejam baratas.

## A lição de escala de Greg Brockman

Segundo Greg Brockman, cofundador da OpenAI, foi no Dota que a equipe viu pela primeira vez um padrão: sempre que aumentava o modelo e o treino, o desempenho melhorava de forma previsível. Essa observação, chamada de escala, virou uma aposta da empresa.

A OpenAI não afirma que a escala resolve tudo. Ela afirma que, no Dota, a melhoria fundamental necessária era a escala, e que alcançar e usar essa escala foi a maior parte do esforço de pesquisa.

Fonte: <https://openai.com/index/dota-2-with-large-scale-deep-reinforcement-learning/>

## Do Dota ao Transformer

O ChatGPT não nasceu diretamente de um bot de Dota. Sua arquitetura veio de uma pesquisa do Google. Em 2017, pesquisadores do Google publicaram um artigo que descrevia uma arquitetura capaz de ler todas as palavras de uma vez e descobrir quais importam umas para as outras. Essa arquitetura se chama Transformer, e é o T do GPT.

A OpenAI pegou essa arquitetura e aplicou a mesma lógica de escala aprendida no Dota. Criou o GPT-2 e depois o GPT-3, que tinha mais de 100 vezes o tamanho do primeiro.

## Do GPT-3 ao ChatGPT

![Do GPT-3 ao ChatGPT: pessoas dão nota às respostas e o aprendizado por reforço ajusta o mo](figuras/11-do-gpt-3-ao-chatgpt.png)

_Do GPT-3 ao ChatGPT: pessoas dão nota às respostas e o aprendizado por reforço ajusta o mo_

O GPT-3 sabia continuar um texto que você escrevia, mas ainda não funcionava bem como assistente. Para ensiná-lo a responder melhor, pessoas passaram a dar nota às respostas do modelo. Com isso, o modelo aprendeu a ganhar pontos por respostas mais úteis, usando o mesmo tipo de aprendizado por reforço que treinou os bots de Dota.

Esse processo, que combina avaliação humana com aprendizado por reforço, transformou o modelo no ChatGPT, lançado em novembro de 2022. Ou seja, a escala deu capacidade ao modelo, e o aprendizado por reforço o alinhou ao que as pessoas esperam dele.

## Linha do tempo

![Marcos da pesquisa, do jogo de tabuleiro ao Dota, de 2015 a 2019.](figuras/12-linha-do-tempo.png)

_Marcos da pesquisa, do jogo de tabuleiro ao Dota, de 2015 a 2019._

Os marcos abaixo mostram como a pesquisa passou do jogo de tabuleiro ao Dota e, depois, ao ChatGPT.

- 2015: Sam Altman e Elon Musk fundam a OpenAI.
- 2016: o AlphaGo, da DeepMind, vence Lee Sedol no Go.
- 2017: um bot da OpenAI vence Dendi em um contra um no The International.
- 2017: pesquisadores do Google publicam o artigo que apresenta o Transformer.
- 2018: a OpenAI Five perde partidas no The International, incluindo uma derrota para a paiN Gaming.
- Junho de 2018: começa o treino contínuo da versão que chega à final de 2019.
- 13 de abril de 2019: a OpenAI Five vence a OG por 2 a 0.
- Novembro de 2022: o ChatGPT é lançado.

## Quem ganha e quem perde

A OpenAI ganhou visibilidade e uma base técnica que, segundo o próprio relato da empresa, levou à linha de modelos que hoje alimenta o ChatGPT. A DeepMind e o Google aparecem na história como a concorrência que motivou a corrida, e o Google também é a origem da arquitetura Transformer.

Para o público do jogo, a vitória sobre a OG teve valor simbólico, mas com regras limitadas. O impacto prático para jogadores é menor do que parece à primeira vista, porque a própria OpenAI afirmou que o bot ainda não estava no nível profissional com os heróis adicionais que testou.

## O que ainda não se sabe

Algumas perguntas seguem abertas. A própria OpenAI disse que não sabia até que ponto o bot poderia ser explorado por estratégias engenhosas, e que a versão para o público seria a forma de descobrir isso.

Também não está claro por que os heróis novos aprendiam mais devagar do que os antigos. A OpenAI listou hipóteses, como capacidade insuficiente do modelo, necessidade de um matchmaking melhor e mais tempo de treino, mas não confirmou nenhuma.

- A vitória de 2019 vale para a configuração de 17 heróis, não para o Dota 2 completo.
- O resultado mede a versão de 2019 do sistema; não se aplica automaticamente a outros jogos ou tarefas.
- Os números de treino (anos de experiência, petaflop/s-dias) são informações da própria OpenAI, e não foram verificados de forma independente nesta apostila.
- Um bot que vence em partida controlada pode ainda ser explorado por quem conhece suas fraquezas.

## O que você pode fazer

Os passos abaixo levam você à fonte original, para conferir as afirmações desta apostila.

1. Abra a página de 2019 da OpenAI sobre a vitória sobre a OG e leia o trecho sobre os 17 heróis. Resultado esperado: você identifica o recorte das regras da partida.
2. Abra a publicação de dezembro de 2019 sobre o Dota 2 em grande escala e localize a seção de Compute. Resultado esperado: você encontra o aumento de 8 vezes na computação e os números de experiência de treino.
3. Localize a seção Why Dota? na mesma publicação. Resultado esperado: você entende por que a OpenAI diz que a escala foi o ponto central do problema.

## Glossário

- Aprendizado por reforço: forma de treinar uma IA em que ela age, recebe recompensa ou punição e ajusta o comportamento.
- Autojogo: treino em que o sistema joga contra cópias de si mesmo.
- Escala: aumento do tamanho do modelo, dos dados e do tempo de treino, com melhora previsível do desempenho.
- Névoa de guerra: mecânica que esconde parte do mapa do jogador.
- Draft: escolha dos heróis antes do início da partida.
- Transformer: arquitetura de rede neural, criada por pesquisadores do Google em 2017, que analisa todas as palavras de um texto de uma vez para descobrir quais importam umas para as outras.
- PPO: algoritmo de aprendizado por reforço usado pela OpenAI Five.
- Feedback humano: avaliação de respostas feita por pessoas, usada para ensinar o modelo o que é uma boa resposta.

## Para onde ir depois

- Leia a publicação de 2019 sobre a OpenAI Five Arena para entender como a empresa planejou testar o bot contra o público.
- Compare a vitória de 2019 com as regras de partidas profissionais de Dota 2 para entender o que o recorte deixou de fora.
- Pratique a leitura de números de treino: pergunte sempre em que unidade está a medida e com o que ela é comparada.

## Além do vídeo

- Modo cooperativo, em que a OpenAI Five jogou com e contra humanos sem treino específico para isso.
- OpenAI Five Arena, teste público em que qualquer pessoa jogaria contra o bot em modos competitivo e cooperativo.
- Transferência de aprendizado: o modelo continuou treinando mesmo após mudanças de tamanho e de regras do jogo.
- Taxa de vitória de 99,9% da versão final contra a versão do The International, com a ressalva de que a comparação usa o patch atual.
- Tentativa de 1 contra 1 de 2017 com o bot de Shadow Fiend, em detalhe além do resumo.
- Relato dos testadores que se sentiram apoiados pelos bots companheiros durante o modo cooperativo.
