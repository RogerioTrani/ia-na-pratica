# Kernel de GPU que levava semanas agora sai em dias de experimento

_2026-12-06 · reportagem_

O AlphaEvolve é um agente de código do Google DeepMind que combina modelos Gemini com avaliadores automáticos para encontrar versões melhores de algoritmos e programas. Esta apostila explica como o ciclo de propor, medir e evoluir funciona, por que a métrica verificável é a peça central e quais resultados a empresa divulgou em data centers, chips, treino de modelos e matemática. Ao final, você saberá avaliar se um problema seu tem o perfil adequado para essa abordagem, onde ler a fonte oficial e quais cuidados tomar antes de aceitar os ganhos anunciados.

## O fato

Em 14 de maio de 2025, o Google DeepMind anunciou o AlphaEvolve, um agente de código baseado em modelos de linguagem para descobrir e otimizar algoritmos. Segundo a empresa, o sistema combina a capacidade criativa dos modelos Gemini com avaliadores automáticos que verificam as respostas, e usa uma estrutura evolutiva para aprimorar as ideias mais promissoras.

A empresa afirma que o AlphaEvolve melhorou a eficiência dos data centers do Google, o design de chips e o próprio processo de treino dos modelos de linguagem que o sustentam. Também ajudou a desenhar algoritmos de multiplicação de matrizes mais rápidos e a encontrar soluções novas para problemas matemáticos abertos. O paper técnico está no arXiv, com o identificador 2506.13131, enviado em 16 de junho de 2025.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## Por que isso importa

Um modelo de linguagem sozinho pode escrever uma sugestão de código, mas não consegue saber se ela é melhor do que a anterior. Quem trabalha com desempenho sabe que a pergunta real é esta: a mudança fez o programa ficar mais rápido, mais preciso ou mais econômico? Sem uma resposta medida, cada sugestão vira apenas um palpite.

O que o AlphaEvolve acrescenta é um laço fechado. O sistema propõe uma alteração, executa o programa, mede o resultado, guarda a versão e volta a propor novas alterações a partir das melhores. Por isso a empresa aponta o método como útil onde o progresso pode ser medido de forma clara e sistemática, como em matemática e ciência da computação. Em 2023, o Google já havia mostrado que modelos de linguagem geram funções capazes de produzir conhecimento novo e comprovadamente correto. O AlphaEvolve avança porque evolui bases de código inteiras, e não apenas uma função.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## Como o ciclo funciona

![Fluxo do ciclo: prompt, modelos geram programas, avaliadores pontuam, banco guarda e algor](figuras/03-como-o-ciclo-funciona.png)

_Fluxo do ciclo: prompt, modelos geram programas, avaliadores pontuam, banco guarda e algor_

O ciclo começa com um montador de prompts, que monta a instrução enviada aos modelos de linguagem. Os modelos geram programas que implementam uma solução algorítmica em código. Cada programa é verificado, executado e pontuado por avaliadores automáticos, que usam métricas objetivas e quantificáveis para medir precisão e qualidade. Os resultados ficam guardados em um banco de programas, onde um algoritmo evolutivo decide quais deles entram nos prompts das próximas rodadas.

O AlphaEvolve usa um conjunto de modelos. O Gemini Flash, o mais rápido e eficiente, amplia a variedade de ideias exploradas. O Gemini Pro, o mais poderoso, traz profundidade, com sugestões mais elaboradas. O humano define o problema e a métrica, e o restante roda sozinho. Se o avaliador não consegue checar a proposta, o ciclo não avança, porque não há como escolher qual versão seguir.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## Data centers: heurística para o Borg

O Borg é o sistema que organiza as tarefas nos vastos data centers do Google. O AlphaEvolve encontrou uma heurística simples, com alta eficácia, para ajudar o Borg a distribuir essas tarefas com mais eficiência. Segundo a empresa, a solução está em produção há mais de um ano e recupera, em média, 0,7% dos recursos de computação de todo o Google.

Um ganho assim não aparece como economia em uma conta, e sim como capacidade: no mesmo conjunto de máquinas, cabem mais tarefas a cada momento. A empresa destaca também que a solução é código legível por humanos, o que facilita a interpretação, a depuração, a previsibilidade e a implantação. Para quem mantém sistemas em produção, isso pesa tanto quanto o número.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## Hardware: reescrita em Verilog para um TPU

Verilog é uma linguagem usada por projetistas de chips para descrever circuitos digitais. Nesse caso, o AlphaEvolve propôs uma reescrita em Verilog que removeu bits desnecessários de um circuito aritmético de multiplicação de matrizes, um circuito já muito otimizado. A mudança foi integrada a um TPU que ainda será lançado, o acelerador de IA customizado do Google.

Mudanças em hardware precisam de uma garantia que mudanças em software nem sempre exigem. A proposta só pode ser aceita depois de passar por métodos robustos de verificação, que confirmam que o circuito modificado mantém a correção funcional. Segundo o Google, essa forma de trabalho aproxima IA e engenheiros de hardware, porque a sugestão chega na linguagem que os projetistas já usam.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## Treino e inferência: kernels do Gemini e do FlashAttention

![Ajuste de kernel: antes, semanas de trabalho manual; depois, dias de experimentos automáti](figuras/06-treino-e-inferencia-kernels-do-gemini-e-.png)

_Ajuste de kernel: antes, semanas de trabalho manual; depois, dias de experimentos automáti_

Um kernel é um trecho de código que roda em paralelo na GPU e executa uma operação pesada, como a multiplicação de matrizes que sustenta o treino de redes neurais. Ajustar um kernel exige testar, medir, mudar e medir de novo, e esse ciclo manual consumia semanas de trabalho de especialistas. Segundo o Google, o AlphaEvolve reduziu esse tempo para dias de experimentos automáticos.

No caso do Gemini, o sistema encontrou formas mais inteligentes de dividir uma grande multiplicação de matrizes em subproblemas menores. Esse kernel da arquitetura do Gemini ficou 23% mais rápido, o que reduziu em 1% o tempo de treino do modelo. A empresa lembra que, em treinos de grande consumo computacional, cada ganho de eficiência representa economia considerável de computação.

Também houve um teste em instruções de GPU de baixo nível, camada que os compiladores já otimizam bastante e que engenheiros raramente modificam à mão. Nesse terreno, o AlphaEvolve chegou a um ganho de até 32,5% no kernel FlashAttention, usado em modelos baseados em Transformer. Para o especialista, o valor está em identificar gargalos de desempenho e incorporar a melhoria ao próprio código.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## Matemática: multiplicar matrizes 4x4 com 48 multiplicações

Multiplicar matrizes é uma operação fundamental em computação. O AlphaEvolve encontrou um procedimento para multiplicar duas matrizes 4x4 de números complexos usando 48 multiplicações escalares. Segundo o paper, esse é o primeiro avanço em 56 anos sobre o algoritmo de Strassen, de 1969, nesse cenário.

O resultado mostra um avanço em relação ao trabalho anterior do Google, o AlphaTensor, que se especializou em multiplicação de matrizes e, para matrizes 4x4, só encontrou melhorias para aritmética binária. Aqui o sistema recebeu um esqueleto mínimo de programa, e o procedimento de otimização baseado em gradiente que ele propôs teve vários componentes alterados, incluindo o otimizador, a inicialização de pesos, a função de perda e a varredura de hiperparâmetros. Segundo o Google, essas mudanças exigiram 15 mutações ao longo do processo evolutivo.

Fonte: <https://arxiv.org/abs/2506.13131>

## Problemas abertos e o número de beijos

Para testar a amplitude do sistema, o Google aplicou o AlphaEvolve a mais de 50 problemas abertos em análise matemática, geometria, combinatória e teoria dos números. Segundo a empresa, a flexibilidade do sistema permitiu montar a maioria dos experimentos em questão de horas. Em cerca de 75% dos casos, ele reencontrou as soluções state-of-the-art, as melhores conhecidas. Em 20% dos casos, melhorou as soluções já conhecidas.

Um exemplo é o problema do número de beijos, que intriga matemáticos há mais de 300 anos e trata do número máximo de esferas que podem tocar uma esfera central sem se sobrepor. O AlphaEvolve encontrou uma configuração com 593 esferas externas e estabeleceu uma nova cota inferior em 11 dimensões. Uma cota inferior é uma prova de que existe uma configuração com pelo menos aquele número de elementos.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## Os números

![A heurística no Borg recupera, em média, 0,7% dos recursos de computação de todo o Google.](figuras/09-os-numeros.png)

_A heurística no Borg recupera, em média, 0,7% dos recursos de computação de todo o Google._

- 0,7%: fração média dos recursos de computação mundiais do Google recuperada pela heurística no Borg, em produção há mais de um ano. Mede capacidade ganha na frota, e não corte direto de custo.
- 23%: ganho de velocidade no kernel de multiplicação de matrizes da arquitetura do Gemini. Esse kernel é só uma parte do treino, por isso o efeito no todo foi menor: 1% de redução no tempo de treino.
- 32,5%: ganho de até (valor máximo, expresso pelo termo up to) no kernel FlashAttention, em modelos baseados em Transformer. Não se trata de média, e o resultado vale para esse kernel.
- 48: número de multiplicações escalares no procedimento para matrizes 4x4 complexas, comparado ao algoritmo de Strassen de 1969 nesse cenário.
- Mais de 50: problemas abertos testados. 75% dos casos: soluções state-of-the-art reencontradas. 20% dos casos: soluções anteriores melhoradas. Os percentuais valem para o conjunto testado, segundo a empresa.
- 593: esferas externas na configuração do número de beijos em 11 dimensões, com nova cota inferior.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## O que muda para você

Imagine uma equipe que precisa acelerar um kernel de GPU usado no treino de um modelo. Hoje, o ajuste costuma levar semanas, com uma rodada de testes e medições após cada mudança. Com uma abordagem como a do AlphaEvolve, a equipe escreve o problema, a função que mede o desempenho e o critério para aceitar uma versão. Depois, o sistema roda as tentativas automaticamente, e a equipe analisa o código resultante.

A parte que continua humana é a definição do problema e da métrica, e a revisão do código que sai do ciclo. Segundo o Google, o código gerado pode ser lido, depurado e incorporado ao projeto, o que mantém o especialista no controle. Por enquanto, o acesso ao sistema é restrito: a empresa diz planejar um programa de acesso antecipado para usuários acadêmicos selecionados e explorar a disponibilidade mais ampla.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## O que fazer hoje

1. Leia o post oficial no blog do Google DeepMind. Resultado esperado: você identifica os quatro campos de uso divulgados (data centers, hardware, treino e matemática) e a descrição do ciclo com avaliadores automáticos.
2. Leia o paper arXiv 2506.13131. Resultado esperado: você localiza o resumo técnico e a descrição do AlphaEvolve como agente que faz alterações diretas no código, guiado por feedback de um ou mais avaliadores.
3. Escreva a métrica do seu problema e o avaliador que a calcula, antes de qualquer proposta de código. Resultado esperado: você consegue dizer, em uma frase, como saber que uma versão nova é melhor que a anterior.
4. Se você é pesquisador acadêmico, preencha o formulário de interesse indicado pelo Google DeepMind. Resultado esperado: seu interesse fica registrado para o programa de acesso antecipado que a empresa planeja.

Fonte: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

## O que conferir

- O ganho depende de problema com métrica verificável. Fora de matemática e computação, o próprio Google trata a aplicação como expectativa: a empresa acredita que a abordagem possa chegar a materiais, descoberta de remédios e sustentabilidade.
- Os resultados de data centers, hardware, treino e matemática foram divulgados pelo próprio Google. Antes de tomar uma decisão técnica, leia o paper para ver o método, o recorte de cada teste e as condições em que o resultado vale.
- Não misture os números: 23% é o ganho do kernel, 1% é o efeito no tempo de treino do Gemini, e 32,5% é o máximo do FlashAttention.
- Os 75% e os 20% valem para os mais de 50 problemas testados, não para qualquer problema aberto.
- No hardware, a proposta só entra depois de passar por verificação que confirme a correção funcional do circuito.

Fonte: <https://arxiv.org/abs/2506.13131>

## Glossário

- Kernel de GPU: trecho de código que roda em paralelo na placa de vídeo e executa operações pesadas, como a multiplicação de matrizes.
- Compilador: programa que traduz código escrito em linguagem de alto nível para instruções que o processador executa.
- Avaliador automático: programa que executa uma proposta de código e mede seu resultado com uma métrica definida, sem intervenção humana a cada rodada.
- Algoritmo evolutivo: método que mantém um conjunto de soluções, seleciona as melhores e gera variações delas para a próxima rodada.
- Mutação: alteração feita em uma versão do programa para gerar uma nova candidata.
- Multiplicação de matrizes: operação em que os números de duas tabelas são combinados segundo uma regra fixa. É base do treino de redes neurais.
- Transformer: arquitetura de rede neural na qual se apoiam muitos modelos de linguagem atuais.
- FlashAttention: kernel usado no mecanismo de atenção de modelos Transformer, otimizado para GPU.
- Algoritmo de Strassen: método de 1969 que multiplica matrizes com menos multiplicações que o procedimento tradicional em certos casos.
- Verilog: linguagem usada para descrever circuitos digitais.
- TPU: acelerador de IA customizado pelo Google.
- Número de beijos (kissing number): quantas esferas de mesmo tamanho podem tocar uma esfera central sem se sobrepor.
- Cota inferior: prova de que existe uma configuração com pelo menos certo número de elementos.
- Estado da arte: melhor resultado conhecido até o momento.

## Para onde ir depois

- Acompanhe o blog do Google DeepMind para novidades sobre o acesso ao AlphaEvolve.
- Leia o paper arXiv 2506.13131 com calma, principalmente as partes sobre a função de avaliação, que definem a qualidade de todo o resultado.
- Pratique com um problema pequeno seu: escreva o avaliador primeiro, rode duas ou três versões manuais e compare os resultados antes de pensar em automatizar a geração de código.

## Além do vídeo

- A heurística de agendamento no Borg recupera em média 0,7% dos recursos de computação mundiais do Google e está em produção há mais de um ano.
- A reescrita em Verilog de um circuito de multiplicação de matrizes foi integrada a um TPU que ainda será lançado.
- Os testes em mais de 50 problemas abertos: cerca de 75% reencontraram soluções state-of-the-art e 20% melhoraram soluções conhecidas, segundo a empresa.
- Uma configuração com 593 esferas no problema do número de beijos, com nova cota inferior em 11 dimensões.
- O programa de Early Access planejado para usuários acadêmicos selecionados, com formulário de interesse.
- O paper arXiv 2506.13131, enviado em 16 de junho de 2025, com a descrição do AlphaEvolve como agente que altera diretamente o código.
- O procedimento de otimização baseado em gradiente que teve componentes alterados pelo sistema, com 15 mutações no processo evolutivo.
