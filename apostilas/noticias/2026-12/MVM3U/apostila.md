# Seu agente de código espera menos com o ZAYA

_2026-12-14 · noticia_

Esta apostila explica o ZAYA1.5-8B-Diffusion, um modelo de 8,8 bilhões de parâmetros que a Zyphra anunciou como capaz de gerar texto mais rápido que o próprio modo normal, sem perda de qualidade segundo o anúncio. Você vai entender por que gerar um token por vez cria espera, como a técnica de propor vários tokens e conferir funciona em termos gerais, e o que significam os números de 1.200 tokens por segundo, 2,1 vezes e 61,1% no SWE-bench Verified. No fim, saberá ler esses números com cuidado e medir o ganho com a sua própria tarefa.

## O fato

A Zyphra anunciou o ZAYA1.5-8B-Diffusion, um LLM de difusão com autoespeculação de 8,8 bilhões de parâmetros. Segundo o anúncio, ele marca 61,1% no SWE-bench Verified, um teste com problemas reais de repositórios do GitHub, e fica à frente do Nemotron 3.5 Lightning, que tem 30 bilhões de parâmetros, e do Qwen3.5-4B.

Ainda segundo o anúncio, numa placa B200 o modelo decodifica cerca de 1.200 tokens por segundo em cada requisição, com ganho de até 2,1 vezes em relação ao próprio modo autoregressivo, e sem perda de qualidade. Os números são da empresa e valem para o cenário que ela descreve, por isso o restante desta apostila explica o que cada um quer dizer.

## Por que isso importa

Quem usa um modelo de linguagem sente a espera na própria pele: a resposta chega aos poucos, e o tempo total depende de quantos pedaços de texto o modelo precisa escrever. Para uma pergunta única, a diferença pode passar despercebida. Para um agente de código, ela se multiplica.

Um agente de código trabalha em ciclos. Ele lê arquivos, escreve um trecho, testa o resultado e volta ao modelo para decidir o próximo passo. Cada volta inclui uma geração de texto. Se cada geração fica mais curta no tempo, o trabalho inteiro fica mais curto, mesmo que a melhoria em cada chamada pareça pequena.

## Parâmetros e tokens: a base dos números

Parâmetros são os valores internos que o modelo ajusta durante o treino. Quando se diz que um modelo tem 8,8 bilhões de parâmetros, a afirmação é sobre o tamanho dele, e não diretamente sobre sua qualidade. Modelos maiores costumam exigir mais memória e mais processamento para rodar, o que influencia a velocidade.

Tokens são pedaços de texto que o modelo lê e escreve. Um token pode ser uma palavra inteira, uma parte de palavra ou um sinal de pontuação. Por isso, medir a velocidade em tokens por segundo indica quantos pedaços de texto saem a cada segundo, e não quantas palavras. A conversão para palavras depende do idioma e do tokenizador de cada modelo.

## Como um modelo comum gera texto

Os modelos autoregressivos, que são o tipo mais comum hoje, geram texto um token por vez. Cada token novo depende de todos os anteriores, então o modelo só escreve o próximo depois de decidir o atual. Essa cadeia é simples e confiável, mas cria uma fila: o tempo total cresce com o tamanho da resposta.

É essa fila que o anúncio do ZAYA procura reduzir. A comparação de 2,1 vezes é feita contra o próprio modo autoregressivo do modelo, o que deixa claro que o ganho vem da forma de gerar, e não de trocar de modelo.

## A ideia do ZAYA: propor vários tokens e conferir

![Um rascunho propõe vários tokens, e a conferência aceita os corretos num mesmo passo.](figuras/05-a-ideia-do-zaya-propor-varios-tokens-e-c.png)

_Um rascunho propõe vários tokens, e a conferência aceita os corretos num mesmo passo._

Segundo o anúncio, o ZAYA usa a técnica de difusão com autoespeculação. A ideia geral da decodificação especulativa é simples: um rascunho propõe vários tokens de uma vez, e uma etapa de conferência aceita os que estão corretos. Quando a conferência aceita um bloco inteiro, o modelo avança mais de um token por passo.

No caso do ZAYA, o anúncio diz que a própria previsão do modelo serve de rascunho. Isso quer dizer que o mesmo modelo propõe e confere, sem um segundo modelo auxiliar. A promessa de ganho sem perda de qualidade depende justamente dessa conferência: o texto final precisa passar pelo critério do modelo, e não sair apenas do rascunho.

## Os números

![Velocidade de 1.200 tokens por segundo numa placa B200, por requisição, segundo o anúncio.](figuras/06-os-numeros.png)

_Velocidade de 1.200 tokens por segundo numa placa B200, por requisição, segundo o anúncio._

Cada número do anúncio tem um sentido próprio. Lido sozinho, ele engana. A lista abaixo mostra o que cada um mede e o que não dá para concluir dele.

- 8,8 bilhões de parâmetros: o tamanho do modelo. Diz quanto ele pesa internamente, mas não diz sozinho quão rápido ou quão preciso ele é.
- 1.200 tokens por segundo: a velocidade de geração numa placa B200, por requisição. Não vale para qualquer hardware e não mede o tempo total de uma tarefa com várias etapas.
- Até 2,1 vezes: o ganho máximo em relação ao modo autoregressivo do próprio ZAYA. O termo "até" indica um teto, e não uma média para todas as tarefas.
- 61,1% no SWE-bench Verified: a taxa de acerto nesse conjunto de problemas reais de código. Mede um tipo de tarefa, em um teste, e não o desempenho geral do modelo em outras áreas.
- 30 bilhões de parâmetros (Nemotron 3.5 Lightning): o tamanho do modelo de comparação. Maior não significa melhor em todo teste, e a comparação vale só para o SWE-bench Verified.

## O ganho de até 2,1 vezes

Esse cálculo é só uma ilustração da relação de velocidade, e não um resultado medido no anúncio. O que o anúncio afirma é o teto de 2,1 vezes, e o ganho real pode ser menor.

Para quem roda agente de código, o ganho importa quando se repete muitas vezes na mesma tarefa. Um ganho pequeno em cada chamada pode virar uma diferença clara ao final de dezenas de ciclos.

## Qualidade: o que é o SWE-bench Verified

O SWE-bench Verified é um conjunto de problemas reais tirados de repositórios do GitHub. O modelo recebe um problema e precisa corrigir o código para resolvê-lo. É um teste mais próximo do trabalho de quem programa do que perguntas de conhecimento geral, por isso é usado para medir agentes de código.

O anúncio informa 61,1% de acerto para o ZAYA nesse teste. O ponto importante é que a velocidade foi apresentada junto desse número: a empresa afirma que o ganho de velocidade não veio à custa do acerto em código.

## Comparação com modelos maiores

![Parâmetros do ZAYA e do Nemotron 3.5 Lightning, em bilhões.](figuras/09-comparacao-com-modelos-maiores.png)

_Parâmetros do ZAYA e do Nemotron 3.5 Lightning, em bilhões._

O anúncio diz que o ZAYA ficou à frente do Nemotron 3.5 Lightning, que tem 30 bilhões de parâmetros, e do Qwen3.5-4B, no mesmo SWE-bench Verified. Um modelo de 8,8 bilhões superar um de 30 bilhões nesse teste é o dado mais chamativo do anúncio.

Ao ler uma comparação assim, confira três coisas: qual teste foi usado, em que data e configuração cada modelo foi avaliado e se a comparação vale para a sua tarefa. Um resultado num teste não garante o mesmo resultado em outro.

## O que muda para você

Se o ganho chegar ao teto de 2,1 vezes em todas as chamadas, a mesma espera cairia para cerca de 6 minutos. O número é uma conta ilustrativa, mas mostra por que a velocidade pesa.

Na prática, a mudança só chega a você se o seu hardware, a sua tarefa e o seu modelo se parecerem com o cenário do anúncio. Sem essa medição, o número fica como promessa e não como resultado do seu trabalho.

## O que fazer hoje

1. Escolha uma tarefa real do seu fluxo, por exemplo um problema de código que o seu agente resolve com várias voltas. Resultado esperado: você tem uma tarefa que se repete e pode ser cronometrada.
2. Cronometre o tempo total da tarefa com o modelo que você usa hoje, do início até a resposta final. Resultado esperado: um número de referência em segundos ou minutos.
3. Anote quantas chamadas ao modelo a tarefa fez e quanto tempo cada uma levou. Resultado esperado: você sabe onde a espera se concentra.
4. Compare os acertos da tarefa, com o critério que você já usa para dizer se a resposta está certa. Resultado esperado: você sabe se a velocidade mudou também a qualidade do seu resultado.

## O que conferir

Os números deste anúncio vêm da Zyphra e descrevem um cenário específico: uma placa B200, decodificação por requisição e um teste de código. Eles não dizem como o modelo se comporta no seu computador, na sua nuvem ou com a sua tarefa.

O ganho de velocidade é um teto, indicado pelo "até". Em tarefas diferentes, o ganho pode ser menor. A comparação de 2,1 vezes é contra o próprio modo autoregressivo do ZAYA, e não contra outros modelos.

A afirmação de que não há perda de qualidade faz parte do anúncio. Antes de confiar nela no seu trabalho, verifique a qualidade com os seus próprios exemplos, principalmente em código que vai para produção, onde um erro tem custo real e deve passar por revisão humana.

## Glossário

- Parâmetros: valores internos que o modelo ajusta no treino; indicam o tamanho do modelo.
- Token: pedaço de texto, como uma palavra inteira ou parte dela, que o modelo lê e escreve.
- Tokens por segundo: quantos pedaços de texto o modelo gera a cada segundo; mede velocidade, não qualidade.
- Autoregressivo: modo de geração que escreve um token por vez, cada um dependendo dos anteriores.
- Decodificação especulativa: técnica em que um rascunho propõe vários tokens e uma conferência aceita os corretos, para avançar mais por passo.
- SWE-bench Verified: teste com problemas reais de repositórios do GitHub, em que o modelo precisa corrigir o código.
- B200: placa de processamento da NVIDIA feita para IA, usada no cenário de velocidade do anúncio.
- LLM: modelo de linguagem de grande porte, treinado para ler e gerar texto.

## Para onde ir depois

- Repita a medição de tempo com a sua tarefa em dias diferentes e compare a média, não só um teste isolado.
- Leia o anúncio original da Zyphra e confira o cenário descrito em cada número antes de tirar conclusões.
- Pratique a leitura de benchmarks: para cada número, pergunte qual teste, qual hardware e qual comparação ele representa.
