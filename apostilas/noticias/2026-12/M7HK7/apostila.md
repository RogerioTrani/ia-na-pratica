# Claude: três pedidos que trocam opinião por resultado rodado

_2026-12-09 · noticia_

Esta apostila ensina a trocar a pergunta 'isso está certo?' por uma checagem que você pode rodar. Você vai entender por que a confiança numa resposta do modelo não prova nada e como pedir ao Claude uma verificação independente. Também vai aprender a executá-la, a ler o que ela cobre e a corrigir falhas antes de aceitar o código. No fim, o texto mostra outras formas de pedir mais ao Claude, dadas por Felix Rieseberg, engenheiro líder da Anthropic.

## O que você terá no fim

Ao terminar esta apostila, você saberá pedir ao Claude uma checagem independente para o seu código e rodá-la antes de aceitar a resposta. Você também saberá avaliar se a checagem vale a confiança que você lhe dá, olhando o que ela cobre e o que ficou de fora.

A ideia vem de Felix Rieseberg, engenheiro líder da Anthropic, que dá dicas para pedir mais ao Claude. Entre elas está a de usar um juiz externo: em vez de perguntar se a resposta está certa, peça um teste que mostre se ela está certa e rode esse teste.

## Por que a pergunta 'está certo?' não basta

Quando você pede uma confirmação simples, quem avalia o código é o mesmo modelo que acabou de escrevê-lo. A resposta pode vir bem argumentada e soar convincente. Mesmo assim, ela continua sendo uma opinião, porque nada foi executado para verificar o resultado.

Por isso a pergunta rende uma explicação, não uma prova. Se o código tiver um erro que o próprio modelo não percebeu ao escrevê-lo, a mesma leitura tende a deixar o erro passar. Para sair desse ciclo, você precisa de algo que não dependa da opinião do modelo: um resultado que você possa conferir.

## Como funciona a checagem independente

A checagem independente é uma verificação feita de forma separada da escrita do código. Ela pode ser um teste automatizado do projeto, um conjunto de casos que o computador roda sozinho e que reporta se cada caso passou ou falhou. O ponto central é que ela executa de verdade, e o resultado não depende de quem escreveu o código.

Você pode pedir ao Claude que ache uma checagem pronta ou que a construa. Depois você roda essa checagem. São duas ações, e a segunda é a que importa: um teste que ninguém rodou não prova nada. Um teste que passou, ou que falhou com uma mensagem clara, já diz algo concreto sobre o código.

## Passo a passo

1. Troque a pergunta de confirmação. Em vez de perguntar se o código está certo, peça ao Claude para achar ou construir uma checagem independente que mostre se ele está certo. Resultado esperado: o Claude entrega uma verificação concreta, que pode ser executada, e não só uma explicação.
2. Rode a checagem no seu projeto, com o código real. Resultado esperado: a checagem termina com todos os casos aprovados ou com as falhas listadas uma a uma.
3. Se alguma falha aparecer, leve a falha de volta ao Claude e peça a correção com ela na mão. Resultado esperado: o Claude corrige o trecho apontado e você roda a checagem de novo para ver se a falha sumiu.
4. Só aceite o código quando a checagem passar e você tiver lido o que ela cobre. Resultado esperado: você aceita a mudança com base em um resultado que pode conferir, e não num sim do modelo.

## Prompt pronto

Use este prompt no lugar da pergunta de confirmação. Ele pede a checagem e a execução na mesma resposta.

## Exemplo completo

![Antes, perguntava se a função estava certa; depois, pede e roda uma checagem com casos de](figuras/06-exemplo-completo.png)

_Antes, perguntava se a função estava certa; depois, pede e roda uma checagem com casos de_

Imagine uma função que calcula desconto em pedidos. Antes, você perguntava se ela estava certa e recebia um sim bem explicado. Esse sim não garantia que a função funcionava nos casos difíceis.

Agora você pede uma checagem com casos de borda, como pedido com valor zerado e pedido com valor negativo, e manda rodar. Se um desses casos falhar, você descobre na hora. O Claude recebe a falha, corrige o trecho e a checagem roda de novo. Só depois de passar você aceita a mudança, e sabe exatamente quais casos foram verificados.

## Teste de pronto

Use esta lista para saber se o processo funcionou de verdade.

- [ ] A checagem foi executada no seu ambiente, e você viu o resultado com seus próprios olhos.
- [ ] Você consegue dizer, com frases simples, o que cada verificação cobre.
- [ ] A lista de verificações inclui pelo menos um caso de borda, como valor zerado ou negativo.
- [ ] Quando uma falha apareceu, a correção foi feita e a checagem rodou de novo com o resultado atualizado.

## Erros comuns e cuidados

O erro mais comum é continuar pedindo confirmação e tratar a resposta como prova. Uma explicação bem escrita continua sendo uma opinião, e ela não substitui a execução.

Outro cuidado é confiar num teste fraco. Se a checagem cobre pouco, ela passa e dá uma confiança que não merece. Um verde só diz algo quando você sabe o que foi verificado.

Por isso, peça ao Claude que explique o que cada verificação cobre e o que ficou de fora. Essa leitura faz parte do trabalho. Você continua responsável por decidir se a checagem cobre o que importa para o seu projeto.

- Pedir confirmação sem checagem rende uma opinião bem argumentada, não uma prova.
- Um teste que passa pode estar cobrindo pouco. Leia a lista do que ele verifica.
- Peça a explicação do que cada verificação cobre e do que ficou de fora.
- Quem decide se a checagem é suficiente é você, com base no que ela cobre.

## Pedir o objetivo, não só a tarefa

Uma forma de pedir mais ao Claude é dizer o resultado que você quer, e não apenas a tarefa. Quando o pedido é só 'conserte este erro', o modelo resolve o trecho apontado. Quando o pedido é 'mantenha este app sem travamentos e diga o que você precisa de mim', o modelo pode resolver o problema real.

Esse tipo de pedido também abre espaço para o Claude dizer o que falta, como acesso, dados ou uma decisão sua. Você ganha uma conversa sobre o problema, e não apenas uma correção pontual.

## Pedir as decisões mais importantes

Em vez de pedir que o Claude preencha um modelo, peça que ele diga quais decisões são mais urgentes. Por exemplo: em vez de 'preencha o modelo de revisão do Q3', envie tudo o que aconteceu no trimestre e pergunte o que mudou, por que mudou e quais são as três decisões mais urgentes.

O ganho está em sair do preenchimento e chegar ao que pede uma escolha. Você lê menos texto e chega mais rápido ao ponto em que precisa decidir.

## Trabalhar como um especialista

Outra forma de ganhar profundidade é pedir que o Claude trabalhe como um especialista da área faria. Em vez de 'analise nosso churn', o pedido parte dos dados brutos e pede os métodos e as ferramentas que um especialista de ponta usaria na área.

Com isso, o resultado tende a ser um trabalho que se sustenta, e não um texto cheio de jargão. Vale conferir se os métodos escolhidos fazem sentido para o seu caso antes de confiar nas conclusões.

## Pedir ajuda de outras áreas

Um terceiro caminho é emprestar a forma como outras áreas resolveriam o seu trabalho. O pedido pode juntar papéis: fazer o que um jornalista e um analista fariam e, depois, aplicar as técnicas de um editor para refinar o resultado.

Esse tipo de pedido costuma trazer abordagens que você não pensaria em pedir. A combinação de áreas é a parte que muda o resultado.

## Trocar substantivos por verbos

Um pedido que descreve coisas, como 'escreva a revisão trimestral', fica genérico. Quando você troca os substantivos por verbos e diz a ação que quer provocar, o pedido ganha direção. Por exemplo: em vez de escrever a revisão, peça para ajudar pessoas ocupadas a acreditar no que aconteceu no trimestre e a tomar uma decisão em menos de 30 minutos.

A troca obriga você a dizer o efeito esperado. Com isso, o modelo sabe o que deve fazer e você sabe o que conferir no fim.

## Glossário

- Checagem independente: verificação que não depende da opinião do modelo que escreveu o código, porque executa e mostra um resultado.
- Teste automatizado: conjunto de verificações que o computador roda sozinho e que informa se cada caso passou ou falhou.
- Caso de borda: situação nos limites do que a função aceita, como um valor zerado ou negativo.
- Altitude: pedir o resultado que você quer, e não apenas a tarefa.
- Profundidade: pedir que o Claude trabalhe como um especialista da área faria.
- Alcance: pedir emprestada a forma como outras áreas resolveriam o seu trabalho.

## Para onde ir depois

- Escolha um código seu que já esteja pronto e peça uma checagem independente antes de aceitar a próxima mudança.
- Pratique a troca do pedido: deixe de perguntar se está certo e passe a pedir uma checagem e a sua execução.
- Depois, experimente as outras formas de pedir mais: definir o objetivo, pedir as decisões-chave, trabalhar como especialista, pedir ajuda de outras áreas e trocar substantivos por verbos.

## Além do vídeo

- Lista final do post, Antes de enviar o seu próximo prompt, com seis verificações: definir o objetivo, pedir as decisões mais importantes, usar as ferramentas de um especialista, pedir um juiz externo, trocar substantivos por verbos e pegar emprestado de outras áreas.
