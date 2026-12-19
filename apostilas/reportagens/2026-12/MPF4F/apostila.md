# Qual versão do DeepSeek respondeu seu teste?

_2026-12-19 · reportagem_

Este material explica, do zero, o que aconteceu com o DeepSeek V4.1-Flash desde o anúncio de 10 de setembro de 2026: o identificador do Flash na API da DeepSeek não trava mais uma versão, e o modelo por trás dele já mudou duas vezes, com o checkpoint 1214 servindo desde 14 de dezembro de 2026. Você vai entender a arquitetura MoE do modelo, o que é 8B/16B de parte ativa, por que o KV cache menor muda o custo de agentes e o que exatamente cada cartão de benchmark compara. Vai saber ler o salto de 39,2 para 61,1 no Terminal-Bench 4.1 sem atribuir a ele mais do que ele sustenta, refazer a conta de custo por tarefa concluída e usar a janela de fora de pico para cortar o preço pela metade. No fim, sai com um roteiro de verificação: registrar a data do checkpoint, revalidar a linha de base nas suas tarefas e conferir qual build sua ferramenta parceira está realmente chamando.

## O contexto: um nome, três builds

Você manda uma requisição com o identificador de sempre e recebe a resposta de um modelo diferente do que respondeu no mês passado. A DeepSeek não versiona os identificadores da API: o nome na chamada fica igual e a versão por dentro troca. O V4.1-Flash foi anunciado em 10 de setembro de 2026 e já passou por duas trocas desde a estreia, uma build intermediária em outubro e o checkpoint 1214, que entrou em 14 de dezembro de 2026 e é a versão que atende às chamadas hoje.

O efeito cai em cima de quem avalia. Um teste rodado em outubro descreve o modelo de outubro, não o modelo que responde agora. Toda decisão tomada a partir daquele número, escolha de fornecedor, orçamento de lote, promessa de prazo, repousa sobre um identificador que já mudou de conteúdo sem mudar de rótulo.

Entender a troca exige separar três coisas que o anúncio mistura: a arquitetura do modelo, as pontuações que cada versão publicou e a política de roteamento que decide qual versão chega até você. Elas andam em ritmos diferentes, e é a diferença entre elas que explica por que a mesma linha de catálogo pode esconder duas builds com desempenho bem distinto.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## O modelo: o que é o V4.1-Flash

O V4.1-Flash é o menor modelo da nova família de arquitetura da DeepSeek, lançado em 10 de setembro de 2026 com entendimento visual nativo: ele lê imagem direto, sem depender de um segundo modelo especializado na frente dele. Na API da DeepSeek, o modelo está disponível com suporte multimodal, sob o identificador abaixo, com janela de contexto de 1M de tokens e licença MIT, sem restrições. As duas versões anteriores, a Flash e a Flash Vision Exp, foram aposentadas no mesmo anúncio.

O dado decisivo não é o tamanho total. O V4.1-Flash é um MoE, um modelo com vários especialistas internos, em que só parte dos pesos trabalha em cada trecho da resposta. O modelo principal tem 552 bilhões de parâmetros, e os repositórios fecham em 763 bilhões no total: em dezembro, são 552 bilhões na rede principal e 196,6 bilhões numa memória extra, a Engram. Em cada resposta, 8 bilhões de parâmetros ativos entram na leitura da sua pergunta e 16 bilhões na escrita da resposta. Não confunda os totais com custo de atendimento: o que pesa na latência e na memória por requisição é a parte ativa, não o tamanho do repositório.

A segunda frente é memória de contexto. A DeepSeek reduziu o KV cache, a estrutura que guarda o que já foi lido para não reler tudo de novo. Em relação à geração anterior, ele precisa de 1/4 da HBM, a memória rápida das placas, e 1/8 do armazenamento em SSD. Isso importa porque o cobrado por acerto de cache costuma ser uma fatia grande do custo de agentes: comprimir a cache derruba essa fatia, e é aí que a empresa diz que consegue atender mais gente por menos dinheiro e repassar a economia.

O anúncio afirma que métodos novos de pré-treino e pós-treino por reforço em escala maior entregam resultados à frente de modelos topo de linha, incluindo o DeepSeek-V4-Pro, e que testes de múltiplas partes colocam o V4.1-Flash à frente do V4-Pro em desempenho, custo, velocidade e tempo total de execução. A fonte não nomeia os testes nem dá valores, então essa parte é alegação do fornecedor, não medição comparável.

```
deepseek-flash
```

Fonte: <https://www.deepseek.com/en/news/deepseek-v4-1-flash/>

## O identificador que não fixa mais uma build

![Três builds passaram pelo mesmo identificador de setembro a dezembro de 2026](figuras/03-o-identificador-que-nao-fixa-mais-uma-bu.png)

_Três builds passaram pelo mesmo identificador de setembro a dezembro de 2026_

A comparação que o mercado tentou fazer esbarra num detalhe de catálogo: existe um nome só para o Flash, e três builds passaram por ele. Setembro trouxe o lançamento original sob o nome V4.1. Outubro trouxe uma atualização que manteve o identificador e o preço. Dezembro fez o mesmo de novo, com o checkpoint 1214, que é hoje a versão que responde. Desde a troca, o nome do Flash resolve para o 1214 e para mais nada, o que significa que um identificador fixado não fixa mais uma build.

Isso quebra a repetibilidade de forma silenciosa. Não há erro, não há mudança de contrato, não há aviso no painel: a chamada continua válida e o comportamento muda por baixo. Um script que rodava igual em todas as semanas de outubro pode passar a rodar diferente na terça seguinte, e a única pista está na data que acompanha o repositório, não no nome que você digitou.

As duas strings antigas do Flash continuam respondendo, mas a DeepSeek as documenta como modelos descontinuados: elas ainda funcionam por compatibilidade e por tempo limitado, servidas pelo checkpoint atual e cobradas à tarifa do Flash. Quem ainda chama uma delas está pagando preço de Flash e recebendo o modelo do dia, sem ter escolhido isso. Considere esse caminho temporário e não construa nada novo em cima dele.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## O roteamento: quem pede Pro recebe e paga Flash

A troca não parou no Flash. A DeepSeek comunica que vai descontinuar o V4-Pro e fixa a data: desde 04:00 UTC de 14 de setembro de 2026, toda requisição enviada com o identificador abaixo cai no V4.1-Flash e é cobrada às tarifas do V4.1-Flash. A regra vale até o lançamento do V4.1-Pro.

O ponto operacional é que a decisão foi tomada do lado do fornecedor. Quem pediu Pro recebeu Flash e pagou Flash sem decidir nada: mudou o modelo, mudou o comportamento em tarefas agênticas e mudou a linha do orçamento, de uma vez, por roteamento. Se existe no seu sistema uma configuração que escolhe o Pro, ela hoje descreve uma tarifa, não um modelo.

A justificativa publicada é econômica e de desempenho: a DeepSeek diz que testes de terceiros colocam o Flash à frente do Pro nessas quatro dimensões, desempenho, custo, velocidade e tempo total. A consequência prática para o leitor é de auditoria: vale olhar onde o identificador do modelo aparece fixado em código, em configuração de agente e em planilha de custo, porque o nome que você lê não garante mais a versão que você paga.

```
deepseek-v4-pro
```

Fonte: <https://www.deepseek.com/en/news/deepseek-v4-1-flash/>

## Catálogos de terceiros: a mesma linha, números de duas builds

Catálogos de terceiros são os sites que listam modelos e preços de vários fornecedores, e é ali que a confusão aparece com mais força. O comportamento das três práticas descritas na comparação é diferente: alguns criam uma entrada própria para o checkpoint datado, alguns mantêm uma linha sem data que pode ficar semanas atrás do fornecedor, e alguns repassam o nome sem data direto para o que a DeepSeek estiver servindo naquela manhã.

O resultado é que duas páginas podem mostrar o mesmo nome com dois modelos e, em alguns casos, duas tarifas. Antes de comparar preço ou pontuação entre provedores, a primeira coisa a estabelecer é de qual build veio cada número, porque as builds de 10 de setembro e 14 de dezembro não são intercambiáveis em trabalho agêntico.

Isso vale com mais força em decisão de compra. Uma economia de X por milhão de tokens pode não ser economia nenhuma: pode ser só a diferença entre a cotação de um checkpoint antigo e o preço do modelo que o provedor realmente serve. O critério confiável é o par checkpoint mais tarefa, não nome mais preço.

Um caso concreto: se um catálogo anuncia uma linha do Flash com preço de entrada de US$ 0,15 por 1M de tokens enquanto o anúncio oficial traz US$ 0,30 no pico, não há contradição automática. São janelas de horário e builds diferentes na mesma tabela, e a diferença some no momento em que você pergunta a que checkpoint aquele número se refere.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## Os parceiros oficiais e a rota do modelo

O anúncio da DeepSeek lista dois parceiros oficiais com suporte completo ao V4.1-Flash: o WorkBuddy, e esse suporte inclui o CodeBuddy, e o OpenCode. Para quem trabalha com uma dessas ferramentas, o modelo já está disponível nela, sem espera de adaptação.

A relevância não é vitrine, é rota. Suporte completo quer dizer que a ferramenta expõe o Flash, e o Flash, na API, é um nome que hoje aponta para o checkpoint 1214. Ou seja, a troca de build chegou ao seu projeto no dia 14 de dezembro, junto com a mudança de tarifa e de comportamento em tarefa agêntica, sem nenhuma alteração de configuração da sua parte.

O que vale conferir é qual checkpoint a ferramenta chama quando você escolhe o Flash. Ferramentas que só mostram o nome do modelo, sem versão, herdam exatamente o problema do identificador único: o resultado que você vê hoje pode ter vindo de uma build diferente da que produziu o resultado de ontem, e a diferença vai aparecer como inconsistência do agente, não como mudança de versão.

Fonte: <https://www.deepseek.com/en/news/deepseek-v4-1-flash/>

## Os números que cada cartão relata

Cada cartão traz os números da sua versão, e é neles que as pontuações aparecem. A leitura correta é por linha e por data, nunca pelo nome do modelo: um número de setembro e um número de dezembro não falam do mesmo artefato.

- Terminal-Bench 4.0, teste de tarefas em terminal: 31,2 no cartão de setembro. É a linha da estreia e não foi repetida no cartão de dezembro, então não serve como referência para medir o checkpoint atual.
- Terminal-Bench 4.1: 39,2 na build de outubro e 61,1 no cartão de dezembro, ambos já na versão 4.1 do teste. O salto de 22 pontos existe dentro da medição de dezembro, contra o checkpoint 1017, e não é ganho medido contra a linha de setembro.
- Terminal-Bench 4.1 em tempo de execução: 61,1% das tarefas concluídas em 0,97 hora no checkpoint atual, contra 39,2% em 1,46 hora na build de outubro. É mais acerto consumindo cerca de um terço menos tempo de relógio, número do harness da DeepSeek.
- Escala de esforço: 80,5% em 0,24 hora no nível Low e cerca de 83% em 0,32 hora no nível High, contra os 0,79 hora que o checkpoint mais antigo levava no esforço Max para chegar ao mesmo patamar. Compara tempo de tarefa, não qualidade de raciocínio por token.
- OSWorld V2.1, trabalho em desktop: 74,9 em outubro e 83,3 em dezembro. O cartão de setembro não traz linha do OSWorld, então não existe base de setembro para essa comparação.
- Humanity's Last Exam, raciocínio sem ferramenta nenhuma: 36,8 no cartão de setembro, e essa linha não volta no cartão de dezembro. Não dá para concluir ganho nem perda em raciocínio de tentativa única a partir dos dois cartões.
- Parâmetros, contexto e preço: 763 bilhões no total, contexto de 1M de tokens com saída de até 384K e a mesma tarifa nos dois lados. São as únicas dimensões realmente compartilhadas entre os cartões, e por isso as únicas que comparam de forma equivalente.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## A armadilha: só um desses pares é comparável

O número perde força quando se olha a base de comparação. As cinco linhas do cartão de dezembro, do Terminal-Bench 4.1 ao THU-ResearchMath, foram medidas contra o checkpoint 1017, e não contra o modelo de setembro. Fora parâmetros, contexto e preço, os cartões de setembro e dezembro não têm benchmark em comum.

Então o salto de 22 pontos vale como medida do cartão de dezembro, não como ganho contra a linha de setembro. Reformulando de forma defensável: o checkpoint 1214 marca 61,1 no Terminal-Bench 4.1 medido contra o checkpoint 1017. Isso é uma afirmação mais restrita, e é a única que se sustenta. Dizer que o 1214 ganhou 22 pontos sobre setembro é dizer que ele ganhou 22 pontos em outra versão do teste, contra outro checkpoint.

Note também que a comparação envolve duas variáveis ao mesmo tempo, versão do modelo e versão do benchmark. Setembro reporta a 4.0 e dezembro reporta a 4.1. Quando o instrumento muda junto com o modelo, o delta deixa de ser atribuível ao modelo isoladamente, e qualquer gráfico que ligue os dois pontos está mostrando uma diferença que ninguém mediu.

O mesmo vale para o silêncio entre os cartões. Como a linha de raciocínio sem ferramenta aparece só em setembro, os dados disponíveis não indicam se os ganhos agênticos custaram algo em tarefa de tentativa única. Isso não é uma prova de perda nem de ganho: é o limite honesto do que a tabela permite afirmar.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## O tempo de tarefa e o mecanismo por trás dele

![Terminal-Bench 4.1: 39,2% em 1,46 hora e 61,1% em 0,97 hora](figuras/09-o-tempo-de-tarefa-e-o-mecanismo-por-tras.png)

_Terminal-Bench 4.1: 39,2% em 1,46 hora e 61,1% em 0,97 hora_

O dado mais concreto do anúncio é relógio, não pontuação. No Terminal-Bench 4.1, a DeepSeek relata 61,1% das tarefas concluídas em 0,97 hora, contra 39,2% em 1,46 hora na build de outubro: mais acerto em cerca de um terço menos tempo. Na escala de esforço, o nível Low fecha 80,5% em 0,24 hora, patamar que o checkpoint mais antigo só alcançava no esforço Max, em 0,79 hora, e no High o número vai a cerca de 83% em 0,32 hora.

O mecanismo que a DeepSeek associa a esse salto não é raciocínio a mais em cada token. São chamadas paralelas de ferramentas: em vez de esperar uma consulta terminar, o agente dispara três de uma vez. Isso reduz a espera por resultado de ferramenta e encurta o tempo de ponta a ponta da tarefa com comprimento de saída parecido. Imagine que uma tarefa tem três consultas de 20 segundos: em sequência, são 60 segundos de espera; disparadas juntas, cabem num único intervalo. Numa tarefa com orçamento de turnos e limite de tempo fixos, o que muda é que ela termina em vez de ser cortada no tempo limite.

Para quem agenda agentes, a leitura operacional é de métrica: compare tentativas por hora, não tokens por segundo. Tokens por segundo mede a velocidade de escrever; tentativas por hora mede quantas tarefas sua fila fecha dentro de uma janela. Se a taxa de falha cair como o fornecedor relata, uma janela de lote fixa cabe aproximadamente o dobro de tarefas concluídas.

Essa é a afirmação a testar na sua própria fila, porque é a que muda um cronograma, e é também a mais frágil: todos esses tempos saíram do harness da DeepSeek, no hardware da DeepSeek, e wall-clock é justamente o que gráficos de fornecedor medem com menos rigor. A arquitetura é a mesma nos dois lados, então não é tamanho de modelo que explica a diferença, o que torna a hipótese das chamadas paralelas plausível sem torná-la verificada.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## O que não mudou: arquitetura, preço e o peso do relógio

A ficha técnica é a parte menos interessante da comparação porque é idêntica nos dois lados. Os totais dos repositórios coincidem nos três, o que significa que o upload de dezembro é a mesma arquitetura no mesmo tamanho, não um modelo novo usando um nome antigo: 763 bilhões de parâmetros no total, 552 bilhões na rede principal e 196,6 bilhões na memória Engram em dezembro, contexto de 1M de tokens, saída de até 384K e licença MIT sem restrições.

O preço também não se moveu: US$ 0,30 de entrada e US$ 1,20 de saída por 1M de tokens no horário de pico, metade disso fora do pico, com o mesmo desconto de acerto de cache. A nova tabela entrou em vigor às 04:00 UTC de 10 de setembro de 2026 e a tarifa fora de pico equivale a 50% da tarifa de pico. Não existe faixa mais barata para o checkpoint mais novo nem prêmio para ele, o que transforma a pergunta: não é vale a pena pagar pelo upgrade, é vale a pena refazer a sua avaliação.

Como o preço por token é igual, a única alavanca de preço que você controla é o horário. O pico vai das 01:00 às 04:00 e das 06:00 às 10:00 UTC nos dias úteis, o que corresponde a 35 das 168 horas da semana. Fora desse recorte tudo custa metade, ou seja, cerca de quatro quintos da semana rodam com preço reduzido. Levar o lote agendado para fora do pico corta o custo pela metade, e isso não depende de checkpoint nenhum.

Exemplo: um processamento noturno de 200 tarefas que hoje roda às 07:00 UTC está inteiramente dentro da janela de pico. Deslocar a mesma fila para 11:00 UTC não muda o modelo nem o resultado, só a tarifa aplicada. É uma economia estrutural, disponível nas duas builds, e costuma render mais do que qualquer diferença entre checkpoints.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## Como funciona na prática: a conta de custo por tarefa

O custo real aparece nas repetições, e não no preço por token. Com taxa de aprovação de 39,2%, você precisa de cerca de 2,55 tentativas para cada tarefa concluída; com 61,1%, precisa de cerca de 1,64. São 36% menos tentativas para o mesmo resultado, e é essa redução, não a tarifa, que move a fatura.

Considere um formato presumido de tarefa: 40.000 tokens de entrada por tentativa, 30.000 deles acertos de cache, e 6.000 tokens de saída. No pico, a tentativa sai por cerca de US$ 0,0104, divididos em US$ 0,0030 de entrada nova, US$ 0,0002 de entrada em cache e US$ 0,0072 de saída. Fora do pico, a mesma tentativa custa cerca de US$ 0,0052. Multiplicando pelas tentativas necessárias, mil tarefas concluídas custam aproximadamente US$ 26,50 no checkpoint mais antigo e US$ 17,00 no mais novo no pico, ou US$ 13,25 contra US$ 8,50 fora do pico.

Duas coisas complicam essa soma, e ambas aconselham esperar pelos seus próprios números. A primeira é que uma tentativa malsucedida nem sempre é uma tentativa completa: algumas terminam cedo e custam menos, o que reduz a diferença real. A segunda é que repetições muitas vezes não são independentes, porque um agente que falha numa tarefa tende a falhar nela repetidamente, então 1,64 é uma média e não uma garantia por tarefa.

As taxas de aprovação são da DeepSeek, o formato de tokens é uma suposição e as suas tarefas serão diferentes. A aritmética em cima das taxas é direta, mas o resultado é um intervalo de planejamento, não um preço contratado. Se você precisa de uma taxa única para estimativa rápida, o valor combinado da família na Artificial Analysis fica perto de US$ 0,18 por 1M de tokens.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## Quem serve o modelo em casa

Para implantação própria, nada ficou mais leve. Uma build comprimida, a Q4_K_M, ainda pede cerca de 571,6 GB de memória, e o piso verificado no vLLM segue sendo quatro H200, com paralelismo de tensores 4 e descarregamento na CPU. Duas H200 em TP2 falham com memória de cache negativa, ou seja, a configuração simplesmente não sobe.

O detalhe que costuma gerar planejamento errado é a cache. O cache FP16 de 1M de tokens ocupa cerca de 2,3 GB, então ele nunca foi o limite aqui: o que define o número de placas é o peso do modelo, não a janela de contexto. Reduzir o KV cache na API melhora a economia de quem chama, não a planta de quem hospeda.

A própria DeepSeek diz que vai seguir trabalhando com a comunidade open source no suporte de inferência e explorar mais opções de implantação, o que indica que esse suporte ainda está em andamento. Para quem planeja rodar o modelo fora da API, isso significa conferir o piso verificado e o tamanho da build comprimida antes de fechar compra de hardware, e tratar como trabalho em andamento qualquer roteiro que dependa de suporte comunitário.

Exemplo de checagem: um plano que previa duas H200 para servir o Flash precisa ser revisto, porque a configuração TP2 é exatamente a que falha com memória de cache negativa. O caminho verificado é TP4 com quatro H200 e descarregamento na CPU, o que muda orçamento e rack, não só a estimativa de latência.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## Linha do tempo

As datas abaixo são o esqueleto do caso: elas mostram que o rótulo ficou parado enquanto o conteúdo andou, e por que a data vale mais que o nome.

- 10 de setembro de 2026: a DeepSeek anuncia o V4.1-Flash como o menor modelo da nova família de arquitetura, com entendimento visual nativo, disponível na API, e aposenta as versões Flash e Flash Vision Exp.
- 10 de setembro de 2026, 04:00 UTC: entram em vigor os novos preços da API, com tarifa fora de pico equivalente a 50% da de pico.
- 14 de setembro de 2026, 04:00 UTC: toda requisição enviada com o identificador Pro passa a cair no V4.1-Flash e a pagar a tarifa do Flash, regime que continua até o lançamento do V4.1-Pro.
- Outubro de 2026: build intermediária mantém o mesmo identificador e o mesmo preço, e seu cartão reporta Terminal-Bench 4.1 em 39,2 e OSWorld V2.1 em 74,9.
- 14 de dezembro de 2026: entra o checkpoint 1214, hoje a versão que responde às chamadas, com cartão reportando Terminal-Bench 4.1 em 61,1 e OSWorld V2.1 em 83,3, ambos medidos contra o checkpoint 1017.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## Quem ganha e quem perde

Ganha quem roda trabalho agêntico de terminal e desktop, com horizonte longo e uso intenso de ferramenta. É ali que está a grande melhora relatada pelo fornecedor, e ela aparece justamente no checkpoint de dezembro, que já é a versão que as suas chamadas alcançam. Para essa pessoa, o ganho é triplo: mais tarefas concluídas por janela de tempo, menos tentativas por tarefa fechada e o mesmo preço por token.

Ganha também quem agenda lote e pode se mover no relógio. Como a tarifa fora de pico é metade e cerca de quatro quintos da semana ficam fora do pico, existe economia disponível antes de qualquer discussão de modelo, e ela vale igual nas duas builds.

Perde, ou pelo menos corre risco, quem tratava o identificador como contrato. Um nome fixado no código não garante mais a build, e a comparação feita em outubro não descreve o sistema de hoje. Perde também quem decide compra a partir de catálogo: a mesma linha pode trazer preço de uma build e desempenho de outra, e a diferença aparece só quando se pergunta a qual checkpoint cada número se refere.

Não ganha nada, por ora, quem vive de raciocínio de tentativa única ou classificação em volume. Os dados disponíveis não indicam ganho nesse território, e o cartão de dezembro não repete as linhas de raciocínio que o de setembro reportava. Como os dois custam exatamente o mesmo, medir antes de confiar não custa mais, e essa é a posição confortável de quem está fora do caso agêntico.

Perde ainda quem serve o modelo em casa: a build comprimida segue pedindo cerca de 571,6 GB e o piso verificado segue em quatro H200 com paralelismo de tensores 4. E quem pedia Pro perde a escolha: recebe Flash e paga Flash desde 14 de setembro, sem decisão própria, até o V4.1-Pro sair.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## O que você pode fazer

Nada aqui depende de esperar anúncio novo. São verificações curtas que devolvem a você o controle que um identificador sem versão tirou.

1. Anote a data do checkpoint em cada teste que rodar, ao lado do resultado. A data vem no nome do repositório, então copiar leva um segundo; ao terminar, você tem uma linha de base que continua legível depois da próxima troca de build, e reconstruir essa informação depois custa muito mais.
2. Identifique a build por trás de cada número antes de comparar dois provedores. Compare prints ou respostas de API com o checkpoint associado, e o resultado é uma comparação entre modelos iguais em vez de uma diferença inventada entre catálogo e fornecedor.
3. Rode as suas tarefas nos dois checkpoints na mesma semana. O OrcaRouter lista os dois como entradas chamáveis separadas sob uma chave só, com preço de lista do fornecedor e 0% de markup, e você recupera a linha de base estável que o identificador único do fornecedor já não permite.
4. Mova o lote agendado para fora das janelas de pico de 01:00-04:00 e 06:00-10:00 UTC em dias úteis. Ao conferir a fatura seguinte, o custo por token deve sair exatamente pela metade, independentemente do checkpoint.
5. Refaça sua avaliação de terminal e desktop no checkpoint atual, com a data registrada. Se as tarefas concluídas subirem em janela de tempo igual, seus números anteriores estavam enganosos na direção otimista e a linha de base nova é essa.
6. Confira qual checkpoint sua ferramenta parceira chama quando você escolhe o Flash. Se o nome na API já aponta para o 1214, o resultado que muda na sua ferramenta tem explicação de versão, não de instabilidade do agente.
7. Coloque o checkpoint não medido atrás de uma cadeia de alternativa de modelo. Numa tarde ruim do fornecedor, o efeito esperado é pagar latência em vez de perder disponibilidade.
8. Troque a métrica da fila: acompanhe tentativas por hora em vez de tokens por segundo. Se a taxa de falha cair como o fornecedor relata, sua janela fixa de lote deve comportar aproximadamente o dobro de tarefas concluídas, e é isso que aparece no cronograma.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## O que ainda não se sabe e o que conferir antes de confiar

Separe com rigor o que é fato do que é alegação. Fato verificável: os totais de parâmetros, o contexto de 1M de tokens, a licença MIT e a tabela de preços são idênticos nos dois lados; o roteamento do Pro para o Flash tem data e tarifa definidas no anúncio; as strings antigas estão documentadas como descontinuadas. Alegação do fornecedor: as pontuações, os tempos de tarefa e a explicação por chamadas paralelas de ferramentas, todos medidos no harness da DeepSeek, no hardware da DeepSeek.

Três pontos merecem revisão humana antes de virar decisão. Primeiro, um salto de 22 pontos que é medido contra outro checkpoint e em outra versão do benchmark não autoriza prometer essa melhora para o seu cliente. Segundo, a economia de custo por tarefa depende de taxas de aprovação do fornecedor e de um formato de tokens presumido, então trate-a como faixa de planejamento. Terceiro, a capacidade dobrada numa janela de lote fixa é consequência esperada de uma queda de falha ainda não confirmada fora do ambiente do fabricante.

- Os tempos e as pontuações vêm do próprio fornecedor: a Artificial Analysis traz o V4.1-Flash original marcado como obsoleto e apontando para a build de outubro, o que limita a leitura independente do cenário a números do fabricante.
- Não há benchmark compartilhado entre os cartões de setembro e dezembro além de parâmetros, contexto e preço, então nenhum número atual mede o 1214 contra o modelo que ele substituiu.
- O cartão de dezembro não repete as linhas de raciocínio do cartão de setembro, o que deixa sem dado a pergunta sobre custo em raciocínio de tentativa única.
- O formato de 40.000 tokens de entrada, 30.000 em cache e 6.000 de saída é suposição; refaça a conta com o perfil real das suas tarefas antes de usar os valores de US$ 26,50 e US$ 17,00.
- Uma tentativa malsucedida pode terminar cedo e custar menos, e um agente que falha numa tarefa tende a falhar de novo, então o multiplicador de tentativas é média, não garantia.
- As strings antigas do Flash roteiam por compatibilidade e por tempo limitado: não conte com elas como rota permanente nem como contrato de versão.
- O roteamento do Pro para o Flash vale até o lançamento do V4.1-Pro, o que significa outra mudança de tarifa e de modelo no futuro, decidida pelo fornecedor.
- Em implantação própria, o gargalo é o peso: cerca de 571,6 GB na build Q4_K_M e o piso verificado de quatro H200 com TP4 e descarregamento na CPU; TP2 falha com memória de cache negativa.

Fonte: <https://www.orcarouter.ai/pt/blog/deepseek-v4-1-flash-1214-vs-deepseek-v4-1-flash>

## Glossário

- MoE: arquitetura com vários especialistas internos, em que só parte dos pesos entra em ação em cada resposta; é o caso do V4.1-Flash.
- Parâmetros ativos: quantidade de pesos que trabalha de fato numa etapa; aqui, 8 bilhões na leitura da entrada e 16 bilhões na escrita da saída.
- Backbone: a rede principal do modelo, com 552 bilhões de parâmetros no V4.1-Flash.
- Engram: memória extra somada ao backbone, com 196,6 bilhões de parâmetros no cartão de dezembro, dentro do total de 763 bilhões.
- KV cache: memória que guarda o que já foi lido para não reler o contexto inteiro; a DeepSeek diz que ela precisa de 1/4 da HBM e 1/8 do SSD em relação à geração anterior.
- HBM: a memória rápida das placas de vídeo, o recurso mais escasso numa implantação de inferência.
- Checkpoint: versão do modelo que o fornecedor serve, identificada por data; o 1214 entrou em 14 de dezembro de 2026.
- Contexto de 1M: janela de 1M de tokens por chamada, com saída máxima de até 384K tokens.
- Pico e fora de pico: janelas de horário com tarifas diferentes; fora de pico custa 50% da tarifa de pico, e o pico ocupa 35 das 168 horas da semana.
- Acerto de cache: token de entrada que já estava guardado e é cobrado com desconto; costuma ser fatia relevante do custo de agentes.
- Chamadas paralelas de ferramentas: o agente dispara mais de uma consulta de cada vez em vez de esperar uma terminar, o que encurta o tempo total da tarefa.
- Tentativas por hora: métrica de fila agêntica, que conta tarefas fechadas por janela de tempo em vez de velocidade de geração.
- Q4_K_M: build comprimida do modelo, que ainda pede cerca de 571,6 GB de memória.
- TP (paralelismo de tensores): como o modelo é dividido entre placas; TP4 é o piso verificado no vLLM e TP2 falha.
- H200: placa usada como referência no piso verificado de implantação, quatro unidades com descarregamento na CPU.
- Harness: o conjunto de código e hardware com que o fornecedor roda os próprios testes.
- Wall-clock: tempo real de ponta a ponta de uma tarefa, incluindo esperas por ferramenta.
- Cadeia de alternativa: lista de modelos de reserva; pôr um checkpoint não medido atrás dela troca indisponibilidade por latência.
- Terminal-Bench, OSWorld e HLE: testes de tarefas em terminal, de trabalho em desktop e de raciocínio sem ferramentas, citados nos cartões.
- Licença MIT: licença aberta, sem restrições de uso, aplicada aos dois checkpoints.

## Para onde ir depois

A prática que sobrevive a qualquer anúncio é registrar a data do checkpoint em cada teste. Ela é gratuita de capturar no momento da execução e caríssima de reconstruir depois, porque sem ela sua comparação de ontem vale para um modelo que já foi trocado. Foi assim que o 1214 entrou sem que a maioria percebesse, e pode acontecer de novo com outro nome.

- Refaça uma avaliação curta de terminal ou desktop com as suas próprias tarefas, registrando a data do checkpoint em cada linha do resultado: é o teste que decide se você redefine a linha de base.
- Leia o anúncio oficial da DeepSeek para conferir a política de roteamento do Pro, as strings descontinuadas e o regime de pico e fora de pico.
- Abra a comparação do OrcaRouter entre o V4.1-Flash e o 1214 para ver as linhas de benchmark uma a uma, com a base de medição de cada cartão.
- Consulte os sites oficiais das ferramentas citadas como parceiras, opencode.ai e orcarouter.ai, para verificar qual versão cada uma expõe hoje quando você escolhe o Flash.
- Procure o relatório técnico e o repositório do DeepSeek-V4.1-Flash no Hugging Face, indicados na página do anúncio, para conferir parâmetros, contexto e licença na fonte.
- Acompanhe o lançamento do V4.1-Pro, que é o evento que encerra o roteamento atual das requisições Pro para o Flash.
- Pratique o deslocamento de horário: mova um lote para fora das janelas de pico e confirme na fatura seguinte que o custo por token caiu pela metade.

Fonte: <https://www.deepseek.com/en/news/deepseek-v4-1-flash/>

## Além do vídeo

- No catálogo do OrcaRouter, as duas entradas do V4.1-Flash aparecem cotadas a US$ 0,15 de entrada e US$ 0,60 de saída por 1M de tokens, e a linha do checkpoint 1214 marca 176 tok/s.
- As duas strings legadas do Flash aparecem no mesmo catálogo a US$ 0,22 de entrada e US$ 0,66 de saída por 1M de tokens.
- A página lista uma variante datada de 14 de dezembro, marcada como Abliterated/Uncensored, a US$ 1,60 de entrada e US$ 3,20 de saída por 1M de tokens, com 188 tok/s.
- O anúncio diz que a empresa conversa com quem planeja implantação em larga escala, no padrão de 2.000 GPUs mais um cluster de armazenamento.
- Na mesma página, a DeepSeek apresenta o V4.1-Flash como desenhado para maior capacidade, inferência mais rápida, mais vazão e escalabilidade para modelos maiores.
- O rodapé da comparação mostra 13 modelos da DeepSeek API entre os provedores indexados pelo roteador, ao lado de entradas de OpenAI, Google, Qwen, Anthropic, Z.ai, MiniMax, Kling, Tencent e Orca.
- Outras entradas do período na mesma página, como o GPT-6.2 Sol em US$ 2,00 de entrada e US$ 10,00 de saída por 1M de tokens com 119 tok/s, dão contexto de preço do mercado naquela semana.
- O OrcaRouter mantém página de estado, arquivo de incidentes de IA e programa para provedores que operam plataforma de inferência.
- As páginas relacionadas do anúncio oficial trazem o DeepSeek-V4 Preview com contexto de 1M de tokens, o V3.2 e o V3.2-Exp, este com atenção esparsa e corte de preço de API em mais de 50%.
