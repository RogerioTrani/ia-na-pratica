# Geometria olímpica em 19 segundos, depois de formalizada

_2026-12-04 · noticia_

Esta apostila explica o resultado do Google DeepMind no IMO 2024, a olimpíada internacional de matemática para jovens, em que os sistemas AlphaProof e AlphaGeometry 2 resolveram quatro de seis problemas e chegaram ao nível de medalha de prata pela primeira vez. Você vai entender o que é formalizar um problema antes de resolvê-lo e por que isso separa o tempo de resolução do trabalho de preparação. Também vai aprender a ler os números com cuidado: o que significam os 19 segundos, os 83% em provas antigas e os 28 pontos de 42. No fim, você sabe conferir uma afirmação de desempenho de IA antes de confiar nela.

## O fato

Em 25 de julho de 2024, o Google DeepMind anunciou que dois sistemas de IA, o AlphaProof e o AlphaGeometry 2, resolveram quatro dos seis problemas da Olimpíada Internacional de Matemática (IMO) de 2024. Com isso, o conjunto alcançou o nível de medalhista de prata da competição, pela primeira vez para uma IA.

As soluções foram pontuadas segundo as regras de atribuição de pontos da própria IMO por dois matemáticos: o professor Sir Timothy Gowers, medalhista de ouro da IMO e vencedor da Medalha Fields, e o doutor Joseph Myers, duas vezes medalhista de ouro da IMO e presidente do Comitê de Seleção de Problemas da IMO 2024. Os problemas foram fornecidos pelos organizadores da olimpíada.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## Por que isso importa

A IMO é a mais antiga, a maior e a mais prestigiada competição para jovens matemáticos, realizada todo ano desde 1959. Cada participante é um estudante pré-universitário que, em alguns casos, treina por milhares de horas. Seis problemas difíceis, de álgebra, combinatória, geometria e teoria dos números, são resolvidos em duas sessões de 4,5 horas cada. Muitos vencedores da Medalha Fields, uma das maiores honrarias da matemática, representaram seus países na IMO.

Por isso a competição virou um desafio de referência em aprendizado de máquina. Ela serve como medida do raciocínio matemático avançado de um sistema de IA. Resolver um problema desse nível exige encontrar a construção certa e encadear provas, e não apenas repetir padrões conhecidos. Quando uma IA chega perto de uma medalha, o resultado mostra algo sobre a capacidade de raciocinar, além de sobre a própria matemática.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## Formalizar antes de resolver

![Do enunciado em português à formalização manual, que o sistema lê.](figuras/03-formalizar-antes-de-resolver.png)

_Do enunciado em português à formalização manual, que o sistema lê._

Antes da competição, os problemas foram traduzidos manualmente para uma linguagem matemática formal, que é a entrada que os sistemas entendem. Formalizar significa escrever o enunciado com símbolos e regras exatas, de modo que um programa consiga verificar cada passo. Um enunciado em português pode ser lido de vários jeitos. Uma versão formal tem um sentido só.

Esse é o ponto central do caso. Os pesquisadores do DeepMind observam que sistemas que trabalham em linguagem natural podem alucinar passos intermediários plausíveis, mas incorretos, mesmo tendo acesso a uma quantidade de dados muito maior. Já as provas em linguagem formal podem ser verificadas quanto à correção. Ao combinar as duas abordagens, a ideia é usar a linguagem natural para propor caminhos e a linguagem formal para checá-los.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## AlphaProof: provar e checar

![O AlphaProof recebe o problema, gera candidatos e prova ou refuta cada um.](figuras/04-alphaproof-provar-e-checar.png)

_O AlphaProof recebe o problema, gera candidatos e prova ou refuta cada um._

O AlphaProof é um sistema que aprende a provar enunciados matemáticos na linguagem formal Lean. Ele combina um modelo de linguagem pré-treinado com o algoritmo de aprendizado por reforço AlphaZero, que antes aprendeu sozinho a dominar xadrez, shogi e Go. Na prática, o sistema recebe um problema, gera candidatos de solução e depois prova ou refuta esses candidatos, buscando passos de prova possíveis em Lean.

Cada prova encontrada e verificada reforça o modelo de linguagem, o que o ajuda a resolver problemas seguintes, mais difíceis. Para a IMO, o AlphaProof foi treinado por semanas, provando ou refutando milhões de problemas de níveis e temas variados. Durante a própria competição, o ciclo de treinamento continuou, reforçando provas de variações geradas a partir dos problemas da prova, até encontrar uma solução completa.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## AlphaGeometry 2: o modelo propõe, o motor deduz

![O modelo neural propõe construções e o motor simbólico deduz a prova.](figuras/05-alphageometry-2-o-modelo-propoe-o-motor-.png)

_O modelo neural propõe construções e o motor simbólico deduz a prova._

O AlphaGeometry 2 é uma versão bem melhorada do AlphaGeometry e pertence à família de sistemas neuro-simbólicos, que misturam duas partes. A parte neural é um modelo de linguagem baseado no Gemini, treinado do zero com uma quantidade de dados sintéticos de ordem de grandeza maior que a do antecessor. A parte simbólica é um motor que faz deduções a partir de regras exatas. O modelo propõe construções auxiliares, como novos pontos e retas, e o motor deriva as consequências delas até chegar à prova.

Segundo o DeepMind, o motor simbólico é duas ordens de grandeza mais rápido que o do antecessor, e um novo mecanismo de compartilhamento de conhecimento combina diferentes árvores de busca para atacar problemas mais complexos. Essa parte permitiu tratar problemas sobre movimentos de objetos e equações de ângulos, razões ou distâncias.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## Exemplo: o Problema 4 da IMO 2024

O Problema 4 pede para provar que a soma dos ângulos KIL e XPY é igual a 180°. O AlphaGeometry 2 propôs construir o ponto E, situado sobre a reta BI, de forma que o ângulo AEB seja de 90°. Esse ponto dá uma função ao ponto médio L do segmento AB e cria vários pares de triângulos semelhantes, como ABE com YBI e ALE com IPC, que são necessários para concluir a prova.

O exemplo mostra o papel de cada parte. A construção de E não aparece no enunciado; foi uma sugestão do modelo. O motor simbólico é que conectou as semelhanças e chegou à conclusão. Sem a sugestão, o motor não teria por onde começar.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## O que os 19 segundos medem

No IMO 2024, o AlphaGeometry 2 resolveu o Problema 4 em 19 segundos depois de receber a formalização. O cronômetro começa com o problema já traduzido para a linguagem formal. A tradução feita à mão fica fora desse tempo.

Isso significa que o número mede a velocidade do motor de prova, e não o tempo total de preparação. Para quem avalia o resultado, a pergunta certa é quem fez a formalização, quanto tempo levou e o que foi preciso para chegar a essa entrada. O número não responde a isso.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## O que cada sistema resolveu

O AlphaProof resolveu dois problemas de álgebra e um de teoria dos números, determinando a resposta e provando que ela estava correta. Entre eles estava o problema mais difícil da competição, resolvido por apenas cinco dos participantes da IMO 2024. O AlphaGeometry 2 provou o problema de geometria. Os dois problemas de combinatória ficaram sem solução.

Os sistemas também levaram tempos diferentes. Segundo a DeepMind, um problema foi resolvido em minutos e os outros levaram até três dias. A informação não diz qual problema levou quanto tempo, então não dá para atribuir o prazo de três dias a nenhum problema específico.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## Os números

Cada conjunto de números abaixo tem um significado próprio. Leia cada um com o que ele mede.

- 4 de 6 problemas: quantidade de problemas resolvidos pelo conjunto AlphaProof e AlphaGeometry 2. Mede o total do conjunto, e não o desempenho de um sistema isolado.
- 28 de 42 pontos: pontuação final. Cada problema vale 7 pontos, e o total máximo é 42. Os 28 pontos correspondem ao topo da faixa de prata.
- 29 pontos: início da faixa de ouro neste ano. Ficar em 28 significa ficar abaixo do ouro por um ponto.
- 58 de 609 participantes: quantos competidores humanos atingiram o ouro na competição oficial. Serve de referência para a dificuldade da faixa.
- 83% contra 53%: porcentagem de problemas de geometria da IMO dos últimos 25 anos que o AlphaGeometry 2 conseguia resolver antes da competição, contra a taxa da versão anterior. São provas antigas, e não uma prova ao vivo.
- 19 segundos: tempo de resolução do Problema 4 após a formalização. Não inclui a tradução manual.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## O que muda para você

Imagine que você pede a uma IA a solução de um problema lógico com regras exatas, como conferir se um cálculo de prazos respeita todas as condições. Uma resposta em texto pode parecer correta e ainda assim trazer um passo errado no meio. Se você tiver o mesmo problema escrito em uma forma que um verificador consiga ler, cada passo pode ser checado antes de você confiar no resultado.

O caso da IMO mostra esse princípio em escala pequena. A IA ganha confiança quando a resposta pode ser verificada com regras exatas. Para quem usa IA no trabalho, a mudança prática é separar o que é texto convincente do que é passo verificável.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## O que conferir

Antes de tirar conclusões do resultado, confira estes pontos. O resultado é de um conjunto de sistemas, com 4 de 6 problemas, e não de um sistema sozinho. A faixa é a de prata, com 28 pontos, abaixo dos 29 do ouro.

O salto de 53% para 83% vale para problemas de geometria de provas antigas. Não é uma medida direta de desempenho em competição ao vivo nem em outras áreas da matemática. Em álgebra e teoria dos números, os problemas foram resolvidos pelo AlphaProof.

O tempo de 19 segundos começa depois da formalização manual. Quem pretende reproduzir um resultado precisa contar também o trabalho de traduzir o problema para uma linguagem formal.

Por fim, a abordagem em linguagem natural também foi testada. Segundo o DeepMind, os resultados mostraram grande potencial, mas essa linha é descrita como exploração, e não como resultado de medalha.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## Glossário

- IMO: Olimpíada Internacional de Matemática, competição anual para jovens matemáticos, realizada desde 1959.
- Medalha Fields: uma das maiores honrarias da matemática, concedida a matemáticos de destaque.
- Formalização: escrever um problema em linguagem matemática formal, com regras exatas que permitem verificar cada passo.
- Lean: linguagem formal usada pelo AlphaProof para escrever e verificar provas.
- AlphaZero: algoritmo de aprendizado por reforço que aprendeu sozinho a dominar xadrez, shogi e Go.
- Aprendizado por reforço: forma de treinar um sistema por tentativas, reforçando as ações que levam a bons resultados.
- Neuro-simbólico: sistema que combina uma parte neural, que propõe, com uma parte simbólica, que deduz com regras exatas.
- Motor simbólico: parte do sistema que faz deduções a partir de regras exatas.
- Gemini: modelo de linguagem do Google DeepMind, usado como base do AlphaGeometry 2.
- Alucinação: quando um modelo de linguagem produz um passo ou uma resposta plausível, mas incorreta.
- Medalha de prata e de ouro: faixas de pontuação da competição; a de ouro começa em 29 pontos neste ano.

## Para onde ir depois

O próximo passo é ler o anúncio original do DeepMind, que traz as soluções do sistema para a IMO 2024 e o detalhamento de cada parte. A publicação técnica sobre o AlphaProof saiu em um artigo da revista Nature, com metodologia publicada em 12 de novembro de 2025.

Para praticar, pegue um problema com regras exatas do seu próprio trabalho e escreva o enunciado em forma de passos verificáveis. Compare a resposta em texto com a versão em passos, e veja em qual dos dois é mais fácil achar um erro.

Fonte: <https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level>

## Além do vídeo

- Detalhes do sistema de raciocínio em linguagem natural, que não exige tradução para linguagem formal e foi testado nos problemas da IMO 2024, mas ainda é exploração.
- Publicação técnica do AlphaProof em artigo da revista Nature, com metodologia divulgada em 12 de novembro de 2025.
- Versão anterior do AlphaGeometry, apresentada em janeiro de 2024 como sistema de geometria de nível olímpico.
- Pontos de contexto sobre o treinamento do AlphaProof com um milhão de problemas informais traduzidos por uma rede formalizadora antes da solução pela rede solucionadora.
- Agradecimento aos projetos Lean e Mathlib, sem os quais, segundo o anúncio, o AlphaProof não existiria.
- Equipes responsáveis pelo AlphaProof, pelo AlphaGeometry 2 e pelo sistema em linguagem natural, listadas no anúncio.
- Agradecimento à organização da IMO e aos membros do Conselho da IMO que apoiaram o trabalho.
